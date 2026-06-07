<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Network+ N10-009 Sim</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', sans-serif; background: #0d1117; color: #e6edf3; min-height: 100vh; }

  /* NAV */
  .nav { background: #161b22; border-bottom: 1px solid #30363d; padding: 12px 16px; display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
  .nav-title { font-size: 14px; font-weight: 700; color: #58a6ff; }
  .nav-sub { font-size: 11px; color: #8b949e; }
  .nav-right { margin-left: auto; display: flex; gap: 8px; align-items: center; }
  .progress-pill { background: #21262d; border: 1px solid #30363d; border-radius: 20px; padding: 4px 10px; font-size: 11px; color: #8b949e; }
  .progress-pill span { color: #58a6ff; font-weight: 700; }

  /* HOME */
  #home { padding: 16px; }
  .hero { background: linear-gradient(135deg, #1f2937, #111827); border: 1px solid #30363d; border-radius: 12px; padding: 20px; margin-bottom: 16px; text-align: center; }
  .hero h1 { font-size: 22px; font-weight: 800; color: #f0f6fc; margin-bottom: 4px; }
  .hero p { font-size: 12px; color: #8b949e; }
  .stats-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 16px; }
  .stat-card { background: #161b22; border: 1px solid #30363d; border-radius: 8px; padding: 12px; text-align: center; }
  .stat-card .num { font-size: 22px; font-weight: 800; }
  .stat-card .lbl { font-size: 10px; color: #8b949e; margin-top: 2px; }

  /* DOMAIN CARDS */
  .domain-list { display: flex; flex-direction: column; gap: 10px; }
  .domain-card { background: #161b22; border: 1px solid #30363d; border-radius: 10px; overflow: hidden; cursor: pointer; transition: border-color 0.2s; }
  .domain-card:hover { border-color: #58a6ff; }
  .domain-header { display: flex; align-items: center; gap: 10px; padding: 14px; }
  .domain-badge { width: 36px; height: 36px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-weight: 800; font-size: 14px; flex-shrink: 0; }
  .domain-info { flex: 1; }
  .domain-name { font-size: 13px; font-weight: 700; }
  .domain-meta { font-size: 11px; color: #8b949e; margin-top: 2px; }
  .domain-arrow { color: #8b949e; font-size: 16px; }
  .domain-progress-bar { height: 3px; background: #21262d; }
  .domain-progress-fill { height: 100%; transition: width 0.5s; }

  /* DANGER BADGES */
  .danger-red { background: #3d1f1f; color: #f85149; }
  .danger-orange { background: #2d1f0d; color: #f0883e; }
  .danger-yellow { background: #2d2a0d; color: #e3b341; }
  .danger-green { background: #0d2d1f; color: #3fb950; }
  .danger-blue { background: #0d1f3d; color: #58a6ff; }

  /* OBJECTIVE VIEW */
  #obj-view { padding: 16px; display: none; }
  .back-btn { display: flex; align-items: center; gap: 6px; color: #58a6ff; font-size: 13px; cursor: pointer; margin-bottom: 14px; background: none; border: none; }
  .obj-card { background: #161b22; border: 1px solid #30363d; border-radius: 10px; padding: 16px; margin-bottom: 12px; cursor: pointer; transition: border-color 0.2s; }
  .obj-card:hover { border-color: #58a6ff; }
  .obj-title { font-size: 13px; font-weight: 700; margin-bottom: 4px; }
  .obj-meta { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
  .fail-badge { font-size: 10px; padding: 2px 8px; border-radius: 20px; font-weight: 700; }
  .obj-desc { font-size: 11px; color: #8b949e; margin-top: 8px; line-height: 1.5; }

  /* STUDY VIEW */
  #study-view { padding: 16px; display: none; }
  .study-header { margin-bottom: 16px; }
  .study-title { font-size: 16px; font-weight: 800; margin-bottom: 4px; }
  .study-sub { font-size: 11px; color: #8b949e; }
  .tab-row { display: flex; gap: 4px; margin-bottom: 16px; overflow-x: auto; padding-bottom: 4px; }
  .tab-btn { background: #21262d; border: 1px solid #30363d; border-radius: 6px; padding: 6px 12px; font-size: 11px; color: #8b949e; cursor: pointer; white-space: nowrap; transition: all 0.2s; }
  .tab-btn.active { background: #1f3a5f; border-color: #58a6ff; color: #58a6ff; font-weight: 700; }

  /* CONTENT PANELS */
  .panel { display: none; }
  .panel.active { display: block; }
  .concept-block { background: #1c2128; border: 1px solid #30363d; border-radius: 8px; padding: 14px; margin-bottom: 12px; }
  .concept-block h3 { font-size: 13px; font-weight: 700; color: #58a6ff; margin-bottom: 10px; }
  .concept-block p { font-size: 12px; color: #8b949e; line-height: 1.6; margin-bottom: 8px; }
  .concept-block ul { padding-left: 16px; }
  .concept-block li { font-size: 12px; color: #c9d1d9; line-height: 1.7; }
  .concept-block li strong { color: #f0f6fc; }
  .cheat-table { width: 100%; border-collapse: collapse; font-size: 11px; margin-top: 8px; }
  .cheat-table th { background: #21262d; padding: 8px; text-align: left; color: #8b949e; font-weight: 600; border: 1px solid #30363d; }
  .cheat-table td { padding: 8px; border: 1px solid #30363d; color: #c9d1d9; vertical-align: top; }
  .cheat-table tr:hover td { background: #21262d; }
  .tag-good { background: #0d2d1f; color: #3fb950; padding: 1px 6px; border-radius: 4px; font-size: 10px; }
  .tag-bad { background: #3d1f1f; color: #f85149; padding: 1px 6px; border-radius: 4px; font-size: 10px; }
  .tag-warn { background: #2d2a0d; color: #e3b341; padding: 1px 6px; border-radius: 4px; font-size: 10px; }
  .key-point { background: #1f3a5f; border-left: 3px solid #58a6ff; padding: 10px 12px; border-radius: 0 6px 6px 0; margin-bottom: 8px; font-size: 12px; color: #c9d1d9; line-height: 1.5; }
  .key-point strong { color: #58a6ff; }

  /* QUIZ */
  .quiz-container { }
  .q-counter { font-size: 11px; color: #8b949e; margin-bottom: 12px; }
  .q-text { background: #1c2128; border: 1px solid #30363d; border-radius: 8px; padding: 14px; font-size: 13px; line-height: 1.6; margin-bottom: 14px; color: #f0f6fc; }
  .q-scenario { background: #1f2d1a; border-left: 3px solid #3fb950; padding: 10px 12px; margin-bottom: 12px; border-radius: 0 6px 6px 0; font-size: 12px; color: #8b949e; line-height: 1.5; }
  .options { display: flex; flex-direction: column; gap: 8px; margin-bottom: 14px; }
  .option-btn { background: #21262d; border: 1px solid #30363d; border-radius: 8px; padding: 12px 14px; font-size: 12px; color: #c9d1d9; cursor: pointer; text-align: left; transition: all 0.2s; display: flex; align-items: flex-start; gap: 8px; }
  .option-btn:hover:not(:disabled) { border-color: #58a6ff; background: #1f3a5f; color: #f0f6fc; }
  .option-btn.correct { background: #0d2d1f; border-color: #3fb950; color: #3fb950; }
  .option-btn.wrong { background: #3d1f1f; border-color: #f85149; color: #f85149; }
  .option-btn.reveal { background: #1f3a1f; border-color: #3fb950; color: #3fb950; opacity: 0.7; }
  .option-letter { font-weight: 700; flex-shrink: 0; }
  .explain-box { background: #1c2128; border: 1px solid #30363d; border-radius: 8px; padding: 14px; margin-bottom: 14px; display: none; }
  .explain-box .result-line { font-size: 13px; font-weight: 700; margin-bottom: 8px; }
  .explain-box .explain-text { font-size: 12px; color: #8b949e; line-height: 1.6; }
  .explain-box .explain-text strong { color: #c9d1d9; }
  .btn-row { display: flex; gap: 8px; }
  .btn-primary { background: #1f3a5f; border: 1px solid #58a6ff; color: #58a6ff; border-radius: 8px; padding: 12px 20px; font-size: 13px; font-weight: 700; cursor: pointer; flex: 1; transition: all 0.2s; }
  .btn-primary:hover { background: #58a6ff; color: #0d1117; }
  .btn-secondary { background: #21262d; border: 1px solid #30363d; color: #8b949e; border-radius: 8px; padding: 12px 20px; font-size: 13px; cursor: pointer; transition: all 0.2s; }
  .btn-secondary:hover { border-color: #58a6ff; color: #58a6ff; }

  /* RESULTS */
  .result-summary { background: #161b22; border: 1px solid #30363d; border-radius: 10px; padding: 20px; text-align: center; margin-bottom: 16px; }
  .result-score { font-size: 48px; font-weight: 800; }
  .result-label { font-size: 14px; color: #8b949e; margin-top: 4px; }
  .result-pass { color: #3fb950; }
  .result-fail { color: #f85149; }
  .result-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; margin-bottom: 16px; }
  .result-item { background: #161b22; border: 1px solid #30363d; border-radius: 8px; padding: 12px; text-align: center; }
  .result-item .num { font-size: 20px; font-weight: 800; }
  .result-item .lbl { font-size: 10px; color: #8b949e; }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; height: 4px; }
  ::-webkit-scrollbar-track { background: #0d1117; }
  ::-webkit-scrollbar-thumb { background: #30363d; border-radius: 2px; }
</style>
</head>
<body>

<!-- NAV -->
<div class="nav">
  <div>
    <div class="nav-title">⚡ Network+ N10-009</div>
    <div class="nav-sub">35-Report Analysis Sim</div>
  </div>
  <div class="nav-right">
    <div class="progress-pill">Score: <span id="global-score">0/0</span></div>
  </div>
</div>

<!-- HOME VIEW -->
<div id="home">
  <div class="hero">
    <h1>CompTIA Network+</h1>
    <p>Full Course Breakdown · Cheat Sheets · Practice Questions</p>
    <p style="margin-top:6px;font-size:11px;color:#58a6ff;">Based on 35 real exam score reports</p>
  </div>
  <div class="stats-row">
    <div class="stat-card">
      <div class="num" style="color:#f85149">2.1/2.2</div>
      <div class="lbl">Top Killers</div>
    </div>
    <div class="stat-card">
      <div class="num" style="color:#58a6ff">5</div>
      <div class="lbl">Domains</div>
    </div>
    <div class="stat-card">
      <div class="num" style="color:#3fb950" id="home-answered">0</div>
      <div class="lbl">Answered</div>
    </div>
  </div>
  <div class="domain-list" id="domain-list"></div>
</div>

<!-- OBJECTIVE LIST VIEW -->
<div id="obj-view">
  <button class="back-btn" onclick="goHome()">← Back</button>
  <div id="obj-domain-title" style="font-size:16px;font-weight:800;margin-bottom:4px;"></div>
  <div id="obj-domain-sub" style="font-size:11px;color:#8b949e;margin-bottom:16px;"></div>
  <div id="obj-list"></div>
</div>

<!-- STUDY + QUIZ VIEW -->
<div id="study-view">
  <div class="study-header">
    <button class="back-btn" onclick="goObjView()" id="study-back-btn">← Back</button>
    <div class="study-title" id="study-title"></div>
    <div class="study-sub" id="study-sub"></div>
  </div>
  <div class="tab-row">
    <button class="tab-btn active" onclick="switchTab('concepts')">📖 Concepts</button>
    <button class="tab-btn" onclick="switchTab('cheatsheet')">📋 Cheat Sheet</button>
    <button class="tab-btn" onclick="switchTab('quiz')">🎯 Quiz</button>
  </div>
  <div id="panel-concepts" class="panel active"></div>
  <div id="panel-cheatsheet" class="panel"></div>
  <div id="panel-quiz" class="panel"></div>
</div>

<script>
// ============================================================
// DATA
// ============================================================
const DOMAINS = [
  {
    id: 1, name: "Networking Concepts", weight: "Very High · 95Q",
    color: "#58a6ff", bg: "#0d1f3d",
    objectives: [
      {
        id: "1.2", name: "Networking Appliances & Functions", fails: 16, priority: "yellow",
        desc: "Key devices that forward, filter, and manage traffic across networks.",
        concepts: [
          { title: "OSI Layer Mapping", body: "Every network appliance operates at a specific OSI layer. The layer determines what information the device can read and act on.", points: [
            "<strong>Hub (Layer 1):</strong> Broadcasts to all ports. Obsolete. Creates collision domains.",
            "<strong>Switch (Layer 2):</strong> Forwards frames using MAC address table. Creates separate collision domains per port.",
            "<strong>Router (Layer 3):</strong> Routes packets between different networks using IP addresses.",
            "<strong>Multilayer Switch (L2/3):</strong> Switches and routes — fast hardware-based routing.",
            "<strong>Firewall (L3–4):</strong> Filters traffic based on IP, port, protocol.",
            "<strong>Load Balancer (L4–7):</strong> Distributes traffic across multiple servers.",
            "<strong>WAF (L7):</strong> Inspects HTTP/S — stops SQLi, XSS, CSRF.",
            "<strong>IDS:</strong> Detects and alerts. <strong>IPS:</strong> Detects AND blocks.",
            "<strong>Proxy Server:</strong> Acts on behalf of clients — caches, filters, anonymizes."
          ]},
          { title: "Gateway vs Router", body: "A default gateway is the router address clients send traffic to when the destination is outside their subnet. Every end device needs one configured to reach external networks.", points: [] }
        ],
        cheatsheet: {
          title: "Appliances by Layer",
          headers: ["Appliance", "Layer", "Key Function"],
          rows: [
            ["Router", "3", "Route packets between networks"],
            ["Switch", "2", "Forward frames via MAC table"],
            ["Hub", "1", "Broadcast all (obsolete)"],
            ["Firewall", "3–4", "Filter by IP/port/protocol"],
            ["IDS", "3–7", "Detect threats, alert only"],
            ["IPS", "3–7", "Detect + BLOCK threats"],
            ["Load Balancer", "4–7", "Distribute traffic to servers"],
            ["WAF", "7", "Protect web apps (SQLi, XSS)"],
            ["Proxy", "7", "Client-side intermediary"]
          ]
        },
        questions: [
          { q: "A network admin needs to distribute incoming web traffic across three servers to prevent any single server from being overwhelmed. Which device should be deployed?", opts: ["A. Firewall", "B. Load Balancer", "C. IDS", "D. Proxy Server"], ans: 1, exp: "A <strong>Load Balancer</strong> (Layer 4–7) distributes incoming traffic across multiple servers. A firewall filters traffic, an IDS detects threats, and a proxy acts as client intermediary — none distribute load across servers." },
          { q: "An attacker is injecting malicious SQL code through a web form. Which appliance is BEST suited to detect and block this specific attack?", opts: ["A. IPS", "B. Firewall", "C. WAF", "D. Router"], ans: 2, exp: "A <strong>WAF (Web Application Firewall)</strong> operates at Layer 7 and inspects HTTP/S content specifically. It understands web application attacks like SQL injection, XSS, and CSRF. A standard IPS or firewall operates at lower layers and lacks application-layer web intelligence." },
          { q: "Which device operates at Layer 1 and forwards traffic to ALL ports regardless of destination?", opts: ["A. Switch", "B. Router", "C. Hub", "D. Bridge"], ans: 2, exp: "A <strong>Hub</strong> operates at Layer 1 (Physical). It has no intelligence — it simply broadcasts every frame out all ports. This creates a single collision domain. Switches replaced hubs because they learn MAC addresses and forward only to the correct port." },
          { q: "An IDS alert fires for a suspected port scan. The security team investigates but the attack already occurred. What should be deployed instead to prevent future attacks automatically?", opts: ["A. Firewall", "B. SIEM", "C. IPS", "D. WAF"], ans: 2, exp: "An <strong>IPS (Intrusion Prevention System)</strong> detects AND blocks attacks inline. An IDS only detects and alerts — it cannot take action to stop an attack. The IPS sits inline in the traffic path and can drop malicious packets in real time." }
        ]
      },
      {
        id: "1.4", name: "Ports, Protocols & Traffic Types", fails: 17, priority: "orange",
        desc: "Port numbers, TCP vs UDP, and the 3-way handshake. Heavily tested.",
        concepts: [
          { title: "Why Ports Exist", body: "An IP address identifies a host. A port identifies a specific service on that host. Think: IP = building address, Port = apartment number. This allows a single server to run web (80), email (25), and SSH (22) simultaneously.", points: [] },
          { title: "TCP vs UDP", body: "These are the two Layer 4 transport protocols.", points: [
            "<strong>TCP:</strong> Reliable, connection-oriented, uses 3-way handshake (SYN → SYN-ACK → ACK). Used for HTTP, HTTPS, SSH, FTP, SMTP.",
            "<strong>UDP:</strong> Unreliable, connectionless, no handshake. Used for DNS, DHCP, VoIP, streaming. Faster because there's no error checking overhead.",
            "<strong>Remember:</strong> TCP = trustworthy/slow. UDP = unreliable/fast."
          ]},
          { title: "Key Port Numbers (Must Memorize)", body: "", points: [
            "<strong>22 SSH</strong> — Secure encrypted remote access",
            "<strong>23 Telnet</strong> — Insecure remote access (plaintext)",
            "<strong>25 SMTP</strong> — Outgoing email",
            "<strong>53 DNS</strong> — Domain name resolution (UDP mostly)",
            "<strong>67/68 DHCP</strong> — IP assignment (server/client)",
            "<strong>80 HTTP</strong> — Unencrypted web",
            "<strong>110 POP3</strong> — Email retrieval",
            "<strong>143 IMAP</strong> — Email retrieval (sync)",
            "<strong>161/162 SNMP</strong> — Network monitoring",
            "<strong>389 LDAP</strong> — Directory services",
            "<strong>443 HTTPS</strong> — Encrypted web",
            "<strong>514 Syslog</strong> — Log forwarding",
            "<strong>3389 RDP</strong> — Remote Desktop Protocol"
          ]}
        ],
        cheatsheet: {
          title: "Essential Ports",
          headers: ["Port", "Service", "Protocol", "Secure?"],
          rows: [
            ["22", "SSH", "TCP", "✅ Yes"],
            ["23", "Telnet", "TCP", "❌ No (plaintext)"],
            ["25", "SMTP", "TCP", "Outgoing email"],
            ["53", "DNS", "UDP/TCP", "Name resolution"],
            ["67/68", "DHCP", "UDP", "IP assignment"],
            ["80", "HTTP", "TCP", "❌ No"],
            ["110", "POP3", "TCP", "Email pull"],
            ["143", "IMAP", "TCP", "Email sync"],
            ["161", "SNMP", "UDP", "Device monitoring"],
            ["162", "SNMP Trap", "UDP", "Alerts to manager"],
            ["389", "LDAP", "TCP", "Directory"],
            ["443", "HTTPS", "TCP", "✅ Encrypted web"],
            ["514", "Syslog", "UDP", "Event logging"],
            ["3389", "RDP", "TCP", "Remote Desktop"]
          ]
        },
        questions: [
          { q: "A technician needs to securely manage a Linux server remotely using the command line. Which port must be open on the firewall?", opts: ["A. 23", "B. 22", "C. 3389", "D. 80"], ans: 1, exp: "<strong>Port 22 (SSH)</strong> is used for secure, encrypted remote command-line access. Port 23 is Telnet (insecure). Port 3389 is RDP (graphical, Windows). Port 80 is HTTP (web)." },
          { q: "Which protocol uses UDP and is preferred for VoIP and video streaming?", opts: ["A. TCP — it's more reliable", "B. UDP — speed matters more than guaranteed delivery", "C. Both equally", "D. Neither — VoIP uses its own protocol"], ans: 1, exp: "<strong>UDP</strong> is preferred for real-time traffic like VoIP and video streaming because it's faster with lower overhead. A few lost packets in a phone call are acceptable — you'd rather have low latency than retransmission delays. TCP's reliability comes at a cost of speed." },
          { q: "During a TCP connection setup, what is the correct order of messages?", opts: ["A. ACK → SYN → SYN-ACK", "B. SYN → ACK → SYN-ACK", "C. SYN → SYN-ACK → ACK", "D. SYN-ACK → SYN → ACK"], ans: 2, exp: "The TCP <strong>3-Way Handshake</strong>: (1) Client sends SYN — 'I want to connect', (2) Server replies SYN-ACK — 'OK, and I acknowledge', (3) Client sends ACK — 'Connection established.' Only after this does data flow." },
          { q: "A network admin is setting up a DHCP server. Which ports must be allowed for DHCP traffic?", opts: ["A. 53 and 54", "B. 67 and 68", "C. 80 and 443", "D. 161 and 162"], ans: 1, exp: "<strong>DHCP uses ports 67 and 68</strong> over UDP. Port 67 is used by the DHCP server, port 68 by the DHCP client. The process is DORA: Discover → Offer → Request → Acknowledge." }
        ]
      },
      {
        id: "1.5", name: "Transmission Media & Transceivers", fails: 17, priority: "orange",
        desc: "Cable categories, fiber types, connectors, and transceivers. Common exam source.",
        concepts: [
          { title: "Copper Cable Categories", body: "All copper Ethernet cables have a maximum run of 100m (328 ft). Beyond that, a repeater or switch is needed.", points: [
            "<strong>Cat5e:</strong> 1 Gbps, 100m — older installations",
            "<strong>Cat6:</strong> 10 Gbps at 55m, 1 Gbps at 100m",
            "<strong>Cat6a:</strong> 10 Gbps at full 100m — augmented",
            "<strong>Cat8:</strong> 40 Gbps at 30m — data center patch cables only",
            "<strong>UTP:</strong> Unshielded — cheaper, susceptible to EMI",
            "<strong>STP:</strong> Shielded — EMI protection, more expensive",
            "<strong>Crossover:</strong> Same-type device (switch-to-switch). Modern switches use Auto-MDI-X and don't need this.",
            "<strong>Straight-through:</strong> Different devices (PC-to-switch)"
          ]},
          { title: "Fiber Optic", body: "Fiber uses light instead of electrical signals — immune to EMI, supports much longer distances.", points: [
            "<strong>Single-Mode (SMF):</strong> 9µm core, laser light source, 10–80km range. Used for WAN and long campus runs.",
            "<strong>Multi-Mode (MMF):</strong> 50µm core, LED light source, 100–550m. Used inside data centers.",
            "<strong>LC Connector:</strong> Small form factor, most popular in data centers",
            "<strong>SC Connector:</strong> Square, push-pull mechanism",
            "<strong>ST Connector:</strong> Bayonet twist-lock, older installations",
            "<strong>MT-RJ:</strong> Small, duplex (both fibers in one connector)"
          ]},
          { title: "Transceivers", body: "Transceivers convert signals between electrical and optical. They're hot-swappable modules in switches.", points: [
            "<strong>SFP (Small Form-factor Pluggable):</strong> 1 Gbps",
            "<strong>SFP+ (Enhanced SFP):</strong> 10 Gbps",
            "<strong>QSFP (Quad SFP):</strong> 40 Gbps (4 × 10G lanes)"
          ]}
        ],
        cheatsheet: {
          title: "Cables & Fiber Quick Reference",
          headers: ["Type", "Speed", "Distance", "Note"],
          rows: [
            ["Cat5e", "1 Gbps", "100m", "Common legacy"],
            ["Cat6", "10 Gbps", "55m", "1G at 100m"],
            ["Cat6a", "10 Gbps", "100m", "Augmented"],
            ["Cat8", "40 Gbps", "30m", "Data center only"],
            ["SMF", "High", "10–80km", "9µm, laser, WAN"],
            ["MMF", "High", "100–550m", "50µm, LED, DC"],
            ["SFP", "1 Gbps", "—", "Transceiver"],
            ["SFP+", "10 Gbps", "—", "Transceiver"],
            ["QSFP", "40 Gbps", "—", "4-lane transceiver"]
          ]
        },
        questions: [
          { q: "A data center needs to connect two switches 300 meters apart. Which cable type should be used?", opts: ["A. Cat6a — it handles 10G at 100m", "B. Single-Mode Fiber — long distance", "C. Multi-Mode Fiber — supports 300m", "D. Cat8 — highest copper speed"], ans: 2, exp: "<strong>Multi-Mode Fiber</strong> supports 100–550m distances and is ideal for data center inter-switch connections. Cat6a maxes at 100m (copper limit). Single-Mode fiber works at 300m but is overkill and more expensive for this distance. Cat8 is only 30m." },
          { q: "A network in a factory floor experiences frequent data corruption on Ethernet links due to interference from heavy machinery. What is the BEST cable solution?", opts: ["A. Cat6a UTP", "B. Cat5e", "C. STP or Fiber", "D. Cat8"], ans: 2, exp: "<strong>STP (Shielded Twisted Pair) or Fiber</strong> is best in high-EMI environments. UTP is susceptible to electromagnetic interference from motors and heavy equipment. Fiber is completely immune to EMI since it uses light, not electricity. STP provides a shielded barrier." },
          { q: "Which fiber connector type is MOST commonly used in modern data center equipment due to its small form factor?", opts: ["A. ST", "B. SC", "C. LC", "D. MT-RJ"], ans: 2, exp: "The <strong>LC (Lucent Connector)</strong> is the most popular fiber connector in modern data centers due to its small size and high-density installations. SC is larger (square, push-pull). ST is an older bayonet-style. MT-RJ is duplex but less common." },
          { q: "What is the maximum distance for all copper Ethernet categories?", opts: ["A. 55 meters", "B. 100 meters", "C. 150 meters", "D. Depends on Cat type"], ans: 1, exp: "All copper Ethernet categories have a <strong>100m (328 ft) maximum segment length</strong>. Cat6 runs at 10G within 55m but drops to 1G at 100m. Cat6a maintains 10G for the full 100m. Beyond 100m, you need a switch, repeater, or fiber." }
        ]
      },
      {
        id: "1.6", name: "Network Topologies, Architectures & Types", fails: 18, priority: "red",
        desc: "Physical/logical topologies, network types (PAN to WAN), and data center architectures.",
        concepts: [
          { title: "Physical Topologies", body: "A topology is the arrangement of devices. Physical = actual wiring. Logical = how data flows.", points: [
            "<strong>Star:</strong> All devices connect to a central switch. Easy to manage, single point of failure at the switch.",
            "<strong>Bus:</strong> All devices share one cable. Cheap, but entire network fails if the cable breaks.",
            "<strong>Ring:</strong> Devices in a circle. One break = network down (unless dual-ring).",
            "<strong>Mesh:</strong> Every device connects to every other. Maximum redundancy. Formula: n(n–1)/2 connections.",
            "<strong>Full Mesh vs Partial Mesh:</strong> Full = complete redundancy (expensive). Partial = balance of cost and redundancy.",
            "<strong>Hybrid:</strong> Mix of topologies. Most real networks are hybrid (star in office, mesh between sites)."
          ]},
          { title: "Data Center Architectures", body: "", points: [
            "<strong>Three-Tier:</strong> Core → Distribution → Access. Traditional enterprise model.",
            "<strong>Spine-Leaf:</strong> Modern data center. Every leaf connects to every spine. Consistent low latency. 2-hop max.",
            "<strong>Collapsed Core:</strong> Core and distribution merged. Smaller organizations."
          ]},
          { title: "Network Types by Scope", body: "", points: [
            "<strong>PAN:</strong> ~10m — Personal Area Network (Bluetooth, USB)",
            "<strong>LAN:</strong> Building/floor — Local Area Network",
            "<strong>CAN:</strong> Campus Area Network — multiple buildings",
            "<strong>MAN:</strong> Metropolitan — city-wide",
            "<strong>WAN:</strong> Wide — country/global",
            "<strong>WLAN:</strong> Wireless LAN",
            "<strong>VPN:</strong> Virtual Private Network — encrypted tunnel over public network"
          ]}
        ],
        cheatsheet: {
          title: "Topologies & Network Types",
          headers: ["Type", "Key Feature", "Weakness"],
          rows: [
            ["Star", "Central hub/switch", "Single point of failure"],
            ["Bus", "Shared cable", "Full failure if cable breaks"],
            ["Ring", "Circular path", "One break = network down"],
            ["Full Mesh", "n(n-1)/2 links", "Expensive, complex"],
            ["Spine-Leaf", "2-tier DC, low latency", "More hardware"],
            ["PAN", "~10m personal", "Very short range"],
            ["LAN", "Building", "Limited scope"],
            ["MAN", "City-wide", "Higher cost"],
            ["WAN", "Global", "Latency, cost"]
          ]
        },
        questions: [
          { q: "A company has 6 routers in its WAN. They want FULL mesh redundancy. How many links are required?", opts: ["A. 12", "B. 15", "C. 18", "D. 30"], ans: 1, exp: "Full mesh formula: <strong>n(n–1)/2</strong> = 6(6–1)/2 = 6×5/2 = <strong>15 links</strong>. Every device must connect to every other device. With 6 routers, each has 5 connections, but each link is shared — so divide by 2." },
          { q: "A modern hyperscale data center needs consistent, predictable low latency between servers with no bottlenecks. Which architecture is BEST suited?", opts: ["A. Three-Tier (Core/Distribution/Access)", "B. Bus topology", "C. Spine-Leaf", "D. Ring topology"], ans: 2, exp: "<strong>Spine-Leaf architecture</strong> is designed for modern data centers. Every leaf switch connects to every spine switch — ensuring any server-to-server path is exactly 2 hops. This provides consistent latency and eliminates bottlenecks common in three-tier designs." },
          { q: "A university connects multiple buildings across its grounds, all owned by the same organization. Which network type best describes this?", opts: ["A. WAN", "B. MAN", "C. CAN", "D. PAN"], ans: 2, exp: "A <strong>CAN (Campus Area Network)</strong> covers multiple buildings within a single campus or geographic area owned by one organization. WAN covers cities/countries. MAN is city-wide across different organizations. PAN is personal range (~10m)." },
          { q: "Which topology provides the HIGHEST fault tolerance but requires the MOST cabling?", opts: ["A. Star", "B. Ring", "C. Bus", "D. Full Mesh"], ans: 3, exp: "<strong>Full Mesh</strong> provides maximum fault tolerance because every device has a direct path to every other device. No single link failure disrupts connectivity. However, it requires n(n–1)/2 connections, making it the most expensive and complex topology." }
        ]
      }
    ]
  },
  {
    id: 2, name: "Network Implementation", weight: "HIGHEST — Most Dangerous",
    color: "#f85149", bg: "#3d1f1f",
    objectives: [
      {
        id: "2.1", name: "Routing Technologies", fails: 28, priority: "red",
        desc: "The #1 exam killer. Routing protocols, AD values, convergence, BGP fundamentals.",
        concepts: [
          { title: "How Routing Works", body: "A router examines the destination IP of every incoming packet and uses its routing table to decide where to forward it. If multiple paths exist, Administrative Distance and metric determine the winner.", points: [] },
          { title: "Routing Protocol Types", body: "", points: [
            "<strong>Distance Vector (RIP):</strong> Shares routing table with neighbors. Counts hops. Simple but slow convergence.",
            "<strong>Link-State (OSPF):</strong> Builds a complete map of the network. Calculates shortest path using Dijkstra. Fast convergence.",
            "<strong>Advanced Distance Vector (EIGRP):</strong> Cisco's hybrid. Uses DUAL algorithm for fastest convergence. Treats bandwidth and delay.",
            "<strong>Path Vector (BGP):</strong> Used on the Internet between Autonomous Systems. Shares full path info to prevent loops."
          ]},
          { title: "Administrative Distance (AD)", body: "When a router learns a route from multiple sources, it picks the one with the LOWEST AD. Think of AD as trustworthiness — lower = more trusted.", points: [
            "<strong>Directly Connected: AD 0</strong> — most trusted, always used",
            "<strong>Static Route: AD 1</strong>",
            "<strong>eBGP: AD 20</strong>",
            "<strong>EIGRP: AD 90</strong>",
            "<strong>OSPF: AD 110</strong>",
            "<strong>RIP: AD 120</strong>",
            "<strong>iBGP: AD 200</strong> — least trusted dynamic protocol"
          ]},
          { title: "OSPF Deep Dive", body: "", points: [
            "<strong>Area 0:</strong> Backbone area. ALL other areas must connect to Area 0.",
            "<strong>Cost metric:</strong> 10⁸ / bandwidth. Lower cost = preferred path.",
            "<strong>LSA flooding:</strong> Routers share Link State Advertisements to build complete topology map.",
            "<strong>DR/BDR:</strong> Designated Router/Backup DR elected on multi-access networks to reduce flooding."
          ]},
          { title: "BGP Essentials", body: "", points: [
            "<strong>eBGP:</strong> External BGP — between different Autonomous Systems (AS). AD 20.",
            "<strong>iBGP:</strong> Internal BGP — within the same AS. AD 200.",
            "<strong>Used by:</strong> ISPs and large enterprises for internet routing.",
            "<strong>Path attributes:</strong> AS-PATH, MED, LOCAL-PREF determine best path."
          ]}
        ],
        cheatsheet: {
          title: "Routing Protocols",
          headers: ["Protocol", "Type", "AD", "Metric", "Best For"],
          rows: [
            ["Direct", "N/A", "0", "N/A", "Most trusted"],
            ["Static", "Manual", "1", "—", "Small nets"],
            ["eBGP", "Path Vector", "20", "AS-PATH", "Internet/ISP"],
            ["EIGRP", "Hybrid DV", "90", "Bandwidth+Delay", "Cisco enterprise"],
            ["OSPF", "Link-State", "110", "Cost (BW)", "Large enterprise"],
            ["RIP", "Distance Vector", "120", "Hop count", "Small/legacy"],
            ["iBGP", "Path Vector", "200", "AS-PATH", "Within AS"]
          ]
        },
        questions: [
          { q: "A router learns a route to 192.168.10.0/24 from both OSPF and RIP. Which route will be installed in the routing table?", opts: ["A. RIP — it's simpler", "B. OSPF — lower Administrative Distance (110 vs 120)", "C. Both routes are installed", "D. The one with fewer hops"], ans: 1, exp: "<strong>OSPF wins</strong> because its Administrative Distance (110) is lower than RIP's (120). A lower AD means higher trustworthiness. The router installs only the OSPF route. AD is always compared first, before metrics. Metrics are only compared between routes from the same protocol." },
          { q: "Which routing protocol uses the DUAL algorithm and is known for the fastest convergence?", opts: ["A. OSPF", "B. BGP", "C. EIGRP", "D. RIP"], ans: 2, exp: "<strong>EIGRP</strong> uses the Diffusing Update Algorithm (DUAL) which pre-calculates backup paths (feasible successors). When a path fails, EIGRP can instantly switch to the backup without recalculating — giving it the fastest convergence of any IGP." },
          { q: "An ISP needs to exchange routing information with another ISP across the internet. Which protocol is used?", opts: ["A. OSPF — it's the most scalable IGP", "B. EIGRP — fastest convergence", "C. BGP — designed for inter-AS routing", "D. RIP — simplest to configure"], ans: 2, exp: "<strong>BGP (Border Gateway Protocol)</strong> is the internet's routing protocol. It's an EGP (Exterior Gateway Protocol) that routes between Autonomous Systems. ISPs use eBGP to exchange routing information. OSPF and EIGRP are IGPs (Interior) — they operate within a single AS." },
          { q: "What is the OSPF cost for an interface with a bandwidth of 100 Mbps?", opts: ["A. 1", "B. 10", "C. 100", "D. 1000"], ans: 0, exp: "OSPF cost = <strong>10⁸ / bandwidth</strong> = 100,000,000 / 100,000,000 = <strong>1</strong>. For a 10 Mbps link: 10⁸/10,000,000 = 10. For 1 Mbps: cost = 100. Lower cost = preferred path. This makes OSPF bandwidth-aware unlike RIP which only counts hops." }
        ]
      },
      {
        id: "2.2", name: "Switching Technologies & Features", fails: 28, priority: "red",
        desc: "VLANs, trunking, STP/RSTP, and switch security. Tied for #1 killer.",
        concepts: [
          { title: "VLANs — Virtual LANs", body: "A VLAN logically segments a physical switch into multiple broadcast domains. Devices in different VLANs cannot communicate without a router or Layer 3 switch.", points: [
            "<strong>Default VLAN 1:</strong> All switch ports start here — CHANGE THIS for security.",
            "<strong>Data VLAN:</strong> Regular user traffic.",
            "<strong>Voice VLAN:</strong> VoIP traffic — given QoS priority.",
            "<strong>Native VLAN:</strong> Untagged traffic on a trunk. Default is VLAN 1 — CHANGE THIS (VLAN hopping risk).",
            "<strong>Management VLAN:</strong> Switch administration traffic.",
            "<strong>VLAN IDs:</strong> 1–1005 normal range, 1006–4094 extended range."
          ]},
          { title: "Trunking", body: "A trunk link carries multiple VLANs between switches. Each frame is tagged with its VLAN ID using 802.1Q.", points: [
            "<strong>802.1Q:</strong> Industry standard. Inserts a 4-byte tag into the Ethernet frame.",
            "<strong>ISL:</strong> Cisco proprietary (30-byte encapsulation). Obsolete.",
            "<strong>Native VLAN:</strong> The one VLAN that travels UNTAGGED on a trunk. Must match on both ends."
          ]},
          { title: "STP — Spanning Tree Protocol", body: "Switches provide redundancy but redundant paths create loops. A broadcast storm occurs when frames loop endlessly. STP prevents this by blocking redundant ports.", points: [
            "<strong>Root Bridge:</strong> Elected by lowest Bridge ID (Priority + MAC address). Default priority = 32768.",
            "<strong>Port States:</strong> Blocking → Listening → Learning → Forwarding (or Disabled).",
            "<strong>STP:</strong> 30–50 second convergence. Original 802.1D.",
            "<strong>RSTP (802.1w):</strong> Rapid STP. 1–2 second convergence. Use this.",
            "<strong>PVST+:</strong> Per-VLAN STP — Cisco. Separate STP instance per VLAN.",
            "<strong>MST:</strong> Multiple Spanning Tree — groups VLANs into instances."
          ]},
          { title: "Switch Security", body: "", points: [
            "<strong>Port Security:</strong> Limits number of MAC addresses per port. Prevents MAC flooding attacks.",
            "<strong>DHCP Snooping:</strong> Only trust DHCP replies from designated uplink ports. Prevents rogue DHCP servers.",
            "<strong>Dynamic ARP Inspection (DAI):</strong> Validates ARP packets to prevent ARP poisoning.",
            "<strong>802.1X:</strong> Port-based authentication — devices must authenticate before network access.",
            "<strong>BPDU Guard:</strong> Disables port if STP BPDU is received (protects against rogue switches)."
          ]}
        ],
        cheatsheet: {
          title: "Switching Quick Reference",
          headers: ["Feature", "Detail", "Note"],
          rows: [
            ["VLAN 1", "Default", "Change for security!"],
            ["Native VLAN", "Untagged on trunk", "Change from VLAN 1"],
            ["802.1Q", "Trunking standard", "4-byte tag"],
            ["STP", "30–50s converge", "802.1D original"],
            ["RSTP", "1–2s converge", "802.1w — use this"],
            ["PVST+", "Per-VLAN STP", "Cisco proprietary"],
            ["Root Bridge", "Lowest BID wins", "Priority + MAC"],
            ["Port Security", "Limit MACs/port", "MAC flood protection"],
            ["DHCP Snooping", "Trust uplinks only", "Stops rogue DHCP"],
            ["802.1X", "Port authentication", "Must auth to connect"],
            ["BPDU Guard", "No BPDUs on access", "Stops rogue switches"]
          ]
        },
        questions: [
          { q: "A network admin discovers an unauthorized DHCP server is handing out incorrect IP addresses to clients. Which switch feature prevents this?", opts: ["A. Port Security", "B. 802.1X", "C. DHCP Snooping", "D. BPDU Guard"], ans: 2, exp: "<strong>DHCP Snooping</strong> designates switch ports as trusted (uplinks to real DHCP servers) or untrusted (access ports). DHCP replies arriving on untrusted ports are dropped. This stops rogue DHCP servers from interfering with address assignment." },
          { q: "Two switches connected with a redundant link experience a broadcast storm. Which protocol was NOT enabled?", opts: ["A. VLAN", "B. STP/RSTP", "C. DHCP Snooping", "D. 802.1Q"], ans: 1, exp: "<strong>STP (Spanning Tree Protocol)</strong> prevents broadcast storms by blocking redundant paths between switches. Without STP, a frame enters an infinite loop on the redundant link, multiplying until the network collapses. RSTP is the modern, faster version." },
          { q: "An admin wants to isolate VoIP phones from workstations on the same physical switch without purchasing additional hardware. What is the solution?", opts: ["A. Add a second switch", "B. Use VLANs to create separate broadcast domains", "C. Configure port security", "D. Enable DHCP snooping"], ans: 1, exp: "<strong>VLANs</strong> allow one physical switch to be logically segmented into multiple isolated networks. VoIP phones go on the Voice VLAN (with QoS priority), workstations on the Data VLAN. They cannot communicate without a Layer 3 device routing between them." },
          { q: "The Root Bridge in STP is elected based on which criteria?", opts: ["A. Highest port count", "B. Fastest link speed", "C. Lowest Bridge ID (Priority + MAC)", "D. Most recently added switch"], ans: 2, exp: "The Root Bridge is elected by <strong>lowest Bridge ID</strong>. Bridge ID = Priority (default 32768) + MAC address. The switch with the lowest combined value wins. Admins can manually set a lower priority to control which switch becomes Root Bridge." }
        ]
      },
      {
        id: "2.3", name: "Wireless Technologies", fails: 27, priority: "red",
        desc: "Wi-Fi standards, frequencies, channels, security protocols, and enterprise wireless.",
        concepts: [
          { title: "Wi-Fi Standards", body: "", points: [
            "<strong>802.11n (Wi-Fi 4):</strong> 2.4/5 GHz dual-band, up to 600 Mbps, MIMO introduced.",
            "<strong>802.11ac (Wi-Fi 5):</strong> 5 GHz only, up to 3.5 Gbps, MU-MIMO (multiple simultaneous users).",
            "<strong>802.11ax (Wi-Fi 6):</strong> 2.4/5 GHz, up to 9.6 Gbps, OFDMA, MU-MIMO — best efficiency.",
            "<strong>802.11ax (Wi-Fi 6E):</strong> Adds 6 GHz band — 59 channels, least interference.",
            "<strong>Channel width:</strong> Wider channel = more throughput but more interference."
          ]},
          { title: "Frequency Bands", body: "", points: [
            "<strong>2.4 GHz:</strong> Better range, penetrates walls better. Only 3 non-overlapping channels: 1, 6, 11. HIGH interference (microwaves, Bluetooth).",
            "<strong>5 GHz:</strong> More channels (~23 non-overlapping), less interference, shorter range.",
            "<strong>6 GHz:</strong> Wi-Fi 6E/7 only. Up to 59 non-overlapping channels. Least interference."
          ]},
          { title: "Wireless Security Protocols", body: "", points: [
            "<strong>WEP:</strong> Broken — RC4 with static keys. Never use.",
            "<strong>WPA:</strong> Deprecated — TKIP encryption. Still vulnerable.",
            "<strong>WPA2:</strong> Current minimum. Uses AES/CCMP. Two modes: Personal (PSK), Enterprise (802.1X).",
            "<strong>WPA3:</strong> Best. Uses SAE (Simultaneous Authentication of Equals) instead of PSK. Protects against offline dictionary attacks. Forward secrecy.",
            "<strong>WPA3 Enterprise:</strong> 192-bit encryption suite."
          ]},
          { title: "Enterprise Wireless Concepts", body: "", points: [
            "<strong>SSID:</strong> Network name. Can be hidden but not secure.",
            "<strong>BSS:</strong> Basic Service Set — single AP + clients.",
            "<strong>ESS:</strong> Extended Service Set — multiple APs with same SSID for roaming.",
            "<strong>WLC:</strong> Wireless LAN Controller — centrally manages multiple APs.",
            "<strong>LWAP:</strong> Lightweight AP — controlled by WLC, no local intelligence.",
            "<strong>Fat AP:</strong> Standalone AP — all intelligence on-device."
          ]}
        ],
        cheatsheet: {
          title: "Wireless Quick Reference",
          headers: ["Standard", "Band", "Max Speed", "Key Feature"],
          rows: [
            ["802.11n (Wi-Fi 4)", "2.4/5 GHz", "600 Mbps", "MIMO"],
            ["802.11ac (Wi-Fi 5)", "5 GHz", "3.5 Gbps", "MU-MIMO"],
            ["802.11ax (Wi-Fi 6)", "2.4/5 GHz", "9.6 Gbps", "OFDMA+MU-MIMO"],
            ["802.11ax (Wi-Fi 6E)", "2.4/5/6 GHz", "9.6 Gbps", "59 ch at 6GHz"],
            ["WEP", "—", "—", "❌ Broken"],
            ["WPA", "—", "—", "❌ Deprecated"],
            ["WPA2", "—", "—", "AES/CCMP ✅ Min"],
            ["WPA3", "—", "—", "SAE ✅ Best"]
          ]
        },
        questions: [
          { q: "A user complains that the wireless signal in the conference room is weak but speed is fast when close to the AP. Which frequency band is most likely in use?", opts: ["A. 2.4 GHz — better range but they have weak signal", "B. 5 GHz — shorter range explains the distance issue", "C. 6 GHz — new band, very short range", "D. Cannot determine without more info"], ans: 1, exp: "<strong>5 GHz</strong> offers higher speed but shorter range and less wall penetration compared to 2.4 GHz. If the user has fast speeds close to the AP but weak signal at distance, 5 GHz is the likely culprit. The solution would be to add a closer AP or switch to 2.4 GHz for that coverage area." },
          { q: "A hospital needs to deploy wireless in a high-density environment with 200+ devices per floor. Which Wi-Fi standard and feature is MOST important?", opts: ["A. 802.11n — most compatible", "B. 802.11ac with MU-MIMO", "C. 802.11ax with OFDMA for high-density", "D. 802.11g — most stable"], ans: 2, exp: "<strong>802.11ax (Wi-Fi 6)</strong> with <strong>OFDMA (Orthogonal Frequency Division Multiple Access)</strong> is designed specifically for high-density environments. OFDMA splits channels into sub-channels allowing many devices to communicate simultaneously without waiting. 802.11ac is good but 802.11ax is superior for dense deployments." },
          { q: "Which wireless security protocol should NEVER be used due to proven cryptographic vulnerabilities?", opts: ["A. WPA2 Personal", "B. WPA3 Enterprise", "C. WEP", "D. WPA2 Enterprise"], ans: 2, exp: "<strong>WEP (Wired Equivalent Privacy)</strong> was cracked in minutes using tools available since the early 2000s. Its RC4 implementation with static keys is fundamentally broken. It must never be used. WPA2 with AES is the current minimum acceptable standard; WPA3 is preferred." },
          { q: "A company deploys 50 wireless APs across a large office building with centralized management, roaming, and consistent policy enforcement. Which component is essential?", opts: ["A. Fat APs — each manages itself", "B. Wireless LAN Controller (WLC)", "C. One SSID broadcast from all APs independently", "D. Separate SSIDs per floor"], ans: 1, exp: "A <strong>Wireless LAN Controller (WLC)</strong> is required for enterprise deployments with many APs. It provides centralized configuration, roaming support (clients move between APs without reconnecting), consistent security policy, and RF management. Lightweight APs (LWAPs) connect to the WLC and have no local intelligence." }
        ]
      }
    ]
  },
  {
    id: 3, name: "Network Operations", weight: "High",
    color: "#f0883e", bg: "#2d1f0d",
    objectives: [
      {
        id: "3.2", name: "Network Monitoring Technologies", fails: 24, priority: "red",
        desc: "SNMP, NetFlow, Syslog — the monitoring trio. Heavily scenario-tested.",
        concepts: [
          { title: "SNMP — Simple Network Management Protocol", body: "SNMP is used to poll and monitor the health of network devices (routers, switches, servers).", points: [
            "<strong>Agent:</strong> Software on monitored device. Port 161.",
            "<strong>Manager (NMS):</strong> Central monitoring server. Receives data.",
            "<strong>MIB:</strong> Management Information Base — database of what can be monitored.",
            "<strong>OID:</strong> Object Identifier — unique ID for each monitored metric.",
            "<strong>Trap:</strong> Device-initiated alert sent to manager without polling. Port 162.",
            "<strong>SNMPv1/v2:</strong> No encryption — community strings in plaintext. ❌",
            "<strong>SNMPv3:</strong> Authentication + encryption. ✅ Always prefer."
          ]},
          { title: "NetFlow", body: "NetFlow analyzes traffic flow patterns. It tells you WHO is using bandwidth, where traffic goes, and how much.", points: [
            "<strong>Captures:</strong> Source/destination IP, ports, protocol, byte count, packet count.",
            "<strong>Use cases:</strong> Capacity planning, anomaly detection, billing, QoS.",
            "<strong>Question answered:</strong> 'Who is consuming bandwidth?'",
            "<strong>Exporter:</strong> Router/switch that sends flow data.",
            "<strong>Collector:</strong> Server that receives and analyzes NetFlow data."
          ]},
          { title: "Syslog", body: "Syslog forwards event log messages from devices to a central log server.", points: [
            "<strong>Port:</strong> 514 UDP.",
            "<strong>Severity levels:</strong> 0=Emergency, 1=Alert, 2=Critical, 3=Error, 4=Warning, 5=Notice, 6=Info, 7=Debug.",
            "<strong>Use cases:</strong> Firewall rule changes, login failures, interface state changes.",
            "<strong>Question answered:</strong> 'What happened and when?'",
            "<strong>SIEM:</strong> Security Information and Event Management — aggregates and correlates syslog from many sources."
          ]}
        ],
        cheatsheet: {
          title: "Monitoring Protocol Comparison",
          headers: ["Protocol", "Port", "Purpose", "Answers"],
          rows: [
            ["SNMP (agent)", "161 UDP", "Device health polling", "Is CPU/RAM high?"],
            ["SNMP (trap)", "162 UDP", "Real-time device alerts", "Something just failed"],
            ["NetFlow", "Varies", "Traffic flow analysis", "Who uses bandwidth?"],
            ["Syslog", "514 UDP", "Event/log forwarding", "What happened?"]
          ]
        },
        questions: [
          { q: "A network team needs to identify which user is consuming 80% of the internet bandwidth. Which tool provides this information?", opts: ["A. SNMP — monitors device CPU and memory", "B. Syslog — captures event messages", "C. NetFlow — analyzes traffic flows with source/dest data", "D. Ping — tests connectivity"], ans: 2, exp: "<strong>NetFlow</strong> captures source/destination IP, ports, and byte counts for every traffic flow. It can identify exactly which host or application is consuming bandwidth. SNMP monitors device health (CPU, RAM) not traffic sources. Syslog captures events, not bandwidth usage." },
          { q: "An admin configures SNMPv2 community strings. A security auditor flags this. Why is SNMPv2 a security risk?", opts: ["A. It uses too much bandwidth", "B. Community strings are transmitted in cleartext", "C. It cannot monitor routers", "D. It generates too many traps"], ans: 1, exp: "<strong>SNMPv1 and v2 transmit community strings in cleartext</strong>. Community strings function as passwords — if captured via packet sniffing, an attacker gains read (or write) access to device SNMP data. SNMPv3 adds authentication (MD5/SHA) and encryption (AES/DES) to protect community strings." },
          { q: "A network device sends an alert to the SNMP manager WITHOUT being polled. What is this called?", opts: ["A. GET request", "B. SET request", "C. SNMP Trap", "D. Inform"], ans: 2, exp: "An <strong>SNMP Trap</strong> is a spontaneous, device-initiated message sent to the SNMP manager to report an event (interface down, temperature threshold exceeded). It uses port 162. Normal SNMP polling (GET requests) uses port 161 — the manager polls the agent on a schedule." },
          { q: "A firewall rule was changed last night and now users can't access a key server. Which system would show the exact time and rule that was modified?", opts: ["A. NetFlow", "B. SNMP", "C. Syslog", "D. ICMP"], ans: 2, exp: "<strong>Syslog</strong> captures and centralizes event logs from network devices. Firewall rule changes generate syslog messages with timestamps, user info, and the change made. This is the audit trail for 'what happened and when.' NetFlow shows traffic patterns; SNMP shows device health." }
        ]
      },
      {
        id: "3.4", name: "IPv4 & IPv6 Network Services", fails: 14, priority: "orange",
        desc: "DHCP, DNS, and IPv6 addressing — often tested via scenarios.",
        concepts: [
          { title: "DHCP — Dynamic Host Configuration Protocol", body: "DHCP automatically assigns IP configuration to devices.", points: [
            "<strong>DORA process:</strong> Discover → Offer → Request → Acknowledge.",
            "<strong>Ports:</strong> Server = 67, Client = 68. Both UDP.",
            "<strong>Provides:</strong> IP address, subnet mask, default gateway, DNS server.",
            "<strong>Lease time:</strong> How long the IP assignment is valid.",
            "<strong>Reservation:</strong> Bind a specific MAC to a specific IP.",
            "<strong>Scope:</strong> The pool of IP addresses available to assign.",
            "<strong>DHCP Relay Agent:</strong> Forwards DHCP requests across routers (ip helper-address)."
          ]},
          { title: "DNS — Domain Name System", body: "DNS translates human-readable names to IP addresses.", points: [
            "<strong>Port 53:</strong> UDP for queries, TCP for zone transfers.",
            "<strong>A record:</strong> Hostname → IPv4 address.",
            "<strong>AAAA record:</strong> Hostname → IPv6 address.",
            "<strong>MX record:</strong> Mail server for domain.",
            "<strong>CNAME:</strong> Alias — one name points to another name.",
            "<strong>PTR record:</strong> IP → hostname (reverse lookup).",
            "<strong>SOA:</strong> Start of Authority — primary DNS server info.",
            "<strong>NS record:</strong> Name server for zone."
          ]},
          { title: "IPv6 Essentials", body: "IPv6 uses 128-bit addresses written in hex. No NAT needed — every device gets a global address.", points: [
            "<strong>Global Unicast:</strong> 2000::/3 — public, routable (like IPv4 public).",
            "<strong>Unique Local:</strong> FC00::/7 — private, not routed (like IPv4 private).",
            "<strong>Link Local:</strong> FE80::/10 — auto-configured, same link only.",
            "<strong>Loopback:</strong> ::1 — equivalent to 127.0.0.1.",
            "<strong>Multicast:</strong> FF00::/8 — one-to-many.",
            "<strong>EUI-64:</strong> Auto-generate interface ID from MAC address.",
            "<strong>SLAAC:</strong> Stateless Address Autoconfiguration — no DHCP needed."
          ]}
        ],
        cheatsheet: {
          title: "DHCP / DNS / IPv6",
          headers: ["Item", "Detail", "Note"],
          rows: [
            ["DHCP DORA", "Discover→Offer→Request→ACK", "UDP 67/68"],
            ["DHCP Relay", "ip helper-address", "Cross-router DHCP"],
            ["DNS Port", "53", "UDP queries, TCP zone xfer"],
            ["A Record", "Name → IPv4", "Most common"],
            ["AAAA Record", "Name → IPv6", "IPv6 resolution"],
            ["MX Record", "Mail server", "Email routing"],
            ["CNAME", "Alias → name", "Not → IP directly"],
            ["PTR", "IP → Name", "Reverse lookup"],
            ["Global Unicast", "2000::/3", "IPv6 public"],
            ["Unique Local", "FC00::/7", "IPv6 private"],
            ["Link Local", "FE80::/10", "Same link only"],
            ["Loopback IPv6", "::1", "Like 127.0.0.1"]
          ]
        },
        questions: [
          { q: "A client sends a broadcast to find a DHCP server. This is the first step in DHCP. What is it called?", opts: ["A. DHCP Offer", "B. DHCP Acknowledge", "C. DHCP Discover", "D. DHCP Request"], ans: 2, exp: "The DHCP process is <strong>DORA</strong>: (1) <strong>Discover</strong> — client broadcasts looking for a DHCP server; (2) Offer — server proposes an IP; (3) Request — client accepts the offer; (4) Acknowledge — server confirms. The initial broadcast is always Discover." },
          { q: "A mail server needs a DNS record so that emails sent to @company.com are delivered correctly. Which record type is needed?", opts: ["A. A record", "B. AAAA record", "C. MX record", "D. CNAME record"], ans: 2, exp: "An <strong>MX (Mail Exchange) record</strong> specifies which server handles email for a domain. When someone sends email to user@company.com, their email server queries DNS for the MX record to find the mail server. An A record maps a name to IPv4; CNAME is an alias." },
          { q: "A device auto-configures an IPv6 address starting with FE80. What type of address is this?", opts: ["A. Global Unicast — publicly routable", "B. Unique Local — private routable", "C. Link-Local — same segment only", "D. Multicast — one to many"], ans: 2, exp: "Addresses beginning with <strong>FE80::/10 are Link-Local</strong>. They're automatically assigned by every IPv6-capable device and are only valid on the local network segment. They cannot be routed across routers. They're used for neighbor discovery and local communication." }
        ]
      }
    ]
  },
  {
    id: 4, name: "Network Security", weight: "Moderate-High",
    color: "#e3b341", bg: "#2d2a0d",
    objectives: [
      {
        id: "4.1", name: "Basic Network Security Concepts", fails: 10, priority: "yellow",
        desc: "Security principles and foundational concepts — often in scenario context.",
        concepts: [
          { title: "Core Security Principles", body: "", points: [
            "<strong>CIA Triad:</strong> Confidentiality (only authorized access), Integrity (data unchanged), Availability (accessible when needed).",
            "<strong>Least Privilege:</strong> Grant minimum permissions needed for the job — nothing more.",
            "<strong>Need to Know:</strong> Access only to information required for current task.",
            "<strong>Separation of Duties:</strong> Multiple people required for critical tasks — prevents fraud.",
            "<strong>Defense in Depth:</strong> Multiple overlapping security layers — no single point of failure.",
            "<strong>Zero Trust:</strong> Never trust, always verify. Verify every user/device regardless of location."
          ]},
          { title: "AAA Framework", body: "Authentication, Authorization, Accounting — the framework for access control.", points: [
            "<strong>Authentication:</strong> Who are you? (password, certificate, MFA)",
            "<strong>Authorization:</strong> What can you do? (permissions, ACLs)",
            "<strong>Accounting:</strong> What did you do? (logs, audit trail)",
            "<strong>RADIUS:</strong> Common AAA protocol for network access. Port 1812/1813.",
            "<strong>TACACS+:</strong> Cisco AAA protocol. Encrypts entire payload."
          ]}
        ],
        cheatsheet: {
          title: "Security Principles",
          headers: ["Principle", "Meaning", "Example"],
          rows: [
            ["Least Privilege", "Min access needed", "Read-only for viewers"],
            ["Need to Know", "Access = job requirement", "HR can't see Finance"],
            ["Separation of Duties", "Multi-person critical tasks", "2 people to wire transfer"],
            ["Defense in Depth", "Layered security", "FW + IPS + AV + DLP"],
            ["Zero Trust", "Always verify", "VPN + MFA + device check"],
            ["CIA — Confidentiality", "Only auth access", "Encryption"],
            ["CIA — Integrity", "Data unchanged", "Hashing"],
            ["CIA — Availability", "Always accessible", "Redundancy/backups"]
          ]
        },
        questions: [
          { q: "An accountant should only be able to view financial reports, not modify them. Which security principle dictates this?", opts: ["A. Separation of Duties", "B. Least Privilege", "C. Defense in Depth", "D. Zero Trust"], ans: 1, exp: "<strong>Least Privilege</strong> means granting users only the minimum access needed to perform their job. The accountant needs to read reports — not write them — so read-only access is appropriate. Giving more access than needed violates this principle and increases risk." },
          { q: "A company requires two employees to jointly approve any wire transfer over $50,000. Which security principle does this implement?", opts: ["A. Least Privilege", "B. Need to Know", "C. Separation of Duties", "D. Defense in Depth"], ans: 2, exp: "<strong>Separation of Duties</strong> requires that critical or high-risk actions require multiple people. No single person should have end-to-end control of a sensitive process. This prevents fraud, errors, and insider threats by distributing responsibility." },
          { q: "Which component of the AAA framework answers the question 'What did this user do on the network?'", opts: ["A. Authentication", "B. Authorization", "C. Accounting", "D. Access Control"], ans: 2, exp: "<strong>Accounting</strong> tracks and logs all user activity — what was accessed, when, for how long. This creates the audit trail. Authentication = identity verification. Authorization = permission level. Accounting = activity logging." }
        ]
      },
      {
        id: "4.3", name: "Security Features, Defense & Solutions", fails: 15, priority: "orange",
        desc: "Scenario-heavy objective — matching threats to the correct countermeasure.",
        concepts: [
          { title: "Firewall Types", body: "", points: [
            "<strong>Packet Filtering:</strong> Stateless. Checks IP/port/protocol headers only.",
            "<strong>Stateful Inspection:</strong> Tracks connection state. Knows if packet belongs to established session.",
            "<strong>NGFW (Next-Gen):</strong> Deep Packet Inspection, application awareness, IPS, SSL inspection.",
            "<strong>WAF:</strong> Layer 7, HTTP/S specific. Stops SQLi, XSS, CSRF."
          ]},
          { title: "IDS vs IPS", body: "", points: [
            "<strong>IDS:</strong> Passive — detects and ALERTS. Out of band. Cannot block.",
            "<strong>IPS:</strong> Inline — detects and BLOCKS. In the traffic path.",
            "<strong>Host-based (HIDS/HIPS):</strong> Runs on end device.",
            "<strong>Network-based (NIDS/NIPS):</strong> Monitors network segment."
          ]},
          { title: "Access Control", body: "", points: [
            "<strong>ACL:</strong> Access Control List — rules permitting/denying traffic based on IP/port.",
            "<strong>802.1X:</strong> Port-based NAC — devices must authenticate before VLAN assignment.",
            "<strong>NAC:</strong> Network Access Control — checks device health/compliance before granting access.",
            "<strong>Honeypot:</strong> Decoy system that attracts attackers — monitors their techniques.",
            "<strong>DMZ:</strong> Demilitarized Zone — isolated network for public-facing servers."
          ]}
        ],
        cheatsheet: {
          title: "Threat → Solution Mapping",
          headers: ["Threat/Need", "Solution", "Why"],
          rows: [
            ["SQL injection on web app", "WAF", "Layer 7 web-specific filtering"],
            ["Unauthorized devices", "802.1X / NAC", "Auth before network access"],
            ["Block specific IPs", "ACL", "IP/port rule-based filtering"],
            ["Real-time attack blocking", "IPS", "Inline, blocks automatically"],
            ["Detect attacks (no block)", "IDS", "Out-of-band, alert only"],
            ["Isolate public servers", "DMZ", "Separate from internal LAN"],
            ["Study attacker methods", "Honeypot", "Decoy, logs attacker behavior"],
            ["App-aware deep inspection", "NGFW", "DPI + application intelligence"]
          ]
        },
        questions: [
          { q: "SCENARIO: A web application is receiving attacks through form fields containing SQL commands. Users are being redirected and data is being extracted. Which device SPECIFICALLY addresses this threat?", opts: ["A. IPS — blocks network-layer attacks", "B. Stateful Firewall — tracks connections", "C. WAF — inspects HTTP application layer", "D. ACL — filters by IP address"], ans: 2, exp: "A <strong>WAF (Web Application Firewall)</strong> operates at Layer 7 and understands HTTP/S. It can inspect form submissions, detect SQL injection patterns, and block malicious requests before they reach the web server. An IPS and firewall work at lower layers and lack HTTP application intelligence for this specific attack." },
          { q: "SCENARIO: A security analyst wants to observe attacker techniques without risking production systems. What should be deployed?", opts: ["A. IPS — it will block the attacks", "B. Honeypot — decoy system that logs attacker behavior", "C. DMZ — isolates the network", "D. NAC — controls device access"], ans: 1, exp: "A <strong>Honeypot</strong> is a decoy system designed to attract attackers. It appears to be a valuable target but is isolated and monitored. Security teams use it to study attack patterns, techniques, and tools without risk to real infrastructure. The honeypot is expected to be compromised — that's the point." },
          { q: "An employee connects a personal laptop to a corporate network jack. Before it gets an IP, the switch demands credentials. What feature is configured?", opts: ["A. DHCP Snooping", "B. Port Security", "C. 802.1X", "D. ACL"], ans: 2, exp: "<strong>802.1X</strong> is port-based Network Access Control. When a device connects to a switch port, it must authenticate (via RADIUS) before any traffic is allowed. Unauthenticated devices can be placed in a guest VLAN or denied entirely. This prevents unauthorized devices from accessing the network." }
        ]
      }
    ]
  },
  {
    id: 5, name: "Network Troubleshooting", weight: "Consistent",
    color: "#3fb950", bg: "#0d2d1f",
    objectives: [
      {
        id: "5.1", name: "Troubleshooting Methodology", fails: 6, priority: "green",
        desc: "CompTIA's 7-step methodology. Must know the exact order.",
        concepts: [
          { title: "CompTIA's 7-Step Process", body: "Always follow this order. Exam questions will test if you know which step comes first.", points: [
            "<strong>Step 1 — Identify the problem:</strong> Gather information, question users, check error messages, replicate if possible.",
            "<strong>Step 2 — Establish a theory of probable cause:</strong> Consider the obvious first (OSI bottom-up or top-down).",
            "<strong>Step 3 — Test the theory:</strong> Confirm or disprove. If disproven, form new theory.",
            "<strong>Step 4 — Establish a plan of action:</strong> Plan the fix with minimal disruption.",
            "<strong>Step 5 — Implement the solution:</strong> Apply the fix. Escalate if needed.",
            "<strong>Step 6 — Verify full functionality:</strong> Test everything — not just the reported issue.",
            "<strong>Step 7 — Document findings:</strong> Record cause, solution, and lessons learned."
          ]},
          { title: "OSI Troubleshooting Approach", body: "Start at Layer 1 and work up. Most problems are physical.", points: [
            "<strong>Layer 1 checks:</strong> Cable connected? Link light on? Interface up?",
            "<strong>Layer 2 checks:</strong> MAC in ARP table? VLAN correct? Duplex mismatch?",
            "<strong>Layer 3 checks:</strong> Correct IP? Subnet mask? Default gateway reachable?",
            "<strong>Layer 4–7:</strong> Port blocked? Service running? DNS resolving?"
          ]}
        ],
        cheatsheet: {
          title: "7-Step Troubleshooting",
          headers: ["Step", "Action"],
          rows: [
            ["1", "Identify the problem"],
            ["2", "Establish a theory of probable cause"],
            ["3", "Test the theory"],
            ["4", "Establish a plan of action"],
            ["5", "Implement the solution"],
            ["6", "Verify full functionality"],
            ["7", "Document findings"]
          ]
        },
        questions: [
          { q: "After fixing a user's connectivity issue, the technician restores internet access. What is the NEXT step according to CompTIA's methodology?", opts: ["A. Document the findings", "B. Establish a new theory", "C. Verify full system functionality", "D. Identify the problem"], ans: 2, exp: "After implementing the solution (Step 5), the next step is <strong>Verify full functionality</strong> (Step 6) — confirm that not only is the reported issue fixed, but that no other systems were inadvertently affected. Only after verification do you document (Step 7)." },
          { q: "A user reports no network connectivity. The technician checks IP config and it looks correct. What layer should be checked FIRST according to OSI bottom-up?", opts: ["A. Application layer — check browser", "B. Network layer — check routing", "C. Physical layer — check cable and link lights", "D. Transport layer — check port blocks"], ans: 2, exp: "The OSI bottom-up approach starts at <strong>Layer 1 (Physical)</strong>. Before anything else: Is the cable plugged in? Is there a link light? Is the port enabled on the switch? Most connectivity issues are physical. Starting higher wastes time if the cable is simply unplugged." }
        ]
      },
      {
        id: "5.2", name: "Troubleshooting Tools & Commands", fails: 5, priority: "green",
        desc: "CLI commands and tools — what each does and when to use it.",
        concepts: [
          { title: "Essential CLI Commands", body: "", points: [
            "<strong>ping:</strong> Tests Layer 3 (ICMP) connectivity. Basic reachability test.",
            "<strong>traceroute / tracert:</strong> Shows hop-by-hop path. Identifies where packets stop.",
            "<strong>ipconfig (Windows) / ifconfig (Linux):</strong> Displays IP configuration.",
            "<strong>nslookup / dig:</strong> Tests DNS resolution. Is the name resolving correctly?",
            "<strong>netstat:</strong> Shows active connections and listening ports.",
            "<strong>arp -a:</strong> Shows ARP table (IP to MAC mappings).",
            "<strong>route print / ip route:</strong> Shows routing table.",
            "<strong>pathping:</strong> Combines ping + traceroute. Shows latency and packet loss per hop."
          ]},
          { title: "Hardware Tools", body: "", points: [
            "<strong>Cable tester:</strong> Verifies cable continuity and wiring.",
            "<strong>Tone generator/probe:</strong> Traces cable runs through walls.",
            "<strong>OTDR:</strong> Optical Time Domain Reflectometer — locates breaks in fiber.",
            "<strong>Wi-Fi analyzer:</strong> Shows channels, signal strength, interference.",
            "<strong>Multimeter:</strong> Tests voltage, resistance, continuity.",
            "<strong>PoE tester:</strong> Verifies Power over Ethernet is being delivered."
          ]}
        ],
        cheatsheet: {
          title: "Commands Quick Reference",
          headers: ["Command", "Purpose", "Layer"],
          rows: [
            ["ping", "Test ICMP reachability", "L3"],
            ["traceroute/tracert", "Path to destination, hop by hop", "L3"],
            ["ipconfig/ifconfig", "Show IP configuration", "L3"],
            ["nslookup/dig", "Test DNS resolution", "L7"],
            ["netstat", "Active connections + ports", "L4"],
            ["arp -a", "IP → MAC table", "L2/3"],
            ["pathping", "Ping + trace combined", "L3"],
            ["route print", "Routing table", "L3"]
          ]
        },
        questions: [
          { q: "A user can reach websites by IP address but not by name (e.g., google.com). Which command diagnoses this?", opts: ["A. ping — test IP reachability", "B. traceroute — trace the path", "C. nslookup — test DNS resolution", "D. netstat — show open connections"], ans: 2, exp: "<strong>nslookup</strong> tests DNS name resolution. If a user can reach an IP directly but not a hostname, DNS is the problem. nslookup will show whether the DNS server responds and whether it resolves the name correctly. ping and traceroute work at IP layer; netstat shows connections." },
          { q: "A technician needs to find where on the network path packets are being dropped. Which command shows each hop?", opts: ["A. ping", "B. traceroute/tracert", "C. arp", "D. netstat"], ans: 1, exp: "<strong>traceroute (tracert on Windows)</strong> sends packets with incrementing TTL values, causing each router to respond. This reveals the full path and shows which hop stops responding — indicating where packets are dropped or filtered." }
        ]
      }
    ]
  }
];

// ============================================================
// STATE
// ============================================================
let state = {
  currentDomain: null,
  currentObj: null,
  activeTab: 'concepts',
  quiz: { questions: [], idx: 0, answered: false, score: 0, total: 0, done: false },
  globalAnswered: 0,
  globalCorrect: 0,
  objProgress: {}
};

// ============================================================
// INIT
// ============================================================
function init() {
  renderDomains();
}

function renderDomains() {
  const list = document.getElementById('domain-list');
  list.innerHTML = DOMAINS.map(d => {
    const totalQ = d.objectives.reduce((s, o) => s + o.questions.length, 0);
    const answered = d.objectives.reduce((s, o) => s + (state.objProgress[o.id]?.answered || 0), 0);
    const pct = totalQ > 0 ? Math.round(answered / totalQ * 100) : 0;
    const priorityClass = d.id === 1 ? 'danger-blue' : d.id === 2 ? 'danger-red' : d.id === 3 ? 'danger-orange' : d.id === 4 ? 'danger-yellow' : 'danger-green';
    return `<div class="domain-card" onclick="showDomain(${d.id})">
      <div class="domain-header">
        <div class="domain-badge ${priorityClass}">D${d.id}</div>
        <div class="domain-info">
          <div class="domain-name">${d.name}</div>
          <div class="domain-meta">${d.weight}</div>
        </div>
        <div class="domain-arrow">›</div>
      </div>
      <div class="domain-progress-bar"><div class="domain-progress-fill" style="width:${pct}%;background:${d.color}"></div></div>
    </div>`;
  }).join('');
  document.getElementById('home-answered').textContent = state.globalAnswered;
  document.getElementById('global-score').textContent = `${state.globalCorrect}/${state.globalAnswered}`;
}

function showDomain(id) {
  state.currentDomain = DOMAINS.find(d => d.id === id);
  document.getElementById('obj-domain-title').textContent = `Domain ${id}: ${state.currentDomain.name}`;
  document.getElementById('obj-domain-sub').textContent = state.currentDomain.weight;
  const list = document.getElementById('obj-list');
  list.innerHTML = state.currentDomain.objectives.map(o => {
    const pClass = o.priority === 'red' ? 'danger-red' : o.priority === 'orange' ? 'danger-orange' : o.priority === 'yellow' ? 'danger-yellow' : 'danger-green';
    const prog = state.objProgress[o.id];
    const pct = prog && o.questions.length > 0 ? Math.round(prog.answered / o.questions.length * 100) : 0;
    return `<div class="obj-card" onclick="showStudy('${o.id}')">
      <div class="obj-title">${o.id} — ${o.name}</div>
      <div class="obj-meta">
        <span class="fail-badge ${pClass}">${o.fails}× Failed</span>
        <span style="font-size:10px;color:#8b949e">${o.questions.length} questions</span>
        ${pct > 0 ? `<span style="font-size:10px;color:#3fb950">${pct}% done</span>` : ''}
      </div>
      <div class="obj-desc">${o.desc}</div>
    </div>`;
  }).join('');
  document.getElementById('home').style.display = 'none';
  document.getElementById('obj-view').style.display = 'block';
  document.getElementById('study-view').style.display = 'none';
}

function goHome() {
  document.getElementById('home').style.display = 'block';
  document.getElementById('obj-view').style.display = 'none';
  document.getElementById('study-view').style.display = 'none';
  renderDomains();
}

function goObjView() {
  document.getElementById('study-view').style.display = 'none';
  document.getElementById('obj-view').style.display = 'block';
  showDomain(state.currentDomain.id);
}

function showStudy(objId) {
  const obj = state.currentDomain.objectives.find(o => o.id === objId);
  state.currentObj = obj;
  document.getElementById('study-title').textContent = `${obj.id} — ${obj.name}`;
  document.getElementById('study-sub').textContent = `${obj.fails}× failed across 35 score reports`;
  renderConcepts(obj);
  renderCheatsheet(obj);
  initQuiz(obj);
  switchTab('concepts');
  document.getElementById('obj-view').style.display = 'none';
  document.getElementById('study-view').style.display = 'block';
}

// ============================================================
// CONCEPTS
// ============================================================
function renderConcepts(obj) {
  const panel = document.getElementById('panel-concepts');
  panel.innerHTML = obj.concepts.map(c => `
    <div class="concept-block">
      <h3>${c.title}</h3>
      ${c.body ? `<p>${c.body}</p>` : ''}
      ${c.points.length > 0 ? `<ul>${c.points.map(p => `<li>${p}</li>`).join('')}</ul>` : ''}
    </div>
  `).join('');
}

// ============================================================
// CHEAT SHEET
// ============================================================
function renderCheatsheet(obj) {
  const cs = obj.cheatsheet;
  const panel = document.getElementById('panel-cheatsheet');
  panel.innerHTML = `
    <div class="concept-block">
      <h3>📋 ${cs.title}</h3>
      <table class="cheat-table">
        <thead><tr>${cs.headers.map(h => `<th>${h}</th>`).join('')}</tr></thead>
        <tbody>${cs.rows.map(r => `<tr>${r.map(c => `<td>${c}</td>`).join('')}</tr>`).join('')}</tbody>
      </table>
    </div>`;
}

// ============================================================
// QUIZ
// ============================================================
function initQuiz(obj) {
  const shuffled = [...obj.questions].sort(() => Math.random() - 0.5);
  state.quiz = { questions: shuffled, idx: 0, answered: false, score: 0, total: shuffled.length, done: false };
  renderQuestion();
}

function renderQuestion() {
  const quiz = state.quiz;
  const panel = document.getElementById('panel-quiz');
  if (quiz.done) { renderResults(); return; }
  const q = quiz.questions[quiz.idx];
  panel.innerHTML = `
    <div class="q-counter">Question ${quiz.idx + 1} of ${quiz.total} · Score: ${quiz.score}/${quiz.idx}</div>
    <div class="q-text">${q.q}</div>
    <div class="options" id="options">
      ${q.opts.map((o, i) => `
        <button class="option-btn" id="opt-${i}" onclick="selectAnswer(${i})">
          <span class="option-letter">${String.fromCharCode(65+i)}.</span>
          <span>${o}</span>
        </button>`).join('')}
    </div>
    <div class="explain-box" id="explain"></div>
    <div class="btn-row" id="btn-row" style="display:none">
      <button class="btn-primary" onclick="nextQuestion()">Next →</button>
    </div>`;
}

function selectAnswer(idx) {
  if (state.quiz.answered) return;
  state.quiz.answered = true;
  const q = state.quiz.questions[state.quiz.idx];
  const correct = q.ans;
  const buttons = document.querySelectorAll('.option-btn');
  buttons.forEach((b, i) => {
    b.disabled = true;
    if (i === correct) b.classList.add('correct');
    else if (i === idx && idx !== correct) b.classList.add('wrong');
  });
  const isCorrect = idx === correct;
  if (isCorrect) state.quiz.score++;
  const exp = document.getElementById('explain');
  exp.style.display = 'block';
  exp.innerHTML = `
    <div class="result-line" style="color:${isCorrect ? '#3fb950' : '#f85149'}">${isCorrect ? '✅ Correct!' : '❌ Incorrect'}</div>
    <div class="explain-text">${q.exp}</div>`;
  document.getElementById('btn-row').style.display = 'flex';
}

function nextQuestion() {
  const quiz = state.quiz;
  quiz.idx++;
  quiz.answered = false;
  if (quiz.idx >= quiz.total) {
    quiz.done = true;
    // Update global stats
    const prev = state.objProgress[state.currentObj.id] || { answered: 0, correct: 0 };
    state.objProgress[state.currentObj.id] = { answered: quiz.total, correct: quiz.score };
    state.globalAnswered += quiz.total;
    state.globalCorrect += quiz.score;
    renderResults();
  } else {
    renderQuestion();
  }
}

function renderResults() {
  const quiz = state.quiz;
  const pct = Math.round(quiz.score / quiz.total * 100);
  const pass = pct >= 75;
  const panel = document.getElementById('panel-quiz');
  panel.innerHTML = `
    <div class="result-summary">
      <div class="result-score ${pass ? 'result-pass' : 'result-fail'}">${pct}%</div>
      <div class="result-label">${pass ? '✅ Strong Performance' : '❌ Review Needed'}</div>
      <div style="font-size:11px;color:#8b949e;margin-top:6px;">${quiz.score} correct out of ${quiz.total}</div>
    </div>
    <div class="result-grid">
      <div class="result-item"><div class="num" style="color:#3fb950">${quiz.score}</div><div class="lbl">Correct</div></div>
      <div class="result-item"><div class="num" style="color:#f85149">${quiz.total - quiz.score}</div><div class="lbl">Wrong</div></div>
      <div class="result-item"><div class="num" style="color:#58a6ff">${pct}%</div><div class="lbl">Score</div></div>
      <div class="result-item"><div class="num" style="color:#e3b341">${quiz.total}</div><div class="lbl">Questions</div></div>
    </div>
    <div class="btn-row">
      <button class="btn-primary" onclick="retryQuiz()">Retry Quiz</button>
      <button class="btn-secondary" onclick="goObjView()">← Back</button>
    </div>`;
}

function retryQuiz() {
  initQuiz(state.currentObj);
}

// ============================================================
// TABS
// ============================================================
function switchTab(tab) {
  state.activeTab = tab;
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  const idx = ['concepts', 'cheatsheet', 'quiz'].indexOf(tab);
  document.querySelectorAll('.tab-btn')[idx].classList.add('active');
  document.getElementById(`panel-${tab}`).classList.add('active');
  if (tab === 'quiz' && state.quiz.done) renderResults();
}

init();
</script>
</body>
</html>
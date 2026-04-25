# Architecture

## Application Flow

```mermaid
flowchart TD
    A([User enters query]) --> B[Browser sends POST /api/trace]
    B --> C{FortiGate configured?}

    C -->|Yes| D{Input type}
    D -->|MAC| E[Normalize MAC format]
    D -->|IP Address| F[Query FortiGate ARP\nIP → MAC]
    D -->|FG Address Name| G[Query FortiGate Address Objects\nName → IP → MAC]
    E & F & G --> H[Have MAC address]

    C -->|No| I{Input type}
    I -->|MAC| J[Normalize MAC format]
    J --> H
    I -->|IP Address| K[Two-pass ARP resolution\nacross all switch ARP tables]
    K --> H

    H --> L([Query all configured sources in parallel])

    L --> M[FortiGate REST + SSH\nARP, interfaces, platform, LAG]
    L --> N[Cisco SSH + RESTCONF\nMAC table, CDP/LLDP, ARP\nSTP, PoE, diagnostics]
    L --> O[Aruba SSH + REST API\nMAC table, ARP, interface stats]
    L --> P[Ruckus One Cloud API\nWireless clients, APs, switches]
    L --> Q[Aruba Central Cloud API\nWired + wireless client lookup]
    L --> R[ExtremeCloud IQ Cloud API\nClient lookup]

    M & N & O & P & Q & R --> S[Chain-walk topology build\nEdge switch → firewall via CDP/LLDP]
    S --> T{Where is MAC?}

    T -->|Access port on switch| U[Wired path\nWalk hop-by-hop edge to core]
    T -->|Intermediate via CDP/LLDP| V[Unknown hop\nEnriched from cloud APIs]
    T -->|Wireless client| W[Wireless path\nFind AP then switch port]
    T -->|Not found| X[Device offline or unmanaged switch]

    U & V & W --> Y[Run diagnostics on each hop\nrespecting DiagnosticOptions]
    Y --> Z[Tag each issue with source device]
    Z --> AA[Return TraceResult JSON]
    AA --> AB([Render path + issues + tests in UI])
```

---

## System Architecture

```mermaid
flowchart LR
    subgraph Users["Browser — Any LAN machine"]
        U1[User 1]
        U2[User 2]
        U3[User 3]
    end

    subgraph Server["Server — Unraid / VM / Windows PC"]
        FE[Frontend\nHTML · CSS · JS\nStatic files]
        API[FastAPI Backend\nPython 3.11 · Port 8080]
        DISC[Discovery Engine\nCDP/LLDP BFS walk]
        SAPI[Settings API\nGET/PUT /api/settings]
        POOL[SSH Connection Pool\nNetmiko reuse · max 2/switch · 300s idle]
        FE <-->|Same process| API
        API --- DISC & SAPI & POOL
    end

    subgraph Connectors["Connectors — all optional"]
        FGC[FortiGate REST\nHTTPS — ARP, interfaces, addresses]
        FGSSH[FortiGate SSH\nNetmiko — platform info, port stats, LAG]
        CISCO[Cisco SSH\nNetmiko — MAC, CDP/LLDP, diagnostics]
        CISCORC[Cisco RESTCONF\nHTTPS YANG — MAC, ARP, CDP, interfaces]
        ARUBA[Aruba SSH\nNetmiko — AOS-S and AOS-CX]
        ARUBARC[Aruba CX REST\nHTTPS — MAC, ARP, LLDP, interfaces]
        R1C[Ruckus One REST\nHTTPS OAuth2 — APs, switches, clients]
        AC[Aruba Central REST\nHTTPS OAuth2 — wired + wireless]
        XIQ[ExtremeCloud IQ REST\nHTTPS — client lookup]
    end

    subgraph Network["Network Devices"]
        FG[FortiGate Firewall]
        SW1[Cisco Core Switch]
        SW2[Cisco Access Switch]
        ARSW[Aruba Switch\nAOS-S or AOS-CX]
        R1[Ruckus One Cloud]
        ACN[Aruba Central Cloud]
        XIQN[ExtremeCloud IQ]
    end

    U1 & U2 & U3 -->|HTTP| FE
    API --> FGC & FGSSH --> FG
    API --> CISCO & CISCORC --> SW1 & SW2
    API --> ARUBA & ARUBARC --> ARSW
    API --> R1C --> R1
    API --> AC --> ACN
    API --> XIQ --> XIQN
    POOL -.->|reuses| CISCO & ARUBA
```

---

## Network Trace Sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as Browser UI
    participant API as FastAPI Backend
    participant FG as FortiGate (optional)
    participant SW as Switches — Cisco / Aruba (SSH)
    participant RC as RESTCONF / REST API (optional)
    participant R1 as Ruckus One (optional)
    participant AC as Aruba Central (optional)
    participant XIQ as ExtremeCloud IQ (optional)

    User->>UI: Enter query + click Trace
    UI->>API: POST /api/trace {"query": "...", "options": {...}}

    note over API: Step 1 — Resolve input to MAC
    alt FortiGate configured
        API->>FG: REST — GET /monitor/network/arp
        FG-->>API: ARP entry with MAC + interface
    else No FortiGate, IP input
        API->>SW: Two-pass ARP — collect all switch ARP tables
        SW-->>API: Resolve IP to MAC
    end

    note over API: Step 2 — Parallel queries
    par FortiGate SSH
        API->>FG: SSH — get system status
        FG-->>API: Model, version, serial
        API->>FG: SSH — diagnose netlink interface list
        FG-->>API: Egress port RX/TX/error counters (LAG-aware)
    and Cisco SSH (all switches simultaneously)
        API->>SW: show mac address-table address
        SW-->>API: VLAN, port (or port-channel)
        API->>SW: show interfaces, cdp/lldp, arp, stp, power, mtu
        SW-->>API: All diagnostics data
    and Cisco RESTCONF (if enabled)
        API->>RC: GET YANG paths — MAC, ARP, CDP, LLDP, interfaces
        RC-->>API: Results override SSH data
    and Aruba SSH (all switches simultaneously)
        API->>SW: show mac-address, arp, interfaces
        SW-->>API: MAC table, ARP, interface stats
    and Aruba CX REST API (if enabled)
        API->>RC: GET vlans/macs, neighbors, interfaces
        RC-->>API: Results override SSH data
    and Ruckus One
        API->>R1: POST clients/query (MAC lookup)
        R1-->>API: Client, switch port, AP data
    and Aruba Central
        API->>AC: GET wired and wireless client by MAC
        AC-->>API: Client location and port data
    and ExtremeCloud IQ
        API->>XIQ: GET client by MAC
        XIQ-->>API: Client data
    end

    note over API: Step 3 — Chain-walk path build
    note over API: Find edge switch (MAC on access port)
    note over API: Walk hop-by-hop via CDP/LLDP toward firewall
    note over API: Enrich unknown hops from cloud APIs

    note over API: Step 4 — Diagnostics
    note over API: Per-hop checks gated by DiagnosticOptions
    note over API: Tag each issue with source device name

    API-->>UI: TraceResult JSON
    UI->>User: Path visualization + issues + test summary
```

---

## Data Flow

```
User Query (MAC / IP / FG name)
    ↓
resolver.py          Normalizes input → MAC + IP (two-pass ARP if needed)

mac_tracer.py        Orchestrates parallel queries:
    ├── fortigate.py + fortigate_ssh.py   ARP entry, egress interface, FG platform, LAG
    ├── cisco_ssh.py (all switches)        MAC table, CDP/LLDP, diagnostics     [pool reuse]
    ├── cisco_snmp.py (optional)           Concurrent SNMP: MAC + IF-MIB stats
    ├── cisco_restconf.py (optional)       Concurrent RESTCONF → takes precedence over SSH
    ├── aruba_ssh.py (all switches)        MAC table, ARP, interface stats       [pool reuse]
    ├── aruba_cx_rest.py (optional)        Concurrent REST → takes precedence over SSH
    ├── ruckus_r1.py                       Wireless clients, AP info, switch ports (OAuth2)
    ├── aruba_central.py                   Wired + wireless client lookup (OAuth2)
    └── extreme_iq.py                      Client lookup (API key)

mac_tracer.py        Chain-walk: edge switch → upstream via CDP/LLDP
                     Unknown hops enriched from cloud APIs
                     Port connections tracked at every hop

diagnostics.py       Per-hop checks gated by DiagnosticOptions
                     Issues tagged with source device name

TraceResult JSON     Returned to frontend
    ↓
app.js               Renders path nodes, hop cards, issues panel, test summary,
                     vendor path chips, export bar, history panel
```

---

## Project Structure

```
netinspect/
│
├── VERSION                      ← Single source of truth for version number
├── config.yaml                  ← Your credentials (gitignored, never committed)
├── config.yaml.example          ← Template with all sections
├── run.py                       ← Entry point: starts the uvicorn server
├── requirements.txt             ← Python dependencies
├── Dockerfile                   ← Container image definition
├── docker-compose.yml           ← Docker Compose deployment
│
├── backend/
│   ├── main.py                  ← FastAPI app, routes, rate limiting, CSP middleware
│   ├── config.py                ← Config loader (YAML → Pydantic models)
│   ├── models.py                ← Pydantic data models (Hop, Issue, TraceResult…)
│   │
│   ├── connectors/
│   │   ├── fortigate.py         ← FortiGate REST API
│   │   ├── fortigate_ssh.py     ← FortiGate SSH: platform info, egress counters, LAG
│   │   ├── cisco_ssh.py         ← Cisco SSH: MAC, CDP/LLDP, ARP, STP, PoE
│   │   ├── cisco_snmp.py        ← Optional SNMP fast path
│   │   ├── cisco_restconf.py    ← Cisco RESTCONF (IOS-XE 16.6+)
│   │   ├── aruba_ssh.py         ← Aruba SSH: AOS-S and AOS-CX
│   │   ├── aruba_cx_rest.py     ← Aruba CX REST API (6000/6100)
│   │   ├── ssh_pool.py          ← Thread-safe SSH connection pool
│   │   ├── aruba_central.py     ← Aruba Central cloud API
│   │   ├── extreme_iq.py        ← ExtremeCloud IQ cloud API
│   │   └── ruckus_r1.py         ← Ruckus One REST (OAuth2)
│   │
│   ├── discovery/
│   │   └── cdp_lldp.py          ← CDP/LLDP BFS discovery engine (SSE streaming)
│   │
│   └── tracer/
│       ├── resolver.py          ← Input parser (MAC / IP / FG address name)
│       ├── mac_tracer.py        ← Core path-building engine
│       └── diagnostics.py       ← Per-hop health checks
│
└── frontend/
    ├── index.html               ← Single-page app + settings modal
    ├── css/style.css            ← Dark/light glassmorphism theme
    └── js/app.js                ← UI logic: trace, render, settings, discovery, export
```

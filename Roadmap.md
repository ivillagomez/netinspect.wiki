# Roadmap

## Done ✅

| Feature |
|---|
| FortiGate + Cisco + Ruckus R1 path trace |
| Chain-walk topology (handles non-SSH intermediate switches) |
| Vendor / model / software version per hop |
| MTU / duplex / error / STP / PoE diagnostics |
| Selectable diagnostic options per trace |
| Per-test pass/fail summary panel |
| Physical port connections between hops |
| FortiGate SSH egress interface stats + LAG member detection |
| Port-channel / LAG member link status (Cisco) |
| Ruckus switch port enrichment from R1 |
| `show ip arp` + `show mac address-table` for richer discovery |
| Issues panel with source device attribution |
| Docker / Unraid deployment |
| Optional SNMP fast path for Cisco switches (MAC + IF-MIB stats) |
| Aruba switch support — AOS-S and AOS-CX |
| Aruba Central cloud API integration |
| ExtremeCloud IQ cloud API integration |
| Fully modular / vendor-agnostic config (all sections optional) |
| Two-pass ARP resolution from switches (no FortiGate required) |
| `/api/capabilities` endpoint for UI adaptation |
| Dark/light theme toggle with localStorage persistence |
| System Logs diagnostic option |
| Dynamic versioning via VERSION file |
| Web-based Settings UI (accordion sections, save to config.yaml) |
| Global switch credentials with per-switch override |
| CDP/LLDP Auto-Discovery (BFS walk, SSE progress stream) |
| Security hardening (XSS, timing-safe key, SSH injection, CSP) |
| Vendor path chips in summary bar |
| SSH connection pooling (reuse across concurrent traces) |
| RESTCONF fast-path for Cisco IOS-XE 16.6+ |
| AOS-CX REST API fast-path for Aruba 6000/6100 |
| Rate limiting (30/min trace, 10/min discover, per IP) |
| IP input validation + request body size limit |
| Config file permission warning at startup |
| Export trace to CSV |
| Print / PDF via browser print stylesheet |
| Trace history (localStorage, up to 20 entries) |
| "No devices configured" banner with link to Settings |
| Named Docker volume (eliminates fresh-deploy config permission issues) |

## Planned 🗓️

| Feature |
|---|
| **Per-customer config profiles** — save and switch between named configuration sets (devices, credentials, cloud APIs) without overwriting the active config. Useful for MSPs and consultants managing multiple environments from a single NetInspect instance. |
| Saved trace history — comparison / diff between two traces |
| FortiAnalyzer log correlation |
| Email / Teams alert on critical issues |
| Palo Alto firewall support |

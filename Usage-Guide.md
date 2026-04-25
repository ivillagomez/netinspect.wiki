# Usage Guide

## Searching

Type any of the following in the search bar and press **Enter** or click **Trace**:

| Input | Example | Requires |
|---|---|---|
| MAC address (colon) | `aa:bb:cc:dd:ee:ff` | Any switch |
| MAC address (dash) | `aa-bb-cc-dd-ee-ff` | Any switch |
| MAC address (Cisco/Ruckus dotted) | `aabb.ccdd.eeff` | Any switch |
| IP address | `192.168.1.55` | Any switch |
| FortiGate address object name | `Server-Web-01` | FortiGate configured |

Results appear in 5–20 seconds depending on the number of switches. SSH connections are pooled and reused across traces, significantly reducing latency on back-to-back queries.

### IP address lookup without FortiGate

When no FortiGate is configured and an IP address is entered, the tool does a **two-pass ARP resolution**:
1. All configured switches are queried to collect their full ARP tables
2. The ARP tables are searched for the entered IP to resolve it to a MAC
3. All switches are re-queried with the discovered MAC to locate the device

---

## Diagnostics Options Panel

Click the **gear icon** below the search bar to expand the diagnostics panel. Toggle individual checks on or off before running a trace:

| Option | What it runs |
|---|---|
| **Interface Status** | Port up/down, duplex, speed |
| **Error Counters** | CRC, input/output errors, runts, giants |
| **MTU Check** | Per-interface MTU vs. global; cross-hop consistency |
| **Spanning Tree** | Role and state per port |
| **PoE Status** | Power delivery and budget |
| **Neighbor Info** | Per-port CDP/LLDP connected device and port |
| **System Logs** | Recent error/warning syslog entries (`show logging`) |

Disabling options speeds up traces and reduces SSH commands sent to switches.

---

## Settings UI

Click **Settings** (top right) to open the settings modal. Organized into accordion sections:

| Section | What you configure |
|---|---|
| **Switch Authentication** | Global TACACS username and password |
| **Discover from Seed** | CDP/LLDP BFS walk to auto-discover switches |
| **Cisco Switches** | Add, edit, or remove Cisco switch rows |
| **Aruba Switches** | Add, edit, or remove Aruba switch rows |
| **FortiGate** | Host, API token, SSH credentials |
| **Cloud APIs** | Ruckus One, Aruba Central, ExtremeCloud IQ |
| **Server** | Port, API key, CORS origins |

Click **Save** — changes take effect immediately. Masked credential fields (`••••••••`) are preserved from disk and never overwritten with the placeholder.

### CDP/LLDP Auto-Discovery

1. Open Settings → **Discover from Seed**
2. Enter a seed IP (your core switch), scope CIDR (e.g. `10.0.0.0/8`), and max depth
3. Click **Start Discovery** — live progress streams with depth-indented device names
4. Use **Stop** to cancel at any time
5. Discovered devices appear in a checklist — select the ones you want
6. Click **Add selected to inventory** — they're added without duplicates
7. Click **Save** to write the updated inventory

The discovery engine walks CDP first, falls back to LLDP, and skips APs, routers, and firewalls from recursion.

---

## Reading Results

**Path visualization** — left to right: Firewall → switches → (AP) → device
- Port labels between nodes show the physical connection (e.g. `Gi1/0/24 → Gi0/1`)
- FortiGate LAG ports show `port → aggN (LAG)`
- A colored dot on a node = problems found (🔴 critical · 🟡 warning)

**Issues Found** — each issue shows:
- Severity badge (Critical / Warning / Info)
- **Device name** where the issue was detected
- Message and detail with recommended action

**Diagnostic Tests** — pass/fail/warning counts across all hops.

**Hop detail cards** — expand any card for:
- Vendor, model, software version, IP
- Ingress and egress physical ports, interface status, error counters, MTU
- CDP/LLDP neighbor, STP state, PoE power
- Port-channel member link states
- FortiGate egress interface stats (SSH required)
- Data source indicator (SSH / RESTCONF / REST API)

---

## Export CSV

Click **Export CSV** in the export bar after a trace completes.

The CSV contains:
- **One row per hop** — device name, type, IP, vendor, model, version, VLAN, ports, issues, test counts
- **Issues appendix** — all issues with severity, device, message, and detail

File is saved as `netinspect_<query>_<timestamp>.csv` with a UTF-8 BOM so Excel opens it directly.

---

## Print / PDF

Click **Print / PDF** → browser print dialog → **Save as PDF**.

The print stylesheet removes UI chrome, forces all hop cards open, and applies print-safe colours. Chrome produces the cleanest output.

---

## Trace History

The **Recent Traces** panel stores up to 20 traces in `localStorage`.

| Control | Action |
|---|---|
| Click panel header | Expand / collapse the list |
| **↩ Load** | Re-render a past trace instantly (no network query) |
| **Clear** | Remove all stored history |

History persists across browser sessions and is local to the browser — not shared across LAN users.

---

## Theme

Click the **sun/moon button in the footer** to toggle dark/light themes. Preference persists via `localStorage`.

---

## Vendor Chips

The header shows chips for each configured integration. After a trace, the **summary bar** shows a **vendor path** — color-coded chips for each distinct vendor in the path, with consecutive same-vendor hops collapsed.

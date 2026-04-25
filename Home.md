# NetInspect Wiki

Welcome to the NetInspect documentation. Use the sidebar to navigate between topics, or jump directly to a section below.

---

## Quick Navigation

| Topic | Description |
|---|---|
| [Deployment](Deployment) | Docker Compose, Windows, Unraid, Linux VM |
| [Configuration](Configuration) | `config.yaml` reference, per-integration credential setup |
| [Usage Guide](Usage-Guide) | Search, diagnostics, settings modal, export, trace history |
| [Diagnostics & Checks](Diagnostics) | All automated checks, severities, and what they detect |
| [Architecture](Architecture) | Application flow, data flow diagrams, project structure |
| [API Reference](API-Reference) | Endpoint table, request/response shapes, rate limits |
| [Troubleshooting](Troubleshooting) | Common issues organized by category |
| [Security](Security) | Hardening, MFA/TACACS, minimum permissions, network access |
| [Roadmap](Roadmap) | Done and planned features |

---

## What Is NetInspect?

NetInspect is a vendor-agnostic network path tracer and diagnostics platform. Enter a **MAC address**, **IP address**, or **FortiGate address object name** and get a full end-to-end inspection across your firewall, switches, and wireless infrastructure — in the browser, no client install required.

All integrations are **optional** — configure only the vendors you have.

## Supported Integrations

| Integration | Type | Protocol |
|---|---|---|
| **FortiGate** | Firewall | HTTPS REST + SSH |
| **Cisco** IOS / IOS-XE / NX-OS | Switch | SSH · SNMP (optional) · RESTCONF (optional) |
| **Aruba** AOS-S / AOS-CX | Switch | SSH · REST API (optional) |
| **Ruckus One** | Wireless cloud | HTTPS REST (OAuth2) |
| **Aruba Central** | Wireless + wired cloud | HTTPS REST (OAuth2) |
| **ExtremeCloud IQ** | Wireless cloud | HTTPS REST |

## Quick Start

```bash
git clone https://github.com/ivillagomez/netinspect.git
cd netinspect
docker compose up -d --build
```

Open **http://localhost:8080** → click **Settings** (top right) → add your devices → **Save**.

See [Deployment](Deployment) for all options including Windows and Unraid.

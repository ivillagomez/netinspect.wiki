# Security

## config.yaml is gitignored

`config.yaml` is listed in `.gitignore` and **must never be committed with real credentials**. The `config.yaml.example` file contains only placeholders.

When deploying:
1. Clone the repo — the server runs with all defaults if `config.yaml` is absent
2. Open the Settings UI to enter credentials — they are saved automatically
3. `config.yaml` is never tracked by git

---

## Before exposing publicly (internet-facing)

If you plan to expose NetInspect outside a trusted private LAN:

1. **Set an API key** — Settings → Server → `api_key`
2. **Lock down CORS** — Settings → Server → `allowed_origins`, e.g. `["https://netinspect.example.com"]`. The default `"*"` is safe on a private LAN but should be restricted for public deployments.
3. **Use TLS** — put it behind a reverse proxy (nginx, Caddy, Traefik) with a valid certificate.
4. **Firewall** — restrict inbound HTTPS to your intended users only.

---

## Security hardening (active by default)

| Control | Description |
|---|---|
| XSS prevention | All dynamic HTML rendered via `esc()` in the frontend |
| Timing-safe API key comparison | `hmac.compare_digest` prevents timing-based enumeration |
| SSH injection prevention | `_safe_port()` validates all port values |
| Masked secrets in Settings API | Credentials returned as `••••••••`; never written back as the placeholder |
| Generic error messages | No credential context in exception responses |
| Security response headers | `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Content-Security-Policy` |
| Strict CSP | `script-src 'self'` — no inline scripts; all event handlers wired via `addEventListener` |
| CORS lockdown | Set `server.allowed_origins` to restrict cross-origin access |
| Rate limiting | 30 traces/min, 10 discover/min per IP; returns HTTP 429 |
| IP input validation | `seed_ip` validated via `ipaddress.ip_address()` (prevents SSRF) |
| Request body size limit | `PUT /api/settings` rejects bodies > 64 KB |
| Config file permissions check | Warns at startup if `config.yaml` is group- or world-readable |

---

## Optional API key

Set `server.api_key` in Settings → **Server** to require an `X-API-Key` header on all API calls. Useful when the tool is exposed beyond a trusted LAN segment.

`/api/health`, `/api/capabilities`, and `/api/ui-config` are always unauthenticated.

---

## MFA / TACACS

Automated SSH via Netmiko is incompatible with interactive MFA (Duo push, TOTP, RSA token). Automated sessions hang waiting for a second factor.

**Recommended:** Create a dedicated service account (`svc-netinspect`) in TACACS that is MFA-exempt, with:
- Read-only privilege level (`privilege 1` on Cisco, Operator on Aruba)
- Source IP restriction to the NetInspect server only
- Session logging enabled
- Quarterly access review

If your organization cannot exempt any account from MFA, alternatives include SNMP v3 (optional fast-path already supported) or per-switch REST APIs via RESTCONF (Cisco IOS-XE) or AOS-CX REST (Aruba).

---

## Minimum required permissions

| Device | Required access |
|---|---|
| FortiGate REST API | Read-only: Monitor, Network, Firewall |
| FortiGate SSH | Read-only admin |
| Cisco switches (SSH) | `privilege 1` (read-only show commands) |
| Cisco switches (RESTCONF) | Same SSH account, or dedicated HTTP-only account |
| Aruba switches (AOS-S) | Operator-level account |
| Aruba switches (AOS-CX SSH) | Read-only role |
| Aruba switches (AOS-CX REST) | Same SSH account, or dedicated REST-only account |
| Ruckus One | Read-only API token |
| Aruba Central | Read-only API token (client and device read) |
| ExtremeCloud IQ | Read-only API key |

---

## Network access requirements

| Destination | Port | When needed |
|---|---|---|
| FortiGate | 443 | If FortiGate REST is configured |
| FortiGate | 22 | If FortiGate SSH credentials are set |
| All Cisco/Aruba switches | 22 | For configured switches |
| Cisco switches | 443 | If `restconf_enabled: true` |
| Aruba switches | 443 | If `rest_enabled: true` |
| `api.*.ruckus.cloud` | 443 | If Ruckus One is configured |
| Aruba Central gateway | 443 | If Aruba Central is configured |
| `extremecloudiq.com` | 443 | If ExtremeCloud IQ is configured |

No inbound ports are needed other than `8080` for the web UI.

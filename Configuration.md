# Configuration

The easiest way to configure the tool is via the **Settings UI** (gear icon, top right). All changes are saved to `config.yaml` automatically. You can also edit the file directly using `config.yaml.example` as a template.

`config.yaml` is **gitignored** and never committed. All top-level sections except `server` are optional.

---

## Full config.yaml example

```yaml
# ── Global Switch Credentials ─────────────────────────────────────────────────
switch_credentials:
  username: "svc-netinspect"
  password: "YOUR_TACACS_PASSWORD"
  device_type: "cisco_ios"
  timeout: 30

# ── FortiGate ─────────────────────────────────────────────────────────────────
fortigate:
  host: "192.168.1.1"
  port: 443
  access_token: "YOUR_API_TOKEN"
  verify_ssl: false
  ssh_username: "YOUR_SSH_USERNAME"
  ssh_password: "YOUR_SSH_PASSWORD"
  ssh_port: 22

# ── Cisco Switches ────────────────────────────────────────────────────────────
cisco_switches:
  - name: "SW-Core"
    host: "192.168.1.x"
    device_type: "cisco_ios"
    timeout: 30
    # snmp_community: "public"
    # restconf_enabled: true

# ── Aruba Switches ────────────────────────────────────────────────────────────
aruba_switches:
  - name: "Aruba-Core"
    host: "192.168.1.x"
    os_type: "aruba_os"
    timeout: 30
    # rest_enabled: true

# ── Ruckus One ────────────────────────────────────────────────────────────────
ruckus_r1:
  # base_url is set by the Region selector in Settings UI.
  # Direct YAML: https://api.ruckus.cloud | https://api.eu.ruckus.cloud | https://api.asia.ruckus.cloud
  base_url: "https://api.ruckus.cloud"
  client_id: "YOUR_CLIENT_ID"
  client_secret: "YOUR_CLIENT_SECRET"
  tenant_id: "YOUR_TENANT_ID"

# ── Aruba Central ─────────────────────────────────────────────────────────────
aruba_central:
  # base_url is fixed — set automatically by the Settings UI.
  base_url: "https://apigw-prod2.central.arubanetworks.com"
  client_id: "YOUR_CLIENT_ID"
  client_secret: "YOUR_CLIENT_SECRET"
  customer_id: "YOUR_CUSTOMER_ID"

# ── ExtremeCloud IQ ───────────────────────────────────────────────────────────
extreme_iq:
  # base_url is fixed — set automatically by the Settings UI.
  base_url: "https://extremecloudiq.com"
  api_key: "YOUR_API_KEY"

# ── Web Server ────────────────────────────────────────────────────────────────
server:
  host: "0.0.0.0"
  port: 8080
  api_key: ""
  allowed_origins: []
```

---

## FortiGate

| Field | Required | Description |
|---|---|---|
| `host` | Yes | IP or hostname |
| `port` | No (443) | HTTPS API port |
| `access_token` | No | REST API token — required for ARP/address lookups |
| `verify_ssl` | No (true) | Set `false` for self-signed certs |
| `ssh_username` | No | SSH username — required for error counters + platform info |
| `ssh_password` | No | SSH password |
| `ssh_port` | No (22) | SSH port |

**Getting an API token:**
1. FortiGate web UI → **System → Administrators → Create New → REST API Admin**
2. Name it `netinspect`, PKI Group: none
3. Under **Trusted Hosts**, add the IP of the machine running this tool
4. Copy the generated token

The token only needs **read-only** access: Monitor, Network, Firewall.

---

## Cisco Switches

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Display name |
| `host` | Yes | IP or hostname |
| `username` | No | Inherits from `switch_credentials` if omitted |
| `password` | No | Inherits from `switch_credentials` if omitted |
| `device_type` | No (`cisco_ios`) | Netmiko driver |
| `snmp_community` | No | Enables SNMP fast-path |
| `restconf_enabled` | No (false) | Enables RESTCONF (IOS-XE 16.6+) |

**`device_type` values:**

| Platform | Value |
|---|---|
| Catalyst 2960, 3650, 3850, 9200, 9300 | `cisco_ios` |
| Catalyst 9000 with IOS-XE | `cisco_xe` |
| Nexus | `cisco_nxos` |

**RESTCONF** runs in parallel with SSH; results take precedence. Requirements: IOS-XE 16.6+, `restconf` command enabled on the switch.

---

## Aruba Switches

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Display name |
| `host` | Yes | IP or hostname |
| `username` | No | Inherits from `switch_credentials` if omitted |
| `password` | No | Inherits from `switch_credentials` if omitted |
| `os_type` | No (`aruba_os`) | Switch series |
| `rest_enabled` | No (false) | Enables AOS-CX REST API (6000/6100 only) |

**`os_type` values:**

| Series | Value |
|---|---|
| 2930F, 2930M (ArubaOS-S) | `aruba_os` |
| 6000, 6100 (ArubaOS-CX) | `aruba_osix` |

**AOS-CX REST API** runs in parallel with SSH; results take precedence. Requirements: AOS-CX firmware 10.08+.

---

## Ruckus One

1. Portal → **Administration → Settings → Application Tokens** → Create new token
2. Copy **Client ID** and **Client Secret**
3. **Tenant ID** is in the portal URL: `asia.ruckus.cloud/<tenantId>/...`
4. In Settings, select your **Region** (North America / Europe / Asia Pacific) — the API URL is set automatically

---

## Aruba Central

1. Portal → **Account Home → API Gateway → System Apps & Tokens** → Create new token
2. Copy **Client ID** and **Client Secret**
3. **Customer ID** is under Account Settings or in the portal URL

---

## ExtremeCloud IQ

1. Portal → **Global Settings → API Token Management** → Generate API Key
2. Tokens can expire — regenerate if the integration stops returning data

---

## Server

| Field | Default | Description |
|---|---|---|
| `host` | `0.0.0.0` | Bind address |
| `port` | `8080` | HTTP port |
| `api_key` | _(none)_ | Optional: require `X-API-Key` header on all API calls |
| `allowed_origins` | `[]` (all) | Restrict CORS for non-LAN deployments |

---

## Config Profiles

Config Profiles are named snapshots of the full `config.yaml`, managed through the **Profiles** button in the UI — nothing to edit in `config.yaml` directly.

Profiles are stored as separate YAML files in a `profiles/` directory next to `config.yaml`:

```
/app/data/
  config.yaml          ← active configuration
  profiles/
    Site-A.yaml        ← saved profile
    Customer-B.yaml    ← saved profile
```

Each profile file is written atomically with `0600` permissions. See the [Usage Guide](Usage-Guide) for how to save, load, and delete profiles from the UI.

---

## Global switch credentials

`switch_credentials` defines a single username and password shared across all SSH switches. Any switch that does **not** have its own `username`/`password` inherits these at runtime. The same credentials are automatically used for RESTCONF and AOS-CX REST API connections when dedicated credentials are not set.

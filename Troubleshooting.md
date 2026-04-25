# Troubleshooting

## Device not found

**"Could not resolve to a MAC address"**
- Device may be offline — no ARP entry on any configured device
- If using an IP without FortiGate: ping the device first to refresh ARP caches, then trace
- If using a FortiGate address name: verify it exactly matches an address object in FortiGate

**"Device not located on any switch"**
- Device may be behind an **unmanaged switch** not in the tool's inventory
- MAC may have aged out — check `show mac address-table aging-time` on Cisco
- Device may be on a VLAN not trunked to any configured switch

---

## Switch connectivity

**Cisco switch shows "Unreachable"**
- Verify SSH is enabled: `show ip ssh`
- Test from the server: `ssh <username>@<switch-ip>`
- Check no ACL is blocking SSH from the tool's IP
- Confirm credentials in Settings are correct

**Aruba switch shows "Unreachable"**
- Confirm `os_type` matches your series (`aruba_os` for 2930, `aruba_osix` for 6000/6100)
- Test SSH from the server: `ssh <username>@<switch-ip>`

**RESTCONF returns no data (Cisco)**
- Confirm RESTCONF is enabled: `show restconf`
- Verify IOS-XE 16.6 or later: `show version`
- Test: `curl -k -u <user>:<pass> https://<switch>/restconf/data/Cisco-IOS-XE-native:native/hostname`
- Ensure `restconf_verify_ssl: false` is set for self-signed certs
- If unreachable, the tool falls back silently to SSH

**AOS-CX REST API returns no data (Aruba)**
- Confirm REST API is running: `show rest-api server`
- Ensure `rest_verify_ssl: false` is set for self-signed certs
- Requires firmware 10.08 or later
- Falls back silently to SSH if login fails

---

## FortiGate issues

**API errors**
- Verify `access_token` is correct and not expired
- Confirm the token's **Trusted Hosts** includes the tool server's IP
- Set `verify_ssl: false` for self-signed certs

**SSH not working**
- Confirm `ssh_username` and `ssh_password` are set in Settings
- Test manually: `ssh <username>@<fortigate-ip>`

**LAG port shows as "unknown"**
- SSH credentials are required for LAG parent lookup — the REST API alone does not expose LAG membership

---

## Cloud API issues

**Ruckus One returns no data**
- Confirm `client_id`, `client_secret`, and `tenant_id` are all correct
- `tenant_id` is in the portal URL: `asia.ruckus.cloud/<tenantId>/...`
- Verify `base_url` matches your region: `api.asia.ruckus.cloud` / `api.eu.ruckus.cloud` / `api.ruckus.cloud`

**Aruba Central returns no data**
- Verify `client_id`, `client_secret`, and `customer_id` are all correct
- Regenerate the token in **Account Home → API Gateway → System Apps & Tokens**

**ExtremeCloud IQ returns no data**
- Verify `api_key` is correct — tokens can expire; regenerate from **Global Settings → API Token Management**
- Ensure the account has Operator role or higher

---

## Settings and config

**Settings not saving — error on Save**
- Check the error message below the Save button
- If "Internal Server Error": check the server logs via `docker logs netinspect-tool`

**Port 8080 already in use**
- Open Settings → **Server** section → change the port → Save → restart

---

## Rate limits

**"429 Too Many Requests"**
- Rate limits: 30 traces/minute and 10 discovery requests/minute per IP
- Wait a moment — the window slides every 60 seconds

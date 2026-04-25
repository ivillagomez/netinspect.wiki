# API Reference

All endpoints are served at `http://<server>:8080`.

---

## Endpoints

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/api/health` | GET | None | `{"status": "ok"}` — health probe |
| `/api/capabilities` | GET | None | Which integrations are configured; used by the UI at page load |
| `/api/ui-config` | GET | None | Version and auth mode for the frontend |
| `/api/settings` | GET | Optional API key | Full config with secrets masked as `••••••••` |
| `/api/settings` | PUT | Optional API key | Save updated config; masked values preserved; 64 KB body limit |
| `/api/trace` | POST | Optional API key | Run a full network path trace; rate limited 30/min per IP |
| `/api/discover` | POST | Optional API key | SSE stream of CDP/LLDP BFS discovery events; rate limited 10/min |
| `/api/devices` | GET | Optional API key | List of configured device names |

Authentication: when `server.api_key` is set, include `X-API-Key: <key>` on all authenticated endpoints. The health, capabilities, and ui-config endpoints are always unauthenticated.

---

## `GET /api/capabilities`

Returns which integrations are active based on the current config.

```json
{
  "fortigate": true,
  "cisco_switches": 3,
  "aruba_switches": 1,
  "ruckus_r1": false,
  "aruba_central": false,
  "extreme_iq": false
}
```

---

## `GET /api/ui-config`

```json
{
  "version": "1.2.0",
  "api_key_required": false
}
```

---

## `POST /api/trace`

Request body:
```json
{
  "query": "aa:bb:cc:dd:ee:ff",
  "options": {
    "interface_status": true,
    "error_counters": true,
    "mtu_check": true,
    "stp": true,
    "poe": true,
    "neighbor_info": true,
    "system_logs": true
  }
}
```

Response: `TraceResult` JSON object containing `hops`, `issues`, `tests`, resolved `mac`, `ip`, and timing metadata.

Rate limit: **30 requests per minute** per IP (sliding window). Returns HTTP 429 when exceeded.

---

## `POST /api/discover`

Request body:
```json
{
  "seed_ip": "192.168.1.1",
  "scope_cidr": "192.168.0.0/16",
  "max_depth": 5,
  "protocol": "cdp"
}
```

Response: SSE stream of `DiscoveryEvent` objects:
```
data: {"type": "found", "name": "SW-Core", "host": "192.168.1.1", "depth": 0, "vendor": "cisco"}
data: {"type": "found", "name": "SW-Access-1", "host": "192.168.1.2", "depth": 1, "vendor": "cisco"}
data: {"type": "done", "count": 5}
```

Rate limit: **10 requests per minute** per IP. The `seed_ip` field is validated via `ipaddress.ip_address()` to prevent SSRF.

---

## `PUT /api/settings`

Request body: same shape as `GET /api/settings` response. Masked credential fields (`••••••••`) are detected and preserved from disk — never written back as the placeholder.

Returns:
```json
{"ok": true, "message": "Configuration saved. Changes take effect immediately."}
```

Body size limit: **64 KB**.

---

## SSH Connection Pool

| Parameter | Value |
|---|---|
| Max pooled per switch | 2 |
| Idle timeout | 300 s |
| Wait timeout | 30 s |
| Liveness check | Paramiko transport |
| Shutdown | Graceful (all connections closed on app shutdown) |

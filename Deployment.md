# Deployment

> All options result in the same outcome: a web server on your LAN at `http://<server-ip>:8080`.
> Anyone on the LAN just opens a browser — no install needed on their machines.

---

## Option A — Docker Compose _(recommended)_

Works on Windows, macOS, and Linux. Config persists in a Docker named volume — no manual file setup needed.

```bash
git clone https://github.com/ivillagomez/netinspect.git
cd netinspect
docker compose up -d --build
```

Open **http://localhost:8080** → click **Settings** (top right) → add your devices → **Save**.

**PowerShell note:** use `;` instead of `&&`:
```powershell
git pull
docker compose down; docker compose up -d --build
```

---

## Option B — Windows (Python, local)

Run directly on a Windows PC. Suitable for single-user or testing.

**Prerequisites:** [Python 3.11+](https://www.python.org/downloads/) — check **"Add Python to PATH"** during install.

```cmd
git clone https://github.com/ivillagomez/netinspect.git
cd netinspect
pip install -r requirements.txt
python run.py
```

Open **http://localhost:8080**. To share with others: `http://<your-ip>:8080` (find your IP with `ipconfig`).

---

## Option C — Unraid Docker

```bash
cd /mnt/user/appdata
git clone https://github.com/ivillagomez/netinspect.git
cd netinspect
docker compose up -d --build
```

Open from any LAN machine: **http://\<unraid-ip\>:8080**

#### Managing via Unraid Docker UI

After the image is built, you can manage it through the Unraid web UI (Docker tab → Add Container):

| Field | Value |
|---|---|
| Name | `netinspect` |
| Repository | `netinspect-tool:latest` |
| Network Type | `Bridge` |
| Port | Host `8080` → Container `8080` |
| Restart Policy | `Unless Stopped` |

---

## Option D — Linux VM

```bash
curl -fsSL https://get.docker.com | sh
git clone https://github.com/ivillagomez/netinspect.git
cd netinspect
docker compose up -d --build
```

---

## Updating

```bash
git pull
docker compose down; docker compose up -d --build
```

## Backing up and restoring config

Config is stored in a Docker named volume. To export:
```bash
docker exec netinspect-tool cat /app/data/config.yaml > config-backup.yaml
```

To restore on a new machine:
```bash
docker cp config-backup.yaml netinspect-tool:/app/data/config.yaml
docker restart netinspect-tool
```

# WNDA System

**Wireless Network Data Collection and Analysis System**

A passive Wi-Fi monitoring system that captures 802.11 traffic from the air, detects **wireless attacks** and **network performance problems** with machine learning, and shows them on a real-time dashboard.

Senior project, Department of Computer Engineering, Kasetsart University, in collaboration with the university's Computer Service Center.

> 🚧 **Status:** in active development (October – December 2026).

## Why

Most open-source wireless monitoring tools rely on fixed rules, while AI-based enterprise systems are closed and expensive, and usually require the access points to join their controller. WNDA System only listens: a low-cost capture device works next to any existing network without touching its configuration.

## What it detects

| Layer | Examples | Approach |
|---|---|---|
| **Attacks (WIDS)** | Deauthentication, Disassociation, (Re)Association floods, Rogue AP, Evil Twin, KRACK, Kr00k | Supervised models trained on the AWID3 dataset |
| **Performance anomalies** | Sticky clients, hidden nodes, channel congestion, load imbalance, roaming delay | Unsupervised anomaly detection |

## Architecture

```mermaid
flowchart LR
  subgraph EDGE["Capture device (Mini PC)"]
    S["wids-edge<br/>monitor-mode sniffer<br/>features + detection models"]
  end
  subgraph SERVER["Server · Docker Compose"]
    C["Caddy<br/>HTTPS + dashboard files"]
    B["wids-backend<br/>Go API + worker"]
    P[("PostgreSQL")]
    D[("Blob store on disk<br/>alert evidence, captures")]
  end
  U["Browser<br/>wids-frontend"]
  S -- "HTTPS + device key<br/>features, alerts, heartbeats" --> C
  C --> B
  B --> P
  B --> D
  U -- "login, REST + SSE" --> C
```

1. The capture device listens in monitor mode, turns 802.11 frames into per-second features and runs the detection models itself.
2. It sends features, alerts and health to the backend over HTTPS with its own device key. Raw packets stay on the device.
3. The backend stores them in PostgreSQL. Evidence files and packet captures go to a blob store on disk.
4. The dashboard shows new alerts instantly over Server-Sent Events. Every page needs a login; admins can change data, viewers can only read.

Until the sensor client is installed on the capture device, `wids-backend/tools/minipc_bridge.py` feeds the server from another computer over SSH. See [deploy/README.md](https://github.com/wnda-system/wids-backend/blob/feat/mvp-local/deploy/README.md).

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [wids-edge](https://github.com/wnda-system/wids-edge) | Software for the capture device: sniffer, feature extraction, uploads, replay tool | Python, Scapy |
| [wids-backend](https://github.com/wnda-system/wids-backend) | Central API, job worker, database migrations, deployment files | Go, Gin, PostgreSQL, River, Caddy |
| [wids-ml-service](https://github.com/wnda-system/wids-ml-service) | Stateless inference service for the attack and performance models | Python, FastAPI, PyTorch, scikit-learn |
| [wids-frontend](https://github.com/wnda-system/wids-frontend) | Operator dashboard | React, Vite, TypeScript |

## Run it on your own computer

Everything on the server side runs in Docker, so any team member can start their own copy. Each copy has its own database and users: nothing is shared with other copies.

**You need:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (on Windows with the WSL 2 backend) and git. Python 3 only for the simulator or the bridge. Go and Node are only needed to change code.

### 1. Get the code

Clone the repositories side by side. The working code is on these branches until it is merged:

```bash
mkdir wnda-system && cd wnda-system
git clone -b feat/mvp-local https://github.com/wnda-system/wids-backend.git
git clone -b feat/mvp-local https://github.com/wnda-system/wids-frontend.git
git clone -b feat/sensor-integration https://github.com/wnda-system/wids-edge.git
```

### 2. Start the server

```bash
cd wids-backend/deploy
cp .env.example .env              # set your own POSTGRES_PASSWORD
docker compose up -d --build      # first build takes a few minutes
docker compose ps                 # wait until serve is "healthy"
docker compose exec serve /wids user create --username admin --role admin
```

### 3. Trust the certificate

Caddy makes its own certificate authority. Export it once and install it, or the browser shows a warning:

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt
```

On Windows: double-click `caddy-root.crt` → Install Certificate → Local Machine → Trusted Root Certification Authorities. Then open **https://localhost** and sign in.

### 4. Get some data

The database starts empty. Pick one:

**Simulator (no hardware).** Sends synthetic traffic with an attack every 2 minutes:

```bash
docker compose exec serve /wids device create --name sim      # prints the device key once
cd ../..
python wids-edge/tools/sim_sensor.py --url https://localhost \
  --ca-file wids-backend/deploy/caddy-root.crt --key <device key> \
  --device-name sim --synthetic --attack-every 120 --duration 600
```

**Real capture device.** Needs SSH key access to the device (ask the team; each person gets their own key, never share one):

```bash
cd wids-backend
python tools/minipc_bridge.py --ssh <user>@<device> --key-file <file with device key> \
  --ca-file deploy/caddy-root.crt
```

### Everyday commands

```bash
docker compose up -d --build      # after pulling new code
docker compose logs -f serve      # follow the backend log
docker compose down               # stop; data is kept in Docker volumes
```

### Working on the code

| Task | Where | Command |
|---|---|---|
| Change the API | `wids-backend/api/openapi.yaml` first, then generate | `make gen` (in WSL or Linux), then `npm run gen:api` in wids-frontend |
| Change the database | add a new `migrations/0000N_*.sql`; never edit an applied one | applied on the next `docker compose up` |
| Dashboard with hot reload | `wids-frontend` | `npm install`, then `npm run dev` (needs the server running) or `npm run dev:mock` (no server) |
| Tests | backend / frontend / bridge | `go test ./...` · `npm run typecheck && npm run lint && npm test` · `python -m pytest tools` |

### Team rules

- Never commit `.env`, device keys, certificates or captured data. They are in `.gitignore`; check `git status` before you commit.
- The capture device runs the live service. Do not restart it, deploy to it or edit its files without the device owner's approval.
- The device has one Wi-Fi adapter: only **one** bridge may run with `--allow-capture`. Leave it off on your own copy.
- UI text is in English. Reuse the components in `wids-frontend/src/components`.

## Privacy

MAC addresses are pseudonymised on the capture device with a keyed hash (HMAC-SHA256) before they are sent anywhere. Raw packets stay on the capture device. Packet captures uploaded to the server have client MAC addresses replaced the same way, and only administrators can download them. No captured data, keys or credentials are stored in these repositories.

## Team

- Naran Wongvuttisaroj
- Boonyapon Boontub

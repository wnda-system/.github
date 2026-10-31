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
  subgraph EDGE["Capture device"]
    S["wids-edge<br/>monitor-mode sniffer<br/>feature extraction"]
  end
  subgraph SERVER["Server · Docker Compose"]
    B["wids-backend<br/>Go API + worker"]
    M["wids-ml-service<br/>model inference"]
    P[("PostgreSQL")]
    O[("MinIO<br/>raw pcap")]
    F["wids-frontend<br/>dashboard"]
  end
  S -- "features every ~1 s" --> B
  S -- "pcap batches (presigned URL)" --> O
  B -- "predict" --> M
  B --> P
  B --> O
  B -- "REST + SSE" --> F
```

1. The capture device summarises 802.11 frames into feature windows every second and sends them to the backend.
2. The backend stores them, asks the ML service for predictions, and turns sustained detections into alerts.
3. The dashboard receives new alerts instantly over Server-Sent Events.
4. Raw pcap files are archived in S3-compatible object storage for replay and investigation.

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [wids-edge](https://github.com/wnda-system/wids-edge) | Software for the capture device: sniffer, feature extraction, uploads, replay tool | Python, Scapy |
| [wids-backend](https://github.com/wnda-system/wids-backend) | Central API, job worker, database migrations, deployment files | Go, Gin, PostgreSQL, River, MinIO |
| [wids-ml-service](https://github.com/wnda-system/wids-ml-service) | Stateless inference service for the attack and performance models | Python, FastAPI, PyTorch, scikit-learn |
| [wids-frontend](https://github.com/wnda-system/wids-frontend) | Operator dashboard | React, Vite, TypeScript |

## Privacy

MAC addresses are pseudonymised on the capture device with a keyed hash (HMAC-SHA256) before they are sent anywhere. Raw packet captures are kept for a limited time and are accessible to administrators only. No captured data, keys or credentials are stored in these repositories.

## Team

- Naran Wongvuttisaroj
- Boonyapon Boontub

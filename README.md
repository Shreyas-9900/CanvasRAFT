# CanvasRAFT — Distributed Collaborative Drawing Board

<p align="center">
  <strong>A collaborative drawing application powered by a three-node distributed consensus system.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WebSockets-Real--Time-010101?style=for-the-badge&logo=socket.io&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Consensus-RAFT-7952B3?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/Shreyas-9900/CanvasRAFT?style=flat-square" />
  <img src="https://img.shields.io/github/contributors/Shreyas-9900/CanvasRAFT?style=flat-square" />
  <img src="https://img.shields.io/github/repo-size/Shreyas-9900/CanvasRAFT?style=flat-square" />
</p>

---

## Overview

CanvasRAFT is a distributed, real-time collaborative drawing application built around a custom implementation of RAFT-style consensus mechanisms.

Multiple users can draw on a shared canvas through a browser interface. Drawing operations are transmitted through a WebSocket gateway and routed to a leader elected by a three-node replica cluster.

The project explores how distributed systems coordinate operations, manage leadership changes, exchange replication requests and handle node failures.

Rather than treating the drawing board as a standalone frontend application, CanvasRAFT uses it as an interactive environment to explore distributed consensus and inter-node communication.

## Key Features

- **Collaborative Drawing:** Multiple browser clients can interact with a shared drawing canvas in real time.
- **Leader Election:** Replica nodes transition between follower, candidate and leader states.
- **Randomized Election Timeouts:** Election timers use randomized intervals to reduce simultaneous election attempts.
- **Heartbeat Mechanism:** Leaders periodically communicate with replicas to maintain leadership.
- **Log Replication:** Replication-capable nodes exchange drawing entries through AppendEntries RPC.
- **Commit Tracking:** Acknowledgement counts and commit indexes are used to track replicated entries.
- **Leader Discovery:** The gateway periodically checks replica status to identify the current leader.
- **Replica Synchronization:** A synchronization endpoint allows followers to retrieve missing log entries.
- **Containerized Deployment:** Docker Compose coordinates the gateway, frontend and three replica services.

## System Architecture

CanvasRAFT consists of three logical layers:

1. **Frontend:** Captures drawing interactions and communicates with the gateway.
2. **Gateway:** Manages WebSocket clients, discovers the current leader and forwards drawing requests.
3. **Replica Cluster:** Maintains node states, participates in elections and implements log replication across the replication-capable nodes.

### Architecture Diagram

```mermaid
flowchart TB
    U1["Browser Client 1"]
    U2["Browser Client 2"]

    FE["Frontend<br/>HTML · CSS · JavaScript<br/>Canvas API"]

    GW["WebSocket Gateway<br/>Node.js · Express · WebSocket<br/>Leader Discovery"]

    R1["Replica 1<br/>Election Engine"]
    R2["Replica 2<br/>Election + Log Replication"]
    R3["Replica 3<br/>Election + Log Replication"]

    U1 --> FE
    U2 --> FE

    FE <-->|WebSocket| GW

    GW -->|HTTP Status Polling| R1
    GW -->|HTTP Status Polling| R2
    GW -->|HTTP Status Polling| R3

    GW -->|Stroke Request| R1
    GW -->|Stroke Request| R2
    GW -->|Stroke Request| R3

    R1 <-->|Vote Requests / Heartbeats| R2
    R2 <-->|Vote Requests / AppendEntries| R3
    R1 <-->|Vote Requests / Heartbeats| R3
```

### Service Configuration

| Component | Port | Responsibility |
|---|---:|---|
| Frontend | 8080 | Browser-based drawing interface |
| Gateway | 4000 | WebSocket connections and leader discovery |
| Replica 1 | 3001 | RAFT election and heartbeat handling |
| Replica 2 | 3002 | Election and log replication |
| Replica 3 | 3003 | Election and log replication |

All services communicate through a Docker bridge network.

## How the System Works

### 1. Leader Election

Each replica maintains its own consensus state:

- Current term
- Voting information
- Node role
- Known leader
- Election timer

When a follower stops receiving heartbeats, its randomized election timer expires.

The node transitions to candidate state, increments its term, votes for itself and sends RequestVote RPCs to its peers.

A candidate becomes leader after obtaining the required majority of votes.

The implementation uses:

- Randomized election timeout: 500–800 ms
- Heartbeat interval: 150 ms
- Majority calculation based on cluster membership

### 2. Heartbeat Management

The elected leader periodically sends heartbeat messages to its peers.

Followers process incoming heartbeats, update their leader information and reset their election timers.

This mechanism helps replicas recognize an active leader and avoid unnecessary elections.

### 3. Drawing and Replication Workflow

The drawing workflow follows these stages:

1. A user draws on the HTML5 canvas.
2. The frontend captures pointer events and generates stroke objects.
3. Stroke data is transmitted to the gateway over WebSocket.
4. The gateway identifies the current leader using replica status information.
5. The gateway forwards the stroke to the leader through HTTP.
6. Replication-capable leader nodes append entries and initiate replication requests.
7. Acknowledgements are tracked to update commit indexes.
8. The gateway broadcasts accepted stroke events to connected clients.

### 4. Log Replication

The replication implementation maintains entries containing:

- Log index
- Term
- Stroke data

Leader nodes send AppendEntries requests to followers.

Followers validate previous log indexes and terms before accepting entries.

When acknowledgements reach the configured majority, the leader advances the commit index and invokes its commit callback.

### 5. Replica Synchronization

The `/sync-log` endpoint allows a follower to request entries from a particular log index.

This supports catch-up synchronization when a replica falls behind the leader.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Canvas API |
| Backend | Node.js, Express.js |
| Communication | WebSockets, HTTP RPC, Axios |
| Distributed Systems | RAFT-style consensus, leader election, log replication |
| Infrastructure | Docker, Docker Compose |
| Version Control | Git, GitHub |

## Project Structure

```text
CanvasRAFT/
│
├── frontend/
│   ├── index.html
│   ├── canvas.js
│   ├── ws.js
│   ├── style.css
│   ├── Dockerfile
│   └── nginx.conf
│
├── gateway/
│   ├── index.js
│   ├── leaderTracker.js
│   ├── wsHandler.js
│   ├── logger.js
│   ├── package.json
│   └── Dockerfile
│
├── replica1/
│   ├── index.js
│   ├── raftNode.js
│   ├── rpcClient.js
│   ├── rpcHandlers.js
│   └── Dockerfile
│
├── replica2/
│   ├── index.js
│   ├── raftNode.js
│   ├── logStore.js
│   ├── rpcClient.js
│   ├── rpcHandlers.js
│   └── Dockerfile
│
├── replica3/
│   ├── index.js
│   ├── raftNode.js
│   ├── logStore.js
│   ├── rpcClient.js
│   ├── rpcHandlers.js
│   └── Dockerfile
│
├── scripts/
│   ├── start.sh
│   ├── logs.sh
│   └── kill-leader.sh
│
└── docker-compose.yml
```

## Getting Started

### Prerequisites

- Docker Desktop
- Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Shreyas-9900/CanvasRAFT.git

cd CanvasRAFT
```

### 2. Start the distributed system

```bash
docker compose up --build
```

This builds and starts the frontend, gateway and three replica containers.

### 3. Access the application

Open your browser:

```text
http://localhost:8080
```

Open the application in multiple browser tabs to test collaborative drawing.

### 4. Monitor replica status

The replica status endpoints are available at:

```text
http://localhost:3001/status
http://localhost:3002/status
http://localhost:3003/status
```

The gateway health endpoint is:

```text
http://localhost:4000/health
```

### 5. View container logs

```bash
docker compose logs -f
```

### 6. Stop the application

```bash
docker compose down
```

---

## Fault-Tolerance Testing

The project includes a helper script for simulating leader failure:

```bash
bash scripts/kill-leader.sh
```

Alternatively, stop a replica directly:

```bash
docker compose stop replica1
```

Inspect the remaining replicas:

```bash
docker compose logs -f replica2 replica3
```

Restart the stopped replica:

```bash
docker compose start replica1
```

Observe the election process, replica status and synchronization behaviour.

The three-node election configuration requires a majority of two votes to elect a leader.

**Note:** Application-level write continuity and replication behaviour should be tested separately because the current implementation has limitations documented below.

---

## Implementation Notes & Current Limitations

CanvasRAFT is an academic distributed-systems implementation intended to explore RAFT concepts and collaborative state coordination.

The current implementation has the following limitations:

- Replica 1 currently handles election and heartbeat operations, but its stroke endpoint does not implement log replication.
- The gateway broadcasts a stroke after receiving a successful HTTP response; it does not independently wait for a confirmed quorum-commit response.
- Replica log storage is in memory and does not provide durable disk persistence.
- The implementation does not yet cover every safety and recovery requirement of a complete production RAFT protocol.

These are areas for further development, including durable storage, consistent replication across all replicas and explicit quorum-confirmed write acknowledgements.

## Team & Contributions

CanvasRAFT was developed collaboratively as a four-member team project.

The team worked across system design, implementation, integration and testing.

**My primary technical focus: RAFT Leader Election**

Areas of focus included:

- Understanding follower, candidate and leader state transitions.
- Implementing randomized election timeout handling.
- Managing term progression and voting state.
- Handling RequestVote RPC communication.
- Implementing majority-based leader selection.
- Managing leader heartbeat behaviour.

The project also involved collaborative work across the gateway, frontend, replica communication and integration components.

## Future Improvements

- Implement complete and consistent log replication across all three replicas.
- Introduce persistent log storage.
- Ensure the gateway broadcasts only after confirmed quorum commitment.
- Improve conflict resolution and recovery handling.
- Add automated consensus and failure-injection tests.
- Improve cluster observability and operational metrics.

---

<p align="center">
  <strong>CanvasRAFT</strong>
  <br/>
  Exploring distributed consensus through real-time collaboration.
  <br/>
  <a href="https://github.com/Shreyas-9900">GitHub Profile</a>
</p>

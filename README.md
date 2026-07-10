# Reth Archive Node

![Ethereum](https://img.shields.io/badge/Ethereum-Mainnet-3C3C3D?logo=ethereum&logoColor=white)
![Reth](https://img.shields.io/badge/Execution-Reth-orange)
![Lighthouse](https://img.shields.io/badge/Consensus-Lighthouse-blueviolet)
![Docker](https://img.shields.io/badge/Deployment-Docker%20Compose-2496ED?logo=docker&logoColor=white)

A Docker Compose deployment of a full **Ethereum archive node**, pairing [Reth](https://github.com/paradigmxyz/reth) as the execution client with [Lighthouse](https://github.com/sigp/lighthouse) as the consensus client.

## Table of Contents

- [Architecture](#architecture)
- [Components](#components)
- [Prerequisites](#prerequisites)
- [Hardware Requirements](#hardware-requirements)
- [Usage](#usage)
- [Notes](#notes)
- [MEV Bots](#mev-bots)

## Architecture

```
                     ┌─────────────────────────┐
                     │        lighthouse        │
                     │   (consensus / beacon)   │
                     └────────────┬─────────────┘
                                  │ Engine API (JWT auth)
                                  ▼
                     ┌─────────────────────────┐
                     │           reth            │
                     │   (execution, archive)    │
                     └────────────┬─────────────┘
                                  │ JSON-RPC / WS
                                  ▼
                            Consumers / Bots
```

Both services share a `./datadir` volume, including the JWT secret (`datadir/jwt.hex`) used to authenticate the Engine API connection between them.

## Components

| Service      | Role                          | Image / Build         |
|--------------|-------------------------------|------------------------|
| `reth`       | Execution client (archive)    | `./reth/Dockerfile`    |
| `lighthouse` | Consensus client (beacon node)| `sigp/lighthouse:latest` |

### Exposed Ports

| Port  | Protocol  | Purpose                |
|-------|-----------|-------------------------|
| 30303 | TCP / UDP | P2P networking          |
| 8545  | HTTP      | JSON-RPC                |
| 8546  | WS        | JSON-RPC (WebSocket)    |
| 8551  | HTTP      | Engine API (authrpc)    |
| 9001  | HTTP      | Prometheus metrics      |

`lighthouse` syncs via checkpoint from `mainnet.checkpoint.sigp.io` and connects to `reth` over the Engine API.

## Prerequisites

- Docker and Docker Compose
- Git
- Sufficient disk space for an archive node (multiple TB)

## Hardware Requirements

Per [Reth's official system requirements](https://reth.rs/run/system-requirements/) for an Ethereum mainnet archive node:

- **Storage**: At least 2.8TB — TLC NVMe recommended (avoid QLC; endurance and sustained IOPS matter for sync)
- **RAM**: 16GB+
- **CPU**: Higher clock speed matters more than core count — sync is dominated by single-threaded transaction execution
- **Network**: Stable 24Mbps+ (mainly needed during the initial headers/bodies download phase)
- **Kernel page size (ARM/SBC hosts only)**: On some ARM boards the default 4KB kernel page size causes Reth's MDBX database to fail on startup ("could not set the database size"). If you hit this, you'll need to rebuild the kernel with a 64KB page size. Not an issue on standard x86_64 servers.

## Usage

Clone the official [Reth](https://github.com/paradigmxyz/reth) repo into `./reth`, pinned to a release tag — this is the build context/Dockerfile referenced by `docker-compose.yaml`:

```bash
git clone https://github.com/paradigmxyz/reth.git
cd reth
git checkout v2.3.0  # replace with the latest release tag
cd ..
```

Then start the stack:

```bash
docker compose up -d
```

Check logs:

```bash
docker compose logs -f reth
docker compose logs -f lighthouse
```

## Notes

- Restart policy is `always` for both services.
- Adjust exposed ports/APIs in `docker-compose.yaml` as needed for your setup.
- **Sync time**: initial sync can take a few days, depending on hardware and network conditions, even with checkpoint sync on the consensus side.
- **Security**: `--http.addr`, `--ws.addr`, and `--authrpc.addr` are bound to `0.0.0.0` *inside* the container (required for the containers to reach each other), but the host ports (`8545`, `8546`, `8551`) default to `127.0.0.1` — nothing outside this host can reach them out of the box. To allow LAN or remote access, set `RPC_BIND_ADDR` before starting the stack, e.g. `RPC_BIND_ADDR=0.0.0.0 docker compose up -d` (or a specific LAN IP). Only the Engine API (`8551`) is JWT-authenticated — the JSON-RPC/WS endpoints (`8545`/`8546`) have no built-in auth, so pair any non-default `RPC_BIND_ADDR` with a host firewall (ufw/iptables) restricting source IPs.

## MEV Bots

This node has been battle-tested in production on **Ethereum mainnet** as the backend for a **liquidation bot**, written in Rust, covering Aave v2, Aave v3, Spark, and Radiant.

**On-chain executor:** [`0x25b263b1676c5af338d0c6cf5f1803b5bc956a5b`](https://etherscan.io/address/0x25b263b1676c5af338d0c6cf5f1803b5bc956a5b)

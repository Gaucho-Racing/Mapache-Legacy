<h1 align="center">
  <br>
  <img src="assets/mapache.png" alt="Mapache Logo" width="100">
  <br>
  Mapache (Legacy)
  <br>
</h1>

<p align="center">Gaucho Racing's real-time telemetry and data analytics platform.</p>

<div align="center">

[![build status](https://github.com/Gaucho-Racing/Mapache-Legacy/actions/workflows/build.yml/badge.svg)](https://github.com/Gaucho-Racing/Mapache-Legacy/actions/workflows/build.yml)
[![codecov](https://codecov.io/gh/Gaucho-Racing/Mapache-Legacy/graph/badge.svg?token=FTX4H3ZT5V)](https://codecov.io/gh/Gaucho-Racing/Mapache-Legacy)
![status: maintenance](https://img.shields.io/badge/status-maintenance-lightgrey)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)

</div>

<h3 align="center">
  <a href="https://mapache.gauchoracing.com"><b>Dashboard</b></a> &bull;
  <a href="docs/itc25.pdf"><b>Whitepaper</b></a> &bull;
  <a href="https://github.com/Gaucho-Racing/Mapache"><b>Mapache v4</b></a>
</h3>

> [!IMPORTANT]
> **This is Mapache v3, and it is in maintenance mode.** It still runs production at [mapache.gauchoracing.com](https://mapache.gauchoracing.com), so bug fixes and small changes are welcome here. All new feature work happens in the ground-up v4 rewrite at **[Gaucho-Racing/Mapache](https://github.com/Gaucho-Racing/Mapache)**.

<div align="center">
  <img src="assets/screenshots/session-editor-lap-analysis.jpg" alt="Session editor showing a GPS trace with lap timing over satellite imagery">
</div>

## Overview

Mapache streams telemetry off the car in real time, without a trackside base station. The on-car TCM decodes CAN traffic and publishes it over MQTT whenever it has LTE. When it doesn't, it caches frames locally and uploads them in batches later, so nothing is lost. In the cloud, Mapache decodes every frame into named signals, stores them in ClickHouse, and serves them to a web dashboard for live monitoring and post-session analysis.

The design is written up in our ITC 2025 paper, [*Mapache: An Intelligent, Real-Time Telemetry Platform for Formula SAE*](docs/itc25.pdf).

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/live-dashboard.png" alt="Live dashboard"></td>
    <td width="50%"><img src="assets/screenshots/signals-query-builder.png" alt="Signals explorer"></td>
  </tr>
  <tr>
    <td><b>Live dashboard.</b> Configurable widgets streaming the car's GPS position, wheel speed, pedals, and all 140 battery cells in real time.</td>
    <td><b>Signals explorer.</b> Build queries with chips or MQL and plot any decoded signal at down to 100&nbsp;ms resolution.</td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/sessions-list.png" alt="Sessions list"></td>
    <td><img src="assets/screenshots/live-signal-debugger.png" alt="Live signal debugger"></td>
  </tr>
  <tr>
    <td><b>Sessions.</b> Every run grouped by day, with duration, lap count, and best lap.</td>
    <td><b>Live debugger.</b> Every signal as it arrives, with raw values, age, and ingest stats over SSE or WebSocket.</td>
  </tr>
</table>

<sub>Screenshots are from a local stack with simulated GR26 data.</sub>

## Architecture

```mermaid
flowchart LR
    tcm["🏎️ TCM on the car<br/>CAN decode + LTE"]

    subgraph transport["Transport"]
        mqtt[("MQTT broker")]
        s3[("S3<br/>offline batches")]
    end

    subgraph ingest["Ingest"]
        gr26["gr26<br/>CAN → signals"]
        foreman["foreman<br/>job queue"]
    end

    subgraph store["Storage"]
        ch[("ClickHouse<br/>signals")]
        pg[("Postgres<br/>metadata")]
    end

    subgraph api["API services"]
        live["live<br/>SSE / WebSocket"]
        query["query<br/>analytics"]
        vehicle["vehicle<br/>vehicles · sessions · laps"]
        auth["auth<br/>Sentinel SSO"]
    end

    kerbecs{{"kerbecs<br/>API gateway"}}
    dash["📊 Dashboard"]

    tcm -- "live frames" --> mqtt
    tcm -- "parquet batches" --> s3
    mqtt --> gr26
    gr26 <-. "batch jobs" .-> foreman
    s3 -. "backfill" .-> gr26
    gr26 --> ch
    gr26 -- "live signals" --> mqtt
    mqtt --> live
    ch --> query
    pg --- vehicle
    pg --- auth
    api --- kerbecs
    kerbecs --- dash
```

### Ingest paths

```mermaid
sequenceDiagram
    autonumber
    participant TCM as TCM (car)
    participant MQ as MQTT
    participant GR as gr26
    participant CH as ClickHouse
    participant LV as live
    participant UI as Dashboard

    rect rgb(235, 245, 255)
    Note over TCM,UI: Online: real-time path
    TCM->>MQ: gr26/{vehicle}/{node}/{can_id}
    MQ->>GR: shared subscription
    GR->>CH: decoded signals
    GR->>MQ: query/live/{vehicle}/{signal}
    MQ->>LV: fan-out
    LV-->>UI: SSE / WebSocket stream
    end

    rect rgb(245, 240, 255)
    Note over TCM,CH: Offline: catch-up path
    TCM->>TCM: cache frames while LTE is down
    TCM->>MQ: batch-uploaded notice (file ULID)
    MQ->>GR: enqueue foreman ingest job
    GR->>CH: backfill from parquet batch in S3
    end
```

## Services

| Service | Language | What it does |
| --- | --- | --- |
| [`gr26`](gr26) | Go | Ingests GR26 CAN frames from MQTT, decodes them into signals, writes to ClickHouse, and republishes live updates. Also backfills offline parquet batches through foreman jobs |
| [`live`](live) | Go | Streams live signals to the dashboard over SSE and WebSocket |
| [`query`](query) | Python (FastAPI) | Signal catalog and analytics queries over ClickHouse |
| [`vehicle`](vehicle) | Go | Vehicles, sessions, laps, markers, and per-vehicle config |
| [`auth`](auth) | Go | Login and users through Sentinel SSO |
| [`dashboard`](dashboard) | React + Vite | The web app: live widgets, signal explorer, sessions, jobs |
| [`mapache-go`](mapache-go) / [`mapache-py`](mapache-py) | Go / Python | Shared libraries for message and signal encoding |
| [foreman](https://github.com/Gaucho-Racing/Foreman) | Go | Durable job queue used for batch ingest (separate repo) |
| [kerbecs](https://github.com/BK1031/Kerbecs) | Go | API gateway that routes `/api/*` to the services above (separate repo) |

[`gr24`](gr24), [`gr25`](gr25), and [`rigby`](rigby) hold ingest code and a simulator for earlier cars. None of them are deployed.

## Running locally

Requires Docker.

```sh
cp example.env .env
docker compose up --build
```

This starts every service plus local MQTT (NanoMQ), ClickHouse, and Postgres. In `.env`, point `DATABASE_*` and `CLICKHOUSE_*` at the bundled containers (`db:5432`, `clickhouse:9000`). Fill in the `SENTINEL_*` values to log in, or set `VITE_SKIP_AUTH_CHECK=true` on the dashboard to skip login. Backend auth checks are already off in dev.

Open the dashboard at http://localhost:5173. The gateway listens on http://localhost:10310.

## Releasing and deployment

Production runs on Gaucho Racing's on-prem Kubernetes cluster and is deployed through Argo CD from [Gaucho-Racing/infrastructure](https://github.com/Gaucho-Racing/infrastructure) (`kubernetes/gr-foundry/manifests/mapache-legacy`).

```sh
./scripts/release.sh 3.11.1               # services release: images + infra bump PR
./scripts/release.sh -t mapache-go 3.6.1  # Go library
./scripts/release.sh -t mapache-py 3.2.1  # Python library
```

A services release tags `v<version>`, which publishes `ghcr.io/gaucho-racing/mapache-legacy/<service>:<version>`. The `deploy` workflow then opens a bump PR in the infrastructure repo, and merging it rolls the cluster forward.

## Contributing

Bug fixes and maintenance only; new features belong in [Mapache v4](https://github.com/Gaucho-Racing/Mapache). Branch off `main` as `gh-username/fix-name`, use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), and open a pull request into `main`.

## License

Distributed under the MIT License. See [`LICENSE.txt`](LICENSE.txt).

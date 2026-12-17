# Replicated log

A master node accepts log messages over HTTP and replicates them to secondary nodes, with a tunable write concern, heartbeat-based failure detection and retries. A group study project for a distributed systems course, written in plain Python on `http.server` and `requests`.

## What it guarantees

- **Total order.** The master gives every message a sequence number under a lock, and each secondary stores the message at that position.
- **No gaps on read.** A secondary only returns the messages up to the first one it is still missing, so a client never sees message 3 before message 2.
- **Deduplication.** Replication is retried until it succeeds, so a secondary can receive the same message twice. Writing by sequence number makes the retry harmless.
- **Tunable write concern.** `?concern=N` is the number of nodes, the master included, that must hold the message before the client gets a reply. The default is a majority. With `concern=1` the master replies at once and replication continues in the background.
- **Quorum check.** The master refuses writes with a `500` when fewer than a majority of nodes are alive.

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Master
    participant S1 as Secondary 1
    participant S2 as Secondary 2

    C->>M: POST /?concern=2
    Note over M: quorum check, append, assign counter
    par replicate
        M->>S1: POST message with counter
        M->>S2: POST message with counter
    end
    S1-->>M: 200
    M-->>C: 200 with counter
    Note over M,S2: Secondary 2 is retried until it answers 200
```

- **Replication** (`replication_service.py`). One thread per secondary sends the message and retries without limit. A countdown latch releases the client as soon as enough secondaries have acknowledged.
- **Failure detection** (`hearbeats_service.py`). The master pings every secondary every 6 seconds and tracks it as `Healthy`, `Suspected` or `Unhealthy`. Replication to a node waits until it is `Healthy` again.
- **Retries** (`delay.py`). Fixed interval by default, or incremental or exponential back-off capped at 32 seconds, each with jitter and an immediate first retry.
- **Fault injection** (`secondary-server.py`). To make the retries visible, every secondary fails 30% of requests before saving, fails another 30% after saving, and delays its answer by up to 10 seconds. A request can switch this off, as shown below.

## Run it

Requires Docker with Compose.

```bash
docker-compose up --build
```

| Node | URL | What it serves |
| --- | --- | --- |
| Master | `http://localhost:8000/` | `POST` a message, `GET` all messages, `GET /health` for secondary statuses |
| Secondary 1 | `http://localhost:8001/` | `GET` the replicated messages |
| Secondary 2 | `http://localhost:8002/` | `GET` the replicated messages |

### Write and read

A plain write, with the random failures and delays left on:

```bash
curl -X POST -d '{"log": "message1"}' http://localhost:8000/
```

A write that waits for all three nodes, with fault injection switched off for this message:

```bash
curl -X POST "http://localhost:8000/?concern=3" \
  -d '{"log": "message2", "error before saving": 0, "error after saving": 0, "response_delay": 0}'
```

The master answers with the message and its sequence number, for example `"counter": 2`. Then read it back:

```bash
curl http://localhost:8000/          # master: every accepted message
curl http://localhost:8001/          # secondary 1: {"log_messages": ["message1", "message2"]}
curl http://localhost:8000/health    # {"http://secondary1:5000/": "Healthy", ...}
```

### Lose the quorum

```bash
docker-compose stop secondary1 secondary2
```

After about 15 seconds `/health` reports both secondaries as `Unhealthy`, and a write is refused:

```
{"error": "No quorum, only 1 nodes alive"}
```

## Master options

Set in the `command` of the `master` service in `docker-compose.yml`.

| Option | Default | Meaning |
| --- | --- | --- |
| `-s`, `--secondaries` | none | Internal address of a secondary; repeat for each one |
| `-p`, `--port` | 8000 | Port the master listens on |
| `-hd`, `--heartbeat_delay` | 6 | Seconds between heartbeats |
| `-rs`, `--retry_strategy_name` | `interval` | `interval`, `incremental` or `exponential` |
| `-rd`, `--retry_delay` | 1 | Seconds between retries for the `interval` strategy |

## Known limitations

- **In-memory only.** A restarted node starts empty. A restarted secondary is not sent the messages it had already acknowledged, so it does not catch up.
- **Single master.** There is no leader election; if the master stops, writes stop.
- **Reads are not linearizable.** The master returns a message before it is replicated, and a secondary can lag behind.
- **No client timeout.** A write blocks until its write concern is met.

## Authors

- Yurii Budzyn
- Anastasia Holovenko
- Mykola Melnychuk

## License

MIT

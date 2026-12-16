# Networked embedded sensor monitor

This Python gateway turns simulator, replay or serial readings into a live FastAPI
dashboard. It tracks device freshness, bounded history and fault transitions.
WebSocket clients have separate queues so a slow browser cannot block acquisition.

## Start a local simulator

Run from the repository root with Python 3.11+ in a virtual environment.

```sh
python -m pip install -e ".[dev]"
python -m sensor_monitor serve
```

Open [the dashboard](http://127.0.0.1:8000) or [interactive API](http://127.0.0.1:8000/docs).
Select `over_temperature` and then `normal`. Look for one active alert and one
recovery event. The WebSocket stream is at `/ws/telemetry`.

![Dashboard](docs/dashboard.png)

## What to inspect

| Question | Where to look |
| --- | --- |
| Is data arriving? | `GET /api/v1/snapshot` includes device health and counters. |
| What changed? | `GET /api/v1/alerts?limit=5` returns newest transitions first. |
| What led up to it? | `GET /api/v1/devices/{id}/readings?limit=10` returns the latest window in time order. |
| Can an old frame make a stale device look healthy? | [Session rules](docs/PROTOCOL.md) reject duplicate, backward and half-range jumps. |

History queries copy just the requested window from the deque. Version 2 adds a
persisted producer boot counter. The gateway forgets its in-memory baseline on restart.
For standalone FreeRTOS NDJSON, use the [capture bridge](docs/BRIDGE.md) before replay.

## Verify

```sh
python -m ruff check src tests scripts
python -m pytest -q --cov=sensor_monitor
```

On December 16, 199 tests passed with 97.53% combined line and branch coverage.
The [60,000-frame host soak](docs/SOAK_TEST.md) is a separate recorded run.
Serial reconnect tests use mocks. Keep the unauthenticated demo on a trusted network.

[Protocol, API and source modes](REFERENCE.md) · [Deployment](REFERENCE.md#deployment) ·
[Hardware checklist](docs/HARDWARE_VALIDATION.md) · [Security](SECURITY.md) · [License](LICENSE)

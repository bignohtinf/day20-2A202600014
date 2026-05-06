# Track 02 — llama-server Load Test Results

Results recorded from manual locust runs on port 8081.

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|---|---|---|---|---|---|
| 10 | 2.01 | 3500 | 5100 | 5500 | 0 |
| 50 | 1.96 | 22000 | 25000 | 26000 | 0 |

## Observation
As concurrency increased from 10 to 50, throughput remained stable at ~2 RPS, but latency increased by ~6x. This indicates the server's compute capacity (RTX 4060) is fully saturated, leading to request queuing.

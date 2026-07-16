# 📈 Actuator & Micrometer — Spring Boot health + metrics, live

An interactive, single-file model of **Spring Boot Actuator** and **Micrometer** that runs entirely in your browser — no backend, no build step.

**▶ Live:** https://dev48v.github.io/actuator-metrics/

Most tutorials show you the `/actuator/health` JSON and a wall of Prometheus text and leave it there. This makes the three moving parts *move* so the concepts stick.

## What it shows

- **`/actuator/health`** — an aggregate status rolled up from component checks (`db`, `diskSpace`, `ping`, `redis`). Flip any component **DOWN** and the top-level status turns **DOWN** — because health reports the **worst** component. That aggregate is exactly what a load balancer's readiness probe reads.
- **Micrometer meter types** — the ones you actually reach for:
  - **Counter** (`http.server.requests`) — monotonically increasing total.
  - **Gauge** (`jvm.memory.used`, `system.cpu.usage`) — a value sampled live; it can go up *or* down.
  - **Timer** (request latency) — count + mean + max + p95 + a latency histogram.
  - **DistributionSummary** (`http.response.size`) — like a Timer, but for event magnitudes that aren't time.
- **`/actuator/prometheus`** — the same numbers rendered in the real exposition format (`# HELP` / `# TYPE` / `metric{labels} value`) a Prometheus server scrapes.

## Try it

1. Hit **send HTTP request** a few times — watch the Counter climb and the Timer record each latency into the histogram.
2. Turn on **auto traffic** to see the meters under continuous load.
3. On the health tab, flip **db → DOWN** — the aggregate goes DOWN, and new requests start failing (5xx), which shows up in the Counter split and Timer tail.
4. Open the **Prometheus** tab to read the scrape output.

Meter types, health aggregation, and the Prometheus exposition format match the real endpoints; the numbers are simulated so it runs offline.

## Run locally

It's one file. Open `index.html`, or:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## License

MIT © 2026 [dev48v](https://github.com/dev48v) — [dev48v.infy.uk](https://dev48v.infy.uk)

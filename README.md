# nifi-nar-silentpulse

Apache NiFi flow templates for integrating with [SilentPulse](https://silentpulse.io) security monitoring.

**SilentPulse monitors your security telemetry pipeline.** When your NiFi flows stop seeing data from a host, SilentPulse fires an alert before your SIEM goes blind.

## How It Works

A lightweight monitoring branch forks off your existing NiFi pipeline, extracts hostnames from FlowFiles, batches them in 5-minute windows, and POSTs to the SilentPulse webhook endpoint — using only **native NiFi processors**, no custom code required.

```
Your NiFi Pipeline
       │
       ├──► [main flow continues unchanged]
       │
       └──► SilentPulse Monitoring Branch
              UpdateAttribute → ExtractHostname → ReplaceText
              → MergeContent (5 min batch) → ReplaceText (JSON)
              → InvokeHTTP → POST /api/v1/webhooks/{pulse_id}/ingest
```

## Quick Start

### Prerequisites

- Apache NiFi 2.x (templates are NiFi 2.x flow definitions, tested on 2.0.0)
- A SilentPulse account with a configured flow and integration point
- Your **Pulse ID** (UUID) from the SilentPulse flow configuration

### 1. Get Your Pulse ID

1. Log in to SilentPulse → **Flows**
2. Open your flow → select the integration point you want to monitor via NiFi
3. Copy the **Pulse ID** (shown as a UUID on the integration point card)

### 1b. Issue an Ingest Token

On the pulse page in SilentPulse, open the **Ingest Token** card and click **Issue token** (analyst or admin role). Copy the `sp_pit_...` value: it is shown once and only its hash is stored. The token opens only this pulse. **Rotate** replaces it (the old value stops working at once) and **Revoke** disables it. Production installs reject unauthenticated ingest requests, so the token is required.

### 2. Import a Template

Choose the template that matches your pipeline:

| Template | Use When |
|----------|----------|
| [`silentpulse-syslog-monitor.json`](templates/silentpulse-syslog-monitor.json) | Your FlowFiles contain RFC 3164 syslog (hostname in field 3) |
| [`silentpulse-json-monitor.json`](templates/silentpulse-json-monitor.json) | Your FlowFiles are JSON logs with a `hostname`, `host`, or `computer` field |
| [`silentpulse-generic-monitor.json`](templates/silentpulse-generic-monitor.json) | Other formats — you specify which FlowFile attribute holds the hostname |

**NiFi 2.x:** drag a **Process Group** onto the canvas → upload (Import from file) → select the JSON file

### 3. Configure Parameters

Set these in the **SilentPulse Parameters** context:

| Parameter | Example | Description |
|-----------|---------|-------------|
| `SP_API_URL` | `https://api.silentpulse.io` | SilentPulse API base URL |
| `SP_PULSE_ID` | `550e8400-e29b-41d4...` | Pulse UUID from step 1 |
| `SP_INGEST_TOKEN` | `sp_pit_...` | Pulse ingest token from step 1b (sensitive; sent as `Authorization: Bearer`) |

### 4. Connect to Your Pipeline

Add a connection from any processor in your existing pipeline to the **SilentPulse Monitor** input port. The monitoring branch runs in parallel — your main flow is unaffected.

### 5. Start and Verify

Start all processors in the SilentPulse Monitor group. Within 5 minutes, you should see hosts appearing in SilentPulse under your flow's integration point.

## Templates

### `silentpulse-syslog-monitor.json`

Extracts the hostname from RFC 3164 syslog format:
```
<134>Feb 25 10:30:00 webserver01 sshd[1234]: Accepted password...
                    ^^^^^^^^^^^^ extracted as hostname
```

Uses `ExtractText` with regex: `^<\d+>[A-Za-z]{3}\s+\d+\s+\d+:\d+:\d+\s+(?P<hostname>[^\s]+)\s`

### `silentpulse-json-monitor.json`

Extracts hostname from JSON logs. Tries fields in priority order:
1. `$.hostname`
2. `$.host`
3. `$.computer`

Uses `EvaluateJsonPath` for extraction.

### `silentpulse-generic-monitor.json`

Maps any existing FlowFile attribute to `sp.hostname`. Edit `sp.hostname` in **SP - Set Pulse Metadata** to reference the attribute in your flow (default `${'hostname'}`; e.g. `${host}`, `${'source.ip'}`). Quote names that contain dots or clash with Expression Language functions such as `hostname`.

## Documentation

- [Setup Guide](docs/setup-guide.md) — step-by-step installation and configuration
- [Processor Reference](docs/processor-reference.md) — why each native processor was chosen
- [Troubleshooting](docs/troubleshooting.md) — common issues and resolutions

## Architecture Decision

We deliberately use **only native NiFi processors** (no custom NAR). This means:

- **Zero compilation** — no Java/Maven required
- **Standard processors only** — everything comes from `nifi-standard-nar` and `nifi-update-attribute-nar`
- **Zero maintenance** — no version-specific NAR artifacts
- **Instant deploy** — import template, configure 3 parameters, done

The SilentPulse webhook endpoint handles deduplication in Redis, so no caching in NiFi is needed. Aggregate EPS is computed as `batch_size / window_seconds` from MergeContent batches.

## Contributing

Issues and PRs welcome. For the SilentPulse backend, see the main [silentpulse](https://github.com/silentpulse-io/silentpulse) repository.

## License

Apache License 2.0 — see [LICENSE](LICENSE).

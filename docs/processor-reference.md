# SilentPulse NiFi Integration — Processor Reference

This document describes each Apache NiFi processor used in the SilentPulse monitoring branch templates, explains why it is used, and documents the key configuration properties you may need to adjust.

---

## Pipeline Overview

```
[Input Port]
     │
     ▼
UpdateAttribute          ← sets sp.pulse_id, sp.api_url, sp.template
     │ success
     ▼
[Hostname Extractor]     ← varies by template (see below)
     │ matched / success
     ▼
ReplaceText              ← replaces FlowFile content with hostname only
     │ success
     ▼
MergeContent             ← batches up to 500 FlowFiles OR 5-minute window
     │ merged
     ▼
ReplaceText              ← formats batch as {"hostnames": [...]}
     │ success
     ▼
InvokeHTTP               ← POST /api/v1/webhooks/{pulse_id}/ingest
```

---

## 1. UpdateAttribute — Set Pulse Metadata

**Processor class**: `org.apache.nifi.processors.attributes.UpdateAttribute`
**NAR**: `nifi-update-attribute-nar`

### Purpose

Sets SilentPulse-specific FlowFile attributes on every event entering the monitoring branch. These attributes travel with the FlowFile through the entire branch and are used later to construct the API URL and authorization header.

### Why UpdateAttribute

UpdateAttribute is the standard NiFi mechanism for adding or overriding FlowFile attributes. It supports NiFi Expression Language and, critically, **Parameter Context references** (`#{PARAM_NAME}`), which means the pulse ID and API URL can be changed in one place without touching individual processors.

### Key properties

| Property name (as set) | Value | Purpose |
|---|---|---|
| `sp.pulse_id` | `#{SP_PULSE_ID}` | References the SP_PULSE_ID parameter; injected into the InvokeHTTP URL |
| `sp.api_url` | `#{SP_API_URL}` | References the SP_API_URL parameter; base URL for webhook calls |
| `sp.template` | `syslog-monitor` (varies) | Informational; useful for debugging in Data Provenance |
| `sp.hostname` | (generic template only) `${'hostname'}` | Copies the value of a dynamically-named attribute into `sp.hostname` |

### Relationships

| Relationship | Description |
|---|---|
| `success` | Always routed here after attributes are applied |

### Tuning notes

- **Concurrent tasks**: Keep at 1 unless you have a very high FlowFile rate and CPU headroom. UpdateAttribute is fast enough that a single thread is almost never the bottleneck.
- No scheduling adjustments needed; this processor runs event-driven at 0 sec.

---

## 2. Hostname Extractor (varies by template)

### 2a. ExtractText — Syslog Template

**Processor class**: `org.apache.nifi.processors.standard.ExtractText`
**NAR**: `nifi-standard-nar`

#### Purpose

Reads the FlowFile content and applies one or more regular expressions to extract named capture groups into FlowFile attributes.

#### Why ExtractText

Syslog messages (RFC 3164) carry structured data in a fixed positional format within the message text itself. The hostname is not available as a pre-parsed attribute in most NiFi syslog flows — it must be extracted from raw content. ExtractText is the correct tool for content-based regex extraction in NiFi.

#### Regex used

```
^<\d+>[A-Za-z]{3}\s+\d+\s+\d+:\d+:\d+\s+(?P<hostname>[^\s]+)\s
```

Breaking down the RFC 3164 match:

| Pattern | Matches |
|---|---|
| `^<\d+>` | Priority field, e.g. `<34>` |
| `[A-Za-z]{3}\s+\d+\s+` | Month and day, e.g. `Oct  1 ` |
| `\d+:\d+:\d+\s+` | Timestamp, e.g. `22:14:15 ` |
| `(?P<hostname>[^\s]+)` | **Hostname** — first non-space token after timestamp |
| `\s` | Space after hostname |

The named capture group `hostname` maps to the FlowFile attribute `sp.hostname`.

#### Key properties

| Property | Value | Notes |
|---|---|---|
| `Enable Multiline mode` | `true` | Required if content spans multiple lines |
| `Maximum Buffer Size` | `1 MB` | Increase if syslog messages exceed 1 MB (unusual) |
| `sp.hostname` | (the regex above) | Property name = attribute name; value = regex |

#### Relationships

| Relationship | Behavior |
|---|---|
| `matched` | FlowFile had at least one successful regex match — routed forward |
| `unmatched` | No regex matched — **auto-terminated** (non-syslog content is silently discarded) |

---

### 2b. EvaluateJsonPath — JSON Log Template

**Processor class**: `org.apache.nifi.processors.standard.EvaluateJsonPath`
**NAR**: `nifi-standard-nar`

#### Purpose

Parses the FlowFile content as JSON and evaluates JSONPath expressions to extract values into FlowFile attributes.

#### Why EvaluateJsonPath

JSON logs have structured, addressable fields. JSONPath extraction is more reliable than regex on structured data because it is schema-aware and handles whitespace variations, field ordering, and nested structures correctly.

#### JSONPath expressions used

| Attribute | JSONPath | Common source |
|---|---|---|
| `sp.hostname` | `$.hostname` | Most structured log formats |
| `sp.hostname_host` | `$.host` | Elastic Beats, Logstash |
| `sp.hostname_computer` | `$.computer` | Windows Event Log |

After EvaluateJsonPath, a second **UpdateAttribute** processor applies fallback logic:

```
sp.hostname = sp.hostname  (if non-empty)
            OR sp.hostname_host  (if non-empty)
            OR sp.hostname_computer  (if non-empty)
            OR 'unknown'
```

#### Key properties

| Property | Value | Notes |
|---|---|---|
| `Destination` | `flowfile-attribute` | Writes extracted values to attributes (not content) |
| `Path Not Found Behavior` | `ignore` | Missing fields set the attribute to empty string rather than routing to failure |
| `Return Type` | `auto-detect` | Returns the raw string value of the JSON field |

#### Relationships

| Relationship | Behavior |
|---|---|
| `matched` | At least one JSONPath expression matched |
| `unmatched` | No expressions matched — forwarded to UpdateAttribute for fallback |
| `failure` | Invalid JSON — **auto-terminated** |

---

### 2c. UpdateAttribute — Generic Template

**Processor class**: `org.apache.nifi.processors.attributes.UpdateAttribute`
**NAR**: `nifi-update-attribute-nar`

#### Purpose

Uses NiFi Expression Language to copy an existing FlowFile attribute into `sp.hostname`. The attribute is set directly in the `sp.hostname` property of **SP - Set Pulse Metadata**.

#### Why UpdateAttribute for generic pipelines

When the hostname is already available as a FlowFile attribute (set by an upstream processor, NiFi source processor, or a schema-mapped record reader), there is no need to parse content. UpdateAttribute with an attribute reference provides a zero-code, configuration-only solution.

#### Expression used

```
${'hostname'}
```

Change it to the attribute your pipeline sets, e.g. `${host}` or `${'syslog.hostname'}`. Quote the name when it contains dots or matches an Expression Language function: `${hostname}` without quotes calls the `hostname()` function (the NiFi node's name) and does not validate. A parameter cannot supply the attribute name, because a parameter referenced inside an expression is inserted as a literal value.

#### When to use this template

- The hostname is set by a ListenSyslog processor's `syslog.hostname` attribute
- The hostname is set by a ConsumeKafka processor's message key attribute
- A schema-mapped RecordReader has already parsed structured logs into attributes
- A custom NiFi processor or NAR sets a hostname attribute as part of its output

---

## 3. ReplaceText — Content = Hostname Only

**Processor class**: `org.apache.nifi.processors.standard.ReplaceText`
**NAR**: `nifi-standard-nar`

### Purpose

Replaces the entire FlowFile content with just the value of the `sp.hostname` attribute. After this step, each FlowFile is a tiny text file containing only the hostname string (e.g. `webserver01`).

### Why discard the original content

The original FlowFile content (full syslog message, JSON log, etc.) may be megabytes in size. MergeContent batches FlowFiles in memory before writing them. Discarding the payload before batching reduces heap pressure by several orders of magnitude and prevents the monitoring branch from becoming a memory bottleneck.

### Key properties

| Property | Value | Notes |
|---|---|---|
| `Replacement Strategy` | `Always Replace` | Replaces everything regardless of the search regex |
| `Evaluation Mode` | `Entire text` | Treats the whole FlowFile as one unit |
| `Regular Expression` | `(?s)(.*)` | Matches the entire content |
| `Replacement Value` | `${sp.hostname}` | The extracted hostname attribute |

### Relationships

| Relationship | Behavior |
|---|---|
| `success` | Content replaced successfully |
| `failure` | Auto-terminated |

---

## 4. MergeContent — Batch Hostnames

**Processor class**: `org.apache.nifi.processors.standard.MergeContent`
**NAR**: `nifi-standard-nar`

### Purpose

Accumulates individual hostname FlowFiles (each a few bytes) into a single batched FlowFile containing all hostnames separated by newlines. The bin is released when either 500 FlowFiles have accumulated **or** 5 minutes have elapsed.

### Why batch before sending

Sending one HTTP request per FlowFile would create enormous API load at high pipeline throughput. Batching reduces the number of HTTP calls by up to 500x while introducing at most a 5-minute latency — acceptable for a visibility monitoring use case.

The SilentPulse API accepts batches of hostnames in a single POST body, making batching the intended integration pattern.

### Key properties

| Property | Value | Tuning guidance |
|---|---|---|
| `Merge Strategy` | `Bin-Packing Algorithm` | Standard strategy for collecting N items |
| `Merge Format` | `Binary Concatenation` | Concatenates raw bytes; combined with the demarcator produces newline-separated output |
| `Correlation Attribute Name` | `sp.pulse_id` | Ensures each pulse ID gets its own independent batch |
| `Minimum Number of Entries` | `1` | Release bin even if only 1 FlowFile arrived (relies on Max Bin Age for low-volume pipelines) |
| `Maximum Number of Entries` | `500` | Upper bound per batch; increase for very high-volume pipelines |
| `Max Bin Age` | `5 min` | Maximum wait time before releasing a partial bin; decrease to `1 min` for fresher data |
| `Maximum Group Size` | `1 MB` | Safety cap; 500 hostnames are well under 1 MB |
| `Delimiter Strategy` / `Demarcator File` | `Text` / `\n` | Newline between hostnames; parsed by the next ReplaceText processor |

### Relationships

| Relationship | Behavior |
|---|---|
| `merged` | Released bin — forwarded to ReplaceText for JSON formatting |
| `original` | Individual input FlowFiles after merging — **auto-terminated** |
| `failure` | Auto-terminated |

### Tuning notes

- **Low-volume pipelines** (< 100 events/5 min): The time-based trigger (`Max Bin Age`) governs release. SilentPulse will receive a batch every 5 minutes even with very few hosts.
- **High-volume pipelines** (> 500 events/5 min): The count trigger (`Maximum Number of Entries`) governs release. Multiple batches per 5-minute window will be sent. This is expected and handled correctly by the SilentPulse API.
- **Multiple pulse IDs on one NiFi cluster**: The `Correlation Attribute Name = sp.pulse_id` ensures each pulse has its own independent bin and is not mixed with others.

---

## 5. ReplaceText — Format JSON Payload

**Processor class**: `org.apache.nifi.processors.standard.ReplaceText`
**NAR**: `nifi-standard-nar`

### Purpose

Transforms the newline-delimited hostname list produced by MergeContent into the JSON payload format expected by the SilentPulse ingest API.

**Input** (from MergeContent):
```
webserver01
dbhost02
appnode03
```

**Output** (after ReplaceText):
```json
{"hostnames": ["webserver01", "dbhost02", "appnode03"]}
```

### Why a second ReplaceText instead of a scripted processor

ReplaceText with NiFi Expression Language string functions (`replaceAll`) is sufficient for this simple transformation and requires no additional NAR or language runtime. It keeps the template compatible with any NiFi 1.23+/2.x installation without custom JARs.

### Key properties

| Property | Value | Notes |
|---|---|---|
| `Replacement Strategy` | `Regex Replace` | Applies the search regex against the content |
| `Evaluation Mode` | `Entire text` | Treats the merged content as one string |
| `Regular Expression` | `(?s)^(.*)$` | Captures everything into group 1 |
| `Replacement Value` | `{"hostnames": ["${'$1':replaceAll('\n', '", "'):replaceAll('\r', '')}"]}` | Wraps the list in JSON array syntax; `'$1'` (quoted) is the capture group |

### Relationships

| Relationship | Behavior |
|---|---|
| `success` | JSON payload produced |
| `failure` | Auto-terminated |

---

## 6. InvokeHTTP — POST to Webhook

**Processor class**: `org.apache.nifi.processors.standard.InvokeHTTP`
**NAR**: `nifi-standard-nar`

### Purpose

Sends the JSON hostname batch to the SilentPulse ingest webhook via HTTP POST.

**Endpoint**: `POST {SP_API_URL}/api/v1/webhooks/{SP_PULSE_ID}/ingest`

**Request headers**:
```
Content-Type: application/json
Authorization: Bearer <SP_INGEST_TOKEN>
```

**Request body**:
```json
{"hostnames": ["host1", "host2", ...]}
```

### Why InvokeHTTP

InvokeHTTP is the standard NiFi processor for outbound HTTP/HTTPS calls. It supports modern TLS, proxy configuration, response code routing, and attribute-based URL construction — all required by the SilentPulse integration.

### Key properties

| Property | Value | Notes |
|---|---|---|
| `HTTP Method` | `POST` | Required by the SilentPulse ingest API |
| `HTTP URL` | `${sp.api_url}/api/v1/webhooks/${sp.pulse_id}/ingest` | Constructed from FlowFile attributes set by UpdateAttribute |
| `Request Content-Type` | `application/json` | Required by the SilentPulse ingest API |
| `Authorization` | `Bearer #{SP_INGEST_TOKEN}` | Dynamic property sent as a request header. It is declared **sensitive**, which NiFi requires before a property may reference the sensitive `SP_INGEST_TOKEN` parameter |
| `Connection Timeout` | `10 secs` | Increase if your NiFi nodes have high latency to the API |
| `Socket Read Timeout` | `15 secs` | Increase if the API is slow to respond (unusual) |
| `Proxy Configuration Service` | (none) | Set a proxy controller service if NiFi reaches the API through a proxy |

Any other dynamic property on InvokeHTTP is sent as an HTTP header, so keep property names exactly as above.

### Relationships

| Relationship | Behavior |
|---|---|
| `Response` | HTTP 2xx — **auto-terminated** (success, no action needed) |
| `Failure` | Network error or HTTP 5xx — looped back to InvokeHTTP for one retry; expires after 1 hour |
| `No Retry` | HTTP 4xx — **auto-terminated** (configuration error; see troubleshooting guide) |
| `Original` | The original request FlowFile — **auto-terminated** |
| `Retry` | Auto-terminated |

### Retry behaviour

The `Failure` relationship is connected back to `InvokeHTTP` itself. FlowFiles in this self-loop expire after **1 hour** (`flowFileExpiration: 1 hour` on the connection). This provides automatic retry on transient network issues without creating an unbounded queue.

For production deployments, consider routing `Failure` to a dedicated **PutFile** or **PublishKafka** processor to durably record failures for later analysis rather than relying on the in-memory self-loop.

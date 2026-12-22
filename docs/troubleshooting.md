# SilentPulse NiFi Integration — Troubleshooting Guide

This guide covers the most common problems encountered when deploying the SilentPulse NiFi monitoring branch templates.

---

## Quick Diagnostics Checklist

Before diving into specific issues, run through this checklist:

1. Are all processors in the monitoring process group in the **Running** state? (Right-click the group → Start)
2. Are there any red **bulletins** on processors? Click them to read the error message.
3. Has at least **5 minutes** elapsed since starting? MergeContent holds batches for up to 5 minutes before releasing.
4. Does the NiFi node have outbound network access to `api.silentpulse.io:443`?
5. Are the three required parameters (`SP_API_URL`, `SP_PULSE_ID`, `SP_INGEST_TOKEN`) set in the Parameter Context?

---

## Issue: Connection Refused / Network Unreachable

### Symptoms

- Bulletins on **SP - POST to Webhook** (InvokeHTTP) with messages like:
  - `Connection refused`
  - `Connection timed out`
  - `Unable to connect`
  - `Network is unreachable`
- FlowFiles accumulate in the queue before InvokeHTTP with high count

### Cause

The NiFi node cannot reach `api.silentpulse.io` on port 443.

### Resolution steps

**1. Verify the API URL parameter**

In the NiFi UI, go to **Parameter Contexts → SilentPulse Parameters**. Confirm `SP_API_URL` is set to:

```
https://api.silentpulse.io
```

Common mistakes: trailing slash (`https://api.silentpulse.io/`), wrong scheme (`http://`), or a typo in the domain.

**2. Test network connectivity from the NiFi host**

SSH to the NiFi server and run:

```bash
curl -v https://api.silentpulse.io/health
```

Expected: HTTP 200 response. If this fails, the issue is network-level (firewall, DNS, proxy) — not a NiFi configuration problem.

**3. Configure an HTTP proxy (if required)**

If outbound traffic must route through a proxy:

1. Double-click **SP - POST to Webhook**
2. Set **Proxy Configuration Service** to a `StandardProxyConfigurationService` with your proxy type, host and port
3. Click **Apply**

**4. Check TLS/SSL**

If your organization uses TLS inspection (SSL interception), the proxy may present a custom CA certificate. You may need to import that certificate into the Java truststore used by NiFi:

```bash
keytool -import -alias corp-proxy-ca \
  -keystore $NIFI_HOME/conf/truststore.jks \
  -file /path/to/ca-cert.pem
```

Restart NiFi after modifying the truststore.

---

## Issue: 401 Unauthorized

### Symptoms

- Bulletins on **SP - POST to Webhook** with messages like:
  - `HTTP Error Code: 401`
  - `Unauthorized`
- FlowFiles route to the `No Retry` relationship (auto-terminated) — no retry attempted

### Cause

The `SP_INGEST_TOKEN` parameter is missing, belongs to another pulse, or the token was rotated or revoked in SilentPulse. A personal access token or API key does not work here: the endpoint accepts only the pulse's ingest token (or an HMAC signature).

### Resolution steps

**1. Verify the token parameter**

In **Parameter Contexts → SilentPulse Parameters**, check `SP_INGEST_TOKEN`. Because it is marked **sensitive**, NiFi displays it as `********`. You must re-enter the value to update it.

**2. Regenerate the token in SilentPulse**

1. Log in to the SilentPulse UI at `https://app.silentpulse.io`
2. Open the pulse that matches `SP_PULSE_ID`
3. In the **Ingest Token** card click **Rotate** (or **Issue token** if there is none)
4. Copy the new token immediately (it is only shown once)
5. Update `SP_INGEST_TOKEN` in the NiFi Parameter Context

**3. Check token format**

The token must be entered as the raw token value, **not** prefixed with `Bearer`. The InvokeHTTP processor prepends `Bearer ` automatically via the `Authorization` property:

```
Authorization: Bearer #{SP_INGEST_TOKEN}
```

If you have entered `Bearer sp_pit_...` in the parameter, remove the `Bearer ` prefix.

**4. Enable response logging temporarily**

To see the full API error response:

1. Double-click **SP - POST to Webhook**
2. Set **Response Generation Required** to `true`
3. Connect the `Response` relationship to a **LogAttribute** processor
4. Start LogAttribute and check the NiFi logs for the response body

Remember to revert these changes after debugging.

---

## Issue: 400 Bad Request — Pulse ID Not Found

### Symptoms

- Bulletins on **SP - POST to Webhook** with messages like:
  - `HTTP Error Code: 400`
  - `Bad Request`
- The SilentPulse UI shows no data for the pulse
- FlowFiles route to `No Retry` (auto-terminated)

### Cause

The `SP_PULSE_ID` parameter contains an incorrect or non-existent pulse ID, or the pulse has been deleted from SilentPulse.

### Resolution steps

**1. Verify the pulse ID**

In **Parameter Contexts → SilentPulse Parameters**, check `SP_PULSE_ID`. It must be a valid UUID (e.g. `a1b2c3d4-e5f6-7890-abcd-ef1234567890`).

Common mistakes: extra spaces, truncated UUID, wrong environment (staging vs. production pulse ID).

**2. Confirm the pulse exists in SilentPulse**

1. Log in to the SilentPulse UI
2. Navigate to **Flows** → your Flow → **Integration Points**
3. Confirm the pulse ID shown there exactly matches what is in `SP_PULSE_ID`

**3. Check the constructed URL**

Use **Data Provenance** on a FlowFile that failed:

1. In the NiFi UI, click the Data Provenance icon (top-right menu)
2. Search for events on the `sp-proc-*-006` processor (InvokeHTTP)
3. Click on a SEND event and view the **Details** → **Request URL**
4. Verify the URL is correctly formed: `https://api.silentpulse.io/api/v1/webhooks/<your-uuid>/ingest`

---

## Issue: No Data Appearing in SilentPulse

### Symptoms

- No bulletins or errors on any processor
- Queue counts appear to flow through normally
- SilentPulse UI shows no active hosts or stale "Last Seen" timestamps

### Cause A: sp.hostname attribute is empty

The hostname extractor did not successfully populate `sp.hostname`.

**Resolution**:

1. Use **Data Provenance** to inspect a FlowFile that passed through **SP - Content = Hostname** (ReplaceText)
2. View the FlowFile content after the processor — it should contain a hostname string
3. If the content is empty:
   - **Syslog template**: The syslog message format does not match RFC 3164. Check if your messages use a different timestamp or priority format. Use a **LogAttribute** + **ExtractText** to test your specific regex.
   - **JSON template**: None of the three JSONPath expressions (`$.hostname`, `$.host`, `$.computer`) matched a field in your log events. Use **EvaluateJsonPath** to test additional field names, or switch to the generic template.
   - **Generic template**: `sp.hostname` in **SP - Set Pulse Metadata** references an attribute that does not exist on your FlowFiles (or is unquoted although it contains dots or is named `hostname`). Use **LogAttribute** on an upstream processor to see all attribute names.

### Cause B: MergeContent is never releasing

If queue counts are building up before MergeContent but the merged queue is always empty.

**Resolution**:

See the dedicated section: [MergeContent Never Releasing](#issue-mergecontent-never-releasing).

### Cause C: InvokeHTTP is succeeding but data is not visible

The HTTP call returns 2xx but SilentPulse does not show the data.

**Resolution**:

1. Enable response body logging on InvokeHTTP (see 401 section above)
2. Check the API response body for warning messages
3. Verify the `Content-Type: application/json` header is being sent
4. Verify the JSON payload is well-formed by enabling **Response Generation Required** and inspecting the response via LogAttribute

### Cause D: The monitoring branch is not receiving FlowFiles

The input port has 0 FlowFiles received.

**Resolution**:

1. Open the NiFi canvas and verify a connection exists between your main pipeline and the SilentPulse process group input port
2. Check the connection's queue — if it is always empty, the source processor may not be running or its relationship is not connected to the monitoring port
3. Verify the source processor's `success` relationship is connected to both your downstream processor and the monitoring input port

---

## Issue: MergeContent Never Releasing

### Symptoms

- FlowFiles accumulate in the queue before **SP - Batch Hostnames** (MergeContent)
- The queue after MergeContent (to ReplaceText) is always empty or rarely receives FlowFiles
- The processor is running (green play icon) but nothing passes through

### Cause A: Minimum Number of Entries not reached and Max Bin Age has not elapsed

MergeContent will not release a bin until at least `Minimum Number of Entries` FlowFiles have arrived AND either `Maximum Number of Entries` is reached or `Max Bin Age` elapses.

If `Minimum Number of Entries` is greater than 1 and the pipeline is very low volume, it is possible no bin is ever released.

**Resolution**:

Check the MergeContent configuration:

- **Minimum Number of Entries**: Set to `1` (the templates default to this)
- **Max Bin Age**: Confirm it is set to `5 min` (or your desired interval)

The combination of `Minimum Number of Entries = 1` and `Max Bin Age = 5 min` means: "release after 5 minutes even if only 1 FlowFile arrived."

**To force a release immediately** (for testing):

1. Right-click **SP - Batch Hostnames**
2. Select **Terminate**
3. Right-click it again and select **Start**

Terminating the processor flushes any open bins and routes them to the `merged` relationship.

### Cause B: Correlation Attribute Name mismatch

If `Correlation Attribute Name` is set to `sp.pulse_id` but the FlowFiles entering MergeContent do not have a `sp.pulse_id` attribute, NiFi treats them as having no correlation value and may create a large number of small bins.

**Resolution**:

1. Use Data Provenance to inspect a FlowFile entering MergeContent
2. Verify the `sp.pulse_id` attribute is present and has a non-empty value
3. If absent, the upstream UpdateAttribute processor may not be running, or the parameter is not set

### Cause C: Back-pressure on the outbound connection

If the queue after MergeContent has reached its back-pressure threshold (default 10,000 FlowFiles or 1 GB), MergeContent will stop releasing bins.

**Resolution**:

Check the queue between MergeContent and ReplaceText. If it is full:

1. Verify **SP - Format JSON Payload** (ReplaceText) is running
2. Verify **SP - POST to Webhook** (InvokeHTTP) is running and not stuck in a retry loop
3. If InvokeHTTP is retrying indefinitely, check for API connectivity issues (see connection refused / 401 / 400 sections above)

---

## Issue: FlowFiles Building Up in Failure Self-Loop

### Symptoms

- The connection from InvokeHTTP `Failure` back to itself shows a growing queue count
- Bulletins appear repeatedly on InvokeHTTP

### Cause

InvokeHTTP is encountering persistent failures (network error or 5xx API response). Failed FlowFiles are re-queued in the self-loop connection, which has a 1-hour expiration.

### Resolution

1. Identify the root cause using the bulletin messages on InvokeHTTP
2. If it is a transient API outage, FlowFiles will expire after 1 hour without intervention — no action needed
3. If it is a persistent error, drain the queue:
   - Right-click the self-loop connection
   - Select **Empty Queue**
4. Fix the underlying cause (see connection refused, 401, or 400 sections above)
5. For production environments, consider routing `Failure` to a **PutFile** processor to preserve failed payloads for replay, rather than the self-loop

---

## General NiFi Debugging Tips

### View FlowFile content at any point

1. Right-click a connection queue
2. Select **List Queue**
3. Click the eye icon next to a FlowFile to view its content and attributes

### Check NiFi application logs

```bash
tail -f $NIFI_HOME/logs/nifi-app.log | grep -i "error\|warn\|silentpulse"
```

### Reset a processor after configuration changes

After changing processor properties, you may need to **Stop → Apply changes → Start** the processor for changes to take effect. NiFi does not apply property changes to a running processor in all cases.

### Test the API endpoint manually

```bash
curl -X POST https://api.silentpulse.io/api/v1/webhooks/YOUR-PULSE-ID/ingest \
  -H "Authorization: Bearer YOUR-API-TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hostnames": ["test-host-01", "test-host-02"]}'
```

Expected: HTTP 200 with a JSON response body. If this succeeds but NiFi is failing, the issue is in the NiFi configuration rather than the API.

---

## Getting Help

If you have worked through this guide and the issue persists:

1. Collect the following information:
   - NiFi version (`nifi.properties` → `nifi.version`)
   - The bulletin text from the failing processor
   - The output of the manual `curl` command above
   - Data Provenance details from a failed FlowFile

2. Open an issue in this repository with the collected information

3. For SilentPulse account or API issues, contact support at `support@silentpulse.io`

# SilentPulse NiFi Integration — Setup Guide

This guide walks you through integrating a SilentPulse monitoring branch into an existing Apache NiFi pipeline. The monitoring branch runs alongside your main flow and reports which hosts are actively sending data to the SilentPulse API.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Getting Your Pulse ID from SilentPulse](#2-getting-your-pulse-id-from-silentpulse)
3. [Choosing the Right Template](#3-choosing-the-right-template)
4. [Importing the Template into NiFi](#4-importing-the-template-into-nifi)
5. [Configuring Parameters](#5-configuring-parameters)
6. [Connecting the Monitoring Branch to Your Pipeline](#6-connecting-the-monitoring-branch-to-your-pipeline)
7. [Verifying Data Flow in SilentPulse](#7-verifying-data-flow-in-silentpulse)

---

## 1. Prerequisites

### Apache NiFi

- NiFi **2.x** (templates are NiFi 2.x flow definitions, tested on 2.0.0)
- The following NARs must be present on all NiFi nodes (included in the standard distribution):
  - `nifi-standard-nar`
  - `nifi-update-attribute-nar`
- NiFi nodes must have outbound HTTPS access to `api.silentpulse.io:443`

### SilentPulse

- An active SilentPulse account
- A configured **Flow** in SilentPulse that represents the NiFi pipeline you are monitoring
- At minimum the **Core** module license

### Network

- The NiFi cluster must be able to reach `https://api.silentpulse.io` on port 443
- If your NiFi cluster uses an HTTP proxy, note the proxy host/port — you will configure it in the InvokeHTTP processor

---

## 2. Getting Your Pulse ID from SilentPulse

The **Pulse ID** is a unique identifier for a specific flow point within SilentPulse. Each monitoring branch you deploy should correspond to one Pulse ID.

1. Log in to the SilentPulse UI at `https://app.silentpulse.io`
2. Navigate to **Flows** in the left sidebar
3. Open the Flow that corresponds to the NiFi pipeline you want to monitor
4. Click the **Integration Points** tab
5. Locate the integration point that represents this NiFi flow stage
6. Copy the **Pulse ID** (UUID format, e.g. `a1b2c3d4-e5f6-7890-abcd-ef1234567890`)
7. On the pulse page, open the **Ingest Token** card and click **Issue token** (analyst or admin role). Copy the `sp_pit_...` value now: it is shown once and only its hash is stored. The token opens only this pulse; **Rotate** replaces it and **Revoke** disables it.

Keep both values handy — you will enter them as NiFi parameter values in step 5.

---

## 3. Choosing the Right Template

| Template file | Use when... |
|---|---|
| `silentpulse-syslog-monitor.json` | Your pipeline processes RFC 3164 syslog messages (e.g. from ListenSyslog, ConsumeKafka with syslog data) |
| `silentpulse-json-monitor.json` | Your pipeline processes structured JSON logs with a `hostname`, `host`, or `computer` field |
| `silentpulse-generic-monitor.json` | Any other pipeline where the hostname already exists as a FlowFile attribute under a known attribute name |

If you are unsure which attribute holds the hostname in your flow, use NiFi's built-in **Data Provenance** viewer or add a temporary **LogAttribute** processor to inspect FlowFile attributes in your pipeline before proceeding.

---

## 4. Importing the Template into NiFi

### NiFi 2.x — Import via UI

1. Open the NiFi canvas in your browser
2. Right-click on an empty area of the canvas
3. Drag a **Process Group** onto the canvas and use the upload (**Import from file**) option in the dialog
4. Click **Browse** and select the template JSON file from the `templates/` directory
5. Click **Upload** / **Import**
6. The process group "SilentPulse ... Monitor" will appear on the canvas
7. Drag it to a position near the relevant part of your existing pipeline

### NiFi Registry (optional)

If your organization uses NiFi Registry for version control:

1. The template JSON files can be committed to a NiFi Registry bucket as flow snapshots
2. In the NiFi UI, right-click the canvas and choose **Import from Registry**
3. Select your Registry, bucket, and the imported flow
4. Click **Import**

---

## 5. Configuring Parameters

The monitoring branch uses a **Parameter Context** named "SilentPulse Parameters". You must set three required parameters before starting the processors.

### Accessing the Parameter Context

1. In the NiFi UI, click the hamburger menu (top-right) → **Parameter Contexts**
2. Find "SilentPulse Parameters" in the list
3. Click the **Edit** (pencil) icon

### Required Parameters

| Parameter | Sensitive | Value |
|---|---|---|
| `SP_API_URL` | No | `https://api.silentpulse.io` (default, do not change unless using a private deployment) |
| `SP_PULSE_ID` | No | Paste the Pulse ID UUID copied from the SilentPulse UI |
| `SP_INGEST_TOKEN` | **Yes** | Paste the pulse ingest token (`sp_pit_...`) from step 2. The template sends it as `Authorization: Bearer <token>` |

For the **generic template** only: edit `sp.hostname` in **SP - Set Pulse Metadata** so it references the attribute that holds the hostname (default `${'hostname'}`, e.g. `${host}` or `${'agent.name'}`).

4. Click **Apply** to save
5. NiFi will prompt you to confirm applying changes to processors — click **Apply**

### HTTP Proxy (if required)

If NiFi nodes route outbound traffic through an HTTP proxy:

1. Double-click the **SP - POST to Webhook** processor
2. In the **Properties** tab, set **Proxy Configuration Service** to a `StandardProxyConfigurationService` (create one with your proxy type, host and port)
3. Click **Apply**

---

## 6. Connecting the Monitoring Branch to Your Pipeline

The monitoring branch is designed to run as a **side-branch** — it does not interrupt or modify your primary pipeline. You connect it using a **Funnel** or a direct connection from an existing processor.

### Option A — Funnel (recommended)

A Funnel allows you to split one relationship to multiple destinations without modifying the source processor.

1. From the NiFi toolbar, drag a **Funnel** onto the canvas between an upstream processor and the monitoring process group
2. Draw a connection from the upstream processor's `success` relationship to the Funnel
3. Draw a connection from the Funnel to your existing downstream processor (preserving the original flow)
4. Draw a second connection from the Funnel to the **input port** of the SilentPulse process group ("From Syslog Pipeline", "From JSON Log Pipeline", or "From Pipeline")
5. The Funnel will forward each FlowFile to both destinations simultaneously

### Option B — Direct connection from an existing processor

1. Double-click the upstream processor that produces FlowFiles containing the hostname
2. In the **Relationships** tab, verify the `success` relationship is not auto-terminated
3. Draw a new connection from that processor to the SilentPulse process group input port
4. In the connection dialog, select the `success` relationship
5. Click **Add**

The monitoring branch will now receive a copy of each FlowFile alongside your main pipeline.

### Important notes

- The monitoring branch **discards the original FlowFile content** inside the process group. Your main pipeline is not affected.
- FlowFiles entering the monitoring branch are processed independently — back-pressure in the monitoring branch does not propagate back to your main pipeline when using a Funnel.
- If your main pipeline is high-volume (>10,000 FlowFiles/sec), consider using a **Sample** processor before the monitoring branch to reduce load.

---

## 7. Verifying Data Flow in SilentPulse

### Step 1 — Start the processors

1. Right-click the SilentPulse process group on the canvas
2. Select **Start**
3. All processors inside the group will enter the **Running** state

### Step 2 — Wait for the first batch

MergeContent batches FlowFiles for up to 5 minutes before releasing. For an immediate test:

1. Double-click the process group to enter it
2. Right-click **SP - Batch Hostnames** (MergeContent)
3. Select **Terminate** to flush the current bin immediately
4. Right-click it again and select **Start** to resume batching

### Step 3 — Check NiFi bulletins

1. Look for any red bulletins (warning icons) on the processors
2. Click a bulletin to read the error message
3. Common errors and their causes are documented in [troubleshooting.md](troubleshooting.md)

### Step 4 — Verify in SilentPulse UI

1. Log in to the SilentPulse UI at `https://app.silentpulse.io`
2. Navigate to **Flows** → your Flow
3. Open the Integration Point corresponding to your Pulse ID
4. The **Last Seen** timestamp should update within 5 minutes of starting the processors
5. The **Active Hosts** panel should list the hostnames extracted from your pipeline

If data does not appear within 10 minutes, refer to [troubleshooting.md](troubleshooting.md).

---

## Next Steps

- Review [processor-reference.md](processor-reference.md) to understand what each processor does and how to tune it
- If you run multiple NiFi pipelines, deploy one monitoring branch per pipeline with a distinct Pulse ID for each
- For high-volume pipelines, consider reducing the MergeContent **Max Bin Age** to 1 or 2 minutes for fresher data in SilentPulse

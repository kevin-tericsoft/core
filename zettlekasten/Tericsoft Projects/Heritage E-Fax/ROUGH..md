
we are building a **custom event-driven serverless data pipeline**. 

**need to make the whole thing async**

## Stage 1:
https://www.srfax.com/developers/internet-fax-api/
sr fax is the ingress provider. 

we need to run a cron job that gets all the data from this api, every 1 min or respecting rate limits.
handling various errors including 429 from the api provider.

Azure Function: timer-triggered ingestion.
Trigger schedule: `0 */1 * * * *` (every 60 seconds)

when we start the cron job, we have to record it in the database. (start_time and status as `running`)

then we fetch the faxes from the api. and filter by `ViewedStatus`. Update the count of unread faxes in the database.

	the last_fetched_time -> has to be stored somewhere externally so fetches are idempotent and resume-safe after restarts. maybe in SQL itself. 

**Generate a `jobId` at the start of processing for each fax.**
**Pass it explicitly to:**
- **SQL inserts/updates**
- **Service Bus messages**
- **Logs**
- **Notifications**
**propagate jobId through all downstream functions**

when we get the pdf, the status should be -> RECEIVED

only the ones which arrived at a specific time interval, so that we receive no duplicates. and then we will validate the fax whether its a pdf/tiff or for the size.

**Valid:**
if they are valid, Persist metadata to state table (`received`, `validated`) and Publish message to Service Bus with payload `{fax_id, metadata, storage_info, timestamps}`and Update state table to `queued`. 

save in blob, then pass the url.
Keep original raw file in an `archive/raw` blob container with retention policy.
**Blob Naming:** `raw/{Year}/{Month}/{Day}/{FaxID}.pdf`.

**Invalid type:**
else if not a pdf/tiff then Update state table to `processed_no_attachment` and Post Teams notification with message body containing fax_id, sender/receiver info, time.

**Too large:**
if too large, then upload to a dedicated manual review folder in SharePoint. Update state table to `manual_review` and store SharePoint URL. Post Teams notification with link.

**After the entire process:**
Update the last processed timestamp

Have to take care of retries & error handling.

Store SRFax API key(s), DB connection string, Service Bus connection, Azure Storage credentials, and Teams webhook/Graph creds in **Azure Key Vault**. Use Managed Identity in the Function to fetch secrets at runtime.

Persist last-processed cursor/timestamp (per API key) in SQL (or Redis) 

**what is the structure of the message published to the event?**
```json
{
  "fax_id": "123456",
  "received_timestamp": "2025-11-30T23:00:00Z",
  "blob_url": "https://<storage-account>.blob.core.windows.net/faxes/2025/11/30/fax_123456.pdf?sv=...",
  "file_type": "PDF",
  "file_size_bytes": 245760,
  "state": "queued",
  "last_updated": "2025-11-30T23:01:00Z",
  "metadata": {
    "sender": "+15551234567",
    "recipient": "+15557654321",
    "page_count": 3,
    "subject": "Invoice"
  },
  "retry_count": 0
}
```


## Stage 3

This is the section where AI comes into play.

so there will be an Azure Function uses **Service Bus trigger**. Loads the document from Blob and calls the AI functions. OCR, classification, extracting info.

**is it batch consumption of one by one?**
**each function receives one message, or a batch of messages. or can we run multiple functions of one/multiple message(s) each?**
can do all of them. but 1 by 1 is recommended as AI functions are CPU intensive.
	
**are the AI functions divided into 2?**
depends on how scalable or complex it is. better to , split OCR and Extraction.
**if we are dividing it into 2, then should they be connected via another Service Bus?**

and sends back the new name of the file, which has to be uploaded to SharePoint.

During each step, the stage has to be updated on the sql table.


If AI confidence < threshold or extraction failures -> then?

If any message sent to Service Bus (valid fax payload) cannot be processed by downstream Function 2 (OCR/classifier) after its retry policy expires, Service Bus automatically transfers that message to the **DLQ (Dead Letter Queue)**. The message contains:  
– Original payload  
– Failure reason  
– Stack trace or error metadata

**service bus transfers it or should the function 2 do it?**
- If the function fails or throws, the lock is released and the message returns to the queue for retry.
- After exceeding `maxDeliveryCount`, Service Bus **automatically moves it to DLQ**.

what do we get as output from these functions?

- Function 2 triggered by Service Bus message (single or batch).
- Download blob using SAS URL.
- Run OCR → extract text → update workflow table.
- Run AI classification → extract metadata → update workflow table.
- Upload renamed file to SharePoint if needed.
- If confidence low / error → mark for manual review, notify Teams.
- If retries exceed limit → message moves to DLQ automatically.
- All logs, notifications, and DB updates include `jobId`.

a separate function has to be written that is bound to the dlq endpoint. that processes all the failed extractions again. we have to define what failure is and what needs to be done for each use case. 

Rename logic: `YYYY-MM-DD – {DocType} – {Patient Name}.pdf` (sanitize filename: remove invalid chars, truncate long names). Example: `2025-11-30 – DischargeSummary – Sharma_Amit.pdf`.

## Stage 4
Azure Function (Service Bus)
- Rename: YYYY-MM-DD – {DocType} – {Patient Name}.pdf
- Upload to SharePoint (Microsoft Graph API)
- Send Teams notification (Adaptive Card)
- Optional: Send summary email (SendGrid/Azure Communication Services)
- Update SQL (status: "completed")

the function takes and uploads to the new sharepoint file path

we generate a summary email and move it to the summary emails folder. **but summary of what.**
**Example:** "Fax #123 received from Dr. Smith. Classified as 'Lab Report'. Confidence: 98%. Saved to: Sharepoint/Labs/Smith_Report.pdf."

**SharePoint Upload Issue:** Microsoft Graph API has a limit for "simple" uploads (4MB). Faxes can be large tiffs/PDFs.

- _Fix:_ Your code must implement the **Graph API "Upload Session"** pattern for files >4MB.(Handle auth, sessions, retry logic manually).
**Can we**
Use an **Azure Logic App** triggered by your function just for the SharePoint step. Logic Apps have a built-in SharePoint connector that handles auth and large file chunking automatically.

## Extra

- Store: upload final PDF to SharePoint document library under path `/Shared Documents/{Community}/{Year}/{Month}/`. Use MS Graph API with app-only auth (client credentials) or Microsoft Graph with a managed identity + delegated permission pattern. Alternatively, use Azure Logic Apps connector for SharePoint to simplify upload.

11. Observability & Alerts
- Application Insights (traces, custom metrics), Log Analytics workspace for queries. Track: rate of processed docs/min, avg processing time, failures, manual-review backlog, AI confidence distribution.





**SQL TABLE STRUCTURE**

1. workflow
2. cron_runs

we would just assign the faxId that we got from the API in the `workflow` table.
we cannot store the metadata or any data of the faxes.

## extra

how will monitoring be done?
where are the costs tracked?


so if a job is failed midway, does it have to start all over again? how does that work?

we need to define every point of failure. 
- On 429s from SRFax: exponential backoff + persist cursor to resume.
    
- On AI vendor outage: fallback to degraded path (store raw + send Teams alert + set state `AWAIT_RETRY`).
- Transient errors: exponential backoff (max 5 retries) for network/AI API failures. Move to `FAILED` after retry budget exhausted and send Teams alert.
- On SharePoint auth failure: rotate app secret from Key Vault, alert ops.
- Alerts: on queue length > threshold, repeated 500 errors, manual-review backlog > SLA, or SharePoint upload failures.

do we need durable functions or just stateless azure functions?
OCR -> Classification -> Rename -> Upload -> Notify **this is what needs to orchestrated**
- stage 1 is just stateless functions
- stage 3 & 4 are durable functions
	- You write one "Orchestrator" function that calls `await CallActivityAsync("OCR")`, `await CallActivityAsync("Upload")`.
**The Killer Feature (Human Interaction):** You mentioned "Manual Review." Durable Functions have a built-in pattern called **"External Events"**. The workflow can _pause_ and wait for a human (via a button in Teams/SharePoint) to approve the review, and then automatically resume processing without you writing custom polling logic.
If using **Durable Functions**, the state is saved automatically. If the "Upload" step fails, the orchestrator remembers "OCR" is done. When it retries, it skips OCR and tries Upload again. **This saves money.**









# Issues to address, gaps, and required adjustments

### Core correctness & reliability

- **JobId must be generated once at ingestion** and propagated in DB rows, all Service Bus messages, every log line, Teams cards, and SharePoint metadata.
    
- **Idempotency**: make every processing step idempotent using `(jobId, state)` and conditional updates (`WHERE state = X`). Without this, retries will corrupt state or double-process.
    
- **Checkpointing**: persist per-API-key `last_fetched_time` (watermark) in SQL (or Redis) immediately after successful ingestion batch commit. Do not rely on in-memory state.
    
- **Per-message visibility**: store minimal permanent metadata (sender, srFaxId, timestamps, blob path, state) in SQL; keep verbose telemetry in App Insights.

### Error handling & retries

- **429 / rate-limits**: implement exponential backoff with jitter, _and_ a global per-key token bucket to avoid stampeding SRFax when scaling ingestion. Persist backoff state if long.
    
- **Transient AI/vendor errors**: retry with exponential backoff (configurable max attempts, e.g., 5), then set state `AWAIT_RETRY` or `manual_review` and notify ops.
    
- **DLQ semantics**: Service Bus moves messages to DLQ automatically after `maxDeliveryCount`. Do **not** rely on the function to move them. Implement a DLQ consumer function to triage, annotate SQL, and optionally requeue with a new `jobId` or escalate.
    
- **Partial failures**: track per-stage success (`ocr_completed`, `classification_completed`) in SQL. On retry, resume from last completed stage rather than blind restart, or make the pipeline idempotent and restartable end-to-end.
    

### Data, storage and security

- **SAS lifetime and scope**: issue short-lived SAS tokens scoped to read-only for downstream functions. Store SAS generation auditable in logs. Rotate Storage keys periodically.
    
- **Blob retention / archive**: apply lifecycle policy: `archive/raw` container -> move to cool/archive after X days, delete after retention window.
    
- **SharePoint uploads**: use app-only auth (client-credentials) or managed identity + Graph with least privilege; handle token expiry and secret rotation via Key Vault. Log SharePoint upload results with `jobId`.
    
- **PII / compliance**: redact or encrypt sensitive fields in telemetry. Ensure SharePoint and SQL encryption at rest and appropriate retention. Add Data Loss Prevention rules if PHI.
    

### Observability & ops

- **Correlation**: unify logging/traces with `jobId` as the primary correlation id in Application Insights and Log Analytics. Instrument custom metrics: `processed/min`, `avg_processing_time`, `manual_review_count`, `ai_confidence_histogram`.
    
- **Alerting**: alert on queue backlog > threshold, DLQ growth, manual-review backlog SLA breach, repeated 5xx from AI vendor, SharePoint auth failures.
    
- **Monitoring costs**: tag resources and export metrics to Azure Cost Management; track function invocations, AI calls, storage egress, and Graph API calls. Emit a daily cost metric per component (AI, Functions, Storage, Graph).
    
- **Dashboards**: create a live dashboard showing throughput, failure rate by stage, DLQ size, and avg AI confidence.
    

### Architecture & design choices

- **Event bus boundaries**: use Service Bus between coarse-grained stages (ingestion → OCR → classification → sharepoint). Avoid event bus for trivial, tightly-coupled sequential steps unless you need independent scaling/retries.
    
- **Batch vs single-message**: allow both. Configure Service Bus trigger for batch processing for throughput, but process and log each message individually (include jobId). Use `maxConcurrentCalls` to control parallelism.
    
- **Durable Functions**: not required by default. Use stateless Functions + persistent SQL stage markers. Consider Durable Functions only if you need long-running orchestrations, human approval flows, or complex compensation semantics.
    
- **DLQ consumer**: implement a separate function bound to DLQ that does: classify failure reason, annotate SQL, attempt retries (with new jobId) or escalate to manual review.
    

### Schema & retention

- **Tables needed**: `Faxes` (optional), `Jobs`/`Workflow` (required), `CronRuns` (store rate-limit/backoff state and run metadata). If consolidating, store `srFaxId` + metadata in `Workflow`.
    
- **Logs vs metadata**: store operational metadata and critical extracted fields in SQL; store transient/log data/stack traces in App Insights and optionally archive critical logs to storage for long-term audit.
    
- **Audit trail**: keep Job history (either in `Jobs` table or append-only audit table) if compliance requires historical attempts; otherwise rely on DLQ + App Insights.
    

### Security & governance

- **Key Vault & MI**: all secrets in Key Vault; functions use Managed Identity. Use Key Vault access policies with least privilege.
    
- **Network**: consider VNet Integration and Service Endpoints / Private Endpoints for Storage and SQL to eliminate public exposure.
    
- **RBAC**: limit Graph/SharePoint permissions to the minimum required scope.
    

### Edge cases & operational scenarios to define

- What constitutes a **manual-review** vs **failed** vs **await_retry**? Define exact thresholds and state transitions.
    
- Filename collisions in SharePoint: define collision policy (overwrite, append suffix, versioning).
    
- Partial success (OCR ok, classification fails): define whether to keep OCR output and requeue classifier only.
    
- Long-running manual review: define retention and reprocessing policies.
    
- Multi-tenant or multi-community rate limiting and quota: define per-community limits.
    

# Direct answers to your inline questions

- **Are AI functions divided into 2?** Optional. Split if you need independent scaling/retries; otherwise keep sequential inside one function. would we want to do the OCR again? if it fails?
    
- **Should 2a → 2b be connected via Service Bus?** Yes if you want decoupling, independent retries, and separate scaling.
    
- **Service Bus transfers to DLQ or function?** Service Bus transfers automatically when `maxDeliveryCount` is exceeded. Function should log/annotate but not move it.
    
- **Are we storing only logs or metadata too?** Store metadata (workflow/fax critical fields) in SQL; store logs/stack traces/telemetry in App Insights.
    
- **Monitoring:** App Insights + Log Analytics for traces/alerts; dashboards for metrics; Azure Cost Management + tagging for costs.
    
- **Costs tracked where:** Azure Cost Management + resource tags; also instrument estimated AI vendor usage and storage/egress metrics.
    
- **If job fails midway must it start over?** No mandatory restart: design for idempotency and per-stage checkpoints so you can resume from the last successful stage. If you cannot resume, restart end-to-end but use jobId/state to detect duplicates.
    
- **Durable Functions needed?** Not required. Use stateless Functions + Service Bus + SQL checkpoints. Use Durable only if orchestration semantics or human workflows are required.
    

# High-priority implementation checklist (actionable)

1. Enforce `jobId` propagation everywhere.
    
2. Implement SQL schema: `Workflow/Jobs` (required) + `CronRuns` (watermark/backoff).
    
3. Make each Function idempotent and write `state` changes with conditional updates.
    
4. Configure Service Bus: `maxDeliveryCount`, message TTL, DLQ retention, batching settings.
    
5. Implement DLQ consumer with requeue/escalation logic.
    
6. Implement SAS issuance policy and blob lifecycle rules.
    
7. Define manual-review and failure classification matrix and implement Teams adaptive cards carrying `jobId` and links.
    
8. Create end-to-end tests including rate-limit (429) simulations, AI failure modes, and DLQ scenarios.


should the function apps have public access?
i have set this as an azure function which runs every 1 min, so what if the execution of this function runs more than a minute?

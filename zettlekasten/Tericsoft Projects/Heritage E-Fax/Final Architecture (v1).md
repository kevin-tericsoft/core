A **decoupled, event-driven, serverless ETL** with explicit buffering and fan-out.

Core properties:
- Pull-based ingestion
- Queue-driven backpressure
- Single-responsibility functions
- Asynchronous AI processing
- Event-based notification orchestration
- Final delivery via email + notification channels

This is not a classic ETL. It is **ETL + workflow orchestration via queues and events**.

---

## 2. Stage-by-stage breakdown

### Stage 0 — External system

**SRFax API**

- External, unreliable, non-eventing system
- You correctly treat it as **poll-only**

No state is trusted here.

---

### Stage 1 — Discovery / Ingestion

**Fetch-inbox (Timer-triggered Function)**

- Periodic polling of SRFax
- Responsibility: _discover_, not _process_
- Emits one message per fax into `fax-queue`

Correct design choices:

- Timer trigger, not webhook
- One fax = one message
- No downstream logic here

Hidden requirement:

- You must persist **last-seen cursor / watermark** (fax ID, timestamp)
- This state must live in DB or durable storage

Failure mode to handle:

- Duplicate discovery → downstream must be idempotent

---

### Stage 2 — Intake / Validation

**Process-fax (Queue-triggered Function)**  
Consumes `fax-queue`

Responsibilities shown:

- Size check
- Upload to processing store
- Manual review routing (if needed)

Outputs:

- `initial-queue` for AI processing
    

This stage is doing **intake normalization**.

Correct:

- Validation before AI
    
- Separation from AI logic
    
- Queue-to-queue chaining
    

Risk:

- If this function does too much, it becomes a choke point
    
- Large file handling must stream, not buffer in memory
    

---

### Stage 3 — AI Processing

**AI-process (Queue-triggered Function)**  
Consumes `initial-queue`

Responsibilities:

- AI extraction / classification
    
- Decision: success / failure / partial
    
- Emits event to **Event Grid**
    

This is the **semantic transformation** stage.

Correct:

- Emits event, not direct email/notification
    
- Does not know who gets notified or how
    

Critical requirement:

- AI result must be **persisted** (DB or blob metadata)
    
- Event must reference stored result, not payload-heavy data
    

---

### Stage 4 — Event fan-out (Orchestration boundary)

**Event Grid**

- Receives domain events from AI stage
    
- Fans out to subscribers
    

This is the **contract boundary**.

Correct:

- Event Grid instead of Service Bus here
    
- Events = facts, not commands
    

Event examples:

- `FaxProcessedSuccessfully`
    
- `FaxProcessingFailed`
    
- `FaxRequiresManualReview`
    

Events must be:

- Immutable
    
- Versioned
    
- Minimal
    

---

### Stage 5 — Notification orchestration

**AI-to-notification-wrapper (EventGrid-triggered Function)**  
This is a **translator**, not a worker.

Responsibilities:

- Map domain events → notification intents
    
- Enqueue messages into:
    
    - `send-final-email-queue`
        
    - `send-teams-notif-queue`
        

Correct:

- Event → Queue translation
    
- Keeps delivery concerns out of Event Grid
    

Important:

- No I/O-heavy work here
    
- Pure routing + light enrichment only
    

---

### Stage 6 — Delivery workers

**Send-email (Queue-triggered Function)**  
Consumes `send-final-email-queue`

**Send-notification (Queue-triggered Function)**  
Consumes `send-teams-notif-queue`

Responsibilities:

- Actual side effects
    
- Retries
    
- Dead-lettering
    
- Provider-specific logic
    

Correct:

- Each delivery channel isolated
    
- Failures do not affect upstream pipeline
    

---

## 3. What is implicitly missing (but required)

### A. Persistent state model

You need tables for:

- Fax ingestion state
    
- Processing state
    
- AI result metadata
    
- Notification delivery status
    

Without this:

- No replays
    
- No audit
    
- No client trust
    

---

### B. Idempotency strategy

Required at **every queue consumer**:

- Dedup keys (fax ID + stage)
    
- Safe reprocessing
    

Serverless retries will happen.

---

### C. Poison message handling

Every queue needs:

- Max delivery count
    
- Dead-letter queue
    
- Manual replay path
    

---

### D. Payload discipline

Queues should carry:

- IDs
    
- References
    
- Decisions
    

Not:

- PDFs
    
- AI payload blobs
    
- Email bodies
    

---

## 4. What this architecture does **well**

- Correct separation of concerns
    
- Natural backpressure via queues
    
- Event Grid used correctly (facts, not jobs)
    
- Easy to extend with new subscribers
    
- Easy to add new delivery channels
    

This is **production-grade** thinking.

---

## 5. Where this architecture will break if not disciplined

- If AI function emits emails directly
    
- If Event Grid events become “commands”
    
- If state is inferred from queues instead of DB
    
- If large payloads flow through queues
    
- If timer-based fetch lacks strong cursor logic
    

---

## 6. Conceptual summary

This pipeline follows a clean rule set:

- **Timers discover**
    
- **Queues buffer**
    
- **Workers process**
    
- **Events announce facts**
    
- **Queues execute side effects**
    

That rule set is correct.

---

Next discussion vector, if continued:

- Exact event schemas
    
- Exact DB tables
    
- Retry and replay strategy
    
- SLA boundaries per stage
    
- Cost and scaling characteristics




![[Architecture_hand.jpeg]]
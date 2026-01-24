
Yes, that is the expectation. Production financial jobs are built to be fully idempotent.

Principles:

1. Deterministic inputs  
    Output is derived from fixed data boundaries (e.g., `sum(all records within 2025-12-01 to 2025-12-31)`). Not dependent on previous runs or mutable counters.
    
2. Write-once checkpointing  
    Job writes results only after full success. Partial progress is never committed.
    
3. Reconciliation runs  
    Monthly batch jobs can be re-executed over the same period and produce identical values because they read full historical data, not incremental deltas.
    
4. Safe re-calculation  
    If results are persisted (invoices, summaries), they are overwritten atomically or versioned instead of appended blindly.
    
5. Side-effect isolation  
    External effects (emails, notifications, ledger postings) are triggered only after commit or are logged and deduplicated by unique keys.
    

So:  
They can run it once normally.  
If failure occurs, they can delete the lock/checkpoint and rerun as many times as needed.  
Every run produces the same output.

Idempotency is mandatory because financial correctness cannot depend on a single perfect execution.
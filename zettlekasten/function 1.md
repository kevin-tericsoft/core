stage 1 of the pipeline

fetching the entire inboxes according to SRFax API endpoints

used semaphores for throttling concurrent requests

post_with_retries - handles 429 from the server, and hits after a certain time limit



### failure points
exception handling - so that the program does not crash.

http request network failure
- for different status codes, rate limiting, network/timeouts
- After exhausting retries, log with source name/url and return a structured failure (e.g., {source, error, stage: "fetch"}) instead of raising.

what if sending to service bus fails?

- Include source, ingestion_run_id, fax_id (if available), and attempt in log messages.

Consider a lightweight health check before sending many messages
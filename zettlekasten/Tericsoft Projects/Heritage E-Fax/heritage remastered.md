

let me describe the entire pipeline setup that we are building. it is a serverless ETL pipeline. and we are using azure.

Step1: There is an SRFax API, from where we can fetch faxes. We have to fetch them every minute. There will be multiple faxes for each community. We are supposed to fetch the faxes from multiple faxes, check whether the base64 content received from the fax api is more than 10mb, if no, upload them to a sharepoint folder called /processing, otherwise upload them to a separate folder called /manual review. 

the urls of the faxes from /processing is then put in a service bus queue.

Step2: From this queue, another function will take the fax pdfs from the queues and do OCR and Classification on them. After classification, the file from /processing has to be moved to the respective folder of the community in sharepoint. and then the file has to be renamed too with the details from the OCR. and then the details from the OCR and classification is put in another service bus queue.

Step3: The details of each fax are put on the queue by the Ai process each at a time. Another function is supposed to take all the faxes, group the details per community, and send an email to the corresponding communtiy mail at a configured time, (hourly, daily once or twice).


---
	
**move stage 1 into 2 separate functions**
**No horizontal scaling exists for timer functions.**

- second is a service bus queue trigger that takes each fax and then 

Timer Function  
- Call SRFax inbox.
- Filter “Unread” entries.
- For each unread fax, emit a queue message containing only:
    - `FaxDetailsID`
    - `FaxFileName`
    - any light metadata needed downstream
- Mark nothing. Retrieve nothing. Decode nothing. Upload nothing.
- Exit.

Record it inside your own database at the end of the timer execution:
1. Timer fetches unread list.
2. `count = len(unread_faxes)`
3. Insert a single row:
    - `run_id`
    - `timestamp`
    - `fetched_count = count`
4. Emit each fax ID into the queue.
5. Stop.
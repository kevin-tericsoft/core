
You'll need to 
1. create a manual invoice
2. Send it to gst portal
3. Get the einvoice reviewed
4. Cancel the invoice
## Invoice workflow endpoints

### 1. Create a manual invoice
**Endpoint:** `POST /invoices/add`
- Creates a draft invoice
- Location: `invoicesservice/src/Controllers/InvoicesController.ts` (line 108)
- Gateway route: `POST /invoices/add`

### 2. Send invoice to GST portal
Two options:

**Option A: Send to GST and client**
- **Endpoint:** `PUT /invoices/:invoiceId/sendManualInvoice`
- Sends to GST portal and emails the client
- Location: `invoicesservice/src/Controllers/InvoicesController.ts` (line 6122)
- Gateway route: `PUT /invoices/:invoiceId/sendInvoice`
- Uses `EInvoiceService.createGSTInvoice()` to send to GST portal

**Option B: Generate GST invoice only (not found in invoices service)**
- **Gateway route:** `PUT /invoices/:invoiceId/generateInvoice`
- The gateway calls this, but the endpoint is not registered in `invoicesservice/src/index.ts`
- You may need to add this endpoint if you want to generate without sending

**Bulk send to GST:**
- **Endpoint:** `POST /invoices/sendGSTInvoices`
- Gateway route: `POST /invoices/bulk-sentToGst`
- Sends multiple approved invoices to GST portal

### 3. Get eInvoice reviewed/status
No dedicated review endpoint found. The GST response is stored in the invoice:
- Check the invoice's `gstInvoiceDetails` field (contains IRN, SignedQRCode, etc.)
- View invoice: `GET /invoices/:invoiceId/view`
- The response from GST portal is stored when you call `sendManualInvoice` or `sendGSTInvoices`

### 4. Cancel invoice
**Endpoint:** `PUT /invoices/:invoiceId/cancel`
- Cancels the invoice and calls GST portal to cancel the eInvoice (if IRN exists)
- Location: `invoicesservice/src/Controllers/InvoicesController.ts` (line 5888)
- Gateway route: `PUT /invoices/:invoiceId/cancel`
- Required body: `{ invoiceId, reasonForCancellation }`
- Uses `EInvoiceService.cancelGSTInvoice()` to cancel on GST portal

## Summary of endpoints

| Step | Gateway Endpoint | Method | Notes |
|------|-----------------|--------|-------|
| 1. Create | `/invoices/add` | POST | Creates draft invoice |
| 2. Send to GST | `/invoices/:invoiceId/sendInvoice` | PUT | Sends to GST + emails client |
| 2. Send to GST (bulk) | `/invoices/bulk-sentToGst` | POST | Sends multiple invoices |
| 3. Review | `/invoices/:invoiceId/view` | GET | Check `gstInvoiceDetails` field |
| 4. Cancel | `/invoices/:invoiceId/cancel` | PUT | Requires `reasonForCancellation` |

## Note
The gateway has a route for `PUT /invoices/:invoiceId/generateInvoice`, but the corresponding endpoint is missing in the invoices service. If you need to generate without sending, you'll need to add that endpoint.

The `sendManualInvoiceToClient` endpoint already handles sending to the GST portal and stores the response in `gstInvoiceDetails`, which you can review via the view endpoint.
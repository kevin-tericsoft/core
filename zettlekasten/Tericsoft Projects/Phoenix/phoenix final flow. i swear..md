
1. addTenantMonthlyDraftInvoicesV2 — primary tenant invoice generation (V2)
2. addAmenityMonthlyDraftInvoices — amenity invoice generation
3. generateGSTInvoicesJob — converts approved drafts to final GST invoices with PDFs

we need this as a separate python script, with isolated testing and idempotency.


#### Step 2.2: Floor grouping (Line 2444)
- groupFloorsByDeedAndBank() groups floors by deedNumber and bankDetailsId
- Creates separate invoices per group

this is something which our script does not do. Also the GST addition.
GST calculation:
- SEZ zone: uses IGST if available, else CGST+SGST
- Non-SEZ: uses IGST if > 0, else CGST+SGST


C. Invoice item creation (Lines 2602-2615)
- createInvoiceItem() creates standardized item with:
- Description, HSN code, quantity, unit price
- GST breakdown (IGST, CGST, SGST)
- Total amounts

#### Step 2.4: Invoice object creation (Lines 2620-2634)
- createInvoiceObject() creates invoice with:
- Basic info (tenant, dates, amounts)
- GST data structure (SellerDtls, BuyerDtls, ItemList, ValDtls)
- Deed number and bank details ID
- Status: DRAFT_INVOICE_STATUS

Parking
- Creates invoice item per slot group

- Step 4.2: Invoice creation (Lines 2928-2944)
- Single invoice with multiple parking items


after all this, update the database values.


### Phase 8: Invoice approval (approveDraftInvoice)
#### Step 8.1: Approval workflow (Lines 5954-6032)
- Two-level approval (Level 1 and Level 2)
- Level 1: Sets invoice number and date
- Level 2: Changes status to APPROVED_INVOICE_STATUS
- Logs approval in InvoiceApprovalLogsRecord

### Phase 9: GST invoice generation (generateGSTInvoicesJob)

#### Step 9.1: Fetch approved invoices (Lines 6248-6263)

- Fetches invoices with status APPROVED_INVOICE_STATUS

- Can filter by selectedIds or process all

#### Step 9.2: Process each invoice (Lines 6270-6415)

For each approved invoice:

A. Email setup (Lines 6283-6322)

- Collects tenant/amenity employee emails

- Sets up TO and CC lists

- Includes entity CC list

B. Invoice number generation (Lines 6325-6342)

- Uses existing invoice number if present

- Otherwise generates: timestamp + random3CharString()

C. E-invoice creation (Line 6345)

- Calls EInvoiceService.createGSTInvoice() with GST data

- Returns signed QR code and IRN

D. Success handling (Lines 6349-6395)

- Updates invoice with:

- gstInvoiceDetails (QR code, IRN)

- totalAmountInWords (converted using numberToIndianCurrencyWords())

- status = FINAL_GST_INVOICE_STATUS

- Bank details

- Adds to sendInvoicesList for PDF generation

E. Failure handling (Lines 6396-6413)

- Sets status to CANCEL_INVOICE_STATUS

- Stores error message in rejectReason

#### Step 9.3: PDF generation queue (Lines 6417-6421)

- Sends sendInvoicesList to SQS queue PDFGenerationJob

- PDF generation happens asynchronously

---

### Phase 10: PDF generation (generateInvoicePdf)

#### Step 10.1: Data preparation (Lines 7006-7067)

- Generates QR code from gstInvoiceDetails.SignedQRCode

- Fetches entity logo and digital signature from S3

- Gets property/tenant/amenity data for place of supply

- Builds invoice item rows HTML

#### Step 10.2: HTML template generation (Lines 7083-7680)

- Creates HTML invoice with:

- Header (logo, company name)

- QR code

- Seller/Buyer details

- Item table

- Tax summary

- Amount in words

- Digital signature

- Uses CSS for styling

#### Step 10.3: PDF conversion (Lines 7681-7701)

- generatePDFFromHtml():

- Uses Puppeteer to render HTML

- Converts to PDF buffer

- Uploads to S3

- Updates invoice record with PDF path

### GST utilities

- getCurrentDateForGST() — Formats date for GST (DD-MM-YYYY)

- dateOnlyInIST() — Converts to IST date only

### Description utilities

- getFloorDescription() — Generates description for invoice items based on component type and floor type


## Flow summary

1. Fetch billing components → Process tenants/amenities

2. Check escalations → Calculate new rates if applicable

3. Group by deed/bank → Create separate invoices per group

4. Calculate amounts → Base amount + GST (IGST/CGST+SGST)

5. Create invoice items → Standardized GST-compliant items

6. Create invoice objects → Draft invoices with full GST data

7. Save to database → Bulk insert invoices and escalations

8. Approval workflow → Two-level approval process

9. Generate E-invoice → Create GST invoice with QR code

10. Generate PDF → Convert HTML to PDF and upload to S3

11. Send to client → Email invoice PDF to tenant/amenity

This system handles complex billing scenarios including escalations, pro-rata calculations, multiple GST types, and compliance with Indian GST e-invoice requirements.
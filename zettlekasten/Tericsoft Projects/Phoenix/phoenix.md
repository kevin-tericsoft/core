entity property flow


microservice based backend in nodejs & typescript.

containerization = docker and docker compose
infra = terraform for ECS/ECR


sudo autossh -M 0 -o "ServerAliveInterval 30" -o "ServerAliveCountMax 3" -i /home/matheusromeus/Downloads/Converz-Dev.pem  ubuntu@13.235.96.181

sudo autossh -M 0 -o "ServerAliveInterval 30" -o "ServerAliveCountMax 3" -i /home/matheusromeus/Downloads/superengineer.pem  ubuntu@54.241.51.208

In property management, escalation is a periodic rent increase. For example:
- Year 1: ₹100/sqft
- Year 2: ₹105/sqft (5% increase)
- Year 3: ₹110.25/sqft (another 5% increase)

A tenant rents a space in the building. They occupy specific floors. There is a `tenant-floor`mapping. Tenant can occupy only a specific part of the floor. each floor has `total area`, `occupiedArea`, `vacantArea`.

Base escalation -> when the tenant occupies the floor. The starting point. 
nextEscalation -> The date when the next escalation will apply to that floor

base escalation will be 5%. 


**Understanding the DB Relationships**
1. Billing Entity → Property → Tower → Floor
2. Property → Tenant → Tenant Occupancy
3. Property → Tenant → Tenant Billing Components

- tenant_billing_components stores escalation settings per floor
- tenant_occupancy tracks physical space (sqft)
- invoices_escalations tracks applied escalations
- amenity_occupancy tracks amenity space


- invoices links to tenant/amenity, property, billing entity
- invoice_email_history tracks email sends

- User management: user, role, tenant_employees

- Floors are stored as nested arrays, not separate tables



There is an organization which is tenant. And there are employees who worked under a tenant.
former is in tenant document. and the latter in tenant_employees document



## Billing flow overview

### 1. Core billing components

A tenant can be billed for:

| Component            | Description                              | Calculation                    |
| -------------------- | ---------------------------------------- | ------------------------------ |
| **Rent**             | Base rent for occupied space             | `ratePerSft × occupiedArea`    |
| **Building CAM**     | Common Area Maintenance (building level) | `ratePerSft × occupiedArea`    |
| **Campus CAM**       | Common Area Maintenance (campus level)   | `ratePerSft × occupiedArea`    |
| **Parking**          | Parking slots                            | `numberOfSlots × perSlotPrice` |
| **Signage**          | Signage charges                          | Flat amount                    |
| **Security Deposit** | One-time deposit                         | Flat amount                    |

Each component can have:
- Escalation (percentage increase over time)
- Different rates per floor/tower
- GST/IGST calculations

---

### 2. Invoice generation workflow

```
┌─────────────────────────────────────────────────────────┐
│  1. DRAFT INVOICE GENERATION (25th of month)           │
│     - System generates draft invoices for next month    │
│     - Calculates amounts based on billing components    │
│     - Applies escalations if due                        │
│     - Status: "draft"                                   │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  2. APPROVE DRAFT (Level 1)                             │
│     - Admin reviews and approves                        │
│     - Assigns invoice number and date                   │
│     - Status: Still "draft" (but approved at level 1)   │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  3. GENERATE GST INVOICE                                │
│     - Creates GST-compliant invoice with QR code        │
│     - Generates IRN (Invoice Reference Number)          │
│     - Status: "final_gst_invoice"                        │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  4. APPROVE GST INVOICE (Level 2)                       │
│     - Final approval before sending                     │
│     - Status: "approved"                                │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  5. SEND TO CLIENT                                      │
│     - PDF generated                                     │
│     - Email sent to tenant                              │
│     - Status: "sent_to_client"                          │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  6. MARK AS PAID (Optional)                            │
│     - When tenant pays                                  │
│     - Upload payment receipt                            │
│     - Status: "paid"                                    │
└─────────────────────────────────────────────────────────┘
```

---

### 3. Invoice statuses

| Status | Description | When it happens |
|--------|-------------|-----------------|
| **`draft`** | Initial invoice created | Auto-generated on 25th |
| **`final_gst_invoice`** | GST invoice generated | After GST QR code generation |
| **`approved`** | Approved for sending | After level 2 approval |
| **`sent_to_client`** | Sent to tenant | After email sent |
| **`paid`** | Payment received | When marked as paid |
| **`cancelled`** | Invoice cancelled | If cancelled |

---

### 4. Key entities in billing

#### A. Tenant Billing Components (`tenant_billing_components`)
Stores billing configuration per tenant:
```typescript
{
  tenantId: ObjectId,
  gstNumber: string,
  panNumber: string,
  leaseCommencementDate: Date,
  rentCommencementDate: Date,
  billingComponents: {
    rent: {
      ratePerSft: number,
      towers: [{
        towerId: ObjectId,
        officeFloors: [{
          id: string,
          floorNumber: number,
          ratePerSft: number,
          occupiedArea: number,
          rateOfEscalation: number,  // Escalation %
          nextEscalationDate: Date,
          // ⬇️ YOU NEED TO ADD:
          // baseEscalation: number,
          // nextEscalation: Date
        }],
        basements: [...],
        hardOptions: [...]
      }],
      escalations: { ... }
    },
    cam: { ... },
    campusCam: { ... },
    parking: [...],
    signageAmount: number
  }
}
```

#### B. Invoices (`invoices`)
The actual invoice documents:
```typescript
{
  invoiceNumber: string,
  invoiceDate: Date,
  status: "draft" | "approved" | "sent_to_client" | "paid",
  tenantId: ObjectId,
  propertyId: ObjectId,
  billingEntityId: ObjectId,
  billingStartDate: Date,
  billingEndDate: Date,
  totalAmount: number,
  invoiceItemList: [{
    SlNo: string,
    PrdDesc: string,  // "Rent for floor area - Floor 3"
    Qty: number,      // occupiedArea
    UnitPrice: number, // ratePerSft
    TotAmt: number
  }],
  gstData: { ... },  // GST invoice data
  paymentStatus: string
}
```

#### C. Invoice Escalations (`invoices_escalations`)
Tracks when escalations were applied:
```typescript
{
  tenantId: ObjectId,
  escalationAppliedDate: Date,
  escalationPercentage: number,
  billingType: "rent" | "cam" | "campusCam",
  ratePerSftBeforeEscalation: number
}
```

---

### 5. Invoice generation process (25th of month)

#### Step 1: Get all tenants
- Fetch all active tenants with billing components

#### Step 2: For each tenant, process billing components

**For Rent/CAM/Campus CAM:**
```typescript
For each tower:
  For each floor (officeFloors, basements, hardOptions):
    1. Check if escalation is due
    2. Calculate new rate if escalation applies
    3. Calculate amount = ratePerSft × occupiedArea
    4. Add GST if applicable
    5. Create invoice item
```

**For Parking:**
```typescript
For each parking slot group:
  Calculate amount = numberOfSlots × perSlotPrice
  Add GST
  Create invoice item
```

**For Signage:**
```typescript
Use flat amount
Add GST
Create invoice item
```

#### Step 3: Create draft invoice
- Combine all invoice items
- Calculate totals
- Set status = "draft"
- Set billing period (next month)

---

### 6. Escalation logic

Escalation is applied per floor:

```typescript
Check if escalation is due:
  1. Get escalation start date (lease/rent commencement or custom date)
  2. Check if current date >= next escalation date
  3. If yes:
     - Apply escalation percentage
     - Calculate new rate = oldRate × (1 + escalation%)
     - Update nextEscalationDate = currentDate + recurrentSpan (1 or 3 years)
     - Record in invoices_escalations
```

Example:
- Base rate: ₹100/sqft
- Escalation: 5% every 1 year
- After 1 year: ₹105/sqft
- After 2 years: ₹110.25/sqft

---

### 7. Multiple invoice streams (by Deed Number)

From the meeting notes, invoices can be grouped by Deed Number:
- Rent invoices (one stream)
- Building CAM invoices (another stream)
- Campus CAM invoices (another stream)
- Parking invoices (another stream)
- Amenities invoices (another stream)
- Signage invoices (another stream)

Each stream can have different:
- Bank details
- Deed numbers
- Billing periods

---

### 8. Important dates

| Date | What happens |
|------|--------------|
| **25th of month** | Draft invoices generated for next month |
| **Rent Commencement Date** | When tenant starts paying rent |
| **Lease Commencement Date** | When lease agreement starts |
| **Escalation Start Date** | When escalations begin (can be different from rent commencement) |
| **Next Escalation Date** | When next escalation will apply |
| **Invoice Due Date** | When payment is due (calculated from invoice date + dueDateDuration) |

---

### 9. Calculation rules

**Standard rate calculation:**
- 1L = 1L regardless of 30 or 28 days
- Monthly amount = `ratePerSft × occupiedArea`

**Escalation calculation:**
- Only for escalations: calculate prorated based on actual days
- If escalation happens mid-month, prorate the increase

**GST calculation:**
- IGST for SEZ zones
- CGST + SGST for non-SEZ zones
- Rate stored in tenant/amenity `igst` field

---

### 10. What you need to know for your task

To add `baseEscalation` and `nextEscalation` fields:

1. Where to add:
   - In `tenant_billing_components.billingComponents.rent.towers[].officeFloors[]`
   - Same for `basements[]` and `hardOptions[]`
   - Same for `cam` and `campusCam` components

2. When to set:
   - When billing components are first created
   - `baseEscalation` = original escalation % (never changes)
   - `nextEscalation` = calculated next escalation date

3. When to update:
   - When escalation is applied, update `nextEscalation` to next date
   - `baseEscalation` should never change

4. Where it's used:
   - Invoice generation checks `nextEscalation` to see if escalation is due
   - Display in UI to show when next escalation will happen

---

## Summary

The billing flow:
1. Tenant setup → Billing components configured
2. Monthly (25th) → Draft invoices auto-generated
3. Approval → Admin approves and generates GST invoice
4. Send → Invoice sent to tenant via email
5. Payment → Marked as paid when received

Escalations are calculated per floor during invoice generation, checking if escalation is due based on dates and percentages.

Does this cover what you need? Any specific part you want me to explain further?


a bill has multiple components. each component has an escalation? different rates according floor/tower. + GST/IGST

invoice = rent (rate per sqft) + building common area maintenance (rate per sqft) + campus CAM (per sqft) + parking (per slot) + signage (flat amt) + security deposit (flat amt)


a draft invoice is generated. the admin has to approve the draft. then a gst invoice is generated. and then the gst invoice is approved. sent to client. and marked as paid. 


To begin with, we need to adjust the logic of escalations for Floors in Properties

For each Tenant - Floor mapping, create a field called base Escalation + Next Escalation


tenant_billing_components
tenant_invoice_escalations




3 fields
lcd, rcd, 

starting date 

advance payment.

dec 25, escalation in jan 20. prorata calculation. 21-30.

till jan 1-20 old rate, then 21-30. is different rate. because escalation rate changed.

escalation does not change.

10k per month. till 1 one year. then escalation. 

node js script take a tenant pull out the base rate is 10rs. start date is so and so. and you have to escalate the price. current rate in the current escalation cycle. nextEscationDate, each floor has an escalation date and runs only for month. if the escalation is. updated rate. percentage of escalation. when is the next escalation. 


when i slect lcd on frontend it should show that date. 



if the contract date is 2020, if i have added the record now, 2026 jan 1st is the next escalation date. all the dates from the 2020 has to take care off, like the increase. 


last escalation cycle how much was the rent. 

we should have track of:
- rent at the time of rcd.


1. open a particular tenant and within that select the floor and select escalation percentage.
2. ill have a floor, ill have th current rent, already we are having escalation percent. put one more field current rent. 
3. make current rent as 30, 


how can i test all this?

we need the history for this.
which tenant, what is the current rent value, old rent value, why did it change. either edited or by escalation.

an old contract, if im adding it right now, 2020, accept the percentage esacalation, second give the choice of rcd, lcd or custom, third is the current rent. last is frequency 1,3, 5. 

10%, lcd or rcd. pre-populate the current rent. not for custom dates no need.

record collection, just add an input box. 








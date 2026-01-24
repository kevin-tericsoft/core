
i added a tenant's billing preferance. it has to be tied to a property, tower and floor. these are the components that are billed. so if a tenant has them, then they will be billed. The code does not check leaseCommencementDate or rentCommencementDate before generating invoices. There is no date blocking.

*let's forget about adding old records for now.* first aim is to get the invoice calculation correct.

when i call the endpoint on any date of a month. the invoice will be generated for the next month. So, if i call the endpoint on 16th Jan or 31st Jan, the invoice will be created for Feb.

The billing period is always the next month.

the invoice will have the amount (base) -> plus GST.
right now, all the three values are added. 

**IMPLEMENTED**
we need to check if that floor is SEZ,
- If floor is SEZ → IGST.
- If floor is not SEZ: 
	- if there is no IGST, take CGST + IGST otherwise take IGST

Now comes, Escalations.
The escalations also can start from LCD, RCD or Custom date.

right now, if i select LCD or RCD, then it's LCD/RCD + frequency (1, 3, 5).
So now the nextEscalationDate can be LCD/RCD + Freq or the Custom date.
Both can be in the past of the invoice generation or the Present of the invoice generation.

*we want the nextEscalationDate to always be in the future.*

So, until the nextEscalationDate the rent will be the same.
Now imagine the nextEscalationDate is Dec 23rd of 2026.
till dec 23rd 2026, the tenant will enjoy the same rent.



if the first invoice is generated on feb 1-28 2025, and the invoice was generated in that month. then the next month will have the new full rate.

1. to show that the invoice calculation is working.
2. escalation history
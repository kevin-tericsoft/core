
- [x] invoice generation and calculation for the next month is working.
- [x] get_starting_date_of_next_month() & get_ending_date_of_next_month()

- [x] Check manual flags of floors selected
	- [x] - `isRentSelected` before processing rent
	- [x] `isCamSelected` before processing CAM
	- [x] `isCampusCamSelected` before processing campus CAM
	- [x] `isSignageSelected` before processing signage
	- [x] `isParkingSelected` before processing parking
	- [x] check floor.get("isSelected")

- [x] everytime an escalation is done, save that to the db. to invoice_escalations
- [x] idempotency check so that even if the script runs twice accidentally, nothing changes.


- [x] handle multiple parking slots

- [x] from frontend, escalation_starts_from (first_escalation_date) has to be sent back. if LCD/RCD, add recurrent span, otherwise send the custom date.

- [x] and we want to keep escalation groups -> next main thing.
- [x] and using the escalation_starts_from, we need to auto-calculate history for that escalation group.

- [x] escalation_history is not persisted - because its calculating and sving in the db but when i update, it updates the whole object.
- [x] updating the escalation groups to make it inactive
- [x] **and then new endpoint, for individually saving the components.** - [x] whenever the any value changes in the form create a new escalation group.
- [x] adding escalation_groups for parking and signage
- [ ] display the active escalation group. **FE**
- [ ] auto calculate rate from contract rate. **in FE.**
- [ ] we are deleting an escalation group, not a single escalation. make the escalation group -> is_active False.
- [ ] add escalation_history calculation while updating or adding billable components
- [ ] history array when an escalation is applied while generating invoice
### **Final Checks**

1. MongoDB Extended JSON Handling (converting back and forth to ObjectId or new Number Int) - may fail when reading data from mongodb
2. gst calculations **Need to Clarify**
3. Calculates invoice due date from `invoiceDueDateDuration`  **Need to Clarify**
4. create full invoice object - everytime an invoice is generated, save that to the db.
5. Invoice Grouping by Deed Number and Bank Details. - Groups floors by `deedNumber` and `bankDetailsId`  **Need to Clarify**`
	1. Creates separate invoices for each group
	2. Each group gets its own invoice with proper metadata
6. update the new values in the billing components - *don't want to do this rn, as we have to test correctness of values*





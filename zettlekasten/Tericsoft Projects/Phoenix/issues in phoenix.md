
hard options are not showing up for escalations.

adding amenity also into the invoice calculation. have to check.

in parking, when i select the current month (the invoice generation month) as the escalation start from, it is not applying the full rate to the next month. because it is checking the nextEscalationDate. 


we need to have escalation groups.
this is kind of like how we added workflow_trail in Heritage.
but it will be simulated.

escalation groups is an array. when i add an escalation a group is added. and is set as active.

the escalation group item will have, in the root, all the details needed for the next escalation to be applied. 

and another item `history` which is an array of the simulated history. so from the original escalation date, we add the recurrentSpan until we reach a date not more than the nextEscalationDate and we will show the previous rate, and current rate, when it was applied. only the escalation from the active escalation group is applied. when another escalation group is created, everything else becomes false. 

and let me tell you when is a new escalation group created. any time, a value changes for that certain floorId, which can influence the escalation, like original escalation date, next escalation date, contract rate, current rate, escalation percentage, recurrentSpan, a new escalation group is created. Also when an escalation is added for the first time, a new escalation group has to created.

when is a new entry added to the escalation group? only when the invoice generation happens and an escalation is applied automatically by the system, that's when a new entry in the history happens, that will rewrite the values in the root of the escalation group which is now active too.

---

one field for when did the actual escalation start. 
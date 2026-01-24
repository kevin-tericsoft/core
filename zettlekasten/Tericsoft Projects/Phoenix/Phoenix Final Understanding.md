
billing entities

properties -> towers -> floors

tenants. tenants can take up a part of a floor or the whole floor, or multiple floors.

for one tenant. for one property. one document. so kevin buys 3-4 towers in property A, then that is one document. if i buy another in property B, its another document. 

property is the first division. then for each property, a tenant is the division. 

tenant_occupancy --> has tower_occupany (the towers they occupy) and floor occupancy (the floors inside each tower that they occupy)

---
invoices are per tenant. one invoice can have multiple invoice items. Each floor becomes a separate line item within an invoice

The key grouping factors are deedNumber and bankDetailsId — floors sharing these values are combined into the same invoice.

---
for each floor there are billing components. 
- Rent (according to sqft.)
- CAM of the building (acc to sqft.)
- CAM of the campus (acc to sqft.)
- parking (per each slot)
- signage (flat amt)
- security deposit (flat amt)

GST is added to the whole bill. not each floor. 
- igst
- cgst
- sgst

---
when im adding the floor, i need to define the RCD, LCD, Custom date.

And you can select escalation cycles. 1,3 or 5yrs. This means once in every 1,3 or 5 year, the escalation percentage will be applied to the current rent rate.

And the date that the escalation is applied can be the RCD, LCD or any custom date.

---
Every 25th, invoices are generated for the next month. 

**INVOICE CALCULATION IS WRONG**

when tenant and floor is connected, we have a base price for each component. and there will be an escalation for each component too. and the escalation cycles can vary for each of them.

prorated data. should we calculate the days also?

**PROBLEM 1: CALCULATE PRORATED RENT FOR WHEN ESCALATION IS THERE**
that transitionary month is going wrong.

what all values do i need?
- next escalation date (only then would we know when to calculate prorated rate)
- starting rent (first and foremost rent) - not needed actually
- current rent
- escalation percentage


invoice generation for old contracts. if contracts from 2020 is added in 2025. then generating invoices for the following months. 


we have LCD, RCD.

then select escalation cycle (1, 3, 5)

user can select the nextEscalationDate as the LCD, RCD or custom date.
that custom date can be any date. and then the escalation runs for 1, 3 or 5 years from that date.

invoicesController.ts - 7719

**check -> escalation percentage is growing?**


**PROBLEM 2:**
**we also need to keep a track record of the change of escalation dates and how it was edited?** the escalation date if calculated by the system or if it was manually added by the user.
what is the first escalation date? and what are the intermediate escalation dates.
there will be a table, and a field *isActive*.


in old contracts, the number of escalations is not given.


node js script
base rent is XX
starting date is xx-xx-xxxx (points to lcd, rcd or custom)

current rate 
next escalation date
starting date is jan 1 2021.

have to update the next escalation date based on the configuration.


we will have base rent. there will be escalation percentage. then when is the next escalation date supposed to happen? then imagine you are running the script from jan 2021. then run the simulation for 3 years. the percentage gets applied every 1 year. 

i want to run a simulation. in node js. 
imagine a contract was signed on jan 1. and they have selected custom date as jan 20th. and now rent gets calculated, 10k per month. runs till decemeber, then for january invoice, which is calculated in dec, will have 1-20 as old rent and 20-31 as new rent. and then the next escalation date will get changed to jan 20 of next year. in between the custom date can be changed. but everything else remains the same. if changed by the user, then show user edited, otherwise if calcualted from the frequency (here 1 year.) then its the system.

first rent which it was there at first
current rent
escalation percent
when the next escalation should happen


```
// rental-sim.js
// Node 18+
// Core model: yearly escalation, optional user override on escalation date,
// proration for any target invoice month.

// ---------- CONFIG ----------
const MONTHLY_RENT = 10000;
const ESCALATION_FREQUENCY_YEARS = 1;

// ---------- UTIL ----------
function dateYMD(y, m, d) {
  return new Date(Date.UTC(y, m - 1, d));
}

function daysInMonth(y, m) {
  return new Date(Date.UTC(y, m, 0)).getUTCDate();
}

function prorated(amount, daysUsed, totalDays) {
  return (amount / totalDays) * daysUsed;
}

function addYears(date, n) {
  return dateYMD(date.getUTCFullYear() + n, date.getUTCMonth() + 1, date.getUTCDate());
}

// ---------- ESCALATION ENGINE ----------
function computeNextEscalation(prevEscDate, userOverride) {
  if (userOverride) return { date: userOverride, source: "user" };
  const next = addYears(prevEscDate, ESCALATION_FREQUENCY_YEARS);
  return { date: next, source: "system" };
}

// ---------- PRORATION FOR A TARGET MONTH ----------
function invoiceForMonth({ year, month, monthlyRentOld, monthlyRentNew, escalationDate }) {
  const dim = daysInMonth(year, month);
  const invoiceStart = dateYMD(year, month, 1);
  const invoiceEnd = dateYMD(year, month, dim);

  // Check if escalation falls inside the month
  const escYear = escalationDate.getUTCFullYear();
  const escMonth = escalationDate.getUTCMonth() + 1;
  const escDay = escalationDate.getUTCDate();

  if (year === escYear && month === escMonth) {
    const daysOld = escDay - 1;
    const daysNew = dim - (escDay - 1);
    return {
      month,
      year,
      oldPortion: prorated(monthlyRentOld, daysOld, dim),
      newPortion: prorated(monthlyRentNew, daysNew, dim)
    };
  } else {
    return {
      month,
      year,
      oldPortion: monthlyRentOld,
      newPortion: 0
    };
  }
}

// ---------- SIMULATION ----------
function runSimulation({
  contractSigned,          // Date
  initialEscalationDate,   // Date
  yearlyIncreaseFactor,    // e.g. 1.10 for 10%
  userOverrides = {}       // { "YYYY-MM": newEscalationDate }
}) {
  const results = [];

  let currentEscDate = initialEscalationDate;
  let currentRent = MONTHLY_RENT;
  let nextRent = Math.round(currentRent * yearlyIncreaseFactor);

  for (let y = contractSigned.getUTCFullYear(); y <= contractSigned.getUTCFullYear() + 2; y++) {
    for (let m = 1; m <= 12; m++) {
      const key = `${y}-${String(m).padStart(2, "0")}`;
      let override = userOverrides[key] ? userOverrides[key] : null;

      if (override) {
        const nextEsc = computeNextEscalation(currentEscDate, override);
        currentEscDate = nextEsc.date;
      }

      const invoice = invoiceForMonth({
        year: y,
        month: m,
        monthlyRentOld: currentRent,
        monthlyRentNew: nextRent,
        escalationDate: currentEscDate
      });

      const crosses = (y === currentEscDate.getUTCFullYear() &&
                       m === currentEscDate.getUTCMonth() + 1);

      if (crosses) {
        currentRent = nextRent;
        nextRent = Math.round(currentRent * yearlyIncreaseFactor);
        const nextEsc = computeNextEscalation(currentEscDate, null);
        currentEscDate = nextEsc.date;
      }

      results.push({
        period: key,
        escDate: currentEscDate.toISOString().slice(0,10),
        rentOldPortion: invoice.oldPortion,
        rentNewPortion: invoice.newPortion,
        escalationAppliedThisMonth: crosses
      });
    }
  }

  return results;
}

// ---------- EXAMPLE RUN ----------
const out = runSimulation({
  contractSigned: dateYMD(2025, 1, 1),
  initialEscalationDate: dateYMD(2025, 1, 20),
  yearlyIncreaseFactor: 1.10,
  userOverrides: {
    // Example: override escalation date for March 2026
    // "2026-03": dateYMD(2026, 3, 10)
  }
});

console.log(JSON.stringify(out, null, 2));

```


Scan the entire project and determine whether the billing logic matches the following rules:

1. Rent has an initial base value.
    
2. A distinct current rent is tracked and updated only when escalation occurs.
    
3. Escalation percent is applied to the current rent to compute the next rent.
    
4. The next escalation date is stored, updated after each escalation, and may be replaced by a user-supplied override.
    
5. When generating an invoice for any month, rent is prorated by actual month length, including leap years.
    
6. If the escalation date falls inside the invoice month, the invoice splits into old-rent days (from day 1 until the day before escalation) and new-rent days (from escalation day through month end).
    
7. After prorating and applying escalation, the escalation date advances by the escalation frequency (typically one year) unless overridden.
    
8. User-edited escalation dates must be distinguishable from system-calculated ones.
    

Identify:  
• Exact files and functions where these rules appear.  
• Any deviations, missing steps, or conflicting logic.  
• Any implicit assumptions about dates, prorations, rent state, escalation state, or user overrides.  
• Any duplicated or inconsistent rent-calculation paths.



new deterministic model
```js
// rental-sim-fixed.js
// Deterministic, contract-correct billing engine.

// ---------- CONFIG ----------
const MONTHLY_RENT = 10000;
const ESCALATION_FREQUENCY_YEARS = 1;

// ---------- UTIL ----------
function dateYMD(y, m, d) {
  return new Date(Date.UTC(y, m - 1, d));
}

function daysInMonth(y, m) {
  return new Date(Date.UTC(y, m, 0)).getUTCDate();
}

// clamp invalid dates (Feb 30 → Feb 29/28)
function safeDateAddYears(date, years) {
  const y = date.getUTCFullYear() + years;
  const m = date.getUTCMonth() + 1;
  const d = date.getUTCDate();
  const dim = daysInMonth(y, m);
  const cd = d > dim ? dim : d;
  return dateYMD(y, m, cd);
}

function prorate(monthly, daysUsed, daysTotal) {
  return (monthly * daysUsed) / daysTotal;
}

// ---------- ESCALATION SCHEDULE ----------
function buildEscalationSchedule(initialEscDate, years, userOverrides) {
  const schedule = [];
  let current = initialEscDate;

  for (let i = 0; i < years; i++) {
    const key = `${current.getUTCFullYear()}-${String(current.getUTCMonth() + 1).padStart(2, "0")}`;
    const override = userOverrides[key] || null;

    const effective = override ? override : current;
    schedule.push(effective);

    current = safeDateAddYears(effective, ESCALATION_FREQUENCY_YEARS);
  }

  return schedule;
}

function escalationForMonth(schedule, y, m) {
  return schedule.find(
    d => d.getUTCFullYear() === y && d.getUTCMonth() + 1 === m
  );
}

// ---------- INVOICE ----------
function invoiceMonth({ year, month, oldRent, newRent, escalationDate }) {
  const dim = daysInMonth(year, month);

  if (!escalationDate) {
    return {
      old: oldRent,
      new: 0
    };
  }

  const escDay = escalationDate.getUTCDate();
  if (escDay > dim) return { old: oldRent, new: 0 };

  // Policy: old = days 1..escDay, new = escDay+1..end
  const oldDays = escDay;
  const newDays = dim - escDay;

  const oldPortion = prorate(oldRent, oldDays, dim);
  const newPortion = prorate(newRent, newDays, dim);

  return { old: oldPortion, new: newPortion };
}

// ---------- SIMULATION ----------
function runSimulation({
  contractSigned,
  initialEscalationDate,
  yearlyIncreaseFactor,
  userOverrides = {},
  years = 3
}) {
  const schedule = buildEscalationSchedule(initialEscalationDate, years, userOverrides);

  const results = [];
  let currentRent = MONTHLY_RENT;
  let nextRent = Math.round(currentRent * yearlyIncreaseFactor);
  let escIndex = 0;

  for (let y = contractSigned.getUTCFullYear(); y <= contractSigned.getUTCFullYear() + years - 1; y++) {
    for (let m = 1; m <= 12; m++) {
      const escDate = escalationForMonth(schedule, y, m);

      const line = invoiceMonth({
        year: y,
        month: m,
        oldRent: currentRent,
        newRent: nextRent,
        escalationDate: escDate
      });

      const crosses = !!escDate;

      if (crosses) {
        currentRent = nextRent;
        nextRent = Math.round(currentRent * yearlyIncreaseFactor);
        escIndex++;
      }

      results.push({
        period: `${y}-${String(m).padStart(2, "0")}`,
        escalationAppliedThisMonth: crosses,
        oldPortion: line.old,
        newPortion: line.new,
        effectiveEscDate: escDate ? escDate.toISOString().slice(0, 10) : null
      });
    }
  }

  return results;
}

// ---------- EXAMPLE ----------
const out = runSimulation({
  contractSigned: dateYMD(2025, 1, 1),
  initialEscalationDate: dateYMD(2025, 1, 15),
  yearlyIncreaseFactor: 1.10,
  userOverrides: {
    // "2026-03": dateYMD(2026, 3, 10)
  },
  years: 3
});

console.log(JSON.stringify(out, null, 2));

```


so right now, there are a number of issues with the calculation of the invoice.

  

we need to caluclate prorated rate for each escalation on the months that escalation is applied. so when a invoice is generated, for the next month, if an escalation is there, then the old rent has to be applied till the previous date of the escalationdate. that means, if the next esaalation date is 12 january, from 1-11, its the old date and from the 12 to 31st is the new rent. so the invoice will have a sum of the old rent plus the new rent. it has to also take care into the actual days of the year, maybe using utc. because months can have 31 or 30 days or it can be 28 or if its a leap year, then use 29. so for that we can use this new Date(Date.UTC(y, m, 0)).getUTCDate()?

  

currently the invoice calculation for the transitionary month might be going wrong. also is the escalation percentage growing? it should never change.
# The Mapping Kit

From *The AI Value Stream Handbook*, Appendix B.

Chapter 2 tries the symbols and the worksheet on FQ's billing case, along with six of these questions.

## Symbols for a Service Workflow Map

| Symbol | What it shows | What to write on it |
|---|---|---|
| Lane | One person, team, system, or AI step. The customer gets the top lane, and each AI step gets its own. | The lane's name |
| Process box | One step, where someone or something works on the case | The step's name and who does it |
| Data box | The step's numbers, under its process box | PT, wait before the step, LT, %C&A, and C/T where measured |
| Wait triangle | Time before a step starts when no one on the team is working on the case, including outside parties' work the workflow can't shorten | The wait in calendar hours or days |
| Handoff arrow | The case passing from one lane to another | What travels with it, such as "one-line summary" |
| Rework loop | An arrow back to an earlier step when work comes back | What sent it back, and how often |
| Rule flag | A wait set by a law, an outside rule, or a risk policy, or one that comes from physical work or an outside party you can't shorten | The rule in one line, and its owner |
| Timeline ladder | Waits on the upper rungs and PT on the lower rungs, along the bottom of the map | Each wait and each PT, with LT, PT, activity ratio, and, where it applies, rolled %C&A at the right |

FQ's maps in Chapters 2 and 3 use lanes, because the case passes between P., the chat assistant, and two billing teams. The maps in Chapters 4 to 14 draw each path as one row of steps, wrapped onto a second row when it's long. They use the same data boxes but no lanes.

## Where to Find the Timestamps

| Kind of workflow | Start event | End event | Source of the timestamps |
|---|---|---|---|
| Customer contact (billing, support) | First message or call about the problem | Problem fixed, and the customer told | Chat and call logs, the case system, the billing system |
| IT request or access | Form submitted | Access or service works | Ticketing system, identity provider, provisioning logs |
| Incident | First report | Service restored and confirmed | Ticketing system, monitoring alerts, change records |
| Maintenance | First warning or failure | Machine back in production | Sensor alerts, work orders, parts orders, production logs |
| Dispute or claim | Customer's first report | Final decision or claim paid | Case system, payment system, and network or carrier records |
| Return | Return started | Refund issued | Order system, carrier scans, warehouse system, payment system |
| Authorization or permit | Order or application submitted | Approval in hand, or work allowed to start | Practice or permit system, payer portal or inspector portal, scheduling |
| Invoice | Invoice received | Payment sent | Inbox, AP system, receiving system, payment runs |
| Contract | Request to buy | Contract signed | Request system, contract system, email with the vendor |
| Loan | Application received | Loan funded or declined | Loan origination system, document portal, credit files |
| Hiring | Application received | Offer made final | Applicant tracking system, calendars, background check portal |

## The Timestamp Worksheet

Pull a month of records for the group, join every contact or record about one problem into one case, and check about 20 joined cases manually. Join two records when they share an account or a reference number and actually concern the same problem. Each record must also come within a set time window of the one before. FQ used 7 days.

A chat log might record the customer by email address and a case system by account number. Join the two through a record that stores both keys, such as the customer file, and then match each pair of records on that key and on the time window. Some won't join. Count those, and read a sample of them individually before you trust the month's LT, because without that check a case with a missing record typically shows a shorter LT.

| Case | Event | System | Timestamp (calendar time) | Step it starts or ends | Notes |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Every row uses calendar time, which counts nights and weekends. Convert any business-hours figure, typically from a ticketing report, before it goes on the map. Check that the LT of every step, added together, equals the time from the start event to the end event, because a gap means a step or a wait is missing. Expect gaps. Beside each wait, note how much of it fell outside working hours. Those hours need someone on cover (an on-call rota, say) or a system that works unattended. But the wait inside working hours needs a rule or a better route, or less work arriving.

## Questions for the Walk-Through

Walk one recent case near the median through every team it touched, with the people who did the work, at their screens. Use the same questions with each person to make the answers line up step by step. And time each step while they show you.

- What did you do with this case, and how long did it take?
- What were you waiting for before you could start? Was the wait set by a batch, a schedule, or an outside party? How did you learn that the work was ready?
- What arrived with the case, and what did you have to look up, correct, or ask for?
- Out of 10 cases such as this one, what share can you use as they arrive?
- Where does the case go next, and what do you send with it?
- Which rule decides what you can do with it, and who can change that rule?
- What does your report or dashboard count, and does it count this case as done?
- How often does a case such as this one come back, and why?
- What does your system record when you start and finish, and what does it miss?

Write each answer on the map. The answers to the fourth question are the %C&A values of the step before each person, so write each one on that earlier step. The person's own step gets its number from whoever comes next. Replace an answer with a count from a month's records where a system keeps one, because one walked case can't give a rate. The sixth question shows whose agreement each fix will need, and the last two show where rework starts and what timestamps to check by hand against the system's own records.

## Practice with the Laptop Request

This practice map uses the laptop request from the primer (the short example before Chapter 1), so you can check your answers with its table. Put each event on a step and complete a data box for each step. Then read the answers.

| Case | Event | System | Timestamp (calendar time) | Step it starts or ends | Notes |
|---|---|---|---|---|---|
| 1 | Request form opened | Service desk tool | Monday 14:00 | | Hiring manager |
| 1 | Request submitted | Service desk tool | Monday 14:05 | | |
| 1 | Request opened by the desk | Service desk tool | Tuesday 10:05 | | |
| 1 | Order placed | Purchasing system | Tuesday 10:10 | | Has both the request number and the order number |
| 1 | Delivered to the office | Supplier's tracking page | Thursday 10:10 | | Has the order number but not the request number |
| 1 | Setup started | Service desk tool | Friday 08:10 | | IT technician |
| 1 | Laptop handed over | Service desk tool | Friday 08:50 | | End event |

A month of requests gives the %C&A counts. The service desk sends back 1 request in 4 for a missing start date, and the supplier queries 1 order in 20. The technician finds 1 delivery in 50 damaged or incomplete. One new hire in 10 finds an account or an app missing on the first day.

1. Which step does each event start or end, and what are each step's PT, wait, and LT? Check that together they come to the time from the first event to the last.
2. What's the activity ratio?
3. Which step gets each %C&A value, and what's the rolled %C&A?
4. Which wait does the first check keep, and what do the team's own waits add up to?
5. Does any wait pass the third check, and on which rung would you fix the 75 percent?

### Answers

1. Step 1, Request a laptop, takes 5 minutes of PT between 14:00 and 14:05 on Monday, with no wait before it. Step 2 waits 20 hours until the desk opens the request on Tuesday at 10:05, then takes 5 minutes. The supplier's 48 hours are step 3, all wait and no PT, and the purchasing record links that step to the request because it stores both numbers. Step 4 waits 22 hours from Thursday 10:10 to Friday 08:10 and takes 40 minutes, for a total LT of 90 hours 50 minutes, the same as the clock.
2. The activity ratio is 50 minutes of PT over 90 hours 50 minutes of LT, about 0.9 percent.
3. Each value goes on the step that produced the work. The manager's step gets 75 percent and the desk's step 95 percent, while the supplier's step gets 98 percent and the technician's 90 percent. No step on this map is rework, and a clean request goes through each one. The rolled %C&A comes to about 63 percent (0.75 × 0.95 × 0.98 × 0.90).
4. The first check keeps the supplier's 48 hours, because an outside party does that work, and the wait gets a rule flag. The 20 hours before the service desk and the 22 hours before the technician are the team's own, 42 hours in all. The second check looks for a cheaper rung that removes them.
5. No wait passes the third check, because the request is a form with fixed fields and nobody has to read messy input. The 75 percent comes from a missing start date. The first fix is on rung 2: make the start date a required field. The desk then stops sending requests back for it.

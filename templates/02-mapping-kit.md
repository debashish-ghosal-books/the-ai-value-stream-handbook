# The Mapping Kit

From *The AI Value Stream Handbook*, Appendix B.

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

FQ's maps in Chapters 2 and 3 use lanes, because P.'s case passes between P., the chat assistant, and two billing teams. The maps in Chapters 4 to 15 draw each path as one row of steps, wrapped onto a second row when it's long. They use the same data boxes but no lanes.

## Where to Find the Timestamps

| Kind of workflow | Start event | End event | Source of the timestamps |
|---|---|---|---|
| Customer contact (billing, support) | First message or call about the problem | Problem fixed and the customer told | Chat and call logs, the case system, the billing system |
| IT request or access | Form submitted | Access or service works | Ticketing system, identity provider, provisioning logs |
| Incident | First report | Service restored and confirmed | Ticketing system, monitoring alerts, change records |
| Maintenance | First warning or failure | Machine back in production | Sensor alerts, work orders, parts orders, production logs |
| Dispute or claim | Customer's first report | Final decision or claim paid | Case system, payment system, and network or carrier records |
| Return | Return started | Refund issued | Order system, carrier scans, warehouse system, payment system |
| Authorization or permit | Order or application submitted | Approval in hand, or work allowed to start | Practice or permit system, payer or inspector portal, scheduling |
| Invoice | Invoice received | Payment sent | Inbox, AP system, receiving system, payment runs |
| Contract | Request to buy | Contract signed | Request system, contract system, email with the vendor |
| Loan | Application received | Loan funded or declined | Loan origination system, document portal, credit files |
| Hiring | Application received | Offer made final | Applicant tracking system, calendars, background check portal |

## The Timestamp Worksheet

Pull a month of records for the group, join every contact or record about one problem into one case, and check about 20 joined cases by hand. Join two records when they share an account or a reference number and concern the same problem. Each record must also come within a set window of the one before, and FQ used 7 days.

| Case | Event | System | Timestamp (calendar time) | Step it starts or ends | Notes |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Use calendar time on every row, nights and weekends included, and convert any business-hours figure before it goes on the map. Check that the steps' LTs add up to the time from the start event to the end event, because a gap means a step or a wait is missing.

## Questions for the Walk-Through

Walk one recent case near the median through every team it touched, with the people who did the work, at their screens. Ask each person the same questions, and time each step while they show you.

- What did you do with this case, and how long did it take?
- What were you waiting for before you could start, and how did you learn that the work was ready?
- What arrived with the case, and what did you have to look up, correct, or ask for?
- Out of 10 cases such as this one, how many can you use as they arrive?
- Where does the case go next, and what do you send with it?
- Which rule decides what you can do with it, and who can change that rule?
- What does your report or dashboard count, and does it count this case as done?

Write each answer on the map where it belongs. The answers to the fourth question are the %C&A values of the step before each person, so write each one on that earlier step. The answers to the sixth tell you whose agreement each fix will need.


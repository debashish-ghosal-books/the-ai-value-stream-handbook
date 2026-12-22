# The AI Value Stream Template

From *The AI Value Stream Handbook*, Appendix A.

Copy these pages for each workflow. Have the process owner and the IT leader work through them together in order, one step at a time. Chapter 3 shows them filled in for FQ, and each case in Chapters 4 to 14 is the same page for a different workflow.

## Step 1: Scope the Stream

| Field | Your answer |
|---|---|
| The item the map follows (the customer's problem, the request, the order, not a chat or a ticket) | |
| Start event, as a system records it | |
| End event, as a system records it | |
| Group of cases the change covers, and its monthly volume | |
| Process owner (sets the rules) | |
| IT leader (in charge of the systems, data, and controls) | |
| Owner of each policy or outside rule on the map | |

## Step 2: Map the Current State

| # | Step | Who | PT | Wait before step | LT | %C&A |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| | **Total** | | | | | |

| Measure | Value |
|---|---|
| LT (sum of the steps' LT, checked against the clock) | |
| PT (sum of the steps' PT) | |
| Activity ratio (PT ÷ LT) | |
| Rolled %C&A (the product of the %C&A of the steps every clean case passes through) | |
| Median, mean, and 90th percentile LT for the group | |

## Step 3: Rank the Waits

| Rank | Wait | Hours or days | Share of LT | Kind (queue, handoff, approval, rework loop, or missing information, and say if a batch, a schedule, or outside work sets it) | Cause, in one sentence | Rule that sets it, and its owner | System that runs it, and its owner |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |

## Step 4: Choose the Fix for Each Wait

Run the three checks on each wait, in order, then pick the lowest rung of the ladder that removes it.

| Check | Question | If yes | If no |
|---|---|---|---|
| 1 | Does a law, an outside rule, or a risk policy set this wait, or does it come from physical work or an outside party you can't shorten? | Keep the step and mark it with a rule flag. Work on what's around it, such as when the case arrives and what's missing from it. Write the wait's cost in hours for the rule's owner. A law, an outside rule, or physical work won't move. For the company's own policy, send its owner that cost and list the review as an open question. | Go to check 2. |
| 2 | Does a cheaper rung remove the wait (removing a step, changing a rule or a handoff, or a plain rule or integration)? | Use the lowest rung that removes it (rungs 1 to 3). If a system already records the fact someone waits for, use a lookup. | Go to check 3. |
| 3 | Does the wait come from messy input that someone has to read and judge (free text, documents, photos, recorded calls)? | AI is a candidate (rungs 4 and 5). Write down the hours of LT the wait still holds after the rung 1 to 3 fixes, the most an AI step can remove. It still has to pass steps 5 and 7. | Look again at checks 1 and 2, or leave the wait and record why. |

| Rung | Fix | What it changes |
|---|---|---|
| 1 | Remove the step | A step, and the wait in front of it, goes away |
| 2 | Change the rule or the handoff | Who can decide what, or where a case goes and what goes with it |
| 3 | Automate with a plain rule or integration | A system does the step from facts another system already holds |
| 4 | AI assists a person | A model reads messy input and prepares the work, and a person decides |
| 5 | AI acts, with a person checking | A model decides within limits, and a person samples its decisions |

| Wait | Check 1 | Check 2 | Check 3 | Hours left after rungs 1 to 3 | Fix | Rung | Hours it should remove |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

## Step 5: Set the Guardrails

| Change | Owner | What it must never do | How someone finds its mistakes | Where its rework goes on the map | Stop rule |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

For an AI step, also record the data it can see and who approved that access, and each field an outsider can fill. List each action a system takes on the model's output, with the system limit that refuses the action whatever the model says. Add the planted test inputs that check each limit before go-live. Record the weekly sample size and who reads it, and what runs in its place when the stop rule applies.

## Step 6: Draw the Future State and Set Targets

| # | Step (path: ____, share ___%) | Who | PT | Wait before step | LT | %C&A |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| | **Total** | | | | | |

| Path | Share | LT target | LT target with the AI step's mistakes counted | Activity ratio | Rolled %C&A |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| **Weighted** | **100%** | | | | |

## Step 7: Pilot and Measure

Appendix D gives the test each answer has to pass.

| Field | Your answer |
|---|---|
| Baseline: weeks, cases, median, mean, and 90th percentile LT, and the repeat or rework rate | |
| Noise band: the highest weekly median minus the lowest, as a share of the median | |
| Comparison group, and how you split the cases | |
| Closed cases needed per side, and weeks per stage | |
| Stage 1: rules, removed steps, and integrations, with dates | |
| Stage 2: dates, and how you give the AI step to half the pilot side's cases while the other half stays on the rules alone | |
| Shadow run of the AI step during stage 1: weeks, and the cases where it would have been wrong | |
| Definition of an AI mistake, who marks it, and the weekly sample | |
| Break-even mistake rate, the stop limit, and who switches the step off | |
| Targets: median LT and repeat or rework rate, plus %C&A at the AI step | |
| Second measure for the AI step, if any (such as staff hours or cost), and its target number, set before the pilot | |
| Keep rule: the AI step stays if its cases finish sooner than the rules-alone cases in the same weeks, with its mistakes counted in their LT. It also stays if their LT is no worse and the plan set a second measure, such as staff hours, and its number before the pilot. | |
| Roll-back rule (back to stage 1) | |
| Read-out date: when 9 in 10 cases on each side have closed. Plan it as the last intake day plus the 90th percentile LT of the baseline, plus any repeat window your measures count. Report the rest as open | |
| The price of an hour: work, cash, revenue, and capacity | |
| Map owner, monthly check, and the changes that trigger a remap | |

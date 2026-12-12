# The Pilot Plan

From *The AI Value Stream Handbook*, Appendix D.

Complete this page with step 7 of Appendix A before any change goes live. Chapter 16 explains each line. Change a default before the pilot starts or not at all, and write down why.

**1. Owners.** Give every rule, lookup, integration, and AI step an owner and a stop rule, and define each AI step's mistakes and where their rework goes on the map.

**2. Baseline.** Pull at least four weeks of the group from the report the pilot will use, with each path's case count, median, mean, 90th percentile, and repeat or rework rate. The gap between the highest and lowest weekly median, as a share of the median, is the noise band.

**3. Size.** Run each stage for at least two weeks, and until each side of the split closes 30 cases, or 100 for a measured result (defaults). Report fewer than 30 as interim.

**4. Split.** Split by case or account number when the two sides don't share a queue. Otherwise, split by site or team, or show that the comparison side stayed inside the noise band.

**5. Stages.** Run the rules alone first, with the AI step in shadow mode and planted instructions testing each system limit. Stop there if the rules meet the targets, or if the AI step could take less than 10 percent off their mean LT even with no mistakes (default).

**6. Stop rule.** Each week, someone who opens the source checks the larger of 20 or 10 percent of the AI step's decisions, and 2 known-wrong seeds go into the reviewers' work (defaults). A reviewer who passes a seed, or overrides fewer than 2 percent while the sample finds mistakes, has stopped checking (default). Put the mistake limit at half the rate at which the AI stage's mean LT would equal the rules', or lower where a mistake harms someone (default). Check that chance alone won't trip the limit for a step working at its target, and read the rate over four weeks when a week's count is small. The first trip switches the step off until the owner makes one change, and the second rolls back to the rules.

**7. Read-out.** Read a stage after 9 in 10 of its cases on each side have closed (default), and report the rest as open.

**8. Decision.** Keep the AI step when its median is shorter than the rules' by more than the noise band, with its 90th percentile no worse. It can also stay on a second measure such as staff hours or cost, when the report states that number. Its median must then be no worse than the rules', within the noise band. After fixing one pattern from the mistake log, run at least one more week (default). Otherwise, roll back to the rules.

**9. Report.** Give each change a table row and one line: split, cases per side, open cases, decision. Add each AI step's monthly running cost. Someone outside the pilot should be able to rebuild every number from the case record.

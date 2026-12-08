---
title: The Audit that Teach Control
date: 2026-10-30
authors:
  - Ruchika Kapur
summary: Why closing a finding is not the same as improving how we detect it.
tags:
  - SAP Process Control
  - SAP Audit Management
  - Internal Audit
draft: false
---

Try this your internal Audit Team: pull the findings from 3 years ago and count how many of those exceptions are still happening. If it is more than handful, ask yourself whether the organisation learned anything or just finished the actions. They are not the same things.

The usual path goes like this. A finding is raised, management agrees an action, evidence gets uploaded, the finding closes. The monitoring rule that missed the problem in the first place stays exactly as it was, so the blind spot waits for the next audit or the next incident.

In SAP, two tools are involved. Process Control handles control monitoring and Audit Management handles audit planning and execution. One finds exceptions through monitoring rules, the other independently assesses risks, controls and deficiencies. In most organisations they run side by side and barely talk.

I think audit findings should change how controls are monitored and monitoring should change how audits are planned. Connecting two modules won't do that on its own. The aim is assurance that learns from its own failures.

## Two teams, same risks, little exchange

The monitoring team maintains business rules in Process Control. Those rules flag transactions or conditions that need investigation, and exceptions go out for follow-up. Meanwhile internal audit plans its work in Audit Management: procedures, data requests, samples, control tests, findings.

Both teams often work on the same risks and controls, sometimes with the same data, yet what one learns rarely changes what the other does.

Audit ends up repeating work monitoring has already been done. A rule may have covered the whole population, and the auditor still starts with a data request and a sample.

Monitoring doesn't learn from audit either. When an auditor finds something, the rule missed, a finding is reported and an action agreed, but nobody is asked to look at the rule.

Both teams finish their jobs, and the organisation keeps making the same mistakes. I would call that a design problem in how the work connects more than a technology problem.

## Closing the loop in both the directions

The fix is a feedback loop between continuous monitoring and independent audit, running in both directions.

![Closed-loop SAP workflow between Process Control and Audit Management](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjuklWS3Af7oFFsLUGTKfH0Bdy6DTqFPp67y5VRp43D8AZaip117yOf_zig_ZUa7CspqmE7nQLSC7fMaPJ9RU_NE2W32toqeCa7vg3mMyphDE1CPoaIw7gXhIb9_bKAfaK1Ol8T-rm8zTNcU9mqjCX1o7_shZ7zpmqnMQuGdtUSu1xh394A2VrzicLP40M/s1600/Closed-Loop%20SAP%20Workflow%20Infographic.png)

One direction is easy. Existing Process Control rules can feed audit procedures in Audit Management, and auditors can use Ad Hoc Queries to look at exceptions across the whole population in scope instead of rebuilding analytics or leaning only on samples.

The reverse direction is harder. Audit findings can go back to Process Control as ad hoc issues, but they arrive unassigned. Audit knows what it found, not which control or owner it belongs to, so the issue goes to the fallback person, who picks the object from the list and assigns an owner. Until then the issue just sits there. The system has moved the finding, but nobody has yet decided what it means for monitoring.

Not every finding needs a new rule. Some call for a change to the control, the data or the process itself. What matters is that a significant finding leads to a documented decision on whether current monitoring is still good enough.

The loop isn't closed when an issue is transferred, assigned or an action completed. It closes when someone has worked out what has to change so the same failure doesn't slip through again.

## Closing a finding isn't the same as learning from it

Organisations tend to formalise the activities that are easy to track: findings raised, actions agreed, owners assigned and deadlines met.

Whether the monitoring mechanism itself should change is less straightforward. It requires technical judgement, coordination between teams and a willingness to revisit something that may already have been considered complete. As a result, a finding can be closed while the underlying detection gap remains.

This does not mean every audit finding should produce a new business rule. Some findings concern isolated incidents. Others require changes to process design, access rights, training or management oversight. Some may reveal a weakness in the data rather than the monitoring logic.

Every significant finding should trigger a documented decision about whether the existing monitoring remains adequate. If a rule change is justified, the control owner should implement it, test it and retain evidence of the outcome. If no change is needed, the rationale should be documented. This turns learning from an informal expectation into a governed activity.

Organisations could also measure audit impact by tracking how many relevant findings led to a reassessment of monitoring, what changes resulted in and whether those changes addressed the identified gaps not simply how many actions were closed on time.

Closing an action matters. Improving the organisation's ability to detect recurrence matters too. They are not the same achievement.

## The independence question cannot be ignored

A connected assurance process introduces a legitimate concern: what happens when internal audit and management rely on the same business rule? If the rule is wrong, both teams may reach the same incorrect conclusion. A shared rule can create a shared blind spot, making two assurance activities look more independent than they really are.

The answer is not to prevent audit from using existing monitoring. It is to distinguish reuse from reliance without challenge.

Before relying on a rule, the auditor should assess its purpose, logic, scope, relevant data and treatment of exceptions. Audit should also retain the ability to perform independent procedures where necessary, including alternative analytics or substantive testing.

The reverse concern matters just as much. If audit findings lead to monitoring changes, is audit beginning to design management's controls?

Internal audit should explain what the evidence reveals, identify the risk that the existing monitoring fails to address and recommend the outcome required. Management or the designated control owner should remain accountable for designing, implementing and operating the control and its monitoring.

Audit can subsequently assess whether the response is appropriate and whether the revised monitoring works as intended. The feedback loop therefore needs explicit ownership and independent challenge.

## What leaders must change

Technology can facilitate the connection. Three changes in working practice determine whether it delivers value.

- Move from sampling by default to testing by risk. Where a validated rule and sufficiently complete data allow it, full-population testing can provide broader coverage of the specific conditions under examination. But audit should not become an exercise in querying whatever happens to be measurable in SAP. Risks involving judgement, estimates, culture, management behaviour and processes outside the available data still require appropriate audit procedures. The audit plan must remain risk-led, not rule-led.
- Make monitoring reassessment part of finding follow-up. A significant finding should not disappear from organisational attention simply because immediate corrective action has been completed. The team responsible should decide whether monitoring remains adequate and document that decision. Where repeat exceptions expose a known detection gap, reassessment should be expected and any decision not to change monitoring should be justified.
- Treat the business rule as something that needs assurance. When both control monitoring and internal audit use the same rule, its quality becomes a governance concern. Is the logic correct? Does it cover the relevant population? Are the thresholds appropriate? Who can change it? Is the change history traceable? Has the rule been tested after modification? Auditors need enough rule literacy to challenge the logic without taking ownership of its design.

## Making the loop work in practice

A few failure points are easy to predict.

- **Disputed findings must remain visible.** If only accepted findings enter the normal integration workflow, rejected or disputed findings could disappear from the feedback process. Track their status and rationale separately, and escalate material disagreements through governance.
- **Issues need ownership.** Issues from audit arrive unassigned and go to the fallback person, who has to pick the object and owner. That role needs a named person and a defined timeframe for assignment. Otherwise, integration merely moves the backlog from one place to another.
- **Rule changes need accountability.** Each change should have an accountable owner, documented justification and appropriate testing. Distinguish findings that change a rule from those that change the underlying control or require no monitoring change.
- **Measure whether the loop works.** Track whether recurring exceptions decline, monitoring gaps are addressed, disputed findings remain visible and rule changes produce the intended results. These measures won't prove that all failures have been prevented, but they can show whether the organisation is learning.

When the same material exception recurs, the responsible team should reassess why the previous response was insufficient. A rule change may be necessary, but so might a change in control design, data quality or accountability. Changing rules for the sake of it helps nobody. The goal is to stop recurring failures becoming accepted features of the control environment.

## Three questions for your next audit committee

The building blocks for this feedback loop may already exist in many SAP GRC landscapes. The harder challenge is establishing the accountability and governance needed to make it work.

1. **How many of this year's findings were also findings last year?** If the number is high, are we resolving isolated incidents, or repeatedly encountering weaknesses the organisation has failed to address?
2. **How many audit findings led to a reassessment of continuous monitoring?** If the answer is unknown, we may be measuring action closure without measuring whether our capacity to detect future failures has improved.
3. **Who independently challenges the rules that both monitoring and audit rely on?** If nobody owns that question, a shared rule may be creating a shared blind spot.

Internal audit has spent decades identifying failures, recommending improvements and verifying remediation. Those responsibilities remain essential. But a finding that closes without improving the organisation's ability to detect the next failure represents a missed opportunity to learn.

SAP Process Control and SAP Audit Management can help connect what an organisation monitors with what independent assurance discovers. Technology provides a mechanism; governance determines whether that mechanism changes anything.

The real test is not whether the two modules exchange findings. It is whether the next audit begins with better monitoring because of what the last audit discovered.

**Internal audit has spent decades being the last line of defence. In a connected SAP landscape, it can become something more useful: the line that teaches the others.**

*This article was first published on [Governance Pathways](https://governancecompliancepathways.blogspot.com/2026/10/the-audit-that-teach-control.html).*

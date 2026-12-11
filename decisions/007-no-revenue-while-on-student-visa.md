# Decision 007: No real payments while the founders are on student visas; Sprint 6 measures willingness to pay instead

**Date:** 2026-12-10
**Status:** Active. The product lead made this choice during Sprint 6. It changes how the Sprint 6
plan (`sprints/sprint-6-plan.md`) measured success. It does not change the goal.

## Context

The Sprint 6 plan set this goal: by Dec 11, at least 2 strangers would pay $20 for a pre-trip call
through Stripe, and each payment would have a Stripe record in GitHub.

The product lead is an international student in the United States on a student visa. Decision
005 already noted that both founders are international students and that taking money or running
a for-profit business may need work authorization. Selling a service and earning revenue in the
US without that authorization could put the product lead's legal status, and so their ability to
finish their degree, at risk. This is a personal legal constraint. It applies outside this course,
and it cannot be traded off to finish a sprint as written.

## Options considered

1. **Take real $20 payments through Stripe, as planned.** This is the strongest proof of demand.
   Rejected: it means earning revenue in the US without work authorization, which risks the
   product lead's student status.
2. **Record each stranger's stated willingness to pay $20, and schedule the call for after the
   sprint, with no money taken.** Chosen. It keeps the goal (real strangers, from a real channel,
   committing to the $20 call) while staying within visa rules.
3. **Drop the customer goal for this sprint.** Rejected: the sprint's purpose was to reach
   strangers beyond the team's network, and that can still be tested without taking money.

## Decision

Until the founders have confirmed that they may legally take revenue, PengPal takes no real
payments. In Sprint 6:

- "Paid call" is measured as a stranger's recorded willingness to pay $20, with the call booked
  for after the sprint.
- The payment step on the live site stays a walk-through, with no real charge.
- Each commitment still needs a note in GitHub: anonymized ID, date, source channel and host. A
  stranger is defined as in the Sprint 6 plan.

## What this costs

Stated willingness to pay is weaker evidence than payment. Sprint 3 showed that people say yes
more easily than they pay, which is why Sprints 4 and 5 used real deposits. Sprint 6 results
should be read with this in mind.

## What would reopen this

- Written guidance from BYU's international student office saying how, or whether, the product
  lead may take revenue, or
- A team member or entity legally able to take payments in the US.

## Open items

- Ask BYU's international student office (first flagged in decision 005) and record the answer
  here.
- Commit the Sprint 6 evidence: the outside test booking note, the anonymized sign-up list with
  source field, and the willingness-to-pay notes.

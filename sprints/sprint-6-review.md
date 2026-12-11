# Sprint 6 Review

**Window:** Nov 27, 2026 to Dec 10, 2026
**Sessions reviewed:** 3 across 1 project (Claude Code 3, Codex 0; 0 sessions excluded)
**Not visible to this review:** nothing reported at first. Added Dec 10: a validation spreadsheet,
Supabase, Facebook groups, Instagram and posters.

## Where the work lives

- **Repo:** ShulinZZZ/MSB-341_Shulin_Repo, public, shared with sdmurff and the TA. 1 commit in the
  window: Nov 27, "Sprint 6 plan".
- **Live:** https://shulinzzz.github.io/MSB-341_Shulin_Repo/product/pengpal/ (prototype with trip
  pass) and `?join` (sign-up form). Neither changed in the window. The form still has no Formspree
  ID, and the Supabase work (spec 008) is still a draft.
- **Company brain (Notion):** opened once on Dec 1 (search and fetch). No edits were made from
  these sessions.

## When you worked

3 of 14 days active, all in sessions: Nov 27 (planning, about 2.5 hours, 9 prompts), Dec 1 (one
short session, about 7 minutes, 4 prompts) and Dec 10 (this review). No activity Dec 2–9. Most of
the session time came at the start of the sprint.

## Where you got stuck

- **Scope, Dec 1.** You asked whether to add a host-side app (possibly a WeChat mini program) to
  this sprint, and whether to spend the sprint building instead of selling. It ended with a
  question about what to work on this week under the original plan. No commits or files followed.
- No other sessions showed retries or errors. The lack of activity from Dec 2 to Dec 9 is the
  larger gap.

## What took the most time

Planning. The Nov 27 session (the `/sprint-plan` interview, reviewing progress so far, writing and
pushing the plan) used 9 of the 18 prompts and nearly all the session time. The Dec 1 scope talk
used 4 prompts, and this review used the rest.

## Learning sessions

None logged this sprint. The sprint's work was Launch and Learn (see Axis).

## Axis

**Launch and Learn.** The only work produced was a plan for a public paid launch: a booking and
payment page for strangers, sign-up tracking by source, and a demand test. No build, discovery or
design work was recorded.

## Against your plan

**Goal was:** Live by Dec 5: a stranger can find, book and pay $20 without contacting us. By Dec 11:
15 sign-ups and at least 2 paid calls from strangers, and every non-buyer asked what they'd use
instead.

The repo and sessions show no work toward the goal. None of the five "done looks like" items are
in GitHub:

- No Stripe payment step on the live site, and the site was not changed in the window.
- No test booking note or Stripe record.
- No Supabase table and no sign-up CSV (S01, S02…).
- No paid-call notes.
- No source field or record of strangers.

On Dec 10, decision 007 recorded a change: because of student visa rules, the product lead takes
no real payments, and "paid call" is measured as recorded willingness to pay, with the calls
scheduled after the sprint.

**Update, Dec 10 (evening):** The work was tracked outside the repo, in a spreadsheet and in
Supabase, and none of these sessions saw it. It was committed on Dec 10 to `discovery/PengPal/sprint-6/`:

| Target | Recorded result |
|---|---|
| Stranger can find, book and reach payment by Dec 5 | 21 outside test bookings (Nov 25 – Dec 9); 4 got stuck |
| 15 sign-ups, with timestamp and source | 17 (Facebook groups 6, posters 7, Instagram 4) |
| 2 paid calls from strangers | 4 Instagram strangers said yes to $20; no money taken (decision 007); calls Dec 14–19 |
| Every non-buyer asked what they'd use instead | 5 of 5 |

Not done as planned: no Stripe record (decision 007), and no paid call was delivered in the window.
The plan's Changes note was added on Dec 10, not when the change was made.

---

## Your retro

*The builder's own answers, recorded word for word in step 7.*

**Did you hit the goal?** Yes. The public URL is live, and a reviewer can open it and walk through to the payment step. Someone outside the team did a test booking with no help from us. Sign-ups are done, and one stranger signed up through Instagram. The paid calls are recorded as willing to pay: as an international student I can't actually ask people to pay, so the calls are scheduled for after this sprint.

**What did the report show you?** I didn't expect finding strangers to cost this much. Marketing campaigns cost more than I expected, so I need a cheaper way to acquire customers.

**If the plan changed, why?** The goal stayed the same: get to customers. What changed is how I measured it. As an international student on a student visa, I can't legally sell or earn revenue in the US. So I counted "willing to pay" in place of actual payments, and scheduled the calls for after the sprint. I wasn't willing to risk my student status to hit the goal exactly as written.

**Actual difficulty:** 4, up from the 3 I predicted. Marketing and selling were new to me, and I had little experience or knowledge to draw on. Being an international student who is less familiar with the American market made it harder.

**What will you change next sprint?** I'll study the marketing side of the business and add learning sessions to next sprint. I'll also check the logistics before committing to the plan, and make sure the goals are realistic.

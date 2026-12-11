# CLAUDE.md

Loaded at the start of every Claude Code session in this repo. Keep it current. It should let
a brand new session act like a colleague who already knows what you are working on and why.

## What I am building

- **What it is:** PengPal, a service that connects first-time foreign travelers in China with
  young, English-speaking Chinese locals who help them navigate transportation, payments,
  food, and authentic local experiences. Pilot cities: Chongqing + Shanghai (decisions/003).
  Currently a clickable prototype with a $49 trip pass (spec 006) and a sign-up form (spec 007);
  first trips are to be hand-matched.
- **Who it is for:** People planning a first-time trip to China in the next year.
- **My role:** Product lead, PM, and builder on a team.
- **Why they would use it:** Assumed problem, not yet validated with travelers — it comes from
  helping BYU friends travel in China, where they struggled with Chinese apps, QR-code
  payments, and transportation because Google Maps, card payments, and Uber don't work well
  there.
- **Previous project (Sprints 1–2):** MCAT Prep Tracker / Gapmap at product/mcat/. Dropped
  after Sprint 2 tests showed it needed far more than a personalized plan to be useful.

## Current state

- **Sprint 6 (Nov 27 – Dec 10, closed):** Goal was strangers finding, booking and paying $20.
  Results in discovery/PengPal/sprint-6/: 21 outside test bookings, 17 sign-ups (Supabase), 12 said
  yes to $20 (4 Instagram strangers), 5 non-buyers' reasons. No real payments, per decision 007
  (student visa). Review: sprints/sprint-6-review.md. Next: Sprint 7 plan.
- **Sprint 5 result:** 5 of 8 travelers paid (T19–T26); GO called Nov 23 (decision 006).
- **Live at:** https://shulinzzz.github.io/MSB-341_Shulin_Repo/product/pengpal/
- **Biggest open risk:** Whether travelers will actually pay, not just say they will; after
  that, host verification and traveler safety. Hosts are unpaid language-exchange partners and
  only the pre-trip call is paid, because of China legal limits (decisions/004, 005).

## How this repo works

- Non-code work is committed as files, same as code. Interviews, experiments, pricing models,
  and usability findings all live here.
- Specs go in `specs/` and are written before building. When asked to build something
  non-trivial, check for its spec first. If there is none, draft one and confirm it before
  writing code.
- Meaningful choices get a numbered record in `decisions/`, written when the choice is made,
  including what was rejected and why.
- Sprint plans and reviews live in `sprints/`. The plan is committed on day one.
- Never put real names, emails, or phone numbers in this repo. Anonymize.

## Stack and conventions

- **Stack:** Vanilla HTML/CSS/JS, no framework, no backend. Data persists in the browser via
  localStorage (per specs/001, 002, and 004).
- **Deploy:** GitHub Pages, serving straight from `main` (root). A push to `main` goes live
  within a minute or two — no build step.
- **Testing and style:** [fill in as they emerge]

## Working with me

- Ask before large refactors or before adding a dependency.
- When I am wrong about something technical, say so directly and explain why.
- Show me the plan before executing anything that touches more than a couple of files.

## Voice

Copy that users read sounds like: [2 or 3 adjectives, plus one example line]

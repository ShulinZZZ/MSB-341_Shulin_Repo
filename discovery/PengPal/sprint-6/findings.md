# PengPal Sprint 6 findings: can strangers find, book and commit to pay?

**Window:** Nov 25 – Dec 9, 2026
**Source:** the team's validation tracker, transcribed into this folder on Dec 10. Sign-ups came
through a Supabase form, separate from the live site's `?join` page (which has no
Formspree ID), and are stored in a Supabase table. No names, emails or phone numbers appear here. IDs: B01–B21 for test bookings
(renamed from the tracker's T01–T21 so they don't clash with interview IDs T01–T26), P01–P17 for
people who signed up, and Host-S01–S16 for hosts.
**Payment:** no money was taken. Under decision 007 (student visa rules), a "paid call" here means
a stranger said yes to paying $20 for the call, and the call is booked for after the sprint.

| File | What it holds |
|---|---|
| `test-bookings.csv` | 21 bookings by people outside the team on the live site: date, whether they got stuck, and where |
| `sign-ups.csv` | 17 sign-ups: timestamp, source channel, whether they came from Instagram as strangers |
| `willing-to-pay.csv` | Each sign-up's host, the scheduled call date, yes or no to $20, and what they said |
| `marketing.csv` | Each campaign: date, channel, activity, amount spent |

## Against the Sprint 6 plan

| Target | Result |
|---|---|
| Live by Dec 5: a stranger can find, book and reach payment without contacting us | Live site and payment step since Nov 23 (spec 006). 21 outside test bookings, Nov 25 – Dec 9; 17 of 21 needed no help (B06, B13, B17, B19 got stuck) |
| 15 sign-ups by Dec 11 | **17** (P01–P17), each with a timestamp and a source channel |
| At least 2 paid calls from strangers | **4** Instagram strangers (P02, P04, P07, P12), all said yes to $20. No money taken (decision 007); calls are scheduled Dec 14–19 |
| Every non-buyer asked what they'd use instead | **5 of 5** non-buyers answered (P03, P05, P14, P15, P16) |

## Sign-ups and willingness to pay, by channel

| Channel | Sign-ups | Said yes to $20 | Spent (as recorded) | Spent per sign-up |
|---|---|---|---|---|
| Poster/Flyer | 7 | 5 | 20 | ~2.9 |
| Facebook Group | 6 | 3 | 7 | ~1.2 |
| Instagram comment | 4 | 4 | 170 | 42.5 |
| **Total** | **17** | **12 (71%)** | **197** | **~11.6** |

- Instagram cost the most per sign-up by far, but all 4 of its sign-ups said yes to $20. These
  are also the only sign-ups marked as strangers.
- Facebook groups were the cheapest per sign-up but had the lowest yes rate (3 of 6).

## What non-buyers would do instead

- **Wait and see whether the host is worth it** (P03, P05): "I will see if she actually can show
  me something I can not find on my own."
- **Price; use AI or the internet** (P14): "It is a bit more than I expected, I may just ask AI or
  something online. I am on a tight budget." This matches Sprint 5, where all 3 non-payers
  preferred AI or doing it on their own.
- **Trust** (P15): "I am still not sure if I can fully trust him."
- **Wants a professional guide** (P16): "looks like she does not have much experience with tour
  guide, maybe I will find a professional one."

## Where the booking flow broke

4 of 21 got stuck. Three of the four were about choosing or changing the date:
- B06 didn't know where to confirm the booking, then found it.
- B13 wanted to change the date after clicking Continue, and to reschedule a few days before the call.
- B19 wanted a date a week later and had no option for it. Suggested: show each host's
  availability calendar.
- B17 got stuck; where was not recorded.
- B02 (not stuck) wanted to add the call to his own Google Calendar.

## Data notes

- P16's scheduled call is recorded as 2025-12-15, likely a typo for 2026-12-15.
- Host IDs Host-S01–S16 come from the tracker. `hosts.md` documents only H1–H3, so the other hosts
  are not yet written up in the repo.
- The marketing amounts have no currency recorded. The poster row's currency column holds "5"
  (possibly the number of posters).
- "Stranger" is marked only for Instagram sign-ups. Facebook-group and poster sign-ups may also be
  strangers, but the tracker doesn't say.

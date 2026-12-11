# PengPal Sprint 6 findings: can strangers find, book and commit to pay?

**Window:** Nov 25 – Dec 9, 2026
**Source:** the team's validation tracker, transcribed into this folder on Dec 10. Sign-ups are
logged in the team's tracker and a Supabase table. No names, emails or phone numbers appear here. IDs: B01–B21 for test bookings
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

| Channel | Effort | Cost (USD) | Sign-ups | Said yes to $20 |
|---|---|---|---|---|
| Poster/Flyer | 20 posters and flyers | 5 (printing) | 7 | 5 |
| Facebook Group | 7 posts | 0 | 6 | 3 |
| Instagram | 170 comments on other people's posts and reels | 0 | 4 | 4 |
| **Total** | | **5** | **17** | **12 (71%)** |

- No paid ads. The only money spent was $5 to print posters and flyers. The real cost was time.
- Instagram took the most effort per sign-up (about 42 comments each), but all 4 of its sign-ups
  said yes to $20. These are also the only sign-ups marked as strangers.
- Posters brought the most sign-ups. Facebook groups took the least effort per sign-up (about 1
  post each) but had the lowest yes rate (3 of 6).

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

- Hosts are listed in `discovery/PengPal/hosts.md` (Sprint 6 hosts section).
- "Stranger" is marked only for Instagram sign-ups. Facebook-group and poster sign-ups may also be
  strangers, but the tracker doesn't say.
- B17 got stuck; where was not recorded.

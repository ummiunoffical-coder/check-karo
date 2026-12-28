# Check Karo — human test results, 28 Dec 2026

First real results from people checking messages that actually arrived on
their phones (screenshots sent to Umair, forwarded 28 Dec 2026 11:21 PKT).
Phone numbers are masked here and never recorded. Only real received
messages count; invented messages do not.

## Results on v3.2 (as seen in the screenshots)

| # | Real scam or genuine | Message (short, numbers masked) | Verdict | Correct? |
|---|---|---|---|---|
| 1 | Scam | BENAZIR income support, Rs 75,600 mubarak, form register, pay on 03xx number | High 77/100 | Yes |
| 2 | Scam | Congratulations, selected for online job, salary 12,000 per day, wa.me contact link | Medium 35/100 | Partly — should be High |
| 3 | Scam | AOA call me urgent on whatsapp number 03xx, Dubai Zam Zam gifts, receive or it will go back | Low 14/100 | No — missed |
| 4 | Genuine | Jazz: 1 paisa, 8GB internet, *551#, 3000 mins/SMS, 60 days | Low 14/100 | Yes |
| 5 | Genuine | Yango: 15% OFF first 6 rides, book now, yango.go.link | Medium 28/100 | No — wrong Medium |
| 6 | Genuine (message not identified in screenshots) | — | Low 0/100 | Assumed yes, not counted below |
| 7 | Genuine | Jazz Urdu-script Facebook offer, 800GB/800 mins | Verdict not seen | Not counted |

## Counts (identified messages only)

- Real scams tested: 3 — High 1, Medium 1, Low 1 (missed)
- Genuine tested: 2 — High 0, Medium 1, Low 1
- Genuine wrongly High: 0/2. Scam missed Low: 1/3.

Small numbers, one day, people Umair could reach — a first real signal,
not a measured accuracy rate.

## v3.3 fix and rerun (28 Dec 2026, Umair free hand)

- Dubai/Zam Zam gift callback: Low 14 -> **High 42** (urgency + parcel
  gift-from-abroad/receive-or-return + callback to personal WhatsApp number).
- Online job salary 12,000 per day: Medium 35 -> **High 56** (strange link
  + too-good daily-salary + task job).
- Yango promo on yango.go.link: Medium 28 -> **Low 14** (official domain;
  discount wording alone no longer reaches Medium).
- Regression: samples 14/14 EN+UR, genuine guards 16/16 Low, real-13
  reported examples unchanged 5 High / 7 Medium / 1 Low. Fake Yango domain
  still High; official Yango link with a fee ask still High.

These three cases were tuned on after being seen, so the rerun is a
regression check, not independent proof. The next human results are the
real test of v3.3.

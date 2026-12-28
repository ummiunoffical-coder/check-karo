# Check Karo

A bilingual English/Urdu scam checker for students and families in Pakistan.
Paste a suspicious message and Check Karo flags the danger signs, explains
each one in plain English or Urdu, and tells you the next safe step.

## Why

Scam messages in Pakistan arrive as fake prize fees, job registration fees,
bank OTP requests, fake payment screenshots, scholarship deposits,
army-officer advance-token requests, WhatsApp code theft, fake loan
charges, double-profit investment offers, gift-card code requests and
payment moved outside the app/platform (ruleset v3.4).
Many people cannot tell a real message from a fraud, and Urdu explanations
are rare. Check Karo is one file that runs on a cheap phone; the checker
itself works offline (opening the hosted link needs internet, and the
screenshot reader downloads once on first use).

## How it works

26 danger signs (ruleset v3.4), each with a score: urgency pressure,
pay-first fees, OTP/PIN requests, strange links, personal-number payments,
too-good promises, fake payment screenshots, fake government authority,
impersonation, APK installs, screen-sharing, QR traps, task jobs,
parcel/challan/refund lures, account-closure threats, secrecy demands,
arrest threats, wrong-transfer returns, account rental, reply/callback
traps, fake charity, loan-app blackmail, fake online stores, polite confirm/approve requests, gift-card purchase/code requests and payment moved off-platform (soft professional wording asking you to confirm identity or details, approve a request, or reverse a payment through a representative). Text is
normalized first, then patterns are matched in English, Roman Urdu and Urdu
script, and the matched word is shown under each sign. A real bank OTP
message (it gives you a code) reads Low; a message asking for your code
reads High. Single strong signs (code/PIN asking, call-forwarding codes, QR-to-receive,
screen-sharing, APK installs, account rental) reach High on their own.
Genuine bank safety warnings ("never share your PIN", "bank kabhi OTP nahi
mangta") and genuine wallet alerts read Low: warning/negation context is
recognised unless the message itself asks you to send the code to the sender.
Total score gives a Low / Medium / High verdict with a score
out of 100.

Measured 27 Dec 2026 (see BENCHMARK-2026-12-27.md,
BENCHMARK2-2026-12-27.md, AI-REVIEWS-2026-12-27.md and
BENCHMARK3-2026-12-27.md, BENCHMARK4-2026-12-27.md and BENCHMARK5-2026-12-27.md): frozen v2.0 caught 34/50 scams High, 0 missed Low,
2/50 genuine wrongly High. After v2.1 fixes, a fresh 100-message set gave
45/50 scams High, 0 missed Low, 0/50 genuine wrongly High. External AI
break-it messages then exposed soft, polite, keyword-free scams scoring Low;
v2.2 added a polite confirm/approve sign and related patterns. On that
break-it set scams went 0 High to 9/10 High, 0 Low. A third fresh
100-message set on v2.2 gave 41/50 scams High, 1 missed Low, 8 Medium,
0/50 genuine wrongly High or Medium. Grok review then exposed rephrased wrong-transfer, code-asking without the OTP word, and guaranteed-return investment wording; v2.3 fixed those plus benchmark-3 gaps and added a brief first-check transparency note with every result. A fourth fresh set gave 48/50 scams High, 0 missed Low, 2 Medium, 0/50 genuine wrongly High or Medium. Messages were builder-written, so this
is a check, not independent proof. The tool flags warning signs only; it
cannot confirm fraud.

Screenshot input: upload an image of the message and the text is extracted
on-device (Tesseract.js, English + Urdu) into the checker. The OCR reader
loads from a CDN on first use, so that one feature needs internet once;
the checker itself remains fully offline. v2.4 speeds screenshot reading up:
the image is downscaled to at most ~1600px wide before OCR, one Tesseract
worker is created once and reused instead of respawning (and reloading the
language data) on every upload, and the reader preloads lazily when the
upload box is hovered/tapped or the page goes idle, so the first upload is
not a cold start. No detection rules changed in v2.4. v2.5 fixes dark-mode screenshots (white text on black), which Tesseract could not read at all: the image is preprocessed on canvas before OCR — average luminance detects a dark background and inverts it, then grayscale + contrast stretch — and if the first pass returns empty or low-confidence text, it retries once with the opposite polarity before showing a failure. No detection rules changed in v2.5. v2.6 fixes a domain-parsing bug found on a real Telenor SMS: the bare-domain matcher truncated www.telenor.com.pk to telenor.com, which is not on the official list, so a genuine message scored Medium. The full host is now matched (multi-label, .com.pk/.org.pk/.gov.pk kept whole), www. is stripped, and official domains match exactly or as a parent of a subdomain. A brand name in any non-official domain — including telenor.com, since Pakistan's official domain is telenor.com.pk — counts as a strange link plus the brand bonus, so a fake brand domain alone reads High, while genuine easypaisa.com.pk, jazzcash.com.pk, hbl.com and nadra.gov.pk links read Low.

## Run it

Open `index.html` in any browser. No build step, no server, no internet.

## Built for

Cosmo Hacks 2026 — Middle & High School division (13–18), solo, Karachi, Pakistan.
Theme: Tech for Student & Community Life.

## AI disclosure

AI tools were used during development, as allowed by the hackathon rules:
Muse (lead builder), and ChatGPT, Gemini, Grok, DeepSeek, Meta AI and Claude
for fraud-sign, wording and design reviews. The project idea, scam patterns
and Urdu wording direction are the entrant's. v2.7 dampens genuine official-domain promos (found on Umair's real Telenor free-data SMS, which scored Medium from too-good wording plus the link): if every link in the message is on the official-domain list and no strong sign fired (code-asking, pay-first, personal number, KYC/threat, APK/screen-share/QR/account-rental, impersonation, soft-ask and similar), the link sign is dropped and the score is capped at Low. A fake brand domain, any non-official or shortener link alongside, or a muft/free lure with no official link still flags as before.

v2.8 fixes weaknesses from a fresh AI critique (AI-WEAKNESS-2026-12-27.md): polite data harvesting (reply with the last six digits / account holder name to complete a profile record), soft scholarship fees (allocation reserved, transfer to a designated wallet for documentation), parcel ruk gaya wording, selected-for-a-special-offer and rupay-advance-dena-hoga phrasing, and fake-payment screenshot context (screenshot offered as payment confirmation now reaches High alone; a bare screenshot mention does not). Genuine school records updates, scholarship notices without payment, and parcel-dispatched messages stay Low; bringing a CNIC copy to an office no longer flags, while sending one does. The 6 AI break-it messages went from 2 High / 2 Medium / 2 Low to 6/6 High. A fifth fresh 100-message set gave 44/50 scams High, 1 missed Low, 5 Medium, 0/50 genuine wrongly High or Medium, safety-warnings 6/6 Low. Builder-written, not independent proof.

v2.9 is a major fix from two external AI test sets (ChatGPT and DeepSeek,
30 scam + 15 genuine each, AI-TESTSETS-2026-12-27.md). On v2.8 those sets
scored only 22/60 scams High, 18 Medium, 20 Low, with 1/30 genuine wrongly
High (a genuine BISP "do not pay any fee" notice). v2.9 adds CNIC/data-harvest
asking (CNIC/ID-card/bank/card details sent, submitted or replied with;
updating customer database), fee-to-personal-number/wallet wording variants,
charity donation to a personal Easypaisa/JazzCash number, Urdu bijli
disconnect threats, relative/purana-number impersonation, security-app
install, refund-confirm-wallet-details, subsidy/relief/recruitment fees,
crypto fixed-return and typing-job daily-earning lures, and parcel-customs
pay asks. Two structural changes: a pay-first/too-good/charity/task sign
together with a concrete amount, personal mobile number, wallet name or
invest/lagao wording now reaches High on its own (single-sign Medium fix),
and a soft-ask that actually requests CNIC/bank/card/identity details gets a
data-harvest boost. Negation is handled the other way too: "do not pay any
fee", "no payment is requested" and official-channel bill payment stay Low,
completed-transaction receipts stay Low, and negated code warnings ("never
enter your OTP", "apna PIN kisi ko na batain") stay Low. A normalize bug
that turned "not pay" into "n otp ay" is fixed. On the AI sets v2.9 scores
60/60 scams High and 30/30 genuine Low (same sets, not a benchmark). A fresh
100-message set written before tuning gave 48/50 scams High, 1 Medium,
1 Low, and exposed two genuine safety warnings scoring High; that negation
bug was fixed and the rerun gave 50/50 genuine Low, so the second run is a
regression check, not untouched proof. Builder-written, not independent proof.

v3.1 fixes the Grok and Meta AI test-set misses (30 scam + 15 genuine and
30 scam, AI-TESTSETS-2026-12-27.md). On v2.9 Grok scored 22/30 scams High
(4 Medium, 4 Low) with 15/15 genuine Low, and Meta AI 16/30 High
(6 Medium, 8 Low). The worst miss was the warning-then-ask trick ("bank
staff kabhi OTP nahi mangta lekin aaj emergency hai, code share kar do"),
where genuine-warning suppression swallowed a clear code ask; a clear
positive code ask now overrides the warning, while negated warnings
("never enter your OTP", "do not share") stay Low. v3.1 also adds
fee/charity-to-wallet wording without the exact pay-first phrasing
(BISP charges on JazzCash, madad karain on a JazzCash number, parcel-hold
clearance charges, security deposit on a personal number), spelling-variant
normalization (mubrk, inam, nmbr, acount, malomat, jldi), ghar-bethay
earning and SIM-balance CNIC-reply lures, soft maloomat-update / tasdeeq
link asks, Urdu-script BISP CNIC-on-link, address-confirm fee, muft-balance
forward-to-friends, meter-kat threat, Daraz gift-voucher delivery charges,
and friendly crypto-guide wording. On rerun: Grok 30/30 scams High and
15/15 genuine Low, Meta AI 30/30 scams High, ChatGPT+DeepSeek still
60/60 High and 30/30 Low (same sets, not a benchmark). A new fresh
100-message set written before v3.1 tuning gave 44/50 scams High, 5 Medium,
1 Low, and genuine 0 High / 1 Medium (deliberate bhai-naya-number caution)
/ 49 Low after fixing one genuine "never enter your OTP" warning that first
scored High; no tuning was done on the fresh scam misses. Builder-written,
not independent proof.

v3.2 adds an official-shortcode guard, a sender check note, and an Urdu
OCR measurement (OCR-URDU-2026-12-27.md). Sending your CNIC to a real
official short code is the genuine process — BISP 8171, PTA 668 (SIM
count), ECP 8300, FBR 9966, NADRA 8009/8400, PTA 667/8484, spam report
9000, NCCIA 1799, operator helplines 111/310/333/345 — and previously
read High from the CNIC-ask patterns. The guard requires the code as the
destination ("8171 par bhejein", "send to 668", Urdu پر بھیجیں, Urdu
digits normalised) and is cancelled by any fee ask, strange link,
code/PIN ask, personal 03xx number or other strong sign, so naming an
official code cannot launder a fee or OTP request. Every result now also
tells the user to check the sender: genuine BISP only from 8171, bank or
wallet alerts from the official name/short code, not an ordinary 03xx
mobile — Check Karo reads wording, not sender identity. Urdu OCR was
measured on 10 generated screenshots (5 scam, 5 genuine): Naskh-style
Urdu reads at 89% character accuracy, confidence 82–91, scam 4/5 High
and genuine 5/5 Low after an Urdu-amount boost fix; Nastaliq reads at
only 32% character accuracy, confidence 26–65, scam 0/5 High. The
low-confidence warning threshold therefore rose from 45 to 70, so
garbled Nastaliq reads warn the user to paste the original message
instead of silently showing Low. Guards 16/16 Low, shortcode-abuse
10/10 High, samples 14/14, real-13 unchanged at 5H/7M/1L.

v3.3 (28 Dec 2026) fixes the first real human-test misses
(HUMAN-TEST-2026-12-28.md): a Dubai/Zam Zam gift callback to a personal
WhatsApp number read Low 14/100 and an online-job offer promising salary
12,000 per day with a wa.me contact link read only Medium 35/100; both now
read High (gift/parcel-from-abroad + receive-or-it-returns wording,
call-me-on-WhatsApp personal number, unrealistic daily-salary wording).
A genuine Yango ride-discount promo linking to yango.go.link read Medium
28/100; yango.go.link / yango.com joined the official-domain list (yango
also joined the brand list, so a fake yango domain still reads High and an
official link cannot launder a fee ask), and the promo now reads Low.
Samples 14/14 EN+UR, genuine guards 16/16 Low, real-13 reported examples
unchanged at 5 High / 7 Medium / 1 Low. These three cases were tuned on
after being seen, so the rerun is a regression check, not proof.

v3.4 (28 Dec 2026) adds two danger signs (26 checks) from a category list
Umair brought from another AI/repo — employer impersonation asking the
victim to buy gift cards, and a fake online-sale buyer moving payment
off-platform. Patterns cover English, Roman Urdu and Urdu script:
buy gift cards and send codes/photos, pay with/using gift cards, gift
card khareed kar code bhej do, تحفے کے کارڈ خرید کر کوڈ بھیجیں; pay/deal
outside the app/platform/OLX/Daraz, bypass platform fee/commission,
app se bahir payment kar dein, ایپ سے باہر ادائیگی کر دیں. Both signs
weight 6 (High alone). Genuine warnings describing the same scams
("never buy gift cards", "do not pay outside the app", "app se bahir
payment na karein", "ایپ سے باہر ادائیگی نہ کریں", gift-card code kabhi
na bhejein / نہ بھیجیں) stay Low unless a positive instruction to the
sender is also present, so warning-then-ask still flags. Tests (actual
analyze() Node): new scam cases 12/12 High (EN/Roman/Urdu, both signs),
guards 16/16 Low including the six new warning/sale guards, samples
14/14 EN+UR, extra variants 9/9 including warning-then-ask and the
v3.3 human-test cases. Builder-written cases, not independent proof.

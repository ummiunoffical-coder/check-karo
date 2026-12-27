# Check Karo

A bilingual English/Urdu scam checker for students and families in Pakistan.
Paste a suspicious message and Check Karo flags the danger signs, explains
each one in plain English or Urdu, and tells you the next safe step.

## Why

Scam messages in Pakistan arrive as fake prize fees, job registration fees,
bank OTP requests, fake payment screenshots, scholarship deposits,
army-officer advance-token requests, WhatsApp code theft, fake loan
charges and double-profit investment offers (ruleset v2.8).
Many people cannot tell a real message from a fraud, and Urdu explanations
are rare. Check Karo is one file that runs on a cheap phone; the checker
itself works offline (opening the hosted link needs internet, and the
screenshot reader downloads once on first use).

## How it works

24 danger signs (ruleset v2.8), each with a score: urgency pressure,
pay-first fees, OTP/PIN requests, strange links, personal-number payments,
too-good promises, fake payment screenshots, fake government authority,
impersonation, APK installs, screen-sharing, QR traps, task jobs,
parcel/challan/refund lures, account-closure threats, secrecy demands,
arrest threats, wrong-transfer returns, account rental, reply/callback
traps, fake charity, loan-app blackmail, fake online stores and polite confirm/approve requests (soft professional wording asking you to confirm identity or details, approve a request, or reverse a payment through a representative). Text is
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

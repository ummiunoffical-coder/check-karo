# Check Karo

A bilingual English/Urdu scam checker for students and families in Pakistan.
Paste a suspicious message and Check Karo flags the danger signs, explains
each one in plain English or Urdu, and tells you the next safe step.

## Why

Scam messages in Pakistan arrive as fake prize fees, job registration fees,
bank OTP requests, fake payment screenshots, scholarship deposits,
army-officer advance-token requests, WhatsApp code theft, fake loan
charges and double-profit investment offers (ruleset v2.0).
Many people cannot tell a real message from a fraud, and Urdu explanations
are rare. Check Karo works fully offline in one file, so it runs on a cheap
phone with no internet.

## How it works

Nine danger signs, each with a score: urgency pressure, pay-first fees,
OTP/PIN requests, strange links, personal-number payments, too-good
promises, fake payment screenshots, fake government authority, and
impersonation of a relative or official. Keywords are matched in English,
Roman Urdu and Urdu script. Total score gives a Low / Medium / High verdict
with a score out of 100. The tool flags warning signs only; it cannot
confirm fraud.

Screenshot input: upload an image of the message and the text is extracted
on-device (Tesseract.js, English + Urdu) into the checker. The OCR reader
loads from a CDN on first use, so that one feature needs internet once;
the checker itself remains fully offline.

## Run it

Open `index.html` in any browser. No build step, no server, no internet.

## Built for

Cosmo Hacks 2026 — Middle & High School division (13–18), solo, Karachi, Pakistan.
Theme: Tech for Student & Community Life.

## AI disclosure

AI tools were used during development, as allowed by the hackathon rules:
Muse (lead builder), ChatGPT (fraud-sign and wording review) and
Gemini (design and Urdu wording review). The project idea, scam patterns
and Urdu wording direction are the entrant's.

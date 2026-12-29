# ShieldScore — Website Security Score

Hackathon project by Kuldeep. Free website security checker: URL daalo, 14 live checks, score/grade, fix code, badge, report.

## Features
- 14 live checks: HTTPS, HSTS, CSP, X-Frame, nosniff, Referrer-Policy, Permissions-Policy, COOP/CORP, server version leak, cookie flags, SPF, DMARC, CAA, DNSSEC
- Score /100 + grade A+–F, category bars (Headers / Email / DNS)
- "Pehle Ye Fix Karo" top-5 ranked fixes, har check ke saath ready fix code (copy button)
- 2 site compare mode
- Security badge SVG/PNG download + embed code
- Report print/PDF, WhatsApp share, summary copy
- Recent scan history (browser localStorage)
- Demo link: `index.html?site=github.com` auto-scan

## Data sources (real, no fake score)
- Headers: HackerTarget free API (daily limit ho sakti hai; limit par check "pata nahi chala" dikhta hai, fake score nahi)
- DNS/SPF/DMARC/CAA/DNSSEC: Google Public DNS

## Note
Ye public headers/DNS based score hai, full penetration test nahi hai.
Sirf public domain check hota hai; localhost/IP block hai; URL ke password/token ignore hote hain.

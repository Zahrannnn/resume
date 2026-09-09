# resume.mzahran.tech

Machine-readable resume for **Mohamed Osama Zahran** — built for humans *and* AI agents.

| File | Purpose |
|---|---|
| `index.html` | Human page (dark, print-to-PDF, schema.org JSON-LD) |
| `resume.json` | [JSON Resume](https://jsonresume.org/schema) — structured data for parsers/agents |
| `llms.txt` | Canonical markdown summary for LLMs |
| `agents.json` | Identity verification for AI agents (canonical URLs, trust hints) |

Live at **https://resume.mzahran.tech** once deployed.

## Deploy to Hostinger via Git

1. hPanel → **Subdomains** → create `resume.mzahran.tech` (doc root auto-created)
2. hPanel → **Advanced → Git** (or deploy via SSH):
   ```bash
   cd ~/domains/resume.mzahran.tech/public_html
   git init
   git remote add origin https://github.com/Zahrannnn/resume.git
   git fetch origin && git checkout -b main origin/main
   # copy the 4 files into public_html (or point the subdomain at the checkout)
   ```
3. In Hostinger DNS (auto if subdomain made in hPanel): the subdomain already points here.
4. Enable HTTPS (hPanel → SSL) — Let's Encrypt is free.

Any host with git works (Vercel/Netlify/Cloudflare Pages too — then just add a
`CNAME resume → <your-app>` record).

## Update flow

Edit `resume.json` (source of truth) → regenerate/patch `index.html` → commit & push → redeploy.

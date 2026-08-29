Welcome to the RAWS wiki!
# RAWS — Read-only OSINT Workstation

**RAWS** is a self-hosted, local-first OSINT investigation dashboard, built by **HI-dot935** (also known online as **W-G-M**). It's styled as a case-file workspace: open a case, run checks from the tool nav on the left, and every result is automatically logged to the case file on the right.

## What it does

RAWS runs read-only lookups against public data sources only — no people-search brokers, no identity-resolution services, no scraping of private or authenticated data, and no exploit or bypass tooling. Everything you see here is scoped to publicly available information.

## Tools included

| Tool | What it does |
|---|---|
| **Username Check** | Checks ~40 major platforms for a public profile matching a username, with direct profile links |
| **Email Intel** | Syntax validation, MX record lookup, disposable-domain detection, optional HaveIBeenPwned breach check |
| **Domain / IP Recon** | RDAP registration data, DNS records, Certificate Transparency subdomain discovery, IP geolocation |
| **Phone Intel** | Fully offline: validity, type, region, timezone, carrier hint |
| **File Metadata** | Hashes (MD5/SHA1/SHA256) plus EXIF (images) or document metadata (PDFs) — nothing leaves your machine |
| **Dork Builder** | Generates clickable search-engine links for names, usernames, emails, domains, phone numbers |
| **Reverse Image** | Generates reverse image search links (Google Lens, TinEye, Yandex, Bing) |
| **Batch Mode** | Runs checks across up to 25 subjects at once |
| **Report Export** | Exports a full case as Markdown or PDF |

## Getting started

See the [README](https://github.com/HI-dot935/RAWS/blob/main/README.md) for full install instructions (macOS/Linux/Windows launcher scripts, manual venv setup, or Docker).

Quick version:

\`\`\`bash
git clone https://github.com/HI-dot935/RAWS.git
cd RAWS
chmod +x run.sh
./run.sh
\`\`\`

Then open `http://127.0.0.1:8420` in your browser.

## About this project

RAWS is one of several open-source tools built by **HI-dot935 / W-G-M**, alongside [Altered-WGM](https://github.com/HI-dot935/A
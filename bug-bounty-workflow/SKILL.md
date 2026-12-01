---
name: bug-bounty-workflow
description: >
  End-to-end bug bounty hunting workflow in 8 phases, based on Aman Kunwar's
  "Complete Bug Bounty Hunting Workflow" (Medium, Sep 2025): setup, recon,
  vulnerability scanning, manual testing, deep dive, validation, reporting and
  continuous monitoring. Use this skill whenever the user asks to: run a bug bounty
  hunt end to end, plan recon on a target, choose scanning tools, validate a
  finding, or write a bounty report. AUTHORIZED USE ONLY — in-scope targets of a
  live program, with the program's rules followed throughout.
---

# Bug Bounty Hunting Workflow

Eight-phase workflow from Aman Kunwar, "Complete Bug Bounty Hunting Workflow"
(Medium, Sep 2025): https://medium.com/@amankunwar283/complete-bug-bounty-hunting-workflow-9ae623db440e

Adapt it to the target and the program. Always ensure proper authorization
before testing any system.

## Safety — read first

- AUTHORIZED USE ONLY: in-scope targets of a live program (or assets the user
  owns). Read the program page first — scope, out-of-scope items, forbidden
  techniques, rate limits, disclosure rules.
- One project at a time until it is done; do not hop between programs mid-hunt.
- Findings must be PoC-backed and fresh; duplicates and scanner-only output do
  not get filed. Nothing is submitted without the user's explicit go-ahead
  (except fresh, good, most-unique findings the user pre-approved to send).
- No mainnet interaction, no wallet connection, no real exploitation beyond the
  PoC needed to prove impact.

## Phase 1: Initial Setup & Environment Preparation

Install core tooling and set up a workspace per target:

```bash
sudo apt install -y curl wget git vim nmap masscan gobuster ffuf httpx nuclei \
  subfinder assetfinder amass sublist3r
# Go tools: subfinder, httpx, nuclei, naabu, waybackurls, gf, gau, katana, ffuf
# Python tools: pip3 install dirsearch sqlmap arjun paramspider
mkdir -p ~/bugbounty/{recon,scans,exploits,reports}
```

## Phase 2: Reconnaissance

- Subdomain enumeration: subfinder, assetfinder, amass, crt.sh; combine and
  dedupe; validate live hosts with httpx (`-sc -title -tech-detect`); resolve DNS.
- Port scanning: naabu (fast) then nmap (`-sS -sV -sC`) on critical targets.
- Tech stack: httpx `-tech-detect`, wafw00f for WAF detection.
- Content discovery: ffuf / gobuster directory fuzzing; arjun for parameter
  discovery on each live subdomain.
- URL collection: waybackurls, gau, katana (depth 3); combine, dedupe, then
  filter with gf patterns (xss, sqli, ssrf, redirect, lfi).

## Phase 3: Vulnerability Scanning

- Nuclei across live subdomains with nuclei-templates, severity medium/high/
  critical; split runs by template family (cves, vulnerabilities,
  misconfiguration).
- Targeted checks: sqlmap on SQLi endpoints (`--batch --risk=3 --level=3`),
  XSS/SSRF payload testing on the filtered endpoint lists.
- The `nucleifuzzer` skill automates discovery + Nuclei fuzzing in one run.

## Phase 4: Manual Testing & Exploitation

- Auth & session: auth bypasses, JWT analysis, session management, password
  reset flaws.
- Business logic: race conditions, price manipulation, privilege escalation,
  workflow bypasses.
- Input validation: file upload, XXE, template injection, command injection,
  path traversal.

## Phase 5: Deep Dive Analysis

- JavaScript analysis: collect `.js` files, download, grep for secrets/keys
  (`api_key|secret|password|token`, `aws_access|aws_secret`).
- API testing: find api/v1/v2/v3/graphql endpoints; GraphQL introspection;
  REST fuzzing; API versioning issues.
- Cloud: S3 enumeration, cloud metadata access, container escape, cloud
  misconfigurations.

## Phase 6: Validation & Impact Assessment

- Build a minimal PoC; document exact reproduction steps.
- Eliminate false positives: re-test in a clean environment, confirm
  exploitability, record what an attacker gains (confidentiality / integrity /
  availability / business risk).
- Score severity (CVSS) and check the program's bounty table before filing.

## Phase 7: Reporting & Documentation

Report structure: executive summary (vuln type, affected systems, risk level,
business impact) → technical details (description, root cause, affected
endpoints) → PoC (steps, screenshots/video, payloads, tools used) → impact
assessment → remediation (immediate mitigation, long-term fix) → references
(OWASP, CVE, advisories). Follow the program's submission channel and format
exactly (some require plain-text email with no links/attachments).

## Phase 8: Continuous Monitoring

- Daily recon diff: new subdomains → scan new targets with Nuclei.
- Track program changes (scope updates, new assets) and re-run recon when the
  scope moves.
- Advanced: custom tooling, OSINT enrichment, mobile/IoT testing where in scope.

## Best practices

1. Always get proper authorization before testing.
2. Document everything during the hunt.
3. Follow responsible disclosure.
4. Stay updated on latest vulnerabilities and techniques.
5. Build relationships with security teams.
6. Continuous learning and skill development.
7. Quality over quantity in reporting.
8. Understand the business context of vulnerabilities.

## Resources

- OWASP Testing Guide; HackerOne / Bugcrowd / HackenProof / Cantina program pages;
  CVE databases; security blogs and research papers; vulnerability disclosure
  guidelines; legal frameworks.

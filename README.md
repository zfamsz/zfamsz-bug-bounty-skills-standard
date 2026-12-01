# Bug Bounty Skills — Standard

A collection of 39 skills for hunting bug bounties. The medium variant: everything in the lite variant, plus recon & OSINT, report writing, methodology and supporting tools, and 15 hunt skills for the most common bug classes.

This repo is part of 3 bounty skill variants: **lite** (8 skills), **standard** (39 skills), and **pro** (99 skills).

## Skill list

### Core (8, same as the lite variant)

- `bounty_submission_dispatch`
- `bug-bounty`
- `bug-bounty-api`
- `bug-bounty-vrp`
- `bug-bounty-web`
- `bug-bounty-workflow`
- `triage-validation`
- `verify_before_asserting`

### Recon & OSINT (6)

- `cti-domain-research`
- `offensive-osint`
- `osint-methodology`
- `passive-recon`
- `recon-scope-triage`
- `web2-recon`

### Report writing (3)

- `bugcrowd-reporting`
- `redteam-report-template`
- `report-writing`

### Methodology & tools (7)

- `agentic-bug-hunter`
- `awesome-bug-bounty`
- `bb-local-toolkit`
- `bb-methodology`
- `evidence-hygiene`
- `nucleifuzzer`
- `skill_vetting`

### Core hunts (15 most common bug classes)

- `hunt-auth-bypass`
- `hunt-csrf`
- `hunt-file-upload`
- `hunt-graphql`
- `hunt-idor`
- `hunt-jwt-crypto`
- `hunt-lfi`
- `hunt-oauth`
- `hunt-open-redirect`
- `hunt-race-condition`
- `hunt-rce`
- `hunt-sqli`
- `hunt-ssrf`
- `hunt-ssti`
- `hunt-xss`

### All skill folders (39)

- `agentic-bug-hunter`
- `awesome-bug-bounty`
- `bb-local-toolkit`
- `bb-methodology`
- `bounty_submission_dispatch`
- `bug-bounty`
- `bug-bounty-api`
- `bug-bounty-vrp`
- `bug-bounty-web`
- `bug-bounty-workflow`
- `bugcrowd-reporting`
- `cti-domain-research`
- `evidence-hygiene`
- `hunt-auth-bypass`
- `hunt-csrf`
- `hunt-file-upload`
- `hunt-graphql`
- `hunt-idor`
- `hunt-jwt-crypto`
- `hunt-lfi`
- `hunt-oauth`
- `hunt-open-redirect`
- `hunt-race-condition`
- `hunt-rce`
- `hunt-sqli`
- `hunt-ssrf`
- `hunt-ssti`
- `hunt-xss`
- `nucleifuzzer`
- `offensive-osint`
- `osint-methodology`
- `passive-recon`
- `recon-scope-triage`
- `redteam-report-template`
- `report-writing`
- `skill_vetting`
- `triage-validation`
- `verify_before_asserting`
- `web2-recon`

Note: 1 binary font asset (`offensive-osint/scripts/assets/archivo-black.woff2`) is not included because the GitHub snapshot format only accepts UTF-8 text files. Skill functionality is unaffected — that file is only a font for the local dashboard display.

## How to use

1. Copy the skill folders you need into your agent's skill folder (for example `~/.claude/skills/`).
2. Call a skill by its name, for example `/web2-recon` for recon or `/hunt-ssrf` for hunting SSRF.
3. Follow the flow inside the skill: understand the program scope, find candidates, test with a PoC, then report.

## Usage rules

- Ask first before submitting, sending, or spending anything.
- Bounty reports need the repo owner's approval, except fresh/unique findings that are already pre-approved.
- Don't touch targets outside the program scope. Don't pay deposits/stakes without instruction.
- Verify claims from two independent sources before reporting.

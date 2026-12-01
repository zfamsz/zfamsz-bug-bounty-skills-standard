---
name: bug-bounty-web
description: "Web bug bounty hunting methodology synthesized from six cloned references: PayloadsAllTheThings payloads, HowToHunt per-vuln methodology, AllAboutBugBounty notes, OWASP WSTG test cases, NahamSec beginner resources, and EdOverflow cheatsheets. Use when hunting web vulnerabilities (XSS, SQLi, SSRF, IDOR, auth bypass, file upload, business logic, CORS, CSRF, cache poisoning, and more) and you need the right payload, methodology, or test case for the vuln class. Authorized testing only."
sources: community, public_research
---

# Bug Bounty — Web

Methodology router for web vulnerability hunting. This skill does not duplicate payloads or test cases — it tells you **which local reference to open for which vuln class**, in which order. All paths below are local clones under `~/workspace/skill-sources/`. Read the referenced file before improvising.

## Authorization (non-negotiable)

- Test only assets you own or have explicit written permission to test (program scope). Stay inside the target program's in-scope list and rules of engagement — see the `bug-bounty-vrp` skill for reading a program's rules live before any work.
- Never test outside scope, never touch production data, never exfiltrate. A finding without proof of real impact is not a finding — see the `bug-bounty` skill (7-Question Gate).

## Sources (local clones)

| Source | Local path | What it is for |
|---|---|---|
| PayloadsAllTheThings | `~/workspace/skill-sources/payloads-all-the-things/` | Payloads organized by vuln-class folder (XSS, SQLi, SSRF, LFI, RCE, CORS, CRLF, CSRF, XXE, SSTI, open redirect, business logic, and more). First stop for a payload or bypass once you know the class. |
| HowToHunt | `~/workspace/skill-sources/how-to-hunt/` | Per-vuln methodology folders (`IDOR/`, `JWT/`, `OAuth/`, `GraphQL/`, `CORS/`, `CSRF/`, `File_Upload/`, `Authentication_Bypass/`, `Broken_Auth_And_Session_Management/`, `Account_Takeovers_Methodologies/`, `Host-Header/`, `HTTP_Desync/`, `CheckList/`, and more). First stop for *how* to hunt a class: where to look, what to try, in what order. |
| AllAboutBugBounty | `~/workspace/skill-sources/all-about-bug-bounty/` | Per-vuln notes as single `.md` files (SQL Injection, XSS, SSRF, IDOR, LFI, OAuth Misconfiguration, Mass Assignment, Web Cache Poisoning/Deception, and more) plus `Bypass/`, `Checklist/`, `CVEs/`, `Reconnaissance/`, `Technologies/` folders. Quick notes + bypass ideas per class. |
| OWASP WSTG | `~/workspace/skill-sources/wstg/` | OWASP Web Security Testing Guide. `document/4-Web_Application_Security_Testing/` holds the test cases per category; `checklists/` holds the WSTG checklist (v4.2). Use to verify your testing is complete and to cite the standard test ID in a report. |
| NahamSec beginner resources | `~/workspace/skill-sources/resources-beginner-bug-bounty/` | Curated resource lists (`assets/basics.md`, `assets/tools.md`, `assets/books.md`, `assets/labs.md`, `assets/setup.md`, `assets/blogposts.md`). Use when starting out, choosing tools, or finding labs to practise a class. |
| EdOverflow cheatsheets | `~/workspace/skill-sources/bugbounty-cheatsheet/cheatsheets/` | Short cheatsheets per class (`xss.md`, `sqli.md`, `ssrf.md`, `lfi.md`, `rce.md`, `cors.md`, `crlf.md`, `open-redirect.md`, `template-injection.md`, `xxe.md`, `recon.md`, `bugbountytips.md`, `practice-platforms.md`). Quick reference during a hunt. |

## URL-only references (do NOT clone; cite in the skill, fetch live when needed)

- SecLists — `https://github.com/danielmiessler/SecLists` — wordlists (usernames, passwords, fuzzing payloads, discovery). Use with `bb-local-toolkit` for local wordlist paths when available.
- Nuclei templates — `https://github.com/projectdiscovery/nuclei-templates` — community Nuclei scan templates by severity and technology. Use for template-guided scanning, never as a substitute for manual verification.

## How to use (per vuln class)

1. **Confirm scope first** (`bug-bounty-vrp`): in-scope assets, out-of-scope, bounty table, rules.
2. **Learn the class**: open the matching HowToHunt folder and the AllAboutBugBounty note for that class. Note the entry points, the checks, and the common bypasses.
3. **Get payloads**: open the matching PayloadsAllTheThings folder; pick payloads for the context (reflected/stored/DOM, filter present or not). Cross-check the EdOverflow cheatsheet for the same class.
4. **Test against the standard**: open the matching WSTG test case in `wstg/document/4-Web_Application_Security_Testing/` and run it as written; record the test ID.
5. **Validate impact before writing**: run the `bug-bounty` skill's 7-Question Gate. No impact, no report.
6. **Report**: follow the `bug-bounty` skill (or `bugcrowd-reporting` / `report-writing` for platform-specific format), cite the WSTG test ID and the payload used.

## Related installed skills

- `bug-bounty` — master workflow (Recon → Learn → Hunt → Validate → Report) and the 7-Question Gate.
- `bb-methodology` — 5-phase non-linear workflow and tool routing by phase.
- `bb-local-toolkit` — local tool and wordlist paths.
- `bug-bounty-api` — API-specific hunting (OWASP API Security Top 10 + HowToHunt API Testing).
- `cti-domain-research` — disclosed-report and vendor research on a vuln class or CVE.

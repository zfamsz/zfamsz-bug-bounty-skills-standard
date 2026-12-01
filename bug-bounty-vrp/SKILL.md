---
name: bug-bounty-vrp
description: "Read a target vulnerability disclosure or bug bounty program rules live from the program's own website before any testing. Use at the start of every engagement: confirm the program exists, its in-scope and out-of-scope assets, bounty table, rules of engagement, disclosure policy, safe harbor, and submission requirements. Never invent program rules and never test outside the published scope."
sources: community, public_research
---

# Bug Bounty — Vulnerability Disclosure / Program Rules (VRP)

Read the rules live, every time, from the program's own pages. This skill has no repo and no cached rulebook: **program rules change, and only the program's own current page is authoritative.** Do not invent rules, do not rely on memory, and do not assume a program exists for a target.

## When to use

At the start of **every** engagement, before any recon or testing — and again whenever the program page changes, the scope is unclear, or you are about to test something at the edge of scope.

## Step 1 — Find the program's own page

Find the program through one of these, in order:

1. The platform program page: HackerOne, Bugcrowd, Intigriti, or YesWeHack — search the platform for the target's program and open the program page itself.
2. The vendor's own disclosure page: search the vendor's website for "security", "responsible disclosure", or "bug bounty". Common locations: `/security`, `/security.txt` (RFC 9116), the footer, or the help center.
3. If the vendor has no program page and no `security.txt`, there is **no verified program**. Do not assume one exists.

If you cannot open the program page, or the page does not load, **stop**: do not test. Report that the program rules could not be verified.

## Step 2 — Extract exactly these items (quote the page)

Read the whole program page and extract, with quotes or links to the exact section:

1. **Program exists and is active** — is it public, private/invite-only, or a VDP (no bounties)? Note the status as stated on the page.
2. **In-scope assets** — domains, wildcards, mobile apps, APIs, IP ranges, as listed. Copy the list exactly; do not expand it.
3. **Out-of-scope assets** — explicitly excluded domains, subdomains, features, and asset types. Testing these is a violation even if they look interesting.
4. **Bounty table** — reward ranges per severity, currency, and any conditions (e.g. first valid report, specific impact required).
5. **Rules of engagement** — what is forbidden: automated scanning, brute force, DoS, social engineering, accessing other users' data, public disclosure before fix, testing on production data, and any program-specific prohibitions.
6. **Disclosure policy** — coordinated disclosure timeline, whether public disclosure is allowed, and who decides.
7. **Safe harbor** — whether the program offers legal safe harbor, and its limits.
8. **Submission requirements** — what a report must contain (repro steps, impact, PoC, environment), where to submit, and the expected triage/response times.
9. **Duplicate and eligibility rules** — how duplicates are handled, who is eligible, and any KYC, tax, or residency requirements for payout.

## Step 3 — Apply the rules

- **Scope is a hard boundary.** An asset not listed as in-scope is out-of-scope until the program page says otherwise. Subdomains of an in-scope wildcard are in scope; subdomains of an out-of-scope domain are not.
- **If the rules are ambiguous, ask the user or the program** (via the platform's messaging or the disclosed contact) before testing the ambiguous asset. Never resolve ambiguity in favor of testing.
- **Record what you read**: save the program URL, the date you read it, and the extracted scope list (in-scope / out-of-scope) in the engagement notes, so a later question about scope has an answer.
- **Re-check on scope change**: if the program page updates mid-engagement, re-read the changed sections before continuing.

## What this skill never does

- Never invents a bounty table, scope list, or rule the program page does not state.
- Never treats a blog post, writeup, or third-party list as the program's rules — only the program's own page counts.
- Never authorizes testing by itself: it only verifies what the program allows. Authorization still comes from the program's published terms and the user's engagement.

## Related installed skills

- `bug-bounty` — master workflow; run its scope check first, then this skill's live read.
- `bug-bounty-web` / `bug-bounty-api` — hunting methodology once scope is confirmed.
- `recon-scope-triage` — scoping and triage of recon targets.

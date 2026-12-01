---
name: bug-bounty-api
description: "API bug bounty hunting from two cloned references: OWASP API Security (API Security Top 10) and the HowToHunt API Testing folder. Use when testing REST, GraphQL, or other APIs for broken object-level authorization, broken authentication, excessive data exposure, mass assignment, hidden functionality, and API-specific logic flaws. Authorized testing only."
sources: community, public_research
---

# Bug Bounty — API

API-specific hunting. This skill routes you to the two local references below; it does not duplicate their content. All paths are local clones under `~/workspace/skill-sources/`. Read the referenced file before improvising.

## Authorization (non-negotiable)

- Test only APIs you own or have explicit written permission to test (program scope). Stay inside the target program's in-scope list and rules of engagement — see the `bug-bounty-vrp` skill for reading a program's rules live before any work.
- Never touch production data, never exfiltrate, never brute-force live credentials. A finding without proof of real impact is not a finding — see the `bug-bounty` skill (7-Question Gate).

## Sources (local clones)

| Source | Local path | What it is for |
|---|---|---|
| OWASP API Security | `~/workspace/skill-sources/api-security/` | The OWASP API Security project: the API Security Top 10 (`docs/`, `editions/`) plus supporting guidance. First stop for the canonical API risk list — map each API you test against the Top 10 and hunt in that order (broken object-level authorization and broken authentication first). |
| HowToHunt — API Testing | `~/workspace/skill-sources/how-to-hunt/API_Testing/` | Two methodology notes: `Hidden_API_Functionality_Exposure.md` (undocumented/hidden endpoints and functionality) and `Reverse_Engineer_an_API.md` (reconstructing an API from traffic, JS, and mobile apps). First stop for *how* to find and map the API surface before testing it. |

## How to use

1. **Confirm scope first** (`bug-bounty-vrp`): in-scope API hosts/paths, out-of-scope, bounty table, rules. APIs often have separate scope from the web app — verify.
2. **Map the surface**: follow `Reverse_Engineer_an_API.md` — collect endpoints from JS bundles, mobile traffic, OpenAPI/Swagger docs, and proxy history. Follow `Hidden_API_Functionality_Exposure.md` for undocumented versions (`/v1` vs `/v2`, debug/admin paths, deprecated endpoints).
3. **Hunt by the Top 10**: walk the OWASP API Security Top 10 in order. For each item, test with the lowest-privilege identity you can obtain (two accounts is the minimum for authorization testing: attacker-owned vs victim-owned objects).
4. **Cross-check web classes where they apply**: IDOR/BOLA, auth, and business logic also live in the `bug-bounty-web` sources (HowToHunt `IDOR/`, `JWT/`, `OAuth/` folders; PayloadsAllTheThings). API-specific variants (mass assignment, excessive data exposure, rate limiting) come from the API references above.
5. **Validate impact before writing**: run the `bug-bounty` skill's 7-Question Gate — demonstrate the cross-account or privilege-escalation impact with request/response evidence. No impact, no report.
6. **Report**: follow the `bug-bounty` skill (or `bugcrowd-reporting` / `report-writing` for platform-specific format), cite the OWASP API Security Top 10 item by name and the endpoint/method tested.

## Related installed skills

- `bug-bounty` — master workflow and the 7-Question Gate.
- `bug-bounty-web` — web classes (IDOR, JWT, OAuth, GraphQL) and payload sources.
- `hunt-api-misconfig` — API misconfiguration hunting patterns.
- `hunt-graphql` — GraphQL-specific hunting.
- `hunt-jwt-crypto` — JWT signature/crypto forging.

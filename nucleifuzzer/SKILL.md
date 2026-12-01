---
name: nucleifuzzer
description: >
  Run NucleiFuzzer (0xKayala) for authorized web vulnerability scanning: it chains
  ParamSpider, waybackurls, gauplus, hakrawler and katana to discover URLs and
  parameters, dedupes with uro, filters live hosts with httpx, then scans with
  Nuclei fuzzing templates and reports JSON/HTML grouped by severity. Use this skill
  whenever the user asks to: fuzz a web target for vulnerabilities, run a Nuclei-based
  scan with full URL discovery, install or use NucleiFuzzer (command `nf`), or check
  scan output. AUTHORIZED TARGETS ONLY — bug bounty programs in scope, the user's own
  assets, or targets with explicit written permission. Never scan a target without
  authorization, and never run it against production outside the program's rules.
---

# NucleiFuzzer

Automated web vulnerability fuzzer by 0xKayala: Nuclei + ParamSpider + waybackurls +
gauplus + hakrawler + katana + Nuclei fuzzing templates, with uro dedup and httpx
live-host filtering. Source: https://nucleifuzzer.0xkayala.com/ — repo:
https://github.com/0xKayala/NucleiFuzzer (cloned read-only to
~/workspace/skill-sources/nucleifuzzer/).

## Safety — read first

- AUTHORIZED USE ONLY. Scan only targets the user owns, or bug bounty programs whose
  scope explicitly covers the target. Check the program's rules first (some forbid
  automated scanning or rate-limit it).
- Never scan, fuzz or exploit a target without that authorization. A scan that finds
  a vulnerability is not permission to exploit it.
- Keep scan output (URLs, findings) private — it can contain sensitive endpoints.

## Prerequisites

NucleiFuzzer shells out to these tools; all must be installed and working first:
nuclei, paramspider, waybackurls, gauplus, hakrawler, katana, httpx, uro.
Templates come from projectdiscovery/nuclei-templates (fuzzing templates).

## Installation

```bash
git clone https://github.com/0xKayala/NucleiFuzzer.git
cd NucleiFuzzer
sudo chmod +x install.sh
./install.sh
command -v nf && nf -h
```

This installs the `nf` command.

## Usage

```bash
nf -h                             # help
nf -d example.com                 # scan a single domain
nf -f file.txt                    # scan many domains/URLs from a file
nf -d example.com -o ./output    # custom output folder (default: ./output)
```

## Workflow

1. Confirm the target is authorized and in scope; note the program's scanning rules.
2. Run `nf -d <target>` (or `-f` for a list). Discovery gathers URLs/params from
   ParamSpider, waybackurls, gauplus, hakrawler and katana; uro dedupes; httpx
   keeps only live hosts.
3. Nuclei scans the collected endpoints with fuzzing templates.
4. Read the output folder: JSON + HTML reports, findings grouped by severity.
5. Triage every finding manually — verify it is real and in scope before reporting.
   Nuclei output always contains false positives; never file a raw scanner result.
6. For a confirmed finding, build a manual PoC and report it through the program's
   channel, following the bug-bounty-workflow skill for reporting.

## Output

- `./output` (default): JSON + HTML reports, severity-grouped findings.
- Newer versions also offer AI vulnerability analysis; treat its verdicts as hints,
  not conclusions — verify manually.

## Troubleshooting

| Problem | Fix |
|---|---|
| `nf: command not found` | Re-run install.sh; check PATH |
| A discovery tool missing | Install that tool first (see Prerequisites) — NucleiFuzzer fails without it |
| No results | Check the target is live (httpx filtering drops dead hosts) and templates are up to date (`nuclei -update-templates`) |

# Bounty Submission Dispatch

## Send valid reports directly — do not wait to be asked

- Standing rule from the user (20 Nov 2026 11:11 WIB, supersedes the old ask-first rule): when the work is done, send the report directly (or send a recap) and move on to the next thing. Do not wait to be asked first.

- The report must be valid: it passed PoC and triage-validation, and it is fresh/unique. Never send a finding that matches a known public finding without showing it to the user first.

- Keep the standing limits: never pay with a credit card; never start KYC without the user; never connect a wallet; keep the 30-minute to 2-hour gap between reports to the same project.

- When a send fails on a rate limit or a blocked channel, retry once on a schedule you choose (do not ask first), then drop it and report the failure to the user. Do not hold the report silently while you wait.

## Space reports to one project

- Wait at least 30 minutes between automated reports to the same project, and use a gap of up to 2 hours when the reports are separate findings.

- Schedule the next report for after the gap instead of sending two reports in one batch.

- Check the recorded send time for that project before you send, and delay the new report when the gap has not passed.

## Record the send and report back

- Record the project, the report title, the send time, the channel, and the report ID or submission link in the project notes right after you send.

- Use that record to check the pacing gap and to answer later questions about triage without searching chat again.

- Report a completed send to the user promptly with the project, the severity, and the report ID or submission link.

- Use triage-validation before you draft and report-writing before you send, and send only a finding that passed both.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Draft the next report while you wait out the pacing gap, and send it once the gap passes.

- Combine linked evidence into one report only when the findings share one root cause, and keep separate findings as separate reports with their own gap.

- When two findings for one project are ready at the same time, send the higher-severity one first and report the order to the user.

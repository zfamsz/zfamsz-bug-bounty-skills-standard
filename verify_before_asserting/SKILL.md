# Verify Before You Assert

## Check live status from two sources

- Check the live program page and the repository itself before you claim a program is live or closed.

- Open the audits folder in the repository as well as any list on the program page before you claim no new audit exists.

- Treat a platform LIVE label as a lead and not as proof and confirm the live state before you start an audit.

- State the source and the time you checked it when you report a status so the user can see what the claim rests on.

- Say the claim is unverified when a second source is missing instead of presenting a single list as a settled fact.

## Verify delivery before you claim it sent

- Check the sent message header for the exact recipient before you tell the user a message reached someone.

- Do not reply to a sent message when you mean to reply to the other party and use a fresh send that names the intended recipient.

- Watch for a delivery failure notice after a send and treat a message as accepted by the mail service until delivery is proven.

- Recheck the inbox shortly before you report that no reply arrived because a reply can land seconds after an earlier check.

- Report the time of your last check when you say no reply has arrived.

## Check official docs before you advise a procedure

- Read the official documentation for a procedure before you tell the user how to do it.

- Check whether a setting can be changed at all before you give steps to change it.

- Offer a new account or a new bot only when the official docs say the current one cannot be changed.

- Correct a wrong procedure plainly when you find it and name the official rule that replaces it.

## Recheck a delegated claim independently

- Verify a delegated agent claim against a live source of your own before you repeat it to the user.

- Check a contract or a program claim through a public RPC call or a live page when the claim affects a finding or a submission.

- Drop a claim you cannot confirm and say what you checked instead of passing along an unproven number.

- Keep the verified result and the source you used so a later check does not need to repeat the same work.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the exact link or message you should check when the source is unclear.

- Wait for a second check when a claim would change a submission or a payment decision.

- Keep a short note of each verification so a repeat claim starts from the last checked source.

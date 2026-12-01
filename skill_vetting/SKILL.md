# Skill Vetting Before Install

## Preview the full package first

- Preview the complete package before you install anything.

- Read the README and every skill instruction file in the package, not only the summary page.

- Open every bundled script and referenced file and read what it does before you run it.

- Do not run a remote installer or a piped shell command until the preview is complete.

- Treat a package you cannot preview in full as unvetted and do not install it.

## Check the security flags

- Check bundled scripts for destructive commands and for commands that change files outside the skill folder.

- Check the permissions and tool grants the package asks for and compare them with what the skill needs to do.

- Check every external URL and endpoint the package contacts and note what data it would send there.

- Check for embedded tokens, wallet addresses, credentials, private keys and plaintext credential files.

- Check for auto approve behaviour and for any step that runs without asking you first.

- Check whether the package ships a checksum or a signed release and note when that check is missing.

## Verify each flag against the source

- Verify each scanner warning and each flagged item against the original file before you decide.

- Treat a scanner label as a lead and not as a verdict, since a flag can be a false positive.

- Record which flags you confirmed, which flags you cleared, and the evidence for each one.

- Do not let a high install count or a popular name pass a package that failed a real check.

## Decide and record the verdict

- Install a package only when the preview is complete, the confirmed flags are clear, and the user has approved the install.

- Hold a package with an unresolved warning and report the warning to the user instead of installing it.

- Reject a package that fails a confirmed check and report the reason to the user.

- Record the package name, the source, the flags you checked, the verdict and the date in your notes for the install.

- Use that record the next time the same package appears so you do not repeat the audit.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the original repository link when a directory page hides the full source.

- Compare the package with a known safe alternative before you install a package with warnings.

- Split a large bundle into smaller groups and vet each group on its own when the bundle is too large to review at once.

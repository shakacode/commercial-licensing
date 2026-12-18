# AGENTS.md — ShakaCode Commercial Licensing

This public repository contains ShakaCode's reusable licensing philosophy,
templates, and documentation.

## Rules for agents

- Keep this repository public-safe.
- Do not include confidential strategy, private pricing debates, prospect names,
  or private sales notes.
- The complete license file delivered with a product release governs that release.
  `license/` is where those files are written for future releases.
- Legal wording should be framed as template/business intent unless counsel has
  approved it.
- Preserve developer-friendly tone:
  - clear
  - firm
  - not moralizing
  - not scary
  - not open-washing
- Do not call source-available commercial products “open source” unless the
  applicable license version has converted to an OSI-approved license.

## Shaka configuration

Before acting on this repository's Shaka settings:

- Confirm the repository with `gh repo view --json owner,visibility,defaultBranchRef`. Where
  GitHub refuses GraphQL, use the trusted installed `shaka repo view OWNER/REPO` instead.
- Resolve the default branch to its current commit, `SHA`. Load and validate the
  settings with the trusted installed `shaka seam check --root . --ref SHA` command.
  Without `--ref`, the command grants no policy or merge authority.
- Run the fixed command paths it reports from the candidate checkout. Inspect any
  candidate change to those commands before running them, and never rebuild their
  behavior from prose.
- `shaka seam check --root . --local` checks the checkout's syntax only and grants
  no policy.

`AGENTS.md` keeps the boundaries only a person can set.

- **Review:** Licensing wording stays with maintainers. The weekly license fleet check detects drift in product branches.

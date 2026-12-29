# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

MCA course material from NIT Warangal (Batch 21-24): exam papers, notes and lab work under `Sem-1/` to `Sem-4/`, by subject. Public repo of the MCA-NITW org, not his account, GPL-3.0 (not MIT), with student contributors.

## Run and check

Nothing to build or test. After editing Markdown:

```
npx markdownlint-cli2 "**/*.md"
```

## Not visible in the code

- CI calls `markdown-check.yml` and `security-scan.yml` from `mca-nitw/.github`. The Markdown job cannot fail (lint has `continue-on-error`, the link check `fail: false`), so a green run says nothing about lint or links: run the linter or read the log.
- CI and Renovate both come from `mca-nitw/.github`: a change there applies here without a commit here.
- `README.md` holds the semester and subject tables: update them when folders change.
- `CHANGELOG.md` is kept by hand: add a line for a meaningful content addition.

## Gotchas

- Folder names hold spaces, parentheses and apostrophes (`Batch 21-24'`): quote every path.

## Rules here

- Keep the layout: semester, subject, then `Exam Papers/` apart from `Study Materials/`, with the batch year noted.
- Add no copyrighted textbook PDF, and reject a pull request that does.
- Contributors are students: keep reviews welcoming.

# GitHub Copilot Build Brief — World History Stories

## Goal
Build a lightweight, maintainable production workspace around the existing editorial files. Do not generate or publish videos automatically without human review.

## Initial tasks
1. Inspect the existing project structure before changing anything.
2. Propose a reusable episode template containing research notes, claim-check table, script, storyboard, platform copy, asset/license register and production checklist.
3. Add an episode index with statuses: idea, research, script, storyboard, production, review and published.
4. Add validation that flags missing source links, missing asset-license details and unchecked review items.
5. Add a README explaining how to create an episode.
6. Keep dependencies minimal. Prefer Markdown and simple scripts before introducing a framework.
7. Add tests for any validation script.
8. Do not add API keys, credentials, personal data or paid-service secrets.
9. Do not download copyrighted media or bypass platform restrictions.
10. Submit changes in a branch or pull request for human review; do not overwrite unrelated repository files.

## Future optional features
- Episode brief generator from structured metadata.
- Subtitle file checks (SRT timing and formatting).
- Export checklist generator for vertical and horizontal versions.
- Asset register with license and attribution fields.
- Source link checker; human review remains mandatory.
- Bilingual English/French metadata support.

## Acceptance criteria
- Episode 002 can be created by copying a template.
- Historical claims have source links and review status.
- Fictional dialogue is distinguished from historical quotation.
- Platform variants are tracked separately.
- No automatic publishing, scraping behind logins or unlicensed asset acquisition.
- All changes are documented and testable.

## Copilot instructions
First inspect the repository and report a proposed plan. Make changes only inside world-history-stories/. Do not modify the profile README or unrelated files. Ask before adding external services, paid APIs, credentials or automated publishing.
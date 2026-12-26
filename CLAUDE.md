# CLAUDE.md: ra-momence-sync

GitHub Actions job that saves upcoming Momence events and classes as public JSON for the website. Read `README.md` and `classes/README.md` first.

## Rules

- This repo and its JSON are public. No tokens, booking counts, capacity or personal data beyond the teacher names already shown on the schedule.
- The live site reads `docs/sessions.json` and `docs/classes/classes.json`. Do not rename, move or change their fields without checking the Squarespace blocks that read them.
- The job commits to `main` many times a day. Rebase just before pushing, and never edit the JSON by hand.
- Events and classes are separate scripts. A change to one must not break the other.
- Secrets stay in GitHub Secrets.
- No em dashes, no emojis.

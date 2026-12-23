# Scholarship search skill for Claude

A Claude skill that finds scholarships, grants and fellowships worldwide that
match your details, ranks them with a match score, and drafts essays and
applications from facts you provide.

## What it does

- Asks once for your details (age, gender, school, country, degree, field and
  any other criteria) and saves them to a profile file on your computer.
- Searches the web, then checks each scholarship's official page for the
  amount, deadline and eligibility rules.
- Extracts each scholarship's eligibility requirements as a numbered list,
  with the page section each one came from.
- Compares every requirement with your profile and marks it Met, Not met or
  Unknown.
- Checks each opportunity in order: eligibility, deadline, cycle (one-time,
  yearly or cyclical), then the documents the page lists.
- Returns an Excel workbook: one sheet of opportunities with a to-do list and
  status for each, and one sheet of requirements. Open opportunities are
  sorted by deadline starting from today, and closed ones are marked and sent
  to the end. Failed checks stay in the list, with what would make them work.
- Works from a saved profile, or from a quick start that asks a few basic
  questions first (citizenship, degree, program of study, current status).
- Drafts essays and application answers from your own facts. Missing facts
  appear as placeholders such as `[your number]`. It never invents them.

## What it won't do

- Submit applications, pay fees, create accounts, sign in or get past a
  CAPTCHA.
- Email or message scholarship providers.
- Confirm deadlines or rules that the official page doesn't show. Check
  every deadline yourself before you apply.

## Install

1. Copy the `scholarship-search` folder into `~/.claude/skills/`.
2. Start a new chat and ask for scholarships, for example: "Find
   scholarships for me."
3. The first time, it will ask for your profile details and save them to
   `~/.claude/scholarship-search/profile.md`. Fill in `profile-template.md`
   yourself if you prefer.

## Files

- `SKILL.md`: the instructions Claude follows.
- `profile-template.md`: the fields the profile needs.
- `README.md`: this file.

## Notes

- Search results can be incomplete or out of date. Scholarships behind
  logins or on sites that block automated access may be missing.
- Your profile file stays on your computer. Delete it at any time to remove
  your details.

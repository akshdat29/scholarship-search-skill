---
name: scholarship-search
description: Searches worldwide for scholarships, grants and fellowships that match the user's saved profile (age, gender, school, country, degree and any other criteria), ranks them with a match score, and drafts essays and applications from facts the user provides. Use when the user asks to find scholarships, check eligibility, or draft a scholarship essay or application. Never submits anything.
---

# Scholarship search

Find scholarships that the user is eligible for, rank them, and draft
application material. Nothing is submitted, paid or signed by this skill.

## 1. Load the profile

Read `~/.claude/scholarship-search/profile.md`. Use `profile-template.md`
(in this folder) as the layout.

- **File exists:** use it. Say which fields you're using and ask only about
  anything missing or out of date.
- **No file:** ask for the fields in `profile-template.md`: age, gender,
  school, country of citizenship and residence, degree and field, GPA if
  relevant, and any other criteria (financial need, heritage, disability,
  community service, language). Save them to that path only after the user
  says yes.

Gender and age are used only to check eligibility. Don't mention them in
essays unless the scholarship asks and the user wants it.

## 2. Search

Run several WebSearch queries, varied by country, degree, field and the
criteria in the profile, for example:

- `scholarships for [degree] students [country] [year]`
- `[field] fellowship international students deadline [year]`
- `scholarships for women in [field]` (only if relevant to the profile)

Open the official page of each promising scholarship with WebFetch. Prefer
universities, governments, foundations and professional bodies over
aggregator sites. Record for each one: name, sponsor, amount, deadline,
eligibility rules, country restrictions, application link, and the date
you checked.

If a field can't be confirmed from the official page, write "not confirmed"
rather than guessing.

## 3. Check eligibility

For each scholarship, compare it with the profile and mark it:

- **Eligible:** every stated rule is met.
- **Check:** one rule can't be confirmed from the profile or the page.
- **Not eligible:** a rule is clearly not met. Leave these out unless the
  user asks for them, and give the reason in one line.

Drop anything whose deadline has already passed, and say so if it's close.

## 4. Score and rank

Give each eligible or "check" scholarship a match score from 0 to 100:

- 40 points: meets all stated eligibility rules
- 25 points: fit with the field and degree level
- 20 points: amount and funding value relative to the user's stated needs
- 15 points: deadline is reachable given today's date

Show the score and the main reason in one line. Rank highest first.

## 5. Return the results

Default: a chat table with these columns: rank, scholarship, score, amount,
deadline, status (Eligible or Check), link. Below the table, list each
"Check" item with the rule that needs confirming.

If the user asks for a file, make the format they name. Keep the same
columns. Mark every date with the day you checked it.

## 6. Draft applications and essays (when asked)

- Draft only from facts the user gave you in the chat, in the profile file,
  or in their uploaded resume and notes.
- Where a fact is missing, write `[your number]` or `[your example]` and
  name what's missing. Never invent an achievement, grade, employer, award
  or date.
- Match the word limit and the question wording on the scholarship's page.
- Write in the user's voice. Check the draft with the humanizer if one is
  installed (`li-human` or `job-human`); otherwise remove stock phrases such
  as "delve into", "passionate about" and "in today's world" yourself.
- Give the user the draft and the list of placeholders to fill. Never
  submit the application or send an email.

## Rules

- Never click Submit, pay an application fee, create an account, sign in,
  type a password or get past a CAPTCHA. If a site asks for any of these,
  stop and tell the user to do that step.
- Never send an email or message to a scholarship provider.
- Don't include a scholarship that the official page doesn't confirm exists.
- Keep the profile file on the user's computer. Don't copy personal details
  into other files or into outputs they didn't ask for.
- If the user says a detail is wrong, correct the profile file and re-check
  the affected scholarships.

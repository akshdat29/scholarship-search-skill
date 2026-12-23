---
name: scholarship-search
description: Finds scholarships, grants, awards and fellowships worldwide, checks eligibility, deadlines, required documents and whether each one repeats yearly or on a cycle, and returns a to-do list per opportunity sorted by deadline starting from today. Works from a saved profile, or from a quick start that asks a few basic questions. Use when the user asks to find scholarships or awards, check eligibility, or plan applications. Never submits anything.
---

# Scholarship search

Find scholarships and awards the user may qualify for, and return what they
need to do for each one, sorted by deadline. Nothing is submitted, paid or
signed by this skill.

## 0. Choose a start

- **Saved profile:** if `~/.claude/scholarship-search/profile.md` exists, use
  it. Say which fields you're using and ask only about anything missing or
  out of date.
- **Quick start:** if there's no profile, or the user says something like
  "help me find scholarships for my studies", ask these basic screening
  questions first, one group at a time:
  - citizenship and country of residence
  - degree being pursued and level
  - program or field of study
  - current status (enrolled, graduating, or graduated, and the date)

  Then search with those answers. Offer to save them as a profile once the
  user says yes.
- **Your own criteria:** the profile has a section for criteria the user
  defines. Any field the user adds is checked whenever a posting mentions it.
  Add or change fields at any time.

Gender and age are used only to check eligibility. Don't mention them in
essays unless the scholarship asks and the user wants it.

## 1. Search

Run several WebSearch queries, varied by country, degree, field, career
stage and any custom criteria, for example:

- `scholarships for [degree] students [country] [year]`
- `[field] fellowship international students deadline [year]`
- `[field] award early-career [year]`

Open the official page of each promising opportunity with WebFetch. Prefer
universities, governments, foundations and professional bodies over
aggregator sites. If a field can't be confirmed on the official page, write
"not confirmed" rather than guessing.

## 2. Work through each opportunity in this order

**A. Eligibility.** List every requirement on the official page as a numbered
item, in your own words, tagged with the page and section it came from. Cover
age, gender, citizenship and residence, school, degree level and field,
grades, financial need, language, enrolment status, and any conditional rule.
Conditional rules are career-stage conditions such as "early-career,"
"within five years of graduation," or "currently enrolled." Apply them only
where the posting states them.

Mark each item Met, Not met or Unknown against the profile. Mark items the
page is vague about as "unclear," quoting a few words so the user can check.
Mark anything implied but not stated as "implied."

**B. Deadline.** Find the next application deadline and check it against
today's date. Show the days remaining. If the deadline has already passed,
keep the opportunity and mark it "Closed." Rolling or open-ended awards have
no deadline; mark them "Rolling."

**C. Cycle.** Say whether the award is one-time, yearly, cyclical (for
example every other year, or twice a year), or rolling. If the page gives
the next opening date, show it. If it doesn't, write "not posted."

**D. Documents.** List the required application documents only where the page
states them (for example: transcript, CV, personal statement, two references,
passport copy). If the page doesn't list documents, leave the documents part
out of that opportunity's block entirely. Don't add a note saying they're
missing.

Failed checks stay in the list. Don't drop an opportunity because a check
fails. Show the failed item and what would make it work, such as "confirm
enrolment status" or "needs a degree in a listed field."

## 3. Score

Give each opportunity a match score from 0 to 100 based on how many of its
requirements are Met:

- 40 points: share of eligibility requirements that are Met
- 25 points: fit with the field and degree level
- 20 points: amount and funding value relative to the user's needs
- 15 points: deadline is reachable given today's date

Show the score in one line. Scoring doesn't change the order: the list is
sorted by deadline.

## 4. Return the results

The default output is an Excel workbook, `scholarship-results.xlsx`. Before
building it, load the `anthropic-skills:xlsx` skill and follow its
instructions.

Sheet 1, **Opportunities**: one row per opportunity, with these columns in
this order: rank, scholarship, sponsor, amount, deadline, days left, status
(Eligible, Check, Not met, Closed or Rolling), cycle (one-time, yearly,
cyclical or rolling), next opening, match score, what would make it work,
documents (only where the page lists them; otherwise blank), to-do, link,
checked on, and "new since last run" (blank on the first run). Add one column
for each custom criterion the user defined in their profile.

Sheet 2, **Requirements**: one row per requirement, with the opportunity
name, requirement number, requirement text, status (Met, Not met or
Unknown), source page and section, and any "implied" or "unclear" tag.

Formatting: freeze the header row, turn on filters, store deadlines as real
dates so they sort correctly, and colour the status column (green for
Eligible, amber for Check, red for Not met, grey for Closed or Rolling).

Row order: open opportunities by deadline, soonest first, starting from
today. Rolling awards come after the dated ones. Closed opportunities go at
the end, most recently closed first.

Send the file to the user with SendUserFile and say in one line what it
contains. In chat, add a short summary: how many are open, how many are
closed, and the three soonest deadlines.

For chat text instead of a file, use this layout:

One block per opportunity, in the same order:

```
1. [Name], sponsor, amount
   Deadline: [date] ([days] days left) · Cycle: [one-time / yearly / cyclical / rolling] · Next opening: [date or not posted]
   Status: Eligible / Check / Not met / Closed · Match score: [n]/100 · Link: [url]
   Eligibility:
     1. [requirement] (Met / Not met / Unknown) · source: [page, section]
   What would make it work: [only if any item is Not met or Unknown]
   Documents: [list, only if the page states them]
   To do: [dated steps, soonest first]
   Checked on: [date]
```

If the user asks for a different file format, such as Word or CSV, use it and
keep the same columns.

## 5. Draft applications and essays (when asked)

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

## 6. Weekly run (periodic)

When the user asks for regular searches, or to run this every week, set up a
scheduled task in the Claude desktop app:

- **Name:** "Scholarship search: weekly"
- **Schedule:** every Monday at 8:23 AM Eastern. Use the cron expression
  `CRON_TZ=America/New_York 23 8 * * 1`.
- **Prompt:** the full text of `weekly-run.md` in this folder.

Tell the user the task is set up and how to change or stop it in the app.

Each weekly run compares its results with the previous workbook in
`~/.claude/scholarship-search/runs/`. It marks each opportunity New, Changed,
Unchanged or Removed, and then lists new awards, deadlines in the next 14 days,
and anything that closed that week.

Scheduled runs don't see this chat. They need the skill installed and the
profile saved. If the profile is on the user's computer, the run also needs
the computer on with the Claude app open at that time. Runs only write files
and summaries. They never submit, email or sign in.

## Rules

- Never click Submit, pay an application fee, create an account, sign in,
  type a password or get past a CAPTCHA. If a site asks for any of these,
  stop and tell the user to do that step.
- Never send an email or message to a scholarship provider.
- Don't include an opportunity that the official page doesn't confirm exists.
- Eligibility requirements, deadlines and documents come from the official
  page. If you add one that isn't on it, label it "implied."
- Keep the profile file on the user's computer. Don't copy personal details
  into other files or into outputs they didn't ask for.
- If the user says a detail is wrong, correct the profile file and re-check
  the affected opportunities.

Run my weekly scholarship search with the scholarship-search skill.

My files are in ~/.claude/scholarship-search/. The profile is profile.md. Past
results are in runs/, one workbook per week named scholarship-results-YYYY-MM-DD.xlsx.
If the skill isn't found at ~/.claude/skills/scholarship-search/, find it with
find ~/.claude -name SKILL.md -path '*scholarship-search*'.

1. Read profile.md. If it's missing, stop and tell me to set up my profile first.
2. Search worldwide and check each opportunity in the order the skill describes:
   eligibility, deadline, cycle, then documents only where the page lists them.
3. Compare with the newest workbook in runs/, if there is one. Mark each
   opportunity as New (not in last week's file), Changed (status, deadline or
   amount differs), or Unchanged. List any that dropped out as Removed.
4. Save this week's workbook to runs/ as scholarship-results-<today's date>.xlsx,
   with the usual two sheets and a "New since last run" column.
5. Show me a short summary in chat: how many are new, how many changed, any
   deadline in the next 14 days, and any that closed this week.

Don't submit anything, send any email, or sign in anywhere. Don't change my
profile file.

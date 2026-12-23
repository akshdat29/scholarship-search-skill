Scholarship search skill for Claude

A Claude skill that finds scholarships, grants and fellowships worldwide that match your details, ranks them with a match score, and drafts essays and applications from facts you provide.

What it does
Asks once for your details (age, gender, school, country, degree, field and any other criteria) and saves them to a profile file on your computer.
Searches the web, then checks each scholarship's official page for the amount, deadline and eligibility rules.
Returns a ranked table: match score, amount, deadline, status (Eligible or Check) and a link.
Drafts essays and application answers from your own facts. Missing facts appear as placeholders such as [your number]. It never invents them.
What it won't do
Submit applications, pay fees, create accounts, sign in or get past a CAPTCHA.
Email or message scholarship providers.
Confirm deadlines or rules that the official page doesn't show. Check every deadline yourself before you apply.
Install
Copy the scholarship-search folder into ~/.claude/skills/.
Start a new chat and ask for scholarships, for example: "Find scholarships for me."
The first time, it will ask for your profile details and save them to ~/.claude/scholarship-search/profile.md. Fill in profile-template.md yourself if you prefer.
Files
SKILL.md: the instructions Claude follows.
profile-template.md: the fields the profile needs.
README.md: this file.
Notes
Search results can be incomplete or out of date. Scholarships behind logins or on sites that block automated access may be missing.
Your profile file stays on your computer. Delete it at any time to remove your details.

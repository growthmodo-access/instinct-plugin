---
description: Client report, weekly or monthly
argument-hint: [client] [period] — or 'learnings' + the test or campaign to close out
---
Use the Growthmodo Instinct tools for this request: $ARGUMENTS

Pick the playbook from what I asked:
- **Closing out a test or campaign, or what we learned** (learnings, close-out, the Learnings Log): slug `learnings-log`.
- **Everything else** (a weekly or monthly client report): slug `client-report`.

Then call `get_skill` with slug `<that slug>` (call `list_skills` first if the slug isn't found), and follow the skill exactly, including its output template and the house style it ends with. Do not answer from general knowledge instead of the skill.
If I gave no request, ask me one short question: which client and which period?

If the Instinct tools are missing or return a license error, tell me to run `/plugin` → instinct → configure and enter the license key from my Dodo Payments email, and stop.

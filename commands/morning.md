---
description: What needs me today, across every brand
argument-hint: [brand, or blank for all brands]
---
Growthmodo Instinct, what needs me today? $ARGUMENTS

**If I named one brand, a market or a launch** (for example "Northwind UK pacing" or "the Black Friday launch"): use the Growthmodo Instinct tools and call `get_skill` with slug `pacing-monitor` (call `list_skills` first if the slug isn't found), and follow the skill exactly, including its output template and the house style it ends with. Do not answer from general knowledge instead of the skill.

**Otherwise, run the morning check for every brand:**

1. Call the Growthmodo Instinct tool `list_brands`. Use the brands I name here, or every saved brand if I name none: $ARGUMENTS
   If there are no saved brands, tell me to run `/instinct:start` for my first brand, and stop.
   Before starting anything, check which ad-data tools this session has (a Meta Ads connector or MCP server). If there are none, say so in one line, give the fix (connect a Meta Ads MCP server, or drop exports into this folder), and check only what saved documents allow (pipeline stalls, Decision Log checks due).
2. Start one **instinct** subagent per brand, all at the same time (several subagent calls in one message; at most 8 at once, then the next 8). Give each this job, with its brand filled in:
   "media-buyer: Morning check for <brand>, all its saved markets. Use the Pacing & Monitoring playbook: today's and month-to-date spend against plan, delivery problems, rejected or limited ads, tracking outages, Creative Pipeline ideas stuck past their limits, and spend on ads without an idea ID at the start of their name. Read only. Return the brand's status (🟢 On track, 🟡 Watch or 🔴 Act), the one thing that matters most with its number, and the exact reply that approves the fix if there is one."
3. When they're all back, answer with:
   - The header `**Morning check** · <date>`.
   - One table, 🔴 brands first, then 🟡, then 🟢: Brand · Status · The one thing · Reply to approve.
   - Under it, only for 🔴 and 🟡 brands, at most two lines each of detail.
   - A line for each brand that couldn't be checked and why (no Meta access to its account, no Mandate, no data), never skipped silently.
   - Decision Log checks that are due today, one line each, with the brand and ID.
   - `👉 Next:` the single most urgent reply.
4. Change nothing in any ad account. When I reply to approve something, do that one change for that brand only, after confirming it back to me in one line.

If the Instinct tools are missing or return a license error, tell me to run `/plugin` → instinct → configure and enter the license key from my Dodo Payments email, and stop.

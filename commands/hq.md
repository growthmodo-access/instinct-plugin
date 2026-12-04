---
description: Open my Instinct HQ: what's waiting and what's done
argument-hint: 
---
Open my Growthmodo Instinct HQ.

1. Call the Growthmodo Instinct tool `hq`.
2. **If it returns `hq_url`:** give me that link on its own line first. Then, in at most eight lines: what's waiting for me (its `tasks`, most urgent first, each with the brand), how far setup is if it isn't complete, and the last three things in `activity`.
3. **If there's no `hq_url`:** say in one line that my HQ page isn't made yet, give me the same summary from step 2, then offer to make the page. On my yes, call `get_report_template` with `hq` and follow what it says about publishing and saving the link. If this app can't publish the page, say so and tell me it can be made once from claude.ai by saying "Make my Instinct HQ".
4. End with one `👉 Next:` line: the exact reply for the most urgent task.

Change nothing in any ad account.

If the Instinct tools are missing or return a license error, tell me to run `/plugin` → instinct → configure and enter the license key from my Dodo Payments email, and stop.

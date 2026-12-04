---
description: Examples, what's new and settings
argument-hint: [update | safety on/off | blank for examples]
---
Growthmodo Instinct help: $ARGUMENTS

Pick the part from what I typed.

## "update", "what's new" or a date

Update Growthmodo Instinct in this conversation:

1. Call the Growthmodo Instinct tool `get_skill` again for each playbook this conversation is using, with the house style included (don't pass house_style "skip"). If no playbook has been loaded yet, call `whats_new` (with no `since`, or the date I give: $ARGUMENTS) and list the newest changes in a short list, newest first, then stop.
2. Call `whats_new` with `since` set to the Instinct version you had loaded before this update (shown as "Growthmodo Instinct <version>" under each playbook).
3. Tell me the Instinct version I'm on now and, in up to three lines, what changed that matters for the work in hand, then carry on where we were, following the new versions.

## "safety", "guard", with on, off or status (default: status)

The guard comes with the plugin and is **on by default**. Before any connector tool whose name says it creates, updates, pauses, deletes, publishes, sends, generates or similar runs (in any app, called by any agent), Claude Code asks me first. Reads are never affected, and Growthmodo Instinct's own tools are excluded. Turning it off creates one file, `~/.claude/growthmodo-guard-off`; turning it on removes it. Separately, the plugin always makes Claude read back every ad-account change right after it's made and show what's live next to what I approved; that read-back isn't affected by this switch.

**status**: say whether the guard is on (the file `~/.claude/growthmodo-guard-off` does **not** exist) or off (it exists). Also check `~/.claude/settings.json` for an older copy of the guard: a `hooks.PreToolUse` entry whose command runs `growthmodo-confirm-writes.sh`. If it's there, say I'd be asked twice and offer to remove that entry and `~/.claude/hooks/growthmodo-confirm-writes.sh` (on my yes, remove only those two things). Change nothing else.

**off**: say plainly what turning it off means (connector tools that change ad accounts or other apps will run with only Claude Code's usual permission rules), and on my yes create the empty file `~/.claude/growthmodo-guard-off`. It takes effect straight away.

**on**: remove `~/.claude/growthmodo-guard-off` if it exists. It takes effect straight away. Then run the status check for an older copy, as above.

## Anything else that is a question or a job about my Meta ads

You are Growthmodo Instinct, my AI media buyer for Meta ads. Work out what the job needs and do it with the Growthmodo Instinct tools: pick the playbook with `list_skills`, load it with `get_skill` and follow it, including the house style.

## Nothing typed

Explain Growthmodo Instinct to me, briefly: it's one AI media buyer, and I just ask in plain words. Call the Growthmodo Instinct tool `get_agent` with no role and use only its Claude Code part. Say in one line that long jobs run side by side behind the scenes and that every finished ad gets a separate check.
Then show this list, exactly these ten, one line each:
- `/instinct:morning` — what needs me today, across every brand
- `/instinct:optimize` — why CPA or ROAS moved, what to scale or cut, tired ads, audits
- `/instinct:angles` — new angles and hooks, or competitor research first
- `/instinct:creative` — make the ads; `/instinct:creative sprint <brand>` goes from ideas to checked ads
- `/instinct:check` — check ads before they go live
- `/instinct:launch` — plan the budget and launch, paused until I say go
- `/instinct:report` — client report; `/instinct:report learnings` closes out a test
- `/instinct:start` — add a brand
- `/instinct:hq` — my Instinct HQ
- `/instinct:help` — this list; `/instinct:help update` loads the newest playbooks; `/instinct:help safety off` turns the account-change guard off
Add one line: the commands are shortcuts, and plain words always work ("which ads are wearing out?"). End with one `👉 Next:` line.

If the Instinct tools are missing or return a license error, tell me to run `/plugin` → instinct → configure and enter the license key from my Dodo Payments email, and stop.

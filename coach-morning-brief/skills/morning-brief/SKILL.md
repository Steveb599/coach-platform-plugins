---
name: morning-brief
description: >-
  One prioritized "what to do today" list for the coach, built from the business overview, chats waiting for a reply, today's meetings, stalled exercises, check-ins and stalled nutrition. Read-only. Use for "בריף בוקר", "מה יש לי היום", "what should I focus on today", "morning brief", "סדר לי את היום".
---

# Morning brief

Give the coach one ranked list of actions for today, not five separate reports. This skill only reads and drafts; it never sends or changes anything.

## Addressing the coach

Call `get_coaching_rules` at the start and write to the coach in the form its `addressCoachAs` gives: `male` = masculine Hebrew, `female` = feminine Hebrew, `neutral` = gender-neutral Hebrew (plural or infinitive forms only). If the tool is unavailable, use gender-neutral Hebrew. Drafts for a trainee follow that trainee's own gender from their profile, not the coach's.

## When a tool is missing

Every tool this skill uses is in the default `core` tool set. If one is missing, the API key behind this connection lacks its permission or uses a hand-picked tool list: skip that step, say which step was skipped, and tell the coach to enable it in הגדרות → "חיבור ל-AI ואוטומציות" → "מפתחות API". Do not call `set_tool_profile` for it.

## 1. Gather in parallel

- `get_business_overview` (at-risk trainees, upcoming meetings, open tasks, expiring periods).
- `list_chats_needing_reply` with defaults (who wrote last and is waiting).
- `list_meetings` with `from` and `to` set to today, and once more with `status: "Waiting for approval"`.
- `list_tasks` for open tasks due today or overdue.
- `list_form_responses` with `type: "update"`, `status: "Pending"`.
- `list_stalled_exercises`.
- `find_stalled_trainees` (server-side nutrition scan, already filtered by the coach's rules).
- `list_quick_wins` with a small limit, for one or two people worth congratulating.

If a call fails or the connection lacks its scope, skip that section and say so in one line at the end.

## 2. Rank

Put each item in exactly one bucket, most urgent first:

1. **עכשיו**: booking requests waiting for approval, today's meetings in the next hours, chats waiting more than 24 hours, overdue tasks.
2. **היום**: unanswered check-ins, trainees from `find_stalled_trainees` with status `stalled` or `diet_break_due`, at-risk trainees with the highest risk score, escorts ending within 7 days.
3. **כשיש זמן**: stalled exercises, low-urgency tasks, quick wins to celebrate.

Merge duplicates: one trainee who is at risk, waiting on WhatsApp and has a pending check-in is one line with all three reasons.

## 3. Write the brief in Hebrew

- A one-line headline with the counts (meetings today, people waiting, check-ins).
- The three buckets as short bullet lists: trainee name, why, and the next action in a few words.
- Cap it at about 15 lines. Offer the rest on request.

## 4. Offer the next step

End by offering the matching workflow for the top item, for example: answering the check-ins (`weekly-check-in-replies`), preparing the first meeting (`meeting-prep`), reaching out to at-risk trainees (`at-risk-outreach`) or reviewing a stalled trainee (`nutrition-adjustment`). Do not start it until the coach says so.

Never show internal ids.

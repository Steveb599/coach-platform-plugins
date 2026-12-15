---
name: at-risk-outreach
description: >-
  Find trainees who are slipping (stopped training, logging food or weighing in), explain why for each, and draft a personal WhatsApp message in the coach's voice, sent only after approval. Use for "מי נעלם לי", "who is slipping", "תכתוב למתאמנים שלא מתעדים", "reach out to inactive trainees", "מתאמנים בסיכון".
---

# At-risk outreach

Bring slipping trainees back with a personal message each, never a mass blast.

## Addressing the coach

Call `get_coaching_rules` at the start and write to the coach in the form its `addressCoachAs` gives: `male` = masculine Hebrew, `female` = feminine Hebrew, `neutral` = gender-neutral Hebrew (plural or infinitive forms only). If the tool is unavailable, use gender-neutral Hebrew. Drafts for a trainee follow that trainee's own gender from their profile, not the coach's.

## When a tool is missing

Every tool this skill uses is in the default `core` tool set. If one is missing, the API key behind this connection lacks its permission or uses a hand-picked tool list: skip that step, say which step was skipped, and tell the coach to enable it in הגדרות → "חיבור ל-AI ואוטומציות" → "מפתחות API". Do not call `set_tool_profile` for it.

## 1. Find who is slipping

Call `find_at_risk_trainees`. It returns `trainees` (used to engage, now quiet) and `neverStarted` (never logged anything). Handle them differently:

- **Slipping**: the main list for this skill.
- **Never started**: an onboarding problem, not a retention one. List them separately and offer to check their app access (`send_trainee_credentials`, only after the coach confirms, because it resets the password).

Show the coach the list with the reasons and days since last activity, and ask which ones to write to. Default suggestion: the top 5 by risk score.

## 2. Load the coach's voice

`get_coaching_rules`: use `messageStyle` and `exampleMessages` for tone and length.

## 3. Understand each chosen trainee

`get_trainee_overview` for the goal, the period and recent activity. Then `get_chat_messages` with a small limit to see the last exchange, so the message does not repeat something already said or ignore an open question. Call `list_quick_wins` with `search` set to the trainee's name for something positive to open with.

## 4. Draft one message per trainee

- Open with something personal and true (their goal, a past win, the last thing they told you).
- Name the gap gently and specifically ("לא ראיתי אימונים מאז יום ראשון"), never guilt.
- One small, concrete next step for today or tomorrow.
- End with an easy question they can answer in one line.

Two to four short sentences. Hebrew only, no em-dash, no transliteration. Never mention "the system", monitoring or risk scores.

## 5. Approve, then send one by one

Show all drafts together. After the coach approves (or edits) a draft, call `message_trainee` with the exact approved text. The first call returns a preview and a `confirmToken`; send again with the token only for drafts the coach approved in this conversation. Never use `bulk_message_trainees` for this workflow: every message here is personal.

If WhatsApp is not connected, offer `send_notification` (in-app) instead, with the same approval step.

Finish with who was messaged and who was skipped. Offer to create a follow-up task (`create_task`) to check on them in 3 days.

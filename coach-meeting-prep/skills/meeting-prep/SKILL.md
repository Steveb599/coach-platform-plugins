---
name: meeting-prep
description: >-
  One-page brief before a meeting with a trainee, or for all of today's meetings: what changed since the last meeting, form and measurement trends, progress photos, and what to ask and propose. Read-only. Use for "תכין אותי לפגישה עם", "prepare me for today's meetings", "מה אני צריך לדעת לפני הפגישה", "meeting brief".
---

# Meeting prep

Hand the coach one page per meeting that they can read in a minute.

## Addressing the coach

Call `get_coaching_rules` at the start and write to the coach in the form its `addressCoachAs` gives: `male` = masculine Hebrew, `female` = feminine Hebrew, `neutral` = gender-neutral Hebrew (plural or infinitive forms only). If the tool is unavailable, use gender-neutral Hebrew. Drafts for a trainee follow that trainee's own gender from their profile, not the coach's.

## When a tool is missing

Every tool this skill uses is in the default `core` tool set. If one is missing, the API key behind this connection lacks its permission or uses a hand-picked tool list: skip that step, say which step was skipped, and tell the coach to enable it in הגדרות → "חיבור ל-AI ואוטומציות" → "מפתחות API". Do not call `set_tool_profile` for it.

## 1. Find the meetings

- A named trainee: resolve with `list_trainees`, then `list_meetings` with `traineeId` and `from` today to find the next meeting.
- "Today" or no name: `get_meeting_brief` with today's `date`.

## 2. Build the brief

Start from `get_meeting_brief` (by `meetingId` or `date`): it already includes goal, weight trend, period dates, coach notes, recent workouts, latest check-in, the previous meeting's notes and session packages. If the weight moved more than about 3 kg since the previous weigh-in, flag it as a probable typo and ask about it instead of reporting it as a change. Add only what it does not have, per briefed participant:

- `get_trainee_form_trends`: how hunger, sleep, energy or scores moved.
- `list_trainee_measurements`: circumference changes since the previous meeting.
- `list_trainee_photos`: whether there are new photos since the previous meeting (mention them; do not describe bodies).
- `get_nutrition_review_context` when the trainee has a menu: the diagnosis status in one line.

For more than 3 meetings, keep the extras to the first 3 and offer the rest.

## 3. Write one page per meeting, in Hebrew

- **בקצרה**: time, type (online or in person), sessions left in the package.
- **מה השתנה מאז הפגישה הקודמת**: 3 to 5 bullets with numbers.
- **מה עלה בפגישה הקודמת**: the notes, and whether it happened (for example "סיכמנו 8,000 צעדים: הממוצע עכשיו 6,200").
- **שאלות לשאול**: 2 to 3 specific questions.
- **מה להציע**: 1 to 2 concrete proposals. A nutrition change is only a proposal here; offer the `nutrition-adjustment` skill to act on it.

Never show internal ids. This skill does not change anything; after the meeting, offer to save the coach's notes with `update_meeting` or `add_escort_note`.

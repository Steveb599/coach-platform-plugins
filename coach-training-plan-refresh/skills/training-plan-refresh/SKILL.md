---
name: training-plan-refresh
description: >-
  Review a trainee's training progress (stalled exercises, logged sets and reps, weekly volume per muscle group) and propose concrete progression, exercise swaps or a deload, then apply or schedule the change after approval. Use for "תרענן לו את התוכנית", "the trainee stopped progressing in the gym", "תרגילים תקועים", "time for a new plan", "דילואד".
---

# Training plan refresh

Decide what to change in a training plan from what the trainee actually lifted, not from a template.

## Addressing the coach

Call `get_coaching_rules` at the start and write to the coach in the form its `addressCoachAs` gives: `male` = masculine Hebrew, `female` = feminine Hebrew, `neutral` = gender-neutral Hebrew (plural or infinitive forms only). If the tool is unavailable, use gender-neutral Hebrew. Drafts for a trainee follow that trainee's own gender from their profile, not the coach's.

## When a tool is missing

Every tool this skill uses is in the default `core` tool set. If one is missing, the API key behind this connection lacks its permission or uses a hand-picked tool list: skip that step, say which step was skipped, and tell the coach to enable it in הגדרות → "חיבור ל-AI ואוטומציות" → "מפתחות API". Do not call `set_tool_profile` for it.

## 1. Pick the trainee

If the coach did not name one, call `list_stalled_exercises` and group the results by trainee. Offer the trainees with the most stalled exercises first.

## 2. Read the evidence

For the chosen trainee:

1. `get_active_escort`: injuries, notes, training days. Never propose something that conflicts with an injury.
2. `get_active_training_plan`: the current workouts.
3. `get_exercise_performance`: per-set weight, reps, RPE and RIR over time.
4. `get_trainee_weekly_sets` for this week and the previous one: completed sets per muscle group against the plan.
5. `get_exercise_swaps`: substitutions the trainee already made.

## 3. Classify each problem exercise

- **Still progressing slowly**: keep it; at most adjust the rep range.
- **Stalled 3+ sessions with RPE/RIR showing effort to spare**: increase the load (typically 2.5 to 5%) or add a set.
- **Stalled with high effort (RPE 9+ or RIR 0 to 1) or dropping performance**: swap to a variation (`search_exercises`) or reduce volume.
- **Swapped often by the trainee**: replace it with the swap they prefer.
- **Most of the plan stalled, effort high, volume completion falling**: propose a deload week (about 40 to 50% fewer sets, same exercises) before any new plan.
- **Muscle groups under 60% completion** in `get_trainee_weekly_sets`: the problem is attendance or time, not programming. Say so and suggest fewer, shorter sessions instead of harder ones.

## 4. Present the proposal

A short table in Hebrew: exercise, what you saw (numbers), the change. Below it, one line on how to apply it:

- **Now**: edit the current plan with `update_training_plan`. If the plan is shared by several trainees the tool stops and asks; relay both options to the coach.
- **From next week**: build a copy (`duplicate_training_plan`), edit the copy, then `schedule_plan_change` with `planType: "training"` and the next start-of-week date.

Always preview with `dryRun: true` and apply only after the coach approves.

## 5. Optional message

Offer to draft a short message to the trainee explaining the change, in the coach's voice (`get_coaching_rules` → `messageStyle`, `exampleMessages`), sent with `message_trainee` only after approval.

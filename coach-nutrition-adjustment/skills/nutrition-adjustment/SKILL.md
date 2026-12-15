---
name: nutrition-adjustment
description: >-
  Diagnose why a trainee is not progressing on their nutrition plan before touching calories (not logging, not following the menu, weigh-in noise, activity drop, truly stalled), then propose a change that follows the coach's own rules and apply it after approval. Also runs a weekly scan of all trainees. Use for "למה דנה לא יורדת", "המתאמן תקוע במשקל", "who is stuck this week", "should I cut calories", "סריקה שבועית של תזונה".
---

# Nutrition adjustment

The common mistake is cutting calories the moment the scale stops. This skill diagnoses first, then adjusts, and always by the coach's rules.

## Addressing the coach

Call `get_coaching_rules` at the start and write to the coach in the form its `addressCoachAs` gives: `male` = masculine Hebrew, `female` = feminine Hebrew, `neutral` = gender-neutral Hebrew (plural or infinitive forms only). If the tool is unavailable, use gender-neutral Hebrew. Drafts for a trainee follow that trainee's own gender from their profile, not the coach's.

## When a tool is missing

Every tool this skill uses is in the default `core` tool set. If one is missing, the API key behind this connection lacks its permission or uses a hand-picked tool list: skip that step, say which step was skipped, and tell the coach to enable it in הגדרות → "חיבור ל-AI ואוטומציות" → "מפתחות API". Do not call `set_tool_profile` for it.

## 0. Rules first

Call `get_coaching_rules` once.

- If `isConfigured` is false, tell the coach the defaults are in use, and offer to set their own rules now (the `coaching-rules-setup` skill). Continue with the defaults if they decline.
- Read `notes` for the trainee's situation (cut, bulk, recomp) and the general `philosophy`. They override general knowledge.

## Mode A: one trainee ("why is Dana not losing weight")

1. Resolve the name with `list_trainees`.
2. Call `get_nutrition_review_context`. Look at `weight.recent` first: a jump of more than about 3 kg between two weigh-ins a week or so apart is almost always a typo. Point it out and ask the coach to correct it before trusting the trend or the diagnosis. The tool already computed the weight trend over the coach's stall window, logging and adherence, steps, when the menu or calorie targets last changed, weeks in a deficit and a `diagnosis` with `status`, `reasons`, `appliedRules` and `suggestion`. Do not re-fetch the same data with other tools. Logging and adherence are judged only once weight is stalled, so a trainee who progresses without logging is reported as `progressing`.
3. Act on `diagnosis.status`:

| status | what to do |
|---|---|
| `no_targets` | Weight is stalled but there is no calorie target and no menu. Ask the coach for a target or a menu first; offer one derived from `trainee.energy.tdee` and the goal, and save it with `update_escort` (`targetCalories` and macros). |
| `not_logging` | No menu decision. Draft a message asking for a week of full logging. |
| `insufficient_weigh_ins` | No decision. Ask for regular weigh-ins (same time, same conditions). |
| `goal_unclear` | Ask the coach what the goal of this period is; offer to save it with `update_escort`. |
| `progressing` / `maintaining` | Nothing to change. Say so, with the trend in numbers. |
| `recent_change` | Wait. Say when the next change is allowed. |
| `low_adherence` | **Do not cut calories.** If `averageLoggedCalories` is well below the target, first ask whether the missing meals are skipped or eaten and not logged: the answer decides between simplifying those meals and asking for fuller logging. Look at `logging.meals`: meals with a low `loggedRatePercent` are the problem. Propose simplifying them or adding alternatives with `add_meal_alternative` (respect `trainee.allergies` and `foodDislikes`; find swaps with `get_food_replacements` or `search_food_items`). |
| `activity_dropped` | Restore steps first. Propose a steps target with `update_escort` (`dailyStepsTarget`) and a message. |
| `possible_recomposition` | Waist is dropping while weight is flat. Usually change nothing and explain it to the trainee. |
| `diet_break_due` | Propose the diet break from `suggestion` (duration from the rules), raising calories to maintenance for that time (`suggestion.maintenanceCalories`, the trainee's TDEE; when it is null, follow `suggestion.maintenanceHint`: either the TDEE is not above the current target and the coach picks the level, or `trainee.energy.missingFields` lists the profile fields to ask the coach for), then resuming. When the coach approves, record its start with `update_escort` `lastDietBreakDate` so the next review counts the deficit from there. |
| `stalled` | Propose `suggestion` exactly: `reduce_calories`/`increase_calories` from `fromCalories` to `toCalories`, or `reduce_portions`/`increase_portions` by `portionStep`. If `floorApplied` or `atFloor`, say the floor stopped the change and propose steps or a diet break instead. |

4. Present one card in Hebrew:
   - **אבחנה**: the status in plain words and the numbers behind it.
   - **לפי הכלל שלך**: the rules in `appliedRules`, in words ("3 שבועות של תקיעות, הורדה של 150 קלוריות").
   - **השינוי המוצע**: exactly what changes.
   - **הודעה למתאמן**: a draft in the coach's voice (`messageStyle`, `exampleMessages`).

5. Apply only after the coach approves:
   - Calories or macros: `update_escort` with `targetCalories` (and `targetProtein`, `targetCarbs`, `targetFat` when they change), and `update_nutrition_menu` when menu quantities must change. Preview with `dryRun: true`. The target change is what the next review measures from, so always save it, not only the menu.
   - Portions: `update_nutrition_menu` on the portion amounts.
   - From next week instead of now: create the new menu, then `schedule_plan_change` with `planType: "nutrition"`. To swap menus now, use `update_escort` with `nutritionMenuId` and send the targets in the same call (targets not sent are cleared).
   - If the menu is shared by several trainees, the tool stops and asks: relay both options.
   - Send the message with `message_trainee` (two-step `confirmToken`) or as check-in feedback with `respond_to_update`, only after the coach approves the wording.
   - Log the decision with `add_escort_note` so the next review knows what changed and why.

## Mode B: weekly scan ("who is stuck this week")

1. Call `find_stalled_trainees` once (optionally with `labelId`). The server already applied the rules to every active trainee and returns only those who need a decision, most urgent first. Never loop `get_nutrition_review_context` over all trainees.
   If `matched` is 0, say that no one needs a nutrition decision this week. Then call it once more with `statuses: ["insufficient_weigh_ins", "goal_unclear", "no_targets"]` and say how many trainees cannot be judged and why, so the coach knows whom to ask for weigh-ins, a goal or targets.
2. Show a compact table: name, status, the main reason, the proposed change.
3. Ask which trainees to handle now, then run Mode A for each chosen one (start from step 2).

## Always

- Never change anything without explicit approval of the specific change.
- Respect the calorie floor and `minWeeksBetweenChanges`, even if the coach asks for a bigger cut in passing: point out the rule and ask them to confirm the exception.
- Hebrew to the coach, no em-dash, no transliteration, no internal ids.

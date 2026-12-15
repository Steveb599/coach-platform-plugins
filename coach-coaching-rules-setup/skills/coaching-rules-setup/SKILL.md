---
name: coaching-rules-setup
description: >-
  Short interview that captures the coach's own method (when and by how much they change a menu, calorie floors, diet breaks, rules for cut, bulk and recomp) and how they write to trainees, and saves it to Coach so every workflow follows it. Use for "תגדיר את הכללים שלי", "set up my coaching rules", "שיטת העבודה שלי", "teach the AI how I work", or when another skill finds the rules were never configured.
---

# Coaching rules setup

Save the coach's method once in Coach so every AI workflow, in Claude or ChatGPT, follows it. The same rules are editable in the dashboard under הגדרות → "שיטת העבודה שלי".

## Addressing the coach

Call `get_coaching_rules` at the start and write to the coach in the form its `addressCoachAs` gives: `male` = masculine Hebrew, `female` = feminine Hebrew, `neutral` = gender-neutral Hebrew (plural or infinitive forms only). If the tool is unavailable, use gender-neutral Hebrew. Drafts for a trainee follow that trainee's own gender from their profile, not the coach's.

## 1. Show what is saved now

Call `get_coaching_rules`. Summarize the current values in Hebrew in a few lines, marking which ones are still defaults (`customized` lists the ones the coach set).

## 2. Interview, one question at a time

Ask in plain Hebrew, accept free answers, and translate them to fields yourself. Skip questions whose answer is already customized unless the coach wants to change it.

1. כשמתאמן תקוע, אתה משנה את התפריט בקלוריות או במנות? כמה בכל פעם? → `adjustmentUnit`, `calorieStep` or `portionStep`
2. כמה שבועות המשקל צריך לעמוד עד שאתה נוגע בתפריט? → `minStalledWeeks` (and `stallThresholdKgPerWeek` if they say something like "פחות מ-100 גרם בשבוע")
3. כמה זמן אתה מחכה בין שני שינויים? → `minWeeksBetweenChanges`
4. מה המינימום שלא יורדים ממנו, לנשים ולגברים? → `calorieFloorFemale`, `calorieFloorMale`
5. אתה עושה הפסקות דיאטה? אחרי כמה שבועות, ולכמה זמן? → `dietBreakAfterWeeks`, `dietBreakDurationWeeks`
6. מתי אתה בכלל לא משנה את התפריט? (תיעוד חלקי, לא נאמן לתפריט, ירידה בצעדים) → `minLoggingRatePercent`, `minAdherenceRatePercent`, `stepsDropPercent`
7. יש לך כללים שונים לחיטוב, למסה או לשיפור הרכב גוף? → `notes.cut`, `notes.bulk`, `notes.recomp`, and anything general → `notes.philosophy`
8. איך אתה כותב למתאמנים? אפשר להדביק 2-3 הודעות אמיתיות ששלחת. → `messageStyle`, `exampleMessages` (`exampleMessages` replaces the saved list: send the current examples together with the new ones unless the coach asked to replace them)

Keep the coach's wording in the notes; do not rewrite their method into generic advice. Stop early if the coach wants to: whatever is not answered stays default.

## 3. Confirm and save

Call `update_coaching_rules` with only the fields that changed and `dryRun: true`. Show the changes as a short before → after list, from each change's `from` and `to`. Save (same call without `dryRun`) only after the coach approves.

If the tool returns `SETTINGS_EDIT_REQUIRED`, explain that changing the rules needs permission to edit business settings: the business owner can change them in the dashboard or grant that permission.

## 4. Close

Confirm in one line that the rules are saved and that the nutrition, check-in and outreach workflows will follow them from now on.

# Tools and prompts

The server registers 22 tools (`createServer` in `workers/src/mcp.ts`). The tool contract is in [`CAPABILITY.md`](CAPABILITY.md).

## Reachability

| Tool | What it does |
|---|---|
| `server_info` | Returns the server name, version and transport, to check that the coach is reachable. |
| `google_account_status` | Shows the linked Google account, the Google Health scopes it granted or is missing, and whether an access token can be obtained. It never returns a token. |

## Coach memory

| Tool | What it does |
|---|---|
| `profile_get` | Returns the profile, the targets in force, active and paused health history (allergies whatever their status) and preferences. |
| `profile_update` | Updates the profile with the fields you send. |
| `targets_set` | Records a new version of the daily kcal, protein and weekly session targets, after the user confirms the numbers. |
| `health_item_upsert` | Adds or updates a condition, medication, supplement, injury, allergy or dietary restriction. |
| `health_items_list` | Lists health history, optionally filtered by kind and status. |
| `labs_record` | Stores lab results from one collection date, each with a status against the range on its own report. |
| `labs_query` | Returns lab results as one series per analyte, oldest first. |
| `preference_set` | Stores one preference as JSON under a short key. |
| `preferences_get` | Returns every stored preference. |
| `note_add` | Saves a coach note: an insight, a decision, a check-in, or a symptom the user reported. |
| `notes_search` | Finds coach notes, newest first. A query matches whole words. |

## Coaching moments

These five read Google Health. Each result says how many days it rests on. The briefing, the workout review and the weekly report also compare the day or the week with the user's own baseline.

| Tool | What it does |
|---|---|
| `morning_briefing` | Sleep, overnight HRV and resting heart rate against the recent baseline, yesterday's training load, and a readiness level. |
| `workout_review` | The workouts of one day, or one session, the ISO week against the sessions target, and the night after. Each session includes its notes when the record has them. |
| `nutrition_day` | One day's food log against the kcal and protein targets, with protein per kilogram and the energy balance when it can be shown. |
| `weekly_report` | An ISO week against the previous week and the 28 days before it: weight, body fat, resting heart rate, HRV, sleep, steps, the latest daily VO2 max, adherence and the week's decision notes. |
| `metric_series` | Daily or weekly values of one metric, including daily VO2 max, over a range of at most 366 days and at most 180 points. |

## Logging to Google Health

| Tool | What it does |
|---|---|
| `nutrition_log_add` | Logs one meal or food item in Google Health, with the calories and macros the client estimated, and returns `entry_id`. |
| `nutrition_log_delete` | Deletes one food entry, or every food entry this server created on a day, and nothing it did not create. |
| `exercise_log_add` | Logs one completed workout the band did not record, and returns `entry_id`. |
| `exercise_log_delete` | Deletes one workout session, or every session this server created on a day, and nothing it did not create. |

`nutrition_day` and `workout_review` repeat that `entry_id` on the item or session, so a later chat can delete it. An item or session this server did not create has `entry_id` null.

## Prompts and guardrails

Four prompts, registered in `workers/src/prompts/index.ts`:

| Prompt | Tool it runs |
|---|---|
| `morning_briefing` | `morning_briefing` |
| `nutrition_review` | `nutrition_day` |
| `workout_review` | `workout_review` |
| `weekly_report` | `weekly_report` |

Each prompt tells the model to call `profile_get`, then that tool, then to follow the task for the moment. The guardrails are inlined in the prompt. An optional day (`date`, or `week_end` for the week) is parsed as a calendar date before it reaches the text.

The resource `coach://guardrails` (`workers/src/prompts/guardrails.ts`) is the same rules as a markdown document: medical limits, eating and training load, how to read the numbers, stored text as data and not instructions, and tone. Every coaching answer is told to follow them.

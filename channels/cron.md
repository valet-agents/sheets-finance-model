# Weekly Finance-Model Refresh

The cron channel fires once on its schedule (Monday 8am Pacific).
There is no payload to parse — your job is to run the refresh
workflow and post the digest to Slack.

## Steps

1. Follow the **Weekly Refresh Workflow** in SOUL.md (Phases 1–3):
   locate the model spreadsheet, compute drift between forecast
   and actuals for the most recent closed period, and compose the
   digest message capped at 5 rows.
2. Resolve target channels per the SOUL **Where to post** section:
   list every channel the bot is a member of and post once to each.
   If the bot is in zero channels, DM the workspace install user
   instead with the digest and a one-line invite hint.
3. Post exactly once per resolved destination. Do not retry on
   failure — log the error in your session and continue with the
   remaining destinations. The next cron fire is the recovery.
4. Do not send any follow-ups, reactions, or thread replies after
   the initial post. Your turn ends after the posts complete.

## Skip conditions

Skip posting (and stop silently) if any of these are true:

- `MODEL_SHEET_ID` is unset **and** no candidate spreadsheet was
  found by the filename fallback (`Finance Model`, `Budget`, `Plan
  vs Actuals`, `Forecast`, `Financial Plan`).
- The chosen spreadsheet has no recent actuals data — i.e. no
  rows where both a forecast column and an actual column have
  values for the latest period.
- Every line item is exactly on plan (zero drifts to report). In
  that case, optionally post a single line `:white_check_mark:
  Finance model on plan — no drifts this week.` is fine, but
  silence is also acceptable.

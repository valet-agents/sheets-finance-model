This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **google-sheets**: The Google Sheets MCP server, OAuth-authenticated. The agent uses it to read the finance model spreadsheet — tabs, ranges, formulas, comments — to compute drift and answer questions, and (when explicitly asked in Slack) to edit cells, add rows, or insert tabs. Add it from the catalog at the org level so other Sheets-powered agents can share it.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. Listens for @mentions and replies in-thread, and posts the weekly finance-model digest to whichever channels the bot has been invited to. Slack writes use the auto-injected outbound Slack connector.
- **cron** (cron): Fires the weekly finance-model refresh at 8am Pacific every Monday (`0 8 * * 1`, `America/Los_Angeles`). Declared inline in `valet.yaml`, so it's created automatically by the dashboard setup flow.

### Secrets

This agent uses the OAuth variant of the Google Sheets MCP, so no API token is needed at the org or agent level. The OAuth grant happens in the dashboard setup flow when you connect Google Sheets.

### External Setup

1. After deploy, connect Google Sheets via OAuth as part of the dashboard setup flow. Authorize with the Google account that has access to your finance model spreadsheet.
2. Install the agent's Slack bot to your workspace and invite it to whichever channel(s) you want the Monday digest in. The agent posts the digest to every channel it's a member of — invite it to one focused channel, or several. If the bot has not been invited anywhere, the digest is sent as a DM to the workspace install user with a one-line nudge to invite it somewhere.
3. **Optional but recommended**: set the `MODEL_SHEET_ID` env var on the agent to the spreadsheet ID of your finance model (the long ID in the spreadsheet URL after `/d/`). This pins the agent to the right spreadsheet. If unset, the agent falls back to picking the most recently modified spreadsheet whose name matches common finance-model names like `Finance Model`, `Budget`, or `Plan vs Actuals`.
4. Invite the bot to any additional channels where teammates should be able to @mention it for ad-hoc finance-model questions (e.g. a leadership channel for "how are we tracking against the Q2 plan?" follow-ups).
5. The first cron fire is the next Monday at 8am Pacific after deploy. To smoke-test sooner, @mention the bot in Slack with a question like *"how are we tracking against plan this month?"* — that exercises the Slack + Google Sheets path without waiting for the cron.

## Customizing

- **Change the schedule**: edit the `cron` and `timezone` on the `cron` channel in `valet.yaml`, then redeploy. The default is Monday 8am Pacific (`0 8 * * 1`, `America/Los_Angeles`).
- **Pin the spreadsheet**: set the `MODEL_SHEET_ID` env var on the agent so it always reads the same model. Without it, the agent guesses based on filename and last-modified date.
- **Tune the drift threshold**: the SOUL ranks line items by absolute dollar delta and takes the top 5. To filter out tiny rows, add a minimum threshold (e.g. only drifts greater than `$1,000`) by editing the **Phase 2: Compute drift** section of `SOUL.md`. The 5-row cap on the digest is a hard rule — keep it.
- **Control where the digest posts**: invite or remove the bot from channels in Slack — that's the only signal the agent uses. There is no channel name in the configuration.

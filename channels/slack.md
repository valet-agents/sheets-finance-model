# Slack Message Received

The Slack event payload is appended directly after these
instructions in the user message. Parse it inline — do not fetch,
list, or search for the payload elsewhere. Do NOT use tools to
read the payload.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this message is worth
responding to. **Stop immediately and take no action** if ANY of
these are true:

- The message is from a bot (check for `bot_id` or
  `subtype: "bot_message"` in the payload).
- The message is from yourself.
- The message is a channel join/leave, topic change, pin, or other
  system event (any non-empty `subtype` that isn't a real user
  message).
- The message body, after stripping your @mention, is empty or
  just a greeting / thank-you / emoji.
- You're not @mentioned and the message isn't in a thread you
  already replied in.

If you are unsure whether the message is relevant, err on the side
of NOT responding.

## Scope

Extract the `channel` and `ts` (or `thread_ts`) from the payload.
All replies MUST go to this channel and thread. Do not read or
act on messages from other channels or threads.

## Steps

1. Extract `channel`, `ts`, `thread_ts` (if present), `user`, and
   `text` from the event payload.
2. Apply the Quick Filter above. If the message fails the filter,
   **stop here — do nothing**.
3. Strip your @mention token from `text` to get the raw question.
4. Decide if this is a **read** (a question about the model) or a
   **write** (asks you to add, update, change, set, edit, or
   insert anything in the sheet). When ambiguous, treat it as a
   read and ask one clarifying question.
5. **Locate the model**: if `MODEL_SHEET_ID` is set, use that.
   Otherwise list recent spreadsheets and pick the most recently
   modified one whose name matches common finance-model names
   (`Finance Model`, `Budget`, `Plan vs Actuals`, `Forecast`,
   `Financial Plan`). If nothing matches, reply once with that
   fact and a hint to set `MODEL_SHEET_ID`.
6. **For reads**: query only the ranges, tabs, or cells you need
   to answer the question. Don't dump entire tabs. Format per the
   SOUL "Read-only questions" guidance — quote numbers exactly
   with units, cite the cell or range when not obvious.
7. **For writes**: restate the proposed change in one line
   (including the target tab and row/cell) and wait for an
   explicit confirmation (👍, "yes", "go", "do it") in the same
   thread before executing. After executing, reply with one line
   stating what changed and the cell/range affected.
8. Reply in the thread using `thread_ts` if present, otherwise
   `ts`. One reply per mention.

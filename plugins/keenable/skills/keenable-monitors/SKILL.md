---
name: keenable-monitors
description: "Watches a topic on the web with Keenable Live Monitors and reads what they found. Use when someone wants to be kept up to date on a topic, set up a recurring search, change or pause a monitor, or check its new results."
---

# Watch a topic

A monitor is a standing search: Keenable matches newly crawled pages against it
and sends what fits as deliveries. Monitors belong to the connected Keenable
organization, so everyone in it can see them. The monitor tools appear only
when the Keenable server is connected with an API key or a Keenable sign-in;
the plugin's own connection is keyless. If they are missing, tell the user to
add the server with their key (Claude Code) or the `https://api.keenable.ai/mcp-oauth`
connector (Claude web, Desktop, Cowork), as the plugin's README shows.

## 1. Reuse before you create

Call `list_monitors` with `status: "active"` and read every page (pass
`next_cursor` as `cursor` until there is none). Reuse a monitor only when it
fits on everything that decides what the user gets: `search.query`,
`search.objective`, `search.exclude_domains`, `min_importance`, `max_results`
and the schedule. When one is close but differs, tell the user how and ask
whether to use it as it is or create a new one; don't change it, since others
may rely on it. Ask before you resume a paused one.

## 2. Create a monitor

Call `create_monitor` with:

- `search.query`: the topic in plain words, written as a public search
  ("new open-weights LLM releases"). Others in the organization can read it, so
  keep private URLs, internal names, tokens and personal data out of it and out
  of `name` and `search.objective`.
- `search.objective`: one to three sentences on what the results are for; the
  monitor's judge reads it to decide what is relevant.
- `schedule`: `"live"` sends each result as soon as it is found; `{"interval":
  "1d"}` (from `5m` to `520w`) or `{"cron": "0 8 * * *", "timezone":
  "Europe/London"}` sends a digest. Without a schedule a delivery comes every
  10 minutes.
- Optional: `min_importance` (`regular`, `notable`, `major`) to keep only bigger
  news, `max_results` and `snippet_max_length` (their product must stay at or
  under 30,000), `search.exclude_domains`.
- `idempotency_key`: one value per request, such as a random UUID. If the call
  fails without an answer, retry with the same key and arguments: you get the
  same monitor back, not a second one.

The monitor runs at once, so results from the last days arrive as the first
delivery within minutes. A delivery with results uses credits: tell the user
before you create a monitor that delivers often.

Webhooks: pass `webhook: {url, headers?}` only when the user gives a public HTTPS
endpoint. The signing secret is never returned here; the user finds it in the
Keenable console.

## 3. Read deliveries

Call `get_deliveries`. Without `after`, the server remembers what this reader has
already seen and returns only new deliveries; omit `monitor_id` to read every
monitor at once. Use `peek: true` to look without moving the place, and a
`reader` name when several tasks share the account and each needs its own place.

For each delivery:

1. **Check `reason` first.** A delivery with no results and a `reason` did not
   run its search: for `insufficient_credits`, tell the user the account is out
   of credits; report any other reason. No results and no `reason` means nothing
   new was found.
2. **Read all of it.** A delivery carries at most 50 results. While it has a
   `next_cursor`, call `get_deliveries` with its `monitor_id` and that `cursor`.
3. **Summarize.** Show titles and links, grouped or ranked as the user wants.

Deliveries are kept for ten days.

## 4. Keep the user posted

A chat doesn't run on its own. To hear about news on a schedule, set up a
scheduled task that calls `get_deliveries` and reports only when it returns
deliveries. Tell the user where updates arrive and how often.

## 5. Change, test, pause and delete

- `update_monitor`: change the name, single search fields, schedule, filters or
  `status` (`paused` stops it, `active` resumes it). Fields you leave out keep
  their values.
- `trigger_monitor`: run it now; it always produces a delivery, which is free
  when empty.
- `delete_monitor`: confirm with the user first. It can be brought back for 30
  days with `restore_monitor`.
- `get_monitor`: read one monitor's settings.

Never ask the user to paste an API key or any other credential into the
conversation.

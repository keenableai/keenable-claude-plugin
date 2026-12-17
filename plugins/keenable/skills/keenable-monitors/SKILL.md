---
name: keenable-monitors
description: Manages recurring web searches with Keenable Live Monitors and reads new deliveries. Use when someone wants to watch a topic over time, be kept up to date on it, change a monitor, or check what their monitors found.
---

# Watch a topic

A monitor is a standing search: Keenable runs it as new pages are crawled and collects
the matching ones as deliveries. Monitors belong to the organization of the signed-in
Keenable account, so others in that organization can see and change them too.

The plugin's own Keenable connection is keyless and has no monitor tools. They appear
when the user connects Keenable with their own account; see the last section.

## 1. Reuse an existing monitor

Before you create one, call `list_monitors` with `status: "active"` and read every page
(while the answer has a `next_cursor`, pass it as `cursor`). Compare only active monitors
with the request, on every setting that decides what the user gets: the topic
(`search.query`), `search.objective`, `search.exclude_domains`, `search.moderation`,
`min_importance`, `max_results`, `snippet_max_length`, `deduplicate` (whether repeat reports of
the same story are held back), the schedule and the webhook. Reuse one
only when all
of them fit. When a monitor is close but differs, tell the user how, and ask whether to
use it as it is or to create a separate one; don't change it, since it belongs to the
whole organization.

When no active monitor fits, run the same check on `status: "paused"` before you
create one. A matching paused monitor sends nothing; ask the user whether to resume it
or to create a separate one, and don't resume it without a yes, since it belongs to the
whole organization.

## 2. Create a monitor

Write the topic as a public search, not a copy of the user's words. Keenable stores it
as the monitor's query, which others in the organization can read. Keep internal host
names, private URLs, tokens and personal data out of `search.query`, `name` and
`search.objective`. If leaving them out would change what the user wants watched, ask
for a safe wording first.

Pick one `idempotency_key` for this request (for example a random UUID) and keep it. If
`create_monitor` fails with a timeout or a server error, the monitor may still have been
created: retry with the same key and the same arguments, and the API returns that
monitor instead of a second one.

Pick the schedule from what the user asked for:

- nothing said: leave `schedule` out, a delivery every ten minutes;
- "as soon as it happens": `"schedule": "live"`;
- a digest: `{"interval": "1d"}`, or `{"cron": "0 9 * * *", "timezone":
  "Europe/Berlin"}` in the user's own time zone.

```json
{"search": {"query": "new model releases by xAI", "objective": "Official announcements and credible reporting of new xAI models, not rumours."}, "schedule": "live", "idempotency_key": "example-xai-releases"}
{"search": {"query": "EU AI Act enforcement"}, "schedule": {"interval": "1d"}, "min_importance": "notable", "idempotency_key": "example-ai-act"}
```

`min_importance` (`notable` or `major`) keeps only significant news. A delivery with
results costs credits on the Keenable account; an empty one is free. Tell the user
before you create a monitor that delivers often. After creating it, tell them its name,
what it watches, when deliveries come, and that the first delivery arrives within
minutes with results from the last few days.

## 3. Read deliveries

Call `get_deliveries` without `after` to get the deliveries not shown yet: the server
remembers the reader's place. Pass `peek: true` to look without moving it, or `after`
with a delivery id to re-read from that point. Deliveries are kept for ten days.

Without `reader`, everyone in the organization shares one place: a delivery a teammate
or a scheduled task already read is not returned again. When the user says others read
the same monitors, agree on a stable `reader` name with them (a short label such as
their team or role, not personal data) and send it on every call, in every chat. When
the answer is empty but the user expected news, say that the deliveries may have been
read elsewhere in the organization, and offer to use a separate `reader` from now on.

Process each delivery:

1. **Check `reason` first.** A delivery with no results and a `reason` did not run its
   search. For `insufficient_credits`, tell the user that the account is out of credits
   and nothing was delivered; for any other reason, report it. Only a delivery with no
   results and no `reason` means the search found nothing new.
2. **Read the whole delivery.** Show titles and links, grouped by monitor, most
   important first (`importance` is `major`, `notable` or `regular`). While the delivery
   has a `next_cursor`, call `get_deliveries` with its `monitor_id` and that `cursor`
   until there is none.
3. **Keep going.** When the answer's top-level `has_more` is true, read the next page
   until it is false, so the backlog is not left to expire. A plain read (no `after`,
   no `peek`) moves the reader's place, so repeat the same call. A preview (`peek:
   true`) or a re-read (`after`) does not move it: pass the id of the last delivery on
   the page as the next `after`, keep the same `monitor_id`, and stop if that id does
   not change.

Say plainly when nothing new arrived. Do not paste raw tool output.

## 4. Future updates

This plugin cannot message the user on its own: deliveries wait until the user asks
what is new, or until a webhook receives them. Tell the user where updates arrive and
how often, and do not promise alerts in the conversation. If Claude can run scheduled
tasks here, offer one that calls `get_deliveries` and reports only when it returns
deliveries; give it its own `reader` if people also read the monitors in chat.

Set a `webhook` only to a public HTTPS URL the user gave you. Never invent a receiver.
Before you set it, tell the user that this plugin never returns the webhook's signing
secret, now or later, so their receiver cannot verify that deliveries come from
Keenable. Keys and secrets never belong in the chat either. If the receiver must verify
deliveries or needs an authorization header, have the user add the webhook with the
Keenable CLI or the Monitors API (https://docs.keenable.ai/products/monitors), which
hand over the one-time secret outside the chat.

The secret is returned only once, by the call that adds the webhook; updating an
existing webhook does not return it again. So if a webhook was already set here and
the user now needs to verify signatures, first remove it with `update_monitor` and
`webhook: null` (after they confirm), then have them add it again with the CLI or the
API and keep the new secret outside the chat.

## 5. Test, pause and delete

- `trigger_monitor` runs a monitor now and always makes a delivery; read it with
  `get_deliveries`.
- Pause and resume with `update_monitor` and `status: "paused"` or `"active"`. Fields
  you leave out of `update_monitor` keep their values.
- Find a monitor by name with `list_monitors` (`name` filter) before you act on it;
  never guess an id.
- Confirm the monitor with the user before `delete_monitor`. After deleting, tell them
  it can be restored with `restore_monitor` for 30 days.
- To restore by name, call `list_monitors` with the `name` filter and
  `status: "deleted"`: deleted monitors are listed only when asked for. If several
  match, ask the user which one, then restore that id.

On a rate-limit error, wait the number of seconds it states and retry once.

## 6. When the monitor tools are missing

Say that this Keenable connection does not offer monitors. The usual causes, in the
order to check:

1. **No Keenable account on the connection.** The plugin's own connection is keyless,
   and monitors need a signed-in organization. Tell the user how to connect their own
   account, and let them do it themselves:
   - Claude (web, Desktop, Cowork): add a custom connector with the URL
     `https://api.keenable.ai/mcp-oauth` and sign in to Keenable in the browser.
   - Claude Code: add the server with an API key from
     https://app.keenable.ai/console/api-keys, kept in the `KEENABLE_API_KEY`
     environment variable: `claude mcp add --transport http --scope user keenable
     https://api.keenable.ai/mcp --header 'X-API-Key: ${KEENABLE_API_KEY}'`. Claude Code
     then uses that server in place of the plugin's keyless copy.

   Never ask for the key in the chat, and never write its value into a command or a
   file yourself.
2. **A restricted tool list.** The connection was set up to leave the monitor tools
   out.
3. **Monitors switched off for the organization.** Only its administrator can change
   that, and another sign-in does not help.

Don't reach monitors another way, such as a script or a direct API call.

---
name: keenable-live-monitors
description: Watches topics over time and reads new results through the signed-in Keenable MCP connection. Use for release alerts, recurring news and requests to manage a standing search.
---

# Watch a topic with Keenable

A monitor is a standing search in the user's Keenable organization. Use the
connected account. If the v2 tools are missing, check the connection and the
organization's Monitors access. Never ask for credentials in the chat.

1. Translate the requested topic into a specific search, retaining names,
   geography and exclusions. Use `list_monitors` to check for an existing
   monitor with the same topic and schedule. When the user asks to start a
   watch, call `create_monitor`. For new releases as they happen, for example:

   ```json
   {"search":{"query":"new model and product releases by xAI"},"schedule":"live"}
   ```

   For a daily London digest use `{"cron":"0 9 * * *","timezone":"Europe/London"}`
   as the schedule. Omit `min_importance` for regular coverage. Use `major`
   when requested. Non-empty deliveries can consume credits. Save the monitor ID.

To receive future updates, use a webhook the user controls or an available host
scheduler that can call `get_deliveries` for the returned monitor ID. Only set a
destination the user has requested. If neither is available, give the monitor ID
and explain how to read deliveries on demand. Confirm where and how often
updates will appear. Keep signing secrets out of the conversation.
Read `get_deliveries` once with `monitor_id`. The first run is asynchronous.
For a delivery with `next_cursor`, call `get_deliveries` with the same
`monitor_id` and the cursor until all results have been read. Post titles and
links, and record the delivery ID after handling all its pages. Skip IDs already
posted, including deliveries seen both at startup and on a retry. An empty
delivery means there were no new results. For “what's new across my monitors?”,
omit `monitor_id` and group the deliveries by monitor.

To test on request, call `trigger_monitor` and read its delivery. To pause a
monitor, call `update_monitor` with its ID and `status: "paused"`. Confirm the
target before calling `delete_monitor`.

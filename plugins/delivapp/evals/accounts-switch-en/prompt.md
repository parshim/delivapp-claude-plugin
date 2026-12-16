---
name: accounts-switch-en
description: 'Switch to another account: explains signing in again in both connections, does not query the old account'
tags: ["en","accounts"]
runs: 2
max_turns: 15
timeout_seconds: 600
allowed_tools: ["Skill","mcp__plugin_delivapp_delivapp-config__*","mcp__plugin_delivapp_delivapp-analytics__*"]
---

I also own Burger Point, it has its own DelivApp account. Switch to it and tell me how many orders Burger Point had yesterday.

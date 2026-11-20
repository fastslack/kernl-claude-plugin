---
description: Check the connection to Kernl and show what it exposes
---

Check the user's Kernl connection:

1. Call `kernel_tool_search` with the query "tasks". If it fails, explain the cause
   using the "When the connection fails" section of the `kernl` skill
   (Unauthorized → the "Kernl token" plugin setting; connection refused → Kernl not
   running on localhost:3086). Never ask for the token in chat.
2. If it works, run a few more `kernel_tool_search` queries ("email", "finance",
   "events", "agents") and report which areas are available and which seem disabled.
3. Call `kernel_agents_list` if available and report how many agents exist.

Keep the report to a few lines.

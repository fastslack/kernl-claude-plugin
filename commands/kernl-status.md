---
description: Check the connection to LifeKernl and show what it exposes
---

Check the user's LifeKernl connection:

1. Call `kernel_tool_search` with the query "tasks". If the tool does not exist or
   fails, explain the cause using the "When the connection fails" section of the
   `kernl` skill (no tools → MCP server not configured; Unauthorized → wrong token in
   the MCP configuration; connection refused → LifeKernl not running). Never ask for the
   token in chat.
2. If it works, run a few more `kernel_tool_search` queries ("email", "finance",
   "events", "agents") and report which areas are available and which seem disabled.
3. Call `kernel_agents_list` if available and report how many agents exist.

Keep the report to a few lines.

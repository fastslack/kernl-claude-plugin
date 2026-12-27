---
name: kernl
description: Use the user's self-hosted LifeKernl (MCP server "kernl") to read and change their personal data — tasks and projects, reminders, contacts/CRM, email, finance and budgets, calendar events, notes, goals, health. Use whenever the user asks about their own tasks, agenda, inbox, contacts, money, notes or health, or says "in LifeKernl", "add to my list", "remind me", "what do I have today".
---

# LifeKernl

LifeKernl is a self-hosted server that exposes the user's life data as MCP tools. The
user connects it as an MCP server, normally named `kernl`. Every tool name starts
with `kernel_` (for example `kernel_tasks_create`); in Claude Code they appear
prefixed by the server, e.g. `mcp__kernl__kernel_tasks_create`.

If no `kernel_` tools are available at all, LifeKernl is not connected yet: explain the
setup in "When the connection fails" instead of answering from memory.

## Finding the right tool

LifeKernl ships 100+ tools by default and can pass 290 with every module enabled, and
the set differs per install. Do not guess names or arguments:

1. If the tool you need is not obviously listed, call `kernel_tool_search` with a
   short free-text query ("snooze reminder", "budget status").
2. Before calling a tool whose arguments you are unsure of, call
   `kernel_tool_describe` with its exact name to get the full input schema.
3. If nothing matches, the module is probably disabled. Say so and point the user
   to the LifeKernl dashboard (Extensions) instead of improvising with another tool.

## Common entry points

| Domain | Read | Write |
|---|---|---|
| Tasks & projects | `kernel_tasks_list`, `kernel_tasks_get`, `kernel_tasks_blocked`, `kernel_tasks_project_list` | `kernel_tasks_create`, `kernel_tasks_update`, `kernel_tasks_add_subtask` |
| Reminders | `kernel_reminders_upcoming`, `kernel_reminders_list` | `kernel_reminders_create`, `kernel_reminders_snooze`, `kernel_reminders_dismiss` |
| Calendar | `kernel_events_upcoming`, `kernel_events_list`, `kernel_events_get` | `kernel_events_create`, `kernel_events_update`, `kernel_events_cancel` |
| Contacts / CRM | `kernel_crm_find`, `kernel_crm_search_contacts`, `kernel_crm_get_contact` | `kernel_crm_add_contact`, `kernel_crm_log_interaction` |
| Email | `kernel_email_inbox_recent`, `kernel_email_search`, `kernel_email_thread`, `kernel_email_pending` | `kernel_email_drafts`, `kernel_email_send` |
| Finance | `kernel_finance_summary`, `kernel_finance_balance`, `kernel_finance_budget_status`, `kernel_finance_list_transactions` | `kernel_finance_add_transaction` |
| Notes | `kernel_notes_search`, `kernel_notes_list`, `kernel_notes_get` | `kernel_notes_create`, `kernel_notes_update` |
| Goals | `kernel_goals_list`, `kernel_goals_progress` | `kernel_goals_create`, `kernel_goals_update_key_result` |
| Health | `kernel_health_summary`, `kernel_health_list_appointments`, `kernel_health_list_metrics` | `kernel_health_log_metric`, `kernel_health_add_appointment` |

## Rules

- **Read before you write.** Look up the existing task, contact or event before
  creating one, so you update instead of duplicating. For contacts, search by name
  and email first.
- **Confirm outward or irreversible actions.** Sending an email, deleting anything,
  recording a money movement or a transfer, cancelling an event with attendees:
  show the user exactly what will happen and wait for a clear yes.
- **Dates.** LifeKernl stores times in the user's configured timezone. Resolve relative
  dates ("tomorrow", "next Friday") to an explicit date and say which date you used.
- **Keep answers short.** Summarize lists (counts, the few items that matter) rather
  than dumping raw tool output.

## When the connection fails

- No LifeKernl tools at all: the MCP server is not configured. In Claude Code the user
  adds it with `claude mcp add --transport http --scope user kernl <url> --header
  "Authorization: Bearer <token>"`, where the URL is usually
  `http://localhost:3086/mcp`. The plugin README has the full steps.
- `Unauthorized` (-32001): the token in the user's MCP configuration is missing or
  wrong. They can print it with `lifekernl token` (Linux),
  `/Applications/LifeKernl.app/Contents/MacOS/lifekernl token` (macOS) or from
  `%LOCALAPPDATA%\LifeKernl\data\.kernel-auth-token` (Windows). Never ask the user to
  paste the token into the chat.
- Connection refused: LifeKernl is not running, or it listens on another host or port
  than the configured URL.
- Not installed yet: point to the install instructions at https://lifekernl.com.

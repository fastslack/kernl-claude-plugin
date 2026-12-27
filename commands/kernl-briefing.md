---
description: Daily briefing from LifeKernl — today's events, due tasks, reminders, inbox and agents waiting on you
argument-hint: "[today|tomorrow|week]"
---

Build a short briefing from the user's LifeKernl for the period "$ARGUMENTS" (default: today).

Gather, skipping any source whose tool is not available:

1. Calendar: `kernel_events_upcoming` for the period.
2. Tasks: tasks due or overdue in the period (`kernel_tasks_list`) and `kernel_tasks_blocked`.
3. Reminders: `kernel_reminders_upcoming`.
4. Email: `kernel_email_pending` (or `kernel_email_inbox_recent`) — only items that need a reply.
5. Agents: `kernel_agents_questions_triage_list` and `kernel_agents_inbox` — anything waiting on the user.

Write it as four or five short sections, most urgent first, with times in the user's
timezone. End with at most three suggested next actions. Do not change any data.

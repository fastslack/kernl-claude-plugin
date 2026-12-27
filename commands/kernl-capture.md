---
description: Capture something into LifeKernl as the right thing — task, reminder, event, note or contact
argument-hint: "<what to capture>"
---

Capture this into the user's LifeKernl: "$ARGUMENTS"

1. Decide what it is: a task (something to do), a reminder (a nudge at a time), an
   event (something at a time with a place or people), a note (information to keep)
   or a contact (a person). If it is genuinely ambiguous, ask one short question.
2. Look for an existing match first (`kernel_tasks_list`, `kernel_events_list`,
   `kernel_notes_search`, `kernel_crm_find`) and update it instead of duplicating.
3. Resolve relative dates to explicit ones. Call `kernel_tool_describe` if unsure of
   the create tool's arguments.
4. Create it, then reply with one line: what was created, where, and the date used.

---
name: kernl-offices
description: Work with LifeKernl's autonomous agents and offices (teams of agents that run in loops with schedules, chains and triggers). Use when the user asks to list, run, check, create or tune their LifeKernl agents or offices, answer an agent's question, or see what their agents did.
---

# LifeKernl agents and offices

LifeKernl runs **agents** that call the user's tools on their own. A group of agents
that cooperate is an **office**, and an office can be packaged and shared as a
`.kernl` file.

## Typical flows

**What are my agents doing?**
`kernel_agents_list` → `kernel_agents_status` for the ones that matter →
`kernel_agents_history` for recent runs. Report what ran, what failed, what waits on
the user.

**Run an agent now.**
Find it with `kernel_agents_list`, then `kernel_agents_run` (start a run) or
`kernel_agents_invoke` (one-off request). Confirm first if the agent sends messages,
moves money or edits external systems.

**Agents waiting on the user.**
`kernel_agents_inbox` and `kernel_agents_questions_triage_list` show pending
questions. Answer with `kernel_agents_questions_answer`; give concrete instructions,
not just "ok". Acknowledge inbox items with `kernel_agents_inbox_ack`.

**Schedules and triggers.**
`kernel_agents_list_triggers`, `kernel_agents_add_trigger`,
`kernel_agents_remove_trigger`. Chains between agents: `kernel_agents_chain`,
`kernel_agents_unchain`.

**Create or change an agent.**
`kernel_agents_create`, `kernel_agents_update`, `kernel_agents_set_skills`. Show the
user the proposed configuration (name, model, tools or skills, schedule) before
creating it.

**Offices.**
`kernel_office_create`; share or install packs with `kernel_office_pack_export`,
`kernel_office_pack_review` and `kernel_office_pack_import`. Always run
`kernel_office_pack_review` and show the result before importing a pack.

## Rules

- Arguments vary between LifeKernl versions: call `kernel_tool_describe` before a write
  call you have not made in this conversation.
- Deleting an agent (`kernel_agents_delete`) or removing triggers is a change the
  user must approve explicitly.
- If an agent tool is missing, the agents module may be disabled or the LifeKernl
  version too old; say so rather than working around it.

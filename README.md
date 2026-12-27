# LifeKernl for Claude

> **LifeKernl, formerly known as Kernl, is the same open-source project with a new identity.**
> The plugin, its skills and its commands keep the id `kernl`, so an installed copy keeps updating.
> On 0.6.1 and earlier the command is `kernl`, and on macOS the app is `/Applications/Kernl.app/Contents/MacOS/kernl`.

Teach Claude to use your self-hosted [LifeKernl](https://lifekernl.com): tasks and
projects, reminders, contacts, email, finance, calendar, notes, goals, health — and
the autonomous agent offices that work on them.

LifeKernl runs on your own machine and speaks MCP. This plugin does not host anything
and does not connect on its own: you connect LifeKernl once (below), and the plugin's
skills and commands teach Claude how to use it well.

## What's inside

| Part | What it does |
|---|---|
| Skill `kernl` | How to find the right tool among 100–290, read before writing, confirm risky actions, handle connection errors |
| Skill `kernl-offices` | Listing, running and tuning agents and offices, answering their questions |
| `/kernl-briefing [today\|tomorrow\|week]` | Events, due tasks, reminders, inbox and agents waiting on you |
| `/kernl-capture <text>` | Files a thought as a task, reminder, event, note or contact |
| `/kernl-status` | Checks the connection and shows which areas are enabled |

## Setup

1. **Install LifeKernl** following the instructions at [lifekernl.com](https://lifekernl.com)
   or in the [LifeKernl repository](https://github.com/fastslack/lifekernl#readme). Its MCP
   endpoint is `http://localhost:3086/mcp` by default.

2. **Get your LifeKernl token.** LifeKernl generates it on first boot:

   | OS | Command |
   |---|---|
   | Linux | `lifekernl token` |
   | macOS | `/Applications/LifeKernl.app/Contents/MacOS/lifekernl token` |
   | Windows | `type %LOCALAPPDATA%\LifeKernl\data\.kernel-auth-token` |

3. **Connect LifeKernl as an MCP server named `kernl`.** In Claude Code (macOS example):

   ```bash
   claude mcp add --transport http --scope user kernl http://localhost:3086/mcp \
     --header "Authorization: Bearer $(/Applications/LifeKernl.app/Contents/MacOS/lifekernl token)"
   ```

   On Linux use `$(lifekernl token)`. In other MCP clients, add a Streamable HTTP server
   with that URL and an `Authorization: Bearer <token>` header.

4. **Install this plugin** from the Claude Directory, or in Claude Code:

   ```
   /plugin marketplace add fastslack/kernl-claude-plugin
   /plugin install kernl@kernl
   ```

   Then run `/kernl-status`.

## Where it works

LifeKernl's MCP server is on your machine, so this works in clients that run there:
Claude Code and the Claude desktop app. Claude on the web cannot reach `localhost`.

## Privacy

Your data stays in LifeKernl. Claude only sees what a tool call returns during the
conversation. The token goes into your MCP configuration, never into a chat.

## License

Apache-2.0, same as LifeKernl.

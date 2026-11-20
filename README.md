# Kernl for Claude

Teach Claude to use your self-hosted [Kernl](https://lifekernl.com): tasks and
projects, reminders, contacts, email, finance, calendar, notes, goals, health — and
the autonomous agent offices that work on them.

Kernl runs on your own machine and speaks MCP. This plugin does not host anything
and does not connect on its own: you connect Kernl once (below), and the plugin's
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

1. **Install Kernl** following the instructions at [lifekernl.com](https://lifekernl.com)
   or in the [Kernl repository](https://github.com/fastslack/kernl#readme). Its MCP
   endpoint is `http://localhost:3086/mcp` by default.

2. **Get your Kernl token.** Kernl generates it on first boot:

   | OS | Command |
   |---|---|
   | Linux | `kernl token` |
   | macOS | `/Applications/Kernl.app/Contents/MacOS/kernl token` |
   | Windows | `type %LOCALAPPDATA%\Kernl\data\.kernel-auth-token` |

3. **Connect Kernl as an MCP server named `kernl`.** In Claude Code (macOS example):

   ```bash
   claude mcp add --transport http --scope user kernl http://localhost:3086/mcp \
     --header "Authorization: Bearer $(/Applications/Kernl.app/Contents/MacOS/kernl token)"
   ```

   On Linux use `$(kernl token)`. In other MCP clients, add a Streamable HTTP server
   with that URL and an `Authorization: Bearer <token>` header.

4. **Install this plugin** from the Claude Directory, or in Claude Code:

   ```
   /plugin marketplace add fastslack/kernl-claude-plugin
   /plugin install kernl@kernl
   ```

   Then run `/kernl-status`.

## Where it works

Kernl's MCP server is on your machine, so this works in clients that run there:
Claude Code and the Claude desktop app. Claude on the web cannot reach `localhost`.

## Privacy

Your data stays in Kernl. Claude only sees what a tool call returns during the
conversation. The token goes into your MCP configuration, never into a chat.

## License

Apache-2.0, same as Kernl.

# Kernl for Claude

Connect Claude to your self-hosted [Kernl](https://lifekernl.com): tasks and
projects, reminders, contacts, email, finance, calendar, notes, goals, health — and
the autonomous agent offices that work on them.

Kernl runs on your own machine. This plugin does not host anything: it points Claude
at your Kernl's MCP endpoint and teaches it how to use it well.

## What's inside

| Part | What it does |
|---|---|
| MCP server `kernl` | Streamable HTTP connection to `http://localhost:3086/mcp` |
| Skill `kernl` | How to find the right tool among 100–290, read before writing, confirm risky actions, handle auth errors |
| Skill `kernl-offices` | Listing, running and tuning agents and offices, answering their questions |
| `/kernl-briefing [today\|tomorrow\|week]` | Events, due tasks, reminders, inbox and agents waiting on you |
| `/kernl-capture <text>` | Files a thought as a task, reminder, event, note or contact |
| `/kernl-status` | Checks the connection and shows which areas are enabled |

## Requirements

1. **Kernl running** on the same machine, at the default `http://localhost:3086`.
   Follow the install instructions at [lifekernl.com](https://lifekernl.com) or in
   the [Kernl repository](https://github.com/fastslack/kernl#readme).

2. **Your Kernl token.** Claude asks for it when you enable the plugin and stores it
   as a sensitive value. Kernl generates it on first boot; print it with:

   | OS | Command |
   |---|---|
   | Linux | `kernl token` |
   | macOS | `/Applications/Kernl.app/Contents/MacOS/kernl token` |
   | Windows | `type %LOCALAPPDATA%\Kernl\data\.kernel-auth-token` |

If your Kernl listens on another host or port, add it as your own MCP server
instead of using this plugin's connection.

## Install

From the Claude Directory, or from this repository as a marketplace in Claude Code:

```
/plugin marketplace add fastslack/kernl-claude-plugin
/plugin install kernl@kernl
```

Then run `/kernl-status`.

## Where it works

The MCP server is on your machine, so the plugin works in clients that run there:
Claude Code and the Claude desktop app. Claude on the web cannot reach `localhost`.

## Privacy

Your data stays in Kernl. Claude only sees what a tool call returns during the
conversation. The token is entered in the plugin settings, never in a chat.

## License

Apache-2.0, same as Kernl.

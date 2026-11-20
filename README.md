# Kernl for Claude

Connect Claude to your self-hosted [Kernl](https://lifekernl.com): tasks and
projects, reminders, contacts, email, finance, calendar, notes, goals, health — and
the autonomous agent offices that work on them.

Kernl runs on your own machine. This plugin does not host anything: it points Claude
at your Kernl's MCP endpoint and teaches it how to use it well.

## What's inside

| Part | What it does |
|---|---|
| MCP server `kernl` | Streamable HTTP connection to `http://localhost:3086/mcp` (configurable) |
| Skill `kernl` | How to find the right tool among 100–290, read before writing, confirm risky actions, handle auth errors |
| Skill `kernl-offices` | Listing, running and tuning agents and offices, answering their questions |
| `/kernl-briefing [today\|tomorrow\|week]` | Events, due tasks, reminders, inbox and agents waiting on you |
| `/kernl-capture <text>` | Files a thought as a task, reminder, event, note or contact |
| `/kernl-status` | Checks the connection and shows which areas are enabled |

## Requirements

1. **Kernl running.** Install it with one line (Debian/Ubuntu, Fedora/RHEL, macOS):

   ```bash
   curl -fsSL https://raw.githubusercontent.com/fastslack/kernl/stable/install.sh | sh
   ```

   On Windows, use the `.msi` from the [latest release](https://github.com/fastslack/kernl/releases/latest).

2. **Your Kernl token** in the `KERNL_AUTH_TOKEN` environment variable, set before
   you start Claude. Kernl generates it on first boot; print it with:

   | OS | Command |
   |---|---|
   | Linux | `kernl token` |
   | macOS | `/Applications/Kernl.app/Contents/MacOS/kernl token` |
   | Windows | `type %LOCALAPPDATA%\Kernl\data\.kernel-auth-token` |

   For example, on macOS add this to `~/.zshrc`:

   ```bash
   export KERNL_AUTH_TOKEN="$(/Applications/Kernl.app/Contents/MacOS/kernl token 2>/dev/null)"
   ```

   If you run Kernl with `KERNEL_ALLOW_UNAUTH=1` (loopback only), you can skip this.

3. **Optional:** `KERNL_MCP_URL` if Kernl is not at `http://localhost:3086/mcp`
   (another port, or a Kernl on your LAN behind HTTPS).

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
conversation. The token never needs to be pasted into a chat.

## License

Apache-2.0, same as Kernl.

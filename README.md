<h1 align="center">deskpilot</h1>

<p align="center">
  <strong>Desktop apps for your agent, least invasive first.</strong>
</p>

<p align="center">
  An executable that lets an agent read and drive desktop applications on Windows and macOS.
</p>

## Read First, Click Last

Screenshots are the most expensive output in tokens, and real input takes focus from the user.
deskpilot reads through accessibility first, and `act` escalates by itself from an accessibility
action to the real mouse, stopping at the first verified attempt.

## Features

- 🔌 Two modes. It runs as an MCP server (stdio) or as a one-shot command line with JSON output.
- 🪶 No service. Each process lives for the MCP session or the single call.
- 🪜 Escalation. `act` tries accessibility, window messages, the real keyboard and the real mouse, in that order.
- ✅ Verified. Every attempt is verified by reading the state afterwards (selected, checked, expanded, value, focus).
- 🛡️ Policy. A deny list, a strategy ceiling, `--dry-run` and an audit log bound what a session may do.
- 🔑 Administrator. On Windows, `"elevated": true` reaches windows of elevated processes through a worker started with a UAC prompt.
- 📖 Self-described. The server sends its usage instructions in `initialize`, and every tool has a description and schema.

## Use It

| Goal | Tools |
| --- | --- |
| Discover | `info`, `list_monitors`, `list_windows`, `list_apps` |
| Read | `get_tree`, `find_elements`, `get_element`, `get_focused`, `element_at`, `read_text` |
| Act | `act` (`press`, `select`, `toggle`, `check`, `uncheck`, `expand`, `collapse`, `set_value`, `focus`, `scroll_into_view`) |
| Direct input | `send_keys`, `mouse` (invasive) |
| Windows and apps | `window`, `launch`, `wait_for`, `elevate` (Windows only) |
| Capture | `screenshot`, `ocr`, `pixel`, `clipboard_get`, `clipboard_set` |

```powershell
deskpilot tools                                   # list tools
deskpilot call list_windows --text
deskpilot call act -a window=Sound -a name=Playback -a role=tab_item -a action=select --text
```

`screenshot` / `ocr` are only for when the application exposes no accessibility data.
`--max-strategy messages` forbids taking focus from the user for the whole session.

Full reference: [tools and command line](docs/tools.md),
[strategies, permissions and policy](docs/strategies-and-policy.md).

## Install

Download the release binary and register it as a stdio MCP server named `deskpilot`, with the
absolute path of the binary as command and `["mcp"]` as arguments:

| OS | Release binary |
| --- | --- |
| Windows | [`deskpilot.exe`](https://github.com/victor141516/deskpilot/releases/latest/download/deskpilot.exe) |
| macOS | [`deskpilot-macos-universal`](https://github.com/victor141516/deskpilot/releases/latest/download/deskpilot-macos-universal) |

```sh
claude mcp add --scope user deskpilot -- "<path>/deskpilot" mcp
```

Or let your agent do it: [docs/install.md](docs/install.md) has copy-paste prompts for Windows
and macOS (Claude Code, Codex, oh my pi and other clients), plus how to update and uninstall.

## Build

```sh
cargo install --path crates/deskpilot --locked   # → ~/.cargo/bin/deskpilot (deskpilot.exe on Windows)
```

Requires Rust 1.85+ and Windows 10/11 or macOS 14+. Platform notes (static C runtime on Windows,
code signing on macOS) are in [docs/install.md](docs/install.md#build-from-source).

## Development

```sh
cargo build
cargo test
```

The core (engine, tools, MCP, CLI, policy, elevated worker) is OS-agnostic, and adapters ship for
Windows and macOS; see [docs/architecture.md](docs/architecture.md).

## Note

- Windows of elevated processes need `"elevated": true`; without it, acting on them fails with `elevation_required`.
- macOS asks the user for **Accessibility** and **Screen & System Audio Recording**; deskpilot shows a permission window only while one is missing.
- Games, protected content and apps without accessibility: only `screenshot`/`ocr` and `mouse`.

All known limitations are listed in
[docs/strategies-and-policy.md](docs/strategies-and-policy.md#known-limitations). License: MIT.

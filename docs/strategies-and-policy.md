# Strategies, permissions and policy

## Principle: least invasive first

Reading:

1. `list_windows` / `list_apps` / `find_elements` / `get_tree`: accessibility, cheap, touches nothing.
2. `screenshot` / `ocr`: only when the application exposes no accessibility data. Images are the most expensive output in tokens.

Acting (`act` escalates by itself and stops at the first verified attempt):

| Step | Strategy | Takes focus from the user |
|---|---|---|
| 1 | Accessibility action (Windows UIA: Invoke, SelectionItem, Toggle, ExpandCollapse, Value, RangeValue, ScrollItem, LegacyIAccessible; macOS AX: AXPress, AXPick, AXSelected, AXExpanded, AXValue, AXScrollToVisible) | No |
| 2 | Window messages for classic Win32 controls (`BM_CLICK`, `WM_SETTEXT`, `TCM_SETCURFOCUS`); Windows only | No |
| 3 | Real keyboard: accessibility focus, Tab, arrows inside the container and the next-tab chord (Ctrl+Tab) for tabs, checking through accessibility after every key; then Space/Enter/etc. | Yes, and gives it back afterwards |
| 4 | Real mouse at the element's centre, after checking no other window covers it | Yes; gives back focus and pointer |

Every attempt is verified by reading the state afterwards (selected, checked, expanded, value, focus). When there is no state to read (`press`), a UI fingerprint is compared (focus, windows, tree). A press with no observable effect is not repeated with another strategy unless `escalate_unverified: true`, so nothing that did happen runs twice.

`max_strategy` and `min_strategy` bound the ladder; `--max-strategy messages` forbids taking focus from the user for the whole session.

## Administrator (Windows)

Windows does not let a normal process read accessibility data from, or send input or messages to, windows of elevated processes; they carry the `admin` flag in `list_windows`. Every tool accepts `"elevated": true`:

- MCP: the first time, the UAC prompt appears. Once accepted, an elevated worker (the same executable, `deskpilot worker`) serves every elevated call over a private named pipe until the session ends.
- CLI: `--elevated` does the same for a single call.

Acting on an administrator window without elevation fails with `elevation_required`.

## Permissions (macOS)

macOS asks the user before an app can read other apps' controls and send input (**Accessibility**) or capture the screen (**Screen & System Audio Recording**). Administrator rights do not help, so on macOS there is no `elevate` tool and no `elevated` argument.

- On start-up deskpilot checks both. If one is missing it shows a small window listing them, each with *Request* (the system prompt) and *Open Settings* (the exact Privacy & Security pane). The window checks every second, turns each row green when granted and closes by itself once everything is granted. It is not shown while both are granted, so it only comes back if a permission is revoked.
- `deskpilot call …` waits for the window. `deskpilot mcp` does not (the client would time out): the window stays up next to the session, and tools that need a missing permission fail with `permission_required`.
- Permissions are granted to deskpilot itself, not to the terminal or MCP client that launches it.
- macOS applies a new Screen Recording grant to new processes only: a waiting `call` restarts itself; an MCP session reports `permission_required` until the server is restarted.
- `info` reports both permissions.

## Policy and audit

`%APPDATA%\deskpilot\config.json` on Windows, `~/Library/Application Support/deskpilot/config.json` on macOS (optional):

```json
{
  "deny_processes": ["SomeGame"],
  "max_strategy": "keyboard",
  "audit": true
}
```

- `deny_processes`: processes that are never acted on (reading is still allowed). Useful for games with anti-cheat.
- `--deny-process`, `--max-strategy`, `--dry-run`, `--no-audit` and `--config` apply to the session and are passed on to the elevated worker.
- Calls that change something are logged to `%LOCALAPPDATA%\deskpilot\audit.jsonl` (macOS: `~/Library/Application Support/deskpilot/audit.jsonl`).
- `--dry-run` describes what would happen without doing it.

## Known limitations

- `PrintWindow` does not paint some classic controls (for example the tab headers of the Sound dialog). `screen_pixels: true` captures what is visible on screen instead.
- Minimized windows cannot be captured; restore them first (`window` → `restore`).
- Games, protected content and apps without accessibility: only `screenshot`/`ocr` and `mouse`.
- OCR uses the OS engine: the OCR languages installed in Windows, Vision's languages on macOS.
- macOS: Tab reaches every control only with *Keyboard navigation* enabled (System Settings → Keyboard); otherwise the keyboard step reaches only text fields and lists and `act` falls back to the mouse. Pop-up buttons have no universal opening key, so `expand` relies on accessibility or the mouse.
- macOS: long tables and lists expose only their visible rows in `get_tree`/`find_elements`; scroll to reach the rest.
- macOS: some apps draw toolbar buttons with an icon and a separate text label (Fork's Fetch/Pull/Push): the button itself has no name. Use `element_at` on the label's position, or `ocr` + `mouse`.
- macOS: browsers and Electron apps expose their page content to deskpilot (it enables their accessibility on first use), but a page that is still loading or rendered in a canvas has nothing to read; use `screenshot`/`ocr`.
- macOS: mapping windows to accessibility uses the private `_AXUIElementGetWindow`, as window managers do.

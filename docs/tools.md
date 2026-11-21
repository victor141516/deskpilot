# Tools and command line

The server sends its usage instructions in `initialize`, and every tool has a description and schema, so agents need no separate documentation.

## Tools

| Tool | What it does |
|---|---|
| `info` | OS, privileges, elevated worker (Windows), privacy permissions (macOS) and active policy |
| `list_monitors`, `list_windows`, `list_apps` | Monitors, windows (including owned dialogs) and applications |
| `get_tree`, `find_elements`, `get_element`, `get_focused`, `element_at`, `read_text` | Accessibility reads |
| `act` | `press`, `select`, `toggle`, `check`, `uncheck`, `expand`, `collapse`, `set_value`, `focus`, `scroll_into_view` with escalation |
| `send_keys`, `mouse` | Direct real input (invasive) |
| `window` | `activate`, `minimize`, `maximize`, `restore`, `close`, `set_bounds` |
| `launch` | Opens an executable, document, folder, URI or app and waits for its window. Windows: `ms-settings:sound`, `mmsys.cpl`, `shell:AppsFolder\<AUMID>`. macOS: app name (`TextEdit`), bundle id, `.app` path, `x-apple.systempreferences:` URI |
| `wait_for` | Waits for a window or element to appear or disappear, or for a state |
| `screenshot`, `ocr`, `pixel` | Screen, monitor, region, window (its own pixels even when covered) or element |
| `clipboard_get`, `clipboard_set` | Text and images |
| `elevate` | Starts the administrator worker (Windows only) |

References:

- Window: `0x18F1358` (HWND) on Windows, `20763` (CGWindowID) on macOS.
- Element: `0x18F1358/2A.6E1058.4.80000001.6E1058.FFFFFFFC.1` (window + UIA runtime id) on Windows; `20763/0.3.1~9f2c41d0` (window + child path + fingerprint) on macOS. Valid across calls while the element exists.
- Coordinates: physical pixels of the virtual desktop on Windows, points on macOS. From a screenshot to the screen: `screen = origin + image_px / scale` (`scale` already includes the Retina factor).

## Command line

```powershell
deskpilot tools                                   # list tools
deskpilot tools --schema                          # with JSON schemas
deskpilot call list_windows --text
deskpilot call get_tree -a window=Sound --text
deskpilot call act -a window=Sound -a name=Playback -a role=tab_item -a action=select --text
deskpilot call screenshot '{"window":{"process":"notepad"},"max_size":1024}'
deskpilot call get_tree -a window.process=Taskmgr --elevated --text
```

- Arguments: inline JSON, `@file.json`, `-` (stdin) and/or `-a path=value` (dotted paths nest; values are parsed as JSON when possible).
- Output: JSON `{ ok, data, text, images }`; with `--text`, the compact text an agent would see. Images are saved to `%TEMP%\deskpilot` (or `--out-dir`).

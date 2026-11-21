# Install

## Install: ask your agent

### Windows

Copy this block and paste it to your agent (Claude Code, Codex, oh my pi, Cursor…):

````text
Install the "deskpilot" MCP server (Windows desktop automation, https://github.com/victor141516/deskpilot) and register it in this MCP client for my user.

1. Download the latest release executable to %LOCALAPPDATA%\Programs\deskpilot\deskpilot.exe with PowerShell:
   $dir = "$env:LOCALAPPDATA\Programs\deskpilot"
   New-Item -ItemType Directory -Force $dir | Out-Null
   Invoke-WebRequest -Uri "https://github.com/victor141516/deskpilot/releases/latest/download/deskpilot.exe" -OutFile "$dir\deskpilot.exe"
   Unblock-File "$dir\deskpilot.exe"
2. Check that it runs: & "$dir\deskpilot.exe" --version  (it must print "deskpilot <version>").
3. Register it as a stdio MCP server named "deskpilot", command = absolute path of the .exe (no environment variables), arguments ["mcp"]. If the client supports a per-server or per-tool timeout, set it to 180 seconds: the "elevate" tool waits for the user to accept the UAC prompt (up to 120 s).
   - Claude Code: claude mcp add --scope user deskpilot -- "<path>\deskpilot.exe" mcp
   - Codex: in ~/.codex/config.toml add
       [mcp_servers.deskpilot]
       command = '<path>\deskpilot.exe'
       args = ["mcp"]
       tool_timeout_sec = 180
   - oh my pi: in ~/.omp/agent/mcp.json, inside "mcpServers", add
       "deskpilot": { "type": "stdio", "command": "<path with forward slashes>/deskpilot.exe", "args": ["mcp"], "timeout": 180000 }
   - Any other client: the equivalent entry in its MCP configuration file, without removing existing servers.
4. Reload the MCP servers (or tell me to restart the client) and call deskpilot's "info" tool to confirm it answers. Tell me the installed path and the configuration file you changed.
````

### macOS

Copy this block and paste it to your agent on macOS:

````text
Install the "deskpilot" MCP server (macOS desktop automation, https://github.com/victor141516/deskpilot) and register it in this MCP client for my user.

1. Download the latest universal release binary to ~/.local/bin/deskpilot:
   mkdir -p ~/.local/bin
   curl -fsSL "https://github.com/victor141516/deskpilot/releases/latest/download/deskpilot-macos-universal" -o ~/.local/bin/deskpilot
   chmod +x ~/.local/bin/deskpilot
   codesign -s - -f --identifier dev.deskpilot ~/.local/bin/deskpilot
2. Check that it runs: ~/.local/bin/deskpilot --version  (it must print "deskpilot <version>").
3. Register it as a stdio MCP server named "deskpilot", command = absolute path of the binary (no environment variables), arguments ["mcp"]. If the client supports a per-server timeout, set it to 180 seconds.
   - Claude Code: claude mcp add --scope user deskpilot -- ~/.local/bin/deskpilot mcp
   - Codex: in ~/.codex/config.toml add
       [mcp_servers.deskpilot]
       command = '<absolute path>/.local/bin/deskpilot'
       args = ["mcp"]
       tool_timeout_sec = 180
   - oh my pi: in ~/.omp/agent/mcp.json, inside "mcpServers", add
       "deskpilot": { "type": "stdio", "command": "<absolute path>/.local/bin/deskpilot", "args": ["mcp"], "timeout": 180000 }
   - Any other client: the equivalent entry in its MCP configuration file, without removing existing servers.
4. Reload the MCP servers (or tell me to restart the client) and call deskpilot's "info" tool to confirm it answers. If the permission window appears, grant Accessibility and Screen Recording permissions in System Settings. Tell me the installed path and the configuration file you changed.
````

To update: close the sessions using it and repeat step 1. To uninstall: delete the binary and the server entry in the client's configuration.

## Build from source

```sh
cargo install --path crates/deskpilot --locked   # → ~/.cargo/bin/deskpilot (deskpilot.exe on Windows)
```

Requires Rust 1.85+ and Windows 10/11 or macOS 14+.

- Windows: the C runtime is linked statically (`.cargo/config.toml`), so the `.exe` does not need the Visual C++ Redistributable. Installing outside the repo keeps rebuilds from clashing with a running server (Windows locks the `.exe` while it runs).
- macOS: macOS ties privacy permissions to the binary's code signature, and every build gets a new ad-hoc one, so a rebuilt binary asks again. Sign with a stable identity to keep them: `codesign -s "<your Developer ID or Apple Development identity>" -f ~/.cargo/bin/deskpilot`.

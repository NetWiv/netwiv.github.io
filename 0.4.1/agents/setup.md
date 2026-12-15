# NetWiv Desktop 0.4.1 · read-only MCP

Ask before downloading, installing, restoring tools or changing agent settings.
Preserve existing configuration and never print secrets.

1. Inspect the app root. Look for netwiv.conf.json and NetWiv.Toolchain
   in dotnet-tools.json. NetWiv.Cli belongs to Classic. Never replace it
   automatically. If there is no app, consult https://netwiv.github.io/start/ and ask which
   project to use. Do not select a feed solely by its release date.
2. For a package app run `dotnet tool restore` in its root, then
   `dotnet tool run netwiv -- --version`. Check the app and CLI versions.
   A --framework-source app instead uses the corresponding source checkout.
   See https://netwiv.github.io/guides/coding-agents/ for that command.
3. With permission, merge the relevant stdio registration. Use the app root
   as the working directory. For Claude Code (.mcp.json) or Cursor (.cursor/mcp.json):

```json
{
  "mcpServers": {
    "netwiv": {
      "command": "dotnet",
      "args": ["tool", "run", "netwiv", "--", "mcp"]
    }
  }
}
```

For Codex (~/.codex/config.toml):

```toml
[mcp_servers.netwiv]
command = "dotnet"
args = ["tool", "run", "netwiv", "--", "mcp"]
```

4. Reload the agent if needed. Call netwiv_project_info and confirm the
   expected project. Check netwiv_docs_read for the embedded guides.
   netwiv_commands needs generated contracts from a build. netwiv_capabilities
   reads file rules only. Report any missing steps.

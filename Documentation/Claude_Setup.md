# Solid Edge MCP — Claude Desktop Setup (Windows)

This guide explains how to connect the local Solid Edge MCP server to **Claude Desktop** on Windows.

It is based on the working Claude Desktop setup used in this project. It covers the Claude-specific configuration. If you have not installed Python, Git, uv or downloaded the Solid Edge MCP repository yet, first follow the common preparation steps in this guide's companion [Claude setup guide](Claude_Setup.md), Sections 1–5.

## 1. Requirements

Before configuring Claude Desktop, make sure you have:

- Windows 10 or Windows 11.
- Siemens Solid Edge installed, licensed and able to open.
- Python 3.11 or newer.
- Git and uv installed.
- The upstream [Solid Edge MCP repository](https://github.com/tylerwagler/SolidEdge-MCP) cloned locally.
- Dependencies installed by running `uv sync --all-extras` in the repository.
- Claude Desktop installed, with permission to use local MCP servers.
- Approval from your organisation to use the application and local MCP servers, if applicable.

The reference setup used Windows 11, Solid Edge 2026, Python 3.11.9, Git 2.56.1, uv 0.13.10 and Claude Desktop 6.28899.6.

## 2. Find the location of uv.exe

Claude needs to know which program to launch to start the MCP server.

1. Open PowerShell.
2. Run:

```powershell
where.exe uv
```

3. Copy the path to `uv.exe`. For example:

```text
C:\Users\YourWindowsUsername\.local\bin\uv.exe
```

Your path may be different. Use the actual path returned by your computer.

## 3. Open Claude Desktop's MCP configuration

1. Open Claude Desktop.
2. Open **Settings**.
3. Find the desktop app or developer settings for local MCP servers.
4. Select **Edit Config**.
5. Open `claude_desktop_config.json` in a text editor.

The exact menu wording and configuration folder can differ between versions. If Edit Config opens a folder, locate the `claude_desktop_config.json` file inside it.

## 4. Add the Solid Edge MCP server

Add the following entry to the `mcpServers` object:

```json
{
  "mcpServers": {
    "solidedge": {
      "command": "C:/Users/YOUR_NAME/.local/bin/uv.exe",
      "args": [
        "--directory",
        "C:/Users/YOUR_NAME/GitHub/SolidEdge-MCP",
        "run",
        "solidedge-mcp"
      ],
      "env": {
        "SOLIDEDGE_MCP_LOG_LEVEL": "WARNING"
      }
    }
  }
}
```

Replace the example paths:

- Replace the `command` path with the full path to `uv.exe` from Step 2.
- Replace `YOUR_NAME` with your Windows username.
- Confirm that the project path points to the folder containing the MCP server project.

Use forward slashes (`/`) in the JSON paths.

**If you already have other MCP servers configured:** Do not replace the entire file. Add the `solidedge` entry inside the existing `mcpServers` object, adding a comma between entries where required.

Save the file. Check that every opening brace has a matching closing brace, quotation marks are paired and commas are in the correct places.

## 5. Restart Claude Desktop

1. Save the configuration file.
2. Fully quit Claude Desktop. Closing its window may leave it running in the system tray.
3. Find the Claude icon in the Windows system tray, right-click it and choose **Quit**.
4. Open Claude Desktop again.
5. Return to its local MCP server settings.
6. Check that `solidedge` appears and is running.

A full restart is important because Claude must reload the configuration and start the local server.

## 6. Test the connection

1. Open Solid Edge manually.
2. Open a new chat in Claude Desktop.
3. Ask Claude:

```text
Connect to the existing Solid Edge instance without starting another one.
Report the Solid Edge version and build. Do not modify any documents.
```

4. When Claude asks permission to use an MCP tool, choose **Allow once** while learning.
5. Confirm that Claude reports a successful connection.
6. In Solid Edge, open **Help → About** and check the version yourself.

The reference environment connected to Solid Edge 2026, build 226.00.08.04.

## 7. Try a few safe operations

After the read-only connection test succeeds, try these prompts one at a time:

1. Run a diagnostic on the API connection.
2. Create one blank part, but do not save it.
3. Sketch a simple rectangle and extrude it.
4. Ask for the part's mass properties.

Check Solid Edge after every CAD operation. A successful tool response does not automatically prove that the resulting geometry is correct.

## 8. Troubleshooting

| Problem | What to check |
|---|---|
| Claude has no MCP servers page | Update Claude Desktop and check that your plan and organisation settings allow MCP servers. |
| Server is not listed | Save the configuration, fully quit Claude Desktop from the system tray and reopen it. |
| Server fails to start | Run the manual test in Step 9 and read the error message. |
| `uv not found` | Use the full path to `uv.exe` as the `command` value. |
| Config file has no effect | Check the file name, JSON syntax and the `mcpServers` / `solidedge` structure. Restart Claude fully. |
| Solid Edge flashes in the taskbar | The connection may have brought Solid Edge to the foreground. Click its taskbar icon. |
| COM or connection errors | Open Solid Edge manually, confirm it is licensed and retry. |

## 9. Test the server manually if it will not start

Open PowerShell and run:

```powershell
uv --directory "$env:USERPROFILE\GitHub\SolidEdge-MCP" run solidedge-mcp
```

A FastMCP startup banner followed by a process that remains running and waits for input indicates that the server started. Press **Ctrl+C** to stop it.

If the command fails, keep the complete error message. Check that the repository folder exists and that `uv sync --all-extras` completed successfully.

For more detailed server errors, the supplied setup reference recommends setting `SOLIDEDGE_MCP_DEBUG` to `1`.

## 10. Good practices

- Keep tool approvals enabled while learning. Allow actions once so you can review what Claude is doing.
- The server uses **metres for lengths** and **degrees for angles**. State units clearly in your prompts.
- Keep test CAD files in a separate folder, such as `GitHub\SE_MCP_Tests`.
- Verify every model change in Solid Edge.
- Start with simple parts before trying assemblies or sheet metal.
- Keep company CAD files and data within systems approved by your organisation.

## References

- [Solid Edge MCP server](https://github.com/tylerwagler/SolidEdge-MCP)
- [Claude Desktop](https://claude.ai/download)
- [Common environment setup](Claude_Setup.md)

# Solid Edge MCP — ChatGPT Desktop Setup (Windows)

This guide explains how to connect the local Solid Edge MCP server to the **ChatGPT desktop app for Windows**.

The ChatGPT desktop app starts the MCP server on your own PC through a local STDIO connection. You do not need a tunnel or a public web address.

> **Important:** This guide is for the ChatGPT desktop app, not the ChatGPT website. The supplied setup reference states that the website connects only to servers available over the internet and cannot start this local server on your PC.

## 1. Requirements

Make sure you have:

- A Windows 11 PC.
- Siemens Solid Edge installed, licensed and opened at least once.
- Python 3.11 or newer.
- Git.
- uv.
- The ChatGPT desktop app for Windows (the version with Chat, Work and Codex).
- A ChatGPT plan that includes MCP servers in the desktop app.
- Permission from your organisation to use the app and local MCP servers, if applicable.

You must also have the Solid Edge MCP repository downloaded and its dependencies installed. If you have not done this yet, follow Sections 1–5 of the [Claude Desktop setup guide](Claude_Setup.md) for the common Windows, Python, Git, uv and repository preparation steps. You do not need to configure Claude itself.

## 2. Download and prepare the MCP server

If you have already cloned the repository and successfully run `uv sync --all-extras`, skip to Step 3.

Open PowerShell and run:

```powershell
mkdir $env:USERPROFILE\GitHub
cd $env:USERPROFILE\GitHub
git clone https://github.com/tylerwagler/SolidEdge-MCP
cd SolidEdge-MCP
uv sync --all-extras
```

This downloads the server and installs its Python dependencies. If the folder already exists, do not clone it again; navigate into the existing folder and run `uv sync --all-extras` if needed.

## 3. Test the server manually

In PowerShell, run:

```powershell
where.exe uv
uv --directory "$env:USERPROFILE\GitHub\SolidEdge-MCP" run solidedge-mcp
```

The first command displays the location of `uv.exe`. Keep that path in case the ChatGPT app cannot find uv by its short command name.

The second command starts the server. A FastMCP startup banner followed by a process that remains running and waits for input indicates that it started. Press **Ctrl+C** to stop it before continuing.

A message saying that a newer version is available is not necessarily an error.

## 4. Add the server in ChatGPT Desktop

1. Open the ChatGPT desktop app.
2. Open **Settings**.
3. Select **MCP servers**.
4. Select **Add server**.
5. Enter the following values:

| Field | Value |
|---|---|
| Name | `solidedge` |
| Type | `STDIO` |
| Command | `uv` |
| Argument 1 | `--directory` |
| Argument 2 | `C:/Users/YOUR_NAME/GitHub/SolidEdge-MCP` |
| Argument 3 | `run` |
| Argument 4 | `solidedge-mcp` |

Replace `YOUR_NAME` with your Windows username.

**Important when entering arguments:**
- Enter each argument as its own separate item. Do not paste all four arguments into one field.
- Use forward slashes (`/`) in the folder path.
- The folder path must point to the local `SolidEdge-MCP` repository.
- If ChatGPT cannot find `uv`, change the Command field from `uv` to the full path to `uv.exe` that you found in Step 3. For example: `C:/Users/YOUR_NAME/.local/bin/uv.exe`.

6. Save the server.
7. If the app offers a **Restart** option, select it.

The available settings or labels may differ by ChatGPT desktop app version and account access.

## 5. Alternative: configure the MCP server using config.toml

Use this method if you prefer editing the configuration file instead of using the Add server form. Do not configure the same server twice unless you understand how the app handles duplicate entries.

The supplied reference identifies the configuration file as:

```text
%USERPROFILE%\.codex\config.toml
```

Create the file if it does not exist. Add:

```toml
[mcp_servers.solidedge]
command = "uv"
args = ["--directory", "C:/Users/YOUR_NAME/GitHub/SolidEdge-MCP", "run", "solidedge-mcp"]
```

Replace `YOUR_NAME` with your Windows username.

If the file already contains other server entries, keep them and add this block below them. If ChatGPT cannot find uv, use the full path to `uv.exe` as the `command` value.

Save the file, then fully quit and reopen the ChatGPT desktop app so it can reload the configuration.

## 6. Check the connection

1. Open a new chat in the ChatGPT desktop app.
2. Type:

```text
/mcp
```

3. Press Enter.
4. Check that `solidedge` appears as connected and that its tools are listed.

If the server does not appear, return to Step 4 or Step 5 and check the command, arguments and paths.

## 7. Run your first safe test

Start with a read-only request. Ask ChatGPT:

```text
Connect to Solid Edge without changing any documents.
Report the Solid Edge version and build.
```

The app may ask permission before running an MCP tool. Choose **Allow once** while learning.

Verify the reported version yourself in Solid Edge using **Help → About**.

After that succeeds, try the following prompts one at a time:

1. Run a diagnostic on the API connection.
2. Create one blank part, but do not save it.
3. Sketch a simple rectangle and extrude it.
4. Ask for the mass properties.

After every CAD action, inspect Solid Edge to confirm that the model changed as expected.

## 8. Troubleshooting

| Problem | What to try |
|---|---|
| No MCP servers page in Settings | Update the ChatGPT desktop app. Check that your plan and organisation allow MCP servers. The website does not provide this local-server setup page. |
| Server is not listed by `/mcp` | Save the server, select Restart if offered, or fully quit and reopen the desktop app. |
| Server fails to start | Run the manual server command from Step 3 in PowerShell and read the error. |
| `uv not found` | Use the full path to `uv.exe` as the Command value. |
| Config file has no effect | Confirm the file is named `config.toml`, the section is `[mcp_servers.solidedge]`, and the TOML quotation marks are straight quotes. Restart the app. |
| Solid Edge only flashes in the taskbar | The connection may have succeeded. Click Solid Edge in the taskbar. |
| COM or connection errors | Open Solid Edge manually, make sure it is licensed, and retry. |
| Need more detailed errors | Set the environment variable `SOLIDEDGE_MCP_DEBUG` to `1`, as described in the supplied setup reference. |

Keep the exact error message if something fails. It will make troubleshooting much easier.

## 9. Good practices

- Keep tool approvals enabled while learning.
- The server uses **metres for lengths** and **degrees for angles**. State units clearly in your prompts.
- Save test CAD files in a separate folder, such as `GitHub\SE_MCP_Tests`.
- Verify every CAD change in Solid Edge.
- Start with simple parts before assemblies and sheet metal.
- Keep company CAD files and data within systems approved by your organisation.

## References

- [Solid Edge MCP server](https://github.com/tylerwagler/SolidEdge-MCP)
- [ChatGPT desktop app](https://chatgpt.com/)
- [OpenAI MCP documentation referenced in the supplied guide](https://learn.chatgpt.com/docs/extend/mcp)
- [Common environment setup](Claude_Setup.md)

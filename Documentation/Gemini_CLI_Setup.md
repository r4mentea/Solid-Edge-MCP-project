# Solid Edge MCP — Gemini CLI Setup (Windows)

This guide explains how to connect the local Solid Edge MCP server to **Gemini CLI**, Google's terminal-based AI tool.

Gemini CLI runs in PowerShell and can start the Solid Edge MCP server locally on your Windows PC. The Gemini website and mobile app are not the same as Gemini CLI and cannot start this local server on your computer.

## 1. Requirements

Make sure you have:

- A Windows 11 PC.
- Siemens Solid Edge installed, licensed and opened at least once.
- Python 3.11 or newer.
- Git.
- uv.
- Node.js (a recent LTS version), required to install Gemini CLI.
- A Google account.
- Permission from your organisation to use Gemini CLI and local MCP servers, if applicable.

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
uv --directory "$env:USERPROFILE\GitHub\SolidEdge-MCP" run solidedge-mcp
```

A FastMCP startup banner followed by a process that remains running and waits for input indicates that the server started. Press **Ctrl+C** to stop it before continuing.

A message saying that a newer version is available is not necessarily an error.

## 4. Install Gemini CLI

Gemini CLI requires Node.js and npm.

1. Install a recent LTS version of Node.js from the official website: https://nodejs.org/
2. Open a new PowerShell window.
3. Check that Node.js and npm are available:

```powershell
node --version
npm --version
```

4. Install Gemini CLI:

```powershell
npm install -g @google/gemini-cli
```

5. Start Gemini CLI:

```powershell
gemini
```

6. Follow the on-screen instructions to sign in with your Google account.
7. Once you have signed in, exit Gemini CLI. You will start it again after configuring the MCP server.

If the installation command has changed, refer to the official [Gemini CLI project](https://github.com/google-gemini/gemini-cli) for the current instructions.

## 5. Configure the Solid Edge MCP server

Gemini CLI reads MCP server settings from a file named `settings.json`.

There are two possible configuration locations:

- **All projects (recommended for this setup):** `%USERPROFILE%\.gemini\settings.json`
- **One project only:** `.gemini\settings.json` inside that project's folder.

For this guide, use the all-projects location so that Gemini CLI can access the Solid Edge server from any working directory.

### 5.1 Open or create settings.json

1. Open File Explorer.
2. In the address bar, enter:

```text
%USERPROFILE%\.gemini
```

3. If the `.gemini` folder does not exist, create it.
4. Inside that folder, create a file named `settings.json` if it does not already exist.
5. Open `settings.json` in Notepad or VS Code.

Make sure Windows has not accidentally named it `settings.json.txt`. In File Explorer, you can enable **View → Show → File name extensions** to check.

### 5.2 Add the MCP server configuration

Add this configuration:

```json
{
  "mcpServers": {
    "solidedge": {
      "command": "uv",
      "args": [
        "--directory",
        "C:/Users/YOUR_NAME/GitHub/SolidEdge-MCP",
        "run",
        "solidedge-mcp"
      ]
    }
  }
}
```

Replace `YOUR_NAME` with your Windows username.

**Important:**
- Use forward slashes (`/`) in the project path.
- Check that every opening brace has a matching closing brace.
- Make sure commas and quotation marks are correct. One JSON syntax error can stop the settings file from loading.
- If the file already contains other settings, keep them. Add `mcpServers` alongside the existing settings rather than replacing the entire file.
- If Gemini CLI cannot find `uv`, run `where.exe uv` in PowerShell and use the full path to `uv.exe` as the `command` value. For example: `C:/Users/YOUR_NAME/.local/bin/uv.exe`.

Save the file when you are finished.

## 6. Start Gemini CLI and check the connection

1. Open a new PowerShell window.
2. Start Gemini CLI:

```powershell
gemini
```

3. At the Gemini CLI prompt, enter:

```text
/mcp
```

4. Press Enter.
5. Check that `solidedge` appears and that its tools are listed.

If the server is missing, check the settings file location, JSON syntax and command paths. Close the terminal, open a new one and start Gemini CLI again.

## 7. Run your first safe test

Start with a read-only request. Ask Gemini:

```text
Connect to Solid Edge without changing any documents.
Report the Solid Edge version and build.
```

Gemini CLI asks for permission before running a tool. Choose **Allow once** while learning.

Verify the reported version yourself in Solid Edge using **Help → About**.

After that succeeds, try these prompts one at a time:

1. Run a diagnostic on the API connection.
2. Create one blank part, but do not save it.
3. Sketch a simple rectangle and extrude it.
4. Ask for the mass properties.

After every CAD action, inspect Solid Edge to confirm that the model changed as expected.

## 8. Troubleshooting

| Problem | What to try |
|---|---|
| `/mcp` shows no servers | Check the settings file location and JSON syntax. Close the terminal, open a new one and start Gemini CLI again. |
| Server fails to start | Run the manual server command from Step 3 and read the error. |
| `uv not found` | Use the full path to `uv.exe` in the settings file. |
| Solid Edge only flashes in the taskbar | The connection may have succeeded. Click Solid Edge in the taskbar. |
| COM or connection errors | Open Solid Edge manually, make sure it is licensed, and retry. |
| Need more detailed errors | Set the environment variable `SOLIDEDGE_MCP_DEBUG` to `1`, as described in the supplied setup reference. |

Keep the exact error message if something fails.

## 9. Good practices

- Keep tool approvals enabled while learning.
- The server uses **metres for lengths** and **degrees for angles**. State units clearly in your prompts.
- Save test CAD files in a separate folder, such as `GitHub\SE_MCP_Tests`.
- Verify every CAD change in Solid Edge.
- Start with simple parts before assemblies and sheet metal.
- Keep company CAD files and data within systems approved by your organisation.

## References

- [Gemini CLI documentation and source](https://github.com/google-gemini/gemini-cli)
- [Node.js](https://nodejs.org/)
- [Solid Edge MCP server](https://github.com/tylerwagler/SolidEdge-MCP)
- [Common environment setup](Claude_Setup.md)

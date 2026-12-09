# Solid Edge MCP Setup Guide (Windows)

This guide walks a beginner through setting up the local Solid Edge MCP server on Windows, from installing the required software to checking that an LLM can connect to Solid Edge.

The steps are based on a working setup using Windows 11, Solid Edge 2026 and Claude Desktop. Your software versions or installation paths may differ. Where a step depends on your computer, use the path shown on your own machine rather than copying an example path blindly.

> **Important:** This guide sets up the existing upstream MCP server. It does not require you to edit the server's source code.

## 1. Understand what you are setting up

MCP (Model Context Protocol) allows an LLM application to communicate with an external tool. In this project, the LLM sends a request to the local Solid Edge MCP server, and the server communicates with Solid Edge through Windows COM automation.

```text
Claude Desktop (LLM application)
          |
          | MCP over local STDIO
          v
Solid Edge MCP server (Python)
          |
          | Windows COM automation
          v
Siemens Solid Edge
```

The MCP server runs on your own Windows computer. Solid Edge must be installed on that computer, and you should have permission to create or edit CAD files.

## 2. Check the requirements

Before starting, make sure you have:

- A Windows 10 or Windows 11 computer.
- Siemens Solid Edge installed and working.
- Permission to create and save a test part in Solid Edge.
- Internet access to download the required software and clone the GitHub repository.
- An LLM desktop application that supports local MCP servers. The steps below use Claude Desktop.

This setup was tested with the following versions:

| Software | Tested version |
|---|---|
| Windows | Windows 11 |
| Solid Edge | 2026 (build 226.00.08.04) |
| Python | 3.11.9 |
| Git | 2.56.1.windows.1 |
| VS Code | 1.147.0 |
| uv | 0.13.10 |
| Claude Desktop | 6.28899.6 |

Different versions may work, but the versions above are the known reference environment for this guide.

## 3. Install the required software

Install the following programs. If your company manages software installation, follow its IT approval process. You may need an administrator or IT team to install some applications.

### 3.1 Install Python 3.11

1. Open the official Python downloads page: https://www.python.org/downloads/
2. Download a Python 3.11 Windows installer.
3. Run the installer.
4. If the installer shows the option **Add python.exe to PATH**, select it.
5. Complete the installation.

Open **PowerShell**:
- Press the Windows key.
- Type `PowerShell`.
- Open Windows PowerShell or Terminal with a PowerShell tab.

Enter:

```powershell
py -3.11 --version
```

You should see Python 3.11 followed by a version number, for example:

```text
Python 3.11.9
```

If Windows says that `py` is not recognised, Python may not have installed correctly or the Python launcher may be unavailable. Reopen the installer, check the installation options, or ask your IT team for help.

### 3.2 Install Git

Git is used to download the MCP project from GitHub.

1. Open https://git-scm.com/downloads/win
2. Download and run the Windows installer.
3. The default installation options are suitable for this guide unless your IT team specifies otherwise.
4. Finish the installation.

Close and reopen PowerShell, then enter:

```powershell
git --version
```

You should see a Git version, for example:

```text
git version 2.56.1.windows.1
```

### 3.3 Install Visual Studio Code

VS Code is the editor used to view the project files and its configuration.

1. Open https://code.visualstudio.com/
2. Download the Windows installer.
3. Run the installer and complete the setup.
4. Open Visual Studio Code once installation is complete.

Check that it opens normally. You do not need to use the `code` command in PowerShell for the steps in this guide. If PowerShell says `code` is not recognised, open VS Code from the Windows Start menu instead.

### 3.4 Install uv

uv is a Python project and package manager. The MCP project uses it to create the virtual environment and install the dependencies listed by the project.

Open the official uv installation instructions: https://docs.astral.sh/uv/getting-started/installation/

For a personal Windows installation, the PowerShell installer is:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

If your organisation blocks this installation method, do not bypass company security controls. Ask IT for an approved installation method.

Close and reopen PowerShell, then check:

```powershell
uv --version
```

You should see a uv version, for example:

```text
uv 0.13.10
```

If the command is not recognised, reopen PowerShell first. If it still fails, check the installation instructions and confirm that uv's installation directory is included in your PATH.

## 4. Download the Solid Edge MCP project

The MCP server used in this evaluation is maintained in a separate upstream repository:

https://github.com/tylerwagler/SolidEdge-MCP

You will download a local copy of this repository. This does not modify the original GitHub repository.

### 4.1 Create a folder for GitHub projects

In PowerShell, enter:

```powershell
New-Item -ItemType Directory -Force "$HOME\GitHub"
cd "$HOME\GitHub"
```

This creates a folder called `GitHub` inside your Windows user folder.

For example, the folder may be:

```text
C:\Users\YourWindowsUsername\GitHub
```

### 4.2 Clone the repository

Make sure PowerShell is currently inside the GitHub folder. Enter:

```powershell
git clone https://github.com/tylerwagler/SolidEdge-MCP.git
```

Git will download the project. When it finishes, enter:

```powershell
cd "$HOME\GitHub\SolidEdge-MCP"
```

You are now inside the local MCP project folder.

### 4.3 Open the project in VS Code

1. Open Visual Studio Code.
2. Select **File → Open Folder**.
3. Navigate to your Windows user folder, then `GitHub`, then `SolidEdge-MCP`.
4. Select the `SolidEdge-MCP` folder and open it.
5. If VS Code asks whether you trust the folder, only select the trust option if you have obtained the repository from the expected source and are comfortable running its code.

You should now see the project's files in the Explorer panel on the left.

## 5. Set up the Python environment

A virtual environment keeps this project's Python packages separate from other Python projects on your computer.

### 5.1 Open a terminal in the project folder

In VS Code:
1. Select **Terminal → New Terminal**.
2. Check that the terminal is using PowerShell.
3. Check that the current folder ends in `SolidEdge-MCP`.

If it does not, enter:

```powershell
cd "$HOME\GitHub\SolidEdge-MCP"
```

### 5.2 Install the project dependencies

Enter:

```powershell
uv sync --all-extras
```

What this does:
- Reads the project's dependency and configuration files.
- Creates a local virtual environment (normally in a folder named `.venv`).
- Installs the Python packages required by the project, including its optional extras.

Wait for the command to finish. The first installation may take a little time because packages need to be downloaded.

Do not manually create a `.venv` folder first. Let uv manage it.

### 5.3 Check that the environment works

Enter:

```powershell
uv run python --version
```

This runs Python through the project's uv-managed environment. Confirm that it reports Python 3.11.

You can also check that the project's tests are discoverable:

```powershell
uv run pytest --collect-only -q
```

This command only checks test discovery. It does **not** execute the tests or prove that Solid Edge automation works.

If `uv sync` fails, read the first error message carefully. Check your internet connection, Python installation and whether your organisation blocks package downloads before trying again.

## 6. Connect the server to Claude Desktop

Claude Desktop needs to know how to start the local MCP server. This is configured in a file named `claude_desktop_config.json`.

### 6.1 Find the full path to uv.exe

In PowerShell, enter:

```powershell
where.exe uv
```

PowerShell should display one or more paths. Find the path to `uv.exe` and copy it. For example:

```text
C:\Users\YourWindowsUsername\.local\bin\uv.exe
```

Your actual path may be different. Use the path returned by your own computer.

### 6.2 Open Claude Desktop's MCP configuration

1. Open Claude Desktop.
2. Open **Settings**.
3. Navigate to the desktop app / developer settings where local MCP servers are configured.
4. Open **Edit Config** for the local MCP server configuration.
5. Open `claude_desktop_config.json` in a text editor.

The exact menu wording can vary between Claude Desktop versions. If Edit Config opens a folder, locate and open `claude_desktop_config.json` in that folder.

### 6.3 Add the Solid Edge server configuration

Add the following server entry to the existing `mcpServers` object:

```json
{
  "mcpServers": {
    "solidedge": {
      "command": "C:/Users/<username>/.local/bin/uv.exe",
      "args": [
        "--directory",
        "C:/Users/<username>/GitHub/SolidEdge-MCP",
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

**You must replace the example paths:**
- Replace the `command` value with the full path to `uv.exe` that you found in Step 6.1.
- Replace the Windows username in the project path with your own username.
- Check that the project path points to the folder containing the MCP project's files.

Use forward slashes (`/`) in the JSON paths, as shown in the example.

If your configuration file already contains other MCP servers, do not delete them. Add the `solidedge` entry inside the existing `mcpServers` object, separated from other entries by a comma.

Save the file. Make sure the JSON syntax is valid: quotation marks must be paired, and entries must be separated by commas.

## 7. Restart Claude Desktop and check the connection

1. Save the configuration file.
2. Fully quit Claude Desktop. Closing only the window may leave it running in the system tray.
3. Find the Claude icon in the Windows system tray, right-click it and choose **Quit** if it is still running.
4. Start Claude Desktop again.
5. Open its local MCP server settings.
6. Check that `solidedge` appears and is running.

A full quit and restart is important because Claude Desktop needs to reload the configuration and launch the server.

In the tested environment, the configuration was saved under a folder in `%LOCALAPPDATA%\Claude-Data\`. The exact location can differ between installations.

## 8. Test the connection with Solid Edge

Before testing, make sure Solid Edge is installed and can open normally.

1. Start Solid Edge manually.
2. Open Claude Desktop and check that the `solidedge` MCP server is running.
3. Ask Claude to connect to the existing Solid Edge instance using the server's connection tool.
4. Use the connection action `connect` and set `start_if_needed` to `false` for this check.
5. Confirm that the connection succeeds and reports the Solid Edge version/build.

The reference environment connected to Solid Edge 2026, build 226.00.08.04.

A successful connection confirms that the LLM can reach the server and that the server can connect to Solid Edge. It does not mean every modelling operation is supported or guaranteed to work. Always inspect the actual CAD result in Solid Edge.

## 9. Common setup problems

| Problem | What to check |
|---|---|
| `py` is not recognised | Check that Python 3.11 and the Python launcher are installed. Reopen PowerShell. |
| `git` is not recognised | Check the Git installation, then close and reopen PowerShell. |
| `uv` is not recognised | Reopen PowerShell and check uv's installation directory and PATH. |
| `code` is not recognised | Open VS Code from the Windows Start menu. The `code` command is not required for this guide. |
| `uv sync --all-extras` fails | Check Python, internet access and whether package downloads are restricted by your organisation. |
| Claude does not show the server | Check the JSON syntax, the uv.exe path and the project folder path. Fully quit Claude Desktop from the system tray and restart it. |
| Server starts but cannot connect to Solid Edge | Open Solid Edge manually and try connecting to the existing instance. Check that Solid Edge is installed correctly. |
| Software download or installation is blocked | Follow your organisation's IT and cybersecurity approval process. Do not bypass company restrictions. |

## 10. Keep your files organised

Keep the upstream MCP server separate from your own test files. In the reference setup:

```text
C:\Users\YourWindowsUsername\GitHub\
    ├── SolidEdge-MCP\
    │     └── Upstream MCP server clone
    │
    └── SE_MCP_Tests\
          └── Your test CAD files
```

This keeps test parts and drafts outside the upstream server folder and helps avoid accidentally changing the server project.

Only use CAD files and company data in systems approved by your organisation.

## 11. Reference environment and project links

- Upstream MCP server: https://github.com/tylerwagler/SolidEdge-MCP
- Python: https://www.python.org/downloads/
- Git: https://git-scm.com/downloads/win
- Visual Studio Code: https://code.visualstudio.com/
- uv installation: https://docs.astral.sh/uv/getting-started/installation/

**Known working reference:** Windows 11, Solid Edge 2026 (226.00.08.04), Python 3.11.9, Git 2.56.1.windows.1, VS Code 1.147.0, uv 0.13.10 and Claude Desktop 6.28899.6.

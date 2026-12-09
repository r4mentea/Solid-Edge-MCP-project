# Solid Edge MCP Evaluation

This project tests how reliably the [SolidEdge-MCP server](https://github.com/tylerwagler/SolidEdge-MCP) can perform CAD work in Siemens Solid Edge.

## Getting started

Choose the setup guide for the AI application you want to use:

- **[Claude Desktop setup](Documentation/Claude_Setup.md)** — detailed Windows setup and connection instructions for Claude Desktop.
- **[ChatGPT Desktop setup](Documentation/ChatGPT_Desktop_Setup.md)** — connect the local MCP server through ChatGPT's desktop app.
- **[Gemini CLI setup](Documentation/Gemini_CLI_Setup.md)** — connect the local MCP server through Google's terminal-based Gemini CLI.

The Claude guide also explains the common Windows, Python, Git, uv and repository preparation steps used by the other guides.

- [MCP architecture](Documentation/MCP_Architecture.md) — short overview of how the connection works.

## Current status
- 27 tests: **21 PASS, 2 FAIL, 2 BLOCKED, 2 INCONCLUSIVE**
- 8 errors: **7 Low, 1 High**.
- Modelling results were checked against exact geometry (volume, bounding box and face counts), not just tool responses.
- 2 confirmed high-priority design-work gaps: reference component colour cannot be read; tested draft data is insufficient to create a 3D part.
- No Critical (P0) design-work flaw confirmed.

## Main findings
- [High-priority design-work flaws](FLAWS_AND_MCP_LIMITATIONS.md)
- [Test results](Testing/Test_Results.md)
- [Errors](Testing/Error_Log.md)
- [Improvement suggestions](Testing/Suggestions.md)

## Project files
- `Testing/` — test plan, results, errors and suggestions.
- `Documentation/` — platform setup guides, architecture and known limitations.
- `Future_Development/` — future proposals.

The evaluation records evidence, not assumptions. A successful tool response does not prove the CAD model is correct; verify the result in Solid Edge.

The upstream server repository is separate. Do not modify it without explicit approval.

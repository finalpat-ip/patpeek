# PatPeek plugin

PatPeek: worldwide patent search, monitoring and intelligence. It searches patent and design publications from 100+ patent offices, watches applicants, technologies and classes for new publications, owner changes and challenges, and returns legal status, citations, official renewal fees, and claims and descriptions where available. It gives facts and links, not legal advice. This repository holds only manifests. They all point at the remote MCP server `https://patpeek.com/mcp`. You sign in with your email and a 6-digit code. There is no API key.

| Agent | Install |
| --- | --- |
| Claude Code | `claude plugin marketplace add finalpat-ip/patpeek`, then `claude plugin install patpeek@patpeek` |
| Gemini CLI | `gemini extensions install https://github.com/finalpat-ip/patpeek` |
| Codex, Kiro and other Agent Plugins clients | `plugin.json` and `mcp.json` |
| Cursor (Grok Build) | `.cursor-plugin/plugin.json` and `mcp.json` |
| MCP Registry | `server.json` (name `com.patpeek/patpeek`) |

Other agents: https://patpeek.com/connect.html

PatPeek gives facts and links, not legal advice. Privacy: https://patpeek.com/privacy.html · Terms: https://patpeek.com/terms.html · Support: info@finalpat.com

A service of FINALPAT IP Limited.

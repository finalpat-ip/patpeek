# PatPeek plugin

PatPeek searches patent publications from 100+ patent offices and watches applicants, technologies and classes for new ones. This repository holds only manifests. They all point at the remote MCP server `https://patpeek.com/mcp`. You sign in with your email and a 6-digit code. There is no API key.

| Agent | Install |
| --- | --- |
| Claude Code | `claude plugin marketplace add finalpat/patpeek-plugin`, then `claude plugin install patpeek@patpeek` |
| Gemini CLI | `gemini extensions install https://github.com/finalpat/patpeek-plugin` |
| Codex, Kiro and other Agent Plugins clients | `plugin.json` and `mcp.json` |
| Cursor (Grok Build) | `.cursor-plugin/plugin.json` and `mcp.json` |
| MCP Registry | `server.json` (name `com.patpeek/patpeek`) |

Other agents: https://patpeek.com/connect.html

PatPeek gives facts and links, not legal advice. Privacy: https://patpeek.com/privacy.html · Terms: https://patpeek.com/terms.html · Support: info@finalpat.com

A service of FINALPAT IP Limited.

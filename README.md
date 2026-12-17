<img src="logo.png" width="88" alt="Pulsix Sequence">

# Pulsix Sequence MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zebrix-group-pulsix-sequence-mcp-11f2563d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zebrix-group-pulsix-sequence-mcp-11f2563d)

Pulsix Sequence connects facilities teams and building owners to equipment history, utility intervals, building documents and work proposals. Ask an assistant to find the maintenance record behind a claim, flag missing meter readings or prepare a draft for a human reviewer.

**Hosted service** — The production endpoint requires a Sequence account and authorization. This repository contains public setup instructions and discovery metadata for a hosted service. The implementation is private.

## Connect a remote MCP client

1. Use a Pulsix Sequence account with access to a building. A building administrator controls membership.
2. Add a remote **Streamable HTTP** connector at `https://mcp.pulsixsequence.ai/mcp` in a client that supports OAuth with PKCE and dynamic client registration.
3. Sign in on the Sequence authorization page with your email verification code. Review the client and authorize the connection. Never paste a code, token or password into chat.
4. Ask “Which buildings can I access?” and select a building before requesting records.

### Choose a tool list

| Connection | Tools | What the assistant sees |
| --- | ---: | --- |
| `/mcp` | 6 | Four core lookups, `find_workflow` for discovery and `run_workflow` for execution |
| `/mcp?toolsets=all` | 27 | The [full catalog](tools.json), including both workflow helpers |
| `/mcp?toolsets=direct` | 25 | Each operation has its own input schema. Both workflow helpers are unavailable. |

Use these paths on `https://mcp.pulsixsequence.ai`. Clients that support custom headers can also request the full catalog with `X-Pulsix-Toolsets: all` on `/mcp`. The same building permissions apply to every connection.

The four write operations create or revise a draft, stage text or refresh document intake. Confirm changes with the user before calling them directly or through `run_workflow`. Check the current state before retrying.

## Questions to try

- “Which air handlers have maintenance records? Show the most recent service on the one I select.”
- “Find the commissioning report for this chiller. Cite the passages that support your answer.”
- “Compare daily electricity use for the last week. Flag missing and estimated intervals separately.”
- “Compare the modeled scenarios and identify which figures come from simulation.”
- “Show me a proposed maintenance scope. Ask before saving a draft.”

## Access and limits

The 22 read tools, four draft or intake tools and one dispatcher respect Sequence roles. Evidence and utility data depend on connected sources. Treat missing readings as unavailable. Keep simulations separate from measurements. The connector cannot operate equipment, approve spending, dispatch contractors, accept documents or issue evidence packs.

Disconnect in the client and [revoke the grant](https://mcp.pulsixsequence.ai/oauth/grants) to stop future access. Contact [Zebrix Group Inc.](mailto:info@pulsixai.io) for support without including private records or credentials.

[Privacy](https://pulsixsequence.ai/privacy) · [Terms](https://pulsixsequence.ai/terms) · [Support](https://pulsixsequence.ai/support)

[Setup guide](https://pulsixsequence.ai/mcp) · [Registry metadata](server.json) · [Server card](https://mcp.pulsixsequence.ai/.well-known/mcp/server-card.json)

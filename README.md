<img src="logo.png" width="88" alt="Pulsix Sequence">

# Pulsix Sequence MCP

Pulsix Sequence connects facilities teams and building owners to equipment history, utility intervals, building documents and work proposals. Ask an assistant to find the maintenance record behind a claim, flag missing meter readings or prepare a draft for a human reviewer.

**Hosted service** — The production endpoint requires a Sequence account and authorization. This repository contains public setup instructions and discovery metadata for a hosted service. The implementation is private.

## Connect a remote MCP client

1. Use a Pulsix Sequence account with access to a building. A building administrator controls membership.
2. Add a remote **Streamable HTTP** connector at `https://mcp.pulsixsequence.ai/mcp` in a client that supports OAuth with PKCE and dynamic client registration.
3. Sign in on the Sequence authorization page with your email verification code. Review the client and authorize the connection. Never paste a code, token or password into chat.
4. Ask “Which buildings can I access?” and select a building before requesting records.

Six tools load by default. Start with `find_workflow` to search the [27 workflows](tools.json). Use `run_workflow` to invoke the selected operation. This dispatcher can make changes. Confirm draft and intake changes with the user before invoking them and check existing state before retrying. Clients supporting the `X-Pulsix-Toolsets` header can set its value to `all` to list every tool.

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

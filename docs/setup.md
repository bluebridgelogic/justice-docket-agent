# Set up Justice Docket

The current setup instructions are at **[nvjusticedocket.com/setup.md](https://nvjusticedocket.com/setup.md)**.
Read that guide and follow the section for the user's assistant and account.

The current MCP server is `https://app.nvjusticedocket.com/mcp`. Sign in through
Justice Docket. GitHub hosts the plugin source and release archives; research
requests go to Justice Docket, not the GitHub repository.

Use package **0.1.3 or later** from the [Justice Docket releases](https://github.com/bluebridgelogic/justice-docket-agent/releases/tag/v0.1.3).
The canonical guide includes Claude Team setup and steps for replacing an older
pilot connector. Never ask users to paste passwords or tokens into chat.

Before any retrieval, keep client information out of requests: use expert names,
public professional details and broad, anonymized topics. Do not send client or
patient names, identifying case details or confidential strategy in tool calls.
The canonical guide and installed research skill define this rule and examples.

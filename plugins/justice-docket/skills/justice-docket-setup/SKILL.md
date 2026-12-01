---
name: justice-docket-setup
description: Install, authorize, reconnect, or check the Justice Docket research plugin and hosted MCP connection in a supported AI client. Use for setup or missing Justice Docket tools.
---

Read the public [Justice Docket agent setup instructions](https://nvjusticedocket.com/setup.md) and follow the section for the user’s actual client and account.

Read the linked current official installation instructions before guiding the user through vendor controls. If useful screenshots are linked and image tools are available, inspect them; use the textual instructions and captions when images are unavailable. Distinguish ChatGPT and Claude chat surfaces from Codex and Claude Code. Do not assume a CLI installation proves a chat connection or that an account has workspace-admin controls.

Use **Justice Docket** as the service name and direct sign-in to `https://app.nvjusticedocket.com`. The GitHub organization in the source URL is a publishing location, not the research service endpoint. If an older connector points to the retired pilot, follow the setup guide’s update steps.

The package source is [bluebridgelogic/justice-docket-agent](https://github.com/bluebridgelogic/justice-docket-agent). The hosted MCP endpoint is `https://app.nvjusticedocket.com/mcp`, with OAuth sign-in through Justice Docket. A public repository or installed skill alone does not establish an authenticated tool connection.

Guide the user through the client's supported install, sign-in, and consent flow. Keep credentials in that flow; never ask the user to paste a password, access token, or client secret into chat. If an account policy or admin approval blocks setup, identify the actual missing capability and leave it unresolved rather than substituting unauthenticated access.

After installation, follow any required new-chat/session step. Verify that `search_records` is available and offer a small user-approved read. Report skill availability, connection authorization, successful retrieval, and any missing client verification separately. A successful protocol check is not a completed real-client investigation.

Explain how to find the connection in Justice Docket and revoke its access. Previously disclosed material may remain in the external conversation after revocation. Resume research with the user's question only when the connection is active.

Before the first retrieval check, apply the research skill's confidentiality rule:
send only expert names, public professional details and broad, anonymized issues.
Never include client/patient names, identifying case details or confidential
strategy in tool arguments. Use returned opaque IDs for follow-up reads. Keep
this setup explanation brief; do not invent firm-specific disclosure rules or
promise automatic anonymization by the service.

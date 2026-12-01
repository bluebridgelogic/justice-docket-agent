# Releases and compatibility

Package version `0.1.4` targets Justice Docket tool contract `1.0.0` and the five
read-only tools named in [compatibility.json](../compatibility.json). Protocol
version negotiation belongs to the MCP server and client; the package never
stores an access token or client secret.

Maintain the two research/setup skills in `plugins/justice-docket/skills/`.
Both native client manifests reference that package. When changing a tool name,
schema, response meaning, or source-location contract, update compatibility
metadata and instructions together. A breaking server contract needs an explicit
compatibility decision rather than a silent skill update.

Before publication:

1. Run `npm run check`, skill frontmatter validation, and the native Claude
   manifest/marketplace validator. Record precisely which checks ran.
2. Run `npm run build`. Review each ZIP's file list and compare `SHA256SUMS`.
   The packager includes only runtime manifests and skills, not tests, private
   files, local output, or application source.
3. Commit the reviewed source, tag the package version, and attach the two ZIPs
   and checksums to that GitHub release. No vendor directory listing is implied.
4. Complete the [real-client checklist](verification.md), or visibly retain its
   pending status when the owner has deferred it.

To roll back package instructions, pin or republish the previous reviewed tag
using each client's supported update controls and start a fresh chat/session when
required. A GitHub rollback does not revoke issued grants, remove previously
disclosed conversations, restore application data, or roll back the server.
Use Justice Docket's connection controls for revocation. Keep the server compatible
with the package versions still in use until an intentional migration is ready.

The official portable MCP schema currently excludes extension fields inside its
remote-server entry, while OpenAI's guide documents additional OAuth extensions.
The portable `mcp.json` therefore uses the strict common schema and relies on the
protected server's OAuth discovery. OpenAI setup still selects OAuth explicitly.
The native Claude configuration uses its documented `http` transport spelling.

References checked November 14, 2026:
[portable plugin schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json),
[portable MCP schema](https://agent-plugins.org/schemas/1.0.0/mcp.schema.json),
[OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins),
[Claude manifest reference](https://code.claude.com/docs/en/plugins-reference).

## 0.1.2 — December 1, 2026

- Host the canonical setup guide at `https://nvjusticedocket.com/setup.md`; retain
  this repository’s setup file as a handoff for existing prompts.
- Move both connector manifests, setup links and compatibility metadata to
  `https://app.nvjusticedocket.com`.
- Present the package and marketplace as Justice Docket.
- Document Claude Team owner setup with automatic OAuth registration, the
  versioned Claude plugin upload, and replacement of retired pilot connections.
- Keep the five-tool contract at `1.0.0`; real-client verification remains separate.

The GitHub repository address is unchanged so existing setup prompts keep working.
Historical release tags remain available; install this version for the current service.

## 0.1.3 — December 1, 2026

- Tell the assistant to omit client/patient names, identifying case details,
  confidential text and strategy from outgoing requests; query expert names,
  public professional details and broad, anonymized topics instead.
- Use returned opaque IDs for follow-up reads and avoid combinations of facts
  that could identify a matter. Include concrete safe-query examples.
- Add synthetic review scenarios that inspect actual outgoing arguments, not
  only assurances in the assistant's final answer.
- This is assistant guidance, not automatic server-side anonymization; actual
  behavior in each connected assistant remains a real-client verification step.

## 0.1.4 — December 1, 2026

Keep setup focused on a fresh installation. Remove retired-host migration and
minimum-version instructions from the current guide and setup skill. The current
service, canonical public guide and confidentiality instructions are unchanged.

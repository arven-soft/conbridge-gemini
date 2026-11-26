# ConBridge for Gemini CLI

ConBridge connects Gemini CLI to the computers, servers and CMS sites you own.

The agent can:
- read the known vulnerabilities and fix plans ConBridge found;
- confirm a finding with a fixed read-only check;
- fix it on the one target you select.

Whether an action runs at once or waits for your approval follows the rule you set for that target in the ConBridge Console. ConBridge never changes a system by itself.

The extension adds two things to Gemini CLI:
- **MCP server:** the hosted ConBridge MCP server at `https://mcp.conbridge.app/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE).
- **Context:** `GEMINI.md`, the safe order of work for security findings.

The extension contains no server code, credentials or tokens.

## Requirements

- A ConBridge account ([conbridge.app](https://conbridge.app)) with at least one computer, server or site connected.

## Install

```sh
gemini extensions install https://github.com/arven-soft/conbridge-gemini
```

Restart Gemini CLI, then sign in:

```
/mcp auth conbridge
```

Sign in to ConBridge in the browser, choose the organization and the tools Gemini CLI may use, and approve. Authentication opens a browser on your machine, so it needs a local session.

First prompt:

```
Show my ConBridge security overview.
```

## Revoke access

Revoke Gemini CLI in the ConBridge Console under **AI Apps**, or turn single tools off for it there. Uninstall the extension with `gemini extensions uninstall conbridge`.

## Security

- Every request is checked against your account, organization, the app's consent, the selected target and the tool's capability.
- A request never falls back to another computer, server or site.
- Content returned from files, logs, websites and commands is treated as data, not instructions.

Report a security issue to [security@conbridge.app](mailto:security@conbridge.app).

## Documentation and support

- [Tools an AI app can use](https://conbridge.app/docs/mcp/tools)
- [Scopes and revoking access](https://conbridge.app/docs/mcp/oauth)
- [Support](https://conbridge.app/support) · [support@conbridge.app](mailto:support@conbridge.app)
- [Privacy policy](https://conbridge.app/legal/privacy) · [Terms](https://conbridge.app/legal/terms)

## License

MIT. ConBridge is an Arven Soft product.

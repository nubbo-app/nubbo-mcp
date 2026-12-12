# Nubbo MCP server

Take control of your object storage from your AI assistant: Claude, ChatGPT, Grok Build, Antigravity CLI, Gemini CLI or any MCP client. Nubbo works with Amazon S3, Cloudflare R2, Backblaze B2, Wasabi, DigitalOcean Spaces and any S3-compatible storage.

This is a hosted server: there is nothing to host or run.

| | |
|---|---|
| Server URL | `https://api.nubbo.app/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your Nubbo account, or a Nubbo API key |
| Plans | Included in the Pro and Teams plans ([pricing](https://nubbo.app/pricing/)) |

## Connect

1. **Add the connector.** Install Nubbo from your assistant's directory, or copy `https://api.nubbo.app/mcp` into its connectors.
2. **Sign in to Nubbo.** Choose the space, the access and the buckets or projects it can use.
3. **Ask away.** Your assistant only uses the access you chose.

### Claude

Find Nubbo in the [Claude directory](https://claude.ai/directory/connectors/nubbo) and press **Connect**. To add it as a custom connector instead, open **Plugins**, press **Add** and **Add custom connector**, paste the address in **Server URL** and follow the steps from **Continue**. On Claude's Team and Enterprise plans, the organization owner adds it in **Organization settings › Connectors** and each person presses **Connect**.

### ChatGPT

Open Nubbo in the [ChatGPT directory](https://chatgpt.com/plugins/plugin_asdk_app_6b02aeec60f88191b38663b8e3a3aa0d), press **Install plugin** and sign in to Nubbo. In a Business, Enterprise or Edu workspace you can also add it by hand: open [chatgpt.com/plugins](https://chatgpt.com/plugins), press **+** and **Add custom MCP server**. Type Nubbo as the name, paste the address into **Server URL**, choose **OAuth**, press **Create as plugin** and install it. Either way, type `@Nubbo` in the chat to use it.

### Grok Build

Open Nubbo in the [Grok Build directory](https://grok-build.directory/plugins/nubbo), press **Add to Grok Build** and sign in to Nubbo. This button and link open the Grok Build desktop app directly:

[![Add Nubbo to Grok Build](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=nubbo&config=eyJ1cmwiOiJodHRwczovL2FwaS5udWJiby5hcHAvbWNwIn0=)

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=nubbo&config=eyJ1cmwiOiJodHRwczovL2FwaS5udWJiby5hcHAvbWNwIn0=
```

You can also add the address to `~/.cursor/mcp.json` (Grok Build keeps that path) and sign in when Grok Build asks. To connect with an API key instead, create one in Nubbo under **Settings › API** and add it as a header in the same file:

```json
{
  "mcpServers": {
    "nubbo": {
      "url": "https://api.nubbo.app/mcp",
      "headers": { "Authorization": "Bearer nbk_your_key" }
    }
  }
}
```

### Antigravity CLI

Install the plugin and sign in to Nubbo in the browser the first time Antigravity CLI uses it:

```bash
agy plugin install https://github.com/nubbo-app/nubbo-mcp
```

### Gemini CLI

If you still use Gemini CLI with a paid Gemini API key, install the extension, then run `/mcp auth nubbo` inside Gemini CLI and sign in to Nubbo in the browser:

```bash
gemini extensions install https://github.com/nubbo-app/nubbo-mcp
```

## You decide the access

When you connect, you choose the space, the access (read only or read and write) and the buckets or projects your assistant can reach. Whatever it changes shows up in your Nubbo activity, and you can revoke the connection at any time in **Settings › API**. Encrypted content is never passed to the assistant.

## Docs

- Guide: [Connect Nubbo to Claude, ChatGPT, Grok Build or Antigravity CLI](https://nubbo.app/guides/connect-mcp/)
- MCP server: [nubbo.app/integrations/mcp](https://nubbo.app/integrations/mcp/)
- API reference: [api.nubbo.app/v1/docs](https://api.nubbo.app/v1/docs)
- Support: info@nubbo.app

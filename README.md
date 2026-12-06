# Shortlist SaaS MCP server

Describe what you need and get the SaaS products that fit, ranked by an AI fit score. Free, with no account and no API key.

- Server URL: `https://shortlistsaas.com/mcp`
- Transport: Streamable HTTP
- Authentication: none
- Official MCP Registry name: `com.shortlistsaas/shortlist`
- Docs: https://shortlistsaas.com/mcp-server?ref=shortlist-mcp

## What it does

Shortlist SaaS is a directory of SaaS products. Describe the job you need done in plain words, and Shortlist returns the products that fit, best first, each with a fit score from 0 to 100.

What you can do:

- Get a shortlist for a need, for example "a tool that transcribes my online meetings and writes the notes". Each product is scored against your need by TypeSafe's Jev model.
- Search the live listings in a category, or by the words of your need, with no new scoring.
- Open the full public listing of one product: name, website, logo, description and categories.
- See every category of the directory.

The listings come from the product owners. Each listing passes an automated check before it goes live, and a change to a description goes back for approval. The score is an automated opinion based on what the owner wrote, not advice. Check a product before you buy it.

Free to use. No account, no sign-in and no API key. All agents share a daily scoring limit, and the tools say so when it runs out.

## Tools

| Tool | What it does |
|---|---|
| `shortlist` | Scores listed products against a need using TypeSafe's Jev model, returns fit scores from 0 to 100, and puts the best matches first. |
| `search_listings` | Searches live listings by category or words in the need without new scoring. |
| `get_listing` | Returns a product's full public listing, including name, website, logo, description and categories. |
| `list_categories` | Lists available categories. |

## Connect

### Claude

Connectors Directory: https://claude.ai/directory/shortlist-saas

### Claude Code

```bash
claude mcp add --transport http shortlist-saas https://shortlistsaas.com/mcp
```

### Cursor

File: `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "shortlist-saas": {
      "url": "https://shortlistsaas.com/mcp"
    }
  }
}
```

### VS Code

File: `.vscode/mcp.json`

```json
{
  "servers": {
    "shortlist-saas": {
      "type": "http",
      "url": "https://shortlistsaas.com/mcp"
    }
  }
}
```

```bash
code --add-mcp '{"name":"shortlist-saas","type":"http","url":"https://shortlistsaas.com/mcp"}'
```

### Gemini CLI

```bash
gemini extensions install https://github.com/ByteFinch-Technologies/shortlist-mcp
```

```bash
gemini mcp add --transport http shortlist-saas https://shortlistsaas.com/mcp
```

### Other clients

Server URL: `https://shortlistsaas.com/mcp` (Streamable HTTP, no authentication)

```json
{
  "mcpServers": {
    "shortlist-saas": {
      "type": "http",
      "url": "https://shortlistsaas.com/mcp"
    }
  }
}
```

## Files

| File | For |
|---|---|
| `server.json` | Official MCP Registry entry |
| `gemini-extension.json` | Gemini CLI extension |
| `plugin.json`, `mcp.json` | Agent Plugins |
| `.mcp.json` | Claude Code and Open Plugins |
| `llms-install.md` | Cline |
| `assets/` | Logos |

## Privacy

Privacy: the search log keeps the text of each need with email addresses and phone numbers masked, and no account, IP address or session. Details: https://shortlistsaas.com/privacy

## Links

- Docs: https://shortlistsaas.com/mcp-server?ref=shortlist-mcp
- Privacy: https://shortlistsaas.com/privacy
- Terms: https://shortlistsaas.com/terms
- Support: hello@shortlistsaas.com

## License

[MIT](LICENSE)

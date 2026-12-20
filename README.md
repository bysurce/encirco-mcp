# Encirco MCP server

Register Nigerian companies and business names with the Corporate Affairs Commission (CAC) from Cursor, Claude, ChatGPT or any MCP client.

- **Server URL:** `https://encir.co/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration ("Sign in with Encirco"). No API key needed.
- **Docs:** https://encir.co/docs/mcp/

## Install

**Cursor:** add to `.cursor/mcp.json` (Cursor asks you to sign in with Encirco the first time):

```json
{
  "mcpServers": {
    "encirco": { "url": "https://encir.co/mcp" }
  }
}
```

**Claude Code:** `claude mcp add --transport http encirco https://encir.co/mcp`

**Claude:** find Encirco in the connector directory: https://claude.ai/directory/encirco

## What it can do

Check proposed names against CAC naming rules, start a company or business-name registration as a draft, add or invite directors and shareholders, upload signatures and passport photos, see what's missing, answer registry queries and track progress to the RC number and certificate.

Nothing is filed until you approve a summary. Payment always happens on encir.co, never through the MCP server. You can disconnect any time in Encirco under Settings → Connected apps.

## Who files

Registrations are filed with the Corporate Affairs Commission (CAC), Nigeria, by The Firm & Exists Partners, CAC-accredited agent no. 4858701, serving Nigeria. Encirco prepares each filing; the accredited agent submits it.

## Support

hello@encir.co · https://encir.co · Privacy: https://encir.co/privacy/ · Terms: https://encir.co/terms/

Encirco is owned by Surce Inc. This repository holds the plugin manifest only (MIT licence); the server runs at encir.co.

# Segel plugin marketplace

Installs the **Segel (سجل)** plugin in ChatGPT and Codex with its server already set up:
`https://segel-mcp.numo-express.com/mcp`, signed in with OAuth (scopes `ledger:read`, `ledger:write`).
Segel is a ledger of what your customers owe you and what you owe them, across currencies and gold.

## Install

**Codex CLI**

```bash
codex plugin marketplace add MohdFahd/segel-plugins
```

Then run `codex`, open `/plugins`, and enable **Segel**.

**ChatGPT desktop app**

Add this marketplace as above (or in the app's plugin settings), restart the app, open **Plugins**, find
**Segel** and install it. Sign in with the same Google account you use in the Segel app.

**ChatGPT Business / Enterprise (admins)**

Admin → Plugins → Add → **Import marketplace**. Source: `https://github.com/MohdFahd/segel-plugins`,
leave Path and Branch empty, then **Import marketplace**. Members can then install Segel.

## Before you connect

In the Segel Android app, open Profile and turn on the AI assistant connection, signed in with Google.
Otherwise the assistant sees an empty ledger.

## Contents

- `.agents/plugins/marketplace.json` — the marketplace
- `plugins/segel/plugin.json` — name, description, links
- `plugins/segel/mcp.json` — the server URL and OAuth sign-in (no secrets)
- `plugins/segel/assets/logo.png` — logo

Support: https://segel-mcp.numo-express.com/support · Privacy: https://segel-mcp.numo-express.com/privacy

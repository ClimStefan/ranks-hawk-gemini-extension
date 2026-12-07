# Ranks Hawk — Gemini CLI extension

Competitor SEO intelligence for Gemini CLI: find keyword opportunities, content gaps, and
backlink targets against the competitors you track in Ranks Hawk.

## Install

```
gemini extensions install https://github.com/ClimStefan/ranks-hawk-gemini-extension
```

On first use of a Ranks Hawk tool, Gemini CLI opens a browser to sign in to your Ranks Hawk
account (OAuth) and stores the token locally.

## What it does

Ask Gemini for your weekly SEO digest, your next content target, a backlink outreach list, a
content decay audit, or a deep-dive on a named competitor. The bundled context chains the right
Ranks Hawk tools in the right order and tells you what's worth acting on.

## Data

This extension calls the Ranks Hawk MCP server at `www.rankshawk.com/api/mcp` on your behalf. All
15 tools are read-only and scoped to your own signed-in Ranks Hawk account — nothing is ever
written back, and no other account's data is reachable. See the
[privacy policy](https://www.rankshawk.com/privacy) for what Ranks Hawk itself collects.

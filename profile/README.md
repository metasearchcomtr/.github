<p align="center">
  <img src="./logo.png" alt="metasearch" width="120" />
</p>

<h1 align="center">metasearch</h1>

<p align="center">
  Open-source CLIs, SDKs and MCP infrastructure for travel metasearch, hotel feeds &amp; AI Search (GEO/AEO) readiness.
</p>

<p align="center">
  <a href="https://metasearch.com.tr">Website</a>
  ·
  <a href="https://metasearch.com.tr/en/tools/travel-ai-readiness-checker">AI Readiness Checker</a>
  ·
  <a href="https://metasearch.com.tr/en/tools/hotel-feed-validator">Feed Validator</a>
  ·
  <a href="https://metasearch.com.tr/en/mcp">MCP Server</a>
  ·
  <a href="https://metasearch.com.tr/en/resources/developer-portals">Developer Portals</a>
</p>

---

We build practical, zero-dependency developer tools and source-backed technical references around modern travel distribution — from classic hotel metasearch feeds to AI assistants and agentic discovery.

### 🔍 Travel AI Search (GEO/AEO) Readiness (`@metasearch/ai-readiness`)

A zero-dependency CLI and Node.js SDK that audits hotel, OTA, airline and travel websites across **25 verifiable technical signals** (AI crawler &amp; WAF access, Travel JSON-LD, SSR readability, `llms.txt`, MCP discovery, technical AEO).

```bash
npx @metasearch/ai-readiness https://example-hotel.com --min-score 75
```

[GitHub](https://github.com/metasearchcomtr/ai-readiness) ·
[npm](https://www.npmjs.com/package/@metasearch/ai-readiness) ·
[Live Web Scanner](https://metasearch.com.tr/en/tools/travel-ai-readiness-checker)

### 🤖 metasearch MCP (`tr.com.metasearch/metasearch-mcp`)

A public remote Streamable HTTP MCP server (**16 tools**) for hotel/travel feed validation, normalization, platform requirement comparison, 25-signal Travel AI readiness audits and bilingual travel-distribution docs/glossary lookup.

```text
https://metasearch.com.tr/mcp
```

```bash
claude mcp add --transport http metasearch https://metasearch.com.tr/mcp
```

[GitHub](https://github.com/metasearchcomtr/metasearch-mcp) ·
[MCP Documentation](https://metasearch.com.tr/en/mcp) ·
[Glama](https://glama.ai/mcp/connectors/tr.com.metasearch/metasearch-mcp)

### 🏨 Hotel Feed Validator (`@metasearch/feed-validator`)

A CLI and Node.js SDK for validating and comparing static hotel feeds across Google Hotel Center, Wego, trivago, Meta, Criteo and canonical hotel master data.

```bash
npx @metasearch/feed-validator validate hotels.csv --target google-hotel-center
```

[GitHub](https://github.com/metasearchcomtr/feed-validator) ·
[npm](https://www.npmjs.com/package/@metasearch/feed-validator) ·
[Web Validator](https://metasearch.com.tr/en/tools/hotel-feed-validator)

---

<p align="center">
  🌐 Metasearch · 🏨 Hotel Distribution · 📦 Travel Feeds · 🔍 GEO/AEO · 🤖 MCP &amp; AI Agents
</p>

<p align="center">
  <strong>Travel × Data × AI</strong>
</p>

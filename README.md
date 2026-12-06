# B2B Website Email, Phone, Social & Tech Stack Enricher — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://apify.com` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/b2b-contact-tech-enricher
- **Apify Actor ID:** `furkan_orbeyi/b2b-contact-tech-enricher`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-b2b-contact-tech-enricher": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/b2b-contact-tech-enricher"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "domain": "https://apify.com",
  "reachable": true,
  "title": "Apify: Marketplace of ready-to-run tools for AI",
  "description": "Thousands of tools to automate your business. Get real-time web data, track competitors, generate leads, and integrate your apps and AI agents.",
  "emails": [
    "support@apify.com",
    "hello@apify.com"
  ],
  "phones": [
    "029.017.079",
    "048.115.068",
    "527.304.252",
    "526.379.749",
    "203.693.075"
  ],
  "socials": {
    "linkedin": "https://www.linkedin.com/company/apify",
    "twitter": "https://x.com/apify",
    "instagram": "",
    "facebook": "",
    "github": "https://github.com/apify",
    "youtube": ""
  },
  "techStack": [
    "Next.js",
    "Stripe",
    "HubSpot",
    "Intercom",
    "Google Analytics"
  ],
  "extractedAt": "2026-12-06T12:28:39.788Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~b2b-contact-tech-enricher/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

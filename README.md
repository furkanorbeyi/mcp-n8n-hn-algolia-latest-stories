# Hacker News Live Stories & Points API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/hn-algolia-latest-stories
- **Apify Actor ID:** `furkan_orbeyi/hn-algolia-latest-stories`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-hn-algolia-latest-stories": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/hn-algolia-latest-stories"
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
  "_highlightResult": {
    "author": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "droidjj"
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "The College Board says SAT test taker data was breached with help from AI"
    },
    "url": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach"
    }
  },
  "_tags": [
    "story",
    "author_droidjj",
    "story_50705898"
  ],
  "author": "droidjj",
  "created_at": "2026-11-30T20:36:12Z",
  "created_at_i": 1796070972,
  "num_comments": 0,
  "objectID": "50705898",
  "points": 1,
  "story_id": 50705898,
  "title": "The College Board says SAT test taker data was breached with help from AI",
  "updated_at": "2026-11-30T20:37:17Z",
  "url": "https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25",
  "_extractedAt": "2026-11-30T20:39:17.180Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-algolia-latest-stories/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

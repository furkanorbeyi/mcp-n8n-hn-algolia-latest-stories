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
      "value": "doener"
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "House Dems fume as GOP cuts Intel panel out of Jensen Huang briefing"
    },
    "url": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "https://www.axios.com/2026/11/30/jensen-huang-briefing-intelligence-committee-gop"
    }
  },
  "_tags": [
    "story",
    "author_doener",
    "story_50704558"
  ],
  "author": "doener",
  "created_at": "2026-11-30T19:16:04Z",
  "created_at_i": 1796066164,
  "num_comments": 0,
  "objectID": "50704558",
  "points": 1,
  "story_id": 50704558,
  "title": "House Dems fume as GOP cuts Intel panel out of Jensen Huang briefing",
  "updated_at": "2026-11-30T19:16:58Z",
  "url": "https://www.axios.com/2026/11/30/jensen-huang-briefing-intelligence-committee-gop",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25",
  "_extractedAt": "2026-11-30T19:20:05.828Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-algolia-latest-stories/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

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
      "value": "philippemnoel"
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Solving Postgres' Filtered Vector Search Problem"
    },
    "url": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "https://www.paradedb.com/blog/filter-aware-vector-searchSolvingPostgres%27CountProblem"
    }
  },
  "_tags": [
    "story",
    "author_philippemnoel",
    "story_50704340"
  ],
  "author": "philippemnoel",
  "created_at": "2026-11-30T19:04:19Z",
  "created_at_i": 1796065459,
  "num_comments": 0,
  "objectID": "50704340",
  "points": 1,
  "story_id": 50704340,
  "title": "Solving Postgres' Filtered Vector Search Problem",
  "updated_at": "2026-11-30T19:05:59Z",
  "url": "https://www.paradedb.com/blog/filter-aware-vector-searchSolvingPostgres%27CountProblem",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25",
  "_extractedAt": "2026-11-30T19:09:05.239Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-algolia-latest-stories/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

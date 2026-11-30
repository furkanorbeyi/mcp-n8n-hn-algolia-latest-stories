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
      "value": "sigitov"
    },
    "story_text": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Here hundreds of people post their resumes every month in the &quot;Who wants to be hired?&quot; thread (tomorrow, December 1, we expect a new post).<p>Lately hiring has changed radically. Recruiters increasingly search for candidates directly through AI, not through LinkedIn. We decided to check how correctly AI gives out information about the authors of the job search thread.<p>For everyone who has a real name in their post, resume or website, we asked ChatGPT, Gemini and Perplexity one question through their public APIs with search turned on: &quot;Who is [name], [role] in [city]?&quot; Then we compared each answer with what the person wrote about themselves.<p>&quot;Correct&quot; means that the AI found exactly this person and correctly named their current role.<p>Follow the link <a href=\"https://humandex.ai/hn\" rel=\"nofollow\">https://humandex.ai/hn</a>, find yourself by your username and request the check data. We don't store data until you request it, so it often says &quot;Not checked yet&quot; there. Hit the button.<p>If you don't need the page, there's a delete link on it. If you're interested, request a full profile with the &quot;Claim this profile&quot; button."
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Show HN: Do AIs get \"Who wants to be hired?\" authors wrong?"
    },
    "url": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "https://humandex.ai/hn"
    }
  },
  "_tags": [
    "story",
    "author_sigitov",
    "story_50705677",
    "show_hn"
  ],
  "author": "sigitov",
  "created_at": "2026-11-30T20:21:42Z",
  "created_at_i": 1796070102,
  "num_comments": 0,
  "objectID": "50705677",
  "points": 1,
  "story_id": 50705677,
  "story_text": "Here hundreds of people post their resumes every month in the &quot;Who wants to be hired?&quot; thread (tomorrow, December 1, we expect a new post).<p>Lately hiring has changed radically. Recruiters increasingly search for candidates directly through AI, not through LinkedIn. We decided to check how correctly AI gives out information about the authors of the job search thread.<p>For everyone who has a real name in their post, resume or website, we asked ChatGPT, Gemini and Perplexity one question through their public APIs with search turned on: &quot;Who is [name], [role] in [city]?&quot; Then we compared each answer with what the person wrote about themselves.<p>&quot;Correct&quot; means that the AI found exactly this person and correctly named their current role.<p>Follow the link <a href=\"https:&#x2F;&#x2F;humandex.ai&#x2F;hn\" rel=\"nofollow\">https:&#x2F;&#x2F;humandex.ai&#x2F;hn</a>, find yourself by your username and request the check data. We don&#x27;t store data until you request it, so it often says &quot;Not checked yet&quot; there. Hit the button.<p>If you don&#x27;t need the page, there&#x27;s a delete link on it. If you&#x27;re interested, request a full profile with the &quot;Claim this profile&quot; button.",
  "title": "Show HN: Do AIs get \"Who wants to be hired?\" authors wrong?",
  "updated_at": "2026-11-30T20:22:14Z",
  "url": "https://humandex.ai/hn",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25",
  "_extractedAt": "2026-11-30T20:25:15.304Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-algolia-latest-stories/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

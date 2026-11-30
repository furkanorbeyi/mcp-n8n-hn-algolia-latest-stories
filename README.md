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
      "value": "francozanardi"
    },
    "story_text": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "I know, there are probably ten AI video editors launching every week lol.<p>Well, here's mine.<p>Tscaps is a project that was born ~6 months ago, as a sibling to another project I had, pycaps (built at the beginning of 2025).<p>The idea was simple: allow styling captions for videos using CSS. However, pycaps was written in Python, so for that I had to use Playwright and take screenshots, which felt painful. So, back then I built two different projects to try to fix that: pictex (which uses skia+harfbuzz to render text), and html2pic (which uses pictex to translate a subset of html+css to an image). It worked fine.<p>Fast forward to this year: I wanted a UI for pycaps, and since I was already using html+css, I decided to move away from Python and start from scratch in the browser. That's when tscaps was born.<p>It started as a &quot;video editor for captions&quot;. The main challenge back then was converting an HTML element to a rasterized image, which was not as easy as I expected (I did it using SVG foreignObject - which has its limitations).<p>Then, a few weeks ago, looking at things like Remotion or Hyperframes, I realized that rendering animations generated using HTML+CSS+JS was super easy in tscaps. So I decided to implement that, and to make it really usable for videos, you need an AI agent to drop hundreds of lines of code in minutes, so I added that too, using an MCP server.<p>Anyway, I'm posting this here so maybe someone finds it interesting!"
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Show HN: Tscaps – Yet another browser video editor (HTML/CSS, WebCodecs, MCP)"
    },
    "url": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "https://github.com/francozanardi/tscaps"
    }
  },
  "_tags": [
    "story",
    "author_francozanardi",
    "story_50704622",
    "show_hn"
  ],
  "author": "francozanardi",
  "created_at": "2026-11-30T19:20:00Z",
  "created_at_i": 1796066400,
  "num_comments": 0,
  "objectID": "50704622",
  "points": 1,
  "story_id": 50704622,
  "story_text": "I know, there are probably ten AI video editors launching every week lol.<p>Well, here&#x27;s mine.<p>Tscaps is a project that was born ~6 months ago, as a sibling to another project I had, pycaps (built at the beginning of 2025).<p>The idea was simple: allow styling captions for videos using CSS. However, pycaps was written in Python, so for that I had to use Playwright and take screenshots, which felt painful. So, back then I built two different projects to try to fix that: pictex (which uses skia+harfbuzz to render text), and html2pic (which uses pictex to translate a subset of html+css to an image). It worked fine.<p>Fast forward to this year: I wanted a UI for pycaps, and since I was already using html+css, I decided to move away from Python and start from scratch in the browser. That&#x27;s when tscaps was born.<p>It started as a &quot;video editor for captions&quot;. The main challenge back then was converting an HTML element to a rasterized image, which was not as easy as I expected (I did it using SVG foreignObject - which has its limitations).<p>Then, a few weeks ago, looking at things like Remotion or Hyperframes, I realized that rendering animations generated using HTML+CSS+JS was super easy in tscaps. So I decided to implement that, and to make it really usable for videos, you need an AI agent to drop hundreds of lines of code in minutes, so I added that too, using an MCP server.<p>Anyway, I&#x27;m posting this here so maybe someone finds it interesting!",
  "title": "Show HN: Tscaps – Yet another browser video editor (HTML/CSS, WebCodecs, MCP)",
  "updated_at": "2026-11-30T19:21:59Z",
  "url": "https://github.com/francozanardi/tscaps",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25",
  "_extractedAt": "2026-11-30T19:23:06.089Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-algolia-latest-stories/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

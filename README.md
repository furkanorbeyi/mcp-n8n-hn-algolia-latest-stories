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
      "value": "samaaron"
    },
    "story_text": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "I squeezed all of Sonic Pi - including SuperCollider's scsynth - into a dynamic lib that runs inside your DAW's process. VST3 on macOS and Windows, AU on macOS.<p>It follows the host's tempo and transport, takes MIDI and audio in, sends MIDI out, and runs as multiple instances. Randomisation is deterministic, so bouncing the same project twice gives the same audio.<p>This has all been possible thanks to SuperSonic - my port of SuperCollider's scsynth. The challenge was re-architecting a multi-process multi-language app that included Erlang, Ruby, C++, to a single library that runs directly inside the DAW's process, with the audio rendered directly in the host's callback.<p>The examples on the page run the same engine compiled to WASM, so you can hear exactly what you'd get without installing anything.<p>The Sonic Pi app and web versions remain free and the hope is that sales from this plugin will help fund further open source work."
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Show HN: Sonic Pi as a VST3/AU plugin – live coding inside your DAW"
    },
    "url": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "https://sonic-pi.net/plugin.html"
    }
  },
  "_tags": [
    "story",
    "author_samaaron",
    "story_50676588",
    "show_hn"
  ],
  "author": "samaaron",
  "created_at": "2026-11-28T11:20:28Z",
  "created_at_i": 1795864828,
  "num_comments": 0,
  "objectID": "50676588",
  "points": 1,
  "story_id": 50676588,
  "story_text": "I squeezed all of Sonic Pi - including SuperCollider&#x27;s scsynth - into a dynamic lib that runs inside your DAW&#x27;s process. VST3 on macOS and Windows, AU on macOS.<p>It follows the host&#x27;s tempo and transport, takes MIDI and audio in, sends MIDI out, and runs as multiple instances. Randomisation is deterministic, so bouncing the same project twice gives the same audio.<p>This has all been possible thanks to SuperSonic - my port of SuperCollider&#x27;s scsynth. The challenge was re-architecting a multi-process multi-language app that included Erlang, Ruby, C++, to a single library that runs directly inside the DAW&#x27;s process, with the audio rendered directly in the host&#x27;s callback.<p>The examples on the page run the same engine compiled to WASM, so you can hear exactly what you&#x27;d get without installing anything.<p>The Sonic Pi app and web versions remain free and the hope is that sales from this plugin will help fund further open source work.",
  "title": "Show HN: Sonic Pi as a VST3/AU plugin – live coding inside your DAW",
  "updated_at": "2026-11-28T11:23:49Z",
  "url": "https://sonic-pi.net/plugin.html",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=25",
  "_extractedAt": "2026-11-28T11:31:59.141Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-algolia-latest-stories/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

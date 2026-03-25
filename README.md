# /triage — Claude Code Article Triage Skill

Quick-read any article and get a structured judgment card: is it worth your time?

## Effect

You drop a URL, and instead of reading the whole article, you get a compact card that tells you: what the article is about (one sentence), who should read it, 3-7 key takeaways, and a frank assessment of how much substance is actually there. Soft promos get called out. You decide in 30 seconds whether to deep-read or skip.

## Install

1. Copy `skill.md` to `~/.claude/skills/triage/skill.md`
2. Add to `~/.claude/CLAUDE.md` under `## Skills`:
   ```
   - `/triage [URL]` — Article triage: fetch content → extract key info → structured judgment on whether it's worth reading
   ```

## Usage

```bash
# Triage a Twitter/X article
/triage https://x.com/someone/status/123456

# Triage a WeChat article
/triage https://mp.weixin.qq.com/s/xxxxx

# Triage any web page
/triage https://blog.example.com/some-post
```

## Pipeline

1. **Fetch** — Uses the same multi-strategy fetching as `/read` (FxTwitter API, curl, Jina Reader, Playwright)
2. **Analyze** — Extracts core thesis, key info, and assesses substance level
3. **Output** — Structured judgment card with: quick verdict, key takeaways, and 3-axis rating (substance / practical value / novelty)

## Works With

- `/read [URL]` — If triage says "worth reading", use `/read` to get the full content
- `/learn [URL]` — If triage says "high practical value", use `/learn` to turn it into a structured lesson

## License

MIT

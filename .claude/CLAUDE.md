# Learn Claude Code — Maintainer Instructions

This is the source repo for learn-claude-code.com. Each recipe in `recipes/` is a standalone Claude Code project.

## Adding a New Recipe

1. Create a folder: `recipes/your-recipe-name/`
2. Add `README.md` with frontmatter (title, difficulty, video, mcp_servers, estimated_time, description)
3. Add `.claude/CLAUDE.md` — project instructions for the recipe
4. Add `.claude/settings.json` — MCP server configs (if needed)
5. Add `.claude/skills/` — any skills the recipe needs
6. Push to main. Website auto-rebuilds.

## Frontmatter Template

```yaml
---
title: Recipe Title
difficulty: starter | intermediate | advanced
video: null
mcp_servers: [blotato, airtable]
estimated_time: 10 minutes
description: One sentence explaining what this recipe does.
---
```

## Adding a Video to a Recipe

After filming, update the recipe's frontmatter `video` field with the YouTube URL and push.

## Recipe Principles

- **Self-contained.** Everything needed is inside the recipe folder. No cross-references.
- **README is the tutorial.** A beginner should be able to follow it without watching the video.
- **3 steps to working.** Download, set API keys, run `claude`. That's the max for Starter recipes.
- **Show before tell.** Start the README with "What you'll be able to do" — show the end result first.

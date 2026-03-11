---
title: Automate Social Media Posting
difficulty: starter
video: null
mcp_servers: [blotato]
estimated_time: 10 minutes
description: Schedule posts to 7+ social media platforms with one prompt using Claude Code and Blotato.
---

# Automate Social Media Posting

Schedule posts to TikTok, YouTube, Instagram, Facebook, Threads, Twitter, and Bluesky — all from one prompt in your terminal.

**Difficulty:** Starter (no coding required)
**Time:** ~10 minutes to set up
**MCP Servers:** [Blotato](https://blotato.com)

## What You'll Be Able To Do

After setup, you can tell Claude things like:

- "Write a tweet about AI productivity and schedule it to Twitter, Threads, and Bluesky"
- "Take this blog post and create platform-optimized captions for all my accounts"
- "Schedule 5 posts for this week about [topic]"

Claude writes the content, adapts it per platform, and schedules it through Blotato. You approve before anything goes live.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- A [Blotato](https://blotato.com) account with at least one connected social media account
- Your Blotato API key ([get it here](https://app.blotato.com/settings/api))

## Setup (3 steps)

### Step 1: Download this recipe

Download and unzip this folder, or clone the full repo:

```bash
git clone https://github.com/SabrinaRamonov/learn-claude-code.git
cd learn-claude-code/recipes/automate-social-media
```

### Step 2: Set your API key

```bash
export BLOTATO_API_KEY="your-api-key-here"
```

To make it permanent, add that line to your `~/.zshrc` or `~/.bashrc`.

### Step 3: Run Claude Code

```bash
claude
```

That's it. Claude Code reads the `.claude/` config in this folder automatically. The Blotato MCP server connects, the posting skill loads, and you're ready to go.

## Try It

Once Claude is running, try:

```
Write a short post about how AI is changing small business marketing.
Schedule it to Twitter and Threads for the next available slot.
```

Claude will:
1. Write the post
2. Show you the draft for approval
3. Adapt it per platform (Twitter 280 chars, Threads 500 chars)
4. Schedule it through Blotato

## How It Works

This recipe includes:

- **`.claude/CLAUDE.md`** — Instructions that tell Claude how to write good social media content (voice, formatting, character limits per platform)
- **`.claude/settings.json`** — Pre-configured Blotato MCP server connection
- **`.claude/skills/post/SKILL.md`** — A skill that handles the posting workflow (draft → approve → schedule)

You don't need to understand these files. They work automatically when you run `claude` from this folder.

## Customize

Want to change the writing style? Edit `.claude/CLAUDE.md` — it's plain English, not code.

Want to add your account IDs so Claude doesn't ask every time? Add them to `.claude/CLAUDE.md`:

```markdown
## My Accounts
- Twitter: accountId 38
- Threads: accountId 2537
```

(Find your account IDs in Blotato under Settings > API)

## Video Walkthrough

*Coming soon — subscribe to [Sabrina's YouTube](https://youtube.com/@SabrinaRamonov) to get notified.*

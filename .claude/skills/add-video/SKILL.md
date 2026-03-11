---
name: add-video
description: Add a YouTube video URL to a recipe's frontmatter, commit, and push.
argument-hint: "recipe-folder-name https://youtube.com/watch?v=..."
---

# Add Video to Recipe

Updates a recipe's README.md frontmatter with a YouTube video URL, commits, and pushes.

## Workflow

1. Parse the arguments: recipe folder name and YouTube URL.
2. Read `recipes/{folder}/README.md`.
3. Replace `video: null` with `video: {url}` in the YAML frontmatter.
4. Replace the "Video Walkthrough" section with an embedded link:
   `**[Watch the video walkthrough]({url})**`
5. Commit: `feat: add video to {recipe-name}`
6. Push to main.
7. Confirm: "Video added to {recipe}. Site will rebuild automatically."

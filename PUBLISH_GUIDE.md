# Pause-to-Think — Publishing Guide

## Step-by-step: Publish to GitHub & CodeBuddy Marketplace

---

## Step 1: Create a GitHub Repository

```bash
# Go to GitHub.com → New Repository
# Name: pause-to-think
# Description: Trait-driven cognitive framework for CodeBuddy
# Public (recommended)

# Then push this directory:
cd pause-to-think-plugin
git init
git add .
git commit -m "Initial release: Pause-to-Think v1.0.0"
git remote add origin https://github.com/YOUR_USERNAME/pause-to-think.git
git branch -M main
git push -u origin main
```

---

## Step 2: Update plugin.json

Edit `.codebuddy-plugin/plugin.json` and replace:
- `YOUR_USERNAME` → your actual GitHub username
- `pause-to-think@example.com` → your email

```json
{
  "name": "pause-to-think",
  "version": "1.0.0",
  "repository": "https://github.com/YOUR_ACTUAL_USERNAME/pause-to-think",
  ...
}
```

---

## Step 3: Create a Release Tag

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## Step 4: Let Users Install

Share this one-liner with users:

```bash
/plugin marketplace add YOUR_USERNAME/pause-to-think
/plugin install pause-to-think
```

Or for project-level auto-config, users add to `.codebuddy/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "pause-to-think-market": {
      "source": {
        "source": "github",
        "repo": "YOUR_USERNAME/pause-to-think"
      }
    }
  },
  "enabledPlugins": {
    "pause-to-think@pause-to-think-market": true
  }
}
```

---

## Alternative: Direct Skill Install (No Plugin)

Users can also install just the Skill directly:
1. Copy `skills/pause-to-think/` to `~/.codebuddy/skills/pause-to-think/`
2. Restart CodeBuddy

---

## Alternative: Standalone System Prompt

Users who don't use CodeBuddy can use `references/system_prompt_full.md` as a system prompt in any LLM (DeepSeek, ChatGPT, Claude, etc.).

---

## Verification

After publishing, verify the install works:

```bash
# Test plugin install
/plugin marketplace add YOUR_USERNAME/pause-to-think
/plugin install pause-to-think

# Test skill triggers
# Say in chat: "I want to design a silent automatic shoe polisher"
# The AI should follow the Pause-to-Think 8-step workflow
```

---

## Updating

To publish a new version:

```bash
# 1. Update version in plugin.json and marketplace.json
# 2. Commit changes
git add .
git commit -m "v1.1.0: Added XYZ feature"
git push

# 3. Tag the release
git tag v1.1.0
git push origin v1.1.0
```

Users update with:
```bash
/plugin update pause-to-think
```

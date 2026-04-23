# Shopify App Creator Skill

A Claude Code skill that walks Claude through creating a Shopify app on the Dev Dashboard, installing it on a store, and obtaining an OAuth access token with the required API scopes.

## Install

Clone this repo anywhere, then copy the skill into your Claude Code skills directory:

```bash
# Project-level (only this project sees it)
mkdir -p .claude/skills
cp -r shopify-app-creator-skill/.claude/skills/shopify-app-creator .claude/skills/

# OR user-level (all projects see it)
mkdir -p ~/.claude/skills
cp -r shopify-app-creator-skill/.claude/skills/shopify-app-creator ~/.claude/skills/
```

Restart Claude Code. The skill appears as `shopify-app-creator` and can be invoked with `/shopify-app-creator` or by asking Claude to create a Shopify app.

## What it does

Given an app name, a target Shopify store, and the desired API scopes, the skill guides Claude through:

1. Creating the app on `dev.shopify.com`
2. Configuring version + scopes + `http://localhost` redirect
3. Copying Client ID + Client Secret
4. Installing the app on the target store
5. Running the OAuth authorize → code → access token exchange
6. Verifying the scopes and saving the token

Output: a permanent `shpat_...` access token usable with the Shopify Admin API.

## Requirements

- Claude Code
- Browser MCP (for navigating Shopify's Dev Dashboard)
- Logged into Shopify in that browser

See `.claude/skills/shopify-app-creator/SKILL.md` for the full step-by-step.

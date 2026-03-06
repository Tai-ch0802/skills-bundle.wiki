# Agent Brain — Initial Setup Guide

Agent Brain is a persistent memory system that builds a **digital twin** of your AI coding sessions. This guide walks you through the first-time setup.

## Prerequisites

- **pCloud account** — [Sign up](https://www.pcloud.com/) if you don't have one
- **pCloud app credentials** — See [pCloud App Configuration](#pcloud-app-configuration) below
- **Python 3** and **curl** installed (standard on macOS/Linux)
- **Skills installed** — `agent-brain` and its dependency `pcloud` must be in your skills directory

## pCloud App Configuration

The bootstrap script uses **OAuth 2.0** to authenticate with pCloud. The Client ID is **hardcoded** in [`bootstrap.sh`](https://github.com/Tai-ch0802/skills-bundle/blob/main/agent-brain/scripts/bootstrap.sh#L11).

### For Other Users (Important!)

If you're not the original author, you **must** configure your own pCloud app credentials. There are two options:

#### Option A: OAuth 2.0 (Recommended)

This is the default method. It supports **all pCloud login methods** including OTP (two-factor authentication) and external login providers (Google, Facebook, etc.).

1. Go to [pCloud Developer Console](https://docs.pcloud.com/) and create a new app
2. Note your **Client ID** and **Client Secret**
3. Edit `bootstrap.sh` and replace the `PCLOUD_CLIENT_ID` value on line 11:
   ```bash
   # Change this to your own Client ID
   PCLOUD_CLIENT_ID="YOUR_CLIENT_ID_HERE"
   ```
4. Run the bootstrap script — it will prompt for your Client Secret during the OAuth flow

#### Option B: Basic Auth (Alternative)

If you prefer a simpler setup without creating a pCloud app, you can modify the script to use basic authentication (email + password) with pCloud's `userinfo` API.

> **⚠️ Limitation**: Basic Auth does **not** support:
> - OTP (Two-Factor Authentication)
> - External login methods (Google, Facebook, Apple, etc.)
>
> If your pCloud account uses any of these, you **must** use Option A (OAuth 2.0).

## Quick Start

Run the bootstrap script once in your terminal:

```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/bootstrap.sh
```

That's it! The bootstrap handles everything:

1. ✅ Creates `~/.agent-brain/` directory structure
2. ✅ pCloud OAuth authentication (opens browser)
3. ✅ Initializes memory files (`MEMORY.md`, `USER.md`)
4. ✅ Sets up SQLite FTS5 search index
5. ✅ Pulls existing brain data from pCloud (if any)
6. ✅ Installs global workflows (`/save-brain`, `/load-brain`)

## Step-by-Step Walkthrough

### 1. Run Bootstrap

```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/bootstrap.sh
```

### 2. Authenticate with pCloud

The script will open your browser to pCloud's authorization page.

1. Log in and click **"Allow"**
2. You'll be redirected to a URL like:
   ```
   http://localhost:65112/oauth-callback?code=XXXXXXXXX
   ```
3. Copy the **full URL** (or just the `code` value) and paste it into the terminal
4. Enter your **Client Secret** when prompted

> **💡 Tip**: The access token is saved to `~/.agent-brain/.env` and never synced to the cloud.

### 3. Install Workflows (Optional)

At the end of bootstrap, you'll be asked:

```
📋 Agent Brain includes global workflows for your AI agent:
   • /save-brain — Flush session memory and sync to pCloud
   • /load-brain — Load cross-session memory into context

   Install workflows to ~/.agent/workflows/? [Y/n]
```

Press **Enter** (or `Y`) to install. These enable slash commands in your AI agent:

| Command | What it does |
|---------|-------------|
| `/save-brain` | Saves session summary → updates persistent memory → syncs to pCloud |
| `/load-brain` | Pulls latest from pCloud → loads memory into current session |

If you skip this step, you can always install later:

```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/install-workflows.sh
```

## After Setup

Once bootstrap is complete, Agent Brain works **automatically**:

- **Session Start**: Your AI agent loads `MEMORY.md`, `USER.md`, and recent session logs
- **Session End**: When you say "收工", "commit", or "save brain", memory is flushed and synced
- **Recall**: Ask "上次做了什麼?" or "search memory" to query past sessions

### File Structure

```
~/.agent-brain/
├── .env                    # pCloud credentials (NEVER synced)
├── MEMORY.md               # Long-term persistent facts
├── USER.md                 # Your preferences & patterns
├── sessions/
│   └── YYYY-MM-DD.md       # Daily session logs (append-only)
├── projects/
│   └── {project-name}.md   # Per-project context
└── brain.db                # SQLite FTS5 search index
```

## Manual Sync Commands

```bash
# Push local changes to pCloud
bash ~/.gemini/antigravity/skills/agent-brain/scripts/sync.sh push

# Pull from pCloud (e.g., on a new device)
bash ~/.gemini/antigravity/skills/agent-brain/scripts/sync.sh pull

# Bidirectional sync (pull then push)
bash ~/.gemini/antigravity/skills/agent-brain/scripts/sync.sh sync
```

## Troubleshooting

### "No .env found" Error

Run bootstrap again:
```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/bootstrap.sh
```

### Files Not Appearing on pCloud

Ensure you're using the latest `sync.sh`. Re-run:
```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/sync.sh push
```

### New Device Setup

1. Install the skill to your new device
2. Run bootstrap — it will detect existing data on pCloud and auto-pull
3. Your full brain history is restored!

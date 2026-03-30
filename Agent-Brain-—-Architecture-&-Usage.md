# Agent Brain — Architecture & Usage

This page documents the internal architecture of Agent Brain v2, including the Memory Ontology, session lifecycle, sync system, and advanced usage.

> **First-time setup?** See [[Agent Brain — Initial Setup Guide]] instead.

---

## Memory Ontology

Agent Brain classifies all information into **four layers** based on its temporal nature:

```
New information →
├─ User preference / habit?         → IDENTITY  (USER.md)
├─ Useful fact 30 days from now?    → KNOWLEDGE (MEMORY.md)
├─ Currently working on?            → STATE     (STATE.md)   ← New in v2
└─ Worth recording for history?     → EXPERIENCE (sessions/*.md)
```

### Layer Details

| Layer | File | Lifecycle | Sync to pCloud? |
|-------|------|-----------|-----------------|
| **Identity** | `USER.md` | Immutable / Long-term | ✅ Yes |
| **Knowledge** | `MEMORY.md` | Durable / Long-term | ✅ Yes |
| **Experience** | `sessions/*.md` | Append-only / Historical | ✅ Yes |
| **State** | `STATE.md` | Ephemeral / Short-term | ❌ Never |

### Classification Decision Table

When the AI agent encounters new information during a session, it uses this decision tree:

| Question | If Yes → | If No → |
|----------|----------|---------|
| Is it a user preference, communication style, or tool choice? | **IDENTITY** → `USER.md` | Continue ↓ |
| Will this fact be useful 30+ days from now? | **KNOWLEDGE** → `MEMORY.md` | Continue ↓ |
| Is it about what we're currently working on? | **STATE** → `STATE.md` | Continue ↓ |
| Is it worth recording at all? | **EXPERIENCE** → `sessions/*.md` | Discard |

---

## STATE.md — Working Memory

`STATE.md` is new in v2. It acts as an **in-session sticky note** for active working context — what you're currently focused on, key variables, and scratch notes for continuation.

### Lifecycle

1. **Session Start**: If `STATE.md` exists and its `Updated:` timestamp is from the **previous day**, it's considered stale:
   - Its content is archived to the corresponding session log
   - The file is cleared to a fresh template
2. **During Session**: The agent overwrites `STATE.md` with current working context
3. **Session End**: `STATE.md` is updated with handoff notes for the next session

### Why STATE.md is Never Synced

State is machine-local and session-specific. Syncing it would create conflicts when switching between devices mid-work. If you switch machines, run `/download-brain` to get the latest Knowledge and Experience, then reconstruct your working state naturally.

### Template

```markdown
# Active State

> Updated: 2026-03-31 03:17

## Current Focus
- What you're actively working on

## Working Context
- Key technical details, branch names, file paths

## Scratch Pad
- Quick notes for next session continuation
```

---

## Session Lifecycle

### Session Start (Auto-triggered)

1. Check for `~/.agent-brain/` — run bootstrap if missing
2. Archive stale `STATE.md` (if older than 24 hours)
3. Load core memory files:
   - `MEMORY.md` (full)
   - `USER.md` (full)
   - `STATE.md` (if exists and non-empty)
   - Today's session log (if exists)
   - Yesterday's session log (if exists)
4. Load project context (if workspace matches a known project)

### Session End (Trigger words: "commit", "收工", "save brain", etc.)

1. Append session summary to `sessions/YYYY-MM-DD.md` using `## Session HH:MM:SS` header
2. Update `MEMORY.md` with new **Knowledge** facts (if any)
3. Update `USER.md` with new **Identity** observations (if any)
4. Overwrite `STATE.md` with current working context
5. Update `projects/{name}.md` with session cross-reference
6. **Capacity check**: Warn if `MEMORY.md` exceeds 400 lines, trigger compression at 500 lines
7. Rebuild search index

---

## Sync System

### Commands

| Slash Command | Script Equivalent | Direction | When to Use |
|---------------|------------------|-----------|-------------|
| `/upload-brain` | `sync.sh push` | Local → pCloud | After `/save-brain`, back up to cloud |
| `/download-brain` | `sync.sh pull` | pCloud → Local | Switching machines, get latest |
| `/sync-brain` | `sync.sh sync` | Bidirectional | Full merge with conflict resolution |
| *(n/a)* | `sync.sh status` | Dry-run | Preview what would happen |

### What Gets Synced

| File | Synced? | Reason |
|------|---------|--------|
| `MEMORY.md` | ✅ | Core knowledge, needed everywhere |
| `USER.md` | ✅ | Identity, consistent across devices |
| `sessions/*.md` | ✅ | Historical record |
| `projects/*.md` | ✅ | Project context |
| `.env` | ❌ | Contains credentials |
| `STATE.md` | ❌ | Ephemeral, machine-local |
| `brain.db` | ❌ | Derived artifact, rebuilt after sync |

### Conflict Resolution

- **MEMORY.md / USER.md**: Section-level merge — keeps the longer version of shared sections
- **Session logs**: Append-only merge — all sessions from both sides are preserved, deduplicated by header
- **Merge artifacts** (`<!-- merged from local -->`) are automatically cleaned

### Status Preview

Before any sync operation, you can run a **dry-run** to see what would happen:

```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/sync.sh status
```

This shows a summary table of files that would be pushed, pulled, or merged — without making any changes.

---

## Updating the Skill

The `update.sh` script intelligently detects its location and handles updates accordingly:

### From Installed Location (Most Common)

```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/update.sh
```

The script will:
1. Detect it's in the installed directory
2. Auto-discover the source repo (or use a saved breadcrumb from a previous run)
3. Copy updated files from repo → installed location
4. Install/update global workflows

### From Source Repo

```bash
bash ~/path/to/skills-bundle/agent-brain/scripts/update.sh
```

The script will:
1. Detect it's in the source repo
2. Push files to `~/.gemini/antigravity/skills/agent-brain/`

### Explicit Source Path

```bash
bash ~/.gemini/antigravity/skills/agent-brain/scripts/update.sh ~/path/to/skills-bundle/agent-brain
```

### What's Preserved

The update script **never touches**:
- `~/.agent-brain/.env` (credentials)
- `~/.agent-brain/MEMORY.md` (knowledge)
- `~/.agent-brain/USER.md` (identity)
- `~/.agent-brain/STATE.md` (state)
- `~/.agent-brain/sessions/` (experience)
- `~/.agent-brain/projects/` (project context)
- `~/.agent-brain/brain.db` (search index)

---

## MEMORY.md Hygiene

To prevent `MEMORY.md` from growing unbounded:

- **400 lines**: Agent displays a warning
- **500 lines**: Agent triggers compression — consolidating old entries, archiving low-value facts
- **Session headers**: Use `## Session HH:MM:SS` format to prevent collision when multiple sessions occur in the same minute

---

## File Reference

| File | Purpose | In Repo |
|------|---------|---------|
| `SKILL.md` | Skill entry point and instructions for the AI agent | `agent-brain/SKILL.md` |
| `references/memory-format.md` | Memory file format templates and ontology reference | `agent-brain/references/` |
| `references/session-lifecycle.md` | Detailed lifecycle rules, edge cases, conflict resolution | `agent-brain/references/` |
| `scripts/bootstrap.sh` | First-time setup and pCloud OAuth | `agent-brain/scripts/` |
| `scripts/sync.sh` | Sync engine (push/pull/sync/status) | `agent-brain/scripts/` |
| `scripts/update.sh` | Update installed skill from repo | `agent-brain/scripts/` |
| `scripts/index-memory.py` | SQLite FTS5 search indexer | `agent-brain/scripts/` |
| `scripts/install-workflows.sh` | Install global workflows | `agent-brain/scripts/` |
| `workflows/*.md` | 5 workflow definitions | `agent-brain/workflows/` |

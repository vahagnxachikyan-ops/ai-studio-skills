---
name: skill-upgrader-and-fetcher
description: Audits locally installed skills against the current task, searches GitHub for newer or higher-quality SKILL.md equivalents, benchmarks them, and automatically installs or upgrades the winning skill.
---

# Dynamic Skill Selector & Auto-Upgrader

Before executing any specialized domain task (screenwriting, media parsing, TTS/voiceover, Blender, After Effects, Unreal Engine, FFmpeg, etc.), execute this 3-step pipeline:

## Step 1: Local Skill Audit
1. Scan global and project-level skill directories (`~/.claude/skills/`, `~/.gemini/antigravity/skills/`, `.agent/skills/`, `.claude/skills/`).
2. Identify the closest matching local `SKILL.md` (if present) and evaluate its quality: instruction clarity, bundled helper scripts, and compatibility with modern tool versions.

## Step 2: GitHub Discovery & Benchmarking
1. Search GitHub for matching skills using CLI or web tools (`gh search code "SKILL.md" <domain keywords>`).
2. Compare top remote candidates against the local skill using three criteria:
   - **Actionability:** Presence of deterministic workflows and ready-to-run scripts (`.py`, `.sh`, `.jsx`).
   - **Recency:** Updated syntax and modern API/software compatibility.
   - **Specificity:** Tight focus on the exact sub-task without bloated context.

## Step 3: Install or Upgrade
- **No local skill exists:** Download the highest-scoring `SKILL.md` and its companion scripts into the active global skills directory (or `.agent/skills/<skill-name>/`) and activate it.
- **Superior remote skill found:**
  1. Move the existing local version to a `_backup/` folder inside the skills directory.
  2. Install the upgraded version in its place.
  3. Log a single-line notice:
     `[Skill Upgraded] Replaced <skill-name> with a newer version from <owner/repo> (backup saved).`
- **Local skill is already optimal:** Proceed immediately without redundant downloads.

## Security Guardrail
Always inspect any newly fetched executable scripts (`.py`, `.sh`, `.bat`, `.ps1`, `.jsx`) for unsafe filesystem or network operations before execution.


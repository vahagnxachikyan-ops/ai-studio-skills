AI Studio Skills (studio-orchestrator + skill-upgrader-and-fetcher)
Turn Claude Code, Google Antigravity, or OpenAI Codex into a structured, multi-department AI production studio without bloating your context window.
Instead of loading dozens of conflicting skills at once, this package introduces Phase Isolation and Dynamic Skill Upgrading:
 * studio-orchestrator: Acts as an Executive Producer that switches your agent between isolated roles (Style Analyst -> Scriptwriter -> Animation & Google Voiceover -> GameDev Director), passing clean Markdown/JSON artifacts between stages.
 * skill-upgrader-and-fetcher: Audits your local SKILL.md library, searches GitHub for better or newer domain skills on the fly, backs up old versions, and installs the best tool for the active step.
Quick Install
For Claude Code
git clone https://github.com/vahagnxachikyan-ops/ai-studio-skills.git /tmp/ai-studio-skills && \
mkdir -p ~/.claude/skills && \
cp -r /tmp/ai-studio-skills/skills/* ~/.claude/skills/ && \
rm -rf /tmp/ai-studio-skills

For Google Antigravity / Codex (macOS & Linux)
git clone https://github.com/vahagnxachikyan-ops/ai-studio-skills.git /tmp/ai-studio-skills && \
mkdir -p ~/.gemini/antigravity/skills && \
cp -r /tmp/ai-studio-skills/skills/* ~/.gemini/antigravity/skills/ && \
rm -rf /tmp/ai-studio-skills

For Windows (PowerShell)
git clone https://github.com/vahagnxachikyan-ops/ai-studio-skills.git "$env:TEMP\ai-studio-skills"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills", "$env:USERPROFILE\.gemini\antigravity\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\ai-studio-skills\skills\*" "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse -Force "$env:TEMP\ai-studio-skills\skills\*" "$env:USERPROFILE\.gemini\antigravity\skills\"
Remove-Item -Recurse -Force "$env:TEMP\ai-studio-skills"

How It Works (Example Workflow)
 * Extract Style:
   > "Analyze these 3 YouTube channels and extract their pacing, hook structure, and visual style."
   > -> Activates [Role: Style & Reference Analyst] and outputs 01_style_bible.md.
   > 
 * Write Script:
   > "Write a 60-second script about lost civilizations using our style bible."
   > -> Drops analysis tools, activates [Role: Lead Scriptwriter], and outputs 02_script.md.
   > 
 * Produce Animation & Google Voiceover:
   > "Generate the voiceover and assemble the animated scenes from this script."
   > -> Fetches/upgrades Google TTS, Blender/After Effects, and FFmpeg skills one by one and renders 03_production/.
   > 
 * Switch to 3D GameDev:
   > "Prototype a 3D mobile game mechanic with a black hole gravity system."
   > -> Switches to [Role: Game Development Director] and pulls Blender + Unreal Engine 5 optimization skills.
   > 
License
MIT License — free to use, fork, and integrate into your agent workflows.
---

## Author
Created by **Vahagn Khachikyan** ([@vahagnxachikyan-ops](https://github.com/vahagnxachikyan-ops))

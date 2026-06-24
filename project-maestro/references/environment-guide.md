# Environment-Specific Skill Discovery Guide

## Antigravity IDE

Antigravity is the primary target environment. Skills live in a mounted filesystem
structure managed by the IDE, always under `/mnt/skills/`.

### Local install directory (this machine — Windows)

| Location type      | Path                                                        |
|--------------------|-------------------------------------------------------------|
| **Windows path**   | `C:\Users\Asus\.gemini\antigravity-ide\skills`             |
| **WSL/bash path**  | `/mnt/c/Users/Asus/.gemini/antigravity-ide/skills`         |
| **Agent mount**    | `/mnt/skills/user/` (container runtime — check this first) |

At runtime the IDE mounts `C:\Users\Asus\.gemini\antigravity-ide\skills` into the agent
container as `/mnt/skills/user/`. Always check the mount first; if it is absent, fall
back to the WSL path.

**Discovery order (inside the agent):**
```bash
ls /mnt/skills/user/        # user-installed skills (highest priority — mounted from Windows dir)
ls /mnt/skills/public/      # system/public skills
ls /mnt/skills/examples/    # example/reference skills
ls /mnt/skills/private/     # private skills (if present)

# Fallback: access via WSL path if /mnt/skills/user/ is not mounted
ls /mnt/c/Users/Asus/.gemini/antigravity-ide/skills 2>/dev/null
```

**PowerShell alternative (if running on Windows host directly):**
```powershell
Get-ChildItem "C:\Users\Asus\.gemini\antigravity-ide\skills" -Filter "SKILL.md" -Recurse
Get-ChildItem "C:\Users\Asus\.gemini\antigravity-ide\skills" -Filter "*.skill" -Recurse
```

**How Antigravity loads skills:**
- The `available_skills` block in the system prompt lists active skills
- Each skill has a `<location>` pointing to its SKILL.md
- Skills are triggered by the agent reading the description and deciding to load SKILL.md

**Tip:** In Antigravity, the `available_skills` list in context already tells you which
skills are installed. Parse that first — it's faster than scanning the filesystem.

**Packaging for Antigravity:**
```bash
python -m scripts.package_skill /home/claude/project-maestro
# Produces: project-maestro.skill
```

**Install options:**
1. **UI method:** Antigravity IDE → Settings → Skills → Import .skill file
2. **Manual method:** Copy the `.skill` file directly to:
   `C:\Users\Asus\.gemini\antigravity-ide\skills\`
   then restart Antigravity IDE to pick it up.

---

## Claude Code (claude CLI / VS Code Extension / JetBrains Plugin)

Skills are loaded from the system prompt configuration. Filesystem paths:

```bash
ls ~/.claude/skills/          # global user skills
ls .claude/skills/            # project-local skills
ls /mnt/skills/user/          # if running in a container (same as Antigravity)
```

**Discovery in Claude Code:**
The `available_skills` block also appears here. The package format is identical.
Claude Code can also execute bundled Python scripts directly via `bash` tool.

**Project root in Claude Code:**
Claude Code usually opens at the git repository root. Use `git rev-parse --show-toplevel`
to confirm the project root before scanning.

---

## Opencode

Opencode is a TUI-based coding agent (terminal UI). Skills are stored locally:

```bash
ls ~/.opencode/skills/        # global
ls .opencode/skills/          # project-local
ls .skills/                   # generic fallback
find . -name "*.skill" 2>/dev/null   # packaged skills
```

Opencode may use TOML or JSON skill descriptors in addition to or instead of SKILL.md.
Check for both:
```bash
find ~/.opencode -name "*.skill" -o -name "skill.toml" -o -name "skill.json" 2>/dev/null
```

If Opencode doesn't have the same SKILL.md format, adapt: read whatever descriptor
format is present and extract the skill's name, purpose, and capabilities.

---

## Codex / OpenAI Codex

```bash
ls ~/.codex/skills/
ls .codex/
find . -name "*.skill" 2>/dev/null
```

Codex environments may differ. If no dedicated skill directory is found, check the
agent's system prompt or configuration file for injected tool descriptions.

---

## Generic / Unknown Environment

When you can't identify the environment:

```bash
# Broad scan — find any SKILL.md or .skill file
find / -name "SKILL.md" 2>/dev/null | grep -v node_modules | grep -v ".git" | head -50
find / -name "*.skill" 2>/dev/null | grep -v node_modules | head -50

# Also check for JSON-format skill manifests
find / -name "skill.json" -o -name "skills.json" 2>/dev/null | grep -v node_modules | head -20
```

If skills are embedded in a system prompt (not on disk), ask the user to share the
`available_skills` list or paste their skill directory listing.

---

## When `available_skills` Is Already In Context

If the agent has an `available_skills` block in its current context (common in
Antigravity IDE and Claude Code), use it directly — it's the ground truth for what's
installed and active. Parse each `<skill>` entry for `<name>` and `<description>`.

This is faster and more reliable than filesystem scanning, and should be done first.
Only fall back to filesystem scanning if the context block is absent or incomplete.

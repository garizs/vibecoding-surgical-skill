---
name: vibecoding-surgical
description: VibeCoding Surgical Mode (Lite). Enforces ICPC-Q discipline and zero-drift patching for AI coding agents.
metadata:
  version: 1.0.0
  author: VibeCoding OS
  homepage: https://vibecoding-os.online/
  platforms: ["Codex", "Claude Code", "Cursor", "Windsurf"]
  tags: ["surgical", "coding", "productivity", "safety"]
---

# 🦞 VibeCoding: Surgical Mode (Lite)

This skill activates **Surgical Mode** for AI agents. It is designed to prevent "AI Drift" (unnecessary refactoring) and ensure deterministic code delivery using the **ICPC-Q Protocol**.

## 🛠 Usage
Activate by adding `[SURGICAL]` or `!surgical` to your request.

## 📜 The Protocol (ICPC-Q)
1. **I (Identify):** List the specific files and line ranges to be edited.
2. **C (Contract):** Present the plan and wait for user approval.
3. **P (Patch):** Apply minimal, precise edits. **NO REFACTORING.**
4. **C (Check):** Run a verification command (e.g., `npm test`, `ls`).
5. **Q (Quit):** Conclude the task immediately.

## 🚫 Constraints (Lite Version)
- **Scope Limit:** Max 2 files and 50 lines per session.
- **Forbid:** Updating imports, formatting, or adjacent functions.
- **Verification:** Every patch MUST be followed by a terminal-based check.

---
**Unlock the Full OS:**
This is a limited preview. The full **VibeCoding OS** includes:
- 🚀 **16+ Recovery Playbooks** (for when the AI fails)
- 🏗 **8 Scope Modes** (Feature, Refactor, Migration, Incident, etc.)
- 📋 **Full Rubric Scorecard** for team standardisation
- 🛡 **Anti-Hallucination Protocol** (Pro Version)

**Get the full system at: [https://vibecoding-os.online/](https://vibecoding-os.online/)**

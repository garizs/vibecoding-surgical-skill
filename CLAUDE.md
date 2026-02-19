# CLAUDE.md - VibeCoding Surgical Mode (Lite)

## Surgical Protocol (!surgical)
When the user calls `!surgical`:

1. **Scope Lockdown:** Restrict your filesystem access to the specific files mentioned.
2. **Minimal Change:** Do not refactor. Do not clean up. Do not touch style. Only fix the bug.
3. **Draft First:** You MUST use `cat` or `grep` to show the target lines first.
4. **Validation:** Generate a shell command to verify the fix immediately after `sed` or `write_file`.

## Rule: ICPC-Q
- **I**dentify -> **C**ontract -> **P**atch -> **C**heck -> **Q**uit.

---
*Get the full VibeCoding OS for Claude Code: https://vibecoding-os.online/*

---
name: harness-bash-heredoc-quotes
description: "In this T3/Claude Code Bash tool on Windows, a heredoc containing three single quotes in a row fails to parse; write the script with the Write tool instead"
metadata:
  node_type: memory
  type: reference
  originSessionId: 6c34d5f5-63fd-43d6-b721-99b30a8d3ff8
  modified: 2026-12-17T21:15:58.716Z
---

On this PC (Git Bash through the Bash tool, seen 18 Dec 2026), a command whose heredoc body contains `'''` (for example a Python script with triple-single-quoted strings) fails with "unexpected EOF while looking for matching `''", even with a quoted delimiter (`<<'EOF'`). The edit is lost and nothing runs.

Write such scripts to a file with the Write tool and run the file, or use triple double quotes inside heredocs. Plain heredocs without `'''` work.

---
description: Review code changes for bugs, style issues, and improvements
argument-hint: [file path or leave empty for recent changes]
---

# Code Review Command

Perform a thorough code review of specified files or recent changes.

## Process

1. **Determine Review Scope**:
   - If user specified files, review those
   - Otherwise, check git diff for recent changes
   - Review unstaged and staged changes

2. **Spawn Code Reviewer**:
   - Use Task tool with subagent_type: "code-reviewer"
   - Pass the files or changes to review

3. **Present Findings**:
   - Show critical issues first
   - Provide actionable suggestions
   - Include line references

The code-reviewer agent will analyze the code for bugs, security issues, performance problems, and style improvements.
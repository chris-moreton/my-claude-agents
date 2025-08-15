---
description: Find and run relevant tests for recent code changes
argument-hint: [specific test file or leave empty for auto-detection]
---

# Test Command

You need to find and run relevant tests based on recent code changes or the user's specific request.

## Execution Steps

1. **Determine Scope**:
   - If user provided specific test file/pattern, use that
   - Otherwise, check recent git changes to identify what to test
   - Fall back to running all tests if unclear

2. **Use Test Runner Agent**:
   - Spawn the test-runner subagent using the Task tool
   - Pass along any specific arguments from the user
   - Let the agent handle test discovery and execution

3. **Report Results**:
   - Show the test results from the agent
   - Highlight any failures
   - Suggest fixes if tests fail

## Task Tool Usage

```
Use the Task tool with:
- subagent_type: "test-runner"  
- description: "Run relevant tests"
- prompt: Include what files changed or what specific tests to run
```

Remember: The test-runner agent has access to Read, Bash, Grep, Glob, and LS tools to find and execute tests efficiently.
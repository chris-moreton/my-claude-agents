# Usage Guide

## Quick Start

1. **Install agents to Claude Code**:
   ```bash
   # From this repo directory
   ln -s $(pwd) ~/.claude
   ```

2. **Use commands in Claude Code**:
   - `/test` - Run relevant tests
   - `/review` - Review code changes

## How Commands Work

When you type a slash command in Claude Code:

1. Claude Code reads the command file from `~/.claude/commands/`
2. The command instructions tell Claude Code what to do
3. If the command uses a subagent, Claude Code spawns it with the Task tool
4. The subagent runs with its specialized instructions
5. Results return to your main Claude Code session

## Example Usage

### Running Tests
```
/test
# Automatically finds and runs tests related to recent changes

/test user.spec.ts  
# Runs specific test file
```

### Code Review
```
/review
# Reviews all uncommitted changes

/review src/components/Button.tsx
# Reviews specific file
```

## Creating Your Own Agents

### Step 1: Define the Agent
Create `agents/your-agent.md`:
```yaml
---
name: your-agent
description: What it does
tools: Read, Write, Edit, Bash
---

Agent instructions...
```

### Step 2: Create Command
Create `commands/your-command.md`:
```yaml
---
description: Command description  
argument-hint: [optional arguments]
---

Command instructions that may spawn the agent...
```

### Step 3: Use It
Type `/your-command` in Claude Code

## Tips

- Agents run in isolation - they don't have context from your main session
- Be specific in agent instructions about what to return
- Choose tools carefully - only give agents the tools they need
- Test your agents with simple cases first
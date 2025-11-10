# Claude Code Setup Guide

This guide explains how to use the agnostic agents and rules in Claude Code.

## Directory Structure

```
claude-sub-agents/
├── agents/               # Agnostic agent definitions
├── rules/                # Agnostic rule definitions
├── mcp/                  # MCP server configurations
│   └── config.json       # Agnostic MCP config
└── docs/
    └── claude/           # Claude-specific docs
        └── setup.md      # This file
```

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/your-org/claude-sub-agents.git
cd claude-sub-agents
```

### 2. Setup Environment Variables

```bash
# Copy example environment file
cp .env.example .env

# Edit .env and add your API keys
# CLICKUP_API_KEY=your_key_here
# CLICKUP_TEAM_ID=your_team_id
# GITHUB_TOKEN=your_github_token
```

### 3. Create Global Symlinks

Claude Code looks for agents in `~/.claude/agents`:

```bash
# Create Claude config directory if it doesn't exist
mkdir -p ~/.claude

# Create symlink to agents
ln -sf "$(pwd)/agents" ~/.claude/agents

# Verify symlink
ls -la ~/.claude/agents
```

### 4. Configure MCP Servers

Create Claude-specific MCP configuration:

```bash
# Create MCP config from template
cat > ~/.claude/mcp.json << 'EOF'
{
  "mcpServers": {
    "clickup": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-clickup"],
      "env": {
        "CLICKUP_API_KEY": "YOUR_API_KEY",
        "CLICKUP_TEAM_ID": "YOUR_TEAM_ID"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "YOUR_GITHUB_TOKEN"
      }
    }
  }
}
EOF
```

**Important:** Replace `YOUR_API_KEY`, `YOUR_TEAM_ID`, and `YOUR_GITHUB_TOKEN` with your actual credentials.

### 5. Configure Permissions (Optional)

Create permissions file for specific projects:

```bash
# In your project directory
mkdir -p .claude
cat > .claude/settings.local.json << 'EOF'
{
  "permissions": {
    "allow": [
      "Read(//path/to/your/project/**)",
      "Bash(npm:*)",
      "Bash(git:*)"
    ],
    "deny": [],
    "ask": []
  }
}
EOF
```

## Using Agents

### Available Agents

1. **clickup-refiner** - Refines ClickUp tasks into User Stories
2. **code-reviewer** - Comprehensive code reviews
3. **github-product-owner** - Converts ideas to GitHub issues
4. **nextjs-architecture-expert** - Next.js architecture guidance

### Example: Using clickup-refiner

```bash
# In Claude Code interface
"Please refine this ClickUp task: https://app.clickup.com/t/12345678"

# Claude will automatically use the clickup-refiner agent
```

### Example: Using code-reviewer

```bash
# In Claude Code interface
"Review the authentication module I just implemented"

# Claude will use the code-reviewer agent
```

## Using Rules (Context)

Rules are not directly loaded as agents in Claude Code, but they serve as:

1. **Context Files** - Reference material for agents
2. **Project Guidelines** - Add to `CLAUDE.md` in your project
3. **Agent Instructions** - Embedded in agent prompts

### Option 1: Reference in Project CLAUDE.md

```markdown
# CLAUDE.md

## Engineering Standards

See: ~/.claude/agents/../rules/engineer-principles.md

## Security Standards

See: ~/.claude/agents/../rules/security-standards.md
```

### Option 2: Create Project-Specific Rules

```bash
# Copy rules to your project
cp ~/.claude/agents/../rules/*.md ./docs/standards/

# Reference in CLAUDE.md
# See: docs/standards/engineer-principles.md
```

## Troubleshooting

### Agents Not Found

```bash
# Verify symlink exists
ls -la ~/.claude/agents

# Should show:
# lrwxr-xr-x  agents -> /path/to/claude-sub-agents/agents
```

### MCP Servers Not Working

1. Check MCP configuration:
   ```bash
   cat ~/.claude/mcp.json
   ```

2. Verify environment variables are set

3. Test MCP server manually:
   ```bash
   npx -y @modelcontextprotocol/server-clickup
   ```

### Permission Issues

Check `.claude/settings.local.json` in your project directory:

```json
{
  "permissions": {
    "allow": [
      "Read(//your/project/path/**)"
    ]
  }
}
```

## Advanced Configuration

### Using Multiple Workspaces

```bash
# Create workspace-specific configs
mkdir -p ~/workspace1/.claude
mkdir -p ~/workspace2/.claude

# Link agents to both
ln -sf ~/.claude/agents ~/workspace1/.claude/agents
ln -sf ~/.claude/agents ~/workspace2/.claude/agents

# Create workspace-specific MCP configs
cp ~/.claude/mcp.json ~/workspace1/.claude/mcp.json
cp ~/.claude/mcp.json ~/workspace2/.claude/mcp.json
```

### Custom Agent Development

See [Creating Custom Agents](./custom-agents.md) for details on creating your own agents.

## Updates

To update agents:

```bash
cd ~/path/to/claude-sub-agents
git pull origin main

# Agents are automatically updated via symlink
```

## Support

- **Issues**: [GitHub Issues](https://github.com/your-org/claude-sub-agents/issues)
- **Documentation**: See [README.md](../../README.md)
- **Claude Code Help**: Use `/help` in Claude Code

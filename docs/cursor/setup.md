# Cursor IDE Setup Guide

This guide explains how to use the agnostic agents and rules in Cursor IDE.

## Directory Structure

```
claude-sub-agents/
├── agents/               # Agnostic agent definitions
├── rules/                # Agnostic rule definitions
├── mcp/                  # MCP server configurations
│   └── config.json       # Agnostic MCP config
└── docs/
    └── cursor/           # Cursor-specific docs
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

## Using Rules in Cursor

Cursor uses `.cursorrules` files to provide context to the AI. There are multiple ways to use the rules:

### Method 1: Global Rules (Recommended)

Create a global `.cursorrules` file in your home directory:

```bash
# Create global cursorrules
cat > ~/.cursorrules << 'EOF'
# Global Engineering Standards

You are an expert software engineer following these principles and standards.

## Engineering Principles
EOF

# Append all rules
cat ~/path/to/claude-sub-agents/rules/engineer-principles.md >> ~/.cursorrules
echo "\n\n" >> ~/.cursorrules
cat ~/path/to/claude-sub-agents/rules/security-standards.md >> ~/.cursorrules
echo "\n\n" >> ~/.cursorrules
cat ~/path/to/claude-sub-agents/rules/performance-optimization.md >> ~/.cursorrules
```

### Method 2: Project-Specific Rules

Create a `.cursorrules` file in your project root:

```bash
# Navigate to your project
cd ~/your-project

# Create project-specific rules
cat > .cursorrules << 'EOF'
# Project Engineering Standards

You are working on a NestJS + Next.js carbon credit trading platform.

Follow these standards:
EOF

# Append relevant rules
cat ~/path/to/claude-sub-agents/rules/nestjs-module-development.md >> .cursorrules
echo "\n\n" >> .cursorrules
cat ~/path/to/claude-sub-agents/rules/engineer-principles.md >> .cursorrules
```

### Method 3: Symlink Rules (Advanced)

```bash
# Create symbolic link to rules directory
cd ~/your-project
mkdir -p .cursor
ln -sf ~/path/to/claude-sub-agents/rules .cursor/rules

# Reference in .cursorrules
cat > .cursorrules << 'EOF'
# Engineering Standards

See standards in .cursor/rules/:
- engineer-principles.md
- security-standards.md
- nestjs-module-development.md
- performance-optimization.md
- blockchain-development.md
- observability-monitoring.md
- governance-quality-gates.md
EOF
```

## Using Agents in Cursor

Cursor doesn't have built-in sub-agent support like Claude Code, but you can use the agent instructions as context.

### Method 1: Add to .cursorrules

```bash
# Add agent context to project rules
cat >> .cursorrules << 'EOF'

## Code Review Guidelines

When reviewing code, follow these principles:
EOF

# Append code-reviewer agent instructions
cat ~/path/to/claude-sub-agents/agents/code-reviewer.md >> .cursorrules
```

### Method 2: Use @-mentions with Context

In Cursor, you can use @ to mention files:

```
@.cursorrules Review this authentication module
```

### Method 3: Create Custom Commands

Create a `.cursor/commands.json` file:

```json
{
  "commands": [
    {
      "name": "Review Code",
      "description": "Perform comprehensive code review",
      "prompt": "You are a senior code reviewer. Follow the standards in .cursor/rules/engineer-principles.md and perform a comprehensive review of the selected code."
    },
    {
      "name": "Refine Task",
      "description": "Convert task to User Story format",
      "prompt": "Convert this task into a User Story with format: 'Como [persona], Quero [ação], Para [benefício]'. Include acceptance criteria using 'Dado que / Quando / Então' pattern."
    }
  ]
}
```

## MCP Server Configuration (Experimental)

Cursor has experimental MCP support. Configure it in your project:

```bash
mkdir -p .cursor
cat > .cursor/mcp.json << 'EOF'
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

## Available Rules

The following rules are available for use:

### Core Principles
- **engineer-principles.md** - SOLID, KISS, DRY principles with examples
- **security-standards.md** - Security best practices for blockchain apps
- **performance-optimization.md** - Performance optimization strategies

### Framework-Specific
- **nestjs-module-development.md** - NestJS module development standards
- **blockchain-development.md** - Blockchain development guidelines

### Operations
- **observability-monitoring.md** - Logging, metrics, and monitoring
- **governance-quality-gates.md** - Quality gates and governance

## Workflow Examples

### Example 1: Code Review with Rules

1. Create `.cursorrules` with code review standards:
   ```bash
   cat rules/engineer-principles.md rules/security-standards.md > .cursorrules
   ```

2. In Cursor, select code and ask:
   ```
   Review this code against our engineering standards
   ```

### Example 2: NestJS Module Development

1. Create `.cursorrules` with NestJS standards:
   ```bash
   cat rules/nestjs-module-development.md > .cursorrules
   ```

2. In Cursor:
   ```
   Create a new blockchain service module following our standards
   ```

### Example 3: Security Review

1. Add security rules:
   ```bash
   cat rules/security-standards.md >> .cursorrules
   ```

2. In Cursor:
   ```
   Review this authentication flow for security issues
   ```

## Rule Customization

### Combining Multiple Rules

```bash
# Create custom combined rules for your project
cat > .cursorrules << 'EOF'
# Carbon Credit Platform Engineering Standards
EOF

# Add relevant sections from each rule
grep -A 100 "## SOLID Principles" rules/engineer-principles.md >> .cursorrules
grep -A 50 "## Input Validation" rules/security-standards.md >> .cursorrules
grep -A 50 "## Module Architecture" rules/nestjs-module-development.md >> .cursorrules
```

### Filtering Rules by File Type

Use the `globs` field from rule frontmatter to apply rules selectively:

```markdown
---
description: TypeScript-specific rules
globs: ["**/*.ts", "**/*.tsx"]
---
```

## Cursor Settings

Configure Cursor to use the rules effectively:

### Settings.json

```json
{
  "cursor.aiRules": true,
  "cursor.aiRules.autoApply": true,
  "cursor.aiRules.files": [
    ".cursorrules",
    ".cursor/rules/**/*.md"
  ]
}
```

## Troubleshooting

### Rules Not Applied

1. Verify `.cursorrules` exists in project root:
   ```bash
   ls -la .cursorrules
   ```

2. Check file content:
   ```bash
   head -20 .cursorrules
   ```

3. Restart Cursor IDE

### MCP Not Working

Cursor MCP support is experimental. Check:

1. MCP config exists: `.cursor/mcp.json`
2. Environment variables are set
3. Cursor version supports MCP

### Performance Issues

If `.cursorrules` is too large:

1. Split into multiple files
2. Use only relevant rules per project
3. Remove verbose examples

## Best Practices

1. **Start Small**: Begin with core principles, add more rules as needed
2. **Project-Specific**: Customize rules for each project
3. **Version Control**: Commit `.cursorrules` to git
4. **Team Alignment**: Share same rules across team
5. **Regular Updates**: Pull latest rules from repository

## Migrating from Cursor Rules to Agnostic

If you have existing Cursor rules:

```bash
# Copy your rules to the repository
cp .cursor/rules/*.md ~/path/to/claude-sub-agents/rules/

# Update frontmatter to agnostic format
# Remove cursor-specific fields
# Keep: description, globs, alwaysApply
```

## Support

- **Issues**: [GitHub Issues](https://github.com/your-org/claude-sub-agents/issues)
- **Documentation**: See [README.md](../../README.md)
- **Cursor Docs**: [Cursor Documentation](https://cursor.sh/docs)

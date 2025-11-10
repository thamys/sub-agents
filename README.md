# AI Agents & Rules - Agnostic Configuration

This repository contains a centralized collection of **AI agents** and **development rules** designed to work across multiple AI-powered development tools including Claude Code, Cursor IDE, VS Code with AI extensions, and more.

## 🎯 Purpose

Provide a unified, platform-agnostic set of:
- **Agents**: Specialized AI assistants for specific tasks
- **Rules**: Development standards and best practices
- **MCP Configs**: Model Context Protocol server configurations

## 📁 Repository Structure

```
claude-sub-agents/
├── agents/                    # 🤖 Agnostic agent definitions
│   ├── clickup-refiner.md
│   ├── code-reviewer.md
│   ├── github-product-owner.md
│   └── nextjs-architecture-expert.md
│
├── rules/                     # 📋 Agnostic development rules
│   ├── engineer-principles.md
│   ├── security-standards.md
│   ├── performance-optimization.md
│   ├── nestjs-module-development.md
│   ├── blockchain-development.md
│   ├── observability-monitoring.md
│   └── governance-quality-gates.md
│
├── mcp/                       # 🔌 MCP server configurations
│   └── config.json
│
├── docs/                      # 📚 Platform-specific documentation
│   ├── claude/
│   │   └── setup.md          # Claude Code setup guide
│   └── cursor/
│       └── setup.md          # Cursor IDE setup guide
│
├── claude/                    # [DEPRECATED] Legacy Claude-specific
├── cursor/                    # [DEPRECATED] Legacy Cursor-specific
├── .env.example              # Environment variable template
├── README.md                 # This file
└── CLAUDE.md                 # Claude Code project instructions
```

## 🚀 Quick Start

### For Claude Code Users

```bash
# 1. Clone repository
git clone https://github.com/your-org/claude-sub-agents.git
cd claude-sub-agents

# 2. Setup symlink
mkdir -p ~/.claude
ln -sf "$(pwd)/agents" ~/.claude/agents

# 3. Configure MCP servers
cp mcp/config.json ~/.claude/mcp.json
# Edit ~/.claude/mcp.json and add your API keys
```

**Detailed Instructions**: [docs/claude/setup.md](docs/claude/setup.md)

### For Cursor IDE Users

```bash
# 1. Clone repository
git clone https://github.com/your-org/claude-sub-agents.git
cd claude-sub-agents

# 2. Copy rules to your project (or use globally)
cd ~/your-project
cp ~/path/to/claude-sub-agents/rules/*.md .cursor/rules/

# 3. Create .cursorrules file
cat rules/engineer-principles.md rules/security-standards.md > .cursorrules
```

**Detailed Instructions**: [docs/cursor/setup.md](docs/cursor/setup.md)

## 🤖 Available Agents

Agents are specialized AI assistants that perform specific tasks.

### Task Management Agents

#### clickup-refiner
Converts ClickUp tasks into structured User Stories with acceptance criteria and subtasks.

**Usage in Claude Code**:
```
"Please refine this ClickUp task: https://app.clickup.com/t/12345678"
```

**Required MCP**: ClickUp server

**Features**:
- Converts tasks to User Story format: "Como [persona], Quero [ação], Para [benefício]"
- Creates acceptance criteria using BDD format: "Dado que / Quando / Então"
- Generates subtasks for Backend, Frontend, Design, and QA teams
- Includes Definition of Done checklist

---

#### github-product-owner
Transforms raw ideas into GitHub issues with proper User Story format and organized subtasks.

**Usage in Claude Code**:
```
"Convert this feature idea into a GitHub issue: user authentication system"
```

**Required MCP**: GitHub server

**Features**:
- Creates structured User Stories
- Generates acceptance criteria and Definition of Done
- Creates subtasks for different teams
- Organizes issues in GitHub Projects

---

### Technical Expertise Agents

#### code-reviewer
Performs comprehensive senior-level code reviews covering engineering principles, security, performance, and framework usage.

**Usage in Claude Code**:
```
"Review the authentication module I just implemented"
```

**Review Aspects**:
- SOLID principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion)
- KISS (Keep It Simple)
- DRY (Don't Repeat Yourself)
- Security vulnerabilities
- Performance optimization
- Framework best practices
- Package audit and CVE detection

**Output Format**:
- Executive Summary with grades (A-F)
- Detailed findings by section
- Duplication analysis table
- Framework underutilization table
- Evidence and recommendations

---

#### nextjs-architecture-expert
Provides Next.js 14/15 architecture guidance, App Router patterns, Server Components best practices, and performance optimization.

**Usage in Claude Code**:
```
"How should I structure my Next.js 15 app with App Router?"
```

**Expertise Areas**:
- Next.js App Router (file-based routing, layouts, route groups)
- Server Components & Client Components patterns
- Performance optimization (ISR, PPR, streaming)
- Version migration (Next.js 14 → 15)
- Monorepo architecture
- Caching strategies
- Server Actions and middleware

---

## 📋 Available Rules

Rules are development standards and best practices that guide AI behavior.

### Core Principles

#### engineer-principles.md
Comprehensive guide to SOLID, KISS, and DRY principles with TypeScript examples.

**Contents**:
- Single Responsibility Principle (SRP)
- Open/Closed Principle (OCP)
- Liskov Substitution Principle (LSP)
- Interface Segregation Principle (ISP)
- Dependency Inversion Principle (DIP)
- KISS (Keep It Simple, Stupid)
- DRY (Don't Repeat Yourself)

**Applies to**: `**/*.ts`, `**/*.js`, `**/*.sol`

---

#### security-standards.md
Security best practices for blockchain applications and secure coding.

**Contents**:
- Input validation and sanitization
- Secret management
- Transaction signing security
- Access control and authorization
- Audit logging and compliance

**Applies to**: `**/*.ts`, `**/*.js`, `**/*.sol`

---

#### performance-optimization.md
Performance optimization strategies and profiling techniques.

**Contents**:
- Database query optimization
- Caching strategies
- Memory management
- CPU profiling
- Network optimization

**Applies to**: `**/*.ts`, `**/*.js`

---

### Framework-Specific Rules

#### nestjs-module-development.md
NestJS module development standards for enterprise applications.

**Contents**:
- Module architecture with dependency injection
- Service development patterns
- Controller best practices
- Testing requirements
- Package distribution standards

**Applies to**: `**/*.module.ts`, `**/*.service.ts`, `**/*.controller.ts`

---

#### blockchain-development.md
Blockchain development guidelines for smart contracts and Web3 integration.

**Contents**:
- Smart contract development
- Web3 integration patterns
- Gas optimization
- Security considerations
- Testing strategies

**Applies to**: `**/*.sol`, `**/*.ts`

---

### Operations Rules

#### observability-monitoring.md
Logging, metrics, and monitoring best practices.

**Contents**:
- Structured logging
- Metrics collection
- Distributed tracing
- Error tracking
- Performance monitoring

---

#### governance-quality-gates.md
Quality gates and governance processes.

**Contents**:
- Code review requirements
- Testing coverage thresholds
- Security scan requirements
- Documentation standards
- Release processes

---

## 🔌 MCP Server Configuration

The repository includes a platform-agnostic MCP configuration in `mcp/config.json`.

### Supported Servers

- **ClickUp**: Task management and refinement
- **GitHub**: Issue and project management
- **Browser**: Web automation and scraping
- **Filesystem**: Extended file operations

### Environment Variables

Create a `.env` file in the repository root:

```bash
# ClickUp
CLICKUP_API_KEY=your_clickup_api_key
CLICKUP_TEAM_ID=your_team_id

# GitHub
GITHUB_TOKEN=your_github_token
GITHUB_OWNER=your_github_username_or_org
GITHUB_REPO=your_repository_name
```

## 🛠️ Platform-Specific Setup

### Claude Code

Agents are used via the Task tool with automatic sub-agent invocation:

```javascript
await Task({
  subagent_type: "code-reviewer",
  description: "Review authentication module",
  prompt: "Review the new JWT authentication implementation"
});
```

**See**: [docs/claude/setup.md](docs/claude/setup.md)

### Cursor IDE

Rules are applied via `.cursorrules` files:

```bash
# Create project rules
cat rules/engineer-principles.md > .cursorrules
```

Agents are used as context in `.cursorrules`:

```bash
# Add agent instructions to rules
cat agents/code-reviewer.md >> .cursorrules
```

**See**: [docs/cursor/setup.md](docs/cursor/setup.md)

### VS Code

1. Install AI extension (GitHub Copilot, Claude extension, etc.)
2. Copy rules to workspace: `.vscode/rules/`
3. Configure extension to use rules as context

### Other IDEs

The markdown format is platform-agnostic and can be adapted to any AI-powered IDE.

## 📖 Documentation

- **[Claude Code Setup](docs/claude/setup.md)** - Complete guide for Claude Code
- **[Cursor IDE Setup](docs/cursor/setup.md)** - Complete guide for Cursor
- **[MCP Configuration](mcp/config.json)** - MCP server configuration reference

## 🔄 Migration from Legacy Structure

### From Old Claude Structure

```bash
# Old: claude/agents/*.md
# New: agents/*.md

# Agents are already migrated
# Update symlinks if using old path
rm ~/.claude/agents
ln -sf "$(pwd)/agents" ~/.claude/agents
```

### From Old Cursor Structure

```bash
# Old: cursor/rules/*.md
# New: rules/*.md

# Rules are already migrated
# Update .cursorrules to point to new location
cat rules/engineer-principles.md > .cursorrules
```

## 🤝 Contributing

### Adding New Agents

1. Create agent file in `agents/` directory
2. Follow the established YAML frontmatter format:

```yaml
---
name: my-agent
description: Agent description with usage examples
model: sonnet
color: blue
tools: ["*"]  # Optional
---

# Agent content in markdown
```

3. Document in this README
4. Add platform-specific setup instructions if needed

### Adding New Rules

1. Create rule file in `rules/` directory
2. Add frontmatter with metadata:

```yaml
---
description: Rule description
globs: ["**/*.ts", "**/*.tsx"]
alwaysApply: true
---

# Rule content in markdown
```

3. Document in this README
4. Test with both Claude Code and Cursor

### Testing Changes

1. Test agents in Claude Code
2. Test rules in Cursor IDE
3. Verify MCP configurations work
4. Update documentation

## 📜 Development Standards

All agents and rules follow these standards:

- **Language**: Portuguese for User Stories and Brazilian standards
- **User Story Format**: "Como [persona], Quero [ação], Para [benefício]"
- **Acceptance Criteria**: BDD format "Dado que / Quando / Então"
- **Definition of Done**: Includes tests, coverage >80%, RBAC, documentation
- **Code Quality**: SOLID, KISS, DRY principles
- **Security**: Input validation, secret management, audit logging

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/your-org/claude-sub-agents/issues)
- **Documentation**: See `docs/` directory for platform-specific guides
- **Updates**: `git pull origin main` to get latest agents and rules

## 📄 License

MIT License - See [LICENSE](LICENSE) for details

---

## 🎓 Learning Resources

### For Claude Code
- [Claude Code Documentation](https://docs.claude.com/claude-code)
- [MCP Protocol](https://modelcontextprotocol.org)

### For Cursor IDE
- [Cursor Documentation](https://cursor.sh/docs)
- [Cursor Rules Guide](https://cursor.directory)

### General
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Agile User Stories](https://www.atlassian.com/agile/project-management/user-stories)
- [BDD Acceptance Criteria](https://cucumber.io/docs/bdd/)

---

**Note**: This repository is designed to be platform-agnostic. Agents and rules work with Claude Code, Cursor IDE, VS Code, and other AI-powered development tools with minimal configuration.

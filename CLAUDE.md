# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Repository Purpose

This repository contains **platform-agnostic AI agents and development rules** designed to work across multiple AI-powered development tools including Claude Code, Cursor IDE, VS Code, and more.

## Repository Structure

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
└── .claude/                   # Claude Code configuration
    └── settings.local.json
```

## Available Agents

### Task Management Agents
- **clickup-refiner**: Converts ClickUp tasks into structured User Stories with acceptance criteria and subtasks for Backend/Frontend/Design/QA teams
- **github-product-owner**: Transforms raw ideas into GitHub issues with proper User Story format, acceptance criteria, and organized subtasks

### Technical Expertise Agents
- **code-reviewer**: Performs comprehensive senior-level code reviews covering SOLID principles, KISS, DRY, security, performance, framework usage, and package auditing
- **nextjs-architecture-expert**: Provides Next.js 14/15 architecture guidance, App Router patterns, Server Components best practices, and performance optimization

## Agent Architecture

All agents follow a standardized markdown format with YAML frontmatter:

```yaml
---
name: agent-name                # Agent identifier for Task tool usage
description: |                  # Detailed description with usage examples
  Agent description here
model: sonnet                   # Model to use (default: sonnet)
color: blue                     # Display color for terminal output
tools: ["*"]                    # Available tools (optional, defaults to all)
---

# Agent content in markdown
```

## Available Rules

Rules are development standards and best practices:

### Core Principles
- **engineer-principles.md**: SOLID, KISS, DRY principles with TypeScript examples
- **security-standards.md**: Security best practices for blockchain applications and secure coding
- **performance-optimization.md**: Performance optimization strategies and profiling techniques

### Framework-Specific
- **nestjs-module-development.md**: NestJS module development standards for enterprise applications
- **blockchain-development.md**: Blockchain development guidelines for smart contracts and Web3

### Operations
- **observability-monitoring.md**: Logging, metrics, and monitoring best practices
- **governance-quality-gates.md**: Quality gates and governance processes

## Rule Format

Rules follow this frontmatter format:

```yaml
---
description: Rule description
globs: ["**/*.ts", "**/*.tsx"]  # File patterns this rule applies to
alwaysApply: true               # Apply rule globally
---

# Rule content in markdown
```

## MCP Server Integration

The repository includes a platform-agnostic MCP configuration in `mcp/config.json`.

### Supported MCP Servers
- **ClickUp**: Task management and refinement (required for clickup-refiner agent)
- **GitHub**: Issue and project management (required for github-product-owner agent)
- **Browser**: Web automation and scraping
- **Filesystem**: Extended file operations (required for code-reviewer agent)

### MCP Configuration Location
- **Global**: `~/.claude/mcp.json`
- **Template**: `mcp/config.json`

## Development Standards

All agents and rules follow these standards:

### Language & Format
- **Language**: Portuguese for User Stories and Brazilian standards
- **User Story Format**: "Como [persona], Quero [ação], Para [benefício]"
- **Acceptance Criteria**: BDD format "Dado que / Quando / Então"

### Definition of Done
- Código revisado (code review)
- Testes unitários, integração e E2E implementados
- Cobertura mínima de testes unitários maior que 80% no backend e frontend
- Frontend com testes de integração e Storybook atualizado
- Logs com parentId implementados
- RBAC implementado
- Documentação atualizada
- Links do Figma e da Wiki incluídos
- Atualizar a wiki após a conclusão

### Code Quality Principles
- **SOLID**: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
- **KISS**: Keep It Simple, Stupid
- **DRY**: Don't Repeat Yourself

### Security Standards
- Input validation and sanitization
- Secret management (never hardcode secrets)
- Secure transaction signing
- Role-based access control (RBAC)
- Comprehensive audit logging

## Working with Agents

### Adding New Agents

When creating a new agent:

1. Create agent file in `agents/` directory with `.md` extension
2. Include YAML frontmatter with required fields:
   - `name`: Agent identifier (kebab-case)
   - `description`: Detailed description with usage examples
   - `model`: Model to use (default: `sonnet`)
   - `color`: Display color (optional)
   - `tools`: Array of allowed tools (optional, defaults to all)

3. Write comprehensive agent instructions in markdown
4. Include examples of when to use the agent
5. Document in README.md
6. Test agent functionality

### Adding New Rules

When creating a new rule:

1. Create rule file in `rules/` directory with `.md` extension
2. Include YAML frontmatter:
   - `description`: Clear description of the rule
   - `globs`: Array of file patterns (e.g., `["**/*.ts", "**/*.tsx"]`)
   - `alwaysApply`: Boolean (true if rule applies globally)

3. Write comprehensive rule documentation with examples
4. Include both ❌ BAD and ✅ GOOD examples
5. Document in README.md
6. Test with both Claude Code and Cursor IDE

### Updating MCP Configuration

When adding or updating MCP servers:

1. Update `mcp/config.json` with new server configuration
2. Document required environment variables
3. Update both `docs/claude/setup.md` and `docs/cursor/setup.md`
4. Test MCP server integration

## Repository Management

### Symlink Configuration

The agents directory is designed to be symlinked to the global Claude configuration:

```bash
~/.claude/agents -> /path/to/claude-sub-agents/agents
```

This allows global access to agents across all Claude Code sessions.

### Legacy Directories

The `claude/` and `cursor/` directories are **DEPRECATED** and maintained for backward compatibility:
- `claude/agents/` → Use `agents/` instead
- `cursor/rules/` → Use `rules/` instead

Do not create new files in these directories.

### File Naming Conventions

- **Agents**: Use kebab-case (e.g., `code-reviewer.md`, `clickup-refiner.md`)
- **Rules**: Use kebab-case (e.g., `engineer-principles.md`, `security-standards.md`)
- **Docs**: Use kebab-case for directories, `setup.md` for guides

## Testing Changes

When making changes to agents or rules:

1. **Test in Claude Code**:
   - Verify agent can be invoked via Task tool
   - Confirm agent follows instructions correctly
   - Test with real-world examples

2. **Test in Cursor IDE**:
   - Create `.cursorrules` with rule content
   - Verify rule is applied correctly
   - Test with project-specific scenarios

3. **Test MCP Integration**:
   - Verify MCP servers can be loaded
   - Test tool invocations
   - Confirm environment variables work

4. **Update Documentation**:
   - Update README.md with changes
   - Update platform-specific docs if needed
   - Add examples and usage guides

## Platform Compatibility

This repository is designed to be **platform-agnostic**:

### Claude Code
- Agents are loaded from `~/.claude/agents` via symlink
- MCP servers configured in `~/.claude/mcp.json`
- Rules can be referenced in project `CLAUDE.md` files

### Cursor IDE
- Rules are copied to `.cursorrules` or `.cursor/rules/`
- Agents can be used as context in `.cursorrules`
- MCP support is experimental via `.cursor/mcp.json`

### VS Code
- Rules copied to workspace `.vscode/rules/`
- Agents used via AI extension configuration
- MCP support depends on extension

### Other IDEs
- Markdown format is universal
- Adapt configuration for specific IDE
- Follow platform-specific documentation

## Best Practices

### Agent Development
- Keep agents focused on single responsibility
- Include comprehensive examples
- Document required MCP servers
- Test thoroughly before committing

### Rule Development
- Provide both bad and good examples
- Include TypeScript/JavaScript code samples
- Apply to specific file patterns with `globs`
- Test with real projects

### Documentation
- Keep README.md up to date
- Maintain platform-specific guides
- Include migration instructions
- Add troubleshooting sections

### Version Control
- Commit agents and rules separately
- Use descriptive commit messages
- Tag releases with version numbers
- Maintain changelog

## Contributing

To contribute to this repository:

1. Fork the repository
2. Create a feature branch
3. Add/update agents or rules following the standards
4. Test changes with multiple platforms
5. Update documentation
6. Create pull request with detailed description

## Support

- **Issues**: Use GitHub Issues for bug reports and feature requests
- **Documentation**: See `docs/` directory for platform-specific guides
- **Updates**: Pull latest changes regularly with `git pull origin main`

---

**Note**: This repository is designed to work seamlessly with Claude Code, Cursor IDE, VS Code, and other AI-powered development tools. All configurations and agents are platform-agnostic by design.

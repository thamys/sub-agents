# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains centralized Claude Code sub-agents for task management, project organization, and technical expertise. The agents are stored in the `agents/` directory and symlinked to `~/.claude/agents` for global access.

## Available Agents

### Task Management Agents
- **clickup-refiner**: Converts ClickUp tasks into structured User Stories with acceptance criteria and subtasks for Backend/Frontend/Design/QA teams
- **github-product-owner**: Transforms raw ideas into GitHub issues with proper User Story format, acceptance criteria, and organized subtasks

### Technical Expertise Agents
- **nextjs-architecture-expert**: Provides Next.js 14/15 architecture guidance, App Router patterns, Server Components best practices, and performance optimization

## Agent Architecture

All agents follow a standardized markdown format with YAML frontmatter:
- **name**: Agent identifier for Task tool usage
- **description**: Usage context and examples
- **model**: sonnet (default)
- **color**: Display color for terminal output
- **tools**: Available tools (optional, defaults to all)

## Agent Integration

Agents are designed to work with MCP (Model Context Protocol) servers for external service integration:
- ClickUp MCP server for task management operations
- GitHub MCP server for repository and project management
- Browser MCP server for web automation

## Development Standards

All agents follow Portuguese localization and specific development standards:
- User Stories format: "Como [persona], Quero [ação], Para [benefício]"
- BDD acceptance criteria: "Dado que / Quando / Então" pattern
- Definition of Done includes: code review, unit/integration/E2E tests, >80% coverage, RBAC, documentation updates, and wiki maintenance

## Repository Management

The agents directory is symlinked to the global Claude configuration:
```bash
~/.claude/agents -> /Users/thamys/Codes/claude-sub-agents/agents
```

When adding new agents:
1. Create agent markdown file in `agents/` directory
2. Follow the established YAML frontmatter format
3. Include comprehensive description with usage examples
4. Test agent functionality before committing
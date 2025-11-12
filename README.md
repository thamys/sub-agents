# AI Agents & Rules - Agnostic Configuration

This repository contains a centralized collection of **AI agents** and **development rules** designed to work across multiple AI-powered development tools including Claude Code, Cursor IDE, VS Code with AI extensions, and more.

## 📖 Table of Contents

- [Purpose](#-purpose)
- [Key Highlights](#-key-highlights)
- [Repository Structure](#-repository-structure)
- [Quick Start](#-quick-start)
- [Available Agents](#-available-agents)
  - [Task Management Agents](#task-management-agents)
  - [Technical Expertise Agents](#technical-expertise-agents)
  - [Software Cycle Agents (Spec Coding)](#-software-cycle-agents-spec-coding)
- [Available Rules](#-available-rules)
- [MCP Server Configuration](#-mcp-server-configuration)
- [Platform-Specific Setup](#-platform-specific-setup)
- [Documentation](#-documentation)
- [Working with Multiple Projects](#-working-with-multiple-projects)
- [Best Practices](#-best-practices)
- [Contributing](#-contributing)
- [Development Standards](#-development-standards)
- [Support](#-support)
- [Learning Resources](#-learning-resources)

---

## 🎯 Purpose

Provide a unified, platform-agnostic set of AI-powered development tools:
- **Agents**: 15+ specialized AI assistants for specific tasks
- **Rules**: 7 comprehensive development standards and best practices
- **MCP Configs**: Model Context Protocol server configurations
- **Spec Coding Lifecycle**: Complete methodology for deterministic software development

## ✨ Key Highlights

### 🤖 Agent Categories

- **Task Management** (2 agents): Convert tasks to User Stories, manage GitHub issues
- **Code Review** (4 agents): Comprehensive reviews for NestJS, Next.js, and general code
- **Architecture** (2 agents): Next.js and solution architecture expertise
- **Spec Coding Lifecycle** (7 agents): Complete software development workflow from requirements to deployment

### 📋 Rule Categories

- **Core Principles**: SOLID, KISS, DRY with TypeScript examples
- **Framework-Specific**: NestJS modules, blockchain development
- **Operations**: Observability, monitoring, governance, quality gates
- **Security & Performance**: Standards and optimization strategies

### 🔄 Spec Coding Methodology

A deterministic approach to software development:
1. ✅ **Requirements Analysis** → Structured specifications
2. 🏗️ **Architecture Design** → Technical blueprints
3. 💻 **Implementation** → Backend + Frontend code
4. 🧪 **Testing & QA** → Comprehensive test suites
5. 📚 **Documentation** → Auto-generated docs
6. 🔍 **Code Review** → Spec compliance verification
7. 🎯 **Traceability** → Every feature linked to requirements

## 📁 Repository Structure

```
sub-agents/
├── agents/                    # 🤖 AI agent definitions
│   ├── Task Management Agents
│   │   ├── clickup-refiner.md
│   │   └── github-product-owner.md
│   │
│   ├── Code Review Agents
│   │   ├── code-reviewer.md
│   │   ├── code-reviewer-sc.md
│   │   ├── nestjs-ddd-cqrs-reviewer.md
│   │   └── nextjs-frontend-reviewer.md
│   │
│   ├── Architecture Experts
│   │   ├── nextjs-architecture-expert.md
│   │   └── arquitetura-de-solucao-sc.md
│   │
│   └── Software Cycle Agents (Spec Coding)
│       ├── analise-de-requisitos-sc.md
│       ├── arquitetura-de-solucao-sc.md
│       ├── implementacao-backend-nest-blockchain-sc.md
│       ├── implementacao-frontend-next-sc.md
│       ├── implementacao-de-testes-e-qa-sc.md
│       ├── geracao-e-atualizaca-de-documentacao-sc.md
│       └── code-reviewer-sc.md
│
├── rules/                     # 📋 Development rules and standards
│   ├── engineer-principles.md
│   ├── security-standards.md
│   ├── performance-optimization.md
│   ├── nestjs-module-development.md
│   ├── blockchain-development.md
│   ├── observability-monitoring.md
│   └── governance-quality-gates.md
│
├── mcp/                       # 🔌 MCP server configurations
│   ├── config.json
│   └── servers/              # MCP server implementations
│
├── docs/                      # 📚 Platform-specific documentation
│   ├── claude/
│   │   └── setup.md          # Claude Code setup guide
│   └── cursor/
│       └── setup.md          # Cursor IDE setup guide
│
├── .claude/                   # Claude Code configuration
│   └── settings.local.json
│
├── .env.example              # Environment variable template
├── .gitignore                # Git ignore rules
├── README.md                 # This file
├── CLAUDE.md                 # Claude Code project instructions
└── feature.md                # Feature documentation
```

## 🚀 Quick Start

### For Claude Code Users

```bash
# 1. Clone repository
git clone https://github.com/your-org/sub-agents.git
cd sub-agents

# 2. Setup symlink
mkdir -p ~/.claude
ln -sf "$(pwd)/agents" ~/.claude/agents

# 3. Configure MCP servers (optional)
cp mcp/config.json ~/.claude/mcp.json
# Edit ~/.claude/mcp.json and add your API keys

# 4. Copy environment template
cp .env.example .env
# Edit .env with your API keys
```

**Detailed Instructions**: [docs/claude/setup.md](docs/claude/setup.md)

### For Cursor IDE Users

```bash
# 1. Clone repository
git clone https://github.com/your-org/sub-agents.git
cd sub-agents

# 2. Copy rules to your project (or use globally)
cd ~/your-project
cp ~/path/to/sub-agents/rules/*.md .cursor/rules/

# 3. Create .cursorrules file
cat rules/engineer-principles.md rules/security-standards.md > .cursorrules
```

**Detailed Instructions**: [docs/cursor/setup.md](docs/cursor/setup.md)

## 🤖 Available Agents

Agents are specialized AI assistants that perform specific tasks.

### Quick Reference

| Agent Category | Agent Name | Purpose | Primary Use Case |
|---|---|---|---|
| **Task Management** | clickup-refiner | Convert ClickUp tasks to User Stories | Task refinement |
| | github-product-owner | Transform ideas into GitHub issues | Issue creation |
| **Code Review** | code-reviewer | Comprehensive senior-level review | Full code review |
| | code-reviewer-sc | Spec compliance review | Verify against requirements |
| | nestjs-ddd-cqrs-reviewer | NestJS DDD/CQRS review | Backend architecture review |
| | nextjs-frontend-reviewer | Next.js best practices review | Frontend code review |
| **Architecture** | nextjs-architecture-expert | Next.js 14/15 guidance | Architecture decisions |
| | arquitetura-de-solucao-sc | Solution architecture design | System design |
| **Spec Coding** | analise-de-requisitos-sc | Requirements analysis | Phase 1: Requirements |
| | arquitetura-de-solucao-sc | Architecture design | Phase 2: Architecture |
| | implementacao-backend-nest-blockchain-sc | Backend implementation | Phase 3: Backend code |
| | implementacao-frontend-next-sc | Frontend implementation | Phase 4: Frontend code |
| | implementacao-de-testes-e-qa-sc | Testing & QA | Phase 5: Test generation |
| | geracao-e-atualizaca-de-documentacao-sc | Documentation | Phase 6: Docs |
| | code-reviewer-sc | Compliance review | Phase 7: Review |

---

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

#### nextjs-frontend-reviewer
Specialized reviewer for Next.js frontend codebases focusing on React best practices, component architecture, and Next.js patterns.

**Usage in Claude Code**:
```
"Review my Next.js components for best practices"
```

**Review Areas**:
- React component patterns and hooks
- Next.js App Router compliance
- State management best practices
- Performance and rendering optimization
- TypeScript usage
- Accessibility standards

---

#### nestjs-ddd-cqrs-reviewer
Enterprise-level reviewer for NestJS applications following DDD (Domain-Driven Design) and CQRS (Command Query Responsibility Segregation) patterns.

**Usage in Claude Code**:
```
"Review my NestJS module for DDD and CQRS compliance"
```

**Review Aspects**:
- CQRS pattern implementation (Commands, Queries, Handlers)
- DDD principles (Aggregates, Entities, Value Objects)
- Event-driven architecture
- Repository pattern usage
- Module organization and boundaries
- Dependency injection best practices
- Testing strategies for CQRS

---

## 🔄 Software Cycle Agents (Spec Coding)

The **Spec Coding (SC)** agents follow a deterministic, specification-driven approach to software development, differing from improvisational coding ("vibe coding"). These agents form a complete software development lifecycle.

### Philosophy

All SC agents follow these principles:
- **Spec-first approach**: Start with detailed specifications before coding
- **Chain-of-thought**: Structured thinking process documented
- **Critic-loop**: Self-review and correction cycles
- **Traceability**: Every requirement has an ID tracked through all phases
- **Deterministic**: Repeatable, predictable outcomes
- **Guard rails**: Stop and ask when ambiguous, never assume

### Lifecycle Phases

#### 1. analise-de-requisitos-sc
**Requirements Analysis Agent** - Gathers and refines functional and non-functional requirements as the foundation for engineering.

**Usage in Claude Code**:
```
"Analyze requirements from PROJETO.TXT and generate requirements document"
```

**Inputs**:
- Project specification files (PROJETO.TXT)
- Supporting materials (images, diagrams)

**Outputs**:
- `1-genai-requisitos.md` with:
  - Executive summary
  - System objectives
  - Functional specifications (User Stories with IDs)
  - Non-functional requirements (NFRs)
  - Mermaid diagrams
  - Technical justifications
  - Component matrix
  - Interface documentation

**Process**:
1. Contextualize and clarify specifications
2. Decompose into activities (specify, plan, break down, implement)
3. Use chain-of-thought for structured analysis
4. Apply critic-loop for self-review
5. Ensure full traceability with requirement IDs

---

#### 2. arquitetura-de-solucao-sc
**Solution Architecture Agent** - Designs technical architecture based on analyzed requirements.

**Usage in Claude Code**:
```
"Design solution architecture from requirements document"
```

**Outputs**:
- `2-genai-arquitetura.md` with:
  - Architecture vision and patterns
  - System components and boundaries
  - Technology stack decisions
  - Integration patterns
  - Data models and schemas
  - Security architecture
  - Deployment strategy

**Key Activities**:
- Map requirements to architectural components
- Define module boundaries (DDD bounded contexts)
- Select appropriate patterns (CQRS, Event Sourcing, etc.)
- Design data flow and state management
- Plan for scalability and resilience

---

#### 3. implementacao-backend-nest-blockchain-sc
**Backend Implementation Agent** - Implements NestJS backend with blockchain integration following spec coding principles.

**Usage in Claude Code**:
```
"Implement backend module based on architecture specification"
```

**Focus Areas**:
- NestJS module implementation with CQRS
- Domain-Driven Design patterns
- Blockchain integration (Fireblocks, smart contracts)
- Event-driven architecture
- Repository pattern and Prisma ORM
- Authentication and authorization
- API documentation (OpenAPI/Swagger)

**Outputs**:
- Production-ready NestJS code
- Unit and integration tests
- API documentation
- Migration scripts

---

#### 4. implementacao-frontend-next-sc
**Frontend Implementation Agent** - Implements Next.js frontend following specification and architecture.

**Usage in Claude Code**:
```
"Implement frontend components from design specs"
```

**Focus Areas**:
- Next.js App Router patterns
- React Server Components
- Client-side state management
- Form validation with React Hook Form + Zod
- API integration with React Query
- Accessibility compliance
- Responsive design with Tailwind CSS

**Outputs**:
- Production-ready Next.js components
- Component tests
- Storybook documentation (if applicable)
- Performance optimizations

---

#### 5. implementacao-de-testes-e-qa-sc
**Testing & QA Implementation Agent** - Creates comprehensive test suites and QA documentation.

**Usage in Claude Code**:
```
"Generate test suite for the authentication module"
```

**Test Coverage**:
- Unit tests (Jest)
- Integration tests
- E2E tests (Playwright/Cypress)
- API tests (Supertest)
- Performance tests
- Security tests

**Quality Standards**:
- >80% code coverage
- Test pyramid compliance
- BDD-style acceptance tests
- Continuous integration ready

---

#### 6. geracao-e-atualizaca-de-documentacao-sc
**Documentation Generation Agent** - Creates and maintains project documentation throughout the lifecycle.

**Usage in Claude Code**:
```
"Generate API documentation for the user module"
```

**Documentation Types**:
- API documentation (OpenAPI)
- Architecture diagrams (Mermaid)
- User guides
- Developer onboarding
- Deployment guides
- Change logs
- Technical decisions (ADRs)

**Outputs**:
- Markdown documentation
- Inline code comments
- README files
- Wiki pages

---

#### 7. code-reviewer-sc
**Spec Coding Code Reviewer** - Reviews code for compliance with specifications and spec coding principles.

**Usage in Claude Code**:
```
"Review implementation against requirements document"
```

**Review Criteria**:
- Spec compliance (does code match requirements?)
- Traceability (can features be traced to requirement IDs?)
- Pattern adherence (CQRS, DDD, etc.)
- Test coverage
- Documentation completeness
- Code quality standards

**Output Format**:
- Compliance report
- Gap analysis
- Recommendations with requirement references
- Traceability matrix

---

### Spec Coding Workflow

The SC agents follow a sequential workflow, with each phase building on the previous one:

```mermaid
graph TD
    A[📄 PROJETO.TXT] --> B[1. analise-de-requisitos-sc]
    B --> C[📄 1-genai-requisitos.md]
    C --> D[2. arquitetura-de-solucao-sc]
    D --> E[📄 2-genai-arquitetura.md]
    E --> F{Implementation Phase}

    F --> G[3. implementacao-backend-nest-blockchain-sc]
    F --> H[4. implementacao-frontend-next-sc]

    G --> I[Backend Code + Tests]
    H --> J[Frontend Code + Tests]

    I --> K[5. implementacao-de-testes-e-qa-sc]
    J --> K

    K --> L[Test Suites + QA]
    L --> M[6. geracao-e-atualizaca-de-documentacao-sc]
    M --> N[📚 Documentation]

    N --> O[7. code-reviewer-sc]
    I --> O
    J --> O

    O --> P{Review Pass?}
    P -->|No| Q[Fix Issues]
    Q --> O
    P -->|Yes| R[✅ Production Ready]

    style A fill:#e1f5ff
    style C fill:#e1f5ff
    style E fill:#e1f5ff
    style N fill:#e1f5ff
    style R fill:#d4edda
    style O fill:#fff3cd
    style P fill:#fff3cd
```

**Workflow Steps:**

1. **Requirements Analysis** → Analyze specifications and generate requirements document
2. **Solution Architecture** → Design system architecture from requirements
3. **Backend Implementation** → Build NestJS backend with blockchain integration
4. **Frontend Implementation** → Build Next.js frontend (parallel with backend)
5. **Testing & QA** → Generate comprehensive test suites
6. **Documentation** → Create and update all documentation
7. **Code Review** → Review for spec compliance and quality
8. **Iterate** → Fix issues and repeat review until approved

**Key Benefits:**
- **Traceability**: Every feature traces back to a requirement ID
- **Quality Gates**: Each phase has clear completion criteria
- **Deterministic**: Same inputs produce consistent outputs
- **Maintainable**: Documentation and tests generated alongside code
- **Reviewable**: Clear specs make reviews objective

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

## 🔄 Working with Multiple Projects

### Using Agents Globally

Once you've set up the symlink to `~/.claude/agents`, all agents are available in any Claude Code session:

```bash
# In any project
cd ~/my-project
claude
# Agents are automatically available
```

### Using Rules Per-Project

Rules can be applied globally or per-project:

```bash
# Global rules (apply to all projects)
cat ~/sub-agents/rules/engineer-principles.md > ~/.cursorrules

# Per-project rules (project-specific)
cd ~/my-project
cat ~/sub-agents/rules/nestjs-module-development.md > .cursorrules
```

### Combining Agents and Rules

You can reference rules within your agent prompts for consistent behavior:

```
"Review this code using engineer-principles.md and security-standards.md"
```

## 💡 Best Practices

### Using Agents Effectively

**1. Be Specific with Context**
```bash
# Good
"Use code-reviewer agent to review src/auth/auth.service.ts for security vulnerabilities"

# Better
"Use code-reviewer agent to review the JWT authentication implementation in src/auth/auth.service.ts,
focusing on token expiration, refresh token handling, and security best practices"
```

**2. Chain Agents for Complex Tasks**
```bash
# Step 1: Requirements
"Use analise-de-requisitos-sc to analyze PROJETO.TXT"

# Step 2: Architecture
"Use arquitetura-de-solucao-sc with 1-genai-requisitos.md"

# Step 3: Implementation
"Use implementacao-backend-nest-blockchain-sc to implement the user module from 2-genai-arquitetura.md"
```

**3. Combine Agents and Rules**
```bash
"Review this code with nestjs-ddd-cqrs-reviewer agent,
applying engineer-principles.md and security-standards.md rules"
```

**4. Use Task Management Agents Early**
```bash
# Refine requirements before development
"Use clickup-refiner to convert this ClickUp task into structured User Stories before we start coding"

# Create organized issues
"Use github-product-owner to create GitHub issues for the entire feature breakdown"
```

### When to Use Which Agent

**For New Features:**
1. Start with `analise-de-requisitos-sc` (if using Spec Coding approach)
2. Design with `arquitetura-de-solucao-sc`
3. Implement with `implementacao-backend-nest-blockchain-sc` or `implementacao-frontend-next-sc`
4. Test with `implementacao-de-testes-e-qa-sc`
5. Document with `geracao-e-atualizaca-de-documentacao-sc`
6. Review with `code-reviewer-sc`

**For Code Reviews:**
- General review: `code-reviewer`
- NestJS/DDD/CQRS: `nestjs-ddd-cqrs-reviewer`
- Next.js frontend: `nextjs-frontend-reviewer`
- Spec compliance: `code-reviewer-sc`

**For Architecture Questions:**
- Next.js: `nextjs-architecture-expert`
- System design: `arquitetura-de-solucao-sc`

**For Task Management:**
- ClickUp workflow: `clickup-refiner`
- GitHub workflow: `github-product-owner`

### Common Patterns

#### Pattern 1: Spec-First Development
```bash
1. Analyze requirements → analise-de-requisitos-sc
2. Design architecture → arquitetura-de-solucao-sc
3. Implement backend → implementacao-backend-nest-blockchain-sc
4. Implement frontend → implementacao-frontend-next-sc
5. Generate tests → implementacao-de-testes-e-qa-sc
6. Review code → code-reviewer-sc
```

#### Pattern 2: Refactoring Existing Code
```bash
1. Review current code → code-reviewer or nestjs-ddd-cqrs-reviewer
2. Identify issues and improvements
3. Apply rules → engineer-principles.md, security-standards.md
4. Re-implement problematic areas
5. Review again to verify improvements
```

#### Pattern 3: Feature Enhancement
```bash
1. Refine task → clickup-refiner or github-product-owner
2. Review architecture impact → nextjs-architecture-expert or arquitetura-de-solucao-sc
3. Implement changes with appropriate agent
4. Generate/update tests → implementacao-de-testes-e-qa-sc
5. Update docs → geracao-e-atualizaca-de-documentacao-sc
```

---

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

- **Issues**: Create an issue in the repository for bugs or feature requests
- **Documentation**: See `docs/` directory for platform-specific guides
- **Updates**: Run `git pull origin main` to get the latest agents and rules
- **Questions**: Check existing agents and rules for examples before creating new ones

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

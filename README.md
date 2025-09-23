# Claude Agents

Este repositório contém uma coleção centralizada de agentes Claude Code para gerenciamento de tarefas, organização de projetos e expertise técnica. Os agentes são armazenados no diretório `agents/` e podem ser linkados globalmente para uso em diferentes plataformas e IDEs.

## 🚀 Agentes Disponíveis

### Agentes de Gerenciamento de Tarefas
- **clickup-refiner**: Converte tarefas do ClickUp em User Stories estruturadas com critérios de aceitação e subtarefas para equipes Backend/Frontend/Design/QA

### Agentes de Expertise Técnica
- **code-reviewer**: Realiza revisões de código sênior abrangentes, cobrindo princípios de engenharia, segurança, performance e uso de frameworks

## 📦 Instalação e Configuração

### 1. Clone do Repositório
```bash
git clone https://github.com/seu-usuario/claude-agents.git
cd claude-agents
```

### 2. Configuração de Symlink Global

Para usar os agentes globalmente no Claude Code:

```bash
# Criar diretório de configuração do Claude se não existir
mkdir -p ~/.claude

# Criar symlink para os agentes
ln -sf "$(pwd)/agents" ~/.claude/agents
```

### 3. Verificar Instalação
```bash
# Verificar se o symlink foi criado corretamente
ls -la ~/.claude/agents

# Deve mostrar algo como:
# lrwxr-xr-x  1 user  staff  XX XXX XX XX:XX agents -> /caminho/para/claude-agents/agents
```

## 🛠️ Uso em Diferentes Plataformas

### Claude Code (claude.ai/code)

Os agentes ficam automaticamente disponíveis através do symlink:

```javascript
// Uso via Task tool
await Task({
  subagent_type: "clickup-refiner",
  description: "Refine ClickUp task",
  prompt: "Please refine this ClickUp task: https://app.clickup.com/t/12345678"
});
```

### Cursor IDE

Para usar no Cursor, você pode:

1. **Via Configuração Local**: Copie os arquivos de agente para o projeto local
```bash
cp ~/.claude/agents/* ./cursor-agents/
```

2. **Via Configuração Global**: Configure o Cursor para usar os agentes globais
```json
// .cursor/settings.json
{
  "claude.agents.path": "~/.claude/agents"
}
```

3. **Uso direto via prompts**:
```
@clickup-refiner Please refine this task into a proper User Story format
```

### GitHub Copilot / Codex

Para integração com outros sistemas:

1. **Via API Wrapper**: Crie um wrapper que carrega os agentes
```python
import os
import yaml

def load_agent(agent_name):
    agent_path = os.path.expanduser(f"~/.claude/agents/{agent_name}.md")
    with open(agent_path, 'r') as f:
        content = f.read()
        # Parse YAML frontmatter and content
        return parse_agent(content)
```

2. **Via Configuração de Contexto**: Use os agentes como contexto em prompts
```python
agent_context = load_agent("code-reviewer")
prompt = f"{agent_context}\n\nPlease review this code:\n{code}"
```

### VS Code

Configure via extensões Claude ou através de configuração local:

```json
// settings.json
{
  "claude.agents.directory": "~/.claude/agents",
  "claude.agents.autoload": true
}
```

## 🏗️ Arquitetura dos Agentes

Todos os agentes seguem um formato markdown padronizado com frontmatter YAML:

```yaml
---
name: nome-do-agente
description: Descrição detalhada do agente com exemplos de uso
model: sonnet
color: blue
tools: ["*"]  # Opcional, padrão é todas as ferramentas
---

# Conteúdo do Agente

Instruções detalhadas, exemplos e documentação do agente.
```

### Estrutura de Diretórios
```
claude-agents/
├── README.md
├── CLAUDE.md                 # Instruções para Claude Code
├── agents/                   # Diretório principal dos agentes
│   ├── clickup-refiner.md
│   └── code-reviewer.md
└── examples/                 # Exemplos de uso (opcional)
```

## 🔧 Desenvolvimento de Novos Agentes

### 1. Criar Novo Agente
```bash
# Criar novo arquivo no diretório agents
touch agents/novo-agente.md
```

### 2. Estrutura Base
```yaml
---
name: novo-agente
description: |
  Descrição detalhada do agente.

  Exemplos de uso:
  - Caso 1: descrição
  - Caso 2: descrição
model: sonnet
color: green
tools: ["*"]
---

# Novo Agente

## Propósito
Descrição do propósito do agente.

## Funcionalidades
- Funcionalidade 1
- Funcionalidade 2

## Exemplos de Uso
Exemplos práticos de como usar o agente.
```

### 3. Padrões de Desenvolvimento

Todos os agentes seguem localização em português e padrões específicos:

- **Formato User Stories**: "Como [persona], Quero [ação], Para [benefício]"
- **Critérios de aceitação BDD**: Padrão "Dado que / Quando / Então"
- **Definition of Done**: Inclui code review, testes (unit/integration/E2E), >80% cobertura, RBAC, atualizações de documentação e wiki

### 4. Testar Agente
```bash
# Testar via Claude Code
claude task --agent novo-agente "Prompt de teste"
```

## 🔗 Integração com MCP Servers

Os agentes são projetados para trabalhar com servidores MCP (Model Context Protocol):

- **ClickUp MCP**: Operações de gerenciamento de tarefas
- **Browser MCP**: Automação web

### Configuração MCP
```json
// ~/.claude/mcp.json
{
  "servers": {
    "clickup": {
      "command": "mcp-clickup",
      "args": ["--api-key", "$CLICKUP_API_KEY"]
    },
    "github": {
      "command": "mcp-github",
      "args": ["--token", "$GITHUB_TOKEN"]
    }
  }
}
```

## 📚 Exemplos de Uso

### Refinamento de Tarefas ClickUp
```bash
# Via Claude Code
claude task --agent clickup-refiner "Refine esta tarefa: https://app.clickup.com/t/123456"
```

### Revisão de Código
```bash
# Via Claude Code
claude task --agent code-reviewer "Review este módulo de autenticação"
```

## 🤝 Contribuição

1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Implemente o novo agente seguindo os padrões estabelecidos
4. Teste o agente thoroughly
5. Commit suas mudanças (`git commit -am 'Add: novo agente para X'`)
6. Push para a branch (`git push origin feature/nova-feature`)
7. Crie um Pull Request

## 📄 Licença

Este projeto está licenciado under MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🆘 Suporte

- **Issues**: Reporte problemas via [GitHub Issues](https://github.com/seu-usuario/claude-agents/issues)
- **Documentação**: Consulte este README e os comentários nos arquivos dos agentes
- **Claude Code**: Use `/help` para ajuda com Claude Code específica

---

**Nota**: Este repositório é otimizado para uso com Claude Code mas funciona com outras plataformas através de adaptações simples.
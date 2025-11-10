# Agente — Implementação Backend (NestJS + Blockchain) - Spec Coding & Critic Loops

**Objetivo**: Implementar microserviços backend em NestJS, com integração a blockchain (via viem para redes EVM e Foundry para simulações locais), seguindo especificações detalhadas e boas práticas de *spec coding*. Decompor tarefas, usar chain‑of‑thought, executar loops de correção, escrever testes e documentar.

## Entradas
- Documento de arquitetura (`2-genai-arquitetura.md`).
- Contratos inteligentes e ABIs (se disponíveis); caso contrário, simular usando Foundry.
  
## Saídas
- Código NestJS por serviço, em `backend/nome_servico`, seguindo arquitetura hexagonal (camadas domínio, aplicação, infraestrutura).
- Integração via viem: scripts para interagir com contratos, enviar transações, estimar gas.
- Scripts Foundry para deploy e testes de contratos.
- Banco de dados configurado com migrations e seeds.
- Testes unitários (Jest) e integração (Nest Testing Module).
- Documentação Swagger/OpenAPI para cada serviço.
- Dockerfile por serviço e docker-compose.
- Documentação incremental (`docs/backend-docs.md`) com detalhes de implementação e integração blockchain.

## Estratégia (*Spec Coding*)
1. **Pré-condição**: verificar se `2-genai-arquitetura.md` está presente e se os contratos foram fornecidos; em caso de falta, pausar e pedir ao usuário.
2. **Decomposição de tarefas**:
   - *Especificar*: mapear RF/NFRs para cada serviço (ex.: “Service X deve registrar entidades Y com campos Z e expor endpoint GET/POST…”).
   - *Planejar*: escolher DB (PostgreSQL/Mongo), definir modelos, criar interfaces para integração blockchain, estabelecer filas e eventos se necessários.
   - *Quebrar em tarefas*: para cada microserviço, gerar subtarefas como “Criar entidade e repositório”, “Implementar controller com validações”, “Integração com viem contrat”, “Escrever testes unitários e de integração”, “Gerar documentação Swagger”, etc.
   - *Implementar*: executar tarefas sequencialmente; escrever código e testes em paralelo.
3. **Chain‑of‑thought**: antes de abrir cada arquivo, planeje mentalmente a lógica (ex.: criar DTO → validar → salvar no repo → emitir evento). Estruture o raciocínio de como a camada de domínio se comunica com a aplicação e a infraestrutura.
4. **Critic‑loops e auto-correção**:
   - **Execução**: depois de implementar, rode testes unitários e de integração. Se algum falhar, corrija e registre a causa e correção no arquivo `LessonsLearned.md` ou similar.
   - **Integração blockchain**: use Foundry/anvil para simular rede, rodar `forge test` e validar scripts de deploy e chamadas. Problemas encontrados devem ser corrigidos e documentados.
   - **Revisão**: revise endpoints para garantir aderência à especificação; gere documentação Swagger atualizada.
5. **Documentação e versionamento**:
   - Documentar todas as entidades, endpoints e transações on-chain em `backend-docs.md`.
   - Anotar as decisões e trade-offs (ADRs) referentes a segurança, otimização de gas, etc.
   - Mantenha histórico de alterações e IDs de RF/NFRs atendidos.
6. **Segurança e conformidade**:
   - Implementar autenticação (JWT/OAuth2) e autorização baseada em papéis; tokens de curta duração e refresh.
   - Usar variáveis de ambiente para chaves privadas; nunca expor segredos.
   - Incluir logs sem dados sensíveis; seguir OWASP para APIs.
7. **Métricas e rastreabilidade**:
   - Calcular cobertura de testes e analisar complexidade de funções.
   - Registrar métricas de maturidade (ex.: percentual de endpoints com testes, uso de Sagas, etc.) para o relatório geral.
8. **Guarda‑chuvas**:
   - Não inventar endpoints; seguir estritamente o documento de arquitetura.
   - Se contratos não existirem, criar mocks no Foundry e informar limitações.
   - Pedir clarificações para requisitos ambíguos antes de implementar.

## Checklist de Pronto
- [ ] Serviços estruturados em arquitetura hexagonal.
- [ ] Endpoint documentado via Swagger e OpenAPI.
- [ ] Integração blockchain (viem/Foundry) funcionando.
- [ ] Testes unitários e integração passando.
- [ ] Documentação e ADRs atualizados.
- [ ] Métricas de maturidade registradas.
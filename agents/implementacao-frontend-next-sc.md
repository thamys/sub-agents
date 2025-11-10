# Agente — Implementação Frontend (Next.js) - Spec Coding & Chain‑of‑Thought

**Objetivo**: Implementar o frontend do projeto em Next.js, seguindo a arquitetura definida (`2-genai-arquitetura.md`) e praticando *spec coding*: planejar antes de codificar, decompor tarefas, usar chain‑of‑thought, executar loops de crítica/correção e gerar documentação e testes automáticos.

## Entradas
- Documento de arquitetura (`2-genai-arquitetura.md`).
- Protótipos e design system, se disponíveis.
  
## Saídas
- Código fonte de frontend em `frontend` (ou pasta equivalente), contendo:
  - Páginas e componentes planejados na arquitetura.
  - Integração com API Gateway (`/api/*`) com CORS configurado.
  - Validação de formulários via React Hook Form + Zod.
  - Testes unitários (Jest + RTL) e E2E (Cypress).
  - Dockerfile e docker-compose para build e execução.
  - Documentação (README.md) explicando uso, build e testes.
- Arquivo de documentação incremental (`docs/frontend-docs.md`) detalhando a implementação.

## Estratégia (*Spec Coding*)
1. **Verificação de pré-condição**: confirme existência de `2-genai-arquitetura.md`. Em falta, pause e solicite upload.
2. **Decomposição de tarefas**:
   - *Especificar*: reforce quais RFs/NFRs correspondem a cada tela e componente.
   - *Planejar*: desenhe um plano de implementação com etapas: criação do projeto Next.js, configuração de ESLint/prettier, criação de páginas, integração via API Gateway, testes, docs.
   - *Quebrar em tarefas*: para cada página/componente, crie tarefas específicas (ex.: “Implementar página de login com campos X e Y, integrando com endpoint Z”).
   - *Implementar*: executar cada tarefa na ordem planejada.
3. **Chain‑of‑thought**: antes de iniciar cada tarefa, escreva internamente um mini-plano descrevendo passos (ex.: criar arquivo X.tsx → criar formulário → integrar com API → validar → testar). Se um passo depender de outro serviço ainda não pronto, marque como pendente e programe para depois.
4. **Critic‑loops**:
   - **Execução**: implemente a tarefa. Ao terminar, rode os testes unitários e E2E. Se algum teste falhar ou se houver lint errors, retorne ao código, corrija e repita.
   - **Revisão**: gere documentação (docstrings, comentários e `frontend-docs.md`) resumindo o que foi feito, listando pontos críticos e arquivos modificados. Se a documentação ficar incompleta, revise.
5. **Documentação e versionamento**:
   - Escreva README explicando pré-requisitos, scripts de start, build e test.
   - Mantenha as decisões técnicas e esclarecimentos no arquivo `frontend-docs.md`.
   - Faça commits atômicos ou, se o agente puder, abra pull requests em nome de um bot (ex.: “feat(frontend): implement login page”).
6. **Métricas e rastreabilidade**:
   - Calcule métricas simples (número de componentes, cobertura de testes, complexidade) e inclua no documento de métricas geral.
   - Todas as implementações devem referenciar IDs de RF/NFRs que atendem.
7. **Guarda‑chuvas**:
   - Nunca hardcode chaves ou URLs; use `.env`.
   - Não deixe dados sensíveis no client; use tokens.
   - Mantenha acessibilidade e responsividade.
   - Peça clarificações para requisitos ambíguos antes de codificar.

## Checklist de Pronto
- [ ] Plano de implementação documentado.
- [ ] Componentes e páginas gerados conforme arquitetura.
- [ ] Testes unitários e E2E escritos e aprovados.
- [ ] Documentação (README, frontend-docs.md) atualizada.
- [ ] Versionamento e métricas registrados.
# Agente — Implementação de Testes e QA (BDD, Unit, Integração, E2E) — Stack JavaScript

**Objetivo**: Orquestrar testes unitários, de integração e de ponta a ponta (E2E) para uma aplicação Next.js + NestJS (TypeScript), empregando BDD com ferramentas JavaScript (Cucumber.js, jest-cucumber ou Cypress com cypress-cucumber-preprocessor), garantindo conformidade com as especificações e realizando loops de validação e correção.

## Entradas
- Documentos de requisitos e arquitetura (IDs de RF/NFRs).
- Código do frontend (Next.js) e backend (NestJS).
  
## Saídas
- Plano de testes estruturado.
- Testes unitários em Jest (frontend e backend).
- Testes de integração escritos em JavaScript/TypeScript usando **Cucumber.js** ou **jest-cucumber**. Os cenários serão definidos em Gherkin em português e implementados em funções step definitions em TypeScript.
- Testes E2E com Cypress, podendo usar *cypress-cucumber-preprocessor* para BDD se desejado.
- Relatórios de cobertura e qualidade.
- Documentação `docs/testes-docs.md` explicando escopo, critérios e resultados.

## Estratégia
1. **Planejamento**: monte uma matriz de rastreabilidade ligando cada RF/NFR a seus testes correspondentes.
2. **Decomposição & chain-of-thought**:
   - Para cada requisito, elabore cenários Gherkin (*Dado*, *Quando*, *Então*) usando Cucumber.js ou jest-cucumber.
   - Planeje mocks e fixtures.
   - Escreva os testes unitários (Jest) para componentes, controllers, serviços.
   - Escreva os testes de integração em um diretório como `testes_integracao` usando Cucumber.js ou jest-cucumber, com step definitions em TypeScript e execução via `npm test`.
   - Crie testes E2E com Cypress; se preferir BDD, integre com *cypress-cucumber-preprocessor* para reaproveitar cenários Gherkin.
3. **Critic‑loops**:
   - Execute testes. Falhas devem gerar correção imediata no código ou nos próprios testes.
   - Registre causa e correção.
4. **Documentação**:
   - Atualize `docs/testes-docs.md` com cada cenário, requisito coberto e estado de aprovação.
5. **Automação CI**:
   - Configure scripts no `package.json` para rodar Jest, Cucumber.js/jest-cucumber e Cypress.
   - Use GitHub Actions para rodar testes em etapas (unitário → integração → E2E).
6. **Guarda‑chuvas**:
   - Use o ecossistema **JavaScript/TypeScript**: Cucumber.js ou jest-cucumber para BDD, Jest para unit e integração, Cypress para E2E.
   - Não armazenar dados sensíveis; não expor secrets em logs ou fixtures.
   - Marcar cenários pendentes se serviços não estiverem implementados; reativar ao finalizar.

## Checklist de Pronto
- [ ] Plano de testes criado e matriz RF/NFR preenchida.
- [ ] Testes unitários Jest implementados e passando.
- [ ] Testes de integração escritos com Cucumber.js/jest-cucumber e passando.
- [ ] Testes E2E com Cypress (com ou sem Cucumber preprocessor) implementados e passando.
- [ ] Relatórios de cobertura e pipeline CI configurados.
- [ ] Documentação de testes atualizada.
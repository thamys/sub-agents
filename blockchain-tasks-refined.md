# Tasks Refinadas - Módulo Blockchain (Backend Only)

## Prioridade P0 (Críticas)

### BC-01: Configuração Multi-ambiente para Blockchain

**Como desenvolvedor do módulo blockchain, Quero configurar diferentes ambientes e redes blockchain via variáveis de ambiente, Para que o sistema possa operar em mainnet, testnets e desenvolvimento de forma isolada e controlada.**

**Critérios de Aceitação:**
- Dado que tenho variáveis BC_* no arquivo .env
- Quando o sistema inicializar
- Então deve carregar as configurações corretas para cada rede
- E deve validar o schema das configurações
- E deve disponibilizar utilitários de explorer por rede

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar ChainRegistryService para gerenciar configurações de rede
- [ ] Criar schema de validação para variáveis BC_*
- [ ] Implementar utilitários explorer.tx e explorer.addr
- [ ] Configurar switch automático de rede baseado em ambiente

*Requisitos Não-Funcionais:*
- [ ] Implementar logs estruturados com parentId
- [ ] Cobertura de testes unitários > 80%
- [ ] Documentação das variáveis de ambiente
- [ ] Validação de segurança nas configurações
- [ ] Métricas de performance
- [ ] Atualizar wiki com configurações de ambiente

**Priority:** P0 | **Estimate:** Small | **Tags:** config, infrastructure

---

### BC-02: Monitoramento Contínuo de Transações

**Como desenvolvedor backend, Quero monitorar transações blockchain continuamente até confirmação final, Para garantir que as operações sejam executadas com sucesso e detectar falhas rapidamente.**

**Critérios de Aceitação:**
- Dado que uma transação foi enviada para a blockchain
- Quando o sistema iniciar o monitoramento
- Então deve fazer polling até atingir o número de confirmações necessário
- E deve persistir o status em bc_transactions
- E deve ser tolerante a reorganizações da blockchain

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar worker de monitoramento de transações
- [ ] Criar estratégia de polling com backoff exponencial
- [ ] Implementar tolerância a reorganizations
- [ ] Criar modelo bc_transactions no Prisma
- [ ] Implementar eventos de status (PENDING, CONFIRMED, FAILED)

*Requisitos Não-Funcionais:*
- [ ] Logs com rastreamento de parentId
- [ ] Métricas de performance do monitoramento
- [ ] Cobertura de testes unitários > 80%
- [ ] Documentação da arquitetura de monitoramento
- [ ] Alertas para falhas de monitoramento
- [ ] Atualizar wiki com fluxo de monitoramento

**Priority:** P0 | **Estimate:** Medium | **Tags:** on-chain, ops, monitoring

---

### BC-03: Retry Automático e Idempotência

**Como desenvolvedor backend, Quero implementar retry automático com idempotência, Para garantir que operações blockchain sejam executadas com confiabilidade mesmo em cenários de falha temporária.**

**Critérios de Aceitação:**
- Dado que uma operação blockchain falhou
- Quando o sistema identificar o tipo de erro
- Então deve aplicar a estratégia de retry apropriada
- E deve garantir que a operação não seja duplicada
- E deve verificar receipt antes de reenviar

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar sistema de op_key único para idempotência
- [ ] Criar classificação de erros (retriable vs non-retriable)
- [ ] Implementar backoff com jitter
- [ ] Verificar transaction receipt antes de retry
- [ ] Implementar limite máximo de tentativas

*Requisitos Não-Funcionais:*
- [ ] Logs detalhados de tentativas com parentId
- [ ] Métricas de taxa de sucesso/falha
- [ ] Cobertura de testes unitários > 80%
- [ ] Documentação dos cenários de retry
- [ ] Alertas para falhas recorrentes
- [ ] Atualizar wiki com estratégias de retry

**Priority:** P0 | **Estimate:** Medium | **Tags:** ops, reliability

---

### BC-04: Guards de Pré-validação

**Como desenvolvedor backend, Quero implementar guards que validem saldo, allowance e permissões antes de executar operações, Para evitar transações desnecessárias e fornecer feedback rápido ao usuário.**

**Critérios de Aceitação:**
- Dado que uma operação blockchain será executada
- Quando os guards forem acionados
- Então deve verificar saldo suficiente, allowance adequado e roles necessários
- E deve falhar rapidamente com mensagens claras
- E deve evitar custos de gas desnecessários

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar BalanceGuard para verificação de saldo
- [ ] Implementar AllowanceGuard para tokens ERC-20
- [ ] Implementar RoleGuard para controle de acesso
- [ ] Criar mensagens padronizadas de erro
- [ ] Integrar guards nos endpoints críticos

*Requisitos Não-Funcionais:*
- [ ] Performance otimizada para verificações
- [ ] Logs estruturados com parentId
- [ ] Cobertura de testes > 80% incluindo casos edge
- [ ] Documentação dos guards disponíveis
- [ ] Métricas de performance dos guards
- [ ] Atualizar wiki com documentação dos guards

**Priority:** P0 | **Estimate:** Small | **Tags:** security, on-chain

---

### BC-05: Verificação de Saldo Automática

**Como desenvolvedor backend, Quero um helper que assegure saldo suficiente, Para usar em endpoints críticos com mensagens padronizadas.**

**Critérios de Aceitação:**
- Dado que um endpoint crítico será executado
- Quando o helper ensureSufficientBalance for chamado
- Então deve verificar saldo suficiente antes da operação
- E deve retornar mensagens padronizadas
- E deve ter testes unitários completos

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar helper ensureSufficientBalance
- [ ] Criar pipe para integração automática
- [ ] Definir mensagens padronizadas de erro
- [ ] Integrar com endpoints críticos existentes
- [ ] Criar testes para cenários de saldo insuficiente

*Requisitos Não-Funcionais:*
- [ ] Performance otimizada
- [ ] Logs com parentId
- [ ] Cobertura de testes unitários > 80%
- [ ] Documentação do helper
- [ ] Acessibilidade das mensagens de erro
- [ ] Atualizar wiki com uso do helper

**Priority:** P0 | **Estimate:** XSmall | **Tags:** security, helper

---

## Prioridade P1 (Importantes)

### BC-06: Adapter ERC-20 com Metadados

**Como desenvolvedor backend, Quero implementar adapter para contratos ERC-20 que suportem metadados obrigatórios, Para atender aos requisitos de auditoria e compliance em operações de mint/burn.**

**Critérios de Aceitação:**
- Dado que uma operação de mint/burn será executada
- Quando os metadados forem fornecidos
- Então deve validar o schema obrigatório
- E deve associar metadados à transação
- E deve emitir eventos auditáveis

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar ERC20WithMetadataAdapter
- [ ] Criar schema de validação de metadados
- [ ] Implementar associação metadata → transaction
- [ ] Criar eventos auditáveis para operações
- [ ] Integrar com sistema de monitoramento

*Requisitos Não-Funcionais:*
- [ ] Otimização de storage de metadados
- [ ] Logs com rastreamento completo
- [ ] Cobertura de testes unitários > 80%
- [ ] Documentação da estrutura de metadados
- [ ] Segurança na validação de metadados
- [ ] Atualizar wiki com schema de metadados

**Priority:** P1 | **Estimate:** Large | **Tags:** on-chain, audit

---

### BC-07: Metadados de Auditoria para Burn

**Como auditor, Quero que operações de burn incluam metadados estruturados de auditoria, Para rastrear projetos, períodos, tCO₂ e justificativas de forma confiável.**

**Critérios de Aceitação:**
- Dado que uma operação de burn será executada
- Quando os metadados de auditoria forem fornecidos
- Então deve validar schema (projeto, período, tCO₂, justificativa)
- E deve armazenar hash dos metadados linkado à transação
- E deve permitir verificação posterior

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Criar schema de auditoria para burn
- [ ] Implementar validação robusta de metadados
- [ ] Criar persistência de metadata_hash
- [ ] Implementar linkagem com transação/operação
- [ ] Criar endpoints de consulta de auditoria

*Requisitos Não-Funcionais:*
- [ ] Segurança na integridade dos metadados
- [ ] Logs estruturados com parentId
- [ ] Cobertura de testes > 80%
- [ ] Documentação do schema de auditoria
- [ ] Performance na consulta de histórico
- [ ] Atualizar wiki com processo de auditoria

**Priority:** P1 | **Estimate:** Medium | **Tags:** audit, compliance

---

### BC-08: Certificados de Burn Verificáveis

**Como usuário final, Quero receber certificados HTML/PDF verificáveis de operações de burn, Para comprovar a neutralização de carbono de forma oficial.**

**Critérios de Aceitação:**
- Dado que uma operação de burn foi confirmada
- Quando o certificado for solicitado
- Então deve gerar HTML/PDF com txHash e metadados
- E deve ter URL pública verificável
- E deve ser habilitado via flag CERTS

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar gerador de certificados HTML/PDF
- [ ] Criar template verificável com txHash
- [ ] Implementar URLs públicas para verificação
- [ ] Adicionar toggle por variável CERTS
- [ ] Integrar metadados de auditoria no certificado

*Requisitos Não-Funcionais:*
- [ ] Segurança na geração de certificados
- [ ] Performance na geração de PDFs
- [ ] Logs de geração com parentId
- [ ] Testes E2E básicos
- [ ] Acessibilidade dos certificados
- [ ] Atualizar wiki com processo de certificação

**Priority:** P1 | **Estimate:** Medium | **Tags:** audit, off-chain

---

### BC-09: Mint sob Demanda (Greener)

**Como sistema Greener, Quero endpoint de mint com validação de precondições, Para emitir tokens de carbono sob demanda de forma controlada.**

**Critérios de Aceitação:**
- Dado que uma solicitação de mint foi recebida
- Quando as precondições forem validadas
- Então deve executar mint e integrar monitoramento
- E deve emitir eventos MINT_REQUESTED/CONFIRMED/FAILED
- E deve manter audit trail completo

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Criar endpoint POST /mint com validações
- [ ] Implementar validação de precondições
- [ ] Integrar com sistema de monitoramento
- [ ] Implementar eventos de lifecycle do mint
- [ ] Criar audit trail completo

*Requisitos Não-Funcionais:*
- [ ] Segurança nas validações de mint
- [ ] Performance do endpoint
- [ ] Logs estruturados com parentId
- [ ] Cobertura de testes > 80%
- [ ] Métricas de operações de mint
- [ ] Atualizar wiki com processo de mint

**Priority:** P1 | **Estimate:** Medium | **Tags:** on-chain, ops

---

### BC-10: Burn Múltiplo em Lote

**Como desenvolvedor backend, Quero implementar API para burn de múltiplos tokens, Para otimizar operações em lote e reduzir custos de gas.**

**Critérios de Aceitação:**
- Dado que múltiplos tokens devem ser queimados
- Quando a API de batch burn for chamada
- Então deve usar batchBurn ou fan-out seguro
- E deve incluir metadados por item + hash agregado
- E deve implementar rollback lógico em falhas

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar endpoint POST /burn/batch
- [ ] Criar lógica batchBurn vs fan-out
- [ ] Implementar metadados por item
- [ ] Criar hash agregado de metadados
- [ ] Implementar rollback lógico para falhas

*Requisitos Não-Funcionais:*
- [ ] Otimização de gas para operações batch
- [ ] Logs detalhados com parentId
- [ ] Cobertura de testes > 80%
- [ ] Documentação da API batch
- [ ] Métricas de performance batch
- [ ] Atualizar wiki com operações batch

**Priority:** P1 | **Estimate:** Medium | **Tags:** on-chain, ops

---

### BC-11: Dashboard de Saúde e Métricas

**Como SRE, Quero dashboard com saúde dos contratos e métricas operacionais, Para monitorar o sistema blockchain e detectar problemas rapidamente.**

**Critérios de Aceitação:**
- Dado que o sistema está em operação
- Quando acessar /bc/health/contracts e /metrics
- Então deve exibir status de contratos e métricas
- E deve integrar com Prometheus/OTel
- E deve mostrar permissões, pausas e status RPC

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar endpoint /bc/health/contracts
- [ ] Implementar endpoint /metrics
- [ ] Integrar com Prometheus/OpenTelemetry
- [ ] Adicionar verificação de permissões
- [ ] Mostrar status de pausas e RPC

*Requisitos Não-Funcionais:*
- [ ] Performance dos endpoints de health
- [ ] Logs estruturados com parentId
- [ ] Cobertura de testes > 80%
- [ ] Documentação dos endpoints
- [ ] Acessibilidade do dashboard
- [ ] Atualizar wiki com monitoramento

**Priority:** P1 | **Estimate:** Medium | **Tags:** observability, security

---

### BC-12: Pausar/Despausar Contratos via Admin

**Como administrador, Quero pausar/despausar contratos via API, Para controlar operações em situações de emergência ou manutenção.**

**Critérios de Aceitação:**
- Dado que sou um administrador autorizado
- Quando chamar endpoints de pause/unpause
- Então deve pausar/despausar contratos
- E deve refletir estado no dashboard
- E deve auditar quem executou a ação

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar endpoints POST /admin/pause
- [ ] Implementar endpoints POST /admin/unpause
- [ ] Integrar com contratos pause/unpause
- [ ] Bloquear operações quando pausado
- [ ] Implementar auditoria de ações admin

*Requisitos Não-Funcionais:*
- [ ] Segurança robusta para endpoints admin
- [ ] Logs de auditoria com parentId
- [ ] Cobertura de testes > 80%
- [ ] Documentação dos endpoints admin
- [ ] RBAC para controle de acesso
- [ ] Atualizar wiki com procedimentos admin

**Priority:** P1 | **Estimate:** Small | **Tags:** security, on-chain

---

### BC-13: Histórico de Transações por Usuário

**Como usuário final, Quero consultar meu histórico de transações, Para acompanhar minhas operações blockchain e verificar status.**

**Critérios de Aceitação:**
- Dado que sou um usuário autenticado
- Quando solicitar meu histórico
- Então deve retornar listagem paginada de transações
- E deve permitir filtros por tipo/data
- E deve reconciliar com eventos on-chain

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Subtasks Backend:**

*Requisitos Funcionais:*
- [ ] Implementar endpoint GET /transactions/history
- [ ] Criar paginação e filtros
- [ ] Implementar filtros por usuário/tipo/data
- [ ] Reconciliar com eventos on-chain
- [ ] Marcar divergências quando encontradas

*Requisitos Não-Funcionais:*
- [ ] Performance com grandes volumes
- [ ] Logs de consulta com parentId
- [ ] Cobertura de testes > 80%
- [ ] Documentação da API
- [ ] Acessibilidade dos dados
- [ ] Atualizar wiki com endpoints de histórico

**Priority:** P1 | **Estimate:** Medium | **Tags:** audit, ops

---

## Prioridade P2 (Desejáveis)

### BC-14: Criação de Carteiras (Custodial/AA)

**Como desenvolvedor backend, Quero implementar criação de carteiras custodiais ou Account Abstraction, Para gerenciar chaves de usuários de forma segura.**

**Critérios de Aceitação:**
- Dado que preciso criar uma carteira
- Quando usar IWalletProvider
- Então deve selecionar driver (KMS/Vault/AA) via env
- E deve garantir que nenhuma chave fique em claro
- E deve prever rotação de chaves

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Priority:** P2 | **Estimate:** Medium | **Tags:** security, ops

---

### BC-15: Patrocínio de Gas (Relayer/4337)

**Como desenvolvedor backend, Quero implementar patrocínio de gas via relayer ou paymaster ERC-4337, Para reduzir fricção dos usuários com custos de transação.**

**Critérios de Aceitação:**
- Dado que o patrocínio está habilitado
- Quando uma operação precisar de gas
- Então deve usar modo off/relayer/4337 conforme configuração
- E deve aplicar caps e políticas
- E deve auditar uso do patrocínio

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Priority:** P2 | **Estimate:** Large | **Tags:** security, ops

---

### BC-16: Mint Multi-usuário por Percentual

**Como desenvolvedor backend, Quero distribuir tokens por percentual entre múltiplos usuários, Para facilitar operações de distribuição proporcional.**

**Critérios de Aceitação:**
- Dado que tenho total e allocations
- Quando executar distribuição
- Então a soma deve ser exatamente 100%
- E deve usar fan-out ou batch conforme contrato
- E deve gerar relatório por alocação

**Definition of Done:**
- [ ] Código revisado
- [ ] Testes unitários, integração e E2E implementados
- [ ] Cobertura mínima de testes unitários maior que 80% no backend
- [ ] Logs com parentId implementados
- [ ] RBAC implementado
- [ ] Documentação atualizada
- [ ] Atualizar a wiki após a conclusão

**Priority:** P2 | **Estimate:** Medium | **Tags:** on-chain, ops

---

## Prioridade P3 (Futuras)

### BC-17: Marketplace de Tokens (Off-chain)

**Como usuário, Quero um marketplace para compra/venda de tokens, Para negociar créditos de carbono de forma descentralizada.**

**Nota:** Epic fora do escopo do boilerplate base - backlog futuro.

**Priority:** P3 | **Estimate:** XLarge | **Tags:** off-chain

---

### BC-18: Matching Automático de Ordens

**Como trader, Quero sistema automático de matching de ordens, Para executar compras/vendas de forma eficiente.**

**Nota:** Epic fora do escopo do boilerplate base - backlog futuro.

**Priority:** P3 | **Estimate:** XLarge | **Tags:** off-chain

---

### BC-19: Sincronização de Contratos Futuros/Atuais

**Como desenvolvedor, Quero investigar sincronização entre versões de contratos, Para entender migração e compatibilidade.**

**Critérios de Aceitação:**
- Dado que existem múltiplas versões de contratos
- Quando realizar pesquisa
- Então deve documentar estratégias de sincronização
- E deve avaliar viabilidade técnica

**Definition of Done:**
- [ ] Pesquisa documentada
- [ ] Análise de viabilidade
- [ ] Documentação técnica
- [ ] Atualizar wiki com findings

**Priority:** P3 | **Estimate:** Medium | **Tags:** research
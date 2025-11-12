# 📘 DOCUMENTO COMPLETO: Sistema de Antecipação + FIFO

**Status**: ✅ Pronto para implementação
**🔑 Decisão Principal**: FIFO baseado em `blockNumber` (blockchain height)
* * *

## 📖 GLOSSÁRIO DE TERMOS

**Termos-chave em Português** (para facilitar o entendimento):

| Termo em Inglês | Termo em Português | Significado |
| ---| ---| --- |
| **Backing** | **Consolidação** | Processo de vincular uma originação a uma antecipação, queimando NWC-F e liberando tokens para compensação |
| **Backed** | **Consolidado** | Token que já tem originação vinculada, está liberado para compensação |
| **Unbacked** | **Não Consolidado / Pendente** | Token que ainda não tem originação vinculada, bloqueado para compensação |
| **consolidatedAmount** | **Quantidade Consolidada** | 🟢 Quanto da antecipação já foi consolidado (tem originação) |
| **pendingAmount** | **Quantidade Pendente** | 🟡 Quanto da antecipação ainda está pendente (sem originação) |
| **future\_uuid** | **UUID da Antecipação** | Identificador único que marca tokens como antecipados |
| **FutureWallet** | **Carteira de Antecipações** | Carteira especial do sistema que guarda tokens de antecipação |

**Exemplo Prático**:

```cpp
Antecipação: 1000 tokens
├─ 300 tokens consolidados (consolidated) = 🟢 JÁ TEM originação vinculada
└─ 700 tokens pendentes (pending) = 🟡 AINDA NÃO TEM originação vinculada
```

**🎯 Regra do Split Automático**:

```yaml
Se originação > pendente:
├─ Sistema divide automaticamente em 2 partes:
│   ├─ Parte 1: Consolidação (burn NWC-F, sem mint)
│   └─ Parte 2: Originação normal (mint NWC sem future_uuid)
└─ Originador recebe tokens apenas da Parte 2

Exemplo:
├─ Pendente: 500 tokens
├─ Originação: 1200 tokens
└─ Split automático:
    ├─ 500 → consolidação (burn NWC-F)
    └─ 700 → mint normal (originador recebe 350 tokens = 50%)
```

* * *

## 🔄 SISTEMA FIFO (BASE)

### O que é FIFO?

**FIFO = First-In, First-Out** (Primeiro a Entrar, Primeiro a Sair)

Sistema de fila onde o **primeiro token que entra** é o **primeiro que sai** (é consumido/compensado).
* * *

### 🔑 FIFO baseado em `blockNumber` (Blockchain Height)

**Decisão Arquitetural Fundamental**: Usamos o `blockNumber` da blockchain como chave de ordenação FIFO.

```java
┌─────────────────────────────────────────────────────────────┐
│ ⭐ BLOCKCHAIN = FONTE DA VERDADE (Source of Truth)          │
└─────────────────────────────────────────────────────────────┘

ORDER BY block_number ASC  ← Ordena pela altura do bloco na blockchain

NÃO usamos:
❌ createdAt (timestamp do servidor - manipulável)
❌ lotId (ID sequencial do banco - pode mudar)

Usamos:
✅ blockNumber (blockchain height - IMUTÁVEL)
```

#### 🎯 Por que `blockNumber`?

**1\. Imutável e Confiável**

```bash
blockNumber está gravado na blockchain
├─ NUNCA muda
├─ Garantido por consenso distribuído
└─ Prova criptográfica irrefutável
```

**2\. Reconstruível (Disaster Recovery)**

```yaml
Cenário: Banco de dados perdido/corrompido

Com createdAt: ❌ Ordem FIFO perdida para sempre
Com blockNumber: ✅ Reindexar blockchain → ordem FIFO recuperada!

Qualquer sistema pode reindexar a mesma blockchain
e chegar à MESMA ordem FIFO
```

**3\. Auditável e Compliance**

```java
Auditor: "Prove que Cliente A estava antes de Cliente B"

Com createdAt: ❌ "É timestamp do servidor" (não aceito)
Com blockNumber: ✅ "Veja blocos 12345 e 12350 na blockchain" (aceito!)

Para créditos de carbono (ativos regulados):
Prova criptográfica é ESSENCIAL
```

**4\. Multi-Sistema Consistency**

```yaml
2 sistemas independentes indexam a mesma blockchain:

Com createdAt: ❌ Ordens FIFO diferentes (timestamps diferentes)
Com blockNumber: ✅ Ordens FIFO IDÊNTICAS (mesmo blockchain)

Permite validação cruzada e auditoria independente
```

**5\. Performance**

```scss
blockNumber (INT 4 bytes) vs createdAt (DATETIME 8 bytes)
├─ 50% menor em tamanho
├─ Comparação aritmética (mais rápida)
├─ Índice B-Tree otimizado
└─ Query: 100-150ms vs 350-500ms (1M registros)
```

#### 📋 Como Funciona na Prática

```php
// Cada transação na blockchain tem um blockNumber
Transfer A→B: blockNumber = 12345
Transfer A→C: blockNumber = 12350
Transfer A→D: blockNumber = 12355

// FIFO automático pela blockchain
Query:
SELECT * FROM token_lot
WHERE wallet_id = $walletId
ORDER BY block_number ASC;  // ⭐ Ordem garantida pela blockchain!

Resultado:
1º B (blockNumber=12345) ← Comprou no bloco 12345
2º C (blockNumber=12350) ← Comprou no bloco 12350
3º D (blockNumber=12355) ← Comprou no bloco 12355
```

#### ✅ Benefícios Finais

*   🔒 **Segurança**: Ordem imutável, não manipulável
*   🔄 **Recuperabilidade**: Reindexável da blockchain
*   📊 **Auditoria**: Prova criptográfica aceita em compliance
*   🌍 **Universalidade**: Mesma ordem em qualquer sistema
*   ⚡ **Performance**: Mais rápido que timestamps

**🎯 Regra de Ouro**:

```java
Para FIFO: SEMPRE use blockNumber (blockchain height)
Para PK: SEMPRE use lotId (auto-increment DB)
Para auditoria humana: SEMPRE registre createdAt (timestamp legível)
```

* * *

### 📊 Conceito Visual FIFO

```less
┌────────────────────────────────────────────────────┐
│  FILA FIFO (First-In, First-Out)                  │
└────────────────────────────────────────────────────┘

Cliente A compra 200 tokens → Entra na posição 1 (10:00)
Cliente B compra 300 tokens → Entra na posição 2 (10:05)
Cliente C compra 500 tokens → Entra na posição 3 (10:10)

FILA:
┌─────────────────────────────────────────────────┐
│ [1º A: 200] → [2º B: 300] → [3º C: 500]       │
└─────────────────────────────────────────────────┘
   ↑ PRIMEIRO     ↑ SEGUNDO      ↑ TERCEIRO
   a sair         a sair          a sair


Quando liberar 400 tokens:
├─ Cliente A: 200 liberados ✅ (era 1º)
├─ Cliente B: 200 liberados ✅ (era 2º, pega 200 dos 300)
└─ Cliente C: 0 liberados ❌ (faltam 100 para chegar nele)
```

* * *

### 🎯 FIFO no Sistema de Carbono

**Aplica-se em 3 momentos**:

#### 1️⃣ Venda (ordem de compra)

```scss
Tokens mintados → futureWallet (10:00)
Cliente A compra 200 → entra na posição 1 (10:01)
Cliente B compra 300 → entra na posição 2 (10:02)
Cliente C compra 500 → entra na posição 3 (10:03)
```

#### 2️⃣ Consolidação (ordem de liberação)

```yaml
Originação vinculada: 400 tokens liberados

Sistema libera na ordem FIFO:
1. Cliente A: 200 tokens liberados ✅
2. Cliente B: 200 tokens liberados ✅
3. Cliente C: aguardando... ⏳
```

#### 3️⃣ Compensação (ordem de consumo)

```yaml
Cliente tem tokens de várias compras:
├─ Lote 1: 100 tokens (comprado 10:00)
├─ Lote 2: 200 tokens (comprado 11:00)
└─ Lote 3: 150 tokens (comprado 12:00)

Cliente compensa 250 tokens → sistema consome:
1. Lote 1: 100 tokens ✅ (primeiro)
2. Lote 2: 150 tokens ✅ (segundo, parcial)
3. Lote 3: não tocado (ainda)
```

* * *

### 🗄️ Como FIFO é Implementado: TokenLot

**Tabela** **`TokenLot`**: Registra cada "lote" de tokens por wallet

```kotlin
model TokenLot {
  lotId           Int      @id @default(autoincrement())  // PK
  blockNumber     Int      // ⭐ CHAVE DO FIFO! (blockchain height)
  walletId        Int      // QUAL wallet tem esse lote
  originalAmount  Float    // Quanto tinha inicialmente
  remainingAmount Float    // Quanto ainda tem
  consumedAmount  Float    // Quanto já foi usado
  createdAt       DateTime // Apenas para auditoria

  @@index([walletId, blockNumber(sort: Asc)])  // FIFO por blockchain height!
}
```

**Query FIFO**:

```sql
-- Buscar tokens disponíveis na ordem FIFO
SELECT * FROM token_lot
WHERE wallet_id = $clienteId
  AND remaining_amount > 0
  AND status = 'available'
ORDER BY block_number ASC;  -- ⭐ FIFO: blockNumber (blockchain height!)
```

* * *

### ✅ Objetivos do FIFO (Depende do Tipo de Token!)

#### 🟢 **Para NWC NORMAL** (sem future\_uuid):

**FIFO = RASTREABILIDADE** (não é prioridade!)

1. **Rastreável**: Saber de qual originação veio o token
2. **Auditável**: Histórico completo de movimentações (via blockNumber)
3. **Transparente**: Cliente sabe o histórico dos seus tokens na blockchain

**⚠️ IMPORTANTE**:
*   ❌ **NÃO há prioridade ou fila de espera**
*   ✅ **Qualquer um pode compensar a qualquer momento**
*   ✅ **FIFO (ORDER BY blockNumber ASC) serve APENAS para auditoria/rastreio**

```css
Exemplo NWC Normal:
├─ Cliente A compra 100 tokens (10:00)
├─ Cliente B compra 200 tokens (10:05)
└─ Ambos podem compensar IMEDIATAMENTE ✅
    ├─ Não tem "quem comprou primeiro"
    └─ FIFO só registra de qual originação veio
```

* * *

#### 🟡 **Para NWC ANTECIPAÇÃO** (com future\_uuid):

**FIFO = PRIORIDADE DE DESBLOQUEIO** (fila de espera baseada em blockNumber!)

1. **Justo**: Quem compra primeiro (menor blockNumber), é desbloqueado primeiro (backing)
2. **Rastreável**: Sabemos exatamente a posição na fila pela blockchain
3. **Auditável**: Histórico completo de backing progressivo (prova criptográfica)
4. **Transparente**: Cliente sabe sua posição na fila via blockNumber (imutável)

**⚠️ IMPORTANTE**:
*   ✅ **HÁ prioridade e fila de espera (ORDER BY blockNumber ASC)**
*   ✅ **Desbloqueio segue ordem FIFO por blockNumber**
*   ✅ **Quem comprou primeiro (menor blockNumber) pode compensar primeiro (após backing)**

```less
Exemplo NWC Antecipação (FIFO por blockNumber):
├─ Cliente A compra 200 tokens (blockNumber=100) → Posição 1 (200 acumulados)
├─ Cliente B compra 300 tokens (blockNumber=105) → Posição 2 (500 acumulados)
└─ Backing de 400 tokens:
    ├─ Cliente A: 200 tokens DESBLOQUEADOS ✅ (blockNumber=100, posição 1)
    ├─ Cliente B: 200 tokens DESBLOQUEADOS ✅ (blockNumber=105, parte da posição 2)
    └─ Cliente B: 100 tokens BLOQUEADOS ❌ (restante, aguarda mais backing)
```

* * *

### 📊 Resumo: FIFO por Tipo de Token

```scss
┌────────────────────┬─────────────────┬──────────────────────┬──────────────────┐
│ Tipo de Token      │ Objetivo FIFO   │ Prioridade?          │ Ordenação FIFO   │
├────────────────────┼─────────────────┼──────────────────────┼──────────────────┤
│ NWC Normal         │ Rastreabilidade │ ❌ NÃO               │ blockNumber ASC  │
│ (future_uuid=NULL) │ Auditoria       │ Compensa a qualquer  │ (auditoria)      │
│                    │                 │ momento              │                  │
├────────────────────┼─────────────────┼──────────────────────┼──────────────────┤
│ NWC Antecipação    │ Prioridade      │ ✅ SIM               │ blockNumber ASC  │
│ (future_uuid!=NULL)│ Desbloqueio     │ Fila de espera       │ (prioridade)     │
│                    │ progressivo     │ (backing)            │                  │
└────────────────────┴─────────────────┴──────────────────────┴──────────────────┘

⭐ Em AMBOS os casos: ORDER BY block_number ASC (blockchain height)
   Diferença: Um usa para auditoria, outro para prioridade de desbloqueio
```

* * *

### 📊 Exemplo Completo FIFO

```sql
DIA 1 - Compras:
10:00 → Cliente A compra 200 NWC (blockNumber=12345)
10:05 → Cliente B compra 300 NWC (blockNumber=12350)
10:10 → Cliente C compra 500 NWC (blockNumber=12355)

TokenLot:
┌──────┬───────────┬────────┬─────────────┬──────────┐
│ ID   │ WalletId  │ Amount │ BlockNumber │ CreatedAt│
├──────┼───────────┼────────┼─────────────┼──────────┤
│ 1    │ A         │ 200    │ 12345 ⭐    │ 10:00    │ ← 1º FIFO
│ 2    │ B         │ 300    │ 12350 ⭐    │ 10:05    │ ← 2º FIFO
│ 3    │ C         │ 500    │ 12355 ⭐    │ 10:10    │ ← 3º FIFO
└──────┴───────────┴────────┴─────────────┴──────────┘


DIA 2 - Liberação (Consolidação):
Sistema libera 400 tokens (FIFO):

Processamento:
1. Lote 1 (A, 200): 200 liberados ✅ (acumulado: 200)
2. Lote 2 (B, 300): 200 liberados ✅ (acumulado: 400)
   └─ Sobram 100 bloqueados
3. Lote 3 (C, 500): aguardando ⏳


DIA 3 - Compensação:
Cliente A compensa 150 tokens:

Sistema busca lotes de A (FIFO por blockchain height):
SELECT * FROM token_lot
WHERE wallet_id = 'A'
ORDER BY block_number ASC;  -- ⭐ FIFO por blockNumber (blockchain!)

Resultado: Lote 1 (blockNumber=12345, 200 disponíveis)
Ação: Consumir 150 do Lote 1
  ├─ remainingAmount: 200 → 50
  ├─ consumedAmount: 0 → 150
  └─ Sobram: 50 tokens
```

* * *

## 💰 SISTEMA DE ANTECIPAÇÃO (COM FIFO)

### O que é Antecipação?

**Antecipação** = Originador recebe **dinheiro ANTES** da consolidação (originação real)

Sistema cria **tokens bloqueados** que só podem ser compensados após **consolidação via FIFO**.
* * *

### 🎯 Como FIFO se Aplica na Antecipação

```yaml
┌────────────────────────────────────────────────────┐
│  ANTECIPAÇÃO + FIFO                                │
└────────────────────────────────────────────────────┘

FASE 1: Mint Antecipação
├─ 1000 tokens criados (bloqueados, future_uuid='ant-123')
└─ Vai para futureWallet


FASE 2: Vendas (FIFO começa AQUI)
├─ 10:00 → Cliente A compra 200 tokens
│   └─ TokenLot: walletA, amount=200, blockNumber=12345 ⭐
├─ 10:05 → Cliente B compra 300 tokens
│   └─ TokenLot: walletB, amount=300, blockNumber=12346 ⭐
└─ 10:10 → Cliente C compra 500 tokens
    └─ TokenLot: walletC, amount=500, blockNumber=12347 ⭐

FILA FIFO formada (por blockNumber - blockchain height):
┌────────────────────────────────────────────┐
│ 1º A (200) → 2º B (300) → 3º C (500)     │
└────────────────────────────────────────────┘


FASE 3: Consolidação (Originação Vinculada = 400 tokens)
Sistema LIBERA tokens seguindo FIFO:

NWC-F queimado: 400 tokens

Validação FIFO:
├─ Cliente A (posição 1, 200 acumulados): 200 ≤ 400 ✅ PODE COMPENSAR
├─ Cliente B (posição 2, 500 acumulados): 400 < 500 ⚠️ PODE 200, NÃO 300
└─ Cliente C (posição 3, 1000 acumulados): 400 < 1000 ❌ BLOQUEADO


FASE 4: Compensação (Consome seguindo FIFO de cada wallet)
Cliente A compensa 150:
├─ Busca lotes de A (ORDER BY block_number ASC)
├─ Valida: NWC-F queimado (400) ≥ posição FIFO (200)? ✅
└─ Consome 150 do lote mais antigo (menor blockNumber)
```

* * *

### 🔑 Regras FIFO + Antecipação

**Regra 1**: FIFO da **compra** (não do mint) - usa blockNumber da blockchain

```yaml
Mint: 10:00 → futureWallet (blockNumber=100)
A compra: 10:05 → FIFO de A = blockNumber=101 ⭐
B compra: 10:10 → FIFO de B = blockNumber=102 ⭐
```

**Regra 2**: Consolidação libera em **ordem FIFO**

```less
400 tokens consolidados:
1º A (200) ✅ liberado
2º B (200 de 300) ✅ parcialmente liberado
3º C (500) ❌ ainda bloqueado
```

**Regra 3**: Compensação valida **posição FIFO**

```cpp
// Cliente tenta compensar
const clientPosition = calculateFIFOPosition(walletId, futureUuid);
const totalBurned = sumNWCFBurned(futureUuid);

if (totalBurned >= clientPosition) {
  // ✅ PODE COMPENSAR (FIFO cobriu)
} else {
  // ❌ BLOQUEADO (aguardando mais consolidação)
}
```

* * *

### 📊 Sistema de 2 Tokens (NWC + NWC-F)

**NWC-F** = Garantia (fica na futureWallet, queimado no backing)
**NWC** = Token de venda (vai para clientes)

```java
Mint Antecipação:
├─ 1000 NWC-F → futureWallet (garantia)
└─ 1000 NWC → futureWallet (venda)
    └─ Marcado: future_uuid='ant-123'

Venda:
└─ Transfer NWC → cliente (mantém future_uuid)

Consolidação:
└─ BURN NWC-F da futureWallet (libera NWC FIFO)

Compensação:
└─ Valida FIFO → Burn NWC (do cliente)
```

* * *

### ✅ Fluxo Integrado: FIFO + Antecipação

```java
1️⃣ MINT (cria tokens bloqueados)
   └─ future_uuid marca como antecipação

2️⃣ VENDA (FIFO inicia)
   ├─ Cada venda = novo TokenLot
   └─ blockNumber (blockchain height) = posição FIFO ⭐

3️⃣ CONSOLIDAÇÃO (libera FIFO)
   ├─ Burn NWC-F (quantidade)
   └─ Libera clientes na ordem FIFO (por blockNumber)

4️⃣ COMPENSAÇÃO (consome FIFO)
   ├─ Valida: posição FIFO vs NWC-F queimado
   └─ Consome lotes mais antigos primeiro (ORDER BY blockNumber ASC)
```

* * *

## 🎯 VISÃO GERAL INTEGRADA

### O Que Vamos Construir

Sistema que permite:

1. **Antecipação de Créditos de Carbono**
    *   Originadores recebem dinheiro ANTES da consolidação
    *   Precificação flexível por batch (cada antecipação tem seu preço)
    *   Admin cria antecipação para originador
2. **Consolidação Progressiva (Backing)**
    *   Originador cria múltiplas originações vinculadas
    *   Consolidação incremental (300 + 200 + 500 tokens)
    *   Desbloqueia tokens dos consumidores (FIFO)
3. **Sistema FIFO (First-In, First-Out)**
    *   Consumidor que compra primeiro = primeiro a ser desbloqueado
    *   Aplicado em: vendas, backing e compensação
    *   Rastreamento via tabela `TokenLot`
    *   **🔑 Ordenação baseada em** **`blockNumber`** **(blockchain height)**
        *   ✅ Imutável e rastreável na blockchain
        *   ✅ Reconstruível em caso de perda de dados
        *   ✅ Prova criptográfica para compliance regulatório
        *   ✅ Garantia de mesma ordem em qualquer sistema
4. **Sistema de 2 Tokens (NWC + NWC-F)**
    *   **NWC**: Token principal (vai para consumidores)
    *   **NWC-F**: Token de garantia (fica na futureWallet, queimado no backing)
    *   Validação: NWC-F queimado (FIFO) >= quantidade para compensar
* * *

### Por Que É Importante

**Para Originadores**:
*   ✅ Liquidez imediata (recebe antes da consolidação)
*   ✅ Controle da consolidação (cria originações quando pronto)
*   ✅ Flexibilidade (múltiplas originações incrementais)

**Para Consumidores**:
*   ✅ Preços mais baixos (antecipação tem desconto)
*   ✅ Transparência (sabe quando tokens estão desbloqueados)
*   ✅ Segurança (FIFO justo, primeiro a comprar = primeiro a usar)
*   ✅ Garantia de ordem (baseada em blockchain, não manipulável)

**Para o Sistema**:
*   ✅ Rastreabilidade completa (auditoria via blockchain)
*   ✅ Performance (índices FIFO otimizados por `blockNumber`)
*   ✅ Escalabilidade (backing progressivo)
*   ✅ **Recuperabilidade (dados reconstruíveis da blockchain)**
*   ✅ **Compliance regulatório (prova criptográfica de ordem)**
*   ✅ **Imutabilidade (ordem FIFO garantida pela blockchain)**
* * *

## 👥 PAPÉIS E RESPONSABILIDADES

### 1️⃣ ADMIN (Administrador)

**Permissões**:
*   ✅ Criar e aprovar antecipações
*   ✅ Criar originações (normal ou vinculada)
*   ✅ Configurar preços de antecipações
*   ✅ Gerenciar sistema
*   ❌ NÃO compra ou consome tokens

**Ações**:

```elixir
Admin:
├─ POST /admin/anticipations
│   └─ Cria antecipação para originador (userId=originadorId)
│
├─ PUT /admin/anticipations/:id/approve
│   └─ Aprova → Sistema minta NWC + NWC-F → futureWallet
│
├─ POST /admin/originations (sem anticipationId)
│   ├─ Vincula a uma propriedade do originador
│   └─ Originação normal → Minta + Distribui tokens
│
└─ POST /admin/originations (com anticipationId)
    ├─ Vincula a uma propriedade + antecipação
    └─ Originação vinculada → Burn NWC-F (NÃO minta!)
```

**🔑 Importante**:
*   Originação sempre vinculada a uma **propriedade**
*   Propriedade pertence a um **originador**
*   Admin cria, mas tokens vão para o originador da propriedade
* * *

### 2️⃣ ORIGINADOR (Produtor de Créditos)

**Permissões**:
*   ✅ Ofertar tokens que recebeu
*   ✅ Receber dinheiro da venda de antecipação
*   ✅ Receber tokens de originações (via propriedade)
*   ❌ NÃO cria originações (Admin cria)
*   ❌ NÃO compensa tokens

**Ações**:

```markdown
Originador:
└─ POST /orders (SELL)
    └─ Oferta tokens de originação que recebeu
```

**💰 Financeiro**:
*   Recebe R$ quando consumidor compra antecipação
*   NÃO recebe tokens de originação vinculada (já recebeu R$)
*   Recebe tokens apenas de originação NORMAL (via propriedade)

**📋 Fluxo**:

```markdown
1. Admin cria Antecipação → userId=Originador
2. Consumidores compram → Originador recebe R$
3. Admin cria Originação Vinculada → propertyId (do Originador)
4. Sistema distribui tokens → Originador recebe 50% (via propriedade)
```

* * *

### 3️⃣ CONSUMIDOR (Cliente/Comprador)

**Permissões**:
*   ✅ Comprar tokens (originação ou antecipação)
*   ✅ Ofertar tokens (revenda)
*   ✅ Compensar tokens (burn)
*   ❌ NÃO criar originações ou antecipações

**Ações**:

```bash
Consumidor:
├─ POST /orders (BUY)
│   └─ Compra tokens do marketplace
│
├─ POST /orders (SELL)
│   └─ Oferta tokens para revenda
│
└─ POST /compensations
    └─ Compensa (burn) se tokens desbloqueados
```

**Regra de Compensação**:
*   NWC SEM future\_uuid: sempre pode ✅
*   NWC COM future\_uuid: só se NWC-F queimado (FIFO) >= quantidade ✅
* * *

## 📊 FLUXOS VISUAIS COMPLETOS

### Fluxo 1: Criação e Venda de Antecipação

```yaml
┌─────────────────────────────────────────────────────────────────┐
│ FASE 1: Admin Cria Antecipação                                 │
└─────────────────────────────────────────────────────────────────┘

Admin (logado)
    │
    │ POST /admin/anticipations
    │ { userId: 123, tokenAmount: 1000, tokenPrice: 0.80 }
    │
    ↓
Sistema:
    ├─ Cria Anticipation (userId=123, consolidatedAmount=0, pendingAmount=1000)
    ├─ Aprova antecipação
    ├─ Minta na blockchain:
    │   ├─ 1000 NWC-F → futureWallet (garantia)
    │   └─ 1000 NWC → futureWallet (venda)
    │       Ambos: future_uuid='ant-123'
    └─ Cria SELL order automática:
        └─ userId=123 (João), amount=1000, price=0.80


┌─────────────────────────────────────────────────────────────────┐
│ FASE 2: Consumidor A Compra 200 Tokens                         │
└─────────────────────────────────────────────────────────────────┘

Consumidor A (logado)
    │
    │ POST /orders
    │ { type: 'BUY', amount: 200, futureUuid: 'ant-123' }
    │
    ↓
Sistema:
    ├─ CRON faz match: BUY ←→ SELL (auto)
    ├─ 💰 Pagamento: Consumidor A → João (R$ 160)
    ├─ Transfer blockchain: futureWallet → Consumidor A (200 NWC)
    │   └─ NWC mantém future_uuid='ant-123'
    └─ Atualiza TokenLot

Estado após venda:
    ├─ futureWallet: 800 NWC + 1000 NWC-F
    ├─ Consumidor A: 200 NWC (future_uuid='ant-123', BLOQUEADO)
    └─ João recebeu: R$ 160 (antecipação!)


┌─────────────────────────────────────────────────────────────────┐
│ FASE 3: Consumidor B Compra 300 Tokens                         │
└─────────────────────────────────────────────────────────────────┘

Estado após venda:
    ├─ futureWallet: 500 NWC + 1000 NWC-F
    ├─ Consumidor A: 200 NWC (BLOQUEADO, 1º na fila FIFO)
    ├─ Consumidor B: 300 NWC (BLOQUEADO, 2º na fila FIFO)
    └─ João recebeu total: R$ 400 (200+300 × R$ 0,80)
```

* * *

### Fluxo 2: Consolidação Progressiva (Múltiplas Originações)

**Importante**: Se originação > pendente, sistema faz **split automático** ✨

```yaml
┌─────────────────────────────────────────────────────────────────┐
│ FASE 4: Admin Cria Originação Vinculada #1 (300 tokens)        │
│         Para propriedade de João (Originador)                   │
└─────────────────────────────────────────────────────────────────┘

Admin (logado)
    │
    │ POST /admin/originations
    │ {
    │   propertyId: propertyJoao,  // Propriedade do João
    │   harvest: '2024/2025',
    │   balance: 300,
    │   anticipationId: X
    │ }
    │
    ↓
Sistema:
    ├─ Validação CRÍTICA:
    │   ├─ Buscar anticipation WHERE id=X
    │   ├─ Verificar: anticipation.userId === 123? ✅
    │   └─ Se não: throw ForbiddenException()
    │
    ├─ Cria Origination (userId=123, anticipationId=X, balance=300)
    │
    ├─ 🔴 NÃO MINTA TOKENS! (tokens já existem com consumidores)
    │
    ├─ BURN na blockchain:
    │   └─ 300 NWC-F da futureWallet
    │
    ├─ Registra: NWCFBurnedTracking(futureUuid='ant-123', burnedAmount=300)
    │
    └─ Atualiza Anticipation:
        ├─ consolidatedAmount: 0 → 300 (🟢 consolidado)
        └─ pendingAmount: 1000 → 700 (🟡 pendente)

Estado após consolidação #1:
    ├─ futureWallet: 500 NWC + 700 NWC-F
    ├─ NWC-F queimado: 300 (FIFO)
    ├─ Consumidor A: 200 NWC (future_uuid='ant-123')
    │   └─ ✅ Pode compensar 200 (posição 1, NWC-F=300 >= 200)
    ├─ Consumidor B: 300 NWC (future_uuid='ant-123')
    │   └─ ✅ Pode compensar 100 (posição 2, NWC-F=300 >= 200+100)
    │   └─ ❌ NÃO pode compensar 300 (NWC-F=300 < 500)
    └─ João: NÃO recebe tokens (já recebeu R$ 400)


┌─────────────────────────────────────────────────────────────────┐
│ FASE 5: Admin Cria Originação Vinculada #2 (200 tokens)        │
│         Para MESMA propriedade de João                          │
└─────────────────────────────────────────────────────────────────┘

Admin (logado, MESMA antecipação)
    │
    │ POST /admin/originations
    │ {
    │   propertyId: propertyJoao,
    │   harvest: '2024/2025',
    │   balance: 200,
    │   anticipationId: X
    │ }
    │
    ↓
Sistema:
    ├─ Validação: anticipation.userId === 123 ✅
    ├─ Cria SEGUNDA Origination (consolidação progressiva!)
    ├─ 🔴 NÃO MINTA TOKENS!
    ├─ BURN +200 NWC-F da futureWallet
    ├─ Registra: NWCFBurnedTracking(+200)
    └─ Atualiza Anticipation:
        ├─ consolidatedAmount: 300 → 500 (🟢 +200 consolidado)
        └─ pendingAmount: 700 → 500 (🟡 -200 pendente)

Estado após consolidação #2:
    ├─ futureWallet: 500 NWC + 500 NWC-F
    ├─ NWC-F queimado total: 500 (300+200, FIFO)
    ├─ Consumidor A: 200 NWC
    │   └─ ✅ Pode compensar 200 (coberto)
    ├─ Consumidor B: 300 NWC
    │   └─ ✅ Pode compensar 300 (totalmente coberto agora!)
    └─ Anticipation: 2 originações vinculadas
```

* * *

### Fluxo 2B: Exemplo de Split Automático

```yaml
┌─────────────────────────────────────────────────────────────────┐
│ EXEMPLO: Originação com SOBRA (Split Automático)               │
└─────────────────────────────────────────────────────────────────┘

Estado inicial:
├─ Antecipação: 1000 tokens
├─ Já vendidos: 500 tokens
├─ Consolidado: 500 tokens (fases anteriores)
└─ Pendente: 500 tokens

Admin (logado)
    │
    │ POST /admin/originations
    │ {
    │   propertyId: propertyJoao,
    │   harvest: '2024/2025',
    │   balance: 1200,
    │   anticipationId: X
    │ }
    │ // Opa! 1200 > 500 pendente → SPLIT AUTOMÁTICO! ✨
    │
    ↓
Sistema divide automaticamente:
    │
    ├─ PARTE 1: 500 tokens para CONSOLIDAÇÃO
    │   ├─ BURN 500 NWC-F da futureWallet
    │   ├─ NÃO minta tokens
    │   └─ Atualiza Anticipation:
    │       ├─ consolidatedAmount: 500 → 1000 (completo!)
    │       └─ pendingAmount: 500 → 0
    │
    └─ PARTE 2: 700 tokens ORIGINAÇÃO NORMAL
        ├─ MINT 700 NWC (SEM future_uuid)
        └─ Distribui:
            ├─ João: 350 tokens (50%)
            ├─ Network: 210 tokens (30%)
            └─ Outros: 140 tokens (20%)

Resultado:
├─ Antecipação: 100% consolidada ✅
├─ João recebeu: 350 NWC normais (da sobra) ✅
└─ Todos os consumidores podem compensar ✅
```

* * *

### Fluxo 3: Compensação com Validação FIFO

```yaml
┌─────────────────────────────────────────────────────────────────┐
│ FASE 6: Consumidor A Compensa 200 Tokens                       │
└─────────────────────────────────────────────────────────────────┘

Consumidor A (logado)
    │
    │ POST /compensations
    │ { amount: 200 }
    │
    ↓
Sistema:
    ├─ Busca TokenLot (walletId=A, future_uuid='ant-123')
    │
    ├─ Calcula posição FIFO:
    │   ├─ Consumidor A comprou: 200 tokens (1º na fila)
    │   └─ Posição acumulada: 200 tokens
    │
    ├─ Busca NWC-F queimado:
    │   └─ Total: 500 tokens (originação #1 + #2)
    │
    ├─ Validação:
    │   ├─ NWC-F queimado (500) >= posição (200)? ✅ SIM
    │   └─ PODE COMPENSAR ✅
    │
    ├─ Burn NWC na blockchain (apenas NWC, 200 tokens)
    │
    └─ Atualiza TokenLot:
        ├─ remainingAmount: 200 → 0
        ├─ consumedAmount: 0 → 200
        └─ status: 'available' → 'consumed'


┌─────────────────────────────────────────────────────────────────┐
│ FASE 7: Consumidor B Compensa 300 Tokens                       │
└─────────────────────────────────────────────────────────────────┘

Consumidor B (logado)
    │
    │ POST /compensations
    │ { amount: 300 }
    │
    ↓
Sistema:
    ├─ Calcula posição FIFO:
    │   ├─ Consumidor A: 200 tokens
    │   ├─ Consumidor B: 300 tokens (2º na fila)
    │   └─ Posição acumulada: 500 tokens
    │
    ├─ Validação:
    │   ├─ NWC-F queimado (500) >= posição (500)? ✅ SIM
    │   └─ PODE COMPENSAR ✅
    │
    └─ Burn NWC na blockchain (300 tokens)
```

* * *

### Fluxo 4: Originação Normal (Para Comparação)

```yaml
┌─────────────────────────────────────────────────────────────────┐
│ Admin Cria Originação Normal (SEM antecipação)                  │
│ Para propriedade de João                                        │
└─────────────────────────────────────────────────────────────────┘

Admin (logado)
    │
    │ POST /admin/originations
    │ {
    │   propertyId: propertyJoao,
    │   harvest: '2024/2025',
    │   balance: 500
    │ }
    │ (SEM anticipationId = Originação Normal!)
    │
    ↓
Sistema:
    ├─ Cria Origination (userId=123, anticipationId=NULL)
    │
    ├─ ✅ MINTA 500 NWC na blockchain
    │
    └─ Distribui:
        ├─ João: 250 tokens (50%)
        ├─ Network: 150 tokens (30%)
        └─ Outros: 100 tokens (20%)

🔑 Diferença:
├─ Originação NORMAL: MINTA tokens + distribui
└─ Originação VINCULADA: BURN NWC-F + NÃO minta
```

* * *

## ⚡ CONCEITOS TÉCNICOS FUNDAMENTAIS

### 5.1. Sistema de 2 Tokens (NWC + NWC-F)

```yaml
🎯 ANTECIPAÇÃO = NWC-F COMO GARANTIA + NWC PARA VENDA

Quando Admin cria antecipação de 1000 tokens:

┌──────────────────────────────────────────────────────┐
│  1️⃣ NWC-F (Future Token - Garantia na futureWallet)  │
│     ├─ 1000 tokens → futureWallet                    │
│     ├─ Fica na futureWallet até backing              │
│     ├─ future_uuid = 'ant-123'                       │
│     ├─ NUNCA vai para cliente                        │
│     └─ É QUEIMADO no backing (consolidação)          │
│                                                       │
│  2️⃣ NWC (Carbon Token - Para Venda)                  │
│     ├─ 1000 tokens → futureWallet                    │
│     ├─ É VENDIDO para clientes                       │
│     ├─ future_uuid = 'ant-123' (bloqueado)           │
│     └─ MANTÉM future_uuid mesmo após backing         │
└──────────────────────────────────────────────────────┘
```

**Fluxo Resumido**:

```scss
1️⃣ MINT (Criar Antecipação)
   ├─ Minta NWC-F → futureWallet (garantia)
   └─ Minta NWC → futureWallet (venda)

2️⃣ VENDA (Cliente Compra)
   ├─ Transfer NWC → clienteWallet (future_uuid='ant-123')
   ├─ NWC-F permanece na futureWallet (garantia)
   └─ ❌ Saldo BLOQUEADO para compensação

3️⃣ BACKING (Originação Vinculada)
   ├─ BURN NWC-F da futureWallet (FIFO)
   ├─ NWC do cliente MANTÉM future_uuid
   └─ Sistema rastreia: quanto NWC-F foi queimado

4️⃣ COMPENSAÇÃO
   ├─ Validação: NWC-F queimado (FIFO) >= quantidade?
   └─ Burn NWC (do cliente)
```

* * *

### 5.2. future\_uuid: Chave para Rastreamento

**O que é**: UUID que identifica a antecipação, marca tokens como "bloqueados"

```cs
future_uuid: string | null

// NULL = Token desbloqueado (PODE compensar)
// 'ant-123' = Token bloqueado (NÃO PODE compensar sem backing suficiente)
```

**Regra de Ouro**:

```cs
NWC com future_uuid NUNCA tem o UUID removido
├─ Compra: NWC mantém future_uuid='ant-123'
├─ Backing: NWC AINDA mantém future_uuid='ant-123'
└─ Validação: NWC-F queimado (FIFO) >= quantidade?
```

* * *

### 5.3. FIFO: First-In, First-Out

**Aplica-se em**:

1. **Venda**: Primeiro token mintado = primeiro vendido
2. **Backing**: Primeiro consumidor a comprar = primeiro desbloqueado
3. **Compensação**: Primeiro token disponível = primeiro consumido

**Exemplo FIFO Backing**:

```yaml
Compras (ordem):
├─ Consumidor A: 200 tokens @ 10:00 (posição 1)
├─ Consumidor B: 300 tokens @ 10:05 (posição 2)
└─ Consumidor C: 500 tokens @ 10:10 (posição 3)

Backing: 400 NWC-F queimados

Quem pode compensar?
├─ Consumidor A: 200 ✅ (NWC-F queimado até pos. 1 = 200)
├─ Consumidor B: 200 ✅ (NWC-F queimado até pos. 2 = 400)
├─ Consumidor B: 100 ❌ (falta backing)
└─ Consumidor C: 500 ❌ (falta backing)
```

* * *

### 5.4. Rastreamento de NWC-F Queimado

**Tabela**: `NWCFBurnedTracking`

```yaml
// Cada originação vinculada registra quanto NWC-F foi queimado
{
  id: 1,
  futureUuid: 'ant-123',
  burnedAmount: 300,  // Originação #1
  burnedAt: '2025-01-28T10:00:00Z',
  originationId: 10
}

{
  id: 2,
  futureUuid: 'ant-123',
  burnedAmount: 200,  // Originação #2 (mesma antecipação!)
  burnedAt: '2025-01-28T12:00:00Z',
  originationId: 15
}

// Total queimado para 'ant-123': 300 + 200 = 500
```

**Validação para Compensação**:

```javascript
async function canCompensate(walletId, futureUuid, amount) {
  // 1. Posição FIFO do cliente
  const position = await getClientFifoPosition(walletId, futureUuid);

  // 2. Total NWC-F queimado
  const totalBurned = await sumBurnedAmount(futureUuid);

  // 3. Validar
  return totalBurned >= position;
}
```

* * *

## 🗄️ SCHEMAS DO BANCO DE DADOS

### 6.1. Wallet

```kotlin
model Wallet {
  walletId          Int      @id @default(autoincrement()) @map("wallet_id")
  address           String   @unique
  slug              String   @unique @default(uuid()) @db.Uuid
  userId            Int?     @map("user_id")
  user              User?    @relation(fields: [userId], references: [userId])
  isFutureWallet    Boolean  @default(false) @map("is_future_wallet")  // 🔑 Nova flag
  status            String   @default("active")
  createdAt         DateTime @default(now()) @map("created_at")
  updatedAt         DateTime @updatedAt @map("updated_at")

  tokenLots         TokenLot[]
  sentTransactions  BlockchainTransaction[] @relation("sent_transactions")
  receivedTransactions BlockchainTransaction[] @relation("received_transactions")

  @@index([userId], name: "idx_wallet_user")
  @@index([isFutureWallet], name: "idx_wallet_future")
  @@map("wallet")
}
```

* * *

### 6.2. BlockchainTransaction

```kotlin
model BlockchainTransaction {
  id                Int       @id @default(autoincrement())
  action            String    // 'Mint', 'Transfer', 'Burn'
  amount            Float
  status            String    // 'Pending', 'Completed', 'Failed'

  senderWalletId    Int?      @map("sender_wallet_id")
  senderWallet      Wallet?   @relation("sent_transactions", fields: [senderWalletId], references: [walletId])

  receiverWalletId  Int?      @map("receiver_wallet_id")
  receiverWallet    Wallet?   @relation("received_transactions", fields: [receiverWalletId], references: [walletId])

  futureUuid        String?   @map("future_uuid")  // 🔑 Liga ao sistema de antecipação
  referenceUuid     String?   @map("reference_uuid")  // UUID da originação ou antecipação

  transactionHash   String?   @map("transaction_hash")
  blockNumber       Int?      @map("block_number")
  gasUsed           String?   @map("gas_used")

  createdAt         DateTime  @default(now()) @map("created_at")
  completedAt       DateTime? @map("completed_at")

  tokenLot          TokenLot?

  @@index([receiverWalletId, action, futureUuid, status], name: "idx_blockchain_wallet_action")
  @@index([futureUuid, status], name: "idx_blockchain_future")
  @@index([referenceUuid], name: "idx_blockchain_reference")
  @@index([transactionHash], name: "idx_blockchain_tx_hash")
  @@index([createdAt(sort: Desc)], name: "idx_blockchain_created_at")
  @@map("blockchain_transaction")
}
```

* * *

### 6.3. TokenLot (Coração do Sistema FIFO)

#### 🎯 Versão Simplificada (Recomendada)

```kotlin
model TokenLot {
  lotId           Int      @id @default(autoincrement()) @map("lot_id")

  // ═══════════════════════════════════════════════════════════
  // ESSENCIAL - FIFO
  // ═══════════════════════════════════════════════════════════
  walletId        Int      @map("wallet_id")
  wallet          Wallet   @relation(fields: [walletId], references: [walletId])

  blockNumber     Int      @map("block_number")  // ⭐ CHAVE DO FIFO! (blockchain height)

  // ═══════════════════════════════════════════════════════════
  // VALORES - Rastreamento de Saldo
  // ═══════════════════════════════════════════════════════════
  originalAmount  Float    @map("original_amount")   // Quanto tinha inicialmente
  remainingAmount Float    @map("remaining_amount")  // ⭐ Quanto ainda tem (FIFO parcial)
  consumedAmount  Float    @map("consumed_amount")   // Quanto já foi usado

  // ═══════════════════════════════════════════════════════════
  // METADADOS MÍNIMOS
  // ═══════════════════════════════════════════════════════════
  futureUuid      String?  @map("future_uuid")       // NULL = normal, UUID = antecipação
  status          String                              // 'available', 'consumed', 'blocked'

  // ═══════════════════════════════════════════════════════════
  // RASTREABILIDADE - Links para Blockchain
  // ═══════════════════════════════════════════════════════════
  blockchainTransactionId Int     @unique @map("blockchain_transaction_id")
  blockchainTransaction   BlockchainTransaction @relation(fields: [blockchainTransactionId], references: [id])

  transactionHash         String  @map("transaction_hash")  // ⭐ Hash da transação (auditoria)

  // ═══════════════════════════════════════════════════════════
  // AUDITORIA
  // ═══════════════════════════════════════════════════════════
  createdAt       DateTime  @default(now()) @map("created_at")
  consumedAt      DateTime? @map("consumed_at")
  unlockedAt      DateTime? @map("unlocked_at")  // Quando foi desbloqueado (backing)

  // ═══════════════════════════════════════════════════════════
  // ÍNDICES OTIMIZADOS
  // ═══════════════════════════════════════════════════════════
  @@index([walletId, status, blockNumber(sort: Asc)], name: "idx_fifo_wallet")
  @@index([futureUuid, blockNumber(sort: Asc)], name: "idx_fifo_anticipation")
  @@index([transactionHash], name: "idx_transaction_hash")
  @@index([blockNumber(sort: Asc)], name: "idx_block_number")

  @@map("token_lot")
}
```

**Status Possíveis**:
*   `available`: Token disponível para compensação
*   `blocked`: Token bloqueado (antecipação sem backing suficiente)
*   `consumed`: Token já foi compensado (remainingAmount = 0)

**Campos Removidos** (simplificação):
*   ❌ `lotType` - inferido de `futureUuid` (NULL = normal, !NULL = antecipação)
*   ❌ `originationId` - não essencial para FIFO
*   ❌ `anticipationId` - não essencial para FIFO
*   ❌ `backedByOriginationId` - não essencial para FIFO
*   ❌ `tokenPrice` - disponível na BlockchainTransaction

**Campos Mantidos/Adicionados**:
*   ✅ `walletId` + `blockNumber` - **núcleo do FIFO**
*   ✅ `remainingAmount` - **crítico para compensação parcial**
*   ✅ `futureUuid` - **necessário para validação de backing**
*   ✅ `transactionHash` - **auditoria e rastreabilidade** ⭐
*   ✅ `unlockedAt` - **rastreamento de backing**
* * *

#### 📋 Versão Completa (Opcional - com metadados extras)
<details>

```kotlin
<summary>Clique para ver versão com todos os campos</summary>model TokenLot {
  lotId                     Int       @id @default(autoincrement()) @map("lot_id")

  blockchainTransactionId   Int       @unique @map("blockchain_transaction_id")
  blockchainTransaction     BlockchainTransaction @relation(fields: [blockchainTransactionId], references: [id])

  blockNumber               Int       @map("block_number")  // ⭐ CHAVE DO FIFO! (blockchain height)
  transactionHash           String    @map("transaction_hash")  // ⭐ Hash da transação

  walletId                  Int       @map("wallet_id")
  wallet                    Wallet    @relation(fields: [walletId], references: [walletId])

  futureUuid                String?   @map("future_uuid")  // 🔑 NUNCA é removido!
  lotType                   String    @map("lot_type")     // 'origination', 'anticipation'

  originationId             Int?      @map("origination_id")
  origination               Origination? @relation(fields: [originationId], references: [originationId])

  anticipationId            Int?      @map("anticipation_id")
  anticipation              Anticipation? @relation(fields: [anticipationId], references: [anticipationId])

  backedByOriginationId     Int?      @map("backed_by_origination_id")
  backedByOrigination       Origination? @relation("backed_lots", fields: [backedByOriginationId], references: [originationId])

  originalAmount            Float     @map("original_amount")
  remainingAmount           Float     @map("remaining_amount")
  consumedAmount            Float     @map("consumed_amount")

  status                    String    // 'blocked', 'available', 'consumed'
  tokenPrice                Float?    @map("token_price")

  createdAt                 DateTime  @default(now()) @map("created_at")
  consumedAt                DateTime? @map("consumed_at")
  unlockedAt                DateTime? @map("unlocked_at")

  @@index([walletId, status, futureUuid, lotType, blockNumber(sort: Asc)], name: "idx_fifo_compensation_queue")
  @@index([futureUuid, blockNumber(sort: Asc)], name: "idx_fifo_position")  // 🔑 FIFO por blockHeight (blockchain!)
  @@index([originationId, status], name: "idx_lot_origination")
  @@index([anticipationId, status], name: "idx_lot_anticipation")
  @@index([blockNumber(sort: Asc)], name: "idx_block_number")  // 🔑 Performance FIFO global
  @@index([transactionHash], name: "idx_transaction_hash")
  @@map("token_lot")
}
```

</details>
* * *

### 🔑 Como TokenLot Funciona com Transfers

**TokenLot registra EM QUAL WALLET o token está:**

```yaml
┌─────────────────────────────────────────────────────────────┐
│ MINT: Cria TokenLot na wallet receptora                     │
└─────────────────────────────────────────────────────────────┘

BlockchainTransaction:
├─ action: 'Mint'
├─ receiverWalletId: walletA
├─ amount: 1000
└─ blockNumber: 12345 ⭐

Sistema cria TokenLot:
├─ walletId: walletA  ← Token está na carteira A
├─ blockNumber: 12345 ⭐ ← Posição FIFO (blockchain height)
├─ originalAmount: 1000
└─ remainingAmount: 1000


┌─────────────────────────────────────────────────────────────┐
│ TRANSFER: Cria NOVO TokenLot na wallet destino              │
└─────────────────────────────────────────────────────────────┘

Cliente A vende 300 tokens para Cliente B:

BlockchainTransaction:
├─ action: 'Transfer'
├─ senderWalletId: walletA
├─ receiverWalletId: walletB
├─ amount: 300
└─ blockNumber: 12500 ⭐

Sistema:
1. Atualiza TokenLot de walletA:
   ├─ remainingAmount: 1000 → 700
   └─ (se 700 = 0, status: 'transferred')

2. Cria NOVO TokenLot para walletB:
   ├─ walletId: walletB  ← Token AGORA está na carteira B
   ├─ blockNumber: 12500 ⭐ ← NOVA posição FIFO (blockchain height)
   ├─ originalAmount: 300
   ├─ remainingAmount: 300
   ├─ future_uuid: (mesmo da origem)
   └─ createdAt: NOW  ← Timestamp de auditoria


┌─────────────────────────────────────────────────────────────┐
│ BURN: Atualiza TokenLot da wallet que está compensando      │
└─────────────────────────────────────────────────────────────┘

Cliente B compensa 200 tokens:

BlockchainTransaction:
├─ action: 'Burn'
├─ senderWalletId: walletB
└─ amount: 200

Sistema atualiza TokenLot de walletB:
├─ remainingAmount: 300 → 100
├─ consumedAmount: 0 → 200
└─ (se remaining = 0, status: 'consumed')
```

**Por que TokenLot precisa do walletId E blockNumber?**

1. **FIFO por Wallet**: Cada cliente tem sua própria fila FIFO baseada em blockNumber

```sql
SELECT * FROM token_lot
WHERE wallet_id = $clienteB
ORDER BY block_number ASC  -- ⭐ FIFO de B (blockchain height!)
```

2. **Saldo por Wallet**: Saber quanto cada um tem

```sql
SELECT SUM(remaining_amount) FROM token_lot
WHERE wallet_id = $clienteA AND status = 'available'
```

3. **Posição FIFO correta**: Cliente B entra na fila quando COMPRA, não quando token foi mintado

```java
Mint: 10:00 → walletA (originador) blockNumber=100
Transfer A→B: 15:00 → walletB cria TokenLot (blockNumber=105)
Transfer A→C: 16:00 → walletC cria TokenLot (blockNumber=110)

FIFO de antecipação (por blockNumber - blockchain height):
1º B (blockNumber=105) ← primeiro a ser desbloqueado
2º C (blockNumber=110)
```

**Resumo**:
*   ✅ TokenLot **SIM** rastreia transfers
*   ✅ Cada transfer **cria novo TokenLot** na wallet destino
*   ✅ `walletId` indica **onde o token está AGORA**
*   ✅ `blockNumber` indica **posição na fila FIFO** (blockchain height) ⭐
* * *

### 6.3.2. 🔄 Ciclo de Vida do TokenLot (Eventos e Triggers)

**MAPEAMENTO COMPLETO: Quando TokenLot é Criado/Atualizado**

```sql
┌─────────────────────────────────────────────────────────────────┐
│ OPERAÇÃO          │ TRIGGER/EVENTO                  │ AÇÃO      │
├───────────────────┼─────────────────────────────────┼───────────┤
│ 1. MINT           │ DB Trigger (automático)         │ CREATE    │
│ 2. TRANSFER       │ DB Trigger (automático)         │ CREATE    │
│ 3. BURN           │ Compensation Service            │ UPDATE    │
│ 4. BACKING        │ Origination Service             │ UPDATE    │
└─────────────────────────────────────────────────────────────────┘
```

* * *

#### 1️⃣ MINT → Cria TokenLot (AUTOMÁTICO via Trigger)

**Quando acontece**:
*   ✅ Mint de antecipação (NWC com future\_uuid)
*   ✅ Mint de originação normal (NWC sem future\_uuid)

**Fluxo**:

```sql
BlockchainTransaction (Mint)
    ↓
DB Trigger: create_token_lot_on_transaction
    ↓
INSERT INTO token_lot
```

**Trigger SQL**:

```sql
CREATE TRIGGER create_token_lot_on_mint
AFTER INSERT ON blockchain_transaction
FOR EACH ROW
WHEN (NEW.action = 'Mint' AND NEW.status = 'Completed')
BEGIN
  INSERT INTO token_lot (
    blockchain_transaction_id,
    block_number,
    wallet_id,
    future_uuid,
    lot_type,
    origination_id,
    anticipation_id,
    original_amount,
    remaining_amount,
    consumed_amount,
    status,
    token_price,
    created_at
  )
  VALUES (
    NEW.id,
    NEW.block_number,                    -- ⭐ CHAVE FIFO (blockchain!)
    NEW.receiver_wallet_id,              -- 🔑 Wallet receptora
    NEW.future_uuid,                     -- NULL ou UUID
    CASE
      WHEN NEW.future_uuid IS NULL THEN 'origination'
      ELSE 'anticipation'
    END,
    NEW.origination_id,
    NEW.anticipation_id,
    NEW.amount,
    NEW.amount,                          -- remainingAmount = amount
    0,                                   -- consumedAmount = 0
    CASE
      WHEN NEW.future_uuid IS NULL THEN 'available'
      ELSE 'blocked'                     -- Antecipação começa bloqueada
    END,
    NEW.token_price,
    CURRENT_TIMESTAMP
  );
END;
```

**Exemplo**:

```yaml
// Sistema minta 1000 NWC
await nwcContract.mint({
  to: originatorWallet.address,
  amount: 1000
});

// ✅ Trigger AUTOMÁTICO cria TokenLot:
// {
//   lotId: 123,
//   walletId: originatorWallet.id,
//   originalAmount: 1000,
//   remainingAmount: 1000,
//   status: 'available'
// }
```

* * *

#### 2️⃣ TRANSFER → Cria NOVO TokenLot (AUTOMÁTICO via Trigger)

**Quando acontece**:
*   ✅ Venda no marketplace (A → B)
*   ✅ Revenda (B → C)
*   ✅ Qualquer transferência on-chain

**Fluxo**:

```sql
BlockchainTransaction (Transfer)
    ↓
DB Trigger: create_token_lot_on_transfer
    ↓
1. UPDATE token_lot (origem) → remainingAmount -= amount
2. INSERT token_lot (destino) → novo lote
```

**Trigger SQL**:

```sql
CREATE TRIGGER create_token_lot_on_transfer
AFTER INSERT ON blockchain_transaction
FOR EACH ROW
WHEN (NEW.action = 'Transfer' AND NEW.status = 'Completed')
BEGIN
  -- 1. Consumir lotes do remetente (FIFO)
  WITH sender_lots AS (
    SELECT lot_id, remaining_amount, block_number
    FROM token_lot
    WHERE wallet_id = NEW.sender_wallet_id
      AND status = 'available'
    ORDER BY block_number ASC  -- FIFO (blockchain!)
  )
  -- [Lógica de consumo FIFO aqui]

  -- 2. Criar NOVO lote para destinatário
  INSERT INTO token_lot (
    blockchain_transaction_id,
    block_number,                        -- ⭐ CHAVE FIFO (blockchain!)
    wallet_id,                           -- 🔑 Wallet DESTINO
    future_uuid,
    lot_type,
    original_amount,
    remaining_amount,
    consumed_amount,
    status,
    created_at
  )
  VALUES (
    NEW.id,
    NEW.block_number,                    -- ⭐ NOVA posição FIFO (blockchain!)
    NEW.receiver_wallet_id,              -- Destino
    NEW.future_uuid,
    NEW.lot_type,
    NEW.amount,
    NEW.amount,
    0,
    NEW.future_uuid IS NULL ? 'available' : 'blocked',
    CURRENT_TIMESTAMP
  );
END;
```

**Exemplo**:

```cs
// Cliente A vende 100 tokens para Cliente B
await nwcContract.transfer({
  from: clienteA.wallet.address,
  to: clienteB.wallet.address,
  amount: 100
});

// ✅ Trigger AUTOMÁTICO:
// 1. UPDATE token_lot WHERE walletId=A → remainingAmount -= 100
// 2. INSERT token_lot WHERE walletId=B → novo lote de 100
```

* * *

#### 3️⃣ BURN (Compensação) → Atualiza TokenLot (MANUAL via Service)

**Quando acontece**:
*   ✅ Consumidor compensa tokens

**Fluxo**:

```java
POST /compensations
    ↓
CompensationService.compensate()
    ↓
TokenLotService.consumeTokenLotsFIFO()
    ↓
UPDATE token_lot (remainingAmount, consumedAmount)
```

**Código TypeScript**:

```typescript
// CompensationService
async compensate(walletId: number, amount: number) {
  // 1. Validar FIFO backing (se for future_uuid)
  await this.tokenLotService.validateFIFOBacking(walletId, amount);

  // 2. Consumir lotes FIFO ⭐ MANUAL
  const consumedLots = await this.tokenLotService.consumeTokenLotsFIFO(
    walletId,
    amount
  );

  // 3. Burn on-chain
  await this.nwcContract.burn({
    from: wallet.address,
    amount
  });
}

// TokenLotService.consumeTokenLotsFIFO()
async consumeTokenLotsFIFO(walletId: number, amount: number) {
  // Buscar lotes disponíveis (FIFO)
  const lots = await this.tokenLotRepo.findMany({
    where: {
      walletId,
      status: 'available',
      remainingAmount: { gt: 0 }
    },
    orderBy: { blockNumber: 'asc' }  // FIFO (blockchain height!)
  });

  let remaining = amount;
  const consumed = [];

  for (const lot of lots) {
    const toConsume = Math.min(remaining, lot.remainingAmount);

    // ⭐ UPDATE TokenLot
    await this.tokenLotRepo.update({
      where: { lotId: lot.lotId },
      data: {
        remainingAmount: lot.remainingAmount - toConsume,
        consumedAmount: lot.consumedAmount + toConsume,
        status: lot.remainingAmount === toConsume ? 'consumed' : 'available',
        consumedAt: lot.remainingAmount === toConsume ? new Date() : undefined
      }
    });

    consumed.push({ lotId: lot.lotId, amount: toConsume });
    remaining -= toConsume;

    if (remaining === 0) break;
  }

  return consumed;
}
```

**Exemplo**:

```cs
// Cliente compensa 150 tokens
await compensationService.compensate(clienteA.walletId, 150);

// ✅ UPDATE token_lot:
// Lote 1: remainingAmount 200 → 50, consumedAmount 0 → 150
```

* * *

#### 4️⃣ BACKING (Consolidação) → Atualiza status (MANUAL via Service)

**Quando acontece**:
*   ✅ Admin cria originação vinculada

**Fluxo**:

```java
POST /admin/originations (com anticipationId)
    ↓
OriginationService.processBackingOrigination()
    ↓
1. Burn NWC-F
2. UPDATE token_lot (status: blocked → available)
```

**Código TypeScript**:

```typescript
// OriginationService
async processBackingOrigination(origination: Origination) {
  // 1. Burn NWC-F da futureWallet
  await this.nwcFutureContract.burn({
    from: futureWallet.address,
    amount: origination.balance
  });

  // 2. Registrar tracking
  await this.nwcfBurnedRepo.create({
    data: {
      futureUuid: anticipation.slug,
      anticipationId: anticipation.anticipationId,
      burnedAmount: origination.balance,
      originationId: origination.originationId
    }
  });

  // 3. ⭐ DESBLOQUEAR tokens (FIFO)
  await this.tokenLotService.unlockAnticipationTokens(
    anticipation.slug,
    origination.balance
  );
}

// TokenLotService
async unlockAnticipationTokens(futureUuid: string, amount: number) {
  // Buscar lotes bloqueados (FIFO)
  const lots = await this.tokenLotRepo.findMany({
    where: {
      futureUuid,
      status: 'blocked'
    },
    orderBy: { blockNumber: 'asc' }  // FIFO (blockchain height!)
  });

  let remaining = amount;

  for (const lot of lots) {
    const toUnlock = Math.min(remaining, lot.remainingAmount);

    // ⭐ UPDATE TokenLot (blocked → available)
    await this.tokenLotRepo.update({
      where: { lotId: lot.lotId },
      data: {
        status: 'available',              // Desbloqueia!
        unlockedAt: new Date(),
        backedByOriginationId: origination.originationId
      }
    });

    remaining -= toUnlock;
    if (remaining === 0) break;
  }
}
```

**Exemplo**:

```cs
// Admin cria originação vinculada de 400 tokens
await originationService.createOrigination({
  propertyId: X,
  balance: 400,
  anticipationId: Y
});

// ✅ UPDATE token_lot:
// WHERE future_uuid='Y' AND status='blocked'
// SET status='available', unlockedAt=NOW()
// LIMIT 400 tokens (FIFO)
```

* * *

### 📊 Tabela Resumo: Quem Mexe em TokenLot?

```sql
┌──────────────┬────────────────────────┬───────────┬──────────────────┐
│ Operação     │ Disparo                │ Tipo      │ Campo Afetado    │
├──────────────┼────────────────────────┼───────────┼──────────────────┤
│ MINT         │ DB Trigger (auto)      │ CREATE    │ -                │
│ TRANSFER     │ DB Trigger (auto)      │ CREATE    │ -                │
│ BURN         │ Service (manual)       │ UPDATE    │ remaining/       │
│              │                        │           │ consumed         │
│ BACKING      │ Service (manual)       │ UPDATE    │ status           │
│              │                        │           │ (blocked→avail)  │
└──────────────┴────────────────────────┴───────────┴──────────────────┘
```

* * *

### 🔔 Eventos e Listeners

**Blockchain Listeners** (monitoram eventos on-chain):

```typescript
// blockchain.listener.ts
@OnEvent('blockchain.transaction.confirmed')
async handleTransactionConfirmed(tx: BlockchainTransaction) {
  // Trigger já criou/atualizou TokenLot automaticamente
  // Listener só envia notificações/webhooks
  await this.notificationService.notify({
    walletId: tx.receiverWalletId,
    type: 'tokens_received',
    amount: tx.amount
  });
}
```

**IMPORTANTE**:
*   ✅ Triggers fazem a sincronização automática (CREATE)
*   ✅ Services fazem operações complexas (UPDATE)
*   ✅ Listeners apenas notificam/auditam
* * *

### 🎯 Resumo do Ciclo de Vida

```sql
TokenLot Lifecycle:

1. NASCIMENTO (CREATE)
   ├─ Mint → Trigger automático
   └─ Transfer → Trigger automático

2. VIDA (UPDATE)
   ├─ Burn → Service manual (consumo FIFO)
   └─ Backing → Service manual (desbloqueio FIFO)

3. MORTE (status='consumed')
   └─ Quando remainingAmount = 0
```

* * *

### 6.4. Anticipation

```kotlin
model Anticipation {
  anticipationId  Int      @id @default(autoincrement()) @map("anticipation_id")
  slug            String   @unique @default(uuid()) @db.Uuid

  userId          Int      @map("user_id")  // 🔑 Dono da antecipação (originador)
  user            User     @relation(fields: [userId], references: [userId])

  tokenAmount        Float    @map("token_amount")        // Total de tokens da antecipação
  consolidatedAmount Float    @default(0) @map("consolidated_amount")  // 🟢 Quantidade JÁ CONSOLIDADA (com originação vinculada)
  pendingAmount      Float    @map("pending_amount")              // 🟡 Quantidade PENDENTE (aguardando originação)

  tokenPrice      Float    @map("token_price")  // Preço por token (ex: R$ 0,80)
  totalValue      Float    @map("total_value")  // tokenAmount × tokenPrice

  status          String   // 'created', 'approved', 'minted', 'partial', 'complete', 'canceled'

  createdAt       DateTime @default(now()) @map("created_at")
  approvedAt      DateTime? @map("approved_at")
  mintedAt        DateTime? @map("minted_at")
  canceledAt      DateTime? @map("canceled_at")
  cancelReason    String?  @map("cancel_reason") @db.Text

  createdBy       Int?     @map("created_by")   // Admin que criou
  approvedBy      Int?     @map("approved_by")  // Admin que aprovou

  originations    Origination[]     // 🔑 Múltiplas originações vinculadas!
  tokenLots       TokenLot[]
  burnedTracking  NWCFBurnedTracking[]

  @@index([userId], name: "idx_anticipation_user")
  @@index([status], name: "idx_anticipation_status")
  @@index([createdAt], name: "idx_anticipation_created_at")
  @@map("anticipation")
}
```

**Status da Antecipação**:
*   `created`: Criada pelo admin
*   `approved`: Aprovada pelo admin
*   `minted`: Tokens mintados para futureWallet
*   `partial`: Consolidação parcial (consolidatedAmount < tokenAmount)
*   `complete`: Consolidação completa (consolidatedAmount === tokenAmount)
*   `canceled`: Cancelada
* * *

### 6.5. Origination

```kotlin
model Origination {
  originationId   Int       @id @default(autoincrement()) @map("origination_id")
  slug            String    @unique @default(uuid()) @db.Uuid

  harvest         String
  balance         Int
  status          String

  anticipationId  Int?      @map("anticipation_id")  // 🔑 NULL = normal, NOT NULL = vinculada
  anticipation    Anticipation? @relation(fields: [anticipationId], references: [anticipationId])

  propertyId      Int       @map("property_id")  // 🔑 Propriedade (vincula ao originador)
  property        Property  @relation(fields: [propertyId], references: [propertyId])

  userId          Int       @map("user_id")  // 🔑 Originador (dono da propriedade)
  user            User      @relation(fields: [userId], references: [userId])

  createdBy       Int       @map("created_by")  // 🔑 Admin que criou
  createdByUser   User      @relation("created_originations", fields: [createdBy], references: [userId])

  createdAt       DateTime  @default(now()) @map("created_at")
  approvedAt      DateTime? @map("approved_at")

  tokenLots       TokenLot[]
  backedLots      TokenLot[] @relation("backed_lots")

  @@index([anticipationId], name: "idx_origination_anticipation")
  @@index([userId], name: "idx_origination_user")
  @@index([propertyId], name: "idx_origination_property")
  @@index([createdBy], name: "idx_origination_created_by")
  @@map("origination")
}
```

**Tipos de Originação**:
1. **Normal** (`anticipationId = NULL`):
    *   Minta tokens novos
    *   Distribui conforme percentuais
2. **Vinculada** (`anticipationId != NULL`):
    *   NÃO minta tokens
    *   Burn NWC-F da futureWallet
    *   Atualiza backing da antecipação
* * *

### 6.6. NWCFBurnedTracking (Rastreamento de Backing)

```kotlin
model NWCFBurnedTracking {
  id              Int       @id @default(autoincrement())

  futureUuid      String    @map("future_uuid")

  anticipationId  Int       @map("anticipation_id")
  anticipation    Anticipation @relation(fields: [anticipationId], references: [anticipationId])

  burnedAmount    Float     @map("burned_amount")  // Quanto foi queimado nesta originação
  burnedAt        DateTime  @map("burned_at")

  originationId   Int?      @map("origination_id")  // Qual originação causou
  origination     Origination? @relation(fields: [originationId], references: [originationId])

  @@index([futureUuid], name: "idx_nwcf_burned_future")
  @@index([anticipationId], name: "idx_nwcf_burned_anticipation")
  @@map("nwcf_burned_tracking")
}
```

**Para que serve**:
*   Rastreia quanto NWC-F foi queimado por antecipação
*   Permite backing progressivo (múltiplas originações)
*   Usado na validação de compensação (FIFO)
* * *

## 🔄 IMPLEMENTAÇÃO DOS FLUXOS

### 7.1. Criar Antecipação (Admin)

```kotlin
// POST /admin/anticipations
@Post()
@UseGuards(AdminGuard)
async createAnticipation(@Body() dto: CreateAnticipationDto) {
  // 1. Validações
  if (dto.tokenPrice >= 1.0) {
    throw new BadRequestException('Preço deve ser menor que R$ 1,00');
  }

  // 2. Verificar se usuário é originador
  const user = await this.userService.findById(dto.userId);
  if (user.role !== 'ORIGINATOR') {
    throw new BadRequestException('Usuário deve ser originador');
  }

  // 3. Criar antecipação
  const anticipation = await this.anticipationRepo.create({
    data: {
      userId: dto.userId,
      tokenAmount: dto.tokenAmount,
      tokenPrice: dto.tokenPrice,
      totalValue: dto.tokenAmount * dto.tokenPrice,
      consolidatedAmount: 0,       // 🟢 Inicia com 0 (nada consolidado)
      pendingAmount: dto.tokenAmount, // 🟡 Tudo pendente inicialmente
      status: 'created',
      createdBy: currentUser.id
    }
  });

  return anticipation;
}

// PUT /admin/anticipations/:id/approve
@Put(':id/approve')
@UseGuards(AdminGuard)
async approveAnticipation(@Param('id') id: number) {
  // 1. Atualizar status
  await this.anticipationRepo.update({
    where: { id },
    data: {
      status: 'approved',
      approvedAt: new Date(),
      approvedBy: currentUser.id
    }
  });

  // 2. Emitir evento para mint
  this.eventBus.publish(
    new AnticipationApprovedEvent(anticipation)
  );
}

// Listener: Mint automático após aprovação
@EventsHandler(AnticipationApprovedEvent)
async handleAnticipationApproved(event: AnticipationApprovedEvent) {
  const { anticipation } = event;

  // 1. Buscar futureWallet
  const futureWallet = await this.walletRepo.findOne({
    where: { isFutureWallet: true }
  });

  // 2. Mint NWC-F na blockchain
  const txNWCF = await this.nwcFutureContract.mint({
    to: futureWallet.address,
    amount: anticipation.tokenAmount,
    futureUuid: anticipation.slug
  });

  // 3. Mint NWC na blockchain
  const txNWC = await this.nwcContract.mint({
    to: futureWallet.address,
    amount: anticipation.tokenAmount,
    futureUuid: anticipation.slug
  });

  // 4. Registrar transações
  await this.blockchainTxRepo.create({
    action: 'Mint',
    amount: anticipation.tokenAmount,
    receiverWalletId: futureWallet.walletId,
    futureUuid: anticipation.slug,
    referenceUuid: anticipation.slug,
    transactionHash: txNWC.hash,
    status: 'Completed'
  });

  // 5. Criar SELL order automática
  await this.orderRepo.create({
    userId: anticipation.userId,  // Em nome do originador!
    type: 'SELL',
    amount: anticipation.tokenAmount,
    price: anticipation.tokenPrice,
    futureUuid: anticipation.slug,
    source: 'anticipation_auto',
    status: 'pending'
  });

  // 6. Atualizar antecipação
  await this.anticipationRepo.update({
    where: { id: anticipation.id },
    data: {
      status: 'minted',
      mintedAt: new Date()
    }
  });
}
```

* * *

### 7.2. Criar Originação (Admin)

```kotlin
// POST /admin/originations
@Post()
@UseGuards(AdminGuard)
async createOrigination(
  @Body() dto: CreateOriginationDto,
  @CurrentUser() admin: User
) {
  // ═══════════════════════════════════════════════════════════
  // VALIDAÇÕES
  // ═══════════════════════════════════════════════════════════

  // 1. Validar se propriedade existe e pegar originador
  const property = await this.propertyRepo.findUnique({
    where: { id: dto.propertyId },
    include: { user: true }  // Originador dono da propriedade
  });

  if (!property) {
    throw new NotFoundException('Propriedade não encontrada');
  }

  const originator = property.user;  // Originador (dono da propriedade)

  // 2. Se for originação vinculada, validar antecipação
  if (dto.anticipationId) {
    const anticipation = await this.anticipationRepo.findUnique({
      where: { id: dto.anticipationId }
    });

    if (!anticipation) {
      throw new NotFoundException('Antecipação não encontrada');
    }

    // Validar se antecipação é do mesmo originador
    if (anticipation.userId !== originator.id) {
      throw new BadRequestException(
        'Antecipação não pertence ao originador desta propriedade'
      );
    }

    // Nota: Split automático será aplicado se balance > pendingAmount
  }

  // ═══════════════════════════════════════════════════════════
  // Criar Originação
  // ═══════════════════════════════════════════════════════════
  const origination = await this.originationRepo.create({
    data: {
      propertyId: dto.propertyId,
      userId: originator.id,  // Originador (via propriedade)
      harvest: dto.harvest,
      balance: dto.balance,
      anticipationId: dto.anticipationId,
      status: 'approved',
      createdBy: admin.id  // Admin que criou
    }
  });

  // ═══════════════════════════════════════════════════════════
  // DECISÃO: Vinculada ou Normal?
  // ═══════════════════════════════════════════════════════════
  if (dto.anticipationId) {
    // ───────────────────────────────────────────────────────
    // ORIGINAÇÃO VINCULADA = BACKING
    // ───────────────────────────────────────────────────────
    await this.processBackingOrigination(origination);

  } else {
    // ───────────────────────────────────────────────────────
    // ORIGINAÇÃO NORMAL
    // ───────────────────────────────────────────────────────
    await this.processNormalOrigination(origination);
  }

  return origination;
}

// Processar Originação Vinculada (Consolidação)
async processBackingOrigination(origination: Origination) {
  const anticipation = await this.anticipationRepo.findUnique({
    where: { id: origination.anticipationId }
  });

  const futureWallet = await this.walletRepo.findOne({
    where: { isFutureWallet: true }
  });

  // ═══════════════════════════════════════════════════════════════
  // VERIFICAR SE PRECISA SPLIT AUTOMÁTICO
  // ═══════════════════════════════════════════════════════════════
  if (origination.balance > anticipation.pendingAmount) {
    // ─────────────────────────────────────────────────────────────
    // SPLIT AUTOMÁTICO: Consolidação + Originação Normal
    // ─────────────────────────────────────────────────────────────
    const forConsolidation = anticipation.pendingAmount;
    const forNormal = origination.balance - forConsolidation;

    console.log(`Split automático: ${forConsolidation} consolidação + ${forNormal} normal`);

    // 1. BURN NWC-F (apenas a parte da consolidação)
    const txBurn = await this.nwcFutureContract.burn({
      from: futureWallet.address,
      amount: forConsolidation
    });

    // 2. Registrar rastreamento (apenas consolidação)
    await this.nwcfBurnedRepo.create({
      data: {
        futureUuid: anticipation.slug,
        anticipationId: anticipation.anticipationId,
        burnedAmount: forConsolidation,
        burnedAt: new Date(),
        originationId: origination.originationId
      }
    });

    // 3. Atualizar antecipação (consolidação completa)
    await this.anticipationRepo.update({
      where: { id: anticipation.anticipationId },
      data: {
        consolidatedAmount: { increment: forConsolidation },
        pendingAmount: { decrement: forConsolidation },
        status: 'complete' // Tudo consolidado
      }
    });

    // 4. MINT NWC normal da sobra (SEM future_uuid)
    const txMint = await this.nwcContract.mint({
      to: origination.user.wallet.address,
      amount: forNormal
      // SEM future_uuid! Token normal
    });

    // 5. Registrar transação da sobra
    await this.blockchainTxRepo.create({
      action: 'Mint',
      amount: forNormal,
      receiverWalletId: origination.user.wallet.walletId,
      futureUuid: null, // 🔑 SEM future_uuid
      referenceUuid: origination.slug,
      transactionHash: txMint.hash,
      status: 'Completed'
    });

    // 6. Distribuir sobra conforme percentuais
    await this.distributeTokens(origination, forNormal);

  } else {
    // ─────────────────────────────────────────────────────────────
    // CONSOLIDAÇÃO TOTAL (sem sobra)
    // ─────────────────────────────────────────────────────────────

    // 1. 🔴 NÃO MINTAR TOKENS! (já existem com consumidores)

    // 2. BURN NWC-F da futureWallet
    const txBurn = await this.nwcFutureContract.burn({
      from: futureWallet.address,
      amount: origination.balance
    });

    // 3. Registrar rastreamento
    await this.nwcfBurnedRepo.create({
      data: {
        futureUuid: anticipation.slug,
        anticipationId: anticipation.anticipationId,
        burnedAmount: origination.balance,
        burnedAt: new Date(),
        originationId: origination.originationId
      }
    });

    // 4. Atualizar antecipação
    const newPendingAmount = anticipation.pendingAmount - origination.balance;

    await this.anticipationRepo.update({
      where: { id: anticipation.anticipationId },
      data: {
        consolidatedAmount: { increment: origination.balance },
        pendingAmount: { decrement: origination.balance },
        status: newPendingAmount === 0 ? 'complete' : 'partial'
      }
    });
  }
}

// Processar Originação Normal
async processNormalOrigination(origination: Origination) {
  // 1. ✅ MINTAR TOKENS
  const tx = await this.nwcContract.mint({
    to: user.wallet.address,
    amount: origination.balance
  });

  // 2. Registrar transação
  await this.blockchainTxRepo.create({
    action: 'Mint',
    amount: origination.balance,
    receiverWalletId: user.wallet.walletId,
    futureUuid: null,  // Sem future_uuid
    referenceUuid: origination.slug,
    transactionHash: tx.hash,
    status: 'Completed'
  });

  // 3. Distribuir conforme percentuais
  await this.distributeTokens(origination);
}
```

* * *

### 7.3. Validação de Compensação

```typescript
// POST /compensations
@Post()
@UseGuards(ConsumerGuard)
async compensate(
  @Body() dto: CompensationDto,
  @CurrentUser() user: User
) {
  // 1. Buscar lotes FIFO disponíveis
  const lots = await this.getAvailableLotsFIFO(user.wallet.walletId);

  // 2. Validar saldo
  const totalAvailable = lots.reduce((sum, lot) =>
    sum + lot.remainingAmount, 0
  );

  if (totalAvailable < dto.amount) {
    throw new BadRequestException('Saldo insuficiente');
  }

  // 3. Validar backing (future_uuid)
  for (const lot of lots) {
    if (lot.futureUuid !== null) {
      // Validar se NWC-F foi queimado (FIFO)
      const canCompensate = await this.validateFIFOBacking(
        user.wallet.walletId,
        lot.futureUuid,
        lot.remainingAmount
      );

      if (!canCompensate) {
        throw new BadRequestException(
          `Token bloqueado (future_uuid=${lot.futureUuid}) - aguardando backing`
        );
      }
    }
  }

  // 4. Consumir lotes FIFO
  const consumedLots = await this.consumeTokenLotsFIFO(
    user.wallet.walletId,
    dto.amount
  );

  // 5. Burn na blockchain
  const tx = await this.nwcContract.burn({
    from: user.wallet.address,
    amount: dto.amount
  });

  // 6. Registrar transação
  await this.blockchainTxRepo.create({
    action: 'Burn',
    amount: dto.amount,
    senderWalletId: user.wallet.walletId,
    transactionHash: tx.hash,
    status: 'Completed'
  });

  return { success: true, amount: dto.amount };
}

// Validar FIFO Backing
async validateFIFOBacking(
  walletId: number,
  futureUuid: string,
  amount: number
): Promise<boolean> {
  // 1. Calcular posição FIFO do cliente
  const lots = await this.tokenLotRepo.findMany({
    where: { futureUuid },
    orderBy: { blockNumber: 'asc' }  // FIFO (blockchain height!)
  });

  let accumulated = 0;
  let clientPosition = 0;

  for (const lot of lots) {
    accumulated += lot.originalAmount;
    if (lot.walletId === walletId) {
      clientPosition = accumulated;
      break;
    }
  }

  // 2. Total NWC-F queimado
  const result = await this.nwcfBurnedRepo.aggregate({
    where: { futureUuid },
    _sum: { burnedAmount: true }
  });

  const totalBurned = result._sum.burnedAmount || 0;

  // 3. Validar
  return totalBurned >= clientPosition;
}
```

* * *

## 🛠️ PLANO DE IMPLEMENTAÇÃO
[@Evelyn Cleto](#user_mention#81597570) ajusta as tasks de acordo com esse plano por favor?
### Fase 0: Migração de Dados Históricos (3 dias) 🔴

**Dia 1: Análise e Preparação**
- [ ] Auditar transações existentes no banco
- [ ] Identificar todos os Mint/Transfer históricos
- [ ] Validar integridade: blockNumber preenchido em todas as transações
- [ ] Criar script de análise de impacto

**Dia 2: Script de Migração**
- [ ] Criar script de população: `scripts/migrate-token-lots.ts`

```less
// Objetivo: Popular TokenLot para transações históricas
// Lógica:
// 1. Buscar todos Mint/Transfer (ORDER BY blockNumber ASC)
// 2. Para cada transação:
//    - Se Mint: criar TokenLot inicial
//    - Se Transfer:
//      a) Consumir lotes FIFO do sender
//      b) Criar novo TokenLot para receiver
// 3. Ajustar remainingAmount baseado em Burns posteriores
```

- [ ] Implementar lógica de reconstrução FIFO
- [ ] Adicionar validações de consistência
- [ ] Criar rollback safety (transação única)

**Dia 3: Execução e Validação**
- [ ] Executar migração em ambiente de DEV
- [ ] Validar: `SUM(remainingAmount)` = saldo on-chain atual
- [ ] Validar: Todas as carteiras têm TokenLots
- [ ] Executar migração em STAGING
- [ ] Testes de compensação FIFO com dados migrados
- [ ] Documentar discrepâncias (se houver)
- [ ] 🚨 **Preparar downtime** para produção (30-60min)

**Script de Migração (Exemplo)**:

```javascript
async function migrateHistoricalTokenLots() {
  console.log('🔄 Iniciando migração de TokenLots...');

  // 1. Buscar todas as transações (Mint, Transfer, Burn)
  const transactions = await prisma.blockchainTransaction.findMany({
    where: {
      status: 'Completed',
      action: { in: ['Mint', 'Transfer', 'Burn'] }
    },
    orderBy: { blockNumber: 'asc' }
  });

  console.log(`📊 Total de transações: ${transactions.length}`);

  // 2. Estado temporário (wallet -> lotes)
  const walletLots = new Map<number, TokenLot[]>();

  // 3. Processar cada transação
  for (const tx of transactions) {
    if (tx.action === 'Mint' || tx.action === 'Transfer') {
      // Criar TokenLot
      await prisma.tokenLot.create({
        data: {
          blockchainTransactionId: tx.id,
          transactionHash: tx.transactionHash,
          blockNumber: tx.blockNumber,
          walletId: tx.receiverWalletId,
          futureUuid: tx.futureUuid,
          originalAmount: tx.amount,
          remainingAmount: tx.amount,
          consumedAmount: 0,
          status: tx.futureUuid ? 'blocked' : 'available',
          createdAt: tx.completedAt || tx.createdAt
        }
      });

      // Se for Transfer, consumir lotes do sender
      if (tx.action === 'Transfer') {
        await consumeLotsFIFO(tx.senderWalletId, tx.amount);
      }
    }

    if (tx.action === 'Burn') {
      // Consumir lotes FIFO do sender
      await consumeLotsFIFO(tx.senderWalletId, tx.amount);
    }
  }

  console.log('✅ Migração concluída!');

  // 4. Validação final
  await validateMigration();
}

async function consumeLotsFIFO(walletId: number, amount: number) {
  const lots = await prisma.tokenLot.findMany({
    where: {
      walletId,
      remainingAmount: { gt: 0 }
    },
    orderBy: { blockNumber: 'asc' }
  });

  let remaining = amount;

  for (const lot of lots) {
    const toConsume = Math.min(remaining, lot.remainingAmount);

    await prisma.tokenLot.update({
      where: { lotId: lot.lotId },
      data: {
        remainingAmount: lot.remainingAmount - toConsume,
        consumedAmount: lot.consumedAmount + toConsume,
        status: lot.remainingAmount === toConsume ? 'consumed' : lot.status
      }
    });

    remaining -= toConsume;
    if (remaining === 0) break;
  }

  if (remaining > 0) {
    throw new Error(`Inconsistência: faltam ${remaining} tokens para wallet ${walletId}`);
  }
}

async function validateMigration() {
  // Validar que saldo TokenLot = saldo blockchain
  const wallets = await prisma.wallet.findMany();

  for (const wallet of wallets) {
    const lotBalance = await prisma.tokenLot.aggregate({
      where: { walletId: wallet.walletId },
      _sum: { remainingAmount: true }
    });

    const blockchainBalance = await getBlockchainBalance(wallet.address);

    if (lotBalance._sum.remainingAmount !== blockchainBalance) {
      throw new Error(
        `Inconsistência wallet ${wallet.walletId}: ` +
        `TokenLot=${lotBalance._sum.remainingAmount}, ` +
        `Blockchain=${blockchainBalance}`
      );
    }
  }

  console.log('✅ Validação: Todos os saldos conferem!');
}
```

* * *

### Fase 1: Preparação (2 dias)

**Dia 4: Schema e Migrations**
- [ ] Criar tabelas: `Anticipation`, `NWCFBurnedTracking`
- [ ] Adicionar campo `isFutureWallet` em `Wallet`
- [ ] Adicionar campo `futureUuid` em `BlockchainTransaction`
- [ ] Adicionar campo `anticipationId` em `Origination`
- [ ] Atualizar `TokenLot` (versão simplificada com `transactionHash`)
- [ ] Criar índices FIFO otimizados

**Dia 5: Services Base**
- [ ] `TokenLotService`: CRUD + consumeLotsFIFO()
- [ ] `TokenLotService`: validateFIFOBacking()
- [ ] Testes unitários do TokenLotService
- [ ] View: `wallet_balance_status`
- [ ] View: `anticipation_backing_status`
* * *

### Fase 2: Backend Core (4 dias)

**Dia 6: Anticipation Module**
- [ ] `CreateAnticipationHandler` (Admin)
- [ ] `ApproveAnticipationHandler` (Admin)
- [ ] `AnticipationApprovedListener` (mint automático)
- [ ] Validações de ownership

**Dia 7: Origination Module (Atualização)**
- [ ] Atualizar `CreateOriginationHandler` (endpoint Admin)
- [ ] Implementar validação de propriedade + antecipação
- [ ] Implementar `processBackingOrigination()` com split automático 🔴
- [ ] Implementar `processNormalOrigination()`
- [ ] Vincular originação à propriedade do originador
- [ ] Integrar com TokenLotService

**Dia 8: Compensation Module (Atualização)**
- [ ] Atualizar `CreateCompensationHandler`
- [ ] Integrar com `TokenLotService.consumeLotsFIFO()`
- [ ] Integrar validação FIFO backing
- [ ] Testes de compensação

**Dia 9: Integration Tests**
- [ ] Teste E2E: Mint → Transfer → Compensação FIFO
- [ ] Teste: Compensação parcial (múltiplos lotes)
- [ ] Teste: Validação de backing FIFO
- [ ] Teste: Performance (1000+ lotes)
* * *

### Fase 3: Blockchain Integration (3 dias)

**Dia 10: NWC-F Contract**
- [ ] Deploy `NWCarbonFuture.sol`
- [ ] Testar mint/burn
- [ ] Integrar com backend

**Dia 11: Future Wallet**
- [ ] Criar futureWallet (script)
- [ ] Configurar permissões
- [ ] Testar transferências

**Dia 12: Blockchain Listeners + TokenLot Sync**
- [ ] Listener para mint confirmado → criar TokenLot
- [ ] Listener para transfer confirmado → atualizar TokenLot
- [ ] Listener para burn confirmado → consumir TokenLot
- [ ] Service: sincronização automática TokenLot
* * *

### Fase 4: API e Frontend (3 dias)

**Dia 13: Endpoints**
- [ ] `POST /admin/anticipations`
- [ ] `PUT /admin/anticipations/:id/approve`
- [ ] `GET /anticipations/mine`
- [ ] `GET /token-lots/mine` (ver lotes FIFO do cliente)
- [ ] `POST /admin/originations` (Admin cria via propriedade)
- [ ] Documentação Swagger

**Dia 14: Frontend - Admin**
- [ ] Tela: Criar antecipação
- [ ] Tela: Aprovar antecipação
- [ ] Tela: Criar originação (normal ou vinculada via propriedade)
- [ ] Dashboard: Antecipações + Originações

**Dia 15: Frontend - Consumidor/Originador**
- [ ] Tela: Ver meus lotes FIFO (TokenLots)
- [ ] Tela: Ver minhas antecipações
- [ ] Tela: Ver meus tokens recebidos (via propriedade)
- [ ] Dashboard: Status de consolidação + posição FIFO
* * *

### Fase 5: Testes e Deploy (3 dias)

**Dia 16: Testes E2E**
- [ ] Cenário 1: Antecipação completa
- [ ] Cenário 2: Backing progressivo (múltiplas originações)
- [ ] Cenário 3: FIFO compensação
- [ ] Cenário 4: Validação ownership
- [ ] Cenário 5: Compensação parcial (múltiplos lotes)
- [ ] Cenário 6: Transfer entre usuários (FIFO mantido)

**Dia 17: Deploy Staging**
- [ ] Deploy staging
- [ ] Executar migração de dados históricos (staging)
- [ ] Validar integridade dos TokenLots
- [ ] Testes de carga (1000+ transações)
- [ ] Performance: queries FIFO < 100ms

**Dia 18: Deploy Produção**
- [ ] 🚨 Planejar downtime (30-60min)
- [ ] Backup completo do banco
- [ ] Deploy produção
- [ ] Executar migração de dados históricos (produção)
- [ ] Validar: saldos TokenLot = saldos blockchain
- [ ] Monitoramento (OpenTelemetry)
- [ ] Alertas para discrepâncias de saldo
* * *

## 📊 QUERIES ÚTEIS

### 9.1. Saldo de Antecipação

```sql
-- Ver detalhes de uma antecipação
-- Ver detalhes completos de uma antecipação
SELECT
  a.anticipation_id,
  a.token_amount,
  a.consolidated_amount,  -- 🟢 Quantidade já consolidada
  a.pending_amount,        -- 🟡 Quantidade pendente
  a.token_price,
  a.status,

  -- Cálculos úteis
  ROUND((a.consolidated_amount::numeric / a.token_amount::numeric) * 100, 2) as percent_consolidated,

  -- Estatísticas de originações
  COUNT(DISTINCT o.origination_id) as total_originations,
  COALESCE(SUM(nbt.burned_amount), 0) as total_nwcf_burned

FROM anticipation a
LEFT JOIN origination o ON o.anticipation_id = a.anticipation_id
LEFT JOIN nwcf_burned_tracking nbt ON nbt.anticipation_id = a.anticipation_id
WHERE a.anticipation_id = $1
GROUP BY a.anticipation_id;
```

* * *

### 9.2. Posição FIFO de Cliente

```sql
-- Verificar posição FIFO de um cliente para uma antecipação
WITH client_lots AS (
  SELECT
    tl.wallet_id,
    tl.lot_id,
    tl.block_number,
    tl.original_amount,
    ROW_NUMBER() OVER (ORDER BY tl.block_number ASC) as position  -- blockchain height!
  FROM token_lot tl
  WHERE tl.future_uuid = $1  -- 'ant-123'
),
accumulated AS (
  SELECT
    wallet_id,
    position,
    SUM(original_amount) OVER (ORDER BY position) as cumulative_amount
  FROM client_lots
)
SELECT
  wallet_id,
  position,
  cumulative_amount,
  (SELECT COALESCE(SUM(burned_amount), 0)
   FROM nwcf_burned_tracking
   WHERE future_uuid = $1) as total_burned,
  CASE
    WHEN (SELECT COALESCE(SUM(burned_amount), 0)
          FROM nwcf_burned_tracking
          WHERE future_uuid = $1) >= cumulative_amount
    THEN 'CAN_COMPENSATE'
    ELSE 'BLOCKED'
  END as status
FROM accumulated
WHERE wallet_id = $2;  -- walletId do cliente
```

* * *

### 9.3. Auditoria de Consolidação

```sql
-- Histórico completo de consolidação de uma antecipação
SELECT
  o.origination_id,
  o.harvest,
  o.balance as tokens,
  o.created_at,
  nbt.burned_amount as nwcf_burned,
  nbt.burned_at,
  a.consolidated_amount as total_consolidated_after,  -- 🟢 Total consolidado
  a.pending_amount as remaining_pending              -- 🟡 Restante pendente
FROM origination o
JOIN anticipation a ON a.anticipation_id = o.anticipation_id
LEFT JOIN nwcf_burned_tracking nbt ON nbt.origination_id = o.origination_id
WHERE o.anticipation_id = $1
ORDER BY o.origination_id ASC;  -- Ordem de criação (pode usar created_at se preferir)
```

* * *

## ✅ CONCLUSÃO

**Sistema Validado**:
*   ✅ Sem gaps críticos que impeçam funcionamento
*   ✅ Fluxos completos documentados
*   ✅ Consolidação progressiva habilitada
*   ✅ FIFO correto e performático (blockNumber)
*   ✅ Permissões e ownership validados
*   ✅ Schema TokenLot simplificado e otimizado
*   ✅ Migração de dados históricos planejada

**Próximos Passos**:
1. 🔴 **CRÍTICO**: Executar migração de dados históricos (Fase 0)
2. 🔴 Implementar validação de propriedade + antecipação (Admin)
3. 🔴 Implementar lógica de split automático na consolidação
4. 🔴 Vincular originação a propriedades do originador
5. 🚀 Seguir plano de implementação (18 dias)

**⚠️ Atenção Especial**:
*   Fase 0 (Migração) é **pré-requisito** para tudo
*   Validar integridade: `SUM(remainingAmount)` = saldo blockchain
*   Preparar downtime de 30-60min para migração em produção
*   Implementar rollback safety (transação única)
* * *

**Tempo estimado de implementação**: 18 dias úteis (3 semanas e meia)
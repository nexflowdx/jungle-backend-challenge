# Minha solução — Distributed Wagering Processor

Implementação do desafio técnico da Jungle Gaming: um serviço financeiro
distribuído que processa transações de apostas (BET, WIN, LOSS, REFUND e
ROLLBACK) recebidas de múltiplos provedores, mantendo correção financeira
sob duplicação, entrega fora de ordem e concorrência entre instâncias.

> O enunciado original está no [README](README.md). As decisões detalhadas
> por incremento estão em [ARCHITECTURE.md](ARCHITECTURE.md), a operação em
> [RUNBOOK.md](RUNBOOK.md) e o estado final, com lacunas declaradas, em
> [FINAL_REVIEW.md](FINAL_REVIEW.md) e [WORKERS_REVIEW.md](WORKERS_REVIEW.md).

## Stack

- **NestJS 11 + TypeScript strict**, executado com **Bun 1.4.4**
- **PostgreSQL** via **MikroORM 6.6**, com migrations reversíveis
- **AWS SQS FIFO** para entrada de comandos e publicação de eventos
- Monólito modular: `WalletsModule`, `WageringModule`, `MessagingModule` e
  `OperationsModule`, com domínio em TypeScript puro, sem decorators de
  framework ou ORM

## Como as garantias são obtidas

**Precisão monetária.** `Money` é imutável, com centavos em `bigint` e
limite simétrico explícito. A API aceita somente strings decimais com duas
casas; nada é calculado com `number`. No banco, valores são `NUMERIC` com
checks de faixa, escala e não-negatividade.

**Idempotência persistente.** Cada operação tem identidade por
provider/ID externo e chave de idempotência, com fingerprint canônico
SHA-256 do payload de negócio. Mesma identidade e mesmo payload devolvem o
resultado histórico persistido (replay), sem novo movimento; payload
divergente ou ID reutilizado geram conflito. As constraints UNIQUE do
PostgreSQL são a garantia final, e colisões são resolvidas após rollback,
em nova transação.

**Concorrência.** O processamento bloqueia a wallet com `FOR UPDATE`,
carrega referência e reversões sob o mesmo lock e confirma saldo, versão,
resultado, ledger e eventos numa única transação. Deadlocks e falhas de
serialização têm até três tentativas completas com backoff e jitter.

**Fora de ordem.** WIN, REFUND ou ROLLBACK cuja referência ainda não
chegou são aceitos duravelmente em `PENDING_REFERENCE`, com snapshot de
aceitação imutável, e resolvidos por worker quando a referência aparece;
pendências expiram após 24 horas.

**Ledger e reconciliação.** Todo movimento gera lançamento imutável —
triggers recusam UPDATE/DELETE/TRUNCATE e uma role de runtime separada não
tem DDL nem propriedade das tabelas. Constraints diferidas verificam cada
transição de saldo contra o ledger no commit. Há endpoint de reconciliação
e histórico paginado do ledger.

**Mensageria.** Inbox atômica com ACK explícito após o commit no consumo
SQS; outbox transacional com lease, token e retry para publicação de
eventos, incluindo DLQ confirmada. Workers contínuos de consumidor,
publisher e referências pendentes, com shutdown gracioso.

**Operação.** Health checks de liveness/readiness, logs estruturados com
correlação, métricas operacionais e runbook com compose de referência.

## Entradas

- HTTP: `POST /wallets`, `POST /wagering/transactions` (com header
  `Idempotency-Key`), health, reconciliação e histórico de ledger
- SQS: envelope `WagerTransactionRequested`, projetado no mesmo caso de uso

## Testes

Suíte unitária ampla e suítes de integração contra PostgreSQL real,
incluindo harness com três processos Bun independentes disputando a mesma
wallet (50 pedidos concorrentes), morte de processo antes e depois do
commit, e replay após reinício. Os workflows de CI rodam smoke tests e a
suíte de persistência isolada, exigindo contagem mínima de casos com
assertivas e zero skips.

## Decisões e limites declarados

- **Autenticação** não implementada, como o enunciado permite:
  `ProviderAuthenticationGuard` é um guard no-op explícito, pronto para ser
  substituído por integração com IdP externo/OIDC.
- **Unicidade de reversão por referência e tipo**: REFUND e ROLLBACK da
  mesma BET são permitidos; a política está documentada e testada, não é
  um acidente.
- Consultas HTTP de wallet/transação por ID e stack operacional completa
  de múltiplas instâncias permanecem fora do escopo, registrados em
  `FINAL_REVIEW.md`.

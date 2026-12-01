# Aula 08 — Modelagem de Dados (Parte 2)

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Modelar o estoque persistido de tickets pré-gerados e garantir sua alocação exclusiva sob concorrência utilizando transações e bloqueios relacionais.

## 1. Tabela de tickets

| Campo | Responsabilidade |
| --- | --- |
| ticket_id | Identificador único previamente gerado |
| assigned | Indicador de atribuição |
| order_id | Ordem que consumiu o ticket |

O checkout não gera o ticket durante a compra: seleciona um recurso disponível e registra sua atribuição.

## 2. Padrão de acesso

A pré-geração desloca o custo de criação para uma etapa antecipada. A operação principal passa a ser leitura seguida de atualização. Cada alocação bem-sucedida consome um item do estoque.

## 3. Invariante de concorrência

Um ticket não pode pertencer a duas ordens. Uma leitura comum seguida de atualização incondicional permite que duas transações observem o mesmo registro disponível. A exclusividade deve ser garantida na persistência.

## 4. SELECT FOR UPDATE

O SELECT FOR UPDATE adquire um bloqueio de linha dentro de uma transação, impedindo alterações concorrentes incompatíveis até seu término. Não significa impedir todas as leituras comuns. A seleção e a atualização devem ocorrer na mesma transação.

## 5. Fluxo transacional

```mermaid
flowchart TD
    A[BEGIN] --> B[Selecionar ticket disponível com FOR UPDATE]
    B --> C{Ticket encontrado?}
    C -->|Sim| D[Atualizar assigned e order_id]
    D --> E[COMMIT]
    C -->|Não| F[ROLLBACK e tratar indisponibilidade]
```

```mermaid
sequenceDiagram
    participant A as Transação A
    participant DB as Banco
    participant B as Transação B
    A->>DB: SELECT FOR UPDATE
    DB-->>A: Ticket bloqueado
    B->>DB: SELECT FOR UPDATE sobre o mesmo ticket
    Note over B,DB: Aguarda liberação
    A->>DB: UPDATE assigned e order_id
    A->>DB: COMMIT
    DB-->>B: Reavaliar elegibilidade
    Note over B,DB: Buscar outro ticket ou tratar ausência
```

O comportamento exato de espera e reavaliação depende do banco, nível de isolamento e estratégia de seleção.

## 6. Escolha do banco relacional

O modelo relacional oferece transações, isolamento e bloqueios de linha adequados ao requisito dominante: exclusividade de reserva. Não há necessidade evidente de trocar a tecnologia neste cenário. Bancos NoSQL também podem oferecer operações condicionais ou transações, mas a escolha deve considerar as garantias concretas e a complexidade da solução.

## 7. Aprofundamentos autorais

As alternativas abaixo são complementos de estudo, não decisões definitivas da aula.

### Exemplo PostgreSQL

```sql
BEGIN;

SELECT ticket_id
FROM tickets
WHERE assigned = FALSE
ORDER BY ticket_id
LIMIT 1
FOR UPDATE;

-- A aplicação captura o ticket retornado.
-- Se nenhum registro for encontrado, executar ROLLBACK.

UPDATE tickets
SET assigned = TRUE, order_id = :orderId
WHERE ticket_id = :ticketId AND assigned = FALSE
RETURNING ticket_id;

-- Confirmar que exatamente uma linha foi atualizada;
-- caso contrário, executar ROLLBACK.

COMMIT;
```

Exemplo ilustrativo, não executado. Os parâmetros são preenchidos pela aplicação e todas as operações usam a mesma conexão transacional. Não manter a transação aberta durante chamadas remotas de pagamento ou armazenamento.

### SKIP LOCKED

Em PostgreSQL, FOR UPDATE SKIP LOCKED permite ignorar linhas já bloqueadas e selecionar outro item elegível. Pode melhorar o throughput de um pool concorrente, mas ausência de resultado não prova esgotamento: todos os itens disponíveis podem estar temporariamente bloqueados. A estratégia também não garante justiça estrita na ordem de alocação.

### Constraints e índices

```sql
CREATE TABLE tickets (
    ticket_id VARCHAR(32) PRIMARY KEY,
    assigned BOOLEAN NOT NULL DEFAULT FALSE,
    order_id BIGINT,
    CHECK (
        (assigned = FALSE AND order_id IS NULL)
        OR (assigned = TRUE AND order_id IS NOT NULL)
    )
);

CREATE INDEX idx_tickets_available
ON tickets (ticket_id)
WHERE assigned = FALSE;
```

A chave primária protege a unicidade do código e o CHECK protege a coerência dos campos. O índice parcial é específico de PostgreSQL e pode acelerar a seleção de itens livres. Se a regra for um ticket por order, avaliar UNIQUE(order_id); se houver múltiplos ingressos por compra, utilizar um identificador idempotente por item. Uma referência a outro serviço não implica FK local.

### Idempotência e falhas distribuídas

Se a alocação for confirmada no banco, mas a resposta se perder, uma nova solicitação deve recuperar o ticket já atribuído à mesma operação, em vez de consumir outro. O bloqueio de linha sozinho não garante idempotência. Uma restrição de unicidade sobre a chave de operação e tratamento de conflitos podem complementar a estratégia.

A transação local do Sequencing não torna atômicas as operações de pagamento e persistência da order em outros serviços. É necessário reconciliar alocações e resultados incertos, sem liberar automaticamente um ticket potencialmente emitido.

### Trade-offs de concorrência

| Estratégia | Benefício | Custo |
| --- | --- | --- |
| FOR UPDATE | Exclusividade explícita | Espera por locks |
| FOR UPDATE SKIP LOCKED | Menor espera por linhas disputadas | Pode retornar vazio temporariamente |
| UPDATE condicional | Operação de disputa simples | Exige tratamento de conflitos e seleção adequada |

Monitorar tempo de espera por locks, duração das transações, throughput de alocação e quantidade de tickets disponíveis.

## 8. Checklist

- [ ] Garantir unicidade de ticket_id.
- [ ] Selecionar e atualizar dentro da mesma transação.
- [ ] Validar o resultado da atualização.
- [ ] Manter transações curtas.
- [ ] Tratar ausência de tickets e contenção.
- [ ] Garantir idempotência e reconciliação entre serviços.

## 9. Perguntas de revisão

1. Por que a pré-geração muda o padrão de acesso?
2. Qual corrida ocorre com leitura e atualização incondicional?
3. Como SELECT FOR UPDATE protege a alocação?
4. Qual a diferença entre esperar pelo lock e usar SKIP LOCKED?
5. Por que um timeout após COMMIT exige idempotência?
6. Por que o banco relacional é adequado neste cenário?

## Desafio prático

Cem compras concorrentes disputam um pool de 50 tickets. Compare FOR UPDATE e FOR UPDATE SKIP LOCKED, explique como tratar ausência temporária de itens e proponha uma estratégia para recuperar uma alocação cujo retorno sofreu timeout.

## Síntese

> Pré-gerar tickets reduz o trabalho do checkout; garantir sua alocação exclusiva exige controle transacional de concorrência.

## Conexões

- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Aula 07 — Modelagem de Dados](./aula-07-modelagem-de-dados.md)
- [Distributed Lock](../../modulo-01-fundamentos-arquitetura-solucao/tema-03-design-patterns/aula-10-distributed-lock.md)

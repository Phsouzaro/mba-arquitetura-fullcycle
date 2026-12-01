# Aula 05 — Sequencing

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Retirar a geração de códigos e QR Codes do caminho crítico do checkout mediante um serviço especializado que mantém um estoque de identificadores previamente preparados.

## 1. Problema: geração em tempo real

Após a aprovação do pagamento, a modelagem anterior ainda exige gerar um código único, validar sua unicidade, repetir tentativas em caso de colisão e produzir a imagem do QR Code. Sob alto throughput, essas operações acrescentam processamento e latência ao checkout.

## 2. Sequencing como componente dedicado

Nesta aplicação do padrão Sequencing, um serviço especializado mantém um pool de códigos disponíveis. O checkout deixa de fabricar identificadores sob demanda e passa a alocar um item previamente preparado.

## 3. Pré-geração de códigos e QR Codes

Em background ou em ciclos periódicos, o serviço gera códigos curtos e não sequenciais, valida sua unicidade e prepara os QR Codes correspondentes. O custo computacional é antecipado, não eliminado.

## 4. Armazenamento externo

As imagens podem ser armazenadas em object storage. O Sequencing devolve o código e a referência do artefato, evitando transportar blobs pelo fluxo transacional.

## 5. Reserva e baixa

Após aprovação do pagamento, o checkout solicita um código disponível. O Sequencing reserva o recurso para a order e marca-o como consumido, impedindo reutilização. O checkout persiste a associação entre a order, o código e a referência do QR Code.

## 6. Modelagem

```mermaid
flowchart TD
    subgraph Preparacao["Preparação antecipada"]
        G[Gerar código único] --> Q[Gerar QR Code]
        Q --> S[Object Storage]
        S --> P[(Pool de códigos disponíveis)]
    end
    U[Checkout] --> A[Pagamento aprovado]
    A --> SQ[Sequencing]
    SQ --> P
    P --> SQ
    SQ --> O[Associar código e referência à order]
    O --> C[Confirmar compra]
    O -.-> E[Email queue]
    E -.-> ES[Email service]
```

O envio de e-mail permanece assíncrono conforme a aula anterior.

## 7. Trade-offs

| Ganho | Novo risco ou custo |
| --- | --- |
| Menos processamento síncrono | Dependência do Sequencing |
| Menos trabalho de geração no checkout | Esgotamento do pool |
| Artefatos previamente disponíveis | Armazenamento e preparação antecipada |
| Unicidade centralmente controlada | Coordenação concorrente da alocação |

Se o Sequencing falhar ou não tiver códigos disponíveis, uma compra com pagamento aprovado pode ficar bloqueada. A otimização introduz uma nova dependência crítica.

## 8. Aprofundamentos autorais — alternativas para próximas iterações

As propostas abaixo não são decisões fechadas da aula.

### Reserva atômica e idempotência

A pré-geração não elimina a concorrência. Dois consumidores não podem reservar o mesmo código. Uma alternativa em PostgreSQL é selecionar e atualizar o item dentro da mesma transação:

```sql
WITH candidate AS (
    SELECT id
    FROM ticket_code_pool
    WHERE status = 'AVAILABLE'
    ORDER BY id
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE ticket_code_pool AS p
SET status = 'ALLOCATED', order_id = :orderId
FROM candidate AS c
WHERE p.id = c.id
RETURNING p.code, p.qr_object_key;
```

Exemplo ilustrativo, não executado. Restrições UNIQUE sobre code e order_id (assumindo um ingresso por order; caso contrário, usar o identificador do item da order) e tratamento de conflitos são necessários. Uma repetição da solicitação deve recuperar a alocação existente, inclusive após timeout. Ausência de linha retornada pode significar estoque indisponível ou itens temporariamente bloqueados.

### Consistência entre serviços

A alocação no Sequencing e a persistência na order não são automaticamente uma transação atômica. Se a resposta for perdida ou o checkout falhar após a reserva, a associação deve ser recuperável por identificador idempotente. Não liberar automaticamente um código potencialmente emitido. Definir reconciliação e compensação conforme as regras de negócio.

### Dimensionamento do pool

Exemplo hipotético: 100 ingressos/s e autonomia de 10 minutos exigem 60.000 pares prontos, sem reposição durante esse período. Com margem de 20%, o alvo ilustrativo é 72.000 pares. A reposição sustentada precisa acompanhar o consumo; monitorar taxa de geração, quantidade disponível, tempo até esgotamento e falhas de armazenamento.

### Segurança e publicação dos artefatos

Um QR Code pré-gerado não deve conceder acesso antes da emissão efetiva. Validar o estado do ingresso no momento da conferência e proteger referências de armazenamento. Um código só deve entrar no pool disponível quando seu artefato estiver pronto. Definir tratamento de objetos órfãos e falhas parciais. Caso o QR precise conter informações específicas da compra, a pré-geração integral dependerá de uma mudança no formato ou no contrato.

## 9. Checklist

- [ ] Gerar e validar códigos antecipadamente.
- [ ] Preparar QR Codes e persistir referências.
- [ ] Garantir alocação exclusiva e idempotente.
- [ ] Monitorar disponibilidade e reposição do pool.
- [ ] Tratar falhas após pagamento aprovado.
- [ ] Preservar acesso ao ingresso e impedir reutilização.

## 10. Perguntas de revisão

1. Qual custo sai do caminho crítico?
2. Por que pré-gerar códigos não elimina concorrência?
3. Qual o papel do object storage?
4. Como recuperar uma alocação cujo retorno sofreu timeout?
5. Qual novo ponto de falha é introduzido?
6. Como dimensionar o pool para um pico de vendas?

## Desafio prático

Durante um pico de 500 ingressos/s, o Sequencing possui 30.000 códigos disponíveis e a pré-geração fica indisponível. Calcule a autonomia e proponha uma política de alerta e recuperação. Explique como lidar com pagamentos aprovados quando o pool se esgotar, preservando as premissas de consistência.

## Síntese

> Pré-gerar identificadores e artefatos desloca trabalho do caminho crítico para uma etapa antecipada, mas exige controlar estoque, concorrência e disponibilidade da nova dependência.

## Conexões

- [Aula 04 — Modelagem 2](./aula-04-modelagem-2.md)
- [Aula 01 — Premissas](./aula-01-premissas.md)
- [Sequencing — Design Patterns](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-04-sequencing.md)

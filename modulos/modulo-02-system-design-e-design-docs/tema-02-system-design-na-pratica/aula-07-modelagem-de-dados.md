# Aula 07 — Modelagem de Dados

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Definir a estrutura persistente que sustenta o fluxo de compra, identificando entidades, relacionamentos e necessidades de integridade antes da escolha da tecnologia.

## 1. Visão estrutural

A modelagem inicial é conceitual, não um schema físico completo. Ela explicita as operações macro e as relações necessárias para preservar as regras do domínio.

## 2. Entidades

| Entidade | Atributos mínimos | Responsabilidade |
| --- | --- | --- |
| client | id, name, email | Identidade do comprador |
| order | id, client_id, total, ticket_id | Registro transacional da compra |
| event | id, name, date | Contexto do evento |
| event_spots | id, event_id, spot_number | Lugar individual dentro do evento |

O ticket_id vincula a ordem ao ingresso reservado ou emitido pelo Sequencing, permitindo rastrear a venda até o artefato operacional. O desenho não estabelece uma tabela ticket local.

## 3. Relacionamentos

Um client pode realizar várias orders. Um event possui vários event_spots e pode estar associado a várias orders. Cada spot pertence a um evento. O estoque disputado corresponde ao lugar individual, não ao evento como um todo.

```mermaid
erDiagram
    CLIENT ||--o{ ORDER : realiza
    EVENT ||--o{ EVENT_SPOTS : possui
    EVENT ||--o{ ORDER : contextualiza
    CLIENT {
        bigint id PK
        string name
        string email
    }
    ORDER {
        bigint id PK
        bigint client_id FK
        decimal total
        string ticket_id
    }
    EVENT {
        bigint id PK
        string name
        datetime date
        int available_spots
    }
    EVENT_SPOTS {
        bigint id PK
        bigint event_id FK
        string spot_number
    }
```

Diagrama conceitual autoral. Os tipos são ilustrativos. A relação event-order é conceitual: as anotações não definem a chave física que materializa essa relação, nem como a order referencia o assento. O contador available_spots é opcional e desnormalizado.

## 4. Desnormalização para leitura rápida

Armazenar a quantidade de lugares disponíveis diretamente em event evita recalcular a disponibilidade em cada consulta. O ganho de leitura exige manter a informação redundante sincronizada com as alterações reais dos assentos.

## 5. Consistência transacional, atomicidade e isolamento

Duas compras concorrentes não podem consumir o mesmo lugar. A atualização do assento e o registro da ordem precisam preservar a integridade do domínio. Atomicidade evita alterações locais parciais; isolamento controla a interação entre transações concorrentes. A modelagem deve suportar essas garantias, mas não as implementa sozinha.

## 6. Por que um banco relacional?

As entidades têm vínculos explícitos, regras de integridade e necessidade de transações. Um banco relacional oferece chaves, restrições e mecanismos transacionais adequados a essas necessidades. A escolha decorre do domínio, não de preferência tecnológica.

## 7. Aprofundamentos autorais — alternativas para avaliação

As propostas abaixo não são decisões definitivas da aula.

### Integridade e modelagem física

- Chaves estrangeiras para relacionamentos locais.
- UNIQUE (event_id, spot_number) para impedir lugares duplicados dentro do mesmo evento.
- Valores monetários em NUMERIC ou unidades monetárias inteiras, evitando ponto flutuante.
- Definir explicitamente a cardinalidade entre order e assento. Se uma compra puder conter vários ingressos, considerar order_items.
- Usar orders como nome físico em SQL para evitar conflito com a palavra reservada ORDER.
- Se ticket_id pertence ao Sequencing, uma referência entre serviços não equivale a uma chave estrangeira local.

### Concorrência: exemplo PostgreSQL

Hipótese ilustrativa: uma order por assento, com status no assento e vínculo físico spot_id na order. Esses campos são extensões propostas, não parte do modelo mínimo apresentado.

```sql
BEGIN;

UPDATE event_spots
SET status = 'SOLD'
WHERE id = :spotId AND event_id = :eventId
  AND status = 'AVAILABLE'
RETURNING id;

-- A aplicação verifica se exatamente uma linha foi retornada.
-- Se nenhuma linha retornar, executar ROLLBACK e não inserir a order.

INSERT INTO orders (id, client_id, spot_id, total, ticket_id)
VALUES (:orderId, :clientId, :spotId, :total, :ticketId);

UPDATE event
SET available_spots = available_spots - 1
WHERE id = :eventId AND available_spots > 0;

-- Verificar também se exatamente uma linha foi atualizada;
-- caso contrário, executar ROLLBACK.

COMMIT;
```

Exemplo conceitual não executado. O fluxo pressupõe que as condições de negócio para consolidação já foram satisfeitas; não resolve sozinho a reserva anterior ao pagamento, cancelamentos ou falhas entre serviços. A aplicação deve interromper a transação quando qualquer condição falhar. Restrições adicionais devem refletir as regras de revenda e cancelamento.

### ACID no domínio

| Propriedade | Aplicação |
| --- | --- |
| Atomicidade | Alterações locais da venda são consolidadas juntas ou revertidas |
| Consistência | Restrições e invariantes válidas são preservadas |
| Isolamento | Compras concorrentes não podem consumir o mesmo assento |
| Durabilidade | Uma venda consolidada permanece registrada após falhas conforme as garantias do banco |

ACID local não torna pagamento externo e Sequencing participantes automáticos da mesma transação. Idempotência, reconciliação e compensação continuam necessárias.

### Contador desnormalizado e contenção

Atualizar o contador do evento na mesma transação local preserva sua sincronização se todos os caminhos de alteração seguirem a mesma regra. Entretanto, muitas vendas de assentos diferentes podem disputar a mesma linha de event, tornando-a um hotspot. Uma projeção assíncrona pode aliviar essa contenção, mas introduz defasagem; nesse caso, o contador não deve autorizar a venda.

### Índices

Avaliar índices sobre orders(client_id), event_spots(event_id, spot_number) e consultas reais de disponibilidade. A restrição UNIQUE composta pode atender buscas por evento e número do assento. Índices adicionais têm custo de armazenamento e escrita; validar com planos de execução e carga representativa.

## 8. Checklist

- [ ] Definir entidades e cardinalidades.
- [ ] Explicitar o vínculo entre ordem, evento, assento e ingresso.
- [ ] Garantir unicidade de lugares por evento.
- [ ] Preservar atomicidade e isolamento da venda local.
- [ ] Definir política de atualização do contador desnormalizado.
- [ ] Avaliar contenção e índices.
- [ ] Tratar consistência entre pagamento, Sequencing e persistência.

## 9. Perguntas de revisão

1. Por que separar client de order?
2. Qual a função operacional de ticket_id?
3. Por que o estoque é representado no nível do assento?
4. Qual o trade-off da desnormalização?
5. Como atomicidade e isolamento ajudam a impedir overselling?
6. Por que um banco relacional faz sentido neste domínio?
7. Como um contador desnormalizado pode se tornar um gargalo de escrita?

## Desafio prático

Dois compradores disputam o assento R2 enquanto centenas de outros compram assentos diferentes do mesmo evento. Proponha uma estratégia transacional para evitar venda duplicada, preservar o registro da ordem e lidar com a contenção do contador de disponibilidade. Explique o comportamento diante de pagamento aprovado e falha na persistência.

## Síntese

> A tecnologia de persistência deve ser escolhida a partir dos relacionamentos, invariantes e garantias transacionais exigidos pelo domínio.

## Conexões

- [Aula 01 — Premissas](./aula-01-premissas.md)
- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Aula 06 — ACL](./aula-06-acl.md)
- [Requisitos não funcionais e teorema CAP](../tema-01-system-design/aula-07-requisitos-nao-funcionais-e-teorema-cap.md)

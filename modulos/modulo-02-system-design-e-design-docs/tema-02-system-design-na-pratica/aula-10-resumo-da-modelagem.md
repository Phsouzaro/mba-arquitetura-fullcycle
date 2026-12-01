# Aula 10 — Resumo da Modelagem

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Consolidar a modelagem de persistência em um artefato visual que comunique entidades essenciais, propriedade dos dados e referências entre contextos.

## 1. Síntese visual como artefato de comunicação

O resumo não reproduz o schema completo. Ele seleciona os elementos necessários para compreender onde os dados vivem, quais contextos participam da compra e como se relacionam. A legibilidade é mais importante que a exaustividade.

## 2. Nível de detalhe

Mostrar entidades centrais, armazenamentos por contexto e chaves essenciais. Omitir atributos e regras internas que não sejam necessários para compreender a estrutura. O resumo complementa, mas não substitui, os modelos detalhados.

## 3. Bancos por contexto

Cada serviço mantém a propriedade de seus dados. Compartilhar tabelas e acesso direto entre serviços aumenta o acoplamento de schema, carga e operação. A separação permite evolução independente.

| Contexto | Dados | Categoria |
| --- | --- | --- |
| Checkout | client, order, event, event_spots | Relacional |
| Sequencing | tickets pré-gerados e atribuições | Relacional |
| Email Service | order_id e status de envio | Key-value |

## 4. Visão consolidada

```mermaid
flowchart TB
    subgraph Checkout["Checkout — banco relacional"]
        C["client: PK id"]
        O["order: PK id, FK client_id, REF ticket_id"]
        E["event: PK id"]
        SP["event_spots: PK id, FK event_id"]
        C -->|1:N| O
        E -->|1:N| SP
        E -.->|vínculo conceitual| O
    end
    subgraph Sequencing["Sequencing — banco relacional"]
        T["tickets: PK ticket_id, assigned, REF order_id"]
    end
    subgraph Email["Email Service — key-value store"]
        M["KEY order_id / VALUE sent"]
    end
    O -.->|ticket_id| T
    O -.->|order_id| M
```

Diagrama autoral baseado nas aulas anteriores. As linhas tracejadas entre contextos indicam referências lógicas, não acesso direto a bancos ou foreign keys distribuídas. O vínculo físico entre order e evento/assento permanece a definir. O QR Code continua associado ao ticket e armazenado externamente, conforme a Aula 05; foi omitido do mapa mínimo de entidades.

## 5. Order e ticket

A order referencia o ticket atribuído pelo Sequencing. O ticket registra a order que o consumiu. Essa relação permite rastrear a emissão e expressa a posse do recurso reservado, sem exigir que os dois registros estejam no mesmo banco.

## 6. Order e estado de e-mail

O Email Service usa o identificador da compra como chave para registrar o status de envio. A dependência é lógica: o estado da notificação pertence ao contexto de e-mail, não ao banco principal.

## 7. Chaves e relacionamentos

PK identifica registros; FK representa uma restrição referencial local quando implementada no banco; REF indica uma referência lógica neste diagrama. A distinção evita sugerir integridade referencial automática entre serviços independentes.

## 8. Como montar o resumo

1. Identificar o domínio principal e suas entidades essenciais.
2. Delimitar os contextos auxiliares e seus armazenamentos.
3. Identificar as referências que partem da order.
4. Marcar chaves e cardinalidades conhecidas.
5. Remover detalhes que não contribuam para a comunicação.
6. Validar se o leitor entende propriedade, localização e vínculos dos dados.

## 9. Aprofundamentos autorais

### Database per Service e Polyglot Persistence

Database per Service enfatiza propriedade exclusiva e autonomia de dados. Não exige necessariamente uma instância física por serviço; schemas ou bancos lógicos isolados podem ser alternativas, embora compartilhem recursos e riscos operacionais. Polyglot Persistence enfatiza a escolha da tecnologia conforme o contexto. São conceitos complementares, não equivalentes.

### Integridade entre contextos

| Garantia | Dentro do banco local | Entre serviços |
| --- | --- | --- |
| Referência | FK quando aplicável | Identificador e contrato |
| Atomicidade | Transação local | Coordenação explícita, quando necessária |
| Recuperação | Rollback e mecanismos do banco | Idempotência e reconciliação |
| Evolução | Migração de schema | Compatibilidade de contratos |

O mapa não garante consistência distribuída. Uma alocação confirmada no Sequencing pode preceder uma falha na persistência da order. O envio de e-mail também pode ficar pendente após a confirmação da compra. Os mecanismos discutidos nas aulas anteriores continuam necessários.

### Trade-offs

Separar bancos favorece autonomia, mas pode aumentar custo operacional, dificultar consultas integradas e exigir tratamento de falhas parciais. Relatórios entre contextos podem usar APIs ou projeções próprias, conforme requisitos; não se deve presumir joins diretos entre bancos privados.

## 10. Checklist de comunicação

- [ ] Identificar claramente cada contexto e proprietário dos dados.
- [ ] Mostrar somente entidades e chaves essenciais.
- [ ] Distinguir FK local de referência entre serviços.
- [ ] Não sugerir atomicidade distribuída inexistente.
- [ ] Manter vínculos com as modelagens detalhadas.
- [ ] Validar a legibilidade para o público-alvo.

## 11. Perguntas de revisão

1. Qual a diferença entre resumo arquitetural e schema físico?
2. Por que a order é central no mapa?
3. Qual a diferença entre FK local e referência entre serviços?
4. Como Database per Service difere de Polyglot Persistence?
5. Quais custos surgem com a separação de bancos?
6. Quais garantias não podem ser inferidas apenas do diagrama?

## Desafio prático

Uma order foi confirmada, o ticket foi atribuído e o status do e-mail ainda está pendente. Explique a situação usando apenas o mapa consolidado e identifique quais detalhes adicionais seriam necessários para investigar uma falha de integração. Proponha uma visão de comunicação para uma equipe nova sem expor schemas completos.

## Síntese

> Um bom resumo arquitetural comunica propriedade, localização e vínculos dos dados sem confundir simplicidade visual com ausência de complexidade interna.

## Conexões

- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Aula 07 — Modelagem de Dados](./aula-07-modelagem-de-dados.md)
- [Aula 08 — Modelagem de Dados (Parte 2)](./aula-08-modelagem-de-dados-parte-2.md)
- [Aula 09 — Key-Value Store](./aula-09-key-value-store.md)

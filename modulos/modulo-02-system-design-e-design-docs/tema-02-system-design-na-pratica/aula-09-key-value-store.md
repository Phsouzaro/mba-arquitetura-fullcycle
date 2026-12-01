# Aula 09 — Key-Value Store

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Escolher a categoria de persistência do Email Service a partir de seu estado mínimo e padrão de acesso.

## 1. Estado mínimo do Email Service

O serviço precisa identificar a order e saber se o e-mail foi enviado. Não possui as mesmas necessidades de relacionamento e transações do checkout. A estrutura deve ser proporcional ao problema.

## 2. Key-value store

Cada registro associa uma chave a um valor recuperável diretamente por essa chave. Neste cenário, order_id identifica o registro e o valor representa o status de envio.

| Chave | Valor (sent) |
| --- | --- |
| order:1001 | true |
| order:1002 | false |

## 3. Padrão de acesso

As operações dominantes são consultar e atualizar o estado pelo order_id. Não há necessidade de joins ou consultas relacionais complexas. A escolha da persistência começa pelas operações necessárias, não pelo nome do produto.

## 4. Categoria antes do produto

DynamoDB, Redis e Cassandra podem atender padrões de acesso por chave, embora tenham modelos, garantias e características operacionais diferentes. Cassandra é tipicamente classificado como wide-column; DynamoDB também suporta documentos. A categoria de acesso não implica equivalência entre produtos. Um banco relacional também pode atender ao caso: a decisão depende de adequação e custo, não apenas de possibilidade técnica.

## 5. Recuperação após falha

O estado persistido permite consultar o progresso após reinício do consumidor. O serviço pode identificar registros marcados como enviados e retomar trabalho pendente. A confiabilidade depende da durabilidade do armazenamento e do mecanismo de recuperação das mensagens.

## 6. Separação por contexto

```mermaid
flowchart LR
    C[Checkout] --> DB[(Banco relacional)]
    C --> S[Sequencing]
    S --> SD[(Banco relacional)]
    C --> Q[Email queue]
    Q --> E[Email Service]
    E --> KV[(Key-value store)]
```

O checkout preserva integridade transacional; o Sequencing garante exclusividade de alocação; o Email Service mantém estado operacional simples.

## 7. Aprofundamentos autorais

As propostas seguintes complementam a aula, sem estabelecer decisões definitivas.

### Persistência poliglota

Polyglot Persistence significa selecionar tecnologias de armazenamento conforme os requisitos de cada contexto. Isso pode reduzir complexidade local, mas aumenta a diversidade operacional: backups, monitoramento, segurança, capacitação e recuperação. Reutilizar um banco relacional existente pode ser proporcional em sistemas pequenos.

### Idempotência e concorrência

Um booleano persistido ajuda a identificar envios concluídos, mas não garante envio exatamente uma vez. Dois consumidores podem ler false simultaneamente e ambos enviar. Uma atualização condicional atômica pode coordenar a aquisição do trabalho.

Exemplo conceitual de estados:

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING: aquisição condicional
    PROCESSING --> SENT: envio confirmado
    PROCESSING --> UNKNOWN: resultado ambíguo
    PROCESSING --> PENDING: falha comprovadamente sem envio
    UNKNOWN --> SENT: reconciliação confirma envio
    UNKNOWN --> PENDING: reconciliação confirma ausência de envio
```

Se o consumidor cair após enviar, mas antes de gravar SENT, a nova tentativa pode duplicar o e-mail. Gravar SENT antes do envio pode perder notificações. Avaliar idempotência do provedor, identificador estável, reconciliação e política de recuperação de estados PROCESSING abandonados. Um lease expirado não prova ausência de envio.

### Contrato ilustrativo

```json
{
  "key": "order:1001:confirmation",
  "value": {
    "status": "SENT",
    "eventId": "evt-123",
    "sentAt": "2026-12-01T12:00:00Z"
  }
}
```

A chave composta é uma extensão para distinguir tipos de notificação quando uma order possui múltiplos envios. O modelo mínimo da aula continua sendo order_id e status.

### Comparação de alternativas

| Alternativa | Aspecto a avaliar |
| --- | --- |
| Redis | Latência, configuração de persistência, replicação e eviction |
| DynamoDB | Escritas condicionais, consistência de leitura, capacidade e custo |
| Cassandra | Modelagem por chave de partição, consistência e custo de operações condicionais |
| Relacional existente | Simplicidade operacional, restrições e capacidade disponível |

Não tratar um cache volátil como fonte durável de status. Definir retenção compatível com redelivery e replay; expirar uma chave cedo demais pode permitir duplicação.

### Recuperação e observabilidade

Confirmar o consumo da mensagem conforme o protocolo após registrar o resultado bem-sucedido. Monitorar mensagens pendentes, idade do backlog, retries, estados desconhecidos e falhas de persistência. O key-value store não substitui o broker nem a necessidade de uma intenção de envio durável.

## 8. Checklist

- [ ] Identificar chave e padrão de acesso.
- [ ] Definir durabilidade e retenção.
- [ ] Avaliar concorrência entre consumidores.
- [ ] Tratar resultados ambíguos e redelivery.
- [ ] Comparar custo operacional das alternativas.
- [ ] Preservar isolamento do checkout.

## 9. Perguntas de revisão

1. Qual o estado mínimo do Email Service?
2. Por que o padrão de acesso favorece key-value?
3. Por que escolher categoria antes do produto?
4. Um booleano garante envio exatamente uma vez?
5. Qual o risco de expirar o status antes do replay?
6. Quais os custos da persistência poliglota?

## Desafio prático

O Email Service envia uma confirmação, mas cai antes de persistir o status. O broker entrega novamente a mensagem. Proponha uma estratégia de recuperação, considerando um provedor com e outro sem suporte a idempotência. Justifique o trade-off entre duplicação e perda de notificações.

## Síntese

> Escolher persistência é compreender o padrão de acesso, as garantias necessárias e o custo operacional de cada contexto.

## Conexões

- [Aula 04 — Modelagem 2](./aula-04-modelagem-2.md)
- [Aula 07 — Modelagem de Dados](./aula-07-modelagem-de-dados.md)
- [Aula 08 — Modelagem de Dados (Parte 2)](./aula-08-modelagem-de-dados-parte-2.md)

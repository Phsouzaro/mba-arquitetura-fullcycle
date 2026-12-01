# Aula 12 — Serverless

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Materializar as responsabilidades lógicas do sistema de ingressos em funções, serviços gerenciados, armazenamentos e gatilhos.

## 1. Infraestrutura serverless

Serverless reduz a gestão direta de servidores e permite implantar responsabilidades independentes, acionadas por requisições, mensagens ou agendamentos. Não elimina responsabilidades de operação, segurança e capacidade.

## 2. API Gateway

A borda HTTP roteia as operações placeOrder e getTicket para funções distintas, encapsulando a topologia interna.

## 3. PlaceOrder

A função orquestra o caminho crítico da compra, interage com a persistência de orders, obtém o ticketId, aciona pagamento e publica a intenção de envio de e-mail. O contrato de confirmação síncrona permanece. A descrição desta aula não fixa a ordem temporal dessas operações.

## 4. MakePayment

Uma função dedicada isola integrações, latência e falhas do pagamento. A separação em funções não implica automaticamente fronteiras de microsserviços independentes.

## 5. SendEmail

Um topic ou queue gerenciado desacopla o envio de e-mail do checkout. SendEmail consome mensagens e mantém estado próprio. Nesta aula, as anotações descrevem uma base relacional para esse estado; a Aula 09 havia proposto key-value. A escolha definitiva permanece em aberto.

## 6. Key-value store de tickets

O acesso por ticketId favorece a leitura operacional. O armazenamento pode ser consultado por GetTicket ou sincronizado a partir das orders. Distinguir a projeção de leitura do estoque de alocação exclusiva discutido na Aula 08: a descrição não estabelece se são o mesmo armazenamento.

## 7. GenerateTicketId

Uma função acionada periodicamente por cron repõe identificadores pré-gerados, retirando esse trabalho do caminho crítico. O estoque deve ser suficiente para a demanda entre execuções.

## 8. QR Code em storage

Artefatos binários pré-gerados são persistidos em bucket, como S3, separados dos metadados. A leitura pode recuperar o arquivo correspondente sem reconstruí-lo.

## 9. GetTicket

A função consulta dados por chave, referências ao QR Code e, se necessário, uma base especializada de tickets, evitando dependência direta do banco de orders em todas as consultas.

## 10. Base própria e sincronismo

Uma projeção especializada pode ser preenchida após a confirmação de novas orders. A separação entre escrita transacional e leitura facilita evolução e acesso, mas exige definir garantias de sincronização.

## Visão integrada

```mermaid
flowchart TD
    U[Usuário] --> A[API Gateway]
    A --> P[PlaceOrder]
    A --> G[GetTicket]
    P --> O[(Orders DB)]
    P --> M[MakePayment]
    M --> GW[Gateways de pagamento]
    P --> T[(Estoque de tickets)]
    P --> Q[Email topic ou queue]
    Q --> E[SendEmail]
    E --> ED[(Email DB)]
    C[Cron] --> F[GenerateTicketId]
    F --> T
    F --> B[(Bucket QR Codes)]
    O -.->|Sincronização proposta| R[(Projeção key-value)]
    G --> R
    G --> B
```

Diagrama autoral de dependências, não sequência temporal. A separação entre estoque e projeção explicita uma alternativa a avaliar, preservando as garantias de alocação anteriores.

## Aprofundamentos autorais

### Mapeamento AWS ilustrativo

| Responsabilidade | Alternativa |
| --- | --- |
| HTTP | API Gateway |
| Execução | Lambda |
| Banco relacional | RDS ou Aurora |
| Leitura por chave | DynamoDB |
| Fila | SQS |
| Distribuição de eventos | SNS |
| Artefatos | S3 |
| Agendamento | EventBridge Scheduler |

SNS e SQS possuem semânticas distintas; podem ser combinados para fan-out e consumo durável. Não se trata de uma infraestrutura implantada.

### Consistência da projeção

A sincronização assíncrona pode produzir atraso entre 201 Created e a disponibilidade do ingresso em GetTicket. Definir read-after-write conforme a premissa de apresentação imediata. Alternativas incluem fallback autorizado à fonte transacional ou materialização antes da confirmação, avaliando o custo e as falhas parciais. Outbox e consumidores idempotentes ajudam na recuperação, mas não garantem atualização instantânea.

### Alocação exclusiva

Se o estoque migrar para DynamoDB, usar escrita condicional atômica para impedir dupla atribuição e uma estratégia de idempotência por operação. Não presumir que uma leitura seguida de escrita comum preserve exclusividade. Se permanecer relacional, manter a estratégia transacional da Aula 08.

### Capacidade e operação

Lambda escala por invocações, mas limites de concorrência, cold starts, deadlines e capacidade das dependências precisam ser considerados. Conexões relacionais podem se tornar gargalo; avaliar pooling ou RDS Proxy quando adequado. Limitar concorrência de consumidores e respeitar capacidade das gateways.

Exemplo hipotético: 100 compras/s e reposição a cada 10 minutos exigem 60.000 tickets para cobrir o intervalo sem reposição adicional, antes de margem de segurança. Monitorar estoque, duração do job e falhas. Execuções agendadas podem se sobrepor ou repetir; tornar a geração idempotente e publicar disponibilidade apenas após persistir os artefatos necessários.

### Segurança e custo

Usar permissões IAM mínimas, secrets gerenciados, buckets privados e acesso autorizado ao QR Code. Avaliar custos por invocação, duração, chamadas entre funções, armazenamento e serviços de banco. Serverless não significa custo sempre menor.

## Checklist

- [ ] Mapear responsabilidades e gatilhos.
- [ ] Preservar confirmação síncrona e exclusividade.
- [ ] Definir persistência de e-mail e estoque.
- [ ] Definir consistência da projeção de leitura.
- [ ] Dimensionar concorrência, conexões e reposição.
- [ ] Tratar retries, idempotência e falhas parciais.
- [ ] Definir segurança, observabilidade e custos.

## Perguntas de revisão

1. Qual o papel da API Gateway?
2. Por que separar MakePayment de PlaceOrder?
3. Como o gatilho temporal retira trabalho do checkout?
4. Qual a diferença entre estoque de tickets e projeção de leitura?
5. Como garantir que GetTicket funcione logo após a compra?
6. Quais gargalos permanecem mesmo com Lambda?

## Desafio prático

Uma campanha gera 500 compras/s, o job de reposição falha e a projeção de tickets fica atrasada. Proponha limites de concorrência, monitoramento de estoque e estratégia de leitura após confirmação. Preserve a exclusividade de alocação e evite duplicar cobranças.

## Síntese

> Serverless materializa responsabilidades em serviços gerenciados, mas não substitui as garantias de consistência, capacidade e recuperação definidas no System Design.

## Conexões

- [Aula 04 — Modelagem 2](./aula-04-modelagem-2.md)
- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Aula 06 — ACL](./aula-06-acl.md)
- [Aula 08 — Modelagem de Dados (Parte 2)](./aula-08-modelagem-de-dados-parte-2.md)
- [Aula 09 — Key-Value Store](./aula-09-key-value-store.md)
- [Aula 11 — API Design](./aula-11-api-design.md)

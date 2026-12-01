# Aula 04 — Modelagem 2

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Refinar o checkout de ingressos retirando o envio de e-mail do caminho síncrono por meio de uma fila e de um message broker.

## 1. Processamento assíncrono para tarefas não críticas

Uma tarefa pode ser importante sem precisar bloquear a resposta principal. O e-mail de confirmação continua sendo necessário, mas sua execução não determina a conclusão da venda. Separá-lo do checkout reduz a latência percebida e evita propagar a lentidão do serviço de e-mail ao comprador.

## 2. Fila como desacoplamento operacional

Em vez de chamar diretamente o serviço de e-mail, o checkout publica uma solicitação de envio na **email queue**. O consumidor processa a mensagem em seu próprio ritmo.

A fila desacopla temporalmente produtor e consumidor: ambos não precisam executar a tarefa ao mesmo tempo.

## 3. Papel do message broker

O message broker intermedeia a publicação, armazenamento e disponibilização de mensagens. No desenho da aula, ele recebe a solicitação na email queue e a disponibiliza ao **email service**.

A confiabilidade dessa comunicação depende das garantias e configurações da infraestrutura de mensageria.

## 4. Tolerância a falhas do consumidor

Se o email service estiver indisponível, as mensagens podem permanecer na fila até que ele volte a processá-las. A compra não precisa esperar pela recuperação do consumidor. Troca-se imediatismo no envio por resiliência operacional.

## 5. Aplicação prática

### Antes — chamada síncrona

```mermaid
flowchart LR
    C[Checkout] --> P[Pagamento e emissão]
    P --> E[Email service]
    E --> R[Resposta ao comprador]
```

### Depois — publicação em fila

```mermaid
flowchart LR
    C[Checkout] --> P[Pagamento e emissão]
    P --> B["Message broker: email queue"]
    B --> R[Resposta ao comprador]
    B -.-> E[Email service]
    E --> M[Enviar e-mail]
```

A publicação substitui a chamada direta ao serviço de e-mail. A confirmação da venda ocorre antes do envio da mensagem. O desenho mantém as demais etapas da modelagem anterior; não pressupõe alterações na geração do código, QR Code ou gateway de pagamento.

```mermaid
sequenceDiagram
    actor U as Comprador
    participant C as Checkout
    participant B as Broker / email queue
    participant E as Email service
    U->>C: Solicitar compra
    C->>C: Confirmar pagamento e emitir ingresso
    C->>B: Publicar solicitação de envio
    B-->>C: Confirmar publicação
    C-->>U: Compra confirmada
    B-->>E: Disponibilizar mensagem
    E->>E: Enviar e-mail
```

## 6. Trade-off introduzido

| Ganho | Custo ou restrição |
| --- | --- |
| Menor latência percebida | E-mail pode chegar posteriormente |
| Isolamento de falhas do consumidor | Necessidade de monitorar fila e consumidor |
| Processamento em ritmos independentes | Acúmulo de mensagens durante indisponibilidade |

O atraso é aceitável porque a venda já foi confirmada. A arquitetura precisa acompanhar a execução posterior do envio.

## 7. Aprofundamentos autorais — pontos para próximas iterações

Os exemplos abaixo complementam a aula e não representam decisões já fechadas.

### Publicação confiável

A fila protege contra indisponibilidade do consumidor somente enquanto as mensagens estiverem preservadas conforme as políticas de durabilidade, retenção e capacidade. O broker também pode falhar.

Se a compra for persistida e a publicação falhar, a notificação pode ser perdida. O **Transactional Outbox** é uma alternativa: persistir a compra e a intenção de notificação na mesma transação local e publicar posteriormente por um relay. Isso evita depender de uma transação distribuída entre banco e broker.

```mermaid
flowchart LR
    C[Checkout] --> T["Transação local: compra + outbox"]
    T --> R[Confirmar ao comprador]
    T -.-> P[Relay]
    P --> Q[Email queue]
    Q --> E[Email service]
```

Este é um refinamento opcional, não o desenho apresentado na aula.

### Contrato ilustrativo da mensagem

```json
{
  "eventId": "evt-123",
  "type": "TicketConfirmationEmailRequested",
  "purchaseId": "purchase-456",
  "template": "ticket-confirmation"
}
```

O consumidor pode recuperar os dados necessários mediante autorização. Evitar incluir dados de cartão ou informações pessoais desnecessárias na mensagem.

### Entrega, retries e idempotência

- Confirmar o consumo (ACK) após o processamento bem-sucedido, conforme o protocolo utilizado.
- Aplicar retries limitados com backoff para falhas transitórias.
- Encaminhar mensagens persistentemente problemáticas para uma DLQ, quando apropriado.
- Considerar redelivery: o mesmo evento pode ser recebido mais de uma vez.
- Usar identificadores estáveis e, quando disponível, idempotência do provedor de e-mail. Um registro local isolado não garante envio externo exatamente uma vez se houver falha entre o envio e a persistência do resultado.

### Capacidade e observabilidade

Exemplo hipotético: 100 compras/s produzem uma mensagem cada. Com o consumidor indisponível durante 10 minutos, acumulam-se 60.000 mensagens. Se a capacidade efetiva após recuperação for 150 mensagens/s e continuarem chegando 100/s, a drenagem líquida será 50/s, exigindo aproximadamente 20 minutos para eliminar o backlog, desconsiderando retries e variações.

Monitorar profundidade da fila, idade da mensagem mais antiga, taxa de publicação e consumo, falhas, retries e DLQ. Definir um objetivo de tempo de entrega da notificação separado do objetivo de latência do checkout.

## 8. Checklist

- [ ] O e-mail deixou de bloquear a confirmação da compra?
- [ ] A intenção de envio é registrada de maneira confiável?
- [ ] A fila suporta a indisponibilidade esperada do consumidor?
- [ ] Há tratamento de mensagens duplicadas e falhas persistentes?
- [ ] O atraso de entrega é monitorado?
- [ ] As premissas de consistência do estoque e acesso ao ingresso permanecem válidas?

## 9. Perguntas de revisão

1. Por que o envio de e-mail pode ser assíncrono?
2. Qual é a diferença entre fila e message broker?
3. O que acontece se o consumidor ficar indisponível?
4. Qual trade-off surge ao remover o envio do caminho crítico?
5. O que acontece se a compra for confirmada, mas a publicação falhar?
6. Como estimar o tempo necessário para drenar um backlog?

## Desafio prático

O email service fica indisponível durante um pico de vendas. Defina uma estratégia para preservar as notificações, recuperar o backlog e evitar que falhas de envio prejudiquem o checkout. Considere também a indisponibilidade do próprio broker e justifique seus trade-offs.

## Síntese

> Uma tarefa não precisa ser síncrona apenas porque é importante. O caminho crítico deve conter o que é necessário para cumprir o contrato principal com o usuário.

## Conexões

- [Aula 02 — Modelagem Inicial](./aula-02-modelagem-inicial.md)
- [Aula 03 — Discutindo Modelagem](./aula-03-discutindo-modelagem.md)
- [Arquitetura Baseada em Eventos](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-06-arquitetura-baseada-em-eventos.md)
- [Publish/Subscribe](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-07-pub-sub.md)

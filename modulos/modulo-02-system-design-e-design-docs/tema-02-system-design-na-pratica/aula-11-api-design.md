# Aula 11 — API Design

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Definir os contratos externos das operações centrais do sistema de venda de ingressos, comunicando entradas, saídas e resultados de negócio sem expor detalhes internos.

## 1. API Design como contrato arquitetural

A API comunica comportamento e torna o sistema consumível. A documentação deve permitir avaliar a coerência entre a interface externa e o fluxo interno, sem especificar toda a implementação.

## 2. Operações core

- placeOrder: comprar um ingresso.
- getTicket (ou viewTicket): visualizar o ingresso emitido.

Operações auxiliares podem ser omitidas quando não alteram a compreensão arquitetural.

## 3. placeOrder

Entrada mínima: userId, eventId e spotId. Saída: orderId e ticketId. O status HTTP 201 Created comunica a criação bem-sucedida do recurso.

## 4. getTicket

Entrada: ticketId. A saída contém orderId, userId, userName, eventName, eventDate, spot e total. A representação atende à visualização do bilhete, sem reproduzir o schema interno.

## 5. Profundidade conforme risco

Documentar as operações core pode ser suficiente quando a incerteza é baixa. Projetos com maior risco justificam contratos, fluxos alternativos, erros e garantias mais detalhados.

## 6. Passo a passo

1. Selecionar as operações centrais.
2. Definir entradas mínimas.
3. Definir saídas que comprovem o resultado de negócio.
4. Explicitar a semântica HTTP.
5. Modelar a consulta conforme as necessidades do consumidor.

## 7. Aprofundamentos autorais — representação REST ilustrativa

Os caminhos, exemplos e políticas seguintes são propostas, não decisões definitivas do curso.

### POST /orders

Request:

```json
{"userId":1001,"eventId":2001,"spotId":3001}
```

Response — 201 Created:

```json
{"orderId":5001,"ticketId":"X7K2P9"}
```

O contrato mínimo pressupõe que os dados ou a referência segura de pagamento estejam disponíveis por outro mecanismo ainda não definido. Não é suficiente, sozinho, para realizar uma cobrança real. Em uma API autenticada, preferir derivar a identidade do principal autenticado ou validar explicitamente a autorização sobre userId. O preço deve ser determinado pelo servidor.

### GET /tickets/{ticketId}

Response — 200 OK:

```json
{
  "orderId": 5001,
  "userId": 1001,
  "userName": "João Silva",
  "eventName": "Rock Festival",
  "eventDate": "2027-03-20T20:00:00-03:00",
  "spot": "R2",
  "total": 150.00
}
```

O formato monetário e a moeda precisam ser definidos no contrato real. O QR Code é necessário para apresentação conforme as premissas anteriores, mas sua referência não consta na resposta mínima da aula; avaliar um campo qrCodeUrl autorizado ou endpoint próprio. A consulta deve verificar propriedade ou autorização do ingresso, não apenas conhecer ticketId.

### Fluxo conceitual

```mermaid
sequenceDiagram
    participant U as Cliente
    participant C as Checkout
    participant P as Payment ACL
    participant S as Sequencing
    participant D as Persistência local
    U->>C: POST /orders
    Note over C,D: Coordenar reserva exclusiva do assento
    C->>P: Autorizar pagamento
    P-->>C: Aprovação
    C->>S: Alocar ticket
    S-->>C: ticketId
    C->>D: Consolidar order
    D-->>C: Confirmação
    C-->>U: 201 Created + orderId + ticketId
```

Caminho feliz ilustrativo; não define uma transação distribuída nem resolve falhas parciais. A intenção de envio de e-mail deve ser registrada de forma recuperável conforme a modelagem anterior.

### Semântica HTTP e erros

| Status | Cenário ilustrativo |
| --- | --- |
| 201 | Compra criada e confirmada |
| 200 | Consulta bem-sucedida |
| 400 | Entrada inválida |
| 401 | Autenticação ausente ou inválida |
| 403 | Acesso não autorizado |
| 404 | Recurso inexistente ou ocultado por política de segurança |
| 409 | Conflito de disponibilidade do assento |
| 503 | Dependência temporariamente indisponível |

Um resultado de pagamento desconhecido não equivale a recusa. Não retornar 201 como confirmação de compra quando as garantias de negócio ainda não foram satisfeitas. Definir contrato específico para resultados incertos e recuperação; 202 Accepted implicaria processamento ainda não concluído e alteraria a premissa de confirmação imediata.

### Idempotência

POST não é inerentemente idempotente. Uma chave de idempotência associada ao comprador e à operação pode permitir recuperar o resultado de uma tentativa anterior. Persistir a chave e o estado de forma consistente, rejeitar reutilização com payload incompatível e tratar concorrência. Isso não substitui a reconciliação de pagamentos entre gateways.

### DTO e evolução

Separar DTOs externos das entidades persistidas permite evoluir o schema sem necessariamente quebrar consumidores. Definir compatibilidade, campos obrigatórios, formatos de data e dinheiro e política de exposição de dados pessoais. OpenAPI pode formalizar os contratos quando o risco justificar.

## 8. Checklist

- [ ] Identificar operações core.
- [ ] Definir entradas e saídas mínimas.
- [ ] Explicitar semântica HTTP.
- [ ] Definir autenticação e autorização.
- [ ] Avaliar idempotência e resultados ambíguos.
- [ ] Definir representação segura do QR Code.
- [ ] Ajustar documentação ao risco.

## 9. Perguntas de revisão

1. Por que a API não deve reproduzir o schema interno?
2. O que 201 Created comunica?
3. Quais dados são necessários para placeOrder e getTicket?
4. Como evitar duplicação de compras após timeout?
5. Por que conhecer ticketId não deve autorizar a consulta?
6. Como o risco determina a profundidade da documentação?

## Desafio prático

O cliente envia POST /orders, a compra é confirmada, mas a resposta se perde. Proponha um contrato que permita repetir a chamada sem nova cobrança ou emissão duplicada. Explique como distinguir uma compra confirmada de um pagamento ainda incerto.

## Síntese

> API Design comunica o comportamento e o resultado de negócio do sistema, preservando a independência entre contrato externo e implementação interna.

## Conexões

- [Aula 01 — Premissas](./aula-01-premissas.md)
- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Aula 06 — ACL](./aula-06-acl.md)
- [Aula 10 — Resumo da Modelagem](./aula-10-resumo-da-modelagem.md)

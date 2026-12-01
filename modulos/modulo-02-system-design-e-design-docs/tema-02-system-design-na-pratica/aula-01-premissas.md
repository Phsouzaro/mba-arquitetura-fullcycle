# Aula 01 — Premissas

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Estabelecer as premissas de um sistema de venda de ingressos antes de escolher tecnologias, usando prioridades de negócio como critérios para avaliar o design.

## 1. Funcionalidades core e prioridade de negócio

Compra e apresentação do QR Code sustentam o valor principal do sistema: receita e acesso ao evento. Funcionalidades de parceiros são importantes, mas possuem menor criticidade operacional neste cenário.

## 2. Premissas como regras do jogo

Premissas delimitam o espaço de solução e orientam trade-offs antes da seleção de tecnologias.

| Premissa | Implicação arquitetural |
| --- | --- |
| Apenas cartão de crédito | Evitar espera pela compensação de boleto |
| Confirmação imediata | Resultado conclusivo no fluxo principal da compra |
| Consistência prioritária na venda | Evitar overselling mesmo com indisponibilidade temporária |
| Concorrência pelo estoque | Coordenar acessos ao mesmo recurso |
| Código curto e não sequencial | Facilitar conferência humana e reduzir previsibilidade |

## 3. Pagamento e confirmação imediata

A restrição ao cartão simplifica o fluxo ao buscar autorização imediata. Boleto introduziria uma janela de espera entre emissão e compensação, complicando reservas de estoque escasso.

A confirmação da compra deve considerar disponibilidade, pagamento e emissão do ingresso. A arquitetura deve privilegiar uma resposta conclusiva no fechamento da venda.

## 4. Consistência versus disponibilidade

Durante a compra, é preferível rejeitar ou bloquear temporariamente uma operação a vender o mesmo ingresso duas vezes. A corretude do estoque é prioritária diante de concorrência.

Duas requisições disputando o último ingresso precisam ser coordenadas de forma que apenas uma consiga consolidar a venda.

## 5. Código curto e não sequencial

O código deve ser compacto e legível para suporte e conferência manual, sem expor uma sequência facilmente enumerável. O formato é uma decisão que envolve segurança e usabilidade.

## 6. Trade-offs e evolução iterativa

As premissas eliminam alternativas incompatíveis com o negócio. A solução inicial deve ser refinada conforme novos cenários de concorrência, falha e escala aparecem.

```mermaid
flowchart TD
    N[Prioridades de negócio] --> P[Premissas]
    P --> D[Design inicial]
    D --> C[Avaliar cenários de falha e concorrência]
    C --> V{Atende às premissas?}
    V -->|Não| D
    V -->|Sim| E[Evoluir para próximo cenário]
```

## 7. Aprofundamentos autorais — implicações práticas

As alternativas abaixo são exemplos para estudo, não decisões já fechadas pela aula.

### Concorrência e estoque

Uma atualização condicional atômica em um banco relacional pode impedir estoque negativo:

```sql
UPDATE ticket_inventory
SET available = available - 1
WHERE lot_id = :lotId AND available > 0;
```

Se nenhuma linha for alterada, não há disponibilidade para aquela operação (ou o lote não existe). Para assentos numerados, uma restrição de unicidade sobre a alocação ativa do assento também pode proteger a regra de negócio.

Essa atualização isolada não resolve a integração com pagamentos. É necessário definir reservas, expiração, confirmação e compensação.

### Pagamento externo e falhas ambíguas

Cartão não garante resposta imediata em todos os casos: timeouts, autenticação adicional e respostas desconhecidas podem ocorrer. A premissa de confirmação imediata deve ser entendida como objetivo do fluxo bem-sucedido, sem emitir ingresso antes de confirmar as condições exigidas.

```mermaid
flowchart TD
    A[Solicitar compra] --> B{Reserva atômica disponível?}
    B -->|Não| X[Rejeitar compra]
    B -->|Sim| P[Solicitar autorização do cartão]
    P -->|Aprovada| C[Consolidar venda e emitir ingresso]
    P -->|Recusada| R[Liberar reserva]
    P -->|Resultado desconhecido| U[Não confirmar; reconciliar pagamento e reserva]
```

Fluxo ilustrativo: pagamento e banco não compartilham necessariamente uma transação atômica. Idempotência, reconciliação e compensações precisam ser consideradas. Uma resposta pendente excepcional não equivale a uma compra confirmada.

### CAP e escopo da consistência

A preferência por consistência em vez de disponibilidade, no sentido do CAP, aplica-se quando há partição de rede. A decisão de negócio também exige controle de concorrência mesmo sem partições. Não é necessário aplicar a mesma política a todas as funcionalidades: a apresentação do QR Code pode ter requisitos distintos do checkout.

### Identificadores

Um código aleatório de oito caracteres em um alfabeto de 32 símbolos possui 32^8 combinações (cerca de 1,1 trilhão). Isso não elimina colisões: use geração segura, unicidade persistida e tratamento de colisões. Código curto não deve ser tratado como prova suficiente de autorização; QR Codes e validação de acesso exigem controles próprios.

### Processamento síncrono versus assíncrono

A decisão de venda deve preservar as invariantes do domínio. Notificações, analytics e outros efeitos secundários podem ser assíncronos se não condicionarem a confirmação. Não é necessário tornar todo o sistema síncrono.

## 8. Checklist arquitetural

- [ ] Identificar funcionalidades core e impactos de falha.
- [ ] Explicitar premissas antes de escolher tecnologias.
- [ ] Garantir que o estoque não seja vendido duas vezes.
- [ ] Definir quando uma compra pode ser considerada confirmada.
- [ ] Tratar falhas e respostas ambíguas do pagamento.
- [ ] Definir requisitos de formato, unicidade e segurança do código.
- [ ] Avaliar cada evolução contra as premissas.

## 9. Perguntas de revisão

1. Por que compra e QR Code são funcionalidades core?
2. Como a restrição a cartão altera o fluxo de estoque?
3. Por que confirmação imediata não elimina falhas de pagamento?
4. Qual invariante deve ser preservada quando duas pessoas disputam o último ingresso?
5. Qual é a diferença entre consistência do estoque e consistência no teorema CAP?
6. Por que um código não sequencial ainda exige controles de segurança?
7. Quais operações poderiam ser assíncronas sem comprometer a venda?

## Desafio prático

Duas pessoas disputam o último ingresso. A primeira obtém uma reserva, mas a autorização do cartão sofre timeout. Proponha uma política de reserva, expiração e reconciliação que impeça overselling e cobrança sem entrega. Justifique os trade-offs de disponibilidade, latência e experiência do usuário.

## Conexões

- [Requisitos](../tema-01-system-design/aula-05-requisitos.md)
- [Requisitos não funcionais e teorema CAP](../tema-01-system-design/aula-07-requisitos-nao-funcionais-e-teorema-cap.md)
- [Compras por segundo](../tema-01-system-design/aula-11-compras-por-segundo.md)

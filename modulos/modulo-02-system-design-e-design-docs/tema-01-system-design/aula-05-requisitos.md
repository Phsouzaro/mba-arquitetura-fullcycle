# Aula 05 — Requisitos

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. O exemplo aplicado, o checklist e as perguntas de revisão são complementos autorais.

## Objetivo

Entender o domínio, identificar as funcionalidades centrais e auxiliares e formular requisitos que orientem capacidade, modelagem e arquitetura.

## Domínio e razão de existir do sistema

O domínio é o recorte do negócio que justifica a existência do sistema. Entendê-lo envolve investigar quem usa o produto, que resultado essas pessoas precisam alcançar e quais regras governam o fluxo. No cenário de venda de ingressos, a conversa começa por entender como os ingressos são disponibilizados e como uma compra se torna válida. Esse entendimento dá sentido às decisões sobre componentes, dados e interfaces.

## Core features e support features

As *core features* expressam o valor central do sistema. Em uma plataforma de venda de ingressos, disponibilizar ingressos e efetivar sua compra fazem parte desse núcleo. Identificar essas funções ajuda a priorizar os fluxos, as regras e os dados que precisam aparecer na modelagem.

As *support features* viabilizam o fluxo principal. O pagamento é indispensável para concluir uma venda paga, embora o propósito da plataforma seja vender ingressos. Essa classificação depende do domínio. Para um processador de pagamentos, autorizar transações pode ser uma funcionalidade central. Uma função auxiliar pode ser crítica para a operação e exigir tanto cuidado quanto uma função central.

## Domain-Driven Design no levantamento de requisitos

A conexão com *Domain-Driven Design* (DDD) está em usar a lógica e a linguagem do negócio para orientar o modelo. Se a equipe fala em evento, lote, disponibilidade e compra, vale esclarecer o significado desses termos e como se relacionam. Por exemplo, perguntar quando um ingresso deixa de estar disponível ajuda a distinguir uma reserva temporária de uma venda confirmada. Essa distinção afeta o comportamento do sistema desde a definição dos requisitos.

## Requisitos funcionais e não funcionais

Requisitos funcionais descrevem o que o sistema deve fazer. Na venda de ingressos, permitir que uma pessoa compre várias unidades em um pedido é um requisito funcional. As funcionalidades centrais e as auxiliares podem gerar requisitos funcionais.

Requisitos não funcionais descrevem qualidades e condições de execução, como desempenho e disponibilidade. Uma meta de latência, por exemplo, precisa indicar a operação medida e a carga sob a qual deve ser atendida. Entender os fluxos primeiro ajuda a formular condições específicas e a identificar onde elas têm maior impacto.

## Requisitos como base das próximas decisões

O levantamento de requisitos integra o trabalho de System Design independentemente da metodologia de desenvolvimento. As perguntas sobre horários de abertura de vendas orientam o estudo de capacidade. As regras de estoque e confirmação orientam a modelagem de dados. As ações disponíveis para quem compra e para quem organiza o evento orientam os contratos de API. Conforme surgem dúvidas, revise os requisitos com as pessoas que conhecem o domínio e registre as premissas ainda abertas.

## Exemplo aplicado à venda de ingressos

*Complemento autoral. As condições abaixo são hipotéticas.*

Uma plataforma permite que organizadores disponibilizem ingressos por lote e que clientes comprem várias unidades em um pedido. A equipe levanta requisitos antes de escolher a infraestrutura.

| Tipo | Exemplo | Decisão que orienta |
| --- | --- | --- |
| Funcionalidade central | Disponibilizar lotes e confirmar compras com saldo suficiente. | Priorizar as regras de estoque e os estados do pedido. |
| Funcionalidade auxiliar | Receber o resultado do pagamento e vinculá-lo ao pedido. | Definir o contrato com o provedor e o comportamento diante de atraso. |
| Requisito funcional | Permitir que o cliente selecione um lote e informe a quantidade desejada. | Definir entradas e resultados da operação de compra. |
| Requisito não funcional | Responder à consulta de disponibilidade em até 300 ms no p95, sob 200 consultas por segundo. | Planejar um teste de carga e avaliar a capacidade de leitura. |

Uma questão em aberto é o que fazer quando o pagamento é aprovado após a expiração da reserva. A equipe registra a dúvida e valida a regra com o negócio. A resposta orienta as transições do pedido, a atualização de saldo e o tratamento do retorno do provedor.

## Checklist de requisitos

*Complemento autoral.*

- [ ] O domínio e o resultado esperado estão claros para o time e para o negócio?
- [ ] As funcionalidades centrais e auxiliares estão identificadas?
- [ ] Os termos principais e as regras que governam o fluxo foram esclarecidos?
- [ ] Os requisitos funcionais descrevem comportamentos observáveis?
- [ ] As qualidades exigidas têm critérios de verificação quando aplicável?
- [ ] As perguntas abertas que afetam capacidade, dados e interfaces foram registradas?

## Perguntas de revisão

*Complemento autoral.*

1. Como a razão de existir do sistema ajuda a identificar suas funcionalidades centrais?
2. Por que o pagamento pode ser auxiliar em uma plataforma de ingressos e central em outro produto?
3. Como o vocabulário do negócio ajuda a descobrir regras para o modelo?
4. Qual é a diferença entre permitir compras com várias unidades e atender a uma meta de latência nas consultas?
5. Como a regra de expiração de uma reserva influencia a modelagem e a API?

## Links relacionados

- [Aula 04 — Os seis elementos](./aula-04-os-seis-elementos.md)
- [Índice do Tema 01 — System Design](./README.md)
- [Índice do Módulo 02](../README.md)

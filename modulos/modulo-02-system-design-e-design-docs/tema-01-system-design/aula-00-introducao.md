# Aula 00 — Introdução

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 01 — System Design

## Objetivo

Explicar como um requisito se transforma em uma decisão de arquitetura e quais evidências justificam essa escolha.

## 1. Começar pela decisão

Diante de um pedido como “precisamos vender ingressos pela internet”, a primeira tarefa é descobrir o que caracteriza uma venda válida. A resposta muda se o ingresso dá acesso a uma área livre ou se garante uma cadeira específica. Desenhar o sistema cedo demais pode esconder essa diferença.

Uma conversa de System Design torna o raciocínio visível. Começo pelo resultado que preciso preservar, identifico restrições e comparo opções usando os mesmos critérios. Outra pessoa deve conseguir apontar a premissa da qual discorda.

## 2. Construir repertório

Conhecer alternativas ajuda a formular perguntas melhores. Ao considerar uma fila, por exemplo, preciso saber se o usuário pode esperar e como descobrirá o resultado. Ao considerar uma transação síncrona, preciso estimar por quanto tempo os concorrentes podem disputar o mesmo recurso.

Em uma entrevista, explicar por que uma alternativa foi descartada permite ao avaliador mudar uma restrição e observar como a solução evolui.

## Aprofundamento autoral

Considere duas respostas possíveis ao clique em “reservar”.

| Resposta | O que o sistema precisa garantir | Custo assumido |
| --- | --- | --- |
| Reserva confirmada | A cadeira foi atribuída exclusivamente àquela reserva | Resolver a disputa antes da resposta |
| Solicitação recebida | O pedido foi registrado e pode ser consultado | Manter estado pendente e comunicar o resultado posterior |

A segunda opção pode absorver um pico de entrada, mas o consumidor da fila ainda precisa impedir que duas reservas sejam confirmadas. A promessa feita ao usuário determina onde verificar a regra.

## Checklist

- [ ] Consigo enunciar a regra que precisa sobreviver a uma falha.
- [ ] Comparei duas alternativas pelo mesmo resultado observável.
- [ ] Identifiquei a hipótese que faria minha escolha mudar.

## Perguntas de revisão

1. Que diferença existe entre aceitar uma solicitação e confirmar uma reserva?
2. O que precisa mudar no contrato se o resultado só puder ser entregue depois?

## Desafio prático

Explique a um gerente de produto, em dois minutos, como funcionaria cada opção. Depois refaça a proposta considerando que a cadeira precisa estar garantida antes de começar o pagamento.

## Síntese

Uma decisão defensável liga uma necessidade a uma garantia observável e explicita o custo de oferecê-la.

## Conexões

[Índice do tema](./README.md) · [Entendendo os principais conceitos](./aula-01-entendendo-os-principais-conceitos.md)

# Aula 06 — RFC

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Escolher um registro adequado ao tipo de discussão.

## 1. Proposta e decisão

Uma RFC solicita comentários sobre uma proposta. O design doc articula o desenho e seus impactos. Um ADR registra uma decisão específica, seu contexto e consequências. Um SAD oferece uma visão consolidada da arquitetura. A nomenclatura pode variar entre organizações.

## 2. Rastreabilidade

Quando há vários consumidores, vale isolar a discussão do contrato da descrição interna do serviço. Ao encerrar a revisão, sintetize divergências e vincule a decisão ao documento que contém os detalhes. Evite manter especificações duplicadas.

## Aprofundamentos autorais

O design doc explica a agregação móvel. Uma RFC propõe representar previsão indisponível com um campo opcional e solicita feedback dos clientes. Um ADR registra a decisão final e por que a equipe rejeitou uma data fictícia.

## Checklist

- [ ] Consigo separar pedido de comentários e decisão aceita.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Quando um comentário resolvido merece virar um ADR?
2. Onde manter a versão oficial do contrato?

## Desafio prático

Escreva uma pergunta de RFC e uma decisão de ADR sobre o mesmo campo opcional.

## Síntese

O formato deve refletir se o leitor vai propor, revisar ou consultar uma decisão.

## Conexões

[O Design](./aula-05-o-design.md) · [Índice do tema](./README.md) · [Ferramentas na prática](./aula-07-ferramentas-na-pratica.md)

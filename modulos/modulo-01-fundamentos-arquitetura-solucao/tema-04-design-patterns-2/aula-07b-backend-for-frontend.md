# Aula 07B — Backend for Frontend

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 04 — Design Pattern (2)

> A identificação 07B preserva a sequência entre Pub/Sub e Sidecar sem alterar os links existentes.

## Objetivo

Adaptar a integração ao uso específico de cada canal.

## 1. Contrato orientado ao cliente

Um BFF concentra chamadas internas e devolve uma representação adequada ao aplicativo que atende. Uma tela de celular pode solicitar apenas o resumo do pedido enquanto o painel desktop exibe itens, notas e histórico. O domínio continua responsável por calcular valores e aplicar regras comerciais.

## 2. Fronteiras e custo

Uma API GraphQL permite ao cliente selecionar campos. Um BFF também pode controlar a sequência das consultas e o comportamento sob falhas. As técnicas convivem. Separar serviços por canal traz autonomia de entrega, mas aumenta o trabalho de operação e pode duplicar lógica.

## Aprofundamento autoral

O aplicativo consome 15 KB de um pedido de 120 KB. Projetar os campos no servidor economiza 105 KB por consulta no trecho móvel. Se o BFF continuar buscando 120 KB internamente, a economia não alcança esse outro trecho. Meça ambos antes de atribuir um ganho ao sistema todo.

## Checklist de revisão

- [ ] Adaptar a integração ao uso específico de cada canal.

## Pergunta de revisão

Quem decide se um pedido pode ser cancelado?

## Desafio prático

Desenhe os contratos móvel e desktop e indique o que acontece se o histórico estiver indisponível. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A economia de tráfego precisa ser medida em cada trecho da integração.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

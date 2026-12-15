# Aula 04 — Visão geral da arquitetura

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 09 — Solution Architecture Document

## Objetivo

Representar a solução para leitores com diferentes interesses.

## 1. Contexto e componentes

Mostre primeiro os atores, o sistema em análise e os sistemas externos. Em seguida detalhe as partes internas necessárias à pergunta. A notação C4 ajuda a separar níveis de abstração. UML oferece outras vistas para estrutura e comportamento.

## 2. Relações e sequência

Nomeie as setas com ação, informação ou protocolo. Diferencie chamadas síncronas de entrega posterior. Um desenho de sequência complementa o mapa ao mostrar o instante em que o solicitante recebe a confirmação.

## Aprofundamento autoral

Cliente → API de pedidos → banco. Na mesma transação, a API grava o pedido e a intenção de publicação. Após o commit, devolve o protocolo. Um publicador encaminha a intenção ao broker e o consumidor solicita faturamento ao ERP.

## Checklist de revisão

- [ ] Representar a solução para leitores com diferentes interesses.

## Pergunta de revisão

Em que ponto uma falha ainda pode deixar o cliente sem resposta apesar de o pedido existir?

## Desafio prático

Desenhe uma vista de contexto e uma sequência de reenvio após timeout. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A sequência explicita quando um resultado se torna observável ao cliente.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

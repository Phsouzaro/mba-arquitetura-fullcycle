# Aula 02 — Conceitos básicos

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 06 — Observabilidade

## Objetivo

Inferir estados internos a partir de sinais externos.

## 1. Modelo de caixa-preta

Duas causas diferentes podem produzir a mesma saída. Uma API lenta pode estar esperando uma conexão ou processando uma consulta cara. A observabilidade melhora quando os sinais permitem distinguir hipóteses que antes pareciam equivalentes.

## 2. Sinais para decidir

Decomponha o tempo em etapas e preserve o contexto da requisição. Cada medição deve ajudar a escolher uma ação. Uma média global pode ocultar um problema restrito a uma versão ou região.

## Aprofundamento autoral

Uma resposta leva 900 ms. O trace mostra 780 ms esperando uma conexão e 40 ms na consulta. Antes de alterar o SQL, investigue quantas conexões estão presas e por quanto tempo cada operação as retém.

## Checklist de revisão

- [ ] Inferir estados internos a partir de sinais externos.

## Pergunta de revisão

O que os 80 ms restantes podem representar?

## Desafio prático

Proponha duas causas do mesmo sintoma e um sinal capaz de distingui-las. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

Um sinal é útil quando permite distinguir causas plausíveis.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

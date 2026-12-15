# Aula 04 — Pilares vs Pipes

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 06 — Observabilidade

## Objetivo

Combinar sinais para reconstruir um incidente.

## 1. O que cada sinal preserva

Métricas agregam comportamento em séries. Logs registram eventos particulares. Traces organizam operações relacionadas no tempo. Cada representação perde parte do contexto que outra pode recuperar.

## 2. Conexão entre sinais

O caminho de coleta precisa preservar nomes de serviço, versão e contexto distribuído. Mantenha identificadores individuais em traces ou logs apropriados. Usá-los como rótulos de métricas cria séries em quantidade difícil de controlar.

## Aprofundamento autoral

O p95 de checkout sobe. Um exemplar aponta para um trace lento. Nele, três tentativas de frete consomem quase todo o tempo. Os logs associados mostram que a primeira falhou por prazo excedido. Agora é possível examinar a política de repetição.

## Checklist de revisão

- [ ] Combinar sinais para reconstruir um incidente.

## Pergunta de revisão

Qual vínculo permite sair de uma métrica agregada para um caso individual?

## Desafio prático

Reconstrua a sequência de investigação se apenas os logs perderem o identificador de trace. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

O contexto compartilhado permite combinar diferentes sinais.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

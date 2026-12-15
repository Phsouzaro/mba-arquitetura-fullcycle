# Aula 02 — Arquitetura como razão

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Usar diferentes estruturas para responder perguntas sobre o sistema.

## 1. Raciocínio por perspectiva

Uma visão de módulos ajuda a estimar o impacto de alterações. Uma visão de execução mostra comunicação e propagação de falhas. A alocação associa software a recursos físicos ou lógicos. Escolha a vista pela pergunta do interessado.

## 2. Atributos e comportamento

Toda solução tem uma estrutura. Avaliar sua adequação exige identificar atributos relevantes para cada interessado e observar como o sistema reage a estímulos. Um desenho estático pode ocultar filas, retentativas e degradação.

## Aprofundamentos autorais

O produto quer saber se pedidos continuam entrando quando o faturamento cai. A sequência de execução mostra a persistência anterior ao envio. A visão de alocação revela que fila e faturamento compartilham a mesma máquina. Essa dependência enfraquece a promessa inicial.

## Checklist

- [ ] Consigo escolher uma vista conforme o interessado.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que o diagrama de módulos sozinho não demonstra tolerância à falha?
2. Que falha uma visão de alocação pode revelar?

## Desafio prático

Desenhe duas vistas do mesmo fluxo e formule um teste que desligue a dependência compartilhada. Indique o resultado esperado para o usuário.

## Síntese

Uma vista arquitetural vale pelas perguntas que permite responder e pelas premissas que permite testar.

## Conexões

[Arquitetura é uma abstração](./aula-01-arquitetura-e-uma-abstracao.md) · [Índice do tema](./README.md)

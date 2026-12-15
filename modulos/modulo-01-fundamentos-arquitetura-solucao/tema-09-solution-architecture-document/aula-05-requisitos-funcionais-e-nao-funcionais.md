# Aula 05 — Requisitos funcionais e não funcionais

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 09 — Solution Architecture Document

## Objetivo

Transformar necessidades em critérios testáveis e priorizados.

## 1. Funções e qualidade

Registrar, consultar e cancelar pedidos são comportamentos distintos. Disponibilidade, tempo de resposta e rastreabilidade qualificam esses fluxos. Associe a cada requisito a consequência de falhar e indique quais operações podem ser adiadas durante degradação.

## 2. Projeção de demanda

Sem histórico, derive uma faixa com premissas explícitas. Considere população, conversão, distribuição temporal e repetição de chamadas. Um teste de carga confronta a estimativa com a capacidade do desenho e revela onde refinar o modelo.

## Aprofundamento autoral

Se 12 mil compras chegam em dez minutos, a média é 20/s. Um pico hipotético de quatro vezes exige testar 80/s. O aceite pode exigir p95 menor que 500 ms enquanto o ERP estiver indisponível, sem perda de pedidos confirmados.

## Checklist de revisão

- [ ] Transformar necessidades em critérios testáveis e priorizados.

## Pergunta de revisão

Que teste demonstraria persistência além da resposta rápida?

## Desafio prático

Escreva um cenário com carga, evento de falha, comportamento esperado e métrica de aprovação. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

Qualidade precisa ser demonstrada sob condições de carga definidas.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

# Aula 09 — Otimização de custos

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Medir o custo da capacidade que gera resultado.

## 1. Atribuição financeira

Agrupe despesas por produto, ambiente e centro de custo. Defina um critério para dividir infraestrutura compartilhada. Uma queda na fatura pode resultar apenas de redução do tráfego, por isso acompanhe também o custo por operação bem-sucedida.

## 2. Modelo de consumo

Uma base previsível favorece planejamento de capacidade. Trabalho adiável e reiniciável pode usar instâncias sujeitas a interrupção. Inclua desperdício de processamento, persistência de progresso e custo de coordenação antes de estimar a economia.

## Aprofundamento autoral

Um lote custa R$ 600 para concluir 30 mil tarefas. Uma alternativa custa R$ 480 mais R$ 90 de reprocessamento para o mesmo volume. O custo unitário cai de R$ 0,020 para R$ 0,019, uma economia de 5%.

## Checklist de revisão

- [ ] Medir o custo da capacidade que gera resultado.

## Pergunta de revisão

Quanto reprocessamento anularia a economia?

## Desafio prático

Separe custo fixo, variável e compartilhado e recalcule o custo unitário para metade do volume. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

O custo por tarefa concluída inclui as tentativas que falharam.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

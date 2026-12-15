# Aula 03 — Observabilidade vs Monitoramento

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 06 — Observabilidade

## Objetivo

Conectar detecção, investigação e correção.

## 1. Hipótese conhecida

Monitorar exige definir o comportamento esperado e o desvio relevante. Um valor isolado ganha significado com unidade, janela, população e limiar. O alerta deve indicar impacto suficiente para justificar uma intervenção.

## 2. Investigação aberta

Uma vez detectado o problema, compare versões, rotas e dependências. Use a descoberta para corrigir a causa e decidir se vale incorporar uma nova condição de monitoramento. Alertar para toda hipótese investigada pode gerar ruído.

## Aprofundamento autoral

A taxa de falhas ultrapassa 2% por cinco minutos. A investigação mostra concentração em uma versão recém-publicada e apenas em pedidos internacionais. Reverter a versão e confirmar a recuperação desse segmento fecha o ciclo.

## Checklist de revisão

- [ ] Conectar detecção, investigação e correção.

## Pergunta de revisão

Por que a média global pode sugerir recuperação prematura?

## Desafio prático

Escreva um alerta e uma sequência de consultas que identifique a versão afetada. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

Um alerta detecta o desvio e a investigação delimita o impacto.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

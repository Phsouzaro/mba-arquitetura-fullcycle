# Aula 01 — Introdução

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 08 — Cloud Native

## Objetivo

Reconhecer as mudanças de desenho exigidas pela execução distribuída.

## 1. Falhas parciais

Ao distribuir um processo, uma chamada antes local passa a depender de rede e de outro ciclo de vida. Um timeout pode acontecer depois que o destino concluiu a operação. O desenho precisa prever o que o chamador faz diante de um resultado desconhecido.

## 2. Elasticidade e portabilidade

Uma aplicação preparada para crescer e encolher trata entrada e saída de instâncias como eventos normais. Estado local, configurações fixas e dependências proprietárias delimitam o que pode ser movido para outro ambiente.

## Aprofundamento autoral

Um worker grava o avanço de uma importação fora do processo. Quando a capacidade diminui, ele deixa de aceitar tarefas, finaliza o lote atual e libera o restante. Outra réplica retoma a partir do último ponto confirmado.

## Checklist de revisão

- [ ] Reconhecer as mudanças de desenho exigidas pela execução distribuída.

## Pergunta de revisão

Que estado seria perdido em uma remoção abrupta?

## Desafio prático

Simule a saída de uma réplica durante a importação e defina uma verificação de completude. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A possibilidade de remover instâncias depende de como o estado é mantido.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

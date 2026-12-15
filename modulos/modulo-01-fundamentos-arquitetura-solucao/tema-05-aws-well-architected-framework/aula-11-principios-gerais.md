# Aula 11 — Princípios gerais

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Transformar suposições de capacidade em experimentos repetíveis.

## 1. Escala representativa

Reproduza volume, distribuição de chaves, duração dos picos e tamanho dos dados. Um teste uniforme pode esconder uma partição sobrecarregada. Automatizar a criação e a remoção do ambiente torna a comparação repetível.

## 2. Evolução por evidências

Registre hipótese, linha de base e critério de abandono. Confronte os resultados com telemetria real após a entrega. Mudanças na carga podem invalidar uma decisão que atendia ao cenário anterior.

## Aprofundamento autoral

Um banco sustentou 2 mil leituras/s com chaves uniformes. Em uma campanha, 70% das consultas atingem um produto. Repita o teste com essa distribuição e compare p99, conexões e espera por bloqueios antes de decidir por cache.

## Checklist de revisão

- [ ] Transformar suposições de capacidade em experimentos repetíveis.

## Pergunta de revisão

Por que repetir apenas a taxa média produz falsa confiança?

## Desafio prático

Escreva dois perfis de carga e uma condição objetiva para interromper o teste. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

O perfil do teste precisa reproduzir a concentração real da demanda.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

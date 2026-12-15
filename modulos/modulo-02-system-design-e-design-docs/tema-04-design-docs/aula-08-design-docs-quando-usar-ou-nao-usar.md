# Aula 08 — Design Docs — Quando usar ou não usar

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Ajustar o esforço de escrita ao risco da decisão.

## 1. Custo de coordenação

Uma mudança local, familiar e reversível pode ser explicada no pull request. Quando várias equipes precisam concordar sobre uma interface difícil de mudar, o custo de alinhar cedo tende a ser menor que o de coordenar correções posteriores.

## 2. Escolha do artefato

Uma RFC curta funciona para colher comentários sobre uma opção delimitada. Um ADR preserva a escolha. Um tutorial ensina a executar um procedimento. Escrever para organizar a reflexão também é útil mesmo que a versão final seja breve.

## Aprofundamentos autorais

Renomear uma variável exige revisão local. Alterar o significado de pedido cancelado afeta relatórios, notificações e cobrança. Nesse caso, um design doc deve cobrir transição, compatibilidade e divergências durante a migração.

## Checklist

- [ ] Consigo avaliar o custo de coordenação.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que mudança aparentemente pequena poderia alterar a interpretação de dados históricos?
2. Que artefato ensina um procedimento?

## Desafio prático

Classifique três mudanças recentes pelo custo de reversão e escolha o formato mínimo suficiente para cada uma.

## Síntese

A profundidade da escrita acompanha a consequência de um entendimento errado.

## Conexões

[Ferramentas na prática](./aula-07-ferramentas-na-pratica.md) · [Índice do tema](./README.md)

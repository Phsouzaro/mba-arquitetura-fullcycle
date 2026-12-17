# Aula 04 — Resumo componente-conector

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Reconhecer um componente pelo trabalho que executa, inclusive em fluxos de processamento de dados.

## 1. Conceitos

O cliente inicia uma ação, o servidor aplica uma regra e um pipeline pode validar, agrupar e enriquecer dados. Cada um tem comportamento próprio. A ligação descreve como a saída de um se torna entrada de outro.

## 2. Aplicação

Escolha uma escala para a análise. Um pipeline pode caber em uma caixa na vista geral e se desdobrar em leitores, transformadores e gravadores quando precisamos localizar um gargalo.

## Aprofundamentos autorais

### Exemplo prático

Uma conciliação recebe arquivos por SFTP, valida totais e publica divergências em um tópico. Se o arquivo chegou inteiro mas os totais foram calculados incorretamente, investigue a transformação. Se a saída foi calculada mas o consumidor nunca a recebeu, examine publicação, entrega e confirmação separadamente.

## Checklist

- [ ] Descreva o comportamento de cada caixa com um verbo.
- [ ] Identifique o ponto de entrega e a evidência de recebimento.

## Perguntas de revisão

1. Por que um pipeline pode ser um componente?
2. Quando compensa detalhar as etapas internas?

## Desafio prático

Desenhe o fluxo de conciliação em duas escalas e indique onde medir quantidade recebida, rejeitada e publicada.

## Síntese

Separar processamento de entrega ajuda a localizar a primeira etapa em que o resultado divergiu.

## Conexões

[Estruturas Componente conector](./aula-03-estruturas-componente-conector.md) · [Índice do tema](./README.md)

Fonte de estudo — resumo da aula na plataforma Full Cycle.

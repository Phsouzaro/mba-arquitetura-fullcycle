# Aula 03 — Estruturas Componente conector

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Distinguir os participantes de um fluxo em execução dos acordos pelos quais eles colaboram.

## 1. Conceitos

Uma vista de execução mostra quem conversa com quem. A divisão de código pertence à vista de módulos e a localização dos processos pertence à de alocação. Um mesmo serviço pode implementar vários módulos.

## 2. Aplicação

Uma porta expressa a operação esperada pelo domínio. O adaptador implementa a comunicação concreta. Quando o parceiro usa uma linguagem incompatível, uma camada anticorrupção traduz significados e impede que códigos externos ditem regras internas.

## Aprofundamentos autorais

### Exemplo prático

Uma API de pagamentos recebe HTTP 202 do parceiro. O adaptador traduz a resposta para processamento pendente. Marcar a cobrança como liquidada nesse instante liberaria um pedido antes da confirmação. A porta deve admitir o estado intermediário e definir como consultar o resultado.

## Checklist

- [ ] Identifique os participantes em execução.
- [ ] Anote protocolo, semântica de sucesso e falhas em cada ligação.

## Perguntas de revisão

1. Que informação falta em uma seta rotulada apenas como HTTP?
2. Quando vale separar tradução semântica de transporte?

## Desafio prático

Modele uma mudança de fornecedor que troca 202 por um evento de aceite. Escreva um teste que preserve o estado pendente nos dois casos.

## Síntese

O contrato do conector determina o que cada participante pode concluir sobre a operação.

## Conexões

[Arquitetura como razão](./aula-02-arquitetura-como-razao.md) · [Índice do tema](./README.md)

Fonte de estudo — resumo da aula na plataforma Full Cycle.

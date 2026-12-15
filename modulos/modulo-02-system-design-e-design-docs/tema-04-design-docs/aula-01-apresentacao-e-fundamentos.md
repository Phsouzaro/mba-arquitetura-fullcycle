# Aula 01 — Apresentação e Fundamentos

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Comunicar uma mudança antes de comprometer a implementação.

## 1. Quem precisa decidir

Um design doc permite discutir o problema, as restrições e as consequências quando ainda é barato mudar de direção. A equipe pode escrever em conjunto. Quem revisa precisa entender o impacto sem conhecer cada classe ou ter participado das reuniões.

## 2. Detalhe proporcional à incerteza

Descreva a estratégia, as alternativas plausíveis e o motivo da escolha. Um esboço basta para abrir a conversa. Aprofunde interfaces e riscos conforme os comentários revelam dúvidas. Fixar todas as etapas antecipadamente dificulta incorporar aprendizado.

## Aprofundamentos autorais

Uma tela móvel consulta três serviços. A proposta de um BFF começa com um diagrama das chamadas atuais e a hipótese de reduzir tráfego. A equipe de aplicativo revisa o contrato e a de operações avalia o novo ponto de falha antes do primeiro endpoint.

## Checklist

- [ ] Consigo explicar o problema antes de propor o BFF.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Qual informação permite a um revisor discordar da proposta de BFF?
2. Quem precisa revisar o novo contrato?

## Desafio prático

Escreva um parágrafo que permita escolher entre agregar no servidor ou manter as três chamadas no cliente.

## Síntese

O documento deve tornar discutível uma decisão ainda reversível.

## Conexões

[Índice do tema](./README.md) · [Por que devemos utilizar](./aula-02-por-que-devemos-utilizar.md)

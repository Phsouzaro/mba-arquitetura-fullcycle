# Aula 08 — Efeito Ivory Tower

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Transformar uma direção arquitetural de longo prazo em mudanças executáveis pela equipe.

## 1. Conceitos

O efeito torre de marfim aparece quando propostas de arquitetura perdem contato com as restrições da entrega. Uma equipe pode entender o destino e ainda desconhecer o primeiro passo viável.

## Aprofundamentos autorais

Associe cada decisão a um problema observado. Discuta com quem opera o sistema o custo de transição, a forma de medir o resultado e o que justificaria recuar. Use a retrospectiva para revisar as premissas.

### Exemplo prático

Uma migração integral para eventos levaria meses. O problema imediato é a demora ao enviar comprovantes. A equipe pode testar o envio assíncrono em uma pequena parcela das operações, comparar latência e comprovantes ausentes e só então decidir sobre a expansão.

## Checklist

- [ ] Registre a restrição atual com a equipe.
- [ ] Defina um teste reversível com critério de parada.

## Perguntas de revisão

1. Como reconhecer uma diretriz distante da operação?
2. Que dado justificaria interromper a migração?

## Desafio prático

Escreva uma decisão de uma página para o piloto de comprovantes. Inclua responsáveis, prazo, indicador de sucesso e condição de reversão.

## Síntese

Uma visão de futuro orienta o trabalho quando ajuda a escolher e avaliar a próxima mudança.

## Conexões

[Exercício mental](./aula-07-exercicio-mental.md) · [Índice do tema](./README.md)

Fonte de estudo — resumo da aula na plataforma Full Cycle.

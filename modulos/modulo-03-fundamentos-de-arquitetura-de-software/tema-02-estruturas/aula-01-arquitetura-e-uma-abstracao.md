# Aula 01 — Arquitetura é uma abstração

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Separar o que um consumidor precisa conhecer dos detalhes internos.

## 1. Superfície pública

Uma abstração seleciona as propriedades relevantes para a interação. Em uma API REST isso inclui formato, códigos de retorno, efeitos, garantias e erros. A implementação pode evoluir livremente enquanto preservar o comportamento prometido.

## 2. Fronteiras internas

A lógica de métodos públicos e privados também se aplica a componentes. Um módulo que consulta tabelas privadas de outro depende de detalhes ausentes da interface. Essa dependência aparece quando uma mudança de esquema quebra o consumidor.

## Aprofundamentos autorais

POST /pedidos retorna 202 com identificador de acompanhamento. O consumidor precisa saber que o pedido foi recebido e ainda pode falhar. A escolha entre uma fila e uma tabela de trabalho permanece interna se ambos preservarem essa semântica.

## Checklist

- [ ] Consigo explicar a semântica de uma resposta assíncrona.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que erro surge se o cliente interpretar 202 como confirmação definitiva?
2. Quais detalhes de persistência podem variar?

## Desafio prático

Escreva um teste de contrato que continue válido após substituir a fila por uma tabela. Inclua uma rejeição posterior.

## Síntese

Uma abstração útil esconde mecanismos e torna explícitas as consequências da interação.

## Conexões

[Índice do tema](./README.md) · [Arquitetura como razão](./aula-02-arquitetura-como-razao.md)

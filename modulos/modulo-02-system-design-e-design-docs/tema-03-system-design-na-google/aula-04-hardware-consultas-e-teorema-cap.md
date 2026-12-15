# Aula 04 — Hardware, consultas e teorema CAP

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Conter o efeito de uma dependência lenta no tempo de resposta.

## 1. Falhas parciais

Discos, cabos e interfaces podem perder desempenho antes de parar. Uma consulta que espera várias dependências em paralelo herda o tempo da mais lenta. Em sequência, os tempos se somam. A fila de operações pendentes pode esgotar as conexões do chamador.

## 2. Falhar cedo

Um timeout limita a espera por tentativa. Um circuit breaker suspende chamadas a uma dependência que acumula falhas e depois admite sondagens. A decisão de entregar uma resposta parcial depende do contrato. Sob partição, CAP trata da possibilidade de manter leituras linearizáveis e disponibilidade em todos os nós não falhos.

## Aprofundamentos autorais

Uma página tem orçamento de 400 ms. Reserva 80 ms para montagem e até 320 ms para consultas paralelas. Avaliações podem sumir após 120 ms. Se o preço confirmado faltar, o botão de compra fica indisponível. Um preço antigo seria uma promessa comercial indevida.

## Checklist

- [ ] Consigo distinguir timeout de abertura do circuito.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que repetir uma chamada de 320 ms pode prejudicar outras requisições?
2. Quais dados a página pode omitir?

## Desafio prático

Desenhe a linha do tempo com e sem avaliações. Indique como distinguir ausência de avaliações de falha na consulta.

## Síntese

O contrato de cada dado determina quando uma resposta parcial ainda é útil.

## Conexões

[Mais sobre Armazenamento](./aula-03-mais-sobre-armazenamento.md) · [Índice do tema](./README.md) · [Teorema CAP e sistemas distribuídos](./aula-05-teorema-cap-e-sistemas-distribuidos.md)

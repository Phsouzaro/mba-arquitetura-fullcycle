# Aula 07 — Exercício mental

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Verificar se produtor e consumidor de eventos realmente podem evoluir e escalar de forma independente.

## 1. Conceitos

Na vista de execução, uma fila separa o envio do processamento. Na vista de módulos, procure responsabilidades distintas. Na alocação, identifique quais processos podem ser reiniciados ou replicados isoladamente.

## Aprofundamentos autorais

A mesma biblioteca pode implementar os dois lados da comunicação. O custo surge quando um único processo obriga ambos a escalar juntos. Se a carga e o ciclo de entrega são semelhantes, manter a implantação conjunta pode simplificar a operação.

### Exemplo prático

Uma API emite eventos de pagamento. Os consumidores geram recibos e acumulam atraso no fechamento mensal. Com papéis configuráveis na mesma imagem, duas implantações podem usar limites próprios. Aumentar a quantidade de consumidores exige verificar também as partições e a capacidade do banco.

## Checklist

- [ ] Compare código, diagrama e implantação.
- [ ] Meça o atraso da fila e a latência da API ao escalar.

## Perguntas de revisão

1. Qual independência a fila oferece?
2. Como provar que o consumidor escala sozinho?

## Desafio prático

Simule um pico de recibos e duplique apenas os consumidores. Verifique se a API manteve o número de instâncias e se o atraso caiu.

## Síntese

Independência operacional se verifica alterando a capacidade de um lado e medindo o efeito no outro.

## Conexões

[Estrutura de alocação](./aula-06-estrutura-de-alocacao.md) · [Índice do tema](./README.md)

Fonte de estudo — resumo da aula na plataforma Full Cycle.

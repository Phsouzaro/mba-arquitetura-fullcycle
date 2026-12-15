# Aula 05 — Teorema CAP e sistemas distribuídos

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Decidir quais operações podem avançar durante uma partição.

## 1. A unidade de análise

Quando dois grupos perdem comunicação, ambos podem responder com suas cópias locais. Se um aceita uma escrita, o outro pode devolver um valor antigo. Preservar uma única ordem observável pode exigir recusar operações no grupo isolado.

## 2. Acordo entre réplicas

Protocolos como Paxos usam conjuntos de votos que se intersectam para preservar decisões. Com cinco votantes e maioria de três, dois grupos separados não conseguem formar maiorias independentes. O progresso exige comunicação suficiente e condições para estabilizar a liderança.

## Aprofundamentos autorais

Um catálogo permite exibir disponibilidade aproximada. Já a reserva da última cadeira exige uma operação condicionada ao estado livre. Em uma divisão 3/2, apenas a maioria pode confirmar a reserva pelo protocolo. O lado minoritário pode mostrar a planta com indicação de desatualização.

## Checklist

- [ ] Consigo simular a divisão de cinco votantes.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que a atualização posterior do catálogo não resolve duas reservas já confirmadas?
2. Que lado pode confirmar uma escrita?

## Desafio prático

Simule duas tentativas simultâneas em lados opostos da partição. Defina a resposta e o procedimento de reconciliação de cada lado.

## Síntese

A garantia de consistência deve proteger uma regra de negócio identificável.

## Conexões

[Hardware, consultas e teorema CAP](./aula-04-hardware-consultas-e-teorema-cap.md) · [Índice do tema](./README.md) · [Algoritmos de consenso](./aula-06-algoritmos-de-consenso.md)

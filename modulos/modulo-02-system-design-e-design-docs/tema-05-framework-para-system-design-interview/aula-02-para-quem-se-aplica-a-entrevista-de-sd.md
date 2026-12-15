# Aula 02 — Para quem se aplica a entrevista de SD

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 05 — Framework para System Design Interview

## Objetivo

Reconhecer o nível de abstração esperado.

## 1. Dois eixos

High-level design discute fronteiras, dependências e fluxos. Low-level design entra em interfaces, estruturas de dados e invariantes locais. Qualquer um dos dois pode surgir como exercício genérico ou cenário ligado a um produto real.

## 2. Mudança de profundidade

Um entrevistador pode começar com uma visão ampla e pedir uma implementação específica ao perceber um risco. Explique que garantia precisa sobreviver à mudança de nível. Assim, o detalhe escolhido permanece ligado à decisão maior.

## Aprofundamentos autorais

Projetar uma fila distribuída é um problema amplo e genérico. Desenhar o processamento de estornos contextualiza o fluxo. Implementar uma fila limitada é um problema local genérico. Modelar as transições de um estorno é sua contraparte de domínio.

## Checklist

- [ ] Consigo cruzar abstração e contexto de negócio.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que sinal indica que o entrevistador quer discutir concorrência dentro de um processo?
2. Qual garantia deve permanecer entre os níveis?

## Desafio prático

Formule quatro perguntas sobre notificações combinando os dois eixos. Indique o primeiro desenho para cada pergunta.

## Síntese

O nível de abstração determina o que precisa aparecer na resposta.

## Conexões

[Introdução](./aula-01-introducao.md) · [Índice do tema](./README.md) · [Quais questões você pode esperar?](./aula-03-quais-questoes-voce-pode-esperar.md)

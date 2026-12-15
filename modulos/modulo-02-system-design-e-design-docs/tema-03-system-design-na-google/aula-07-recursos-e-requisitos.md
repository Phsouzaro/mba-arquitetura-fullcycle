# Aula 07 — Recursos e requisitos

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Relacionar custo de interrupção e capacidade de recuperação.

## 1. Evolução a partir do núcleo

A abordagem middle-out começa pela parte do sistema que concentra o risco e expande o desenho conforme surgem evidências. A decisão depende da duração tolerável de uma parada, da perda de dados admissível e das garantias das integrações externas.

## 2. Reconstrução também consome recursos

Um cache descartável pode ser essencial para a disponibilidade. Após uma reinicialização, leituras simultâneas atingem a origem. Aquecimento gradual, limitação de concorrência e agrupamento de consultas idênticas reduzem a sobrecarga.

## Aprofundamentos autorais

Com 10 mil leituras/s e 98% de acertos, a origem recebe 200 leituras/s. Após perder o cache, pode receber 50 vezes mais. Se suporta 800/s, é preciso absorver ou adiar pelo menos 92% da demanda inicial para respeitar esse limite.

## Checklist

- [ ] Consigo calcular a demanda sem cache.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Quando vale a pena preservar uma cópia de dados reconstruíveis?
2. Como limitar o reaquecimento?

## Desafio prático

Planeje a volta do tráfego em etapas e escolha uma métrica da origem que interrompa a expansão.

## Síntese

O custo de perder um recurso inclui o trabalho necessário para reconstruí-lo.

## Conexões

[Algoritmos de consenso](./aula-06-algoritmos-de-consenso.md) · [Índice do tema](./README.md) · [Estimativa, escala e jornada do usuário](./aula-08-estimativa-escala-e-jornada-do-usuario.md)

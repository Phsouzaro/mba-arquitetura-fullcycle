# Aula 05 — RPO e RTO

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Separar perda de dados tolerada de tempo de interrupção tolerado.

## 1. Dois objetivos

RPO limita a distância temporal entre o incidente e o último estado recuperável. RTO limita o tempo para restabelecer o serviço no nível acordado. A frequência nominal de backups não assegura nenhum deles sem uma restauração válida.

## 2. Custo de prontidão

Reduzir perda pode exigir replicação mais frequente. Reduzir demora pode exigir capacidade pronta. As duas despesas respondem a riscos diferentes e devem ser revistas quando o volume ou o custo da parada muda.

## Aprofundamentos autorais

Falha às 14h00, último estado íntegro às 13h54 e volta às 14h18. A perda potencial de seis minutos excede um RPO de cinco. A interrupção de 18 minutos atende a um RTO de 30. O teste tem dois resultados independentes.

## Checklist

- [ ] Consigo medir interrupção e perda separadamente.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que restaurar mais rápido não corrige a perda de seis minutos?
2. Qual mudança reduz apenas o RTO?

## Desafio prático

Refaça a linha do tempo com dez minutos de detecção e 25 de restauração. Identifique o objetivo violado.

## Síntese

Cada objetivo exige sua própria medição em um exercício de recuperação.

## Conexões

[Disaster Recovery](./aula-04-disaster-recovery.md) · [Índice do tema](./README.md) · [Design Case](./aula-06-design-case.md)

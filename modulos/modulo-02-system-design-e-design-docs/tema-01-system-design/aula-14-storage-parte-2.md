# Aula 14 — Storage (parte 2)

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. A conferência das aproximações, o checklist e as perguntas de revisão são complementos autorais.

## Objetivo

Projetar o crescimento do armazenamento do sistema de ingressos para um dia, um ano e cinco anos usando notação científica e conversões decimais.

A Aula 13 estimou **0,75 MB/s** de dados brutos replicados, a partir de 5 escritas por segundo, 50 KB persistidos por escrita e três cópias no total. A projeção mantém essa taxa constante e pressupõe que os dados permaneçam armazenados durante o horizonte analisado.

## Storage por dia

Multiplique a taxa pelos **10⁵ segundos** usados como aproximação de um dia. O resultado é **0,75 × 10⁵ MB**, ou 75.000 MB.

Como 1 GB equivale a 10³ MB em unidades decimais, divida por 10³. A subtração dos expoentes dá **0,75 × 10² GB**, ou **75 GB/dia**. Esse é o crescimento diário estimado do conjunto das três cópias.

## Storage por ano

Usando o fator anual da Aula 13, multiplique 0,75 MB/s por **3,65 × 10⁷ s**. A conta dá **2,7375 × 10⁷ MB**. Para uma estimativa rápida, arredonde para **2,7 × 10⁷ MB**.

Como 1 TB equivale a 10⁶ MB, a conversão resulta em **2,7 × 10¹ TB**, ou **cerca de 27 TB/ano**. Se a prioridade for simplificar a conta mental, aproximar 3,65 por 3,5 também dá a escala esperada, com um resultado de cerca de 26 TB. Use o fator anual completo quando a diferença puder afetar a decisão.

## Storage em cinco anos

Use o atalho de **2 × 10⁸ segundos** para o horizonte de cinco anos. Multiplicar por 0,75 MB/s dá **1,5 × 10⁸ MB**. Dividindo por 10⁶ MB/TB, obtêm-se **1,5 × 10² TB**, ou **150 TB em cinco anos** com o atalho.

## Conferência das aproximações

*Complemento autoral.*

| Horizonte | Fator de tempo usado | Volume replicado estimado |
| --- | ---: | ---: |
| Um dia | 10⁵ s | 75 GB |
| Um ano | 3,65 × 10⁷ s | 27,375 TB, arredondados para 27 TB |
| Cinco anos, com o atalho | 2 × 10⁸ s | 150 TB |

Mantendo a base de **75 GB/dia** e usando cinco períodos de 365 dias, o cálculo chega a **136,875 TB**. Os **150 TB** vêm do arredondamento adicional do fator de cinco anos, de 1,825 × 10⁸ para 2 × 10⁸ segundos. Ao comparar armazenamento, custo ou políticas de retenção, use a mesma base de cálculo e explicite o arredondamento.

## Checklist

*Complemento autoral.*

- [ ] Usei uma taxa que já inclui a replicação?
- [ ] Multipliquei a taxa pela duração antes de converter MB em GB ou TB?
- [ ] Explicitei por quanto tempo os dados ficam armazenados?
- [ ] Registrei os arredondamentos que afetam a comparação entre horizontes?

## Perguntas de revisão

*Complemento autoral.*

1. Por que a conversão de MB para GB usa 10³, enquanto a de MB para TB usa 10⁶?
2. Como o fator de tempo explica a diferença entre 136,875 TB e 150 TB?
3. Que premissas você revisaria antes de usar a projeção para estimar custo de armazenamento?

## Links relacionados

- [Aula 09 — Plano de capacidade](./aula-09-plano-de-capacidade.md)
- [Aula 13 — Storage (parte 1)](./aula-13-storage-parte-1.md)
- [Índice do Tema 01 — System Design](./README.md)

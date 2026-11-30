# Aula 13 — Storage (parte 1)

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. A nota de dimensionamento, o checklist e as perguntas de revisão são complementos autorais.

## Da taxa de escrita ao crescimento do armazenamento

A Aula 10 estimou **5 escritas por segundo** para o sistema de ingressos. Para transformar essa taxa em crescimento do armazenamento, multiplique o número de escritas pelo tamanho médio gravado em cada uma e pela quantidade de cópias mantidas.

> **Crescimento por segundo = escritas/s × bytes gravados por escrita × fator de replicação**

O exemplo usa os **50 KB por requisição** como estimativa de bytes persistidos por escrita. Essa hipótese conecta os dados levantados nas aulas anteriores à projeção de storage. Em um sistema real, meça o tamanho efetivamente gravado, pois uma requisição pode persistir somente parte do payload ou gerar vários registros.

## Fator de replicação

O fator de replicação expressa o total de cópias mantidas para um dado. Um fator igual a 3 significa três cópias no total. Kafka é um exemplo de tecnologia em que as partições podem ser replicadas. A proteção obtida depende também de como as cópias são distribuídas. O volume bruto replicado cresce linearmente com o fator, por isso a escolha precisa considerar criticidade, resiliência e custo.

## Cálculo para a plataforma de ingressos

| Etapa | Conta | Resultado |
| --- | --- | --- |
| Crescimento com uma cópia | 5 escritas/s × 50 KB/escrita | 250 KB/s |
| Crescimento com três cópias | 250 KB/s × 3 | 750 KB/s |
| Conversão decimal | 750 KB/s ÷ 1.000 | **0,75 MB/s** |

O resultado estima o ritmo médio de crescimento bruto das três cópias, supondo que as escritas acrescentem dados e que eles permaneçam retidos. Se parte das escritas atualizar ou remover registros existentes, o crescimento líquido pode ser diferente.

## Projeções de um dia a cinco anos

A aula reaproveita **10⁵ segundos** como aproximação de um dia. Com 365 dias por ano, o fator anual fica em 10⁵ × 3,65 × 10² = 3,65 × 10⁷ segundos. Em cinco anos, o mesmo método chega a 1,825 × 10⁸ segundos, que pode ser simplificado para 1,8 × 10⁸ e arredondado para **2 × 10⁸** em uma conta mental.

| Horizonte | Cálculo a partir de 0,75 MB/s | Volume bruto replicado |
| --- | --- | --- |
| Um dia | 0,75 × 10⁵ MB | 75 GB |
| Um ano | 0,75 × 3,65 × 10⁷ MB | 27,375 TB |
| Cinco anos, antes do arredondamento final | 0,75 × 1,825 × 10⁸ MB | 136,875 TB |
| Cinco anos, com o atalho final | 0,75 × 2 × 10⁸ MB | **150 TB** |

As projeções usam unidades decimais e mantêm constantes a carga média, o tamanho gravado e a quantidade de cópias. O resultado de cinco anos acumula dois arredondamentos. O primeiro aproxima os segundos do dia. O segundo simplifica o fator de cinco anos. O atalho orienta decisões iniciais. Para orçamento ou compromisso contratual, refine o volume, o horizonte e a política de retenção.

> **Nota de dimensionamento autoral.** Os 5 RPS de escrita da Aula 10 foram estimados com o mesmo dia de 10⁵ segundos. Se trocar o atalho por 86.400 segundos, recalcule também os RPS a partir do volume diário para manter a base coerente. Antes de provisionar, considere índices, metadados, compressão, backups e folga operacional conforme o armazenamento escolhido.

## Checklist

*Complemento autoral.*

- [ ] Usei a taxa de escritas e explicitei o tamanho médio persistido?
- [ ] O fator de replicação indica quantas cópias existem no total?
- [ ] Mantive a mesma base de tempo ao converter taxas e projetar volumes?
- [ ] Declarei o horizonte, a retenção e os arredondamentos?

## Perguntas de revisão

*Complemento autoral.*

1. Qual é a diferença entre estimar bandwidth e estimar crescimento do armazenamento?
2. Como a taxa de crescimento mudaria se o fator de replicação passasse de três para duas cópias?
3. Quais premissas explicam a diferença entre 136,875 TB e 150 TB na projeção de cinco anos?

## Links relacionados

- [Aula 09 — Plano de capacidade](./aula-09-plano-de-capacidade.md)
- [Aula 10 — Calculando requests por segundo](./aula-10-calculando-requests-por-segundo.md)
- [Aula 12 — Bandwidth](./aula-12-bandwidth.md)
- [Índice do Tema 01 — System Design](./README.md)

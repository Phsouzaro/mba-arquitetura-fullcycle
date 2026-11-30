# Aula 12 — Bandwidth

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. A nota sobre escopo, o exemplo de pico, o checklist e as perguntas de revisão são complementos autorais.

## Da taxa de requisições à demanda de rede

Neste plano de capacidade, *bandwidth* é a taxa de transferência que a aplicação precisa sustentar no intervalo analisado. Para estimá-la, multiplique as requisições por segundo pelo tamanho médio dos dados por requisição.

> **Taxa de transferência = RPS × tamanho médio por requisição**

As unidades deixam explícito o resultado. Ao multiplicar requisições por segundo por kilobytes por requisição, a unidade de requisição se cancela e a conta termina em KB/s. Se o RPS ou o tamanho médio dobrar e o outro fator permanecer fixo, a taxa de transferência também dobra.

## Conta no sistema de ingressos

A Aula 10 estimou **50 requisições por segundo** usando o atalho de 10⁵ segundos por dia. A Aula 08 adotou **50 KB por requisição** como tamanho médio.

| Etapa | Cálculo | Resultado |
| --- | --- | --- |
| Calcular a taxa em KB/s | 50 req/s × 50 KB/req | 2.500 KB/s |
| Converter para MB/s | 2.500 ÷ 1.000 | **2,5 MB/s** |

A conversão usa unidades decimais, em que 1 MB equivale a 1.000 KB. Em notação científica, o valor numérico da conversão é (2,5 × 10³) ÷ 10³ = 2,5.

## Interpretação para dimensionamento

Os **2,5 MB/s** representam a taxa média estimada para o tráfego incluído na conta. Volume diário responde quanto foi transferido ao longo do dia. Armazenamento responde quanto dado permanece gravado. A taxa por segundo orienta a avaliação de links, dependências entre serviços e folga para períodos de maior demanda.

*Nota técnica autoral.* Antes de comparar a estimativa com um limite de rede, esclareça se os 50 KB representam a ida, a volta ou ambas. Para avaliar entrada e saída separadamente, calcule cada direção com seu próprio tamanho médio. Se o link for expresso em megabits por segundo, **2,5 MB/s correspondem a 20 Mb/s**. Cabeçalhos, retransmissões e chamadas internas podem acrescentar tráfego conforme o ponto de medição.

## Exemplo de pico

*Complemento autoral.*

Retomando o cenário hipotético da Aula 08, uma janela de abertura com cerca de **833 req/s** exigiria aproximadamente **42 MB/s** se o tamanho médio permanecesse em 50 KB. Se o pico tiver uma distribuição diferente de operações, como mais consultas ao mapa de assentos, revise também a estimativa de tamanho médio. A taxa média da janela ainda pode esconder picos mais curtos.

## Checklist

*Complemento autoral.*

- [ ] Defini o intervalo e o fluxo de tráfego abrangido pela conta?
- [ ] Multipliquei a taxa de requisições pelo tamanho médio no mesmo escopo?
- [ ] Conferi se os limites de rede usam bytes ou bits por segundo?
- [ ] Estimei a demanda média e a demanda na janela de pico?

## Perguntas de revisão

*Complemento autoral.*

1. Como as unidades se cancelam na fórmula da taxa de transferência?
2. Qual é o efeito de dobrar o tamanho médio com o mesmo RPS?
3. Quais informações faltam para transformar uma média em requisito de capacidade para a abertura das vendas?

## Links relacionados

- [Aula 08 — Dados importantes](./aula-08-dados-importantes.md)
- [Aula 09 — Plano de capacidade](./aula-09-plano-de-capacidade.md)
- [Aula 10 — Calculando requests por segundo](./aula-10-calculando-requests-por-segundo.md)
- [Aula 11 — Compras por segundo](./aula-11-compras-por-segundo.md)
- [Índice do Tema 01 — System Design](./README.md)

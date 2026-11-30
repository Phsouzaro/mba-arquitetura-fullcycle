# Aula 09 — Plano de capacidade

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. Os cálculos aplicados, o checklist e as perguntas de revisão são complementos autorais.

## Objetivo

Usar aproximações e notação científica para estimar requisições, taxa de transferência e armazenamento a partir das premissas da Aula 08.

## Por que calcular por aproximação

O plano inicial de capacidade precisa produzir ordens de grandeza que orientem decisões. Em uma entrevista ou discussão de arquitetura, arredondar valores de forma explícita ajuda a concluir o cálculo e verificar se a solução proposta atende à escala esperada. Refine a estimativa quando o arredondamento puder mudar a decisão, como na comparação com o limite de um serviço.

## Notação científica

Escreva o número como um coeficiente multiplicado por uma potência de dez. A forma normalizada mantém o coeficiente entre 1 e 10, excluindo 10. Assim, 7.000 = 7 × 10³ e 95.000 = 9,5 × 10⁴. A forma 95 × 10³ também representa 95.000 e pode facilitar contas com milhares.

| Número | Potência de dez |
| ---: | ---: |
| 1.000 | 10³ |
| 10.000 | 10⁴ |
| 100.000 | 10⁵ |
| 1.000.000 | 10⁶ |

Na multiplicação, multiplique os coeficientes e some os expoentes. Por exemplo, 10⁵ × 10³ = 10⁸. Na divisão, divida os coeficientes e subtraia os expoentes. Assim, 10⁵ ÷ 10³ = 10². Mantenha as unidades na expressão para verificar se o resultado é um total, uma taxa ou um volume.

## Conversões rápidas

Em unidades decimais, divida por 10³ para converter MB em GB ou GB em TB. Para passar de MB direto para TB, divida por 10⁶. Por exemplo, 55.000 MB ÷ 1.000 = 55 GB. As mesmas relações valem para taxas quando o intervalo permanece fixo. Para converter MB/s em Mb/s, multiplique por 8, pois um byte contém oito bits.

## Aplicação à venda de ingressos

*Complemento autoral. Os exemplos usam unidades decimais. As hipóteses de pico e retenção são ilustrativas.*

| Medida | Conta | Resultado |
| --- | --- | --- |
| Requisições por dia | 10⁶ usuários × 5 requisições por usuário | 5 × 10⁶ req/dia |
| Taxa média diária | (5 × 10⁶ req) ÷ (8,64 × 10⁴ s) | Cerca de 58 req/s |
| Tráfego diário | 5 × 10⁶ req × 5 × 10⁴ bytes por requisição | 2,5 × 10¹¹ bytes, ou 250 GB/dia |
| Pico na abertura | 10% das chamadas diárias em 600 s | Cerca de 833 req/s na janela |
| Taxa de transferência no pico | 833 req/s × 50 KB por requisição | Cerca de 42 MB/s ou 333 Mb/s |
| Retenção bruta | 5 × 10⁴ compras/dia × 2 × 10³ bytes por compra × 3,65 × 10² dias | Cerca de 36,5 GB em um ano |

Para a retenção, assumimos que 5% do milhão de usuários ativos compram, com uma compra por comprador e um registro de 2 KB por compra. O cálculo estima apenas o volume bruto desses registros, antes de índices, réplicas e backups. Se o número de compras diárias dobrar e as demais premissas permanecerem constantes, a estimativa sobe para 73 GB. O tráfego na rede tem outra base de cálculo, pois inclui dados em circulação.

Para uma conta mental mais rápida, arredondar o dia para 10⁵ segundos implica cerca de 50 req/s, aproximadamente 14% abaixo dos 58 req/s calculados com 86.400 segundos. Ambas as contas dão a escala média. A concentração de tráfego na abertura altera muito mais o dimensionamento, e a média da janela ainda pode esconder picos mais curtos.

## Checklist

*Complemento autoral.*

- [ ] Explicitei o intervalo, as premissas e o arredondamento?
- [ ] Somei expoentes na multiplicação e subtraí na divisão?
- [ ] Conferi as unidades, especialmente bytes e bits?
- [ ] Calculei média e pico para janelas distintas?
- [ ] Separei tráfego de rede, dados persistidos e retenção?

## Perguntas de revisão

*Complemento autoral.*

1. Como escrever 95.000 em notação científica normalizada?
2. Em que situação vale usar 86.400 segundos no lugar de 10⁵?
3. Como a taxa de transferência muda se o mesmo tráfego chegar em metade do tempo?
4. Que premissas precisam ser revistas para projetar o armazenamento em dois anos?

## Links relacionados

- [Aula 04 — Os seis elementos](./aula-04-os-seis-elementos.md)
- [Aula 08 — Dados importantes](./aula-08-dados-importantes.md)
- [Índice do Tema 01 — System Design](./README.md)

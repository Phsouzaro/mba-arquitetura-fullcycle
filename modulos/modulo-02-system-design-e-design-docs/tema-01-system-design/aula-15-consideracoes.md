# Aula 15 — Considerações

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. A comparação numérica, o checklist e as perguntas de revisão são complementos autorais.

## Aproximação como método

No início do System Design, uma estimativa precisa ser suficiente para orientar a decisão em discussão. Aproximar a duração do dia ou arredondar a projeção de retenção pode acelerar o cálculo de requisições por segundo, tráfego de rede e armazenamento. Para avaliar a estimativa, confira se as premissas são plausíveis, se as unidades se cancelam corretamente e se o resultado preserva a ordem de grandeza relevante.

## Raciocínios diferentes podem ser válidos

Duas estimativas podem chegar a números diferentes porque adotam hipóteses distintas sobre o mesmo cenário. Compare o escopo e as premissas antes de comparar o resultado. Se as duas contas forem coerentes, pergunte se a diferença muda a decisão arquitetural. Quando o resultado estiver perto de um limite de capacidade ou de custo, refine as hipóteses que mais influenciam a escolha.

## Premissas didáticas e extrapolação controlada

Os 50 KB do cenário de ingressos são uma premissa didática. Para estimar a rede, o tamanho relevante é o volume médio transferido por requisição no fluxo medido. Para estimar storage, importa o volume efetivamente persistido por escrita. Usar 50 KB nas duas contas simplifica o exercício. Em produção, cada valor precisa ser observado ou estimado separadamente.

Quando faltarem medições, registre o que foi assumido, o intervalo ao qual a hipótese se aplica e como ela poderá ser verificada. Extrapolar uma taxa para o ano pressupõe um padrão de carga e uma política de retenção. Torne essas condições visíveis para que a projeção possa apoiar uma discussão de custo e risco com o grau de confiança adequado.

## Como reutilizar as contas no mundo real

1. Defina o fluxo a dimensionar e o intervalo de interesse.
2. Substitua as premissas didáticas pelas medições disponíveis ou por hipóteses explícitas.
3. Recalcule o RPS, o tráfego ou o storage com as mesmas relações, usando unidades coerentes.
4. Compare os resultados com os limites relevantes e refine as premissas que podem mudar a decisão.

O domínio, os picos de tráfego, o payload, a retenção e a criticidade dos dados podem levar a outros valores e estratégias. Manter o esquema de cálculo permite atualizar a estimativa quando essas condições mudarem.

## Exemplo aplicado ao armazenamento de ingressos

*Complemento autoral.*

Para isolar o efeito do tamanho persistido, mantenha **5 escritas/s**, **três cópias** e o atalho de **10⁵ segundos por dia**. Suponha que cada escrita persista um registro de compra e compare 50 KB com 20 KB por registro.

| Tamanho persistido por escrita | Crescimento bruto replicado | Projeção diária |
| --- | --- | --- |
| 50 KB | 5 × 50 KB × 3 = 750 KB/s | 75 GB/dia |
| 20 KB | 5 × 20 KB × 3 = 300 KB/s | 30 GB/dia |

Com as demais premissas fixas, reduzir o tamanho persistido para 40% do valor anterior produz 40% do crescimento estimado. Para aplicar o exemplo em produção, confirme a taxa de escritas do fluxo, quantos registros são gravados por compra e quais dados permanecem retidos.

## Checklist

*Complemento autoral.*

- [ ] Identifiquei quais entradas são medições e quais são hipóteses?
- [ ] Registrei o escopo, as unidades e o horizonte da projeção?
- [ ] Mantive constantes as demais premissas ao comparar a mudança de um insumo?
- [ ] Sei quais entradas precisam ser refinadas antes de decidir?

## Perguntas de revisão

*Complemento autoral.*

1. Quando dois resultados diferentes podem sustentar a mesma decisão de capacidade?
2. Que medições substituiriam os 50 KB nas contas de rede e armazenamento?
3. Quais premissas precisam valer para extrapolar o crescimento diário para um ano?

## Links relacionados

- [Aula 09 — Plano de capacidade](./aula-09-plano-de-capacidade.md)
- [Aula 10 — Calculando requests por segundo](./aula-10-calculando-requests-por-segundo.md)
- [Aula 12 — Bandwidth](./aula-12-bandwidth.md)
- [Aula 14 — Storage (parte 2)](./aula-14-storage-parte-2.md)
- [Índice do Tema 01 — System Design](./README.md)

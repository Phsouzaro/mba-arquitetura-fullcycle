# Aula 11 — Compras por segundo

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. O exemplo de pico, o checklist e as perguntas de revisão são complementos autorais.

## Da conversão ao volume diário

A Aula 10 estimou a taxa de requisições da plataforma de ingressos. Agora o recorte é a compra concluída, que gera transações de checkout, confirmação, atualizações de estado e interações com o provedor de pagamento.

Com **10⁶ usuários ativos por dia** e **5% de conversão**, a estimativa é de **50.000 compradores por dia**. Assumindo uma compra concluída por comprador, são **50.000 compras por dia**, ou **5 × 10⁴**. Se um comprador puder concluir vários pedidos, multiplique a quantidade de compradores pela média de compras por comprador. Uma compra também pode incluir vários ingressos.

## De compras por dia a compras por segundo

Use o mesmo atalho da Aula 10, **1 dia ≈ 10⁵ segundos**. Divida o volume diário pelo número aproximado de segundos por dia. As unidades de dia se cancelam.

| Etapa | Cálculo | Resultado |
| --- | --- | --- |
| Compradores por dia | 5% × 10⁶ | 5 × 10⁴ compradores/dia |
| Compras por dia | 5 × 10⁴ compradores/dia × 1 compra por comprador | 5 × 10⁴ compras/dia |
| Compras por segundo | (5 × 10⁴) ÷ 10⁵ = 5 × 10⁻¹ | **0,5 compra/s** |

Na divisão de potências de base dez, subtraia os expoentes. Como 4 − 5 = −1 e 10⁻¹ = 0,1, o resultado é 5 × 0,1 = 0,5.

## Como interpretar a taxa

**0,5 compra/s** equivale, em média, a **uma compra a cada dois segundos**. A taxa resume o volume ao longo do dia. A chegada das compras pode ser irregular e concentrar-se na abertura das vendas.

A média de compras concluídas é um ponto de partida para dimensionar o fluxo transacional. Estime separadamente as tentativas de checkout, as chamadas ao provedor de pagamento e as gravações necessárias por compra. Uma tentativa pode falhar, e uma compra concluída pode gerar várias chamadas e atualizações. Mesmo com uma taxa média baixa, o sistema precisa preservar a disponibilidade do estoque e a consistência entre pedido, pagamento e confirmação.

## Exemplo de pico na abertura de vendas

*Complemento autoral. A distribuição de compras é hipotética.*

Se 10% das 50.000 compras diárias forem concluídas nos primeiros dez minutos, a janela terá 5.000 compras em 600 segundos, ou cerca de **8,3 compras por segundo**. Use essa taxa como ponto de partida para investigar janelas mais curtas e estimar quantas tentativas de pagamento e alterações de estoque ocorrem no mesmo intervalo.

## Checklist

*Complemento autoral.*

- [ ] A taxa de conversão usa o mesmo público definido na estimativa de usuários ativos?
- [ ] A quantidade média de compras por comprador está explícita?
- [ ] A conta separa compras concluídas, ingressos vendidos e tentativas de pagamento?
- [ ] O plano considera a média diária e a concentração de compras no pico?

## Perguntas de revisão

*Complemento autoral.*

1. Qual premissa transforma 50.000 compradores em 50.000 compras?
2. Por que 0,5 compra/s equivale, em média, a uma compra a cada dois segundos?
3. Que dados faltam para dimensionar o provedor de pagamento durante a abertura de vendas?

## Links relacionados

- [Aula 08 — Dados importantes](./aula-08-dados-importantes.md)
- [Aula 09 — Plano de capacidade](./aula-09-plano-de-capacidade.md)
- [Aula 10 — Calculando requests por segundo](./aula-10-calculando-requests-por-segundo.md)
- [Índice do Tema 01 — System Design](./README.md)

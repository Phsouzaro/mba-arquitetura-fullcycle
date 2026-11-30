# Aula 10 — Calculando requests por segundo

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. A comparação com os valores exatos, o checklist e as perguntas de revisão são complementos autorais.

## Objetivo

Estimar a taxa média de requisições por segundo (RPS) da plataforma de ingressos e separar a carga global de leitura da carga de escrita.

## Do volume diário ao RPS

A Aula 08 parte de 1 milhão de usuários ativos por dia e 5 requisições por usuário. Multiplicar essas premissas dá **5 milhões de requisições por dia**. Para converter esse volume em taxa, divida pelo número de segundos do mesmo dia.

Um dia tem 86.400 segundos. Para uma conta mental inicial, use **1 dia ≈ 10⁵ segundos**. O denominador arredondado simplifica a divisão e preserva a ordem de grandeza.

| Etapa | Conta | Resultado |
| --- | --- | --- |
| Volume diário | 10⁶ usuários/dia × 5 req/usuário | 5 × 10⁶ req/dia |
| Taxa média aproximada | (5 × 10⁶ req/dia) ÷ (10⁵ s/dia) | 5 × 10¹ req/s, ou **50 RPS** |

A notação científica aplica aqui a regra da Aula 09. Dividir potências de base 10 equivale a subtrair os expoentes. Assim, 10⁶ ÷ 10⁵ = 10¹. As unidades também ajudam a conferir o cálculo. Ao dividir requisições por dia por segundos por dia, o dia se cancela e sobra requisições por segundo.

## Separando leituras e escritas

A razão de **9 leituras para 1 escrita** equivale a 10 partes. Uma delas representa escritas, ou 10% do total. As outras nove representam leituras, ou 90%.

- **Escritas:** 50 ÷ 10 = **5 RPS**.
- **Leituras:** 50 − 5 = **45 RPS**. O mesmo resultado vem de 50 × 90%.

O perfil global é predominantemente de leitura (*read-heavy*). Separar as duas taxas ajuda a identificar a carga que altera estado. Trata-se de uma classificação de requisições no escopo estimado. Uma chamada pode gerar várias operações internas, e o checkout pode ter uma proporção de escritas maior do que a média global.

## Sequência prática

1. Calcule as requisições por dia a partir do público ativo e da média de chamadas por usuário.
2. Escolha o denominador e registre o arredondamento de segundos por dia.
3. Divida o volume pela duração para obter o RPS total.
4. Aplique a fração de escritas e subtraia do total para obter as leituras.
5. Valide se as parcelas somam o total e se todas as taxas estão na mesma unidade.

A mesma sequência ajuda a estimar compras por segundo quando houver um volume diário de compras. Para estimar a taxa de transferência, multiplique o RPS pelo tamanho médio dos dados por chamada no escopo analisado.

## Conferência da aproximação

*Complemento autoral.*

Com 86.400 segundos, a média fica em **57,87 RPS**, sendo cerca de **52,08 RPS de leitura** e **5,79 RPS de escrita**. Usar 10⁵ segundos coloca a estimativa cerca de 13,6% abaixo desse resultado. Esse desvio pode importar quando o número estiver próximo do limite de uma dependência. Para a abertura de vendas, estime o volume e a duração da janela de pico separadamente.

## Checklist

*Complemento autoral.*

- [ ] Multipliquei usuários por requisições por usuário antes de dividir pelo tempo?
- [ ] Distingo a média diária da taxa na janela de pico?
- [ ] Converto a razão 9:1 em 90% de leituras e 10% de escritas?
- [ ] As duas parcelas somam o RPS total?

## Perguntas de revisão

*Complemento autoral.*

1. Por que usar 10⁵ segundos resulta em uma taxa menor que a calculada com 86.400 segundos?
2. Como obter a taxa de escrita se o sistema tiver 120 RPS e mantiver a proporção de 9 para 1?
3. Por que a proporção global de leituras e escritas pode diferir da observada no checkout?

## Links relacionados

- [Aula 08 — Dados importantes](./aula-08-dados-importantes.md)
- [Aula 09 — Plano de capacidade](./aula-09-plano-de-capacidade.md)
- [Índice do Tema 01 — System Design](./README.md)

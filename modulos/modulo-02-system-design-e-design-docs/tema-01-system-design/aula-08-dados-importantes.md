# Aula 08 — Dados importantes

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. Os cálculos, o cenário de pico, o checklist e as perguntas de revisão são complementos autorais.

## Objetivo

Transformar os requisitos da plataforma de ingressos em premissas quantitativas para iniciar o plano de capacidade.

## Dos requisitos aos números

O plano de capacidade começa pelos fluxos de uso. Buscar um evento, consultar lugares e concluir uma compra geram cargas diferentes. Estimar quantas pessoas usam cada fluxo, quantas chamadas fazem e quanto dado trafega ajuda a avaliar capacidade computacional, rede, armazenamento e dependências externas antes de escolher tecnologias.

| Dado | Premissa da aula | O que ajuda a estimar |
| --- | --- | --- |
| Usuários ativos por dia (DAU) | 1 milhão | A ordem de grandeza do público que gera carga no dia. Conte usuários distintos segundo uma definição explícita de atividade. |
| Requisições por usuário ativo | 5 por dia | O volume diário de chamadas. Uma visita à página inicial e uma navegação completa podem gerar quantidades diferentes de requisições. |
| Tamanho médio por requisição | 50 KB | O volume de dados das interações recorrentes entre cliente e backend. Ao medir, defina se o valor inclui a ida, a volta ou ambas, e trate o carregamento inicial da SPA no escopo correspondente. |
| Taxa de conversão | 5% | A parcela do público que realiza uma compra. Use o mesmo denominador adotado para a estimativa ou calcule a partir do público efetivamente medido. |
| Razão entre leituras e escritas | 9 para 1 | A distribuição aproximada da carga entre consultas e operações que alteram estado. |

Conversão em compradores serve de base para estimar a carga transacional de pagamento, persistência e estoque. Para converter compradores em compras, é preciso saber quantos pedidos cada comprador faz. Para estimar ingressos vendidos ou chamadas ao gateway de pagamento, também entram quantidades por pedido, tentativas e outras interações da integração.

## Perfil de leitura e escrita

Um sistema *read-heavy* concentra a carga em consultas. O exemplo da Netflix ilustra um produto em que o consumo de conteúdo predomina sobre alterações feitas por usuários. Um sistema de logs ilustra um fluxo *write-heavy*, em que registrar eventos gera a carga principal.

Na plataforma de ingressos, a razão global de 9 para 1 pode refletir as consultas ao catálogo, ao mapa de assentos e à disponibilidade. O checkout pode concentrar mais escritas por causa de reservas, pedidos e alterações de estado. Use a proporção global para iniciar o plano e refine por componente quando a decisão depender daquele recorte. Uma requisição externa pode gerar várias operações internas de leitura ou escrita.

## Primeiras estimativas

*Complemento autoral. Os cálculos usam as premissas da aula e unidades decimais.*

| Medida | Cálculo | Resultado aproximado |
| --- | --- | --- |
| Requisições por dia | 1.000.000 × 5 | 5 milhões |
| Requisições por segundo na média diária | 5.000.000 ÷ 86.400 | 58 req/s |
| Volume diário de tráfego no escopo medido | 5.000.000 × 50 KB | 250 GB/dia |
| Taxa média de transferência | 250 GB ÷ 86.400 s | 2,9 MB/s ou 23 Mb/s |
| Compradores por dia, se a conversão usar o DAU | 1.000.000 × 5% | 50 mil |
| Chamadas classificadas por tipo, se a razão valer para as chamadas externas | 5.000.000 × 90% e × 10% | 4,5 milhões de leituras e 500 mil escritas por dia |

O volume de tráfego mede dados em circulação e tem escopo diferente do volume persistido. Para estimar disco, levante tamanhos de registros, quantidade de gravações e retenção. Avalie a capacidade do gateway com a taxa de tentativas de pagamento na janela crítica e os limites da integração.

## Picos na abertura das vendas

A média diária distribui o tráfego uniformemente pelo dia. A abertura de vendas de um evento concorrido pode concentrar várias consultas e compras na mesma janela. Estime a fração da demanda na janela e a duração dela, ou use um multiplicador de pico com uma premissa explícita. Separe o comportamento de navegação do comportamento transacional sempre que houver dados.

*Complemento autoral.* Se 10% das chamadas diárias ocorrerem em dez minutos, serão 500 mil requisições em 600 segundos, cerca de **833 req/s** na janela. Mantendo a hipótese de 50 KB por chamada, isso equivale a cerca de **42 MB/s** no escopo medido. Picos ainda mais curtos podem superar essa média. Use o recorte para orientar testes de carga e verifique separadamente a pressão sobre catálogo, estoque, checkout e pagamento.

## Checklist

*Complemento autoral.*

- [ ] Defini quem conta como usuário ativo e quais chamadas entram na média?
- [ ] Registrei o escopo do tamanho médio e a direção do tráfego?
- [ ] Separei compradores, pedidos, ingressos e tentativas de pagamento?
- [ ] Distingo operações da API de leituras e escritas no banco?
- [ ] Estimei média e pico, com recortes pelos fluxos críticos?

## Perguntas de revisão

*Complemento autoral.*

1. Por que o DAU precisa ser combinado com requisições por usuário?
2. O que mais é necessário para converter a taxa de conversão em carga no gateway?
3. Como um sistema predominantemente de leitura pode ter um checkout com carga significativa de escrita?
4. Como a duração da janela de abertura muda a estimativa de capacidade?

## Links relacionados

- [Aula 04 — Os seis elementos](./aula-04-os-seis-elementos.md)
- [Aula 06 — Mão na massa com requisitos funcionais](./aula-06-mao-na-massa-com-requisitos-funcionais.md)
- [Aula 07 — Requisitos não funcionais e teorema CAP](./aula-07-requisitos-nao-funcionais-e-teorema-cap.md)
- [Índice do Tema 01 — System Design](./README.md)

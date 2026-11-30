# Aula 04 — Os seis elementos

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. O estudo de caso, o checklist e as perguntas de revisão são complementos autorais.

## Objetivo

Entender como requisitos, capacidade, dados, APIs, arquitetura e exploração se encadeiam em um processo repetível de System Design.

## 1. Requisitos

Comece pelas perguntas que esclarecem por que o sistema existe, o que precisa entregar e quais condições orientam o desenho. Em uma entrevista ou demanda interna, o enunciado inicial costuma deixar decisões em aberto. Na venda de ingressos, saber se os lugares são numerados, se uma compra pode incluir várias unidades e se existe um prazo de reserva muda o problema que a arquitetura precisa resolver.

## 2. Plano de capacidade

Transforme a demanda esperada em ordens de grandeza. Estime visitas, compras e requisições por dia, converta volumes em taxas médias e examine os picos. Diferencie requisições por segundo, volume de dados transferidos por segundo e espaço de armazenamento acumulado. Cada medida informa decisões diferentes sobre aplicação, banco e topologia de implantação.

Registre premissas e arredonde quando a precisão extra pouco afetar a escolha. Um pico concentrado na abertura das vendas pode pesar mais para o dimensionamento do que a média diária.

## 3. Modelagem de dados

Identifique as entidades, relações e regras que mais influenciam a solução. Em ingressos, evento, lote, cliente e compra formam um recorte inicial. A quantidade comprada liga o pedido à disponibilidade do lote e torna relevante decidir onde essa disponibilidade será validada e atualizada.

O modelo ajuda a comparar armazenamento relacional, chave-valor, grafo e documento segundo os acessos esperados, as relações e as garantias exigidas. O esquema detalhado pode ser refinado depois que as decisões centrais estiverem claras.

## 4. Modelagem de API

Explicite as ações que o sistema oferece e os dados que cada ação precisa receber. A compra de ingressos revela um contrato mínimo com dados ou identificação do cliente, o ingresso ou lote escolhido e a quantidade. Um contrato também ajuda a discutir os resultados esperados quando a compra é aceita ou quando a quantidade pedida está indisponível.

Esse recorte torna as capacidades do sistema visíveis para os envolvidos. Priorize as operações que representam o núcleo do negócio e que afetam o restante do desenho.

## 5. Desenho de arquitetura

Represente componentes, integrações, fluxos de comunicação e infraestrutura a partir das decisões anteriores. O desenho pode mostrar onde o tráfego entra, onde o estoque é controlado, como ocorre a integração com pagamentos e quais serviços de nuvem sustentam a solução. A relação entre cada bloco e os requisitos torna o diagrama verificável. O desenho é um dos seis elementos do processo.

## 6. Exploração

Questione a proposta durante ou depois do desenho. Se ela inclui Kafka ou Redis, identifique a necessidade concreta que justifica cada escolha. Pergunte quais alternativas atendem à mesma necessidade, em que condições Memcached poderia atender a uma leitura em cache e o que mudaria em custo, operação ou comportamento.

A exploração testa a consistência das escolhas antes de a equipe assumir compromissos. Uma pergunta pode revelar uma premissa sem evidência e levar o grupo a voltar à capacidade, aos requisitos ou à modelagem.

## Encadeamento dos seis elementos

Entender o problema define o que estimar. A escala e as regras de negócio orientam a modelagem de dados e os contratos das operações principais. Com esses elementos, a equipe desenha a arquitetura e confronta as escolhas com alternativas. O mesmo domínio de venda de ingressos pode ser retomado em análises posteriores com estimativas e decisões mais detalhadas.

## Exemplo aplicado à venda de ingressos

*Complemento autoral. Os números são hipóteses de trabalho.*

| Elemento | Aplicação |
| --- | --- |
| Requisitos | Permitir comprar mais de um ingresso de um lote e impedir que o total reservado ultrapasse o estoque. Esclarecer com o negócio quando uma reserva expira e o que fazer se o pagamento demorar. |
| Capacidade | Se 60 mil consultas ocorrerem em cinco minutos, a média da janela será de 200 consultas por segundo. Essa taxa pode esconder picos menores e mais intensos. Estime tentativas de compra separadamente, pois elas pressionam a atualização do estoque. |
| Dados | Relacione evento, lote, pedido e quantidade. Valide e atualize o saldo do lote atomicamente ao criar a reserva, para que compras simultâneas respeitem o estoque. |
| API | Modele uma operação de compra que receba identificação do cliente, lote e quantidade. Especifique como o cliente recebe o identificador do pedido e como a API informa saldo insuficiente. |
| Arquitetura | Separe a consulta de disponibilidade do fluxo que reserva estoque. Mostre onde o pedido fica persistido e como a confirmação do provedor de pagamento se relaciona com a reserva. |
| Exploração | Avalie se o cache deve atender apenas consultas e se a informação exibida pode atrasar. Compare fila e log de eventos para notificações conforme a quantidade de consumidores e a necessidade de releitura do histórico. |

Se o negócio exigir que a disponibilidade exibida reflita imediatamente cada reserva, revisite a hipótese de cache. Essa revisão conecta uma restrição de produto à decisão técnica e permite identificar quais testes devem orientar a escolha.

## Checklist

*Complemento autoral.*

- [ ] As perguntas esclareceram o problema e as restrições que mudam a solução?
- [ ] As estimativas distinguem média, pico, tráfego e armazenamento?
- [ ] As entidades e relações centrais preservam as regras do negócio?
- [ ] As operações principais têm entradas e resultados definidos?
- [ ] Os componentes do desenho correspondem às necessidades identificadas?
- [ ] As escolhas têm alternativas comparáveis e premissas que podem ser verificadas?

## Perguntas de revisão

*Complemento autoral.*

1. Que perguntas sobre a venda de ingressos precisam ser respondidas antes de desenhar?
2. Por que a média diária pode subestimar a carga de lançamento?
3. Como a regra de estoque influencia o modelo de dados e o contrato de compra?
4. Que evidências justificariam introduzir Kafka ou um cache na proposta?
5. Quando uma descoberta na exploração exige voltar a uma etapa anterior?

## Links relacionados

- [Aula 01 — Entendendo os principais conceitos](./aula-01-entendendo-os-principais-conceitos.md)
- [Aula 02 — System Design nas big techs](./aula-02-system-design-nas-big-techs.md)
- [Aula 03 — System Design no mundo real](./aula-03-system-design-no-mundo-real.md)
- [Índice do Tema 01 — System Design](./README.md)
- [Índice do Módulo 02](../README.md)

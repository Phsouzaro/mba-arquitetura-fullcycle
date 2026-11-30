# Aula 07 — Requisitos não funcionais e teorema CAP

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. A nota técnica, o cenário aplicado, o checklist e as perguntas de revisão são complementos autorais.

## Atributos de qualidade e escalabilidade

Requisitos não funcionais definem as condições em que o sistema precisa entregar seus fluxos. Na venda de ingressos, baixa latência, alta disponibilidade, escalabilidade e consistência dos dados pressionam a arquitetura. Uma consulta rápida ao catálogo e uma confirmação de compra podem exigir garantias diferentes.

Escalabilidade é a capacidade de sustentar o crescimento da carga, por exemplo, ampliando recursos ou distribuindo processamento. Na abertura das vendas de um evento concorrido, isso ajuda a atender mais usuários. Aumentar o número de instâncias, por si só, deixa em aberto a regra de como coordenar compras simultâneas do mesmo assento.

## Teorema CAP

No modelo formal, o teorema estabelece que, diante de uma partição de rede, um serviço distribuído não pode garantir simultaneamente consistência forte e disponibilidade. Uma partição pode separar nós ainda ativos que deixam de conseguir trocar mensagens entre si. [Gilbert e Lynch, 2002](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer6.pdf)

| Propriedade | Significado no modelo |
| --- | --- |
| Consistência (C) | As operações se comportam como se houvesse uma única cópia dos dados e respeitam a ordem temporal observável. Essa garantia é chamada de linearizabilidade. |
| Disponibilidade (A) | Toda requisição recebida por um nó que continua funcionando termina com uma resposta válida da operação. |
| Tolerância a partições (P) | O modelo admite perda de comunicação entre nós, inclusive por tempo indeterminado. |

Durante a partição, um nó isolado pode precisar esperar para preservar a mesma visão dos dados que os demais. Se continuar respondendo sem essa coordenação, pode devolver um valor anterior ou aceitar uma escrita que conflite com outra. A escolha pode variar por operação. Disponibilidade no CAP também difere de uma meta operacional de uptime ou de tempo de resposta.

## Caixa eletrônico, saldo e extrato

Duas retiradas concorrentes podem disputar o mesmo saldo. Quando o saldo só permite uma delas, a autorização precisa preservar a regra de negócio. Se a autoridade sobre o saldo estiver inacessível durante uma partição, pode ser necessário adiar ou suspender novas autorizações naquele ponto.

> **Nota técnica autoral.** Uma recusa por saldo insuficiente é uma resposta válida da operação. A perda de disponibilidade no CAP aparece quando a falha de comunicação impede o sistema de concluir a autorização com a garantia exigida. Concorrência entre saques, por si só, também pode ocorrer com a rede funcionando normalmente.

Já uma tela de saldo ou extrato pode consultar uma projeção mantida em outra base. Se a atualização ainda estiver sendo propagada, a tela pode mostrar o valor anterior por algum tempo. O fluxo que autoriza um débito continua sujeito às regras de integridade do saldo.

## Consistência eventual e reconciliação em hotéis

Com consistência eventual, réplicas podem divergir temporariamente. Se cessarem as novas atualizações e a sincronização puder prosseguir, elas convergem segundo as regras do sistema. Essa propriedade, por si só, não estabelece um prazo máximo para a convergência.

Em reservas de hotel, parceiros podem trabalhar com bases próprias que sincronizam depois. Se dois parceiros puderem aceitar reservas usando visões independentes da disponibilidade, ambos podem aceitar pedidos para o mesmo quarto. A reconciliação identifica o conflito. A resolução também exige uma política de negócio, como realocação, compensação ou cupom.

## Aplicação à venda de ingressos

A regra de negócio da Aula 06 exige que o mesmo assento seja vendido uma única vez. Ao mesmo tempo, o produto precisa atender aos picos de venda. A equipe deve decidir com o negócio quais operações podem responder com dados defasados, quais precisam aguardar coordenação e o que comunicar ao comprador quando uma confirmação estiver indisponível. Aceitar duas confirmações definitivas e reconciliá-las depois exigiria mudar a regra de negócio e definir como compensar os clientes afetados.

### Cenário aplicado

*Complemento autoral.*

Durante uma partição, o catálogo e o mapa podem continuar mostrando a última disponibilidade conhecida, desde que o negócio aceite a defasagem e a interface indique que o assento ainda será confirmado. O fluxo de compra só confirma a venda se conseguir validar e comprometer o assento na fonte responsável pelo estoque. Se essa verificação estiver indisponível, a compra fica sem confirmação. Assim, a equipe define o comportamento de cada fluxo e torna explícito o impacto para o cliente.

## Checklist

*Complemento autoral.*

- [ ] Identifiquei quais operações toleram leituras defasadas e em que condições?
- [ ] Registrei as regras de negócio que precisam valer durante uma partição?
- [ ] Defini o que cada fluxo faz quando perde comunicação com a fonte de dados?
- [ ] Separei metas de latência, capacidade e uptime das garantias do CAP?
- [ ] Validei com o negócio como comunicar falhas e resolver conflitos permitidos?

## Perguntas de revisão

*Complemento autoral.*

1. Por que aumentar a capacidade de processamento não coordena vendas concorrentes?
2. Em que situação o CAP exige abrir mão de uma garantia?
3. Qual é a diferença entre recusar um saque por saldo insuficiente e deixar de concluir sua autorização durante uma partição?
4. Como a reconciliação de reservas de hotel pode exigir uma decisão comercial?
5. Que garantias você daria ao mapa de assentos e à confirmação de compra?

## Links relacionados

- [Aula 06 — Mão na massa com requisitos funcionais](./aula-06-mao-na-massa-com-requisitos-funcionais.md)
- [Índice do Tema 01 — System Design](./README.md)
- [Gilbert e Lynch — artigo original sobre o teorema CAP](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer6.pdf)

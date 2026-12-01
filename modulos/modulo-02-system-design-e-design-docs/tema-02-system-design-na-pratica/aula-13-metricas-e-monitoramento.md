# Aula 13 — Métricas e Monitoramento

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Definir sinais operacionais que permitam identificar degradação da venda, entrega e experiência do usuário antes que o impacto se amplifique.

## 1. Monitoramento como parte do design

A arquitetura precisa ser administrável. Selecionar métricas a partir dos riscos do negócio, e não apenas da facilidade de instrumentação.

## 2. Throughput de orders

Medir compras processadas por segundo permite observar variações rápidas de demanda e capacidade. Quedas inesperadas podem indicar saturação ou falhas. A resolução e a janela de agregação devem ser adequadas ao volume e à ação operacional.

## 3. Gateways de pagamento

Medir latência e disponibilidade por provedor permite identificar degradação e avaliar contingência. Uma resposta lenta ou indisponível pode reduzir receita mesmo com o checkout acessível.

## 4. Aprovações versus rejeições

A proporção de resultados de pagamento ajuda a detectar anomalias de conversão, fraude, risco e integração. Disponibilidade técnica não equivale a sucesso comercial.

## 5. Compras versus e-mails

Comparar compras confirmadas e notificações enviadas permite identificar atrasos no pós-compra. O processamento assíncrono não elimina a necessidade de acompanhar a entrega.

## 6. Latência de GetTicket

A consulta precisa atender o usuário no momento de utilização do ingresso. Latência elevada pode prejudicar a entrada em eventos. Monitorar a saúde do caminho de leitura e da projeção.

## 7. Estoque de IDs

A pré-geração cria uma dependência de reposição. Monitorar a quantidade de IDs efetivamente disponíveis permite agir antes do esgotamento.

## 8. Brainstorming entre negócio e técnico

Identificar sinais cuja alteração exige ação concreta. Relacionar cada métrica a impacto, responsável e resposta operacional. Evitar indicadores decorativos.

## 9. Operação profissional

Throughput, aprovação, entrega, latência de consulta e estoque compõem uma visão integrada da saúde do sistema.

## Aprofundamentos autorais

Os exemplos seguintes são propostas de instrumentação, não metas oficiais ou medições reais.

### Mapa de sinais

```mermaid
flowchart LR
    C[Checkout] --> M[Painel operacional]
    P[Payment ACL] --> M
    E[Email Service] --> M
    G[GetTicket] --> M
    S[Sequencing] --> M
    M --> A[Alertas e runbooks]
    A --> T[Equipe técnica e negócio]
```

| Métrica | Tipo | Ação possível |
| --- | --- | --- |
| orders_confirmed_total | Counter | Investigar queda frente à demanda |
| payment_attempts_total | Counter por provedor e resultado | Investigar rejeições e erros |
| payment_duration_seconds | Histogram | Investigar latência por provedor |
| email_pending | Gauge | Investigar backlog e consumidor |
| email_oldest_pending_seconds | Gauge | Investigar atraso de entrega |
| get_ticket_duration_seconds | Histogram | Investigar leitura e dependências |
| ticket_ids_available | Gauge | Acionar reposição e contingência |

### Throughput e conversão

Throughput de confirmação = incremento de compras confirmadas / duração da janela em segundos. Distinguir tráfego recebido, tentativas de compra e compras confirmadas. Uma queda de throughput pode decorrer de menor demanda, não necessariamente de falha.

Taxa de aprovação entre resultados definitivos = aprovados / (aprovados + rejeitados). Monitorar separadamente erros técnicos, timeouts e resultados desconhecidos. Distinguir tentativas por gateway de compras únicas para não distorcer conversão por retries. Não calcular razão quando o denominador for zero.

### Latência e disponibilidade

p95 representa o limite abaixo do qual aproximadamente 95% das observações se encontram. Monitorar p50, p95 e p99 conforme volume e objetivo; médias podem ocultar caudas. Não somar percentis de componentes para obter percentil ponta a ponta.

Definir disponibilidade técnica por operações elegíveis bem-sucedidas, distinguindo recusas legítimas de falhas técnicas. A troca de gateway deve preservar a segurança contra cobrança duplicada discutida na Aula 06; timeout não prova ausência de cobrança.

### Backlog de e-mail

Compras menos e-mails enviados em uma janela é um sinal aproximado, não uma contagem exata de backlog: atrasos entre janelas, retries, duplicatas e múltiplas notificações podem distorcer a diferença. Medir mensagens pendentes únicas e idade da mais antiga, além de falhas, DLQ e tempo até envio. Distinguir aceitação pelo provedor de entrega efetiva ao destinatário.

Exemplo: entrada de 100 notificações/s, processamento de 80/s, crescimento de 20/s. Em cinco minutos, o backlog cresce 6.000 mensagens, assumindo taxas constantes e ausência de outras saídas.

### Autonomia do estoque

Autonomia em segundos = IDs disponíveis / consumo de IDs por segundo, assumindo ausência de reposição. Com 18.400 IDs e consumo de 124/s, autonomia aproximada de 148 segundos. A taxa de consumo pode diferir da taxa de compras confirmadas por reservas e falhas.

Com 100 tickets/s, reposição a cada cinco minutos e margem de 30%, estoque ilustrativo de 39.000 tickets. Alertar considerando tempo de detecção, recuperação e reposição, não apenas um limite fixo.

### SLI, SLO e alertas

SLI é o indicador medido; SLO é o objetivo de serviço; SLA é um compromisso acordado, frequentemente contratual. Exemplo ilustrativo: 95% das consultas elegíveis de GetTicket em até 250 ms durante uma janela definida. A meta precisa ser validada com negócio e capacidade.

Alertas devem possuir janela, limiar, responsável e runbook. Considerar volume mínimo, sazonalidade e impacto. Monitorar também ausência de telemetria.

### Prometheus — exemplos ilustrativos

```promql
sum(rate(orders_confirmed_total[1m]))
```

```promql
histogram_quantile(0.95,
  sum by (le) (rate(get_ticket_duration_seconds_bucket[5m]))
)
```

Exemplos assumem counters e histogramas clássicos instrumentados corretamente; não foram executados. Evitar orderId, ticketId e userId como labels de métricas devido à alta cardinalidade e privacidade. Usar logs estruturados e traces com controle de acesso para correlação. Em AWS serverless, CloudWatch e instrumentação OpenTelemetry são alternativas a avaliar.

## Checklist

- [ ] Definir métricas de negócio e técnicas.
- [ ] Especificar unidade, janela e denominador.
- [ ] Separar recusas legítimas de falhas técnicas.
- [ ] Monitorar backlog e idade de mensagens.
- [ ] Monitorar percentis de latência e autonomia de estoque.
- [ ] Definir alertas acionáveis e responsáveis.
- [ ] Evitar alta cardinalidade e exposição de dados pessoais.

## Perguntas de revisão

1. Por que disponibilidade não garante vendas?
2. Como distinguir demanda de throughput?
3. Por que monitorar p95 e p99?
4. Por que compras menos e-mails não é backlog exato?
5. Como calcular autonomia de estoque?
6. Como transformar uma métrica em alerta acionável?

## Desafio prático

Durante uma campanha, chegam 150 compras/s, o estoque tem 18.000 IDs disponíveis e a reposição está parada. O consumidor de e-mails processa 100 notificações/s, enquanto um gateway apresenta aumento de timeouts. Assumindo uma notificação e um ID consumido por compra confirmada e 150 confirmações/s, calcule autonomia e crescimento do backlog. Priorize ações e explique como evitar cobrança duplicada ao acionar contingência.

## Síntese

> Monitorar é conectar sinais técnicos a resultados de negócio e ações operacionais concretas.

## Conexões

- [Aula 04 — Modelagem 2](./aula-04-modelagem-2.md)
- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Aula 06 — ACL](./aula-06-acl.md)
- [Aula 12 — Serverless](./aula-12-serverless.md)

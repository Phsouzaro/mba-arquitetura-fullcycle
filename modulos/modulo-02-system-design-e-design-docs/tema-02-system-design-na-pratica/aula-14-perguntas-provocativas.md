# Aula 14 — Perguntas provocativas

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Submeter a arquitetura a cenários adversos e identificar quais decisões precisam de teste, contingência ou revisão.

## 1. O que limita a escala?

Siga o caminho de uma operação desde a API até a persistência. Para cada recurso compartilhado, pergunte qual é o limite medido, como a carga chega até ele e o que ocorre ao ultrapassá-lo. Aumentar réplicas da API pode apenas transferir a espera para o banco.

Compare o plano de capacidade com os padrões de acesso do modelo de dados. Se a estimativa usa demanda uniforme, teste também o lançamento de um único evento popular.

## 2. O que permanece disponível durante uma falha?

Defina quais operações podem continuar, quais precisam ser adiadas e quais devem ser recusadas. Uma página pode exibir disponibilidade aproximada com aviso. A confirmação de uma reserva exige uma verificação atual da exclusividade do lugar.

Uma contingência precisa incluir a retomada. Registre como identificar operações com resultado desconhecido, impedir efeitos duplicados e medir o tempo necessário para normalizar o serviço.

## 3. Que evidência mudaria a decisão?

Documente o benefício esperado, o custo aceito e um sinal que justifique revisar cada escolha. Uma solução inicial é útil quando a equipe consegue testar seus limites e evoluí-la sem perder a regra de negócio que motivou o desenho.

## Aprofundamento autoral

Em uma venda de ingressos, um provedor de pagamentos deixa de responder por dois minutos. Os números abaixo são hipóteses para treino.

| Pergunta de revisão | Evidência procurada |
| --- | --- |
| Quantos pagamentos podem ficar incertos? | A 30 tentativas por segundo, até 3.600 se todas perderem a resposta |
| É seguro enviar outra cobrança? | A referência original permite consultar o resultado ou repetir a mesma intenção com garantia de idempotência? |
| O que o cliente vê? | Um estado pendente consultável, sem confirmação indevida nem incentivo a pagar novamente |
| Quanto tempo leva a reconciliação? | Com 20 consultas por segundo dedicadas ao atraso e uma consulta por caso, são 180 segundos |

Se a mesma capacidade de consulta também atender a novas pendências, a previsão de três minutos precisa ser refeita. O indicador mais útil para o atendimento pode ser a idade do caso mais antigo.

## Checklist

- [ ] Confrontei demanda de pico, capacidade e concentração das escritas.
- [ ] Relacionei requisitos, dados, contrato da API e modo de falha.
- [ ] Defini um sinal de degradação e um critério de recuperação.
- [ ] Registrei a alternativa rejeitada e a condição para reconsiderá-la.

## Perguntas de revisão

1. Qual é o risco de repetir uma cobrança depois de um timeout?
2. Por que a volta do provedor pode anteceder a recuperação completa da jornada?

## Desafio prático

Defenda o desenho diante de três mudanças simultâneas. O tráfego triplicou, o provedor passou a limitar consultas e a reserva expira em cinco minutos. Identifique qual premissa quebra primeiro e como detectar pedidos que exigem reconciliação.

## Síntese

Uma revisão de arquitetura ganha valor quando transforma uma objeção em uma hipótese testável, com limite, consequência e plano de resposta.

## Conexões

[Métricas e monitoramento](./aula-13-metricas-e-monitoramento.md) · [Índice do tema](./README.md)

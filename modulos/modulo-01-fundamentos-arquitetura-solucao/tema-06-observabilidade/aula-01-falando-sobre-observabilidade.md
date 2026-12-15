# Aula 01 — Falando sobre Observabilidade

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 06 — Observabilidade

## Objetivo

Planejar como investigar o comportamento da aplicação em produção.

## 1. Perguntas de operação

Comece pelas dúvidas que surgiriam durante uma falha. Uma equipe que precisa localizar pedidos presos deve registrar transições de estado e o tempo entre elas. Escolher a ferramenta antes dessas perguntas pode deixar etapas essenciais invisíveis.

## 2. Telemetria útil

A aplicação emite sinais, a infraestrutura os transporta e o ambiente de análise permite consultá-los. A qualidade da investigação depende de contexto consistente entre serviços e de uma política que limite custo e exposição de dados.

## Aprofundamento autoral

Uma compra passa por aceite, pagamento e emissão. Um painel mostra quantas chegaram a cada etapa e a idade da mais antiga ainda pendente. Um identificador de correlação permite abrir o caminho de uma compra sem registrar o cartão ou o corpo da requisição.

## Checklist de revisão

- [ ] Planejar como investigar o comportamento da aplicação em produção.

## Pergunta de revisão

Qual transição pode falhar sem produzir erro HTTP?

## Desafio prático

Escolha uma jornada e escreva três perguntas que a telemetria precisa responder. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A pergunta de investigação orienta quais sinais coletar.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

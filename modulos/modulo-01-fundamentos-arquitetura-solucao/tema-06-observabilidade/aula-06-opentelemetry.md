# Aula 06 — OpenTelemetry

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 06 — Observabilidade

## Objetivo

Separar instrumentação, transporte e destino da telemetria.

## 1. Instrumentação

APIs e SDKs oferecem convenções para produzir sinais em linguagens diferentes. A instrumentação automática cobre bibliotecas conhecidas. Spans próprios descrevem decisões do domínio que uma chamada HTTP genérica não revela.

## 2. Collector

O envio direto reduz componentes. Um Collector próximo da aplicação pode receber e agrupar eventos. Um serviço central pode aplicar filtros e distribuir sinais a destinos diferentes. Cada salto exige limites de memória, filas e acompanhamento de descartes.

## Aprofundamento autoral

Uma aplicação Java envia traces por OTLP para um Collector. Antes da exportação, uma lista de atributos permitidos exclui dados de cliente. O time acompanha recusas e tamanho da fila para perceber quando o destino ficou lento.

## Checklist de revisão

- [ ] Separar instrumentação, transporte e destino da telemetria.

## Pergunta de revisão

O que ocorre com a aplicação se a fila de telemetria atingir o limite?

## Desafio prático

Desenhe o fluxo de um span e teste quais atributos chegam ao destino após a filtragem. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

O caminho da telemetria também precisa ser observado.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

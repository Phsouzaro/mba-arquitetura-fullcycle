# Aula 05 — Ferramentas populares

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 06 — Observabilidade

## Objetivo

Comparar uma plataforma integrada com ferramentas especializadas.

## 1. Composição da plataforma

Suítes como Elastic, Datadog e New Relic reúnem capacidades de análise. Uma composição própria permite escolher armazenamento e visualização por sinal. Inclua na conta o trabalho de manter integrações, acesso, retenção e suporte durante incidentes.

## 2. Coleta de métricas

No modelo pull, o coletor consulta alvos periodicamente. Um exporter expõe medições de sistemas que não oferecem o formato esperado. No modelo push, o emissor inicia o envio. A duração do processo e as fronteiras de rede influenciam a escolha.

## Aprofundamento autoral

Um processo termina em cinco segundos e o coletor consulta a cada 30. A execução pode passar despercebida. Uma alternativa é o agendador persistir o resultado da última execução e expor seu horário para detectar dados antigos.

## Checklist de revisão

- [ ] Comparar uma plataforma integrada com ferramentas especializadas.

## Pergunta de revisão

Como distinguir ausência de falhas de ausência de coleta?

## Desafio prático

Compare duas opções pelo tempo para detectar uma execução perdida e pelo esforço de manutenção. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A frequência de coleta deve acompanhar a duração do fenômeno observado.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

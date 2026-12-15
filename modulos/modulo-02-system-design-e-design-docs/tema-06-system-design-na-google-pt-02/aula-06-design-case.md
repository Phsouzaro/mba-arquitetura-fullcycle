# Aula 06 — Design Case

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Escolher a granularidade de escala em uma aplicação de imagens.

## 1. Perfis de requisição

Uploads ocupam conexões por períodos longos e variáveis. Consultas de metadados tendem a ser curtas. Processar imagens exige CPU e memória. Replicar todos os caminhos juntos pode ampliar recursos que já estavam ociosos.

## 2. Separação por demanda

Pools independentes permitem dimensionar recepção, transformação e leitura com recursos distintos. A proporção entre leituras e escritas orienta onde investir. O custo adicional aparece na coordenação, no estado intermediário e no tratamento de falhas.

## Aprofundamentos autorais

A 20 uploads/s com duração média de 15 s, há cerca de 300 em andamento em regime estável. Já 500 consultas/s de 40 ms ocupam em média 20 posições simultâneas. A taxa de chegada isolada sugeriria a prioridade inversa.

## Checklist

- [ ] Consigo estimar concorrência pela duração média.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Qual fila revelaria saturação no processamento de miniaturas?
2. Que recurso limita cada pool?

## Desafio prático

Calcule a concorrência se a duração dos uploads dobrar e proponha como proteger a consulta de metadados.

## Síntese

A duração do trabalho é tão importante quanto sua frequência para escolher a unidade de escala.

## Conexões

[RPO e RTO](./aula-05-rpo-e-rto.md) · [Índice do tema](./README.md) · [Fan Out](./aula-07-fan-out.md)

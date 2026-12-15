# Aula 01 — Introdução

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Aplicar o repertório de sistemas distribuídos a novas restrições.

## 1. Contexto operacional

O mesmo desenho pode funcionar em um ambiente e criar gargalos em outro. Antes de transportar uma solução, compare o perfil de tráfego, o ambiente de execução e a capacidade da equipe de investigar falhas.

## 2. Aprender com incidentes

Uma experiência anterior vale como hipótese. Registre qual recurso saturou, como a falha foi percebida e o que tornou a intervenção eficaz. Identifique a condição que invalidaria a aplicação do mesmo padrão.

## Aprofundamentos autorais

Separar uploads de consultas pode liberar conexões quando transmissões longas ocupam o servidor. Se ambos saturam o mesmo enlace externo, criar dois serviços mantém a disputa pela banda. Medir conexões ocupadas e vazão distingue as causas.

## Checklist

- [ ] Consigo relacionar sintomas e hipóteses de saturação.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que evidência justificaria separar computação antes de ampliar a rede?
2. Que diferença de ambiente invalida a solução anterior?

## Desafio prático

Escreva duas hipóteses para um pico de latência e um teste que diferencie as duas.

## Síntese

Uma experiência se torna reutilizável quando suas condições de validade estão claras.

## Conexões

[Índice do tema](./README.md) · [Padrão de Composição](./aula-02-padrao-de-composicao.md)

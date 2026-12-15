# Aula 06 — Por que aprender arquitetura

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 01 — Sobre arquitetura e software

## Objetivo

Escolher a complexidade adequada ao estágio do produto.

## 1. Repertório e julgamento

Conhecer padrões amplia as alternativas disponíveis. O julgamento aparece ao relacionar cada opção à carga, ao risco e à capacidade operacional. A experiência com detalhes de implementação ajuda a reconhecer custos ocultos em propostas de alto nível.

## 2. Middle-out

Comece pela parte mais importante do domínio, valide as premissas e expanda o desenho onde a pressão aparecer. Isolar uma responsabilidade internamente pode preservar a opção de separá-la depois, sem assumir desde já o custo de comunicação remota.

## Aprofundamentos autorais

Um módulo de relatórios começa no mesmo processo da aplicação. A equipe mede duração e consumo de CPU durante o fechamento. Se o processamento comprometer o p95 das consultas mesmo com limites de concorrência, há evidência para avaliar execução separada.

## Checklist

- [ ] Consigo comparar isolamento e custo operacional.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Qual dado justificaria manter o módulo integrado?
2. Qual sinal indica engenharia precoce?

## Desafio prático

Compare um executor local limitado com um serviço separado em custo de operação, isolamento e recuperação.

## Síntese

A sofisticação deve responder a um risco ou limite demonstrável.

## Conexões

[O papel do arquiteto — Parte 2](./aula-05-o-papel-do-arquiteto-parte-2.md) · [Índice do tema](./README.md) · [Arquitetura vs Design](./aula-07-arquitetura-vs-design.md)

# Aula 05 — Estrutura de módulos

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Avaliar a organização interna do sistema pelo custo de alterar uma regra de negócio.

## 1. Conceitos

A decomposição deve revelar capacidades como faturamento e conciliação. Ao abrir um módulo, verifique se suas partes contribuem para a mesma responsabilidade e se o nome antecipa as regras que ele contém.

## 2. Aplicação

Trace as dependências e estime o esforço de substituir cada uma. Na escala proposta na aula, nível 1 admite troca atrás de uma abstração, nível 2 exige adaptar contratos e nível 3 envolve reescrita. Use os níveis para comparar mudanças concretas dentro do sistema.

## Aprofundamentos autorais

### Exemplo prático

Um módulo de cobrança lê tabelas internas de tarifas. Alterar a representação de descontos exige reescrever consultas em vários consumidores. Uma operação de cotação pode concentrar a regra no módulo de tarifas. Antes da migração, compare os valores das duas rotas em casos de arredondamento e vigência.

## Checklist

- [ ] Verifique se a árvore de código revela o domínio.
- [ ] Marque ciclos e relações que exigem mudanças coordenadas.

## Perguntas de revisão

1. Como distinguir dependência de acoplamento forte?
2. Por que contar importações pode mascarar uma fronteira frágil?

## Desafio prático

Mapeie três dependências de cobrança, simule a troca de cada fornecedor e justifique qual contrato estabilizar primeiro.

## Síntese

O esforço para substituir uma dependência indica quanto da implementação atravessou a fronteira do módulo.

## Conexões

[Resumo componente-conector](./aula-04-resumo-componente-conector.md) · [Índice do tema](./README.md)

Fonte de estudo — resumo da aula na plataforma Full Cycle.

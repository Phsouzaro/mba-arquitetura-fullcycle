# Aula 13 — 10 princípios de design na Azure

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Relacionar princípios de projeto às decisões de uma solução distribuída.

## 1. Disponibilidade e escala

Autorrecuperação e redundância ajudam a lidar com falhas. Reduzir coordenação entre componentes diminui dependências no caminho crítico. Projetar para escalar exige identificar a unidade de expansão e particionar dados ou trabalho para distribuir a demanda.

## 2. Operação e evolução

Projetar para operação inclui diagnóstico e manutenção. Serviços gerenciados transferem parte do esforço. A escolha do armazenamento segue o padrão de acesso. Preparar a evolução exige limites substituíveis e decisões ligadas às necessidades do negócio. Use o conjunto como roteiro de discussão.

## Aprofundamento autoral

Em um catálogo, particionar por loja facilita isolamento. Uma loja muito maior pode dominar uma partição. Monitorar a carga por loja e permitir subdivisão futura preserva a possibilidade de evolução sem impor o custo agora.

## Checklist de revisão

- [ ] Relacionar princípios de projeto às decisões de uma solução distribuída.

## Pergunta de revisão

Onde a coordenação global ainda seria necessária?

## Desafio prático

Compare duas formas de particionar o catálogo e indique como migrar uma loja sem interromper as demais. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A chave de partição influencia tanto a escala atual quanto a evolução futura.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

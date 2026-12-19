# Aula 06 — Estrutura de alocação

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 02 — Estruturas

## Objetivo

Relacionar cada unidade de software aos recursos e processos que permitem testá-la, entregá-la e operá-la.

## 1. Conceitos

A vista de alocação indica onde o software roda e de quais recursos depende. Um diagrama de serviços pode esconder que várias instâncias compartilham um único domínio de falha.

## Aprofundamentos autorais

Acompanhe o artefato desde o build até a produção. Registre diferenças entre ambientes, limites de CPU, acesso à rede e serviços gerenciados. Para avaliar dependência de um provedor, descreva como exportar os dados e testar a restauração em outro ambiente.

### Exemplo prático

Uma API tem quatro réplicas distribuídas igualmente entre duas zonas. Cada réplica atende 100 pedidos por segundo. Perder uma zona reduz a capacidade de 400 para 200. Um teste com 250 pedidos por segundo revela o risco mesmo quando o balanceador encaminha tudo corretamente.

## Checklist

- [ ] Mapeie instâncias, zonas e recursos compartilhados.
- [ ] Teste a perda de uma zona sob carga.

## Perguntas de revisão

1. Que risco um diagrama lógico pode ocultar?
2. Como verificar a portabilidade dos dados?

## Desafio prático

Dimensione as duas zonas para suportar 250 pedidos por segundo mesmo após uma falha. Declare a margem escolhida.

## Síntese

Uma decisão de disponibilidade precisa de evidências sobre onde o software executa e quais recursos restam após uma falha.

## Conexões

[Estrutura de módulos](./aula-05-estrutura-de-modulos.md) · [Índice do tema](./README.md)

Fonte de estudo — resumo da aula na plataforma Full Cycle.

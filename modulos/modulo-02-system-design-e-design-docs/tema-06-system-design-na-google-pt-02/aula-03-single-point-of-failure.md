# Aula 03 — Single Point of Failure

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Dimensionar redundância para tolerar falhas e manutenção.

## 1. Domínio de falha

Duas instâncias podem depender da mesma zona, credencial ou rota de rede. Procure o evento único capaz de interromper todas as cópias. Examine também plano de controle, descoberta e tempo de provisionamento.

## 2. Folga operacional

N representa a capacidade mínima para a carga prevista. N+1 cobre uma unidade adicional e N+2 pode comportar uma manutenção simultânea a uma falha equivalente. Se uma zona inteira cair, a perda pode superar essa reserva.

## Aprofundamentos autorais

Para 900 operações/s com 300 por nó, N vale três. Cinco nós suportam a perda de dois no limite. Uma distribuição 3/2 deixa apenas 600/s se a maior zona cair. Uma saída temporária é suspender tarefas adiáveis para proteger operações críticas.

## Checklist

- [ ] Consigo dimensionar a capacidade após perda de zona.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que o total de réplicas pode esconder uma dependência única?
2. Quando N+2 é insuficiente?

## Desafio prático

Redistribua os cinco nós em três zonas e calcule a capacidade após perder a maior. Acrescente margem para picos.

## Síntese

A redundância precisa ser testada contra o evento que se deseja suportar.

## Conexões

[Padrão de Composição](./aula-02-padrao-de-composicao.md) · [Índice do tema](./README.md) · [Disaster Recovery](./aula-04-disaster-recovery.md)

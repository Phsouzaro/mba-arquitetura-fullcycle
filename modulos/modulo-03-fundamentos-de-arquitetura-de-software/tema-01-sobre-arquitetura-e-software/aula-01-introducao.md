# Aula 01 — Introdução

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 01 — Sobre arquitetura e software

## Objetivo

Relacionar a entrega imediata à evolução do sistema.

## 1. Visão tática

Uma tarefa tem entradas, saídas e um critério de aceite. Resolver esse recorte exige conhecer as estruturas locais. A visão estratégica amplia a pergunta para quem passa a depender do comportamento entregue e que mudanças ficam mais caras.

## 2. Sustentação

A solução continua exigindo operação, correções e adaptação depois do primeiro deploy. Examinar dependências e modos de falha durante o desenvolvimento antecipa custos que não aparecem no teste do caminho feliz.

## Aprofundamentos autorais

Uma nova rota de extrato atende ao aplicativo. Expor diretamente colunas do banco economiza mapeamento, mas transfere mudanças do esquema aos clientes. Um contrato próprio custa uma etapa de conversão e permite reorganizar a persistência com menor impacto.

## Checklist

- [ ] Consigo identificar consumidores de um contrato.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Qual decisão da primeira entrega será difícil desfazer após a adoção externa?
2. Quem assume o custo de uma mudança de esquema?

## Desafio prático

Escolha uma tarefa pequena e descreva o custo de mantê-la por dois anos caso surja um segundo consumidor.

## Síntese

A visão arquitetural conecta o código entregue hoje às opções disponíveis amanhã.

## Conexões

[Índice do tema](./README.md) · [Tipos de arquitetura](./aula-02-tipos-de-arquitetura.md)

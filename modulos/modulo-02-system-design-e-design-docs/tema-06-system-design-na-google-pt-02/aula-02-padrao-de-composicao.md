# Aula 02 — Padrão de Composição

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Combinar balanceamento e replicação conforme o perfil da carga.

## 1. Unidade de escala

O balanceador seleciona instâncias aptas. A replicação amplia a capacidade de executar trabalho em paralelo. A escolha da unidade replicada depende de CPU, memória, duração das operações e dependências compartilhadas.

## 2. Estado compartilhado

Uma réplica sem estado local pode ser substituída com facilidade. Quando instâncias aceitam atualizações concorrentes sobre o mesmo dado, a aplicação precisa de regras para ordenar ou conciliar mudanças. O balanceador sozinho não oferece essa garantia.

## Aprofundamentos autorais

Quatro instâncias sustentam 250 requisições/s cada. A capacidade nominal é 1.000/s, mas um banco limitado a 600 escritas/s restringe o conjunto se cada chamada gravar uma vez. Duplicar os servidores amplia as conexões concorrentes sobre a mesma origem.

## Checklist

- [ ] Consigo calcular o limite imposto pelo banco.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que resultado de teste mostraria que a aplicação ainda escala horizontalmente?
2. Como preservar estado entre instâncias?

## Desafio prático

Desenhe a distribuição para 80% de leituras e calcule a pressão de escrita a 1.000 requisições/s.

## Síntese

A capacidade do conjunto depende da etapa compartilhada mais restritiva.

## Conexões

[Introdução](./aula-01-introducao.md) · [Índice do tema](./README.md) · [Single Point of Failure](./aula-03-single-point-of-failure.md)

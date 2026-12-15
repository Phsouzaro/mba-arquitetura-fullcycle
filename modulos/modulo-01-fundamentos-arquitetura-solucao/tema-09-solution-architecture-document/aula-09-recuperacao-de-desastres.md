# Aula 09 — Recuperação de desastres

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 09 — Solution Architecture Document

## Objetivo

Planejar contingência quando uma dependência externa interrompe a operação.

## 1. Dependências fora do controle

Analise serviços pequenos que podem bloquear o fluxo, como identidade ou resolução de nomes. Defina o que pode continuar, o que deve parar com segurança e o que pode aguardar. A duração da contingência depende da capacidade de armazenar trabalho pendente.

## 2. Retomada ordenada

Determine critérios de prioridade, reconciliação e limitação de vazão. Uma sequência de reenvios sem controle pode recriar a indisponibilidade. Reserve capacidade para o tráfego novo e verifique o resultado de operações cujo estado ficou desconhecido.

## Aprofundamento autoral

Uma hora sem ERP a 20 pedidos/s gera 72 mil pendências. Com retorno a 60/s e entrada constante de 20/s, sobram 40/s para drenar a fila. A recuperação do estoque leva 30 minutos, além do tempo de indisponibilidade.

## Checklist de revisão

- [ ] Planejar contingência quando uma dependência externa interrompe a operação.

## Pergunta de revisão

O que acontece se o ERP voltar suportando apenas 20 pedidos/s?

## Desafio prático

Refaça a conta com 10% da capacidade reservada para reconciliação e proponha uma regra de prioridade. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A retomada só elimina pendências se a capacidade superar a entrada de trabalho.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

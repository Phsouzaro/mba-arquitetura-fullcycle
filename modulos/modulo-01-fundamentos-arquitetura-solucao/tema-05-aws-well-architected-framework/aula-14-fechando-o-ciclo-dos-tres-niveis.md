# Aula 14 — Fechando o ciclo dos três níveis

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Rastrear uma necessidade de negócio até a implantação.

## 1. Negócio e solução técnica

O primeiro nível delimita o resultado esperado e as restrições. O nível técnico descreve componentes, responsabilidades e interfaces. Cada responsabilidade deve responder a uma necessidade identificável para que o desenho possa ser revisado.

## 2. Implantação

O terceiro nível posiciona os componentes em ambientes, redes e domínios de falha. Ao voltar do desenho físico para o objetivo, aparecem contradições como serviços redundantes dependentes de uma única base indisponível.

## Aprofundamento autoral

O negócio precisa receber pedidos mesmo durante uma parada do faturamento. A solução persiste o pedido e agenda o processamento. A implantação separa a persistência da infraestrutura do faturamento. Um teste interrompe o faturamento e acompanha a retomada sem pedidos perdidos.

## Checklist de revisão

- [ ] Rastrear uma necessidade de negócio até a implantação.

## Pergunta de revisão

Qual dependência física poderia invalidar o desenho lógico?

## Desafio prático

Crie uma matriz com objetivo, componente, recurso implantado e teste de aceitação. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

Uma decisão de implantação deve sustentar uma promessa de negócio.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

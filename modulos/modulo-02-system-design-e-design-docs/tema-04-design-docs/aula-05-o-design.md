# Aula 05 — O Design

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Descrever o fluxo e como validar a decisão em produção.

## 1. Representação da mudança

Mostre atores, dados que cruzam fronteiras e comportamento sob falha. Compare alternativas pelos mesmos critérios de latência, segurança, compatibilidade e esforço operacional. Explique o que torna a opção rejeitada atraente em outro contexto.

## 2. Entrega e reversão

Associe riscos a testes e sinais observáveis. O rollout começa com uma parcela controlada do tráfego. É preciso definir previamente o gatilho de interrupção, quem executa a reversão e se os dados produzidos continuam legíveis pela versão anterior.

## Aprofundamentos autorais

Aplicativo → BFF → pedidos e entregas em paralelo. O BFF valida a sessão e filtra campos. Se entregas falhar, a tela exibe o pedido sem previsão. Um teste de contrato cobre essa ausência. Com 5% do tráfego, comparam-se falhas e p95 contra a rota anterior.

## Checklist

- [ ] Consigo descrever a sequência de reversão.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que decisão de contrato impediria voltar à versão anterior?
2. Qual teste cobre a ausência de previsão?

## Desafio prático

Desenhe a sequência de falha e defina um limite mensurável para interromper o rollout.

## Síntese

Um desenho implementável inclui o caminho de volta.

## Conexões

[Objetivos e fora do escopo — O que incluir e o que excluir](./aula-04-objetivos-e-fora-do-escopo-o-que-incluir-e-o-que-excluir.md) · [Índice do tema](./README.md) · [RFC](./aula-06-rfc.md)

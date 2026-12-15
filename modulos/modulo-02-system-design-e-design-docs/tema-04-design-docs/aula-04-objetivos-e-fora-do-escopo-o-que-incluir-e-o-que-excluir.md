# Aula 04 — Objetivos e fora do escopo — O que incluir e o que excluir

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Escrever critérios verificáveis e limites de entrega.

## 1. Critérios de sucesso

Um objetivo precisa de linha de base, direção de melhora, população e janela de medição. Uma métrica de proteção evita ganhar em uma dimensão enquanto outra se deteriora. Implementar um componente é uma atividade e pode não atingir o resultado esperado.

## 2. Limites explícitos

Fora do escopo registra demandas relacionadas que poderiam ser incluídas por engano. Explicar a exclusão protege o prazo e impede que um revisor interprete silêncio como compromisso. Vincule cada mudança no contrato ao objetivo que ela sustenta.

## Aprofundamentos autorais

Na tela móvel, reduzir o p95 do corpo comprimido de 500 para 200 KB em sete dias, mantendo a taxa de erro abaixo de 0,5%. O aplicativo web e a migração do banco ficam fora. A projeção remove campos ignorados pelo cliente móvel.

## Checklist

- [ ] Consigo delimitar a população e a janela de medição.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que medir o tamanho antes da compressão pode distorcer a conclusão?
2. Qual métrica protege a experiência do usuário?

## Desafio prático

Escreva uma meta para tempo até a tela utilizável e indique uma exclusão que alteraria o custo da entrega.

## Síntese

Objetivos permitem julgar o resultado e limites evitam expectativas incompatíveis.

## Conexões

[Estrutura — Como preencher](./aula-03-estrutura-como-preencher.md) · [Índice do tema](./README.md) · [O Design](./aula-05-o-design.md)

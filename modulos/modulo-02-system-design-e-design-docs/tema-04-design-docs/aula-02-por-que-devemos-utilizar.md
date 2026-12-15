# Aula 02 — Por que devemos utilizar

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Antecipar problemas que atravessam fronteiras entre equipes.

## 1. Revisão antecipada

Privacidade, autorização e operação costumam envolver pessoas fora da equipe autora. Compartilhar uma proposta durante a elaboração permite identificar dependências antes de estabilizar contratos. Registre objeções e o que mudou por causa delas.

## 2. Memória de engenharia

O código mostra o caminho implementado. Os motivos para abandonar uma alternativa dependem das condições da época. Preservar esse contexto permite reavaliar a escolha quando custos, volume ou regras mudarem e ajuda novos integrantes a entender o sistema.

## Aprofundamentos autorais

O BFF passaria a registrar o corpo completo das respostas para diagnóstico. Na revisão, a equipe de privacidade identifica dados pessoais. A proposta muda para identificadores de correlação e métricas por dependência. O histórico explica por que o payload ficou fora dos logs.

## Checklist

- [ ] Consigo registrar a consequência de uma objeção.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Como saber se uma objeção foi resolvida ou apenas esquecida?
2. Como preservar a justificativa de uma alternativa rejeitada?

## Desafio prático

Liste três áreas impactadas pelo BFF e formule uma pergunta de revisão específica para cada uma.

## Síntese

O valor da revisão aparece nas mudanças provocadas antes da entrega.

## Conexões

[Apresentação e Fundamentos](./aula-01-apresentacao-e-fundamentos.md) · [Índice do tema](./README.md) · [Estrutura — Como preencher](./aula-03-estrutura-como-preencher.md)

# Aula 07 — Ferramentas na prática

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 04 — Design Docs

## Objetivo

Tornar o histórico de design acessível e sustentável.

## 1. Encontrar e editar

Um catálogo central pode apontar para documentos mantidos pelas equipes em seus repositórios. Verifique permissões, busca e facilidade de comentar. Se quem precisa aprovar o contrato não consegue abrir o documento, a ferramenta exclui uma parte da revisão.

## 2. Versionar diagramas

Diagramas como código tornam relações revisáveis junto com o texto. Uma alteração de dependência deve atualizar o desenho no mesmo ciclo. Comece com poucos revisores e amplie o público quando o problema estiver claro.

## Aprofundamentos autorais

No repositório do BFF, um arquivo Markdown contém o fluxo e um diagrama Mermaid. O índice corporativo registra equipe, estado e link estável. Um pull request que adiciona entregas também inclui timeout e caminho de falha no diagrama.

## Checklist

- [ ] Consigo vincular diagrama e implementação.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Como preservar o histórico se o serviço mudar de equipe?
2. Quem pode revisar a documentação?

## Desafio prático

Simule a mudança de uma dependência e identifique quais links e diagramas precisam de atualização.

## Síntese

A documentação permanece útil quando sua revisão acompanha a mudança técnica.

## Conexões

[RFC](./aula-06-rfc.md) · [Índice do tema](./README.md) · [Design Docs — Quando usar ou não usar](./aula-08-design-docs-quando-usar-ou-nao-usar.md)

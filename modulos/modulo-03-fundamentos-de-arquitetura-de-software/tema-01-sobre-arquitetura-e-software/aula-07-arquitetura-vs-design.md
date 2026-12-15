# Aula 07 — Arquitetura vs Design

**Módulo:** 03 — Fundamentos de Arquitetura de Software  
**Tema:** 01 — Sobre arquitetura e software

## Objetivo

Estimar o alcance de uma decisão de design.

## 1. Escopo e visibilidade

Uma leitura trata arquitetura como o subconjunto de decisões de design com impacto estrutural. Outra enfatiza a continuidade entre os níveis. A utilidade prática é descobrir quem observa a mudança, quais atributos ela afeta e quanto custa revertê-la.

## 2. Contratos e detalhes

Uma interface interna pode organizar código sem alterar garantias externas. Já uma mudança aparentemente local pode afetar consistência ou disponibilidade. Princípios como SOLID ajudam a organizar dependências, mas o uso de um padrão por si só não determina o alcance da decisão.

## Aprofundamentos autorais

Permitir que o saldo exibido fique 30 segundos defasado altera uma garantia observável e exige acordo com o produto. Trocar a estrutura interna de um cache preservando validade e desempenho tende a ficar dentro do componente.

## Checklist

- [ ] Consigo distinguir garantia pública e detalhe local.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Quando uma política de remoção do cache passa a afetar a disponibilidade do sistema?
2. Quem deve aprovar uma mudança de validade?

## Desafio prático

Classifique três mudanças por consumidores afetados, custo de reversão e impacto nos atributos de qualidade.

## Síntese

O impacto é uma pista mais útil que o tamanho da alteração no código.

## Conexões

[Por que aprender arquitetura](./aula-06-por-que-aprender-arquitetura.md) · [Índice do tema](./README.md)

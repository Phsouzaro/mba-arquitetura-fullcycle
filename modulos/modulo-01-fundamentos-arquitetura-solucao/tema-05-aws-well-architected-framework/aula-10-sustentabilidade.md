# Aula 10 — Sustentabilidade

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Reduzir recursos consumidos por resultado útil.

## 1. Definir uma base

Escolha uma unidade funcional, como mil imagens processadas. Relacione o consumo de computação, armazenamento e rede a essa unidade. Horas de CPU são um indicador indireto e exigem dados adicionais para estimar energia ou emissões.

## 2. Utilização e resiliência

Consolidar cargas, ajustar capacidade ociosa e adotar hardware eficiente podem reduzir desperdício. A margem para falhas continua necessária. Ao delegar parte da operação a um provedor, a equipe ainda controla volume, retenção e frequência de processamento.

## Aprofundamento autoral

Um serviço recria todas as miniaturas a cada publicação. Guardar a versão da imagem e transformar apenas as alteradas evita 9 mil execuções em um catálogo de 10 mil com 10% de mudanças. O índice de versões também tem custo.

## Checklist de revisão

- [ ] Reduzir recursos consumidos por resultado útil.

## Pergunta de revisão

Que recursos adicionais a otimização passa a consumir?

## Desafio prático

Defina uma meta por mil imagens e uma métrica que proteja a latência de publicação. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

Reduzir trabalho redundante pode preservar a margem de recuperação.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

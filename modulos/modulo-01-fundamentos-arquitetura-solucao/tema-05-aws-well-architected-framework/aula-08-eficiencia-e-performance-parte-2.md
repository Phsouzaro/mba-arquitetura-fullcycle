# Aula 08 — Eficiência e performance — Parte 2

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Localizar o recurso que restringe uma operação.

## 1. Computação e armazenamento

Processamento intensivo pede análise de CPU e memória. Em disco, leituras aleatórias pequenas tendem a pressionar operações por segundo, enquanto leituras sequenciais grandes podem esgotar a vazão. A escolha depende do padrão de acesso observado.

## 2. Rede e caminho crítico

Uma transferência depende da origem, da rede e do destino. Identifique qual etapa está saturada e altere uma variável de cada vez. Essa decomposição evita ampliar todos os recursos sem evidência.

## Aprofundamento autoral

Uma exportação lê a 300 MB/s, transmite a 80 MB/s e grava a 150 MB/s. Em fluxo contínuo, 8 GB decimais levam pelo menos 100 segundos. Dobrar a leitura da origem mantém o mesmo limite.

## Checklist de revisão

- [ ] Localizar o recurso que restringe uma operação.

## Pergunta de revisão

Quando a compressão deslocaria o gargalo para CPU?

## Desafio prático

Refaça a conta com rede de 200 MB/s e identifique o próximo limite. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

O estágio mais lento limita a vazão sustentada.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

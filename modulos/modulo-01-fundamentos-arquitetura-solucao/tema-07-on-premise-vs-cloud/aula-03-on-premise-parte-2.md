# Aula 03 — On-premise — Parte 2

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 07 — On-premise vs Cloud

## Objetivo

Identificar situações em que controle local cria valor.

## 1. Restrições verificáveis

Dados sensíveis, acesso físico e dependências de equipamentos específicos podem orientar a escolha. Traduza cada exigência em uma condição testável. Ter servidores próprios ainda exige processos de controle, auditoria e recuperação.

## 2. Autonomia e custo

Cargas previsíveis podem aproveitar bem ativos comprados. Integrações legadas de baixa latência podem beneficiar-se de proximidade. Avalie também dependência de fornecedores de hardware, licenças e pessoas capazes de manter o ambiente.

## Aprofundamento autoral

Um equipamento industrial exige resposta em 15 ms. O enlace externo apresenta 30 ms de ida e volta no p95. A validação local protege esse prazo, enquanto o envio de históricos pode ocorrer em lotes.

## Checklist de revisão

- [ ] Identificar situações em que controle local cria valor.

## Pergunta de revisão

Que evidência mostraria que o processamento remoto atende ao prazo?

## Desafio prático

Compare uma restrição obrigatória com uma preferência operacional e indique como verificar cada uma. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

Controle local cria valor quando satisfaz uma restrição verificável.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

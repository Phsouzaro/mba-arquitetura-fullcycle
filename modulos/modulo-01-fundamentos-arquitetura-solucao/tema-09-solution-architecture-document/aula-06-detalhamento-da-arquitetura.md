# Aula 06 — Detalhamento da arquitetura

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 09 — Solution Architecture Document

## Objetivo

Explicitar fronteiras e compromissos técnicos do desenho.

## 1. Detalhe proporcional ao impacto

Descreva tecnologia, contrato, propriedade dos dados e comportamento sob falha de cada integração crítica. Diagramas de classes internas são úteis apenas quando ajudam a esclarecer uma decisão com efeito fora do componente.

## 2. Alternativas e incerteza

Compare opções pelos mesmos critérios. Registre maturidade, custo de operação e risco de adoção. Quando a proposta depende de uma tecnologia experimental, estabeleça como testá-la e qual opção permanece disponível se o teste falhar.

## Aprofundamento autoral

Gravar o pedido e publicar diretamente cria uma janela entre as duas ações. Uma outbox transacional grava a intenção junto com o pedido. O publicador pode reenviar após uma falha, então o consumidor precisa reconhecer eventos repetidos. A equipe assume também a limpeza da tabela.

## Checklist de revisão

- [ ] Explicitar fronteiras e compromissos técnicos do desenho.

## Pergunta de revisão

Qual falha permanece possível depois de adotar outbox?

## Desafio prático

Desenhe a falha após publicação e antes da marcação de envio. Explique como verificar o efeito no ERP. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A outbox troca uma janela de perda por uma necessidade explícita de tratar reenvios.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

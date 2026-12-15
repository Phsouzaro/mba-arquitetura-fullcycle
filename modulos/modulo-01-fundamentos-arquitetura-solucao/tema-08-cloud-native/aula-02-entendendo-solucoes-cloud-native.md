# Aula 02 — Entendendo soluções Cloud Native

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 08 — Cloud Native

## Objetivo

Distribuir responsabilidades entre aplicação e plataforma.

## 1. Execução e implantação

Um contêiner empacota o processo e suas dependências. Kubernetes coordena réplicas e reconcilia o estado desejado do cluster. Helm permite parametrizar os recursos de implantação. A disponibilidade ainda depende da distribuição das réplicas e da capacidade de atender requisições.

## 2. Comunicação

Uma malha de serviços pode aplicar políticas de tráfego e telemetria entre componentes. Um broker como Kafka permite processamento assíncrono. A aplicação precisa definir o significado das mensagens, como lidar com repetição e quando considerar uma operação concluída.

## Aprofundamento autoral

O serviço de imagens publica uma solicitação de miniatura. Workers escalam pela idade da fila. Durante uma atualização, a nova versão só recebe trabalho após validar acesso ao armazenamento. Uma chave por imagem e versão impede publicar resultados antigos sobre os novos.

## Checklist de revisão

- [ ] Distribuir responsabilidades entre aplicação e plataforma.

## Pergunta de revisão

Qual parte da garantia de entrega depende do código do worker?

## Desafio prático

Desenhe o caminho de uma imagem e atribua cada responsabilidade à plataforma ou à aplicação. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A plataforma coordena processos e a aplicação preserva o significado do trabalho.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

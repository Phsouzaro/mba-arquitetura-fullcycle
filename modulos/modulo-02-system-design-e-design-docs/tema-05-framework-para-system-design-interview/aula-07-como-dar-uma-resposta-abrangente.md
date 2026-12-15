# Aula 07 — Como dar uma resposta abrangente

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 05 — Framework para System Design Interview

## Objetivo

Conduzir o desenho até uma solução funcional dentro do tempo.

## 1. Escolhas deliberadas

Limite o escopo às operações que expõem o problema central. Use aproximações com unidades e diga qual decisão depende do resultado. Se uma conta não muda o desenho, reserve o tempo para um risco mais importante.

## 2. Ordem do diagrama

Comece por ator, interface, serviço e armazenamento. Narre a escrita e a leitura, depois acrescente mecanismos especializados onde houver uma necessidade demonstrada. Termine explicitando limitações e como medir o gargalo previsto.

## Aprofundamentos autorais

Dez milhões de consultas por dia equivalem a cerca de 116/s em média. Com pico hipotético de 20 vezes, teste perto de 2.320/s. Se o banco suporta essa carga com margem, um cache pode introduzir invalidação sem compensação mensurável.

## Checklist

- [ ] Consigo converter volume diário em taxa de pico.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Como uma chave extremamente popular muda essa conclusão?
2. Que medição justificaria adicionar cache?

## Desafio prático

Apresente o fluxo básico em três minutos. Acrescente um componente e justifique seu custo com uma medida observável.

## Síntese

A resposta fica completa quando a operação funciona e os limites são conhecidos.

## Conexões

[Como trabalhar melhor com seu entrevistador](./aula-06-como-trabalhar-melhor-com-seu-entrevistador.md) · [Índice do tema](./README.md) · [Como lidar com estresse, pressão e apagões](./aula-08-como-lidar-com-estresse-pressao-e-apagoes.md)

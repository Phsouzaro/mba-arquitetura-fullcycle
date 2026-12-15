# Aula 06 — Algoritmos de consenso

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Distinguir confirmação de escrita, coordenação e isolamento de falhas.

## 1. Replicação e ordenação

No Kafka, o conjunto ISR acompanha as réplicas sincronizadas de uma partição. Com acks=all, o líder espera as réplicas desse conjunto e min.insync.replicas impõe um mínimo para aceitar a escrita. Já o Zab ordena atualizações no ZooKeeper. São mecanismos com responsabilidades diferentes.

## 2. Custo e alcance de uma falha

Agrupar registros amortiza viagens de rede ao custo de espera para formar o lote. Distribuir votantes entre domínios independentes reduz falhas correlacionadas. Uma configuração inválida também pode ser propagada com sucesso. Validação prévia e isolamento do líder antigo protegem contra riscos distintos.

## Aprofundamentos autorais

Em uma partição com três réplicas, mínimo dois e acks=all, uma réplica fora da ISR ainda permite gravação com as duas restantes. Se outra sair, a aplicação deve tratar a indisponibilidade. Reduzir o mínimo durante o incidente altera a garantia de durabilidade.

## Checklist

- [ ] Consigo relacionar ISR, confirmação e mínimo de réplicas.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Por que três réplicas no mesmo rack oferecem pouca proteção contra falta de energia?
2. Que falha correlacionada afeta todas as cópias?

## Desafio prático

Monte uma tabela para ISR de tamanhos 3, 2 e 1. Registre a aceitação da escrita e como o produtor deve reagir.

## Síntese

A confirmação só tem significado quando se conhece quem confirmou e quais falhas essas cópias toleram.

## Conexões

[Teorema CAP e sistemas distribuídos](./aula-05-teorema-cap-e-sistemas-distribuidos.md) · [Índice do tema](./README.md) · [Recursos e requisitos](./aula-07-recursos-e-requisitos.md)

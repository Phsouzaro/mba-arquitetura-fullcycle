# Aula 07 — Eficiência e Performance

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Escolher recursos pelo desempenho obtido sob uma carga representativa.

## 1. Experimentação contínua

Serviços gerenciados e execução sob demanda reduzem o esforço de testar alternativas. Defina a métrica de sucesso antes de comparar regiões, tamanhos de instância ou modelos de execução. A distribuição geográfica reduz certas distâncias e pode introduzir comunicação adicional entre serviços.

## 2. Trabalho assíncrono

Retirar uma etapa do caminho síncrono reduz o tempo percebido até o aceite. O trabalho permanece no sistema e passa a exigir acompanhamento da idade da fila e do prazo de conclusão.

## Aprofundamento autoral

A geração de relatório leva oito segundos. A API devolve um protocolo em 100 ms e envia o trabalho à fila. Se o relatório só fica pronto em dois minutos, medir exclusivamente o retorno HTTP esconde uma piora para o usuário.

## Checklist de revisão

- [ ] Escolher recursos pelo desempenho obtido sob uma carga representativa.

## Pergunta de revisão

Qual indicador mede o tempo até o resultado utilizável?

## Desafio prático

Compare execução síncrona e assíncrona sob a mesma carga, registrando aceite, conclusão e falhas. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

O tempo até o resultado inclui a espera que saiu do caminho síncrono.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

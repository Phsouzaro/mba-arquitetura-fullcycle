# Aula 06 — Modelo híbrido e multicloud

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 07 — On-premise vs Cloud

## Objetivo

Planejar a divisão de trabalho entre ambientes.

## 1. Híbrido e expansão temporária

Uma base local pode absorver a rotina e usar cloud em picos. O ganho depende de conseguir mover trabalho sem transferir dados demais. Chamadas síncronas frequentes entre ambientes podem consumir o prazo que a expansão deveria proteger.

## 2. Mais de um provedor

Multicloud pode atender a capacidades especializadas ou diversificar dependências. Identidade, implantação, observabilidade e suporte precisam funcionar em cada ambiente. Uma dependência central comum pode impedir o failover esperado.

## Aprofundamento autoral

Um lote local publica tarefas independentes para processamento remoto. Cada tarefa leva apenas a referência aos dados autorizados. A equipe mede bytes transferidos por tarefa e deduplica resultados quando o enlace volta após uma falha.

## Checklist de revisão

- [ ] Planejar a divisão de trabalho entre ambientes.

## Pergunta de revisão

Quando a movimentação dos dados custa mais que a computação adicional?

## Desafio prático

Defina um critério para iniciar e encerrar a expansão e um procedimento para reconciliar tarefas pendentes. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A fronteira de rede pode limitar o ganho da expansão temporária.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

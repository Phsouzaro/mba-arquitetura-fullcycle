# Aula 06 — Confiabilidade

**Módulo:** 01 — Fundamentos de Arquitetura de Solução  
**Tema:** 05 — AWS Well-Architected Framework

## Objetivo

Manter a função crítica durante falhas e mudanças.

## 1. Recuperação automática

Uma instância sem resposta pode sair do balanceamento e ser substituída. Um circuit breaker reduz chamadas destinadas a uma integração degradada. Aplicar os dois mecanismos sem identificar a origem da falha pode provocar substituições em massa de processos saudáveis.

## 2. Recuperação comprovada

Reposição de capacidade, restauração de dados e retomada do serviço são problemas distintos. Um teste precisa verificar o estado recuperado, o tempo até o atendimento e a capacidade restante quando uma zona fica indisponível.

## Aprofundamento autoral

Com três zonas de 400 pedidos/s, perder uma deixa 800/s. Um pico de 900/s cria uma fila de 6 mil pedidos em um minuto se todos forem aceitos. A reposição automática precisa considerar também o tempo de drenagem.

## Checklist de revisão

- [ ] Manter a função crítica durante falhas e mudanças.

## Pergunta de revisão

Quando uma sondagem de saúde amplia o incidente?

## Desafio prático

Simule a perda de uma zona e calcule a folga necessária para drenar a fila em dois minutos. Registre a premissa que mais influencia o resultado e explique como a conclusão muda se ela deixar de valer.

## Síntese

A capacidade após a falha determina o tempo para recuperar o atraso.

## Conexões

[Índice do tema](./README.md) · [Módulo 01](../README.md)

# Aula 04 — Disaster Recovery

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Planejar a retomada quando o ambiente primário fica indisponível.

## 1. Alcance da recuperação

Múltiplas zonas ajudam em falhas locais. Uma indisponibilidade regional exige examinar dados, identidade, roteamento e dependências fora da região afetada. Antes de promover o secundário, controle escritas concorrentes no ambiente antigo.

## 2. Ambiente reduzido

Um ambiente de recuperação desidratado mantém uma base mínima pronta e provisiona o restante durante a crise. Infraestrutura como código reduz variação. Quotas, tempo de inicialização e disponibilidade das imagens ainda limitam a recuperação.

## Aprofundamentos autorais

Uma região secundária suporta 20% do tráfego. Durante a expansão, a equipe direciona primeiro as confirmações de pedido, adia relatórios e verifica a posição da réplica. Só libera o restante depois de validar uma transação completa e medir saturação.

## Checklist

- [ ] Consigo verificar dependências da região secundária.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que dependência do ambiente primário impediria recriar o secundário?
2. Como evitar dois ambientes aceitando escritas?

## Desafio prático

Escreva um roteiro de failover com verificação dos dados, promoção, teste funcional e critérios de retorno.

## Síntese

Recuperação depende de uma sequência executável com recursos disponíveis durante a crise.

## Conexões

[Single Point of Failure](./aula-03-single-point-of-failure.md) · [Índice do tema](./README.md) · [RPO e RTO](./aula-05-rpo-e-rto.md)

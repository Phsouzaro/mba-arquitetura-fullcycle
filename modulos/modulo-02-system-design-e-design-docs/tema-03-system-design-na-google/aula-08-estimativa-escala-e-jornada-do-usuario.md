# Aula 08 — Estimativa, escala e jornada do usuário

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Priorizar objetivos de serviço a partir das jornadas críticas.

## 1. Escala por distribuição

O DNS ilustra como delegação e cache distribuem trabalho. Ao estimar crescimento, procure a etapa que ainda recebe todas as operações, como um coordenador central. Sua saturação pode limitar o sistema mesmo com capacidade ociosa nas demais etapas.

## 2. Da jornada ao indicador

Uma jornada crítica descreve o que a pessoa precisa concluir. Um SLI mede o resultado observado e o SLO estabelece o alvo em uma janela. Envolver operação e desenvolvimento no desenho permite instrumentar falhas entre serviços que métricas locais escondem.

## Aprofundamentos autorais

Em 200 mil tentativas válidas de checkout, um SLO de 99,9% concluídas em até dois segundos admite 200 eventos ruins. Uma confirmação HTTP rápida seguida de falha na emissão deve contar como evento ruim se a emissão fizer parte da promessa.

## Checklist

- [ ] Consigo definir uma tentativa elegível para o SLI.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Como evitar que a queda do próprio coletor pareça uma melhora do indicador?
2. Quais falhas ficam invisíveis no HTTP?

## Desafio prático

Defina início, fim, denominador e exclusões da jornada. Compare com o objetivo que adotaria para recomendações.

## Síntese

Dimensionar por jornada coloca capacidade e observabilidade nas etapas que definem o sucesso do usuário.

## Conexões

[Recursos e requisitos](./aula-07-recursos-e-requisitos.md) · [Índice do tema](./README.md)

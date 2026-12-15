# Aula 07 — Fan Out

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 06 — System Design na Google Pt.02

## Objetivo

Identificar o gargalo que surge quando respostas distribuídas convergem.

## 1. Concentração do retorno

Uma consulta disparada para muitos nós distribui o cálculo e concentra resultados no agregador. O custo inclui tráfego, memória, combinação e espera pelos participantes lentos. Um único ramo atrasado pode definir a latência se todos forem obrigatórios.

## 2. Agregação hierárquica

Uma árvore de redução, como nos desenhos inspirados no Dremel, combina resultados perto da origem. Agregação por zona reduz tráfego entre zonas quando existe uma representação parcial compacta. Monitore bytes recebidos, saturação e latência por nível.

## Aprofundamentos autorais

Cem nós devolvem 2 MB cada, totalizando 200 MB na raiz. Se dez agregadores produzirem 100 KB cada, a raiz recebe 1 MB. Para calcular a média global, envie soma e contagem por grupo. Uma média simples das médias distorce grupos de tamanhos diferentes.

## Checklist

- [ ] Consigo calcular o volume recebido na raiz.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que parte do tráfego continua existindo após a redução intermediária?
2. Quais dados preservam uma média global?

## Desafio prático

Compare duas zonas com 10 e 90 amostras e médias 20 e 80. Calcule a média global ponderada e explique o erro da média simples.

## Síntese

A redução deve diminuir o tráfego preservando a informação necessária ao resultado.

## Conexões

[Design Case](./aula-06-design-case.md) · [Índice do tema](./README.md)

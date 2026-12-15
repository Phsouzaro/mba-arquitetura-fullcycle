# Aula 03 — Mais sobre Armazenamento

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Dimensionar a leitura a partir do prazo de entrega.

## 1. O custo de recuperar dados

O preço por GB armazenado cobre apenas a retenção. Para uma consulta, entram na conta o volume lido, eventuais tarifas de recuperação e o tráfego de saída. Uma camada fria pode cumprir a retenção legal e ainda assim inviabilizar a investigação de um incidente dentro do prazo.

## 2. Capacidade e vazão

Aumentar o tamanho dos discos amplia o acervo. A velocidade de varredura depende do caminho inteiro até o consumidor. RAID ou leitura distribuída podem ampliar o paralelismo até a rede ou o processamento virar o gargalo.

## Aprofundamentos autorais

Um arquivo de câmeras acumula 12 TB. A 200 MB/s sustentados, uma varredura leva 60 mil segundos, ou 16 h 40 min. Um índice por câmera e horário que restrinja a busca a 0,1% reduz a leitura a 12 GB, cerca de um minuto, fora a espera pela restauração.

## Checklist

- [ ] Consigo separar tempo de restauração e tempo de varredura.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Que parte desse minuto muda se a camada fria exigir duas horas para liberar os objetos?
2. Onde a leitura deixa de escalar com mais discos?

## Desafio prático

Calcule a vazão necessária para ler os 12 TB em quatro horas. Compare esse investimento com o custo de manter um índice.

## Síntese

O prazo de consulta define quais dados precisam ficar acessíveis imediatamente.

## Conexões

[Rede e Armazenamento](./aula-02-rede-e-armazenamento.md) · [Índice do tema](./README.md) · [Hardware, consultas e teorema CAP](./aula-04-hardware-consultas-e-teorema-cap.md)

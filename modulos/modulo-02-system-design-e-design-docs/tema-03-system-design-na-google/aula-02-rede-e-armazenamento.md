# Aula 02 — Rede e Armazenamento

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Avaliar rede e armazenamento como restrições arquiteturais que determinam latência, custo e capacidade sob carga.

## 1. Rede e latência

Chamadas remotas introduzem custo de comunicação. Round trips sequenciais acumulam latência, inclusive dentro de um data center. Entre regiões, o ambiente pode ampliar esse custo. Reduzir dependências remotas no caminho crítico ajuda a controlar o tempo de resposta.

## 2. Compressão como premissa arquitetural

Considerar compressão cedo no design permite avaliar banda, volume transferido, formato de payload e CPU. A aula enfatiza sua importância quando a rede limita desempenho e custo.

## 3. Armazenamento como trade-off de acesso

A escolha depende do perfil de leitura e escrita. Estruturas que favorecem gravações intensas não necessariamente favorecem consultas frequentes. Caracterizar o workload antes de escolher tecnologia.

## 4. HDD e custo da consulta

A expressão “space is free, spindle is expensive” representa a diferença entre capacidade e custo de acesso mecânico. O movimento físico do disco influencia consultas aleatórias. Mesmo com armazenamento moderno, capacidade e desempenho de acesso continuam sendo dimensões distintas.

## 5. Duplicação de dados para escala

Replicar ou reorganizar dados conforme padrões de acesso pode reduzir consultas caras e latência. O custo adicional de armazenamento pode ser aceitável quando beneficia o caminho crítico.

## 6. RAM como recurso premium

Memória é geralmente mais rápida que disco, mas limitada e cara por capacidade. Layout, acesso e reposição influenciam o benefício. Manter apenas dados úteis ao processamento.

## 7. Soluções encapsuladas

Redis e Memcached oferecem mecanismos especializados de acesso em memória. Não dispensam a análise do padrão de acesso, organização dos dados e comportamento operacional.

## 8. Arquitetura de referência adaptada ao ambiente

Uma arquitetura de referência é ponto de partida. Redis pode ser apropriado para aplicações web, enquanto workloads como leitura biométrica podem exigir controle mais fino do layout e da alocação local. A decisão depende das restrições concretas, não de uma regra universal.

## 9. Rede e armazenamento no tempo de resposta

Round trips, acesso a dados e processamento contribuem para a latência ponta a ponta. Projetar essas dimensões conjuntamente.

## Aprofundamentos autorais

Exemplos hipotéticos, não benchmarks ou descrições verificadas da infraestrutura interna da Google.

### Orçamento de latência

```mermaid
flowchart LR
    U[Cliente] --> A[Aplicação]
    A --> C[Cache remoto]
    A --> D[Banco]
    D --> S[Storage]
```

O diagrama mostra dependências, não sequência obrigatória. Para chamadas sequenciais, custo aproximado de rede = número de round trips × RTT, quando RTT é constante. Dez chamadas de 30 ms somam 300 ms de rede; uma chamada agrupada soma 30 ms, excluindo processamento, transferência e conexão. Chamadas paralelas têm comportamento diferente e podem aumentar carga. Não somar percentis de componentes para estimar p99 ponta a ponta.

### Compressão

Payload de 1 MB decimal comprimido para 250 KB reduz 75% do volume. Em um enlace hipotético de 100 Mbit/s, transferência ideal cai de 80 ms para 20 ms. O ganho de 60 ms deve superar o custo adicional de compressão e descompressão no caminho crítico. RTT não desaparece. Dados já comprimidos e payloads pequenos podem não compensar. Medir com dados representativos.

### Padrões de armazenamento

| Estratégia | Benefício | Custo |
| --- | --- | --- |
| Índices | Consultas mais eficientes | Espaço e amplificação de escrita |
| Desnormalização | Menos joins e consultas | Sincronização e redundância |
| Projeção de leitura | Acesso especializado | Atraso e reconstrução |
| Cache | Menor acesso à origem | Invalidação, memória e misses |
| Batching | Menos round trips | Espera e payload maior |

HDD sofre com seek e latência rotacional; SSD elimina esses movimentos mecânicos, mas possui limites de IOPS, throughput, latência e endurance. Avaliar acesso aleatório versus sequencial, tamanho de operação e proporção leitura/escrita.

### Cache local versus remoto

Cache local evita round trips externos, mas replica memória e dificulta coerência entre instâncias. Redis ou Memcached permitem compartilhar dados entre instâncias, mas adicionam rede, serialização e dependência operacional. Redis oferece estruturas de dados e opções de persistência; Memcached é tipicamente cache volátil. Nenhum substitui automaticamente a fonte de verdade.

Exemplo: 10.000 leituras/s e hit ratio de 95% resultam em 500 misses/s, assumindo uma consulta à origem por miss e ausência de outros acessos. Com cache de 1 ms e custo adicional de origem de 20 ms por miss, média simplificada = 1 + 0,05 × 20 = 2 ms. Não representa p95/p99 nem inclui preenchimento, filas ou falhas.

### Java e acesso a dados

Evitar N+1 em consultas ORM quando o padrão de acesso permite fetch join, projeção ou carregamento em lote. Um fluxo com uma consulta de orders e 100 consultas de detalhes pode gerar 101 round trips ao banco. Uma consulta agrupada pode reduzir esse custo, mas deve considerar cardinalidade, paginação e volume retornado. Medir com tracing, planos de execução e testes de carga.

### Resiliência e segurança

Cache miss não deve ser confundido com falha do cache. Avaliar TTL, invalidação, cache stampede, limites de memória e proteção da origem. Duplicação exige definir fonte de verdade e tolerância a dados desatualizados. Dados biométricos exigem proteção específica e minimização; controle local de memória não garante segurança por si só.

## Checklist

- [ ] Caracterizar RTT e chamadas sequenciais.
- [ ] Avaliar compressão com payloads reais.
- [ ] Identificar perfil de leitura e escrita.
- [ ] Dimensionar IOPS, throughput e memória.
- [ ] Justificar duplicação e definir consistência.
- [ ] Avaliar cache local versus remoto.
- [ ] Medir latência ponta a ponta e percentis.

## Perguntas de revisão

1. Como round trips influenciam o caminho crítico?
2. Quando compressão pode piorar latência?
3. Por que capacidade de disco não equivale a desempenho?
4. Quando duplicar dados é racional?
5. Quais trade-offs existem entre cache local e remoto?
6. Como o workload altera a escolha de armazenamento?

## Desafio prático

Uma API realiza 12 chamadas sequenciais com RTT de 5 ms, transfere 1 MB por resposta em enlace de 100 Mbit/s e recebe 10.000 leituras/s. Calcule o custo idealizado de rede e transferência, avalie compressão para 250 KB e um cache com hit ratio de 95%. Explique como validar ganhos e preservar consistência.

## Síntese

> Rede e armazenamento devem ser projetados juntos: o custo de mover e acessar dados determina o comportamento do sistema sob carga.

## Conexões

- [Aula 01 — Apresentação e Fundamentos](./aula-01-apresentacao-e-fundamentos.md)
- [System Design na Prática — Serverless](../tema-02-system-design-na-pratica/aula-12-serverless.md)
- [System Design na Prática — Métricas e Monitoramento](../tema-02-system-design-na-pratica/aula-13-metricas-e-monitoramento.md)

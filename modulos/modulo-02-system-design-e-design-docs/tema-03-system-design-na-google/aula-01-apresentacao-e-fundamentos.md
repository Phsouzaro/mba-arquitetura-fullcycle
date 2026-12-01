# Aula 01 — Apresentação e Fundamentos

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 03 — System Design na Google

## Objetivo

Compreender software, workload e ambiente como dimensões do comportamento de sistemas em escala, considerando falhas, memória, sincronização e custos acumulativos.

## 1. Três variáveis centrais

Software define a lógica; workload define a carga; ambiente estabelece as restrições da plataforma. O mesmo código pode apresentar comportamentos diferentes conforme a carga e a infraestrutura.

## 2. Ambiente como variável de comportamento

On-premises, cloud, multicloud e híbrido apresentam diferentes condições de latência, isolamento, recursos, operação e custo. Uma migração não preserva automaticamente desempenho ou disponibilidade.

## 3. Falha como premissa

Em escala, falhas devem ser consideradas parte da operação. Projetar para falhas significa avaliar como preservar valor quando componentes degradam ou deixam de funcionar.

## 4. Resiliência e contingência

Planejar alternativas antes da implementação: contenção de impacto, degradação controlada e recuperação. Preservar uma experiência aceitável sem violar invariantes de negócio.

## 5. Memória como recurso limitado

Dados desnecessários aumentam consumo de RAM, pressão sobre processamento e custo. Justificar a permanência de dados em memória pelo valor que entregam.

## 6. Armazenamento como decisão arquitetural

Selecionar o que precisa permanecer em memória para o processamento corrente. Distinguir dados essenciais de dados supérfluos e avaliar custo, desempenho e complexidade.

## 7. Acesso previsível à memória

Organização e padrões de acesso influenciam o custo de localizar, ordenar e recompor dados. Em escala, trabalho repetido pode se tornar um gargalo.

## 8. Efeitos acumulativos

Avaliar o custo total sob carga, e não somente o custo unitário de uma operação. Pequenos custos repetidos em requests, threads e nós podem ser relevantes.

## 9. Lock, unlock e mutex

Sincronização protege estado compartilhado, mas introduz overhead e potencial contenção. Utilizar bloqueios onde a proteção compensa seu custo, sem sacrificar correção.

## 10. Divisão de responsabilidades

Separar responsabilidades facilita localizar gargalos, limitar propagação de falhas, controlar memória e evoluir componentes. A separação não exige necessariamente serviços distribuídos.

## Aprofundamentos autorais

Os exemplos abaixo são complementos conceituais, não medições ou descrições verificadas da infraestrutura interna da Google.

### Modelo de comportamento

```mermaid
flowchart TD
    S[Software] --> B[Comportamento do sistema]
    W[Workload] --> B
    A[Ambiente] --> B
    B --> P[Desempenho]
    B --> R[Resiliência]
    B --> C[Custo]
```

### Custo acumulativo de CPU

Exemplo hipotético: 100.000 requests/s, 20 operações de sincronização por request, custo médio de CPU de 100 ns por operação. O custo agregado é 100.000 × 20 × 100 ns = 0,2 CPU-segundo por segundo, equivalente a 20% de um núcleo idealizado. Em um dia, 17.280 CPU-segundos, ou 4,8 CPU-horas. Isso não representa latência de parede nem inclui espera por contenção. Custos reais dependem de hardware, JVM, escalonamento e concorrência.

### Memória em escala

Um milhão de registros com 200 bytes adicionais consomem 200 MB decimais por réplica; em 10 réplicas, 2 GB. Cabeçalhos de objetos, alinhamento, índices e estruturas auxiliares podem aumentar o consumo real. Em Java, avaliar alocação, live set, pressão de GC e localidade de cache. Acesso sequencial a arrays pode favorecer localidade em comparação com estruturas encadeadas, mas a escolha depende das operações exigidas.

### Sincronização em Java

```java
final class Counter {
    private final java.util.concurrent.atomic.AtomicLong value =
        new java.util.concurrent.atomic.AtomicLong();

    long increment() {
        return value.incrementAndGet();
    }
}
```

Exemplo ilustrativo de contador atômico local. AtomicLong não elimina contenção nem coordena processos distribuídos. LongAdder pode favorecer throughput de contadores muito disputados, mas sum() não é snapshot atômico durante atualizações concorrentes. Não substituir locks que protegem invariantes compostas por operações atômicas isoladas.

### Trade-offs de divisão de responsabilidades

| Estratégia | Benefício | Custo |
| --- | --- | --- |
| Reduzir seção crítica | Menor tempo de retenção do lock | Exige preservar invariantes |
| Particionar estado | Menor contenção entre chaves | Distribuição desigual e coordenação |
| Processamento em lote | Amortiza overhead | Latência e memória adicionais |
| Separar componentes | Isolamento e evolução | Interfaces e possível custo de rede |

### Resiliência

Timeouts, circuit breakers, bulkheads e fallback são alternativas a avaliar. Retries precisam de limites, backoff e idempotência; podem amplificar sobrecarga. Fallback deve respeitar requisitos de consistência. Medir impacto com testes de carga e falha.

## Checklist

- [ ] Caracterizar software, workload e ambiente.
- [ ] Identificar falhas e contingências.
- [ ] Justificar dados mantidos em memória.
- [ ] Avaliar custo acumulado e contenção.
- [ ] Preservar invariantes ao otimizar.
- [ ] Medir antes e depois das mudanças.

## Perguntas de revisão

1. Por que o mesmo software pode se comportar diferentemente em cloud?
2. Como falha como premissa altera o design?
3. Qual o custo de dados supérfluos em RAM?
4. Como localidade de memória influencia processamento?
5. Qual a diferença entre overhead de CPU e espera por lock?
6. Quando separar responsabilidades pode aumentar custo?

## Desafio prático

Uma aplicação Java recebe 50.000 requests/s e mantém dois milhões de registros em cada uma de oito réplicas. Cada registro possui 128 bytes dispensáveis. Cada request realiza dez operações de sincronização com custo hipotético de CPU de 200 ns. Calcule a memória adicional agregada e o custo de CPU por segundo. Proponha uma otimização e explique como validar que ela preserva correção e resiliência.

## Síntese

> Em escala, o comportamento resulta da interação entre software, carga e ambiente; custos pequenos e falhas precisam ser considerados desde o design.

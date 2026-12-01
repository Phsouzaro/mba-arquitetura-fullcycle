# Aula 06 — ACL

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Reduzir o acoplamento do checkout a uma única gateway de pagamento, preservando a confirmação síncrona e as premissas de consistência da venda.

## 1. Problema herdado da gateway única

Uma dependência externa obrigatória pode interromper as vendas mesmo quando o restante do sistema está saudável. A disponibilidade deve ser avaliada pelo resultado de negócio, não apenas pelo estado dos componentes internos.

## 2. Anti-Corruption Layer

A ACL protege o domínio dos contratos, modelos e particularidades dos provedores externos. O checkout utiliza uma interface interna estável, enquanto a camada de integração traduz requisições, respostas e falhas.

## 3. Gerenciamento centralizado de disponibilidade

No desenho da aula, a camada intermediária também concentra a seleção de provedores, a ordem de tentativa e a política de fallback. Assim, o checkout não precisa conhecer cada integração.

## 4. Redundância e fallback síncrono

A ACL tenta uma gateway e, diante de falha que permita uma nova tentativa segura, avança para a próxima opção. A decisão permanece no fluxo síncrono. O ganho de disponibilidade pode vir acompanhado de maior latência.

```mermaid
flowchart TD
    C[Checkout] --> A[ACL / serviço interno de pagamento]
    A --> G1[Gateway 1]
    G1 --> D1{Resultado}
    D1 -->|Aprovado| S[Retornar aprovação]
    D1 -->|Fallback seguro| G2[Gateway 2]
    G2 --> D2{Resultado}
    D2 -->|Aprovado| S
    D2 -->|Fallback seguro| G3[Gateway 3]
    G3 --> D3{Resultado}
    D3 -->|Aprovado| S
    D1 -->|Recusa definitiva ou resultado incerto| R[Não confirmar compra]
    D2 -->|Recusa definitiva ou resultado incerto| R
    D3 -->|Sem aprovação| R
```

Diagrama autoral com a distinção de segurança entre falhas elegíveis para fallback e resultados ambíguos.

## 5. Por que fila não resolve o pagamento

Diferentemente do e-mail, o pagamento determina se a venda pode ser confirmada. Transferir a autorização para uma fila alteraria o contrato de confirmação imediata e introduziria incerteza na reserva de estoque. Mensageria pode auxiliar tarefas posteriores, mas não substitui a decisão síncrona exigida neste cenário.

## 6. Consistência versus disponibilidade

A redundância melhora a disponibilidade prática do pagamento, sem abandonar a exigência de confirmação confiável. A venda não deve ser confirmada sem aprovação e consolidação das invariantes do domínio. A escolha de consistência no estoque permanece; a redundância de gateways não é, por si só, uma aplicação do teorema CAP.

## 7. Trade-offs

| Ganho | Custo ou risco |
| --- | --- |
| Isolamento dos contratos externos | Manutenção de adapters |
| Redundância de provedores | Complexidade de roteamento |
| Maior chance de concluir o pagamento | Latência acumulada de fallback |
| Política centralizada | Nova dependência crítica na camada de integração |

## 8. Aprofundamentos autorais

As propostas seguintes complementam a aula, sem estabelecer decisões definitivas.

### ACL versus orquestração

A ACL traduz modelos e protege o domínio. A política de seleção, circuit breaker e fallback pode ser implementada por um orquestrador de pagamentos junto à ACL, mantendo responsabilidades distintas.

### Contrato interno ilustrativo em Java

```java
public interface PaymentProvider {
    PaymentResult authorize(PaymentRequest request);
}

enum PaymentStatus {
    APPROVED,
    DECLINED,
    NOT_PROCESSED,
    UNKNOWN
}
```

Cada adapter traduz o contrato externo para o modelo interno. NOT_PROCESSED deve representar evidência confiável de que não houve autorização, e não simplesmente uma exceção de rede. O contrato é conceitual, não uma implementação executada.

### Fallback seguro

| Resultado | Conduta a avaliar |
| --- | --- |
| Aprovação | Encerrar tentativas e consolidar compra |
| Recusa definitiva | Respeitar a recusa; não contornar controles do emissor |
| Falha comprovadamente anterior ao processamento | Avaliar próximo provedor |
| Timeout ou resultado desconhecido | Reconciliar antes de tentar outro provedor |

Um timeout pode ocorrer após a autorização. Repetir a cobrança em outra gateway pode duplicar pagamentos. Chaves de idempotência por provedor não garantem deduplicação entre provedores distintos. Persistir tentativas, referências e estados, e definir reconciliação e compensação.

### Orçamento de latência

Exemplo hipotético: primeira tentativa falha após 400 ms, segunda após 300 ms e terceira aprova em 500 ms. O pagamento consome 1.200 ms, sem contar overhead. Definir deadline global, timeouts por tentativa e circuit breakers para evitar exceder o orçamento do checkout. Health checks não garantem sucesso de uma autorização.

### Disponibilidade teórica

Com três gateways de 99% de disponibilidade, independentes, e fallback sempre possível, a probabilidade de pelo menos uma estar disponível seria 1 - (0,01)^3 = 99,9999%. Isso não é uma previsão de sucesso de pagamentos: falhas correlacionadas, emissor compartilhado, deadline, recusas e indisponibilidade da ACL reduzem o benefício real.

### Observabilidade e segurança

Monitorar latência por provedor, aprovação, recusas, resultados desconhecidos, fallback e reconciliação. Evitar registrar dados sensíveis de cartão. A camada de integração também precisa de redundância e capacidade adequadas.

## 9. Checklist

- [ ] Proteger o domínio dos contratos externos.
- [ ] Definir política de seleção e fallback seguro.
- [ ] Preservar confirmação síncrona e consistência do estoque.
- [ ] Tratar resultados ambíguos sem duplicar cobranças.
- [ ] Definir orçamento de latência e monitoramento.
- [ ] Avaliar falhas correlacionadas e disponibilidade da ACL.

## 10. Perguntas de revisão

1. Por que a gateway única compromete o resultado de negócio?
2. Qual a responsabilidade original da ACL?
3. Por que fila não substitui a autorização síncrona neste cenário?
4. Quando um fallback pode gerar cobrança duplicada?
5. Como limitar a latência acumulada de múltiplas tentativas?
6. Por que múltiplos provedores não garantem disponibilidade total?

## Desafio prático

A gateway 1 sofre timeout após receber a solicitação. A gateway 2 está saudável e o usuário disputa o último ingresso. Proponha uma estratégia que preserve estoque, evite cobrança duplicada e respeite o objetivo de confirmação imediata. Explique o que fazer quando não for possível obter uma resposta conclusiva dentro do deadline.

## Síntese

> Isolar integrações externas e adicionar redundância reduz fragilidade, mas não elimina a necessidade de controlar falhas ambíguas, latência e consistência.

## Conexões

- [Aula 01 — Premissas](./aula-01-premissas.md)
- [Aula 03 — Discutindo Modelagem](./aula-03-discutindo-modelagem.md)
- [Aula 04 — Modelagem 2](./aula-04-modelagem-2.md)
- [Aula 05 — Sequencing](./aula-05-sequencing.md)
- [Circuit Breaker](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-03-circuit-breaker.md)

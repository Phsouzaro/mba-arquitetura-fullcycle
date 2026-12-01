# Aula 03 — Discutindo Modelagem

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Avaliar criticamente a modelagem inicial do checkout de ingressos, identificando trade-offs, dependências críticas e custos acumulados no fluxo síncrono.

## 1. Trade-offs como critério de prontidão

Uma solução não está suficientemente compreendida enquanto suas vantagens, desvantagens e riscos operacionais não forem explicitados. Funcionar no caminho feliz não basta: é necessário avaliar o comportamento sob carga, falhas e degradação.

## 2. Responsabilidade pelo resultado de negócio

A disponibilidade isolada de um componente não representa necessariamente a disponibilidade da funcionalidade de compra. Se o sistema responde, mas a gateway impede a conclusão das vendas, o resultado de negócio continua comprometido.

## 3. Gateway como ponto único de falha

Na modelagem inicial, a gateway é uma dependência obrigatória sem alternativa apresentada. Sua indisponibilidade impede a conclusão do checkout.

## 4. Caminho crítico e latência acumulada

O caminho crítico compreende as etapas necessárias para entregar o resultado esperado. Na versão inicial, operações sequenciais síncronas acumulam seus tempos de execução.

```mermaid
flowchart TD
    A[Solicitar compra] --> B[Verificar disponibilidade]
    B --> C[Gerar ordem de serviço]
    C --> D[Gateway de pagamento]
    D --> E{Aprovado?}
    E -->|Não| F[Não emitir ingresso]
    E -->|Sim| G[Gerar código único]
    G --> H[Gerar QR Code]
    H --> I[Enviar e-mail]
    I --> J[Confirmar ao usuário]
    classDef risk fill:#fee2e2,stroke:#dc2626,color:#111827
    class D,G,H,I risk
```

## 5. Geração do código do ingresso

A exigência de um código curto, não sequencial e único permanece válida. Entretanto, consultar o banco e repetir tentativas em caso de colisão pode acrescentar round trips e processamento ao caminho síncrono. Sob alta concorrência, esses custos merecem avaliação.

## 6. QR Code e e-mail

Gerar uma imagem de QR Code consome recursos computacionais. Enviar e-mail envolve uma integração externa cuja latência pode variar. Nenhuma dessas operações determina a aprovação do pagamento, embora a apresentação do ingresso seja uma funcionalidade core.

## 7. Leitura crítica do desenho

| Elemento | Risco introduzido | Impacto no negócio |
| --- | --- | --- |
| Gateway | Dependência externa obrigatória | Interrupção das vendas |
| Código único | Consultas e colisões | Aumento da latência |
| QR Code | Processamento adicional | Maior tempo de resposta |
| E-mail | Espera por integração externa | Lentidão ou falha percebida no checkout |

O refinamento deve reduzir o caminho crítico e separar tarefas que não precisam determinar a confirmação da compra.

## 8. Aprofundamentos autorais — hipóteses para avaliação

As alternativas seguintes não representam decisões já tomadas na aula.

### Orçamento de latência

Exemplo hipotético de tempos sequenciais, sem considerar filas, retries ou overhead adicional:

| Etapa | Tempo ilustrativo |
| --- | ---: |
| Disponibilidade | 20 ms |
| Ordem de serviço | 30 ms |
| Gateway | 600 ms |
| Código | 40 ms |
| QR Code | 80 ms |
| E-mail | 350 ms |
| Total | 1.120 ms |

Se o e-mail e a renderização da imagem puderem sair do caminho crítico sem violar o contrato de entrega, o total ilustrativo cai para 690 ms. Isso não é uma medição real; percentis de latência também não devem ser somados diretamente como se fossem observações da mesma requisição.

### Disponibilidade ponta a ponta

Para duas dependências obrigatórias em série, com disponibilidades hipotéticas de 99,9% e 99%, sob hipótese de independência e mesma janela de medição, a disponibilidade conjunta seria 0,999 × 0,99 = 98,901%. Falhas correlacionadas e outros componentes alteram esse cálculo.

### Código único e concorrência

Uma consulta prévia de existência não garante unicidade sob concorrência. Uma restrição UNIQUE no banco pode proteger a invariante, acompanhada de geração aleatória segura e tratamento de colisões. Pré-geração de códigos é uma alternativa a avaliar, não uma decisão definitiva.

### Redução do caminho crítico

```mermaid
flowchart LR
    A[Checkout] --> B[Pagamento e consolidação durável]
    B --> C[Confirmação]
    B -.-> D[Trabalho pós-compra]
    D --> E[E-mail]
    D --> F[Renderização do QR Code se o contrato permitir]
```

A emissão durável e o acesso ao ingresso devem respeitar as premissas de negócio. A renderização da imagem pode ser separada da criação do identificador quando o contrato permitir. Eventos duráveis, outbox e consumidores idempotentes são alternativas para avaliar.

### Resiliência da gateway

Timeouts e circuit breaker podem limitar o impacto da falha, mas não tornam uma gateway indisponível capaz de aprovar pagamentos. Uma segunda gateway pode reduzir dependência, porém acrescenta complexidade de roteamento, reconciliação e risco de cobrança duplicada. Um resultado ambíguo não deve ser tratado automaticamente como recusa.

## 9. Checklist

- [ ] Identificar o caminho crítico da compra.
- [ ] Definir o indicador de sucesso ponta a ponta.
- [ ] Identificar dependências obrigatórias e modos de falha.
- [ ] Medir latência por etapa e da operação completa.
- [ ] Preservar unicidade do código e consistência do estoque.
- [ ] Avaliar quais efeitos podem sair do fluxo síncrono.
- [ ] Registrar trade-offs antes de aprovar a solução.

## 10. Perguntas de revisão

1. Por que o caminho feliz não é suficiente para aprovar uma arquitetura?
2. Como uma gateway indisponível afeta o resultado de negócio?
3. O que caracteriza o caminho crítico?
4. Como colisões de códigos podem aumentar a latência?
5. Por que o envio de e-mail é candidato a processamento assíncrono?
6. Quais requisitos precisam ser preservados ao separar a geração do QR Code?
7. Por que um circuit breaker não resolve sozinho a indisponibilidade de pagamentos?

## Desafio prático

A gateway aprovou o pagamento, mas o serviço de e-mail está indisponível e a geração de QR Code está lenta. Proponha uma evolução do fluxo que preserve confirmação, consistência do estoque e acesso ao ingresso. Explique quais etapas permanecem síncronas, como recuperar efeitos pendentes e quais novos trade-offs surgem.

## Síntese

> Uma arquitetura precisa ser avaliada pelo resultado de negócio, pelo comportamento diante de falhas e pelos custos acumulados no caminho crítico, não apenas por funcionar no cenário ideal.

## Conexões

- [Aula 01 — Premissas](./aula-01-premissas.md)
- [Aula 02 — Modelagem Inicial](./aula-02-modelagem-inicial.md)
- [Circuit Breaker](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-03-circuit-breaker.md)
- [Sequencing](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-04-sequencing.md)
- [Arquitetura Baseada em Eventos](../../modulo-01-fundamentos-arquitetura-solucao/tema-04-design-patterns-2/aula-06-arquitetura-baseada-em-eventos.md)

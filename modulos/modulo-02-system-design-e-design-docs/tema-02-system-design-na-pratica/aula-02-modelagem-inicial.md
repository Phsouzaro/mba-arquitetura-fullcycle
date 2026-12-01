# Aula 02 — Modelagem Inicial

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Transformar as premissas do sistema de ingressos em uma primeira representação ponta a ponta do checkout, identificando decisões e efeitos posteriores à aprovação do pagamento.

## 1. Representação inicial

O desenho inicial explicita atores, etapas e decisões. Múltiplos usuários podem iniciar compras concorrentes, embora esta versão ainda não modele os mecanismos de coordenação do estoque.

```mermaid
flowchart TD
    U1[Usuário A] --> C[Solicitar compra]
    U2[Usuário B] --> C
    C --> D{Ingresso disponível?}
    D -->|Não| X[Não prosseguir]
    D -->|Sim| O[Gerar ordem de serviço]
    O --> G[Gateway de pagamento]
    G --> P{Pagamento aprovado?}
    P -->|Não| F[Não emitir ingresso]
    P -->|Sim| I[Gerar código do ingresso]
    I --> Q[Produzir QR Code]
    Q --> E[Enviar e-mail de confirmação]
```

O diagrama representa a sequência lógica da aula, não uma implementação pronta para produção.

## 2. Fluxo de compra

1. O usuário solicita a compra.
2. O sistema verifica a disponibilidade do ingresso.
3. Uma ordem de serviço é gerada.
4. A requisição é enviada à gateway de pagamento.
5. O retorno da gateway determina se o fluxo pode avançar.
6. Após aprovação, são gerados o código do ingresso e o QR Code, e enviado o e-mail de confirmação.

A cadeia inicial é síncrona, em consonância com a premissa de confirmação imediata.

## 3. Gateway de pagamento

A gateway é uma dependência externa responsável por processar a tentativa de pagamento e retornar seu resultado. O sistema não deve presumir aprovação antes desse retorno.

```mermaid
sequenceDiagram
    actor U as Usuário
    participant S as Sistema de ingressos
    participant G as Gateway de pagamento
    U->>S: Solicitar compra
    S->>S: Verificar disponibilidade
    alt Disponível
        S->>S: Gerar ordem de serviço
        S->>G: Solicitar pagamento
        G-->>S: Resultado
        alt Aprovado
            S->>S: Gerar código e QR Code
            S->>S: Enviar e-mail
            S-->>U: Compra confirmada
        else Não aprovado
            S-->>U: Compra não confirmada
        end
    else Indisponível
        S-->>U: Compra não realizada
    end
```

## 4. Efeitos pós-aprovação

| Etapa | Responsabilidade |
| --- | --- |
| Código do ingresso | Identificar o ingresso emitido, com formato curto e não sequencial |
| QR Code | Viabilizar a apresentação do ingresso |
| E-mail | Comunicar a confirmação ao comprador |

O código nasce como consequência da aprovação, não como evidência antecipada de uma compra concluída. O e-mail não participa da autorização do pagamento.

## 5. Limites da modelagem inicial

O desenho é propositalmente simples. Ainda não resolve a disputa concorrente pelo estoque, nem detalha falhas, bloqueios ou inconsistências entre etapas. Seu valor está em tornar o fluxo visível para que possa ser criticado e refinado.

## 6. Aprofundamentos autorais — hipóteses para próximas iterações

Os cenários abaixo são complementos de estudo, não decisões estabelecidas pela aula.

### Concorrência

Verificar disponibilidade não equivale a reservar estoque. Dois usuários podem observar o último ingresso disponível antes que qualquer um conclua a venda.

```mermaid
sequenceDiagram
    participant A as Compra A
    participant B as Compra B
    participant E as Estoque
    A->>E: Consultar disponibilidade
    E-->>A: 1 disponível
    B->>E: Consultar disponibilidade
    E-->>B: 1 disponível
    Note over A,B: Ambas observaram o mesmo ingresso
```

Uma futura versão deve definir uma operação atômica de reserva ou alocação e preservar a invariante de não vender o mesmo ingresso duas vezes.

### Falhas entre pagamento e emissão

A aprovação externa não garante que a persistência local ou a emissão tenham ocorrido. Um timeout também não equivale necessariamente a uma recusa. É necessário investigar idempotência, estados persistidos, reconciliação e compensação, sem assumir uma transação única entre banco e gateway.

### E-mail e caminho crítico

A notificação pode ser candidata a processamento assíncrono, desde que a compra e o ingresso já estejam confirmados de maneira durável e o usuário consiga acessá-los independentemente do e-mail. Uma falha de envio não deveria, por si só, invalidar uma venda consolidada.

### Exemplo conceitual de estados

```mermaid
stateDiagram-v2
    [*] --> Pendente
    Pendente --> Confirmada: pagamento e emissão consolidados
    Pendente --> Recusada: recusa definitiva
    Pendente --> EmReconciliacao: resultado ambíguo
    EmReconciliacao --> Confirmada: sucesso verificado e emissão consolidada
    EmReconciliacao --> Recusada: falha definitiva
```

Modelo ilustrativo para discussão, não uma especificação completa de estados ou compensações.

## 7. Checklist de revisão

- [ ] O fluxo representa todos os passos da compra?
- [ ] A decisão de aprovação está explícita?
- [ ] Código e QR Code são emitidos após aprovação?
- [ ] A comunicação por e-mail está separada da decisão de pagamento?
- [ ] Os pontos de concorrência e dependências externas estão identificados?
- [ ] As lacunas do desenho inicial foram registradas sem confundi-las com soluções já definidas?

## 8. Perguntas de revisão

1. Por que representar múltiplos usuários desde o primeiro desenho?
2. Qual é a sequência inicial do checkout?
3. Qual o papel da gateway de pagamento?
4. Por que o código do ingresso só é gerado após aprovação?
5. Por que o e-mail não deve decidir a compra?
6. Qual risco existe entre verificar disponibilidade e consolidar a venda?

## Desafio prático

Imagine que a gateway aprovou o pagamento, mas a aplicação falhou antes de emitir o ingresso. Identifique quais informações precisam ser preservadas para recuperar o fluxo sem cobrar novamente. Compare esse cenário com uma falha apenas no envio de e-mail.

## Síntese

> A modelagem inicial torna o fluxo de compra compreensível e revela os pontos que precisam de refinamento. Ela não pretende resolver antecipadamente todos os problemas de concorrência e falha.

## Conexões

- [Aula 01 — Premissas](./aula-01-premissas.md)
- [Requisitos não funcionais e teorema CAP](../tema-01-system-design/aula-07-requisitos-nao-funcionais-e-teorema-cap.md)
- [Compras por segundo](../tema-01-system-design/aula-11-compras-por-segundo.md)

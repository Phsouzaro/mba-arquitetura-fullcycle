# Aula 00 — Próximos passos

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 02 — System Design na Prática

## Objetivo

Usar as estimativas de capacidade para orientar o desenho de uma venda de ingressos e revisar o modelo de dados à medida que surgem restrições.

## 1. Da estimativa à pergunta de projeto

Uma taxa de compras por segundo ajuda a dimensionar o caminho de escrita. Ela diz pouco sobre quantas pessoas disputam o mesmo ingresso. É preciso distinguir navegação, tentativas de reserva e vendas concluídas. Uma tentativa recusada também ocupa recursos.

Se o tráfego se concentra em um evento popular, dividir os dados apenas pelo evento pode concentrar as escritas justamente quando mais precisamos distribuí-las.

## 2. O desenho e os dados evoluem juntos

Em uma sessão com lugares marcados, a combinação de sessão e cadeira identifica o recurso em disputa. Em um setor de acesso livre, a condição relevante pode ser a quantidade restante. Mudar essa regra altera o modelo, a operação de reserva e a estratégia de concorrência.

É possível começar pelo fluxo da API e descobrir os dados necessários ou esboçar o modelo e encontrar limitações no fluxo. A cada iteração, vale simular uma operação completa, inclusive a rejeição de uma tentativa concorrente.

## Aprofundamento autoral

Imagine um pico de 600 tentativas por segundo. Se 80% se concentram em uma sessão, são 480 tentativas por segundo nessa sessão. Uma distribuição uniforme por 60 sessões sugeriria apenas 10 por segundo em cada uma. A média esconderia uma diferença de 48 vezes.

Para lugares marcados, um primeiro protótipo pode tentar a seguinte transição em um banco relacional com chave única por sessão e cadeira.

```sql
UPDATE lugar
SET estado = 'RESERVADO', reserva_id = :reserva
WHERE sessao_id = :sessao AND cadeira_id = :cadeira
  AND estado = 'LIVRE';
```

Uma linha alterada indica que a transição ocorreu dentro da transação. A confirmação externa deve esperar o commit. Com zero linhas alteradas, a aplicação precisa distinguir lugar inexistente, disputa perdida e eventual repetição da mesma intenção de reserva. A instrução isolada não resolve reenvios nem expiração.

## Checklist

- [ ] Separei tentativas de vendas concluídas.
- [ ] Modelei a unidade que pode sofrer disputa.
- [ ] Testei carga concentrada e distribuída.

## Perguntas de revisão

1. Por que a taxa de compras concluídas pode subestimar a demanda sobre o banco?
2. Como a venda por setor muda a condição necessária para reservar?

## Desafio prático

Simule dois clientes disputando uma cadeira e registre o estado final e a resposta de cada chamada. Repita o teste para duas cadeiras diferentes e compare a espera por bloqueios.

## Síntese

A distribuição da demanda e a regra de exclusividade determinam quais operações precisam ser coordenadas. O modelo de dados evolui com essa descoberta.

## Conexões

[Considerações sobre capacidade](../tema-01-system-design/aula-15-consideracoes.md) · [Índice do tema](./README.md) · [Premissas](./aula-01-premissas.md)

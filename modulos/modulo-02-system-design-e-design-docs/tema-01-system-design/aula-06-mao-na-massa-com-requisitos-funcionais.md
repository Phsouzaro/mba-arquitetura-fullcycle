# Aula 06 — Mão na massa com requisitos funcionais

**Módulo** · 02 — System Design e Design Docs  
**Tema** · 01 — System Design  
**Origem** · Anotações fornecidas. O exercício de validação, o checklist e as perguntas de revisão são complementos autorais.

## Contexto e objetivo

Aplicar a distinção entre funcionalidades centrais e de suporte ao levantamento de requisitos de uma plataforma de venda de ingressos online. Shows, jogos e outros eventos podem concentrar acessos em janelas curtas. Antes de decidir sobre banco, API ou infraestrutura, a equipe precisa saber quais ações o sistema oferece e quais regras deve preservar durante esses picos.

## Funcionalidades centrais

- **Comprar ingressos.** O comprador deve poder selecionar ingressos e concluir a compra. Esse fluxo materializa o valor da plataforma e orienta decisões posteriores sobre capacidade, modelagem e transações.
- **Apresentar e validar o ingresso na entrada.** O comprador deve conseguir recuperar e exibir o ingresso adquirido. A equipe de acesso precisa validar se ele dá direito de entrada no evento. Esse fluxo continua depois da confirmação do pagamento e tem seu próprio momento crítico, a chegada do público ao local.
- **Gerenciar eventos como parceiro.** Organizações parceiras devem poder cadastrar, administrar e publicar os eventos que estarão à venda. Uma liga esportiva, por exemplo, usa essa capacidade para disponibilizar suas partidas. O levantamento precisa representar tanto a operação dos organizadores quanto a experiência dos compradores.

## Funcionalidades de suporte

- **Processar pagamento e dividir o valor arrecadado.** O sistema deve cobrar pela compra e aplicar as regras de repasse entre o parceiro e a plataforma. O *split* exige identificar quanto cabe a cada parte e permitir a conciliação entre compra, cobrança e repasses.
- **Buscar eventos anunciados.** O comprador deve poder localizar partidas, shows ou sessões disponíveis. Evento, data, local e categoria são exemplos de critérios que podem orientar a navegação e os contratos de consulta.
- **Exibir lugares disponíveis em um mapa.** Em eventos com lugares marcados, o comprador escolhe uma posição específica. O sistema deve representar a disponibilidade por setor, fileira ou cadeira conforme o local e manter o estado exibido coerente durante a navegação. O mapa faz parte do fluxo de seleção do ingresso.

## Regra funcional sob concorrência

O sistema deve impedir que mais de uma pessoa compre o mesmo assento para o mesmo evento. Em um lote sem assentos marcados, o equivalente é limitar o total vendido ao estoque disponível. Essas regras descrevem resultados observáveis do negócio. O pico de demanda aumenta a frequência de tentativas simultâneas e torna mais importante verificar se as regras continuam valendo.

Se duas pessoas selecionarem o mesmo assento enquanto ele ainda aparece como disponível, a seleção de ambas pode anteceder qualquer confirmação. A operação de compra precisa verificar a disponibilidade no momento em que o sistema assume o compromisso com o comprador. Questões sobre reserva temporária, expiração e consistência devem ser aprofundadas com base nessa regra.

## Do levantamento às decisões de design

O quadro inicial deve cobrir a oferta criada pelos parceiros, a descoberta do evento, a seleção, a compra com divisão do pagamento e o uso do ingresso na entrada. Essa visão permite identificar quais fluxos precisam de estimativas próprias, quais operações terão contratos de API e quais dados sustentam a disponibilidade e o direito de entrada. Detalhes como a duração de uma reserva e o comportamento diante de um pagamento confirmado fora do prazo ficam como perguntas a validar com o negócio.

## Exercício de validação

*Complemento autoral.*

| Cenário | Resultado esperado |
| --- | --- |
| Um parceiro publica uma partida com lugares marcados. | O evento passa a aparecer na busca e os compradores podem consultar os lugares disponíveis no mapa. |
| Dois compradores tentam concluir a compra do mesmo assento ao mesmo tempo. | No máximo uma compra é confirmada para aquele assento. A outra tentativa recebe uma indicação clara de indisponibilidade. |
| Uma compra paga está sujeita a split. | O sistema registra a cobrança e a divisão prevista, com informação suficiente para relacionar cada repasse à compra. |
| O comprador chega ao evento. | Ele consegue recuperar o ingresso, e a operação de entrada consegue validar seu direito de acesso àquele evento. |

## Checklist

*Complemento autoral.*

- [ ] O fluxo cobre a publicação, a descoberta, a compra e a entrada no evento?
- [ ] As responsabilidades do comprador, do parceiro e da operação de acesso estão claras?
- [ ] O pagamento com split pode ser conciliado com a compra?
- [ ] A disponibilidade aparece no nível de detalhe necessário para selecionar um lugar?
- [ ] A regra de estoque pode ser verificada em compras simultâneas?

## Perguntas de revisão

*Complemento autoral.*

1. Por que apresentar o ingresso na entrada é uma funcionalidade central?
2. Como o gerenciamento de eventos por parceiros sustenta a oferta da plataforma?
3. Por que cobrar e dividir o valor arrecadado são requisitos distintos?
4. Qual é a diferença entre exibir um assento como disponível e confirmar sua compra?
5. Como a regra de venda única muda quando o evento usa lotes sem lugares marcados?

## Links relacionados

- [Aula 04 — Os seis elementos](./aula-04-os-seis-elementos.md)
- [Aula 05 — Requisitos](./aula-05-requisitos.md)
- [Índice do Tema 01 — System Design](./README.md)
- [Índice do Módulo 02](../README.md)

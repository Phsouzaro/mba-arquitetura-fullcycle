# Aula 04 — Como estruturar uma resposta abrangente

**Módulo:** 02 — System Design e Design Docs  
**Tema:** 05 — Framework para System Design Interview

## Objetivo

Encadear requisitos, capacidade, dados, API, desenho e discussão.

## 1. Do problema ao contrato

Comece pelo que o usuário precisa fazer e pelas garantias indispensáveis. Estime a operação dominante. Modele as entidades e os padrões de acesso antes de definir os contratos que expõem essas operações.

## 2. Do contrato à execução

Trace uma solicitação de ponta a ponta. Depois explore o ponto de maior risco e compare alternativas. Volte aos requisitos se uma estimativa revelar que uma premissa tornou o projeto inviável.

## Aprofundamentos autorais

Reservar uma cadeira requer exclusividade. Com 600 tentativas/s para o mesmo evento, a distribuição por evento pode concentrar carga. Modele sessão, cadeira e reserva. POST /reservas tenta uma transição atômica e retorna conflito se a cadeira já foi tomada. Discuta o vencimento de reservas abandonadas.

## Checklist

- [ ] Consigo ligar o modelo de dados à operação crítica.
- [ ] Consigo justificar a conclusão com uma premissa do cenário e apontar quando ela deixaria de valer.

## Perguntas de revisão

1. Qual estimativa justificaria mudar a chave de particionamento?
2. Onde a exclusividade é garantida?

## Desafio prático

Percorra as seis etapas para uma lista de espera. Mostre como o requisito de ordem altera a API.

## Síntese

Cada etapa deve fornecer uma restrição usada pela etapa seguinte.

## Conexões

[Quais questões você pode esperar?](./aula-03-quais-questoes-voce-pode-esperar.md) · [Índice do tema](./README.md) · [Como praticar as entrevistas de SD sistematicamente](./aula-05-como-praticar-as-entrevistas-de-sd-sistematicamente.md)

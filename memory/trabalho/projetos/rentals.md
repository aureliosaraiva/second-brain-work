---
name: Rentals — integração com a plataforma de originação
type: projeto
role: consultoria arquitetural
status: em discussão
source: "conversa presencial com [[thyago-ranzula-nemeth]], 2026-09-17"
updated: 2026-09-21
---

# Rentals — o que ele decidiu sobre reuso de componentes

Conversa presencial com [[thyago-ranzula-nemeth]] em **17/09/2026**. Rentals tem
hoje uma arquitetura muito diferente da de [[product-loan]], e ele quer integrar,
reaproveitando o máximo de componente existente. A conversa foi sobre o que dá
para reusar e o que não dá.

## O nome do componente mente, e isso trava a conversa

**`loan-application` não é um componente de empréstimo.** Hoje ele é a
**centralização de propostas em geral** — inclusive seguros já está integrado
nele. O nome é resíduo histórico, e o componente **será renomeado em algum
momento**.

Isso importa para quem chega de fora: ler o nome e concluir "não serve para
Rentals, que não é loan" é a leitura errada, e é a que estava bloqueando a
discussão. O critério é o que o componente faz, não como ele se chama.

## O que é agnóstico a loan e dá para reusar direto

Biometria, documento, `persons`, `document`, `asset`. Nenhum deles carrega
premissa de crédito — são capacidades de plataforma que qualquer produto consome.

## A posição dele: Asset é obrigatório, e o motivo não é técnico

**Rentals deve obrigatoriamente usar `asset`.** O argumento não é economia de
implementação — é de produto: com o asset vinculado a `person`, o catálogo fica
fácil de montar, e é isso que sustenta **cross-sell para [[homeequity]]**.

É a mesma tese de [[product-loan]] aplicada a um produto que ainda está fora
dela: reusar não é para escrever menos código, é para o ecossistema de produto da
Creditas existir de fato. Componente compartilhado que ninguém compartilha é só
uma biblioteca com nome bonito.

## Em aberto

Thyago ficou de marcar uma agenda para apresentar a solução de Rentals de ponta a
ponta — combinado para a semana seguinte a 17/09. A pendência está registrada
como tarefa; ver `memory/tarefas.md`.

Nada foi decidido sobre **como** a integração acontece: a conversa estabeleceu o
que dá para reusar e por quê, não o desenho. É [[arquitetura]] em discussão, não
uma decisão tomada.

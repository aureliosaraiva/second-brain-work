---
title: Estratégia backend multi produto (loan-products)
date: 2026-10-16
datetime_madrid: "2026-10-16 15:55"
datetime_brt: "2026-10-16 10:55"
source: notion-meeting-notes
notion_page_id: 3fbed3be185b81cc8a13fda64712a347
notion_url: "https://app.notion.com/p/3fbed3be185b81cc8a13fda64712a347"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 204
raw: _raw/reunioes/2026-10-16_estrategia-backend-multi-produto-loan-products/notion-4712a347.md
raw_id: reu-2026-10-16-estrategia-backend-multi-produto-loan-pr
---

# Estratégia backend multi produto (loan-products)

## Resumo

### Tarefas
- [ ] Criar novo PR no Auto Act Loan com novos offsets para recomeçar do ponto correto
### Progresso
- Discussão sobre controle de offset no Kafka: o offset é global no tópico (contagem de 1 a 1.000 disponível para todos os consumidores), mas o ponteiro de onde cada grupo está é individual por consumidor/GroupedIt
### Bloqueios
- Avaliação de complexidade: deploy entre aplicações leva aproximadamente 15 minutos, questionamento se vale a pena a complexidade da abordagem
- Risco de rollback precisa ser considerado na decisão da estratégia - feature flag pode ser mais rápido nesse cenário

## Transcrição

É, mais ou menos, vou corrigir essa ponta, tá, o offset, tá, o controle dele é por GroupedIt, ou seja, o GroupedIt tem um offset específico, tá, o offset do tópico inteiro ele é global, ou seja, tem uma contagem de 1 a 1.000 e ela está disponível para todos os consumidores, tá.
mas a contagem, ela é por consumidor, tá? O número do offset.
O offset é o mesmo globalmente, mas o ponteiro de onde cada grupo está, isso é individual de cada grupo. de cada consumidor.
Mas eu não sei se vale a complexidade, porque a gente está falando de assim, é o tempo de eu derrubar uma aplicação e subir para outra aplicação e setar os valores ali. falando que 15 minutos aí entre o tempo de deploy de uma aplicação e subir outro, né? Eu acho que tá nesse ponto, né? Exceto se a gente tem algum risco de fazer rollback, sabe? Se a gente tem risco de fazer rollback, claro, beleza, o flagship vai mais rápido porque...
A gente tá falando que eu vou ter que fazer o novo PR no Auto Act Loan, com os novos offsets, sei lá, talvez, pra ele recomeçar do ponto, né, não sei.

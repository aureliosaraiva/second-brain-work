---
title: Novo AE <> dados
date: 2026-07-02
datetime_madrid: "2026-07-02 21:02"
datetime_brt: "2026-07-02 16:02"
source: gemini-meet-notes
drive_id: 19NvwCRzSKQ6NsWZ91WXUFBBwwl9Sg7SaYqPg0oDDWkg
drive_url: "https://docs.google.com/document/d/19NvwCRzSKQ6NsWZ91WXUFBBwwl9Sg7SaYqPg0oDDWkg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Alexandre Keller Albalustro, Aurelio Saraiva, Daniely Luz Santos, Ivan Domingos Francisco, Kauann Henrique De Oliveira, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Marina Prevot, Matheus Andrade, Max Barroso, Paula Carolina Silva, Rafaela Grochewski, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Gomes Felipe, Weverton De Souza Cruz, Yasmin Alves]
absent: [Ana Peres, Damares Gois, Elisama Santana Freitas, Fabricio D'Morison Da Silva Marinho, Felipe Garcia De Oliveira, Raul Sobota, Victor Valar]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-02_novo-ae-dados/gemini-g0oDDWkg.md
raw_id: reu-2026-07-02-novo-ae-dados
---

# Novo AE <> dados

## Resumo

Apresentação do novo gestor de produto com alinhamento na modelagem de dados e revisões do cronograma de entregas.

**Nova gestão e estratégia**
A introdução de um novo gestor de produto visa centralizar a comunicação do programa de modernização. A estrutura atual adotará uma arquitetura agnóstica baseada em fatos e dimensões.

**Refinamento de modelagem dados**
Decidiu-se incluir dados de Home na estrutura central para preservar histórico e evitar migrações complexas. Ajustes nos consentimentos e políticas visam maior clareza nas tabelas de decisão.

**Revisão de prazos projeto**
O status do 2 marco indicou atrasos que exigirão replanejamento de entregas. Pendências no 3 marco motivaram a necessidade de atualizar o plano para alinhamento da gestão.

## Detalhes

- **Introdução do novo PM de Dados**: Daniely Luz Santos realizou a apresentação de Weverton De Souza Cruz, que assume a posição de Data PM para a frente de dados, substituindo a atuação anterior de Rebeca. Weverton De Souza Cruz, que já possuía experiência prévia no time de Benefícios, foi introduzido como o novo ponto focal para o programa de modernização de dados, com o objetivo de oferecer suporte técnico, realizar refinamentos e trazer mais tração às demandas da área.
  - **Necessidade de um ponto focal para o programa de dados**: Tatiana Nogueira expressou a importância de centralizar a comunicação sobre o programa de modernização de dados em uma única pessoa, destacando a dificuldade anterior de centralizar as demandas com Daniely Luz Santos, devido às suas outras responsabilidades. Tatiana Nogueira reforçou que a equipe sentia falta de um especialista focado em arquitetura de dados para explorar novas oportunidades que estavam sendo deixadas de lado.
  - **Apresentação da primeira versão da modelagem de dados**: Daniely Luz Santos apresentou a versão inicial ("versão vergonhosa") da estrutura das tabelas de dados, baseada nas chaves solicitadas pelos times. A arquitetura foi concebida para ser agnóstica à área, utilizando tabelas de fatos (eventos ocorridos) e dimensões para criar fontes da verdade consolidadas. A intenção é evitar que os times precisem reconfigurar integrações a cada nova migração, utilizando uma estrutura que funcione para Auto Equity e, futuramente, para Home e outras verticais.
  - **Integração de dados de experiência do cliente (front-end)**: Tatiana Nogueira e Rafaela Grochewski discutiram a intenção de cruzar dados de back-end com a experiência do cliente no front-end, como o histórico de simulações e interações. Daniely Luz Santos esclareceu que, como não recebeu uma lista formal de eventos ou necessidades de front-end na planilha de solicitações, esse conteúdo não foi incluído na arquitetura apresentada, sendo necessário que o time de front-end identifique e priorize quais eventos devem ser rastreados e ingeridos.
  - **Inclusão de histórico de dados de Home**: Durante a discussão sobre o escopo, Daniely Luz Santos propôs incluir os dados de Home na estrutura core de dados em vez de tratar como um projeto isolado. A decisão visa preservar o histórico e permitir que o time continue consumindo dados das mesmas tabelas consolidadas, evitando que precisem recorrer a múltiplas origens (raw core) durante o período de migração.
  - **Estruturação de dados de consentimento e políticas**: Ronaldo Dias sugeriu que os dados de consentimento (Bassen) poderiam ser tratados de forma mais genérica, integrados a uma estrutura de políticas em vez de uma tabela isolada. Daniely Luz Santos concordou com a necessidade de ajuste, indicando que as tabelas de decisão de crédito serão refinadas para separar claramente o que foi informado pelo cliente, as regras aplicadas e a decisão final.
  - **Divergência entre dados de front-end e back-end**: Rafaela Grochewski manifestou preocupação com a falta de convergência entre os dados de visualização (front-end) e os de back-end (analytics), o que prejudica a confiabilidade da informação. Renan Santos explicou que uma disparidade é esperada devido a fatores técnicos e bloqueios de usuários no front-end, esclarecendo que não será possível atingir 100% de assertividade na correspondência, embora seja viável melhorar a precisão.
  - **Próximos passos para o refinamento da modelagem**: Daniely Luz Santos se comprometeu a compartilhar a versão da modelagem com os times para feedback. A partir da semana seguinte, Weverton De Souza Cruz conduzirá o refinamento das tabelas de fato (como as de aplicação de crédito e de steps) em conjunto com os engenheiros de dados e os solicitantes, visando estruturar as bases para que sejam facilmente utilizadas por todos.
  - **Revisão do status do Milestone 2**: Leonardo Sciola conduziu uma revisão das entregas previstas para o segundo Milestone, identificando itens que não seriam concluídos no prazo e que precisariam de replanejamento. Entre os tópicos discutidos, a expansão do público elegível está em fase de conclusão por Lucas Satiro, enquanto o ticket de CDP aguarda retorno de Marina.
  - **Replanejamento de entregas para o terceiro Milestone**: Itens como o mapeamento de traços transacionais e a estruturação de produtos de dados para CRM apresentaram atrasos e dependências pendentes. Daniely Luz Santos ressaltou que certos itens, como a migração de dashboards antigos, podem não ser necessários no novo modelo. Max Barroso assumiu a responsabilidade de verificar os status com Vini e Marina para atualizar o plano de entregas e possibilitar uma visão clara para a reunião de gestão (GT) no dia seguinte.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0_ttd5UFsRfZpBAeo5dODxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

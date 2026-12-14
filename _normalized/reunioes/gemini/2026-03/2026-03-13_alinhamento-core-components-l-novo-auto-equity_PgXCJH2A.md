---
title: Alinhamento Core Components l Novo Auto Equity
date: 2026-03-13
datetime_madrid: "2026-03-13 19:55"
datetime_brt: "2026-03-13 15:55"
source: gemini-meet-notes
drive_id: 13XLGjPjL1VtYmbyj_z8qlyDHPrMI1b607f3PgXCJH2A
drive_url: "https://docs.google.com/document/d/13XLGjPjL1VtYmbyj_z8qlyDHPrMI1b607f3PgXCJH2A/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, Andre Da Silva Cardoso, André Paz, Cintia Soares Da Silva, Daniel Gonçalves, Eduardo Costa, Erika Miwa Takahama, Gabriela Marques, Guilherme Malinski, Henrique Luiz Sousa, Jovana Caetano, Leonardo Sciola, Lucas Souza, Marcelo Rodrigues, Miriam Komatsu, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Rudolfo Borges Oliveira, Tatiana Nogueira, Tulio Coelho Lemos Freitas]
absent: [Aurelio Saraiva, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-13_alinhamento-core-components-l-novo-auto-equity/gemini-PgXCJH2A.md
raw_id: reu-2026-03-13-alinhamento-core-components-l-novo-auto-equity
---

# Alinhamento Core Components l Novo Auto Equity

## Resumo

A revisão do roadmap confirmou o desenvolvimento do orquestrador e os atrasos na integração com Temporal IO, com foco na arquitetura para novos componentes de elegibilidade e fluxos de oferta, e no planejamento do Q2 para refluxo de leads e migração de componentes.

**Desenvolvimento do Orquestrador e Temporal IO**
O desenvolvimento do orquestrador de componentes continua, mas houve um atraso na integração com o Temporal IO para rodar localmente. Uma versão de teste na nuvem foi assegurada para iniciar a integração do orquestrador com Temporal IO, que deve ser finalizada na próxima semana.

**Definição de Elegibilidade e Oferta**
A elegibilidade atrasou devido ao alinhamento com os motores de crédito, mas foi definida e agora requer orquestração de novas políticas pelo serviço da BU. A análise de crédito será incorporada ao componente de oferta, que está em desenvolvimento com foco na restrição inicial de leads.

**Estratégia de Fallback e Q2**
O foco principal do Q2 é o fallback de leads para a esteira antiga em casos de descarte ou refluxo, priorizando o processamento em vez de adaptar a esteira nova. Não há prioridade de negócio definida para as primeiras não-isenções (vistoria, renda ou endereço), dependendo das dependências técnicas para a decisão.

## Detalhes

- **Comentários Iniciais e Atraso de Voo**: Os participantes iniciaram a reunião compartilhando experiências de viagem, com Renan Santos mencionando que seu voo foi tranquilo e sem atrasos. Andre Da Silva Cardoso relatou um atraso de quase uma hora no voo devido ao excesso de bagagem de mão, o que forçou a equipe a retirar as malas da cabine para despachá-las. Rafaela Grochewski expressou preferência por despachar as malas imediatamente na chegada, para evitar problemas.
  - **Atraso na Viagem e Distância de Casa**: Ronaldo Dias mencionou que o atraso de Andre Da Silva Cardoso no avião foi de uma hora, esperando na pista, o que o fez sair muito mais tarde do que o programado. Eles notaram que o tempo de viagem foi longo para Ronaldo Dias, com ele e Lucas Souza morando longe, e Ronaldo Dias mencionou uma viagem de Uber de duas horas devido ao trânsito.
  - **Revisão do Roteiro (Roadmap)**: Renan Santos iniciou a revisão do roteiro, indicando que estavam no final da semana dois do cronograma. Eles começaram a discutir o andamento das tarefas, como a criação do orquestrador e as dependências.
  - **Desenvolvimento do Orquestrador e Integração com Temporal IO**: O time de Core Components continua a criação do orquestrador, mas houve um atraso na integração com o Temporal IO. Embora estivessem com problemas para rodar localmente, eles garantiram uma versão de teste na nuvem em parceria com Aurélio para iniciar a integração, com a expectativa de concluir o processo na próxima semana.
  - **Definição de Etapas e Arquitetura**: A definição das etapas de \*lead\* pessoal teve algumas alterações, sendo concluída, mas faltando a documentação, com dependência na integração bem-sucedida do orquestrador e do Temporal. O time de arquitetura criou o \*LAN\* para o novo \*AE\* e está adaptando processos, mas observou o surgimento de itens adicionais, como a elegibilidade e outras políticas que expandirão o escopo.
  - **Análise de Crédito e Etapa de Oferta**: A análise de crédito será incorporada ao componente de oferta, com foco inicial na elegibilidade para restringir \*leads\*. A elegibilidade atrasou devido a alinhamentos com os motores de crédito, mas agora está definida, exigindo a sincronização e orquestração de novas políticas pelo serviço da \*BU\*. A etapa de oferta está em andamento, incluindo o desenvolvimento do componente visual de \*frontend\* e a integração de \*backend\*.
  - **Regras de Comunicação e Spike de Unicidade**: As regras de comunicação básica estão em processo de alinhamento com os times por Aurélio, com o escopo avançado para a primeira entrega. Rudolfo Borges Oliveira concluiu o \*spike\* sobre unicidade e o campo \*source\*, confirmando que a unicidade é garantida na V1 e o campo já está em produção, após ajustes para ser externalizado na API.
  - **Status do OTP e Pix**: A entrega do fluxo de OTP deve ser concluída até, no máximo, terça-feira, após adaptações nos fluxos que antes seguiam o padrão de benefícios. As telas de OTP estão prontas e a integração com \*ALF\* está quase completa, com um \*endpoint\* pendente. As conversas sobre Pix começaram, com o objetivo de finalizar a definição e iniciar o desenvolvimento na próxima semana.
  - **Biometria, Documentoscopia e Integração com BSP**: Guilherme Malinski confirmou que não há itens pendentes de biometria e documentoscopia para a primeira entrega. Rudolfo Borges Oliveira mencionou que será necessário conversar com Aurélio na próxima semana para mapear o processo de migração do componente de biometria para um novo repositório, tratando isso como um \*spike\*. A integração com o BSP não é um componente central, mas uma dependência que está funcional para a esteira, com ajustes simples previstos para as próximas semanas.
  - **Melhoria da Etapa de Contrato (V2) e Testes de Esteira**: A melhoria na etapa de contrato é um tema V2 e não bloqueia a primeira entrega, mas será a próxima atividade priorizada pelo time. Renan Santos sugeriu incluir essa atividade V2 no \*roadmap\* para sinalizar o trabalho em andamento. Guilherme Malinski informou que a nova esteira para perfil ouro foi ligada e dois casos aprovados foram processados, mas sem gerar contrato automático inicialmente devido a erros que já foram corrigidos. Os testes foram religados e a equipe está acompanhando os novos casos.
  - **Adaptação da API e Componentes de Contrato (Widgets)**: Há um ajuste de interface de API combinado com a \*BU\* para o novo formato de \*LAAP\*. Embora a esteira atual esteja funcional, o novo \*autoecut\* seguirá o formato \*LAAP\*, exigindo que o time de \*Contracts\* evolua a API e a \*BU\* se adapte. Henrique Luiz Sousa confirmou que o componente de contrato ainda não foi incluído como \*widget\* no pacote de \*widgets front\*. Eles consideraram seguir a mesma abordagem de \*Trust\*, usando o \*microfrontend\* existente e planejando a migração para versões futuras.
  - **Status da Reestruturação e Foco Inicial (Top-Up)**: Eduardo Costa informou que o projeto de reestruturação está em fase inicial, focado em estudos e refinamento das regras. Embora haja componentes em comum com o time de \*Auto\* (como o orquestrador e o componente de oferta), o time de reestruturação está um passo atrás. Foi reconfirmado que o foco inicial será \*Top-Up\*. Eles esperam concluir a fase de \*discovery\* e fundacional no Q1 para construir todo o fluxo de \*Top-Up\* no Q2.
  - **Análise de Descarte de Leads e Indicadores de Negócio**: Ronaldo Dias levantou a importância de registrar o motivo do descarte de \*leads\* para fins de negócio e análise, o que não está presente na \*Lap\* atual. Marcelo Rodrigues (Marcelinho) puxou um \*spike\* para definir como essa informação será estruturada, possivelmente com dois níveis (macro e detalhado). A padronização dos motivos de descarte é crucial, pois isso afeta regras de embargo e pode disparar fluxos de \*Trust\* em casos de fraude.
  - **Comunicação de Decisões Técnicas e de Negócio**: Houve uma discussão sobre onde debater temas \*cross\* (como o motivo de descarte). Eles concordaram que discussões puramente arquiteturais podem ocorrer no GitHub, mas temas com impacto de negócio devem ser debatidos em um canal mais amplo, como o Slack, para envolver o time de Produto.
  - **CNPJ Alfanumérico e Planejamento para Q2**: O tema do CNPJ alfanumérico concorre com o \*roadmap\* atual e requer um \*spike\* para avaliar o impacto nas áreas de controle, com um prazo de ajuste até julho. Renan Santos apresentou a visão do Q2 (abril, maio, junho).
  - **Estratégia de Fallback para Leads e Q2**: Um dos pontos principais do Q2 é o \*fallback\* de \*leads\* para a esteira atual em casos de descarte ou refluxo na nova esteira. A ideia é não perder os \*leads\*, mas fazê-los reiniciar o processo na esteira antiga, pois adaptar a esteira antiga para o ponto exato da nova esteira exigiria um esforço muito grande.
  - **Visão de Longo Prazo e Interface de Operações**: Andre Da Silva Cardoso e Eduardo Costa trouxeram a visão de longo prazo de ter uma interface de Portal de Operações (CJ Tools) mais conectada aos produtos, exigindo a criação de \*MCPs\* (conectores). Isso passa pela necessidade de garantir que as documentações das APIs (Open API) sejam detalhadas e de boa qualidade, o que deve ser uma conversa prioritária no Q2.
  - **Evoluções do Q2 (Épicos e Iniciativas)**: As iniciativas planejadas para o Q2 incluem componentes de vistoria, residência e renda, a questão do CNPJ alfanumérico, e evoluções no componente de OTP. O prazo para o planejamento de Q2 é hoje, ou no máximo amanhã.
  - **Preenchimento do API Planning e Dependências**: O principal critério para o \*API Planning\* é criar a iniciativa no Jira e marcar dependências externas (com áreas de negócio, \*Martec\*, motores). Leonardo Sciola explicou que o foco inicial da marcação é nas dependências externas para entender a sinergia entre as áreas, mas que a gestão das dependências no dia a dia será evoluída na próxima semana.
  - **Atuação da CJ Tools e Escopo no Q2**: Tulio Coelho Lemos Freitas e Andre Da Silva Cardoso informaram que o escopo de atuação da CJ Tools ainda não está totalmente definido, mas eles estão trabalhando nisso. Eles decidiram cadastrar uma iniciativa genérica para o \*API Planning\* chamada "Apoio às iniciativas das outras dos outros produtos para a integração com os MDOs na plataforma do portal de operações".
  - **Planejamento de Cartões e Autoecut**: Marcelo Rodrigues (Marcelinho) perguntou sobre a previsão de Cartões se encaixar no \*Autoecut\*. Ronaldo Dias não tinha visibilidade, mas prometeu verificar, observando que o N (número de clientes) limitado da nova esteira pode restringir o teste de Cartões inicialmente.
  - **Priorização de Não-Isenção (Vistoria, Renda, Residência)**: Eduardo Costa perguntou se havia uma prioridade definida para a primeira não-isenção a ser adicionada na nova esteira (vistoria, renda ou endereço). Renan Santos afirmou que, com base em análises de volume de \*leads\* e perfis de clientes, não havia uma prioridade de negócio definida, pois os percentuais eram semelhantes. A priorização dependerá das dependências técnicas e dos \*roadmaps\* dos times de \*User Assets\* (vistoria) e \*Trust\* (renda e residência).
  - **Gerenciamento de Refluxo e Evolução de Componentes**: Ronaldo Dias levantou a necessidade de lidar com o refluxo de clientes na nova esteira para evitar descartes e aumentar o N. Eles terão um trabalho em conjunto para azeitar pontos que levariam ao descarte. Renan Santos reforçou a necessidade de prever uma iniciativa específica para a migração dos componentes de \*Trust\* e \*Contract\* para o repositório correto .

## Próximos passos

- Rudolfo Borges Oliveira puxará um spike na próxima semana para entender o processo de migração do componente de biometria para o novo repositório.
  - Guilherme Malinski mandará um aviso no canal do time para que a galera comece a mapear as tarefas técnicas relacionadas à investigação do componente do Frame para melhoria na etapa de contrato e abrirá as três iniciativas mapeadas de contract para o Q2 ainda hoje.
  - Henrique Luiz Sousa verificará se o componente Contracts já é um microfrontend dentro do pacote de widgets front.
  - Tulio Coelho Lemos Freitas e Andre Da Silva Cardoso trabalharão para definir a atuação e cadastrar iniciativas do CJ Tools quanto antes no PI Planning.
  - Ronaldo Dias dará um ping para tentar pegar informações sobre quando Cartões rodará no Auto antigo e se isso pode afetar o planejamento de Q2.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Iip2iCD8WvG_c85jdIGNDxIPOAIIigIgABgFCA&detailid=standa

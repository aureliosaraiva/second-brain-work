---
title: "[User Account] Daily"
date: 2026-04-08
datetime_madrid: "2026-04-08 15:51"
datetime_brt: "2026-04-08 10:51"
source: gemini-meet-notes
drive_id: 1czujle7FKEX4Fi4E95B2Mdoy8IRldh2EBj_wNh6URQk
drive_url: "https://docs.google.com/document/d/1czujle7FKEX4Fi4E95B2Mdoy8IRldh2EBj_wNh6URQk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-08_user-account-daily/gemini-wNh6URQk.md
raw_id: reu-2026-04-08-user-account-daily
---

# [User Account] Daily

## Resumo

Reagendamento de reunião e atualizações técnicas dominaram a discussão, focando na divisão de tarefas entre 'AB' e 'Account Recovery', culminando na prioridade do projeto 'AB' devido à urgência de infraestrutura.

**Atualizações de Asset e Toolkit**
O endpoint de asset foi atualizado, com o problema de um usuário identificado no mock da política, e as alterações no toolkit foram mescladas, deixando 4 campos prontos. Rudolfo Borges Oliveira ajustou validações de layout e deve gravar um vídeo para aprovação da task.

**Análise de CNPJ e Account Recovery**
Foi levantada a necessidade de verificar ativos V0 em relação ao CNPJ, e discutiu-se a divisão de trabalho entre os projetos 'AB' e 'account recovery'. A equipe decidiu focar no 'discover' do projeto 'AB', que é mais urgente devido aos problemas de escalabilidade.

**Responsabilidades e Próximos Passos**
Andre Da Silva Cardoso levantou a preocupação sobre a indefinição de responsabilidades de componentes versus lógica, propondo a definição formal na semana seguinte. Lucas Souza informou que conversas com fornecedores de vistoria estão em andamento para aprofundamento técnico na próxima semana.

## Detalhes

- **Reagendamento da Reunião One-on-One**: Andre Da Silva Cardoso solicitou a David Alves Pereira o reagendamento da reunião one-on-one para o dia seguinte (amanhã) devido a problemas de horário, e David Alves Pereira confirmou que isso não seria um problema \[i\].
  - **Atualizações do End Point de Asset**: Thiago Kido relatou que o \*end point\* de \*asset\*, que exigia os campos Renavan e UEF, foi atualizado e subiu na noite anterior \[i\]. Houve um problema reportado por um usuário, mas Thiago Kido identificou que o problema estava no \*mock\* da política que estava sendo executada, e não no \*asset\* em si, pois a tabela de identificadores de \*asset\* não aceita o mesmo identificador (Renavan) e código \[ii\].
  - **Atualizações do Toolkit**: David Alves Pereira confirmou que fez o \*merge\* das alterações no \*toolkit\* e, após resolver alguns erros de validação, os quatro campos necessários já estão prontos para uso no \*toolkit\* \[ii, iii\]. Thiago Kido também mencionou que há uma pendência de \*code review\* para atualizar o \*toolkit\* com informações de \*launch\* de semanas anteriores \[ii\].
  - **Ajustes nas Validações e Feedback de Erika Miwa Takahama**: Rudolfo Borges Oliveira informou que conseguiu ajustar os pontos levantados por Erika Miwa Takahama nas validações, que eram ajustes simples de \*layout\* \[iii\]. A próxima etapa é gravar um vídeo conforme solicitado para que Erika Miwa Takahama possa avaliar se não há mais pendências, e Rudolfo Borges Oliveira acredita que a \*task\* será aprovada rapidamente \[iii\].
  - **Análise do Requisito de CNPJ em Assets**: Andre Da Silva Cardoso levantou a dúvida se era necessário fazer alguma alteração relacionada ao CNPJ nos sistemas, especialmente após o retorno de Igor \[iv\]. Rudolfo Borges Oliveira lembrou que o item de \*person\* já havia sido avaliado e não havia pendências, mas concordou em verificar a versão V0 de \*assets\*, pois a V1 não tinha nada e a V0 ainda não havia sido analisada \[iv, v\].
  - **Proposta de Estrutura de Trabalho e Divisão de Tarefas (AB e Account Recovery)**: Rudolfo Borges Oliveira sugeriu que a equipe se dividisse para trabalhar na implementação de \*account recovery\* e no \*discover\* da próxima rodada de Q2, já que não havia mais pendências imediatas \[v, vi\]. Lucas Souza perguntou sobre a urgência do projeto "AB", e Rudolfo Borges Oliveira propôs que David Alves Pereira e Thiago Kido trabalhassem em AB, enquanto eles se concentrariam na adaptação do \*account recovery\* para a estrutura do \*mono repo\*, já que a versão existente é antiga e não utiliza as estruturas atuais como \*base layout\* e \*custom props\* \[vi\].
  - **Esclarecimento sobre a Responsabilidade de Account Recovery**: David Alves Pereira questionou se a adaptação do \*account recovery\* não seria uma atividade de sustentação \[vii\]. Rudolfo Borges Oliveira explicou que o projeto nunca chegou a ser implantado em produção e precisa ser adaptado ao novo \*mono repo\*, que agora possui \*base layout\* e outras estruturas diferentes das usadas na implementação original \[vii, ix\].
  - **Discussão sobre a Prioridade entre AB e Account Recovery**: Lucas Souza sugeriu começar pelo projeto mais maduro, acreditando que AB parece menos complexo do que a adaptação de \*account recovery\* \[vii, viii\]. Rudolfo Borges Oliveira concordou que AB é mais urgente devido a potenciais problemas de infraestrutura de escalabilidade, e a equipe decidiu começar pelo \*discover\* de AB \[viii\].
  - **Contextualização do Projeto Account Recovery**: Andre Da Silva Cardoso solicitou um contexto rápido sobre o \*account recovery\* para confirmar se era uma responsabilidade da equipe \[viii\]. Rudolfo Borges Oliveira explicou que o \*account recovery\* foi desenvolvido inicialmente em um repositório separado antes da existência do \*mono repo\* atual, o que exige um trabalho de adaptação do \*layout\* e do \*BFF\* para ser integrado à estrutura atual do \*mono repo\* do \*Tibet\* \[ix\].
  - **Dúvidas sobre Responsabilidade (Componente vs. Lógica)**: Andre Da Silva Cardoso expressou preocupação sobre a indefinição de responsabilidades, observando que a equipe é responsável pelos componentes, mas não necessariamente pela lógica de ações relativas a eles, sugerindo que o \*account recovery\* poderia ser responsabilidade da equipe de autenticação \[x\]. Rudolfo Borges Oliveira concordou que essa é uma questão antiga e que, se a equipe ficar responsável pelo \*account recovery\*, também deveria ser responsável pelo \*login\* \[x, xi\].
  - **Proposta de Resolução de Responsabilidades de Alto Nível**: Andre Da Silva Cardoso planeja discutir formalmente as responsabilidades e definir quem é responsável pelo quê na semana seguinte, durante o encontro presencial, para evitar a "paralisia" decisória \[xi\].
  - **Encontros com Fornecedores para Vistoria**: Lucas Souza informou que eles e Erika Miwa Takahama estão tentando conversar com fornecedores de vistoria durante a semana \[xii\]. O objetivo é aprofundar as definições técnicas na próxima semana, possivelmente no final, para que o trabalho de desenvolvimento possa ser iniciado \[xii\].
  - **Comunicação sobre Ausências Programadas**: Andre Da Silva Cardoso avisou que tirará uma semana de folga após o encontro presencial, minimizando o impacto devido a um feriado no meio \[xii\]. Eles também informaram que estariam ausentes por cerca de duas a três horas no período da tarde para levar o cachorro para tirar os pontos de uma cirurgia, mas estaria disponível por celular para qualquer emergência \[xii\].

## Próximos passos

- \[Rudolfo Borges Oliveira\] Gravar Vídeo: Gravar vídeo demonstrativo das validações ajustadas. Passar vídeo para Erika Miwa Takahama verificar pontos pendentes.
  - \[Rudolfo Borges Oliveira\] Avaliar CNPJ: Verificar V0 da AS (Assets) para confirmar necessidade de alterações relacionadas a CNPJ. Reportar descoberta para Igor.
  - \[Thiago Kido, David Alves Pereira\] Discover AB: Puxar e iniciar o discovery do AB testing.
  - \[Rudolfo Borges Oliveira\] Adaptar Recovery: Adaptar a implementação de account recovery para a nova estrutura do monorepo. Ajustar base layout, BFF, custom props e estrutura de BFF.
  - \[Andre Da Silva Cardoso\] Discutir Responsabilidades: Puxar discussão de alto nível no presencial na próxima semana. Definir responsabilidades lógicas dos componentes com stakeholders.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=zkZo2SRboIjmObb0yiYFDxIPOAIIigIgABgFCA&detailid=standa

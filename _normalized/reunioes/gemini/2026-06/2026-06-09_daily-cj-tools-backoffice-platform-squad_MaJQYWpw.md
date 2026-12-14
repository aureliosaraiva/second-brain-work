---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-06-09
datetime_madrid: "2026-06-09 16:26"
datetime_brt: "2026-06-09 11:26"
source: gemini-meet-notes
drive_id: 1OBoPDrlNn16kd4dFWv7yQ2zVt70TTrb41GtMaJQYWpw
drive_url: "https://docs.google.com/document/d/1OBoPDrlNn16kd4dFWv7yQ2zVt70TTrb41GtMaJQYWpw/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Eduardo Alves Leonardo]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-09_daily-cj-tools-backoffice-platform-squad/gemini-MaJQYWpw.md
raw_id: reu-2026-06-09-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão de incidentes técnicos de API e alinhamento estratégico de projetos com definição de responsabilidades futuras.

**Incidentes e Status Projetos**
Falhas na API LEP impactaram a busca em produção. Projetos como Cardio seguem paralisados pela falta de aprovações externas.

**Backoffice e Bugs Técnicos**
Pendências de permissão no Backoffice aguardam resposta da equipe de Foundation. Conflitos de versão em biblioteca GraphQL foram corrigidos em produção.

**Estratégia e Documentação**
A equipe decidiu documentar processos de carteirização para permitir implementações externas. Um estudo técnico será conduzido para adaptar sistemas a novos modelos.

## Detalhes

- **Incidente na API LEP e Green Care**: Naionara Ramos De Maceda e Andre Da Silva Cardoso discutiram um problema recente em produção, identificado como um Boletim de Ocorrência de Produção, causado por uma alteração na Interface de Programação de Aplicação (API) da LEP, onde uma Localizador Uniforme de Recursos (URL) incorreta, com a ausência do termo "prod" na rota, impediu a funcionalidade de busca. O erro, classificado como evitável, também impactou o Green Care, embora a equipe tenha confirmado que a falha não se originou de suas próprias ações.
  - **Status do projeto Cardio e Processo de Escalada**: Naionara Ramos De Maceda informou que o projeto Cardio no quadro de tarefas está paralisado, pois não houve retornos ou aprovações solicitadas a outros times. Andre Da Silva Cardoso sugeriu que, caso as solicitações continuem sendo ignoradas, a equipe deve buscar os gestores responsáveis para obter respostas, visando concluir as tarefas pendentes e evitar o acúmulo de decisões de gestão de objetos (MDO) antigos.
  - **Tarefas do Backoffice e Permissões**: Naionara Ramos De Maceda relatou o fechamento de dois chamados relacionados a MDO e a retomada de uma pendência de permissionamento do Backoffice, que estava aberta desde janeiro. A equipe está aguardando uma resposta do time de "Foundation" para a inclusão de um recurso de Compartilhamento de Recursos de Origem Cruzada (CORS) em um bucket da Amazon Web Services, e Andre Da Silva Cardoso orientou que, caso haja demora em chamados, as pessoas responsáveis devem ser adicionadas diretamente ao ticket para facilitar a resolução.
  - **Correção de Bug em Biblioteca**: Kauan Takeda resolveu um problema técnico que impedia a utilização de GraphQL para realizar atribuições, causado por um conflito entre duas versões da biblioteca que criava instâncias distintas e impedia a passagem correta do cabeçalho. O problema foi corrigido em ambiente de produção, e a equipe destacou a dificuldade de mapear comportamentos em sistemas complexos que evoluem com alta velocidade.
  - **Estratégia de Carteirização e Consultoria**: A equipe debateu o processo de carteirização, com Andre Da Silva Cardoso ressaltando que, para atender às demandas de AutoEquity e, futuramente, de Home Equity, é necessário documentar os processos para que terceiros possam implementar, em vez de o time realizar implementações manuais para cada solicitação. O grupo planeja realizar uma reunião com o CJ TUS e alinhar com a Webpic, empresa de consultoria, para definir o que cabe à equipe de engenharia desenvolver internamente versus o que é responsabilidade do sistema Zorro.
  - **Plano de Ação para Adaptação Técnica**: Erika Miwa Takahama e Naionara Ramos De Maceda concordaram que o próximo passo é realizar um estudo técnico ("spike") para adaptar a documentação e criar as tarefas necessárias para a adaptação técnica do sistema, garantindo flexibilidade para novos modelos de negócio. Naionara Ramos De Maceda e Kauan Takeda ficarão responsáveis por conduzir este estudo e adaptar os processos, com previsão de execução logo após a conclusão da tarefa de permissionamento.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=HyhDEW0EHbpVox4dAme_DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

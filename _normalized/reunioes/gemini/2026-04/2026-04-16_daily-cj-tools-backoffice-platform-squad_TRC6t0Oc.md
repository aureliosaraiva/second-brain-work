---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-04-16
datetime_madrid: "2026-04-16 16:24"
datetime_brt: "2026-04-16 11:24"
source: gemini-meet-notes
drive_id: 1qhdouGbF6J-VUyJ065HIRx4kdpFGEBMMchqTRC6t0Oc
drive_url: "https://docs.google.com/document/d/1qhdouGbF6J-VUyJ065HIRx4kdpFGEBMMchqTRC6t0Oc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-16_daily-cj-tools-backoffice-platform-squad/gemini-TRC6t0Oc.md
raw_id: reu-2026-04-16-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão do esquema de dados, ajustes no visualizador e alinhamento sobre criação de ambientes de produção.

**Alinhamento do Esquema Frontend**
Decidiu-se que os esquemas de API e frontend serão realinhados para garantir consistência e facilitar automações.

**Ajustes e Produção**
Identificaram-se formatações incorretas de datas no visualizador. O processo de criação de ambiente em produção aguarda verificação com a Foundation.

**Integração e Expansão**
Recomendou-se o uso do backoffice por outras equipes para validar testes. Verificou-se a necessidade de migrar para a versão 1 da API.

## Detalhes

- **Discussão sobre o Esquema de Retorno de Dados para o Frontend**: Kauan Takeda levantou uma discussão sobre a formatação dos dados retornados para o frontend, observando que o padrão atual, que simplifica a estrutura de dados (como um \`asset\` com detalhes de veículo) para o front, é diferente de como a plataforma e o GrafQL retornam os dados. Eles notaram que essa simplificação exige um mapeamento no BFF, mas o esquema \`person\` que estava pronto não seguia essa estrutura mapeada. Aurelio Saraiva sugeriu que os esquemas deveriam ser o mais parecidos possível entre o gateway, API e frontend, com o mínimo de alterações, para facilitar a automação com IA e manter a consistência.
  - **Atualizações e Ajustes no Visualizador de LAP**: Andre Da Silva Cardoso informou que o visualizador de LAP lançado está funcionando bem, embora precise de alguns ajustes, e mencionou que uma reunião seria realizada para mostrá-lo, indicando que a velocidade de desenvolvimento foi positiva, considerando a falta de escopo detalhado. Eduardo Alves Leonardo identificou um problema na tela de busca, onde a data das propostas estava no formato incorreto (ano, mês, dia) e não formatada adequadamente, apesar da ordenação estar correta. Kauan Takeda anotou essa questão de data não formatada na tela de busca para ser revisada posteriormente.
  - **Progresso em Tarefas do Board e Criação de Ambiente de Prod**: Naionara Ramos De Maceda mencionou que o trabalho deles estava travado por conta da fila de detalhes do visualizador e que não havia novidades. Eduardo Alves Leonardo informou que o ambiente de produção (prod) para um ticket ainda não foi criado pela equipe de Foundation, e o ticket seguia aberto. Andre Da Silva Cardoso se comprometeu a verificar o ticket diretamente e entrar em contato com a pessoa responsável na Foundation, pois a demora estava sendo um problema.
  - **Ajustes no Esquema e Definição do Contrato de Dados**: Kauan Takeda afirmou que o esquema inicial foi criado de forma a simplificar o retorno para o front (objeto.propriedade), mas que isso requer mapeamento no BFF, o que não é consistente com o retorno da plataforma e GrafQL. Aurelio Saraiva recomendou evitar ao máximo as transformações nos dados para não dificultar a automatização com IA e sugeriu que, se necessário, as otimizações fossem feitas com recursos do ZOD dentro do código web, mantendo os esquemas de API e frontend mais alinhados. Kauan Takeda confirmou que eles iriam repensar o esquema para se alinhar mais com o que é retornado do \`asset\`, facilitando o processo.
  - **Verificação da Versão da API de Consulta de Dados**: Aurelio Saraiva questionou se o PR estava consultando a API \`asset\` V0 ou V1, enfatizando a necessidade de usar a V1. Kauan Takeda acreditava que o plano era usar o GrafQL, que utiliza a V1, mas concordou em fazer uma dupla verificação, e se a V0 estiver sendo usada, eles deverão criar a V1 no GitLab para uso.
  - **Questões de Criação de Ambiente e Fluxo de Deploy**: Andre Da Silva Cardoso se comprometeu a acompanhar o ticket de Foundation para a criação do ambiente de produção, observando que o processo estava parado sem atuação inicial. Foi discutido que a criação de ambientes para Machine Learning é iniciada pela Foundation, que geralmente só cria o ambiente de stage automaticamente. Aurelio Saraiva esclareceu que, na maioria dos casos, a própria equipe de desenvolvimento é responsável por colocar em produção, sugerindo que Andre Da Silva Cardoso questionasse a equipe sobre como o time pode obter autonomia para essa etapa.
  - **Adoção do Backoffice por Outras Equipes**: Aurelio Saraiva recomendou que Andre Da Silva Cardoso alinhasse com as equipes de arquitetura e orquestração para que começassem a utilizar o backoffice para acompanhar os testes que realizam. Andre Da Silva Cardoso concordou que o uso por mais pessoas ajudará a identificar inconsistências e se comprometeu a envolver essas equipes.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TIuiMqObZ0wRQjKhtB3DDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

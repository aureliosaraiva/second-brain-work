# ð Observações  

 abr. 16, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA0MTZUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Revisão do esquema de dados, ajustes no visualizador e alinhamento sobre criação de ambientes de produção.  
  
**Alinhamento do Esquema Frontend**  
Decidiu-se que os esquemas de API e frontend serão realinhados para garantir consistência e facilitar automações.  
  
**Ajustes e Produção**  
Identificaram-se formatações incorretas de datas no visualizador. O processo de criação de ambiente em produção aguarda verificação com a Foundation.  
  
**Integração e Expansão**  
Recomendou-se o uso do backoffice por outras equipes para validar testes. Verificou-se a necessidade de migrar para a versão 1 da API.

  
  

### Próximas etapas

  - \[Kauan Takeda, Naionara Ramos De Maceda\] Ajustar Esquema: Repensar e ajustar o esquema de dados. Construir estrutura copiando o retorno da plataforma para facilitar a automação.
  - \[Kauan Takeda\] Corrigir Formato: Formatar data incorreta exibida na tela de busca do Backoffice. A data está sendo retornada como ano, mês, dia.
  - \[Eduardo Alves Leonardo\] Enviar Ticket: Enviar número do ticket aberto com a Foundation para Andre Da Silva Cardoso.
  - \[Andre Da Silva Cardoso\] Acompanhar Ticket: Analisar e cobrar a Foundation sobre a criação do ambiente de PR. Entrar em contato direto com o responsável pelo ticket.
  - \[Kauan Takeda\] Finalizar Aba: Terminar a implementação da aba de garantia no portal de operações. Previsão de conclusão para hoje.
  - \[Kauan Takeda\] Verificar Versão: Fazer double check no PR se está sendo consultado o esquema V0 ou V1. Criar V1 no Credit Lab se necessário.
  - \[Andre Da Silva Cardoso\] Promover Uso: Conversar com os times de Arquitetura e Orquestração. Incentivar o uso do Backoffice para acompanhar testes e reportar problemas.

  
  

### Detalhes

  - **Discussão sobre o Esquema de Retorno de Dados para o Frontend**: Kauan Takeda levantou uma discussão sobre a formatação dos dados retornados para o frontend, observando que o padrão atual, que simplifica a estrutura de dados (como um \`asset\` com detalhes de veículo) para o front, é diferente de como a plataforma e o GrafQL retornam os dados. Eles notaram que essa simplificação exige um mapeamento no BFF, mas o esquema \`person\` que estava pronto não seguia essa estrutura mapeada. Aurelio Saraiva sugeriu que os esquemas deveriam ser o mais parecidos possível entre o gateway, API e frontend, com o mínimo de alterações, para facilitar a automação com IA e manter a consistência.
  - **Atualizações e Ajustes no Visualizador de LAP**: Andre Da Silva Cardoso informou que o visualizador de LAP lançado está funcionando bem, embora precise de alguns ajustes, e mencionou que uma reunião seria realizada para mostrá-lo, indicando que a velocidade de desenvolvimento foi positiva, considerando a falta de escopo detalhado. Eduardo Alves Leonardo identificou um problema na tela de busca, onde a data das propostas estava no formato incorreto (ano, mês, dia) e não formatada adequadamente, apesar da ordenação estar correta. Kauan Takeda anotou essa questão de data não formatada na tela de busca para ser revisada posteriormente.
  - **Progresso em Tarefas do Board e Criação de Ambiente de Prod**: Naionara Ramos De Maceda mencionou que o trabalho deles estava travado por conta da fila de detalhes do visualizador e que não havia novidades. Eduardo Alves Leonardo informou que o ambiente de produção (prod) para um ticket ainda não foi criado pela equipe de Foundation, e o ticket seguia aberto. Andre Da Silva Cardoso se comprometeu a verificar o ticket diretamente e entrar em contato com a pessoa responsável na Foundation, pois a demora estava sendo um problema.
  - **Ajustes no Esquema e Definição do Contrato de Dados**: Kauan Takeda afirmou que o esquema inicial foi criado de forma a simplificar o retorno para o front (objeto.propriedade), mas que isso requer mapeamento no BFF, o que não é consistente com o retorno da plataforma e GrafQL. Aurelio Saraiva recomendou evitar ao máximo as transformações nos dados para não dificultar a automatização com IA e sugeriu que, se necessário, as otimizações fossem feitas com recursos do ZOD dentro do código web, mantendo os esquemas de API e frontend mais alinhados. Kauan Takeda confirmou que eles iriam repensar o esquema para se alinhar mais com o que é retornado do \`asset\`, facilitando o processo.
  - **Verificação da Versão da API de Consulta de Dados**: Aurelio Saraiva questionou se o PR estava consultando a API \`asset\` V0 ou V1, enfatizando a necessidade de usar a V1. Kauan Takeda acreditava que o plano era usar o GrafQL, que utiliza a V1, mas concordou em fazer uma dupla verificação, e se a V0 estiver sendo usada, eles deverão criar a V1 no GitLab para uso.
  - **Questões de Criação de Ambiente e Fluxo de Deploy**: Andre Da Silva Cardoso se comprometeu a acompanhar o ticket de Foundation para a criação do ambiente de produção, observando que o processo estava parado sem atuação inicial. Foi discutido que a criação de ambientes para Machine Learning é iniciada pela Foundation, que geralmente só cria o ambiente de stage automaticamente. Aurelio Saraiva esclareceu que, na maioria dos casos, a própria equipe de desenvolvimento é responsável por colocar em produção, sugerindo que Andre Da Silva Cardoso questionasse a equipe sobre como o time pode obter autonomia para essa etapa.
  - **Adoção do Backoffice por Outras Equipes**: Aurelio Saraiva recomendou que Andre Da Silva Cardoso alinhasse com as equipes de arquitetura e orquestração para que começassem a utilizar o backoffice para acompanhar os testes que realizam. Andre Da Silva Cardoso concordou que o uso por mais pessoas ajudará a identificar inconsistências e se comprometeu a envolver essas equipes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TIuiMqObZ0wRQjKhtB3DDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
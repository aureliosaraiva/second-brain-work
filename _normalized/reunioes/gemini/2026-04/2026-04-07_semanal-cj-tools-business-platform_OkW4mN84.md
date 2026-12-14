---
title: Semanal CJ Tools <> Business Platform
date: 2026-04-07
datetime_madrid: "2026-04-07 16:57"
datetime_brt: "2026-04-07 11:57"
source: gemini-meet-notes
drive_id: 1V0T2EMnZ1ooxyb1KUBcmuOR8hXCucNt-0jNOkW4mN84
drive_url: "https://docs.google.com/document/d/1V0T2EMnZ1ooxyb1KUBcmuOR8hXCucNt-0jNOkW4mN84/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Erika Miwa Takahama, Leonardo Sciola, Rafaela Grochewski, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-07_semanal-cj-tools-business-platform/gemini-OkW4mN84.md
raw_id: reu-2026-04-07-semanal-cj-tools-business-platform
---

# Semanal CJ Tools <> Business Platform

## Resumo

Revisão do acesso ao Cloud e JIRA para análise, com foco na evolução e definição do escopo da V1 do Tarefador para operações, e discussão sobre a arquitetura e responsabilidades dos componentes.

**Acesso Cloud e Análise JIRA**
O acesso ao Cloud foi concedido a Erika Miwa Takahama, enquanto Andre Da Silva Cardoso ainda precisa solicitá-lo, sendo que Lucas está usando o Cloud para analisar componentes do JIRA, substituindo análises semanais. O JIRA agora usa o 'Rovo' para automatizar relatórios de tarefas concluídas, mas sem pontuação, levantando o interesse em como a conexão com o Cloud foi feita.

**Escopo e Estrutura Tarefador**
A equipe CJ Tools definirá a estrutura ('casca' ou V1) do Tarefador para o portal de operações, focando em simplificar a solução e no primeiro caso de uso, provavelmente em autoformalização. Foi decidido que a 'casca' se alimentará das tarefas criadas por cada componente (vistoria, comprovante de renda), sendo responsabilidade dos BUs evoluir a solução.

**Definição Técnica e Priorização**
As prioridades devem ser definidas por métricas, focando em soluções que resolvam a maior quantidade de problemas de forma simples. A equipe precisa alinhar o formato ideal para o Tarefador, garantindo que a carteirização seja implementada para evitar que 2 pessoas peguem a mesma tarefa simultaneamente.

## Detalhes

- **Acesso ao Cloud e Ferramentas de Análise**: Erika Miwa Takahama confirmou que o acesso ao Cloud foi concedido e expressou interesse na complexidade da ferramenta. Andre Da Silva Cardoso mencionou que ainda não havia solicitado o acesso e que estava estudando o uso do Cloud para aplicações diárias, mas que precisava de foco. Eles discutiram o uso do Cloud por Lucas para analisar componentes do JIRA, uma tarefa que Dani costumava realizar semanalmente para a liderança.
  - **Integração do JIRA com Ferramentas de Automação**: Erika Miwa Takahama e Andre Da Silva Cardoso comentaram que seria "incrível" se Dani tivesse acesso a essa capacidade de análise. Andre Da Silva Cardoso mencionou ter realizado a análise quando Dani estava de férias e que agora o JIRA possui o "Rovo" para automatizar relatórios de tarefas concluídas, embora não inclua pontuação. Erika Miwa Takahama perguntou a Lucas como ele havia conectado o JIRA ao Cloud.
  - **Evolução da Discussão sobre o Tarefador**: Tatiana Nogueira propôs dar continuidade à discussão anterior e atualizar Raul Sobota sobre o assunto. Tulio Coelho Lemos Freitas deu uma visão geral, explicando que o próximo passo após o "low application" (aplicação de empréstimo) é um "tarefador" dentro do portal de operações, no qual o papel do CJ Tools seria criar uma "casca" inicial, uma versão V1 padrão para que outros times (BUs) pudessem evoluí-la. O foco do CJ Tools deve ser simplificado para o primeiro caso de uso, provavelmente em autoformalização.
  - **Definição e Escopo do Tarefador V1**: Tulio Coelho Lemos Freitas destacou a necessidade de simplificar a solução inicial, que deve atender a todos, e definir o primeiro caso de uso o mais rápido possível para permitir uma entrega inicial. Erika Miwa Takahama esclareceu que o time faria a "casca" ou a estrutura de como o sistema funcionaria, mas não a implementação específica de exemplos como comprovante de renda ou residência. Tulio Coelho Lemos Freitas explicou que eles construiriam a estrutura geral e o primeiro caso de uso (semelhante à primeira aba do \*low application\*), e o desenvolvimento subsequente não seria de responsabilidade deles.
  - **Discussão sobre a Natureza das Tarefas e Priorização**: Erika Miwa Takahama questionou se cada tarefa seria separada (como uma tarefa de vistoria ou uma de comprovante) em vez de ser uma com múltiplas abas. Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas concordaram que as prioridades precisavam ser definidas, e Andre Da Silva Cardoso sugeriu usar números e métricas para focar em soluções que resolvam a maior quantidade de problemas de forma relativamente simples. Erika Miwa Takahama também sugeriu considerar quais novos componentes estão sendo priorizados por outras equipes, como vistoria, que já está sendo discutido em \*user assets\*.
  - **Alimentação das Tarefas e Responsabilidades da Carcaça**: Tatiana Nogueira informou que possui um mapeamento de refluxos, mas não um mapeamento de tarefas para o tarefador, sugerindo verificar se a equipe de formalização já fez esse levantamento. Ela levantou a questão de se as equipes de componente (como a de vistoria) deveriam criar suas próprias tarefas no portal de operações, concluindo que isso faria sentido, mantendo tudo no mesmo contexto. A equipe do CJ Tools (Andre Da Silva Cardoso, Erika Miwa Takahama e Tulio Coelho Lemos Freitas) faria a carcaça do tarefador, que se alimentaria das tarefas criadas por cada componente.
  - **Formato Ideal do Tarefador e Próximos Passos**: O grupo precisa alinhar qual é o melhor formato para o tarefador, mencionando que a solução de \*home\* (Home Equity) foi citada como ponto de partida, mas que precisa ser mais simples e menos robusta que a de \*auto fin\*. Tatiana Nogueira indicou que a equipe faria a carcaça após um \*discovery\* que definisse o formato que atenderia as BUs, sugerindo que Raul Sobota e Rafaela Grochewski poderiam ajudar nessa definição. O próximo passo é definir o primeiro caso de uso e iniciar a prototipagem da casca.
  - **Diferenciação entre Tarefador e Carteirização**: Rafaela Grochewski e Tatiana Nogueira discutiram a relação entre "tarefador" e "carteirização", concluindo que são complementares, mas que o foco inicial seria o tarefador para analistas de formalização. Andre Da Silva Cardoso explicou que a carteirização é crucial para evitar que duas pessoas peguem a mesma tarefa simultaneamente, citando problemas enfrentados em \*Auto Fin\*. A equipe discutiu se deveriam usar a ferramenta \*Zorro\* para o tarefador, mas Andre Da Silva Cardoso sugeriu que seria um exagero (\*bazuca para matar formiga\*) e que o ideal é pensar em outra solução técnica.
  - **Alinhamento da Arquitetura e Definição da Estrutura**: Raul Sobota confirmou o entendimento de que CJ Tools faria a estrutura e cada componente alimentaria as tarefas. Tatiana Nogueira esclareceu que hoje existem tarefadores separados para \*home equity\* e \*auto equity\*, mas o novo \*auto equity\* deve adotar a melhor solução técnica. Tulio Coelho Lemos Freitas reiterou que o papel do CJ Tools será semelhante ao que está sendo feito no \*low application\*, criando a tela inicial (casca) e se conectando com os componentes, com a diferença de que buscará uma lista de tarefas em vez de um CPF.
  - **Coordenação com Outras Equipes**: Tatiana Nogueira informou ter contatado Felipe Core, da formalização, para obter o mapeamento de tarefas, o que tornará a discussão de sexta-feira mais robusta. Foi levantado o ponto de que a autonomia para mudar ou criar tarefas deveria, futuramente, ficar com a BU, e que isso precisa ser considerado no desenvolvimento inicial para evitar problemas posteriores.

## Próximos passos

- \[Tatiana Nogueira\] Passar Priorização: Fornecer lista de priorização para o primeiro caso de uso do tarefador.
  - \[Andre Da Silva Cardoso, Tulio Coelho Lemos Freitas\] Definir Prioridades: Estabelecer prioridades e métricas para definir escopo inicial do tarefador.
  - \[Andre Da Silva Cardoso\] Conversar Aurélio: Discutir o funcionamento da listagem e exibição técnica com Aurélio em paralelo.
  - \[Tatiana Nogueira\] Definir Solução: Discutir tecnicamente com Aurélio a melhor solução para o tarefador.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9Y0A-HiAMiwAtpdQdcp5DxIXOAIIigIgABgFCA&detailid=standa

# ð Observações  

 jun. 8, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA2MDhUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

A reunião abordou atualizações técnicas, melhorias em fluxos de dados e definiu a análise de novos filtros.  
  
**Atualizações de sistemas técnicos**  
Demandas de MDO foram encerradas e o redirecionamento de dados no Lengflow foi finalizado. Ajustes na integração permitem manutenções futuras sem necessidade de novos pedidos de alteração de código.  
  
**Correções e processos teste**  
Erros de atribuição na plataforma foram corrigidos. Houve reconhecimento da necessidade de fortalecer testes reais para evitar a dependência exclusiva de simulações.  
  
**Filtros e transição equipe**  
Decidiu-se encaminhar a implementação de filtros de busca para avaliação em reunião semanal. Um colaborador iniciará transição temporária de 90 dias para o grupo de benefícios.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Eduardo Alves Leonardo\] Implantar melhorias: Subir a atualização para o ambiente de homologação e abrir os dois Pull Requests para o redirecionamento.
  - \[Eduardo Alves Leonardo\] Atualizar Prompt: Adicionar informações sobre as esteiras de auto equity no prompt para esclarecer as visualizações de resultados.
  - \[Kauan Takeda\] Ajustar biblioteca: Corrigir problemas de GraphQL na biblioteca Creditas Lab para evitar erros de associação de usuário.
  - \[Andre Da Silva Cardoso\] Propor melhorias teste: Levantar internamente a necessidade de novos processos de teste para garantir a qualidade total das entregas.
  - \[O grupo\] Discutir filtros: Levar a necessidade de implementação de filtros na tela de busca de propostas para a próxima reunião semanal da equipe.

  
  

### Detalhes

  - **Atualizações do MDO e extensões**: Naionara Ramos De Maceda relatou o encerramento de chamados pendentes do MDO, incluindo um caso já validado por Carolissa e outro em processo de validação. Naionara está realizando um mapeamento das extensões utilizadas pela equipe de Autoecity para decidir sobre a migração de sete extensões ativas, visando evitar trabalho desnecessário, já que existe uma versão depreciada. Durante a reunião, Naionara e Erika Miwa Takahama discutiram brevemente sobre a filtragem de tarefas no Jira, confirmando que a visualização estava configurada para exibir histórias.
  - **Implementação do Lengflow e LangFuse**: Eduardo Alves Leonardo finalizou o redirecionamento no Lengflow para o envio de Cadastro de Pessoa Física e placas de veículos, integrando a busca de aplicações (Application). O processo exigiu ajustes pela equipe de Engenharia de Machine Learning (MLE) no projeto LangFuse para habilitar o recebimento de prompts. Eduardo explicou que a aplicação realiza a pesquisa automaticamente ao receber a URL com os parâmetros. Erika Miwa Takahama ressaltou a necessidade de distinguir entre a esteira nova de Autoecity e as esteiras antigas, sugerindo o uso do produto como identificador. Eduardo confirmou que a visualização pode variar entre as esteiras e que ajustes no prompt do LangFuse não exigirão novos Pull Requests, facilitando manutenções futuras.
  - **Correção de erros e processos de teste**: Kauan Takeda identificou e corrigiu um erro de atribuição onde o usuário do backoffice platform aparecia indevidamente em vez do usuário logado, problema causado pelo uso do GraphQL. O conserto foi aplicado em produção, mas Kauan Takeda planeja remover a dependência do GraphQL para evitar reincidências. Andre Da Silva Cardoso discutiu a necessidade de fortalecer o rigor nos testes, reconhecendo que a velocidade de entrega atual tem levado ao uso de fluxos com dados simulados. O objetivo é integrar melhor com as equipes de usabilidade e garantir que os componentes sejam testados em ambientes reais, evitando a dependência exclusiva de simulações.
  - **Filtros de busca**: Erika Miwa Takahama questionou a falta de filtros na tela de busca de propostas, que atualmente permite consultas apenas por ID, Cadastro de Pessoa Física ou placa de veículo. Ficou decidido que o tópico será levado para a reunião semanal para uma avaliação, dado que a prioridade atual não é crítica. Em relação à ferramenta de Decisões Assistidas, foi confirmado que existem filtros por status e produto, embora o campo de responsável ainda exija digitação manual.
  - **Transição de equipe**: Eduardo Alves Leonardo informou que se juntará à equipe de benefícios pelos próximos 90 dias, com a transição efetiva a partir do dia seguinte.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=g3qhPJJ45_TFrbZ0gVi9DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
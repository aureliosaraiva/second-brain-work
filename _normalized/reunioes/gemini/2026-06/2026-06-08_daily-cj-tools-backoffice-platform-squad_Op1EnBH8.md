---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-06-08
datetime_madrid: "2026-06-08 16:24"
datetime_brt: "2026-06-08 11:24"
source: gemini-meet-notes
drive_id: 1LuI4SNJiCJqwrkBO42fxE89dZe3t0ymk_P7Op1EnBH8
drive_url: "https://docs.google.com/document/d/1LuI4SNJiCJqwrkBO42fxE89dZe3t0ymk_P7Op1EnBH8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias]
absent: [Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-08_daily-cj-tools-backoffice-platform-squad/gemini-Op1EnBH8.md
raw_id: reu-2026-06-08-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

A reunião abordou atualizações técnicas, melhorias em fluxos de dados e definiu a análise de novos filtros.

**Atualizações de sistemas técnicos**
Demandas de MDO foram encerradas e o redirecionamento de dados no Lengflow foi finalizado. Ajustes na integração permitem manutenções futuras sem necessidade de novos pedidos de alteração de código.

**Correções e processos teste**
Erros de atribuição na plataforma foram corrigidos. Houve reconhecimento da necessidade de fortalecer testes reais para evitar a dependência exclusiva de simulações.

**Filtros e transição equipe**
Decidiu-se encaminhar a implementação de filtros de busca para avaliação em reunião semanal. Um colaborador iniciará transição temporária de 90 dias para o grupo de benefícios.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Atualizações do MDO e extensões**: Naionara Ramos De Maceda relatou o encerramento de chamados pendentes do MDO, incluindo um caso já validado por Carolissa e outro em processo de validação. Naionara está realizando um mapeamento das extensões utilizadas pela equipe de Autoecity para decidir sobre a migração de sete extensões ativas, visando evitar trabalho desnecessário, já que existe uma versão depreciada. Durante a reunião, Naionara e Erika Miwa Takahama discutiram brevemente sobre a filtragem de tarefas no Jira, confirmando que a visualização estava configurada para exibir histórias.
  - **Implementação do Lengflow e LangFuse**: Eduardo Alves Leonardo finalizou o redirecionamento no Lengflow para o envio de Cadastro de Pessoa Física e placas de veículos, integrando a busca de aplicações (Application). O processo exigiu ajustes pela equipe de Engenharia de Machine Learning (MLE) no projeto LangFuse para habilitar o recebimento de prompts. Eduardo explicou que a aplicação realiza a pesquisa automaticamente ao receber a URL com os parâmetros. Erika Miwa Takahama ressaltou a necessidade de distinguir entre a esteira nova de Autoecity e as esteiras antigas, sugerindo o uso do produto como identificador. Eduardo confirmou que a visualização pode variar entre as esteiras e que ajustes no prompt do LangFuse não exigirão novos Pull Requests, facilitando manutenções futuras.
  - **Correção de erros e processos de teste**: Kauan Takeda identificou e corrigiu um erro de atribuição onde o usuário do backoffice platform aparecia indevidamente em vez do usuário logado, problema causado pelo uso do GraphQL. O conserto foi aplicado em produção, mas Kauan Takeda planeja remover a dependência do GraphQL para evitar reincidências. Andre Da Silva Cardoso discutiu a necessidade de fortalecer o rigor nos testes, reconhecendo que a velocidade de entrega atual tem levado ao uso de fluxos com dados simulados. O objetivo é integrar melhor com as equipes de usabilidade e garantir que os componentes sejam testados em ambientes reais, evitando a dependência exclusiva de simulações.
  - **Filtros de busca**: Erika Miwa Takahama questionou a falta de filtros na tela de busca de propostas, que atualmente permite consultas apenas por ID, Cadastro de Pessoa Física ou placa de veículo. Ficou decidido que o tópico será levado para a reunião semanal para uma avaliação, dado que a prioridade atual não é crítica. Em relação à ferramenta de Decisões Assistidas, foi confirmado que existem filtros por status e produto, embora o campo de responsável ainda exija digitação manual.
  - **Transição de equipe**: Eduardo Alves Leonardo informou que se juntará à equipe de benefícios pelos próximos 90 dias, com a transição efetiva a partir do dia seguinte.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=g3qhPJJ45_TFrbZ0gVi9DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

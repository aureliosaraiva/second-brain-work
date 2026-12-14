---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-18
datetime_madrid: "2026-03-18 15:18"
datetime_brt: "2026-03-18 11:18"
source: gemini-meet-notes
drive_id: 1nkPXcn8ax5nNobXxBOurJypjHPfJfO9YpC6yn5igN4k
drive_url: "https://docs.google.com/document/d/1nkPXcn8ax5nNobXxBOurJypjHPfJfO9YpC6yn5igN4k/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias]
absent: [Aurelio Saraiva, Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-18_daily-cj-tools-backoffice-platform-squad/gemini-yn5igN4k.md
raw_id: reu-2026-03-18-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião focada na estratégia de migração e alinhamento do desenvolvimento, com ajustes necessários na interface de busca de laps e confusão na alocação de componentes core para Auto Equity.

**Estratégia de Migração e Vendas**
As discussões acaloradas com o head de vendas focaram na estratégia de migração futura, mas a equipe manterá o foco atual no portal de busca de laps. A principal preocupação reside no risco de descontinuação do sistema legado MDO antes que o novo sistema esteja em produção.

**Ajustes de Interface e Desenvolvimento**
A apresentação das telas da interface foi adiada para sexta-feira para implementar ajustes solicitados após validação com Auto Equity. O backoffice do MDO para Auto Equity está no portal, mas a aprovação para produção no staging ainda não ocorreu, exigindo mapeamento de acessos do sistema Service.

**Componentes Core e PI Planning**
Houve confusão sobre o desenvolvimento de componentes Core para Auto Equity, que deve ser feito pelas equipes de User and Assets e Trust, mas a equipe User and Assets precisa de um orquestrador para testes. O evento de PI Planning da próxima semana gerou dúvidas sobre sua utilidade prática e o potencial de ser caótico devido ao formato e à quantidade de participantes.

## Detalhes

- **Discussão sobre a Reunião Caótica de Vendas e Estratégia de Migração**: Erika Miwa Takahama compartilhou que houve uma reunião "caótica" com o head de vendas, Renato Gonçalves, que envolvia discussões acaloradas, mas sem mudanças imediatas para a equipe. A equipe continua focada no portal de busca de laps, conforme planejado, e as brigas de opiniões na reunião eram sobre o que viria depois do foco atual, em relação à estratégia de migração.
  - **Ajustes na Interface e Apresentação de Telas**: Erika Miwa Takahama mencionou que planejava apresentar as telas da interface na sexta-feira, em vez de hoje ou amanhã, devido a ajustes sugeridos por Aurélio e Renan de Auto Equity após uma validação. Eles solicitaram algumas alterações na interface, e a apresentação ocorrerá depois que esses ajustes forem implementados, para que o material esteja "mais fechadinho".
  - **Confusão no Desenvolvimento de Componentes Core para Auto Equity**: Existe uma confusão no desenvolvimento de componentes para Auto Equity, pois eles não serão feitos pela equipe de nova arquitetura, mas sim pelas equipes de Core Components, como User and Assets e Trust (biometria e documentoscopia). No entanto, o desenvolvimento está em andamento, mas a equipe User and Assets ainda não conseguiu testar porque precisam de um orquestrador para fazer tudo acontecer numa linha de esteira.
  - **Discussão sobre o Legado MDO e Novas Modificações**: Houve uma preocupação compartilhada sobre a falta de atenção ao sistema MDO legado enquanto o novo sistema ainda não está pronto, o que pode criar um risco se o MDO antigo for descontinuado antes que o novo esteja em produção. Naionara Ramos De Maceda já enviou as modificações para o backoffice do MDO, mas Erika Miwa Takahama acredita que novas modificações no sistema legado provavelmente não acontecerão.
  - **Status da Aprovação do MDO de Auto Equity e Service**: Naionara Ramos De Maceda informou que o MDO de Auto Equity está no portal, mas ainda sem aprovação para ir para a produção no backoffice de staging. A equipe precisará mapear os acessos de outros lugares, pois o sistema "Service" era acessado por favoritos e não estava em um sistema MDO específico.
  - **Atualizações de Desenvolvimento: Backoffice, Barra de Busca e Componente de Mensagens**: Naionara Ramos De Maceda compartilhou que enviou os PRs do backoffice do MDO, e Eduardo Alves Leonardo confirmou que uma tarefa de criação da barra de busca na home foi para a produção. Kauan Takeda finalizou a barra de busca e o componente de mensagens, ambos já enviados para a produção, e agora iniciou o trabalho na página de chat.
  - **Dúvidas sobre o Nome do Chat e a Conexão com o Sistema**: Erika Miwa Takahama e Kauan Takeda discutiram a questão do nome da ferramenta de chat, já que ela não usará a Creia tecnicamente e não buscará conversas ou prompts antigos. A discussão se aprofundou na diferença entre a Creia e o Assistente de Bordo, e se todos os assistentes mais complexos utilizam o LangFlow para customização.
  - **Discussão sobre a PI Planning da Próxima Semana**: Eduardo Alves Leonardo perguntou a Andre Da Silva Cardoso sobre os detalhes da reunião de PI Planning marcada para a tarde de quinta-feira da próxima semana, pois não entendeu como funcionaria. Andre Da Silva Cardoso expressou que o evento, sendo longo e via Zoom, será caótico, com muitas pessoas definindo dependências.
  - **Expectativas e Finalidade da PI Planning**: Erika Miwa Takahama sugeriu que não é necessário que se preocupem muito com a PI Planning, sendo principalmente um momento para eles ouvirem. Andre Da Silva Cardoso comentou que o time de PPMA está organizando o evento, que envolverá definições de JIRA e organizações técnicas, e que tem dúvidas sobre a utilidade prática do evento.

## Próximos passos

- Erika Miwa Takahama vai fazer os ajustes e alterações na interface sugeridos pelo Aurélio e Renan e mostrar as telas ajustadas para o grupo, talvez na sexta.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BybPPbo7hoy1BboxmB4uDxIPOAIIigIgABgFCA&detailid=standa

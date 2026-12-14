---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-04-13
datetime_madrid: "2026-04-13 16:22"
datetime_brt: "2026-04-13 11:22"
source: gemini-meet-notes
drive_id: 1qGLRH3Tn5yGeJJX47UfU_MQ3L3MNs4UfSdttIjbHlhw
drive_url: "https://docs.google.com/document/d/1qGLRH3Tn5yGeJJX47UfU_MQ3L3MNs4UfSdttIjbHlhw/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias]
absent: [Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-13_daily-cj-tools-backoffice-platform-squad/gemini-tIjbHlhw.md
raw_id: reu-2026-04-13-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão do projeto focou no cronograma de conclusão das abas restantes, alinhamentos sobre a migração do Tarefitas e bloqueio da criação do ambiente de produção.

**Cronograma de Tarefas e Feriado**
A equipe confirmou a probabilidade de concluir as abas restantes do projeto até o final da semana, visto que a aba atual será finalizada amanhã de manhã. Foi notado que a entrega está agendada para depois do feriado da próxima terça-feira.

**Bloqueio de Épico e Produção**
O épico foi marcado como em espera devido à pendência da criação do ambiente de produção, aguardando ação da equipe Foundation. Foi decidido que a query do GraphQL usará um valor padrão para o tipo de produto, sendo posteriormente adaptada para não ser obrigatória.

**Migração e Ajustes Finais**
A migração do Tarefitas apresentou um problema de redirecionamento que Aurélio já estava analisando. A meta final é concluir toda a primeira entrega, incluindo as páginas de busca e detalhes, com ambas as abas funcionais em produção até amanhã de manhã.

## Detalhes

- **Previsão de Conclusão de Tarefas**: Kauan Takeda, Naionara Ramos De Maceda e Eduardo Alves Leonardo discutiram o cronograma e a probabilidade de concluir as abas restantes do projeto até o final da semana, considerando que a aba atual seja concluída no máximo amanhã de manhã. Naionara Ramos De Maceda e Eduardo Alves Leonardo concordaram que isso é provável, pois a experiência adquirida nos desafios da aba atual facilitará as próximas. O feriado da próxima terça-feira foi notado, mas foi confirmado que a entrega foi agendada para depois da data do feriado, sendo o dia 23 ou 24.
  - **Disponibilidade de Andre Da Silva Cardoso e Contato de Emergência**: Andre Da Silva Cardoso comunicou que estará ausente durante toda a próxima semana. No entanto, eles instruiu a equipe a entrar em contato via Slack se houver qualquer "desespero" ou dúvida, especialmente se alguém, como o Túlio, não conseguir responder prontamente. Eles enfatizaram a importância de taguear Aurélio nos grupos para assistência e que só devem procurar Andre Da Silva Cardoso em situações de desespero devido ao prazo apertado.
  - **Discussão sobre Férias e Urgência no Trabalho**: Eduardo Alves Leonardo e Andre Da Silva Cardoso comentaram sobre a possibilidade de bloqueio do Slack durante as férias, mas Andre Da Silva Cardoso afirmou que a conta delus não será bloqueada. Andre Da Silva Cardoso explicou que não se incomoda em ser contatado em caso de urgência porque, ao contrário do trabalho anterior, eles não têm a sensação de que "alguém vai morrer" ou será demitido se não responderem imediatamente. A confiança na equipe foi expressa, com a certeza de que só entrarão em contato em caso de necessidade extrema.
  - **Status da Chegada de Túlio e Origem**: A equipe notou que Túlio ainda não havia chegado, com Kauan Takeda vendo um "xizinho" no seu status. Erika Miwa Takahama confirmou que Túlio é mineiro, de Divinópolis, e Naionara Ramos De Maceda informou que ele geralmente chega por volta de 11h30 ou meio-dia, dirigindo de São Paulo após passar a noite na casa de sua irmã. Andre Da Silva Cardoso sugeriu que, como Túlio não estava presente, o grupo deveria começar a reunião.
  - **Atualização sobre a Migração do Tarefitas**: Naionara Ramos De Maceda relatou que Aurélio perguntou sobre a migração do "tarifitas" e que eles identificaram um problema de redirecionamento incorreto que Aurélio já estava analisando. Embora o problema tenha funcionado em \*staging\* e não em \*prod\*, essa tarefa está atualmente em andamento e sob a atenção de Aurélio.
  - **Bloqueio de Épico e Criação de Ambiente de Produção**: Eduardo Alves Leonardo informou que a tarefa de criação do ambiente de produção ainda estava pendente, aguardando a atuação da equipe de \*Foundation\*. A equipe discutiu se era apropriado mudar o status do épico para \*hold\*, e Erika Miwa Takahama sugeriu que a marcação fosse feita diretamente no épico, pois a tarefa ainda não havia sido iniciada. Erika Miwa Takahama adicionou um comentário indicando que o status estava "aguardando a criação do projeto no ambiente de produção".
  - **Ajustes no Graph QL e Mapeamento de Campos**: Eduardo Alves Leonardo compartilhou que Kauan Takeda auxiliou na resolução de erros relacionados à obtenção de informações do Graph QL sobre a aplicação, o que exigiu um ajuste no mapeamento de campo. Foi decidido que, embora a \*query\* do Graph QL espere que um produto seja passado junto com o CPF, eles irão, por enquanto, usar um valor padrão (\*default\*). A equipe irá posteriormente adaptar a \*query\* para que o tipo de produto não seja uma informação obrigatória.
  - **Revisão de Esquemas e Próximos Passos**: Naionara Ramos De Maceda indicou que a tarefa delus também estava em revisão, mas exigiu ajustes de esquemas e eles estavam testando o conjunto com Kauan Takeda e Eduardo Alves Leonardo. Kauan Takeda atualizou que a tarefa delus estava em revisão após ajustes solicitados por Aurélio e que esperava que fosse enviada hoje. A meta para o fim do dia ou amanhã de manhã é finalizar toda a primeira entrega, incluindo a página de busca com a tabela e a página de detalhes com as duas abas funcionais em produção.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=x2Pk-uCQMi5KfikETxGqDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

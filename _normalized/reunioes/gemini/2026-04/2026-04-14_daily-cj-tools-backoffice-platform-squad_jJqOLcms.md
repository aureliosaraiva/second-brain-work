---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-04-14
datetime_madrid: "2026-04-14 16:15"
datetime_brt: "2026-04-14 11:15"
source: gemini-meet-notes
drive_id: 1EGgYLhbkK5Ue7K9asfAkN5qK2ftcFy9lbgqjJqOLcms
drive_url: "https://docs.google.com/document/d/1EGgYLhbkK5Ue7K9asfAkN5qK2ftcFy9lbgqjJqOLcms/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Alves Leonardo, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Andre Da Silva Cardoso, Erika Miwa Takahama]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-14_daily-cj-tools-backoffice-platform-squad/gemini-jJqOLcms.md
raw_id: reu-2026-04-14-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão do projeto Lapu avançou com a expectativa de implantação em produção no mesmo dia, acompanhada por pendências na criação do ambiente de produção e ajustes nos propies dos MDOs.

**Revisão de Propies e MDO**
Aurélio está revisando o Tadefitas e Naionara Ramos De Maceda concordou em compilar e enviar a lista de propies dos MDOs para um fã que havia solicitado. A lista de propies será enviada via Slack, contendo o que é realmente uma aplicação.

**Status Ambiente de Produção**
O projeto está aguardando a criação do ambiente de produção, com responsabilidade no time Foundation e um ticket acionado a André para auxílio. Tulio Coelho Lemos Freitas irá contactar André para verificar a agenda de resolução dessas questões.

**Entrega do Lapu e Busca CPF**
O Lapu está funcionando, faltando apenas a junção final e as alterações no código, com expectativa de subida para produção ainda hoje à tarde. Discutiu-se a necessidade de arrumar a query de busca por CPF para retornar dados de todas as BUs, com o Pull Request de Kauan Takeda sendo o último a ser subido para habilitar a busca e a página de detalhes em produção.

## Detalhes

- **Revisão de Propies e Ajustes no MDO**: Naionara Ramos De Maceda informou que o Aurélio está fazendo ajustes no "Tadefitas" porque não tinha dado certo, e o item está atualmente em fase de revisão sem grandes novidades. Tulio Coelho Lemos Freitas solicitou uma lista compilada e organizada de todos os \*propies\* já colocados dos MDOs para que pudessem enviá-la a um fã que a havia solicitado. Naionara Ramos De Maceda se comprometeu a compilar a lista com o que é realmente aplicação e a enviá-la para eles via Slack.
  - **Aguardando Criação do Ambiente de Produção**: O projeto está aguardando a criação do ambiente de produção, e não há novidades no momento. Eduardo Alves Leonardo esclareceu que a responsabilidade está com o time \*Foundation\* (não MDM) e que eles já acionaram André, copiando-o no \*ticket\* para que ele ajude a resolver a questão com o pessoal. Tulio Coelho Lemos Freitas indicou que irá procurar André para perguntar sobre a agenda deles para resolver esses tipos de questões.
  - **Status e Expectativa de Entrega do Lapu**: Naionara Ramos De Maceda relatou que o "Lapu" funcionou no dia da reunião, mas falta apenas juntar tudo, e já está tudo em revisão. Naionara Ramos De Maceda também está realizando alterações no código solicitadas por Aurélio, mas o sistema está funcionando em tese. Se os testes correrem bem, a expectativa é que a subida para produção possa ocorrer ainda hoje, no início da tarde, pois não impacta a produção e pode ser feito a qualquer momento.
  - **Acompanhamento da Subida para Produção e Evidências**: Tulio Coelho Lemos Freitas pediu para ser avisado via Slack, no grupo, sobre o resultado da subida para produção, se deu certo ou se precisa de ajustes, para que pudessem manter a comunicação atualizada. Eduardo Alves Leonardo afirmou que a parte deles estava na mesma situação, apenas pegando as evidências para colocar no \*Pull Request\* e deixá-lo aberto para o pessoal. Eduardo Alves Leonardo mencionou uma preocupação sobre a busca por CPF na tela, questionando se seria suficiente apenas exibir "auto" por enquanto.
  - **Discussão sobre Busca por CPF e Abrangência da Query**: A preocupação levantada foi a de que a busca por CPF fosse limitada, dado que o assunto havia sido levantado no canal \*Corp Component Prodadtec\* por uma pessoa de seguros. Kauan Takeda se prontificou a responder ao questionamento sobre seguros, e eles consideraram a possibilidade de arrumar a \*query\* para retornar dados de todas as BUs. Kauan Takeda explicou que o código em si não deve alterar para "auto" ou "seguros", mas sim no Creditas Lab, pois atualmente estão enviando um \*auto equity\* fixo, o que o faz funcionar.
  - **Próximos Passos para Habilitação em Produção e Próximos Projetos**: Kauan Takeda responderá sobre a necessidade do código e informou que o \*Pull Request\* deles já está concluído e em \*code review\*. O \*Pull Request\* de Kauan Takeda será o último a ser subido, pois é ele que habilitará toda a parte de busca e a página de detalhes em produção, tornando-a visível. Naionara Ramos De Maceda tem a expectativa de entregar pelo menos essa parte no dia da reunião, e em seguida, pegarão os itens de \*Zerson\*, que já estão na fila.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kvA6EUdjxPUVc16T0bFWDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-05-20
datetime_madrid: "2026-05-20 16:16"
datetime_brt: "2026-05-20 11:16"
source: gemini-meet-notes
drive_id: 1OhqrrYkVkSQJ94PQPepIeuNKdWeKlFOcTG-q336nUBk
drive_url: "https://docs.google.com/document/d/1OhqrrYkVkSQJ94PQPepIeuNKdWeKlFOcTG-q336nUBk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias]
absent: [Eduardo Alves Leonardo, Erika Miwa Takahama, Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-20_daily-cj-tools-backoffice-platform-squad/gemini-q336nUBk.md
raw_id: reu-2026-05-20-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião de alinhamento técnico sobre métricas de cobertura de código e status dos projetos Green Care.

**Conceitos de cobertura técnica**
Esclarecimento da definição de branch coverage em testes como fluxo de caminhos em vez de ramificações Git.

**Status projeto Green Care**
Progresso no desenvolvimento de microfrontends com 7 de 10 unidades integradas após recente revisão.

**Refinamento de integração API**
Decisão de utilizar a API LAP em substituição ao sistema Decisões Assistidas para consulta de dados.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Status da Reunião**: Naionara Ramos De Maceda e Kauan Takeda observam a baixa participação no encontro, atribuindo a ausência dos demais participantes a uma reunião presencial paralela. Como medida, decidem aguardar um período de cinco minutos antes de encerrar a chamada, caso ninguém mais compareça.
  - **Conceito de Cobertura de Branch**: Kauan Takeda compartilha uma nova compreensão técnica sobre o termo "branch coverage" em testes de software, esclarecendo que se refere a caminhos de fluxo de dados em funções e instruções, e não às ramificações do Git, como anteriormente pensado. Naionara Ramos De Maceda corrobora essa definição, explicando que, ao haver múltiplas opções em um código, como em instruções condicionais, o sistema exige testes para cobrir todos os caminhos possíveis de execução.
  - **Experiência Acadêmica e Tecnologias**: Kauan Takeda e Naionara Ramos De Maceda discutem a disparidade entre os conceitos aprendidos na faculdade e as ferramentas utilizadas no ambiente profissional. Kauan Takeda comenta sobre a diferença entre as práticas de automação estudadas e a realidade do setor, enquanto Naionara Ramos De Maceda relata que, em um primeiro emprego, utilizou o VN, uma tecnologia considerada antecessora do Git, o que contrastou com o aprendizado de arquiteturas modernas durante a graduação.
  - **Atualização do Green Care**: Naionara Ramos De Maceda fornece um status sobre o desenvolvimento dos microfrontends do projeto Green Care. Após uma revisão, o total de itens foi ajustado para 10, sendo que o sétimo microfrontend já foi integrado (merge) por Naionara Ramos De Maceda, restando quatro para a conclusão da tarefa.
  - **Revisão das Solicitações de Alteração de Edu**: Kauan Takeda descreve o processo de análise das solicitações de alteração (Pull Requests) de Edu. Kauan Takeda explica que, após encontrar erros em testes e falhas na cobertura de código (coverage), foi necessário adicionar testes extras para aumentar a cobertura e assegurar a qualidade do código antes da revisão final e do processo de merge.
  - **Integração de APIs e Refinamento de Dados**: Kauan Takeda identifica uma necessidade técnica de ajuste no mapeamento de informações, explicando que campos como o nome e o CPF do cliente devem ser consultados via LAP, uma API criada por Aurel, e não através do sistema "Decisões Assistidas". Essa correção demanda que Kauan Takeda refine as alterações iniciadas por Edu, o que pode incluir ajustes na interface do usuário (UI).

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZzgzbrgEPJBArJYC0VtiDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

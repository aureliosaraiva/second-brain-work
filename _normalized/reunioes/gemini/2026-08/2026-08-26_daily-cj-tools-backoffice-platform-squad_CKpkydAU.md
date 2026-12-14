---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-08-26
datetime_madrid: "2026-08-26 16:45"
datetime_brt: "2026-08-26 11:45"
source: gemini-meet-notes
drive_id: 1B7xI30VwTDnTWrg1QUm1TxH_MVgZcvcIJi8CKpkydAU
drive_url: "https://docs.google.com/document/d/1B7xI30VwTDnTWrg1QUm1TxH_MVgZcvcIJi8CKpkydAU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Eduardo Alves Leonardo, Erika Miwa Takahama, Gabriela Marques, Kauan Takeda, Naionara Ramos De Maceda, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Aurelio Saraiva]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-26_daily-cj-tools-backoffice-platform-squad/gemini-CKpkydAU.md
raw_id: reu-2026-08-26-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Otimização de conversão de leads via nova cadência e integração automatizada de dados de suporte operacional.

**Ajuste de cadência operacional**
A equipe definiu a redução da cadência de contato para 30 minutos para aumentar a conversão. O backlog foi organizado com a remoção de 52 itens duplicados.

**Definição de escopo funcional**
A reabertura de tarefas concluídas foi descartada para evitar complexidade técnica, sendo tratada como estudo futuro. O perfil ouro foi mantido fora do escopo para priorizar fluxos existentes.

**Automatização de fluxo técnico**
A integração via Google Sheets e Make.com superou limitações de conectividade de navegador. Testes bem-sucedidos garantiram a automação do registro de dados sem manipulação manual.

## Detalhes

- **Ajuste de Cadência e Metas de Conversão**: A equipe discutiu a necessidade de reduzir o tempo de contato com o cliente para atingir a meta de 30% de assinaturas. A cadência atual, que disparava mensagens após 8 horas de inatividade, será reduzida para 30 minutos. Ronaldo Dias, Tatiana Nogueira e Naionara Ramos de Maceda concordaram que o monitoramento ocorrerá em intervalos de 30 minutos. A preocupação central foi evitar a saturação de mensagens no Slack, decidindo-se pela automação do processo em uma planilha externa para gerenciar os dados de forma mais eficiente.
  - **Limpeza de Backlog e Epics**: Foi abordada a necessidade de organizar o backlog, visto que existem índices antigos e epics duplicados que geram confusão. Renan Santos informou que está revisando uma lista contendo cerca de 52 epics e removerá as duplicidades e tarefas soltas. Renan Santos comprometeu-se a apresentar uma lista consolidada do que deve ser mantido, revisado ou removido, validando com o restante da equipe os casos de dúvida.
  - **Reabertura de Tarefas e Cenários Corner Case**: A equipe debateu se deveria permitir a reabertura de tarefas já concluídas (como no caso de escolha de propostas). Renan Santos e Erika Miwa Takahama analisaram os impactos, como o fato de o comercial manipular o que o usuário enxerga em tela e o risco de duplicidade de decisões (IA versus humano). A conclusão, sugerida por Erika Miwa Takahama, foi de que esta funcionalidade não será implementada no momento; o tema será tratado como um \*spike\* para o futuro (V2), evitando complexidade excessiva nesta etapa.
  - **Automatização de Notificações via Google Sheets**: Para resolver a ineficiência de copiar e colar dados do Slack, a equipe decidiu automatizar o preenchimento de uma planilha do Google Sheets. A automação buscará os leads dos últimos 30 minutos, verificará se já constam na planilha (usando as colunas A e B para ID e link do backoffice) e, caso sejam novos, realizará o cadastro e notificará o comercial com o quantitativo. Tatiana Nogueira disponibilizou o link da planilha para os ajustes necessários, e a equipe decidiu que a coluna A (link) e B (ID/pendência) são suficientes para o consultor.
  - **Implementação de Refluxo e Perfil Ouro**: Ficou decidido que o "refluxo" será integrado ao novo playbook de 30 minutos, com a devida identificação na planilha para o comercial. Em relação ao "perfil ouro" na etapa de escolha de oferta, a decisão foi de mantê-lo fora deste escopo imediato. Tatiana Nogueira justificou que, por ser uma etapa nova que ainda não foi alinhada, o foco atual será garantir a conversão dos fluxos existentes antes de expandir o volume de leads para o perfil ouro.
  - **Conectividade Cloud e Navegador**: Surgiu um impasse técnico sobre o uso do conector "Cloud in Chrome" para realizar automações. Erika Miwa Takahama confirmou que utiliza essa funcionalidade com sucesso em seu fluxo de trabalho, sugerindo que a ausência do conector para outros membros, como Renan Santos e Naionara Ramos de Maceda, pode estar relacionada a permissões do grupo "Daily Platform". O grupo discutiu a necessidade de validar o acesso ou buscar alternativas.
  - **Integração com Make.com**: Devido às limitações do Cloud e incertezas sobre o conector de navegador, Ronaldo Dias propôs o uso do Make.com para criar uma rota pública (endpoint) que recebe os dados e grava os registros na planilha. A equipe realizou testes ao vivo com sucesso ("Teste 2" e "Teste 3"). Naionara Ramos de Maceda verificará o acesso via SSO ao Make.com para implementar a solução definitiva, que substituirá a necessidade de manipulação manual complexa e garantirá a integração fluida entre o Cloud, o Make.com e a planilha.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=IND3L3hJCGYaHRKWv1VBDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

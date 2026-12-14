---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-24
datetime_madrid: "2026-03-24 15:14"
datetime_brt: "2026-03-24 11:14"
source: gemini-meet-notes
drive_id: 1W-j9lwzyQ-DGSO-1K5bFj8ua9OTzTjTZ1EAV-Kbj5SA
drive_url: "https://docs.google.com/document/d/1W-j9lwzyQ-DGSO-1K5bFj8ua9OTzTjTZ1EAV-Kbj5SA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-24_daily-cj-tools-backoffice-platform-squad/gemini-V-Kbj5SA.md
raw_id: reu-2026-03-24-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O progresso das Tarefitas e o Lang Flow foram revistos, e a equipe focou na necessidade de simplificar a PoC de IA para cumprir prazos.

**Rotas Tarefitas e Permissão**
A funcionalidade Tarefitas foi ativada no staging, com rotas falhas sendo corrigidas e o permissionamento da página do backoffice mantido aberto a todos. O trabalho de Kauan Takeda será enviado para code review, e a barra de ferramentas será liberada na home.

**Progresso do Agente Lang Flow**
O ambiente Lang Flow foi configurado localmente e os testes estão em fase final, com a validação no staging esperada para amanhã. Foi decidido evitar a complexidade de criar Redis para histórico de conversas, e o agente usará o banco de dados para consultar interações anteriores.

**Priorização e Próximos Passos**
A equipe deve focar em finalizar a Prova de Conceito de IA da forma mais simples possível, dada a proximidade do feriado. O próximo grande marco priorizado após a PoC é a entrega do visualizador de laboratório, com prazo final para 6 de abril.

## Detalhes

- **Atualizações sobre Tarefas (Tarefitas) e Questões de Permissão**: Naionara Ramos De Maceda relatou ter feito a funcionalidade 'tarefitas' funcionar no \*staging\*, mas notou que algumas rotas ainda estão falhando e estão sendo consertadas gradualmente. Kauan Takeda finalizou a parte de sua tarefa, que agora está funcional, e levantou uma questão sobre o permissionamento da página, onde atualmente está liberado para todos, mas gostariam de saber se é necessário bloquear para certos grupos, embora Naionara Ramos De Maceda e Erika Miwa Takahama não vejam um cenário imediato para isso no \*backoffice\*. Kauan Takeda planeja enviar o trabalho para \*code review\* e o próximo passo seria liberar a barra na \*home\*.
  - **Progresso do Agente Lang Flow e Histórico de Conversas**: Eduardo Alves Leonardo relatou ter conseguido avançar bem, subindo o ambiente local do Lang Flow e realizando testes que espera finalizar ainda hoje, com a validação no \*staging\* planejada para o máximo até amanhã. Foi discutida a possibilidade de o Lang Flow acessar o histórico de conversas diretamente, o que demandaria a criação de um Redis ou a utilização de um banco de dados, mas essa complexidade está sendo evitada por enquanto. O agente pode bater no próprio banco de dados para consultar o histórico de interações com o usuário logado para formular respostas.
  - **Discussão sobre Histórico do Usuário e Complexidade da API**: Erika Miwa Takahama perguntou se os usuários poderiam visualizar o histórico de consultas anteriores, ao que Eduardo Alves Leonardo explicou que isso dependeria da disponibilidade de um \*endpoint\* específico na API interna (Olight LLM), pois nem todos os \*endpoints\* da Open AI foram implementados. Também foi mencionado que manter o histórico ativo em todas as interações aumenta o custo devido ao consumo de mais \*tokens\*. Existe a sugestão de considerar a criação de um menu lateral para consultas anteriores, semelhante ao do ChatGPT.
  - **Próximos Passos e Planejamento Futuro**: Andre Da Silva Cardoso informou sobre um refinamento que ocorrerá à tarde para decidir os próximos passos, com foco em finalizar a PoC de IA da maneira mais simples possível e, em seguida, priorizar o visualizador de laboratório, uma entrega esperada para 6 de abril. Andre Da Silva Cardoso enfatizou que a equipe deve ter cautela em relação a prometer demais, dada a proximidade do feriado na próxima sexta-feira. Foi também transmitido um feliz aniversário tardio a Eduardo Alves Leonardo, que comemorou seu aniversário no dia 21.

## Próximos passos

- Kauan Takeda vai jogar a tarefa para Code Review e mandar o link de staging.
  - Eduardo Alves Leonardo fará os testes locais do Leng Flow e, no máximo amanhã, subirá para staging para validações.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mnCMpFZ6i43qrlABNyc1DxIPOAIIigIgABgFCA&detailid=standa

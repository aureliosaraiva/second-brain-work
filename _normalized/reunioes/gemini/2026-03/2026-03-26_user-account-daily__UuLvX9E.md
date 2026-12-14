---
title: "[User Account] Daily"
date: 2026-03-26
datetime_madrid: "2026-03-26 14:40"
datetime_brt: "2026-03-26 10:40"
source: gemini-meet-notes
drive_id: 1n9p9kuR7s4sPCd5jIZGwRdKSH6Dp2gkauA1_UuLvX9E
drive_url: "https://docs.google.com/document/d/1n9p9kuR7s4sPCd5jIZGwRdKSH6Dp2gkauA1_UuLvX9E/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, User Account Squad]
absent: [Lucas Souza]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-26_user-account-daily/gemini-_UuLvX9E.md
raw_id: reu-2026-03-26-user-account-daily
---

# [User Account] Daily

## Resumo

Revisão do front end e da estratégia de tarefas destacou o progresso das telas e a divisão de responsabilidades, enquanto as atualizações do back end indicaram desafios de testes devido à contenção de ambiente, e houve alinhamento sobre as regras de habilitação de botões para as telas do Pix.

**Progresso de Front end**
Rudolfo Borges Oliveira e David Alves Pereira dividiram as responsabilidades entre front end e BFF, avançando 2 telas com aprovação pendente. A parte mais complexa, a tela de detalhes de dados bancários, está em andamento, e o trabalho de front end deve ser concluído no dia seguinte.

**Atualizações de Back end e BFF**
David Alves Pereira avançou na primeira tarefa do BFF e conseguiu aprovação para a tarefa do Kong, mas enfrentou problemas de dependência. Thiago Kido está trabalhando na adição do campo de status para o back end, mas o teste local está sendo dificultado pelo uso do ambiente de staging por outras pessoas.

**Definição de Regras e Métricas**
Foi confirmado que a tela Pix só aceita pessoa física como chave, e o botão de habilitação requer o registro de ID, CPF, telefone ou e-mail. A implementação das métricas de front end do OTP foi interrompida, com a sugestão de que o controle das métricas de PVW fique com a equipe do orquestrador e LEP.

## Detalhes

- **Comentários sobre Reuniões e PI Planning**: Andre Da Silva Cardoso comentou sobre o sofrimento de uma reunião marcada para a tarde, e David Alves Pereira perguntou sobre o envolvimento da equipe nesse encontro. Andre Da Silva Cardoso confirmou que a equipe estaria indiretamente envolvida, e provavelmente ele, Erika Miwa Takahama e Lucas estariam presentes. Erika Miwa Takahama mencionou ter visto uma mensagem no canal de PI Planning 2603 detalhando como o evento vai acontecer, incluindo as transições entre grupos. Andre Da Silva Cardoso expressou que, embora o objetivo do evento seja louvável, a participação de muitas pessoas pode comprometer o resultado esperado.
  - **Atualizações de Front-end e Estratégia de Tarefas**: Rudolfo Borges Oliveira compartilhou que ele e David Alves Pereira dividiram as responsabilidades das tarefas, com Rudolfo Borges Oliveira cuidando do front-end e David Alves Pereira do BFF (Back-end For Frontend). Rudolfo Borges Oliveira mencionou que duas telas já foram avançadas, uma delas já com aprovação do Aurélio e aguardando apenas a aprovação de Mateus. Eles indicaram que a parte mais complexa, a tela de detalhes de dados bancários, está em andamento e deve ser finalizada no mesmo dia.
  - **Conclusão das Telas e Criação de Tarefas**: Rudolfo Borges Oliveira espera terminar as telas pendentes, restando apenas uma de feedback, e planeja criar mais duas tarefas baseadas na estratégia discutida. As tarefas a serem criadas incluem a integração com o BFF e uma tarefa para o \*pulling\*. Eles estimam concluir o trabalho de front-end no máximo no dia seguinte.
  - **Progresso do Backend e BFF**: David Alves Pereira relatou que conseguiu a aprovação para a tarefa do Kong e já a subiu. Eles informaram que a primeira tarefa do BFF está avançada e quase concluída, mas enfrentou problemas com dependências que demoraram a ser resolvidos. David Alves Pereira está conseguindo subir o BFF localmente, mas precisará \*mocar\* a parte de validação para testes iniciais, já que a validação da Lu ainda está em desenvolvimento.
  - **Desenvolvimento e Teste de Backend**: Thiago Kido confirmou a criação das três tarefas combinadas para o backend e está trabalhando na adição do campo de status. Embora a implementação esteja quase pronta, estão enfrentando dificuldades para realizar testes locais em razão do ambiente de \*staging\* estar sendo utilizado por outras pessoas. Eles esperam abrir o \*Pull Request\* em breve.
  - **Regras e Condições de Habilitação de Botão**: Rudolfo Borges Oliveira confirmou com Erika Miwa Takahama que, para a tela de Pix, não se aceita CNPJ como chave, apenas pessoa física. Eles definiram que o botão só será habilitado se houver um ID, um CPF, um telefone ou um e-mail cadastrado.
  - **Situação das Métricas de OTP**: Erika Miwa Takahama questionou sobre o status das métricas de front-end do OTP. Thiago Kido explicou que houve uma implementação inicial onde ficam os \*widgets\*, mas ela foi interrompida devido a uma discussão sobre a estrutura. Foi sugerido que as partes de identificação e PVW fiquem com o orquestrador, o \*customer learning web\*, o que requer ajustes na estrutura.
  - **Estrutura e Responsabilidades de Métricas**: Thiago Kido esclareceu que a equipe está priorizando Pix no momento e terá que retornar à estrutura do OTP mais tarde. O controle das métricas de PVW ficará com a equipe do orquestrador e LEP, que gerencia as rotas e qual \*widget\* será usado. As métricas de cliques e eventos específicos ficarão com os \*widgets\* para permitir mais autonomia no disparo desses eventos.

## Próximos passos

- Rudolfo Borges Oliveira irá criar uma tesque para integrar com o BFF e uma tesque para fazer o pulling.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qIBsuv4O3BZDIQx7GXOgDxIOOAIIigIgABgFCA&detailid=standa

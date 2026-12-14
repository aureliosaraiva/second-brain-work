---
title: "[User Account] Daily"
date: 2026-03-30
datetime_madrid: "2026-03-30 15:42"
datetime_brt: "2026-03-30 10:42"
source: gemini-meet-notes
drive_id: 1ZfN-wAFYYVoQvxb3OcszdskGigu_4CY-g_FMY77cK7E
drive_url: "https://docs.google.com/document/d/1ZfN-wAFYYVoQvxb3OcszdskGigu_4CY-g_FMY77cK7E/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-30_user-account-daily/gemini-MY77cK7E.md
raw_id: reu-2026-03-30-user-account-daily
---

# [User Account] Daily

## Resumo

A equipe revisou a refatoração do monorepo e a conclusão dos dados adicionais, superando problemas de Quality Gate e preparando-se para o teste integrado de quarta-feira.

**Refatoração e Componente MFA**
A refatoração estrutural do mono-repo centralizou a obtenção do access token e a atualização do authentication. A estrutura MFA do pacote foi aprovada, e a tela de dados adicionais foi concluída.

**Dados Adicionais e Pix**
A parte BFF para 'dados adicionais' foi concluída, mas a persistência dos dados requer uma discussão adicional com Person. Concluir o Pix sem bugs garantirá que a equipe esteja pronta para o teste integrado de quarta-feira.

**Preparação para Teste Integrado**
O componente de Rudolfo Borges Oliveira enfrentou problemas no Quality Gate devido à criação de um novo componente, o que exige a otimização de jobs paralelos. A equipe antecipa estar 90% pronta para o teste integrado de quarta-feira, utilizando a tela simulada, apesar da expectativa de encontrar bugs.

## Detalhes

- **Atualizações de Thiago Kido**: Thiago Kido iniciou uma \*Code Review\* de um componente e mencionou que não houve apontamentos críticos por parte de Aurélio. Foi levantada uma questão sobre a exclusão de dados quando o CPF é diferente, um fluxo que pode ser alterado, mas eles optaram por uma solução mais simples, aguardando a aprovação. Eles também começaram a investigar o componente \*CCO\*, que tem como tarefa escutar o resultado de uma política.
  - **Atualizações de Rudolfo Borges Oliveira (Refatoração)**: Rudolfo Borges Oliveira concluiu uma tarefa que não estava relacionada ao épico OTP, mas sim a uma refatoração estrutural do \*mono-repo\* discutida com Mateus na sexta-feira. A refatoração envolveu centralizar a obtenção do \*access token\* nas \*custom props\* e a atualização do \*authentication\* para consumir essas \*custom props\*. Rudolfo também completou a tela de dados adicionais na sexta-feira, e a estrutura MFA do pacote foi aprovada por Mateus.
  - **\*\*Desafios no \*Quality Gate\*\*\***: O componente de Rudolfo Borges Oliveira está enfrentando problemas no \*Quality Gate\* devido à falta de recursos, o que parece ter sido causado pela criação de um novo componente. Eles estão discutindo a quantidade de \*jobs\* que serão executados em paralelo para resolver o problema de falha na quebra dos oito passos. Duas tarefas relacionadas ao Pix estão sinalizadas como bloqueadas porque precisam de um teste integrado completo com o \*BFF\*.
  - **Status de Conclusão do Dados Adicionais e Pix**: Rudolfo Borges Oliveira concluiu a parte do BFF para "dados adicionais" e está esperando apenas uma \*thread\* com \*Person\* para discutir o formato de persistência dos dados, que é um intervalo e não um valor digitado. Acredita-se que, se não houver mais alterações em \*Person\* além da do \*BFF\*, a seção de "dados adicionais" será concluída. Lucas Souza e Rudolfo Borges Oliveira concordaram que, se concluírem o Pix sem \*bugs\*, estarão prontos para o teste de quarta-feira, apesar de o Pix ser o mais complexo, envolvendo \*Kafka\* e testes com terceiros.
  - **Preparação para o Teste Integrado de Quarta-feira**: Lucas Souza observou que a equipe está se mobilizando para acelerar a entrega na \*Transunion\*. A expectativa é que o teste integrado de quarta-feira siga a proposta de Aurélio, utilizando apenas a tela "mocada" (simulada) e que a equipe estará cerca de 90% pronta, apesar da expectativa de haver \*bugs\* por não terem testado nada integrado. Os componentes prontos estarão disponíveis para teste e já foram adaptados para serem chamados pelo orquestrador, o que incluiu a mudança de URL.
  - **Próximo Tema de Desenvolvimento**: Lucas Souza informou que o time está iniciando o \*discovery\* da próxima temática a ser trabalhada, que será o componente de vistoria. Embora o time ainda tenha tarefas pendentes em temas como OTP e dados bancários, eles estão estruturando o \*discovery\* para começar a definir a nova \*feature\*.

## Próximos passos

- Thiago Kido ajustará os itens no PR que passou para CD Review e aguardará a resposta de Aurélio sobre a questão de deletar quando o CPF for diferente.
  - Rudolfo Borges Oliveira terá que revisitar a parte do BFF e front para as tarefas de Pix devido ao comentário de Aurélio no PR do Guido que impactará ambas as áreas.
  - Lucas Souza continuará estruturando a parte do discovery para o novo tema do componente de vistoria, para começar a fazer a definição.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3DeTJrnl6wUr6ov1rZb6DxIOOAIIigIgABgFCA&detailid=standa

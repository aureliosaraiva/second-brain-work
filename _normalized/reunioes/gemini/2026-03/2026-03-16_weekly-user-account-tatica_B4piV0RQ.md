---
title: "[Weekly] - User Account tática"
date: 2026-03-16
datetime_madrid: "2026-03-16 14:28"
datetime_brt: "2026-03-16 10:28"
source: gemini-meet-notes
drive_id: 17kvgGYCLm8DI-fmH23e4sGDDQ2MjimZ27mmB4piV0RQ
drive_url: "https://docs.google.com/document/d/17kvgGYCLm8DI-fmH23e4sGDDQ2MjimZ27mmB4piV0RQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Daniely Luz Santos, Erika Miwa Takahama, Lucas Souza, Rudolfo Borges Oliveira]
absent: [Eduardo Costa, Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-16_weekly-user-account-tatica/gemini-B4piV0RQ.md
raw_id: reu-2026-03-16-weekly-user-account-tatica
---

# [Weekly] - User Account tática

## Resumo

A validação da chave Pix deve ser de responsabilidade do time, requerendo alinhamento com Contracts e arquitetura para evitar retrabalho, enquanto o Discovery de Vistoria será o foco do Q2.

**Validação da Chave Pix**
Foi discutida a necessidade de validação da chave Pix pelo time, garantindo que o pagamento seja feito apenas para o titular do lead. A decisão principal foi que a validação deve ser concluída pelo time, exigindo um alinhamento com a equipe de Contracts para verificar o impacto de uma consulta prévia.

**Preocupação com Arquitetura e Pix**
Foram levantadas dúvidas técnicas sobre a arquitetura do Pix, incluindo quem deve iniciar o fluxo da política, e expressa a preocupação de que Aurélio seja um gargalo nas decisões. Foi determinado que é crucial definir a arquitetura completa do Pix com Aurélio antes de iniciar a implementação para evitar retrabalho.

**Discovery de Vistoria e OTP**
O Discovery de Vistoria foi definido como o principal tema do Q2, com o planejamento de estruturar o *discovery* e tratar a avaliação das imagens. A implementação do fluxo de verificação OTP foi finalizada no *front-end*, mas não será considerada entregue até que os testes integrados sejam realizados.

## Detalhes

- **Problemas Técnicos Iniciais e Participação**: A reunião começou com Andre Da Silva Cardoso e Rudolfo Borges Oliveira cumprimentando, e Andre Da Silva Cardoso mencionou problemas técnicos com sua câmera e estar acordado desde as 4h da manhã. Erika Miwa Takahama também enfrentou um problema inicial onde não conseguia ouvir os outros participantes, mas isso foi resolvido, e ela mencionou que Aurélio deveria entrar na reunião, mas tem um histórico de deixar convites em aberto.
  - **Atualização e Discussão sobre o Processo Pix**: Lucas Souza atualizou o grupo sobre a finalização da parte da jornada do Pix, mencionando que precisariam de um aprofundamento mais técnico para realizar o "refim". Erika Miwa Takahama levantou a questão se seria necessário fazer uma consulta para validar se o e-mail cadastrado no "leador" é o mesmo do e-mail usado no Pix. Lucas Souza confirmou que a política de Pix validará se a chave existe, mas o time de Alto entende que o pagamento (desembolso) só deve ser feito para a mesma pessoa que está no lead, levantando a dúvida se essa validação deveria estar na jornada ou na política.
  - **Definição da Validação da Chave Pix**: Andre Da Silva Cardoso argumentou que, se o componente Pix for do time, eles devem validar tudo relacionado a ele, e perguntou se o Pix só é válido se for da própria pessoa, o que foi confirmado por Rudolfo Borges Oliveira. Andre Da Silva Cardoso opinou que a regra de validação do Pix deveria ser concluída pelo time, especialmente porque o Pix é um processo online, e ele questionou como confirmar se a chave Pix, como um telefone, pertence ao usuário. Rudolfo Borges Oliveira e Lucas Souza sugeriram que a política de validação deve retornar a quem pertence a chave Pix para que eles possam validar com os dados do LDC.
  - **Regras de Validação e Impacto em Contracts**: Rudolfo Borges Oliveira defendeu que o fluxo do Pix deveria ser idêntico ao da biometria e estar dentro do componente, aguardando a resposta no momento da transação para permitir que o usuário insira uma nova chave, se necessário. Erika Miwa Takahama ressaltou que era crucial alinhar com o pessoal de "contracts" para entender se a consulta prévia da chave Pix teria algum impacto. Lucas Souza solicitou que Erika Miwa Takahama incluísse um cenário de erro e invalidação no Figma.
  - **Próximos Passos Técnicos do Pix e Preocupações com Arquitetura**: Lucas Souza confirmou que a validação do Pix de 1 centavo acontece após a execução da política. Rudolfo Borges Oliveira expressou ter várias dúvidas técnicas que seriam melhor discutidas com Aurélio, como quem deve iniciar o fluxo da política (se é um componente novo ou a partir de \`low application\` ou \`person\`), argumentando que não faz sentido que a responsabilidade saia da \`low application\` ou do \`person\`. Rudolfo Borges Oliveira demonstrou receio em começar a implementação sem um alinhamento completo da arquitetura, para evitar retrabalho, e se comprometeu a tentar agendar uma conversa com Aurélio.
  - **Início do Discovery de Vistoria e Planejamento de Q2**: Lucas Souza mencionou que ele e Erika Miwa Takahama já iniciaram as conversas sobre o tema de vistoria e que planejam estruturar um plano de \*discovery\* na tarde daquele dia. Eles concordaram que a vistoria será o principal tema de Q2. Lucas Souza esclareceu que a experiência inicial de coleta de fotos será feita pelo parceiro, e que o time no futuro fará o \*backoffice\* para a avaliação das imagens, sendo um \*discovery\* mais complexo do que os de OTP e Pix.
  - **Atualizações sobre o OTP (One-Time Password)**: Rudolfo Borges Oliveira informou sobre a implementação do fluxo de verificação OTP, que usa a alternativa \`password less\` e teve um contorno no fluxo, onde o usuário passa por \`password gl\` ao entrar pelo \`lead form\`, mas usa um \*endpoint\* de verificação se tentar alterar e-mail ou telefone. Ele mencionou que a experiência está fluida, mas a integração com o orquestrador ainda não foi testada, o que o estava incomodando. Eles decidiram que, apesar de a implementação estar finalizada no \*front-end\*, não será considerada entregue até que os testes integrados sejam realizados.
  - **Métricas de Back-end e Front-end**: Erika Miwa Takahama questionou sobre o planejamento de métricas para o \*back-end\* do serviço. Rudolfo Borges Oliveira confirmou que as métricas de \*back-end\* estão com Aurélio e as de \*front-end\* estão com o time, havendo uma \*task\* no \*board\* para implementá-las. Ele sugeriu desvincular a entrega das métricas da entrega principal, pois a estrutura de coleta de métricas de \*front-end\* ainda não existe e levará tempo para ser construída e para a coleta de dados em produção.
  - **Preocupações com o Processo de Decisão de Aurélio**: Andre Da Silva Cardoso e Rudolfo Borges Oliveira expressaram preocupação com o Aurélio ser um gargalo de decisão. Rudolfo Borges Oliveira explicou que a preocupação reside no fato de que as decisões arquitetônicas sempre passam por Aurélio, e no passado, implementações tiveram que ser refeitas porque ele não estava envolvido desde o início, reforçando a necessidade de definir toda a arquitetura com ele antes de começar a implementação.

## Próximos passos

- Rudolfo Borges Oliveira irá tentar conversar com Aurélio para definir a arquitetura e discutir a parte técnica do Pix e atualizar o grupo sobre a decisão.
  - Rudolfo Borges Oliveira irá puxar com o orquestrador para entender o status da integração e atualizar o grupo.
  - Rudolfo Borges Oliveira irá gravar um vídeo com a experiência completa do OTP e enviar no canal.
  - Lucas Souza irá estruturar a PI Planning e acionar o grupo no Slack para tirar dúvidas macro.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6yCWOoBQMAaJ-ZzxW_vpDxIPOAIIigIgABgFCA&detailid=standa

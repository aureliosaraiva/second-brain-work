---
title: "[User Account] Daily"
date: 2026-03-18
datetime_madrid: "2026-03-18 14:48"
datetime_brt: "2026-03-18 10:48"
source: gemini-meet-notes
drive_id: 1YYDXl25VkCn-HjGxyq8xgip94W76zxXEScOgc716CGI
drive_url: "https://docs.google.com/document/d/1YYDXl25VkCn-HjGxyq8xgip94W76zxXEScOgc716CGI/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-18_user-account-daily/gemini-gc716CGI.md
raw_id: reu-2026-03-18-user-account-daily
---

# [User Account] Daily

## Resumo

O projeto está caótico com preocupações sobre o design, falta de definições claras para o MVP, e dependência excessiva em um membro da equipe.

**Clareza de Definições e Design**
O design de Erika Miwa Takahama foi escolhido para a implementação do Produto Mínimo Viável devido ao estado caótico, apesar das preocupações com a falta de definições claras. Andre Da Silva Cardoso e Erika Miwa Takahama expressaram receio sobre a exigência de entregas rápidas e uma possível mudança de foco para um portal mais robusto.

**Status de Credenciais e Tarefas**
As credenciais no ambiente de staging não estão funcionando, enquanto Thiago Kido trabalha na estrutura de coleta de eventos para conclusão imediata. David Alves Pereira completou sua tarefa e sugeriu um teste integrado após a resolução do problema das credenciais.

**Ajustes de Componentes e Dependência**
Rudolfo Borges Oliveira ajusta o ambiente de staging para testes do fluxo de OTP, lidando com dificuldades de comunicação do orquestrador com o componente. Foi identificada a forte dependência arquitetural em Aurélio para validação Pix, um problema que pode exigir retrabalho no refinamento técnico.

## Detalhes

- **Discussão sobre o Status Atual do Projeto e Preocupações com Definições (MVP)**: Erika Miwa Takahama e Andre Da Silva Cardoso discutiram o caos atual no projeto, concordando em seguir o design de Erika Miwa Takahama e implementar o MVP, pois não há como fugir dessa necessidade. Andre Da Silva Cardoso expressou preocupação com a falta de definições super claras, temendo que sejam esperadas entregas com datas fixas. Erika Miwa Takahama também manifestou receio de uma mudança repentina no foco, com a exigência de entregar um "portal mais inteligente, mais robusto" para o agente em um prazo curto.
  - **Ajustes de Agenda e Conflitos (Voz do Consumidor)**: Rudolfo Borges Oliveira compartilhou que Lucas estava em conflito de agenda devido à reunião "Voz do Consumidor", que acontece toda quarta-feira às 10h30. Erika Miwa Takahama perguntou se essa reunião era focada em uma BU específica ou se era sobre auto equity, e Rudolfo Borges Oliveira confirmou que era sobre o painel de user account e appização. Erika Miwa Takahama manifestou interesse em participar, caso fizesse sentido, e planeja conversar com Lucas.
  - **Relembrando o Esforço Inesperado no Fim de Ano (Salesforce/Mulesoft)**: Andre Da Silva Cardoso mencionou que, após o esforço "descontrolado" no final do ano passado para sair do Salesforce, o contrato com a Mulesoft ainda precisará ser fechado, pois parece ter sido estendido por mais seis meses com um custo de 700.000. Andre Da Silva Cardoso destacou que, do lado deles, não havia comunicação via Mulesoft, mas outras pessoas pareciam ter, e lamentou o trabalho extra realizado nos finais de semana. David Alves Pereira mencionou que a situação despertou um "gatilho".
  - **Atualização de Status de Tarefas e Credenciais (David Alves Pereira)**: David Alves Pereira relatou que concluiu sua tarefa, mas ela ainda não foi revisada e as credenciais no \*staging\* não estão funcionando, apesar de estarem lá. Thiago Kido está verificando o problema das credenciais com um contato, e David Alves Pereira sugeriu que, após a resolução, talvez fosse benéfico realizar um teste integrado para cobrir todos os cenários.
  - **Status de Estrutura de Coleta de Eventos (Thiago Kido)**: Thiago Kido está trabalhando na estrutura para coletar eventos e espera concluí-la hoje, embora seja apenas a estrutura, sem o disparo de eventos de autenticação ainda. Além disso, eles enviaram uma mensagem para Aristóteles para ajudar com as credenciais de usuário.
  - **\*\*Ajustes de Componentes e Testes no Ambiente de \*Staging\* (Rudolfo Borges Oliveira)\*\***: Rudolfo Borges Oliveira explicou que o ambiente foi provisionado, mas ele está ajustando o \*path\* raiz porque os componentes estão com nomes como "autoecutida email". Ele está enfrentando dificuldades com a comunicação do orquestrador para obter o \*root\* entre o \*widget\* e o componente, mas está focado em habilitar o teste do fluxo de OTP no \*staging\*. Eles também mencionaram que falta concluir testes unitários e de chamada, e dependem da conclusão das permissões para o \*code review\*.
  - **Dependência no Aurélio e Próximos Passos (Refinamento Técnico)**: Rudolfo Borges Oliveira mencionou que enviou uma mensagem para Aurélio para tirar dúvidas técnicas sobre a validação Pix, com o objetivo de evitar refazer o trabalho após o refinamento técnico. Erika Miwa Takahama informou que Aurélio pode estar de folga a semana toda. Andre Da Silva Cardoso manifestou preocupação com a dependência excessiva de Aurélio por parte de tantas equipes.
  - **Mapeamento de Telas e Dependências Arquiteturais (Pix)**: Rudolfo Borges Oliveira concordou que a dependência no início do projeto é aceitável, mas o problema é ter que voltar para refazer o trabalho depois. Eles questionaram se a equipe de benefícios poderia ajudar com dúvidas sobre o componente Pix, mas David Alves Pereira e Rudolfo Borges Oliveira esclareceram que as dúvidas são arquiteturais, como quem deve chamar o \*decision\*. Rudolfo Borges Oliveira planeja mapear tarefas de \*front-end\* e BFF enquanto aguardam as definições, e David Alves Pereira expressou mais dúvidas sobre onde as informações de conta devem ficar.
  - **Validação de Chaves Pix e Chaves Novas:**:  Rudolfo Borges Oliveira explicou que a validação de chaves Pix não deve ser reaproveitada, pois as chaves podem mudar de dono, sendo necessário fazer a validação em cada processo de \*onboard\* e dimensão. Eles confirmaram que será necessário cadastrar uma chave nova em todo processo, mesmo que a validação da mesma chave tenha sido feita no passado.
  - **Solicitação de Documentação da API User Assets (Andre Da Silva Cardoso)**: Andre Da Silva Cardoso expressou curiosidade em ler a documentação da API de \*user assets\*, que está mudando, para ver o quão condizente ela está com a Open API, e para ganhar mais contexto técnico, mas enfatizou que isso não deve desviar o foco das prioridades atuais. Rudolfo Borges Oliveira confirmou que a documentação existe no Open e no \*backstage\* e concordou em compartilhá-la quando tiver tempo livre.

## Próximos passos

- Erika Miwa Takahama vai falar com Lucas para ver se deve participar da reunião Voz do Consumidor.
  - David Alves Pereira vai mover o item de 'sem review' para a próxima coluna no quadro de tarefas.
  - Rudolfo Borges Oliveira vai enviar a documentação da API de user e assets (Open API e Backstage) para Andre Da Silva Cardoso.
  - Rudolfo Borges Oliveira vai mapear tarefas de front-end e agendar uma reunião para começar o mapeamento das tarefas técnicas de Pix assim que Aurélio responder as dúvidas enviadas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=fOC1dX6SoG6QDsFlphyNDxIOOAIIigIgABgFCA&detailid=standa

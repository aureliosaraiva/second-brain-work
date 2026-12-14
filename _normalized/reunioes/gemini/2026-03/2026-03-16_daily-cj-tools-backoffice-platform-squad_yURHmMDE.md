---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-16
datetime_madrid: "2026-03-16 15:18"
datetime_brt: "2026-03-16 11:18"
source: gemini-meet-notes
drive_id: 1WYcem6rbyElGiVEndRiMaG_8H7gK_xHq-qyyURHmMDE
drive_url: "https://docs.google.com/document/d/1WYcem6rbyElGiVEndRiMaG_8H7gK_xHq-qyyURHmMDE/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-16_daily-cj-tools-backoffice-platform-squad/gemini-yURHmMDE.md
raw_id: reu-2026-03-16-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O time discutiu o Brain 4.0 via Light LLM, a reestruturação da equipe e o planejamento preliminar do Q2, focando em migrações e em uma POC para visualização de LAPS.

**Status Brain 4.0 e Busca**
O desenvolvimento da barra de busca e o estudo do Brain 4.0 prosseguem em paralelo, aguardando a chave de API para testes via Postman e futura integração com o Light LLM, considerado a melhor solução de IA. A equipe confirmou que o suporte para anexo de imagens e outros arquivos na barra de busca depende inteiramente das capacidades do Brain 4.0 e do LLM.

**Apresentação e Reestruturação do Time**
Houve a apresentação formal do novo membro Kauan Takeda, com um contexto sobre a reestruturação do time e as boas-vindas do PM Tulio Coelho Lemos Freitas. Naionara Ramos De Maceda relatou que está corrigindo APIs quebradas no backoffice causadas por testes recentes antes de retomar sua tarefa original.

**Prioridades e Planejamento Q2**
O time está em modo 'vai no que dá' para Q1, com o planejamento de Q2 focado em ajudar nas migrações do novo Auto e da plataforma de seguros. Foi decidido que a construção de uma visualização universal de LAPS no portal é uma prova de conceito para Q1, alinhada com a futura integração das informações trazidas pela IA.

## Detalhes

- **Status da Barra de Busca e Estudo do Brain 4.0**: Eduardo Alves Leonardo começou a desenvolver a barra de busca e o estudo sobre o Brain 4.0, o qual envolve a obtenção da chave de API para testes via Postman e a futura integração com os \*endpoints\* do Light LLM. A abordagem está sendo realizada em paralelo, pois é necessário aguardar a resposta do chamado com a chave de API. Eles concluíram que o Light LLM foi escolhido como a melhor solução para ser mais rápido e obter um bom ganho nas respostas.
  - **\*\*Integração com o Canal de \*Code Review\*\*\***: Eduardo Alves Leonardo solicitou a inclusão deles no canal de \*code review\*, e Naionara Ramos De Maceda também pediu para ser incluída.
  - **Apresentação de Kauan Takeda e Contexto do Time**: Tulio Coelho Lemos Freitas se apresentou como PM de CJ Tools e deu as boas-vindas a Kauan Takeda, que está na Creditas desde 2020 e trabalha predominantemente com \*front-end\* na build de \*home equity\*. Tulio Coelho Lemos Freitas, com seis meses na Creditas, forneceu um contexto sobre a reestruturação do time e a chegada de novos integrantes.
  - **Planejamento de Q2 e Foco Inicial**: Tulio Coelho Lemos Freitas comunicou que o time está planejando o Q2 e provavelmente ajudará nas migrações do novo Auto e da plataforma de seguros para o portal de operações. A primeira tarefa prevista será a construção de uma visualização de LAPS (empréstimo com garantia de imóvel) no portal, que seja agnóstica em relação a SVEL e universal.
  - **Atualização da Tarefa de Naionara Ramos De Maceda**: Naionara Ramos De Maceda relatou que estava testando com o Auto até sexta-feira e estava tudo certo, mas quebrou algumas coisas no \*backoffice\*, fazendo com que algumas APIs parassem de funcionar. Naionara Ramos De Maceda estava arrumando as quebras e planeja retornar à tarefa original assim que resolver os erros que surgiram na Zorro para o pessoal de operações.
  - **Implementação da IA e Modificação da Home**: Kauan Takeda informou que modificou a seção \*home\* com novos \*cards\* de design e enviou para Produção. Eles também começaram a trabalhar no \*enabler\* da implementação do chat na página (o \*front\*), incluindo a criação do pacote e a preparação do ambiente para componentes e BFF.
  - **Questão do Suporte a Arquivos na Barra de Busca**: Erika Miwa Takahama questionou se a barra de busca poderia incluir a opção de anexar imagens ou outros arquivos, como observado na ferramenta Creia. Kauan Takeda explicou que isso depende do estudo do Brain 4.0 e do que o Light LLM oferece, pois o Creia é apenas uma interface para acessar as funcionalidades de IA.
  - **Análise da Funcionalidade de Imagem no LLM**: Eduardo Alves Leonardo mencionou que, embora seja fácil implementar a funcionalidade de anexo no \*front-end\*, o que eles viram na documentação do LLM sugere suporte apenas para texto nos \*endpoints\* de chat. Eles concordaram que a equipe avisará Erika Miwa Takahama sobre o suporte a arquivos após concluírem o estudo do Brain 4.0.
  - **Prioridade da Visualização de LAPS no Q1**: Andre Da Silva Cardoso esclareceu que o visualizador de LAPS não é um objetivo formal de Q1, mas pode ser feito se houver tempo livre, pois ele funciona mais como uma prova de conceito (POC) da visão de \*cards\* de uma entidade. O objetivo é integrar essa visualização de \*card\* com as informações trazidas pela IA.
  - **Filosofia de Trabalho em Q1**: Andre Da Silva Cardoso reiterou que o time está operando na modalidade "vai no que dá" para o Q1 e que a definição de prioridades e entregáveis será focada no Q2. Eles enfatizaram a importância de se manterem alinhados e tranquilos neste momento.

## Próximos passos

- Kauan Takeda e Eduardo Alves Leonardo notificarão Erika Miwa Takahama sobre as descobertas do estudo do Brain 4.0, incluindo a possibilidade de adicionar anexos/imagens na barra de busca.
  - Erika Miwa Takahama colocará no Figma a versão com o botão de adicionar coisas se houver suporte após a análise do Brain 4.0.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0_Tj-9AQJZc2M7__uwxMDxIOOAIIigIgABgFCA&detailid=standa

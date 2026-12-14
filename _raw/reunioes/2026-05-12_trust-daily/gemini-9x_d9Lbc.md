# ð Observações  

 mai. 12, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MTJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?usp=drive_web&tab=t.3ax6vpk8izv) 

  
  

### Resumo

Reunião abordou fluxos de produção, progresso da migração de biometria e decisões sobre arquitetura técnica.  
  
**Status de Produção e Testes**  
Testes na CAF confirmaram funcionalidade, aguardando validação do time de Decision. O fluxo do Verify Docs aguarda envio de campos para o time de Motor.  
  
**Migrações Técnicas e Postman**  
O progresso na migração de biometria alcançou 40%. A unificação do Postman está em andamento via novo Pull Request.  
  
**Decisão sobre Validação Arquitetural**  
Foi decidido implementar uma abordagem automatizada para validação arquitetural de aplicações backend Core, formalizada via Architectural Decision Record.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Enviar Campos: Enviar 2 campos (recomendação, status final) via Slack para Guilherme Malinski.
  - \[Guilherme Malinski\] Alinhar Motores: Enviar mensagem para Bruna adiantar alinhamento com time de motores sobre campos do Verify Docs.
  - \[Luiz Morais\] Finalizar ADR: Finalizar a proposta ADR e retornar para a tarefa de configurar roteamento do índice Biometric Capture.
  - \[O grupo\] Abrir Card: Abrir cartão de débito técnico para revisar e refatorar aplicações de backend core.
  - \[Gustavo Akira Uekita\] Marcar Thread: Marcar pessoas na thread de discussão sobre diferença de padrões do BFF, incluindo Henrique Luiz Sousa.
  - \[O grupo\] Adicionar Roadmap: Adicionar migração para o Iris/Twilio Flex no roadmap para avaliação de tempo (Q3 ou Q4).

  
  

### Detalhes

  - **Andamento de Testes em Produção e Coordenação de Drivers**: O Gustavo Akira Uekita confirmou que foi realizado um teste em produção no ambiente da CAF e que a verificação dos resultados pelo time de Decision está pendente. O Guilherme Malinski mencionou que, após a verificação do time de Decision, eles avançarão na criação do driver com as equipes de Risco e Motor, visando evitar problemas futuros de liberação de funcionalidades, como o que está ocorrendo com a Único ([00:00:00](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.mim4i2cqfowe)). O tempo padrão de resposta da Transunion para modificações, como inclusão ou exclusão de variáveis, é de 10 dias úteis ([00:03:34](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.7gzbj8tiw1s2)).
  - **Atualização e Unificação do Postman e Migração de HTTP**: O Thiago Lobo Da Silva informou que abriu um \*Pull Request\* (PR) para atualizar e unificar o Postman, utilizando como base as atualizações do Open API, e criou uma \*skill\* para manter o Postman sempre atualizado. Eles também estão trabalhando na migração do HTTP do microfrontend para o Bidit, e a expectativa é que um PR seja aberto ainda hoje. O Luiz Morais alertou que o nome da tarefa de migração mudou de 'HTTP do microfront' para 'Biometric Capture' no meio do caminho, o que exige atenção para evitar confusões ([00:06:56](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.cd7n4x4i2abd)).
  - **Conclusão de Tarefas e Teste de Produção da CAF**: O Gustavo Akira Uekita relatou a conclusão das bases de teste de \*residence\* para \*back test\* com a equipe de Fraude, a conclusão do \*base layout\* do Bidit, e o \*counter de cota\* ([00:08:13](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.d4hiz6233pkl)). Além disso, eles fizeram um teste em produção da CAF, confirmando que o fluxo de produção está funcionando, e aguardam a verificação final do time de Decision. O Gustavo Akira Uekita também está trabalhando na migração de componentes MFE para o novo monorepo ([00:09:19](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.zh7jgjf6sls5)).
  - **Configuração de Roteamento e Proposta de Abordagem para Validação Arquitetural**: O Luiz Morais detalhou que, embora estivesse atuando na configuração do roteamento, ele dedicou tempo à revisão de PRs e, em um deles, propôs uma abordagem mais automatizada, robusta e escalável para a validação arquitetural de aplicações backend Core, em substituição à abordagem manual ([00:09:19](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.zh7jgjf6sls5)). Esta proposta foi bem aceita pelo Aurélio, que solicitou a criação de um \*Architectural Decision Record\* (ADR), o qual o Luiz Morais planeja finalizar no mesmo dia ([00:10:48](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.jhhppjbiizgg)). O Henrique Luiz Sousa alertou sobre a necessidade de equilibrar a dedicação ao ADR com o cumprimento dos objetivos do planejamento do Q2, devido ao cronograma apertado ([00:12:10](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.jqtd5tmfdkth)).
  - **Definição de Próximos Passos para o Driver do Verify Docs**: O Guilherme Malinski levantou dúvidas sobre os próximos passos do teste de \*Verify Docs\* com o time de Decision, perguntando se o time de Risco coordena diretamente com o time de Motor para a criação do driver. O Gustavo Akira Uekita esclareceu que, como não há campos adicionais para metadados, o time de Risco deve apenas verificar o que esperam, sendo que dois campos (recomendação e status final da análise) serão enviados para produção ([00:13:39](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.jma9f2o8vqll)). O Guilherme Malinski solicitou que o Gustavo Akira Uekita envie esses campos via Slack para adiantar o trabalho com o time de Motor ([00:15:00](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.tpikkhaav75a)).
  - **Discussão sobre Migração do BFF e Front-end (Biometria)**: O Luiz Morais informou sobre uma mudança nas recomendações para a migração da API Composition, mencionando que o Aurélio sugeriu fazê-la "na unha" sem usar GraphQL, e recomendou a migração conjunta do \*Backend for Frontend\* (BFF) com o frontend. No entanto, o Luiz Morais apontou que essa migração conjunta exigiria aceitar uma grande diferença na estrutura de design de diretórios e pacotes, o que não parece estar claro para todos os envolvidos, e ele planeja colocar um PR em discussão para ilustrar a magnitude da diferença ([00:15:54](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.cuc9e4ex3zgu)). O Gustavo Akira Uekita expressou preocupação de que a mudança de abordagem de REST API para GraphQL, juntamente com a necessidade de verificar pacotes e atualizações, cause impacto no prazo de entrega, mesmo que mínimo ([00:17:25](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.k80c36h2vttm)).
  - **Andamento da Migração de Biometria**: Em resposta a uma pergunta do Henrique Luiz Sousa, o Gustavo Akira Uekita afirmou que o andamento da migração de biometria está indo bem, estando atualmente na fase mais crítica, que é a migração das páginas e da parte \*client\*. O Thiago Lobo Da Silva e o Gustavo Akira Uekita estimaram o progresso em cerca de 37% a 40% ([00:19:58](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.ll98zdjlj351)). O Luiz Morais observou que o progresso está melhor do que o planejado, mas que as próximas três ou quatro tarefas são as mais demoradas e complexas ([00:20:47](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.g3ogntdd93jh)).
  - **Revisão de Pull Requests no Documents**: O Gustavo Akira Uekita questionou o Henrique Luiz Sousa sobre como o time deveria lidar com a frequência e o volume de \*Pull Requests\* (PRs) que estão sendo abertos no Documents, citando um PR que envolvia 69 arquivos ([00:21:44](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.83ecit4he6uz)). O Henrique Luiz Sousa enfatizou a importância de revisar e acompanhar o trabalho do Aurélio, considerando que ele está contribuindo ativamente para o \*documents\*, o qual é de responsabilidade do time ([00:22:39](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.7f33oreord2y)). O Gustavo Akira Uekita confirmou que a questão era apenas para validar se deveriam encaixar tempo para a revisão e análise desses PRs no \*roadmap\* ([00:23:28](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.hze6vz56q2ox)).
  - **Discussão sobre Migração da Comunicação para Twilio Flex/Íris**: O Gustavo Akira Uekita informou sobre uma questão levantada pelo time de \*Home\* a respeito do Twilio Flex, o qual é usado para comunicação de \*trust\* (SMS e WhatsApp) ([00:23:28](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.hze6vz56q2ox)). Atualmente, o time usa o MDO Communication via Hermes, mas o padrão atual de comunicação é a Íris, que permite que as mensagens sejam acompanhadas pelo consultor no Flex ([00:24:37](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.bd5afm96nmq5)). O Gustavo Akira Uekita explicou que, para migrar para a Íris e integrar-se ao Flex, seria necessário um esforço de refatoração, principalmente devido à diferença na gestão de \*templates\*: o Hermes usa \*templates\* globais, enquanto a Íris usa \*templates\* por \*tenant\* (unidade de negócio) ([00:25:55](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.30srk2g18z90)). O esforço de migração não é trivial e impactaria o Q2, sendo mais adequado pensar nisso para o Q3 ou Q4 ([00:27:17](https://docs.google.com/document/d/1O7Tjm5tnRSk8U0-xX2saDwzi01_u5HYYbCt9x_d9Lbc/edit?ouid=108913238464406425154#heading=h.uqfqttj2wga9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7KrnqmhZHivYoPaLeQ5nDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 12 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E aí, G? Bom dia.  
**Gustavo Akira Uekita:** Bom dia aqui.  
**Guilherme Malinski:** Beleza, B, mano.  
**Gustavo Akira Uekita:** Beleza,  
**Guilherme Malinski:** Tô com a câmera desligada aqui. O mana tá terminando de instalar minha internet aqui. Aí, finalmente eu vou ter uma internet  
**Gustavo Akira Uekita:** boa. Tranquilo, cara.  
**Guilherme Malinski:** boa.  
**Gustavo Akira Uekita:** Eu já hoje de manhã eu fiz aquele negócio que você pediu ontem. ontem do teste em produção, né? Zagueto já vai olhar para pra gente da  
**Guilherme Malinski:** O do tá que tem que ver lá com o time de decision,  
**Gustavo Akira Uekita:** CAF.  
**Guilherme Malinski:** né? Se tava tudo certinho, né? Tá. Beleza, que daí eu já adianto a criação do driver lá com a galera de risco e time de motores também para receber isso daí,  
**Gustavo Akira Uekita:** Yes.  
**Guilherme Malinski:** porque daí quando a gente puxa as telas e começa tudo do nosso lado, já fica tudo pronto lá com o motor, né, para não acontecer o que tá acontecendo com a Único, sabe? A gente tá com um desenvolvimento meio agarrado para liberar a feature, mas a galera tá com tava com problema lá no motor ainda e tá com previsão isso daqui.  
   
 

### 00:03:34

   
**Guilherme Malinski:** Acho que agora tá em sete dias úteis para poder resolver, né?  
**Gustavo Akira Uekita:** S diaste apém resolver um pouco antes dos 10 dias, né? Normalmente é uns, normalmente elas demoram uns cinco dias,  
**Guilherme Malinski:** Então,  
**Gustavo Akira Uekita:** quatro, então tá aqui uns três, quatro dias deve tá de boa. Opa, bom dia, Luiz.  
**Luiz Morais:** Bom dia.  
**Guilherme Malinski:** Luiz, beleza?  
**Luiz Morais:** Beleza. Transú pediu 10 dias para para Lu. Foi para incluir aqueles campinhos de  
**Guilherme Malinski:** Eh,  
**Gustavo Akira Uekita:** Ah, eh, eh,  
**Luiz Morais:** nada.  
**Gustavo Akira Uekita:** é, na verdade é um tempo padrão, tá gente? Qualquer modificação que a gente pede para Transúion vai demorar 10 dias úteis de acordo com isso.  
**Luiz Morais:** 10.  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** Aham. 10 dias úteis. Então, qualquer mudança, então pode ser inclusão de variável, exclusão de variável, mudança no próprio driver. Eh, eles sempre pedem 10 dias úteis, normalmente entrega muitos, mas é padrão da empresa deles mesmo.  
   
 

### 00:04:28

   
**Gustavo Akira Uekita:** Então, nem é que, tipo, ele estimou lá na hora, não. Falou o tempo padrão que sempre falam pra gente.  
**Luiz Morais:** E bom que o Gu tá adiantando já, hein?  
**Gustavo Akira Uekita:** Graças a Deus. Ah, e também documentos manager e não tem tanto o que fazer também, já tem uma verificação manual. A gente não acreditar na verificação manual do nosso parceiro, é mais fácil nós ver. É tipo, é, é tipo quase falar pra gente, não, nós vem na mão aqui e vamos fazendo a nossa formalização. Eh, vai confiar. Bom dia,  
**Erika Miwa Takahama:** Bom dia.  
**Gustavo Akira Uekita:** Erica.  
**Guilherme Malinski:** Bom dia.  
**Erika Miwa Takahama:** Tudo bom com vocês?  
**Gustavo Akira Uekita:** Não.  
**Guilherme Malinski:** B  
**Luiz Morais:** Pessoal, curiosidade, levantei meu minha braço esquerdo ou direita aí.  
**Gustavo Akira Uekita:** Eu eu não eu não sei sendo bem sincero por causa que tal tá aparecendo metade da sua cara para mim agora. Sim.  
**Luiz Morais:** Esquerdo,  
**Gustavo Akira Uekita:** Tá o direito é  
**Erika Miwa Takahama:** Eu eu imagino que é esquerda porque inverte.  
**Luiz Morais:** direito.  
   
 

### 00:05:50

   
**Gustavo Akira Uekita:** inverte.  
**Erika Miwa Takahama:** M.  
**Luiz Morais:** Ah, o esquerdo aí.  
**Gustavo Akira Uekita:** É  
**Luiz Morais:** Tá certo. Mas interessante,  
**Gustavo Akira Uekita:** aqueleum.  
**Luiz Morais:** quando as pessoas compartilham a tela, deve ser porque inverte, né? Eu compartilho na tela e parece que eu tenho no outro lado.  
**Guilherme Malinski:** Ah, é quando a pessoa tá vendo a sua tela no computador dela.  
**Luiz Morais:** Se  
**Guilherme Malinski:** né? É diferente do que você tá vendo aí, né?  
**Luiz Morais:** ou quando eu tô vendo a outra pessoa vendo a minha tela no computador dela,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** É meio é é meio estranho  
**Luiz Morais:** não sei se é isso.  
**Guilherme Malinski:** mesmo.  
**Luiz Morais:** Que vai se atrasar aqui.  
**Thiago Lobo Da Silva:** pessoal.  
**Luiz Morais:** Disse que vai se atrasar. quiserem seguir. Eu queria falar por último porque eu já vou puxar um pouco de pos dele, mais po dele do que dele. Então melhor possível.  
**Gustavo Akira Uekita:** Beleza, então podemos começar. Vocês já querem começar, pessoal?  
**Guilherme Malinski:** Acho que podemos  
**Gustavo Akira Uekita:** Beleza, então vamos lá,  
**Thiago Lobo Da Silva:** Beleza,  
   
 

### 00:06:56

   
**Gustavo Akira Uekita:** pessoal, começando. Se o Luiz quer falar por último, vai lá, Thaago. A gente só pode.  
**Thiago Lobo Da Silva:** boa. Eh, bom, essa de atualizar e unificar o Postman, né? Ontem eu abri o PR ã dentro do nosso repositório, né, tirando de Dav CR Experience, baseado também no na nas atualizações do Open API. E também ã já aproveitei para criar uma skill ali de atualizar sempre o Postman sazonalmente ou ligado ali no PNPI também. Aí ontem indo já pro que a gente tá cuidando agora, eu peguei essa de migrar o HTTP do microfront, né, pro Bidit. Aí tô cuidando desse cara, acho que tá bem escrito aí, não vou ter muitas dificuldades. E pegando de referência aí o que vocês fizeram também já no Bedit, acho que hoje consigo abrir o per desse cara. está no mudo, Luiz.  
**Luiz Morais:** Opa, sub aí, ó. Depois no meio do caminho mudou para Biomet Capture. Aí é bom dar uma olhada. Vou até ver se já corrigi as outras, porque pode confundir o  
   
 

### 00:08:13

   
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Ah, beleza,  
**Gustavo Akira Uekita:** Eh, eu já mudei na tarefa que você tá fazendo,  
**Luiz Morais:** Claudinho.  
**Gustavo Akira Uekita:** tá, Thaago?  
**Thiago Lobo Da Silva:** beleza.  
**Gustavo Akira Uekita:** Aí eu eu também eu percebi isso também no meio do caminho da minha eu tava assim, é, o Claudinho tá fazendo no biometric. Não, não é no biométric, é no biometric capture.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Cludinho dobrou o a cota. Agora vocês viram parceria com a  
**Gustavo Akira Uekita:** E  
**Thiago Lobo Da Silva:** Ah, é. Só pass.  
**Luiz Morais:** SpaceX.  
**Gustavo Akira Uekita:** sim, muito bom. Beleza. Eh, essa aqui já tá dontem eu coloquei para don a parte da bases de teste rend residência. O pessoal de fraude já mandou paraa CAP até eles fazer o back test. Ã, também foi pra donrar base layout do bioedit também. H, junto com o contrário de cota, que se vocês quiserem dar uma olhada mais também não tem problema, podem lá comentar lá no Spike.  
   
 

### 00:09:19

   
**Gustavo Akira Uekita:** Eh, e eu peguei essa ontem do migrar componente de MFE para o novo monep. Eh, eu tô fazendo essa tarefa até que é bem grandinha, que tem que migrar todos os componentes, separar a parte de client da parte de Já tô fazendo essa parte.  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** Eh, sem impedimentos. Hoje de manhã também eu eu fiz um teste em produção da CAF em si, já tá funcionando, pessoal. Então, tipo, eh, nosso fluxo de produção também funciona. Ou seja, antes a gente só tinha feito testes de station na CAF, agora fizemos um teste em produção, funciona também. Só tô esperando o time de decision em fazer a verificação se deu tudo certo do lado deles também. Da minha parte é isso, Luiz. Boa noite,  
**Luiz Morais:** Boa. Eh, ontem eu atuei nessa aí de configurar o roteamento, mas de um certo ponto, eh, revisando PRs, tá? revisão PR do que Aurel tava mandando lá de dopens. Aí para dar até um contexto antes, tinha subido ele tinha subido um PR de padronização de arquitetura de aplicações backend cot, né, onde ele padronizava as abordagens lá em quatro estilos de arquitetura hexagonal, híbrida, etc.  
   
 

### 00:10:48

   
**Luiz Morais:** Só que ainda estava com o a validação arquitetural manual. E aí, anotando os PRs, eu propus para ele outra abordagem. Inclusive aprendi lá no mapa de desenvolvimento, fiz um curso de DDD, eh, uma abordagem mais automatizada, que era mais simples, era mais robusta e bem mais escalável. E ele gostou da ideia, pediu para puxar esse ADR. Aí eu puxei o ADR ontem mesmo, tô hoje mesmo eu consigo finalizar e volto para essa outra tese. A gente pegou no meio da conversa, hein? Eh, o Aurélio tinha subido um ADR de padronização de arquitetura de back cot. Inclusive, a gente precisa tirar um tempo para poder comparar e a partir daí abrir um spike de refatoração dos nossos nossas aplicações. Eh, aí eu notei que a abordagem de validação ainda estava manual. Eu propus umas melhorias que aprendi naquele curso lá que a gente fez, eu tinha feito mapa de desenvolvimento, fazendo ainda na verdade e uma validação automatizada que é mais simples, que é declarativa, que é robusta, porque você escreve um arquivo só, ela fica por osmose validando todo o repositório, então custa bem menor. Ele gostou bastante da ideia, pediu para eu, na verdade gostou, né?  
   
 

### 00:12:10

   
**Luiz Morais:** falou que gostou bastante, ele pediu para puxar esse adrícever esse ADR e depois eu volto a pegar esse tes aí do configurar o roteamento do index de biometric e  
**Henrique Luiz Sousa:** Boa, cara. Só toma cuidado com relação a tempo,  
**Luiz Morais:** resolve.  
**Henrique Luiz Sousa:** porque tava dando uma revisada com o Gui e no nosso roadmap aqui no planejamento para Q2 e as coisas estão bem apertadas. a gente tem que sempre ter essa atenção e balancear, porque a gente eh avança com o ADR, mas não cumprir os objetivos aqui de Q2, aí pode não ser legal para nós, tá? Então vamos sempre balancear, né, essa essas demandas que chegam versus do que que a gente tem priorizado. Aí até o o ponto que você comentou de revisar os nossos as nossas aplicações, acho que vale muito a gente deixar aberto já o card, né, um um débito técnico pra gente revisar e assim que tiver um tempo a gente olha para ele. Só não dá para para ele ir entrando agora.  
**Luiz Morais:** Uhum. Boa. Muito bom. Não, eu só puxei esse daí porque seria um um ADR rápido e eh desculpa e já tá rodando em documents, então seria importante antes de documents criar um passivo para depois refaturar, mas é coisa rápida, eu já termino hoje.  
   
 

### 00:13:39

   
**Luiz Morais:** Eh, essa questão de priorização do prazo também já leva pro outro pós dele que eu ia trazer. Alguém tem mais algum assunto? Não, pode entrar no pós? Acho que não, né?  
**Guilherme Malinski:** Eu tenho só uma dúvida. Eh, ô Gu, aí você tava falando cedo ali do teste que a gente fez com o time de Decismo, para receber e as informações ali do Verify Docs. Qual que é o próximo passo ali para agora é o time de risco que alinha com o time de motores paraa criação do driver ou a gente precisa passar alguma coisa ou eles se viram  
**Gustavo Akira Uekita:** Ah,  
**Guilherme Malinski:** lá?  
**Gustavo Akira Uekita:** como não tem nenhum campo adicional da CAF, né, para metadata, etc. nos casos de documentos copia manager, ã, eles só tem que verificar o que que eles esperam lá do lado deles, né? Por exemplo, eh, na parte de recomendação, temos dois campos que vai para pra produção, né? Tanto recomendação quanto status final da análise. No caso da CAF,  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** a gente não eles lançam como aprovado e aprovado, rejeitado, rejeitado, etc. Então, a gente pode a gente pode conversar com o time de risco, falar que são esses o os campos e eles conversam com motores,  
   
 

### 00:15:00

   
**Guilherme Malinski:** Tá bom.  
**Gustavo Akira Uekita:** tá bom?  
**Guilherme Malinski:** Depois você me manda esses dois campos ali, por favor, no slack. Aí eu já mando uma mensagem lá pra Bruna ir adiantando com o time de  
**Gustavo Akira Uekita:** Beleza, mas provavelmente não vai ter nenhum impacto e vai ser bem rápido de fazer também,  
**Guilherme Malinski:** motor.  
**Gustavo Akira Uekita:** porque na teoria os campos já existem hoje e vão continuar  
**Guilherme Malinski:** Tá. E uma dúvida,  
**Gustavo Akira Uekita:** existindo.  
**Guilherme Malinski:** isso é tanto pro manager quanto pro documentos não estruturados, é a mesma  
**Gustavo Akira Uekita:** Ah, sim,  
**Guilherme Malinski:** coisa.  
**Gustavo Akira Uekita:** por causa que o manager é o documento não estruturados é um tipo de  
**Guilherme Malinski:** Entendi.  
**Gustavo Akira Uekita:** manager.  
**Guilherme Malinski:** Tá bom, fechado. Obrigado, viu? Vai lá, Luiz.  
**Gustavo Akira Uekita:** Tá.  
**Guilherme Malinski:** Yeah.  
**Luiz Morais:** Boa. Eh, por enquanto é mais para informar porque foi o pessoal puxado, eu tinha na época do Spike puxado uma discussão, tinha falado com vocês sobre a questão do BFF, né? diferença de abordagens. E aí quem tinha comentado era mais Mateus, o Renançã e o Aurélio começar a comentar mais agora.  
   
 

### 00:15:54

   
**Luiz Morais:** Eh, mas para contexto rápido, Mateus tinha recomendado fazer primeira migração do fronte devido à diferença de abordagem, eh, diferença mais de design mesmo, estrutura, de pastas, de arquivos bem diferentes, é o a composição da PI com Graph, etc. a gente tinha conversado antes. Ahã. Hoje o Aurélio já meio que liberou pra gente fazer migrar a essa API Composition na unha mesmo. Uma recomendação diferente da do Mateus. Eh, a gente não precisaria usar o graf, poderia trazer fazê-lo na unha. Eh, e também tá recomendando fazer o o BFF junto. Porém, essa segunda questão de migrar o BFF junto do fronte, eh, pelo que eles estão falando lá, que não está claro ainda, exige uma grande mudança eh de um aceitar uma grande diferença de estrutura. a nossa estrutura hoje de pacote a tá bem diferentes. Então eu vou colocar um de lá para eles verem essa grande diferença para ver se é isso mesmo. Eh, se eles aprovam a gente ficar padrão lá de design de diretórios bem diferentes. Ah, se for, a gente, né, já conversa aqui sobre migrar esse esse fron esse BFF juntos aqui. e uma estratégia também pra gente conseguir fazer dessa mudança aí da recomendação do Mateus para essa recomendação agora que eu estão trazendo sem impactar no prazo, tá?  
   
 

### 00:17:25

   
**Luiz Morais:** Eu trouxe isso mais para informar para vocês o que está acontecendo, vocês poderem acompanhar lá. Mas a princípio vou colocar isso de par aí para eles perceberem, porque pelo que eu inferi não tá claro ainda lá na conversa que a diferença mesmo de pacotes eh fica bem grande ainda. Então a gente tem que aceitar o padrão diferente ou a gente fazer uma migração estaria muito tempo, seria inviável, teria continuar quebrando.  
**Gustavo Akira Uekita:** Bom, eu acho que é válido da gente dar uma olhada, mas eu acho que impacta na entrega, tá? Eu acho que mesmo mínimo, mesmo que seja mínimo, impacto, vai ter impacto sim, principalmente do jeito que a gente faz lá, né? A gente tem uma um vest API, né? comparado com o grafel é bem diferente a abordagem. Além do que a gente tem que verificar todas essas partes de pacotes, atualizações, o que que a gente depende de Fest Pi, por exemplo, a gente teria que mudar muita coisa. Então eu acho que não vai ser tão simples  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** assim.  
**Luiz Morais:** parece pela acho que eles não inferiram essa grande diferença. E o Mateus que tem que tá mais interno lá, que fez a maior parte, ele ele inferiu mais a a diferença, ia ficar bem, tem até uns validadores lá que ia ficar só apitando, mas eu vou colocar esse de para lá e vou tentar eh incentivar a gente a não mudar  
   
 

### 00:18:54

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** nada.  
**Gustavo Akira Uekita:** Boa,  
**Luiz Morais:** para evitar  
**Gustavo Akira Uekita:** boa,  
**Luiz Morais:** impacto.  
**Gustavo Akira Uekita:** boa.  
**Henrique Luiz Sousa:** Tá. Eh, tem uma trad.  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** Isso o tempo foi aberto ainda quando o spike tava rodando e aí a gente fechou o spack pela recomendação do Mateus. Eh,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** e agora meio que estão fazendo uma segunda recomendação um pouco diferente.  
**Gustavo Akira Uekita:** Vou marcar o pessoal lá na tr,  
**Henrique Luiz Sousa:** Tá boa.  
**Gustavo Akira Uekita:** tá pessoal?  
**Henrique Luiz Sousa:** Me marca nela também que eu gostaria de acompanhar e contribuir com o que for possível.  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** Eh, deixa eu perguntar uma coisa para vocês. Eh, como que tá? Eh, eh, eu, eu entendi que tem essas diferenças de já de padrão aqui que tá meio bloqueado, né? Agora, mas olhando pro contexto de biometria, que é o que a gente começou, né? Como que vocês me diriam que tá o andamento da dessa da  
**Gustavo Akira Uekita:** Ah, por enquanto tá indo bem.  
**Henrique Luiz Sousa:** migração?  
   
 

### 00:19:58

   
**Gustavo Akira Uekita:** Eh, pelo menos pela minha visão, tá indo bem. A gente tá conseguindo fazer a migração de forma correta. Eh, a gente tá entrando nos passos mais críticos agora, que seriam a migração tanto das páginas quanto da parte do client. Eh, passando essa parte, a gente já praticamente vai ter entregado,  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** né? Só faltaria as coisas adicionais que a Érica pediu como a página, página de finalização, né? Página de sucesso e a parte de testes,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** né? Sim, testes em stage, teste de produção,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** mas estamos indo bem.  
**Henrique Luiz Sousa:** Hoje você, né? Hoje vocês diriam que tá em quantos por co mais ou menos assim? Pode ser um número bem enxutado, tá? Não precisa se se preocupar muito  
**Gustavo Akira Uekita:** O que você acha, pessoal?  
**Henrique Luiz Sousa:** não.  
**Gustavo Akira Uekita:** Luis Thaago também  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** como Uhum.  
**Thiago Lobo Da Silva:** próximo de 40, talvez  
**Gustavo Akira Uekita:** É, também tô aí por aí uns 37,  
   
 

### 00:20:47

   
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** 40%.  
**Henrique Luiz Sousa:** Ле.  
**Gustavo Akira Uekita:** Que que você acha, Luis?  
**Luiz Morais:** no nas tesqs aqui, tá em 16, mas eh pela quad isso contam dois,  
**Gustavo Akira Uekita:** Por causa que conta os dois, né?  
**Luiz Morais:** mas eu estou,  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** né, concordo com vocês que a gente tá indo mais rápido do que o planejado.  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** Temos que tomar esse cuidado porque as tesques mais demoradas são essas próximas três, quatro aí. Mas é como a Kira falou,  
**Gustavo Akira Uekita:** S.  
**Luiz Morais:** a gente passou dessas três, quatro aí que a gente consegui até o final da semana. O resto praticamente a já tá finalizando. Então a gente tá indo bem,  
**Thiago Lobo Da Silva:** É, que perspectiva até o final da semana é bom,  
**Luiz Morais:** mas a gente tá indo bem,  
**Thiago Lobo Da Silva:** né? Daí a gente vai ter  
**Luiz Morais:** mas é bom evitar, por exemplo, comprometer redução ou gerar expectativa de redução de base e tudo devido a à complexidade  
**Thiago Lobo Da Silva:** uma  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** maior. Tá, estamos entrando  
**Henrique Luiz Sousa:** Não, beleza, beleza.  
   
 

### 00:21:44

   
**Luiz Morais:** agora.  
**Henrique Luiz Sousa:** É mais mais para entender o estado atual mesmo. Obrigado,  
**Luiz Morais:** Tá conforme o planoado,  
**Henrique Luiz Sousa:** gente.  
**Luiz Morais:** né? Aí até melhor um pouquinho,  
**Gustavo Akira Uekita:** Tá, tá um pouquinho adiantado,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** mas é  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** pouquíssimo.  
**Henrique Luiz Sousa:** a gente sabe que uma gordurinha é bom a gente ter, que sempre tem algum imprevisto no final, né? Mas  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** E aí, esse daqui,  
**Henrique Luiz Sousa:** beleza.  
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** esse ADR, eu tô fazendo por onde, como eu te falei, eu puxei só porque já tava em doc, senão a gente ia gerar um débito grande depois, mas eu até dei uma aplicada para não comprometer nada aqui,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** porque eu tô totalmente fechado com o prazo aqui do da do manual, viu?  
**Gustavo Akira Uekita:** Eh, e é tanto que eu eh essa era uma coisa que eu ia até perguntar pro Henrique.  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Eh, em relação aos PRs de document que estão sendo abertos, né? Estão sendo abertos muitos PRs em document, ã como a gente lida com isso?  
   
 

### 00:22:39

   
**Gustavo Akira Uekita:** Porque assim, às vezes a gente vai lá dá uma olhada quando é um PR menor,  
**Luiz Morais:** A  
**Gustavo Akira Uekita:** né? Mas querendo ou não,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** tem alguns teve PR que era 69 arquivos. Então, eh,  
**Henrique Luiz Sousa:** Quem que abriu o PR?  
**Gustavo Akira Uekita:** Aurélio,  
**Henrique Luiz Sousa:** Aurélio, é,  
**Gustavo Akira Uekita:** eh,  
**Henrique Luiz Sousa:** é bom dar, é importante revisar,  
**Gustavo Akira Uekita:** não,  
**Henrique Luiz Sousa:** né, acompanhar o que tá acontecendo, porque documento é nosso. Quem vai acompanhar,  
**Gustavo Akira Uekita:** sim.  
**Henrique Luiz Sousa:** quem vai fazer qualquer ajuste depois somos nós, né? Então é bom a gente tá por dentro. Mas se ele já tá,  
**Gustavo Akira Uekita:** Ah.  
**Henrique Luiz Sousa:** vamos entender que o que ele tá fazendo é algo que ele tá salvando de entrar no nosso roadmap. Então é agradecer. Obrigado, Aurélio. E  
**Gustavo Akira Uekita:** Obrigado.  
**Henrique Luiz Sousa:** falou:  
**Gustavo Akira Uekita:** Ah, não, é só por uma questão de priorização mesmo, tipo se a gente para um tempo ou se a gente pra gente encaixar  
   
 

### 00:23:28

   
**Henrique Luiz Sousa:** Aham.  
**Gustavo Akira Uekita:** dentro da encaixar dentro do roadmap também, por causa que querendo não tirar tempinho pra gente fazer as coisas,  
**Henrique Luiz Sousa:** Sim, sim.  
**Gustavo Akira Uekita:** as análises, etc.  
**Henrique Luiz Sousa:** Mas ele tá mandando para pedindo, ele tá já mandando merge também ou tá esperando a aprovação,  
**Gustavo Akira Uekita:** Não, ele pede, ele pede pra gente  
**Henrique Luiz Sousa:** né? Uhum. Né? Então a gente tem que ter um tempinho,  
**Gustavo Akira Uekita:** aprovar.  
**Henrique Luiz Sousa:** sim. Vamos entender que ele é um um quarto membro do time que tá contribuindo também aqui.  
**Gustavo Akira Uekita:** Beleza.  
**Henrique Luiz Sousa:** Então,  
**Gustavo Akira Uekita:** É, era só essa questão mesmo, tipo, só pra gente validar isso.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** E os clones estão orelha. Ah, eh, ontem o pessoal de Comunicate respondeu um chama uma pergunta minha em relação a o dúvida que o time de home tinha para com a gente, que é sobre o Twil Flex, tá? Ã, atualmente o que que acontece? A gente usa o para fazer as comunicações de trush, ou seja, envio de links e por seja SMS ou WhatsApp.  
   
 

### 00:24:37

   
**Gustavo Akira Uekita:** O SMS WhatsApp ele vai pro MDO Communication porque a gente usa o  
**Thiago Lobo Da Silva:** Вот  
**Gustavo Akira Uekita:** webs, certo? O MDO Comunication é o antigo, antiga via que o time de operações utilizava para fazer parte de dessas comunicações. Hoje em dia o pessoal usa mais flex para verificar as mensagens, já vai est mensagem com lá com consultores, etc. Tá bom? Eh, isso só vai acontecer quando a gente migrar para eles. Se eu tinha perguntado se tinha objetivo fazer com, não tem. E então, basicamente, se a gente quiser que as nossas comunicações vá para TFlex, que acompanhe o consultor sem o consultor ter que ir lá sair da Tiflex, entrar no MDA de communication, causando uma certa fricção ou um certo uma certa confusão até pro cliente por causa que vai com outro número,  
**Thiago Lobo Da Silva:** He.  
**Gustavo Akira Uekita:** então a gente teria que migrar para íris, tá bom? Mas isso é só mais um caso de uso pra gente ficar  
**Luiz Morais:** pelo que tu pelo contato que tu já teve Aira,  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** tu acha que o esforço seria muito grandeação?  
**Gustavo Akira Uekita:** Pô, cara, tem um esforcinho de migração sim, por causa que a gente teria que a ã O que que acontece hoje no Hermes, o Hermes ele tem template global, né?  
   
 

### 00:25:55

   
**Gustavo Akira Uekita:** Eu tenho os templates globais lá, né? Que é o template de WhatsApp que a gente usa para mandar mensagem, certo? Todo mundo tá aqui sabe o que é um template de WhatsApp.  
**Thiago Lobo Da Silva:** Mhm.  
**Gustavo Akira Uekita:** Beleza? Ã, o que que acontece no na íris atualmente é template por  
**Thiago Lobo Da Silva:** Sì.  
**Gustavo Akira Uekita:** tenant,  
**Henrique Luiz Sousa:** Tem  
**Gustavo Akira Uekita:** ou seja, cada tenant é uma BU. Pensa tenant como uma BU e cada BU teria que ter um template WhatsApp nosso ou eles iriam ter que mandar o template WhatsApp que eles quisessem que a gente enviasse. Isso demandaria uma refatoração do nosso lado.  
**Thiago Lobo Da Silva:** Mhm.  
**Gustavo Akira Uekita:** E além de uma refatoração, a gente teria que salvar o template que a pessoa que mandou, por exemplo, porque hoje a gente já tá padronizado com um template de trust, certo? Outros seriam os outros templates ainda teria um problema que possivelmente pode ir um template marketing e entre outros problemas. Então seria um esforço até de migração até que um pouquinho mais alto do que o time de communication até fala que é fácil também. Eu vi lá a comunicação em si não é uma request difícil de fazer, mas é mais por esses pormenores de a gente ter um template em cada tên salvar, fazer fazer essas migraçõezinhas que seria um pouquinho mais demorado,  
   
 

### 00:27:17

   
**Gustavo Akira Uekita:** mas não também não é nenhum bicho de sete cabeças, tá bom? Mas teria sim um esforço e atrapalharia, por exemplo, Q2, mas é uma é uma coisa se pensar para Q3 ou Q4 por causa que ã no futuro vai atrapalhar mais operações,  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** pode ser mais problema, fica uma fricção com o cliente por causa que chega em outro número de WhatsApp, então o cliente pode achar que é golpe, além de que estamos fora do padrão atual, né? Que o padrão atual é é a íris, não o Hermes mais. Beleza, pessoal, mas é só pra gente colocar mais um ponto para para ir para migrar para  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** isso.  
**Henrique Luiz Sousa:** vale a gente adicionar no roadmap e e ver quando que vai ser possível executar a migração, né? Mais  
**Gustavo Akira Uekita:** Pô,  
**Henrique Luiz Sousa:** boa.  
**Gustavo Akira Uekita:** pessoal, mais algum ponto? Beleza. É  
**Luiz Morais:** No.  
**Gustavo Akira Uekita:** isso.  
**Henrique Luiz Sousa:** Fechado. Então,  
**Guilherme Malinski:** Fechou então galera,  
**Gustavo Akira Uekita:** Valeu,  
**Guilherme Malinski:** valeu aí.  
**Gustavo Akira Uekita:** pessoal.  
**Erika Miwa Takahama:** Olha aí,  
**Henrique Luiz Sousa:** valeu,  
**Erika Miwa Takahama:** pessoal.  
**Henrique Luiz Sousa:** gente.  
**Gustavo Akira Uekita:** Trabalho,  
**Thiago Lobo Da Silva:** Vale,  
**Gustavo Akira Uekita:** pessoal.  
**Thiago Lobo Da Silva:** é nós.  
   
 

### A transcrição foi encerrada após 00:28:39

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
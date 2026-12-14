# **ð Observações**  

 ago. 6, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MDZUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?usp=drive_web&tab=t.9wgrs1yoi7qk) 

  
  

### **Resumo**

Reunião abordou incidentes operacionais, atualizações de projetos e a implementação de agentes autônomos na equipe.  
  
**Incidentes e falhas operacionais**  
Falhas com suporte da Serasa causaram perda de dados e interrupção na originação de benefícios. Ficou decidido centralizar a validação de nomes para evitar duplicidades críticas.  
  
**Status dos projetos técnicos**  
Equipes avançaram na integração com backoffice e na padronização de eventos no Mixpanel. O cálculo de renda mínima foi homologado com sucesso em produção.  
  
**Agentes autônomos Creditas QI**  
Testes experimentais com Creditas QI identificaram exposição indevida de dados sensíveis nos logs. A ferramenta continua sob avaliação em repositórios selecionados para otimizar revisões de código.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Refazer Review: Refazer o review do material focando nos pontos sugeridos e nos estudos de caso para enviar a versão próxima da final para o Prodtec.
  - \[Thiago Lobo da Silva\] Analisar Backoffice: Aprofundar a análise da conexão do backoffice com o fluxo de verificação.
  - \[Gustavo Akira Uekita\] Compartilhar Repositório: Compartilhar o repositório com os padrões de eventos do Segment.
  - \[The group\] Revisar Pull Requests: Revisar os quatro Pull Requests abertos pelo agente interno Creditas QI, especialmente quanto aos logs de CPF no Datadog.
  - \[Luiz Morais\] Revisar OCR: Revisar o OCR do Thiago.
  - \[Luiz Morais\] Propor Bypass: Desenvolver uma proposta de bypass para benefícios utilizarem as novas telas da Certa.
  - \[The group\] Participar Repasse: Participar do repasse de conhecimento sobre Mixpanel e Segment com o time de componentes.
  - \[The group\] Verificar Telas: Verificar as telas da Certa para otimizar o uso do novo fornecedor e melhorar a taxa de conclusão dos usuários.
  - \[Luiz Morais\] Corrigir Branch: Alterar o nome da branch do Pull Request sobre dashboard para corrigir o conflito com caracteres não aceitos pelo Docker.

  
  

### **Detalhes**

  - **Problemas com o suporte da Serasa e impacto operacional**: Gustavo Akira Uekita relatou dificuldades persistentes com o suporte da Serasa, mencionando que novos chamados são abertos dentro de tickets já existentes, o que prejudica a resolução dos problemas ([00:04:10](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.te9dzczr2nc)) ([00:06:51](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.pj8ht1k0wtkq)). Um incidente crítico ocorreu quando uma política foi criada com um nome duplicado às 18:30, resultando em dados duplicados em campos de identificação única e falhas no Hibernate ([00:05:39](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.idlfkgiwx3mt)) ([00:07:36](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.becxd1h34j1v)). Como consequência, as originações de benefícios foram interrompidas após as 18:30 e todas as biometrias e documentoscopias processadas nesse período não foram registradas corretamente no sistema, resultando na perda desses dados ([00:06:51](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.pj8ht1k0wtkq)).
  - **Discussão sobre o mercado financeiro e Deck Asset**: Thiago Lobo da Silva mencionou a movimentação dos ex-fundadores do Nubank que captaram 85 milhões de dólares para um novo empreendimento, a Deck Asset. Thiago comparou a iniciativa a um serviço de consultoria financeira via Inteligência Artificial, similar ao modelo da empresa estadunidense Westor, que atua como um agente financeiro disponível 24 horas por dia para o usuário ([00:09:34](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.ihabdihcfdrm)). Foi observado que a Deck Asset está atualmente em processo de credenciamento junto à Comissão de Valores Mobiliários (CVM) ([00:10:41](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.8f3xrt8eqbec)).
  - **Atualizações de status de Thiago Lobo da Silva**: Thiago Lobo da Silva informou que está refazendo seu primeiro review com base no feedback fornecido por Gustavo Akira Uekita, com foco na integração com o backoffice e nas conexões necessárias para o sistema, possivelmente incluindo uma integração com o Verify ([00:10:41](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.8f3xrt8eqbec)). O objetivo é produzir uma versão final para que o time possa opinar no Prodtec ([00:11:59](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.e34kes25yk47)).
  - **Atualizações de status de Gustavo Akira Uekita**: Gustavo Akira Uekita relatou que a parte de experiência de desenvolvedor (Dev Experience) está concluída e em fase de testes com o Trust. Sobre o projeto Doni, os eventos de carregamento estão sendo padronizados no Mixpanel, seguindo padrões estabelecidos no Segment após alinhamento com Mateus Alcovas ([00:11:59](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.e34kes25yk47)). Além disso, o spike do Biocore foi atualizado conforme os comentários de Luiz Morais, com a inclusão de detalhes sobre o Mobile FF e a redução da subjetividade, e Gustavo prestou auxílio na investigação do incidente operacional ocorrido na manhã do dia da reunião ([00:13:24](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.jcmr4wkox7l5)).
  - **Atualizações de status de Luiz Morais**: Luiz Morais finalizou a homologação do cálculo de renda mínima e confirmou que os valores estão corretos em produção ([00:13:24](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.jcmr4wkox7l5)). Além de realizar a revisão do spike de Gustavo Akira Uekita e de outros pedidos de alteração (PRs), Luiz está preparando a revisão do OCR de Thiago Lobo da Silva e uma proposta de "bypass" para que o benefício utilize as novas telas da Cerca. Luiz também iniciará os testes com um agente autônomo de manutenção no projeto Trust, atendendo a um pedido de Aurélio ([00:14:51](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.yk0218nwulfy)).
  - **Uso de agente autônomo de manutenção (Creditas QI)**: A equipe discutiu a utilização do agente interno denominado Creditas QI, que possui autonomia para realizar revisões de código (PRs) e verificar a observabilidade dos sistemas, tendo inclusive identificado a exposição indevida de CPFs nos logs do DataDog ([00:14:51](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.yk0218nwulfy)). O agente, que ainda é considerado experimental e ocasionalmente apresenta comportamentos como o envio de comentários excessivos, está sendo testado em repositórios selecionados, incluindo Kong, Nucle e Dev Experience ([00:16:10](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.8x0obishgtuj)).
  - **Métricas de desempenho e próximos passos**: Gustavo Akira Uekita observou que os kits de desenvolvimento de software (SDKs) estão performando adequadamente, mas a biometria e a documentoscopia apresentam taxas de conclusão baixas, reforçando a necessidade de avaliar as novas telas da CAF. Foi agendada uma reunião quinzenal com o time de componentes para o dia seguinte, e Gustavo pretende realizar uma sessão de compartilhamento de conhecimento sobre o uso de Mixpanel e Segment ([00:20:05](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.ob1s5lght9pr)). Luiz Morais foi orientado a corrigir o nome da branch de seu PR de dashboard devido a um conflito de caracteres que não são aceitos pelo Docker ([00:21:29](https://docs.google.com/document/d/1gIkLfJthCHm2WlBqvA6xBFQGk9EcvlRR-WP7zuoecjA/edit?ouid=108913238464406425154#heading=h.buvhqxcfjm5m)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jBS01TD9Nlv0DY119MHNDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 6, 2026

## **\[Trust\] Daily - Transcrição**

### **00:04:10**

  

**Luiz Morais:** E aí, Akira? Bom dia. Tudo joia?

**Gustavo Akira Uekita:** Bom dia, Luiz. Tudo bem? Eh, tudo bem, aspas.

**Luiz Morais:** Por que não?

**Gustavo Akira Uekita:** Eh, eh, vamos começar pelas boas, vamos começar pelas má notícias ou as péssimas? Vamos começar pelas ruins.

**Luiz Morais:** Yes.

**Gustavo Akira Uekita:** Eh, lembra ontem quando a gente, eu tava falando que o Serado estava meio que deixar a gente um pouco na mão em relação ao suporte. Já viu o último e-mail? Eh, último e-mail de ontem às 5:30. Sabe o que era? Eles falando atendimento registrado através do ink,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** ou seja, eles abriram outro chamado dentro do chamado, dentro do chamado.

**Luiz Morais:** Será quer perder a vez?

**Gustavo Akira Uekita:** Nossa senhora, estão fazendo força. Esse daí já eu já amanheci já assim. Ai Jesus, que que é isso? Aí teve a Aí você quer saber a mais a

**Luiz Morais:** Vai devagar aí,

**Gustavo Akira Uekita:** best.

**Luiz Morais:** hein?

  
  

### **00:05:39**

  

**Gustavo Akira Uekita:** Lembra que ontem o time de fraude eh lançou um lançou as duas

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** políticas apartadas?

**Luiz Morais:** vi, cara, tinha duas trades e o último problema do Víor. Tu já chegou a olhar se tem relação.

**Gustavo Akira Uekita:** A a o que que aconteceu?

**Luiz Morais:** É.

**Gustavo Akira Uekita:** Eu e o zagueto ficamos hoje de manhã.

**Luiz Morais:** al

**Gustavo Akira Uekita:** fazendo esse esse trouble shoot, cara. Não é que adicionaram a política com o mesmo nome

**Luiz Morais:** Ah, também é demais.

**Gustavo Akira Uekita:** aí os caras fazem pesquisa por nome lá dentro da política. Sai do resultados. O que que acontece com o Spring, ó?

**Luiz Morais:** Ai,

**Thiago Lobo da Silva:** OP aí, pessoal. Demora

**Luiz Morais:** Spring Boot B.

**Thiago Lobo da Silva:** aí.

**Gustavo Akira Uekita:** Ah, tranquilo, Caras. Por enquanto o Henrique também não chegou. Ah, sabe que Ô Thago, eu tava comentando com o Luiz, né?

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** Serasa ontem 5:30 sobre os chamados que a gente tinha aberto, abriu um novo chamado.

  
  

### **00:06:51**

  

**Thiago Lobo da Silva:** Bom,

**Gustavo Akira Uekita:** Oxe,

**Thiago Lobo da Silva:** bom.

**Gustavo Akira Uekita:** sabe aquela sensação de você tá no você tá tentando fazer um suporte com e eles

**Thiago Lobo da Silva:** A que transferem pro

**Gustavo Akira Uekita:** ficam,

**Thiago Lobo da Silva:** começo,

**Gustavo Akira Uekita:** eles te transferem num departamento?

**Luiz Morais:** Você

**Gustavo Akira Uekita:** Eu tô sendo transferido de departamento já. Não é aqui, não é aqui.

**Thiago Lobo da Silva:** mano.

**Luiz Morais:** começou na URA, depois entrou pro nível 500 da Ura,

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** agora começou com o robô Iar. daqui a não sei quantas vezes entrar falar com o

**Gustavo Akira Uekita:** Eh, daqui a pouco eu falo com o mano, gente. Relaxa. Mais mais quatro interações.

**Luiz Morais:** mano.

**Gustavo Akira Uekita:** Ã,

**Thiago Lobo da Silva:** Me

**Gustavo Akira Uekita:** e a gente não tava originando ontem. Depois das 6:30 a gente não originou mais.

**Thiago Lobo da Silva:** que m\*\*\*\*.

**Gustavo Akira Uekita:** Por quê?

**Luiz Morais:** Fizeram o deploy à noite,

**Gustavo Akira Uekita:** Porque 6:30 os caras

  
  

### **00:07:36**

  

**Luiz Morais:** não foi? Eer depló no final do dia.

**Gustavo Akira Uekita:** me lançam uma política

**Luiz Morais:** Meu Deus, cara.

**Gustavo Akira Uekita:** nova,

**Luiz Morais:** Como é que uma pessoa de TI não sabe disso ainda? Que não pode, rapaz.

**Gustavo Akira Uekita:** criaram uma política com o mesmo nome às 6:30. Aí começou a dar o quê? Resultado duplicado em D que era para ser único. Aí a gente não originou em benefícios aí. Que legal. Tá, não originou. É forte. 5%.

**Thiago Lobo da Silva:** Incrível.

**Gustavo Akira Uekita:** Horrível. Aí eu aí eu tava analisando, né? Falei assim: "Caraca, me dia maravilhoso de acordar assim,

**Thiago Lobo da Silva:** Delícia de

**Gustavo Akira Uekita:** ó.

**Thiago Lobo da Silva:** dia.

**Luiz Morais:** Aí quiser te contar salários isso daí pessoa

**Gustavo Akira Uekita:** Não, se descontários era podia a gente nunca mais receber aquela.

**Thiago Lobo da Silva:** É um ano sem salário, tá?

**Gustavo Akira Uekita:** Eu sem salário.

  
  

### **00:08:29**

  

**Thiago Lobo da Silva:** Um ano não, dois anos sem salário. anos sem

**Gustavo Akira Uekita:** Sem salário da equipe ainda conjunto. Eh, o que que acontece? Quando eles adicionaram a política nova,

**Thiago Lobo da Silva:** salário.

**Gustavo Akira Uekita:** eles não se preocuparam muito com o nome. Aí eles adicionavam um nome lá igual o que tinha anteriormente. E a política é pesquisada por nome dentro de dessa. Aí vai pesquisar por nome e vai aparecer duas políticas com o mesmo nome. Aí o o Ibernate vai ficar muito feliz com isso. Berd só falou: "Não vou trabalhar". Aí todas as biometrias que fizeram, todas as biometrias, documentoscopias, documentoscopias managers que fizeram ontem, depois das 6:30, não estão em 10, ou seja,

**Thiago Lobo da Silva:** Hum.

**Gustavo Akira Uekita:** não chega no crio,

**Thiago Lobo da Silva:** É,

**Gustavo Akira Uekita:** ou seja, perdendemos tudo.

**Thiago Lobo da Silva:** a gente tem estação IA hoje. Ah, tem. Vocês viram mudando um pouco de assunto aí, a decade dos ex-fundadores da do do

  
  

### **00:09:34**

  

**Gustavo Akira Uekita:** É. Ah, tô ligado. Ah,

**Thiago Lobo da Silva:** Nubank saíram do saíram do Stalf com 85 milhões de dólares de

**Gustavo Akira Uekita:** é do nada

**Thiago Lobo da Silva:** SID, cara.

**Gustavo Akira Uekita:** assim, você olha, você fala: "Cara, o bicho do nada chegou." Eu só não entendi muito bem o movimento. Eu só eu eu entendi o que que o resultado, mas não entendi o que eles fizeram, não. Eu falei: "Caraca,

**Luiz Morais:** Eu vi a mas eu não li não.

**Gustavo Akira Uekita:** bicho".

**Thiago Lobo da Silva:** Tipo, o que a empresa faz? Cara,

**Gustavo Akira Uekita:** Aham.

**Thiago Lobo da Silva:** eu entendi porque eu já eu lá fora tem o Westor, não sei se vocês já ouviram falar desse cara que é fundado por brasileiros, mas é eh não funciona no Brasil, só nos Estados Unidos. E eles são a mesma coisa que a Deckad tá fazendo aqui, que é basicamente substituir o agente de finanças do banco lá por uma agente de A que entende você e tá 24 horas por dia com você.

**Gustavo Akira Uekita:** ك

**Thiago Lobo da Silva:** Então é o que eles fizeram aqui, né, com a Deckade.

  
  

### **00:10:41**

  

**Thiago Lobo da Silva:** Então eles são advisor de finança, de investimentos. Mas e

**Gustavo Akira Uekita:** Justo.

**Thiago Lobo da Silva:** ah,

**Gustavo Akira Uekita:** Eu dou uns eu estou esperando a CVM se pronunciar agora.

**Thiago Lobo da Silva:** eles já estão tudo certinho porque tá tá ali, ó. Eh,

**Gustavo Akira Uekita:** CNP

**Thiago Lobo da Silva:** a DEC Asset está em processo de credenciamento perante a comissão de valores mobiliários

**Gustavo Akira Uekita:** justo.

**Thiago Lobo da Silva:** mobiliários.

**Gustavo Akira Uekita:** Nossa, o Henrique e o eu que não vamos conseguir entrar.

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** Acho

**Thiago Lobo da Silva:** Bora lá então. Posso compartilhar aqui hoje? Pera aí.

**Gustavo Akira Uekita:** prosseguimento.

**Thiago Lobo da Silva:** Aí, bora começar por mim aqui. Eh, eu mandei lá, né, o primeiro review,

**Gustavo Akira Uekita:** Vai

**Thiago Lobo da Silva:** acho que ontem ou anteontem. Obrigado, Akira, pelo feedback lá. Eu tô refazendo aqui, focando no os pontos que você falou e aí acho que tá falando dia. Hoje também dou uma relida.

  
  

### **00:11:59**

  

**Thiago Lobo da Silva:** Yeah. algumas vezes ali, tento extrapolar os pontos, fazer uns cases ali e aí eu mando já uma versão eh mais próxima da final lá no Prodtec para todo mundo opinar. Beleza? Eh, acho que vário, muito válido o seu ponto. Eu me constrei muito no backoffice. Ã, e vou aprofundar mais onde esse cara vai se conectar, né? porque ele vai ter que entrar ali junto com depois verify ou algo do tipo. Eu vou focar nisso. Muito obrigado. passando agora para você,

**Gustavo Akira Uekita:** Tá. Beleza, pessoal. O a parte de Dev Experience já foi tudo praticamente. Eu tô só conectando agora com trust para fazer testes, etc. Eh, da parte de Doni, ontem eu passei também os erros de loading, etc., que não são eventos tão eh padronizados, né? São eventos mais livres do Serasa. E eu coloquei dentro lá do mixpel também discutindo os padrões com, na verdade pegando os padrões com Mateus Alcovas, já tinha um padrão para isso, já tem até um repositório falando sobre isso, depois eu compartilho com vocês, mas no geral já tem todos os eventos do segment que são consumidos, que são específicos para cada tipo de interação do usuário ou não interação também.

  
  

### **00:13:24**

  

**Gustavo Akira Uekita:** H, do Biocore. Eu já refiz a primeira parte que o Luiz pediu, tá? Então, eu vi os comentários do Luiz, adicionei mais alguns pontos que eu que eu percebi que estavam muito subjetivos, eh, na verdade implícitos, né? Eu já resolvi essa parte também e coloquei a parte do mobile FF também porque ficou implícito e eu queria deixar um pouco mais explícito no spike em si. Eh, além disso, fiz alguns suportes, algumas ajudas pro pessoal de 10, né? Como hoje de manhã tivemos aquele incidente, eu ajudei a fazer a investigação, além de outros problemas que apareceram, como por exemplo Renan falando sobre stage ontem, mas no geral tá tudo certo, já tá tudo nos conformes e tudo estável.

**Thiago Lobo da Silva:** Muito bem,

**Luiz Morais:** Boa.

**Thiago Lobo da Silva:** Luiz.

**Luiz Morais:** Ontem da pisa dele até um pouco cheio. Teve one a one que teve a planning que depois não teve, teve o refining, um tempinho dando uma enxugada em alguns pontos também. Eh, mas de ontem para cá, além disso, eh, homologuei o cálculo de renda mínimo. O pessoal liberou em produção, eu verifiquei, tava aparecendo os cálculos, fez uns testes para ver se tava batendo, eh, e tá tudo OK lá.

  
  

### **00:14:51**

  

**Luiz Morais:** Então, já encerramos isso daí. Eh, vou até matar essa essa tesquec aí. Hã, arrastar, na verdade, só para dona. Ã, sim, também fiz a revisão do Spike do Akira, além de outros PRs que eu revisei. Eh, estou fazendo review meu aqui além do do que o Cláudio fez dos PS da Tela da Certa. Vou mandar alguns aqui para review do time e aí voltar. fazer o review do OCR do Thagão.

**Thiago Lobo da Silva:** Bom,

**Luiz Morais:** Eh, também eu vou fazer previsto aí para fazer uma proposta de bypass para benéfit usar o poder

**Thiago Lobo da Silva:** M.

**Luiz Morais:** usar o as novas telas da cerca também. Ah, tá na fila que tá cheio aí, minha fila. A Aurélio pediu para contribuir com agente autônomo de manutenção no projeto. Ele eh pega vários projetos, mas a gente vai testar em trust, mas isso aí é sem pressa para não atrapalhar a demanda. Ele vai buscar cobertura de teste, refactor, eh falha de segurança, logência, essas coisas.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** esse agente já tá fazendo um um belo trabalho lá dentro de document. Se a gente tem que verificar os perrs que foram abertos ontem.

  
  

### **00:16:10**

  

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** Foram abertos quatro perrs, tá, pessoal? Eh, alguns pontos críticos em relação à observabilidade, né? Tem, ele percebeu que tem alguns CPFs sendo logados em no data doog, então é bom a gente dar uma olhada.

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** Sim, mas é bem interessante.

**Luiz Morais:** Tava até pensando em fazer um agente assim, ó. Pessoas já fizeram, a gente tem uma ideia, tem que fazer logo, porque provavelmente a pessoa tá pensando igual.

**Gustavo Akira Uekita:** Ah, cara, você já viu o Kai? O que? OK.

**Luiz Morais:** Não.

**Gustavo Akira Uekita:** Na verdade,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** OK.

**Luiz Morais:** não, não é que não acredit aqui.

**Gustavo Akira Uekita:** Eh, aqui dentro a gente tem um agente chamado Creditas Keado em alguns repositórios, eh, Dev experience, e repositórios mais crosses, tá sendo testado, menos customer journal widget para não atrapalhar fluxo de desenvolvimento, mas ele tem a tendência de ser nosso code rapt interno, tá? Ele vai fazer review de PR, ele já até coloca quantos tokens gastou, quanto de quanto foi o custo para fazer aquelas análises.

  
  

### **00:17:32**

  

**Gustavo Akira Uekita:** Ele tem uma autonomia bem grande. Eh, ainda tá meio bugado porque ele me colocou 140, eu já fiquei brigando com ele durante um tempo de 140 comentários em um PR,

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** mas assim, é bem interessante. Depois se vocês quiserem ver, eh, se vocês quiserem ver o projeto em si, ele se chama Acreditas QI.

**Thiago Lobo da Silva:** Близ.

**Gustavo Akira Uekita:** Aí ele tá dentro da dos repositórios, tá tudo liberado pra gente ver. Tanto que ele roda uma action lá e fica bem

**Luiz Morais:** Tem

**Gustavo Akira Uekita:** legal,

**Thiago Lobo da Silva:** Boa. Ja.

**Luiz Morais:** que ver ter um bugget para desenvolver nessas iniciativas

**Gustavo Akira Uekita:** cara. BT nossa,

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** a gente devia ter, não sou o budget, a gente teria ter o tempo também.

**Luiz Morais:** É 50 de tempo

**Gustavo Akira Uekita:** E tempo é uma coisa,

**Luiz Morais:** mesmo.

**Gustavo Akira Uekita:** eh, o tempo é uma coisa bem escassa, tanto eh,

**Luiz Morais:** Acredita QI de Q mesmo ou de

**Gustavo Akira Uekita:** isso. Eh, deixa eu te mandar o repositório aqui.

  
  

### **00:18:33**

  

**Luiz Morais:** que eu coloquei aqui aparece

**Gustavo Akira Uekita:** Eu mando aqui no chat.

**Luiz Morais:** nada

**Gustavo Akira Uekita:** Mandei aqui no chat. Ele é o que I.

**Luiz Morais:** barra aí que estresse.

**Gustavo Akira Uekita:** É um poster bem interessante que eles fazem várias coisinhas, ou seja, ele vai lá, faz o review, ele pega um verito, depois do veritito ele posta um comentário no PR e depois ele ainda aprova, reprova ou faz request change.

**Thiago Lobo da Silva:** Aí é só marcar ele no PR.

**Gustavo Akira Uekita:** Isso,

**Thiago Lobo da Silva:** Nossa.

**Gustavo Akira Uekita:** isso se você quiser, tá, gente? Isso daqui é meio que experimental ainda. Eh, hoje se você for ver as actions, ele só tá rodando em três repositores, Kong, Nucle e Dev Experience. Da última vez que eu vi, pelo menos, deve ter o mais coisa hoje, mas deve ser tipo repositório de Persons, deve Lar Hub, sabe? Mas é bem interessante dar uma olhada porque são iniciativas novas, né? Eh, agora, tanto que agora vai ter estação Ia, né? Daqui a pouquinho vai ter estação IA.

  
  

### **00:20:05**

  

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** H,

**Luiz Morais:** อ

**Gustavo Akira Uekita:** amanhã a gente tem a questão do nosso da nossa agenda semanal de A com um time de componente. Eu não lembro se era semanal ou bissemanal. É 15.

**Luiz Morais:** Quinzenal.

**Gustavo Akira Uekita:** Aí além disso, eu tô combinando com o time de components para eu passar um fazer um repaso de conhecimento para eles sobre o Mixpa no segment. Se vocês quiser participar também, eu coloco vocês. Se tiver tempo também, né? A gente a gente tá bem ocupado.

**Luiz Morais:** Não quero eh quero aquela

**Gustavo Akira Uekita:** Eu coloco sim. Eh, além disso, cara, que os os nossos SDC estão performando até que OK.

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** M. em biometria documentoscopia já é um pouco mais complicado. Eh, muitos clientes vem erros e assim, a taxa de eh a taxa de completar é bem aqui para não falar outra coisa. Eh, pensando nisso, a gente tem que verificar essas essas telas da CAF. Quanto mais tempo a gente tiver com um novo fornecedor, melhor. E é isso, pessoal.

  
  

### **00:21:29**

  

**Thiago Lobo da Silva:** Fechou no meu lado.

**Gustavo Akira Uekita:** Mais algum ponto?

**Luiz Morais:** Não.

**Thiago Lobo da Silva:** Não nos vemos

**Gustavo Akira Uekita:** Boa, Luiz, só muda o nome da Brent lá,

**Thiago Lobo da Silva:** já.

**Gustavo Akira Uekita:** tá? da Brent do seu PR sobre dashboard, que o nome da Brent tá em conflito. Não pode ser aquele por causa que tá com caracter que não é aceito pelo

**Luiz Morais:** Ah, boa.

**Gustavo Akira Uekita:** toquea.

**Luiz Morais:** Vou até olhar isso aí que na verdade não tava dando muita atenção. Tava só rodando em paralelo. Eu achei legal ficar brincando com a observabilidade, mas na verdade coloquei o cloud de uma realizadazinha. Vou dar uma olhada de

**Thiago Lobo da Silva:** P

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** Mas estaria aprovado se não tivesse esse negócio do Docker, tá?

**Luiz Morais:** Boa. Tô doido para ver os dashes sendo criados automaticamente

**Gustavo Akira Uekita:** Ô,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** é, vai ser interessante. Mas é isso, pessoal.

**Luiz Morais:** Legal.

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** até daqui a pouquinho.

**Luiz Morais:** pessoal. Nice.

  
  

### **A transcrição foi encerrada após 00:22:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
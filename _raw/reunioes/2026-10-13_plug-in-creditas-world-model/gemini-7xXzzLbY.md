# **ð Observações**  

 out. 13, 2026

## **Plug in Creditas World Model**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com)

Anexos [Plug in Creditas World Model](https://calendar.google.com/calendar/event?eid=MXE4c3NwdnAyaWgwY3Q4aGo3NWU3bnA3bHAgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?usp=drive_web&tab=t.963woalz8add) 

  
  

### **Resumo**

Construção do Creditas World Model com debates de segurança e arquitetura e definições técnicas  
  
**Construcao do Creditas World Model**  
Desenvolvimento do Creditas World Model unificou taxonomia e ontologia para contexto de inteligência artificial.  
  
**Seguranca e Arquitetura de Dados**  
Debate sobre segurança destacou riscos de vazamento e necessidade de recuperação aumentada por geração.  
  
**Solucao Tecnica e Documentacao**  
Definição técnica priorizou Model Context Protocol e Cloudflare Worker com revisão de documentação.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Arquitetura de recuperação de conhecimento segura via RAG e MCP** A adoção de uma arquitetura baseada em RAG e conector MCP com controle de acesso via SSO para a base de conhecimento foi debatida, com a definição de andamento pendente à conclusão do estudo de viabilidade técnica.

  

## **Alinhada**

  - **Execução em paralelo das versões tática e escalável** O grupo alinhou manter a versão tática e a versão escalável do Creditas Road Model rodando em paralelo.

  
  

### **Próximas etapas**

  - \[Evandro Chimatti de Camargo, Aurelio Saraiva\] Coordenar Discussão Técnica: Discutir a viabilidade técnica do projeto da Tencent como repositório de conhecimento e definir os próximos passos em uma thread no Slack.
  - \[Marcos Masuchi\] Criar Thread Slack: Abrir um tópico de conversa no Slack incluindo todos os participantes para centralizar a comunicação do projeto.
  - \[Evandro Chimatti de Camargo\] Avaliar Acesso Plugin: Analisar as opções técnicas para restringir o uso do plugin a um grupo específico de usuários da Creditas.
  - \[Thiago Goncalves\] Verificar Soluções Internas: Entrar em contato com Rodrigo para identificar padrões internos de construção de bases de conhecimento já homologados.
  - \[Aurelio Saraiva\] Revisar Arquitetura: Analisar o arquivo de arquitetura para verificar a necessidade de expansão e realizar a consolidação ao sistema.
  - \[Aurelio Saraiva\] Apresentar Zelador: Participar do ritual Estação IA no dia 21 às 11 horas para apresentar o caso de uso e debater sobre o projeto.
  - \[Aurelio Saraiva\] Enviar Artigo Zelador: Compartilhar o link do artigo publicado sobre o Zelador com Marcos Masuchi.

  
  

### **Detalhes**

  - **Construção do Creditas World Model**: Marcos Masuchi apresentou o desenvolvimento de um cérebro organizacional para a Creditas, denominado Creditas World Model, que consiste em um índice unificado da taxonomia e ontologia de todas as áreas da empresa baseado em um arquivo consolidado com mais de 2 milhões de palavras para fornecer contexto a ferramentas de inteligência artificial. A pessoa participante Marcos Masuchi solicitou auxílio para estruturar essa base, enquanto a pessoa participante Aurélio Saraiva auxiliou na contextualização e no levantamento inicial do tamanho e do formato dos dados ([00:02:59](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.wj5mvslfb38q)) ([00:06:02](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.eqbuytlwlmeu)).
  - **Preocupações de Segurança e Governança da Base de Conhecimento**: Aurélio Saraiva levantou preocupações sobre a segurança de injetar uma skill com mais de 2 milhões de linhas diretamente no contexto, pois isso facilitaria a cópia integral de dados confidenciais sobre o funcionamento da Creditas ([00:06:02](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.eqbuytlwlmeu)). Evandro Chimatti de Camargo concordou com a restrição e sugeriu o uso de um projeto open source publicado pela Tencent para hospedar a base de conhecimento de forma segura e com controle de acesso centralizado ([00:07:19](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.44jb3xe51dc)).
  - **Arquitetura de Recuperação de Informação e Uso de Recuperação Aumentada por Geração (RAG)**: Thiago Goncalves concordou com a necessidade de separar a base de conhecimento de uma skill simples, defendendo o uso de recuperação de contexto baseada em bancos de dados vetoriais em vez de leitura integral de milhares de páginas ([00:08:26](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.jw04iyhp2gec)). Aurélio Saraiva e Thiago Goncalves destacaram a importância de implementar guardrails para barrar consultas sensíveis e integrar a solução com o Model Context Protocol para validação de identidade via Single Sign-On ([00:09:31](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.qc8r3pb2ux6a)).
  - **Estratégia de Versões Táticas e Escalabilidade do Projeto**: Marcos Masuchi propôs manter em paralelo uma versão tática baseada em uma planilha do BPM com uma camada semântica simples e uma versão escalável em DataBricks, estipulando a disponibilização inicial da skill em um prazo de uma semana e meia para testes de performance ([00:11:29](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.ewx0iammmu50)) ([00:17:49](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.uo1okau6pph1)). Evandro Chimatti de Camargo ponderou sobre a necessidade de governança imediata dos dados, enquanto Thiago Goncalves sugeriu o uso temporário de arquivos controlados no Google Drive para cumprir o prazo restrito ([00:12:49](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.l6tebrdn0bl0)).
  - **Definição da Solução Técnica com Model Context Protocol e Cloudflare Worker**: Aurélio Saraiva sugeriu subir uma aplicação simples integrada a um S3 e conectada a um Model Context Protocol para gerenciar o controle de acesso via Single Sign-On ([00:16:02](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.bey7q6zkzjh)). Marcos Masuchi consultou o Claude, obtendo a recomendação de utilizar um conector Model Context Protocol remoto hospedado em um Cloudflare Worker, além de indexação com chunking e RAG para bases superiores a 1 milhão de palavras ([00:16:57](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.i5nojdid5hpk)). Thiago Goncalves apontou que a empresa já possui padrões homologados para construção de bases de conhecimento utilizando ferramentas como LangFlow e pgvector ([00:17:49](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.uo1okau6pph1)).
  - **Definição de Próximos Passos e Alinhamentos no Slack**: Evandro Chimatti de Camargo assumiu o encargo de estudar a viabilidade e o esforço do projeto open source da Tencent e alinhar uma segunda opinião com Aurélio Saraiva até o final do dia. Marcos Masuchi comprometeu-se a abrir uma thread no Slack para centralizar o alinhamento entre os quatro participantes ([00:18:56](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.lqht09p6elxf)). Thiago Goncalves pediu para ser incluído na conversa técnica de médio e longo prazo e orientou Evandro Chimatti de Camargo a contatar Rodrigo para verificar soluções internas padronizadas devido às férias de Danilo ([00:19:51](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.kp0r8hhrqkdd)).
  - **Revisão da Documentação de Arquitetura de Software**: Marcos Masuchi apontou que a documentação de arquitetura e desenvolvimento de software possui apenas 20 páginas, um volume consideravelmente menor que o de outras áreas (que variam de 50 a 100 páginas), questionando a robustez do conteúdo. Aurélio Saraiva explicou que o material foi simplificado para evitar defasagem rápida, mas comprometeu-se a reler e incrementar o documento para garantir maior profundidade e clareza para leitores não técnicos ([00:21:45](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.wezb63xnqtxd)).
  - **Apresentação no Estação IA e Atualizações sobre Agentes de Inteligência Artificial**: Marcos Masuchi convidou Aurélio Saraiva para apresentar o caso de uso do agente zelador no evento mensal Estação IA no dia 21, às 11 da manhã, com confirmação de agenda por parte de Aurélio Saraiva. Marcos Masuchi compartilhou o desenvolvimento de uma nova versão do agente integrada ao DataDog com Open Hands para automação de testes A/B e abertura de pull requests, enquanto Aurélio Saraiva mencionou a publicação recente de um artigo sobre o zelador no LinkedIn e no Medium ([00:24:09](https://docs.google.com/document/d/1zcpS3iTYrKj4TJHh1tv2u2LLrZYNNj2pks_7xXzzLbY/edit?ouid=108913238464406425154#heading=h.8lbfiqki69j4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lWTGGzXyIGcTEx9vKqVbDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 13, 2026

## **Plug in Creditas World Model - Transcrição**

### **00:00:03**

  

**Aurelio Saraiva:** E aí,

**Evandro Chimatti de Camargo:** Oba\! Tudo bom?

**Aurelio Saraiva:** tudo bom?

**Evandro Chimatti de Camargo:** Tudo bom? Bom,

**Aurelio Saraiva:** E aí, voltou para faldeir?

**Evandro Chimatti de Camargo:** voltei. O bom filho da casa torna, né?

**Aurelio Saraiva:** É melhor sim, cara.

**Evandro Chimatti de Camargo:** Melhor sim.

**Aurelio Saraiva:** Vai e volta.

**Evandro Chimatti de Camargo:** Vai de volta. É, então tá tá muito tá dinâmico demais para mim esse negócio, hein.

**Aurelio Saraiva:** É, você não você não gosta disso não,

**Evandro Chimatti de Camargo:** Você não você não gosta disso não?

**Aurelio Saraiva:** cara. Tá dando eco aí.

**Evandro Chimatti de Camargo:** Não gosto agora estático na minha

**Aurelio Saraiva:** Tá dando eco na minha voz aí.

**Evandro Chimatti de Camargo:** voz tá o quê? Eco.

**Aurelio Saraiva:** Ecco deve tá

**Evandro Chimatti de Camargo:** Ah, eco. Pera aí.

**Aurelio Saraiva:** com microfone só saindo pro lugar diferente.

**Evandro Chimatti de Camargo:** Microfoneão. Lugar diferente. É, o microfone tá perto.

  
  

### **00:00:58**

  

**Evandro Chimatti de Camargo:** Eh,

**Aurelio Saraiva:** О.

**Evandro Chimatti de Camargo:** que normalmente o cancelamento de ruído aqui dava conta. Deixa eu ver. Eh, tentar legal. Eles mudaram para variar, né?

**Aurelio Saraiva:** Mudaram. Como assim?

**Evandro Chimatti de Camargo:** Palavra desapareceu aquela opção de redução de barulho. Eu não sei onde tá agora. Muito bom. Assim que a gente gosta. Ah, o Google tá tomando inspiração na Claud Flare, pelo visto. Bom, você der muito eco, eu dou aqui. Vai, não é fácil qualquer coisa. E aí, meu jovem, já tá se sentindo? brasileiro de novo.

**Aurelio Saraiva:** Não tá na Espanha ainda?

**Evandro Chimatti de Camargo:** Não, ainda. Ah, achei que você tinha, você tava uns, você ia passar uns meses para cá em Santa Catarina.

**Aurelio Saraiva:** Não,

**Evandro Chimatti de Camargo:** Não,

**Aurelio Saraiva:** eu passei foi em eh em agosto.

  
  

### **00:02:14**

  

**Evandro Chimatti de Camargo:** eu passei ele foi em e agosto. Ah, tá. Você ficou só agosto.

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** Achei que você ficar uma temporada aqui.

**Aurelio Saraiva:** Não, não foi agosto.

**Evandro Chimatti de Camargo:** Não, não.

**Aurelio Saraiva:** Eu fiquei 40 dias no Brasil.

**Evandro Chimatti de Camargo:** Agosto no Brasil. Pode crer,

**Aurelio Saraiva:** L. Eu devo voltar,

**Evandro Chimatti de Camargo:** eu tenho voltar,

**Aurelio Saraiva:** cara, lá para abril,

**Evandro Chimatti de Camargo:** cara.

**Aurelio Saraiva:** talvez.

**Evandro Chimatti de Camargo:** Ab. Abriu. Pode crer.

**Aurelio Saraiva:** É plan,

**Evandro Chimatti de Camargo:** Aí você já vai dar.

**Aurelio Saraiva:** no sim. Aí, aí retorno, aí é retorno mesmo,

**Evandro Chimatti de Camargo:** Entendi.

**Aurelio Saraiva:** cara. Eu ainda tô escutando o eco, cara. Vai, você vai dar eco para mim, vai dar eco pro

**Evandro Chimatti de Camargo:** É, vou ter que dar mute aqui, então.

**Thiago Goncalves:** Fala pessoal, tudo bem?

**Evandro Chimatti de Camargo:** Tá. Good.

**Aurelio Saraiva:** E aí, ti, tudo bom?

  
  

### **00:02:59**

  

**Thiago Goncalves:** Beleza, vocês

**Marcos Masuchi:** Vamos lá.

**Thiago Goncalves:** tudo bem?

**Marcos Masuchi:** Fala pessoal, tudo bem? Desculpa o atraso aí.

**Aurelio Saraiva:** Masuk

**Marcos Masuchi:** Beleza.

**Evandro Chimatti de Camargo:** Oba.

**Marcos Masuchi:** E aí, Evandro? Te coloquei nessa aqui também cara,

**Evandro Chimatti de Camargo:** Pois então,

**Marcos Masuchi:** como a gente vai falar de plugin de de clouds e coisas afins, achei legal, Evandro participar também.

**Aurelio Saraiva:** Так.

**Thiago Goncalves:** Idealmente seria o Leandro Mac para trazer.

**Marcos Masuchi:** Ah, é.

**Thiago Goncalves:** É o Leandro que tá tocando várias coisas aí de de CL. F Leandro Ríand apoia ele também faz algumas coisas,

**Marcos Masuchi:** Ah, cara, p\*\*\*, vacilei.

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** mas mas depois você passa o conte

**Aurelio Saraiva:** Tá. Mas eu acho que não é só CL não.

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** Você quer que eu eu dê contexto ou quê? Tô que eu conversei contigo no Ah,

**Marcos Masuchi:** Não, eu posso, deixa,

**Aurelio Saraiva:** legal.

**Marcos Masuchi:** eu posso posso começar aqui só para até colocar o Evandrona página também da do trabalho que a gente tá fazendo do todo.

  
  

### **00:03:59**

  

**Marcos Masuchi:** E aí você, e aí você me ajuda também aí, Aurélio.

**Aurelio Saraiva:** Tá bom.

**Marcos Masuchi:** Mas o ou até pro pro caso do Evandro, né? O que que a gente tá construindo, Evandro? Nós estamos construindo uma uma um Não, tranquilo, cara. Um um a gente tá chamando de um cérebro organizacional da Creditas, que a gente tá chamando de Creditas road model. Então, basicamente o que que nós estamos construindo? Uma um índice de como as áreas funcionam, como todas as áreas funcionam, que a gente chamou de taxonomia e ontologia. E aí a gente reuniu, né, as as a as lideranças acreditas produziram os seus índices, cada um das suas áreas. a gente reuniu isso num arquivo eh consolidado e a gente precisa agora eh disponibilizar paraas paraas pessoas, para esse grupo de pessoas eh utilizarem esse arquivo como um arquivo que vai dar mais contexto paraas coisas que elas estão produzindo com o IA. E aí em paralelo a gente vai construir ali, né, Thiago,o o a versão mais tática, né, onde a gente vai ter uma base de dados, uma camada semântica simples e essa taxonomia eontologia ela vai ela vai eh se plugar nisso também.

  
  

### **00:05:05**

  

**Marcos Masuchi:** E aí o Aurélio me puxou na semana retrasada pra gente conversar sobre, p\*\*\*, tá legal, a gente quer construir aqui um plugin ou um skill ou o que quer que seja, mas a gente precisa fazer isso de maneira eficiente, porque o arquivo é um arquivo muito grande que tem duas, mais de 2.000 páginas e isso precisa ser restrito a um grupo específico de pessoas, né? Aí, e aí, além disso, a gente precisa escolher aonde vai, onde esse arquivo ele vai, ele vai morar também, de forma que ele fique blindado. Então acho que acho que é isso, Orha. me complementa aí se eu falta algum ponto. Volto.

**Aurelio Saraiva:** Não. Beleza. Eh, então tem esse arquivo aí, né, por exemplo, que o essa é a estratégia que o Massuk tá comentando aí, né? E e aí o que acontece, tá? Na reunião que a gente teve na semana passada no Souza, né? Eh, a gente até levantou alguns números, por exemplo, do tamanho dessa desse banco de dados, né? Todas as áreas, né? se não me engano, acho que me corrige mais acho que era 2 milhões de palavras, linhas, sei lá, não lembro agora exatamente, né?

  
  

### **00:06:02**

  

**Marcos Masuchi:** 2 milhões de palavras.

**Aurelio Saraiva:** era um número bem grande.

**Marcos Masuchi:** É

**Aurelio Saraiva:** Eh, e a o ponto que eu levantei de preocupação com o Massuk, que é, cara, como é que a gente vai construir o maiskill que tenha contexto suficiente para ser útil, né, de forma de que e eu tô usando toda essa base de dados, ou seja, mesmo mesmo se eu comprimir essa skill, tá, hoje com 2 milhões de linhas, né, aí eh numa skill, né, que a gente tá falando que a gente vai injetar no contexto toda vez que eu quiser usar uma quantidade absurda de conteúdo. Tá? Eh, por que a skill ela a gente não consegue controlar o conteúdo dela, ou seja, cara, quem tem acesso skill é um copypaste fácil, né? Ou seja, teoricamente eu tô copiando todos os dados do que a gente tem ali, né? Que aí aquela vinha aquela preocupação que a gente tinha sobre cara que que vai ter acesso ao todas essas informações de como a critese inteira funciona, né? eh de preocupação. E aí é eh eu acho que a gente precisa eh trabalhar de uma forma de como é que eu eu a gente disponibiliza isso através de algum recurso de memória, né, que eu tô fazendo busca no servidor eh baseado em contexto em vez de da gente ter que ter uma skill com todas as informações.

  
  

### **00:07:19**

  

**Aurelio Saraiva:** Ou seja, como é que eu busco somente aquilo que é importante para aquele conteúdo que eu tô trabalhando, né, em vez de eu construir esse tipo de skill, né? Porque eu acho que a skill ela deveria ensinar como que a gente coleta, chega na informação e não necessariamente ela deveria ter um resumo da crític inteira, né? Então esse que era meu ponto de preocupação na hora da gente começar a criar essa skill aí, né, e disponibilizar pra empresa, né?

**Evandro Chimatti de Camargo:** Boa. Eh, concordo. Inclusive, acho que a skill tem que ser no máximo ali um bagulhinho de 100 token direcionando como ele usa a ferramenta que ele vai precisar para encontrar a informação que ele quer, né? Mas essa base de conhecimento mesmo tem que estar em algum outro lugar. Eh, eu mandei um link ali na no chat. Esse é um projeto opence publicado pela Tensent, que é basicamente um uma base de conhecimento, né, que dá para selfosear. Então a gente tem domínio total da do dado ali da informação, eh, que serve justamente com esse repositório de conhecimento que a gente poderia usar na construção desse Word Model.

  
  

### **00:08:26**

  

**Evandro Chimatti de Camargo:** E aí o acesso a essa base de dados é restrito e só quem tiver acesso à base de dados consegue de fato consumir a informação. M.

**Thiago Goncalves:** Ah, eu concordo com a visão do Evandroaqui que eu acho que tá dentro daquela discussão, mas o que de pensar na arquitetura, na arquitetura ideal pro World Modele afim, sabe? No final, a gente vai ter que tirar isso de um uma base textual, passar isso para um uma knowledge base, provavelmente um banco Yeah. vetorial, alguma coisa que vai estar por trás. E e a recuperação da informação nessa skill, ela deveria ser só porque ela tem interesse de buscar, sabe? Ela não deveria ter que ler todas as 1000 páginas para fazer isso. Ela de alguma maneira teria que ser mais eficiente, né? Então, se a gente tá falando de auto equity, ela vai lá consultar as informações de auto equity,

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** pegar o contexto que tá relacionado ao auto equity e trazer esse contexto para uso na skill, sabe? Eh, é um bom ponto aí.

  
  

### **00:09:31**

  

**Thiago Goncalves:** Eu não tinha pensado tanto nisso quando a gente tava discutindo lá no Souza, mas é um bom ponto que o Aurora trouxe, né? Mas que para mim casa um pouco da gente pensar como é que é a solução escalável para

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** isso. Eu não conhecia esse esse esse framework aqui, né? Um Vander,

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** vou dar uma olhada depois.

**Aurelio Saraiva:** É boa.

**Evandro Chimatti de Camargo:** Boa.

**Aurelio Saraiva:** É, eu até tinha pensado nisso aí lá na no Souza lá, né? Mas até ia levantar esse assunto lá, né? Mas eu acho que acho que a gente entrar no detalhe técnico durante o word mod que não ia não valia a pena, né? Ainda é melhor deixar discutir depois por fora, que eu acho que é detalhe de implementação. Eh, e não só isso, né? Tem esse ponto, mas eu acho que é eh se a gente tem alguma camada de recuperação, né? a gente consegue colocar algum alguns guardios aí do tipo, cara, eh, eu quero recuperar, eu quer me constru um documento sobre completa completo sobre como a crítica funciona, cara.

  
  

### **00:10:28**

  

**Aurelio Saraiva:** Eu posso barrar esse processo, desse processo aí, né? Eu posso barrar, de certa forma eu consigo barrar esse processo, né? Então, como é que a gente queria guarde rios de de informações até de cara, essa área aqui é sensível, cara, eu não vou abrir pra empresa inteira, né? O, às vezes nem às vezes nem dentro do canal de liderança a gente deveria abrir o posicionamento de algumas algumas coisas, né? Então eu acho que a gente tem que criar algum tipo de de guardios aí, né, para mais estruturado, né? E se a gente pudesse colocar isso com MCP, melhor ainda, porque a gente consegue colocar até lá o usuário, SSO de cada um, né? Eh, quem tem acesso para consumir, né?

**Marcos Masuchi:** Total, mas em termos

**Thiago Goncalves:** É, então em termos práticos, para mim aqui, o próximo passo seria a gente pensar nessa solução. Eu acho que tem duas coisas que a gente precisa fazer. Uma é quando que a gente vai querer disponibilizar isso. Eh, todo o trabalho do Word Model, eu não lembro agora as datas ali, pra galera consumir isso o vião mais lá.

  
  

### **00:11:29**

  

**Marcos Masuchi:** Esse é uma, esse era uma semana e meia. Isso era muito rápido.

**Thiago Goncalves:** É,

**Marcos Masuchi:** consumirologia era muito rápido.

**Thiago Goncalves:** aí eu acho que é, né? Aí, tipo assim, aí a ideia é OK, vamos fazer esse assumir esse risco por enquanto e tá tudo bem. até para entender o quão performático vai ser também essas recuperações dessas informações e afins, o quanto ela vai performar, mas eu casaria essa discussão. O próximo passo para mim seria a gente pensar nessa solução. escalável pro World, sabe? Eh, aí agora eu posso até até bom que eu envolvo o Aurélio também e o Evandro aqui nessa discussão.

**Marcos Masuchi:** Mas é que eu ia propor a gente separar assim, a gente tentar pensar em qual que é a solução para colocar taxonomia, ontologia. Eu vou chamar de skill aqui, tá? Mas é qualquer qualquer coisa, tipo uma skill para as pessoas utilizarem. E aí com alguma proteção da para não terem acesso ao completo e e com alguma performance, né, que seja de alguma forma performático. Mas mas eu eu separaria isso da discussão tanto da aí, Thaago, tanto da versão tática como da versão escalável, que a versão tática é uma planilha do BPM com uma camada semântica simples com a taxonomia e ontologia.

  
  

### **00:12:49**

  

**Marcos Masuchi:** Essa versão tática, a versão escalável é a Deira Bricks, tal, tal, tal. Deixarei esses dois temas andando em paralelo. Aí aqui a a a tarefa é como que a gente coloca essa skill/plugin à disposição das pessoas para usarem.

**Evandro Chimatti de Camargo:** Eh,

**Marcos Masuchi:** qualquer que a gente vai usar.

**Evandro Chimatti de Camargo:** corri se rápido, mas assim, eh, eu entendi que isso tem que ser super ultra mega rápido, mas a gente não consegue ter governança em cima desse acesso e desse dado, eh, se ele for simplesmente mais que um plugin, eh, sem de alguma maneira, em alguma capacidade minimamente a gente estruturar isso em um banco de documentos que a gente consiga

**Marcos Masuchi:** Sim.

**Evandro Chimatti de Camargo:** eh indexar esse esses dados.

**Thiago Goncalves:** Mas eh entend E eu sei que a gente já tentou isso uma vez, a gente achou que não funcionou, mas a minha dúvida é se a tecnologia que não funcionou ou a forma que a gente operou que não funcionou legal. Mas se é se nessa vez era para uma semana e meia eu tiver isso no num drive que eu controlo quem vai ter acesso a à informação, eu resolvo o problema.

  
  

### **00:14:03**

  

**Marcos Masuchi:** Não, mas mas como que você Mas você deixaria o que no drive? Tipo o arquivo MD da taxonologia da da taxonomia ontologia consolidada.

**Thiago Goncalves:** Exatamente. Deixaria consolidar da forma que você organizou, por exemplo, né, tipo por times e afins. E aí essa skill acessa o esse drive, mas só vão conseguir utilizar essa skill quem tiver o acesso ao drive, né?

**Marcos Masuchi:** Então, mas mas é mas a gente não quer isso, né? A gente não quer que 100% do SOSO tenha acesso a toda a taxonomia e ontologia. Foi que o Sérgio falou, ele quer que isso uma caixa preta. Tipo,

**Evandro Chimatti de Camargo:** Eh

**Thiago Goncalves:** Ah,

**Marcos Masuchi:** no limite qu vai ter acesso à ontologia sou eu porque eu fiz,

**Thiago Goncalves:** tá.

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** mas no limite nem eu deveria ter acesso. Só ninguém deveria, sei lá, só o IAM da Acreditas deveria ter acesso.

**Thiago Goncalves:** Você

**Marcos Masuchi:** É isso, porque é o é o secret da Creditas aqui. Aí, só que aí todo mundo, todos nós, a gente pode ir lá e fazer consulta.

  
  

### **00:14:59**

  

**Marcos Masuchi:** consulta essa ontologia de alguma maneira. Consulta com pergunta.

**Aurelio Saraiva:** Так.

**Marcos Masuchi:** Você pode fazer uma pergunta ou você pode ou usar contexto

**Thiago Goncalves:** fala, mas ao fazer a pergunta, eu posso acessar qualquer documento lá. Eu só não posso ter acesso ao documento bruto.

**Marcos Masuchi:** no fundo assim, ó. Vamos, vamos falar os trazer um pouco dos casos de uso que que inclusive eu discuti com você aquele dia, Thiago,e que o próprio Sérgio trouxe até acho que até legal pr deixa deixa eu só puxar aqui exatamente

**Thiago Goncalves:** Uhum.

**Marcos Masuchi:** coisar nos casos de uso pedir.

**Thiago Goncalves:** Mas deixa o Aurélio falar.

**Marcos Masuchi:** Fala, Aurélio,

**Thiago Goncalves:** Vai que o Aurélio tem uma milagrosa aí que já resolve tudo.

**Marcos Masuchi:** fala aí.

**Aurelio Saraiva:** Não, não tem nada milagroso não. que eu ia sugerir é cara e eh cara, a gente pode assim, existe vários projetos simples aí de de memória, tá? Eu acho que assim, a gente poderia subir uma aplicação, tá? Eh, simples para com esse processo, né? Alguma coisa que tu pudesse pelo menos eh eh coletar os dados de um S3, tá?

  
  

### **00:16:02**

  

**Aurelio Saraiva:** Ou seja, a gente deixa no S3 porque a gente senão vai ter que ficar repositório e tudo mais. Aí vai ser meio complicado de gerenciar o acesso disso,

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** né, cara? Sobe uma aplicação aí e pluga isso num MCP da que o FD criou ali, sabe?

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** Eh, claro. E ali ele tem capacidade de controlar o acesso via SSO,

**Marcos Masuchi:** boa.

**Aurelio Saraiva:** sabe? Para ser considerado,

**Marcos Masuchi:** Ч.

**Aurelio Saraiva:** não sei, a gente poderia pegar assim, eu acho que assim, existe várias ferramentas de memória, tá? para, ou seja, uma base de conhecimento. Eh, vai vai ser difícil a gente fazer um ben marketing com qual vai funcionar aqui. Então, assim, eu acho que a gente pega uma que a gente achar que é interessante, talvez essa que o Ivând trouxe aqui, cara, sobe uma aplicação, esse negócio, sobe lá, expolimos o MCP e libera, sabe? E depois a gente troca a mecânica da da da engine ali, né? A medida que a gente quiser testar melhor performance, coisas assim, né?

  
  

### **00:16:57**

  

**Aurelio Saraiva:** Sei. Eu acho que ele poderia partir para alguma coisa mais simples nesse sentido. Cara,

**Marcos Masuchi:** Oh.

**Aurelio Saraiva:** simples não é, né? Não é um negócio que dois dias tá pronto, mas é não é um negócio também que a gente precisa demorar muito,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** né, para fazer.

**Marcos Masuchi:** eu fiz uma eu antes dessa reunião aqui eu tinha feito uma pergunta aqui pro Cloud, qual é ser uma arquitetura recomendada dado ao nosso desafio? E aí em resumo foi isso, Aurélio, talvez seja parecido com o que você falou. Conector MCP remoto hospedado no Cloud Flare Worker. Eu acho que a base de dados ela estar hospedada em algum servidor e aí um arquivo MCP ele faz busca em cima dessa base de dados. E é isso. E aí, inclusive, outro ponto que surgiu aqui é que quando tem mais do que 1 milhão de palavras, que é o caso aqui, a antropic, ela diz que essas bases elas exigem um hag, inclusive com indexação com chunken,

**Thiago Goncalves:** É,

**Marcos Masuchi:** enfim,

**Thiago Goncalves:** é um,

  
  

### **00:17:49**

  

**Marcos Masuchi:** é um

**Thiago Goncalves:** a gente já tem até,

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** tem até meio de fazer isso, construção de base de conhecimento. A gente já tem uma forma de fazer essa.

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Eh, é parte inclusive do do meu trabalho do do mestrado.

**Marcos Masuchi:** Aí, olha só.

**Thiago Goncalves:** tá falando,

**Aurelio Saraiva:** M.

**Thiago Goncalves:** tem como fazer isso também aqui internamente tem um padrão lá para construir isso, seja lá no Leng Flow ou qualquer outra coisa, até com Peugeot Vector já homologado para ser utilizado. É igual a Or falou, não é uma uma solução de dois dias, mas seria algo que daria para tentar fazer.

**Marcos Masuchi:** Sim. Aí, outra coisa que eu tava lendo aqui, que a a o arquivo ele nunca vai sair desse servidor, então as pessoas não vão ter acesso ao arquivo em si, vão ter acesso a a consultas que façam e tudo mais, eh, para pros casos de usos específicos, né, que era, p\*\*\*, sei lá, eu tô escrevendo um texto, um um documento complexo e eu quero pegar contexto sobre alguma coisa, eu quero uma ajuda para tomar alguma decisão, vai, você pode usar essa essa ontologia.

  
  

### **00:18:56**

  

**Marcos Masuchi:** Eh, fechou. E aí, o que que que que nós fazemos aqui? Quem faz o que? Quando qual que é o plano aqui?

**Evandro Chimatti de Camargo:** Olha, eu eu tô nesse momento dando uma estudada aqui, ver se a gente conseguiria acelerar isso com um dos projetos que eu que eu no chat, eh, e entender o esforço disso e também a manutenção disso no longo prazo. Aí eu acho que até o final da tarde eu consigo trocar uma ideia com Aurélio, eh, para, né, ter um segunda, uma segunda opinião ali de que se vale a pena seguir com isso aqui ou não. E a gente pode, eh, continuar coordenando isso aqui num canal no SLEC.

**Marcos Masuchi:** Fechou.

**Evandro Chimatti de Camargo:** Aí atualizado.

**Marcos Masuchi:** Eu eu eu vou abrir uma trad, aquelas trades com nome, nosso só nós quatro aqui, tá? Aí se vocês quiserem colocar mais alguém, vocês colocam. E aí, Evandro? Então acho que hoje você orélio passa um planinho ali de quem faz o quê, expectativa ali de conclusão.

  
  

### **00:19:51**

  

**Marcos Masuchi:** E uma coisa, Evandro, para colocar também ali é se a gente consegue restringir o uso dessa, vou chamar de plugin, tá? Restringir o uso do plugin a um grupo específico.

**Thiago Goncalves:** Oй.

**Marcos Masuchi:** Não sei se você cria uma ORG para isso de forma que outras pessoas não possam usar.

**Evandro Chimatti de Camargo:** Eh, bom, certamente há meios da gente fazer alguma coisa que caia nessa nesse nesse requisito aí. Só vamos ter que olhar certinho primeiro qual que é a o que que a gente vai usar no curtíssimo prazo para entregar esse eh esse Worldminimamente.

**Marcos Masuchi:** Tá bom.

**Evandro Chimatti de Camargo:** Aí eu consigo te dar essa resposta.

**Thiago Goncalves:** Oi, Evandro,me me adicione no no papo com você aí, com Aurélio também, pra gente casar com visão de de médio longo prazo.

**Evandro Chimatti de Camargo:** Tá bom. Tá bom.

**Thiago Goncalves:** E vamos ver o que que já tem de solução interna. Danilo tá de férias, mas vê se você consegue dar um ping ali no PE ou no Rodrigo. Pode ser no Rodrigo ali que ele vai ter bastante contexto de como criar já isso via o a gente já tem padronizado.

  
  

### **00:20:55**

  

**Marcos Masuchi:** Шо?

**Thiago Goncalves:** a a seria simples de se criar,

**Aurelio Saraiva:** Так.

**Thiago Goncalves:** mas aí é o os outros pontos que aí eu tenho dúvida só.

**Aurelio Saraiva:** É, não, acho que a Rag ali é simples, né? Eh,

**Thiago Goncalves:** É,

**Aurelio Saraiva:** eu acho que é mais é disponibilizar o MCP,

**Thiago Goncalves:** sim.

**Aurelio Saraiva:** essa parte ali.

**Thiago Goncalves:** Beleza.

**Marcos Masuchi:** Beleza. Or, você pode ficar aí só para falar duas coisas aleatórias com você, cara, de um minutinho.

**Aurelio Saraiva:** Claro, claro.

**Thiago Goncalves:** Alô, pessoal.

**Aurelio Saraiva:** Alô,

**Marcos Masuchi:** Valeu, Thiago. Valeu,

**Aurelio Saraiva:** gente.

**Marcos Masuchi:** Evandro. Cara, duas coisas. Eh, aleatórias. O ponto da ontologia, o murd com na e com Masuchi,você não me mandou, né?

**Aurelio Saraiva:** Eh, não, eles não mandaram.

**Marcos Masuchi:** Não, ninguém me mandou nada.

**Aurelio Saraiva:** Eles não não eles não,

**Marcos Masuchi:** Eu entendi também que você tá bom.

**Aurelio Saraiva:** eles eles não me mandaram, eu não fiz merg,

**Marcos Masuchi:** Então,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** porque o arquivo é cara,

**Aurelio Saraiva:** Mas eu mandei eu mandei som.

  
  

### **00:21:45**

  

**Marcos Masuchi:** porque o arquivo de arquitetura quando você compara com os outros, ele tem ele ele tá até mais pobre do ponto de vista de número de páginas. Cara, tem 20 páginas só.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** E na e cara, você assim, não que a contagem de páginas seja um indicador, mas não dá pro arquivo inteiro de arquitetura e desenvolvimento de software da Acreditas, ele ter 20 páginas e todo o resto tem lá 50, 100. Então, só para

**Aurelio Saraiva:** É sim. É que eh o ponto é é que assim, cara, daria para chegar tranquilamente aí, cara,

**Marcos Masuchi:** 1000.

**Aurelio Saraiva:** chega eh umas 200, 300 páginas, tá? O ponto é que a gente não vai catalogar cada aplicação ali dentro do do Model,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** tá? Porque é um negócio primeiro que ele fica defasado muito rápido, né? Eu acho que ele deveria consultar isso do de um MCP,

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** né? Eh, mas eu vou, cara, eu doua, dou uma olhada. Eu vou dar um pink no Masuchipara ver se ele mandou alguma coisa aqui, tá?

  
  

### **00:22:35**

  

**Aurelio Saraiva:** Ver se ele consegue montar alguma coisa na lô também e ver se eu consigo pegar para fazer o merge e te mandar,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** É porque, cara, o prazo já assim, a gente já tá muito estourado, né? No fundo assim, dependente de maçã de na Lu, é você tá confortável que aquilo é um arquivo robusto. Ou se você quiser também fazer uma versão dois, cara, que ele fique um pouco mais robusto, com uma um nível de profundidade maior,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** fica teu fica teu critério.

**Aurelio Saraiva:** Tá.

**Marcos Masuchi:** Mas eu sinto que daria pra gente ter uma versão mais robusta ali até pelo número de páginas que ele tem.

**Aurelio Saraiva:** Ah, eu vou, cara, eu vou eu vou eu vou dar eu vou dar uma olhada, vou dar uma relida nele, tá? E ver se eu se eu consigo dar uma incrementada, tá? O é que assim, a dificuldade é que assim que para eu tô lendo, para mim é 100% compreensível, né? em poucas palavras, mas para quem não é para quem não é da área, então às vezes pode estar muito simples, né?

  
  

### **00:23:24**

  

**Marcos Masuchi:** Não, não.

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** Quando quando eu leio para mim,

**Aurelio Saraiva:** existe uma questão de de percepção, sabe? De percepção.

**Marcos Masuchi:** eh, eu,

**Aurelio Saraiva:** Então, eh,

**Marcos Masuchi:** eu nem li,

**Aurelio Saraiva:** eu vou tentar olhar para fazer com que alguém eh que não seja pessoa técnica.

**Marcos Masuchi:** eu nem li, eu eu nem li. Eu eu eu fui pelo número de páginas só comparando, tá?

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** p\*\*\*, as o os o as áreas que táginas, por exemplo, home fin tem 10 páginas.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Eh, tribos de PPMA, tem 10 páginas aí, beleza, são áreas menores, pequenas. Aqui quando você olha a arquitetura com 20, eu achei pouco, mas enfim, dá uma olhada aí, vê o que que você consegue fazer. E aí o outro o outro ponto eh, eu vou tem aquele ritual mensal que é que é o estação IA, que eu não sei se você se você já participou de algum ou não, que eu faço o host ali e todo mês, cara, a gente traz alguma pessoa para falar sobre um case específico.

  
  

### **00:24:09**

  

**Marcos Masuchi:** Eu pensei se você acha que faz sentido você falar sobre o zelador, sobre o teu processo de construção, sobre o trabalho que tem sido feito, muito comum case para você também trazer algumas mensagens legais ali para quem tá participando.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Normalmente,

**Aurelio Saraiva:** Tá bom.

**Marcos Masuchi:** só semana que vem,

**Aurelio Saraiva:** Quanto que vai ser?

**Marcos Masuchi:** dia 21, às às 11 da manhã,

**Aurelio Saraiva:** Vamos verificar. Ah, fechou. Eu tenho o horário que tá tá livre.

**Marcos Masuchi:** você faz, pô, legal, cara. Porque o que que é legal, Aurélio? você aí você faz meio que junto comigo, debatendo temas em geral de a gente fecha depois quais são as mensagens e você apresenta o case do do zelador e o público,

**Aurelio Saraiva:** Tá. Fechou. Então,

**Marcos Masuchi:** cara, é assim, participa e é 1/3 1/3 1/3 é 1/3 de pessoas de CX, 1/3 de Prodtec e 1/3 de negócio, digamos assim, vai meio que bem misturado.

**Aurelio Saraiva:** tá, fechou. E falando em zelador, publiquei um artigo do zelador aí, depois eu dá uma olhada lá.

  
  

### **00:25:05**

  

**Marcos Masuchi:** Ah, é o nome do medium.

**Aurelio Saraiva:** Tá lá no liquidinho, não tá, tá no liquidinho e tá no mando.

**Marcos Masuchi:** Pô, legal, cara. Manda aí para mim.

**Aurelio Saraiva:** Pode, eu te mande aí para dar uma lida.

**Marcos Masuchi:** E eu tô e eu tô fazendo eu depois a gente vai ter que batizar, mas eu tô eu tô montando a cópia do zelador, cara. Eu tô montando um agente que vai no data doog, puxa feature específica, monta um teste AB e abre uma pull request. Eu vou montar um testezinho ali com o time de alto fim.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Eu tô com o Vanderson aqui, o André me acompanhando aqui.

**Aurelio Saraiva:** Ah, legal. Eu tive conversando com o Raul aí uns testes também aí.

**Marcos Masuchi:** É,

**Aurelio Saraiva:** Aí a gente trocou mais ideias também.

**Marcos Masuchi:** sim. E eu tô montando no Open Hends. Montando no open hands também.

**Aurelio Saraiva:** O Ah,

**Marcos Masuchi:** O orquestrador.

**Aurelio Saraiva:** tá. Sim, sim. Ond é muito bom.

**Marcos Masuchi:** É, tô mostrando open hands aqui. Mas cara, quando tiver quando a coisa tiver rodando alguma coisa, eu te mostro aí.

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** Mas me manda manda um artigo aí,

**Aurelio Saraiva:** fechou aí.

**Marcos Masuchi:** cara, que eu leio.

**Aurelio Saraiva:** Eu eu vou te mandar o link aí.

**Marcos Masuchi:** Fechou. Valeu,

**Aurelio Saraiva:** Valeu aí,

**Marcos Masuchi:** obrigado, cara.

  
  

### **A transcrição foi encerrada após 00:26:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
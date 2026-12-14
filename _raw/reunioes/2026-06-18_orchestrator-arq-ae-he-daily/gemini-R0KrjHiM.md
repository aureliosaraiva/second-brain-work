# ð Observações  

 jun. 18, 2026

## \[Orchestrator/Arq. AE/HE\] Daily

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA2MThUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?usp=drive_web&tab=t.zev5hjn3trec) 

  
  

### Resumo

Reunião abordou status da release, planejamento de trimestre e arquitetura de componentes com decisão de estrutura estruturada.  
  
**Status e Planejamento**  
A versão atual foi validada para produção e as iniciativas para o 3 trimestre foram apresentadas. Discussões sobre redirecionamento do hub de comunicação e fluxo de login seguem em andamento.  
  
**Arquitetura e Segurança**  
Debate sobre edição de telefone, OTP e segurança consolidou o uso de APIs protegidas via backend. Atualizações de segurança no Spring 3.1 visam melhorias na auditoria de dados.  
  
**LAP e Vistoria**  
Decidiu-se implementar campos estruturados para motivos na aplicação em vez de texto livre para evitar concatenação inadequada. O código pode seguir para produção com a funcionalidade desativada via flag.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Adaptar Links: Falar com o time de régua de comunicação para adaptar os links para a Hub.
  - \[Tatiana Nogueira\] Definir Edição OTP: Discutir a edição de telefone e componentes de OTP com o time e trazer o resultado para a equipe.
  - \[Tatiana Nogueira\] Apresentar Hub: Compartilhar a entrega da Hub na reunião do GT.
  - \[Gustavo Bertolino\] Documentar Spec Laudo: Criar especificação técnica da criação do laudo no Confluence com base no desenho do Miro.
  - \[Gustavo Bertolino\] Listar Ajustes: Criar lista com os pontos de ajuste para o time de CJ Tools até segunda-feira.
  - \[O grupo\] Atualizar Spring Security: Atualizar as dependências do Spring Security para a versão 3.1 em todos os projetos que estiverem sendo modificados.
  - \[Mateus Alcova\] Mapear Steps: Descrever na tarefa a criação de um objeto global para nomes amigáveis dos steps.
  - \[Raul\] Desenhar variações Hub: Elaborar as variações da Hub para os cenários finais de fluxo. Definir as diferenças de exibição entre as situações de pré contrato e ações humanas dependentes.
  - \[Gustavo Bertolino\] Estudar estrutura análise: Investigar como o Autofim utiliza os campos de análise e motivo. Propor uma nova estrutura ou complementação para garantir que o motivo e a observação sejam salvos adequadamente.
  - \[Renan Santos, Thiago Kido\] Agendar reunião AutoVist: Marcar um horário no período da tarde para discutir o escopo e a estrutura de dados da AutoVist. Analisar a viabilidade de assumir a comunicação em um formato mais eficiente.

  
  

### Detalhes

  - **Status da Release e Testes**: Tatiana Nogueira, Mateus Alcova e Ronaldo Dias confirmaram que a versão está pronta para produção após a realização dos testes. O processo de lançamento, incluindo a comunicação preparada por Mariana Munari Sampaio, foi validado pela equipe ([00:00:00](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.k8l9s7fbibuj)).
  - **Jornada do Usuário e Hub de Comunicação**: A equipe debateu o redirecionamento dos usuários para a Hub de comunicação ao realizar o login. Mateus Alcova informou que a funcionalidade ainda não está ativa e Tatiana Nogueira se comprometeu a falar com o time de régua de comunicação para adaptar os links necessários ([00:00:51](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.816kp7up3ed2)).
  - **Iniciativas de Q3 e PI Planning**: Tatiana Nogueira apresentou as iniciativas planejadas para o Q3, criadas com a skill "Product Issue Creator" no Jira. As frentes incluem novos componentes, expansão de perfis para AutoEity (contemplando débitos veiculares e o orquestrador), e discussões futuras sobre a edição de telefone e componentes de OTP ([00:01:32](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.70v3nhgg2et1)).
  - **Edição de Telefone e Dependências de OTP**: O grupo discutiu a funcionalidade de edição de telefone e OTP, com Ronaldo Dias apontando dependências com a aquisição. Aurélio Saraiva defendeu que o componente deve permitir o cadastro de telefone e e-mail independentemente de claims pré-existentes, para possibilitar o uso em processos como o de consignado ([00:04:24](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.v0cwtosoj95m)).
  - **Arquitetura e Segurança do Componente OTP**: Renato Filippelli, Marcelo Rodrigues e Aurélio Saraiva debateram a estrutura do OTP, ponderando entre a orquestração via frontend e configurações no backend. Ficou estabelecido que, como o frontend orquestra APIs públicas protegidas pelo Alf, a segurança permanece garantida, e futuras evoluções deverão considerar outros canais de uso ([00:07:12](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.7y4aiexrflh7)).
  - **Board de Atividades - Gustavo Bertolino**: Gustavo Bertolino relatou foco na tela de vistoria da decisão assistida, com o esqueleto da tarefa quase pronto e testes em ambiente local. O objetivo é ajustar o código para alinhar com o Figma e realizar o mapeamento para refinamento técnico ([00:10:10](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.kf47miku65a)).
  - **Desafios no Upload de Laudos - Thiago Kido**: Thiago Kido apresentou dificuldades na conversão de laudos em HTML para PDF devido a limitações da API da AutoVist e ao peso de bibliotecas como Playwright. O grupo discutiu um plano B de upload manual e planeja buscar um endpoint que retorne o PDF diretamente ([00:11:44](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.v771rs81umnj)).
  - **Orquestração e Fluxo de LAP - Marcelo Rodrigues**: Marcelo Rodrigues confirmou que a funcionalidade "product" na Loan Application já está em produção para testes e detalhou o plano de refluxo no orquestrador. A interface de comunicação entre o backend e a decisão assistida segue em alinhamento com Renato Filippelli ([00:14:25](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.1adnxejv90hv)).
  - **Ingestão de Documentos - Vinicius Rodrigues**: Vinicius Rodrigues informou estar em fase de revisão de código para a tarefa de criação de intenção de ingestão de documentos (renda e residência), operando sem impedimentos no momento ([00:17:11](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.t5xflzgntagw)).
  - **Tela de Carregamento - Mariana Munari Sampaio**: Mariana Munari Sampaio iniciou a análise da tarefa sobre o problema de reload na tela de carregamento. Renan Santos sugeriu que o texto genérico seja aplicado tanto no início quanto no fim da esteira, caso funcione para ambos os cenários ([00:18:22](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.jqbw997hoksy)).
  - **Documentação e Segurança da Hub - Mateus Alcova**: Mateus Alcova está finalizando a documentação da Hub e refinando a validação de segurança da LAP. Foi implementado um controle no nível do BFF para barrar o acesso de usuários não autorizados às hubs ([00:20:29](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.k6y9526k5iv)).
  - **Ajustes de Interface na Decisão Assistida**: Gustavo Bertolino expôs dúvidas sobre a interface de vistoria, especificamente em relação ao comportamento dos botões de pendenciar e rejeitar. A equipe concordou em não focar excessivamente em ajustes de UI agora, priorizando o funcionamento, e listará esses "quick wins" para uma revisão conjunta futura ([00:22:51](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.h6ysck14449a)).
  - **Padronização de Nomenclatura**: Gustavo Bertolino e o time discutiram a necessidade de tornar os nomes das atividades mais amigáveis e padronizados. Ficou acordado consolidar essas melhorias de interface em uma lista para alinhamento com o time de CJ Tools, mantendo o foco funcional neste momento ([00:28:01](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.4gb16m8j0yzm)) ([00:30:53](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.72ljccg7hz7x)).
  - **Atualizações de Segurança no Spring**: Aurélio Saraiva comunicou a atualização do Spring Security para a versão 3.1 em vários projetos, visando melhorias na auditoria e instrumentação de dados para o DataDog ([00:31:47](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.edglxuuffd4n)).
  - **Evolução e Versão da Hub**: Houve um alinhamento sobre a estratégia da Hub. A equipe esclareceu o fluxo com refresh token e reafirmou a intenção de usar a Hub como canal de comunicação principal pós-login, com evoluções futuras (V2/V3) planejadas para tratar novos cenários e refluxos ([00:32:58](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.jdj3itozqdd)).
  - **Estrutura de Dados na LAP**: O grupo debateu a estrutura dos campos de motivo e observação na LAP. Para evitar a concatenação inadequada de dados, decidiram estudar a estrutura utilizada pelo AutoFim e implementar uma solução mais organizada, utilizando campos estruturados (ID de motivo e grupo de análise) em vez de apenas texto, mantendo a compatibilidade com o legado ([00:39:31](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.9y5wmcyiwoxa)).
  - **Merge e Ativação em Produção**: A equipe confirmou que é seguro realizar o merge do código em produção, desde que a flag no orquestrador mantenha a funcionalidade desativada. Isso permitirá que o código suba sem impactar o trabalho dos analistas enquanto a estrutura de dados (motivos) é corrigida ([00:49:56](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.v638bjy01m78)).
  - **Reunião de Alinhamento - Laudos**: Renan Santos e Thiago Kido agendaram uma reunião para a tarde para discutir o fluxo de integração do laudo em HTML, buscando alternativas mais eficientes que a conversão via Playwright ([00:52:06](https://docs.google.com/document/d/1czKRe4d_2pbkdzpYmlY0C2JknQiLJTguMyHR0KrjHiM/edit?ouid=108913238464406425154#heading=h.ipps393s9811)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5tz5xOPRkZyURXCVQG3ODxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## \[Orchestrator/Arq. AE/HE\] Daily - Transcrição

### 00:00:00

  

**Tatiana Nogueira:** depois para a menina para dormir. Nossa.

**Aurelio Saraiva:** E aí,

**Tatiana Nogueira:** Olá,

**Mateus Alcova:** Bom dia,

**Aurelio Saraiva:** gente?

**Tatiana Nogueira:** bom dia, gente.

**Mateus Alcova:** pessoal.

**Tatiana Nogueira:** A Ry tá saindo. Que legal. Fiquei muito feliz com a notícia. Não esperava. Agora a gente vai fazer uns testes agora e aí, tipo, segunda daria para subir. Que que vocês estão pensando?

**Mateus Alcova:** A gente já fez os testes, tá? Tá,

**Tatiana Nogueira:** E vocês vocês querem subir hoje?

**Mateus Alcova:** já tá em prod

**Tatiana Nogueira:** Ah, já eu entendi que vocês iam testar ainda. Maravilha. Então, quem que pode mandar lá no

**Mateus Alcova:** não boa.

**Tatiana Nogueira:** releases?

**Mateus Alcova:** Acho que a Mari pode mandar,

**Ronaldo Dias:** É,

**Mateus Alcova:** hein?

**Tatiana Nogueira:** Também acho.

**Ronaldo Dias:** eu acho que até a mensagem que ela mandou avisando ali pra gente ficou ficou ótimo.

**Tatiana Nogueira:** É, ficou ótimo ali, né? É verdade.

**Mateus Alcova:** Ah,

**Ronaldo Dias:** Já tem cara de mensagem de releases.

**Tatiana Nogueira:** Pode ser mesmo.

**Mateus Alcova:** sim.

**Tatiana Nogueira:** Muito bom,

  
  

### 00:00:51

  

**Ronaldo Dias:** É só não tá ninguém linkando ainda,

**Tatiana Nogueira:** gente.

**Ronaldo Dias:** né, gente? Para hub.

**Tatiana Nogueira:** Não, aí eu já pedi, eu vou falar com o pessoal de da régua de comunicação que daí a gente já adaptar os links.

**Ronaldo Dias:** É boa.

**Renato Filippelli:** Yeah.

**Mateus Alcova:** Eh

**Tatiana Nogueira:** Deixa eu ver se eu falei ontem à noite.

**Aurelio Saraiva:** Mas o uma dúvida, quando se eu entrar, por exemplo, uma situação hipotética, duas semanas depois, tá? Eu entrei lá, loguei, caí na na jornada, ele vai para onde? Vai para

**Tatiana Nogueira:** paraa hub, né?

**Mateus Alcova:** gente não colocou isso ainda,

**Tatiana Nogueira:** Ah,

**Mateus Alcova:** tá,

**Aurelio Saraiva:** hube.

**Mateus Alcova:** Tati?

**Tatiana Nogueira:** não.

**Marcelo Rodrigues (Marcelinho):** Ja.

**Mateus Alcova:** A a versão que só tá saindo é a versão que basicamente

**Tatiana Nogueira:** Importante. Ah,

**Mateus Alcova:** ele Ah,

**Tatiana Nogueira:** a Mari falou,

**Mateus Alcova:** boa. Vai por comunicação.

**Tatiana Nogueira:** ele só chega na hub se chegar na comunicação, né? Então acho que já pode ser na sequência puxar isso, tá? para quando ele voltar a cair na hub da hub que eu acho que o time de design tá esperando

  
  

### 00:01:32

  

**Mateus Alcova:** Exatamente.

**Aurelio Saraiva:** Legal. Porque é porque eu acho mais interessante, né, se a pessoa logar, né, ela já cai direto na hub que foi concluído e o que que falta para ela,

**Tatiana Nogueira:** isso.

**Aurelio Saraiva:** né? Parece mais interessante do que jogar direto para uma tela de documentoscopia,

**Mateus Alcova:** É,

**Aurelio Saraiva:** sabe?

**Mateus Alcova:** faz sentido.

**Gustavo Bertolino:** Bom dia, pessoal.

**Ronaldo Dias:** Bom dia,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Ronaldo Dias:** Ne.

**Marcelo Rodrigues (Marcelinho):** M.

**Tatiana Nogueira:** Mandando aqui isso para ajustar régua de comunicação. Eu esqueci.

**Mateus Alcova:** Ba,

**Tatiana Nogueira:** Foi mal, gente. Deixa eu pegar. Foi no canal de arquitetura que você mandou, Mária. Deixa eu ver. Foi.

**Mariana Munari Sampaio:** M.

**Tatiana Nogueira:** Achei já. Ai, gente, é muito emocionante trabalhar com vocês. As coisas saem aqui, as coisas. É muito bom. E aí, inclusive,

**Mateus Alcova:** Угуm.

**Tatiana Nogueira:** gente, posso já dar um spoiler de PI Plan, eh, das iniciativas de Q3, eu fiz com uma skill que tem agora, até Mateus, você que gosta, tem o o pessoal de Prodtec lá de design e tal, criou uma skill para criação de iniciativa, é, etc.

  
  

### 00:02:56

  

**Tatiana Nogueira:** no gira que é, esqueci o nome, deixa eu ver, eh, product issue creator. E aí eu usei ela para criar as iniciativas de Q3. Bom, só preciso dar um double check se deu certo, mas eles fizeram testes e falaram que eh tava funcionando, tá baixado.

**Mateus Alcova:** escreveu bem.

**Tatiana Nogueira:** É, vamos ver.

**Mateus Alcova:** Legal.

**Tatiana Nogueira:** E aí eu criei três iniciativas aqui pro pro nosso time, tá? Então eu criei uma de novos componentes e expansão de perfis nova AutoEity, que daia contemplando débitos veiculares, a evolução disso, eh o IK externo e eh do garantidor e mexer no orquestrador para isso. Eh tô segurando a risada para por causa do comentário do Ronaldo. Eh do outro é de refluxo, tanto o orquestrador quanto a hub. E o outro que eu nem sei se vai ter pra gente é edição de telefone e no componente

**Mateus Alcova:** Yes.

**Tatiana Nogueira:** de OTP que tava para para user and assets. Esse daqui eu puxei uma discussão ali para amanhã pra gente definir porque tem n dados que a gente precisa editar e aí eu não sei o quanto isso ficaria com CJ Tools ou ficaria com cada squad. Então, amanhã eu vou discutir melhor e depois eu trago para vocês, tá bom?

  
  

### 00:04:24

  

**Tatiana Nogueira:** E aí, só por fim, que eu já tô tomando o tempo da dele, desculpa. Eh, amanhã, então, na reunião lá do GT, que sempre tem, que daí eu vou trazendo as atualizações para vocês, eu vou levar vou levar a entrega dessa hub, tá? Que é legal a gente já compartilhar lá.

**Mateus Alcova:** Boa tarde.

**Ronaldo Dias:** Mas a Stat,

**Mateus Alcova:** Да.

**Ronaldo Dias:** acho que até alteração de telefone e ali no OTP, eu acho que ela já deve tá faltando pouco aqui pra gente, porque acho que o principal ponto que a gente tinha era o conflito de versão,

**Tatiana Nogueira:** É,

**Ronaldo Dias:** né, galera,

**Tatiana Nogueira:** mas não tem dependência de acquisition.

**Ronaldo Dias:** que ele se perdia nas versões quando modificava o telefone,

**Tatiana Nogueira:** Isso.

**Ronaldo Dias:** sim,

**Tatiana Nogueira:** Hum.

**Ronaldo Dias:** o telefone tem uma dependência de acquisition,

**Tatiana Nogueira:** M.

**Ronaldo Dias:** tá?

**Aurelio Saraiva:** Por que que depende da que

**Ronaldo Dias:** Mas o acquisition não tá criando o acquisition aqui,

**Aurelio Saraiva:** exist?

**Ronaldo Dias:** tá? Eu não sei exatamente o detalhe ali, tá? Mas não tá criando o clan de telefone quando cria a conta, só cria o de e-mail.

**Aurelio Saraiva:** Ah, mas esse não é o problema daquisition,

  
  

### 00:05:23

  

**Renato Filippelli:** M.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** que eu acho

**Aurelio Saraiva:** Isso é o problema do ATP, né? Porque o ATP eu posso eu posso mostrar a parte do telefone ali e pedir pra pessoa informar o

**Ronaldo Dias:** que

**Aurelio Saraiva:** telefone e eu vou cadastrar automaticamente como clan, né? Se existir o telefone, eu uso o telefone. Se não existir, eu tô querendo novo. Então não me parece um problema de aquisi tá e sim o que o componente deveria permitir eu inserir um um

**Ronaldo Dias:** criar um clan.

**Aurelio Saraiva:** telefone.

**Ronaldo Dias:** É que hoje ele tá baseado no clan,

**Gustavo Bertolino:** Ja.

**Ronaldo Dias:** né? Então ele usa os dados do clan para para

**Aurelio Saraiva:** Ah, porque é isso, isso é importante, tá?

**Ronaldo Dias:** operar.

**Aurelio Saraiva:** Porque quando a gente olha para consignado, consignado não tem claim, tá? Por isso que é importante é permitir com que o próprio componente cadastre o e-mail e eu telefone,

**Gustavo Bertolino:** Ora

**Aurelio Saraiva:** porque consignado não faz o processo,

**Ronaldo Dias:** Tá.

**Aurelio Saraiva:** né? Vai lá, tem o telefone, mas é, eu insiro ele no momento que eu tô, eu tô criando clin que eu tô validando

  
  

### 00:06:17

  

**Ronaldo Dias:** Aham.

**Mateus Alcova:** Eh,

**Renato Filippelli:** É, acho que teve uma conversa aí desse ponto, né, Aurélio,

**Aurelio Saraiva:** Ps

**Renato Filippelli:** que você trouxe essa visão do do componente a BU poder orquestrar o e o componente ter esse esse essa feature, né? Se não tem a o claim ali, na verdade a BU falar: "Ah, eu quero telefone email". Aí o componente de OTP fica responsável em disponibilizar essa informação e fazer os processos. Acho que a gente precisa trazer para para pro OTP isso.

**Aurelio Saraiva:** é que senão a gente esse funcionar para consignado,

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** tá? Então assim, não significa que a gente precisa fazer agora para esse ponto, tá? Mas é é importante considerar que isso é uma alimentação para a gente substituir consignado por esse componente,

**Mateus Alcova:** Mas parece que já,

**Aurelio Saraiva:** tá?

**Mateus Alcova:** tipo, isso tá no código, eh, ficou uma decisão nossa de só ir pro e-mail, né, o

**Renato Filippelli:** É, na verdade hoje ele nasceu com base em alf,

**Mateus Alcova:** componente.

**Renato Filippelli:** mas a ideia é a gente deixar o componente mais inteligente, como o Aralho tá comentando aqui,

  
  

### 00:07:12

  

**Mateus Alcova:** Entendi. Tipo,

**Renato Filippelli:** tipo a orquestrar e já habilitar eh pedir outros outras cãs

**Mateus Alcova:** Aham.

**Renato Filippelli:** ali, não com base em alfa, mas com base no na jornada.

**Mateus Alcova:** Boa.

**Renato Filippelli:** Eu

**Marcelo Rodrigues (Marcelinho):** Mas acho que a gente vai ter que criar algum conceito de eh intenção também, então propai ter configuração via back end através doctance para ele configurar

**Renato Filippelli:** acho que é, na verdade, é no edit,

**Marcelo Rodrigues (Marcelinho):** certinho.

**Renato Filippelli:** ô Marcelinho, eh, na hora de embedar, que que a jornada do que que o web tá vai pedir ali, sabe? Que que a jornada do cliente de auto equity vai solicitar pro cliente?

**Marcelo Rodrigues (Marcelinho):** Mas é seguro a gente deixar no fronte esse tipo de coisa. a gente quer autenticar e é meio que uma configuração back end, não

**Ronaldo Dias:** É, se a gente quer forçar a validação,

**Marcelo Rodrigues (Marcelinho):** é?

**Ronaldo Dias:** é ruim a gente mandar um parâmetro per string,

**Aurelio Saraiva:** Não, não, não, mas é que assim, é que o front é que o front end vai startar a validação,

**Ronaldo Dias:** né?

**Aurelio Saraiva:** tá? Não é que o frontend vai liberar a edição desse processo inteiro, tá?

  
  

### 00:08:08

  

**Aurelio Saraiva:** Eh, para eu cadastrar um clan, eu vou ter que passar pelo OTP, sabe? E eu eu vou ter que ter passado para uma etapa anterior de de autenticação também. Então, assim, eh, na verdade é fluxo do ALF ali, sabe? E aí uma vez cadastrado os claim lá no Alf, tanto e-mail, telefone, isso já é replicado para personal também. Então tem todo o processo aí automático, então não precisa dependência do do back,

**Marcelo Rodrigues (Marcelinho):** Eh, em questão de segurança não teria problema realmente porque ele vai rolar o ATP,

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** né? Ele faz lá por trás.

**Renato Filippelli:** É

**Marcelo Rodrigues (Marcelinho):** É que a dúvida que fica é se alguém manipula alguma coisa,

**Renato Filippelli:** Oh.

**Marcelo Rodrigues (Marcelinho):** mas depois ele vai tomar erro lá na frente,

**Aurelio Saraiva:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** mas é IPI é a mesma fluxo de IPI pública do Alf,

**Ronaldo Dias:** Так.

**Aurelio Saraiva:** sabe? Eh, o frontend ele nada mais é, ele tá orquestrando ipal que ela é pública, tá? E assim,

  
  

### 00:08:57

  

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** e aí o próprio Alf tem os mecanismos de segurança dele de

**Marcelo Rodrigues (Marcelinho):** é, tá certo.

**Aurelio Saraiva:** autenticação.

**Marcelo Rodrigues (Marcelinho):** É que o problema é que depois a gente só precisa lembrar aí como é que fica esse mecanismo de OTP lá para outros canais, né? Não sei se a gente vai ter isso. A gente perde só essa questão, né?

**Aurelio Saraiva:** É outro canais tem que pensar, mas aí é é outro componente.

**Gustavo Bertolino:** Оп.

**Marcelo Rodrigues (Marcelinho):** É, é, mas por isso que eu falo que quando é intenção aí ela já fica meio cadastrada e reaproveitável,

**Gustavo Bertolino:** Eu

**Marcelo Rodrigues (Marcelinho):** né? Mas enfim,

**Ronaldo Dias:** Mas é batalha pros próximos episódios aí,

**Marcelo Rodrigues (Marcelinho):** é,

**Ronaldo Dias:** gente. Bora,

**Marcelo Rodrigues (Marcelinho):** então depois a gente move aí.

**Ronaldo Dias:** bora para a gente vai longe

**Marcelo Rodrigues (Marcelinho):** E aí?

**Ronaldo Dias:** aqui.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Ronaldo Dias:** Quem que puxa pra gente o board?

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** puxo aqui.

**Ronaldo Dias:** Boa.

**Gustavo Bertolino:** Bom, vou começar pelo board de user asset aqui, dado que não foi migrado ainda.

  
  

### 00:10:10

  

**Gustavo Bertolino:** Ah, eu tô focado nessa tarefa da tela ali de de vistoria na decisão assistida. Eu não peguei outras tarefas para realmente focar nela. Ah, já tenho aqui o boa parte do do esqueleto do que precisa, ã, mas ainda tô fazendo ajustes para contemplar o que o que tem no Figma ali e também ã vê com o vê ali no na parte do código aonde vai morar alguns componentes do tipo, eu vi que tem uma pasta de inspection lá dentro, então eu preciso ver eh se algumas coisas vão ficar dentro da pasta de decisão, decision review, que é o nome ali específico no backoffice, você vai ficar dentro de inspection só para separar os componentes ali que eu criei para não ter mistura e tudo mais e não colocar no no contexto errado. E aí já subir de novo pro teste em stage, porque o teste local que eu os testes que eu tô que estou fazendo tá eh no ambiente local por enquanto. E aí outra tarefa de refinamento lá que eu fiz o mapeamento ontem, a gente discutiu o refim e aí eh já fiz algum já fiz uma primeira quebra de tarefas. Aí eu só vou só trouxe dois pontos ali que eu coloquei no comentário pra gente acertar aqui, principalmente a TAT para ter a mesma eh ficarmos na mesma na mesma página engenharia e e produtos e produto.

  
  

### 00:11:44

  

**Gustavo Bertolino:** Vai lá

**Thiago Kido:** Eh, bom, essa aqui tá em code review, é aquela para a gente fazer o upload do PDF do Laudo para para document.

**Gustavo Bertolino:** que

**Thiago Kido:** Eh, aquela do Frame subiu agora de manhã e aí ontem eu tava falando com a Érica, mostrando para ela como tinham ficado as telas. Aí tem alguns ajustes para fazer, acabei criando essa essa tarefa. Tem um outro ponto que eu que eu eu tava dando uma olhada. Como a gente recebeu eh o acesso para consultar o laudo só na quinta-feira passada, eu comecei a revisar algumas algumas coisas que a gente tinha planejado e o acho que o formato como HTML chega pra gente não não tá exatamente como a gente tinha imaginado. Então, as as imagens elas vem que são renderizadas por por um script JavaScript e aí a gente não consegue converter isso de uma forma tranquila, né? E aí depois eu não sei se posso ver com alguém alguma coisa, porque o o que eu vi pra gente conseguir converter esse cara, precisaria usar uma lib do playght, que também acaba usando um um uma imagem do Chromium, né, que aí tem que subir junto com com a aplicação. Isso é bem pesado e também abre algumas vulnerabilidades também para pro backend.

  
  

### 00:13:09

  

**Thiago Kido:** Eh, eu só tô avisando porque de repente a que a gente pode ter que partir para um plano B de ter

**Gustavo Bertolino:** อ

**Thiago Kido:** que fazer o o upload ali no na parte de decisões assistidas,

**Gustavo Bertolino:** Piloto manual.

**Thiago Kido:** tá? Eh, eu pedi pro Lucas dar uma olhada para ver se a se a autovist tem algum end point que retorna esse PDF direto pra gente. Não tá na doc, mas assim, vai saber, né, se eles não tm lá. Mas é só um aviso aí.

**Mateus Alcova:** O Kid. Depois a gente pode falar mais sobre isso aí.

**Thiago Kido:** Pode, pode sim.

**Mateus Alcova:** Explica que sabe eu consigo ajudar de alguma forma.

**Gustavo Bertolino:** Quido, essa parte do laudo que tem até o desenho aqui eh no Miro,

**Thiago Kido:** Beleza.

**Gustavo Bertolino:** eu também tô a partir dele criando uma spec, né, um uma doc aqui para colocar no confluence lá para ter mais bem documentada a parte dessa dessa criação do laudo pra gente tipo ter fácil ali, ah, qual que foi a solução ali escolhida e tudo mais para pra gente ter contexto

**Thiago Kido:** Mhm.

**Gustavo Bertolino:** depois, beleza? Vai lá, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Eh, bom,

  
  

### 00:14:25

  

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** ontem eu mandei já aquela já como estamos colocando em prática já aquela parte lá do do product, então a gente já mandou lá paraa Loan Application, já tá em Prod, ele tá aceitando esse type dame aí pra gente fazer teste. Eh, tô subindo algumas outras coisas também ali do subindo agora os próximos, né, do kit, orquestrador pra gente já fazer essa estrutura, tá? E aí em paralelo já também montei aquele plano de como é que fica o refluxo em si. A primeira parte ali, pelo menos do do que a gente falou, naquele refluxo mais simples, que é através do backoffice e tudo mais. Aí até te mandei, Renato, mandei um pouco antes da dele aí depois quando tiver um tempinho para olhar pra gente fechar essa interface de comunicação entre o que a gente tem aqui e as decisões assistidas, né, pra gente fazer as coisas casarem e a questão de nomenclatura também, né? Aí, acho que só ajeitando esses esses detalhes aí, eu só vou incorporar um outro brainstorm que eu fiz separado paraa implementação em si do orquestrador. Eh, mas depois que eu incorporar nesse documento e tiver essa validação, aí a gente já compartilha, tá?

  
  

### 00:15:36

  

**Marcelo Rodrigues (Marcelinho):** E aí eu já vou pra segunda parte, aquele refluxo mais complexo, que a gente aproveita esse essa estrutura Dame para testar mais, sabe?

**Gustavo Bertolino:** Isso tudo,

**Marcelo Rodrigues (Marcelinho):** que é relí, por

**Gustavo Bertolino:** isso tudo, ô Marcelinho,

**Marcelo Rodrigues (Marcelinho):** exemplo.

**Gustavo Bertolino:** isso tudo tá dentro do balde de lista de motivos ali que vai morar na Lapi, né?

**Marcelo Rodrigues (Marcelinho):** E é que na verdade assim, não é que eh eu não tô ainda mexendo dentro da lap do motivo, eu tô contando só a partir do momento que você preencheu o resultado e e fez pra frente. Eu não tô mexendo exatamente naquela funcionalidade, nem da Lap ainda.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** É, é o ponto mais do orquestrador,

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** a LAP emitindo o evento com Campo Nov orquestrador reagindo a isso. Mas aí a gente pode se dividir também para fazer essa parte,

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** né? Até que eu não invadi muito porque eu também não sabia muito a fronteira ali do que você tava olhando.

**Gustavo Bertolino:** É, acho que o Renato ficou mais de mapear a listagem mesmo dentro da lapic,

  
  

### 00:16:25

  

**Marcelo Rodrigues (Marcelinho):** Mas qualquer coisa eu posso entrar.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** É, é que assim tem são várias coisas, né?

**Gustavo Bertolino:** О.

**Marcelo Rodrigues (Marcelinho):** A gente tem a questão lá do acho que não sei se é uma entidade nova ali, eu não parei para olhar muito isso dos motivos. E a gente tem a segundo pedacinho que é o motivo já pronto. Olha, já tem essa razão aqui que ela vai ser emitida junto com esté. Então eu peguei mais dessa daqui pronta. Eu não se não coloquei ainda crude dessas informações e tal. Eu não olhei para esse aspecto, tá? refluxo

**Gustavo Bertolino:** M.

**Renato Filippelli:** É, a ideia é o orquestrador receber essa informação já de qual tarefa

**Marcelo Rodrigues (Marcelinho):** ainda.

**Renato Filippelli:** eh pelo motivo o que que que vai disparar, né, que é se é uma tarefa de usuário,

**Gustavo Bertolino:** Угуm.

**Renato Filippelli:** se é uma tarefa de backoffice e nos moldes ali do tipo de de tarefa

**Marcelo Rodrigues (Marcelinho):** Isso ele recebe já um enonzinho falando é interno, é externo, é o que que é ou é descarte,

  
  

### 00:17:11

  

**Renato Filippelli:** mesmo.

**Marcelo Rodrigues (Marcelinho):** né? E aí ela na modelagem se resolvendo. Mas realmente tem essa outra ponta aí que ficou eu fiquei meio na dúvida mesmo se tá em se vai tratar junto como que tá ali. Tô em dúvida dessa

**Gustavo Bertolino:** Acho que vale vale a gente fazer um refim ali, alguma coisa mais técnica para filmes.

**Marcelo Rodrigues (Marcelinho):** divid.

**Renato Filippelli:** É, eu tô com refim de lista de de pendência e a ideia é nela a gente já incorporar o já sensibilizar o orquestrador através de eventos ali

**Marcelo Rodrigues (Marcelinho):** Então é isso mesmo que tá escrevendo.

**Renato Filippelli:** já.

**Marcelo Rodrigues (Marcelinho):** Hum.

**Gustavo Bertolino:** Boa. Eh, fala aí,

**Vinicius Rodrigues:** Bom dia.

**Gustavo Bertolino:** V.

**Vinicius Rodrigues:** Eh, bem, é que tá em C review comigo, que tá em CD review. Marcelinho deixou um comentário ali só para reaproveitar uma parte do código pro package compartilhado.

**Renato Filippelli:** Ja.

**Vinicius Rodrigues:** Eh, em desenvolvimento. Já tô então ajustando ali a parte de criação de intenção de ingestão de documento, né, para ele ser usado para renda e residência. E é isso, sigo sem impedimentos, tá?

  
  

### 00:18:22

  

**Gustavo Bertolino:** Boa, Mário.

**Mariana Munari Sampaio:** Bom dia.

**Gustavo Bertolino:** Bom dia.

**Mariana Munari Sampaio:** Eu puxei essa tarefa agora a pouco, que é aquele problema que o usuário fica dando reload na tela, na parte do da tela de load antes da tela de oferta, né? E aí eu tô analisando ela ainda, que tem algumas coisas para serem modificadas, como texto, pulling e tempo. E aí eu vou começar ela ainda hoje, ainda agora cedo, ainda agora de manhã. Só tô finalizando a análise, mas não tem muito muitas atualizações ainda.

**Renan Santos:** Mari,

**Mariana Munari Sampaio:** Pera

**Gustavo Bertolino:** Леза.

**Renan Santos:** tem tem um ponto dessa teste que eu não sei se tá na na história do escrito,

**Mariana Munari Sampaio:** aí.

**Renan Santos:** eh, ou se ficou muito claro que hoje a gente usa essa tela no início e no fim ali da esteira, né? E a modificação seria só pro início,

**Mariana Munari Sampaio:** Uhum.

**Renan Santos:** se eu não me engano, não lembro agora que ela tá deixando claro ali,

**Mariana Munari Sampaio:** Угуm.

**Renan Santos:** tá?

**Mateus Alcova:** É,

**Renan Santos:** Aí era só só

**Mateus Alcova:** então o o ô Renan,

**Renan Santos:** mais.

  
  

### 00:19:26

  

**Mateus Alcova:** o texto é bem genérico, sabe? Talvez daria para usar também de forma genérica. Acho que eu achei o texto bem legal assim.

**Renan Santos:** Ah, não. Se se funcionar paraos dois pode ser,

**Mateus Alcova:** Cheguei sem encaixa,

**Renan Santos:** não tem problema. Acho que é mais só ter esse cuidado que ela é tanto no início quanto no fim.

**Mateus Alcova:** né? Ah,

**Renan Santos:** No depois que a gente tiver a questão do refluxo funcionando lá na hub.

**Mateus Alcova:** tá.

**Renan Santos:** Aliás, acho que agora com essa entrega da hub, né, a gente até tinha combinado com o design para não ter essa tela no final, ter sempre a hubo quando for loing. Mas eu acho que a gente não implementou ainda, né?

**Mateus Alcova:** Não, não, isso não.

**Renan Santos:** Tá boa. Então,

**Mateus Alcova:** M.

**Renan Santos:** hoje ainda tem a tela, essa tela pros dois. Se o texto funcionar pros dois, perfeito. Acho que pode deixar, não tem problema. M.

**Gustavo Bertolino:** Bom, deixei escrito aqui, tá? Vale tanto pro início, antes da oferta, como também paraa etapa de contrato, onde tem um loading ali que fica dando pulling pra etapa de contrato.

  
  

### 00:20:29

  

**Gustavo Bertolino:** Vai lá,

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** Mateus.

**Mateus Alcova:** Eh, essa que tá em COD viiew é basicamente a finalização da huber assim, né? É basicamente a doc sobre ela no projetos daí, tá? Até paraas IAS também. E já tá em code review, tá? né? Depois se puderem dar um review. E aí eu puxei para refinar. Eh, calma aí. Não, não atualizou. Você consegue atualizar, Igor? Tô falando bombeira aqui. O que tá ali é o log inf que eu preciso tambémjar. Eh, tá. não foi para COD viw ainda a doc da hub, mas beleza. Eu puxei para refinamento. Daí, pessoal, eh uma tarefa importante ali de segurança que é a validação da LAP, né, pelo usuário logado, né? Hoje fui testar com a Mara ali, eu passei o link pra Mara e ela conseguiu entrar no na hub. Qualquer hubi, ele consegue entrar. Então esse é um tópico, a gente já tem uns end points para isso, né?

  
  

### 00:21:28

  

**Mateus Alcova:** Auréo tinha criado o active lap ali pro usuário logado e a gente consegue criar um guarda ali a nível de BFF, né, para barrar esse cara. Aí eu tô refinando. Eh, por que que eu tô refinando isso e não a hubi? Eu a gente tem que eh ver só. É V2 ou V1? Eu tô confuso agora. A gente lançou o Vzer, não sei, me perdi nas versões. Eh, mas basicamente só dando um toque para vocês, eu já fiz um estudo de como eh trazer já o Design System pro nosso pros widgets ali, né? É um pouco diferente porque ali são microfrontends que compilam JavaScript no final, né? E aí o Dan novo ele gera arquivos CSS que precisam estar indexados no HTML e tal, mas existem formas de contornar isso. E aí o Manu já fez uma PR eh fazendo tudo que eu tinha falado para fazer de alteração de certa forma. E aí já dá para também avançar ali na na hubem novo, tá? Aleluja.

**Gustavo Bertolino:** Boa, terminamos a daily? Se sim, ã, tem dois pontos aí de de pós daily, tá?

  
  

### 00:22:51

  

**Gustavo Bertolino:** Pode falar.

**Renato Filippelli:** Pode mandar aí, eu falo

**Gustavo Bertolino:** Bom, vou apresentar a tela

**Renato Filippelli:** depois.

**Gustavo Bertolino:** aqui. Bom, o primeiro ponto é sobre a decisão que a gente tomou de pendiciar lá na decisão assistida também ser ali um um uma ação de rejeitar, né? ajeitar a vistoria. Ah, só que aí o problema é justamente sobre o status que vai aparecer aqui,

**Renato Filippelli:** Ка.

**Gustavo Bertolino:** né? Quando eu vou quando eu faço penciar, escolho o motivo e aí eu confirmo esse penciamento, eu vou ter o mesmo tipo de rejected aqui para essa tarefa assim que ele pendar. Então, talvez não faz não faz mais sentido ter só o ter só o botão de aprovar e e reprovar. para essa para essa ação do analista, a não ser que a não ser

**Aurelio Saraiva:** Esse header aí É, é padrão,

**Tatiana Nogueira:** É, eu fico na dúvida,

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** Gustavo. A gente pode validar com a com a Érica, que ela que criou a proposta, mas por que que eu fico na dúvida por eu fico na dúvida de confundir os analistas, sabe? Tipo, então eu preferia que já nascesse do formato que é correto, digamos, que tem a opção de penciar, mas internamente a gente transforma esse penciar em rejeitar, sabe?

  
  

### 00:24:23

  

**Tatiana Nogueira:** Porque daí futuramente quando existir de fato penci ele já sabe ali não vai ter que mudar a

**Gustavo Bertolino:** Hum.

**Tatiana Nogueira:** atuação dele, entendeu? Não sei se deu para entender o que eu falei.

**Ronaldo Dias:** motivo, a gente tem o tipo, né, se é rejeição ou se é uma pendênciaia

**Gustavo Bertolino:** Não, beleza. Quanto ao motivo, eu consigo, ele consegue eh isso, por exemplo,

**Ronaldo Dias:** Ah.

**Gustavo Bertolino:** o motivo quando ele escolhe aqui, né, isso vai ser salvo lá na Lap. Então, a LAP vai ter um campo ali específico para diferenciar o que que é um motivo de recusa, mas que pode e prosseguir de um motivo de fraude, por exemplo, que não deve prosseguir. Só que o problema é o que vai aparecer aqui depois na tela. Isso aqui é a lap que tá que tá trazendo, né? Então, tipo, para eu mudar isso aqui, eu teria que intervir nesse nesse componente aqui. E ele é mais genérico, né? Então, tipo, eu teria que fazer um work around dentro desse componente para ele dizer: "Ah, beleza, é um é um rejeição, é um rejeitado, mas é um rejeitado com o motivo X. Então, teria que fazer esse componente olhar não só o status, mas também ele deveria passar teu o motivo." Aí eu acho que é um pouco complexo,

  
  

### 00:25:26

  

**Ronaldo Dias:** um também, né?

**Aurelio Saraiva:** Aham. Mas, ô,

**Ronaldo Dias:** É.

**Aurelio Saraiva:** Gustavo,

**Gustavo Bertolino:** sabe?

**Aurelio Saraiva:** eh, eu acho que eu eu daria essa tarefa como concluída nessa nessa etapa aqui, tá? E aí eu acho que a gente fala com direitor ali para talvez eh ajustar ali, porque isso vai afetar todos os componentes, não só o de vistoria aqui,

**Gustavo Bertolino:** Só

**Aurelio Saraiva:** tá? É, mas assim, eu botaria para depois porque tem outros ajustes para fazer aí, né? Por exemplo,

**Gustavo Bertolino:** mesmo

**Aurelio Saraiva:** um going, né? Tá lá ainda só constante tradução, né? Então, talvez a gente tenha um refactor ainda de ajuste para fazer nesse header e aí a gente pode pegar todos esses kick wins, né? E e já aplicar numa vez só, sabe?

**Gustavo Bertolino:** você tá dizendo concluída e rejeitada aqui

**Aurelio Saraiva:** Não, isso porque aí depois o pessoal consegue ir lá assim depois que eh a gente vai ter vários ajustes para fazer nessa tela, tá? E aí é a gente pode fazer todos os pequenos ajustes de uma vez só,

**Gustavo Bertolino:** Isso

  
  

### 00:26:14

  

**Aurelio Saraiva:** né? E aí marcar aí como concluída, como penciamento, por exemplo, né? E não necessariamente como rejeitada, né? Aí a gente olha o o tipo do status,

**Gustavo Bertolino:** é

**Aurelio Saraiva:** né? Para para mostrar a informação correta ali, né? E não gerar recheição, né?

**Gustavo Bertolino:** para mostrar algo diferente aqui, eu poderia, por exemplo, uma uma solução mais simples seria marcar a tarefa como gray zone, por exemplo, para esse status aqui mostrar alguma coisa pendada do coisa do tipo, tá? Mas se eu usar o rejected nesse modal aqui de penciar, ele vai atualizar a tarefa lá como rejeitada e aí, tipo, ele vai mostrar desse jeito aqui, tá? Aí se eu quiser se eu quiser um concluído diferente,

**Aurelio Saraiva:** Não,

**Gustavo Bertolino:** aí eu teria que mudar a estrutura desse desse componente

**Aurelio Saraiva:** isso não, mas eu acho que a gente deixa isso aí porque ele E como ele é um componente genérico,

**Renan Santos:** Eita\!

**Gustavo Bertolino:** aqui.

**Aurelio Saraiva:** né, a gente resolve ele para vários componentes uma vez só, né? Porque o que eu tô dizendo é que talvez não vale a pena você focar nisso aqui aqui, né?

  
  

### 00:27:08

  

**Aurelio Saraiva:** Eh, porque como a gente tá falando de um compan genérico, a gente pode voltar ali, né? E marcar todos os kickens que a gente tem que fazer em relação a esse componente, porque tem vários, tá? E fazer vários ajustezinhos de uma vez só, né? Então isso para mim é um ajuste fino ali no de exibição, entendeu?

**Gustavo Bertolino:** Entendi. Fala aí, Renan.

**Renan Santos:** Eh, É, cara, para mim é um problema de design, tá? Só levar pra Érica e ela define ali, clica para ela que o status vai ser um só. A gente não vai ter modificação do status, independente se for clicar no penteal, rejeitar, o status vai ter reject e o texto tem que ser um só pros dois cenários. Aí ela define lá o que que você acha melhor de texto,

**Gustavo Bertolino:** M.

**Renan Santos:** cara. Se é pendente penado, se é concluído com pendência, se é não aprovado, enfim, texto acho que é de menos. E aí o que Aurélio falou, tipo, não é só o ajuste, né? Pode ser que eu tenha isso aí lá na listagem, pode ser que eu tenha esses fatos de outros lugares.

  
  

### 00:28:01

  

**Renan Santos:** Aí ela consegue já meio que padronizar isso para todos aí, tá? Mas de fato eu concordo que não não precisaria se preocupar, tá? Só avisa ela ali, depois a gente coloca na lista de ajustes lá que jeitud já tem ali pelo que ele falou.

**Gustavo Bertolino:** Beleza. Aí sobre o o segundo ponto aqui é sobre essa listagem aqui, né? A atividade ela vai ser criada com o nome de do próprio step, né? Então ele tá aparecendo assim atualmente. Eu vou precisar também fazer um um ajuste aqui para fazer para ter esse deparo aqui para apresentar um nome mais amigável.

**Aurelio Saraiva:** É, então aí eu acho que aqui entra que o ponto, sabe, é anotar vários kin que a gente tem que fazer, tá? E fazer em vários de uma vez só,

**Ronaldo Dias:** Vai

**Aurelio Saraiva:** sabe? Porque eh passar para to organizar para saber como é que eles vão ver esse ponto aí, tá?

**Gustavo Bertolino:** Tá

**Aurelio Saraiva:** Porque assim, tem que fazer para vários para vários eh steps ao mesmo tempo,

**Gustavo Bertolino:** bom.

**Aurelio Saraiva:** né? Então não vale a pena você abrir um PR para botar vistoria, tá?

  
  

### 00:29:03

  

**Aurelio Saraiva:** Vale a pena abrir um PR colocando todos os tipos já. E qual é a tradução correta, né?

**Gustavo Bertolino:** Boa.

**Aurelio Saraiva:** Assim, eu eu me preocuparia mais com funcional,

**Gustavo Bertolino:** Beleza.

**Aurelio Saraiva:** tá? Do que com o layout em si, tá? O layout depois só ir anotando. Eu acho que a gente tem quear um local aí, né? Acho que a Tati pode organizar junto com o Renan aí, né? Um local só para anotar os pontos,

**Gustavo Bertolino:** Uhum.

**Aurelio Saraiva:** né? e fazer os ajustes de uma vez só, né? mais

**Tatiana Nogueira:** Isso. Vou só para fila que eu preciso ir para outra, mas daí eu gostava terem reuniões semanais com o time de CJ Tools. Então,

**Aurelio Saraiva:** eficiente.

**Tatiana Nogueira:** se você puder fazer uma lixinha até segunda-feira ali para mim, eh, você me manda e aí eu, eh, alinho com eles,

**Gustavo Bertolino:** Perfeito.

**Tatiana Nogueira:** tá bom?

**Gustavo Bertolino:** Maravilha.

**Tatiana Nogueira:** Se não der para segunda,

  
  

### 00:29:44

  

**Gustavo Bertolino:** Então,

**Tatiana Nogueira:** você me fala que eu acho que o papo é só a terça ou quarta, se não me engano.

**Gustavo Bertolino:** não,

**Tatiana Nogueira:** Tá bom.

**Gustavo Bertolino:** acho que eu consigo levantar até até antes.

**Tatiana Nogueira:** Tá bom.

**Gustavo Bertolino:** Tá,

**Tatiana Nogueira:** Fechado. Vou paraa outra. Valeu.

**Gustavo Bertolino:** valeu. Da minha parte era isso,

**Marcelo Rodrigues (Marcelinho):** É, eu eu fiquei em dúvida só ligas do tipo,

**Gustavo Bertolino:** pessoal.

**Marcelo Rodrigues (Marcelinho):** a gente já vai ter botão separado, recusar, isso aí tá definido.

**Gustavo Bertolino:** Entendi que sim.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** Entendi que vai ter os três botões,

**Marcelo Rodrigues (Marcelinho):** então é só aquele detalhe mesmo,

**Renato Filippelli:** Isso é só a interface, tá,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** é só a interface,

**Marcelo Rodrigues (Marcelinho):** Ah, isso,

**Renato Filippelli:** Marcelinho?

**Gustavo Bertolino:** porque por trás dos panos o penciar vai chamar o rejected também.

**Marcelo Rodrigues (Marcelinho):** isso,

**Gustavo Bertolino:** Aí é o que a gente alinhou agora. Aí,

**Marcelo Rodrigues (Marcelinho):** isso.

  
  

### 00:30:17

  

**Gustavo Bertolino:** tipo,

**Marcelo Rodrigues (Marcelinho):** Exctiv

**Gustavo Bertolino:** vai aparecer o concluído e recusado ali, mas só que aí já abro um,

**Marcelo Rodrigues (Marcelinho):** motivo.

**Gustavo Bertolino:** já já mapeio isso para ser um um quick win, pra gente mudar esse status eh numa evolução

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Gustavo Bertolino:** ali.

**Marcelo Rodrigues (Marcelinho):** Não, que eu fiquei preocupado com a fala da Tati, que tipo para pra galera se acostumar,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** seria ruim se a gente criasse botão,

**Gustavo Bertolino:** então isso isso vai é isso gerar um um uma quebra de

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** expectativa, né? O cara, ele vai ver recusado lá. Ô, mas pera aí,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** eu não recusei,

**Marcelo Rodrigues (Marcelinho):** tá.

**Gustavo Bertolino:** eu pendiei.

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** Mas isso aí, tipo, a gente entendeu que vai seguir

**Marcelo Rodrigues (Marcelinho):** não, tranquilo, né? Que a minha dúvida era mais se o botão tava assim,

**Gustavo Bertolino:** assim.

**Marcelo Rodrigues (Marcelinho):** porque acho que o botão é mais impactante.

  
  

### 00:30:53

  

**Marcelo Rodrigues (Marcelinho):** Se você coloca um botão recusar e depois você cria esse botão penciário, aí a galera fica perdida. Eu acho que é pior do que o texto em cima. O texto a gente só alinha e vai embora. Mas é tranquilo. Acho que um já vai nascer assim com o botão penciar. Então, tô de boa.

**Mateus Alcova:** Boa. Sobre sobre o quick win, eh, rapidinho, Go. A gente tá no monorpo, né? Então, daria pra gente criar algum objeto ali global a nível do repositório que, tipo, se for aquele step, é esse esse nome aqui, sabe? Algo mais global ali.

**Gustavo Bertolino:** M.

**Mateus Alcova:** Isso aí você pode descrever isso na tarefa pro pessoal lá,

**Gustavo Bertolino:** Você

**Mateus Alcova:** porque isso vai ser usado em praticamente todo lugar, né, cara? Tudo é olhado, tudo é apontado pro step, né?

**Gustavo Bertolino:** fala do nome da o nome do step mapear para um nome ali de defa,

**Mateus Alcova:** Isso é amigável.

**Gustavo Bertolino:** né?

**Mateus Alcova:** Como tá no mono é possível ser compartilhável em um só local, entendeu?

  
  

### 00:31:47

  

**Mateus Alcova:** Yeah.

**Gustavo Bertolino:** Uhum. Pode falar, Aurel.

**Aurelio Saraiva:** Ah. Eh, o, não sei, eu abri uns perg aí, tá? Colocando, atualizando o a autenticação do Spring, do, do Spring ali, tá?

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** Eh, para 3.1. Então, se vocês entrar nesse projeto aí, atualizar para 3.1, tá? Em todos os projetos que vocês puderem, tá? Eh, que tiverem mexendo, que não vão gerar. Essa versão, ela traz eh todas as informações de Security Contex, tá? e mais algumas correções ali, eh, diretamente pro DataDadog, tá? Então, não sei se vocês lembram que lá em Personad que permite o audit, né, permite filtrar todas as requests pelo usuário específico, né? Então, a gente colocou isso com padrão no na libção, né? Isso é injetado automaticamente nas aplicações agora, tá? Então, eu abri alguns pack fazendo isso aí, tá?

**Renato Filippelli:** No BF seria alguma diferença? Teria que ser no no

  
  

### 00:32:58

  

**Aurelio Saraiva:** É, esse funciona, é esse funciona para cot, né?

**Renato Filippelli:** CR.

**Aurelio Saraiva:** Pro graphic ter que a gente tem que instrumentar ali manualmente, né? Mas eu acho que dá pra gente automatizar esse processo, tá? Com a biblioteca que a gente tem compartilhada lá do HTP client, tá? que é do Creta. Dá para pensar em alguma forma de fazer com que ele injete na automaticamente também, tá?

**Renato Filippelli:** Boa. Eh, eu queria falar de hub, na verdade. Ah, a gente liberou, mas qual que era a a nossa premissa, né? Eh, eu acho que talvez vale só um recap da gente entender o que que é uma versão estável pro cliente, paraa gente comandar o comunicado e as evoluções dela. Não sei se faz sentido para vocês, porque eu tinha entendido que a gente tinha quebrado uma V1, mas eh fiquei confuso agora de V0, V, V1,

**Mateus Alcova:** É, acho que é o que trouxe essa confusão do do V0 aí,

**Renato Filippelli:** V2,

**Mateus Alcova:** talvez.

**Renan Santos:** É, eu sou do

**Renato Filippelli:** porque eu lembro que no refinamento a gente de fato fechou a hubo a entrada principal da proposta quando

  
  

### 00:34:04

  

**Ronaldo Dias:** Eh

**Renato Filippelli:** volta do login, né? Aí eu fiquei na dúvida se isso vai ser feito, já foi feito ou não. É mais tipo a gente fechar a hubando em hubgável pra gente ir depois evoluindo ela.

**Ronaldo Dias:** Так.

**Mateus Alcova:** É que entrou,

**Ronaldo Dias:** Yeah.

**Mateus Alcova:** tipo, só trazendo mais pontos também, entrou o refresh token, que aí, tipo, como que a gente sabe que é um login, tipo, eh, entendeu? Tipo, o usuário tava eh, a gente perde meio que uma referência assim, sabe? Se bem que dá pra gente saber quando foi feito o refresh token daí, né,

**Ronaldo Dias:** Eu acho que será que

**Mateus Alcova:** Mari? Quando foi acionado, né?

**Ronaldo Dias:** não faz mais sentido? Acho que os fluxos por padrão quando logam joga o usuário no dashboard,

**Gustavo Bertolino:** Угу.

**Ronaldo Dias:** certo?

**Mateus Alcova:** Não, mais pelo refresh token, entendeu, Ronaldo?

**Ronaldo Dias:** Ah,

**Mateus Alcova:** Eh,

**Ronaldo Dias:** tá.

**Mateus Alcova:** eh, depende agora, tipo, eh, se o refresh toque não funcionar e talvez ele vai para lá, sim. Eh, mas isso mudou a ordem das coisas mesmo. Usuário fica na tela mesmo,

  
  

### 00:35:06

  

**Renan Santos:** É,

**Mateus Alcova:** cara.

**Renan Santos:** o que a gente tem é o refresh token, que o usuário quando ele vier paraa aplicação,

**Mateus Alcova:** Tipo

**Renan Santos:** ele tiver autenticado, se a gente conseguir autenticar ele com o refresh token, ele se mantém na aplicação onde ele caiu. Então, se ele cair numa tela de oferta e tiver logado, ele se mantém na tela de oferta. A gente não redireciona em lugar nenhum. Então, o fluxo direitar uma rota, ele continua na rota que ele tá. Ele cair numa rota de oferta, por exemplo, mas ele já selecionou oferta, ele tá logado, ele vai pra próxima própria etapa. O rato hubo pra próxima etapa. Se ele cair no fluxo de sequencial, ele segue no sequencial. Eh, o login não, a princípio a gente não precisa mudar. Ainda acontece ele fazer login. Ele pode cair numa rota nota lá, por exemplo, redirecionamento, não tá autenticado, não tem nada. Esse cenário a gente redireciona pro login com o refer ele voltar pra tela que ele tava. Então ele não vai pelo dashboard lá, tá? Ele vai cair no login, a não ser que ele me deixe no RL que ele quase fica uma cagada ali, mas padrão é ele pro login, login refar de volta, aí ele cai na aplicação de novo.

  
  

### 00:36:10

  

**Renan Santos:** Eh, a hub, a ideia agora pra primeira versão é que minha comunicação o usuário cai na hub. Então, ao invés de eu comunicar para ele a tela do redirecionando, eu comunico para ele a tela da hub. Pessoa cai na hubo de onde ela tava. Ela clicar, caiu na hub. Me outro exemplo, lá caiu na hub, ela já tinha selecionado oferta, mas ainda não deu cinoscopia. Na hubão para ela ir paraa documentoscopia, que é a próxima etapa dela. Se ela clicar, ela vai paraa documentoscopia, pegue sequencial até o final. Aí tinha isso é a primita da da entrada, tá? A entrada da hubia comunicação. Tinha um segundo ponto que daí vai entrar com vistoria agora e sem vistoria não faz sentido, que é a hubo no final do fluxo. Quando o usuário chegar até o final, ao invés de eu mostrar uma tela de load, eu mostrar hub nessa etapa. Aí que entra até o que eu perguntei pro Max, a gente já tinha implementado, então a gente não implementou ainda. Teria que entrar junto com a parte de vistoria ou com a hubo ali que a gente tá tratando, tá? Esse é um cenário em que o usuário pode chegar no final, dando passo atraso.

  
  

### 00:37:12

  

**Renan Santos:** Cenário hoje de autoserviço, sempre que o usuário chega naquela tela, ele tá eh no final ali pico, ele tá ou rodando no camp ou rodando política de contrato lá. Então, automaticamente eu vou conseguir dizer em poucos segundos se ele vai pro contrato ou se ele vai ter rejeitado pela política para um cenário com vistoria ou com renda ou com residência. eh, não é tão automático, não é tão rápido, porque eu dependo de uma questão humana. Então, é por isso que a gente vai ter a hubo no final. combinou com lá de ter a hubes status assim, se for um status de eh, vamos dizer assim, pré-contrato, eu sei que não tem ação humana, eu vou mostrar uma informação na hubo aguarde. Estamos lá as informações. Se for um leader que chegou até ali e eu sei que ele tem uma ação humana dependente ainda, talvez eu não vou mudar o texto da hubo diferente, tá? Essa proposta o o Raul ficou de desenhar, eu acho que ele ainda não trouxe, tá? Eu não lembro de ter visto nas praded, mas pode ser que ele tenha mostrado. Eu esqueci. É uma proposta que ele vai eh vai trazer ali, tá? De quais vão ser as variações da hub para esse cenário final ali, tá?

  
  

### 00:38:25

  

**Renan Santos:** Quando tem quando é só direto contrato, quando tem, enfim, as variações possíveis ali. Aí isso a gente ainda não tem mapeado em tes, eu acho, tá? provavelmente entraria ali com a hub V2 ou agora eh a fim que a gente finalizar vistoria, a gente pode priorizar isso, entender que deveria ter prioridade, tá? Então o cenário que a gente tem de hubo a hub princípio, ela é só uma modificação de UI, a gente vai adequar o time fisc, então muda ali o o timeline ali que a gente tem, muda um pouco e uma alteração de para incluir vistoria, incluir renda e incluir res cardzinhos ali, tá? O escopo da V2 da hub é isso aí. A gente teria uma V3 da hub que seria antico. Daí entra junto com o estudo que o Marin tá fazendo lá. Junto não, desculpa, depende do estudo que o Marin tá fazendo, que é um épico de refluxos. Quando a gente tiver estruturado, a gente consegue liberar ali, tá? Idade também, tá? E eu falei bastante, eu eu vi que vocês mandaram vantagem, não conseguiria tudo, tá? Então, eh, só dando geral. M.

  
  

### 00:39:31

  

**Gustavo Bertolino:** Bom, eu tenho só um último ponto eh sobre a decisão assistida. Ah, desculpa. Esse sobre esse ponto, tá? Tá OK, então, que o Renan falou? Beleza? Eh, aqui, eh, sobre aquela questão do motivo, eh, beleza, vai ficar em branco aqui, não vai ter nada pré-preenchido pelo que a gente alinhou ontem e não vai e e não vai também preencher nada aqui na na parte de notas quando ele faz esse essa aprovação com colocando o motivo aqui e alguma descrição. Só que quando ele coloca uma descrição aqui no na no subrecurso da LAP, vai ficar salvo o motivo e vai ficar salvo o que ele colocou de observação concatenado. Vocês enxergam algum problema ficar dessa forma, caso o analista coloque também um motivo, um comentário junto com o o motivo aqui que eles que ele salvar.

**Renato Filippelli:** Acho que são duas coisas campos separados. O motivo ele vai virar um ID de de motivo,

**Gustavo Bertolino:** Tá,

**Renato Filippelli:** ele não vai ser mais um texto.

**Gustavo Bertolino:** então acho.

**Renato Filippelli:** Aí o de baixo é a observação da análise que ele tá fazendo.

**Gustavo Bertolino:** Tá.

  
  

### 00:40:40

  

**Gustavo Bertolino:** Então é bom o front, eu vou ver uma forma do front separar isso, tá? Porque ele tá salvando, ele tá concatenando tudo e salvando lá no no análise dessa forma.

**Renan Santos:** Mas tem dois campos lá já separados. Tem um campo para motivo e um campo para comentário já na na

**Gustavo Bertolino:** Não, ô Renan,

**Renan Santos:** live.

**Gustavo Bertolino:** no nesse momento ele tá salvando tudo em observations, porém o análisis ele tem outros campos aqui que a gente pode eh pode explorar aqui para salvar nesses outros campos. Aí é isso tudo,

**Renato Filippelli:** é essa ação do modal é justamente nesse grupo aí,

**Gustavo Bertolino:** tá?

**Renato Filippelli:** tá, que você tá

**Gustavo Bertolino:** É, ele ele salva algumas coisas aqui, sim. Tipo, por exemplo,

**Renato Filippelli:** mostrando.

**Gustavo Bertolino:** em context o no resumo de history aqui, só que aqui eu tenho que ver se ele tá salvando alguma coisa de fato lá, tá? Ô, ô, Renato, mas tá falando que aqui poderia ser um um

**Ronaldo Dias:** É porque ele tem um group reasons ali.

**Gustavo Bertolino:** lugar

**Ronaldo Dias:** Será que não seria mais nesse que entraria o

**Gustavo Bertolino:** pode ser.

**Renato Filippelli:** É, ele vai virar o ID da,

  
  

### 00:41:33

  

**Ronaldo Dias:** motivo?

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** a ideia é isso aí, virar o ID da tal. Difícil lembrar o nome e trazer no nosso domínio assim o motivo da o motivo o edit do motivo que a gente tá

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** criando

**Gustavo Bertolino:** Mas você tá propondo já de colocar o motivo aqui dentro desse desse análisis group. Então é isso.

**Renato Filippelli:** é grupo rison.

**Gustavo Bertolino:** Ah, tá.

**Renato Filippelli:** Ele seria o ID do motivo do recurso que a gente tá criando a parte.

**Gustavo Bertolino:** Hum.

**Renan Santos:** É, tá, tá olhando aqui, tá um pouco confuso mesmo, tá? Eh, eu, eu diria pra gente desenhar o que que deveria ter o campo,

**Gustavo Bertolino:** Eh,

**Renan Santos:** tá? Não explorar o campo porque tem um rid, por exemplo,

**Gustavo Bertolino:** Ja.

**Renan Santos:** um arrei. Faz sentido ser um arrei esse motivo. Motivo é um só por tarefa, a princípio. Eh, pode ter mais de um motivo no futuro. Vale deixar claro assim, tipo,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** o que que cada campo é em relação à informação que a gente quer que tem ali, tá?

  
  

### 00:42:26

  

**Renan Santos:** Yeah.

**Aurelio Saraiva:** É, eu acho que só só um ponto aqui, tá? Eh, essa estrutura aqui é usada por autofinim também, tá? Então assim, eh eh isso já tem um outro nível de complexidade, então assim, não dá paraa gente se alterar essa essa estrutura. Então a gente redou algumas coisas de da estrutura de alto fim, tá? Então por isso que tem tem esse arreio aí com essas informações, tá? E aí a gente vai precisar a ajustar pra gente não gerar uma quebra de contrato tão grande aqui no processo, tá?

**Renato Filippelli:** Autofim tá usando essa análise da Lap.

**Aurelio Saraiva:** Sim, eles criaram. Sim,

**Renato Filippelli:** Para mim era coisa

**Aurelio Saraiva:** a gente só tá Não, não, não. A gente é a gente que usa.

**Marcelo Rodrigues (Marcelinho):** É

**Renato Filippelli:** nova.

**Aurelio Saraiva:** É, na verdade, eh, eles usam, eles que criaram isso aqui, na verdade, porque eles usam toda a etapa de formalização deles. É, usando usa essa análise assim para fazer a o resultado, tá? Eh,

**Ronaldo Dias:** Bem,

**Aurelio Saraiva:** isso foi feito durante o processo de migração do seu esforce pro portal de operações.

  
  

### 00:43:28

  

**Marcelo Rodrigues (Marcelinho):** Mas é análises V0,

**Ronaldo Dias:** mas lá não tá usando a lap V0.

**Marcelo Rodrigues (Marcelinho):** né? É,

**Aurelio Saraiva:** Oi.

**Marcelo Rodrigues (Marcelinho):** então é V z0.

**Ronaldo Dias:** Lá não tá usando a lap V0.

**Aurelio Saraiva:** Sim, mas o recurso é o mesmo para V0 e para V1,

**Ronaldo Dias:** Ah, tá. Então,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** beleza.

**Aurelio Saraiva:** tá? É uma tabela,

**Marcelo Rodrigues (Marcelinho):** A gente só incorporando.

**Aurelio Saraiva:** é uma tabela à parte, né? Assim como notes, né? Notes quem criou foi eles também,

**Marcelo Rodrigues (Marcelinho):** 991.

**Aurelio Saraiva:** tá? Só para avisar assim, quem criou notes foi eles também. Ele tá usando notes e ele é um recurso compartilhado também, tá? E se eu não me engano, eh, tem mais alguma coisa ali que a gente colocou como compartilhar? Ah, débitos. Débitos agora também compartilhado, tá?

**Renan Santos:** Acho que é importante pra gente ter o cuidado aí, tá?

  
  

### 00:44:04

  

**Renan Santos:** Então, eh, em como a gente vai usar e não modificar realmente campos. Talvez criar um campo novo mais específico, pro que a gente vai precisar aqui,

**Gustavo Bertolino:** M.

**Renan Santos:** seja mais interessante do que, eh, modificar. Mas assim, eh, se o reason deles ali, a partir o reason do exemplo que você pegou, tá lá, documental, document, tem, não é, não é um comentário, tem cara de ter um selecionado, né? Só que ao invés de colocar um enumu, eles colocaram o texto que aquele enum referencia. Eh, tendo assim, a gente poderia reaproveitar mesmo,

**Aurelio Saraiva:** О.

**Renan Santos:** mas acho que vale o o alinhamento, né,

**Renato Filippelli:** อ

**Renan Santos:** para não estragar lá o que eles o que eles fazem, para não modificar o que eles fazem.

**Aurelio Saraiva:** É o item type ali, na verdade, né? É o é assim, pode ser document, pode ser uma ID, uma política que foi rejeitada, assim, são aqueles itens lá que aparece, né? Todos os itens que aparecem lá. É que hoje a gente só tem um, tá? Então a gente pode ignorar análise de itens aí, tá?

  
  

### 00:44:58

  

**Aurelio Saraiva:** Eh, e simplesmente virzio, tá? A gente só tá preocupado com o resultado final, né?

**Gustavo Bertolino:** É porque assim, só para deixar claro, lá no backoffice ele tá salvando só essa estrutura aqui de context result,

**Aurelio Saraiva:** Eh,

**Gustavo Bertolino:** context observations assign, mas ele não salva nada aqui nesse análises grupos é que eu eu bati aqui na eu forcei

**Renato Filippelli:** Так.

**Gustavo Bertolino:** aqui o o end point de criar tarefa e esses esses esse análise group foi junto, mas lá no backoffice quando eu faço aprovar rejeitar ele não salva nada aqui, não salva nada aqui em análises group, tá? Só para deixar deixar claro.

**Renan Santos:** Mas ali embaixo, ali embaixo, esse history,

**Gustavo Bertolino:** Isso aí ele salva aí ele salva isso aí.

**Renan Santos:** ele não é ação quea para aprovar registrar.

**Aurelio Saraiva:** Isso é

**Gustavo Bertolino:** Isso ele tá salvando. Isso aqui ele o o backoffice que que

**Aurelio Saraiva:** automático,

**Renan Santos:** Então, para mim o escopo tá aí, cara.

**Gustavo Bertolino:** salvou.

**Renan Santos:** Você marcou pend, você marcou rejected, por exemplo. Talvez daí que deveria tá o motivo do rejeição, alguma coisa do tipo,

  
  

### 00:45:51

  

**Aurelio Saraiva:** não é?

**Renan Santos:** sabe?

**Aurelio Saraiva:** Isso aí. Isso aí é automático, tá, Renan? Isso aí não tem opção de editar na na processo.

**Renan Santos:** Ah, tá.

**Aurelio Saraiva:** Isso aí ele ele gera automaticamente toda vez que altera o status ali para saber a ordem que foi executada e o tempo que levou de uma etapa para outra,

**Marcelo Rodrigues (Marcelinho):** É tipo audit,

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** É tipo audit ali,

**Renan Santos:** Вот

**Aurelio Saraiva:** né? Só que ele é um histórico de de step, né? Qual é a ordem que foi seguida, né? Mas assim,

**Gustavo Bertolino:** Hum.

**Aurelio Saraiva:** o o onde que deveria tá o resultado é análise e grupo, tá gente?

**Gustavo Bertolino:** Hum. Então você tá tá discordando do Renan,

**Aurelio Saraiva:** Tá?

**Gustavo Bertolino:** não vai criar um campo novo, vai aproveitar o que tá aqui,

**Renato Filippelli:** Na verdade é complemento,

**Aurelio Saraiva:** Isso é em análise group,

**Gustavo Bertolino:** certo?

**Aurelio Saraiva:** o que a gente não vai usar é análise itens, tá?

**Renato Filippelli:** né?

  
  

### 00:46:29

  

**Aurelio Saraiva:** Então análise item pode ser nulo, mas o análise grouper é o que a gente tem,

**Gustavo Bertolino:** Hum.

**Aurelio Saraiva:** eh, digamos assim, é o resultado da da tarefa como um todo, tá? Ali que a gente vai colocar outras informações eh que a gente que precisar ali, como por exemplo, motivo, coisas assim, tá ali, tá? Eh, aí a gente tem o outro nível que é escopo principal, né? é que é que assim ele foi desenhado, tá gente, para ter vários grupos de validação com vários itens, né? Então assim, ele tá extremamente dinâmico para suportar múltiplas estruturas, tá? Porque lá em Altofim a gente mostra, por exemplo, um formulário gigante, né, com vários campos do de person, por exemplo, né, e a pessoa vai validando a nome tá OK, CPF, tá OK, endereço tá OK, né? Ele vai validando um a um, né? Então por isso que tem essas estruturas aí, tá? Eh, não significa que a gente não possa incrementar alguma coisa aqui, tá? Mas eu não fugiria muito da do da estrutura,

**Renato Filippelli:** Boa.

  
  

### 00:47:29

  

**Renato Filippelli:** Desculpa pular o Marcelinho,

**Aurelio Saraiva:** tá?

**Renato Filippelli:** mas aí o o a Risum é de fato o texto puro, né? a nossa ideia de trazer um subrecurso de motivos, a gente poderia ter um ID nesse caso.

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** Faz sentido

**Aurelio Saraiva:** poderia poderia ter uma ideia ali que dentro de análise group, né?

**Renato Filippelli:** isso?

**Aurelio Saraiva:** tá com ID referenciando alguma coisa interna da do de long que é o ID de motivo, né?

**Gustavo Bertolino:** é que seria a listagem de motivos lá,

**Renato Filippelli:** Isso que seria o motivo que foi selecionado no

**Gustavo Bertolino:** né?

**Aurelio Saraiva:** Isso

**Renato Filippelli:** caso.

**Gustavo Bertolino:** É.

**Aurelio Saraiva:** sim.

**Marcelo Rodrigues (Marcelinho):** Eh, eu fiquei em dúvida só essa questão do motivo. É um motivo só é uma lista. Eu tinha entendido que por necessidade lá eu posso ter mais de um motivo. Apesar de eu est analisando isso daí,

**Renan Santos:** Ora

**Marcelo Rodrigues (Marcelinho):** eu posso ter mais de um motivo para esse item aí de

**Gustavo Bertolino:** Um motivo é um só,

**Marcelo Rodrigues (Marcelinho):** análise.

**Gustavo Bertolino:** pelo que eu entendi aqui,

  
  

### 00:48:18

  

**Renato Filippelli:** por enquanto.

**Gustavo Bertolino:** ó. É uma lista e você escolhe um motivo.

**Marcelo Rodrigues (Marcelinho):** Então, por enquanto,

**Aurelio Saraiva:** É,

**Marcelo Rodrigues (Marcelinho):** por enquanto,

**Aurelio Saraiva:** eu deixaria,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** eu deixaria uma lista, tá gente? Eu deixaria uma lista,

**Marcelo Rodrigues (Marcelinho):** É. Yeah.

**Aurelio Saraiva:** tá? E não fixaria ali, por exemplo, eu tenho o Rison ali, né? Que suporta vários textinhos ali, tá? Eu trabalhei com alguma coisa, com uma lista, tá? E referenciando o ID. Eh, porque essa estrutura ela foi feita já pelo time de formalização que tá numa estrutura bem mais complexa aqui, AutoCet, tá? Então pode ser que evolua às vezes e aí a gente tá engessado, tá?

**Renan Santos:** Boa. Eu ia sugerir, Gustavo, eh não sei se é você que tá com essa teste, até a tua, né, que é de gravar, não lembro se é tua do ou do Renato ali, mas primeira coisa, cara, entender como é que Autofim tá usando eh esses campos.

  
  

### 00:49:06

  

**Renan Santos:** Acho que vai deixar mais claro para vocês aí o que de cada campo significa, o que faz sentido ter em cada um ou não e o que que dá para modificar, tá? Porque, por exemplo, se for um grupo de motivos de fato, a gente precisa, ao invés de ter um grupo de string, vai ter que ser um grupo de objeto, porque para cada motivo eu posso ter um comentário diferente. Então, preciso de um um grupinho ali de motivo mais comentário,

**Gustavo Bertolino:** Угуm.

**Renan Santos:** sabe? Então não dá para criar um campo à parte, por exemplo. Então isso é legal entender como é que eles estão usando lá primeiro para ver para para entender a estrutura atual e enfim saber como complementar pro nosso uso. Daí acho que vai ficar mais fácil do que a gente tentar dudir

**Gustavo Bertolino:** Boa. É,

**Renan Santos:** aqui.

**Gustavo Bertolino:** eu vou separar dessa atuação que eu tô fazendo atualmente da de criar a tela ali com os modais, tá? Então vou separar esse estudo para ficar bem bem separado mesmo, tá?

**Aurelio Saraiva:** Tá,

**Gustavo Bertolino:** essa

**Aurelio Saraiva:** eu mandei aí,

**Renan Santos:** Boa.

**Aurelio Saraiva:** tá? Vamos falar com o Vinícius aí,

  
  

### 00:49:56

  

**Renan Santos:** E aí eu boa aí eu aí eu falei que eu não sei se é

**Aurelio Saraiva:** tá no

**Gustavo Bertolino:** questão.

**Aurelio Saraiva:** chat.

**Renan Santos:** você ou Renato, cara, porque a tua técnica ali do fronte ela só tem que passar por motivo.

**Gustavo Bertolino:** Isso. Isso

**Renan Santos:** Deveria aí a LAP tem que tem que ter lá,

**Gustavo Bertolino:** aí.

**Renan Santos:** tipo, o end point da Láp que vai receber, que tem que ser adaptado e tudo mais. Então não cria, é você que adapta aí na tua

**Renato Filippelli:** É, eu acho Eu acho que é uma

**Gustavo Bertolino:** É uma outra mesmo, porque assim,

**Renato Filippelli:** outra.

**Gustavo Bertolino:** eu vou fazer minha tarefa e ela vai salvar se o modal ali escolhendo motivo,

**Renan Santos:** técn

**Gustavo Bertolino:** vai salvar em observations por enquanto. Aí quando a gente evoluir essa questão ali do do Reason e do análise group aqui, aí beleza, aí a gente ajusta numa outra tarefa.

**Renan Santos:** Não dá paraa gente, acho que não dá para lançar desse jeito com opção e depois modificar.

**Gustavo Bertolino:** É isso.

**Renan Santos:** O ideal é já, tipo, termina doar, aí já coloca na sequência porque eh eh para mim é blocker pra gente lantar, tá?

  
  

### 00:50:55

  

**Renan Santos:** ter a estrutura correta ali, porque depois vai ter uma tela para trazer isso também que o pessoal vai querer. Então, ideal é já ter certinho o contratinho ali de onde vai buscar a

**Marcelo Rodrigues (Marcelinho):** É um bom ponto, né?

**Renan Santos:** informação.

**Marcelo Rodrigues (Marcelinho):** Para teste aqui nosso não impacta, mas acho que na hora de roloutar mesmo, de ativar em PR, vai ficar

**Gustavo Bertolino:** É, eu posso até subir em prod de esses modais e tal,

**Marcelo Rodrigues (Marcelinho):** difícil.

**Gustavo Bertolino:** mas não vai não. Não vai, não deve, não pode ativar enquanto a gente não resolver isso. Entendo

**Renan Santos:** É

**Marcelo Rodrigues (Marcelinho):** Exato. Uhum.

**Gustavo Bertolino:** isso.

**Marcelo Rodrigues (Marcelinho):** M.

**Aurelio Saraiva:** Não,

**Renan Santos:** isso.

**Aurelio Saraiva:** mas eh isso tu bloquearia tu PR, então tô falando PR,

**Gustavo Bertolino:** Como que

**Aurelio Saraiva:** isso bloquearia só PR,

**Renan Santos:** Não tem aí

**Gustavo Bertolino:** é?

**Aurelio Saraiva:** né?

**Renato Filippelli:** Não é evolução agora. Não bloirei

**Renan Santos:** não.

**Aurelio Saraiva:** Não, não.

**Marcelo Rodrigues (Marcelinho):** Bloquei a entrega final só.

  
  

### 00:51:35

  

**Aurelio Saraiva:** Minha dúvida é se percar em produção,

**Marcelo Rodrigues (Marcelinho):** Amen.

**Aurelio Saraiva:** sabe? Porque assim, eh, daria para mergear. Não sei se tá,

**Renato Filippelli:** no

**Aurelio Saraiva:** se a gente vai segurar o merge, tá?

**Ronaldo Dias:** Ah,

**Aurelio Saraiva:** Ou se a gente vai

**Ronaldo Dias:** eu não v

**Renan Santos:** O pode subir,

**Aurelio Saraiva:** esperar.

**Renan Santos:** velho. Não tem problema.

**Ronaldo Dias:** subir.

**Renan Santos:** Eu não tá em uso

**Ronaldo Dias:** É, não tem ninguém caindo nesse fluxo de decisão assistida.

**Renan Santos:** ainda.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Então,

**Aurelio Saraiva:** Ah, não, beleza.

**Ronaldo Dias:** por enquanto,

**Aurelio Saraiva:** Era isso assim que eu fiquei na dúvida se a gente ia segurar o Merge até tá tudo OK. Tá.

**Gustavo Bertolino:** Não,

**Ronaldo Dias:** não,

**Aurelio Saraiva:** Não.

**Ronaldo Dias:** não.

**Marcelo Rodrigues (Marcelinho):** é,

**Gustavo Bertolino:** não

**Renan Santos:** Não podear volante.

**Marcelo Rodrigues (Marcelinho):** a gente tá segurando na flag do orquestrador.

**Aurelio Saraiva:** Beleza.

**Marcelo Rodrigues (Marcelinho):** tem uma flag no orquestrador que tá impedindo a criação desse recurso de backofice.

  
  

### 00:52:06

  

**Gustavo Bertolino:** É, eles segurando lá,

**Aurelio Saraiva:** Tá bom.

**Gustavo Bertolino:** não vai chegar nenhuma tarefa eh aqui para pro backoffice, o Aurélio.

**Aurelio Saraiva:** Tá

**Gustavo Bertolino:** Então essa esse é o esse é o casamento das coisas,

**Aurelio Saraiva:** bom.

**Gustavo Bertolino:** tá? Vai a gente vai fazer o merging prod, mas isso aqui não vai ser ativado ainda pros analistas.

**Marcelo Rodrigues (Marcelinho):** Mas a gente consegue testar criando um step manualmente, né, de BC.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Bertolino:** aí vai chegar mais tarefas aqui.

**Renan Santos:** Boa. Eu acho que não sei se já fecharam já. Eu vou, eu tô, eu tô parado na frente da farmácia, tá esperando a gente terminar, mas eu só ia pedir pro K do tô com quero quero entender melhor o fluxo lá que você comentou do desse HTML e tudo mais, tá? Eh, aí agora não vou conseguir falar com você agora de manhã, mas se conseguir puxar um horário à tarde eh pra gente falar disso, pode incluir o o Mateus também, que o Mateus comentou ali, né, que ele podia ajudar, só pra gente entender o o escopo, tá? Porque eu tô com o o Lucas, ele tá apoiando aqui ainda, mas ele tá com um monte de contexto adicional lá.

  
  

### 00:53:10

  

**Renan Santos:** Aí eu quero ver, entender o primeiro problema da ver com ele pra gente assumir a comunicação com a com a autovist no lugar dele, tá? a gente ver se a gente consegue perjudar lá com eles alguma alteração. Pedir para mim, o ideal, enfim, o ideal era vir num formato já decente assim, sabe? A gente tentar pedir para autovist já gerar no formato depende do que a gente ficar tentando transformar HTML em informação útil aqui para arquivo. E mas eu queria entender primeiro o escopo para pra gente discutir isso. Então aí pode ser à tarde, qualquer horário que tiver livre na minha agenda ali pode puxar, né? Aliás, dentro, desculpa, pode ser que não tem horário livro na minha agenda,

**Thiago Kido:** Fechou.

**Renan Santos:** mas pode jogar lá que eu ajudo.

**Thiago Kido:** Beleza,

**Renan Santos:** Boa,

**Thiago Kido:** combinado.

**Renan Santos:** valeu.

**Gustavo Bertolino:** Valeu,

**Aurelio Saraiva:** Olha,

**Renan Santos:** Aí eu vou ter que eu vou sair.

**Gustavo Bertolino:** pessoal.

**Renan Santos:** Boa. Fechamos.

**Thiago Kido:** Valeu,

**Mateus Alcova:** Isso aí.

**Thiago Kido:** gente.

**Gustavo Bertolino:** Bom trabalho.

**Aurelio Saraiva:** gente.

**Mateus Alcova:** Valeu, galera. Bom trabalho.

  
  

### A transcrição foi encerrada após 00:54:06

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
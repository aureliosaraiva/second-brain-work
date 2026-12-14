# **ð Observações**  

 jul. 15, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> <daniel.bastos@kanastra.com.br> [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjA3MTVUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?usp=drive_web&tab=t.tq63vzsd9i3c) 

  
  

### **Resumo**

Reunião de alinhamento técnico para integração de API e validação operacional de conciliação de dados financeiros.  
  
**Integração via API**  
Definiu-se a migração do processamento de arquivos para payloads de API. Identificou-se a necessidade de mapear fluxos prévios para evitar gargalos técnicos.  
  
**Status Conciliação CERC**  
Ferramenta de conciliação está pronta aguardando validação de dados de exemplo. Decisão: Apenas contratos conciliados podem seguir para processamento de cessão de ativos.  
  
**Melhorias no Fluxo**  
Implementação de novas rotinas diárias de verificação de conciliação evitará processamento de contratos inelegíveis. API permitirá invalidação seletiva de títulos dentro dos lotes.

  
  

### **Próximas etapas**

  - \[Rafael Macedo\] Enviar planilha exemplo: Encaminhar o arquivo de exemplo para Thiago Caetano. O objetivo e viabilizar a inclusão no processo de conciliação.
  - \[Thiago Caetano\] Apresentar status conciliação: Demonstrar para Rafael Macedo o progresso do desenvolvimento da funcionalidade de conciliação. Validar os resultados com dados atuais.
  - \[Ana Lucia\] Analisar integracao interface de programacao de aplicacoes: Identificar passos e impedimentos anteriores a migracao para interface de programacao de aplicacoes. Realizar estudo interno para suportar processos de cessao.
  - \[Ana Lucia\] Compartilhar material de Aurelio: Disseminar documentos recebidos para a equipe designada. Integrar novos membros ao contexto das iniciativas de tecnologia.

  
  

### **Detalhes**

  - **Apresentações e Alinhamento das Equipes**: Fabio Margulies apresentou Elisa Basbaum De Souza Vieira, que atua como gerente de projetos responsável pela estrutura de fundos, conciliação e sessões. Daniel Bastos introduziu Adriano Birnfeld, responsável pela parte de tecnologia de sua equipe ([00:02:17](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.7xhkyndr3lcf)). Ana Lucia, líder de engenharia da Creditas, participou da reunião e detalhou seu escopo de atuação, que abrange benefícios, bancarização e pós-originação, enquanto Aurélio não pôde comparecer devido a um conflito de agenda ([00:03:29](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.hsxnyobgqknm)).
  - **Estratégia de Integração e Migração para API**: O grupo definiu que as reuniões semanais serão utilizadas para coordenar a iniciativa de integração, focando na migração do processamento baseado em arquivos para payloads de API ([00:04:49](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.o76rrcd4ln2o)). Fabio Margulies enfatizou a necessidade de identificar os passos prévios à conexão para resolver gargalos internos, enquanto Ana Lucia comprometeu-se a analisar os materiais compartilhados por Aurélio e alinhar internamente a ordem das iniciativas necessárias antes da integração técnica ([00:05:56](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.8e8zjs4pr9dw)).
  - **Painel de Conciliação CERC**: Rafael Macedo e Thiago Caetano discutiram o status de um novo painel projetado para visualizar a conciliação de dados na CERC ([00:08:15](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.gr6dm3r3tnqr)). Thiago Caetano confirmou que a ferramenta está pronta para uso e aguarda o envio de uma planilha de exemplo da equipe para avaliar a necessidade de ajustes nos dados exibidos ([00:09:36](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.nan87tox549v)). Foi estabelecido que o consumo dessa informação é um pré-requisito crítico para a cessão de ativos, uma vez que apenas contratos conciliados devem ser processados ([00:08:15](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.gr6dm3r3tnqr)).
  - **Validação de Contratos e Fluxo Operacional**: Fabio Margulies e Daniel Bastos discutiram a importância de realizar checagens de status—como identificar pagamentos, renegociações ou reconciliações em curso—antes de executar sessões ou renegociações ([00:10:42](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.4mirzkak922f)). Foi esclarecido que a integração via API permitirá a invalidação de títulos específicos dentro de um lote, proporcionando maior controle sobre o fluxo de envio e evitando o processamento de contratos inelegíveis ([00:11:48](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.lki3op5lo10h)).
  - **Processo de Renegociação e Melhorias de Processo**: Thiago Caetano observou que o processo atual de renegociação carece de pré-validações, resultando em erros recorrentes por falta de verificação do status do contrato ou da parcela nos fundos ([00:15:04](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.11qeavm20f07)). Os participantes concordaram que é necessária uma nova rotina diária de verificação de conciliação em todas as estruturas (incluindo Tempus 2 e Tempus 4) para garantir a integridade dos dados ([00:17:19](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.i7e9po5gabtw)). Ana Lucia liderará um esforço interno durante a semana para sintetizar o trabalho realizado por Aurélio e preparar um plano mais concreto para apresentar na reunião da semana seguinte ([00:13:54](https://docs.google.com/document/d/1rAJ9OLvsPGTF1YJWf392hxJitJVtyci0aXlPOINopT0/edit?ouid=108913238464406425154#heading=h.sw6kethsnigv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kDjOSQvAfaOIsiGM2ngyDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 15, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:34**

  

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Rafael Macedo:** Bom dia.

**Elisa Basbaum De Souza Vieira:** botar

**Rafael Macedo:** Bem, tudo em paz também.

**Fabio Margulies:** Bom dia, pessoal.

**Elisa Basbaum De Souza Vieira:** bem

**Rafael Macedo:** Bom dia.

**Fabio Margulies:** Beleza,

**Rafael Macedo:** Tudo certo com você?

**Fabio Margulies:** tudo certo? Hoje já já aviso que às 4 da tarde eu paro.

**Elisa Basbaum De Souza Vieira:** às 4 tard.

**Rafael Macedo:** Tem o

**Fabio Margulies:** Eu sou argentino, lembrem

**Rafael Macedo:** jogo.

**Elisa Basbaum De Souza Vieira:** Ah\! Ah\!

**Fabio Margulies:** disso.

**Elisa Basbaum De Souza Vieira:** Eu parei de ver Copa depois que a gente saiu.

**Rafael Macedo:** Como assim?

**Elisa Basbaum De Souza Vieira:** Ah, porque triste, eu não quero mais.

**Fabio Margulies:** Não, meus pais são argentinos, minha família inteira da Argentina.

**Maíra Pincerato:** Bom dia.

**Fabio Margulies:** Bom dia,

**Elisa Basbaum De Souza Vieira:** Ah.

**Rafael Macedo:** Bom dia.

**Maíra Pincerato:** Tudo bem?

**Rafael Macedo:** Bem,

**Fabio Margulies:** Ja.

**Maíra Pincerato:** Tudo bem.

**Rafael Macedo:** você

**Fabio Margulies:** Tem que esperar o Aurélio. Bom dia.

**Daniel Bastos:** Fala pessoal, tudo

**Fabio Margulies:** O Aurélio

  
  

### **00:02:17**

  

**Daniel Bastos:** bem?

**Fabio Margulies:** declinou,

**Elisa Basbaum De Souza Vieira:** É, a falou que talvez fosse entrar tentar

**Fabio Margulies:** não é?

**Daniel Bastos:** Eu

**Fabio Margulies:** Muita festa na Espanha. Deve ser isso.

**Daniel Bastos:** não entendi. Ele entra.

**Fabio Margulies:** Eu acho que o Aurélio não vai entrar, mas putem importante. Mas Anal, Anal de engenharia, deve entrar. A Elisa falou. Deixa eu apresentar a Elisa.

**Thiago Caetano:** Yeah.

**Fabio Margulies:** Vocês conhecem?

**Daniel Bastos:** Não conhecia.

**Fabio Margulies:** A Elisa é nossa PM aqui que que olha para toda a nossa estrutura de de fund,

**Daniel Bastos:** Elisa

**Fabio Margulies:** vamos dizer assim. Tem mais coisa que ela olha, mas mas é o pedacinho aqui que nos diz respeita. Toda a parte de conciliação, sessão, é tudo com ela, ela é PN que

**Daniel Bastos:** boa. Prazer, Elisa. Do nosso lado,

**Fabio Margulies:** cuida,

**Elisa Basbaum De Souza Vieira:** M.

**Daniel Bastos:** o Adriano tá entrando também, tá? Que é quem olha para isso aqui do nosso lado da parte de tecnologia. Ele tinha falou que ia atrasar uns 5co minutinhos aí,

  
  

### **00:03:29**

  

**Fabio Margulies:** tá?

**Daniel Bastos:** só falar

**Fabio Margulies:** Deixa eu só ver se a Só vou ver se a Nalu vai entrar.

**Daniel Bastos:** nele.

**Fabio Margulies:** Deixa eu perguntar para ela aqui.

**Adriano Birnfeld:** Bom dia, pessoal. Desculpa

**Elisa Basbaum De Souza Vieira:** Bom dia, Ja.

**Adriano Birnfeld:** atras

**Fabio Margulies:** Mandei mensagem só um minutinho aqui para ver se ela me responde. Aí, oi Nalu, tudo bem? Te mandei mensagem.

**Ana Lucia:** Bom dia. Prazer, pessoal.

**Fabio Margulies:** Você conhece?

**Daniel Bastos:** Bom dia.

**Rafael Macedo:** Ja.

**Fabio Margulies:** Você conhece Anal?

**Daniel Bastos:** Não conhecer também.

**Ana Lucia:** Ainda não. Prazer.

**Fabio Margulies:** Mas, mas é a red de engenharia aqui da Creditas,

**Ana Lucia:** Tudo bom?

**Fabio Margulies:** ela olha para 1 milhão de coisas aqui dentro. Já nem sei mais o que você olha na

**Ana Lucia:** Eh,

**Fabio Margulies:** lua.

**Ana Lucia:** às vezes até eu esque bastante coisa benefícios e bastante coisa de bancarização e pós-originação, né?

**Fabio Margulies:** Tá. Então o Aurélio não não sei ele declina aqui, não sei ele não vai poder participar.

  
  

### **00:04:49**

  

**Ana Lucia:** Ele me mandou mensagem falando que tava com conflito de agenda, tá?

**Fabio Margulies:** Ah, tá bom. Mas beleza. Mas acho que a gente pode começar o o essa semana a gente teve até um papo aqui interno para se alinhar inclusive nas iniciativas eh todas que a gente precisa tocar. Então, a gente juntou algumas outras frentes que a gente tem olhado com aquilo que o Aurélio tinha começado a conversar a olhar e conversar com vocês, né? Então eu acho que aqui é acho que é pra gente começar a entender quais são esses próximos passos mais relacionados mesmo à parte de tecnologia, as evoluções daquilo que a gente eh eh tá fazendo ou tem que fazer e tirar até acho que dúvidas, né, a respeito daquilo que a gente precisa construir aqui dentro. Eu não sei, Dani, o que que vocês chegaram, começaram a olhar, a evoluir, porque do nosso lado estaria aqui a parte mais de integração, né, eh, de aprend essa parte de conciliação, seja de pagamentos, renegociações e das sessões.

**Daniel Bastos:** Certo. Não, acho que era isso.

**Fabio Margulies:** Isso.

**Daniel Bastos:** Aurélio, el a gente até compartilhado os as os books de API com Auréliia.

  
  

### **00:05:56**

  

**Daniel Bastos:** Eu não sei se ele rodou com todos. É. Eh, eu acho que a gente pode usar essas agendas aqui, Fábio, as quartas, para coordenar isso, tá? Eventualmente, eh, dúvidas que surjam, eh, coisas nesse sentido sobre a integração, comentar eh testes de formacrona, acho que a gente pode usar aqui. Do nosso lado tem desenvolvimento sendo feitos também, mas dentro desse ambiente onde vocês estão se integrando, tá? Então eu assim,

**Adriano Birnfeld:** Bom dia.

**Daniel Bastos:** não sei se se faz tanto sentido a gente comentar disso aqui agora. Eu acho que de um primeiro momento, acho que o nosso primeiro movimento tem que ser de fato a integração aí junto com vocês. Eu focaria nisso

**Adriano Birnfeld:** Eh,

**Daniel Bastos:** agora.

**Fabio Margulies:** já de eliminação de arquivo, você diz já passar

**Daniel Bastos:** Exatamente.

**Fabio Margulies:** para tá

**Daniel Bastos:** Tudo para payloads de API.

**Fabio Margulies:** então aí não sei na luiza, acho que o esforço que a gente teria que ver aqui é como que a gente consegue, acho que o Aurélio já tava olhando, mas quais são as dificuldades que a gente teria, o que que a gente tem que talvez resolver antes, né? Porque não é só conectar via PI,

  
  

### **00:07:00**

  

**Ana Lucia:** É,

**Fabio Margulies:** talvez tem algumas coisas que a gente tem que fazer do nosso lado.

**Ana Lucia:** eh, o Aurélio tá compartilhando algumas coisas comigo.

**Fabio Margulies:** Ja.

**Ana Lucia:** Ele até mandou um material hoje cedo. Do nosso lado aqui, a gente tem que aprofundar com ele essas discussões que já rolaram e etc. Pra gente conectando junto com a Elisa. nas ações ali que o time vai tocar e e a ordem, porque é esse ponto que você trouxe, Margunes, eu sei que aqui a gente tá bastante focado em migrar a plataforma, né, que que a gente usa de vocês, sair de arquivo para ir para PI. Mas acho que a gente tem um aqui para aprofundar, eh, quais são os passos anteriores e se tem esses passos anteriores que a gente precisa fazer, mas aí é uma análise que a gente vai precisar de uns diazinhos para para conseguir concluir.

**Daniel Bastos:** Tá bom. E faz sentido a gente manter nessas semanais, porque eu acho que vale a gente ir fazendo checkpoints de avanço, até porque eu e o Fábio a gente reporta semanal, né, ali pra Érica e mensal pro Sérgio. Eu acho que é bom a gente fazendo st points, a gente vai se

**Ana Lucia:** Sim. Eh, inclusive assim,

**Daniel Bastos:** alinhando.

  
  

### **00:08:15**

  

**Ana Lucia:** o Aurel tá me passando alguns materiais, mas se tiver alguma coisa que vocês acham importante compartilhar também, eh, a gente poderia aproveitar aqui alguma questão de visão de roadmap, se a gente já tiver do lado de vocês, não sei. M. Yeah.

**Daniel Bastos:** Ô Didico, aqui eu entendo que é só book de API, né? Tem alguma outra

**Adriano Birnfeld:** A princípio não tá

**Daniel Bastos:** coisa?

**Fabio Margulies:** Tá. O que o que eu ia ia perguntar e aí, Rafa, ajuda a gente? Eh,

**Daniel Bastos:** Ja.

**Fabio Margulies:** eu sei que vocês estão ali prestes a entregar uma visão do que que tá conciliado na SEC, né? Então, acho que é é um dash que vocês estavam fazendo. a gente acho que até consegue consumir relatório de lá. Eh, e aí o quão importante a gente consumir essa informação antes da gente preparar uma sessão. Ah, só porque a gente provavelmente não pode fazer uma sessão se se as informações não estão conciliadas, certo? Então isso deveria ser já talvez até uma primeira parte ali do trabalho.

**Rafael Macedo:** Uhum. É, quando a gente olha pro processo, é o que a gente esbarra muito aqui do nosso lado, Fábio. Eu diria que são os dois pontos que a gente vem conversando, eu e o Thiago ali no dia a dia, que é tanto essa verificação, que é o que o time da Bia faz manualmente, tendo que pedir o estoque pro time da Canastra,

  
  

### **00:09:36**

  

**Rafael Macedo:** o estoque da CER, que volta pra gente, a gente faz a conciliação, então seria um pouco mais rápido também consumir os logos de retorno da CERC, né, que é o ponto que o Thigo também trouxe ontem ali pra gente, que a gente já tem todos os retornos. Alguns a gente já tem entendimento, outros a gente ainda tá verificando do que que se trata. Eu acho que são pontos principais ali para de fato andar com a sessão.

**Thiago Caetano:** Só complementando aqui, a gente já tá testando, tá? Eu acho que hoje aí, Rafa, se eu tiver meia hora no final do dia pra gente mostrar como que ficou, mas já tá pronto, tá? O de conciliação. E eu ainda tô pendente de receber aquela planilha exemplo lá para ver se faz sentido ou não a gente adicionar aqui, tá?

**Rafael Macedo:** O time vai mandar hoje, viu Ti? Eh, conversei com a Le ontem no final do dia. A ideia é encaminhar para vocês hoje, não é pra gente comparar, fazer aqui do nosso lado como que a gente conciliação na cerca e com o resultado que a gente vai ter do lado de vocês, tá bom?

**Thiago Caetano:** Beleza.

**Fabio Margulies:** Porque o o meu meu ponto aqui é, não adianta a gente conectar por API se a gente vai ficar mandando o contrato que não deveria ser enviado.

  
  

### **00:10:42**

  

**Daniel Bastos:** esbarrar mesmo problema,

**Fabio Margulies:** Então a gente sabe que é e a gente só vai a Anal falou essa semana,

**Daniel Bastos:** né? Yeah.

**Fabio Margulies:** a gente só vai mudar problema de tecnologia. né? Então, então talvez a o consumo dessa informação seja importante pra gente definir o que que a gente vai mandar. Então, eu não sei como isso vai ser disponibilizado. Talvez seja uma etapa aqui que a gente tem que construir e talvez na Luk a gente vai precisar sustentar um pouquinho mais é desenhar esse processo melhor pra gente conseguir de fato chegar lá na eh eh nessa integração. Aí a gente pode sentar e fazer isso. Acho que tá talvez seja faltando fazer isso com as ordens,

**Ana Lucia:** A gente puxa essa semana.

**Fabio Margulies:** né?

**Ana Lucia:** Uhum.

**Fabio Margulies:** Pode falar, desculpa,

**Ana Lucia:** Não falar, a gente puxa essa semana.

**Fabio Margulies:** tá? Porque eu acho que o o tem também uma questão ali de da ordem do envio das coisas, né? Porque não adianta você querer vender um contrato que você tá conciliando naquele momento e que tem uma renegociação acontecendo, né? Então eu acho que tem que tem tem alguns cheques que a gente tem que fazer.

  
  

### **00:11:48**

  

**Fabio Margulies:** Então para fazer uma sessão, teve uma conciliação, tá tendo uma conciliação agora, um pagamento, alguma coisa, teve uma renegociação, tá conciliado na CERC? Aí acho que tem que ter algumas respostas. para beleza? Então, a gente pode mandar isso aqui. Eh, e também da gente começar a pensar como que a gente vai estruturar essas vendas. A gente vai fazer um lote via PI ou a gente vai ficar fazendo, eh, contrato um por um, mandando um por um. Eu não sei, eu não sei como que isso tá na PI. Eu acho que é só pra gente entender, porque o ideal é um por um, porque aí você não invalida as sessões, né? E aí eu também não sei o quanto que o novo fluxo com a IDT pode ter impacto nisso, porque hoje a gente trabalha por lote, né, a forma como tá construída,

**Daniel Bastos:** Por lote a gente consegue invalidar só títulos específicos, tá, Fábio? Também não,

**Fabio Margulies:** tá?

**Daniel Bastos:** não, isso acho que isso não é um problema, tá?

**Fabio Margulies:** Tá bom. Fazendo por API ou por arquivo.

**Daniel Bastos:** Não, não, por API,

  
  

### **00:12:46**

  

**Fabio Margulies:** Por API. Ah,

**Daniel Bastos:** por API é mais visual,

**Fabio Margulies:** então então não não queria provar,

**Daniel Bastos:** né?

**Fabio Margulies:** tá? Tá bom. Que que a gente pode pegar?

**Daniel Bastos:** Ainda assim não,

**Fabio Margulies:** Pode

**Daniel Bastos:** não. Ainda assim acho que eu separaria aqui as caixinhas,

**Fabio Margulies:** falar.

**Daniel Bastos:** o que é pré momento de sessão e o que a gente vai tratar como o fluxo de sessão, até pra gente dar um eh ser pragmático aqui no que diz respeito à parte de tecnologia. Eu entendi que tem um tem um step antes aí que vocês vão ter que fazer interno, né? Mas ainda assim pra parte de tecnologia, pensando em como que a gente dá próximos passos aqui, o que que deveríamos fazer além de compartilhar book de API de novo com vocês, é esse estudo que a Ana Lu comentou. É isso,

**Ana Lucia:** É,

**Daniel Bastos:** interno

**Ana Lucia:** acho que tem uma lição de casa nossa que a gente precisa fazer essa semana, fechar já um pouco do que o Aurélio trabalhou e internamente aqui compartilhar eh com

**Daniel Bastos:** No.

**Ana Lucia:** um grupo que a gente designou essa semana para avançar mais com essa frente e aí a gente entender quais são com essas pernas, ver se tem algum passo anterior dessa conexão com vocês que tá faltando e etc.

  
  

### **00:13:54**

  

**Ana Lucia:** E a gente vai voltando a se alinhar. Mas tem tem esse tiu porque a gente, como Margulis falou, a gente teve uma conversa essa semana, a gente decidiu designar algumas pessoas eh a mais, né, nessa frente e a gente precisa colocar elas on bording aqui também.

**Daniel Bastos:** Tá bom. Vamos colocar paraa semana que vem. Isso é factível,

**Ana Lucia:** Eu acho que essa agenda aqui na semana que vem a gente

**Daniel Bastos:** Ana, só pra gente ter horizontes de prazo.

**Ana Lucia:** consegue amarrar, tá? o que que a gente avançou das nossas conversas e tudo mais.

**Daniel Bastos:** Tá bom. Combinado? E aí da etapa anterior a isso, acho que Fábio, você corretamente comentou, vocês precisam ter essa essa informação. A gente o o Gon vai puxar aqui o Rafa e a gente mostra como que tá a parte de conciliação. Acho que essa esse insumo deve ser suficiente aí pro pra seleção de ativos a serem cedidos, né? Fala aí, Rafa.

**Rafael Macedo:** Acho que o Fábio tá falando.

**Fabio Margulies:** Eu tava no M.

**Rafael Macedo:** Pera aí. Você tava no muto.

**Fabio Margulies:** M.

**Rafael Macedo:** Fala aí,

**Fabio Margulies:** Você ia perguntar, o consumo disso seria só por relatório ou a gente poderia consumir de alguma outra forma?

  
  

### **00:15:04**

  

**Fabio Margulies:** E não tem problema.

**Rafael Macedo:** Fábio.

**Fabio Margulies:** De repente pode começar por relatório, depois a gente consome de outra forma. Só para entender.

**Thiago Caetano:** Por enquanto só relatório, tá, Fábio? Mas assim, produto inicial ainda, né, que pode evoluir aqui caso tenha alguma outra necessidade que não seja nos formato, tá?

**Rafael Macedo:** Boa. Eu acho que eu só deixaria no radar que aí eu até conversei um pouquinho com a Elisa ontem que esse mesmo produto ali no final a gente tem que consumir para renegociação também, tá bom? Eh, do mesmo jeito que a gente faz a sessão que precisa estar conciliada, a renegociação também precisa estar conciliada pra gente conseguir reestruturar. Então, ele serve para algumas outras pontas, tá bom? M.

**Thiago Caetano:** Boa. Aí só dando contexto, Fábio, como a gente discutiu ontem, no processo de renegociação de vocês hoje não tem pré-validação dos contratos, tá? Por isso que tem muito erro. Eh, não tem nenhum cheque se se o contrato está no fundo ou não, se a parcela está no fundo ou não. Então, acho que esse é um dos pontos que tem que mudar aí também, independente se é via PI ou via aquilo aqui por enquanto, tá?

  
  

### **00:16:13**

  

**Thiago Caetano:** Porque se migrar para PI continuar sendo feito, maneira sendo feito vai tomar muito mesmo assim. M.

**Fabio Margulies:** É aqu falado sobre e conversar sobre o processo de Reneg, né, que a gente falou acho que na sexta-feira, né, no no cheque semanal que a gente que a gente teve com a Érica ou que a Érica, acho que a Éca não participou que a gente conversou,

**Thiago Caetano:** Isso aí. M.

**Fabio Margulies:** tá? Não. Beleza. Então é é mais um ponto que a gente precisaria precisaria arrumar porque pelo que a gente tinha entendido até do Gainão que tinha falado, era tipo, talvez a maior dor, na verdade são as renegociações. Era isso, né?

**Thiago Caetano:** do do processo de arquivo, eu acho que é o que mais se beneficia com a integração.

**Fabio Margulies:** É.

**Ana Lucia:** Mas a PI de vocês que vocês vão recompartilhar, só para eu entender,

**Fabio Margulies:** Beleza.

**Ana Lucia:** tem a opção da gente mandar contrato contrato ou trabalhar com lote. Tem os dois, tá?

**Adriano Birnfeld:** Sim.

**Fabio Margulies:** É porque renegociação é contrato a contrato, né? Eh, eh, a gente só tem que fazer essa validação antes que a gente não faz.

  
  

### **00:17:19**

  

**Fabio Margulies:** Eh, contrato tá no lugar certo, as parcelas são corretas, tá conciliado bonitinho, tá? Então, a gente vai lá e faz a renegociação, porque senão o cliente pede a Reneg, a gente tem que arrumar o contrato, né, e depois fazer, porque a gente parte de uma premissa da visão que a gente tem no nosso estoque, né? Esse é o grande ponto. Então, é uma dor que resolveria inclusive bank, não só aqui, não só com nos tempos, tá?

**Rafael Macedo:** Aí, Fábio, só reforçando, eh, eu acho que isso é melhor. Funciona tanto para sessão quanto renegociação. Se for pensar também entre em conciliação, que a gente tem parcela que às vezes não processa porque na CERC também é rejeitado. Mas que aquilo que não esteja conciliado na CERC, a gente também tem um plano de ação, tá bom? Só pra gente não deixar de ter comunicação dos nossos eventos, porque o contrato não tá conciliado na CERC do lado do Tempos 2 ou do Tempus 4, por exemplo, tá

**Fabio Margulies:** É,

**Rafael Macedo:** bom?

**Fabio Margulies:** não, isso, isso deveria agora com com a visão e com o log, eu acho que deveria ser uma rotina nova que a gente tem que colocar.

  
  

### **00:18:19**

  

**Fabio Margulies:** Óbvio, a gente já faz isso, mas é uma rotina diária de ficar vendo tudo que tá conciliado ou não está conciliado, tudo que não está conciliado e ajustar,

**Rafael Macedo:** Sì,

**Fabio Margulies:** porque a gente nunca sabe se a mãe vai ter que movimentar 1 bilhão ou não. E a gente deveria fazer esse mesmo esforço combank também,

**Rafael Macedo:** sem dúvida. M.

**Fabio Margulies:** porque é de lá que a gente tira contrato. Então são nos tempos, nos warehouses e no end. Essa é a maior dor. Quando tá no alto 10, 11 ou 12, raramente ele sai, raríssimo mesmo sair. Tá bom? Beleza. Então vamos a gente tentar desenhar aqui com o próximo passo paraa semana que vem ter alguma coisa um pouco mais palpável. A gente tá começando esse grupo. Demorou um pouquinho aqui também aqui dentro de casa, sendo bem sincero, mas é que tinham várias coisas apartadas e que a Luca quando voltou de férias, ela puxou para pra gente unificar essas conversas. e e e porque são assuntos que tem correlação e a gente vai dar um foco grande agora.

**Daniel Bastos:** Beleza, contem com a gente no paralelo.

**Fabio Margulies:** Beleza?

**Daniel Bastos:** Estamos avançando pro nosso lado aqui também, tá, Fábio?

**Fabio Margulies:** Beleza,

**Daniel Bastos:** No que diz respeito a nossa boa.

**Fabio Margulies:** fechado. Obrigado, pessoal.

**Daniel Bastos:** Valeu,

**Ana Lucia:** Gente,

**Daniel Bastos:** galera. Até semana que vem.

**Ana Lucia:** prazer Tá.

**Rafael Macedo:** Boa. Valeu, gente.

**Thiago Caetano:** Gloria.

**Rafael Macedo:** Tchau. Co?

**Daniel Bastos:** Abraço.

**Maíra Pincerato:** Ciao Ah.

**Adriano Birnfeld:** Obrigado.

  
  

### **A transcrição foi encerrada após 00:19:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
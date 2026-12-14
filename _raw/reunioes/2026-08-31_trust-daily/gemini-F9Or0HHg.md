# **ð Observações**  

 ago. 31, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MzFUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?usp=drive_web&tab=t.8ela114txfsy) 

  
  

### **Resumo**

Revisão de infraestrutura técnica e alinhamento de processos de biometria com foco na estabilidade do sistema.  
  
**Status técnico e documentos**  
Processo de revisão de código avança e foi decidido prosseguir com a etapa de subida sem a flag. A equipe coordena a transição de documentos para ingestão.  
  
**Validação de interface CAF**  
Melhorias de interface na CAF corrigiram a visualização de fotos e botões de ação. Ajustes garantem visibilidade de mensagens em telas menores sem rolagem excessiva.  
  
**Alinhamento com fraude e biometria**  
Discutiu-se o refinamento do tratamento de erros para distinguir ações do usuário de falhas técnicas. O time avalia a necessidade de política específica para documentoscopia digital.

  
  

### **Decisões**

## **Alinhada**

  - **Alinhamento sobre erros com time de fraude** O time alinhará com a equipe de fraude a categorização de ações do usuário versus erros de sistema para evitar atritos desnecessários no fluxo do CAF.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Revisar erros CAF: Revisar a lista de 16 situações identificadas no CAF que geram erros desnecessários para filtrar quais serão implementadas via PR.
  - \[Luiz Morais\] Alinhar com Fraude: Compartilhar com o time de fraude a lista de situações do CAF que causam fricção para obter feedback e alinhar a interpretação de erros versus ações do usuário.
  - \[Gustavo Akira Uekita\] Atualizar Document Manager: Adicionar o novo ID de documento nas tarefas dentro do Document Manager.

  
  

### **Detalhes**

  - **Planejamento de Presença no Escritório**: Erika Miwa Takahama e Gustavo Akira Uekita discutiram planos para o período entre os dias 14 e 17, com Gustavo Akira Uekita mencionando a intenção de visitar o escritório brevemente para cumprimentar a equipe ([00:02:59](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.raqoodfm3qea)).
  - **Relatos de Fim de Semana e Condições Climáticas**: Os participantes compartilharam experiências sobre o clima do fim de semana, descrevendo episódios de vento forte e chuva ([00:04:03](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.5qk7u65l37c6)). Erika Miwa Takahama relatou ter visitado uma quermesse, onde consumiu lanches de pernil, e os participantes conversaram sobre as rotinas de limpeza doméstica, comparando a praticidade de apartamentos em relação a casas maiores ([00:05:27](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.gc3jnubje5aq)).
  - **Danos Causados pelo Temporal e Infraestrutura**: Henrique Luiz Sousa detalhou danos significativos em sua residência devido ao vento, mencionando a queda de uma calha de aproximadamente 3 metros de comprimento no terreno do vizinho ([00:07:01](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.hyzspgeiq8ww)). Henrique Luiz Sousa também relatou uma interrupção no fornecimento de energia elétrica em sua residência, que durou de aproximadamente 15:00 até as 22:30 de domingo ([00:08:06](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.o9i4cjm7pnn)). Gustavo Akira Uekita acrescentou ter enfrentado problemas de conectividade de internet devido a cortes de cabos ocorridos durante operações de poda de árvores após a tempestade ([00:08:57](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.e22fnyxkcmrx)).
  - **Andamento das Atividades de Documentos e Código**: Gustavo Akira Uekita atualizou a equipe sobre as atividades de Thiago referentes à transição de documentos para ingestão, confirmando que o processo de revisão de código está em curso. Foi decidido prosseguir com a etapa de subida sem a "flag", enquanto Gustavo Akira Uekita continua o alinhamento com o time 10 e a revisão do documento de Spike ([00:08:57](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.e22fnyxkcmrx)).
  - **Validação em Produção da CAF e Melhorias de Interface**: Luiz Morais informou que a validação da CAF em produção apresenta um bom desempenho. Foram implementadas melhorias na exibição de fotos, corrigindo a visualização no formato 9x16 e tornando os botões de ação fixos na tela. Luiz Morais também relatou a aplicação de ajustes para a visibilidade de mensagens em telas menores, garantindo que o usuário possa visualizar tanto os erros quanto o arquivo selecionado sem a necessidade de rolagem excessiva ([00:10:24](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.lbkp66i3faka)).
  - **Tratamento de Erros e Alinhamento com o Time de Fraude**: Luiz Morais identificou 16 situações que requerem refinamento no tratamento de erros, observando que o SDK da CAF por vezes interpreta ações do usuário, como o fechamento da câmera, como falhas do sistema, o que consome tentativas desnecessárias. O grupo discutiu a importância de alinhar com o time de fraude para distinguir claramente entre ações intencionais do usuário e falhas técnicas, evitando criar fricção desnecessária na jornada do usuário ([00:11:46](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.kujjvm6j1tv6)). Gustavo Akira Uekita enfatizou a necessidade de evitar o excesso de engenharia e de formalizar essas situações junto ao time de fraude para obter a opinião deles ([00:13:11](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.mxz0gomhggau)).
  - **Spike de Biometria e Políticas de Documentos**: Gustavo Akira Uekita concluiu o Spike sobre a execução da política de biometria e o submeteu para verificação. Foi identificada a necessidade de o time de cartão de crédito fornecer uma variável de centro de custo, visto que o Document Manager atual carece dessa correlação. Além disso, Gustavo Akira Uekita confirmou que o time de fraude está realizando testes com o driver de documentoscopia e que a equipe está avaliando a necessidade de uma política específica para documentoscopia digital, embora tenha questionado o ganho real de complexidade em um fluxo tão rápido ([00:14:25](https://docs.google.com/document/d/1zS9YsnUZxrbbiB1PuSU5hfNWCuXAl1beexAF9Or0HHg/edit?ouid=108913238464406425154#heading=h.br7udk8d908h)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LHuq1fOH9ZX86h9wGumgDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 31, 2026

## **\[Trust\] Daily - Transcrição**

### **00:02:59**

  

**Erika Miwa Takahama:** Dia

**Gustavo Akira Uekita:** Bom dia, Erica. Tudo bem?

**Erika Miwa Takahama:** tudo bom você?

**Gustavo Akira Uekita:** Bom,

**Erika Miwa Takahama:** Bom, bom. Você vai no impor que duas

**Gustavo Akira Uekita:** e é que dia

**Erika Miwa Takahama:** tristeza.

**Gustavo Akira Uekita:** é?

**Erika Miwa Takahama:** Eh, 14 a 17. Nossa, eu não acredito que já tá aqui duas semanas. Eu não

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** quero.

**Gustavo Akira Uekita:** eu vou um dia só para ver, dar um oi pro pessoal e é isso aí.

**Erika Miwa Takahama:** Passe lá, passe lá.

**Gustavo Akira Uekita:** Eu só vou falar assim:"Bom dia, opa, pessoal".

**Erika Miwa Takahama:** Opa, valeu. Oi. Tchau.

**Gustavo Akira Uekita:** Falou

**Erika Miwa Takahama:** Já entra e sai. Dá uma volta e já sai pela porta,

**Gustavo Akira Uekita:** de falar assim o pra pessoal temos.

**Erika Miwa Takahama:** pelo elevador.

**Gustavo Akira Uekita:** Foi bom ver vocês até semana

**Erika Miwa Takahama:** É isso.

**Gustavo Akira Uekita:** que

**Erika Miwa Takahama:** Passa, entrega as bombas assim. E aí depois já pode sair.

  
  

### **00:04:03**

  

**Gustavo Akira Uekita:** Opa, gente, valeu. Falous. Nossa, ainda se vai ser um Ah, vai tá sendo umas é tempinho chato, né? Às vezes faz sol, às vezes chove para caramba. Nossa senhora.

**Erika Miwa Takahama:** Confesso que eu ontem eu fiquei:"Meu Deus do céu, que que tá acontecendo com o mundo? Que tava um vento chovendo?" Eu falei:"Que isso? Tá um tempo feio. Ah, hoje tá normal de novo.

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** Tá bem nublado, na verdade,

**Gustavo Akira Uekita:** é,

**Erika Miwa Takahama:** né?

**Gustavo Akira Uekita:** tá bemadinho. Mas nossa, ontem show,

**Erika Miwa Takahama:** Tava abafado.

**Gustavo Akira Uekita:** viu?

**Erika Miwa Takahama:** Ah\! Sim.

**Gustavo Akira Uekita:** Só só o combo da desgraça. Nossa, segundou com aquele tempinho bom. E como foi final de semana?

**Erika Miwa Takahama:** Nossa, nem sei. Foi, foi bom. Eu domingo eu acho que eu fui limpar a casa que, nossa, tive que organizar umas coisas aqui em casa.

  
  

### **00:05:27**

  

**Erika Miwa Takahama:** Tava tendo quermess aqui do lado de casa. Eu fui na querermest também. Tinha até esquecer disso. Não sei nem como sobreviver porque tava ventando para caramba,

**Gustavo Akira Uekita:** Caraca.

**Erika Miwa Takahama:** mas tava querestre fora de época, né? Porque já final de agosto e aí rolando uma

**Henrique Luiz Sousa:** Sì. M.

**Erika Miwa Takahama:** kermesse.

**Gustavo Akira Uekita:** É a K Messi que falou assim:"Atrasados,

**Erika Miwa Takahama:** É isso.

**Gustavo Akira Uekita:** mas estamos bem em branco não.

**Erika Miwa Takahama:** Vai, não pode deixar passar. Vamos fazer. Mas tava bom.

**Gustavo Akira Uekita:** Atrado, sim. Em branco jamais.

**Erika Miwa Takahama:** É isso. Eu amo lanche de pernil, né? Come?

**Gustavo Akira Uekita:** Ja.

**Erika Miwa Takahama:** L Mm. É a melhor coisa assim. Nossa, o lanche tava gostosinho. Eles usaram prensado o lanche de pernil muito bom.

**Gustavo Akira Uekita:** Ô, bom, não dispensado.

  
  

### **00:06:07**

  

**Erika Miwa Takahama:** 10 de 10.

**Gustavo Akira Uekita:** Bom,

**Erika Miwa Takahama:** E o final de semana de vocês

**Gustavo Akira Uekita:** ah, o meu foi até que tranquilo, foi visitar meus sucos,

**Erika Miwa Takahama:** aí.

**Gustavo Akira Uekita:** limpar a casa, limpar a casa, visitar meus sogros,

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** né?

**Erika Miwa Takahama:** para casa

**Gustavo Akira Uekita:** Não,

**Erika Miwa Takahama:** é

**Gustavo Akira Uekita:** eu ainda vivo num apartamento pequeno, graças a Deus,

**Erika Miwa Takahama:** também dá mesmo.

**Gustavo Akira Uekita:** mas mesmo assim dá trabalho.

**Erika Miwa Takahama:** Quando eu limpava a casa dos meus pais que era sobrado. Nossa, terrível,

**Gustavo Akira Uekita:** Nossa.

**Erika Miwa Takahama:** terrível.

**Henrique Luiz Sousa:** Essa é a grande vantagem, né? Você tá num apartamento, é bem mais tranquilo para você arrumar.

**Erika Miwa Takahama:** Nos muito mais.

**Gustavo Akira Uekita:** Uma

**Erika Miwa Takahama:** Antes você tinha que fazer tipo parcelado, né? Assim, tipo, um dia eu vou fazer aqui uma coisa, outro dia faço outros.

**Gustavo Akira Uekita:** parte da casa limpa. Um dia é só banheiro.

**Erika Miwa Takahama:** Exato.

  
  

### **00:07:01**

  

**Erika Miwa Takahama:** Terrível.

**Gustavo Akira Uekita:** Hoje dá 4 horinha eu já limpei quase inteira já. Tá

**Erika Miwa Takahama:** Yes.

**Gustavo Akira Uekita:** tranquilo. E como foi seu final de semana, Henrique?

**Henrique Luiz Sousa:** É que foi tranquilo Fiquei, aproveitei para ficar com as crianças, brincar aqui. Foi foi bem tranquilo, bemegado.

**Erika Miwa Takahama:** Choveu aí.

**Henrique Luiz Sousa:** Choveu,

**Erika Miwa Takahama:** Tô

**Henrique Luiz Sousa:** choveu essa madrugada bastante e ontem também teve

**Erika Miwa Takahama:** vendo.

**Henrique Luiz Sousa:** uma ventania terrível aqui que arrancou a calha da minha casa.

**Gustavo Akira Uekita:** Nossa\!

**Erika Miwa Takahama:** Caramba,

**Henrique Luiz Sousa:** Eh,

**Erika Miwa Takahama:** tá

**Henrique Luiz Sousa:** graças a Deus não aconteceu nenhum acidente,

**Erika Miwa Takahama:** falando.

**Henrique Luiz Sousa:** mas ela eh o a o vento arrancou ela do telhado e caiu na casa do vizinho. Caiu,

**Erika Miwa Takahama:** Nossa.

**Henrique Luiz Sousa:** não quebrou nada lá. Mas e é uma calha grande, hein? É, ela deve ter o quê? Sei lá, acho que uns 3 m assim de de comprimento.

  
  

### **00:08:06**

  

**Erika Miwa Takahama:** Caramba. Nossa, cai na cabeça de alguém. Isso daí mata.

**Henrique Luiz Sousa:** Pois é. Pois é. O vizinho tem gato, tem cachorro, tem um monte de de petezinhos aqui, né? E se cai no no pet deles, meu Deus do céu, ia ser tragédia.

**Gustavo Akira Uekita:** Nossa, o

**Erika Miwa Takahama:** Caus. Hm.

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** B

**Henrique Luiz Sousa:** mas tirando isso, foi foi tudo bem.

**Gustavo Akira Uekita:** que bom.

**Henrique Luiz Sousa:** Ah, e a gente ficou sem energia aqui também. Domingo a tarde toda depois da a chuva,

**Luiz Morais:** Oh.

**Henrique Luiz Sousa:** acho que foi o quê? umas umas umas três umas 3 horas da tarde, né? Aí ficou sem energia até 10:30 da noite,

**Gustavo Akira Uekita:** Nossa

**Henrique Luiz Sousa:** pô. Foram, vamos ser umas 6,

**Gustavo Akira Uekita:** Senhora.

**Henrique Luiz Sousa:** 7 horas sem energia. Aí mostra a dependência da gente, né? Falou:"Meu Deus do céu, o que que eu faço uma energia? Yeah.

  
  

### **00:08:57**

  

**Gustavo Akira Uekita:** Eu fiquei sem internet ontem por causa da chuva. Não, porque aí Enel foi lá cortar uma árvore e cortou os cabos

**Henrique Luiz Sousa:** Aham.

**Gustavo Akira Uekita:** junto.

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** Grande

**Henrique Luiz Sousa:** sem internet também é complicado. Aí, eh,

**Gustavo Akira Uekita:** é os bom dia bora começar dela, pessoal.

**Henrique Luiz Sousa:** bora.

**Luiz Morais:** Нет.

**Gustavo Akira Uekita:** O o Thiago falou que ele tá com a atividade de tornar as transições de documento em ingest em cod review. Já tá, eu já dei uma olhada, o também já deu uma olhada, só tinha o ponto da flecumando hoje de manhã, mas por mim a gente pode tentar já fazer a parte da subida sem a flec e depois a gente aciona a flequ. Em relação às outras atividades, ele falou que tá alinhando com 10. Eu passei para ele também alguns contatos que eu tinha comit 10, passei o o canal público para ele e ele também tá fazendo a revisão lá do Spike que eu mandei hoje de manhã. Luiz.

**Luiz Morais:** Opa. Ah, sexta continue acompanhando lá o validação em produção da CAF.

  
  

### **00:10:24**

  

**Luiz Morais:** Eh, continua naquela mesma pegada lá, CAF tá indo bem. Observando os runs, eu vi algumas coisas que era importante atacar logo. Já tinha até na da quinta para sexta tinha eh aplicado alguns. E sexta também tinha até tava conversando com Erica, a gente vendo uns runs e a foto, principalmente foto do 9 por16, ficava bem esticadona. ele não via os botões de ação e aí já apliquei a melhoria para deixar o botão fixo. Mostrei paraa Érica também, a gente acompanhou alguns runs,

**Henrique Luiz Sousa:** Pode f tá te ajudando,

**Luiz Morais:** ficou bem melhor. Eh,

**Henrique Luiz Sousa:** não tá?

**Luiz Morais:** depois observei outro e mandei outro PR no tratamento de visibilidade na

**Henrique Luiz Sousa:** Te atrapalha, te

**Luiz Morais:** IF da mensagem.

**Henrique Luiz Sousa:** atrapalha.

**Luiz Morais:** Já tinha até comentado com vocês na última dele, mas tinha acabado de achar, não tinha feito ainda, que é quando telas menores, quando ele mandava formato errado, o tamanho errado, a mensagem aparecia já abaixo da tela e ele não visualizava,

**Henrique Luiz Sousa:** Léo, quanto que sair

**Luiz Morais:** tinha essa coincidência em vários tipos de rout.

**Henrique Luiz Sousa:** aí?

**Luiz Morais:** Aí coloquei uma um efeitozinho para quando for o caso ele subir e mostrar os erros, tanto o erro quanto também mostrar o arquivo que foi selecionado, porque para que ele vê também não achar que é erro, ficar só tocando, tocando na tela aí estressando.

  
  

### **00:11:46**

  

**Luiz Morais:** Mandei esse PR também e aí achei eh varrei aqui na doc olhando mais run, achei, listei aqui outros 15 tipos de situações. Vou olhar o que vale a pena para o que Não vale a pena também agora, mas tem alguns que valem. Por exemplo, quando o usuário fecha a câmera, o CAF tá emitindo um CAF SDK, cancela o erro. E aí o nosso MFE tá interpretando como erro, vai lá e joga ele pra nova tentativa, mas às vezes ele já tá finalizando a segunda por algum motivo. Ele fechou, só que abre de novo, terminar estreto usuário desnecessário. Acho que outra coisa que vale a pena já refinar também. Eh, vou revisar essa lista aqui de 16 situações que tá inclusive gerando, jogando para terra de tela de erro e queimando tentativas para ver qual faz sentido, qual é overengine engineering e mandar mais um PR sobre isso também. Eu espero que não tenha mais nada para seguir na minha parte. É

**Gustavo Akira Uekita:** Boa. Nessa questão de conversar com o pessoal, né, sobre essa parte de contar ou não contar uma tentativa,

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** também é legal a gente mandar pro time de fraude, tá? Eh, em relação à experiência, tem algumas questões que eles, tanto eles na época da Serasa fizeram uma tabelinha pra gente, pra gente considerar ou não.

  
  

### **00:13:11**

  

**Gustavo Akira Uekita:** É legal isso também estarem cientes nesse

**Luiz Morais:** Boa, boa.

**Gustavo Akira Uekita:** sentido.

**Luiz Morais:** Eu vou vou dar uma revisada e separar aqui o que é a ação do usuário que tá sendo interpretada como erro. O que é realmente falha que deveria mandar abrir uma traducando isso,

**Gustavo Akira Uekita:** Então assim,

**Luiz Morais:** a gente evita alguns atritos necessários,

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** como esse daí do usuário já tá na segunda captura. Você jogar ele uma tela de erro que vai voltar pro início, o cara pode se estressar, né?

**Gustavo Akira Uekita:** assim, tem situações que realmente são mais intuitivas, né, que em relação a se o usuário só teve um erro ou se ele só cometeu algum tipo de equívoco, mas tem situações que é meio ambígo e é legal a gente deixar isso bem claro pro time de fraude,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** para eles também darem a opinião deles.

**Luiz Morais:** Uhum. É. Boa. Boa. Ela na tão nesse realmente crítica. A gente tá vendo que tá tendo alguma fricção no run para evitar ouvindo de need pra gente seguir também. Eh, como o run tá bem tá tá bem, como é que se diz, completo, qualquer coisa a gente vai acompanhando, vai fazer no futuro para evitar tá criando e solução para problema que não vai

  
  

### **00:14:25**

  

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** passar.

**Gustavo Akira Uekita:** Eh, da minha parte eu já mandei o spike de biometria. Então, o spike de execuções de política de biometria já tá pronto. Eu mandei pro time verificar hoje de manhã. H, eu também conversei com time tanto de 10 quanto time de cartão de crédito em específico, porque time de cartão de crédito eles não têm um costrão. Então, eu tive que adicionar uma nova variável em relação ao que a gente tem em document manager, que normalmente a gente faz uma correlação direta entre produto e o a questão de centro de custo, cartão de crédito, a gente vai ter que pedir para eles bandarem o centro de custo pra gente poder fazer a chamada de política. E também teve uma questão semana passada que a que a CAF a o driver de documentoscopia ficou pronta para verificar os pontos da CAF. Então agora o time de fraude tá fazendo as verificações lá. Eu passei alguns externoides de testes para eles. Eles ficaram de dar o retorno pra gente da minha parte. É isso. Eu tô eu fiz eu tô verificando se a gente vai colocar document injection também na parte de política de documentoscopia, senão a gente só precisa fazer a parte de inserir o P idvo lá dentro de document manager. Tanto que eu só fiz a parte do spike de biometria por enquanto. Beleza? da minha parte. É isso. Algum p dele, pessoal?

**Luiz Morais:** Não.

**Gustavo Akira Uekita:** Ah, a questão de document injection, de documentoscopia digital, na verdade, é por causa que tecnicamente o time de a gente teria que falar com time de benefício, só um produto utiliza, né? Então eu teria que verificar se a gente queria, iria querer também que fosse apartada a política para eles e se faria sentido também. Como é uma esteira muito rápida, que não tem refluxo, etc. Não sei se não teria tanto ganho assim. Em relação a documentos copia manager, eu já peguei o novo Power ID e já vou adicionar também dentro das tarefas. Beleza? Então pessoal, um ótimo dia para vocês, uma boa bom começo de semana e bom trabalho.

**Henrique Luiz Sousa:** Valeu,

**Gustavo Akira Uekita:** Ne.

**Henrique Luiz Sousa:** gente.

**Luiz Morais:** O pessoal,

**Henrique Luiz Sousa:** Boa semana.

**Erika Miwa Takahama:** Valeu,

**Luiz Morais:** boa semana.

**Erika Miwa Takahama:** pessoal.

  
  

### **A transcrição foi encerrada após 00:17:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
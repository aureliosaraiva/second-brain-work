# **ð Observações**  

 set. 10, 2026

## **BiWeekly - \[Change Management\]**

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Ariel Kauan~~](mailto:ariel.souza@creditas.com) [~~Jefferson Schwantes~~](mailto:jefferson.schwantes@creditas.com)

Anexos [BiWeekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=cHFpM2E5NDlhMDhkOTM5bWppdmlhcHJicmJfMjAyNjA5MTBUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?usp=drive_web&tab=t.6u20ort7q4p7) 

  
  

### **Resumo**

Piloto de repositório e formulário no Jira e adoção obrigatória do Harness  
  
**Piloto e Formulario**  
Iniciado piloto no repositorio e avancado tramite para criacao de formulario no Jira.  
  
**Rollback e Pull Requests**  
Proposta de planos de rollback no Harness e discussao sobre pull requests em pilha.  
  
**Direcionamento Estrategico**  
Uso do Harness transformado em direcionamento obrigatorio com expansao planejada.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação de stack de teste no Harness** A equipe acordou em criar uma stack de teste para validar o comportamento dos PRs e o processo de merge antes de definir se o bloqueio de merges intermediários será aplicado.
  - **Expansão gradual do processo de GMud** Ficou acordado levar para liderança a proposta de iniciar a aplicação do processo de GMud e o uso do Harness com os times do Rodrigo para garantir o funcionamento e criar um modelo para a Fintec.

  
  

### **Próximas etapas**

  - \[Julia Campos Torres Lage\] Validar formulário Jira: Revisar a versão inicial enviada pelo Wagner. Finalizar a criação e o teste do recurso.
  - \[Manoel Jose De Freitas Neto, Daniel Gonçalves\] Testar fluxo Harness: Executar um experimento prático com a configuração atual das stacks. Identificar potenciais gargalos e impactos no processo.
  - \[Manoel Jose De Freitas Neto, Daniel Gonçalves\] Compartilhar resultados teste: Divulgar as observações obtidas no canal de equipe. Informar sobre eventuais dúvidas ou impedimentos encontrados.
  - \[Julia Campos Torres Lage\] Discutir piloto Fintec: Apresentar a proposta de adoção da ferramenta para Idamar e Mateus na próxima reunião. Viabilizar a expansão do fluxo para novos times.
  - \[Rodrigo Silva De Carvalho\] Adicionar colaborador: Incluir o Daniel no canal de comunicação do grupo.

  
  

### **Detalhes**

  - **Piloto no Repositório e Alinhamento de Aprovação**: Julia Campos Torres Lage relatou que o piloto no repositório definido foi iniciado por Leandro, mas encontrou um impedimento devido à falta de cadastro da tribo HR tec na lista SPE do repositório. Um pull request foi aberto para incluir a tribo, e os grupos de aprovação já foram criados no Bitbucket, aguardando apenas a aprovação dos pull requests para iniciar os testes da semana. Rodrigo Silva De Carvalho confirmou que a iniciativa já havia sido comunicada ([00:00:07](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.iohnry1fpmtt)).
  - **Criação do Formulário de Delegação de Aprovação no Jira**: Julia Campos Torres Lage informou que o chamado para a criação do formulário de delegação de aprovação no Jira estava pendente. Devido ao evento AWS Summit e às férias de Ariel até o próximo mês, Wagner assumiu a demanda, mas ainda não havia fornecido uma data de entrega ([00:01:39](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.1wj0lbzeehq5)). Posteriormente, Julia Campos Torres Lage atualizou que Wagner enviou uma primeira versão para validação, com expectativa de conclusão do formulário até a próxima semana para possibilitar os testes ([00:24:19](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.5mqeu2ie4az9)).
  - **Inclusão de Planos de Rollback no Harness**: Daniel Gonçalves apresentou a proposta de incorporar planos de rollback no Harness dentro dos grupos de desenvolvimento, definindo essa prática como critério de definição de implementação, inicialmente de forma sugestiva e não bloqueante para todos os fluxos ([00:02:53](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.iyixjei7adtq)). Rodrigo Silva De Carvalho reforçou que toda publicação deveria idealmente contar com um plano de rollback ([00:06:08](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.49ldwaa5ropv)).
  - **Governança e Fluxo de Pull Requests em Pilha no Harness**: Manoel Jose De Freitas Neto e Rodrigo Silva De Carvalho discutiram o impacto de segmentar entregas em vários pull requests em pilha, avaliando que isso simplifica o rollback de partes específicas, mas aumenta a complexidade da governança ([00:06:08](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.49ldwaa5ropv)). Julia Campos Torres Lage, Manoel Jose De Freitas Neto e Daniel Gonçalves debateram se o sistema deveria bloquear a mesclagem de pull requests intermediários de forma isolada para evitar erros humanos, concluindo que realizar testes com essa configuração ajudará a mensurar os impactos práticos ([00:14:49](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.6udkdj3ehwmb)).
  - **Direcionamento Estratégico e Adoção do Harness**: Rodrigo Silva De Carvalho pontuou que a empresa está transformando o uso do Harness de uma sugestão inicial para um direcionamento obrigatório, impulsionado por uma taxa de aderência de 25% mencionada anteriormente por Daniel Gonçalves ([00:20:47](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.ah4elbge1p6r)). Julia Campos Torres Lage planejou levar a expansão do fluxo de gerenciamento de mudanças para a liderança da fintech, especificamente Idamar e Mateus ([00:22:01](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.k61tlba8e5u4)), enquanto Daniel Gonçalves e Julia Campos Torres Lage confirmaram que a implementação do fluxo e da documentação de rollback não gerará impactos indesejados entre as organizações envolvidas ([00:22:51](https://docs.google.com/document/d/1iefkceb73HzCGUgsSQCEk9mbZS5mKEFH55Lo-CtNAHk/edit?ouid=108913238464406425154#heading=h.dex8xpr0rnd1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=K72495MAeHZTsF0D3NYTDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 10, 2026

## **BiWeekly - \[Change Management\] - Transcrição**

### **00:00:07**

  

**Rodrigo Silva De Carvalho:** Olá,

**Julia Campos Torres Lage:** Rodrigos, boa tarde. Tudo bem?

**Rodrigo Silva De Carvalho:** tudo bom?

**Julia Campos Torres Lage:** Tudo bem, Lu.

**Daniel Gonçalves:** Beleza.

**Rodrigo Silva De Carvalho:** Daniel bom.

**Daniel Gonçalves:** Да.

**Julia Campos Torres Lage:** Eu acho que é só no Vou até incl. Mas deixa eu começar todos comigo.

**Manoel Jose De Freitas Neto:** Tudo bom?

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** E aí,

**Julia Campos Torres Lage:** Gusto tá comigo, Rodrigo. O o Leandro já começou a eh a gente conversou, eu passei para ele que precisava ser feito pra gente fazer o piloto lá no repositório que eles definiram. Só que eles eles tentaram começar a fazer testes, mas aí deu aquela questão do do da tribo não tá cadastrada na lista de spe do repositório. É, ele escolheu a tribo HR lá tec, aí tá com PR aberto para poder incluir eles na na lista e aí eles poderem fazer os testes, mas eu já expliquei tudo para ele, já tem os grupos de aprovação criado também dentro do Bitub.

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** Aí tá esperando só aprovar os PRS para eles poderem fazer o piloto dessa semana.

**Rodrigo Silva De Carvalho:** Tá bom. Ele tinha comunicado mesmo que já ia fazer.

  
  

### **00:01:39**

  

**Rodrigo Silva De Carvalho:** Boa.

**Julia Campos Torres Lage:** É, eh, da parte de delegação de aprovação, eh, meu chamado para criar o formulário no Gri ainda tá em aberto e como essa semana teve a WS Sanit também, o Wagner que pegou para atender porque o Ariel tá de férias até mês que vem. Eh, aí enfim, não teve uma atualização ainda, tá? Então, não evoluí com nada ainda.

**Rodrigo Silva De Carvalho:** Não tem uma outra pessoa consegue ajudar? Será?

**Julia Campos Torres Lage:** O, então, quando eu conversei com o Wagner, eh, que eu abri te expliquei, ele falou eh que ele iria pegar, né, para para atuar e o Ariel tinha me pedido para passar para ele também,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** então tá parado com ele. Mas aí a gente teve outras demandas também para perguntar eles lá sobre o gira e aí assim tá com ele, mas ainda não teve andamento para me entregar o formulário criado, sabe? Eu ainda não tenho uma uma data, mas eu tô tentando ver com ele uma data que ele consegue me passar de expectativa pra gente poder vetar o prazo assim para ter o formulário e ter o teste e aí colocar em produção. Mas daí quando eu conseguir fechar com ele eu te atualizo.

**Rodrigo Silva De Carvalho:** Boa.

  
  

### **00:02:53**

  

**Julia Campos Torres Lage:** E acho que que tava comigo era isso.

**Rodrigo Silva De Carvalho:** Tô ansioso, hein, pela resposta de vocês.

**Julia Campos Torres Lage:** เอ

**Daniel Gonçalves:** dessa agenda aqui, como é que você, porque é a primeira que eu participo, né? Eh, tem uma pauta específica, tipo, o que que avançou de cada frente e aí a gente debate igual a Júlia falou?

**Rodrigo Silva De Carvalho:** É, acho que você não tá no canal, né? Precisamos te colocar no canal. É, a pauta tá lá. Deixa eu incluir aqui.

**Manoel Jose De Freitas Neto:** A gente tinha até uma resposta para dar, eu nem sabia que a gente tinha.

**Rodrigo Silva De Carvalho:** Bem que sejam Não deu tempo ver ainda, mas tínhamos uma expectativa. M.

**Manoel Jose De Freitas Neto:** que a resposta, infelizmente, vai ser essa mesmo. V de tempo ver ainda.

**Daniel Gonçalves:** Mas assim, temos um plano já, né? Tipo, nossa ideia é colocar dentro do harness ali mesmo nos no development group ali, né? Ah, tem essa tese para ser feita eh dentro ali do processo, né? Tipo, a gente ainda não sabe exatamente paraa experiência do dev, se é dentro do grillm e ou em algum outro formato, tipo antes de começar a implementar, ter de fato esse plano de rollback ali, né, como critério de definition of ali da da implementação, né?

  
  

### **00:04:25**

  

**Daniel Gonçalves:** Então,

**Rodrigo Silva De Carvalho:** Uhum.

**Daniel Gonçalves:** ainda não tá incorporado em RS, mas já temos essaidade de texto. Так.

**Rodrigo Silva De Carvalho:** Eh, ia perguntar alguma coisa, esqueci. Bom, enfim, se eu tiver alguma coisa aí, Manoel, para complementar. esqueci completamente.

**Manoel Jose De Freitas Neto:** Não, pior que eu não tenho não. A gente, eu acabei não tendo tempo para olhar isso daí lá para outras outras questões, mas aí foi exatamente isso que o Dani falou mesmo.

**Rodrigo Silva De Carvalho:** Eu só tô na dúvida, Daniel, se ao aplicar isso no Harners ou disponibilizar, né, criar essa capacidade ali, eh, numa primeira fase seria então sugestivo, é isso. O engenheiro poderia fazer uso do plano de Robeck que seria sugerido pelo harness ou por essa capacidade do Harness.

**Daniel Gonçalves:** É, tipo, a ideia não seria bloquear, né? Tipo, pelo menos não pros para todos os fluxos, né? a gente poderia ver se teria alguns cenários tipo, para tornar isso obrigatório. Eu não sei exatamente quais as implicações que seriam caso a gente obrigasse ter esse sempre plano de Rollback ali. Não acho que teria implicações ruins, né? Yeah.

**Rodrigo Silva De Carvalho:** É o plano de Rob deveria ser by the book, né?

  
  

### **00:06:08**

  

**Rodrigo Silva De Carvalho:** Para toda para toda publicação deveria ter um plano de RBEC. Se é a realidade de todos os times, eu não sei, mas na prática, na essência deveria ter. Eh, o fato de usar ali o, como é que é o nome da capacidade? Babysit, que quebra em todos, em vários PRs, né? Isso dificultaria o o Hbec ou ajudaria inclusive?

**Manoel Jose De Freitas Neto:** Não, não é o benefit, é o, é o próprio plano mesmo. Mas eh eu entendo que eu entendo que ajudaria, mas você falando agora, Rodrigo, me me vem a cabeça que o processo de rouback ele fica mais complexo, porém ele fica mais porém ele fica e o processo de quebrar em slimes.

**Rodrigo Silva De Carvalho:** Угуm.

**Manoel Jose De Freitas Neto:** Então ele meio que simplifica o rollback, porque eu posso voltar voltar a versão ali e aí ele e ele volta, ele volta só aquele primeiro pedaço, ele não volta tudo. Mas eu entendo que a governança desse desse plano vai ser mais difícil desse plano de Robert. Você deu para entender o que eu tô querendo dizer? que assim, a steack você pode fazer ela de duas formas, uma você pode criar, uma você pode fazer o fazer o ela como um só.

  
  

### **00:07:47**

  

**Manoel Jose De Freitas Neto:** Então você pode mergear ela como uma stack só. Então ela tem a base do primeiro PR, segundo PR, enfim. E também você como também você pode beijar um por um. Eu confesso que eu não sei qual seria a melhor forma de de fazer isso, de fazer o processo de rollback com o Specto. Preciso preciso pensar nisso.

**Rodrigo Silva De Carvalho:** É porque se ele se ele for criar um plano de RBC para cada um dos pers que ele segmentou.

**Manoel Jose De Freitas Neto:** É que acontece teoricamente, se eu tiver,

**Rodrigo Silva De Carvalho:** Угуm.

**Manoel Jose De Freitas Neto:** digamos que eu tenha uma fitway com cinco, com cinco PRs dentro de uma stack, eu posso subir, eu posso, eu posso fazer, eu posso fazer o PR número cinco, ele vai fazer, ele vai ser elergiado primeiro PR número C. Vai então o PR número 4 vai receber as funcionalidades de cinco, o três e assim por diante até chegar no base que o quando o base inteiro tiver vai tá tudo certo. M. E aí, dado isso, eu acho que a gente tem como configurar a stack desta forma, como também tem como configurar a stack da forma de eu tenho cinco PRs, eles são uma stack porque eles são logicamente unidos, mas cada um vai direto para mim, então cada um passa pelo processo de de interpl

  
  

### **00:09:26**

  

**Rodrigo Silva De Carvalho:** Entendi.

**Manoel Jose De Freitas Neto:** Esse eu acho que ficaria mais complexo,

**Daniel Gonçalves:** Eu acho que não precisaria ser

**Manoel Jose De Freitas Neto:** basicamente tudo.

**Daniel Gonçalves:** assim, eh, porque pensando, o plan, ele quebra em PRs menores, mas a entrega são aqueles cinco PRs, o que é o cdio do gira, aquele aquela implementação ali, né? Então me parece que esse primeiro caminho,

**Manoel Jose De Freitas Neto:** Так.

**Daniel Gonçalves:** né, tipo, eh, beleza, quebramos em cinco, fizemos review de todos os cinco, validamos, na hora de subir sobe um, sabe, como se fosse uma fat brand, alguma coisa do tipo ali, sabe?

**Rodrigo Silva De Carvalho:** Até porque no fluxo de Gemmude isso seria um problema, porque pensa assim, para cada PR que o cara tá submetendo é uma GMood pra gente,

**Manoel Jose De Freitas Neto:** Mas aí,

**Julia Campos Torres Lage:** E

**Manoel Jose De Freitas Neto:** mas aí uma dúvida nisso daí.

**Rodrigo Silva De Carvalho:** ele ia pedir, pode falar.

**Manoel Jose De Freitas Neto:** E aí é uma dúvida mesmo. A a cada PR é uma gem, é uma GM, mas eu entendo que uma Gmude, ela só deveria ser uma Gmude quando ela de fato manda um pera produção.

**Rodrigo Silva De Carvalho:** Isso é o PR para master.

  
  

### **00:10:42**

  

**Manoel Jose De Freitas Neto:** Isso. Então é, não. Então, nesse caso, tudo bem, porque o nesse caso o segundo a segunda forma que eu falei ali de cinco pers, esses cinco ir para produção, aí seria o problema de fato. Mas se um se esses cinco pera produção, aí tá tudo bem.

**Rodrigo Silva De Carvalho:** Não sei se eu entendi não. Угуm.

**Manoel Jose De Freitas Neto:** Sabe que é o seguinte, é é isso que eu falei, tipo, se eu tenho uma uma funcionalidade e ela vai ser quebrada em cinco PRs, eu posso tanto fazer com que esses cinco PRs cada um vá para master individualmente ou na stack inteira, né? Como cada esses PRs forem um PR em cima de em cima da da sua

**Rodrigo Silva De Carvalho:** Tudo

**Manoel Jose De Freitas Neto:** própria brint. Então é, eu vou ter a master e aí eu vou ter o PR, o PR1 que aponta pra master. Aí eu vou ter o PR2 que aponta pro PR1 e aí eu vou ter o PR3 que aponta pro PR4. Esse eu tenho uma escadinha. Quando eu quando eu mergiar um por um, eu vou ter um um único um único PR que vai pra master.

  
  

### **00:11:52**

  

**Rodrigo Silva De Carvalho:** que você tá falando é abrir uma feiture brand e mergeando cada PR. E depois o único PR para master. Mas aí isso depende do engenheiro fazer. Não tá no plan ou tá?

**Manoel Jose De Freitas Neto:** Não, hoje não tá no hoje não. Hoje a gente precisaria modificar. Hoje abre um PR para os cinco PR vão paraa master dia. Só que aí você tem aí, você tem a gente até corrigiu um bug agora recentemente que se a ideia é que a ideia da steack na verdade é que você revise os PRs de forma individual,

**Rodrigo Silva De Carvalho:** Mhm.

**Manoel Jose De Freitas Neto:** mas esses cinco pers eles vão eles vão como só para para sabe?

**Rodrigo Silva De Carvalho:** Ou seja, eu deveria aceitar a revisão, mas eu deveria emergar uma vez só.

**Manoel Jose De Freitas Neto:** Todos de todos de forma única. Quando você cria ali no cria a stack ali, você quando toda a stack tá tá mergiável e aparece o botão mergiar stack. E aí esse esse mergar stack eles eles transformam, o próprio Git transforma esse stack num P só como se fosse, né? E aí manda para master tudo de tanto que é gerado só uma uma versão de uma release com todo

  
  

### **00:13:23**

  

**Rodrigo Silva De Carvalho:** Bom, então em teoria na na prática não vai mudar, então fluxo de mude vai funcionar que ele só vai entender como gemmood e o o PR para master.

**Manoel Jose De Freitas Neto:** né? Exato. Porque cada comite tá referenciando o PR direto. Eu vou eu vou confirmar direito isso daí. Eh, eu sei que funciona assim, mas eu não, mas hoje a gente não bloqueia as pessoas de de mergiar um PR que tá lá no quinto, o quinto PR, sabe? E exclusivamente só o quinto PR.

**Rodrigo Silva De Carvalho:** Uhum.

**Manoel Jose De Freitas Neto:** E aí a gente precisa entender isso daí.

**Rodrigo Silva De Carvalho:** É. E aí eu entendi o ponto do Daniel, que eu para mim de fato a conclusão dos cinco PRs é a entrega de valor. Mas se, como o Manuel falou, for permissível mergiar um dos PRs intermediários de maneira individual e aquilo eventualmente tiver um efeito colateral em PRD, eu deveria conseguir reverter isso com o plano de RBAC. Então é o tradeof, né? Ou a gente não deixa em merger individual e aí precisamos entender quais seriam os impactos. Ou ao fazer o merge de um PR individual, ele prevê uma sugestão de plano de Robback.

  
  

### **00:14:49**

  

**Manoel Jose De Freitas Neto:** É,

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** é por isso que eu falei.

**Daniel Gonçalves:** mas é,

**Manoel Jose De Freitas Neto:** Desculpa de falar.

**Daniel Gonçalves:** mas é porque assim, eu acho que eh beleza, tem cinco Pzcad os e depois na hora de emergir a gente emergia só. Aí lá em produção a gente descobre de alguma forma que é o quarto PR daquela steack que avacalhou ali em PROG, mas a gente não precisa voltar somente ela, né? Tem que voltar aquela aquela stack de implementação toda. Em algum momento pode ser que se a gente tiver que refazer parte daquilo ali, talvez a steack inteira invalida, sabe?

**Manoel Jose De Freitas Neto:** Aí tem duas visões isso daí que você falou, Dan. A primeira é pelo se você mergeia um PR, digamos três ao invés do um em dois, o próprio GitHub para você mergear o restante até um 4 e5, você precisa fazer um rebase do de toda a sua stack. Então você precisa deixar assim a stack ela não vai paraa produção sem ela se tudo tá atualizado. Ela não não o o gate não deixa, sabe? Então eh o que que acontece? Se você mergiar o PR3 e ele quebrar, ele vai quebrar mais rápido e aí você consegue reverter isso também de forma mais rápida, sabe?

  
  

### **00:16:14**

  

**Manoel Jose De Freitas Neto:** Eu

**Rodrigo Silva De Carvalho:** É, eu acho que vai gerar mais complexidade.

**Manoel Jose De Freitas Neto:** falei, deixa simples por um lado, mas a governança disso é bem pior.

**Julia Campos Torres Lage:** Só não entendi uma coisa, se a gente tem como se fosse cá dos peres, por em qual situação seria necessário alguém fazer um um merge do quinto, por exemplo, sozinho sem depender dos outros

**Manoel Jose De Freitas Neto:** Não é nem não é nem uma situação, mas é um descuigo, por exemplo. Eh, a pessoa não viu, ela olhou e ela não viu o PR, não viu a ST porque até porque ainda tá em ainda tá em 3.000. E já até aconteceu comigo de eu tá criando ainda os PRs, eu já eu olhar ali, caramba, poxa, já vou poder meiar. E aí quebrou o Harnas completamente, porque eu bejeei tudo de uma vez.

**Julia Campos Torres Lage:** Eu tô eu tô perguntando porque pensando nessa pergunta a gente consegue saber se poderia, se deveria ou qual que é o impacto de bloquear ou não, porque eu entendo que se a gente tem um processo que ele quebr várias etapas e na prática você só tem a entrega completa se se você juntar todas as etapas, né? Então eu tô entendendo que existe essa possibilidade hoje e que quando acontece essa possibilidade é por um gosto responder, né, por um descuido, enfim, mas é uma coisa que as pessoas precisam ter para funcionar o processo.

  
  

### **00:17:54**

  

**Julia Campos Torres Lage:** Então, pensando num num plano que funcione, né, deveria ser bloqueada essa opção. Exatamente. Para evitar um erro humano mesmo.

**Manoel Jose De Freitas Neto:** He. M.

**Julia Campos Torres Lage:** Mas eh entendo que é tudo muito conversado, né, para as pessoas não entenderem o porquê, não vai poder, enfim.

**Rodrigo Silva De Carvalho:** É, se não é um cenário por necessidade, se é só para facilitar a revisão, por exemplo, porque um PR aberto por pelo por IA, normalmente ele cria um PR gigantesco com um número de arquivos absurdos para revisar, eh, não tem muita necessidade, né, do cara conseguir aprovar um PR intermediário. Ja.

**Manoel Jose De Freitas Neto:** Mas, mas assim, é uma outra coisa que eu tô que eu venho pensando que O o a gente já tem o processo, o PR independente ele só vai ser aprovado, ele só vai serado caso aprovado, que é isso aí que você falou. Teoricamente a gente só vai neergiar a este inteira porque a pessoa que vai aprovar o packelad, ele vai ter que analisar todos os PS. Ele vai ter que aprovar todos. ele ainda vai continuar tendo reprovar todas as experiências.

  
  

### **00:19:16**

  

**Manoel Jose De Freitas Neto:** Então eu imagino que a gente agora pensando pensando nisso, eu acho que esse problema vai ser menor, vai ser menor porque é porque de qualquer forma a pessoa vai ter que aprovar todos os PRs e só vai beijar tudo de uma vez.

**Julia Campos Torres Lage:** Mas o fluxo de emude ele vai acontecer só quando houver o PR que vai direto para pra produção, né? E não na nas cinco etapas. Então a gente já não teria um problema de gargala ali da, enfim, de aprovação se fosse,

**Manoel Jose De Freitas Neto:** É, a gente teria que testar isso daí para não sei.

**Julia Campos Torres Lage:** tá?

**Manoel Jose De Freitas Neto:** Seria interessante a gente criar uma usar, fazer os dois, criar um agora da forma como tá hoje, criar uma um stack desse jeito, sabe? Só pra gente testar o o que é que vai acontecer.

**Julia Campos Torres Lage:** Sim, super válido. M.

**Manoel Jose De Freitas Neto:** Pode ser que nem aqueles testes lá que a gente fez de comit vazia, enfim.

**Rodrigo Silva De Carvalho:** Boa. E aí, Daniel, só para te trazer um pouco de visibilidade, por que que a gente tá tocando nesse assunto? Por que que a gente tá trazendo vocês, apesar da gente ter falado um pouco na reunião passada?

  
  

### **00:20:47**

  

**Rodrigo Silva De Carvalho:** Mas a companhia começa a tomar um posicionamento diferente, assim, o Harn que era algo propositivo no começo, né? Agora vai começar a ser o direcionamento como uso e não mais como uma

**Daniel Gonçalves:** M.

**Rodrigo Silva De Carvalho:** sugestão. E aí o seu comentário na última agenda da aderência só de 25% e tudo mais, gerou outras provocações. A gente tem outros fórunos aqui com outras lideranças. Então a proposta é instruir os times cada vez mais para fazer uso. Então uma coisa leva a outra, né? A gente evolui o processo de mudança, eh aumenta a aderência. Não sei o quanto Manuel compartilhou com você, mas a gente vem trabalhando no material aqui de playbook para uso da IA nos times e aí já quer colocar como base o harness também. Então a a ideia é provocar cada vez mais o uso e tentar cercar ali dentro essas possibilidades de guard rails. E aí Júlia, outro ponto, eu tô doido para rola o processo de G muito com os outros times, mesmo que a gente ainda não tenha isso, tá? Porque a gente tá esbarrando em outros problemas assim de publicações que ninguém sabia que subiu, o engenheiro foi lá e fez, enfim.

  
  

### **00:22:01**

  

**Manoel Jose De Freitas Neto:** M.

**Julia Campos Torres Lage:** Так.

**Manoel Jose De Freitas Neto:** Tivemos alguns poppers disso daí,

**Julia Campos Torres Lage:** Você fala,

**Manoel Jose De Freitas Neto:** não foi?

**Julia Campos Torres Lage:** você fala de fintec mesmo,

**Rodrigo Silva De Carvalho:** Sim.

**Julia Campos Torres Lage:** né? Para virar para todo mundo começar,

**Rodrigo Silva De Carvalho:** É, não para todo mundo, mas pelo menos assim, com os meus times aqui para garantir que o fluxo tá funcionando e que a gente já tem oportunidade de melhoria,

**Julia Campos Torres Lage:** né?

**Rodrigo Silva De Carvalho:** eu super topo.

**Julia Campos Torres Lage:** Tá, eu tenho uma reunião amanhã, eh, hoje é quinta, né? É, eu tenho uma reunião amanhã para falar sobre,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** enfim, esses projetos e andamento e tal. Eu vou levar isso porque eu entendo que começando pelos times que estão com você é o impacto até menor assim, você já tá por dentro desde o início, então é um ótimo modelo inclusive pra gente começar pensar do lado da CINTEC.

**Rodrigo Silva De Carvalho:** Sim,

**Julia Campos Torres Lage:** Então eu vou levar isso para Idamar, pro Mateus e aí eu te dou um no chat.

**Rodrigo Silva De Carvalho:** tá bom. Combinado.

**Daniel Gonçalves:** Mas aí eu tô com dúvida, Júlia.

  
  

### **00:22:51**

  

**Daniel Gonçalves:** Tipo, se a gente incorpora essa documentação do rollback ali no e tal, a gente tem que ativar ou desativar isso para para quem for usar ali para fazer alguma coisa.

**Julia Campos Torres Lage:** Ah, é, eh, nossa, você fez uma uma ótima observação. O ele tá implementado para para as duas ordens, acredita eh fintec e Ah,

**Rodrigo Silva De Carvalho:** Sim.

**Julia Campos Torres Lage:** tá. É, então hoje o novo fluxo ele roda só na ORG SCD, então não tá, então se a gente, enfim, atualizar o Rens para eh usar nas duas, né, se ele já vai automático para as duas quando vocês fizerem alteração, a gente teria um problema mesmo.

**Daniel Gonçalves:** Não, mas é porque o Harness ele teria o Harness ele ele teria o plano de Rob,

**Julia Campos Torres Lage:** Mas eu não sei que é outro problema.

**Daniel Gonçalves:** né? o arquivo ali.

**Julia Campos Torres Lage:** É, não impactaria não, porque só não ia acontecer o fluxo de aprovação, enfim, validação do do Git ali em relação ao que a gente implementou.

**Rodrigo Silva De Carvalho:** M.

**Julia Campos Torres Lage:** Não tem nenhum problema de fato não. Mas hoje o que a gente trouxe para vocês do fluxo em si,

**Daniel Gonçalves:** Угу.

**Julia Campos Torres Lage:** eh, que a gente acrescentou as aprovações, as validações lá, eh, do robácil, ela acontece só para scb e aí a nossa expectativa é virar assim, igual o Rodrigo trouxe, mas eh vamos começar a pensar nisso agora, por uma questão ali mais cultural mesmo,

  
  

### **00:24:19**

  

**Julia Campos Torres Lage:** enfim, e analisar o impacto, né? Mas eu eh a gente quer muito virar para todo mundo.

**Daniel Gonçalves:** Beleza.

**Julia Campos Torres Lage:** É mesmo não teria impacto não. Mas beleza. Eh, tá. Eu acho assim, não sei se é possível, tá? Eh, aí Daniel e Manuel, se se a gente conseguisse testar, né, igual o Manuel trouxe essa ideia de testar o Has usando da forma que tá hoje, ver o que que a gente encontraria aí de problemas pra gente poder saber onde a gente ataca de fato, qual seria a melhor solução. Aí essa agenda tá quentenal, então na semana que vem não tem, na próxima a gente teria aí se vocês conseguirem nesse prazo, trazer algum algum update pra gente.

**Manoel Jose De Freitas Neto:** Pode deixar.

**Daniel Gonçalves:** Beleza.

**Julia Campos Torres Lage:** Se por acaso vocês conseguirem antes dos 15 dias e for fatível, a gente puxa uma agenda só para olhar isso, mas senão a gente espera até a próxima.

**Daniel Gonçalves:** Entendendo se a gente conseguiu rodar um um teste ali, validar, a gente pode mandar no canal ali também. Rodrigo adicionou também,

**Julia Campos Torres Lage:** Beleza. Ótimo.

**Rodrigo Silva De Carvalho:** Se tiverem dúvidas também podem mandar ali pra gente ir fazendo uma cinc.

**Julia Campos Torres Lage:** Isso.

**Daniel Gonçalves:** tá?

**Julia Campos Torres Lage:** Boa. O Wagner me respondeu aqui, ô, ô, Rodrigo, que até semana que vem ele ele fecha o formulário. Na verdade, ele já até me mandou uma primeira versão aqui, pediu para eu validar. Aí eu vou parar um tempo amanhã para validar e aí na próxima semana a gente já deve ter o formulário criado para eu poder testar.

**Rodrigo Silva De Carvalho:** Tá bom, combinado. Fechou.

**Julia Campos Torres Lage:** Que é isso?

**Rodrigo Silva De Carvalho:** Obrigado pelo apoio, pessoal.

**Daniel Gonçalves:** Beleza.

**Manoel Jose De Freitas Neto:** Valeu, gente.

**Rodrigo Silva De Carvalho:** Valeu. Até mais.

**Daniel Gonçalves:** Só

**Rodrigo Silva De Carvalho:** Falou. M.

  
  

### **A transcrição foi encerrada após 00:26:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
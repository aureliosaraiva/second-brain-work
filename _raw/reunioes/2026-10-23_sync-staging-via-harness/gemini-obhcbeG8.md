# **ð Observações**  

 out. 23, 2026

## **Sync - Staging via harness**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [Sync - Staging via harness](https://calendar.google.com/calendar/event?eid=NWw3c3Mxb2U2YTIyNjlmZmNhOXRsZ2gwMTMgbWF0ZXVzLmNhc3Ryb0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?usp=drive_web&tab=t.c9g495n2z488) 

  
  

### **Resumo**

Testes do preview em R e definição do takeover e decisão sobre o lock em stage  
  
**Testes e Conceito Takeover**  
Avaliação de testes indicou inviabilidade da OpenAI e oficializou o conceito do takeover.  
  
**Decisão sobre o Lock**  
Consenso adotou verificação simples no comando do Harness para checar deploys recentes.  
  
**Testes e Documentação de API**  
PRs sem testes passarão direto e api-docs operará estritamente de forma local.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de verificação leve de staging no Harness** O time alinhou a implementação de uma checagem leve interna no comando do Harness para verificar se o ambiente de staging foi recentemente utilizado por outro desenvolvedor.
  - **Aprovação automática de PRs sem cenários de teste** O grupo definiu que pull requests que alteram apenas cron ou eventos com zero cenários de teste devem prosseguir sem bloqueios ou necessidade de comentários adicionais.

  

## **Arquivada**

  - **Descarte de lock real de staging via workflow** A proposta de utilizar um lock real de staging por variável de ambiente ou alteração de workflow foi descartada devido à complexidade de alteração nos fluxos globais.

  
  

### **Próximas etapas**

  - \[The group\] Revisar documento: Revisar as atualizações feitas no documento de design de takeover por Mateus Teixeira Castro.
  - \[Manoel Jose De Freitas Neto\] Enviar lista de remoções: Enviar para Aurelio Saraiva a lista dos componentes e configurações que o Harness instalava nos repositórios para remoção.
  - \[Aurelio Saraiva\] Remover instalações Harness: Executar o processo de remoção dos itens instalados pelo Harness nos repositórios, preservando comandos customizados criados pelos times.

  
  

### **Detalhes**

**Contexto e Testes do Preview no R**: Mateus Teixeira Castro relatou os testes realizados com o comando takeover para a implementação do preview em R, executando quatro formulários de teste em 11 minutos. O levantamento indicou que a leitura de smoke tests funciona, mas o uso exclusivo da OpenAI como fonte de verdade é inviável, tornando necessário considerar os contratos pelas anotações do MEC e VTO. Adicionalmente, a feature de deploy está sendo desativada, oficializando o comando para aprovar deploy pendente no gate ([00:00:03](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.ygmoa3cv7ark)).

-----

**Definição do Conceito de Takeover para o Ambiente de Stage**: Aleff Alves Porto, Manoel Jose De Freitas Neto e Mateus Teixeira Castro discutiram o funcionamento do takeover, definindo-o como a subida da branch de um PR específico em um ambiente de stage compartilhado, de forma que o stage funcione como um espelho da branch em teste em vez de um espelho direto da branch principal ([00:03:52](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.i4o5zcnrne7b)).

-----

**Decisão sobre o Bloqueio (Lock) no Ambiente de Stage**: Mateus Teixeira Castro apresentou o problema da ausência de bloqueios em stage e propôs duas opções: o lock real via variável de ambiente/label e o lock light verificado internamente pelo comando do Harness. Manoel Jose De Freitas Neto argumentou que o lock real exigiria modificações complexas nos fluxos de trabalho da foundation, apoiando a alternativa do lock light ([00:01:25](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.gfzosumxf527)) ([00:06:28](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.rvzxcu97pj8)). Daniel Gonçalves questionou se o lock geraria impactos em cenários de inner-source com alta concorrência ([00:08:40](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.gko5rosodi79)). Aurelio Saraiva pontuou que o GitHub já possui mecanismos nativos de concorrência e que inserir travas rígidas geraria microgerenciamento e complexidade desnecessária para os times, recomendando que os próprios times gerenciem a comunicação ([00:12:37](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.7dfy7q9vdbaf)). O consenso final foi adotar uma verificação simples no comando do Harness para checar se há um deploy recente de outra pessoa, mantendo a comunicação ativa entre as equipes ([00:07:44](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.9i2jruym0w31)) ([00:14:58](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.yjuk3q44uduy)).

-----

**Cobertura de Testes para PRs sem Cenários de Teste**: Mateus Teixeira Castro levantou a questão de PRs que modificam apenas cron jobs ou eventos e passam com status de saúde 200, mas contam com zero cenários de teste ([00:19:16](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.b18iw2dpd66h)). Mateus Teixeira Castro sugeriu exibir um status inconclusivo ou veredito separado ([00:20:33](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.849cp8ta0r66)). Manoel Jose De Freitas Neto argumentou que, na ausência de testes, o processo deve prosseguir normalmente sem exigir comentários adicionais para evitar o consumo excessivo de tokens e código ([00:22:10](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.kxwy8v9o2uhl)). Ficou decidido que esses PRs passarão direto sem a necessidade de geração de comentários extras ([00:23:36](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.i4tafg9ichm4)).

-----

**Restrição da Documentação de API e Limpeza de Repositórios**: Aurelio Saraiva determinou que a ferramenta api-docs deve operar estritamente de forma local, sendo bloqueada em todas as camadas de stage e produção, e que a obtenção da documentação deve ocorrer por meio do arquivo YAML salvo no projeto ([00:23:36](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.i4tafg9ichm4)). Além disso, Aurelio Saraiva e Manoel Jose De Freitas Neto alinharam que o processo de remoção de instalações do Harness nos repositórios abrangerá apenas os componentes instalados pela própria ferramenta, preservando os comandos customizados criados pelas equipes ([00:24:56](https://docs.google.com/document/d/1b23fkNP-VCmibKs7mBnFS3AngrUCVdUD6fLobhcbeG8/edit?ouid=108913238464406425154#heading=h.63f4enypejhf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=v05SKslS5ZxNifqiFZPYDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 23, 2026

## **Sync - Staging via harness - Transcrição**

### **00:00:03**

  

**Mateus Teixeira Castro:** Agora tá. Então, eh, essa semana fi responsável ali por pegar ali a questão do do preview e tal e a gente foi tendo umas discussões sobre isso. A gente viu para fazer isso no no R. Então, contexto feito que eu fiz, eh, o takeover por comando, eu consegui rodar ele. Então, rodei no colete uns quatro forma de contestar, tem 11 minutos para isso. Eh, smoke de leitura só pelo que convidou que a gente consultou, funciona. Era uma coisa que a gente tinha um levantamento que a gente tinha feito para ver se conseguia fazer. Eh, e aí o pessoal tinha falado para utilizar o o openi. Os repositórios como como fonte de verdade. E aí, eh, eu testei e vi que isso não dá para usar, só ele como fonte. Então, os aud do contrato pela pelas anotações do MEC, do VTO, o deploy, uma feature, a deploy feature vent tá sendo desativado, então tá no oficial para ver se ficaria o comando aprovar o deploy pendente no gate.

  
  

### **00:01:25**

  

**Mateus Teixeira Castro:** B essa semana ali o AC2, os dois repositórios que eu testei ali, que tem homeque é repositório de homem ali, e um repositório de collections. Eh, então deu 18, 19 cenários viram viram get, porque isso fica baixo do recorte também. A recomendação do estudo é fazer o MVP ser o takeover da branchmais health e o tipo do contrato smock com cenário e opção. Eh, então a decisão, a primeira decisão ali foi lock stage. Hoje sem lock, o comando mostra o último deploy do do gate e confere depois no SHAali para antes do o smoke, antes e depois do smoke para alteração.

**Daniel Gonçalves:** Isso aqui que você tá falando é tipo eh,

**Mateus Teixeira Castro:** E aí é uma decisão que a gente tinha que tomar

**Daniel Gonçalves:** lendo pelo Oi,

**Mateus Teixeira Castro:** agora. O que a gente tinha que fazer sobre a questão do lock agora?

**Daniel Gonçalves:** É, mas é que você tá lendo o design document ou você tá

**Mateus Teixeira Castro:** Não tenho só um um resumo aqui só para poder poder me

  
  

### **00:02:35**

  

**Daniel Gonçalves:** Ah,

**Mateus Teixeira Castro:** seguir a linha aqui para não levar demais aqui.

**Daniel Gonçalves:** a boa.

**Mateus Teixeira Castro:** Então tem tomar duas decisões hoje ali que é o lock de stage. Então hoje no design não tem lock. E comando mostra o último deploy do gate ali e confere o SH ali antes e depois do smoke. Então teria que escolher ali se fica assim, apesar e a pessoa avisa o time ou deve ali avisa o time quando for rodar ali o o o takeover ali para rodar em stage. Ou a gente faz um um lock light ali comando, reúover do último agora. Se for recente de outra pessoa justamente a gente não tem que ficar reutilizando ali toda vez que subir ali, subiu o subiu o lock de stage para stage e ou lock real que é uma lei que label variável de ali. E aí vira a 10ma execução. Isso no caso isso com isso traria então talvez o V. Que que vocês acham? Qualquer os pontos ali para fazer aqui.

  
  

### **00:03:52**

  

**Aleff Alves Porto:** Eh, eu não, eu não não peguei o arquivo do document ali que eu tava sem acesso, mas o takeover ele

**Daniel Gonçalves:** Ei,

**Manoel Jose De Freitas Neto:** morreu.

**Aleff Alves Porto:** morreu. Voltei, voltei.

**Daniel Gonçalves:** é, parou no tipo takeover.

**Manoel Jose De Freitas Neto:** Voltou.

**Aleff Alves Porto:** Tá.

**Mateus Teixeira Castro:** Take cover ali.

**Daniel Gonçalves:** Alguém tem covor você?

**Aleff Alves Porto:** Ô, aqui choveu para caramba no Mas voltando ao assunto, tipo, o Take cover, ele é o merge para stage. Hum.

**Mateus Teixeira Castro:** É, é não é seria subir a branchde um PR no stage compartilhado, no lugar. Em vez de subir a main stage,

**Manoel Jose De Freitas Neto:** Sì.

**Mateus Teixeira Castro:** subiria a branch do PR, do paralít pode ser stage a visão errada também. De quiser botar aí

**Aleff Alves Porto:** Tipo, seria subir o ambiente de stage com a com a branchem questão.

**Mateus Teixeira Castro:** isso então ficou que o o ambiente stage é o ambiente do tá ali rodando, talvez até a main ali. Então eh fica como se fosse um espelho de produção.

  
  

### **00:05:11**

  

**Mateus Teixeira Castro:** Então a ideia seria ter o em vez de stage ser o espelho da M, seria stage começaria a ser a branch para ter sendo testada ali.

**Aleff Alves Porto:** Beleza, pode seguir, entende? M.

**Mateus Teixeira Castro:** E aí o que o comando que a gente tem que definir é eh o que o comando faz é se vai aprovar esse depó quem que aprova isso, se a pessoa se é o dev que tá ali. E você espera subir do smoke de leitura. ou se ou se a gente deixa o lock real ali, se realmente deixa escravado ali. São essas decisões que a gente tem.

**Manoel Jose De Freitas Neto:** Ô, ô, velho, tem como compartilhar uma tela aí? Porque eu já esqueci quais são as decisões. Você acabou de falar, mas eu esqueci as decisões que a gente precisa tomar. Peço até mil desculpas aí, velho.

**Mateus Teixeira Castro:** De boa, mano. que eu vou decidir aqui. Então hoje teria que tomar essa essas duas aqui que a gente tem essa e essa.

  
  

### **00:06:28**

  

**Manoel Jose De Freitas Neto:** Eh, primeira, primeiro, deixa eu perguntar o que, como é que é esse, como é que tá assim? Tá, eu entendi o lock agora. Eh, vamos lá. esse lock real, que é o label, a variável de ambiente, que é o que eu coloquei lá, eu acho que a gente não vai conseguir fazer, porque isso daí envolve mexer no workflow. A gente até pode desenhar, pode mexer ali, mas tem que alinhar com com alguém de foundation, porque isso aí mexe no workflow de todo mundo. Acho que é uma, eu acho que é o melhor caminho, tá? Mas eu acho que a gente não vai conseguir fazer assim. Bate. Pronto. Esse lock lightando recurso esse último deployment for recente e de outra pessoa. Eu acho legal. Eh,

**Daniel Gonçalves:** Amin.

**Manoel Jose De Freitas Neto:** só que tem que entender se é o comando do harness ou é o comando comando mesmo do do deploy.

  
  

### **00:07:44**

  

**Manoel Jose De Freitas Neto:** Porque isso é importante pra gente pra gente falar. Se for o nosso comando do Harness,ele tá, eu acho que é legal, eu acho que funciona porque ele vai conseguir ver a úa a última lá.

**Mateus Teixeira Castro:** Так.

**Manoel Jose De Freitas Neto:** Eh, e esse e o fica assim, é, já tá assim. Esse essa a já é assim, sabe? O o o a pessoa já pessoa, o Dev já avisa o time. Então tá certo, mas eu acho que a gente pode ir para esse locklight aí,

**Mateus Teixeira Castro:** É,

**Manoel Jose De Freitas Neto:** por esse locklight aí.

**Mateus Teixeira Castro:** é, tinha feito o desenho até com ele aqui antes, então só no Harness, né? Não muda nada nas plataformas. E aí era só, seria só uma checagem dentro do segundo passo, que também até um ponto que tem aqui, que é o nome que vai verificadíssimo. Eu deixei como aqui embaixo, daí quando eu harness stag, então a como é que ficaria a chamada?

  
  

### **00:08:40**

  

**Mateus Teixeira Castro:** Acho que tá tá aqui, mas assim, ficaria como harness stage. Então se isso ficaria provavelmente ficaria dentro do do harness ali, né? Команд.

**Manoel Jose De Freitas Neto:** Certo. Então é um comando. Nossa, tá? Fala aí, fala aí.

**Daniel Gonçalves:** Pode, pode concluir aí.

**Manoel Jose De Freitas Neto:** Não, não, não é,

**Daniel Gonçalves:** Eu

**Manoel Jose De Freitas Neto:** é só, eu só tava confirmando que era um nosso, era um comando nosso. Então,

**Mateus Teixeira Castro:** Угу.

**Daniel Gonçalves:** tenho uma dúvida sobre o lock, eh, porque assim, agora com I, né, a o Inner Sócing ele fica muito mais democrático, né, tipo uma pessoa por apesar de ainda existirem eh repositórios com de owners específicos, né? Tipo, a time de communication tem aquele eh leque de repositores, collections, tem aquele outros tem outros. Eh, só que aí, tipo, às vezes o innering ele vai acontecer, né? Por mais que precisa de uma approve do cod, né? Entendendo?

  
  

### **00:09:45**

  

**Daniel Gonçalves:** E para repositórios que acabam recebendo muito, muita contribuição ao mesmo tempo com um repositório que é muito core, alguma coisa desse tipo. Eh, vocês acham que o lock ele deveria se manter, tipo, ter a mesma regra ou isso poderia ser um problema eventualmente? Não sei assim.

**Manoel Jose De Freitas Neto:** Eh, eu acho que a gente ainda não tem esse cenário, saca, Dan. Eh, eu, eu sei o que você tá falando, mas eu acho que a gente ainda não tem hoje esse cenário, não. Isso até mesmo inner sources, quando a gente pega um outro time que tá tocando um que tá falando lá com o time, com o primeiro o time o time responsável, né, geralmente tem uma tem um certo cuidado, mas justamente por isso que eu acho que é interessante esse locklight também. que ele vai tipo recusar a fazer o takeover. assim, a pessoa sempre vai poder fazer isso eh eh via Kit Hub mesmo, né, normal, sem passar pelo rádio.

**Aurelio Saraiva:** Gente,

**Manoel Jose De Freitas Neto:** Mas eu acho que hoje E aí, Or?

  
  

### **00:10:59**

  

**Manoel Jose De Freitas Neto:** Mas eu acho que hoje tá tá mais tranquilo.

**Daniel Gonçalves:** Uhum. É, tipo, não é a realidade, mas também eu acho que essa parte do lock soft aí vai ser a gente vai estar mais preparado para esse cenário, né, do quando rolar um inersol assim ou esse tipo de coisa, né?

**Manoel Jose De Freitas Neto:** Uhum. aqui foi foi até legal o horário o horário chegar, a gente tá discutindo aqui essa como é que a gente poderia fazer um lock de staging ali, não um lock específico, tá? Mas ver barrar pessoas barrar um outro deve de barrar primeiro barrar o comando ou deterministicamente barrar o o workflow de exercíado. Eh, aí tem essa, o seu, se o Mateus quiser explicar melhor, tem essas duas, tem chegamos esses dois pontos aí que é esse lock light, que seria um uma verificação ali no no comando de no próprio comando do harness, se ele já teve algum deploy ali, se o workflow já foi executado e realmente tem um lock real ali para ela tomar fazer alguma variável, verificar alguma algum alguma label ali dizendo que aquele aquele stage, aquele ambiente tá tá sendo tá sendo executado.

  
  

### **00:12:37**

  

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** nativo não exige nada, tá?

**Manoel Jose De Freitas Neto:** É,

**Aurelio Saraiva:** Não tem,

**Manoel Jose De Freitas Neto:** eu tô ligado.

**Aurelio Saraiva:** não tem como, não tem como controlar isso aí, tá? Eh, o ponto é que vocês conseguem saber quem tá usando o ambiente de stage, né? existe a environment edit stage e vocês podem perguntar para envar editage do repositório qual que é o PR que tá usando ela no momento e aí consequentemente, né, e não necessariamente o PR, ele vai trazer o commit e através do commit eu chego no PR. Qual que é o PR que tá aqui que é a pessoa que tá consumindo?

**Manoel Jose De Freitas Neto:** Ша.

**Aurelio Saraiva:** O problema é como que vocês destravam isso, porque hoje não existe processo para destravar stage. Então é, por exemplo, Mateus vai ali usa eh faz um takeover da stage, ele terminou e deixa ele de quitar, não faz nada. Aí o Daniel vai lá, abre o PR dele, agora ele faz cover, agora sim ele vai sobrescreveu a a o PR do Mateus, né?

  
  

### **00:13:37**

  

**Aurelio Saraiva:** Exceto se o o Alê não merg o PR dele antes, porque aí o PR vai sobrescrever stage de tanto do Mateus quanto do Daniel, independente de quem arbitrariamente, né? Então esse é o cenário que tem aí de de processo, tá? Minha visão, tá? Eu deixaria os times se virarem com esse questão de lock, tá? Eu não traria essa complexidade para cá, porque eu acho que a gente tá entrando muito no eh, cara, é um ajuste muito fino de de assim, isso é microgerenciamento de processo já no do time já, né? E se a gente tivesse recurso decente nativo no GitHub para gerenciar isso é uma coisa, né? A gente não tem, né? A gente vai fazer um monte de gambeta no fluxo para fazer esse microgerenciamento de de stage, sabe?

**Daniel Gonçalves:** A gente vai colocar tipo uma regra de negócio para todo mundo se adequar a um jeito só de fazer as coisas,

**Aurelio Saraiva:** Sim.

**Daniel Gonçalves:** né?

**Aurelio Saraiva:** E a E e a gente tem 300 aplicações.

**Manoel Jose De Freitas Neto:** É, foi uma, foi por isso que eu falei ali que a, a seria meio seria muito, muito mais interessante se a gente fizesse o nosso comando, só verificasse o último depo.

  
  

### **00:14:58**

  

**Manoel Jose De Freitas Neto:** Ly aqui que é esse que é o que o Mateus chamou de lock light ali, porque é o nosso comando, não é tipo, não é stage, não é o github, não é nada, né? É só o comando, o LLM verificando se pode ou não pode fazer o deploy. E aí continua sendo, e eu tenho a opção A, que é o fica assim, que é o que tá hoje, que eu acho que vai acontecer isso aí. Isso aí que você falou, vai acontecer de qualquer jeito. O pessoal vai ter que se vai ter que se vai ter que se comunicar. Eu

**Mateus Teixeira Castro:** utilizar então L

**Manoel Jose De Freitas Neto:** não, eu não chamaria nem de locklight, tá? Eu chamaria só de tipo verificar se tá com alguém.

**Aurelio Saraiva:** Na verdade serve você roda o comando ali,

**Manoel Jose De Freitas Neto:** Угуm.

**Aurelio Saraiva:** por exemplo, você pode ter o comando do R chamado eh stage takeover, sabe?

  
  

### **00:16:02**

  

**Aurelio Saraiva:** eh que ele vai pegar o PR que tá na própria na própria sessão ali. Eh, tipo, o que que o o que que o comando ele precisa fazer? Ele precisa garantir que todos os testes do passaram de certa forma. Se a branchtá up to date, sabe? Eh, se ela se ela não tiver up to date, ele tem que atualizar ela antes de seguir, tem que esperar rodar os testes novamente para poder chegar até a etapa de stage takeover.

**Manoel Jose De Freitas Neto:** Kom.

**Daniel Gonçalves:** Ah.

**Aurelio Saraiva:** E uma vez que chegou na etapa de stage takeover, né, aí sim, né, o Harne vai dar um comando lá de eh vou vou atribuir stage pro meu pro meu contexto aqui, né? E aí o Harnes vai avisar quando, olha, já tá pronto, você pode testar agora, né? Eh, só que aí antes de executar o comando, né, ele poderia verificar, por exemplo, na na ali na stage, gente, olha só, a stage nesse momento tá sendo usada pelo pelo Manuel. Faz 10 minutos que rolou rolou o deploy.

  
  

### **00:17:08**

  

**Aurelio Saraiva:** Você quer, você ainda quer fazer um takeover ou você quer esperar? Entendeu? assim, poderia ser um negócio muito simples já, porque todo esse processo já é bem custoso já, porque eh como as pessoas estão fazendo muito fluxo de deploy,

**Daniel Gonçalves:** Er

**Aurelio Saraiva:** tá? Eh, cara, toda vez que a pessoa colocar alguma coisa na master, já quebra o takeover. Essa é a realidade, porque tem que estar up to date. Então assim, aí você tem que fazer update na master, aí tem que esperar rodar os test novamente, que é bem lento, rodar build, tudo mais, para depois chegar lá e apertar o botão. Só que aí você faz isso e vai fazer outra tarefa, né? Aí você volta lá, agora eu vou fazer o takeover. p\*\*\*, alguém já fez mer de novo e eu vou ter que refazer.

**Mateus Teixeira Castro:** Não.

**Aurelio Saraiva:** Olha, ó. É o processo chato. Sì.

**Manoel Jose De Freitas Neto:** É, e quando, geralmente quando o pessoal tá vai testar alguma coisa em stage, alguém vai falar em algum canal, segurem os deploys, tá?

  
  

### **00:18:09**

  

**Manoel Jose De Freitas Neto:** Segurem os deploy do R.

**Daniel Gonçalves:** deveria, né?

**Mateus Teixeira Castro:** É,

**Manoel Jose De Freitas Neto:** É,

**Mateus Teixeira Castro:** então nesse caso,

**Manoel Jose De Freitas Neto:** ver.

**Mateus Teixeira Castro:** então nesse caso fica com o time responsável pelo pelo opositório de comunicar ali se vai subir alguma coisa.

**Daniel Gonçalves:** Talvez esse lock do Harness a gente notifica o canal do time, né? do Code daquinho, não sei.

**Manoel Jose De Freitas Neto:** Não, mas é é isso mesmo, cara. É, é, é, é o que eu falei ali no começo, tipo, o comando, ele vai ver se já tem um deploy, se tem alguém lá com deploy lá que pare falou, vai ver se tem alguma, se alguém usando stage, se tiver, ele fala, não vou, não vou usar agora não, porque tem alguém lá usando, mas já deu e tal,

**Mateus Teixeira Castro:** Вот.

**Manoel Jose De Freitas Neto:** enfim.

**Daniel Gonçalves:** Aí se dois pedirem o lock, duas pessoas pediram lock no intervalo de menos de 5 minutos, aí abre uma telinha do Street Fighter.

  
  

### **00:19:16**

  

**Daniel Gonçalves:** Aí quem ganhar, ó, ó, pega

**Manoel Jose De Freitas Neto:** É passa aí pra próxima aí.

**Aurelio Saraiva:** É,

**Mateus Teixeira Castro:** É boš.

**Aurelio Saraiva:** eu eu eh eu não tenho certeza, tá? Mas se eu não me engano, eu acho que enquanto alguém tá fazendo takeover, eh, eu acho que outra pessoa não consegue fazer takeover enquanto não finalizar, tá? Eh, tem uns processos ali de concorrência do próprio Git Hub, não sei se tá aplicado, não deve experiência nessa parte, tá? Mas tem uns controles que a gente faz ali de concorrência, né, para evitar que dois deploy ocorram mesmo simultaneamente. A gente tem isso para master. Eu não tenho certeza se a gente colocou isso para para Stage.

**Daniel Gonçalves:** É, vale conferir também, né? Pode falar o segundo aí, Mateus.

**Mateus Teixeira Castro:** Pronto. Eh, eu verito agora do daqui eh da cobertura de teste, né? Então, o problema do PR que só mexe no se um PR mexer só no cronou no evento, passar com health 200 ali e zero cenário testado.

  
  

### **00:20:33**

  

**Mateus Teixeira Castro:** Então, como que vai ficar de cobertura? zero vai inclusivo, sobre abertura de leitura passou ou ver separado. Ah, passou o smoke mínimo para esses casos, né, que não tem cenário de teste, zero cenários testados. Como que ficaria isso?

**Manoel Jose De Freitas Neto:** para isso daí daí. Ah, tá uma parte, mas tivemos um PR passou. Acho que isso não é suficiente. Esse caso conta completa. Eh, eh, cara,

**Mateus Teixeira Castro:** Ne. M.

**Manoel Jose De Freitas Neto:** eu acho que a gente não, se não tiver nenhum teste, eu acho que não precisa falar, fazer nada, só que é só faz o takeover e já era.

**Daniel Gonçalves:** Tipo, não tem o que validarem, o que bater contra, né, se não tiver um teste Че?

**Mateus Teixeira Castro:** Tipo aqui coberturas, se a gente não deixasse cobertura de um aí, tipo, o comando ia retornar tipo que tá conclusivo. contrato sem contrato contracto intacto com rodoso zero zero cenários de

  
  

### **00:22:10**

  

**Manoel Jose De Freitas Neto:** Так.

**Mateus Teixeira Castro:** cinco e aí mostraria isso, né? O comando ia mostrar de inconclusivoou deixou tipo o veredito separado quando se passou ali smoke mínimo para ele conseguir rodar continuar rodando ali o teste ali, conseguir continuar rodando teste não, né? perde deixaria passar mais cobertura de teste mostrando na meio que na cara do cara falou: "Ó, passou para moto com o app subiu o contrato de tá zero de cinco cenários testados aqui. E aí fica isso. Só pro professor revisor ali ler ali e se e se passar se passou.

**Manoel Jose De Freitas Neto:** Ah, por mim que eu acho que tranquilo, cara. É, é, é que é, é, é, é que o eu eu queria evitar evitar da pessoa ter que de eu ter que postar um um qualquer comentário para gastar menos tokens, sabe?

**Mateus Teixeira Castro:** Tá. Então ficou esse caso só passa então sem precisar pegar gastando com comentário ali.

**Manoel Jose De Freitas Neto:** É porque, tipo, imagina que já vai já vai ter o você já já vai colocar o comentário, o ch o chá do no um o chat do PR no comentário, né?

  
  

### **00:23:36**

  

**Manoel Jose De Freitas Neto:** Aí, pô, vai ter que é muita coisa para é muito código, saca? É muita, é muito comentário. Так.

**Mateus Teixeira Castro:** Uhum. Beleza. Eh, então eu acho que os dois pontos ali,

**Daniel Gonçalves:** Всё.

**Mateus Teixeira Castro:** tá? Eu que já foi.

**Aurelio Saraiva:** M.

**Mateus Teixeira Castro:** Eh, depois aí, eu fiz os ajustes lá no no documento, tá até aqui os ajustes do texto, eh, puder dar uma olhada lá. Já fiz isso. E aí tem esse ligado aqu collections. Acho que isso aqui não vai precisar disso para nós não. A gente não vai fazer ali o takeover. forma real, né, que tava láver realmente como white e então acho que é isso. ali dessas eram essas duas, esses dois pontos aqui.

**Aurelio Saraiva:** O só sobre o o api-docsaí, tá? Isso eh só deveria funcionar local, tá? E não deveria funcionar nem stage nem proje, tá? Então você não vai encontrar isso rodando e nas aplicações que estão exp estão expondo a gente tá

  
  

### **00:24:56**

  

**Mateus Teixeira Castro:** Tá,

**Manoel Jose De Freitas Neto:** É.

**Aurelio Saraiva:** bloqueando em todas as camadas.

**Mateus Teixeira Castro:** tá. Vamos deixar essa sala aqui.

**Aurelio Saraiva:** Então assim, se você quiser a documentação, vai ter que pegar do Yemo que tá salvo no projeto.

**Mateus Teixeira Castro:** Так.

**Manoel Jose De Freitas Neto:** Não, mas já tem um passo ali que que de de remoção do doxe comando aí.

**Mateus Teixeira Castro:** Tom.

**Daniel Gonçalves:** Cara, mas acho que vai ficar legal, hein, essa esse step aí.

**Manoel Jose De Freitas Neto:** Também acho. Pode ficar vai ficar mantendo só de não ter que abrir o Gitub para fazer isso daí. p\*\*\*\*, esquece, não roda o teste, não deixa fincar com problemático.

**Daniel Gonçalves:** Boa.

**Mateus Teixeira Castro:** Temos S.

**Daniel Gonçalves:** Agora a gente tem a retro, né?

**Manoel Jose De Freitas Neto:** Vamos lá.

**Aurelio Saraiva:** Eu vou nessa.

**Manoel Jose De Freitas Neto:** Vai lá,

**Aleff Alves Porto:** Eu

**Manoel Jose De Freitas Neto:** falou aí.

**Aurelio Saraiva:** Descobriu que tava rodando. Minha máquina tava ficando lenta aqui. Tava com 15 sessão do clog aberto trabalhando simultâneo.

  
  

### **00:26:29**

  

**Aleff Alves Porto:** já foi.

**Aurelio Saraiva:** Assim, não devia não deveria ficar lento. A máquina tem capacidade para isso. Aí só que aí eu fui olhar os processos aqui, eu tava com sessões do cloud pendurada.

**Manoel Jose De Freitas Neto:** Tá dando 15 testes.

**Aurelio Saraiva:** É há um mês, né? Máquina, a máquina tava usando 100% do swap, memória swap.

**Manoel Jose De Freitas Neto:** Eita, aí é f\*\*\*.

**Aurelio Saraiva:** Matei um monte de coisa aqui. Aí a máquina, nossa máquina agora ficou rápida de novo.

**Aleff Alves Porto:** Tá pegando fogo aí. M.

**Daniel Gonçalves:** F. para usar o Harnes, mas acho que o Harness ele vai ficar mais pesado do

**Aurelio Saraiva:** Eh, não, deixa sem aí. Beleza. Ô, ô, Manoel,depois só manda para mim lá do negócio do o que que a gente removeu, o que que o harnessinstalava nos repositórios, tá?

**Manoel Jose De Freitas Neto:** เอ Eu aqui ele tudo lá e

**Aurelio Saraiva:** Isso porque isso porque eu vou eu vou fazer o processo de remoção, mas eu vou remover só o que o Hens instala,

**Manoel Jose De Freitas Neto:** tá

**Aurelio Saraiva:** eu vou e o settings de de tudo, né? Eu não vou remover, por exemplo, comandos que o customizado que a galera criou, que senão aí a galera vai eh ficar chateada que removeu um comando do projeto, né, que às vezes era último.

**Manoel Jose De Freitas Neto:** tô ligado. Tá tudo bem, fechou.

**Aurelio Saraiva:** Fechou? Valeu, gente.

**Aleff Alves Porto:** Valeu,

**Daniel Gonçalves:** Valeu,

**Aleff Alves Porto:** valeu. M.

**Manoel Jose De Freitas Neto:** Valeu,

**Mateus Teixeira Castro:** H

  
  

### **A transcrição foi encerrada após 00:28:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
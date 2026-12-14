# **ð Observações**  

 nov. 3, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Gabriel Da Costa Alves Junior](mailto:gabriel.junior@creditas.com) [Samuel Chagas](mailto:samuel.chagas@creditas.com) [Fernando Matheus](mailto:osf.fmatheus@creditas.com) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjExMDNUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MGehLERGyeC_3xUVZuPVZ-8MztmU-gFrXUgaP_aCNuE/edit?usp=drive_web&tab=t.phglpsq7uhvz) 

  
  

### **Resumo**

Reunião abordou a fase zero da plataforma e discutiu validações e canais de notificação e lançamentos oficiais.  
  
**Status da Fase Zero**  
Proposta de modo leitura e dry run para a aplicação atual com foco na satisfatoriedade de tickets.  
  
**Canais e Migração**  
Discussão sobre canais unificados de notificação e o status da migração para um núcleo agnóstico.  
  
**Lançamento da Plataforma**  
Definição de checkpoints e alinhamento para o lançamento oficial e demonstração do starter kit.

  
  

### **Decisões**

## **Alinhada**

  - **Virada da aplicação de collections em dry-run** O time alinhou que a aplicação antiga de collections será desabilitada imediatamente e a nova aplicação será executada em modo dry-run para testes rápidos de validação.
  - **Abordagem inicial simples para canais de notificação** O grupo concordou em adotar uma abordagem simples inicialmente para os canais de notificação dos agentes, evoluindo posteriormente para permitir que cada time defina o nome do canal de recebimento.
  - **Checkpoint de reavaliação na quinta-feira** Ficou agendado um checkpoint para o fim do dia de quinta-feira às 16h para reavaliar o status da plataforma e o material de apresentação.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin, Fernando Matheus\] Operacionalizar Rollout: Implementar o rollout da fase zero em modo dry run para o time de Collections.
  - \[Fernando Matheus\] Atualizar Status: Reportar o progresso dos testes e o comportamento do novo sistema ao final de cada dia.
  - \[Gabriel Mocelin\] Limpar Canal: Remover as mensagens antigas do canal atual para permitir a utilização contínua sem ruído.
  - \[Gabriel Da Costa Alves Junior\] Finalizar Documentação: Completar a documentação e validação prática da fase um da migração de componentes.
  - \[The group\] Reunião Checkpoint: Validar a prontidão da plataforma e definir os próximos passos para o lançamento geral.

  
  

### **Detalhes**

**Fase Zero - Proposta de Modo Leitura e Dry Run**: Gabriel Mocelin apresentou o status da fase zero, indicando que a aplicação atual está em produção com dry run, e propôs virá-la para o modo leitura, o que acarreta desabilitar os fluxos automáticos da aplicação antiga e direcionar a equipe para as sugestões da nova aplicação sem gravar dados no banco. O problema central era verificar a satisfatoriedade das resoluções de tickets propostas pelos agentes antes de habilitar a escrita definitiva. Igor Oliveira questionou o motivo de não executar a aplicação em paralelo com a atual, ao que Gabriel Mocelin argumentou que o modo leitura isolado facilita o controle das propostas e evita divergências de comportamento, como ajustes específicos feitos para o agente do Recupera.

-----

**Fase Zero - Aceleração do Prazo de Validação**: Henrique Luiz Sousa levantou o argumento de que manter a validação por um prazo longo, como uma semana, geraria trabalho duplicado para a equipe de collections, sugerindo ser mais agressivo e realizar a virada entre hoje e amanhã após os primeiros testes. Mateus Teixeira Castro compartilhou a experiência de migração anterior da plataforma de collections, explicando que a equipe testava ticket por ticket e validava as propostas comparando a execução local com o Cloud como fonte da verdade. A decisão consensual foi que Igor Oliveira solicitou que a equipe de collections fosse consultada para alinhar o impacto e definir um período probatório mais curto.

-----

**Fase Zero - Ajustes no Agente Recupera e Escopo de Atuação dos Squads**: Gabriel Mocelin relatou uma correção técnica realizada no agente Recupera, onde uma parcela paga antecipadamente (número 58) estava sendo tratada incorretamente pelo agente antigo como aberta para baixa duplicada na parcela 60. Em resposta à preocupação sobre a sobrecarga de monitorar todos os agentes, Mateus Teixeira Castro e Aurelio Saraiva argumentaram que a equipe central deve focar na funcionalidade macro da plataforma e na estabilidade geral, enquanto cada squad deve responsabilizar-se por validar o desempenho de seus próprios agentes específicos. O consenso estabeleceu que a equipe central atuará apenas em caso de erros críticos em massa, acionando os times responsáveis.

-----

**Fase Zero - Alinhamento Final do Rollout com Collections**: Fernando Matheus ingressou na reunião e, após ser contextualizado por Igor Oliveira e Gabriel Mocelin, confirmou a concordância da equipe de collections com a proposta de desligar o agente atual, rodar a nova plataforma em dry run e acionar os agentes locais de Cloud Code caso ocorra algum problema. Ficou decidido que Gabriel Mocelin desabilitará a aplicação antiga e habilitará a nova em dry run logo após a chamada, utilizando um canal de comunicação diferente nomeado como KLO Agents Platform, com a recomendação de Igor Oliveira para que o período probatório seja o mais breve possível e devidamente reportado diariamente por Fernando Matheus.

-----

**Estrutura de Canais de Notificação da Plataforma**: Gabriel Mocelin propôs a utilização de um canal único centralizado chamado KLO Agents Platform para todos os times, argumentando que facilitaria o contexto, embora tenha levantado a necessidade futura de um mecanismo de segurança para garantir que apenas aprovadores autorizados do time correspondente aprovem os planos dos agentes. Eduardo Maçan, Aurelio Saraiva e Henrique Luiz Sousa ponderaram que o volume elevado de mensagens (como cerca de 400 tickets mensais apenas de collections) geraria ruído indesejado para outras equipes. A decisão consensual foi começar de forma simples com o canal unificado e evoluir posteriormente para permitir que cada time defina seu próprio canal de notificação.

-----

**Fase Um - Status de Migração e Escopo Agnóstico**: Gabriel Da Costa Alves Junior apresentou o status da fase um, explicando que a maior parte já está em produção com o objetivo de retirar a linguagem específica de collections do core e torná-lo agnóstico para qualquer time, incluindo a migração das skills de components para a plataforma. A meta estabelecida foi concluir a documentação e a validação prática da migração nesta semana para testar a convivência entre múltiplos times e permitir que qualquer equipe configure seus próprios agentes de forma autônoma.

-----

**Lançamento Oficial da Plataforma e Checkpoint de Quinta-feira**: Igor Oliveira propôs utilizar a reunião presencial de lideranças de engenharia da próxima semana — sugerindo o dia de terça ou quarta-feira — como palco para o lançamento oficial da plataforma e demonstração do starter kit aos times. Para garantir o alinhamento, Lucas Souza propôs e a equipe concordou em agendar um checkpoint no final do dia de quinta-feira, às 16 horas, para validar o estado real da plataforma e do material de apresentação. Ficou acordado como atribuição que Gabriel Mocelin executará a virada da fase zero, Fernando Matheus reportará os testes diariamente, e Lucas Souza acompanhará a verificação de prontidão na quinta-feira.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=F3beDq5N40fsjT8VEqr3DxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 3, 2026

## **KTLO Agent Platform - Transcrição**

### **00:01:09**

  

**Gabriel Da Costa Alves Junior:** Bom dia, Xá.

**Gabriel Mocelin:** Bom dia. Tudo bom?

**Gabriel Da Costa Alves Junior:** Tudo certo contigo?

**Gabriel Mocelin:** Tudo na paz.

**Gabriel Da Costa Alves Junior:** Grande dia.

**Gabriel Mocelin:** Opa, grande dia. Grande dia.

**Mateus Teixeira Castro:** Опа.

**Gabriel Da Costa Alves Junior:** Ah, bom dia, Mateus.

**Samuel Chagas:** Bom dia, pessoal.

**Gabriel Da Costa Alves Junior:** Samuel, bom dia. Ja.

**Samuel Chagas:** Bom dia, Ja.

**Gabriel Da Costa Alves Junior:** M.

**Lucas Souza:** Bom dia,

**Gabriel Da Costa Alves Junior:** Bom dia,

**Gabriel Mocelin:** Bom dia,

**Gabriel Da Costa Alves Junior:** Ja.

**Samuel Chagas:** Bom dia,

**Henrique Luiz Sousa:** E aí, pessoal? Bom dia.

**Lucas Souza:** Bom dia.

**Gabriel Da Costa Alves Junior:** Bom dia.

**Gabriel Mocelin:** bom dia.

**Samuel Chagas:** Henrique.

**Igor Oliveira:** Bom dia.

**Henrique Luiz Sousa:** Bom dia.

**Lucas Souza:** Bom dia.

**Gabriel Mocelin:** Bom dia.

**Gabriel Da Costa Alves Junior:** Bom dia.

**Igor Oliveira:** Tudo bem com vocês?

**Gabriel Mocelin:** Muito bem.

**Lucas Souza:** Beleza,

**Igor Oliveira:** Acabei de ver que eu não gravei.

**Gabriel Da Costa Alves Junior:** Tudo certo,

**Igor Oliveira:** Primeira conversa do dia.

  
  

### **00:03:38**

  

**Igor Oliveira:** Comecei bem.

**Lucas Souza:** começou ligadão.

**Igor Oliveira:** p\*\*\* m\*\*\*\*. Uma hora falando sem gravar. E agora tem problema.

**Lucas Souza:** E agora vai digitar tudo que você falou. Vai digitar.

**Samuel Chagas:** Yeah.

**Lucas Souza:** Vai nada.

**Igor Oliveira:** Cludão,

**Gabriel Mocelin:** M.

**Igor Oliveira:** dá um minutinho só. Pera aí.

**Lucas Souza:** Yeah.

**Henrique Luiz Sousa:** na sexta-feira falando em o no em digitar as conversas, as coisas. Na sexta-feira eu tava meio na correria para fechar algumas coisas aqui. Eu falei: "Ah, quer saber? Eu vou mandar um áudio pro Cláudio aqui." E eu nunca tinha feito, né? sempre vou digito, preparo tudo, mas foi foi muito bom. Eu mandei ali, entrei ali na parte que envia áudio, ele vai já transcrevendo o que você tá falando e colocando pontuação, vírgula e tudo mais. Aí no final foi super rápido passar os promptes para ele, eh, de forma conversacional, digamos assim, né? E e executar as tarefas.

**Gabriel Mocelin:** M.

**Henrique Luiz Sousa:** Nossa, gostei muito, cara.

  
  

### **00:04:51**

  

**Lucas Souza:** Fica dando poder pras máquinas aí. Fica fica dando.

**Henrique Luiz Sousa:** É,

**Lucas Souza:** É que da hora,

**Henrique Luiz Sousa:** foi, foi muito interessante e muito rápido também, né?

**Mateus Teixeira Castro:** Ó,

**Henrique Luiz Sousa:** Bem melhor do que

**Lucas Souza:** mano. Eu nunca vi.

**Mateus Teixeira Castro:** tem isso aí, ó. OP.

**Henrique Luiz Sousa:** o Whisper.

**Mateus Teixeira Castro:** Isso aí é,

**Lucas Souza:** Eu

**Mateus Teixeira Castro:** ele faz exatamente isso aí. Vocês já viram aquele vídeo do Thiago Finit falando com o Mega Brain? Ele fala megra Brain,

**Gabriel Da Costa Alves Junior:** Mega BR.

**Mateus Teixeira Castro:** agora vamos usar toda a força.

**Lucas Souza:** não vi.

**Mateus Teixeira Castro:** Ele basicamente usa um whisper ali que é tipo transcreve o áudio de

**Lucas Souza:** Que louco.

**Mateus Teixeira Castro:** forma melhor forma ali. Você consegue tipo conversar tipo tete a tete ali, tipo, você não precisa gravando o áudio.

**Henrique Luiz Sousa:** Uhum.

**Mateus Teixeira Castro:** Ele abre ali você só vai espina ideia ali.

**Lucas Souza:** Vai jogando.

**Mateus Teixeira Castro:** É.

  
  

### **00:05:32**

  

**Mateus Teixeira Castro:** E aí ele vai transcrevendo tudo ali.

**Henrique Luiz Sousa:** Ah, é, eu eu o que eu usei foi o esse whisper que você mandou aqui, ele já é nativo do cloud.

**Mateus Teixeira Castro:** É,

**Henrique Luiz Sousa:** É,

**Mateus Teixeira Castro:** ele tem como se desbando.

**Henrique Luiz Sousa:** quando você clica no microfonezinho ali para ditar, é, é isso que ele faz por baixo dos panos. É isso ou não é?

**Mateus Teixeira Castro:** É.

**Henrique Luiz Sousa:** Ah, cara, muito bom, cara. Gostei muito dele.

**Mateus Teixeira Castro:** E aí no você consegue meio que tipo ter workflows de ideias, você consegue abrir ali e vai falando e aí ele vai tipo meio que criando ali as

**Gabriel Da Costa Alves Junior:** Что?

**Henrique Luiz Sousa:** Mhm.

**Mateus Teixeira Castro:** paradas e no final você vai ter meio que um um resumo da da sua ideia e aí você consegue mandar isso pro cloud de lá você consegue utilizar para outros modelos lá,

**Henrique Luiz Sousa:** Uhum.

**Mateus Teixeira Castro:** para outras outras coisas.

**Henrique Luiz Sousa:** Ah, bem legal, cara. Bem legal.

**Igor Oliveira:** Oi, turma.

  
  

### **00:06:23**

  

**Igor Oliveira:** Perdão, tô meio gripado hoje. Eh,

**Mateus Teixeira Castro:** M. Yeah.

**Igor Oliveira:** vamos começar aí passar o acho que hoje a ideia era a gente fazer duas coisas, principalmente. Primeiro discutir status da iniciativa, onde estamos, para onde vamos e se tivermos já eh avançados, a gente discutir starter kit, próximos passos de rollout aí do das dos onboardings, né? Eh, mas vamos lá. Primeiro fase zero. Como tá a fase zero? Não subiu,

**Gabriel Mocelin:** Vamos lá.

**Igor Oliveira:** não subiu. Depois a gente fala de fase um.

**Gabriel Mocelin:** Beleza. Eh, qual que é o status da fase zero? A gente tá em produção com dry run e eu queria propor eh, a gente virar isso hoje, modo leitura. Eh, o que só acarreta? efetivamente desabilitar os fluxos automáticos da aplicação antiga e o time trabalhar olhando para o que a nova aplicação tá sugerindo. Ela vai sugerir, mesmo que eu aprove, eu recuse, ele não vai escrever nada no banco porque tá em dry run. O objetivo central é verificar se ele tá sendo satisfatório eh eh com as proposições da das resoluções dos tickets.

  
  

### **00:07:43**

  

**Gabriel Mocelin:** Se isso tiver tudo bem, a gente combina, sei lá, semana que vem de virar 100%, aí desabilita a plataforma antiga e habilita a nova e habilita a escrita no banco de dados.

**Igor Oliveira:** Tem alguém de collection aqui?

**Gabriel Mocelin:** Então, tô combinando isso com o Fernando, eh, que é a pessoa que ficou ali do lado deles, mas seria legal que tivesse alguém, pelo menos o Murilo, talvez seria legal. Acho que ele tá,

**Igor Oliveira:** consegue vir aqui.

**Gabriel Mocelin:** é, o Murilo recusou. De qualquer forma, eh, essa é a é essa a ideia que eu tinha para propor. Assim, eu encontrei alguns problemas eh do do dos agentes ali, até mandei o Mateus validou, tinha um agente propondo uma coisa e não tava tendo uma boa visibilidade ali no no que efetivamente ia ele tava propondo. Eh, isso já foi corrigido também agora mais cedo. E esse é o status que a gente tá ali em relação à fase zero. literalmente validar se ele tá respondendo corretamente. E a gente tem um ponto aqui relevante que é durante esse período de validação, eh, a gente vai precisar que que com que o time de collections atue de maneira manual ali, olhando, validando.

  
  

### **00:08:58**

  

**Gabriel Mocelin:** Ah, tá funcionando. Beleza. É isso. Só que a atuação é de maneira manual. E daí tem o ponto do das tags de SH, né? Aí eu não sei se a gente desabilita as tags por algum por alguns minutos ou por por alguns dias ali, só para validar, porque efetivamente não vai ser uma um agente eh matando os tickets, né?

**Igor Oliveira:** Mas eu não entendi,

**Gabriel Mocelin:** Vai ser

**Igor Oliveira:** eu não entendi a tua, a tua proposta. Oc, o você tá falando que o pessoal de collections faria o teste pra gente sem executar a ação.

**Gabriel Mocelin:** é mais ou menos isso. Imagina que eu vou desabilitar a automatização das chamadas pro bote no no slack e vou ativar paraa nova aplicação. A nova aplicação, ela não escreve no banco, então ela não resolve, ela só propõe. Então, mesmo que eu eu aproveuse eh o que ela tá propondo, nada vai acontecer. Mas a ideia é que o time de collections valide se as se o que ele tá propondo tá correto, tá no caminho, se está certo.

  
  

### **00:10:05**

  

**Gabriel Mocelin:** E daí a gente precisa de uma avaliação manual só para ver se os agentes ainda estão funcionando efetivamente como já estavam na aplicação antiga. E daí, como eu desabilitei eh a a automação da da aplicação antiga, ele não vai ficar resolvendo automaticamente ou não vai ficar propondo na aplicação antiga. Só só vai ficar ali como um backup. Qualquer coisa. Eu posso ainda fazer chamadas manuais ali para ela, mas ela não vai disparar automaticamente como tá disparando hoje. Ficou claro?

**Igor Oliveira:** Assim, eu não entendi porque que isso não pode acontecer paralelo à aplicação atual. Por que que tem que ser uma ou outra?

**Gabriel Mocelin:** que eu acho que fica mais fácil para controlar, eh, para controlar o que que ele tá propondo. Acho que a gente consegue ser mais assertivo nesse sentido, porque elas podem propor coisas diferentes. Tanto que tem uma correção que eu fiz pro agente de collections que não vai estar na antiga, por exemplo, que é uma baixa de de uma parcela que foi paga antecipada, por exemplo. É uma coisa que ele tava propondo errado.

  
  

### **00:11:11**

  

**Gabriel Mocelin:** Eu testei, deu, ele ele propôs uma coisa, ia dar um um problema, eu diria que grandinho ali para resolver depois. E eu ajustei na aplicação nova.

**Igor Oliveira:** Fala aí, Henrique, depois eu começo.

**Henrique Luiz Sousa:** Boa. Eh, eu eu só queria levantar o ponto se se não valeria a pena a gente ser um pouquinho mais agressivo e validar hoje, entre hoje e amanhã e já fazer a virada, porque vai acabar sendo trabalho dobrado para pro pessoal de collections, né? além deles executarem e garantirem que tudo correu bem, eles vão precisar vir no outro modelo, no outro agente que tá executando e revalidar tudo que tá acontecendo. Está bem proposto. Então, talvez a a gente deixar um prazo tão longo ali, uma semana, eles não vão conseguir validar tudo que tá ocorrendo.

**Gabriel Mocelin:** Não vejo problema também.

**Henrique Luiz Sousa:** Então eu eh

**Gabriel Mocelin:** tava sendo bem conservador, mas eu não vejo problema a gente acelerar esse processo.

**Henrique Luiz Sousa:** sugeriria até de repente valida hoje, foi tudo bem ali com os casos que eles trataram, a gente já começa a virar.

  
  

### **00:12:21**

  

**Igor Oliveira:** É, eu até nesse sentido mesmo. perguntar pro Mateus aqui. Não sei se tá aí, Mateus, mas como é que foi a virada da plataforma de collections que acabou de acontecer? Porque foi a mesma coisa, certo? É o mesmo, mesma coisa não, porque enfim, é outro cenário, mas similar a questão, tava rodando uma operação com agentes locais e a gente fez uma migração para para uma plataforma. Qual foi a conduta? O que que daria para trazer de espelho para esse momento aqui de virada da plataforma nova?

**Mateus Teixeira Castro:** Uhum. A gente foi meio que testando o que que o agente tava propondo e aí sim se validasse se fosse correto o que que a gente tava propondo ali. A gente fazia era ao mesmo tempo que a gente rodava o agente no slack ali, eh, a gente rodava também local para verificar, tipo, ó, a gente não rodava realmente para ter para finalizar o card, mas sim propor, ia pedir ele para para propor o que queria ser a solução. E aí validavam com ora o PR, o ticket 1 2 3 ele propôs para chamar tal tarefa, tal ferramenta, quer dizer, tal tool e executar X coisa.

  
  

### **00:13:31**

  

**Mateus Teixeira Castro:** E aí a gente validava isso no cloud para verificar se isso realmente fazia sentido, porque o cloud era a nossa fonte da verdade, nossos agentes. Cloud ele era a nossa fonte da verdade do que a gente utilizava. Então a gente fazia assim e conforme ia melhorando, se tivesse que melhorar, a gente melhorava ali os o conteúdo dele, senão a gente aprovava e ia validando se aquilo foi realmente fechado ou não. Então a gente ia meio que uma coisa bem manual mesmo, testando ticket por ticket ali. E ainda tava em fase de teste, né, fase de validação, quando o pessoal assumiu ali a a plataforma em si. M.

**Igor Oliveira:** Tá. Ô, acho que é preciso de connections para combinar o jogo. Então mesmo, né? Vou dar um toque no Murilo, ver se ele consegue entrar. Gabriel, acho que meu, sei lá, meu pensamento aqui é vocês puxarem uma conversa com eles. Aí pode me envolver, tá? Eu quero entender bem aqui qual que vai ser o impacto e a gente combina o jogo.

  
  

### **00:14:29**

  

**Gabriel Mocelin:** Tranquilo.

**Igor Oliveira:** Ou esse é teu caminho ou a gente faz o Eu eu na minha cabeça, eu sei um pouco mais eh inconsequente aqui. Testa fazendo na na ele vai mandar o plano, pede para rodar e vai ver o que aconteceu. É.

**Gabriel Mocelin:** É, eu penso que dá para deixar a nova aplicação em Dry Room e a outra rodando. Nem que ele rode junto, ver se os resultados estão sendo singulares. Acho que é uma maneira de acompanhar também.

**Igor Oliveira:** Porque é o teste do teste, né? A gente já fez a migração da plataforma, a gente pegou os mesmos caras que estavam lá e colocou em outra. É isso aí.

**Mateus Teixeira Castro:** um dos agentes que a gente tinha mais eh validados assim, mais eh mais bem desenvolvidos era relacionado à recupera, era onde que a gente tinha maior contato. Então a gente seguiu como o inicial dele e os outros a gente foi testando mesmo. Então, o recupero era o agente que mais resolvia chamadas ali no nosso caso no cloud.

  
  

### **00:15:33**

  

**Mateus Teixeira Castro:** E a gente utilizou ele como base inicial paraa migração, porque ele foi o primeiro agente nosso a tá na plataforma e a gente foi testando ele ali conforme conforme a gente

**Igor Oliveira:** He.

**Mateus Teixeira Castro:** estava utilizando e depois foi migrando os outros agentes. Eu acho que um poderia testar, al poderia validar realmente esse focado, mas não recupera ali.

**Gabriel Mocelin:** Boa. Acho que só para complementar o que eu o que eu mencionei eh antes ali do conção que eu fiz, inclusive, é nesse a gente do recupera, tá? No o que acontece? Eh, uma parcela de número 58 foi paga antes do vencimento e ela segue aberto, recupera e hoje o And ali de CFCES confirmou que segue aberto e o antigo o antigo agente ele propôs ainda baixa na 60 que já estava baixada e aí seria um pagamento em dobro. Então ele, a plataforma retornou como resolvido, só que de fato ela não foi resolvida. Ela ainda tem um problema ali que ele tá propondo, tá propondo uma coisa que que não tá correta.

  
  

### **00:16:36**

  

**Gabriel Mocelin:** Então, esse foi o ponto que eu ajustei eh ali nesse nesse agente, mas é uma correção pequena assim, não foi uma mega um mega problemão. Enfim, é isso.

**Henrique Luiz Sousa:** Eh, pensando no até no no ponto do Igor ali da gente ia fazer essa virada, porque por que não de repente a gente pensar então em já descer o a estrutura antiga e a gente acompanhar todas as próximas execuções que o pessoal de collection for fazer, a gente entra junto, executa uma primeira vez em dun e acompanha a execução, a conclusão do agente, né? A gente já com isso, a gente já ganha o tempo de, se tiver alguma algum problema, alguma coisa que precisa de ajuste, a gente já corrige na plataforma nova e ela já segue. S.

**Mateus Teixeira Castro:** Eu acho que esse ponto que o Henrique trouxe é válido. E uma outra coisa também que eu que eu acho que também seria interessante pro time é assim, tudo bem que o Collection tá sendo o primeiro, mas é não focar tanto em como os agentes estão corrigindo, mas sim a funcionalidade da plataforma em si, deixar para cada time validar os seus agentes, porque vocês ficarem focando Yeah.

  
  

### **00:18:00**

  

**Mateus Teixeira Castro:** Time de collection tá dano aí. Beleza, hoje só tem um time, nós vão colocar que daqui a pouco vão ter 10, nem sei se a gente tem 10 times de catelhor, mas que tenha 10 times de cateló. Tem que ficar olhando a gente por agente de cada time. Isso vai ficar inviável para vocês, né? is vai ficar meio que sustentável de manter.

**Gabriel Mocelin:** Totalmente.

**Mateus Teixeira Castro:** Então, talvez assim, talvez assim, inicialmente chamar o time de colégio para validar isso, eh, ver se o que ele tá propondo tá correto e depois cada time responsável pelos seus agentes em si. E era igual o que tava acontecendo, né? Antes a gente estava responsável pelos nossos agentes, por mais que eles não estavam corrigindo tudo ali, mas enquanto eles eh enquanto a gente tava testando realmente rodando a plataforma, a gente via, olha, esse chamado aqui, ele não conseguiu resolver. Por que que ele não conseguiu? um time de collega que tava focado nisso, justamente para poder tirar essa sobrecarga de vocês ali.

  
  

### **00:18:55**

  

**Aurelio Saraiva:** Eh, eu concordo, tá? Eh, eu acho que a gente só tem que eh existe coisas que o squad aqui vai ficar responsável. Por exemplo, tem uma gente quebrando ali com 50% de erro, tá? E o time de collection não viu ainda. Cara, a responsabilidade desse time aqui, né, é avisar o time do Collection, gente, só preciso vocês resolvam isso aqui, tem tá quebrando, vocês precisam monitorar esse negócio aqui, sabe? É assim, eh, então assim, eh, esse time tem que ter uma, ele tem que ter uma visão macro do do processo e garantir que a aplicação ela tá fluindo corretamente,

**Eduardo Maçan:** Yeah.

**Aurelio Saraiva:** tá? Eh, não significa que eu tenho que entrar no detalhe, ficar acompanhando ou, por exemplo, performance de cada gente, cara, cada um time performance aí, mas se eu identifico aí que existe um erro, eu não tive atuação, né? Eh, cabe esse time aqui acionar a os times aqui, ou seja, porque a plataforma é responsabilidade desse time ainda, tá? Então, eh, eu só tentaria é é difícil de de azeitar isso no começo, né?

  
  

### **00:19:57**

  

**Aurelio Saraiva:** Mas é importante a gente ter isso bem desenhado, tá?

**Gabriel Mocelin:** Boa, boa. Concordo com com o Aurélio e com com o Mateus ali. É completamente inviável que a gente fique validando todos os agentes, até porque a gente não tem todo o contexto, né? O que aconteceu nesse caso em específico é porque eu tava testando com replay. Eu tava verificando se a nova plataforma tava batendo com a mesmo com a mesma solução ou similar, porque a LLM vai responder de formas diferentes, obviamente, eh, pra resolução dos tickets. E essa, esse caso em específico deu uma divergência muito grotesca. Então eu quis entender um pouco mais no detalhe o que que tava acontecendo, mas via de regra não não vamos atuar dessa forma. é completamente enviado.

**Igor Oliveira:** Ó, não, legal. O Fernando veio aqui, eu pedi pro Murilo para para ajudar a gente com o representante collection aí. O Fernando acho que vai ajudar a gente aqui. a fazer alguns convidados. Aí, Fernando, só para te contextualizar e aí a turma já pega daqui.

  
  

### **00:21:04**

  

**Igor Oliveira:** O Gabriel eh trouxe o ponto de que vai, resumindo aqui a conversa, Gabriel, a fase zero tá feita. A questão é testar eh os agentes que estavam na plataforma que Collections acabou de criar, o Mateus aqui que ajudou a gente terminar e foram transportados pra plataforma que vai ser a morada vai mais definitiva ali desses agentes. E aí o Gabriel tava sugerindo alguns procedimentos de virada aqui de rollout, mas eu falei: "Cara, só combinar com os com os caras aqui, né? senão não não dá muito certo. Então a ideia é a gente discutir isso, tá? Como a gente vai fazer virada? Vai desligar a outra, não vai desligar a outra? Vai fazer manual? Vai fazer eh direto com um agente novo vendo o que aconteceu no ar? Acho que a ideia é discutir caminhos. Se Gabriel, se quiser dar uma um

**Gabriel Mocelin:** Boa. Eu tinha mandado já na na DM pro Fernando uma ideia que eu tava sugerindo.

**Igor Oliveira:** tá

**Gabriel Mocelin:** Eh, a ideia inicial era que fosse rodado em drun a nova aplicação, e a outra fosse desabilitada por hora, pra gente ir entendendo se tá satisfatória ou não.

  
  

### **00:22:13**

  

**Gabriel Mocelin:** Aí o único ponto que pegava era as questões do das tags ali de SH Fo isso não bloqueia com que o time não possa rodar eh dentro do da skill do Cloud. Então não quer dizer que todo o processo de resolução vá ser manual, né? Mas a a ideia era rodar por algum tempo. Aí eu acho que cabe aqui a discussão de quanto tempo seria eh o ideal. Acho que o Henrique mencionou ali, pô, hoje, amanhã, de repente, pra gente acelerar um pouquinho o processo. Eh, eu na primeira ideia tava sendo bem conservador, porque que eu imagino que teja uma quantidade relevante ali de tickets, né? Enfim, mas essa essa é a ideia de de maneira resumida.

**Igor Oliveira:** É, e aqui é é realmente como é que vai ser? Eh, eu sugeriria, se for realmente desligar a atual para ficar rodando a nova, continuar resolvendo, obviamente, pelos agentes locais, né, para ninguém ficar tendo que fazer o trabalho de vazão na mão aí. Mas eu tô com o Henrique, validaria o mais rápido possível, tipo, pô, dois dias, sei lá, quanto tempo o mínimo possível, vai eh pra gente já ir pra frente e viver a vida na plataforma.

  
  

### **00:23:25**

  

**Igor Oliveira:** Lógico, não tem muito, claro, com responsabilidade. Mas aí, Fernando, eu não sei o que que vocês estavam pensando ali no time, se faz sentido esse caminho que o Gabriel trouxe. Queria só uma palavrinha pra gente bater o martelo e seguir em frente.

**Fernando Matheus:** Boa. É, eu tinha até falado já com Gabriel, acho que faz sentido sim a gente desligar o agente que a gente tem hoje, né, e fazer todo esse processo da nova plataforma dry run, né, e a gente entender como é que ele vai se comportar, principalmente nos chamados assim até mais simples, né, tipo de baixa de parcela não recupera ou parcela que deveria est que são chamad Yeah. relativamente mais simples e a gente pode acompanhar,

**Gabriel Mocelin:** M.

**Fernando Matheus:** ver se o caminho tá realmente correto e a gente pode fazer essa esses testes, né, também caso dê algum problema, a gente pode acionar os nossos agentes cloud code localmente que não vai prejudicar em nada a nossa resolução de tickets, né?

**Igor Oliveira:** Bom, vocês estão alinhados, estamos todos. Só pediria para ser o mais breve possível o período aí probatório, mas aí vão falando no canal, tá bom?

  
  

### **00:24:30**

  

**Igor Oliveira:** Eh,

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** vocês vão dando status pra gente lá. E aí a marcação, Gabriel, só peço cuidado triplicado aqui. Assim que foi a Veras, a gente liga ela de volta.

**Gabriel Mocelin:** Não. Perfeito. Eh, perfeito. Acho que o Murilo levantou ali um ponto ali, o Fernando me trouxe que o, talvez isso durante esse período ia ser um pouco mais complexo ali pro pro Daniel conseguir as métricas, mas acho que se a gente combinar o jogo ali ou depois atualizar qualquer coisa, os tickets que foram atendidos ali, atualizar na mão como fosse EAS Stad, alguma coisa nesse sentido, eh, dá para, eu diria que daria para para seguir. Aí o ponto que eu queria ver com o Fernando, se depois dessa dessa call aqui já tiver OK, eu já posso desabilitar a antiga e habilitar a nova Android Run sem problemas. É desligar um gatilho e ligar o outro.

**Fernando Matheus:** Pode ser.

**Gabriel Mocelin:** Fechado.

**Fernando Matheus:** Pode sim.

**Gabriel Mocelin:** Aí eu já coloquei todo mundo. O canal é diferente, tá? Eh, o canal não vai mais ser o KLO Agents, vai ser o KLO Agents Platform.

  
  

### **00:25:33**

  

**Gabriel Mocelin:** Já se vocês acompanharam lá, já tem uma porrada de teste meu. Eh, e a ideia é que a gente se centralize ali. Aí eu não sei se as discussões que a gente tava tendo ali nesse canal, eu achei que ficaria melhor usar esse pelo nome que ele que ele que ele já traz. eh ficaria mais, faria mais coeso utilizar esse mesmo no canal e qualquer coisa a gente se ajusta ali em outro para outras discussões.

**Igor Oliveira:** É, então vamos tirar as outras discussões de lá. Se vocês querem usar esse, tá tudo certo. Não sei como é que faz, mas acho que dá para fazer. Pega.

**Gabriel Mocelin:** pelo nome me fez bastante sentido utilizar ele.

**Igor Oliveira:** É para não ficar esse histórico aí. Eu acho que é, mas deixa eu fazer, tirar uma dúvida. Todos os times vão usar esse mesmo canal?

**Gabriel Mocelin:** Todos os times vão usar o mesmo canal. E um primeiro momento, tá? Eh, faz mais sentido. Se a gente entender que tá ficando muito bagunçado, a gente pode evoluir a plataforma para que ela atenda mais canais e seus contextos, tá?

  
  

### **00:26:31**

  

**Gabriel Mocelin:** porque vai ter um bote centralizado para tudo. E a ideia é que a gente consiga ter alguma forma de verificar se aquele ticket que o bot propôs é do time XPTO e seu aprovador faz parte desse time, entendeu? a gente precisa ter um mecanismo de segurança ali para quem efetivamente tá aprovando os planos dos agentes, porque senão nada vai bloquear que o Igor, que não tenha contexto Good. que sei lá, de algum case, vá lá e aproveite faça cagada por

**Igor Oliveira:** Ah, tá. Queria muito ouvir vocês aí. Um canal só para todo mundo. Vocês acham que funciona? Não vou operar.

**Gabriel Mocelin:** sei se o Aurélio tem algum ponto em relação a isso.

**Aurelio Saraiva:** Eh, desculpa, cara. Pode repetir aí. Eu tava com

**Gabriel Mocelin:** Sugestão, Aurélio, um canal para todos ou um canal por contexto pros times?

**Igor Oliveira:** SL Да.

**Aurelio Saraiva:** eh isso só para mandar as mensagens do agente, né, lá para pedir aprovação, né,

**Gabriel Mocelin:** Isso

**Aurelio Saraiva:** cada time configurar o seu canal ali, passar o nome do canal e ele e decide lá se se quer colocar um canal em

  
  

### **00:27:47**

  

**Gabriel Mocelin:** tá aí. A gente vai ter que mudar a arquitetura.

**Aurelio Saraiva:** cada um agente para responder em cada canal. a responsabilidade do time ali, sabe?

**Gabriel Mocelin:** A gente vai ter que mudar daí um pouco a arquitetura, tá?

**Aurelio Saraiva:** Assim,

**Gabriel Mocelin:** Eh,

**Aurelio Saraiva:** não, eu começaria simples,

**Gabriel Mocelin:** como é que funciona?

**Aurelio Saraiva:** tá? Não, assim, não precisaria entrar complexidade agora, tá?

**Gabriel Mocelin:** Perfeito.

**Aurelio Saraiva:** Mas eh eu evoluiria para deixar o time definir o nome do canal que ele quer receber as notificações,

**Gabriel Mocelin:** Concordo.

**Aurelio Saraiva:** sabe? Seja o canal privado, seja o canal aberto, né? Eh, tanto faz, né?

**Eduardo Maçan:** É, porque a gente sabe, né, porque eh mensagens para outros times acabam sendo ruído no canal. Então, se o volume for muito grande, eventualmente ninguém vai mais acompanhar. Então, depende muito do volume com que com que isso acontece. Mas eu tô com Aurélio. Começa simples e depois, se for o caso, depois coloca essa separação. No.

**Igor Oliveira:** É,

**Gabriel Mocelin:** Perfeito.

  
  

### **00:28:36**

  

**Igor Oliveira:** eu acho que pode ser porque vai precisar, tá? Se se for por causa do volume, só collection são 400 por mês. Eh

**Henrique Luiz Sousa:** E acho que dá tempo da gente trabalhando nessa modificação na numa próxima fase, porque inicialmente só Collections tá tá usando, né? Aí em componentes a gente tá começando agora começando a a trazer os nossos modelos também para pra estrutura nova, né? Mas pelo menos aí um nos próximos dias eh ainda tá dedicado para collections o canal.

**Igor Oliveira:** só não sei arrancar as conversas. que não fazem parte disso daqui.

**Gabriel Mocelin:** É, eu acho que até separando em canais resolve o problema de quem pode aprovar ou não, né? Se a pessoa tá dentro do canal, ela pode aprovar. Ponto. Ela tem esse contexto.

**Igor Oliveira:** Isso.

**Gabriel Mocelin:** Facilita.

**Gabriel Da Costa Alves Junior:** A fase dois, o objetivo dela é a gente determinar ali boas práticas de convivência entre os times. Ac pedito que isso entre entre nesse nesse assunto.

**Igor Oliveira:** É bom ponto.

  
  

### **00:29:45**

  

**Igor Oliveira:** Bom ponto. Bom, tá bom. Então, rollout da de collections resolvido. É, saindo daqui, o Gabriel vai desligar e bugar. Por favor, mantenha a gente atualizado o dia a dia aí de como estão os testes. do canal. É, cara, vai ter que usar outro canal porque, ó, eu tô falando para para avisar nesse canal aqui e vamos ter que trocar, Gabriel. O nome é bom mesmo, mas fale outro aí. Eh, para pôr o agente, senão vai ficar loucura. Eh, e, e aí a gente vamos tentar terminar o mais rápido possível esse esse momento de rollout, tá? Mas a gente vai acompanhando na um. Próximo fase um. Como é que estamos?

**Gabriel Da Costa Alves Junior:** A fase um, ela tá a a maior parte já tá em produção também. e que num resumo é tirar a linguagem de collections do core, deixando ali agnóstico, né, pro time. Eh, só que nessa fase também a gente já tá incluindo a a migração das skills de components paraa plataforma.

  
  

### **00:30:59**

  

**Gabriel Da Costa Alves Junior:** Então, a gente já vai validar ali a convivência entre pelo menos dois times pra gente até testar de fato esse coragnóstico. E bom, acho que,

**Igor Oliveira:** expectativas Yes.

**Gabriel Da Costa Alves Junior:** se não me engano, a gente pode rever também, mas seria essa semana pra gente concluir pelo menos a documentação com a validação prática dessa migração e deixar tudo bem testado e validado para qualquer time já conseguir colocar agentes ali. seguindo o que a gente mesmo fez.

**Igor Oliveira:** Se se essa semana, o que que eu gostaria da gente combinar aqui? Semana que vem o in person, eu vou fazer aquela nossa reunião de sempre com os líderes de engenharia. Eu queria usá-la como palco para esse lançamento oficial, assim. Então aí se for o que eu tô querendo entender com vocês é se é possível para não sei que dia da semana vai ser, tá?

**Gabriel Da Costa Alves Junior:** M. Yeah.

**Igor Oliveira:** Tá, vou chutar aqui terça-feira, quarta-feira, semana que vem que vai ser essa reunião aí com todo mundo.

  
  

### **00:32:11**

  

**Igor Oliveira:** A gente consegue eh ter o starter kit dos times pronto e a gente bola um materialzinho para vocês passarem pela pela

**Gabriel Da Costa Alves Junior:** Eu

**Igor Oliveira:** plataforma e como que é e fazer um um uma apresentação geral de como vai ser o próximo passo para cada um entrar. Eh, vocês acham que dá para conciliar isso para semana que vem?

**Gabriel Mocelin:** Eu

**Gabriel Da Costa Alves Junior:** acredito que sim.

**Henrique Luiz Sousa:** Ups.

**Gabriel Da Costa Alves Junior:** Com ressalvas paraa fase dois, tá?

**Igor Oliveira:** Não,

**Gabriel Da Costa Alves Junior:** a fase dois,

**Igor Oliveira:** não faz

**Gabriel Da Costa Alves Junior:** que tem essa questão do canal para cada time, essas coisas que a gente acabou de de definir.

**Igor Oliveira:** é isso. Gordas.

**Gabriel Da Costa Alves Junior:** Uhum.

**Gabriel Mocelin:** diria que sim, mas eu me sinto mais seguro até o final da semana.

**Gabriel Da Costa Alves Junior:** Sim.

**Gabriel Mocelin:** para falar isso, falar Igor, ó.

**Gabriel Da Costa Alves Junior:** Ne.

**Gabriel Mocelin:** OK. É, é isso,

**Lucas Souza:** Gente,

**Gabriel Mocelin:** porque a gente vai validar aqui e vai evoluir o que precisa para tentar acelerar esse processo,

  
  

### **00:33:01**

  

**Lucas Souza:** pode a

**Gabriel Mocelin:** né? Perdão, cortei alguém.

**Lucas Souza:** gente pode deixar um uma marcaçãozinha para no fim do dia de quinta a gente dá um uma nova uma garantia se se rola ou

**Igor Oliveira:** Vamos fazer isso.

**Lucas Souza:** se se vai ficar meio capenga.

**Igor Oliveira:** Eu acabei de marcar uma no fim do dia de quinta, então para mim 4 horas seria o ideal, tá? Se vocês puderem, pode puxar lá, Lucas. É, tá bom. A gente já vê plataformas como estarão e aí a gente já vê o material também. Eh, como é que fica, tá? Muito bom. Estamos quase lá, hein? Quase lá.

**Lucas Souza:** ش

**Igor Oliveira:** Então, de takeaway aqui, Gabriel e Fernando vão operacionalizar o rolote da de collections. Momento de teste. Aí, Fernando, atualiza a gente sempre final de cada dia, como é que foi? Expectativa de rolout completo, por favor. Aí, Gabriel, só vamos aí, vamos trocar o canal de interação ali para não ficar louco, a gente não ficar maluco. Eu Fernando usa esse que tá atual para reports e cria um novo pra gente operar operar daí o agente mesmo, tá?

  
  

### **00:34:25**

  

**Gabriel Mocelin:** fechado. Acho que a gente pode ter um leadership, alguma coisa assim, né?

**Igor Oliveira:** Isso é aí, sabe o que eu posso fazer? Eu posso mudar um nome desse. Ah, boa ideia. E aí você pode usar esse nome, sacou?

**Gabriel Mocelin:** Não, não,

**Igor Oliveira:** Nome não.

**Gabriel Mocelin:** não faz isso não,

**Igor Oliveira:** Então vai quebrar.

**Gabriel Mocelin:** porque eu já tô com uma variável setada aí com o ID do canal, aí vou ter que mudar a variável. Aí vai ser uma treta. É melhor criar um novo para nós conversarmos.

**Igor Oliveira:** Ah, não. Você vai criar um novo para conversar, mas aí vai ficar a sujeira antiga aí no canal, pô.

**Gabriel Mocelin:** Mas e tu é um mega problema,

**Igor Oliveira:** Não sei.

**Gabriel Mocelin:** entendeu?

**Igor Oliveira:** É.

**Gabriel Mocelin:** Eu peço para ir aí me deletar as mensagens aí por força bruta aí, não tem problema não.

**Igor Oliveira:** Pode ser, ser. Aí você, bom, você higieniza aí, então. Tá.

**Gabriel Mocelin:** Não, deixa para mim, deixa para mim.

**Igor Oliveira:** É.

  
  

### **00:35:17**

  

**Igor Oliveira:** E tá bom. Aí, deixa eu abrir um novoente.

**Gabriel Mocelin:** Ah, não tem tanta mensagem assim não. Tá tranquilo.

**Igor Oliveira:** Tem muita coisa. T que adicionar o um mesmo. Pera aí. Tá bom. Eu me viro. Vou pôr vocês todos lá. Eh, beleza. Então isso de fase zero, fase um, vamos acelerar. Quinta-feira a gente tem volta aqui no checkpoint para ver se já fechamos e combinar próximos passos com os outros times de engenharia, tá bom? Minha ideia muito é na semana que vem fazer esse lançamento mesmo, fazer um uma tour ali com a turma e aí a partir daí organizar a fila de onboard um por um vai entrando aqui. Acho que como a gente já tá pronta agora entrar e trabalhar na plataforma, não tem por ficar trabalhando muito fora. Então tem uma filinha aí já para cumprir. Eu sei que foram batendo a porta do Gabriel essa semana, então acho que vai ter demora. Beleza. Mais alguém tem algum ponto, Aurélio? alguma preocupação aí na do do rollout, algum ponto para adicionar? Maçã que entrou aí? Bom,

**Eduardo Maçan:** Tranquilo aqui do meu lado.

**Igor Oliveira:** e parabéns aí pelo trabalho, hein? Vai ficar legal. Quase lá. Valeu, turma. Bom dia,

**Eduardo Maçan:** C.

**Gabriel Da Costa Alves Junior:** Olha pessoal,

**Gabriel Mocelin:** Valeu,

**Lucas Souza:** Valeu,

**Gabriel Mocelin:** galera. Até mais.

**Henrique Luiz Sousa:** Valeu,

  
  

### **A transcrição foi encerrada após 00:37:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
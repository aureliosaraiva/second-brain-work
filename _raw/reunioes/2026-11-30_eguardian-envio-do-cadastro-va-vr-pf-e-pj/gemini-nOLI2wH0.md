# **ð Observações**  

 nov. 30, 2026

## **eGuardian: envio do cadastro VA/VR (PF e PJ)**

convidado [Alexandre Lopes](mailto:alexandre.lopes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Joicy Santos](mailto:joicy.santos@creditas.com) [Vitor Gabriel Moura De Oliveira](mailto:vitor.oliveira@creditas.com) [Suzana Nogueira](mailto:suzana.nogueira@creditas.com.br) [Eduardo Aparecido De Siqueira Junior](mailto:eduardo.junior@creditas.com) [Amanda Penalva Tavares Petrole](mailto:amanda.petrole@creditas.com) [Rafaela Musolino](mailto:rafaela.musolino@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [~~Jessica Ximenes Carvalho~~](mailto:jessica.ximenes@creditas.com)

Anexos [eGuardian: envio do cadastro VA/VR (PF e PJ)](https://calendar.google.com/calendar/event?eid=MWkybXR1ZTZxcW4wMTYyOTgya2tjbDhka2Igam9pY3kuc2FudG9zQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?usp=drive_web&tab=t.qsymwsmciwgd) 

  
  

### **Resumo**

Monitoramento de cartões e conformidade regulatória via eGuardian  
  
**Monitoramento de cartões e regulamentação**  
A necessidade de monitorar a base de clientes com cartões visa atender normativas do Banco Central e prevenir lavagem de dinheiro. O envio de dados para o parceiro externo está interrompido há 15 meses.  
  
**Identificação e automação de dados**  
Dados de cartões e depósitos originam-se em aplicações internas e Metabase. A geração e o envio de relatórios devem ocorrer de forma automática em ciclos diários para evitar falhas.  
  
**Restabelecimento do fluxo de dados**  
Não será necessário processar o envio de dados retroativos referentes aos 15 meses anteriores. A prioridade imediata é restabelecer o fluxo existente para cumprir exigências regulatórias.

  
  

### **Decisões**

## **Alinhada**

  - **Início do monitoramento a partir de hoje** O grupo alinhou iniciar o monitoramento de cartões a partir da data atual, sem a necessidade de reprocessar dados retroativos.
  - **Priorização do restabelecimento do fluxo atual** Ficou acordado que o foco inicial será restabelecer o fluxo existente de envio de arquivos para o eGuardian antes de solicitar atualizações de novos campos.

  
  

### **Próximas etapas**

  - \[Leandro Zacarias\] Restabelecer relatórios: Identificar a origem dos dados para o relatório de emissão de cartões e reativar o envio automático. Direcionar o processo para a aplicação de benefícios.
  - \[Leandro Zacarias\] Adicionar campos necessários: Atualizar os relatórios com os campos adicionais exigidos pelo time de conformidade. Realizar esta etapa apenas após a estabilização do fluxo atual de dados.
  - \[Leandro Zacarias\] Centralizar envio relatórios: Criar uma aplicação dedicada para consolidar a geração e envio de todos os relatórios. Evitar a dispersão das informações entre múltiplas aplicações para facilitar a visibilidade e manutenção.
  - \[Leandro Zacarias\] Implementar monitoramento automático: Estabelecer alertas para falhas no upload automático de arquivos. Garantir que o time receba notificações imediatas em caso de interrupção no processo.

  
  

### **Detalhes**

**Contextualização do Monitoramento de Cartões e Requisitos Regulatórios**: Vitor Gabriel Moura De Oliveira e Joicy Santos apresentaram a necessidade de monitorar a base de clientes com cartões, englobando tripulantes com cartões benefícios e colaboradores de empresas parceiras, por meio da plataforma eGuardian, para atender a normativas do Banco Central ([00:00:05](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.s4xb23idz6in)). O monitoramento compreende a análise de inserções de créditos atípicos e a verificação de CPFs de titulares falecidos que possuam saldo remanescente. Aurelio Saraiva identificou que o envio de bases de dados para esse parceiro externo está interrompido há mais de 15 meses ([00:02:05](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.29pfl0sxk59r)). Vitor Gabriel Moura De Oliveira destacou que o acompanhamento dessas movimentações financeiras é essencial para prevenir lavagem de dinheiro, visto que cartões de benefícios representam uma porta de entrada para essa prática ilícita ([00:03:08](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.rf5ykfu70a21)).

-----

**Identificação de Fontes de Dados e Aplicações Envolvidas**: Amanda Penalva Tavares Petrole explicou que os dados referentes a solicitações de cartões e depósitos bem-sucedidos são armazenados no Metabase e originados nas aplicações internas de negócio ([00:03:58](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.3yr4ombtycn)). Aurelio Saraiva detalhou que o envio de informações dependia de duas aplicações distintas: o PMIT Person, responsável por dados de emissão de cartões e depósito de saldo, que foi desativado; e o PMIT Transaction, encarregado de relatórios diários de transações de compras em estabelecimentos, que permaneceu inativo por 15 meses ([00:05:51](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.ynx9b5522mn)).

-----

**Alinhamento sobre Automação e Responsabilidade de Monitoramento**: Vitor Gabriel Moura De Oliveira ressaltou que a geração e o envio dos relatórios devem ocorrer de forma automática em ciclos diários (D-1 ou D+1) para evitar atrasos na detecção de fraudes ([00:07:34](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.eixz0xh5vf6e)). Embora Eduardo Aparecido De Siqueira Junior tenha questionado se o time de operações deveria auditar falhas, Alexandre Lopes e Vitor Gabriel Moura De Oliveira esclareceram que o monitoramento ativo e a análise de alertas cabem ao time de PLD em conjunto com Joicy Santos, enquanto eventuais falhas técnicas de infraestrutura acionam o suporte tecnológico ([00:08:28](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.55mun5nz04mc)). Amanda Penalva Tavares Petrole pontuou que o time de operações não possui acesso direto à geração automatizada por trás dos sistemas, reforçando a necessidade de envolvimento do time de tecnologia ([00:10:58](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.cv0hjxije6ob)).

-----

**Contextualização Técnica e Restabelecimento do Fluxo de Transações**: Eduardo Aparecido De Siqueira Junior repassou o contexto da demanda para Leandro Zacarias, explicando a interrupção no envio de relatórios de criação e transação de cartões para o fornecedor externo devido a alterações nas bases de tecnologia ([00:11:40](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.2ysek1if4lo2)). Aurelio Saraiva confirmou que a aplicação PMIT Person foi definitivamente desligada, enquanto a aplicação PMIT Transaction sofreu falhas silenciosas por troca de biblioteca e ficou inativa por 15 meses ([00:12:53](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.hfrp73gjkt0w)). Alexandre Lopes explicou que o processo gera arquivos automaticamente no S3 e os encaminha via FTP para a plataforma externa, fluxo que precisa ser reativado e monitorado, com Aurelio Saraiva informando que já corrigiu o problema do PMIT Transaction ([00:13:33](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.p3ofq99f69ow)).

-----

**Restrições de Acesso à Plataforma e Escopo de Envio Retroativo**: Vitor Gabriel Moura De Oliveira vetou a liberação de acesso à plataforma para o time de operações devido a restrições exclusivas da equipe de PLD, determinando que qualquer falha técnica seja canalizada por meio de Alexandre Lopes ([00:15:49](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.qe8t49tosv3d)). Em relação ao período de inatividade, Vitor Gabriel Moura De Oliveira determinou que não será necessário processar o envio de dados retroativos referentes aos 15 meses anteriores, devendo o sistema reiniciar a partir da data atual. A urgência no restabelecimento foi justificada por exigências regulatórias do Banco Central e pela busca de um selo de conformidade ([00:16:58](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.evx091u4707t)).

-----

**Próximos Passos e Planejamento de Arquitetura Futura**: Aurelio Saraiva relatou que a correção do PMIT Transaction passou a rodar na madrugada para validação de resultados ([00:17:27](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.onkmkt79fy8f)), enquanto Leandro Zacarias apontou que a desativada aplicação PMIT Person precisará ser realocada para o escopo de benefícios. Alexandre Lopes orientou que a prioridade imediata é restabelecer o fluxo existente, para somente depois solicitar atualizações de novos campos e layouts ([00:18:04](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.95icxo9yqeib)). Aurelio Saraiva sugeriu a criação futura de uma aplicação centralizada para o envio consolidado de dados a fim de evitar falhas de visibilidade. Leandro Zacarias alinhará os desdobramentos com Jason, Jonas, Duda, Lucas e Amanda Penalva Tavares Petrole por meio do canal eGuardian ([00:18:43](https://docs.google.com/document/d/1jdij1-x9MTqa-gV4WffjRXKO8gqQNOXTxI-nOLI2wH0/edit?ouid=108913238464406425154#heading=h.5uiclybxy7i4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=KkzFHeduObEzOTUuoLwXDxIYOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 30, 2026

## **eGuardian: envio do cadastro VA/VR (PF e PJ) - Transcrição**

### **00:00:05**

  

**Aurelio Saraiva:** Oi, pessoal.

**Vitor Gabriel Moura De Oliveira:** Olá,

**Eduardo Aparecido De Siqueira Junior:** Tá.

**Alexandre Lopes:** Tá. Boa tarde,

**Vitor Gabriel Moura De Oliveira:** tudo bem?

**Aurelio Saraiva:** A gente incluiu alguém de cartões aqui nesse

**Eduardo Aparecido De Siqueira Junior:** Cartão de crédito ou cartão de benefício?

**Aurelio Saraiva:** cartão em benefício.

**Vitor Gabriel Moura De Oliveira:** Pertão. Me difícil.

**Aurelio Saraiva:** G de ataque.

**Eduardo Aparecido De Siqueira Junior:** Temos eu e a Amanda de cartão de benefícios aqui

**Aurelio Saraiva:** Ah, tá beleza.

**Vitor Gabriel Moura De Oliveira:** Gente, vou só vou

**Eduardo Aparecido De Siqueira Junior:** de Zacarias, né, que tá aqui no convite, mas eu não sei

**Aurelio Saraiva:** Ah, tá. Porque na verdade eh pessoas de tec de cartão que são importantes aqui, né? porque senão a gente não consegue eh tipo, a gente não vai ter não vai sair com ação aqui dessa reunião, né?

**Eduardo Aparecido De Siqueira Junior:** Sim, deixa eu chamar o pessoal de tec então para ver se se o Zaca apareceu a Amanda Tavares. Sim. Ô, ô, Aurélio, até pra gente ter um pouquinho mais de ciência do do assunto, o que que que seria essa mudança?

  
  

### **00:01:17**

  

**Eduardo Aparecido De Siqueira Junior:** O que que a gente mais ou menos vai precisar fazer? que eu não tava envolvido nessas o que tava acontecendo.

**Aurelio Saraiva:** É, eu também não sei, tá? Se eu mapei ali, mas eu não sei o que precisa ser modificado, tá?

**Vitor Gabriel Moura De Oliveira:** Gente, eh, vou esperar, mas assim, al ninguém aqui é do time da Suzana, não, né?

**Eduardo Aparecido De Siqueira Junior:** do e

**Vitor Gabriel Moura De Oliveira:** Ah, vocês dois são no time da Suzana.

**Amanda Penalva Tavares Petrole:** Sim, somos isso.

**Vitor Gabriel Moura De Oliveira:** Ah, boa. Mas, gente, basicamente vou trazer um contexto, eh, que atualmente a gente tem uma plataforma hoje dentro da Acreditas. Desculpa, meu nome é Vitor e a Joy aqui comigo é do time de PLD. A gente fica na parte de PLD compliance e atualmente dentro da Creditas a gente tem o Guardian. O E Guardian hoje é uma empresa que monitora toda a nossa base de clientes. O que que a gente identificamos recentemente?

  
  

### **00:02:05**

  

**Vitor Gabriel Moura De Oliveira:** eh que a questão de cartões, todos os clientes cartões, seja tripulantes que têm cartões benefícios e seja empresas parceiras que disponibilizam cartões paraos seus colaboradores, a gente não tem o monitoramento desses cartões. E hoje trazendo para uma questão de Banco Central, eu preciso acompanhar tanto a inserção de crédito nesses cartões pra gente entender se esses créditos são créditos atípicos, tanto a questão de se esse cliente que tem o cartão, ele tá com CPF falecido, porque caso ele esteja com CPF falecido, eu preciso entender se tem saldo naquele cartão e preciso comunicar o Banco Central. A gente tem algumas questões regulatórias que a gente precisa cumprir por aqui. O Aurélio fez pra gente um favor de analisar uma engenharia reversa, porque a gente não sabia quem que enviava as bases para essa plataforma. A gente só sabia que essa base deveria ser enviada. E o Aurélio entendeu que essa base já está parada há mais de 15 meses. A gente não envia uma base para esse parceiro, tanto de novos cartões que são enviados, quanto de transações desses cartões que são inseridas, um relatório ou algo do tipo.

  
  

### **00:03:08**

  

**Vitor Gabriel Moura De Oliveira:** E a gente precisa fazer isso porque enquanto scd eu preciso monitorar esses cartões, tanto a base de clientes que tem o cartão, quanto as movimentações que acontecem dentro desse cartão. Quando eu falo de movimentações, eu sei que a gente não tem um documento claro que dá para ver todas as movimentações daquele cliente no cartão, mas eu preciso entender, por exemplo, se hoje a Amanda recebe R$ 900 de ticket, vez que vem a Amanda recebe, por exemplo, 100.000, é uma variação muito grande. E isso meu sistema vai pegar com esses relatórios, que ele vai entender qual que é o padrão da Amanda, qual que é o padrão da empresa da Amanda e ele vão me trazer relatórios pra gente analisar porque teve essa mudança no recebimento da Amanda, porque é um cartão de benefícios. E hoje a gente sabe que é uma grande porta de entrada para utilização de lavagem de dinheiro. Então a gente precisa ter essas informações.

**Amanda Penalva Tavares Petrole:** Tá.

  
  

### **00:03:58**

  

**Vitor Gabriel Moura De Oliveira:** Os pontos que a gente não,

**Amanda Penalva Tavares Petrole:** Ah,

**Vitor Gabriel Moura De Oliveira:** eu ia falar com os pontos que a gente chegou à conclusão que a gente olhou, falou: "Ah, beleza, entendemos que isso estava eh essa importação tinha parado, a gente não sabe por a gente precisa que essa importação aconteça e a gente precisa de uma área que fique responsável por ter esses essas informações. E hoje a gente entendeu que a área que teria mais sentido seria o time da Susana, que hoje que entende o que que entra, quais as bases de cartões que tem, que fazem validação, enfim, etc. Quer complementar, Joy?

**Joicy Santos:** Não, por eh por enquanto é isso também. F tá ótimo.

**Amanda Penalva Tavares Petrole:** É,

**Vitor Gabriel Moura De Oliveira:** Pode

**Amanda Penalva Tavares Petrole:** vamos lá. Hoje em dia a gente utiliza as informações, elas são todas registradas no Metabase, tá? Tanto quando a empresa solicita o cartão pro colaborador, a gente fica com todos os dados dele armazenados no Metabase.

  
  

### **00:04:49**

  

**Amanda Penalva Tavares Petrole:** Eh, e também quando a empresa pede o saldo e o saldo acontece, tá? Às vezes a empresa pede o saldo, pediu errado, não paga e o e cancela e não é depositado nenhum valor. Então a gente tem no Metabase também tudo que é depositado com sucesso para cada cartão de cada colaborador, tá? Eh, então são informações eh fáceis de trazer. Agora, eu só não sei se seriam informações eh recorrentes, qual a recorrência desses relatórios, dessas desses dessas informações, eh,

**Rafaela Musolino:** Yeah.

**Amanda Penalva Tavares Petrole:** e como isso era, como subiam isso no passado para esse, para esse parceiro, como funcionava?

**Vitor Gabriel Moura De Oliveira:** É, esse é o ponto. A gente não tem muitas informações. Tudo que a gente conseguiu identificar foi o qual Aurélio fez de engenharia reversa, porque não tinha algo muito documentado.

**Aurelio Saraiva:** Uhum.

**Vitor Gabriel Moura De Oliveira:** Да.

**Aurelio Saraiva:** É, até então esse negócio não funciona direito, tá? E a gente tinha um processo automático aí que mandava informação, tá, de cartão, mas eh faz alguns meses já que ele não funciona, tá?

  
  

### **00:05:51**

  

**Amanda Penalva Tavares Petrole:** Tá,

**Aurelio Saraiva:** Então, a gente tinha duas aplicações.

**Amanda Penalva Tavares Petrole:** mas dá pra gente saber quais eram as informações certinho?

**Aurelio Saraiva:** Eh, dá dá dá para saber quais são os campos que tinha em cada sistema, né, e tudo mais, né, que tem lá o layout, né, que é mandado o documento TT pro Guard, né, então dá para saber exatamente o que que era preenchido, tá? Eh, não sei te falar agora, tá? ter que olhar no documento que eu tenho ali, o que que era enviado, posso compartilhar depois contigo. Eh, e assim, a gente basicamente tinha dois sistemas que envolviam no envio de informação, tá? Tem um que manda eh informações sobre emissão de cartão, tá? E depósito de estaldo, ou seja, é um relatório especificamente só para isso, tá?

**Amanda Penalva Tavares Petrole:** Tá. É,

**Aurelio Saraiva:** Aí

**Amanda Penalva Tavares Petrole:** as informações provavelmente que populavam isso são do metabase, tá?

**Aurelio Saraiva:** eh,

**Amanda Penalva Tavares Petrole:** Agora eu não sei como elas funcionavam de forma automática.

**Aurelio Saraiva:** isso é o meta, é na é na verdade no metabase, tá?

  
  

### **00:06:45**

  

**Aurelio Saraiva:** O Metabase não tem informação nenhuma, né? Os bancos de dados são nossas aplicações, né?

**Amanda Penalva Tavares Petrole:** Isso. Isso.

**Aurelio Saraiva:** Metabase ele só só acessa,

**Amanda Penalva Tavares Petrole:** Puxava. É isso. Exatamente.

**Aurelio Saraiva:** né? Mas eh, ou seja, aí tinha uma aplicação e essa aplicação que mandava essas informações de saldo ou novos cartões, ela nem existe mais. desligou ela inclusive e ela não funcionava mais para para mais nada,

**Eduardo Aparecido De Siqueira Junior:** Так.

**Amanda Penalva Tavares Petrole:** Entendi.

**Aurelio Saraiva:** tá?

**Amanda Penalva Tavares Petrole:** Tem os nomes dessas aplicações,

**Aurelio Saraiva:** Aí a gente tinha uma eh tem uma chama payment

**Amanda Penalva Tavares Petrole:** certinho?

**Aurelio Saraiva:** payment person, tá?

**Eduardo Aparecido De Siqueira Junior:** He.

**Aurelio Saraiva:** Que é o que mandava essas informações, ela foi desligada. E a outra a aplicação é PMIT transaction, tá? Aí esse é outro relatório que era mandado também. Aí, esse sim é o de transação, ou seja, a cada estabelecimento, a cada compra que é feita com cartão, a cada aquela vez que eu vou usando, né, e gerar um relatório também, tá?

  
  

### **00:07:34**

  

**Aurelio Saraiva:** Não sei exatamente, eh, eu acho que ela mandaram diariamente essa informação, tá? Automático de transações,

**Amanda Penalva Tavares Petrole:** de transações.

**Aurelio Saraiva:** todas as transações do cliente eram mandado também para relatório, tá? Esse é o que tá 15 meses sem mandar, tá?

**Eduardo Aparecido De Siqueira Junior:** Posso tirar uma dúvida?

**Aurelio Saraiva:** Diz aí,

**Eduardo Aparecido De Siqueira Junior:** A ideia da nossa conversa aqui é ter alguém do time de operações que vai mandar isso manualmente pros clientes ou a gente quer construir, reconstruir a estrutura que fazia esses envios automáticos. Só para eu entender para onde eu direcionava ela assim.

**Aurelio Saraiva:** isso deveria ser automático.

**Vitor Gabriel Moura De Oliveira:** as duas vertentes. as duas vertentes. Isso precisa ser automático, porque a gente precisa ter um acompanhamento diário, porque, por exemplo, eu não posso esperar um mês para ver que tá acontecendo uma lavagem de dinheiro dentro da Creditas. Então, esses relatórios eles precisam acontecer pelo menos num D, D -1, D+1, independente eh essas transações, igual já acontecia diariamente.

  
  

### **00:08:28**

  

**Vitor Gabriel Moura De Oliveira:** E a gente precisa de um setor responsável para acompanhar essas movimentações, porque acaba que isso impacta diretamente em operações.

**Eduardo Aparecido De Siqueira Junior:** Que que perdão.

**Vitor Gabriel Moura De Oliveira:** É essa.

**Amanda Penalva Tavares Petrole:** Como assim acompanhar?

**Eduardo Aparecido De Siqueira Junior:** É, o que que você quer dizer com acompanhar? Acompanhar seria tipo assim, eu vou estruturar um relatório que ele vai dar um alerta e eu vou pegar esse alerta e comunicar alguém.

**Vitor Gabriel Moura De Oliveira:** Na verdade, o relatório ele vai ser enviado paraa plataforma que hoje faz os nossos alertas. O que a gente precisa é de uma área que fique responsável literalmente, porque, por exemplo, se o relatório der qualquer erro, a área que é responsável por esse relatório. E hoje a gente vê que a área responsável seria operações, seria abaixo do time da Susana, que fica com a parte de cartões, porque eu entendo que o relatório ele precisa funcionar. O Aurélio, igual Aurélio falou, ele vai acontecer de forma automática, mas igual, por exemplo, várias vezes alguns relatórios nossos dá erro e não é importado direito por uma informação ou dá algum erro.

  
  

### **00:09:17**

  

**Vitor Gabriel Moura De Oliveira:** A gente precisa de um setor responsável para acompanhar esses relatórios. Não, não falo acompanhar diariamente, mas assim, se der qualquer bug, alguém precisa ser acionado.

**Amanda Penalva Tavares Petrole:** é que,

**Eduardo Aparecido De Siqueira Junior:** Mhm.

**Amanda Penalva Tavares Petrole:** por exemplo, se gerar de forma automática e subir erro, a gente não vai conseguir acompanhar isso, tá? Só pensando assim, como ficaria uma estrutura nesse caso.

**Alexandre Lopes:** Eh, ô Amanda, no caso aí vocês mandam o arquivo e se der erro o Vittor e a Joyce não vai ver na plataforma. Aí eles me aciona às vezes eu vou olhar se o serviço tá parado, se o arquivo não subiu na SFTP. Então, eh, é assim, você vai mandar as informações, mas quem monitora é o Víor e a Joice.

**Joicy Santos:** Eh,

**Vitor Gabriel Moura De Oliveira:** A gente

**Joicy Santos:** a gente olha diariamente

**Amanda Penalva Tavares Petrole:** Tá. Mas então, qual seria o nosso monitoramento? Só se gerou o arquivo, é isso?

**Eduardo Aparecido De Siqueira Junior:** Yes.

  
  

### **00:10:05**

  

**Aurelio Saraiva:** Sim.

**Vitor Gabriel Moura De Oliveira:** é basicamente é porque isso a gente precisa de uma área responsável.

**Aurelio Saraiva:** Não, acho que isso. Vamos lá. Assim,

**Vitor Gabriel Moura De Oliveira:** Super.

**Aurelio Saraiva:** é assim, eh, uma coisa é erro na geração do arquivo, outra coisa é o monitoramento das transações e alerta, tá? Monitoramento de transações de alerta é a responsabilidade do guard e junto com a Joice. E aí, eh, pessoal que monitora isso que tá rolando lá, tá? Só que eh eh aí a gente tem o processo de envio dessas informações automáticas. Eu não tô nem entrando no mérito dessas informações estão com alerta ou não estão com alerta. Eu preciso gerar isso aí de forma recorrente manualmente, eh, automaticamente, tá? Então assim, a gente vai precisar de eh algum time que controle essas informações e monitore eh e monitore isso. Ou seja, se parou de funcionar ontem de noite, que deveria ter mandado o relatório e não mandou, cara, eh eh responsabilidade é do time que tá monitorando essas informações, no caso do time de tec aqui, né?

  
  

### **00:10:58**

  

**Amanda Penalva Tavares Petrole:** É,

**Eduardo Aparecido De Siqueira Junior:** M.

**Amanda Penalva Tavares Petrole:** eu acho que não seria aqui em operações, tá?

**Aurelio Saraiva:** Isso é isso seria o time de tec aqui,

**Amanda Penalva Tavares Petrole:** É isso que eu tô tentando entender,

**Aurelio Saraiva:** porque não necessariamente time de operações.

**Amanda Penalva Tavares Petrole:** porque a gente mesmo, Exato. A gente mesmo não teria nenhum acesso a essa geração, tá? Se ela vai ocorrer de forma automática, vai ser por trás via. E aí a gente mesmo não teria ação em cima disso, tá? Eu acho que ele seria o pessoal de tec. Alguém responde a você, Du, para entrar aqui nessa conversa.

**Eduardo Aparecido De Siqueira Junior:** O Zacarias falou que não consegue. O Leandro tá nem respondeu.

**Amanda Penalva Tavares Petrole:** É porque eu acho que de qualquer forma, gente,

**Eduardo Aparecido De Siqueira Junior:** Eu tenho

**Amanda Penalva Tavares Petrole:** a gente vai precisar deles, tá? Eh, tanto para eles entenderem eh quais eram os arquivos gerados, como funcionava isso de forma automática para restabelecer isso, eh, e voltar a gerar, enviar de forma automática.

  
  

### **00:11:40**

  

**Amanda Penalva Tavares Petrole:** A, o Zaca conseguiu.

**Leandro Zacarias:** Boa tarde.

**Amanda Penalva Tavares Petrole:** Boa tarde, Zaca. Eh, e aí eles agora o Zaca entrou, vai conseguir ajudar a gente, tá? Acho que a gente precisa dar um contexto aí para ele,

**Leandro Zacarias:** Espero que sim.

**Amanda Penalva Tavares Petrole:** gente.

**Eduardo Aparecido De Siqueira Junior:** deixa eu dar o deixa eu dar o contexto geral para ver se eu também entendi o problema,

**Leandro Zacarias:** Tá,

**Eduardo Aparecido De Siqueira Junior:** tá?

**Leandro Zacarias:** tá bom.

**Eduardo Aparecido De Siqueira Junior:** Ô Zaca, o Vitor e a Joyce, eles são dos times de PLD, né?

**Leandro Zacarias:** Uhum.

**Eduardo Aparecido De Siqueira Junior:** Controlam a lavagem de dinheiro e eles têm um fornecedor que recebia diversos relatórios aqui do cartão de benefícios, tá?

**Leandro Zacarias:** Tá.

**Eduardo Aparecido De Siqueira Junior:** Relatório de criação de cartão e relatório de transação.

**Leandro Zacarias:** Uhum.

**Eduardo Aparecido De Siqueira Junior:** O que acontece é, como o time de tech mexeu em algumas bases, as automações que a gente tinha que enviava essas informações para esse fornecedor, eh,

**Leandro Zacarias:** Aham.

  
  

### **00:12:16**

  

**Eduardo Aparecido De Siqueira Junior:** não tá rolando mais. Então, o que que a gente precisa discutir?

**Leandro Zacarias:** Tá bom.

**Eduardo Aparecido De Siqueira Junior:** a gente precisa primeiro restabelecer o envio desses relatórios para o fornecedor. Assim o time do Vitor e da Joyce conseguem monitorar a lavagem de dinheiro para evitar qualquer problema e etc. Eh,

**Leandro Zacarias:** Uhum.

**Eduardo Aparecido De Siqueira Junior:** e em paralelo, eles estão pedindo pra gente eh pra gente aqui do time de operações ficar responsável por monitorar o upload desse arquivo. Ou seja, ou a gente ou o time de vocês de ficaria responsável por todo dia confirmar se o arquivo foi

**Leandro Zacarias:** Tá.

**Eduardo Aparecido De Siqueira Junior:** enviado corretamente, se deu algum erro, se não deu erro, entendeu?

**Leandro Zacarias:** Uhum.

**Eduardo Aparecido De Siqueira Junior:** É isso que a gente tá discutindo aqui em termos geral. É isso, gente. Falei certinho. Ja.

**Aurelio Saraiva:** É, é, é isso. Assim, tá?

  
  

### **00:12:53**

  

**Aurelio Saraiva:** Só complementando, Zaca. Eh,

**Leandro Zacarias:** Ah,

**Aurelio Saraiva:** a gente tem, a gente tem duas aplicações que mandaram esses arquivos, tá?

**Leandro Zacarias:** tá.

**Aurelio Saraiva:** Uma delas é a PMIT, Pit Person, tá?

**Leandro Zacarias:** Hum.

**Aurelio Saraiva:** Que a gente desligou ela e não faz mais sentido.

**Leandro Zacarias:** Aí desativou.

**Aurelio Saraiva:** É assim,

**Leandro Zacarias:** Aham.

**Aurelio Saraiva:** a gente não vai reativar ela por causa desse desse desse problema,

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** tá? Porque não faz sentido mandar uma aplicação só para mandar esse relatório,

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** né? Precisa ver onde que a gente deveria mandar esse relatório novamente, né?

**Leandro Zacarias:** Tá.

**Aurelio Saraiva:** Eh, e tem uma outra chamada PMIT transaction, tá? que também mandava sem informação, ou seja, né, a permitir parece mandar informação de toda vez que eu emitia um cartão e toda vez que eu inseria o saldo da no cartão,

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** eu mandava um relatório, tá?

**Leandro Zacarias:** Tá.

**Aurelio Saraiva:** Quanto que eu tava depositando e quanto que o cartão era criado e tudo mais.

**Leandro Zacarias:** Uhum.

  
  

### **00:13:33**

  

**Aurelio Saraiva:** E a P transaction mandava o relatório de tudo que era transação do cartão, ou seja, tudo que eu gasto no cartão e era era gerava o relatório e mandava, tá? Essa PM transaction, ela tá 15 meses pelo menos, eh, que ela não mandou relatório, tava algum erro lá.

**Leandro Zacarias:** Hum.

**Aurelio Saraiva:** há muito tempo silencioso em no processo,

**Leandro Zacarias:** Tá.

**Aurelio Saraiva:** tá?

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** E aí é o que a gente vai precisar é que eh esse relatório seja gerado novamente, né?

**Leandro Zacarias:** Tá.

**Aurelio Saraiva:** Eh, seja enviado aí pro guard, no caso feito upload no nosso S3 ali, né? Eh, e aí a gente tem que colocar monitoramento pro time garantir que isso é enviado todas as vezes,

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** tá? Eh,

**Leandro Zacarias:** Ficou clar boa.

**Aurelio Saraiva:** é isso que tá tá rolando aí, tá? O o o erro do envio,

**Leandro Zacarias:** Tranquilo.

**Aurelio Saraiva:** tá? Não é erro no eGuardian, tá? Foi um erro de troca de biblioteca da aplicação, entrou em conflito e ficou meio que silencioso lá, ninguém monitorando.

  
  

### **00:14:23**

  

**Leandro Zacarias:** Tá bom. Não ficou claro. Então, eh, acho que investigar no código ali, né, onde que ele fazia, gerava esse relatório. Pelo que eu entendi, é automático, ele jogava no S3. Aí tinha uma pessoa que pegava no S3 e enviava pro Guardian. Ou também era automático esse processo?

**Vitor Gabriel Moura De Oliveira:** O Alê vai saber falar melhor com a gente.

**Alexandre Lopes:** automático. É automático ele jogar dentro de um SFTP lá no

**Leandro Zacarias:** É automático. Tá bom.

**Alexandre Lopes:** Guardian.

**Leandro Zacarias:** Ah, tá. Então, mas já tinha uma aplicação monitorando SS3. Então, a gente só não tá gerando o nosso papel aqui em aqui em HREC, é só gerar o arquivo e colocar no S3,

**Aurelio Saraiva:** Isso.

**Alexandre Lopes:** É,

**Leandro Zacarias:** tá bom?

**Alexandre Lopes:** já a aplicação do S3 pro SFT, pro FTP, eu não sei também se tá funcionando. Ah, não, deve tá, porque tem arquivo chegando agora de cliente.

**Leandro Zacarias:** Tá bom.

**Alexandre Lopes:** Deve tá.

**Leandro Zacarias:** Beleza.

**Aurelio Saraiva:** Tem é que tem é que tem outra integração com data, tá?

  
  

### **00:15:12**

  

**Aurelio Saraiva:** Aí não tem nada a ver com o cartão,

**Alexandre Lopes:** Ah,

**Aurelio Saraiva:** mas tem a ver com o alto, tá? Então, toda vez que a gente gera um empréstimo de alta, aí a gente também manda a informação pro guard também um relatório à parte lá também que não

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** tem relação com o cartão.

**Leandro Zacarias:** Aí comprova que tá funcionando o fluxo.

**Alexandre Lopes:** isso

**Aurelio Saraiva:** É,

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** comprova, comprova que o caminho de data funciona. Não,

**Eduardo Aparecido De Siqueira Junior:** Eu

**Aurelio Saraiva:** não comprova que o caminho de permit funciona.

**Leandro Zacarias:** Uhum. É. A gente vai ter que jogar o arquivo lá e e monitorar para ver se vai funcionar,

**Alexandre Lopes:** Isso.

**Leandro Zacarias:** tá bom?

**Eduardo Aparecido De Siqueira Junior:** tenho até uma dúvida sobre esse último ponto rapidinho do monitoramento do arquivo.

**Leandro Zacarias:** Uhum.

**Eduardo Aparecido De Siqueira Junior:** Quem, pelo que eu entendi, quem quem hoje se tiver algum problema de arquivo não recebido, quem verifica hoje é o Alexandre, né? Alexandre Lopes que tá aqui com a gente,

  
  

### **00:15:49**

  

**Vitor Gabriel Moura De Oliveira:** A gente consegue identificar antes do alê, mas a gente comunica ele.

**Alexandre Lopes:** Isso.

**Eduardo Aparecido De Siqueira Junior:** tá? Mas, por exemplo, como eu aqui de operações, vou confirmar que o arquivo subiu bonitinho como deveria, vocês me passam um acesso na plataforma para eu conseguir olhar isso ou o Alexandre tem algum painel em algum lugar que exibe a recorrência da aplicação, se deu certo, se não deu, se deu erro, se não deu?

**Alexandre Lopes:** Não,

**Vitor Gabriel Moura De Oliveira:** Então,

**Alexandre Lopes:** eu não tenho,

**Eduardo Aparecido De Siqueira Junior:** Isso existe de alguma forma?

**Vitor Gabriel Moura De Oliveira:** a

**Alexandre Lopes:** eu não tenho painel, eu sou acionado pelo Víor. Quando dá problema, ele me aciona, aí eu entro na máquina e vou fazer uma investigação.

**Vitor Gabriel Moura De Oliveira:** eh eu acho que aí

**Alexandre Lopes:** Mas eu não tenho um painel.

**Leandro Zacarias:** Так.

**Alexandre Lopes:** Так.

**Vitor Gabriel Moura De Oliveira:** vou trazer um contexto a gente não pode liberar acesso da plataforma porque acaba que é uma plataforma liberada exclusivamente pro time de PLD.

  
  

### **00:16:28**

  

**Vitor Gabriel Moura De Oliveira:** Então o que vai acontecer vai ser esse fluxo reverso. Às vezes a gente vai comunicar o Alexandre, o Alexandro vai entender se o erro veio do arquivo que subiu ou se o arquivo não subiu. Aí eu acho que ficaria mais que a questão do time de tec. Então, no fim das contas,

**Leandro Zacarias:** Uhum.

**Vitor Gabriel Moura De Oliveira:** para entender o o erro interno,

**Eduardo Aparecido De Siqueira Junior:** É porque se a gente aqui em operações não consegue monitorar,

**Leandro Zacarias:** A gente tem que monitorar, tá bom?

**Eduardo Aparecido De Siqueira Junior:** não faz nem isso.

**Leandro Zacarias:** A gente tem que colocar algum alerta.

**Eduardo Aparecido De Siqueira Junior:** Não sei se nem faz sentido.

**Leandro Zacarias:** Uma outra dúvida,

**Vitor Gabriel Moura De Oliveira:** é,

**Leandro Zacarias:** esse arquivo é diário? É todos os dias que gera um arquivo?

**Alexandre Lopes:** Sì.

**Vitor Gabriel Moura De Oliveira:** eu preciso que aconteça diário,

**Leandro Zacarias:** Tá. E esses tempo, esse tempo que a gente ficou sem enviar, a gente tem que enviar retroativo?

  
  

### **00:16:58**

  

**Vitor Gabriel Moura De Oliveira:** não.

**Leandro Zacarias:** Não.

**Vitor Gabriel Moura De Oliveira:** Vamos, vamos começar do zero a partir do dia um hoje.

**Leandro Zacarias:** Tá bom.

**Vitor Gabriel Moura De Oliveira:** Eh,

**Leandro Zacarias:** Menos mal. Tô pensando já que seria complicado,

**Vitor Gabriel Moura De Oliveira:** é a botei é porque a gente identificou recente isso.

**Leandro Zacarias:** né? Pegar tu passada. Tá bom.

**Vitor Gabriel Moura De Oliveira:** Aí até trago dois pontos para vocês.

**Leandro Zacarias:** Uhum.

**Vitor Gabriel Moura De Oliveira:** É, a gente precisa que isso tenha uma prioridade por ser questão regulatória e até porque a gente tá atrás de um selo e

**Leandro Zacarias:** Tá bom.

**Vitor Gabriel Moura De Oliveira:** pro Banco Central. Então a gente precisa de urgência para que isso seja restabelecido. Vamos começar do dia zero. Então tipo assim, conversamos hoje,

**Leandro Zacarias:** Uhum,

**Vitor Gabriel Moura De Oliveira:** o dia que vocês conseguir vai ser o dia inicial desses relatórios e o que foi para trás a gente tá estruturando aqui com a nossa

  
  

### **00:17:27**

  

**Leandro Zacarias:** tranquilo.

**Vitor Gabriel Moura De Oliveira:** diretora como vai fazer.

**Leandro Zacarias:** Tá saindo daqui,

**Joicy Santos:** É,

**Leandro Zacarias:** eu já vou escrever isso pra gente precisar,

**Vitor Gabriel Moura De Oliveira:** M.

**Aurelio Saraiva:** É, eu até até para saber,

**Leandro Zacarias:** tá bom?

**Joicy Santos:** is aqui.

**Aurelio Saraiva:** tá, Zaca? Eh,

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** eu reativei, eh, eu corrigi o problema do do PM de Transaction de enviar o relatório hoje,

**Leandro Zacarias:** Hum.

**Aurelio Saraiva:** tá?

**Leandro Zacarias:** Ah,

**Aurelio Saraiva:** Então, assim,

**Leandro Zacarias:** legal.

**Aurelio Saraiva:** eh, amanhã talvez a gente devolver algum resultado, porque ele roda de madrugada, tá, processo de sincronização.

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** Então,

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** a gente vê se tá funcionando. Então, se tiver tudo funcionando,

**Leandro Zacarias:** Então é só o de Boa,

**Aurelio Saraiva:** é o meio caminho, né?

**Leandro Zacarias:** boa.

**Aurelio Saraiva:** Aí a gente vai ver lá chegando.

**Leandro Zacarias:** Só precisa resolver o de payment person que a gente vai ter que pensar onde vai ficar, tá? provavelmente benefits, imagino.

**Vitor Gabriel Moura De Oliveira:** Aí só complementando,

  
  

### **00:18:04**

  

**Leandro Zacarias:** M.

**Joicy Santos:** M.

**Vitor Gabriel Moura De Oliveira:** Aê, eu não sei como que tá a questão de migrar os arquivos, se você, o Aurelio tá falando junto ou se você tá fazendo sozinho.

**Aurelio Saraiva:** No.

**Vitor Gabriel Moura De Oliveira:** Alê,

**Alexandre Lopes:** Não, não.

**Vitor Gabriel Moura De Oliveira:** só confirma para mim se esses arquivos vão entrar na nova versão que a gente precisa.

**Alexandre Lopes:** Então, por enquanto agora nós estamos só resolvendo o problema de não vir informação, a atualização e os novos campos. Primeiro a gente tinha que saber da onde vinha as informações, agora já a gente já sabe onde é as origens. Aí agora a gente tem que voltar pra origem e falar: "Ó, agora nós precisamos desses campos adicionais,

**Leandro Zacarias:** Tá bom.

**Vitor Gabriel Moura De Oliveira:** Опа.

**Leandro Zacarias:** Primeiro só reativar o fluxo,

**Vitor Gabriel Moura De Oliveira:** Yeah.

**Alexandre Lopes:** né?" Esse isso é porque o vai precisar passar para uma atualização que

**Leandro Zacarias:** depois a gente pensa no layout de novo. Uhum.

**Alexandre Lopes:** pede novos campos.

**Leandro Zacarias:** Tá bom.

**Alexandre Lopes:** Então, primeiro vamos arrumar, né?

  
  

### **00:18:43**

  

**Leandro Zacarias:** Uhum.

**Alexandre Lopes:** Fois para funcionar. Aí vamos pedir os novos campos.

**Leandro Zacarias:** Fechou.

**Alexandre Lopes:** Só para porque se misturar tudo, talvez se der aí no final melhor a gente põe para funcionar,

**Leandro Zacarias:** Uhum. Só restabelece,

**Alexandre Lopes:** atualiza e isso.

**Leandro Zacarias:** né, ois. Uhum.

**Aurelio Saraiva:** É. E e aí depois depois na na hora de funcionar, Zaca,

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** é muito provavelmente é melhor a gente criar uma aplicação dedicada só para mandar tudo de uma vez só, sabe? Porque do que ficar espalhado hoje em várias aplicações,

**Leandro Zacarias:** Uhum. Sim.

**Aurelio Saraiva:** a gente perde visibilidade e para de funcionar e ninguém lembra,

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** tá? Foi bem,

**Leandro Zacarias:** Podia ser só essas essas aplicações emitem evento e a gente

**Aurelio Saraiva:** foi bem difícil, é, foi bem difícil descobrir.

**Leandro Zacarias:** n pode emitir algum evento, né? Benefice também e tem uma aplicação concentrada em direto esses arquivos,

**Aurelio Saraiva:** Sim.

**Leandro Zacarias:** né? Tá, eu converso com o time lá, com Jason, com o Jonas e com a Duda e já aviso o Lucas e a Amanda pra gente precisar isso.

  
  

### **00:19:30**

  

**Alexandre Lopes:** Então, só para ficar de sobre aviso, nós vamos restabelecer. Em seguida, nós vamos pedir uns updates de novos campos.

**Leandro Zacarias:** Tá bom, tá bom.

**Alexandre Lopes:** Tá bom.

**Leandro Zacarias:** prioridade também nesse assunto tá por ser regulatório.

**Vitor Gabriel Moura De Oliveira:** Sim, gente, então era isso que eu acho que a gente precisava chegar no final, descobrir da onde que ia sair essa informação, mas obrigado pela disponibilidade de vocês.

**Leandro Zacarias:** Boa.

**Vitor Gabriel Moura De Oliveira:** E assim que a gente tiver um retorno, Zacarias, você manda pra gente. Eu não sei se você tá no canal. foi criado no canal, Joy.

**Leandro Zacarias:** O Aurélio me incluiu no canal,

**Vitor Gabriel Moura De Oliveira:** Ah,

**Leandro Zacarias:** imagino que seja esse, né,

**Vitor Gabriel Moura De Oliveira:** tá isso aí.

**Joicy Santos:** Sim.

**Leandro Zacarias:** eGuardian.

**Joicy Santos:** Uhum.

**Leandro Zacarias:** Tá bom,

**Joicy Santos:** Esse mesmo.

**Leandro Zacarias:** tá bom. Eu marquei,

**Vitor Gabriel Moura De Oliveira:** Assim que você tiver um posicionamento,

**Leandro Zacarias:** eu marquei o Lucas e a, e a Amanda também ali, filosentes.

**Vitor Gabriel Moura De Oliveira:** não combinado. Então, obrigado, viu, gente?

**Leandro Zacarias:** Valeu, gente.

**Amanda Penalva Tavares Petrole:** Obrigado,

**Joicy Santos:** Pessoal,

**Amanda Penalva Tavares Petrole:** gente.

**Leandro Zacarias:** Até mais.

**Alexandre Lopes:** Obrigado.

**Joicy Santos:** muito obrigada.

**Amanda Penalva Tavares Petrole:** Boa tarde.

**Alexandre Lopes:** Até mais.

**Leandro Zacarias:** Ciao coจ.

**Alexandre Lopes:** Tá. Tchau.

**Amanda Penalva Tavares Petrole:** Tchau.

  
  

### **A transcrição foi encerrada após 00:20:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
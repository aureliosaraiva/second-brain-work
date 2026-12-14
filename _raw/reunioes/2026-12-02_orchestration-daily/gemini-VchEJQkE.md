# **ð Observações**  

 dez. 2, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDJUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?usp=drive_web&tab=t.dm590l7kbjch) 

  
  

### **Resumo**

Atualizações de PRs com correções de build e incidentes de segurança resolvidos via equipe.  
  
**Atualização de PRs**  
Merge do PR de alteração de renda realizado. Endpoint de troca de placa integrado.  
  
**Correção e Segurança**  
Build do Creditas Lab corrigido com atualização do Axios para a versão 1.20. Incidente de segurança mitigado.

  
  

### **Decisões**

## **Alinhada**

  - **Diretriz para semântica de aprovação automática** Ficou acordado que o sistema seguirá a semântica da etapa de validação automática para atualizar a renda confirmada, cabendo ao time de política o tratamento de eventuais falsos positivos.
  - **Uso de pendência manual para repricagem** Foi definido adotar o fluxo de pendenciamento manual pelo analista para acionar a repricagem por alteração de renda, aceitando os riscos temporários para priorizar a entrega.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Ajustar workflow: Realizar o ajuste do workflow relacionado à alteração de renda.
  - \[O grupo\] Aprovar PR: Aprovar o PR de edição no backoffice que necessita de revisão após a reexecução do CI.
  - \[Marcelo Rodrigues (Marcelinho)\] Finalizar tarefa: Finalizar a tarefa do toolkit e realizar a abertura dos PRs necessários.
  - \[Erika Miwa Takahama\] Validar mensagens: Validar as mensagens de erro retornadas para realizar ajustes que deixem o retorno mais claro para o cliente.
  - \[Mateus Alcova\] Comunicar comercial: Informar o time comercial sobre a atualização da renda confirmada que ocorrerá automaticamente caso o status do step seja aprovado.
  - \[Mateus Alcova\] Verificar comunicado: Verificar se existem comunicados oficiais da empresa sobre a atualização do software de segurança no computador.
  - \[Gustavo Bertolino\] Realinhar fluxo: Conduzir reunião com a equipe para realinhar o novo fluxo de trabalho baseado no desenho realizado.

  
  

### **Detalhes**

**Atualização de PRs e Fluxo de Orquestração**: Gustavo Bertolino informou que realizou o merge do PR de alteração de renda para evitar estocagem e que o PR de edição no backoffice exigiu a reexecução do CI. Gustavo Bertolino também mencionou que atuará para ajustar o workflow do orquestrador e apresentou um novo desenho estruturado na necessidade de a reanálise de crédito ocorrer inicialmente na alteração de situação ([00:00:00](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.dcpec9oe4rjd)). Marcelo Rodrigues (Marcelinho) apoiou a decisão de realizar o merge para dar andamento às demandas. Adicionalmente, Marcelo Rodrigues (Marcelinho) relatou atrasos em sua tarefa devido ao alto volume de revisões pendentes e assuntos paralelos, prestando-se a finalizar o escopo até o almoço para abertura dos PRs, utilizando temporariamente o nome credit análise ([00:03:50](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.ojenrypmiq6g)).

-----

**Atualização do Endpoint de Troca de Placa**: Mariana Munari relatou que concluiu a subida do endpoint de gravação da troca de placa após uma confusão inicial com a necessidade de revisão, prosseguindo com a integração no BFF. Mariana Munari apontou que encontrou entraves relacionados ao Kong decorrentes de uma autorização incorreta no endpoint, problema que já ajustou antes de reiniciar os testes e executar o code review do Harx ([00:05:08](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.4gawzsw9wdt2)). Adicionalmente, Mariana Munari enviou mensagens de erro para Erika Miwa Takahama validar e esclarecer para o cliente ([00:06:28](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.t8k2jclwv7uu)).

-----

**Correção de Build no Creditas Lab e Atualização do Axos**: Mateus Alcova informou que enviou para revisão de código a tarefa do Creditas Lab em conjunto com Vinicius Rodrigues, motivada por quebras de build causadas pela atualização de uma lib empacotada ([00:06:28](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.t8k2jclwv7uu)). Para solucionar o problema, Mateus Alcova subiu a versão do Node e do Lerna, o que acabou puxando uma versão do Axios que acionava falhas de segurança e falta de propagação do Security Context no SRAP. Para sanar a questão de segurança e garantir a chegada correta dos dados no Datadog, Mateus Alcova atualizou o Axios para a versão 1.20, cabendo a Vinicius Rodrigues criar uma nova release do pacote ([00:07:41](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.9lxqdqi9ycim)).

-----

**Gravação de Renda Confirmada na Validação Automática**: Mateus Alcova tratou da tarefa de gravar a renda confirmada na etapa de análise automática de comprovante, observando que a aprovação nessa etapa será rara, mas deve ser coberta ([00:07:41](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.9lxqdqi9ycim)). Mateus Alcova implementará o código para garantir a atualização do ponteiro e da renda confirmada caso ocorra uma aprovação. Gustavo Bertolino e Vinicius Rodrigues ponderaram sobre os riscos de falsos positivos caso ocorram aprovações indevidas na ferramenta por parte de políticas, tendo Gustavo Bertolino destacado um caso recente com três leads direcionados à etapa ([00:08:57](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.68bkbxjg3adu)). Ficou estabelecido que a equipe manterá a semântica da etapa e Mateus Alcova comunicará a política sobre o comportamento de atualização automática de renda quando houver aprovação ([00:10:52](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.fan9lpm8une)).

-----

**Habilitação da Renda Confirmada no Backoffice e Motivos de Pendenciamento**: Vinicius Rodrigues enviou o PR para o proposal ler a renda do ponteiro e retomou os processos do backoffice após forçar uma release no J Frog, removendo o último bloqueador para a renda confirmada. Vinicius Rodrigues explicou que a habilitação em produção ocorrerá adicionando um motivo de pendenciamento para reprasficar e abrir a tela de oferta ([00:11:35](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.nnkhag83e8b)). Erika Miwa Takahama questionou se o analista selecionará sempre a pendência ou se o sistema fará a reprasificação automática, ao que Vinicius Rodrigues esclareceu que o analista precisará selecionar a pendência manualmente para mitigar prazos de entrega, embora exista o risco de esquecimento ([00:12:57](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.2k3hshxpc1og)). Marcelo Rodrigues (Marcelinho) e Erika Miwa Takahama debateram a complexidade de múltiplos motivos de pendenciamento e alternativas futuras envolvendo a atuação do Luan Products na detecção automática de alteração de renda ([00:14:04](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.7drklcht0zmj)).

-----

**Incidente de Segurança e Tentativa de Invasão**: Marcelo Rodrigues (Marcelinho) relatou um incidente de segurança ocorrido a partir das 13h do dia anterior, caracterizado por uma tentativa de invasão e ataques direcionados a sistemas como o CJ Web e o get. Marcelo Rodrigues (Marcelinho) participou de reuniões de análise, constatando que não houve impacto financeiro ou originação bem-sucedida, embora bugs tenham sido identificados e correções via PR já tenham sido mergeadas ([00:18:41](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.o8pxgubkojrj)). Mateus Alcova apontou a relação com a propriedade do Lap e a necessidade de validações de acesso para evitar exploração lateral, enquanto Marcelo Rodrigues (Marcelinho) elogiou a atuação rápida da equipe de Infosc no bloqueio de IPs e investigações adicionais ([00:19:55](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.yp2nw6f8dsfi)). Por fim, Mateus Alcova comentou sobre uma atualização recente no sistema de controle do Mac e na criptografia de disco exigida pelo FileVault ([00:21:43](https://docs.google.com/document/d/1k0mtdk2IrdMCTRkZEvdeSJEZFQdNtba_GJeVchEJQkE/edit?ouid=108913238464406425154#heading=h.n15jdelwbl44)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=4AZhh0LlrAGOjwBoSvk8DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 2, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Mateus Alcova:** Só E aí, V?

**Vinicius Rodrigues:** E tudo bem. Ups.

**Mateus Alcova:** Bom dia. Beleza.

**Gustavo Bertolino:** Bom dia, pessoal.

**Mateus Alcova:** Beleza.

**Vinicius Rodrigues:** Bom, bom dia, Ja.

**Marcelo Rodrigues (Marcelinho):** Viu, pessoal?

**Gustavo Bertolino:** Opa.

**Mateus Alcova:** Bom dia,

**Gustavo Bertolino:** Bom dia.

**Mateus Alcova:** Ого.

**Marcelo Rodrigues (Marcelinho):** Vamos começando. Então, eu não sei quem que vai entrar.

**Gustavo Bertolino:** Vou puxar aqui então board.

**Mateus Alcova:** M.

**Gustavo Bertolino:** Boa. começando por mim. Então, eh, eu vou mergear a cadeia lá de alteração de renda, como eu tinha colocado ali no canal. Eh, só pro PR não ficar estocado aqui. E o PR lá de edição, eh, no backoffice, eh, acho que teve que reexecutar alguma coisa ali, eh, do CI, se puderem dar um, eh, se puderem dar um approve lá de novo. Aí, qual que é a ideia? Eu mergei esse PR do orquestrador, só para ele não ficar estocado ali, mas a gente já eh eh eu já vou atuar em cima para justamente ajustar esse esse workflow. Aí eu já fiz um desenho eh novo aqui pra gente discutir em cima e eu posso a gente pode falar no pós dele, tá?

  
  

### **00:03:50**

  

**Gustavo Bertolino:** Eh, é por conta daquela questão lá de reanálise de crédito, ter que ser primeiro ali na na alteração de situação, tá? E e é isso.

**Marcelo Rodrigues (Marcelinho):** Boa, G. Parabéns pela decisão. É isso, cara. for de mergeia e vamos paraa frente que se ficar ali cozinhando.

**Gustavo Bertolino:** Ah, é, é, é, até bom que já tem alguma referência depois para ir a trabalhar em cima também de refluxo. Vai lá, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Bom, eu tô aí preso aí com essa daí. Ele me fez umas perguntas aqui mais avançadas, eu não consegui parar para ver porque teve muito review, muita gente precisando de review lá, eh, em vários assuntos rolando, tá? Eh, a gente teve que dar atenção também uma algumas outras coisas que foram acontecendo aí de assuntos paralelos, tá? Eh, mas eu vou retomar hoje aqui, eu vou ver se eu consigo finalizar ali pelo menos até o almoço, essa parte aí para já abrir os PRs, tá? tá só do to kit aberto. Eu tô seguindo com aquele nome credit análise eh, aliás, análises ID e por enquanto porque não sei não

  
  

### **00:05:08**

  

**Gustavo Bertolino:** Так.

**Marcelo Rodrigues (Marcelinho):** outra alternativa muito melhor, sabe? Decision analis acho que força muito para ser o aquele ID de lá, mas de repente a gente poderia mudar, né? Acho que a analis fica um pouquinho mais agnóstico, tá?

**Gustavo Bertolino:** Mm.

**Marcelo Rodrigues (Marcelinho):** Então é isso, tá? Mas eu acho que por enquanto não impacta, né? a gente vai ter que resolver outros assuntos antes de ligar, né? Então acho que ainda pelo menos tem esse tempinho aí para ajustar. σ

**Gustavo Bertolino:** Vai lá,

**Mariana Munari:** Bom dia.

**Gustavo Bertolino:** Mar.

**Mariana Munari:** Bom dia.

**Gustavo Bertolino:** Bom dia,

**Mariana Munari:** Eu consegui subir o end point da gravação da troca de placa. Fui eu que confundi mesmo a questão de ter precisar mais de de mais um review. E aí eu segui com a parte de do BFF fazendo a integração. Só que aí eu esbarrei alguns pontos eh questão do Cong, só que a forma como eu tava fazendo a autorização no end point tava incorreta. E aí eu já ajustei esse ponto e aí tô seguindo também com os testes novamente e fazendo mais alguma algumas alterações, rodando o code review lá do Harx.

  
  

### **00:06:28**

  

**Mariana Munari:** Fora isso, eu algumas mensagens de erro que retorna pra gente, paraa Érica validar e a gente fazer essas alterações também para deixar mais claro pro cliente. E é isso.

**Marcelo Rodrigues (Marcelinho):** Ai, desculpa, Maria, não tô conseguindo olhar lá mesmo. O que te falar tá ótimo já também tá que tem muito assunto cruzado aí vindo.

**Mariana Munari:** По

**Mateus Alcova:** Boa, turma. Bom dia. Do meu lado aqui, eh, eu passei para C de review a tarefa ali do Creditas Labravando o Vini. Eh, em resumo, eh, foi que nem o Vini tinha comentado, né? foi emergeado uma nova versão de uma lib eh empacutar, tipo um hard assim, eh só que é o tar, né? E aí numa versão nova dela acabou quebrando ali o build. Eh, e aí a solução foi subir a versão do Node, subir a versão do Lerna também. O lerna é como se fosse o NX ali que orquestra o mono do Citas Lab. O lerna é a evolução do NX. Desculpa, é o contrário. O NX é a evolução do LERN.

  
  

### **00:07:41**

  

**Mateus Alcova:** Eh, e aí só que aí com subindo essa versão do Lerna para acabou puxando a versão do Axus também. E aí o SRAP, que é o nosso questão de segurança ali, ele acusou vários problemas desde aquela conversa antiga nossa sobre o Axos, né, eh, de falhas de segurança dele e o problema que ele traz também ao atualizar, que é a não propagação do Security Context, né? Eh, e aí eu subi pra versão 1.20 do Axos e graças a Deus deu certo. Ele tá propagando agora o Security Contact, tá chegando normal lá, tcendo no datadog. Ã, e é isso, é só mergar. Eu já fiz o merge, mas né, Vini, agora é só criar uma nova release. Acho que o Vini tá aí com review também vai falar. Eh, e a outra tesque ali, né, de gravar a renda confirmada na step de análise automática do comprovante, né? Eh, eu notei um detalhe ontem na reunião com o comercial, tipo, essa step vai ser muito rara da approved, né? E aí é um detalhe importante.

  
  

### **00:08:57**

  

**Mateus Alcova:** Eh, mas mesmo assim acho que eu vou subir o código e deixar ele lá tudo certinho, eh, para que quando ela for approved também tem essa atualização de ponteiro e e renda confirmada do cliente, tá?

**Gustavo Bertolino:** É qual step, Mat?

**Mateus Alcova:** É o step, deixa, eu nunca lembro o nome do step, pera aí. Eh,

**Gustavo Bertolino:** Você tá falando o de o de validação backoffice ou o de validação automática?

**Mateus Alcova:** validação automática da renda do do comprovante.

**Gustavo Bertolino:** Ah, tá. Você vai tá,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** você vai você vai deixar implementado, mas não ativado, certo?

**Mateus Alcova:** eh, na verdade ele vai tá ouvindo o approved nesse step, então quando rolar o approved ele vai atualizar a a renda para confirmada do

**Vinicius Rodrigues:** Sim,

**Mateus Alcova:** do cliente, entendeu?

**Vinicius Rodrigues:** apesar de ser raro, tem que cobrir, né? Se aprovar automaticamente,

**Mateus Alcova:** Tem que cobrir.

**Vinicius Rodrigues:** tem que sincronizar com a renda confirmada.

**Mateus Alcova:** É,

**Gustavo Bertolino:** é que é que se se der aprovado para esse step, eh, bom, o pessoal tá sempre retornando, o pessoal voltou já a regra lá para sempre da GR zone, né?

  
  

### **00:09:59**

  

**Gustavo Bertolino:** Tá, entendi.

**Mateus Alcova:** isso é que é muito o contexto do nosso time também, né, pessoal? Tipo, para de forma externa pode pode significar uma coisa, mas pra gente se deu aprovado ali, quer dizer que a gente quer pegar a renda informada e colocar como confirmada,

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** perfeito. E mesmo que dar great zone agora, é melhor a gente já fazer já fazer isso agora, porque se amanhã começar a dar pro eles to ser que eles não não nos não nos comuniquem antes, né?

**Gustavo Bertolino:** É isso.

**Vinicius Rodrigues:** E aí,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Esse é meu.

**Vinicius Rodrigues:** vamos

**Gustavo Bertolino:** Esse é meu medo,

**Mateus Alcova:** Eh

**Gustavo Bertolino:** entendeu? Dar approva de lá e esse approved ser um falso positivo, porque eles habilitaram lá, inclusive o MAT viu três leads que entraram proit para essa etapa e aí eles eles nos eles nos falaram depois que a gente perguntou, tipo, ô pessoal, deu approved aqui para essa para essa etapa aqui de validação automática. Ah, não, a gente jogou lá pro time de fraude para para resolver esses leads.

  
  

### **00:10:52**

  

**Gustavo Bertolino:** Então, assim, pessoal tem que nos informar de maneira mais proativa, sabe? porque senão às vezes dá um falso positivo ali, o lead segue e aquela renda acaba sendo uma renda não realmente eh validada, né?

**Mateus Alcova:** Putz, será que esse step a gente vai ter que então se atentar em alguma coisa?

**Gustavo Bertolino:** Mas é, eu acho,

**Mateus Alcova:** Vocês acham?

**Gustavo Bertolino:** eu acho que do nosso lado a gente tem que tem que seguir a semântica do Step,

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** Tá, deu aprovar.

**Gustavo Bertolino:** sabe?

**Mateus Alcova:** É,

**Gustavo Bertolino:** Aí,

**Mateus Alcova:** eu concordo.

**Gustavo Bertolino:** e se, se deu um aprovado indevido,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** eles que têm que cuidar desse serviço lá da do lado da política, porque senão a gente começa a absorver muito contexto,

**Mateus Alcova:** então concordo.

**Gustavo Bertolino:** né?

**Mateus Alcova:** Então eu só vou,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Mateus Alcova:** quando mergear, eu só vou falar com eles. Então, falar, pessoal. Então, agora se retornar aprovado, a gente tá fazendo isso, assado e tal.

**Gustavo Bertolino:** Isso aí, Mat. Isso aí acho que é o melhor melhor caminho mesmo.

  
  

### **00:11:35**

  

**Mateus Alcova:** Beleza. Beleza, galera. Valeu,

**Gustavo Bertolino:** Vai lá, Vind.

**Vinicius Rodrigues:** Boa. É, então já mandei já mandei o o PR ali para ajustar o proposal para ler a renda do ponteiro e agora vou voltar a prece do backofice Ok. dependia de do graph atualizado, né, que é o que o comentou que não tava fazendo release pro J Frog. Eh, deixa eu só acompanhar aqui, mas eu acabei de subir um PR para forçar essa essa release. Alterei só o só o o Redm ali para poder para poder forçar esse release e aí eu consigo voltar, aí eu consigo ter meu pack ele atualizado pro backoffice poder conseguir ler a renda confirmada. Tá boa?

**Gustavo Bertolino:** confirmada.

**Vinicius Rodrigues:** E aí que com isso, acho que esse era o último bloque ali que a gente tinha paraa renda confirmada, tá? Eh, acho é paraa renda confirmada, esse era o último bloco, então na sequência já consigo testar tudo e já eh talvez já habilitar paraa produção, tá? Habilitar pra produção que nada mais é do que adicionar lá o motivo de pendenciamento que tga toda essa cadeia de de eh como é que o nome que a gente usa, né?

  
  

### **00:12:57**

  

**Vinicius Rodrigues:** reprocessar, não é? De reprficar,

**Gustavo Bertolino:** Flux

**Vinicius Rodrigues:** de reprficar e e mandar paraa tela de oferta.

**Mateus Alcova:** Achei da hora o nome. Ne.

**Vinicius Rodrigues:** Fala aí,

**Erika Miwa Takahama:** Eh,

**Vinicius Rodrigues:** Érica.

**Erika Miwa Takahama:** me surgiu uma dúvida, Vine. Eh,

**Vinicius Rodrigues:** Fala aí.

**Erika Miwa Takahama:** ele, eh, o analista necessariamente vai ter que sempre selecionar esse motivo de pendência para poder fazer a repecificação ou a gente já identificaria a alteração e aí já automaticamente reprficaria.

**Vinicius Rodrigues:** Aham. Então o no desenho inicial e a gente a gente nem ia precisar do penciamento, ele ia aprovar a tarefa e na sequência a gente já ia ol já ia verificar se houve mudança na renda confirmada, porque se houve se houve uma se se a renda confirmada tá diferente da renda informada, a gente teria que reprficar e abrir a tela e abrir a tela de oferta. Porém, a gente achou mais seguro tratar isso como um pendenciamento. Então, assim, toda vez que o analista entender que tem que reprficar, ele pencia com esse motivo.

  
  

### **00:14:04**

  

**Vinicius Rodrigues:** Isso. E aí, inclusive, eu até levantei alguns riscos ali no canal um tempo atrás, que é ele pode alterar a renda, ele pode eh eh colocar uma renda confirmada menor e esquecer de penciar. E aí no canal a gente entendeu que a gente vai lidar com esse risco por enquanto, tá? justamente porque a gente tá com essa pressa de habilitar,

**Erika Miwa Takahama:** Tá.

**Vinicius Rodrigues:** mas tem que ficar de olho mesmo para para não deixar passar esses

**Erika Miwa Takahama:** Eh,

**Vinicius Rodrigues:** casos.

**Erika Miwa Takahama:** eu acho bom a gente ficar de olho mesmo, porque eh é que aqui é crédito, né? crédito não trouxe isso pra gente, mas formalização trouxe uma solicitação pra gente de múltiplos motivos de penciamento, eh, porque para eles às vezes um caso acaba surgindo vários motivos pelo qual tá pendenciando. Isso é uma coisa complexa que a gente,

**Vinicius Rodrigues:** Угуm. Угу.

**Erika Miwa Takahama:** eu, Renan e a T estava discutindo e é,

**Vinicius Rodrigues:** Угу.

**Erika Miwa Takahama:** a gente não vai priorizar por enquanto, pelo menos essa foi a decisão até agora, mas eh nesse eu fico pensando se creche Tam.

  
  

### **00:14:58**

  

**Gustavo Bertolino:** M.

**Erika Miwa Takahama:** nesse cenário onde uma tarefa pode gerar múltiplos múltiplas pendências. Aí, putz, sem querer eu selecionei a outra e não selecionei essa que era para fazer replificação e aí pode ser que não faça esse processo, né? Eh, então acho que é legal a gente acompanhar mesmo para ver se isso pode estar acontecendo.

**Marcelo Rodrigues (Marcelinho):** É o tipo ponto. Eu acho que realmente esse tipo de pendência específico não deveria estar na mão lá do do pessoal. O que que eu acho que daria pra gente fazer mais para frente, né? a Luan Products, por exemplo, participar desse dessa questão, ao invés do front ir lá e completar essa análise, a gente ia reapontar essa análise aí pro para ser aprovada ali no em One Products de alguma forma, que aí Luan Products faria essa verificação. Ao invés dele acionar e aprovar de fato a entidade, ele manda um sinal para LAN Products. Lux cria o penciamento automático desse item, entendeu? Então o resultado passa pro LAN Prod.

  
  

### **00:16:00**

  

**Marcelo Rodrigues (Marcelinho):** O LAN Prod tem capacidade de saber se alterou ou não a renda. Talvez seja uma alternativa pra gente manter a regra de negócio em One Products e conseguir fazer essa esse assim ficar transparente, né, ali no orquestrador. M.

**Vinicius Rodrigues:** É, eu eu não me lembro mais porque que a gente não foi na ideia de de a a eh editar, eh ter uma edição na na renda confirmada, aprovar e só depois a gente reagir. A gente encontrou, acho que foi o Renan, comentou alguma coisa e a gente decidiu não ir por essa abordagem e por essa pendenciamento.

**Marcelo Rodrigues (Marcelinho):** Do step.

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Você fala tipo que nem um a gente faz dos outros. O step.

**Vinicius Rodrigues:** isso a gente é que inicialmente a gente ia tratar com uma edição,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Vinicius Rodrigues:** uma edição mesmo, e tá nesse nesse esquema nesse nessa iniciativa de edição, né? Mas aí por algum motivo a gente falou: "Não, pô, vamos deixar vamos tratar isso com um penciamento". E aí deixa a cargo do analista escolher lá o motivo e aí o motivo que tga essa resolução interna que eh reprfica e abre a tela de oferta.

  
  

### **00:17:03**

  

**Erika Miwa Takahama:** Mas aí ele teria que aprovar toda vez para poder fazer a a edição.

**Vinicius Rodrigues:** Não, agora, agora que é pendenciamento, ele pencia.

**Erika Miwa Takahama:** Não,

**Vinicius Rodrigues:** Pendenciou.

**Erika Miwa Takahama:** mas a que você comentou agora

**Vinicius Rodrigues:** Ah, na outra, sim. É porque se você para pensar a outra, ele ele ele aprovou. Aquela é uma é uma é uma decisão aprovada.

**Marcelo Rodrigues (Marcelinho):** uma decisão aprovada com valor menor.

**Vinicius Rodrigues:** O Isso é o sistema que fala: "Opa, aprovou, mas aqui a renda agora é diferente, então eu tenho que abrir a tela de oferta pro cliente mostrando as mostrando as novas propostas".

**Erika Miwa Takahama:** entendi.

**Vinicius Rodrigues:** Então, mas mas pro analista foi uma aprovação,

**Erika Miwa Takahama:** É,

**Vinicius Rodrigues:** né? Aquele cliente tá OK.

**Erika Miwa Takahama:** é porque é não param para pensar melhor. Não tem um cenário onde ele vai ter que pendar e ter feito essa edição, talvez, né?

**Vinicius Rodrigues:** Isso. Eu ia eu ia reagir comentando isso,

**Erika Miwa Takahama:** Vou voltar.

**Vinicius Rodrigues:** pelo menos para esse específico.

  
  

### **00:17:46**

  

**Vinicius Rodrigues:** Eh, talvez não tenha dois motivos, né?

**Erika Miwa Takahama:** Vou tá ent

**Vinicius Rodrigues:** Esse então acho que vai segurar as pontas aí por por um por um tempo. No.

**Marcelo Rodrigues (Marcelinho):** é que o penciamento oficialmente ele é feito para fazer refluxo para falar e altera alguma coisa que vai fazer reanálise, né? M. Mas nesse caso a gente usa o penciamento só pro cliente ter para dar o sinal pro orquestrador para falar: "Olha, orquestrador, o cliente precisa eh fazer de novo a revisão porque mudou".

**Vinicius Rodrigues:** Inclus e inclusive, cara, você agora que você falou reanálise, eu lembrei que talvez o motivo que a gente achou melhor pendenciar é porque inicialmente a gente acreditava que tinha que passar por análise de crédito, só que depois a gente cortou e viu e depois que a gente conversou com o time de crédito, a gente viu que não precisava passar pela análise de crédito, era só reprcificar. Então, talvez se a gente soubesse disso, a gente teria ido pela primeira abordagem que era deixa a provar e a gente reage a essa edição, eh, reprficando, que é muito mais simples, né?

  
  

### **00:18:41**

  

**Vinicius Rodrigues:** Mas acabou que, eh, a gente só descobriu que era bem era bem mais fácil depois que a gente já tinha ido para essa ideia de de pendar. Mas vamos ver se se o pessoal se entender que tá que não tá adequado ou que o pessoal tá esquecendo de de pendiciar com aquele motivo, a gente reajusta, né? Vamos tentar entregar.

**Marcelo Rodrigues (Marcelinho):** É o foco

**Vinicius Rodrigues:** Tá aqui, gente, ó. Tudo bem que tem três botões para conseguir chegar lá, mas tá aí, ó. Você seguir o script. Boa.

**Marcelo Rodrigues (Marcelinho):** Eh, então pessoal, a gente teve um incidente aí ontem à noite, na verdade desde a 1 da tarde lá, uma tentativa lá de invadirem, né?

**Gustavo Bertolino:** Caramba,

**Marcelo Rodrigues (Marcelinho):** Então a gente,

**Gustavo Bertolino:** velho.

**Marcelo Rodrigues (Marcelinho):** eu tô, eu vou participar lá de uma, uma conversa agora para ver, de não teve impacto a princípio, não conseguiram fazer originação, mas a gente achou alguns bugs ali em alguns sistemas. Aí a gente tá analisando mais a fundo isso daí se teve alguma coisa, tem alguma questão de dados ali que eles pelo menos conseguiram pegar ou não, mas de pagamento realmente não aconteceu, tá?

  
  

### **00:19:55**

  

**Marcelo Rodrigues (Marcelinho):** Já foram mandadas algumas correções, já meus PR já foram mergiados e aí vou participar lá disso daí também, tá?

**Mateus Alcova:** Beleza, Marcelinho. É, acho que tem relação KPR do Renato ali da Ownership da Lap,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Mateus Alcova:** né? Lembra, pessoal, que era tanto no CJ Web quanto noiget, né? no na época eu acho que acabou ficando para para depois e deu deu no que deu aí, né? Agora

**Marcelo Rodrigues (Marcelinho):** É, você você vocês viram, lembram que ontem na conversa a gente falou: "Ah, tem um negócio estranho aqui, ué, Home não tá ligado ainda porque manteve". Então, esse foi o sinal. Teve uns acionamentos lá, tipo, tentando criar lead home para tentar atacar.

**Mateus Alcova:** nossa cara, entendi.

**Vinicius Rodrigues:** Eh, pelo menos o homem acho que não tá comquador completo, né? Então acho que ele não iria muito longe.

**Marcelo Rodrigues (Marcelinho):** É, é, mas iria ser barrado em algum momento, né? Acho que por causa do Nor Customer e tal,

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:20:50**

  

**Marcelo Rodrigues (Marcelinho):** Mas tem o risco, né?

**Mateus Alcova:** Tem um risco.

**Marcelo Rodrigues (Marcelinho):** Então a gente tem que tem que olhar, então vamos tesourando tudo.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Por isso que aquele aquele comportamento que a gente falou, né? It's essa sigla que eles deram, nem conhecia essa sigla bola, né? Eh, não pesquisei a fundo, mas pelo que eu entendi lá, é bem aquela questão de pera aí, o que ele tá vendo é a lápid dele mesmo para ele não ficar explorando lateralmente, né?

**Mateus Alcova:** Exato.

**Marcelo Rodrigues (Marcelinho):** Então essa esse tipo de validação é necessário em todo lugar. a gente vê se a pessoa que tá pedindo,

**Mateus Alcova:** Sim,

**Marcelo Rodrigues (Marcelinho):** ela pode ter acesso à aquela application que isso diminui o raio de ataque, inclusive.

**Mateus Alcova:** é, cara. Agora, tipo, tá uma onda absurda de ataques,

**Marcelo Rodrigues (Marcelinho):** Um absurdo.

**Mateus Alcova:** né? Tipo, tá muito fácil,

**Marcelo Rodrigues (Marcelinho):** A gente tem que tomar cuidado com isso.

**Mateus Alcova:** cara. E a gente tem que trazer essa rotina mais pra gente aqui agora também, tipo, ficar sempre repensando bastante sobre isso, né?

  
  

### **00:21:43**

  

**Marcelo Rodrigues (Marcelinho):** Beleza. Mas é isso aí.

**Mateus Alcova:** Nossa,

**Marcelo Rodrigues (Marcelinho):** Nada.

**Mateus Alcova:** mas que bom que não foi pra frente.

**Marcelo Rodrigues (Marcelinho):** É, seguraram. Vamos ver lá o que que teve lá.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** A gente tá investigando lá também o que que teve de acesso ou não. Os caras são muito bons aqui da do time de Infosc. Já já bloquearam tudo, já travaram IP, já reviraram tudo, mas a gente vai ver o que que teve aí de acesso mais também.

**Mateus Alcova:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Então tomem cuidado, galera. Estamos era da ia aí que negócio tá bravo.

**Mateus Alcova:** É uma coisa que eu achei estranho, não sei se vocês fizeram no meu Mac, que eu reiniciei o Mac e eles atualizaram o, como chama o sistema mesmo que controla todo o PC? É,

**Marcelo Rodrigues (Marcelinho):** IOS.

**Mateus Alcova:** não digo não o sistema operacional, mas o o software da Creditas usa para controlar o o sistema.

**Vinicius Rodrigues:** Ah, o o Cloud for lá.

**Mateus Alcova:** Não é o Cloud Flare, é o Mosley.

  
  

### **00:22:35**

  

**Mateus Alcova:** Mosley, sei lá.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** É que o que que você loga quando você reinicia o PC? Você coloca sua seu e-mail e senha do e aí consegue logar, né? Até quando você tá de férias você não consegue mais entrar, V,

**Vinicius Rodrigues:** Hum. Ah, mas acho que só tem pro Mac,

**Mateus Alcova:** sabe?

**Vinicius Rodrigues:** né? Acho que não tem pra gente aqui no Lin.

**Marcelo Rodrigues (Marcelinho):** pro Mac, para é Tá bom,

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** entendi,

**Marcelo Rodrigues (Marcelinho):** bom.

**Mateus Alcova:** entendi. Eh, cara, teve uma atualização que eu precisei colocar o a autorizar o file V, que é basicamente era a criptografia do meu disco, sabe? Eu eu achei estranho assim, aí eu cara, eu tive que aceitar, não não teria para onde, sabe? Aí eu vou até ver se se eh se tem algum comunicado sobre ou algo do tipo.

**Marcelo Rodrigues (Marcelinho):** Boa. É isso aí.

**Mateus Alcova:** Mas é isso.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.

**Mateus Alcova:** Valeu.

**Marcelo Rodrigues (Marcelinho):** Vamos lá.

**Vinicius Rodrigues:** Valeu, até mais.

**Mateus Alcova:** É, tu tá compactuando aí com

**Gustavo Bertolino:** Ó, eu refizo o desenho lá, depois eu puxo vocês pra gente realhar como que vai ficar o fluxo lá, tá, pessoal?

**Vinicius Rodrigues:** Beleza,

**Mateus Alcova:** Beleza.

**Vinicius Rodrigues:** valeu. Até mais.

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** Valeu. No.

**Erika Miwa Takahama:** Tal Oh.

**Vinicius Rodrigues:** Yeah.

  
  

### **A transcrição foi encerrada após 00:23:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
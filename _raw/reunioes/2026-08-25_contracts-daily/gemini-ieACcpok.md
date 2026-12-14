# **ð Observações**  

 ago. 25, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?usp=drive_web&tab=t.265o5p331rle) 

  
  

### **Resumo**

Reunião abordou atualizações de assinatura via Simple Queue Service e Kafka, junto com a delegação de tarefas.  
  
**Fluxos de assinatura**  
A segurança da autenticação por token via mensagem de texto foi mantida. Ajustes na interface de assinatura eliminam links desnecessários para o usuário final.  
  
**Migração e infraestrutura**  
O plano de migração de Simple Queue Service para Kafka foi detalhado. A investigação sobre a exaustão de pools no SGM foi delegada para a equipe de components.  
  
**Processos operacionais**  
Novos endpoints de exclusão foram implementados e o time validará fluxos da plataforma. O grupo iniciou discussões sobre o processo de cancelamento de contratos assinados.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição de cancelamento de contratos** A definição do fluxo de cancelamento de contratos assinados (distrato) requer investigação adicional junto à equipe de formalização para entender os processos de negócio e avaliar a necessidade de ajustes nas travas do sistema.

  

## **Alinhada**

  - **Manutenção do fluxo oficial de assinaturas** A equipe decidiu seguir o fluxo oficial de orquestração para testes em ambiente de stage, descartando a tentativa de forçar o ID de assinatura.
  - **Exibição de endereço na plataforma BSP** A exibição do endereço da garantia na plataforma BSP foi aprovada para atender requisitos de auditoria, decidindo-se pela exibição do endereço do proponente nos casos em que não houver um endereço de garantia disponível.
  - **Transferência de card SGM para Components** A investigação sobre a exaustão de pools no SGM será transferida para o backlog do time de Components para priorização e resolução.
  - **Planejamento da migração SCD Fintech** Maicon e Natan realizarão uma sessão de pareamento para mapear e documentar as atividades de migração da SCD Fintech no épico correspondente.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=Cr6BBSeHFoc_kCNkejJ0DxISOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=Cr6BBSeHFoc_kCNkejJ0DxISOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Revisar endereço BSP: Solicitar que o pessoal do banco revise a implementação do endereço na plataforma BSP.
  - \[Guilherme Malinski\] Validar exibição endereço: Enviar o mapeamento de exibição do endereço ao Titol para avaliar possíveis impactos na plataforma.
  - \[Natan Rodrigues De Oliveira\] Repassar investigação: Transferir o card de investigação de exaustão de pools para o time de componentes.
  - \[Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira\] Planejar migração SCD: Quebrar as tarefas de migração do repositório e da infraestrutura dentro do épico.
  - \[Guilherme Malinski\] Mapear cancelamento contrato: Consultar a formalização para entender o fluxo de cancelamento e o gatilho necessário.
  - \[Guilherme Malinski\] Consultar Iana: Verificar com a Iana a possibilidade de cancelar envelopes assinados na ferramenta Click Sign.

  
  

### **Detalhes**

  - **Autenticação via Token no SMS**: Henrique Luiz Sousa questiona sobre a possibilidade de desativar o token enviado na URL de assinatura via SMS. Natan Rodrigues De Oliveira e Renata Dias Batista esclarecem que o token é um parâmetro de consulta essencial para a autenticação no canal e não é possível removê-lo, sendo necessário para garantir a segurança do processo ([00:01:19](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.vv9quzxfrdah)).
  - **Ajustes no fluxo de assinatura**: Renata Dias Batista informa que realizou ajustes na experiência de assinatura em tela para que o token seja recebido diretamente, eliminando o envio de links desnecessários. A participante está investigando o comportamento do sistema caso a experiência falhe e seja necessário reenviar a notificação ([00:04:47](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.u5599k5155xf)).
  - **Migração de filas Simple Queue Service (SQS) para Kafka**: Maicon Barbosa Fiuza detalha o plano de desenvolvimento para migrar as filas do Simple Queue Service (SQS) para o Kafka na SCD Fintech. O trabalho foi segmentado em três tarefas: migrar duas filas reutilizando o evento Kafka existente, descontinuar a escuta de dois SQS (atualização de contato e atualização de colateral) e substituir o Simple Notification Service (SNS) pelo Kafka ([00:06:12](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.gk8gf55dni3a)).
  - **Validação de endereços IP**: Maicon Barbosa Fiuza comunica que ainda aguarda o retorno de Rafael em relação aos endereços IP pendentes para concluir a tarefa de validação ([00:07:03](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.s20q1d55ib4e)).
  - **Exibição de endereço na plataforma BSP**: Guilherme Malinski e Maicon Barbosa Fiuza discutem a necessidade de exibir o endereço na plataforma BSP para fins de auditoria e conformidade. O mapeamento da funcionalidade foi realizado e está em ambiente de stage, aguardando validação para subida ([00:08:02](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.1v83if1ysz4g)).
  - **Entregas de Natan Rodrigues De Oliveira**: Natan Rodrigues De Oliveira informa a conclusão de três tarefas: a criação de um novo endpoint para delete, a implementação da orquestração de onboarding — que já está em produção — e a interrupção do processamento da atualização de participante de colaterais, com a intenção de excluir o listener do SQS nos próximos dias caso não ocorram problemas ([00:12:05](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.mngg85oxngx0)).
  - **Investigação de exaustão no SGM**: Natan Rodrigues De Oliveira relata que está investigando a causa da exaustão de pools no SGM, uma tarefa assumida devido à ausência de outras demandas imediatas ([00:13:06](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.g4x60nxoejqg)).
  - **Testes de orquestração**: Henrique Luiz Sousa menciona ter conversado com o time de orquestração, confirmando que os testes em stage estão previstos para ocorrerem entre a tarde do dia seguinte e a quinta-feira. O grupo opta por seguir o caminho oficial de desenvolvimento em vez de implementar soluções alternativas para o ID de assinatura ([00:14:25](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.6kjdwh3cv1cg)).
  - **Delegação da investigação de SGM**: Henrique Luiz Sousa, Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza concordam em delegar a investigação da exaustão do SGM para a equipe de components (Samuel). Essa decisão visa permitir que a equipe foque em demandas de produto e na migração da SCD Fintech ([00:16:22](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.auvoe269dvjs)).
  - **Agendamento de refinamentos**: Guilherme Malinski reorganiza a agenda de refinamentos para o período das 16h às 17h, com o objetivo de apresentar os fluxos "as is" e "to be" da plataforma para o time ([00:19:23](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.1rtfoc33ghp2)).
  - **Planejamento da migração da SCD Fintech**: Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira alinham a realização de uma reunião para planejar a quebra das atividades e o provisionamento de repositório necessário para a migração da SCD Fintech ([00:19:56](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.cdqge24pyi3j)).
  - **Cancelamento de contratos assinados**: Guilherme Malinski levanta dúvidas sobre o processo de cancelamento de contratos que já foram assinados, mas ainda não foram desembolsados. Maicon Barbosa Fiuza aponta a existência de travas no sistema, e o grupo discute a necessidade de verificar como realizar o "distrato" e se é necessário interagir com a ClickSign para cancelar envelopes que já possuem assinatura ([00:21:03](https://docs.google.com/document/d/1m62xWspV0uzgmWKBa-fm-x-tO-ZPvutIgfjieACcpok/edit?ouid=108913238464406425154#heading=h.r643myd68req)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Cr6BBSeHFoc_kCNkejJ0DxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 25, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:19**

  

**Henrique Luiz Sousa:** E aí, gente? Bom

**Natan Rodrigues De Oliveira:** E aí?

**Henrique Luiz Sousa:** dia.

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** Bom dia.

**Renata Dias Batista:** Bom dia,

**Henrique Luiz Sousa:** Bom

**Natan Rodrigues De Oliveira:** Bom

**Maicon Barbosa Fiuza:** Bom

**Henrique Luiz Sousa:** dia,

**Natan Rodrigues De Oliveira:** dia.

**Maicon Barbosa Fiuza:** dia,

**Henrique Luiz Sousa:** o Renato não vem. diz que o Gui disse que vim que viria. Enquanto a gente espera o Gui chegar, deixa eu aproveitar aí. Eh, eu queria entender um pouquinho melhor ali.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** O Renato abriu uma a tradic e a assinatura em tela. E eu só não entendi bem um comentário ali que o Natan tinha comentado que tinha feito que quando Pera aí, deixa eu abrir aqui que eu já falo melhor. Ah, eh, o SMS geralmente já vem com o token na URL. Não sei se você lembra desse ponto,

**Natan Rodrigues De Oliveira:** Sim. Eh,

**Henrique Luiz Sousa:** Natã.

**Natan Rodrigues De Oliveira:** então quando a gente manda quando a gente manda o link de assinatura pelo canal SMS, ele já manda com um token na própria URL.

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** Se você for ali na imagem que o Renato mandou,

  
  

### **00:02:51**

  

**Guilherme Malinski:** Так. M.

**Natan Rodrigues De Oliveira:** o primeiro SMS que ele recebeu,

**Henrique Luiz Sousa:** Mhm.

**Natan Rodrigues De Oliveira:** ele recebeu o link completo, né? Aí depois ele recebeu token, porque ele Ele deve ter entrado por alguma outra forma ali que eu ah é pela própria experiência de assinatura em tela. Aí se você vê a URL do link lá no finalzinho tem o token,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** tem um tem um query param que aí tem o token igual ao token enviado.

**Henrique Luiz Sousa:** Ah, tá.

**Natan Rodrigues De Oliveira:** E aí se você perceber o mesmo token que ele recebe depois é o token que tá na

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** URL.

**Henrique Luiz Sousa:** Uhum. Boa. Boa. Entendi agora. Tá? E e na experiência de assinatura em tela, a gente vai ter o token do mesmo jeito,

**Natan Rodrigues De Oliveira:** vai ter o token,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** só que como a gente não tem acesso ao link, entre aspas, pré-assinado, né? Eh,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** aí aí realmente o o cliente vai ter que receber o token via SMS.

  
  

### **00:03:47**

  

**Henrique Luiz Sousa:** Tá. E por acaso a gente tem algum, teria assim algum caminho onde a gente desativa esse token,

**Natan Rodrigues De Oliveira:** Eu

**Henrique Luiz Sousa:** alguma coisa assim, ou não? Não é, não seria possível.

**Natan Rodrigues De Oliveira:** não conheço. Rei, você

**Renata Dias Batista:** Hum,

**Natan Rodrigues De Oliveira:** sabe?

**Renata Dias Batista:** eu acredito que não, porque a gente tem que fazer autenticação, né? Então o token é uma forma de fazer autenticação pelo canal que a gente escolheu lá para para fazer autenticação.

**Henrique Luiz Sousa:** Угуm.

**Renata Dias Batista:** Eh, eu posso conferir ali, mas acho que não tem como ficar sem. Eh, e aí fica a questão da da experiência mesmo de se você receber ali, né, um link qualquer no seu eh seu SMS, você vai acabar clicando nele ao invés de esperar o o token. E aí o token só é enviado quando você vai clica ali em reenviar token. Então você ficar esperando, não vai receber e aí você vai olhar,

**Henrique Luiz Sousa:** Uhum.

**Renata Dias Batista:** né, no seu celular já tem a um link lá, você vai acabar assinando por lá, né, vai acho que a experiência ficar quebrada ali se continuar desse

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:04:47**

  

**Henrique Luiz Sousa:** Tá.

**Renata Dias Batista:** jeito.

**Henrique Luiz Sousa:** Aí é isso que você vai ajustar agora para para fazer o envio do token.

**Renata Dias Batista:** Isso eu já ajustei aqui. Tá faltando só o o toquit que a gente usa ali no meio, né? Eu fiz algumas validações que você não recebe mais esse link. Eh, você recebe direto ali o token, eh, quando você começa a assinatura em tela. Só que aí o Natão comentou ali, se a experiência falhar e tudo mais, como que a gente faria? Eu fiz aqui um outro contrato agora e vou tentar nosso eh reenviar a notificação para poder ver ali que aparece alguma coisa ali. Mas eh tô tô investigando aqui ainda.

**Henrique Luiz Sousa:** Ah, beleza. Fala, Gu. Bom dia.

**Guilherme Malinski:** E aí, pessoal? Bom

**Maicon Barbosa Fiuza:** Bom dia, Ja.

**Henrique Luiz Sousa:** comigo que eu já

**Guilherme Malinski:** dia,

**Henrique Luiz Sousa:** puxo. Hum. Vamos lá,

**Maicon Barbosa Fiuza:** Boa,

**Henrique Luiz Sousa:** Maicon.

**Maicon Barbosa Fiuza:** boa. Deixa eu começar de começar de cima para baixo.

  
  

### **00:06:12**

  

**Maicon Barbosa Fiuza:** Tem o do Migra Crits Fintec da SCD,

**Henrique Luiz Sousa:** Bora.

**Maicon Barbosa Fiuza:** né? Aí esse é aquele ponto que a gente já comentado de migrar as filas SQS para Cafca. O pessoal já revisou o plano de desenvolvimento lá no lado do banquinho,

**Henrique Luiz Sousa:** Угу.

**Maicon Barbosa Fiuza:** devolveram pra gente e aí eu já mapei as tesques e comecei a puxar essa primeira que é são quatro, né, que a gente vai migrar aí esse vigar dois, né? Aí um vai dois vão a gente vai apagar por um tempinho ali. Acho que o Natão vai comentar daqui a pouco. Ele puxou essa tesque e um a gente vai migar também. Aí esse primeiro ponto eu já tô abrindo o PR e testando aí. Aí pode testar, eu já mando lá no pessoal do banquinho dar uma revisada também.

**Henrique Luiz Sousa:** Beleza. Eh, ele tá quebrado em a nível de tesques aqui. Como que ele tá?

**Maicon Barbosa Fiuza:** Isso. Eu fiz uma história, eu quebrei com três tesques, né,

  
  

### **00:07:03**

  

**Henrique Luiz Sousa:** Ah.

**Maicon Barbosa Fiuza:** que é uma para migrar essas duas filas que a gente vai reaproveitar o evento capa, que já existe, e uma para a gente parar de ouvir você ver os dois S CS que tem, né, que é o de contact de update, de colátero também,

**Henrique Luiz Sousa:** Uhum.

**Maicon Barbosa Fiuza:** update, que é o que a gente acha que ninguém utiliza isso. E o último que é que é o que a gente emite, né, que é o SNS lá que a gente vai trocar para capca também.

**Henrique Luiz Sousa:** Ah, beleza. Aí são esses essas três subtesques aqui, né?

**Maicon Barbosa Fiuza:** Isso.

**Henrique Luiz Sousa:** Boa.

**Maicon Barbosa Fiuza:** Boa.

**Henrique Luiz Sousa:** Ja.

**Maicon Barbosa Fiuza:** Aí tem esse outro invalidation ali também em cima. Eu pedi de novo ali pro Rafael, vou ver se ele responde que ele não retornou lá do ponto que faltava dos IPs, né? Aí só falta isso para fechar. Eu já mapei também o que o Renato tinha pedido na última vez, que era o quem utilizava ali a nossa aplicação, né? Deixei lá também no conference já.

  
  

### **00:08:02**

  

**Maicon Barbosa Fiuza:** Aí tendo isso, acho que dá para matar este cara.

**Henrique Luiz Sousa:** Beleza.

**Maicon Barbosa Fiuza:** Boa aí do endereço, o Guim comentou ontem à tarde que também precisava a gente exibir esse endereço lá no front, né? Eu não tinha mostrado lá na plataforma BSP. Aí eu fiz o mapeamento lá, já tá em stage, né? Só seria mandar pro pessoal lá validar e subir. Hoje em dia a gente, hoje em dia a gente já não mostra nenhum endereço do asset lá na plataforma BSP, né? Aí eu nesse pé aí começaria a mostrar o que a gente tá recebendo agora. É, eu até mapei aí já o como que tá? Pode falar, Gui.

**Guilherme Malinski:** Não, imagina eh o deet acho que a gente não manda lá mesmo porque é uma coisa nova lá para exibir no

**Maicon Barbosa Fiuza:** Perdão.

**Guilherme Malinski:** portal, mas o de person, né, que é o endereço da residência, né?

**Maicon Barbosa Fiuza:** Aham. Isso do proponente aí já aparece aí.

**Guilherme Malinski:** Isso.

**Maicon Barbosa Fiuza:** O que eu fiz, eu até deixei comentado aí, Henrique.

  
  

### **00:08:58**

  

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** Perdão, se eu puder descer um tequinho para baixo, que é que ficou assim, né? Aí quando tiver, tu puder clicar na foto,

**Henrique Luiz Sousa:** quando tiver.

**Maicon Barbosa Fiuza:** quando a o isso aí quando tiver vai aparecer ali no informações da garantia o endereço,

**Henrique Luiz Sousa:** Uhum.

**Maicon Barbosa Fiuza:** né? E quando tiver esse campo informações da garantia bem no ladinho direito ali, aí ele não vai aparecer. Aí só isso que tem.

**Guilherme Malinski:** Perfeito, mano. É isso aí. É, pelo que o pessoal comentou, ô Michael, a gente tem essa necessidade, porque essa plataforma aí ela ela tem que seguir uma norma lá, não sei o time do jurídico que comentou que daí ela precisaria exibir também ali como forma até de auditoria daquele caso, se eles forem pesquisar o endereço que a gente tá seguindo ali para vincular o Grav e aí internamente ter isso, né, para até pra gente não precisar ficar executando nenhuma base, mostrar, ó, galera, a gente tá salvando aqui sim o endereço, sabe?

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** Daí já fica na ficha aí do cliente,

  
  

### **00:09:49**

  

**Maicon Barbosa Fiuza:** Não, perfeito.

**Guilherme Malinski:** beleza?

**Maicon Barbosa Fiuza:** Vou pedir pro pessoal já revisar lá no banquinho,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Pô,

**Maicon Barbosa Fiuza:** mano.

**Henrique Luiz Sousa:** E a gente não pode exibir o endereço da pessoa quando não tiver da

**Guilherme Malinski:** é que daí já tem ali o do proponente,

**Henrique Luiz Sousa:** garantia.

**Guilherme Malinski:** ô Henrique, ele fica um pouco mais para

**Maicon Barbosa Fiuza:** Isso aqui esse meu print aí ficou meio horroroso.

**Guilherme Malinski:** cima.

**Henrique Luiz Sousa:** Ah, cortou a outra parte.

**Maicon Barbosa Fiuza:** Tem o É,

**Henrique Luiz Sousa:** Não, beleza.

**Maicon Barbosa Fiuza:** mas tem o do proponation.

**Henrique Luiz Sousa:** É, não, só pensando na experiência do usuário, será que não vão começar a falar:

**Maicon Barbosa Fiuza:** Eu pensei nesse

**Henrique Luiz Sousa:** "Putz, tá bugado, não veio o endereço aqui". da garantia.

**Maicon Barbosa Fiuza:** cara,

**Henrique Luiz Sousa:** É,

**Maicon Barbosa Fiuza:** talvez mostrar no mesmo campo aí também o do É porque é o que é utilizado hoje em dia, né, o do

**Henrique Luiz Sousa:** eh,

**Guilherme Malinski:** Okay.

**Henrique Luiz Sousa:** ou pelo menos uma informação,

  
  

### **00:10:27**

  

**Maicon Barbosa Fiuza:** prova.

**Henrique Luiz Sousa:** tipo, sei lá, tipo aqui endereço é garantir endereço, aí você coloca alguma coisa assim mesmo o mesmo do proponente, sei lá. Mas acho que vão começar a reclamar,

**Maicon Barbosa Fiuza:** Uhum.

**Henrique Luiz Sousa:** falar:"Ah, por que que alguns algumas garantias t, outras não, né?" Só pensando na simplicidade da informação ali,

**Maicon Barbosa Fiuza:** É que só vai hum é que só vai aparecer mesmo os que passarem na esteira de de

**Henrique Luiz Sousa:** né, da experiência.

**Maicon Barbosa Fiuza:** alto, né, e baterem na gente. Os que forem direto no banquinho lá não vai não vai

**Henrique Luiz Sousa:** É boa.

**Maicon Barbosa Fiuza:** aparecer.

**Henrique Luiz Sousa:** Bom, a gente pode seguir com essa primeira versão, mas vale

**Guilherme Malinski:** É,

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** eu vou eu vou assim que a gente conseguir o approve, eu já tinha falado com o Titol para ele fazer um repasse de como que vai funcionar,

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** tá? essas essa esse ajuste com quim com o endereço preenchido e quando não vir,

**Maicon Barbosa Fiuza:** Угуm.

**Guilherme Malinski:** tá?

  
  

### **00:11:12**

  

**Natan Rodrigues De Oliveira:** อ

**Guilherme Malinski:** E aí que o Maicon já anexou ali, eu já vou mandar para ele para ele ver lá se vai ter algum impacto, mas no fim não deve ter, tá, Henrique? Porque eles não usam esse endereço aí que que chega hoje. Hoje eles só apertam um botão que vem por aí e aí a comunicação é toda via slack ali para ver qual que

**Maicon Barbosa Fiuza:** É

**Guilherme Malinski:** é o endereço real que eles têm que ajustar, né? Então por aí eles precisam de nada mais.

**Maicon Barbosa Fiuza:** que no banquinho aí, nesse processo do Gravame, né, ele só manda CCB mesmo.

**Henrique Luiz Sousa:** Beleza.

**Maicon Barbosa Fiuza:** Aí os dados já estão todos dentro do banquinho, né? Aí já é puxado o a de dentro do endereço e do meu lado.

**Henrique Luiz Sousa:** Boa.

**Maicon Barbosa Fiuza:** É isso, gente.

**Guilherme Malinski:** По

**Henrique Luiz Sousa:** Beleza, Natã. Ok.

**Natan Rodrigues De Oliveira:** Oi. É, bom dia, gente. Deixa eu ver onde eu começo. Beleza. Eu tô eu, eu, eu fiz, eu fiz a entrega de três carts aí de ontem para hoje.

  
  

### **00:12:05**

  

**Natan Rodrigues De Oliveira:** É, aquele ali de cima é para mapear o delite. A gente tava com delite meio que antigo, né? Eu criei o novo end point ali com eh com todo o padrão ali que a gente tá seguindo dos novos end points. Ali mais para baixo,

**Henrique Luiz Sousa:** M.

**Natan Rodrigues De Oliveira:** eu entreguei um card de orquestração de onbard. Pera aí. Aí, boa.

**Henrique Luiz Sousa:** aqui,

**Natan Rodrigues De Oliveira:** E eu entreguei esse card de orquestação de onboarding.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Eh, agora a gente está apto a ser orquestrado pro pro Pastonboarding em Lons, tá? Eh, isso já tá em produção. E um pouco mais para baixo ali foi o que o Maicon tava comentando aí com vocês recentemente, eh, eu já subi em produção também, a gente não tá mais processando a atualização do participante do de coláteros, né? Vamos ver se alguém levanta alguma alguma bandeira aí. eh nos próximos dias, se não levantar semana que vem ou até mesmo no final dessa semana, acho que já dá pra gente simplesmente excluir eh o listener desse SQS, tá?

  
  

### **00:13:06**

  

**Natan Rodrigues De Oliveira:** Eh, beleza. E aí, ã, o que mais tem? Ah, eu tenho um ti do um pouco mais para cima ali. Eh, eu tô só investigando. Enquanto eu não tenho assim muito mais demanda, eu entendo que a Renata tá vendo com o Renato ali na questão de autoecity Lance. Eu entendo que o Maon também ele já tá lidando com as tarefas dele ali e acho que não tem muito mais que paralelizar, tá? Eu arrastei esse BO aí que a gente teve recentemente eh para ver a questão da exaustão de puls que tá acontecendo no SGM, tá? Então então eu tô investigando mais isso aí.

**Henrique Luiz Sousa:** aqui, né? Boa.

**Natan Rodrigues De Oliveira:** Isso

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** por enquanto é isso.

**Henrique Luiz Sousa:** Beleza.

**Renata Dias Batista:** Eh, essa do code review já vou fechar ela, então, eh, a assinatura, né, fica entregue. E aí tem agora essa esse outro card que eu abri pra gente poder ver essa questão da experiência, eh, com uma melhoria ali, uma correção no fluxo pra gente não receber, né, eh, duas informações seguidas ali no como mensagem pra gente poder assinar.

  
  

### **00:14:25**

  

**Renata Dias Batista:** E aí, eh, vai lhe dar mesmo, eh, esse exemplo agora de que a pessoa, sei lá, se a gente enviar a a notificação de novo, o que que acontece? E aí, pra gente ter ali uma resposta e conseguir conversar melhor ali sobre essa parte.

**Henrique Luiz Sousa:** Beleza. Eh, aquele vídeo que o Renato mandou ali, eh, ele já é um fluxo integrado de teste ou não? Ele só fez uma validação do componente? Vocês sabem?

**Renata Dias Batista:** Não,

**Henrique Luiz Sousa:** M.

**Renata Dias Batista:** já tô Yeah. Funcionando todo já.

**Henrique Luiz Sousa:** com os steps lá do orquestrador, tudo certinho,

**Renata Dias Batista:** Hum. Não, aí eu já não sei. É o step,

**Henrique Luiz Sousa:** né?

**Renata Dias Batista:** acho que a gente ainda tá mandando na mão.

**Henrique Luiz Sousa:** Ah,

**Renata Dias Batista:** Pelo menos os testes aqui que eu tô fazendo ainda mandou na mão.

**Henrique Luiz Sousa:** tá bom. Ah, tá bom. Fala,

**Natan Rodrigues De Oliveira:** Henrique,

**Henrique Luiz Sousa:** Natã.

**Natan Rodrigues De Oliveira:** sobre isso, eh, você acha que ainda vale a pena a gente investir naquela, eh, naquela conversa que a gente tava tendo de colocar meio que forçado o ID de assinatura?

  
  

### **00:15:24**

  

**Henrique Luiz Sousa:** Ah, boa. Eh, ontem no fim do dia eu tive um papo com o Renan e com o pessoal lá de orquestração e eles falaram que eles já estão com a expectativa de de testar isso em stage entre amanhã, amanhã à tarde, no máximo quinta.

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** Então,

**Natan Rodrigues De Oliveira:** beleza.

**Henrique Luiz Sousa:** eu acho que não, viu, Natã? A gente já segura um pouquinho aí.

**Natan Rodrigues De Oliveira:** Uhum.

**Henrique Luiz Sousa:** Vamos pelo caminho oficial.

**Natan Rodrigues De Oliveira:** Fechou. Fechou.

**Henrique Luiz Sousa:** Beleza. Eh, aí depois do depois que você terminar o que você tá puxando, você já tem atividade para para puxar, tá? Como que tá

**Natan Rodrigues De Oliveira:** Não. Eh,

**Henrique Luiz Sousa:** ONA?

**Natan Rodrigues De Oliveira:** inclusive eu puxei essa essa investigação lá no SGM justamente porque não tem tanta demanda, tá?

**Henrique Luiz Sousa:** Tá bom. H, eu tava pensando se essa investigação, eu não sei se ela vai ser demorada,

**Natan Rodrigues De Oliveira:** Eu

**Henrique Luiz Sousa:** como que vai ser, mas isso aqui poderia entrar para Cató, né, para

**Natan Rodrigues De Oliveira:** também acho isso.

  
  

### **00:16:22**

  

**Natan Rodrigues De Oliveira:** Eh, eh, concordo contigo,

**Henrique Luiz Sousa:** eles.

**Natan Rodrigues De Oliveira:** até porque a gente fez semana passada o repasse, eu tinha criado esse card aqui dentro de contracts porque a gente ainda não tinha feito o repasse, né? Mas agora que a gente fez o repasso,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** acho que eles já estariam aptos, sim. Tá? Então, se surgir uma demanda um pouco mais voltada a produto, um pouco mais eh urgente, aí eu posso ver de colocar esse card para eles. Acho que faz sentido, sim.

**Henrique Luiz Sousa:** Tá bom, tá bom. Eh, cara, eu eu acho que vale vocês pegarem pegar junto com o Maon na questão ali da migração da da SCD. Eh, depois que que fechar essa questão do da migração pro Cafa, a gente pode começar já quebrando ali a a migração do repositório e toda a migração de de infra, né?

**Natan Rodrigues De Oliveira:** А Beleza.

**Henrique Luiz Sousa:** Vocês acham que faz sentido já seguir com

**Natan Rodrigues De Oliveira:** Entendi, entendi,

**Henrique Luiz Sousa:** isso?

**Natan Rodrigues De Oliveira:** entendi. Eh, porque eu tinha conversado com o Michael, mas ele comentou aqui sobre a questão dos eventos ali, eh, só tinham esses três cards,

  
  

### **00:17:24**

  

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** Tá.

**Natan Rodrigues De Oliveira:** Mas eu entendo que tem mais coisas, né? Realmente vão ter mais tarefas aí pela frente. Ma, eh, como você tá com essa questão de com essas outras tarefas? Ainda falta alguma alguma decisão pra gente ver com alguém? DBRE?

**Maicon Barbosa Fiuza:** Cara, tem aquelas questões dos dos IPs lá, né? Mas eu acho que dá pra gente pelo menos já deixar planejado ali o passo a passo da Tá meio que planejado já os passos da migração, né? Mas talvez a gente já começar a adiantar algum ali.

**Natan Rodrigues De Oliveira:** Fechou. Ô, ô, Gui, só,

**Maicon Barbosa Fiuza:** Sì.

**Natan Rodrigues De Oliveira:** só para reagir aqui, tá? Depois eu passo a palavra. Ô, ô, Henrique, então posso fazer isso, eh, posso passar o contexto ali pro Samuel? Acho que ele que levantou a trad do problema de exaustão de culo. Eh, posso mandar o card lá para components. Mando também o que eu já fiz aqui, mais ou menos, olhei pro problema um pouco mais de perto e aí eu posso atacar o épico com Maicon,

  
  

### **00:18:19**

  

**Henrique Luiz Sousa:** Tá boa.

**Natan Rodrigues De Oliveira:** tá?

**Henrique Luiz Sousa:** É, se você se você achar que isso vai ser rápido,

**Natan Rodrigues De Oliveira:** Eu acho que

**Henrique Luiz Sousa:** rápido, tipo, sei lá, é até hoje à tarde, é, e eu valeria a pena matar,

**Natan Rodrigues De Oliveira:** não.

**Henrique Luiz Sousa:** senão repassa mesmo. E a gente pode usar o refinamento da tarde para discutir um pouco melhor a quebra de atividades para para essa migração da esse CD fintec. Acho que já pode começar com alguma coisa.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Aí vai ter que provisionar repositório, né, tal, mas eh a gente faz um mapeamento ali no no refinamental. Fala aí,

**Maicon Barbosa Fiuza:** Так. M.

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** É só duas coisas. Eu eu acabei desmarcando ele, mas se a gente for usar,

**Henrique Luiz Sousa:** Gu.

**Guilherme Malinski:** eu posso remarcar ele de novo aqui, esse refinamento de contar lá para mostrar o fluxo as is e o tub de cont lá em home, tá? Pra esteira que eu que eu mapei aqui. Mas eu posso voltar essa agenda então se vocês quiserem para usar ou marcar ela mais para tarde aqui das 4 às 5. Não sei se vocês podem.

  
  

### **00:19:23**

  

**Henrique Luiz Sousa:** Das qu à 5 eu eu consigo.

**Guilherme Malinski:** Ah, então eu posso marcar ela para esse horário aqui.

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** Лез.

**Guilherme Malinski:** Vou pegar aqui o invite e aí eu já coloco todo

**Henrique Luiz Sousa:** Tá. Tá. Então você vai manter o refinamento,

**Guilherme Malinski:** mundo.

**Henrique Luiz Sousa:** as duas e as quatro assim você vai puxar a outra ou ao

**Guilherme Malinski:** Vou das duas três.

**Henrique Luiz Sousa:** contrário.

**Guilherme Malinski:** É uma agenda diferente que daí não é que com time,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** é mais aquela pra gente de negócio aqui apresentar o de home.

**Henrique Luiz Sousa:** Ah, tá. E o refinamento fica mais tarde.

**Guilherme Malinski:** Isso que daí já que a gente quer usar a agenda,

**Henrique Luiz Sousa:** Tá bom.

**Guilherme Malinski:** eu já posso marcar ele aqui.

**Henrique Luiz Sousa:** Tá bom,

**Guilherme Malinski:** Beleza.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** boa.

**Guilherme Malinski:** Eh, galera,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** pode

**Henrique Luiz Sousa:** rapidão.

**Natan Rodrigues De Oliveira:** Так.

**Henrique Luiz Sousa:** É, a gente, talvez a gente possa até pensar em fazer assim, que esse esse processo também aí o o Natan e o

  
  

### **00:19:56**

  

**Guilherme Malinski:** falar

**Henrique Luiz Sousa:** Maicon puxam um per já mapeando as atividades ali, tudo que precisa ser feito e eh ou manda no canal ou já abre no próprio Epic mesmo as atividades e a gente dá uma uma assin ali dá uma

**Natan Rodrigues De Oliveira:** Что?

**Henrique Luiz Sousa:** validada.

**Guilherme Malinski:** também. que

**Henrique Luiz Sousa:** Que que vocês

**Guilherme Malinski:** mandam.

**Maicon Barbosa Fiuza:** Ah, pode ser. Acho que eu vou chamar o Natã tarde já.

**Henrique Luiz Sousa:** preferem?

**Maicon Barbosa Fiuza:** Eu já vou marcar com ele aqui. Aí a gente manda lá pr pra gente. Acho que tá tá de boa porque a gente já refinou, né, algumas vezes esse card. Seria mais a gente quebrar térfle.

**Henrique Luiz Sousa:** Fechado. Aí se vocês acharem que é necessário, a gente puxa uma uma agenda depois.

**Maicon Barbosa Fiuza:** Beleza. Ja.

**Guilherme Malinski:** Boa. É, eu tenho um um tema só após dele, que é uma dúvida, que o time de orquestração levantou uma necessidade lá depois quando a gente estava desenhando o novo fluxo de orquestração.

  
  

### **00:21:03**

  

**Guilherme Malinski:** E aí eu tô com uma dúvida que é no cenário seguinte. Eh, hoje quando o cliente ele assina o contrato, a gente precisa, caso ele, só para explicar o cenário que eu acho que vai ficar mais claro, hoje tem um cenário lá que é o seguinte: o cliente gera um contrato aqui com a gente, ele assina esse contrato e por algum motivo ele vai solicitar um cancelamento ali, um distrato desse contrato sem ainda receber o desembolso, tá? ainda nem chegou na parte da gente solicitar o desembolso lá pro banquinho. Eh, a gente precisa cancelar do nosso lado alguma coisa aqui ou não? A gente tem esse cenário mapeado para cá? Eu sei que hoje,

**Maicon Barbosa Fiuza:** Quais assinatura do contrato? Eu acho que a gente tem.

**Guilherme Malinski:** eh, eu sei que hoje a gente consegue cancelar um documento que foi gerado e não teve

**Maicon Barbosa Fiuza:** Descancela.

**Guilherme Malinski:** assinatura.

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** Pro cenário que tem assinatura, na primeira esteira de auto, eu lembro que também não dava para solicitar o cancelamento porque já ia para pagamento, certo? a gente tinha esse fluxo bem amarrado ali, só que na esteira atual de auto que eles estão desenhando, eles vão solicitar a geração do documento, vão chamar as assinaturas.

  
  

### **00:22:22**

  

**Guilherme Malinski:** Uma vez que recebe a assinatura como completed, eles não vão chamar na sequência o de solicitação de pagamento. Eles vão esperar uma outra confirmação do cliente lá em tela para ir sim pedir o pagamento para esse cliente. Enquanto não pedir o cancelamento para esse contrato não ficar, sei lá, num status vazio aqui, a gente vai precisar cancelar, né? Eles vão precisar executar um um cancelar ali nesse status ou

**Maicon Barbosa Fiuza:** Hum. Eu acho que a gente tem algumas travas aqui do nosso lado no contro antes para deixar cancelar contrato que já tá

**Guilherme Malinski:** não?

**Maicon Barbosa Fiuza:** assinado. Eu posso dar uma olhada

**Guilherme Malinski:** Tá.

**Maicon Barbosa Fiuza:** aqui?

**Guilherme Malinski:** Eh,

**Natan Rodrigues De Oliveira:** Só para só para acrescentar, eh, foi até uma tradu e aí eu até até comentei

**Guilherme Malinski:** isso.

**Natan Rodrigues De Oliveira:** lá que talvez vha a pena ver contigo,

**Maicon Barbosa Fiuza:** Так.

**Natan Rodrigues De Oliveira:** Gui, se a gente pode tirar essa trava que o Maicon comentou, se a gente pode permitir o cancelamento do contrato depois de assinada, dado que ele ainda não foi pr pro banquinho, a gente ainda tem controle sobre ele, né? Então, a gente poderia cancelar o contrato nesse

  
  

### **00:23:30**

  

**Guilherme Malinski:** Tá.

**Natan Rodrigues De Oliveira:** sentido.

**Guilherme Malinski:** E hoje e esse cancelamento ele não não é possível, né? Que o que vocês comentaram que é essa trava, né? uma vez que ele já tá assinado,

**Natan Rodrigues De Oliveira:** Isso

**Guilherme Malinski:** porque na teoria no nosso fluxo antigo lá ele já ia para pagamento após assinatura, né? Então, beleza. Eh,

**Natan Rodrigues De Oliveira:** exato.

**Guilherme Malinski:** eu tenho que mapear algum algum outro cenário com ou é totalmente nossa essa decisão aqui?

**Natan Rodrigues De Oliveira:** É totalmente

**Guilherme Malinski:** Tá. Então beleza,

**Natan Rodrigues De Oliveira:** nosso.

**Guilherme Malinski:** eu vou falar lá com o Renata só para entender a necessidade de novo com ele. Eu já sei o que que é, né? É por conta do fluxo de que eles querem cancelar esse que pode acontecer esse cenário, né? Eles estão tentando resolver de melhor esse cenário lá, mas ainda assim o cliente pode solicitar um extrato ali do contrato, né, pros analistas de formalização e esse contrato acabar sendo cancelado ali. Eu só vou ver com eles o fluxo que seria lá com formalização desse extrato e ver como que a gente, qual que é o gatilho que a gente vai entender que vai ser cancelado, né?

  
  

### **00:24:25**

  

**Guilherme Malinski:** Se vai ser um o orquestrador emitindo um evento lá, atualizando a step, eu não sei como que eles querem fazer. Então, só vou mapear certinho aqui ali com eles e explicar que tem uma trava hoje pra gente conseguir passar pro time essa tarefinha aqui depois.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Mas é

**Natan Rodrigues De Oliveira:** Só um só um ponto, Gui. Eh, quando o contrato tá assinado,

**Guilherme Malinski:** isso.

**Natan Rodrigues De Oliveira:** eu eu eu não sei se a gente deveria ir lá na Click Sign, entre aspas desassinar, né? Porque do ponto de vista legal, se a gente só cancelar aqui dentro de casa, a gente ainda teria um documento com a comprovação da assinatura do cliente, né?

**Guilherme Malinski:** Sim.

**Natan Rodrigues De Oliveira:** mesmo que isso não vá lá pro banquinho e tudo mais, aí acho que também vale a pena a gente a gente investigar com a Click como é que ficaria essa questão de cancelar, se tem como cancelar um envelope já

**Guilherme Malinski:** Perfeito. Eu vou mandar uma mensagem pra Iana aqui,

**Natan Rodrigues De Oliveira:** assinado.

**Guilherme Malinski:** mas hoje lá em alto eles executam um processo que eles chamam de distrato lá, que eles mandam parece que um outro documento que é gerado manual, se eu não me engano, e ele é assinado lá também.

  
  

### **00:25:24**

  

**Guilherme Malinski:** Eu não sei como que funciona, tá?

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** preciso ver lá com formalização também que eu já chamei eles aqui para marcar um tempo. Mas é isso, eu vou mapear os cenários lá e aí do nosso lado aqui eu já vi que tem essa travinha também para passar para eles. Mas é isso. Hum. Hum. Eu acho que é isso, galera, do meu lado. Acho que não tem mais nada por enquanto, não. Aí hoje eu devo passar ali com o time, a esteira de home. Eu só vou acrescentar o pessoal na agenda aqui e aí quanto antes ali se der tudo certo, eu já consigo descer para vocês aqui também, pra gente começar os discoveries técnicos aqui também. Belê, fechou.

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** Alguém tem mais algum ponto?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Boa. Então, fechou, galera. É isso.

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Valeu.

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** Bom,

**Renata Dias Batista:** Valeu,

**Guilherme Malinski:** moço aí.

**Renata Dias Batista:** gente.

**Maicon Barbosa Fiuza:** Valeu,

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** gente.

**Natan Rodrigues De Oliveira:** Yeah.

  
  

### **A transcrição foi encerrada após 00:26:21**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
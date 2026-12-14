# ð Observações  

 jun. 23, 2026

## Refining de Spike — Decisões Assistidas de Residência no Portal de Operações

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [Luiz Morais](mailto:luiz.morais@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Refining de Spike — Decisões Assistidas de Residência no Portal de Operações](https://calendar.google.com/calendar/event?eid=MG05OWU4M2Zzc3ZnMjVqOTFwdnZwdmhuc3IgbHVpei5tb3JhaXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?usp=drive_web&tab=t.f78ypfy4p29) 

  
  

### Resumo

Reunião definiu arquitetura e estratégia de desenvolvimento para garantir a entrega das prioridades de negócio.  
  
**Estrutura de Orquestração**  
Definição do fluxo técnico buscou manter performance elevada e alinhamento com padrões internos. A observabilidade foi integrada para monitorar a saúde do sistema.  
  
**Estratégia de Prazos**  
Organização do trabalho separa componentes visuais de backend para viabilizar o cumprimento do prazo de 6 de dezembro. A visibilidade do processo foi incorporada às tarefas individuais.  
  
**Reaproveitamento de Lógica**  
Decisão principal foi espelhar a lógica de fluxos já existentes para agilizar a implementação. O encerramento do planejamento marca o início imediato da execução.

  
  

### Próximas etapas

  - \[Luiz Morais\] Compartilhar link do épico: Compartilhar o link do épico no Jira no canal Prodtech.
  - \[O grupo\] Implementar interceptor de eventos: Implementar o interceptor de eventos para converter dados para o formato JSON no orquestrador.
  - \[O grupo\] Criar nova atividade: Criar a nova atividade de análise no orquestrador de aplicações.
  - \[O grupo\] Implementar aba de visualização: Desenvolver a aba de visualização de documentos de residência conforme o protótipo.
  - \[O grupo\] Integrar modal de aprovação: Conectar a interface da modal de aprovação aos serviços do backoffice.
  - \[O grupo\] Configurar observabilidade: Configurar dashboards para o monitoramento dos fluxos de trabalho.
  - \[Luiz Morais\] Criar tarefas: Registrar as atividades de trabalho no épico do Jira.
  - \[Mateus Alcova\] Implementar componentes: Desenvolver os componentes de interface no front-end.
  - \[Luiz Morais\] Documentar implementação: Documentar os aspectos abstratos da análise para facilitar a implementação técnica.
  - \[Luiz Morais\] Finalizar tarefa: Finalizar a tarefa de back-end que está em desenvolvimento.

  
  

### Detalhes

  - **Contexto e Orquestração do Spike**: Luiz Morais detalha o fluxo no qual o "lead" passa pelo widget até chegar ao orquestrador, resultando na criação de uma ação para o portal de operações. A equipe discute o uso de GraphQL versus serviços internos, decidindo priorizar a performance e a consistência com padrões existentes devido ao prazo reduzido ([00:02:52](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.nwhd6ytbrsbx)).
  - **Implementação da Tarefa de Interceptação**: Luiz Morais propõe o uso de um interceptor para capturar eventos de "Grayzone" e acionar a tarefa correspondente no orquestrador ([00:02:52](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.nwhd6ytbrsbx)). Mateus Alcova confirma a necessidade de criar uma nova atividade no "Low Application Orchestrator", que levará à criação do "Step Analysis Backoffice" ([00:04:28](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.qmgnuxilw560)).
  - **Visualização de Documentos**: A equipe discute como o consultor visualizará os documentos. Gustavo Akira Uekita sugere reutilizar o acesso a links do S3 via "Document Manager IDs" para evitar novas implementações complexas ([00:09:53](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.35wtz34iei6m)). Existe preocupação sobre cenários com múltiplos documentos, com a equipe decidindo resolver detalhes técnicos durante a implementação em vez de finalizar tudo agora ([00:08:14](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.nnl1np2hopfk)).
  - **Definição de Escopo e Tarefas**: Mateus Alcova propõe separar o layout do frontend (mockado) da integração real do backend para gerenciar melhor o tamanho da tarefa. Luiz Morais concorda, visando permitir o trabalho paralelo e uma rápida revisão de solicitações de pull, dada a natureza fechada do grupo de trabalho ([00:11:43](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.11vn9dl5fz7m)).
  - **Reações Pós-Decisão**: O grupo debate as ações necessárias após a aprovação ou reprovação de uma análise. Eles reconhecem a necessidade de definir o fluxo para os estados de aprovar, rejeitar e "pendencial", possivelmente alavancando a lógica existente de "Vistoria" ([00:14:21](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.upsan1uog8h3)).
  - **Observabilidade e Dashboards**: Gustavo Akira Uekita destaca a importância de incluir uma tarefa de observabilidade para monitorar o fluxo das decisões e a saúde do sistema. A equipe concorda que a visibilidade do processo deve ser integrada às tarefas individuais ([00:18:02](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.sgepix1g79t0)).
  - **Prazos e Prioridades de Negócio**: Erika Miwa Takahama confirma que o prazo de 6 de dezembro é prioritário para os fluxos de "Residência" e "Renda", enquanto a análise de identidade (biometria) não está incluída neste cronograma imediato ([00:19:03](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.an7k5ow9djp)).
  - **Acesso a Recursos de Documentação**: A equipe enfrenta dificuldades técnicas para acessar o Miro e outros recursos de documentação, exigindo uma breve interrupção para resolver problemas de acesso aos fluxos de referência ([00:22:01](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.t5sbm6lwl39s)).
  - **Reaproveitamento de Fluxos Existentes**: Para agilizar o desenvolvimento, a equipe decide espelhar a lógica do fluxo de "Vistoria". Luiz Morais e Gustavo Akira Uekita reforçam que reutilizar objetos e padrões existentes é mais eficiente do que criar novas estruturas, mesmo com refatorações de backend pendentes ([00:26:05](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.ro0rcrxtmzbw)).
  - **Campos de Motivos e Aprovação**: Erika Miwa Takahama esclarece que, embora os fluxos de "Residência" e "Renda" sejam similares ao de "Vistoria", eles exigem motivos de reprovação específicos que precisam ser integrados à interface de modal ([00:28:58](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.t0w0inl6qmxo)).
  - **Interface de Usuário e Navegação**: A equipe discute o componente de alerta (alert), concordando que ele deve ser visível apenas durante o estado pendente. Eles também sugerem o uso de componentes como acordeão para facilitar a navegação até as informações de endereço no resumo da proposta ([00:30:55](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.71zfzuzaixjf)).
  - **Divisão de Tarefas**: Luiz Morais se compromete a criar as tarefas no épico do Jira. A equipe divide o trabalho: Luiz Morais focará nos itens de backend (Tarefas 1 e 2), enquanto Mateus Alcova se encarregará dos componentes de frontend (Tarefa 3) ([00:34:29](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.y6mtq4pqpq4b)).
  - **Conclusão do Spike**: O grupo avalia o Spike como suficientemente robusto, apesar de alguns detalhes estarem pendentes. Decidem seguir diretamente para a implementação, tratando incertezas como pormenores a serem resolvidos em paralelo para cumprir o prazo, priorizando a mitigação de riscos através da execução ([00:37:55](https://docs.google.com/document/d/1r7QZ5zcX3d64und0lluHREPwesxlS2JeDKOGi63sMr4/edit?ouid=108913238464406425154#heading=h.964e952hvwm8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=FOOXETG0FT246rEZzeNdDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 23, 2026

## Refining de Spike — Decisões Assistidas de Residência no Portal de Operações - Transcrição

### 00:00:00

  

**Luiz Morais:** refatoração, senão a gente vai ter que o fazer com que o evento chegue até esse ponto em que a vistoria já cria essa tesque e aí seria esse gap que a gente teria que preencher. Realmente essa parte aqui falta alguns pontos que na hora da implementação a gente a gente levou a tua mão.

**Henrique Luiz Sousa:** Não,

**Luiz Morais:** Pronto.

**Henrique Luiz Sousa:** eu só ativei a transcrição aqui.

**Luiz Morais:** Ah, boa. Eu vi um barulhinho. Então, só recapitulando até aqui, pessoal, eh,

**Mateus Alcova:** มา

**Luiz Morais:** tem muita coisa abstraída aqui, tá? Eu realmente não entrei muito em detalhe para ver se a gente faz algo mais de chute, mas eh só recapitulando rápido, com lead passa pelo nosso widget e acontece muitas coisas aqui, depois dou até uma melhoradinha, mas no afinal de contas esse essa informação do Greyzone, ela vai chegar no orquestrador no ponto lá que a gente discutiu mais cedo, em que vai criar essa action. A action é o que interessa pro portal de operações. Chegando essa action, ela vai eh chegar nessa nessa tela aqui, onde a gente vai criar esses componentes, a nossa TB, que vai ler essa action e a partir daí vai ter o o approve, reprova, etc., né?

  
  

### 00:01:22

  

**Luiz Morais:** e que a gente vai definir ainda se a gente precisa se comunicar com o gráfico ou não. Tanto também coloquei aqui seguindo, não segui a questão do gráfic aqui no no exemplo de investoria. Eh, acho que vale uma decisão de implementação dado do tempo, o prazo que a gente tem, mas vai acontecer algo bem parecido. A, desculpa, a modal, como foi falado mais cedo, já existe. Eh, a gente vai eh, basicamente eh configurar alguns comportamentos nela. Aqui tem algumas diferenças chaves entre vistoria e residência. Só para ajudar, deixar registrado e ajudarmá quando for fazer as implementações. A questão do step doitor vai ter diferenças atividades também. Eh, o backofice, deixa eu ver o que mais vale a pena falar agora. A modal será a mesma. A diferença é questão de preenchimento de campos. Coloquei também aqui algumas documentações internas, tanto para nós quanto para Iar, já no spike aí. Aqui tem de arquitetura, não vou entrar muito em detalhe porque eh mais paraa hora da implementação mesmo. Coloquei aqui os repositórios envolvidos. Esse de backofice platform é o principal, mas a gente pode eh precisar ver alguma coisa no orquestrador.

  
  

### 00:02:52

  

**Luiz Morais:** Os widgas eles têm relação, mas a gente não tá claro ainda se a gente vai fazer algum algum PR lá. Aqui tá o de graf, que é o caso a gente opte na hora do de implementar forma de consultar, de comunicar com os serviços internos, mas vale aquele tradeock entre a performance e o padrão, né? gráfico tá eh sendo o padrão dos outros, mas eh ele pode ter questões de performance que não pode não ser legal a gente lidar com isso, com esse prazo curto. Citei para vocês mais cedo aquele exemplo em que ficou travando lá em outras situações que a gente usou graphical quando ele vai fazer composição de serviços ou end points diferentes. Eh, aqui eu já trouxe uma lista proposta de pesques, pra gente discutir aqui, mas eh não fugindo muito do que a gente já discutiu mais cedo, né? Inicialmente, esse aqui foi uma discussão pós dele paraa gente implementar esse interceptor eh de algum ponto que hoje já recebe o evento e tudo de aprovado. Ele possivelmente pode chegar como aprovado. Eh, e a gente esse intercepto mudar pra Jzone para não passar como aprovado e a gente poder receber esse GRON lá no no orquestrador e acionar essa tesca a partir desse grezone. Aqui tem outras informações,

**Henrique Luiz Sousa:** Que é

**Luiz Morais:** tem alguns clupsos também que pode ser esse ponto ideal pra gente colocar o interceptor,

  
  

### 00:04:28

  

**Henrique Luiz Sousa:** essa?

**Luiz Morais:** mas eh não tá determinístico escrito na pedra, até porque foi algo rápido ativo. mais uma busca para referências rápidas. A segunda tesque seria de exatamente já pegar esse grone que veio desse desse intercepto ou passando para outro pont e criar essa tesque ela vai acabar sendo uma decisão, né, uma análise no backoffice aqui tem algumas referências aqui nova atividade na lógica do work, etc. Para quando for ajudar, para ajudar quando for criar essa tesque aqui. Depois de ter essa tesque, só para não confundir, essa tesque aqui é tesque da decisão assistida. Essa tarefa do Spike, a terceira já seria implementar essa aba. Ah, vou depois mudar aqui de documentos que não fez muito sentido, mas essa aba seria para visualização de residência, que seria essa do protótipo aqui. Á,

**Mateus Alcova:** Ô Luiz,

**Luiz Morais:** Mateus levantou a

**Mateus Alcova:** rapidinho na Tesk 2, só para mim entender mais a fundo até nível de back end ali,

**Luiz Morais:** mão.

**Mateus Alcova:** tá bom? Então o Ro lá no low application orchestrator, né, quando tiver esse step aí, eh, basicamente lá dentro você vai fazer o quê? Nova activity. Ah, tá.

  
  

### 00:06:06

  

**Mateus Alcova:** Você vai criar uma uma uma nova atividade lá dentro também.

**Luiz Morais:** Uma nova atividade.

**Mateus Alcova:** Ah, legal,

**Luiz Morais:** Isso aí.

**Mateus Alcova:** cara. Vai selar então essa atividade, tá?

**Luiz Morais:** Isso. Ela

**Mateus Alcova:** Mas aí, eh, essa atividade vai chamar o quê? Como deixa eu ver ali só para ficar claro para mim,

**Luiz Morais:** vai

**Mateus Alcova:** por favor. Eh, ah, tá. Aí você cria. Ah, e você vai criar o step análisis backofice. Entendi. Legal. Ficou claro agora. Beleza. Aí tendo tendo backoffice,

**Luiz Morais:** essa atividade.

**Mateus Alcova:** ele lista ali, né?

**Luiz Morais:** Isso.

**Mateus Alcova:** Entendi.

**Luiz Morais:** Essa atividade ela vai aparecer aqui, obviamente abrir aqui igual essa aqui a pro de vistoria se alguma coisa de autentificação para não abriu,

**Mateus Alcova:** Aham.

**Luiz Morais:** mas enfim, abrir esse lado clicar, ela vai abrir o nossa tab que será do protótipo.

**Mateus Alcova:** Aha.

**Luiz Morais:** Ah, essa TEAB, no caso, a terceira tarefa seria de implementação dessa TEAB.

  
  

### 00:07:12

  

**Luiz Morais:** Por favor, ignore palavra documento, né? Será que tá no protótipo aqui,

**Mateus Alcova:** Aham.

**Luiz Morais:** ó?

**Mateus Alcova:** Não, tranquilo. E aí, uma dúvida já, quando eu clico ali no título,

**Luiz Morais:** aqui.

**Mateus Alcova:** eh, ele tem que abrir o doc, né? Qual é o o RL desse doc? É um link S3 ali do doc mesmo ou como que funciona isso? Tipo,

**Luiz Morais:** Cara, essa parte para ser sincero,

**Gustavo Akira Uekita:** Agora

**Luiz Morais:** não tá não cheguei tanto a esse nível não.

**Mateus Alcova:** ah, tá tranquilo.

**Luiz Morais:** pra gente ver na hora que a gente for implementar,

**Mateus Alcova:** Eh, tá bom, beleza.

**Luiz Morais:** viu?

**Mateus Alcova:** Eh, eh, e aí até sobre isso aí, você consegue ali no Figma rapidão. Eh, ô, Érica, talvez num V2 daria muito pra gente abrir numa modal, como é uma comparação, né? daria muito pra gente carregar o documa, ou seja, um PDF como um iframe ali e a comparação do endereço na na em outra coluna, sabe?

**Erika Miwa Takahama:** Hum, entendi.

**Mateus Alcova:** Porque acho que seria uma ótima ideia, talvez porque o consultor ele vai abrir uma nova tab,

  
  

### 00:08:14

  

**Erika Miwa Takahama:** M.

**Mateus Alcova:** talvez, possivelmente, eu não sei como é o endereço, tá, do arquivo, mas talvez vai baixar ou vai ficar em tela. Se for um PDF, talvez fique em tela e ele vai ter que ir para outra tab e ficar comparando com o endereço, né?

**Erika Miwa Takahama:** É que é que tem algumas algumas preocupações, tá? Porque,

**Mateus Alcova:** Eh,

**Erika Miwa Takahama:** por exemplo, talvez esse esse cenário se aplique aqui só para de residência assim, mas o de renda, por exemplo, tem vários comprovantes que são enviados em uma mesma tarefa.

**Mateus Alcova:** entendi. Iso.

**Erika Miwa Takahama:** Eh,

**Mateus Alcova:** Eu posso ter um tipo um n arquivos para uma tarefa.

**Erika Miwa Takahama:** exato, exato.

**Luiz Morais:** pelo protótipo,

**Mateus Alcova:** Caraca.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** cada cada documento vai virar uma dessas daqui.

**Erika Miwa Takahama:** E aí?

**Luiz Morais:** Quando clicar, ele vai abrir a janela de aprovar.

**Mateus Alcova:** Ah, então aquela listagem ali é de doc. Se, se eu tenho vários, eu vou ter vários, vários docs ali frente à aquele aquela lá.

**Luiz Morais:** Cada um é um. Cada um é um

  
  

### 00:09:05

  

**Erika Miwa Takahama:** Exato.

**Mateus Alcova:** Aham, entendi.

**Luiz Morais:** desse.

**Henrique Luiz Sousa:** M.

**Mateus Alcova:** Eh, pô, top.

**Luiz Morais:** Opa, era que eu falei enquanto você tava falando.

**Thiago Lobo Da Silva:** Sì.

**Erika Miwa Takahama:** Não, acho que é isso mesmo.

**Mateus Alcova:** Beleza.

**Erika Miwa Takahama:** É só preocupação que tem muito doc e também a galera abre muito outros portais assim,

**Luiz Morais:** Pronto.

**Erika Miwa Takahama:** tipo Detran, outras coisas, né, que sei lá, Bercan. É, Berrcan, não abre mais, mas enfim. E aí pode ficar um pouco ruim a visualização meio que travada aqui porque o documento tá no modal aqui dentro, né?

**Mateus Alcova:** Ah, faz sentido. Entendi o contex boa.

**Luiz Morais:** Eh, não vi aqui eh visualização do documento, mas essa aprovação mesmo. O Mateus falou, ele levantou até uma questão sobre essa visualização.

**Erika Miwa Takahama:** É, eu não coloquei,

**Luiz Morais:** Sei se tem algum,

**Erika Miwa Takahama:** tá?

**Mateus Alcova:** É,

**Luiz Morais:** não tem, né?

**Mateus Alcova:** é,

**Luiz Morais:** Boa.

**Erika Miwa Takahama:** Porque seria seria uma nova aba mesmo que aberia com a visualização do do PDF ou

  
  

### 00:09:53

  

**Mateus Alcova:** não tem mesmo download.

**Luiz Morais:** Pronto.

**Mateus Alcova:** M.

**Luiz Morais:** Beleza.

**Erika Miwa Takahama:** imagina. M.

**Gustavo Akira Uekita:** Uhum. É,

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** pode ser feito que nem pode ser feito que nem o antigo backf.

**Luiz Morais:** a gente pode acabar.

**Gustavo Akira Uekita:** A gente, você pega lá o doc para ver, por exemplo, biometria, você faz a mesma coisa. Você pega lá o doc,

**Luiz Morais:** Pronto.

**Gustavo Akira Uekita:** pega o link S3, se eu não me engano, e abrir uma outra aba que você

**Mateus Alcova:** É assim que faz?

**Gustavo Akira Uekita:** visualiza.

**Mateus Alcova:** Eh, é assim que você fez lá daigo? É isso.

**Gustavo Akira Uekita:** Ah, não é que não é que não é a gente que fez.

**Mateus Alcova:** Ah,

**Gustavo Akira Uekita:** E exatamente que eu lembro.

**Mateus Alcova:** tá

**Gustavo Akira Uekita:** Ah, não foi a gente que fez mesmo não fui eu especificamente, mas a gente abre em outra aba por causa que a gente tem o doc ID,

**Mateus Alcova:** tranquilo.

**Gustavo Akira Uekita:** a gente gera o link s3 e abre em outra aba no backoffice para a pessoa ver lá no na outra abra.

  
  

### 00:10:38

  

**Mateus Alcova:** Talvez a gente possa reutilizar o mesmo conceito de lá,

**Gustavo Akira Uekita:** Então,

**Mateus Alcova:** tá? Porque a gente vai ter que pegar em documents, né, esse esse arquivo,

**Gustavo Akira Uekita:** sim.

**Mateus Alcova:** né? É isso, né?

**Gustavo Akira Uekita:** É, vocês vão ter o acesso do ID, né, pelo pelo pela própria evento ou por propriamente o o a entidade, né, o document manager. Vocês vão ter os doc ids referentes àquela análise. Aí vocês vão poder pegar o link a partir de lá.

**Mateus Alcova:** Ah, entendi. Beleza.

**Luiz Morais:** Boa.

**Mateus Alcova:** Eh,

**Luiz Morais:** Então essa essa tesque da aba,

**Mateus Alcova:** tá boa, Luiz. Vai, continua aí. Yeah.

**Luiz Morais:** pessoal, ela tá ela tá eh contendo isso, né? a questão da listagem aqui dos documentos, a questão de abrir a modal, ela vai até estar em outra tesque, a questão de visualizar o documento em si, eh, eu acho que vale a gente decidir isso na hora da implementação, porque a depender do momento lá, se a gente puder passar alguma referência pro cloud, ele já incluído nessa tesc e é melhor porque, eh, pra gente não ficar quebrando muito, aumentar a latência de revisão de PRs, etc.

  
  

### 00:11:43

  

**Luiz Morais:** Mas se a gente vê que vai ficar diferente, faz sentido a gente quebrar em outro PR ou em outra testa. Mas essa TEB aqui, essa tese da implementação da TEB, ela a gente vamos considerar que tá envolvendo toda essa questão de leitura. A próxima,

**Mateus Alcova:** Cara,

**Luiz Morais:** a próxima já é sobre a

**Mateus Alcova:** eh, talvez, Luiz,

**Luiz Morais:** Hum.

**Mateus Alcova:** desculpa cortar a Tesque TR, talvez o escopo dela fique grande, então, porque ela vai ter que,

**Luiz Morais:** Você acha?

**Mateus Alcova:** tipo, ir para as plataformas e tal. Talvez a gente puder diferenciar ali que é só o front end, a montagem montagem mocada do layout e

**Luiz Morais:** อึ

**Mateus Alcova:** uma nova tesque para tipo requisitar mesmo o documento, porque a gente vai ter que entender como que faz tudo essa essa volta aí, sabe?

**Luiz Morais:** Uhum.

**Mateus Alcova:** Vai ter que bater nas plataformas para a gente já tem o Lap ID, né, na URL. Então, com o Lap ID e atrás do do doc,

**Luiz Morais:** É,

**Mateus Alcova:** né?

**Luiz Morais:** é caso ele já não tenha em algumas em alguns pontos que a gente já chegou até aqui, porque até aqui a gente já tem consultas do Lap ID e tudo, né?

  
  

### 00:12:58

  

**Mateus Alcova:** Aham.

**Luiz Morais:** Talvez faça sentido essa decisão ficar na hora da implementação,

**Mateus Alcova:** Sim.

**Luiz Morais:** né?

**Mateus Alcova:** Perfeito.

**Luiz Morais:** como você falou, pode realmente eh ficar muito escopo muito grande.

**Mateus Alcova:** Beleza.

**Luiz Morais:** Por outro lado, escopo um pouco grande com esse prazo curto pode ser melhor do que PRs

**Mateus Alcova:** É verdade, cara.

**Luiz Morais:** menores, porque o PR tá muito demorado. Se bem que a gente vai ficar um grupo muito mais fechado aqui, a gente todo mundo que eh não vai ter dependência externa, então a PR Review imagino que será mais rápido, mas acho que vale na hora da implementação até mesmo alguns achados mais de baixo nível a gente define

**Mateus Alcova:** Top.

**Luiz Morais:** até mesmo pra gente liberar logo algumas outras coisas, né? Então,

**Mateus Alcova:** Всё.

**Luiz Morais:** tese que a tarefa quatro seria de integrar essa modal de aprovação conforme o protótipo. A modal de aprovação a gente conversou um pouco sobre ela mais cedo, ela já existe toda a UI, né? Eh, já existe também eh o questão de BFFs, nós podemos implementar alguns detalhes da integração. Aqui tem outros pontos também que eu deixei para o momento da implementação, não tô mapeado, a questão dos serviços, né, que a gente vai eh que a gente vai consumir nesse ponto aqui, né?

  
  

### 00:14:21

  

**Luiz Morais:** Isso aqui na hora que a gente for implementar, né? Eu pego uma parte, Mateus pega outra. Aqui a gente vai eh esses pontos que ainda não estão cobertos, a gente paralelizando, vai ser mais produtivo do que a gente ficar lidando com detalhes de baixo nível agora no spike. Acho que o interessante a gente definir todo o fluxo para que a gente inicie a implementação. Esses detalhes de baixo nível a gente vai fazendo a implementação. Depois dessa dessa modal,

**Mateus Alcova:** По

**Luiz Morais:** né, temos a implementação da reação pós decisão. Aqui é outra parte também que eu vou ficar devendo mais coisas a vocês ainda, porque a gente ainda nem sabe direito o que é que vai acontecer pós a decisão. Eh, poderia esperar mais um tempo para poder levantar, mas demoraria a a o início da implementação, né? Então eu trouxe só algumas referências aqui, referências muito poucas, inclusive, né? Mas pra gente verificar, a gente vai ter que verificar lá possíveis reações em aprovado, em rejeitado, se a gente manda para alguém, quem é que tá interessando em escutar sobre isso, se a gente realmente cria uma tarefa depois disso ou não, se simplesmente após a alteração ali do estado final, eh, quem já tiver consumindo eventos aí já é suficiente, fica algumas coisas pendentes também para hora da implementação disso.

  
  

### 00:15:52

  

**Luiz Morais:** Mas eh alguém

**Mateus Alcova:** Não, não. Mas eu só vou anotar a dúvida daí.

**Luiz Morais:** tá

**Mateus Alcova:** Então, a questão é tipo o que fazer, né, após eh após aprovar ou rejeitar, né, a pendência ali, a análise,

**Luiz Morais:** isso tem que exato.

**Mateus Alcova:** no caso

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Tem que inclusive levantar o

**Gustavo Akira Uekita:** É aprovar, rejeitar ou pedencial também, né? Você vai ter os três cenários.

**Luiz Morais:** que?

**Gustavo Akira Uekita:** Pendencial, provavelmente é um refluxo, né? que eu vai voltar para criar uma nova um novo step de coleta. Provável

**Luiz Morais:** É, será que vai ser isso? Ou será que ele vai gerar um novo novo lead? Não seria. Seria no mesmo lead, né?

**Gustavo Akira Uekita:** eh bem ou vai rejeitar quando pendenciar por enquanto pra primeira

**Luiz Morais:** Novo status de colet. É. para criar uma nova,

**Gustavo Akira Uekita:** versão.

**Luiz Morais:** né? Pode ser mais

**Gustavo Akira Uekita:** Uhum. É, pra primeira versão, já que a gente tá com um prazo mais curto,

  
  

### 00:16:47

  

**Luiz Morais:** prático.

**Gustavo Akira Uekita:** a gente pode ver se a gente só rejeita, né, ou vai para antiga. Mas aí é uma questão muito do negócio, né?

**Luiz Morais:** É isso. Negócio. É isso, pessoal. Então, as tesques, né, seriam essas ciclos aqui, sem muito detalhe. baixo nível. É, o SP tá muito enxuto mesmo, eh, paraa gente poder começar logo. E aí a gente paralelizando aqui, se até que nível a curva vai entrar no Insurce aqui, mas eu planejei exatamente uma forma que a gente pudesse paralelizar mais

**Mateus Alcova:** Legal,

**Luiz Morais:** eh deixar alguns detalhes de implementação,

**Mateus Alcova:** Luiz.

**Luiz Morais:** alguns detalhes que poderiam até ser relevantes agora, mas me parece que não vai ser impeditivo a gente deixar pro momento da implementação. E dessa forma a gente consegue um início de implementação mais rápido. É, e com a ajuda do das IAS aí, esses detalhes de implementação vai ficando. Então, depois o te vai ser mais produtivo, vai ajudar a gente a atender esse prazo. Fora isso que falamos, só tem eh validação esteja, validação em produção e documentação.

  
  

### 00:18:02

  

**Luiz Morais:** essa da documentação, principalmente a gente pode postergar, mas no geral

**Mateus Alcova:** Boa.

**Gustavo Akira Uekita:** Eu só ia,

**Mateus Alcova:** Você vai falar alguma

**Gustavo Akira Uekita:** eu só ia falar que eh para mim tá faltando uma tarefa de observabilidade pra

**Mateus Alcova:** coisa?

**Gustavo Akira Uekita:** gente poder pelo menos ter a ter algumas noções do que tá acontecendo.

**Luiz Morais:** О.

**Gustavo Akira Uekita:** Sei que é uma parte principalmente de, eu não sei como tá funcionando a pribilidade lá na parte de decisões assistidas, mas seria bom a gente ter essa visibilidade pelo menos em dashboard pra gente ver como tá indo o

**Luiz Morais:** H

**Gustavo Akira Uekita:** fluxo, né?

**Mateus Alcova:** N boa. Talvez em cada tarefa ali, quem for pegar, você tentar isso, né?

**Gustavo Akira Uekita:** Isso.

**Mateus Alcova:** Beleza. E aí, eh, a gente tem um épico no gira sobre isso aí, Luiz? Tem, né?

**Luiz Morais:** o Gu me mandouqu eu tava fazendo isso.

**Mateus Alcova:** Eh,

**Luiz Morais:** Eu já vou criar as tes dentro desse app e eu compartilho no no canal lá do Prodtech, viu? Trust

**Mateus Alcova:** não. Beleza, fechado. Então, e aí uma dúvida, pessoal,

  
  

### 00:19:03

  

**Luiz Morais:** Prodtecch.

**Mateus Alcova:** eh o prazo dia 6 é para pros três backoffs que tem ali dentro no Figma ou é somente pro comprovante de residência para todos, né?

**Gustavo Akira Uekita:** É

**Erika Miwa Takahama:** é o de perdão,

**Luiz Morais:** Eu entendi que seria todos.

**Gustavo Akira Uekita:** Да.

**Erika Miwa Takahama:** eh, é o de residência e o de renda, tá? Eh,

**Mateus Alcova:** É o residência de renda.

**Erika Miwa Takahama:** são os mais prioritários.

**Mateus Alcova:** Os mais prioritários,

**Erika Miwa Takahama:** Eh,

**Mateus Alcova:** né,

**Erika Miwa Takahama:** o de o de biometria,

**Mateus Alcova:** Erica?

**Erika Miwa Takahama:** identidade, tem que falar com o Gui, tá? Mas eu acho que ele não tá considerando nessa nessa data.

**Luiz Morais:** Isso.

**Mateus Alcova:** Obrigado, Érica, pelo overview. Não, beleza. Eu acho que destravando, acho que a gente fazendo um em conjunto destravo o outro e aí eu posso agilizar.

**Gustavo Akira Uekita:** B

**Mateus Alcova:** Acho que serve da mesma forma todo esse esse refim que você fez, Lis, o descover aí acho que serve para lá também e a gente cria a casca lá também, sabe?

  
  

### 00:19:55

  

**Mateus Alcova:** É mais entender os back ends ali, como vão se conversar, né, cara? Acho que essa maior dúvida como tá sendo. Eh,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** É que renda não vai ter muita diferença, principalmente porque é o mesmo evento. Só vai ter,

**Mateus Alcova:** Aham.

**Gustavo Akira Uekita:** eu acho que a diferença do nome do step e a TEB,

**Luiz Morais:** É a TEB. É a TEB.

**Gustavo Akira Uekita:** step e

**Luiz Morais:** Detalhezinho do da integração quando aprovar provar.

**Mateus Alcova:** É o o que eu ainda tô martelando na cabeça é tipo aquilo ali é o comprovante

**Gustavo Akira Uekita:** isso.

**Mateus Alcova:** vai lá no Figma, por favor, Luiz. o comprovante de residência ali. Eh,

**Gustavo Akira Uekita:** Mhm.

**Mateus Alcova:** então é como se nessa nesse componente de listagem dos docs, eh, qual é a plataforma que eu vou requisitar para listar isso aí? Tipo, é é o backend de trush. É o backend de trusth, é o end point ali de vocês, certo?

**Gustavo Akira Uekita:** É, você vai eh se não tiver já o as informações na LAP

**Luiz Morais:** na tesque, isso a gente tem que ver a tesque.

  
  

### 00:21:00

  

**Luiz Morais:** A gente precisa tomar esses detalhes, eu não coloquei aqui no slide,

**Mateus Alcova:** Ah,

**Luiz Morais:** mas é ideal a gente ver o fluxo de vistoria,

**Mateus Alcova:** tá.

**Luiz Morais:** a forma que ele tá criando a tesque e quais informações ele tá colocando na tesque e se ele já coloca coisa desse tipo aqui e dessa parte de consulta técnica que é interessante a gente seguir o mesmo padrão aqui,

**Gustavo Akira Uekita:** Mas caso não tenha,

**Luiz Morais:** especialmente nessa parte.

**Gustavo Akira Uekita:** mas caso não tenha, tá pessoal, você é o ideal é consultar trust para pegar os docids a partir do externo e e vocês pegando os aí vocês pegam os os doc IDs e consulta em em

**Mateus Alcova:** Ah,

**Gustavo Akira Uekita:** document.

**Mateus Alcova:** beleza. Alguém tem um miro lá que o que o Gus tinha compartilhado? Eu não salvei, cara. Então é um recurso de de tesques lá.

**Luiz Morais:** Tem não escuta.

**Mateus Alcova:** Deixa eu abrir o a

**Luiz Morais:** Tem o que mesmo você falou? Não escutei.

**Mateus Alcova:** o Miro.

**Luiz Morais:** Alguém tem o X?

**Mateus Alcova:** O Miro, o Miro do que o Gustavo tinha

**Luiz Morais:** Eu anotei algum

**Erika Miwa Takahama:** Eu acho que eu tenho é o de user and

  
  

### 00:22:01

  

**Mateus Alcova:** Gustavo

**Luiz Morais:** dato.

**Erika Miwa Takahama:** assets, né?

**Luiz Morais:** Uhum.

**Mateus Alcova:** não, eu acho que é o que o Gu, o Gustavo fez lá mesmo, o Bertolino lá, sabe?

**Erika Miwa Takahama:** Não é o de vistoria que ele mostrou um fluxo.

**Mateus Alcova:** E isso, isso mesmo, Erica,

**Erika Miwa Takahama:** Deixa eu ver.

**Mateus Alcova:** seria isso mesmo.

**Erika Miwa Takahama:** Eu acho que

**Luiz Morais:** Que é

**Mateus Alcova:** Ah, é user. Ah, é, eu tô put,

**Erika Miwa Takahama:** é

**Mateus Alcova:** os nomes são muito ruim,

**Luiz Morais:** isso?

**Mateus Alcova:** cara. Mas beleza. Tô me acostumando ainda com as separações, velho.

**Erika Miwa Takahama:** só não tô conseguindo entrar nele também.

**Luiz Morais:** Esse aqui só aqui eu tô eu tô sem acesso também. Vou passar aqui no chat para

**Mateus Alcova:** Deixa eu ver aqui. No low application você falou de tesques, né? Deve ter algum recurso aqui na na no queas dev de tesques.

**Luiz Morais:** vocês.

**Mateus Alcova:** Então é isso, será? Deixa eu

**Gustavo Akira Uekita:** Bem pro lá.

  
  

### 00:22:46

  

**Mateus Alcova:** ver.

**Gustavo Akira Uekita:** de adicionar tesqu. Eu acho que não seria um putin. Nossa.

**Mateus Alcova:** Eu acho que não é tesque, é análises,

**Gustavo Akira Uekita:** Ah,

**Mateus Alcova:** ó.

**Gustavo Akira Uekita:** verdade que tinha um negócio de análises mesmo,

**Luiz Morais:** Tem aqui,

**Gustavo Akira Uekita:** que era análises,

**Mateus Alcova:** Ah,

**Luiz Morais:** ó.

**Mateus Alcova:** então é

**Luiz Morais:** Tem aqui, ó.

**Gustavo Akira Uekita:** análises,

**Luiz Morais:** Cada teseca é um análisis

**Mateus Alcova:** isso.

**Luiz Morais:** análise.

**Gustavo Akira Uekita:** análises, análises.

**Luiz Morais:** Eu não entendi muito porque repete,

**Gustavo Akira Uekita:** É um trava língua. É um trava língua. Anális

**Mateus Alcova:** Alguém sabe a senha do Deixa eu perguntar para ele. Eu que eu não

**Thiago Lobo Da Silva:** era que disse tem que logar para entrar no

**Mateus Alcova:** sei.

**Gustavo Akira Uekita:** anális

**Erika Miwa Takahama:** Vocês estão logados?

**Thiago Lobo Da Silva:** board.

**Erika Miwa Takahama:** O meu entra sozinho quando eu

**Mateus Alcova:** Pior, pior que eu tô logado.

  
  

### 00:23:27

  

**Mateus Alcova:** Como é?

**Erika Miwa Takahama:** clico.

**Mateus Alcova:** Uso o Chrome do trabalho. Às vezes era para vir direto já com o meu e-mail, mas não sei o que tá acontecendo,

**Erika Miwa Takahama:** Eh, senão eu esqueci qual que era a

**Luiz Morais:** que estava logado, mas não estou.

**Mateus Alcova:** não.

**Luiz Morais:** entrar.

**Erika Miwa Takahama:** senha.

**Luiz Morais:** Ah, então é isso.

**Gustavo Akira Uekita:** Ah, eu consegui.

**Mateus Alcova:** Boa. É, e aí é, se a gente for nessa questão de análise mesmo, ô Luiz, é que tesque ali vai criar essa análise?

**Gustavo Akira Uekita:** Só

**Mateus Alcova:** Assim que ter a step backoffice, é isso, né? Além de ter até a o step backofice, você vai também criar o recurso em análise ali, certo?

**Luiz Morais:** Essa parte eu confesso que eu deixei pra gente ver como tá no de

**Mateus Alcova:** na na hora,

**Luiz Morais:** vistoria,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** como tá no de vistoria pra gente seguir tudo que é tipo assim,

**Mateus Alcova:** tá?

**Luiz Morais:** óbvio que

**Gustavo Akira Uekita:** mas eu acho que eu mas eu acho que vai ser no na Tesque dois

**Luiz Morais:** o

  
  

### 00:24:30

  

**Gustavo Akira Uekita:** mesmo, que era aquele tesque de cri de ouvir o evento. Então, tecnicamente encaixaria ali

**Luiz Morais:** Ah, não,

**Mateus Alcova:** Tá,

**Luiz Morais:** eu acho que eu não entendi a pergunta direito do Akira.

**Mateus Alcova:** entendi.

**Gustavo Akira Uekita:** Bravo\!

**Luiz Morais:** Essa tesque você fala é criar a análise. Então é aqui mesmo. Olha a tesque

**Mateus Alcova:** Ah,

**Luiz Morais:** dois.

**Mateus Alcova:** criar. É isso mesmo. É ele que vai criar a análise lá na na L application.

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Eu consegui acessar,

**Mateus Alcova:** Entendi.

**Luiz Morais:** eu saí do link, eh, fiz, cliquei entrar e depois voltei pro

**Erika Miwa Takahama:** É, eu perguntei pro Lucas,

**Luiz Morais:** link.

**Erika Miwa Takahama:** ele falou que acho que a senha é creditas com com maiúsculo.

**Mateus Alcova:** É, eu tentei aqui também,

**Erika Miwa Takahama:** M.

**Mateus Alcova:** mas eu vou entrar com o Google de novo. Deixa eu ver se vai dar. Bom, fiz a mesma coisa que o Luiz.

**Thiago Lobo Da Silva:** É aqui entrou direto também.

**Gustavo Akira Uekita:** ึ

  
  

### 00:25:14

  

**Mateus Alcova:** Vamos ver. Entrou aí, Thaco.

**Thiago Lobo Da Silva:** Uhum.

**Mateus Alcova:** Boa.

**Luiz Morais:** Agora acho que ele deu algum zoom lá que quando eu entro aqui tá

**Mateus Alcova:** Aí, deu bom, deu bom. Aqui também.

**Thiago Lobo Da Silva:** Boa

**Mateus Alcova:** Eh, deixa eu ver onde tá o que o Gu fez lá.

**Erika Miwa Takahama:** Ele tá para baixo.

**Mateus Alcova:** Lá para

**Luiz Morais:** vistoria aqui.

**Erika Miwa Takahama:** É,

**Mateus Alcova:** baixo.

**Luiz Morais:** Experiência de

**Erika Miwa Takahama:** tem um fluxozão embaixo.

**Luiz Morais:** vistoria.

**Erika Miwa Takahama:** Não é mais para baixo, Luiz.

**Mateus Alcova:** Aqui é do lado direito. Decisão assistida. Entendi.

**Gustavo Akira Uekita:** Nossa,

**Thiago Lobo Da Silva:** Rapaz,

**Mateus Alcova:** É, isso aqui ficou bem da hora,

**Gustavo Akira Uekita:** rapaz.

**Mateus Alcova:** cara, para não sair implementando, sabe? Para ter uma noção, né? Ficou bem legal, cara.

**Thiago Lobo Da Silva:** Será que será que eu miro?

**Gustavo Akira Uekita:** Sim.

**Thiago Lobo Da Silva:** Será que o Miro tem

**Luiz Morais:** bastante.

  
  

### 00:26:05

  

**Luiz Morais:** É isso.

**Thiago Lobo Da Silva:** MCP?

**Mateus Alcova:** É uma

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Pessoa igual a

**Gustavo Akira Uekita:** ela então,

**Luiz Morais:** mim.

**Gustavo Akira Uekita:** eh, mas tem que funcionar, né? Porque, nossa senhora,

**Mateus Alcova:** voz.

**Gustavo Akira Uekita:** eu tentei usar do Figma só, só tristeza.

**Thiago Lobo Da Silva:** Ah, sem um dev mode fica difícil mesmo.

**Gustavo Akira Uekita:** Bom dia. Bom

**Mateus Alcova:** Mas é isso mesmo, ó.

**Gustavo Akira Uekita:** dia.

**Mateus Alcova:** criar lá na lap vai ter

**Gustavo Akira Uekita:** Humum.

**Mateus Alcova:** esses steps análises backofice

**Gustavo Akira Uekita:** Eh, banco de dados. Evento cáfica de investoria performance.

**Mateus Alcova:** legal. É automático, ó. Assim que você cria o step, o nome do step que ele tá com análises backofs no final, ele já lista naquela tela anterior, desculpa, na na tela de listagem de atividades,

**Gustavo Akira Uekita:** M.

**Mateus Alcova:** né? Eh, beleza.

**Luiz Morais:** Pronto.

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** Eu acho que dá pra gente começar com esse spike, não dá?

  
  

### 00:27:16

  

**Luiz Morais:** Vocês acham que a gente precisa refinar mais alguma

**Mateus Alcova:** Eu acho que dá.

**Luiz Morais:** coisa?

**Mateus Alcova:** Só só me preocupa os motivos ali, tá? se vai mudar muito pro pro contexto nosso aqui, eh, ou não, mas eu acho que é genérico também, mas a gente pode ir vendo conforme a gente for fluindo ali também. visto o prazo, tá galera?

**Erika Miwa Takahama:** Como assim, Mateus?

**Mateus Alcova:** Os motivos de Acho que é padrão então, né, Erica, de aprovar e

**Erika Miwa Takahama:** Eh, não,

**Mateus Alcova:** reprovar.

**Erika Miwa Takahama:** para cada tarefa ele tem um ele tem um,

**Luiz Morais:** Ele disse que tá mocado.

**Erika Miwa Takahama:** tem um É,

**Luiz Morais:** É diferente. Diferente.

**Erika Miwa Takahama:** mas ele tá Pode

**Luiz Morais:** Mas eu tenho o print aqui do ponto. Eu tenho um print do ponto.

**Erika Miwa Takahama:** falar.

**Luiz Morais:** que tá mocada. A gente basicamente vai pegar o ponto que tá vindo isso daí,

**Thiago Lobo Da Silva:** Okay.

**Luiz Morais:** adicionar os nossos e depois ele ficou de refatorar. Quando ele refatorar, ele já pega com nosso.

**Erika Miwa Takahama:** É porque o Renato tá fazendo essa parte.

  
  

### 00:28:03

  

**Luiz Morais:** A gente pode se basear também no de Isso é mais uma coisa que a gente pode se basear no de

**Gustavo Akira Uekita:** Угу.

**Luiz Morais:** pistoria.

**Mateus Alcova:** Ah, entendi. Então, a ideia é que o Gu lá já faça alguma coisa reaproveitável

**Luiz Morais:** Eu acho que tem

**Mateus Alcova:** pra gente. É isso.

**Luiz Morais:** um um objeto lá, pelo que eu entendi, tem um objeto, a gente vai adicionar mais campos nesse objeto e vai funcionar pra gente. E ele ficou de refatorar para outro padrão,

**Mateus Alcova:** Uhum.

**Luiz Morais:** mas não vai interferir no que a gente vai fazer. levatorar vai ficar transparente para

**Mateus Alcova:** Beleza. E aí, ô ô Érica, eh no nosso contexto aqui,

**Luiz Morais:** mandar

**Mateus Alcova:** o aprovar e reprovar muda algo ou tá exatamente igual ao que é de vistoria aqui, por exemplo?

**Erika Miwa Takahama:** O reprovar tem os motivos. Eh, calma, que que qual que é o componente mesmo? Residência e renda. Tem os motivos diferentes. Ou aprovar. Eh, putz, eh,

**Mateus Alcova:** Tá.

  
  

### 00:28:58

  

**Erika Miwa Takahama:** não sei se o Gu falou com vocês, tá? Mas a talvez o aprovar só um campo a mais nesse modal que é o de renda confirmada que a gente viu que o pessoal precisa, mas isso a gente só tá validando com o pessoal lá de crédito se precisa mesmo. Eh, e aí talvez isso seja diferente,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** mas o de reprovar os motivos são diferentes de vitoria.

**Mateus Alcova:** Tá. Tá. Eh, o que tá pendente é o de renda, né?

**Erika Miwa Takahama:** É o de renda,

**Mateus Alcova:** Daí a tal residência pelo menos dá para E Tá.

**Erika Miwa Takahama:** o residência, tá? Dá.

**Mateus Alcova:** Não.

**Erika Miwa Takahama:** E é igualzinho, tá?

**Mateus Alcova:** Beleza.

**Erika Miwa Takahama:** O aprovar é a mesma coisa do de vistoria. O reprovar vai ter motivos diferentes.

**Mateus Alcova:** Tá bom. Beleza.

**Luiz Morais:** Mas aí a gente vai fazer meio que a forma que a gente fizer depois que

**Mateus Alcova:** Eh,

**Luiz Morais:** alterar é meio que um parâmetro aí o, né? A gente não vai deixar chumbado, então vai ser meio que um parâmetro.

  
  

### 00:29:57

  

**Luiz Morais:** Se se alterar a gente faz a adaptação sem muito

**Mateus Alcova:** sim.

**Luiz Morais:** custo.

**Mateus Alcova:** É mais para entender como tudo foi feito mesmo.

**Luiz Morais:** Uhum.

**Mateus Alcova:** L boa. Eh, eh.

**Luiz Morais:** Esse campo motivo aqui não tá aparecendo no nosso protótipo ainda que vocês vão colocar, né?

**Erika Miwa Takahama:** Esse é o de residência ou de

**Luiz Morais:** Entendi. Esse aqui é o de vistoria.

**Erika Miwa Takahama:** renda?

**Luiz Morais:** O nosso não tem esse campo com motivo ainda,

**Erika Miwa Takahama:** Ah, deixa eu ver.

**Luiz Morais:** só tem os outros.

**Erika Miwa Takahama:** Residência.

**Luiz Morais:** Ah, então desculpa, acho que já apareceu aqui.

**Erika Miwa Takahama:** Ah, não, tem sim.

**Luiz Morais:** Aqui, errei. Pronto,

**Erika Miwa Takahama:** Eh,

**Luiz Morais:** tá aqui.

**Erika Miwa Takahama:** tem sim. É, eu acho que talvez eu,

**Luiz Morais:** Verdade.

**Erika Miwa Takahama:** não sei se vocês viram uma versão que antes de eu fazer, mas já tá aí sim.

**Luiz Morais:** Não, perdão. Eu que tava vendo no fluxo de aprovar.

**Erika Miwa Takahama:** Ah, tá boa.

**Luiz Morais:** Isso fica na verdade de reprovar.

  
  

### 00:30:55

  

**Luiz Morais:** Pronto. Tá ótimo. Aí o I toda já tem basicamente a gente criar esses atributos aí do fluxo. Não sei se vocês acharam que tem muita coisa que dar depois, mas que chuta.

**Mateus Alcova:** Ah, eu tenho uma dúvida importante, pessoal. Eh, você consegue dar um zoom ali, Luiz, na tab de comprovante de residência mesmo, o componente sendo renderizado. E aí tem um alerta ali. Eh, vai, eh, vai pro lado esquerdo, por favor. Vai mais, vai mais. Bem no início do do fluxo. Eh, ô Érica, parece aquele toip ali, né? Eu esqueci o nome desse componente de atenção ali.

**Erika Miwa Takahama:** É o alert.

**Mateus Alcova:** O alert é um alert. Boa. E aí ele fala, né? Verifica o compromiso de residência, o endereço informado. A ideia é que ele suma ou é que ele mantenha aí em tela?

**Erika Miwa Takahama:** Depois de eh fazer a análise só isso.

**Mateus Alcova:** Tá,

**Luiz Morais:** Só enquanto tá pendente,

**Mateus Alcova:** então tá.

**Luiz Morais:** né?

**Erika Miwa Takahama:** S.

  
  

### 00:31:58

  

**Mateus Alcova:** Então, o alerta em tela só aparece quando tá pendente. Eh, e

**Erika Miwa Takahama:** falando mudo. Eh, se vocês quiserem ver a telinha,

**Mateus Alcova:** aí?

**Erika Miwa Takahama:** ele tá eh depois de você faz o fluxo de aprovar aí do lado. Isso. Ah, eu tô aí setinha aqui.

**Mateus Alcova:** Ah, legal.

**Erika Miwa Takahama:** Ele só depois.

**Luiz Morais:** Оa.

**Erika Miwa Takahama:** Yeah.

**Luiz Morais:** Ob.

**Mateus Alcova:** Ele aprovou e some. Beleza. E aí uma dúvida, eh, de acordo com o alerta ali, eh, como que o consultor vai validar? É uma tab de resumo da proposta ali que vai ter o aquela tab resumo de proposta que vai ter o endereço dele?

**Erika Miwa Takahama:** Isso. Tá lá.

**Mateus Alcova:** E isso tá com tá esse resumo da proposta, ele já existe, Luiz? Eh,

**Erika Miwa Takahama:** Já existe.

**Mateus Alcova:** hoje já já existe, Érica,

**Erika Miwa Takahama:** Já se puxou.

**Mateus Alcova:** boa. Ah, top demais. Beleza.

  
  

### 00:32:50

  

**Mateus Alcova:** Mas aí tem as informações pessoais ali, né? Acho que tem,

**Erika Miwa Takahama:** Tem tem todas as informa de condições.

**Mateus Alcova:** né?

**Luiz Morais:** Aqui é o resumo da proposta aqui,

**Erika Miwa Takahama:** person. É.

**Mateus Alcova:** Hum,

**Luiz Morais:** ó.

**Mateus Alcova:** legal, legal.

**Luiz Morais:** Agora foi bom você ter falado e eu não verifiquei se aqui tem.

**Mateus Alcova:** Beleza.

**Luiz Morais:** Aqui já tem sobre o endereço, né? Mas será que tem que ficar algum cheque aqui verificado alguma coisa, ou não?

**Erika Miwa Takahama:** Por enquanto a gente não vai deixar nada,

**Luiz Morais:** Não precisa.

**Erika Miwa Takahama:** tá? Então,

**Luiz Morais:** Por enquanto a MVP.

**Erika Miwa Takahama:** a gente vai deixar é exato.

**Luiz Morais:** Beleza.

**Mateus Alcova:** Né?

**Luiz Morais:** Nossa.

**Mateus Alcova:** O que daria para fazer depois é tipo eh, eh, alguma coisa de ir até o endereço, Érica, aí a gente faz um link, tipo, carregando até o o como chama?

**Erika Miwa Takahama:** A

**Mateus Alcova:** Não, desculpa, não é person,

**Erika Miwa Takahama:** person.

**Mateus Alcova:** eh, caramba, esqueci o nome do componente que fecha e abre o summer ali,

  
  

### 00:33:43

  

**Thiago Lobo Da Silva:** Так.

**Mateus Alcova:** o esqueci,

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** velho.

**Erika Miwa Takahama:** o drop down.

**Mateus Alcova:** É de tipo clicar, ir até lá. Você viu que o Luiz teve que dar um scroll bem grande ali para ir até o endereço,

**Erika Miwa Takahama:** Ah, tá boa.

**Mateus Alcova:** né?

**Erika Miwa Takahama:** Entendi.

**Mateus Alcova:** A gente pode linkar até lá,

**Erika Miwa Takahama:** Agora boa.

**Mateus Alcova:** sabe? Depois como V2,

**Erika Miwa Takahama:** Então,

**Luiz Morais:** Hum.

**Mateus Alcova:** V3.

**Luiz Morais:** Legal.

**Mateus Alcova:** É da hora.

**Erika Miwa Takahama:** bom.

**Mateus Alcova:** Aí, tipo, no nosso card, ele clica, vai aí, desce até o endereço,

**Erika Miwa Takahama:** Uhum. uma boa sugestão.

**Mateus Alcova:** né?

**Luiz Morais:** Tem até um um acordeãozinho aqui, ó. Você passa fazer um link para

**Mateus Alcova:** É Acordeon. Isso. Esqueci o nome do componente,

**Luiz Morais:** cá.

**Mateus Alcova:** velho. É.

**Luiz Morais:** Esse histórico já tem já, não precisa a gente fazer nada.

  
  

### 00:34:29

  

**Luiz Morais:** Só criar essa tab documentos. Resume a história que já tem. Não percebi, Érica, você tinha que fazer alguma coisa sobre essa questão de notas, anexos.

**Erika Miwa Takahama:** Não precisa isso aí também.

**Luiz Morais:** Por enquanto não,

**Erika Miwa Takahama:** CJ Tu já

**Luiz Morais:** né?

**Erika Miwa Takahama:** fez.

**Luiz Morais:** Já tá aqui. Verdade,

**Mateus Alcova:** Beleza,

**Luiz Morais:** ó.

**Mateus Alcova:** Luiz. Aí, cara, é mais criar tarefa lá no épico. Eu já vou atacando aquela de criar o Tudo bem se eu ficar no front end ali criando esses componentes.

**Luiz Morais:** à vontade. Tudo bem? Eu vou já criar o as tescas aqui dentro do web.

**Mateus Alcova:** Beleza,

**Luiz Morais:** Passo já já.

**Mateus Alcova:** top.

**Luiz Morais:** Aí no caso,

**Mateus Alcova:** Acho que ficou claro ali o que precisa ser feito. E o MOK também pra

**Luiz Morais:** no caso essa aqui é de back. Essa daqui é de back, eu vou pegar a de front.

**Mateus Alcova:** gente

**Luiz Morais:** Essa daqui da tesp ela não seria tão front. Aí quais seriam que vai puxar três,

  
  

### 00:35:34

  

**Mateus Alcova:** se eu pegaria já tesque ali.

**Gustavo Akira Uekita:** Так.

**Luiz Morais:** né? Boa.

**Mateus Alcova:** Isso.

**Luiz Morais:** Massa.

**Mateus Alcova:** A a um e dois é o depende do do step lá,

**Luiz Morais:** Massa.

**Mateus Alcova:** né?

**Luiz Morais:** Uhum.

**Mateus Alcova:** Mas Aham.

**Luiz Morais:** Massa, massa. Essa daqui eu vou tentar ver se eu hoje já zero essa e já puxo essa. Se até a próxima dele, se o Claudinho for bem, quem sabe eu não consigo. E amanhã a gente já a gente já tá em andamento até essa terceira aqui, né?

**Mateus Alcova:** fechado.

**Luiz Morais:** Boa.

**Mateus Alcova:** Cara, eu acho que é isso. Eh, deixa eu ver se tenho mais dúvidas.

**Luiz Morais:** Aí depois a gente pega, cada um pega uma dessas aqui e eu acho que fica bem. Acho que pode surgir alguma dúvida na hora que nós tivermos esses detalhes que ficaram paraa hora da implementação. Eh, ficar algum gap, a gente falar com Bertoline, né, Bertoline? Mas eu acredito que não, cara. Pelo que eu vi aqui, é muita coisa que a gente vai fazer parecido com o de vistoria.

  
  

### 00:36:49

  

**Mateus Alcova:** É,

**Luiz Morais:** Então aqui tem

**Mateus Alcova:** é, eu pode falei,

**Luiz Morais:** muito isso.

**Mateus Alcova:** desculpe, te

**Luiz Morais:** Tem muito do que a gente precisa aqui.

**Mateus Alcova:** curtei.

**Luiz Morais:** Já tem a grande referência aqui. Fica fácil para nós. Bem fácil.

**Mateus Alcova:** Boa. É mais o como resgatar o link do doc mesmo. A gente vai ter que com em algum recurso dentro da análises

**Luiz Morais:** É,

**Mateus Alcova:** aqui, a gente vai ter que ter algum campo. Acho que o Gu já fez isso muito bem,

**Luiz Morais:** é, o Gustavo sabe,

**Mateus Alcova:** ele já sabe de uma ideia.

**Luiz Morais:** tem mais contexto dessa parte. Quem for fazer isso, acho que é bom pegar quais são os arquivos que tá fazendo isso com

**Mateus Alcova:** É tipo muito doido. Aparentemente talvez eh eu não tô conseguindo encontrar uma forma de que está trusth,

**Luiz Morais:** ele.

**Mateus Alcova:** por exemplo. Parece que tá tudo na já tudo plataformizado, como se fosse, né? Né go? Tipo, beleza. M.

**Luiz Morais:** Quando for documentar essa parte aqui que tá muito abstrata.

  
  

### 00:37:55

  

**Luiz Morais:** Eu vou eh deixar mais melhorzinho aqui, mas por enquanto eu vou passar para cim, pessoal. Vou deixar nem vou criar um spike bem bonito, documentado. Vou só anexar isso daqui, jogar as tescas e começar a implementar. Beleza?

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** Passou instante aqui do time box. Vocês acham que ainda teriam algum ponto?

**Gustavo Akira Uekita:** Eu acho que não. Acho que é mais a questão de ir implementando e e tirando as dúvidas de implementação durante as

**Mateus Alcova:** Ч.

**Gustavo Akira Uekita:** tarefas. Eh, e também tem algumas coisas que ainda tem que combinar com se combinar de step, orquestração, etc. Então acho que é mais fácil ir fazendo e depois vendo essas esses

**Luiz Morais:** É, cara.

**Gustavo Akira Uekita:** pormenores pelo v

**Luiz Morais:** É, cara. pode, desculpa, não, vocês podem até ter achado o spike bem cru, cara,

**Gustavo Akira Uekita:** falar

**Luiz Morais:** mas pelo que eu vi aqui, se eu tentasse eh refinar um pouco mais ele, pré-refinar, a gente ia amarrar demais o início da implementação. Tinha coisas que não dá para a gente levantar agora.

  
  

### 00:39:07

  

**Luiz Morais:** É melhor ir tocando paralelo.

**Gustavo Akira Uekita:** é mais fácil julgar que a gente tem que fazer de um jeito que a incerteza seja mitigada do que não fazer nada e tentando corrigir tudo, né? Então eu acho bem justo que o Spike esteja desse jeito e para mim ainda foi um spike muito bom no geral porque pelas informações que faltavam ainda foi bem escrito. Então para mim tá OK. Não tem a de muito cru, não. É o que dá para fazer. E vamos que vamos.

**Mateus Alcova:** Eh É, tá ótimo, Luiz. Que isso, cara?

**Gustavo Akira Uekita:** Que isso?

**Luiz Morais:** ideal pro

**Gustavo Akira Uekita:** Não tem

**Mateus Alcova:** É legal que aí sabe o que é bacana que agora, cara, você pode usar,

**Gustavo Akira Uekita:** metade.

**Mateus Alcova:** acho que você já tem o MCP do Gira aí e tal e você já tem um escopo das tesques ali,

**Luiz Morais:** momento.

**Mateus Alcova:** né? Então, eh, não sei se foi criado alguma DR também. Acho que sim, né? E já dá para subir isso já, sabe?

**Gustavo Akira Uekita:** Uhum. Sim.

**Luiz Morais:** Tá mal passado até por um momento. Tem momento que é bom, né? Daqui a pouco ficar o ponto.

**Gustavo Akira Uekita:** Ah, eu não sei vocês,

**Luiz Morais:** Então, acho que fechou,

**Gustavo Akira Uekita:** mas eu gosto de mal passado

**Luiz Morais:** né, pessoal? É, para algumas coisas melhor.

**Gustavo Akira Uekita:** aquela

**Luiz Morais:** Eu acho que tá bom, né, pessoal? A gente vai ter outro spike hoje para ver se a gente faz alguma coisa. O prazo tá curto, né? Qualquer coisa a gente vai conversando a cinco,

**Gustavo Akira Uekita:** Ah, sim. Vamos, vamos conversando.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Tem ainda o spike, tem spike de cuponista de renda.

**Thiago Lobo Da Silva:** Beleza.

**Mateus Alcova:** Boa. Isso aí.

**Thiago Lobo Da Silva:** So

**Mateus Alcova:** Valeu então,

**Luiz Morais:** Valeu então pessoal.

**Mateus Alcova:** galera.

**Gustavo Akira Uekita:** Valeu, pessoal.

**Luiz Morais:** Até mais.

**Erika Miwa Takahama:** Tá bom,

**Gustavo Akira Uekita:** Até mais.

**Erika Miwa Takahama:** gente. Sup.

  
  

### A transcrição foi encerrada após 00:40:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
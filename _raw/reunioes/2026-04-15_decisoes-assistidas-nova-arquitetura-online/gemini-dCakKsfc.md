# ð Observações  

 abr. 15, 2026

## Decisões Assistidas - Nova Arquitetura (online)

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Suenne Baduy](mailto:suenne.baduy@bcredi.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Miguel Costa](mailto:miguel.costa@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br) [~~Guilherme Mello Santos~~](mailto:guilherme.santos@creditas.com) [~~Victor Hugo Moreira De Souza~~](mailto:victor.souza@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com)

Anexos [Decisões Assistidas - Nova Arquitetura (online)](https://calendar.google.com/calendar/event?eid=N3E0aDRlaHZxaDk1dDhqaXVuMmZ1MXV1Z3MgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?usp=drive_web&tab=t.yomwbxfipktz) 

  
  

### Resumo

O encontro detalhou o projeto "Decisão Assistiva" para otimizar tarefas de "gray zone" e centralizar visualizações, com foco na arquitetura da ferramenta e no fluxo pós-análise via orquestrador.  
  
**Arquitetura da Decisão Assistiva**  
A solução Decisão Assistiva centralizará tarefas de "gray zone" numa visualização em tabela para a formalização, focando em propostas que não aprovaram ou rejeitaram automaticamente. A coluna Responsável será usada para uma "microcarterização simplória", impedindo outros analistas de acessarem tarefas já atribuídas.  
  
**Detalhes da Visualização e Análise**  
A tela de detalhes da tarefa precisará de informações cruciais sobre o *lead*, como "pasta completa" e a hora de entrada na fila para priorização automática, abandonando a priorização empírica. O novo modelo de trabalho prevê tarefas pontuais, com o analista tendo acesso ao dossiê completo para identificar riscos e fraudes.  
  
**Priorização e Fluxo Pós-Análise**  
A priorização será por regras automatizadas, permitindo flexibilidade para o time de *sales planning* ajustar os critérios através de uma ferramenta de *low code*. O orquestrador decidirá o fluxo subsequente, e, com a integração do BSP Contracts, a emissão e pagamento do contrato ocorrerão automaticamente sem a necessidade de um analista de liberação.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Evoluir Proposta: Usar mapeamento de Felipe; evoluir detalhe de proposta; reapresentar para equipe.
  - \[Tatiana Nogueira\] Incluir Equipe: Incluir Paula e Víor em discussão; pensar modelo de capacidade; coletar insumos construção de meta.
  - \[O grupo\] Discutir Métricas: Trocar ideia com time de dados; verificar estrutura de dados; obter novas métricas para tarefas.

  
  

### Detalhes

  - **Proposta de Solução e Escopo Inicial**: A proposta é apresentar uma solução chamada "Decisão Assistiva", que deve ser aplicável para as áreas de automóveis, residências ("home") e outras BUs, buscando ser mais simples e efetiva do que as ferramentas atuais. Os participantes foram convidados a fornecer validações e apontar quaisquer elementos relevantes que possam estar ausentes no que será apresentado, concentrando-se em aspectos críticos para a operação.
  - **Estrutura da Ferramenta de Decisão Assistiva**: O sistema de Decisão Assistiva visa centralizar a visualização das tarefas que o time de formalização precisa realizar, especialmente em casos de "gray zone" que exigem análise manual. A visualização inicial é uma tabela que inclui informações da proposta, cliente, produto, data de criação, a tarefa em si, o status e o responsável ([00:01:54](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.yznptxx91t1j)).
  - **Discussão sobre Carterização e Responsabilidade**: Inicialmente, a primeira entrega não terá uma estrutura formal de carterização. A sugestão foi usar a coluna "Responsável" para que um TL designe o analista, embora se reconheça que isso pode não funcionar se houver metas para os analistas, o que exigiria um TL para distribuição ([00:03:00](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.d3tob2d0jzgx)). Uma alternativa simples é que, ao definir um responsável para uma tarefa, essa tarefa se torne inacessível para os demais, atuando como uma "microcarterização simplória" ([00:04:05](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.8mhoi2xq39c4)).
  - **Fluxo de Refluxo e Movimentação de Tarefas**: No início, como não haverá uma estrutura para o time comercial, qualquer refluxo ou problema será direcionado de volta para a esteira de "fallback" (atual), onde o processo recomeçará ([00:05:07](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.t5mhjs2xpymc)). A movimentação de itens será decidida por um orquestrador, que determinará a área de destino (se volta para o cliente ou para um consultor), em vez de ser uma movimentação direta pelo analista para um comercial ([00:06:19](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.q6287wrjkxhv)).
  - **Foco da Decisão Assistiva em "Gray Zone"**: O sistema destina-se a atividades relacionadas à "gray zone", que são propostas que não puderam ser aprovadas ou rejeitadas automaticamente ([00:06:19](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.q6287wrjkxhv)). As ações do analista serão objetivas (aprovar, rejeitar ou "pendenciar" para que o cliente resolva algo), e o orquestrador decidirá o fluxo subsequente ([00:07:20](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.2nfw1djc6xjj)).
  - **Visualização Detalhada da Tarefa**: Após a visualização da lista, ao clicar em uma tarefa, o usuário acessará uma tela de detalhes com todas as informações (atualmente um "grande buraco branco" que requer estudo) necessárias para a análise manual ([00:08:34](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.hvv1uo8f2yeq)). Essa tela incluirá um resumo e um rodapé com as ações principais necessárias, como aprovar, reaprovar ou "pendenciar", ou um botão de salvar alterações, dependendo da tarefa ([00:09:29](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.ufg2ymabauqd)).
  - **Preocupações com Informações Necessárias na Tela**: Foi levantado que a tela atual se assemelha à fila de formalização existente (no MDO), mas faltam informações cruciais ([00:07:20](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.2nfw1djc6xjj)). O time precisa de uma visualização clara do que é "pasta completa," "retrabalho" e "reemissão," além da data e hora exatas em que o \*lead\* entrou na fila para fins de priorização ([00:13:54](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.s46u85ni7dko)).
  - **Priorização e Metodologia de Trabalho**: A prioridade não deve ser "empírica" (decidida ao olhar a lista), mas sim por critérios claros e automatizados, como regras que priorizam "TopUP" ou refluxos ([00:17:51](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.gwkxfh1ns0fa)). A sugestão é permitir que o time de \*sales planning\* tenha flexibilidade para ajustar as regras de priorização, possivelmente através de uma ferramenta de \*low code\* ([00:18:45](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.8pjntwn3doif)). A nova dinâmica de trabalho será diferente da atual, onde um analista faz todas as tarefas de uma ficha; no novo modelo, as tarefas serão pontuais (exemplo: uma pessoa analisa apenas a renda) ([00:20:49](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.boixolwrgruc)).
  - **Discussão sobre o Histórico do Cliente e Risco**: Foi levantada a preocupação de quebrar a linha de raciocínio de um único analista ao dividir as tarefas, o que pode complicar a construção de um dossiê do cliente e a identificação de riscos ou fraudes ([00:24:37](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.viit7u1wr9no)). No entanto, foi esclarecido que o foco é em momentos pontuais de "gray zone" ([00:25:52](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.9ev7i168g4ro)). O analista terá acesso à ficha completa do cliente e às informações de tarefas executadas anteriormente, podendo consultar todos os detalhes para avaliação ([00:27:54](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.piaywt3nphz3)).
  - **Fluxo Pós-Tarefa e Integração com BSP Contracts**: A esteira completa agora estará dentro do BSP Contracts, automatizando a emissão e o pagamento do contrato, eliminando a necessidade de um analista de liberação ([00:30:01](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.1bt4g4a8l69r)). Após o analista concluir sua tarefa, o orquestrador verificará se todos os pré-requisitos foram atendidos e, em caso positivo, gerará o contrato automaticamente e o enviará ao cliente, iniciando o fluxo de pagamento e \*onboarding\* ([00:32:17](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.v8vogdjlrqxd)).
  - **Próximos Passos e Cronograma**: A equipe planeja detalhar o \*discovery\* com os times de formalização, utilizando o mapeamento existente de tarefas ([00:16:31](https://docs.google.com/document/d/14fKo7iUW4VyRL7xZ-TKkgKhm2OXEQbPpanxdCakKsfc/edit?ouid=108913238464406425154#heading=h.bc0dx76v2gzf)). A expectativa é que o portal de operações para o time de formalização esteja concluído até o final do Q2, com as primeiras entregas previstas para o final de maio . O trabalho na frente comercial está previsto para o Q3 .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=IokO_T4WP_VDcdv4YYwdDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 15 de abr. de 2026

## Decisões Assistidas - Nova Arquitetura (online) - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** para trazer algumas pessoas. Ai, obrigada quem tá gravando. Eh, mas eu achei importante a gente já trazer alguém de home também porque vai ser a mesma a mesma ferramenta ali futuramente, tá? Então é isso, Érica, você consegue compartilhar a tela?  
**Erika Miwa Takahama:** Vou compartilhar aqui só um segundo.  
**Tatiana Nogueira:** E tú quer falar alguma coisa? Porque daí essa frente é mais da squad dele, né? Yeah.  
**Tulio Coelho Lemos Freitas:** Não, acho que é isso. Assim, uma um ponto que é importante colocar antes da da entrar mais no detalhe é que o seguinte, eh o que a gente vai propor aqui é uma solução, eh, que não deve servir apenas para auto, como a Tati falou, mas para home e para outras BUUS também. E teoricamente é para ser mais simples, mais efetiva, etc. comparado ao que vocês têm hoje. Mas sendo bem sincero, eu não não sei muito bem o que vocês têm hoje. Então, a gente quer escutar de vocês, eh, principalmente fazendo um paralelo com o que a Érica vai mostrar aqui de, por exemplo, ficou faltando uma coisa que é realmente muito relevante e que a gente deveria colocar aqui, que a gente não colocou nesse momento.  
   
 

### 00:01:08

   
**Tulio Coelho Lemos Freitas:** Então, esses pontos são mais importantes do que, ah, seria legal ter um botãozinho aqui. Não, tipo assim, vamos pensar uma maneira mais fria, uma maneira mais direta. Eh, e se vocês conseguirem, né, validar e trazer esses pontos para nós, já vai ser de suma importância, tá  
**Tatiana Nogueira:** É, acho que traduzindo ali, né?  
**Tulio Coelho Lemos Freitas:** bom?  
**Tatiana Nogueira:** O que que eu preciso fazer para a operação acontecer, né? Ah, eu preciso olhar ali a foto do veículo. Eu preciso, né? Eh, acho que isso a gente vai ter dentro das tarefas.  
**Tulio Coelho Lemos Freitas:** É  
**Erika Miwa Takahama:** Boa.  
**Tulio Coelho Lemos Freitas:** isso.  
**Erika Miwa Takahama:** Mostrando aqui então um pouco desse, como que a gente tá se chamando mesmo agora? Decisão assistiva.  
**Tatiana Nogueira:** É o nome,  
**Tulio Coelho Lemos Freitas:** precisamos assistir.  
**Tatiana Nogueira:** é o nome da reunião. Fica colinha aí. Decisões assistida.  
**Erika Miwa Takahama:** Decisão assistiva. Eu acho que tá aberto, né, esse nome pra gente ver se é o melhor mesmo. Mas tudo bem.  
   
 

### 00:01:54

   
**Erika Miwa Takahama:** Eh, eh, acho que só uma observação antes que eu já mostrei para vocês antes que aquele do visualizador da LEP, né, vocês vão ver que a estrutura é bem parecida, mas são sistemas diferentes, tá gente? Eh, aqui nesse decisão assistiva, a gente vai ter uma visualização de todas as tarefas que são necessárias eh para que o time de formalização faça alguma atuação em cima, né? E nos casos que são principalmente de GRE zone ali, que vão precisar de alguma análise manual. Eh, então aqui a gente tem uma visualização de uma tabela com todas as tarefas, com informações a da proposta, cliente, produto, data de criação, a tarefa em si que vai eh ser necessária para ser realizada, o status e o responsável. Eh, acho que eu aqui o responsável tem uma questão que a gente tá discutindo ainda como vai ser feita. no primeiro momento talvez não tenha esse responsável aqui. A gente eh cada um vai pegando e fazendo mesmo sem identificação. Eh,  
**Tatiana Nogueira:** Nome é aí só um ponto aqui que daí talvez já deve estar passando pela cabeça de vocês. Ah, e a carterização, né? Como é que eu vou saber que essa tarefa é para mim ou é para quem?  
   
 

### 00:03:00

   
**Tatiana Nogueira:** Na primeira entrega a gente tá pensando em não ter ainda uma estrutura de carterização. E aí, qual que qual que é a minha ideia? que essa visualização aqui sirva para vocês eh conseguirem ter uma carterização, digamos assim. Então, por exemplo, talvez nessa coluna responsável, a gente colocaria um TL, por exemplo, para vir aqui e chumbar o nome do de qual vai ser o analista ali que vai atuar. Não sei se funcionaria para vocês, tá? Foi mais ou menos o que eu pensei. E aí, futuramente, daí pro comercial, com certeza acho que precisa ali de uma carteirização, né? Mas pensando mais no time de formalização, eu pensei seguindo nessa linha. E aí até uma dúvida que eu tenho, eu não sei se vocês têm informalização, tem meta também pro pros analistas, tem, né? Eu vi a Paula balançando a cabeça, tá bom? Eh, porque daí eu tinha pensado, deixa a lista solta aí e aí o analista vai puxando, mas se tem meta, acho que não vai funcionar. Teria que ter, acho que algum TL ali distribuindo, né? M.  
**Andre Da Silva Cardoso:** Eh, nesse caso, só para adicionar, uma coisa que a gente poderia fazer muito simples, é a partir do momento que você definisse o responsável para uma tarefa aí, ela já não seria mais interagível, né?  
   
 

### 00:04:05

   
**Andre Da Silva Cardoso:** Então, tipo, botou a Érica Tacarama, aí ninguém mais pode clicar no que a Érica já está assumindo. Então, é uma microcarterização simplória, sem lógica, né? Sem essa parte. É, porque é muito mais importante no futuro a gente pensar na carterização, porque como foi dito, tem metas e tudo mais, mas num primeiro momento para testes e definição, a gente pode fazer dessa forma. Eu acho que fica mais simples.  
**Felipe Lopes Cuore:** dúvida, eh, ele anda na esteira pelas três áreas, né? Eh, cada área vai ter a visualização do que tá na na sua e vai ter poder de direcionar e movimentar para, por exemplo, terminei a análise de formalização e eu preciso, eu fiz um refluxo porque deu algum problema. Então, eu preciso mandar pro time do pergaminho para eles resolverem e alinharem com o cliente. Eh, a gente vai conseguir movimentar e devolver para lá. Isso vai ser de forma automática. É a mesma coisa. Às vezes eles precisam mandar eh leads para crédito ali para crédito ou fazer uma correção de de taxa de molecária, etc.  
**Tatiana Nogueira:** tá?  
**Felipe Lopes Cuore:** Como que vai ser?  
   
 

### 00:05:07

   
**Tatiana Nogueira:** Vou vou reagir aqui, tá? Eh, como no primeiro momento a gente não vai criar essa estrutura pro time comercial, a gente vai ter um fluxo de fallutor para este atual. Então, qualquer refluxo que der, alguma coisa assim, vai voltar, eh, você vai direcionar pra esteira atual e ele vai recomeçar o processo. Isso porque a gente vai tá com percentual baixo. É, mas é uma coisa que eu vou ter que acompanhar, porque, por exemplo, se começou a entrar na esteira nova, 90% tá dando esse cenário que você deveria direcionar para um consultor, né, para alguma coisa para eh e aí eu teria que mandar pro fluxo de fall, aí já não fica interessante pra gente, porque daí a maioria vai tá entrando na esteira nova, mas vai tá voltando para atual, né? Mas a princípio te respondendo, não teria. Então esse cenário ele seria descartado e seria recriado ali de na esteira atual.  
**Aurelio Saraiva:** Eh, e eu acho que muda um pouquinho só o cenário aí, tá, Felip? Maneira de uso aí da do recurso, tá? Eh, assim, eu não vejo eu não vejo que você teria uma um item ali para movimentar para fulano tal fazer a atividade, né?  
   
 

### 00:06:19

   
**Aurelio Saraiva:** Por exemplo, você vai ter eh uma ação e você vai penciar ou você vai rejeitar aquela aquela ação ali, certo? Quem vai decidir para que área vai ser o orquestrador, né? Então é ele que vai decidir inclusive se ele volta pro cliente ou se ele volta para um para um consultor. Você não manda diretamente para um para um comercial resolver, né? Então tudo isso vai tá dentro do de um fluxo de orquestação,  
**Tatiana Nogueira:** É, aí até complementando,  
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** acho que Lauria falou do jeito até mais simples, né? Você poderia continuar o seu fluxo atual, então, ah, vou mandar pro consultor, não vai existir a feature, a gente aqui, o orquestrador vai tomar a decisão de descartar ele e jogar paraa esteira atual. M.  
**Aurelio Saraiva:** É porque penso que aqui a gente tá falando de eh atividades que são relacionadas à gray zone, né, como foi comentado aí, né? Então, por exemplo, eh, o cliente informou uma renda, né, e a gente rodou uma política via crio, né, ou via políticas ali, né, eh, tentou tomar uma decisão, não conseguiu, não conseguiu nem aprovar e não conseguiu nem rejeitar.  
   
 

### 00:07:20

   
**Aurelio Saraiva:** a gente ficou no meio do caminho por causa que, sei lá, alguma alguma diferença ali. Isso aí vai pro Magware Zone. Magware zone. Ou seja, eu preciso de alguém, né, que analise o comprovante que a pessoa mandou, analise os dados do cliente e diga se bate ou não bate, né, se vale ou não. Então, muito provavelmente a gente vai ter ali ações muito eh objetivas de de ações, né, aprovar, rejeitar, né, ou penciar para que o cliente resolva alguma coisa. Então aí eh vai muito nessa linha aí, né? E aí o orquestrador que vai decidir para o fluxo, né?  
**Dalton Concencio:** Eu queria saber se vocês vão explicar alguma coisa além dessa tela antes da gente voltar a questionar algumas coisas ou fazer perguntas, porque olhando para ela, ela me remete ao que a gente chama hoje no MDO da fila de formalização. E aí faltaria algumas informações do que a gente precisa hoje, eh, mesmo sendo essa questão da Grey Zone, né? É, é claro para nós de que se o analista precisa atuar é uma gray zone, mas a partir daí a gente precisa de outras coisas que envolvem a nossa visualização, a ação, como é que as pessoas fazem.  
   
 

### 00:08:34

   
**Dalton Concencio:** Então, só queria saber qual é o timing da explicação para saber em que momento que a gente  
**Erika Miwa Takahama:** Posso?  
**Dalton Concencio:** questiona uma coisa ou outra ou demonstra como que é. Yeah.  
**Aurelio Saraiva:** Acho que vale a Érica, eu acho que fazer a apresentação toda e talvez a gente deixa as perguntas pro final.  
**Erika Miwa Takahama:** É,  
**Aurelio Saraiva:** Então acho que fica mais  
**Erika Miwa Takahama:** é isso. Eu ia cortar aqui a fila para falar isso.  
**Aurelio Saraiva:** fácil.  
**Erika Miwa Takahama:** Eh, não tenho muita coisa mais para mostrar, mas só para explicar como que é o funcionamento aqui, né? Eh, essa visualização aqui é de todas as tarefas mesmo que for chegando, né? que precisa de análise. E aí quando você vai entrar e clicar nessa tarefa em si, a gente vai ter todas as informações aqui que tá em IP aqui. Então vocês vão ver que tem um grande buraco branco aqui que vai ser necessário um estudo para entender de cada componente, né, proente de vistoria, o que que vai ser necessário ter aqui dentro para realizar a análise eh análise manual, né? E aí, eh, o que se deitus aqui a gente vai construir é essa, eh, é essa estrutura exatamente que a gente tá mostrando.  
   
 

### 00:09:29

   
**Erika Miwa Takahama:** Então, aqui a gente tem um resuminho que ainda a gente vai definir um pouco de que que a gente mostra aqui, né, o que que é importante mostrar. Eh, e aí eh, aqui vai tá as informações necessárias para ser realizada a tarefa. E aqui é o fer, né, com todas as ações principais que são serão necessárias para tomar essa ação. Então, aprovar, reaprovar ou penciar. Eh, ou talvez em alguns casos a tarefa é salvar uma informação. Aqui também vai aparecer ao invés dessas três ações aqui, seriam um botão de salvar alterações. Eh, então, dependendo do escopo, a gente vai criar esse template para que seja puxado, dependendo da tarefa. Era isso, gente.  
**Tatiana Nogueira:** Oho tava com a mão aberta. É aberta. Levantada. Quer  
**Felipe Lopes Cuore:** Então, vai lá, se vocês quiserem concluir,  
**Tatiana Nogueira:** falar?  
**Felipe Lopes Cuore:** eu tô anotando alguns pontos aqui que impacta tanto do nosso lado quanto na experiência do cliente.  
**Tatiana Nogueira:** Acho que eu resumo é isso. Assim, a Érica mostra proposta, né, da estrutura que a gente pensou. Então, teria aquela tela meio resumo, tendo todas as propostas e ali tarefas que precisariam fazer em cada um deles.  
   
 

### 00:10:36

   
**Tatiana Nogueira:** E aí, inicialmente, a gente chumbaria ali o responsável. Acho que se não funcionassem, a gente poderia até pensar num esforço adicional de eh de vocês passarem a relação de de analistas e falar: "Ó, são x propostas por analista". E a gente tem uma regra que daí já chumbaria ali direto também poderia ser. Eh, e aí vai ter essa visualização quando entrar em cada tarefa, que daí a gente ainda vai puxar as discussões ali com vocês para detalhar melhor o que que vai ter dentro de cada componente. Eh, e aí reforçando que a carteirização no início não teria e seria essa estrutura na próxima entrega que a gente vai fazer só pro time de formalização, depois que a gente evoluiria para ter essa essa frente também pro time comercial. Oi,  
**Aurelio Saraiva:** Eh, deixa eu só cortar rapidinho, tá? Só tar nesse ponto de caracterização. É assim, eh, quando a gente começar a colocar esse modelo aqui de tarefas, tá? eh para serem feita, né? Eh eh assim, com toda certeza a gente não vai distribuir isso aqui pro time inteiro de formalização, tá? Assim, a gente não vai chegar ali no meio da de formalização.  
   
 

### 00:11:40

   
**Aurelio Saraiva:** A gente provavelmente vai selecionar uma eh uma ou duas pessoas que vai ficar responsável por fazer isso esse processo aqui, tá? Então, a gente deve fazer movimentação de pessoas aí, né? Eh, específica para cuidar da nova esteira e específica para cuidar da esteira antiga, né? Pra gente conseguir validar, né? Até para não gerar essa confusão, né? p\*\*\*, agora metade tá num lugar, metade tá em outro, né? Aí isso a gente deve organizar depois aí com as lideranças para ver como fazer isso, tá? Então, só para explicar esse ponto aí.  
**Felipe Lopes Cuore:** Eh, você consegue voltar na tela que vai ficar o que os lees vão ficar ali para boa. Eh, dúvida. teria como, não sei se vai ser apresentado isso na própria tela ali do cliente ou algo assim de a qual perfil ele pertence, porque a gente tem uma divisão de SLA por perfil. Então, por exemplo, um cliente que ele é isento de vistoria, a gente quer que ele tenha uma experiência mais rápida. Então o SLA dele é mais curto do que um um outro cliente. Eu sei que a gente não, eu lembro, acho que a Tati comentou que a gente vai utilizar muito o que que tá sendo do ouro ou algo assim, mas vou dar um exemplo de TopAP.  
   
 

### 00:12:53

   
**Felipe Lopes Cuore:** Top é um SLA reduzido, eh, e a gente precisa realmente priorizar. E até pensando lá na frente, quando a gente fori incluir eh esteira mar aberto ali, quando for um retrabalho, o retrabalho tem que ser atendido mais rápido também, uma reemissão também. Então, não sei se é possível colocar o perfil, acho que seria bem bem legal. Eh, aí o D pode complementar. Eu tô pensando em alguns pontos aqui adicionais também, mas o perfil seria importante a gente ter esse norte  
**Tatiana Nogueira:** Tá, só para só para reagir desse ponto. Eh, eu comentei mesmo, não sei se foi com o Túlio ou com a Érica, acho que foi com a Érica, eh, que talvez fosse necessário ter alguma, não sei se a coluna de produto precisa, né? Então, poderia substituir ela, por exemplo, por isso. Daí eu falei: "Ah, acho que vai precisar de alguma coluna para priorizar, né?" Aí eu não sei. Então é o perfil que vocês seria o perfil que seria o indicador de priorização aqui para vocês ou teria algum outro?  
**Dalton Concencio:** Não necessariamente.  
**Tatiana Nogueira:** Tá. Yeah.  
**Dalton Concencio:** Na verdade, aí nessa tela aqui, complementando o que o corpo tá dizendo, eh, do que tá marcado aí.  
   
 

### 00:13:54

   
**Dalton Concencio:** Tipo assim, a gente não usa muito o ID da proposta, então não sei necessariamente quanto que seria necessário nesse novo cenário, mas para nós é mais ideal o CPF da pessoa aparecer primeiro. Eh, da parte de produto, se essa for uma tela só da formalização auto, daí realmente não precisaria ter especificado, porque a gente já sabe que tudo que tem al é alto, mas a gente precisa ter uma visualização clara do que que é pasta completa, do que que é retrabalho e o que que é reemissão. Esses são os nossos três principais estados, porque hoje só é, eu não sei até onde que vocês foram no contexto, tá, do que é a nossa tela hoje, mas a gente observa as coisas do seguinte modo. O primeiro pasta completa que entrou, então a gente tem a data e o horário, como tá ali, né, a data de criação, mas não sei se é a criação do lead ou que é, mas a gente precisa do da data e o horário que aquele lead entrou na nossa fila. Então é por ali que a gente diz se ele vai ser o primeiro a ser atendido ou depois. Só que dentro disso também existe o perfil do lead, porque a gente tem alguns acordos com o time de consultoria, por exemplo, que o top precisa ser feito mais rápido. Então a gente hoje tem um filtro para selecionar somente os tops da fila e a partir da data e horário a gente vai direcionando eles para o TIG.  
   
 

### 00:15:09

   
**Dalton Concencio:** Só que dentro disso existe a classificação do que é retrabalho, porque em algum momento eu vou precisar cuidar dele também antes de outras pastas completas, né, que de repente tá com SLA mais longo, com mais folga no caso. E o que é reemissão, porque daí aquela pessoa passou por toda a análise, teve o contrato dela liberado, mas ela precisa do contrato atualizado por qualquer motivo. A gente precisa localizar esse também com mais facilidade. Hoje a gente separa ele por esses estados, né? Então, se passa completa, se retrabalha, se reemissão, mas eh explorando várias outras coisas, teria vários outros modos de fazer isso ser mais eh funcional para nós, né? Então, daria para colocar. E aí, o último ponto para deixar as pessoas falarem também, a gente precisa saber quem é a pessoa responsável, porque aqui não tem como um analista ser responsável do início ao fim até o processo, porque o lead pode ir voltar algumas vezes nessa situação e outra pessoa pode pegar ele, porque a gente não faz eh trabalho de caracterização das análises, então eh qualquer análise pode cair para qualquer pessoa. Então, esse lugar eh precisa dar visibilidade paraa liderança para saber quem é que tá atuando naquela solicitação, mas ela não pode ser travada com o único analista, precisa ter flexibilidade para cair para qualquer outra pessoa.  
   
 

### 00:16:31

   
**Dalton Concencio:** Aí digo cair na conta da caracterização futura, mas nessa distribuição a gente faz eh essa seleção, né? Existe uma lista e as pessoas pegam aleatoriamente, pode pegar ele duas ou três vezes ao do dia, dependendo de como for. Então tem algumas questões que vale a gente explorar um pouco mais.  
**Tatiana Nogueira:** É, eu acho que cai um pouco no que o André mandou aqui na mensagem pra gente detalhar um pouquinho melhor o descover ali, porque aí Daltis de você, não sei só de você, mas para saber eh tudo isso deveria estar coluna em coluna de ou deveria ter filtro ou a na coluna que você consegue priorizar do maior pro menor, né? Então daí acho que isso a gente pode pegar melhor com você.  
**Aurelio Saraiva:** Eh, o que eu tô imaginando aqui, tá, é que, OK, eu acho que assim, a gente pode ter os filtros, né, para para filtrar o que que é top, o que que é coisas assim para vocês chegarem, tá, na nas informações, mas eu acho que a ordem de prioridade ela ela não pode ser empírica, né? Empírica é o que eu digo, é olhando uma lista, né? E vocês é com base nela olhar o os valores, né, que estão ali na na planilha e decidir, olha, essa é mais prioritária do que essa, tudo mais, né?  
   
 

### 00:17:51

   
**Aurelio Saraiva:** Eh, na minha visão, isso isso é uma análise empírica, né? né? Então assim, o o que eu vejo aqui que faz sentido, né? Eh, é a lista ser ordenada por critérios claros, né? De sc automatizados, né? Claro. Aí nesses scó automatizado pode ter a regra ali que o topup tem prioridade, se for um refluxo tem prioridade, se for par completa, né? Só que a ordem que tá chegando a prioridade ali, não necessariamente eh eh a pessoa que tá olhando a lista ali vai saber o que que exatamente que que tá rolando, sabe? Eh, existe uma ordem de prioridade que é um algoritmo, né, que baseado nos corner aí tá definindo, né, a ordem de de execução, né?  
**Tatiana Nogueira:** É. E  
**Aurelio Saraiva:** Então eu vejo que a gente precisa desse ponto aí e aí sim a gente coloca coloca as regras,  
**Tatiana Nogueira:** aí,  
**Aurelio Saraiva:** né, que aplica hoje, né, mas com a possibilidade de filtrar, né, para não ser uma uma análise empírica,  
**Tatiana Nogueira:** concorda? E aí seria legal a gente construir num formato,  
   
 

### 00:18:45

   
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** sei lá, se é low code que fala, mas para time talvez de seos planningem ter ter flexibilidade ali para ajustar a regra. Então, tipo, vai nascer com uma regra, mas eles definiriam ali.  
**Aurelio Saraiva:** Sim, sim. a gente consegue fazer isso aí hoje ali com na mesmo modelo de carterização, né, de priorização.  
**Andre Da Silva Cardoso:** Eh,  
**Aurelio Saraiva:** E aí eh o outro ponto ali sobre o responsável que o Dalton comentou ali, né? Eh esse responsável não necessariamente é o responsável da proposta, tá? Eh, não é o não é o alguém do comercial que tá responsável, tá? Nesse primeiro momento não vai ter pessoa responsável por aquele lead, né? Aqui eh essa coluna era o responsável pela aquela tarefa. né? Mas aqui o que o que você me deixou claro aqui é que parece que tanto faz, né? Não precisa ter o responsável tarefa. Vocês vão entrar na tarefa, né? Vocês vão executar ela e ela vai finalizar e no final vocês podem pegar outro leader, pode pegar outra pessoa. Então talvez o responsável nem faça sentido aqui,  
   
 

### 00:19:47

   
**Dalton Concencio:** Sim,  
**Aurelio Saraiva:** né?  
**Dalton Concencio:** mas na verdade a gente precisa ter uma visão de quem está atuando para saber que a galera tá realmente atuando na fila. Então, tipo assim, hoje quando a gente olha o que seria o campo responsável, significa que alguém tá com aquela tarefa lá no meio e ela tá fazendo ela. E quando ela conclui, ele some,  
**Aurelio Saraiva:** Isso.  
**Dalton Concencio:** porque a conclusão de uma tarefa faz o LD ter uma ação dentro do MDO para algum lugar, né? Então é meio que assim que a gente mede a disponibilidade do  
**Aurelio Saraiva:** Isso.  
**Renan Santos:** Eu ia eu ia perguntar,  
**Felipe Lopes Cuore:** Угу.  
**Renan Santos:** eu não sei se eu não tava meio olhando outras coisas no começo da reunião aqui, não sei se do layout a gente viu além dessa tela de lista, tá? Mas queria saber se se ficou claro que essas essas tarefas vão ser um pouco diferentes da dinâmica de hoje, né? Pelo que a gente tinha alinhado ali. Então hoje vocês comentou na pasta completa, né? Hoje chegou a pasta completa, eu associo com uma pessoa de formalização e essa pessoa vai fazer tudo que tem que fazer daquela ficha. Vai pegar a ficha do cliente, olhar cada item ali daquela ficha.  
   
 

### 00:20:49

   
**Renan Santos:** até passar pra próxima etapa, que seria lá a emissão de contrato, né? E essa visualização aqui, ela é um pouquinho diferente. Eu vou ter uma pessoa que vai olhar ali pra ficha da Cláudia só para fazer uma análise de renda, ela vai concluir uma análise de renda e acabou a trabalho dela para aquela ficha. Ela pode ter uma nova tarefa que seria de baixo, que é uma tarefa de análise de residência já de uma outra ficha, tá? que é diferente. Eh, nesse caso responsável ainda seria necessário, como Dalton falou, nessa visualização, pelo menos mesmo motivo. Você tem que saber que alguém está atuando naquela, então o que tá disponível para puxar é uma próxima, tá? Mas não tem essa sequência em que você está associado com o cliente, como a gente faz hoje, né? E você vai fazer todas as tarefas daquele cliente em sequência, como tem o tarefador de alta hoje, sabe? Aí eu só queria entender se essa é a visão que vocês estão enxergando mesmo ou se vocês ainda estão imaginando essa aquele processo de ficha, tá?  
**Dalton Concencio:** para mim, claro, que a análise iria se tornar dessa forma.  
**Renan Santos:** E  
**Dalton Concencio:** Acho que a gente precisa realmente avaliar um pouco mais, porque mexe em vários outros aspectos de como é que a gente metrifica o time, enfim, mexe em bastante coisa porque hoje a pessoa eh, né, o que que é o tarifador hoje, né, é indicar que eu estou avaliando aquela determinada etapa, mas eu vou avançar para as outras etapas conforme tudo tiver concluído.  
   
 

### 00:22:06

   
**Dalton Concencio:** num cenário que de repente precisa cair e avaliar somente a residência, né? A pessoa não vai de repente olhar para nenhum outro aspecto. Eh, precisa ficar muito claro para nós para onde é que a solicitação vai depois, né? qual é o fluxo, porque daí gera um outro tipo de de organização com a equipe, né?  
**Aurelio Saraiva:** É muito muito provavelmente, Odalto, muda muda um pouco a forma de trabalhar do time, tá? Então, por isso que eh quando a gente começar a trabalhar com esse novo modelo, né, eh tipo, a gente deve pegar uma ou duas pessoas para começar ele adaptar, né, antes de jogar isso numa no meio de uma um monte de equipe, né, eh, porque muda muda um pouco a dinâmica, né, e até muda a dinâmica eh não é algo que a gente pretende fazer nesse momento, né, mas a forma como tá sendo desenhado, né, eh, Eh, eu poderia ter um único time, tá, de, vamos supor, três, quatro pessoas especializados em análise de vistoria do veículo, só isso, tá? Eu poderia ter um time focado nisso e e essa e poderia só só se esse time aqui, tá? Ou eu poderia ter um time, né, que é análise de residência e análise de residência, tá?  
   
 

### 00:23:25

   
**Aurelio Saraiva:** Eu poderia ter de alto home, consignado, qualquer uma, sabe? Eh, eu tô apenas fazendo uma avaliação, o que a gente chama aqui, uma avaliação fria, né, sobre aquela informação que o cliente informou, se bate ou não bate, se eu avanço ou não avanço, que poderia ser para alto, para home, para consignado, o que for, né? Então, vai chegar a tarefa, poderia chegar a tarefa e um único time, né, eh, muito especializado em fazer aquele tipo de avaliação, tá? não é algo que a gente vai fazer nesse momento, né? Mas é algo que eh eh estaria preparado pra gente ter áreas especializadas em contextos específico de exomens, né? Então, por isso que a gente tem um produto aqui, né? Por quê? Porque poderia ter vários produtos,  
**Dalton Concencio:** Certo?  
**Aurelio Saraiva:** inclusive.  
**Dalton Concencio:** Aí disso que você explicou assim, muda bastante da nossa estrutura e várias outras coisas. Acho que não vale entrar no detalhe agora porque é complexo para caramba, mas por enquanto do que é o movimento, assim, isso aqui é uma lista do que eu tenho que fazer e eu preciso mandar para alguém, a gente precisa refinar um pouco mais, porque para parte da estrutura da formalização auto hoje é bastante complexo esse esse movimento de mandar as coisas pros analistas fazerem.  
   
 

### 00:24:37

   
**Dalton Concencio:** Então, por isso que a gente precisa realmente eh entender não só esse movimento, mas o objetivo final e todo o contexto de adaptação daqui paraa frente, até também pra gente não ficar preso muito no detalhe do que é feito agora, né, para conseguir também expandir a ideia e colocar num cenário diferente. Mas eh tirando de somente dessa parte é lista para enviar para alguém, daí a gente precisaria de alguns outros ajustes mesmo.  
**Felipe Lopes Cuore:** ele vai funcionar tipo um cambã, né? Então vai, ele vai passando por esteira, mas ela vai cair pro mesma pra mesma pessoa, né? Agora, uma, um ponto que me gera preocupação, tá? Principalmente porque a gente olha o risco da operação como um todo. Quando a gente deixa centralizado um analista, ele consegue criar um dossiê daquele cliente, ele consegue entender muito bem. Então, pô, eu tava analisando a residência, eu identifiquei um ponto de atenção. Vou dar uma olhada aqui no crio. Se a gente, por exemplo, quebra a residência e o outro analista vai analisar o crivo, acaba complicando muito a linha de raciocínio de uma única pessoa ali para construir realmente um parecer final daquele cliente, se ele é um risco de ser uma terceira pessoa, de ser um fraudador e etc.  
   
 

### 00:25:52

   
**Felipe Lopes Cuore:** Então assim, eu acho que nessa parte de adaptação, eu entendi muito o contexto de, tipo, tem um, sei lá, eu tenho 30 analistas, 10 analisam a residência, então sempre eles vão dar cheque naquela tarefinha, vai passar pra frente, vai pro próximo. Só que na forma que é construído muito hoje, que do nosso lado, até para tomar uma decisão se eu preciso refazer às vezes uma biometria em linha, se eu preciso entrar em contato com o cliente, eu preciso analisar o contexto geral. E a gente tinha tem muita dificuldade, principalmente quando um analista acaba pegando o o trabalho de outro até ele construir novamente. Isso pode levar tempo assim. Então acho que só para deixar ali no radar, eu sei que o o Vitin tá aqui, o Guino não tá aqui,  
**Andre Da Silva Cardoso:** Eh,  
**Felipe Lopes Cuore:** mas é um ponto que que chamaria atenção tanto do time de risco ali quanto do nosso  
**Andre Da Silva Cardoso:** tá.  
**Aurelio Saraiva:** Mas ó, Felipe.  
**Felipe Lopes Cuore:** também.  
**Andre Da Silva Cardoso:** Desculpa passar na tua frente, Guilherme, só para falar, a ideia desse visual é eh é ser super pontual. É um momento do Greyzone. Então, a esteira toda não importaria tanto.  
   
 

### 00:26:52

   
**Andre Da Silva Cardoso:** É uma situação super específica. deu GR por de biometria. Então, a pessoa que vai atuar, ela só vai se preocupar com aquele momentos que está acontecendo. Só trazendo essa informação que talvez não tenha ficado super clara. Perdão.  
**Felipe Lopes Cuore:** Beleza.  
**Guilherme Malinski:** É o que eu ia comentar, Fe e Dal, eh, eu acho que a esteira toda da nova arquitetura, ela tá pensando para ser mais automatizada do que é hoje, tá? Então, já teria também a validação automática da renda e da residência, não teria que ser mais essa preocupação ali no geral, né? É óbvio que até a gente começar a confiar na decisão da do fornecedor, vai o o período de adaptação ali. E aí seria coisa muito pontual. Por exemplo, a gente não a gente não sabe se vai ter o OCR da residência e da renda e aí a gente sabe que quando a gente pede o comprovante de residência, tem que preencher aquele documento nas informações do cliente para poder gerar o contrato, vincular o Gravame lá na frente. Então seriam meio que essas tarefas, sabe? Acho que todas aquelas que vocês fazem hoje não não entrariam aqui.  
   
 

### 00:27:54

   
**Guilherme Malinski:** A gente ia tentar de alguma forma ou validar já automático, confianar em alguma outra coisa para ser só a coisa pontual, igual o André falou, sabe? p\*\*\*, é um é um momento muito específico da esteira que vai ter que atuar para finalizar esse Gone. E aí, p\*\*\*, ele caiu num grezone lá da residência do fornecedor. Pô, aonde eu quero coletar de novo um novo comprovante? Eu posso pedir mais uma vez aonde eu quero coletar, né? Aí a gente direciona para outro serviço, manda o link, aí é outra discussão, mas é bem é coisa bem pequena assim, tá?  
**Aurelio Saraiva:** Eh, e sobre o contexto, né? Eh, eu acho que assim, a própria ficha, né, assim, vamos supor que caiu uma uma tarefa ali de residência, tá? Eh, eh, a pessoa que pegou essa tarefa de residência, ela vai ter acesso, né, às outras tarefas que foram executadas anteriormente. Ela vai ter acesso qualquer informação de biometria, ela vai ter acesso à informação, talvez vistoria existir, ela consegue consultar essas informações, tá, eh, ali, eh, se elas já tiverem sido executadas. Então não vai ter, ele vai ter essa informação, tá?  
   
 

### 00:29:01

   
**Aurelio Saraiva:** Então não é que vai ser só aquela tela e vocês vão vão vão ver só aquilo, né? Não, vocês podem clicar, por exemplo, em alguma algum botão ali que vai para pra ficha completa do cliente e vocês vão ver todos os detalhes, né? Eh, necessários para para avaliar, tá? Complementos.  
**Felipe Lopes Cuore:** A gente pode fazer um exercício que é imaginar uma experiência de um cliente que só acha que fica legal para Então vamos lá. Esse cliente passou lá, ele mandou, ele é isento,  
**Tatiana Nogueira:** quer pegar algum e pegar mostrar na tela?  
**Felipe Lopes Cuore:** né?  
**Tatiana Nogueira:** Não é, tem que configurar.  
**Felipe Lopes Cuore:** Eu não tenho aqui.  
**Tatiana Nogueira:** Você acha que não precisa? Você que escolhe, tá?  
**Felipe Lopes Cuore:** Eu tô pensando,  
**Tatiana Nogueira:** Ah, então tá bom. Então vai.  
**Felipe Lopes Cuore:** a gente vai então vai.  
**Tatiana Nogueira:** Então bora. Yeah.  
**Felipe Lopes Cuore:** Eh, ele ele vai passar, ele vai anexar o que for o que for solicitado para ele ou ele vai ser isento. Beleza? Eh, se gerou uma GR Zone X, por exemplo, de residência para ele, ele vai cair nessa tela para para alguém atuar nela.  
   
 

### 00:30:01

   
**Felipe Lopes Cuore:** Eh, quando ele atuar aí, minha dúvida, vamos supor que só é uma gray zone, é só a de residência, beleza? Ele resolveu o problema e caiu nessa tela, o analista pode emitir o contrato, ele vai conseguir emitir daí. Então, não sei. Aí era mais para entender como que seria a experiência de um cliente indo até o final. Eh, que a ideia é que ele, o cliente que seja bom, ele passe até o final e seja gerado automaticamente, não caia para ninguém. show é a experiência que a gente tá esperando e quem tiver alguma trava no meio do processo, vem para essa tela, para um analista resolver. Eh, e aí quando ele resolve o problema, ele consegue já gerar o contrato. E até para perguntar, depois que o cliente assina o contrato, para onde que vai, se vai vir nessa tela, se vai ter uma tela apartada, aí já é uma dúvida que eu que eu fiquei se vai ser só a tela de emissão ou se é a de liberação também.  
**Guilherme Malinski:** Boa. Eu consigo responder, tá? Agora toda a esteiraf vai tá dentro de BSP contracts, tá? Então uma vez que eu gero um contrato, eu já tô gerando dentro de contracts que já vai orquestrar e solicitar um pagamento lá no banquinho, tá?  
   
 

### 00:31:08

   
**Guilherme Malinski:** Então cai toda tudo automatizado. Não teria que ter um analista de liberação solicitando um pagamento. Essa responsabilidade em específica, ela fica com o orquestrador que o que o pessoal comentou mais paraa frente, né? Então, pô, a gente pode, como produto de autoecut, a gente quer escolher que o pagamento vai acontecer 2 horas depois que o cliente assinou. E aí não vai ser mais um analista que vai fazer isso, sabe? Uma vez que a gente confiou na emissão, tá tudo certinho, solicita o pagamento quando a gente quiser. Hoje é quando assina. Hoje é assim que a gente tá alindo, tá? Na esquerda.  
**Dalton Concencio:** Eu eu só fiquei eu fiquei um pouco nessa dúvida também do cor de em que momento que a experiência termina. Mas aí a questão é quando vocês falam greay zone, a gente tá falando só da parte documental ou existe também um parâmetro de score de risco, por exemplo, que faria a pessoa cair para ser analisada também.  
**Aurelio Saraiva:** Eh, dependendo do escola de risco, muito provavelmente teria uma mesa de crédito ou uma mesa final de análise para fazer aprovação, tá? Dependendo do cenário, tá?  
   
 

### 00:32:17

   
**Aurelio Saraiva:** Então, não tem que ter que ter uma tarefa especificamente para isso, tá? Eh, dentro do que a gente olhou aqui atualmente, eh, a gente tá olhando muito para eh GR Zone de eh biometria, documento, dados bancários, endereço, vistoria e comprovante de renda, se eu não me engano, tá? Aí tem outras, né? Tem outras tarefas que também caem em Gary também, tá? Eh, mas seria mais ou menos esse ponto. E e aí só responder também o Felipe ali sobre o ponto de, ah, agora o eh eu já posso gerar o contrato, né? Na prática, a pessoa que finalizar a tarefa de endereço, ela ela não tem uma tarefa gerar contrato. A única tarefa dela é finalizar aquela tarefa de endereço, né? Se o orquestrador decidir que todos os pré-requisitos foram atendidos, ele vai gerar o contrato automaticamente e já vai mandar pro cliente automaticamente fazer todo o processo automaticamente. Então assim, não tem uma não teria uma tarefa do a pessoa, ah, eh, é a última tarefa do cliente, é endereço, tá tudo pronto, agora vou gerar o contrato. Não, né? Ele só vai concluir, né?  
   
 

### 00:33:29

   
**Aurelio Saraiva:** E o orquestrador ele vai startar todo o fluxo e e aí que tá. E aí ele vai pro para pro BSP, né? BSP Contra ali que o Guilherme comentou. E aí elá o orquestrador vai decidir o momento de fazer o pagamento, o momento de fazer o onboard, o momento de fazer o gravame, todo o processo, né?  
**Felipe Lopes Cuore:** Uma dúvida, acho que é mais para lá pro futuro, mas só para entender como que vai funcionar a lógica para quem tem Q, que precisa de análise da mesa. Eh, ele vai continu aí vai ser nessa tela porque, beleza, o cliente que não tem que não tem problema, beleza? Pagar lá na BSP igual tá sendo o perfil ouro, mas e quem precisa de uma análise, que é o cliente que manda boleto, extrato e etc. Eh, a  
**Dalton Concencio:** Acho que deveria ser uma tarefa também, né? Porque do que eu entendi é tipo assim,  
**Felipe Lopes Cuore:** gente  
**Dalton Concencio:** vai ter uma sequência de lógicas e daí a pessoa não vai deixar de cumprir alguma. Quando ela deixar de cumprir alguma, ela vai cair para alguém fazer aquilo. Quando aquilo for concluído, ela vai concluir o restante do processo, que é contrato e pagamento, né?  
   
 

### 00:34:33

   
**Dalton Concencio:** Então, talvez o IQ seja na mesma lógica. A pendência é analisar o boleto e a documentação de IQ e depois que isso tiver concluído se finaliza, né? Então, tipo assim, do que de tudo isso que vocês explicaram agora, eu entendi que a ideia principal é fazer com que o movimento da formalização seja mais simplificado e direcionado a partir de uma sequência lógica que vier, né, hoje que a gente chama do do crivo, mas poderia ser qualquer outra coisa. E aí a mesa vai ter ações mais direcionadas para fazer. A Ícore, acho que caberia a nós futuramente ir explorando como é que a gente dinamiza isso por aqui, porque, né, aí são atividades mais simples, envolve uma complexidade menor e, enfim, coisas que são mais da área mesmo. Mas acho que é isso, né? Se seu entendimento bem  
**Aurelio Saraiva:** É isso  
**Guilherme Malinski:** Aí do IQ tem uma discussão mais legal ainda que é hoje a gente só sabe que o cara tem um IQ de verdade depois da pasta completa,  
**Aurelio Saraiva:** mesmo.  
**Guilherme Malinski:** que é o momento que a gente escolheu rodar aquela consulta, porque ela é um pouco cara na B3 lá, né, de que gravando.  
   
 

### 00:35:37

   
**Guilherme Malinski:** Mas a gente pode pensar pro futuro de antecipar essa consulta e já solicitar ao cliente que envie o que ele precisa enviar, porque hoje a comunicação é a mesma. A gente valida depois da pasta completa que ele tem, que eu volto pro consultor, manda um textinho pro outro, ele me envia um um boleto ali, anexa no MDO e manda pra formalização de novo. Reformalização, valida o boleto, tudo mais. E aí a tarefa de formalização não necessariamente poderia ser coletar o documento, mas validar o documento enviado, sabe? Então tem tem bastante coisa que a gente consegue antecipar na esteira, que hoje não é assim, mas pensando na arquitetura é bem legal, tá? Pra gente poder pensar já antecipar tudo que dá. E quando, porque a ideia é sempre assim, né? É, é não precisar fazer um refluxo para outra pessoa pedir uma coisa que eu posso pedir para o próprio cliente me enviar, entendeu? Então é é mais ou menos isso. Então tem vários cenários, né? Sei lá, o cara que tem débitos é um exemplo bom também. O cara que tem débitos a gente só sabe depois da pasta completa, sabe? Se a gente conseguir de alguma forma já prever que ele tem um débito, já avisar ele antes na jornada, vai ser um fluxo legal para mexer também, tá?  
   
 

### 00:36:46

   
**Guilherme Malinski:** Mas isso aí é um pouco mais para frente mesmo. A gente vai, provavelmente vai chamar vocês para detalhar esse funil mais específico de que débito, garantidor também é outro. Yeah.  
**Felipe Lopes Cuore:** Pô, eh, então quando cair a tarefa para ele realizar, vai cair na tela dele e aí ele concluiu lá, ele dá, aperta um verdinho lá que ele validou tudo certinho e e vida que segue. Eh, beleza. Acho que até para Paulinho e pro Dal ali, acho que a forma da genterificar vai ser pegar o log de quando caiu na tela dele, de quando ele concluiu e o e o status, né? Mas não vai ser mais por uma análise completa, vai ser tipo por uma pontuação. Acho que aqui é mais lição de casa do que que a gente tem de metrificar esforço do analista, tempo que ele gasta, até para pensar em capacidade, assim. Então, a gente vai ter que começar a metrificar mais por tarefa, eh, ao invés de ser uma análise completa, assim, que ele hoje ele gasta 20 minutos numa análise, ele vai gastar ali do a 3 minutos, vai cair pro próximo e assim vai ter mais disponibilidade para fazer mais tarefas ao longo do  
   
 

### 00:37:51

   
**Paula Carolina Silva:** Inclusive modelo de capacidade,  
**Felipe Lopes Cuore:** dia.  
**Paula Carolina Silva:** né?  
**Aurelio Saraiva:** É,  
**Paula Carolina Silva:** Tem que reformular tudo.  
**Felipe Lopes Cuore:** É, vai mudar bastante o modelo de capacidade aqui do PR.  
**Aurelio Saraiva:** e muito muito provavelmente, tá? E talvez não para as primeiras versões, não, porque assim, tem coisas que eh talvez a gente demore muito para conseguir automatizar, né? A gente sempre vai precisar do trabalho humano ali assim para tomar a decisão, mas com o uso de, né, e tudo mais, eu posso trazer informação na tela já produzida por IA para ajudar a sintetizar análises para pro humano já conseguir, né, o consultor conseguir tomar uma decisão, né? Então, já poderia inclusive trazer mais informações na tela, né, para reduzir ainda mais o esforço do talvez do do consultor ter que buscar informação em monte do local, né? Eh, e ter tudo consolidado já, né? Beleza, bateu todos os dados, confere, não confere, avança e tudo mais, né? Então, dá dá para explorar muitas coisas aí ainda, né, de como deixar o fluxo cada vez mais fluído, né, mesmo que eu ainda tenha interação humana em todo o processo.  
   
 

### 00:39:04

   
**Felipe Lopes Cuore:** Fou,  
**Tatiana Nogueira:** Oh.  
**Felipe Lopes Cuore:** acho que também fazer um teste assistido ia ser legal se a gente pegasse uma experiência de um cliente fake aí para para testar até. Acho que provavelmente vocês vão chamar a gente, mas só para deixar no no nosso radar também e a gente pode ir acompanhando e opinando ali. Acho que na prática mais fica mais fácil, né?  
**Tatiana Nogueira:** Bom, aquele material que você me mandou, Felipe, que tem o mapeamento, é tudo que vocês fazem, né?  
**Felipe Lopes Cuore:** É,  
**Tatiana Nogueira:** Eu de uma Tá bom,  
**Felipe Lopes Cuore:** ali é tu o que seria o sistema ideal. Eh, mas ali eu coloquei visão lead,  
**Tatiana Nogueira:** tá bom,  
**Felipe Lopes Cuore:** tá? Não coloquei visão tarefa, então,  
**Tatiana Nogueira:** tá bom.  
**Felipe Lopes Cuore:** mas a visão lead importa só para de A tarefa tá ali dentro.  
**Tatiana Nogueira:** Mas a tarefa tá ali dentro, né? Acho. Tá  
**Felipe Lopes Cuore:** Isso,  
**Tatiana Nogueira:** bom.  
**Dalton Concencio:** Se você precisar de alguma coisa, pode me chamar também, tá?  
**Felipe Lopes Cuore:** né?  
**Tatiana Nogueira:** Tem alguém no presencial que daria para eu sentar do lado?  
**Guilherme Malinski:** Chamei o Felipe.  
**Tatiana Nogueira:** Não,  
   
 

### 00:39:55

   
**Guilherme Malinski:** Ele não quer vir, ó.  
**Felipe Lopes Cuore:** Diderança.  
**Guilherme Malinski:** Não quer vir. Vale para ele vir. Tá aqui do lado, ó.  
**Tatiana Nogueira:** qualquer coisa marca online.  
**Felipe Lopes Cuore:** Mas se quiser a gente é puxa ali o down, a gente pode iniciar a linha. Amen.  
**Paula Carolina Silva:** Aí, Tati, se puder também incluir a gente pra gente pensar juntos no modelo, aproveitar o momento para colher insumos também pro modelo de capacidade e construção de meta aqui. Eh, mais o Víor com essa parte, mas hoje ele não tá, mas eu incluo ele quando for falar com alguém. E aí, uma só uma dúvida também que eu fiquei aproveitando que eu abri aqui, é o retorno pro consultor,  
**Aurelio Saraiva:** Так.  
**Paula Carolina Silva:** caso ele não passe por esse processo, a gente vai ter um jeito que o consultor comercial ali vai conseguir ver que ele passou por esse fluxo para conseguir atender da melhor forma, né?  
**Tatiana Nogueira:** Q3.  
**Paula Carolina Silva:** Beleza.  
**Aurelio Saraiva:** Ah, o só esse ponto das métricas aí que você comentou, né? Modelo capacidade, só para lembrar, tá? Eh, toda a estrutura de dados de onde vocês vão consumir isso paraificar, né?  
   
 

### 00:41:02

   
**Aurelio Saraiva:** Eh, muda completamente, tá? Não, todas as tabelas que vocês consomem essas informações, provavelmente não vai ser o local onde vocês consumiriam essas informações, tá? Tem outra estrutura aí, ter que eh trocar uma ideia depois de cono de dados para ver como que vocês obtém essas métricas para eh quantificar com o as tarefas, tá? Então, só para ter isso no radar, tá?  
**Felipe Lopes Cuore:** Tira uma dúvida,  
**Tatiana Nogueira:** F. Yeah.  
**Felipe Lopes Cuore:** acho que até pelas pelo que a gente viu aí que rolou pro cor do MDO e tudo mais, vai ter prazo para ter o limite desse histórico nesse novo sistema? vai ficar ou eu posso consar, sei lá, daqui 60 meses, eu vou conseguir consultar ainda as informações e a documentação que estão no histórico do cliente.  
**Aurelio Saraiva:** Não tem limite, tá?  
**Felipe Lopes Cuore:** Beleza? Yeah.  
**Tatiana Nogueira:** Boa. Beleza, pessoal. Era mais pra gente apresentar um pouquinho aqui da ideia, pegar a percepção de vocês. Aí acho que agora a gente tem que entrar um pouquinho mais no detalhe. Vou usar o seu mapeamento cor lá que você mandou. daí a gente evolui ali na proposta e passa com vocês de novo mais para  
**Felipe Bergamin:** Ô Tati,  
**Tatiana Nogueira:** frente.  
**Felipe Bergamin:** tem algum horizonte de tempo? Eu não lembro se você mostrou no world map quando a gente começa a olhar pra parte  
**Tatiana Nogueira:** Então,  
**Felipe Bergamin:** comercial.  
**Tatiana Nogueira:** eh, P3, tá?  
**Felipe Bergamin:** Pera aí.  
**Tatiana Nogueira:** É,  
**Felipe Bergamin:** Tá bom.  
**Tatiana Nogueira:** mas essa parte aí que a gente tava conversando agora de ter o portal de operações pro time de formalização, que é ali mais pro componente de residência, renda, vistoria, né?  
**Felipe Bergamin:** Não,  
**Tatiana Nogueira:** Esses ali que precisam de alguma atuação, a expectativa é final de Q2 ter tudo,  
**Felipe Bergamin:** tranquilo.  
**Tatiana Nogueira:** tá? Ao longo de Q2 vão vindo algumas coisas, mas acho que a primeira entrega lá para maio já deve ter alguma coisa.  
**Felipe Bergamin:** Fechou.  
**Tatiana Nogueira:** Acabou final de maio. Obrigada, gente. Túli, alguma coisa? Tranquilo.  
**Tulio Coelho Lemos Freitas:** Não, tranquilo.  
**Andre Da Silva Cardoso:** pessoal.  
**Tatiana Nogueira:** Fechado. Obrigada, gente.  
**Andre Da Silva Cardoso:** Valeu.  
**Dalton Concencio:** Tchau, tem mais. Yeah.  
**Andre Da Silva Cardoso:** Até mais. M.  
   
 

### A transcrição foi encerrada após 00:43:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
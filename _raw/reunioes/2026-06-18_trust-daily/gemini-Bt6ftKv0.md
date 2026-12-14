# ð Observações  

 jun. 18, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MThUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?usp=drive_web&tab=t.yct96oi502o0) 

  
  

### Resumo

Reunião de alinhamento técnico abordou validação de widgets, priorização de funcionalidades e ajustes operacionais de backoffice.  
  
**Validação e estratégia técnica**  
A equipe optou por realizar testes locais dos componentes devido às limitações do ambiente de staging. A estratégia foca em garantir prazos sem assumir responsabilidades de orquestração externa.  
  
**Priorização de planejamento trimestral**  
Decidiu-se priorizar as telas de renda e residência, com a retrospectiva sendo convertida em uma sessão de planejamento para alinhar as entregas do trimestre.  
  
**Ajustes operacionais no backoffice**  
O time definiu a remoção de hashtags de documentação, visto que os dados agora serão salvos diretamente no banco, otimizando o processo de registro.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Enviar Vídeo: Compartilhar vídeo demonstrativo das telas desktop e mobile com a equipe.
  - \[Luiz Morais\] Abrir PR: Submeter o pull request relativo aos ajustes pendentes no widget de documentoscopia.
  - \[Gustavo Akira Uekita\] Enviar Spike: Enviar o spike final da política para o Protech.
  - \[Henrique Luiz Sousa\] Alterar Reunião: Trocar o horário da retrospectiva pela sessão de planning de trust hoje à tarde.
  - \[Guilherme Malinski\] Alinhar Componentes: Alinhar com Tati a criação dos componentes das telas de renda e residência.
  - \[Guilherme Malinski\] Definir Prazos: Obter prazos de Bruna e Adriele sobre a definição das regras de política de risco.
  - \[Erika Miwa Takahama\] Verificar Base: Analisar a base de clientes para confirmar a possibilidade de edição de endereço.
  - \[Guilherme Malinski\] Alinhar Orquestração: Agendar reunião de alinhamento com Renan sobre o funcionamento dos comentários e motivos de refluxo.
  - \[Erika Miwa Takahama\] Remover hashtags: Excluir as marcações do sistema visto que agora a funcionalidade de seleção de motivos salvará essas informações no banco de dados.

  
  

### Detalhes

  - **Status dos Testes do Novo Widget**: Gustavo Akira Uekita e Luiz Morais discutiram a finalização dos testes do novo widget. Foi identificado que não é possível realizar testes no ambiente de staging devido à ausência de conexão com a jornada do cliente e à necessidade de passos adicionais no orquestrador de backend, fluxo que não é de responsabilidade direta da equipe do widget ([00:00:15](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.4z3ikbd0ws3a)).
  - **Estratégia de Validação e Orquestração**: Diante da complexidade de implementar passos no orquestrador e da necessidade de priorizar a comprovação de renda, a equipe, incluindo Guilherme Malinski, decidiu realizar a validação local dos componentes. A estratégia é que o time do widget não assuma a responsabilidade pela orquestração, apoiando o time responsável apenas quando necessário e aceitando o risco de realizar testes locais para garantir o cumprimento dos prazos ([00:03:54](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.8lgt63rbv6ug)).
  - **Arquitetura de Microfrontend**: Henrique Luiz Sousa ressaltou a importância de permitir a injeção de componentes pelo microfrontend para facilitar futuras validações. Embora a validação local tenha sido definida como suficiente para o momento devido à urgência das entregas do segundo trimestre, foi acordado que, futuramente, a capacidade de injeção de componentes será priorizada para evitar dependências excessivas de esteiras de integração ([00:08:14](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.amw7hjgf3yab)).
  - **Atualizações de Desenvolvimento**: Thiago Lobo Da Silva relatou ajustes na fonte do título e no rodapé, além de testes em staging. Luiz Morais mencionou a conclusão da padronização com o kit de início da AI Factory e ajustes de responsividade. Gustavo Akira Uekita confirmou a validação do Backend for Frontend (BFF) em staging, a conclusão dos testes locais e que aguarda novas diretrizes de Eduardo Costa sobre a tarefa de "topup" ([00:10:49](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.bjw2iobp1z88)).
  - **Planejamento de Renda, Residência e Política**: A equipe discutiu a sequência de desenvolvimento para o restante do trimestre. Henrique Luiz Sousa e Guilherme Malinski concluíram que as telas de comprovante de renda e residência devem ser priorizadas em relação à implementação da política, que depende de definições externas da Transunion e de motores de risco. Foi decidido reagendar a retrospectiva para uma sessão de planejamento para alinhar essas prioridades e a execução das tarefas de backoffice ([00:15:38](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.thfllp3dejdv)).
  - **Desafios de Validação de Endereço**: A equipe debateu a dificuldade de editar dados de endereço no sistema "Person", dada a ausência de funcionalidade de edição no backoffice. Guilherme Malinski e Erika Miwa Takahama exploraram alternativas para o preenchimento dessas informações, com Henrique Luiz Sousa sugerindo validar a estratégia com Aurélio, mantendo a premissa de que os dados devem refletir o input do usuário ([00:21:13](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.54nkenbjoygr)).
  - **Refinamento do Backoffice e Remoção de Hashtags**: Em discussão posterior, Erika Miwa Takahama e Guilherme Malinski abordaram o conflito com o time de orquestração sobre o preenchimento automático de campos de motivo e comentários. Guilherme Malinski defendeu que o preenchimento automático é necessário para orientar os analistas sobre as ações corretas. Adicionalmente, decidiram pela remoção das hashtags de documentação, visto que a informação já será salva diretamente no banco de dados, tornando a marcação por hashtag obsoleta ([00:25:51](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.1gub4yae6i6y)) ([00:28:15](https://docs.google.com/document/d/1V4ANOtM5t5GRcIMWnZwY8p4VDR7FMaLM95pBt6ftKv0/edit?ouid=108913238464406425154#heading=h.mqdcsd86v6l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=zmuH5Kfc7feHybk5TEoEDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## \[Trust\] Daily - Transcrição

### 00:00:15

  

**Gustavo Akira Uekita:** Fala Luiz.

**Luiz Morais:** Aquira

**Gustavo Akira Uekita:** Dia beleza.

**Luiz Morais:** beleza

**Gustavo Akira Uekita:** Tranquilo, cara. Já terminei todos os testes logo de do novo widget.

**Luiz Morais:** basta lá.

**Gustavo Akira Uekita:** Já batendo em stage, então o bff tá funcionando certinho, stage já tá tudo certinho. Eh, só não vou conseguir testar em staging exatamente por causa que não tem nenhuma conexão com customer jour web

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** ainda. Então fica um pouco mais complicado por causa que teria que mudar lá no orquestrador, né? Teria que colocar mais um step, teria que é o orquestrador backend, né?

**Luiz Morais:** Pod começar no pós dele para ver porque o de os outros tem algo parecido.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Ele poderia e desculpa a flag, alguma flag lá no temporal, não sei se coloca flag lá ou seria em outro lugar. Já resolvi as duas questões, né?

**Gustavo Akira Uekita:** Não, na verdade a gente teria que adicionar coisas novas no temporó, né? A gente não teria que adicionar uma flag, a gente teria que adicionar um step novo já.

**Luiz Morais:** É isso sim. Eu falo para poder em produção ele entrar ou não entrar ou no caso dos outros entrar o novo e o legado.

  
  

### 00:01:39

  

**Gustavo Akira Uekita:** É por causa que no caso, no seu caso era um novo legal, seria um novo, você só estaria fazendo a diferenciação de de uma troca por outra.

**Luiz Morais:** Troca de um pro outro. Ou se eu vou enable disable.

**Gustavo Akira Uekita:** Eu o meu já seria tipo criação de um novo barra proba. Eu acho que a gente já tá entrando muito nos no contexto de online web.

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** para por causa que isso tecnicamente já estaria seria mais uma parte de orquestração mesmo do que realmente uma parte nossa do widget.

**Guilherme Malinski:** M.

**Luiz Morais:** Então aí vai ser com eles.

**Gustavo Akira Uekita:** Nossa, é, aí tem que ser com eles,

**Luiz Morais:** Acho só entregar e eles eles viram.

**Gustavo Akira Uekita:** né? Não se viram, né? A gente vai dar apoio,

**Luiz Morais:** É, no bom

**Gustavo Akira Uekita:** né?

**Luiz Morais:** sentido.

**Gustavo Akira Uekita:** Não, a gente não vai tacar assim: "O filho é seu agora e vá com Deus".

**Luiz Morais:** Bom

**Gustavo Akira Uekita:** Não. Sim, mas tecnicamente é por causa que se você for pensar nos contextos,

**Luiz Morais:** sentido.

**Gustavo Akira Uekita:** né, a gente tem a gente tem um contexto de widget, a gente tem que garantir que o widget funcione, mas não necessariamente que a gente tenha que colocar ele em todas as experiências, né?

  
  

### 00:02:42

  

**Gustavo Akira Uekita:** Os lead forms vão ter seus próprias configurações, etc. Então já foge um pouquinho da nossa alçada,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** pelo menos na minha visão,

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Eh, não concordo. No nos legados. Já estamos fazendo isso porque já temos o step e aí nós conseguimos com flag manual

**Gustavo Akira Uekita:** Isso faz

**Luiz Morais:** eh rodar um ou outro para testar.

**Gustavo Akira Uekita:** sentido.

**Luiz Morais:** Aí nesse daí tem que ver com eles como seria para poder testar em produção, né? Porque não tem nenhum fluxo que eles eles não aparecem na produção nem no fluxo de ainda,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** né? Não tem para

**Gustavo Akira Uekita:** Sim, não tem step. teria que fazer as configurações deles.

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** Eu acho que é uma é uma parte muito deles pra gente ficar, como se fala, gerenciando, né? Se nós teria que pedir aer também ia ficar meio engargado tanto para eles quanto pra gente. Bom dia, Eric.

**Erika Miwa Takahama:** Bom dia, Yeah.

**Luiz Morais:** Pra gente não ter que lidar com essas pra gente não ter que lidar com essas questões de orquestração, a gente poderia já partir para aquele shell lá do do que vai acessar direto via link, porque assim a gente vai conseguir testar com stage produção o edit e aí a

  
  

### 00:03:54

  

**Gustavo Akira Uekita:** Hum.

**Luiz Morais:** orquestração poderia ficar com ele, mas a gente testaria os

**Gustavo Akira Uekita:** É, mas aí a gente tem que ver a prioridade também, né? Porque a gente pode fazer isso para testar,

**Luiz Morais:** wids.

**Gustavo Akira Uekita:** esteja em pr, mas a gente também podia já adiantando comprovante de renda, né? Também depende muito do que que for mais urgente, porque assim,

**Guilherme Malinski:** Isso aí que vocês estão comentando, isso aí que vocês estão comentando é da do da atividade de emigrar lá para moner obviamente ele

**Gustavo Akira Uekita:** cara,

**Guilherme Malinski:** documentoscopia.

**Gustavo Akira Uekita:** não, a gente já tá falando dos comprovantes de renda e residência, que eu que eu é o seguinte, né? Porque a gente, como não tem nenhum step configurado por parte de orquestrador para aparecer o componente, a gente não consegue testar o componente já na esteira.

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** Isso não seria necessariamente uma parte nossa, né?

**Guilherme Malinski:** tá,

**Gustavo Akira Uekita:** Por causa que quem é responsável pelo pela parte de orquestração é orquestração e LAP. Ã,

**Erika Miwa Takahama:** Eu

**Guilherme Malinski:** tá,

**Gustavo Akira Uekita:** a gente consegue testar local.

  
  

### 00:04:58

  

**Gustavo Akira Uekita:** Eu já testei local todas as portas. Vou, eu já fiz um vídeo, já vou mandar para vocês depois.

**Erika Miwa Takahama:** ia pedir isso.

**Guilherme Malinski:** tá.

**Erika Miwa Takahama:** Ha.

**Gustavo Akira Uekita:** Eu vou mandar para vocês depois o vídeo mostrando tanto a parte desktop quanto a parte mobile. Mas isso já tá pronto, já já testei já. A grande questão é, como não tem nada, nenhum tipo de step no orquestrador, ã, importar em trust apps ia demandar um certo tempo por causa que a gente teria que gerar token, ã, verificar inconsistências entre React 18 e 17, ã, não vale tanto a pena. Então, ontem eu fiquei vendo essa parte, né, até conversei com o Henrique sobre isso, mas não vale muito a pena por causa desses tipo de inconsistência. Então, a gente tem duas opções. A gente pode conversar com o time de orquestração e eles falarem e eles fazerem essa parte, a gente ir ajudando eles durante esse desenvolvimento, né? a gente tá disposto a ajudar eles em qualquer situação que adversa que aparecer ou e a gente já começar a componente de de renda, né, ou qualquer coisa que venha em prioridade.

  
  

### 00:06:14

  

**Gustavo Akira Uekita:** E ou a gente pode tentar fazer a parte de orquestrações lá, que apesar de que eu acho que a gente não tem não deve fazer, tá, por uma questão de contextos e de pounders, mas aí fica a cá, aí a gente vê como equipe, né, o que que a gente pode fazer, qual o caminho que a gente vai seguir.

**Guilherme Malinski:** Nem dá se a gente fosse querer puxar o orquestrador por conta do tempo. A gente tem que finalizar de renda ainda,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá? Então não, eu eu acho que a sugestão é a melhor. A gente fala para eles lá que precisa implementar, testar e aí conforme for identificando qualquer problema, quebra no layout. Eu não não imagino o que que pode acontecer de de tão absurdo assim, né? Mas tudo que acontecer ali, aí a gente vai ajustando conforme for aparecendo, sabe? A demanda ali mesmo, porque tá bem curto prazo ali, a gente não consegue, sabe? até a gente aprender a mexer lá. Tem uma semana para acabar mais ou menos o mês já, né? Aí a gente adianta o de renda, tá?

**Luiz Morais:** Agora essa opção ficaria só com teste local, né?

  
  

### 00:07:14

  

**Guilherme Malinski:** É, não tem problema, eu acho não.

**Luiz Morais:** Não teria teste em stage, nem teste em produção.

**Gustavo Akira Uekita:** É, não teria não teria

**Luiz Morais:** A gente teria que fazer terminar esse esse wid, fazer o outro também. Se eles não terminassem isso durante antes da conclusão do segundo, a gente continuaria só com teste local, assumindo que pode ficar algum indébitozinho ali para ajustar,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** mas não seria grande coisa, né?

**Gustavo Akira Uekita:** O risco é bem é um risco bem pequeno, tá?

**Luiz Morais:** você consegue fazer todo o fluxo local aqui, no caso dos dos biometria,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** tem bloqueio do fornecedor aí que seria mais inviável fazer essa opção. Nesse caso aí fazendo todo o fluxo local pode ser melhor,

**Henrique Luiz Sousa:** Ja.

**Gustavo Akira Uekita:** SDK,

**Luiz Morais:** já que não tem impedimento, dá para fazer todo o fluxo local e fica apenas a questão do da comunicação de um callback quando a gente termina. coisas mínimas que não seria demoraria muito se precisasse a

**Gustavo Akira Uekita:** eu já testei até os callbacks,

**Luiz Morais:** gestão.

**Gustavo Akira Uekita:** na verdade. Cback local é um console de L. Então eu já consegui ver quem tá chamando STBC tudo

  
  

### 00:08:14

  

**Luiz Morais:** Então, beleza. É como ninguém tá usando ainda.

**Henrique Luiz Sousa:** Hum. Eh, eu acho que a gente pode seguir essa estratégia de já considerar como don com o a

**Gustavo Akira Uekita:** certinho.

**Henrique Luiz Sousa:** validação local que nós fizemos, mas a gente precisa ter o nosso microfrontend eh injetando esses componentes pra gente ter flexibilidade para fazer validações, tá? Então,

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** eh, imagina cada correção que a gente tenha que fazer ali no no nosso componente, a gente depender de criar uma esteira, criar um lead na esteira e passar por todas as etapas para chegar no nosso componente, não é não é viável,

**Gustavo Akira Uekita:** Ne,

**Henrique Luiz Sousa:** né? Eh,

**Luiz Morais:** Ah, perfetto.

**Henrique Luiz Sousa:** acaba que a gente vai perder muito tempo para conseguir fazer um uma validação e até mesmo pro de repente a gente precisa quer mostrar para outra para para outros times como que funciona facilidade, né, para para gerar e para validar. Então, eh, tudo bem na minha opinião, a gente seguir já pro de renda, até pelo tempo que a gente tem, mas talvez para biometria e documentoscopia a gente já precise desse caminho de ter na nossa no nosso MFE aqui a injeção, a ingestão desses componentes pra gente conseguir validade, né?

  
  

### 00:09:32

  

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Então a gente em paralelo já iria fazendo esse outro shell que a gente consegue bater direto

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** via link pro fim,

**Henrique Luiz Sousa:** Acho que a gente pode deixar ele pro fim, né? Vamos terminar primeiro.

**Luiz Morais:** né?

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Pro fim do de biometria e documentoscopia ou pro fim de renda e residência, porque o biometria essa semana encerra.

**Henrique Luiz Sousa:** pro fim da pro fim da do que a gente planejou agora para Q2, né? Então, eh, ele entraria ali,

**Luiz Morais:** Ah.

**Henrique Luiz Sousa:** a hora que você se liberar, você e o Thiago também, né, vão já entrar também no que tiver para pra gente fechar o quarter, né, e depois disso a gente pensa em ter o nosso no nosso

**Guilherme Malinski:** Ter

**Henrique Luiz Sousa:** MFE. Boa.

**Gustavo Akira Uekita:** Bora começar dele,

**Luiz Morais:** Respeito.

**Gustavo Akira Uekita:** pessoal.

**Henrique Luiz Sousa:** Bora.

**Gustavo Akira Uekita:** Vou compartilhar a tela aqui. Vocês estão vendo minha tela?

**Luiz Morais:** Sì.

**Gustavo Akira Uekita:** Boa, Thaago.

**Thiago Lobo Da Silva:** Opa, tá falando no mundo aqui. Boa.

  
  

### 00:10:49

  

**Thiago Lobo Da Silva:** Ontem eu passei um ajuste eh do da fonte da do título do Bidit ali, bem simples mesmo, bem tranquilo. Eh, e aproveitei para pegar uma tarefa da que a Eric colocou ali, né, da do footer, corrigiu o footer da das telas introdução. Exatamente. Da biometria, andamento já também devo abrir o per logo logo. Em paralelo, ontem o Luiz deu uma força bem grande ali. A gente conseguiu testar eh o MFE ali em staging e vamos continuar os testes hoje buscando testar em produção,

**Henrique Luiz Sousa:** Так.

**Thiago Lobo Da Silva:** né, isso pra gente conseguir finalizar esses cards também. E hoje também marquei uma agenda com pessoal, com com a e com Luiz, pra gente iniciar os testes aí do orquestrador de cotas.

**Henrique Luiz Sousa:** О.

**Gustavo Akira Uekita:** Boa, eh, Luí.

**Luiz Morais:** Boa. Ontem eu subi essa esse bootstrap e padronização do a questão de a e trust com padrão creditas usando o starter kit do AI factory. Eh, em paralelo também não anotei aí, mas já coloquei para rodar enquanto eu faço os testes do edit em document também. Vou abrir o PR e aparecer a a teskí.

  
  

### 00:12:35

  

**Luiz Morais:** Eh, sigo nesse de teste em stage do do wid e documentoscopia. Tô mandando, já mandei o segundo PR1, foi para liberar a questão do teste, que é uma situaçãozinha na CB e outro para ajuste de responsividade. Quando eu colocou lá, tinha tem mais ajuste, devido ter mais telas. Ah, tá inclusive fazendo outros comos aqui desse PR para poder subir ele também. Isso sobre o edit de documentoscopia. Ah, tô dando, tô fazendo perto com Thago nesse, em paralelo nesse teste do de biometria. Como ele falou ontem, nós precisamos fazer um outro reteste em stage porque precisamos subir uma flagzinha. Vou abrir um parênteses, vocês podem ocorrer com vocês aqui também.

**Henrique Luiz Sousa:** M.

**Luiz Morais:** tava antes com bloqueio para não rodar em produção, porque só tava liberado para testem stage. Só que a pipe parece que depois que faz o deploy, ela copia lá alguma coisa de produção e o ambiente de states passa a se comportar com algumas coisas de produção. É por isso a flag tava passando. Então vale eh lembrar desse ponto aí. Eh, então no geral é isso. Tô fazendo esses ajustes no edit de documentoscopia. Eu estimo que tá bem avançado, não vou cravar aí até a próxima dele eu termino porque a questão dos ajustes não tá impedindo de de eu ter chegado até o fluxo do final, mas acredito que vai terminar logo.

  
  

### 00:14:19

  

**Gustavo Akira Uekita:** Boa, Luiz. Obrigado. Eh, da minha parte eu

**Luiz Morais:** Desculpa aquira, lembrando que isso aí já é em stage,

**Gustavo Akira Uekita:** tô

**Luiz Morais:** viu pessoal? O teste local já rodou, já passou.

**Gustavo Akira Uekita:** boa. Da minha parte eu fiz, eu tô fazendo a validação dos trent stage, tá? Mas é tecnicamente é local, né? Eu tô só usando BFF em stage, então o BFF já foi validado. Ã, só o a questão local, só a questão do front end que não foi testada em stage. Então tecnicamente já meio uma caminha andada em stage. Eh, já tá tudo funcionando, tá tudo certinho. Eu vou mandar um colocar o anexar um vídeo na tarefa só para mostrar os dois designs. Vou mandar no grupo também screenshots do que eu consegui também por causa que tem uma a tela de polling, como ela não tá esperando nada no momento, ela é quase instantânea, então fica bem difícil de eu mandar um screenshot, mas eu vou tentar. H do da parte do Microsoft do kit pro topup é aditivo.

  
  

### 00:15:38

  

**Gustavo Akira Uekita:** Teve algumas questões lá que o Eduardo Costa falou que agora é o topup quitativo que eles estão fazendo. Então eu tô esperando novas eh, como se fala, novos direcionamentos em relação a essa tarefa. Eu vou deixar ele em blocked, mas basicamente eu tô esperando vocês vão deixar eu passar esse PR ou vocês vão deixar passar o PR só quando tiver o queitativo também,

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** tá bom? Eh, eu também já mandei o nosso o eu já vdur do da parte da política. Já fiz a parte também, já confirmei com o Marcelo também as informações e já mandei pro grupo lá no grupo o Spike ou o Spike final. Vou mandar também no Protech daqui a pouquinho. Beleza? Aí todo mundo dando OK, eu começo a colocar as as tarefas no gira e aí a gente vê prioridade, né? Mas eu acho que é comprovante de terminar as telas de renda e depois fazer a parte da política. Ou a gente pode paralizar também, fazer a política barra comprovante de renda. Aí a gente vê como tá a

**Luiz Morais:** de renda vai usar a política.

**Gustavo Akira Uekita:** disponibilizade.

  
  

### 00:17:04

  

**Luiz Morais:** Então pode ser melhor a gente fazer logo a política.

**Gustavo Akira Uekita:** É tanto renda quanto residência vai deve ser dependente no final da política,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** né? Então a gente pode fazer os paralelos, né? por causa que o front end não vai ter não vai ter impacto entre aspas, né, né, na política. A política não vai impactar o frontend, mas no caso a gente tem que terminar para terminalizar, finalizar, né,

**Guilherme Malinski:** Pode falar Henrique primeiro.

**Gustavo Akira Uekita:** F5.

**Henrique Luiz Sousa:** Tá, já é só para reagir em cima desse tema mesmo. Eh, a política não tá pronta ainda do lado de lado da transúion e e motores, né? Então, eu acho que vale a gente olhar primeiro pro paraas telas do comprovante e aí depois disso a gente olha paraa política. Eh, só talvez a hora que alguém ficar disponível a gente possa dar uma pensada aí se vale paralelizar junto com a Kira ou se a gente puxar essa frente também. Boa.

**Gustavo Akira Uekita:** Oh.

**Henrique Luiz Sousa:** Fala aí

**Luiz Morais:** Ne.

**Guilherme Malinski:** É, eu ia comentar justamente isso que você falou já te desse pra gente puxar a criação das telas

  
  

### 00:18:17

  

**Henrique Luiz Sousa:** aqui.

**Guilherme Malinski:** primeiro para deixar pronto, que daí depois a gente fizer essa integração lá com a política, porque ainda não foi feito o driver lá na Transúnion, tá? Eh, e aí aqui já é pós dele já, né? Eh, eu ia fazer uma sugestão.

**Gustavo Akira Uekita:** Ja.

**Guilherme Malinski:** Eh, hoje o Henrique, se desse pra gente trocar de retrospectiva para planing de trusth, daí já daria para trazer a de renda aqui pra galera, tá? a para fazer a explicação de como que seria as telinhas de renda,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** passar aqui pra galera o o refinamento de negócio para já ficar pronto para puxar uma spike ali. E aí também eu já ia deixar pronta do backoffice ali também, que é outra que a gente puxaria. E outra coisa que eu ia jogar aqui pra gente ver é a gente acha que o completo, o pacote completo de renda e residência mais a política, ele escorrega até o próximo mês? Acho que sim, né? Acho que a gente não termina até o fim do mês,

**Henrique Luiz Sousa:** Acho que se escorregar é porque por causa da política,

**Guilherme Malinski:** tá?

  
  

### 00:19:25

  

**Henrique Luiz Sousa:** viu?

**Guilherme Malinski:** Porque daí eu já vou alinhando lá com a Tati que a gente consegue finalizar a criação dos

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** componentes de todas as telas, tudo bonitinho, até o fim do mês. Aí a gente corre para isso. E a política eu vou falar que ela vai dar uma escorregada porque ela tem toda, enfim, tem que solicitar para transunion, tem que risco se envolver para criar as regras. Eu já cutuquei a Bruna também, que ela que vai criar as regras para alto, ela já ir montando para ficar pronta. E aí eu comento com ela ali, pego um prazo com a Bruna e com a Adriele lá, time de risco, né, de quanto tempo demoraria para tudo ficar pronto esse pacotão,

**Henrique Luiz Sousa:** Uhum. Tá.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** Ô, ô, ô, Gui, acho que vale a gente usar aquela trad que a Adrielle abriu sobre a aquele canal,

**Guilherme Malinski:** Tá bom.

**Henrique Luiz Sousa:** acho que foi canal, né?

**Guilherme Malinski:** Aquele temporário lá,

**Henrique Luiz Sousa:** sobre a criação.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** Tá.

  
  

### 00:20:11

  

**Henrique Luiz Sousa:** e a gente já ir falando com todo mundo ali para tentar ver se a gente consegue encaixar nesse quarter ainda.

**Guilherme Malinski:** Tá bom. Beleza.

**Erika Miwa Takahama:** Eh, mas dúvida, mas mesmo assim entregando esses dois ainda não vai dar para deixar no ar, né? Porque eh tem o backoffice ainda. Tá

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** É, na

**Gustavo Akira Uekita:** mesmo entregando os dois, tem a política ainda.

**Erika Miwa Takahama:** não,

**Guilherme Malinski:** verdade

**Erika Miwa Takahama:** mas entregando o componente e a política ainda vai faltar o backoffice. Eu acho que sem isso não tem como a gente soltar. Tem

**Guilherme Malinski:** é pior que mesmo aprovado vai ter que ter um double check ali no início

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** do É,

**Erika Miwa Takahama:** renda principalmente, né? Talvez residência.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** também não, porque lembra lá que e se eu precisar trocar o endereço, né, do comprovante de residência e nem tem isso pronto lá também, né? Isso daí é um outro problemão aí, né, cara? Por mais que eu valide que o comprovante de residência tá certinho e por mais que o CR seja 100% para extrair os dados, não tem edição lá no portal, né, que a galera desriorizou isso, né?

  
  

### 00:21:13

  

**Guilherme Malinski:** Então, cara,

**Erika Miwa Takahama:** Eu não sei se tem como alterar no base de eh base do

**Guilherme Malinski:** eu não faço é visualizador de

**Erika Miwa Takahama:** cliente, não, base de cliente é onde fica a person,

**Guilherme Malinski:** lado

**Erika Miwa Takahama:** porque esse dado é da person, né? Eu não sei se lá tem como editar.

**Guilherme Malinski:** também.

**Gustavo Akira Uekita:** Também não sei.

**Guilherme Malinski:** Sei.

**Erika Miwa Takahama:** Posso tentar ver aqui uma um exemplo na

**Guilherme Malinski:** E aí,

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** outra dúvida,

**Erika Miwa Takahama:** Eu

**Guilherme Malinski:** eh, eu não sei nem se seria o componente de Trust fazendo esse preenchimento também, né? Eu acho,

**Erika Miwa Takahama:** acho que não.

**Henrique Luiz Sousa:** Preencher o que na

**Erika Miwa Takahama:** No.

**Guilherme Malinski:** tipo assim,

**Henrique Luiz Sousa:** person.

**Guilherme Malinski:** o que que qual que seria o comportamento, tá? A gente pega o comprovante de endereço, valida ele anti fraude,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** não tem nenhum tipo de fraude, a gente pede um OCR,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** extrai os dados. Esses dados pra gente poder gerar um contrato,

  
  

### 00:22:05

  

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** vincular a Gravam lá com o fundo e com Acreditas, a gente precisa que esse endereço esteja bem certinho de acordo com o mais atualizado que o cliente enviou,

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** que é o do comprovante que ele me enviou ali de residência. E aí precisaria preencher isso em algum lugar. Era para ser no backofice, mas eles despriorizaram lá a edição dentro do backofice para preencher essa informação. E aí a sugestão da Erica era preencher direto lá em personado desse cliente sobre o endereço. Só que esse preenchimento é de trust porque a gente disponibiliza os dados e a BU que utiliza, né? Pu assim,

**Henrique Luiz Sousa:** Eh, acho que a gente pode seguir uma linha semelhante ao que acontece hoje na biometria,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** né? Então, a gente emite um evento que concluiu do nosso lado. Personaliza o endereço do lado de lá, por exemplo, né? Ah,

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** agora tem que validar de repente se é um requisito mesmo atualizar com comprovante, porque quando ele iniciou lá no lead, ele não informou o endereço dele já.

  
  

### 00:23:09

  

**Henrique Luiz Sousa:** Então,

**Guilherme Malinski:** ele informa

**Henrique Luiz Sousa:** se ele informa se se ele informou não deveria ser validado,

**Guilherme Malinski:** só

**Henrique Luiz Sousa:** na verdade, falar: "Ó, o comprovante que você tá informando não bate com o endereço que você informou no lead, alguma coisa assim.

**Guilherme Malinski:** é normalmente, tipo, em em alguns desses cenários ali, a galera vê que tem divergência e pede um novo, mas normalmente muda pouco, sabe? Muda tipo o número da casa,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** alguma coisa do tipo, sabe? E aí ele segue então que tá no

**Henrique Luiz Sousa:** Entendi. Entendi. Entendi.

**Guilherme Malinski:** endereço.

**Henrique Luiz Sousa:** Que uma das premissas da person é que o dado seja atualizado com o input do usuário, né?

**Guilherme Malinski:** Isso é

**Henrique Luiz Sousa:** E o input dele foi o que ele preencheu no lead e não o comprovante.

**Guilherme Malinski:** f\*\*\*.

**Henrique Luiz Sousa:** Acho que vale a gente validar esse conceito com o Aurélio também.

**Guilherme Malinski:** É, eu até falei pro Aurélio que hoje a galera faz isso a loucura lá em formalização, sabe?

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Eles pegam o que tá no comprovante e bota nem fala com o cliente de novo,

  
  

### 00:23:59

  

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** sabe?

**Henrique Luiz Sousa:** Mas aí tem um consultor que fez e tem um log da atuação do consultor, né, que é a tudo que acontece lá na person tem um tracking ali, né, do que tá acontecendo,

**Guilherme Malinski:** Tem, tem, tem sim. Acho que foi um um analista ali que preencheu.

**Henrique Luiz Sousa:** tá? É.

**Erika Miwa Takahama:** Eh,

**Guilherme Malinski:** É.

**Erika Miwa Takahama:** só o meu ponto aqui, acho que eu não tinha pensado em atualizar automaticamente Person também, tá? Eu eh fiquei pensando no caso manual que vai cair ali pra formalização, analisar o comprovante, viu que tava errado e a pessoa entrou na na base de clientes personou ela mesma,

**Guilherme Malinski:** A pessoa cliente.

**Erika Miwa Takahama:** não o analista de

**Luiz Morais:** Eu

**Erika Miwa Takahama:** formalização.

**Guilherme Malinski:** Entendi. É, pode dar também.

**Erika Miwa Takahama:** É, eu tô aqui com a base de cliente aberta, só que o meu lead não tem endereço para eu tentar editar,

**Guilherme Malinski:** Eu

**Erika Miwa Takahama:** só tem como adicionar. Eh, alguém tem leading staging que queira me

**Luiz Morais:** posso criar Tá.

**Erika Miwa Takahama:** passar?

  
  

### 00:25:02

  

**Luiz Morais:** Posso criar?

**Guilherme Malinski:** tenho de prod o shake lá. Serve?

**Erika Miwa Takahama:** Pode ser também de

**Guilherme Malinski:** O shake é meu.

**Erika Miwa Takahama:** prodo.

**Guilherme Malinski:** Vou pegar aqui para você. Você precisa do quê?

**Luiz Morais:** rapidinho.

**Guilherme Malinski:** Do CPF dele. Vou mandar aí.

**Erika Miwa Takahama:** Você tem um endereço cadastrado?

**Guilherme Malinski:** Tenho, tá pago já esse ladito. Será que tem problema?

**Erika Miwa Takahama:** Acho que

**Guilherme Malinski:** Tá.

**Erika Miwa Takahama:** não.

**Guilherme Malinski:** Pera aí que minha VPN caiu. Ped, eu te mando aí no seu slide.

**Erika Miwa Takahama:** Tá beleza.

**Guilherme Malinski:** Beleza? Então, só para refinar. Então se der do que daí a gente troca de retrospectiva para planing hoje à tarde ali a

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** gente beleza.

**Henrique Luiz Sousa:** Vou ajustar.

**Guilherme Malinski:** A gente pode, eu troco então se precisar,

**Henrique Luiz Sousa:** Hum. Eu vou fazer o seguinte,

**Guilherme Malinski:** não precisa nem preocupar não.

**Henrique Luiz Sousa:** eu vou eu vou trazer a a plano a retrospectiva pro para pro para

  
  

### 00:25:51

  

**Guilherme Malinski:** Tá show,

**Henrique Luiz Sousa:** horário ali da planing pra gente boa.

**Guilherme Malinski:** pode ser. Beleza, maravilha.

**Henrique Luiz Sousa:** Ja.

**Guilherme Malinski:** É, aí eu trago renda e já trago o backoffice ali, tá? Daí a gente deixa o backoffice ali para assim que a gente finalizar a renda, residência, o pacotão todo, biometria e documentoscopia. Assim que a gente acabar de migrar aí a gente pode começar a olhar ali pro backofice, tá? E aí o backfice provavelmente ele vai cair. Então eu vou falar com a Tati ali, tá? Porque tem bastante coisa lá dentro para olhar. A gente vai ter que descobrir o que tem que fazer também. Então eu vou comentar com ela aqui mais umas que vai ter que vir a spike primeiro, mas eu vou alinhar lá com ela lá que vai dar uma atrasadinha no sp. Beleza. Mudou muita coisa do backofice também atrapalhou um pouco, mas boa.

**Gustavo Akira Uekita:** Mais algum ponto,

**Luiz Morais:** Pessoal,

**Gustavo Akira Uekita:** pessoal?

**Luiz Morais:** eu tava falando que o lead de stage dava bastante trabalho. Ele continua dando, se a gente vai pelo caminho natural, pelo lapito.

  
  

### 00:26:56

  

**Luiz Morais:** Normalmente agora tá depois de pronto tá de 30 segundos a 1 minuto até a gente chegar na nossa primeira tela que é de documentoscopia. Só os documento vai para de biometria que antes tem três telinhas. Uma é de preencher cadastro, CPF, nome, endereço, demora mais. A outra placa do veículo,

**Henrique Luiz Sousa:** M.

**Luiz Morais:** essas coisas. E a terceira é só basicamente clicar lá a opção e o salário que ele quer. Então tá mais ou menos aí de 30 segundos a 1 minuto.

**Guilherme Malinski:** Так.

**Luiz Morais:** Mas usando o lápis de pedito que ele já preenche muitas coisas para você. pelo fluxo normal pode até ter impedimento devido regrinhas lá, por exemplo, CPF tem que começar com nove, viu? A idade acima de 50 anos,

**Gustavo Akira Uekita:** Famosas

**Luiz Morais:** mas pelo laptop dia ho já tá bem rápido. Agora tem vez que 30 segundos,

**Gustavo Akira Uekita:** mortes.

**Luiz Morais:** quando você faz um segunda vez, ele já pega um cash, então já preenche automaticamente. Às vezes 30 segundos você já tá na nossa tela. apareceu lá embaixo de document também antes de entrar eu tinha mandado o prompt deixei o Claudinho trabalhando e ele já criou a tesque e o PR lá embaixo aí que acho que isso vou realizar na próxima deleção.

  
  

### 00:28:15

  

**Gustavo Akira Uekita:** Ah, subiram uma versão do Spring Authentication L document também que eu vi que o Aurélio e o Eduardo fizeram essa mant Bom, pessoal, mais algum ponto?

**Guilherme Malinski:** Só tudo

**Gustavo Akira Uekita:** Só tudo isso, né,

**Guilherme Malinski:** isso?

**Gustavo Akira Uekita:** pessoal? Só quase

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** tudo.

**Erika Miwa Takahama:** Gui, você pode ficar mais um pouquinho rapidinho.

**Guilherme Malinski:** Posso, posso sim.

**Gustavo Akira Uekita:** Valeu, pessoal.

**Erika Miwa Takahama:** Valeu,

**Gustavo Akira Uekita:** Bom dia.

**Guilherme Malinski:** Valeu,

**Gustavo Akira Uekita:** Um bom almoço.

**Guilherme Malinski:** galera. Bom dia,

**Henrique Luiz Sousa:** Valeu, gente.

**Erika Miwa Takahama:** pessoal.

**Luiz Morais:** Bom dia, pessoal.

**Guilherme Malinski:** hein?

**Erika Miwa Takahama:** Ai, não aguento mais. Eh, outro ponto sobre o Beóci, tava falando ontem com Renan, galera lá de orquestação. Ai, tá um saco. Eh, deixa eu compartilhar minha tela aqui.

**Guilherme Malinski:** Mudou alguma coisa?

**Erika Miwa Takahama:** Uhum.

**Guilherme Malinski:** Nossa, ainda bem que a gente nem puxou para fazer, cara.

  
  

### 00:29:12

  

**Guilherme Malinski:** Porque se imagina se puxa e ser uma um saco ficar arrumando isso aí, galera.

**Erika Miwa Takahama:** c\*\*\*\*\*\*,

**Guilherme Malinski:** né,

**Erika Miwa Takahama:** essa galera tá ai,

**Guilherme Malinski:** mano?

**Erika Miwa Takahama:** tá f\*\*\*-se.

**Guilherme Malinski:** É porque, ó,

**Erika Miwa Takahama:** Tá

**Guilherme Malinski:** eu eh o que é isso que eu ia falar, a galera achou que,

**Erika Miwa Takahama:** tudo.

**Guilherme Malinski:** mano, é muito tipo, ah, é o componente tem que fazer isso, a gente faz só orqu. Não é assim não, mano. Tem muita regra de negócio aí, mano.

**Erika Miwa Takahama:** Não, mas

**Guilherme Malinski:** Você vai ver, mano, já vou te assustar.

**Erika Miwa Takahama:** o

**Guilherme Malinski:** Você vai ver quando for esse Q3 com consultor, mano, vai virar uma meleca isso aí.

**Erika Miwa Takahama:** não. E a Tati tá louca assim, porque aquela pandemia que ela criou lá, é, ela tá achando que vai ser fácil fazer aquilo assim, tipo, incluir as coisas de consultor assim.

**Guilherme Malinski:** Não é,

**Erika Miwa Takahama:** Aí eu falei: "Tá, você tá acelerando, colocando as coisas na frente assim.

  
  

### 00:29:53

  

**Guilherme Malinski:** é,

**Erika Miwa Takahama:** Ai, me

**Guilherme Malinski:** tinha que ter focado primeiro em alto serviço, só formalização,

**Erika Miwa Takahama:** estrancei.

**Guilherme Malinski:** tinha que esquecer que tem consultor. Quando chega o consultor, aí a gente vê se formalização tá certinho, o consultor é só o só para complementar, porque a gente já não quer substituir com IA,

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** tá ligado? É só o básico,

**Erika Miwa Takahama:** é. Então ai a galera tá começando a discutir o suprutor no meio das conversas aí

**Guilherme Malinski:** não tem que ficar é

**Erika Miwa Takahama:** confunde aí Renan acha que é consultor,

**Guilherme Malinski:** é do formalização.

**Erika Miwa Takahama:** mas é tudo formalização aquela planilha por enquanto.

**Guilherme Malinski:** Isso é

**Erika Miwa Takahama:** A galera tá tudo louca e aí explicar para eles isso,

**Guilherme Malinski:** melhor

**Erika Miwa Takahama:** tipo 20 vezes já não aguento mais. Ai eu preciso de férias.

**Guilherme Malinski:** é,

**Erika Miwa Takahama:** Eh,

**Guilherme Malinski:** eu posso tirar as minhas,

**Erika Miwa Takahama:** rolou.

**Guilherme Malinski:** hein? Falando nisso, eu tenho que marcar.

  
  

### 00:30:33

  

**Erika Miwa Takahama:** Ai meu Deus,

**Guilherme Malinski:** Eu vou marcar só ano que vem.

**Erika Miwa Takahama:** ano que vem.

**Guilherme Malinski:** Vouer,

**Erika Miwa Takahama:** Nossa,

**Guilherme Malinski:** acho. Não,

**Erika Miwa Takahama:** tira esse ano.

**Guilherme Malinski:** não consigo, mano. Tô ansioso. Tem muita coisa. Não tenho, eu não tenho o que três fechado e nem que nem não tenho que três fechado para para trabalhar,

**Erika Miwa Takahama:** Você vai,

**Guilherme Malinski:** né? Tá

**Erika Miwa Takahama:** você vai surtar se você não descansar também.

**Guilherme Malinski:** bom.

**Erika Miwa Takahama:** Tá tá tá pegado esse esse esse ano.

**Guilherme Malinski:** A pegada

**Erika Miwa Takahama:** Nossa. Eh, que que eu ia comentar?

**Guilherme Malinski:** mesmo.

**Erika Miwa Takahama:** Ontem rolou um refinamento com orquestração e a galera de orquestração agora tá puxando a parte de vistoria desse backoffice porque juntou com os anassets, né? Eu não tava nesse refinamento e aí o Gustavo,

**Guilherme Malinski:** Tá.

**Erika Miwa Takahama:** em vez de perguntar para mim perguntou pro Renan. O Renan começou a responder algumas coisas lá e aí ele trouxe para mim ontem um ponto de, sabe esse comportamento que a gente fez de selecionar o motivo e preencher um comentário.

  
  

### 00:31:28

  

**Erika Miwa Takahama:** Eh, ele falou pro Gustavo que isso não existe,

**Guilherme Malinski:** M.

**Erika Miwa Takahama:** que não era para preencher o comentário automaticamente depois que selecionou o motivo. Eh, um ponto que o Renan trouxe de porque talvez não faça sentido ter esse autopreenchimento, é porque a gente não vai mostrar mais esse essa nota na e essa esse comentário na notas, né? como não vai ter esse comentário na nota, será que faz sentido ter esse autopreenchimento ou não? Aí eu não soube responder na hora, então eu falei, vou validar com formalização. Eu mandei lá no canal, eu acho que você não tá nesse porque é de vistoria em específico. Eh, mas eu queria validar contigo se você acha que para pros nossos componentes, das nossas tarefas, isso não vai impactar em alguma coisa.

**Guilherme Malinski:** Sabe por que tem que exibir? Pro analista se encontrar qual que é o motivo que ele vai usar, que a gente chegou lá e mudou todos os nomes de todos os motivos, entendeu? É por isso eles têm que entender qual que é o motivo do refluxo que eles estão fazendo e o que que teria que ser

**Erika Miwa Takahama:** Nossa, rolou um papo sobre isso também.

  
  

### 00:32:25

  

**Guilherme Malinski:** feito.

**Erika Miwa Takahama:** E aí eu falei pro Aurélio, não, a galera

**Guilherme Malinski:** É, não é porque a gente trocou, tá ligado, todos os nomes.

**Erika Miwa Takahama:** sabe,

**Guilherme Malinski:** A gente trocou tudo. Eu pedi pro pro Cláudio fazer uma sugestão com base na descrição lá naquela de nome sugerido, sabe? Para não ficar repetivo, porque a Thaís colocou igual, tal, e aí eu validei com ela,

**Erika Miwa Takahama:** é pior que eu tava até vendo de renda,

**Guilherme Malinski:** ela gostou. Mas é por isso,

**Erika Miwa Takahama:** eu acho que a gente tem que fazer isso também, porque acho que a galera colocou alguns outros motivos lá e tá tudo documento inválido.

**Guilherme Malinski:** tá? Tá bom. Eu eu dou um tapa ali depois, não tem problema. Eh, mas é por isso, sabe,

**Erika Miwa Takahama:** Como é que eu não aceit?

**Guilherme Malinski:** para eles se encontrarem e identificarem o que que precisa ser feito.

**Erika Miwa Takahama:** É verdade.

**Guilherme Malinski:** É mais por isso.

**Erika Miwa Takahama:** O

**Guilherme Malinski:** E o grande motivo de tá esse escreva

**Erika Miwa Takahama:** Aurélio

  
  

### 00:33:12

  

**Guilherme Malinski:** aqui. Ah, dá para tirar o escrevo aqui também depois, né? Pera aí.

**Erika Miwa Takahama:** é porque esse aqui é um campo de texto, então essa aqui é a label dele.

**Guilherme Malinski:** Ah,

**Erika Miwa Takahama:** Dá para colocar tipo só comentário aqui e aí tirar

**Guilherme Malinski:** tá. Eh, aí, tipo, a por que que a gente fez desse jeito também, tá ligado?

**Erika Miwa Takahama:** isso

**Guilherme Malinski:** Para ajudar a orquestração, pô, para ter o comentário do que que teria que fazer com esse com esse refluxo, entendeu? Pô, já tá escrito ali que é solicitar pro cliente um novo, entendeu? Ele pega esse coment esse, esse motivo, entende o comentário, consegue dar um refluxo na hub, entendeu?

**Erika Miwa Takahama:** é que eu acho que eu a galera tá pensando de uma forma diferente lá em

**Guilherme Malinski:** Nossa, gente, mas eu fale tipo isso,

**Erika Miwa Takahama:** orquestração.

**Guilherme Malinski:** isso que é estranho porque eu falei, mano, eu falei com a Tati várias vezes na na reunião lá que que a gente

**Erika Miwa Takahama:** Negócio, eu acho que é mais fácil falar com o Renan isso agora,

**Guilherme Malinski:** tem,

  
  

### 00:34:04

  

**Erika Miwa Takahama:** porque o Renan tá meio que na frente disso com o Renato.

**Guilherme Malinski:** tá?

**Erika Miwa Takahama:** Eh, é, não sei, mas eu concordo. Eu tinha esquecido que a gente mudou os nomes. Tem isso. A o a sugestão do Aurélio era de quando tiver aqui o motivo tivesse uma explicação sobre o que que é esse motivo que ele tá selecionando. Só que eu falei para ele que tipo, ah, formalização, sabe, tipo on board, né? Quando você entra, você tem uma lista, deve ter uma explicação sobre que que é cada motivo. Eh, mas também aqui a visualização é ficar infernal assim com uma descrição. Se eu for colocar tipo veículo terceiro diagonal e o que que é isso aqui? Nossa,

**Guilherme Malinski:** Eu

**Erika Miwa Takahama:** vai ficar enorme e muito fácil de errar, né, de selecionar o errado aqui. Eh, então pode ser um argumento paraa gente tentar manter mesmo esse comportamento.

**Guilherme Malinski:** vou ter que não o Ren não tem uma agenda, cara. Eu ia marcar uma agenda com ele para fazer um alinhamento geral, cara, do por que tá assim, sabe?

  
  

### 00:35:03

  

**Erika Miwa Takahama:** É.

**Guilherme Malinski:** É que eu tenho muito contexto de alta, por isso que eu tô fazendo assim, né? Mas p\*\*\*, aí isso que eu já tô enxugando o máximo que dá para não ficar igual a

**Erika Miwa Takahama:** É isso.

**Guilherme Malinski:** MDA, entendeu?

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** Senão ia ser hashtag aí ainda,

**Erika Miwa Takahama:** então,

**Guilherme Malinski:** hein?

**Erika Miwa Takahama:** eh, ah, esse é outro ponto. A gente tirou hashtag. Hasag, né? Tem algum motivo pelo qual eles colocaram?

**Guilherme Malinski:** Tiramos

**Erika Miwa Takahama:** Porque galera lá tá colocando algumas com hashtag de vistoria, por

**Guilherme Malinski:** a hashtag era para marcação antes, tipo, isso foi o time de BP que criou essa extensão no Google Chrome com hashtag,

**Erika Miwa Takahama:** exemplo.

**Guilherme Malinski:** no qual caso eu precise tabular quantas hashtags estão tendo um refluxo, eu consigo criar um dash a partir da hashtag com o nome igualzinho tá na hashtag. Entendeu?

**Erika Miwa Takahama:** E a gente não precisaria mais disso.

**Guilherme Malinski:** Assim, não,

**Erika Miwa Takahama:** Então,

**Guilherme Malinski:** porque como a gente vai ter o selecione um motivo como um uma informação salva na LAP,

**Erika Miwa Takahama:** tá,

**Guilherme Malinski:** a gente consegue criar um dash depois para eles a partir da informação salva no

**Erika Miwa Takahama:** tá?

**Guilherme Malinski:** banco,

**Erika Miwa Takahama:** Então eu já vou tirar as hashtag aqui porque o de de vistoria a acho que a Thaís deixou desse jeito e aí eu tenho medo da galera que já tá colocando esses motivos lá

**Guilherme Malinski:** tá?

**Erika Miwa Takahama:** no repositório já começar a colocar errado. Так.

**Guilherme Malinski:** Tá.

  
  

### A transcrição foi encerrada após 00:36:21

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
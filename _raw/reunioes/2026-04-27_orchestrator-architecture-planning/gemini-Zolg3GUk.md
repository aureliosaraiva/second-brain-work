# ð Observações  

 abr. 27, 2026

## \[Orchestrator/Architecture\] Planning

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [\[Orchestrator/Architecture\] Planning](https://calendar.google.com/calendar/event?eid=NHR0ajJvdmxkZmtiMGRqNmM2ZmFnam1mbm1fMjAyNjA0MjdUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JiQa2-XqlrPIEtd4je05HzXmQSNBNoDoB-MZolg3GUk/edit?usp=drive_web&tab=t.na04n6du0atn) 

  
  

### Resumo

O fluxo de fallback foi definido para reintegrar leads interrompidos na esteira antiga visando aumentar a elegibilidade de clientes com menor impacto na originação.  
  
**Definição do Fluxo de Fallback**  
Foi estabelecido o fluxo de fallback para leads interrompidos, fazendo-os retornar ao início da esteira antiga, pois não haverá integração para consultar o progresso anterior. Este mecanismo serve para leads que caíram na "zona cinzenta" ou sofreram "refluxo" no processo da esteira nova.  
  
**Rejeição de Customização na Esteira Antiga**  
A proposta de atualizar o histórico na esteira antiga via API para evitar que o cliente preenchesse tudo do zero foi rejeitada. A equipe concordou em priorizar a simplificação, decidindo que a nova esteira apenas criará uma mensagem no MDO com um link para o portal de operações.  
  
**Comunicação e Reinserção do Lead**  
Qualquer situação não resolúvel na nova esteira, como a necessidade de mesa de crédito, será enviada para a esteira atual via fallback. O cliente receberá uma comunicação por e-mail ou WhatsApp, informando que ele terá que passar pela análise de crédito novamente.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Mapear Refluxos: Mapear todos os cenários possíveis de refluxo na esteira nova. Detalhar os problemas de Grayzone ou outros erros que exigem fallback.
  - \[Tatiana Nogueira\] Consultar Raul: Verificar com Raul a melhor abordagem para a tela de negativa. Definir se o cliente deve ver a negativa na hora ou apenas receber comunicação posterior por e-mail.
  - \[Renan Santos\] Agendar Reunião: Encontrar horário para agendar próxima rodada de discussão. Focar em fechar a visão de negócio, esclarecendo dúvidas sobre redirecionamento e alterações front-end.
  - \[Renan Santos\] Abrir Spike: Abrir a spike para solução de redirecionamento para a esteira antiga. Delegar a tarefa na reunião diária de amanhã.

  
  

### Detalhes

  - **\*\*Retomada de \*leads\* interrompidos e fluxo de \*fallback\*\*\***: A discussão começou sobre como retomar os \*leads\* que tiveram seu processo interrompido e foram congelados, sugerindo que eles sejam reiniciados seguindo a esteira anterior \[i\]. O conceito foi formalizado como um fluxo de \*fallback\* para evitar a perda de \*leads\* que não puderam ser processados na nova esteira por razões não tratáveis, fazendo-os retornar à esteira antiga \[ii\]. O objetivo é que esses \*leads\* sigam pela esteira antiga para completar o processo \[ii\].
  - **Processo de retorno à esteira antiga (atual)**: Foi estabelecido que os \*leads\* retornarão ao início da esteira antiga, independentemente da etapa em que pararam na esteira nova \[iii\]. Essa abordagem é necessária porque a equipe não planeja criar um fluxo de dados para a esteira antiga consultar o progresso, nem imputar dados na estrutura antiga \[iii\].
  - **\*\*Contextualização de negócio do fluxo de \*fallback\*\*\***: O fluxo de \*fallback\* foi proposto porque a integração completa entre as duas esteiras (nova e antiga) ainda não é possível, já que o desenvolvimento é evolutivo \[iv\]. O objetivo do \*fallback\* é aumentar o número de \*leads\* elegíveis para a nova esteira sem impactar a originação \[iv, xiii\].
  - **\*\*Critérios de elegibilidade para o \*fallback\*\*\***: Um \*lead\* será elegível para o \*fallback\* se cair em uma "zona cinzenta" (\*greyzone\*), não for considerado "perfil ouro", ou tiver qualquer "refluxo" (erro ou problema) durante o processo na nova esteira, como falha na biometria ou na documentoscopia \[iv, viii\]. Se um \*lead\* for elegível ao \*fallback\*, ele será descartado da nova esteira e um novo \*lead\* será criado do zero na esteira atual \[v\].
  - **Experiência do cliente ao ser descartado e redirecionado**: Ao ser descartado, o sistema atualizará o LAP como \*discarded\*, o que normalmente levaria à tela de proposta não aprovada \[vi, vii\]. Foi discutido que o cliente provavelmente receberá uma comunicação por e-mail informando que o processo não deu certo e que eles serão encaminhados para a esteira atual, para evitar confusão sobre o que aconteceu \[vi, vii, xliv\].
  - **Dúvidas sobre a elegibilidade e definição de "refluxo"**: Foi levantada uma confusão sobre a lógica condicional do fluxograma de elegibilidade, que precisou ser corrigida, com a lógica invertida \[viii, xvii\]. O grupo também concluiu que as causas de "refluxo" precisavam ser melhor detalhadas para que a equipe técnica pudesse definir claramente quando um \*lead\* deveria ser descartado para o \*fallback\* \[ix\].
  - **Lógica de descarte na nova esteira versus resolução na esteira atual**: Foi decidido que qualquer situação que exigisse a intervenção de um consultor ou que não pudesse ser resolvida na experiência de autoatendimento da nova esteira seria enviada para a esteira atual via \*fallback\* \[x, xi\]. Exemplos incluem \*Grey Zone\*, que exigiria uma mesa de crédito, ou necessidade de vistoria, componentes que existem na esteira atual, mas não na nova \[xi\].
  - **Preocupações com o retorno do cliente ao início do processo**: Foi reconhecido que os clientes que avançaram muito na esteira nova (por exemplo, biometria, documentoscopia) sentirão o impacto de terem que reiniciar o processo na esteira atual \[xix\]. A equipe de negócio planeja acompanhar métricas para garantir que o \*fallback\* não impacte negativamente a originação, comparando as taxas de perda com o volume de transbordo atual \[xix\].
  - **\*\*Criação e atendimento do \*lead\* na esteira atual\*\***: O \*lead\* será criado automaticamente no MDO (Mesa de Operações) e cairá para a equipe comercial na esteira do consultor, onde passará por uma nova análise de crédito \[xx\]. A equipe comercial será orientada a acessar o portal de operações para reaproveitar todos os dados e documentos do \*lead\* que forem possíveis \[xx, xxi\].
  - **Proposta para evitar o preenchimento do zero (e sua rejeição)**: Mateus Alcova propôs que, ao ser elegível para o \*fallback\*, o cliente visse uma tela de análise manual, e o sistema atualizasse o histórico dele na esteira antiga via API, evitando que o cliente tivesse que preencher tudo do zero \[xxii\]. Essa proposta foi rejeitada, pois exigiria desenvolver customizações e integrações complexas para a esteira atual, que está programada para ser descontinuada \[xxii, xxiii\].
  - **\*\*Simplificação da regra de elegibilidade para o \*fallback\*\*\***: Tatiana Nogueira sugeriu simplificar a regra de elegibilidade, focando em enviar para o \*fallback\* todos os \*leads\* que a equipe estaria descartando hoje na nova esteira, exceto aqueles que realmente não têm solução, como negação de crédito \[xiii, xiv\]. A regra de \*fallback\* precisa ser adaptável para se ajustar conforme a nova esteira amadurecer e mais perfis de clientes forem incluídos \[xiv\].
  - **Definição de nomenclatura para as esteiras e o fluxo**: Foi discutida a nomenclatura do fluxo, com sugestões como "Esteira Antiga" e "Esteira Atual", decidindo-se pela clareza de diferenciar entre "Esteira Antiga" e "Esteira Nova" \[xv\]. O conceito "Lead vai para Fallback" foi adotado para evitar confusão sobre se o \*lead\* seria encaminhado para um consultor \[xvi\].
  - **\*\*Comunicação e reinserção do \*lead\* na esteira antiga\*\***: Em caso de \*fallback\*, o cliente receberá uma comunicação via e-mail ou WhatsApp, informando que há um problema e que ele terá que passar pela análise de crédito novamente, e então receberá as comunicações da esteira antiga \[xxvii\]. A reinserção na esteira antiga não é uma "recriação", mas sim uma "retomada" do \*lead\* (que já havia sido congelado) \[xxxiv, xxxvii\].
  - **\*\*Implementação do \*fallback\* versus volume de \*leads\*\*\***: Foi questionado se valeria a pena implementar o \*fallback\*, dado o baixo volume de \*leads\* que chegam ao final da esteira \[xxviii\]. Renan Santos e Tatiana Nogueira argumentaram que o \*fallback\* é crucial para permitir a expansão do público elegível e evitar o descarte de grandes volumes de \*leads\* no futuro, mesmo que o foco na Versão 1 seja em \*leads\* mais engajados que chegaram mais longe no processo \[xxxi, xxxii\].
  - **Customização para a esteira antiga – Marcação na linha do tempo**: Foi decidido que, como o cenário mais simplificado, o sistema da nova esteira criará uma mensagem na linha do tempo da esteira antiga (MDO), indicando que o cliente foi redirecionado da esteira nova e fornecendo um \*link\* para o portal de operações \[xxxix, xli\]. Essa marcação facilita o trabalho dos consultores, que conseguem ver os dados que o cliente já havia preenchido \[xli\].
  - **Próximos passos e organização do trabalho**: O grupo concordou em agendar uma segunda reunião para resolver as definições técnicas pendentes e a estruturação das histórias no Jira \[l\]. Gustavo Bertolino propôs que após deixar a discussão de negócio mais "redonda", uma pessoa específica pudesse puxar uma \*spike\* (investigação técnica aprofundada) sobre o redirecionamento \[l, li\].

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6rDBwupa6OPntnqPmtNFDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 27 de abr. de 2026

## \[Orchestrator/Architecture\] Planning - Transcrição

### 00:00:00

   
**Gustavo Bertolino:** as etapas restantes ali que ele não fez justamente por ter sido congelado ali, interrompido.  
**Renato Filippelli:** é retomar ele na esteira da anterior. É isso, né?  
**Gustavo Bertolino:** É,  
**Renato Filippelli:** Basicamente.  
**Gustavo Bertolino:** poderia se colocar dessa forma,  
**Renato Filippelli:** E consultor, que que a gente vai mudar alguma coisa da esteira atual ou não?  
**Gustavo Bertolino:** realmente.  
**Renan Santos:** Não,  
**Renato Filippelli:** É que ficou para mim ficou confuso. Desculpa, peço desculpa.  
**Renan Santos:** tranquilo. Eu vou puxar aquela do que antiga nossa lá que faz tempo que eu não abro o micro, né? Só para exemp que você tava falando ali,  
**Renato Filippelli:** Угуm.  
**Renan Santos:** tá?  
**Gustavo Bertolino:** M.  
**Renan Santos:** Então isso aqui é a bifurcação que a gente fez hoje, bem resumida, tá? Talvez tenha mudado algumas coisas. Eh, a gente cria o lead lá em acquisition, ele emite o evento de lead criado, tá? Low simulation pega esse lead cria na na no core antes de rodar PQ, tá? Ele cria no core a entidade lead. Então esse lead, entidade lead do core, ele existe, tá, para todos os dentes que vem para estera.  
   
 

### 00:00:56

   
**Renan Santos:** Eh, só que antes dele ir para pra etapa seguinte, que seria criar a application, que normalmente acontece depois da PQ, a gente leva esse paraa estranova. Então ele não ele não avança daqui para frente, tá? Então deixa esse bloqueio.  
**Renato Filippelli:** Perfeito.  
**Renan Santos:** Eh,  
**Renato Filippelli:** A gente quer voltar ele aí, dependendo do cenário.  
**Gustavo Bertolino:** M.  
**Renan Santos:** exato. Aí tem algumas formas da gente voltar com esse lead para cá, tá? que é o que a gente trouxe ali, eh, na outra visão, não necessariamente a gente vai fazer isso automático, vindo para cá e tudo mais. Então, a gente discutiu formas mais simples de resolver, tá? Porque a gente não quer algo muito robusto de direcionamento para est antiga hoje, porque ser antiga tende a morrer até o final do ano. Então, a ideia é só ter um callback ali para evitar que a gente perca 100% dos leads que a gente descartar na esteira nova. descartar por razões que é que a gente não conseguir tratar ele na esteira nova, né? Então, eles que poderiam ter continuado. A ideia é fazer com que eles voltem pra esteira antiga e sigam ali pela esteira antiga.  
   
 

### 00:01:58

   
**Renan Santos:** Eles vão voltar do início da esteira, independente de onde eles pararam, porque a gente não tem um fluxo de dados que que a esteira antiga possa consultar para adaptar lá e nem a gente vai imputar dados na estrutura antiga, que seria no corpo, para poder aproveitar alguma coisa, tá? Então o lead independente de onde parar, se ele chegar na etapa de contrato e o contrato lá, política de contrato de ruim, ou o exemplo que o Gustavo deu, o contrato foi gerado ou depois da assinatura deu algum erro, eh, que a gente não consegue tratar automático, a gente faria um fallback pro lead, mas ele teria que iniciar desde o início da esteira, teria que subir todos os dados de novo, passar por todas as validações. Então esse é o escopo, tá? Eh, quer cumprimentar, Tati? Daí eu volto para para você.  
**Tatiana Nogueira:** Não ia falar que eu cheguei atrasada. Desculpa, minha filha está chorando, eu não sei porquê. E acho que é legal dar o contexto. Não sei o que você já passou, Renata. Eu posso ajudar aqui dando contexto de negócio.  
**Renan Santos:** É, eu tava nisso agora, tá tentando contextualizar,  
**Tatiana Nogueira:** Tá,  
**Renan Santos:** mas pode  
**Tatiana Nogueira:** tá.  
   
 

### 00:02:55

   
**Renan Santos:** complementar.  
**Tatiana Nogueira:** Eu não vou conseguir complementar porque eu não peguei o que você falou, repetir,  
**Renan Santos:** Pode repetir,  
**Tatiana Nogueira:** tá?  
**Renan Santos:** tem problema.  
**Tatiana Nogueira:** Então, a gente fez essa documentação aqui no Confuência explicando eh porqu desse fluxo de fall, né? Então, acho que o Renan comentou que tecnicamente o ideal seria ele continuar na esteira nova mesmo e poder eh resolver ali o problema que deu.  
**Renato Filippelli:** Ne.  
**Tatiana Nogueira:** Como a gente ainda eh não vai fazer tudo de uma vez, né? Vai ser eh evolutivo, a gente começa e a gente não tem como integrar as duas esteiras, a gente propôs esse fluxo de fall. Então o objetivo dele é pra gente conseguir aumentar os leos elegíveis à nova esteira sem impacto originação. Então uma vez que ele deu greay zone, ele não é perfil ouro ou ele teve qualquer refluxo na nova esteira, a gente vai descartar ele na esteira nova e ele vai cair do zero lá paraa esteira atual, tá? Tem um fluxogramazinho lá, depois eu posso falar. Então aqui no como vai funcionar que a gente colocou é só essas etapas, tá? Mas então o primeiro filtro é ele é legível ao fall, ou seja, ele deu greyzone, ele não é perfil ouro, ele teve algum refluxo durante a nova esteira, seja ah, a biometria deu errado, na hora de assinar contrato deu errado ou qualquer outro problema ali, a gente vai descartar.  
   
 

### 00:04:18

   
**Tatiana Nogueira:** Se ele não for elegível, aí beleza, ele cai na nossa. Se ele for elegível no caso, aliás, aí ele fica na nossa nova esteira lá e vai até o final dela. Então não é elegível a esses critérios que eu falei. A gente vai descartar da esteira atual e vai criar um novo lead lá no MDO na esteira eh na esteira atual. Eu falei atual ou errado, né? a gente descarta na esteira nova,  
**Aurelio Saraiva:** Eu vou  
**Tatiana Nogueira:** repetindo, desculpa, e mantém ele na esteira atual,  
**Aurelio Saraiva:** ter  
**Tatiana Nogueira:** só que do zero. Então, pode ser pode ter aquele lead que ele tava assinando o contrato, deu problema, eu vou jogar ele pro começo da da esteira atual para ser aprovado em crédito de novo. Cadê a Esu Renato, acho que ele tá fazendo alguma outra documentação.  
**Renan Santos:** Não é a mesma. Eu tô pegando o lado da apresentação,  
**Tatiana Nogueira:** Não.  
**Renan Santos:** tá, para reunir para vocês.  
**Tatiana Nogueira:** Ah, tá bom. Senhora precisava ver o fluxograma lá para contar pro pessoal. Mas vai perguntando aí, Mateus. M.  
**Mateus Alcova:** Boa.  
   
 

### 00:05:15

   
**Mateus Alcova:** Aí o a a questão é quando a gente descarta, a gente atualiza a LAP como discarded, né? E ele vai vir a telinha de proposta não aprovada, né? E aí como como que você pensa, Tati? ele vai ver essa tela, mas aí eu eu posso até mostrar o print dessa tela e tal para ficar mais  
**Tatiana Nogueira:** Isso. Pode pode mostrar.  
**Mateus Alcova:** claro.  
**Tatiana Nogueira:** Acho que é legal. Mas aí assim, ele vai ele vai eh,  
**Mateus Alcova:** É.  
**Tatiana Nogueira:** na verdade eu acho que ele nem vai ver a tela de repente porque ele pode ter feito tudo e aí depois que eu vou ver se deu certo ou não, sabe? Eh, acho que o o cliente que é Greyzone não elegível ao perfil ouro, a gente dá tela de negativa lá de negativa de crédito. Então, ó, não dá para seguir com essa proposta. Eh, que é o que a gente tem na esteira hoje, né? E a gente adaptaria pra nova esteira. Agora, deu refluxo no meio da esteira, eu não sei se ele vai ver alguma tela ou se vai ser só régua de comunicação. Eu acho que vai ser só o e-mail mesmo que ele vai receber, tipo, falando eh que não deu certo, né?  
   
 

### 00:06:14

   
**Mateus Alcova:** Entendi. A questão é que se, falando a nível de sistema mesmo, tá Tati, se alguma coisa é se algum sistema é atualizar a lap dele como discarded, a a experiência já vai se reagir com isso e vai redirecionar pra tela,  
**Tatiana Nogueira:** Então,  
**Mateus Alcova:** tá?  
**Tatiana Nogueira:** mas eh não vai ter o cenário que ele não vai estar na tela ou  
**Mateus Alcova:** Eh,  
**Tatiana Nogueira:** não?  
**Renan Santos:** Pode,  
**Mateus Alcova:** possa ser poderia acontecer.  
**Renan Santos:** poderia acontecer, tá? Acho que é o o mais comum é que ele esteja em tela,  
**Mateus Alcova:** Eh,  
**Tatiana Nogueira:** Tá.  
**Renan Santos:** porque o  
**Tatiana Nogueira:** Tá. Então, é,  
**Mateus Alcova:** sim.  
**Tatiana Nogueira:** eu preciso ver qual que é a mensagem pra gente deixar uma mensagem padrão lá que sirva para todos os cenários.  
**Mateus Alcova:** Uhum.  
**Tatiana Nogueira:** Eh,  
**Mateus Alcova:** Mandar para  
**Tatiana Nogueira:** e vai ter, tá bom? E vai ter o e-mail também falando que ele foi descartado.  
**Mateus Alcova:** você.  
**Tatiana Nogueira:** Não falando se foi descartado, né? Mas a gente vai sinalizar eh que não deu certo e que ele vai paraa esteira nova eh paraa esteira  
**Renato Filippelli:** Eu  
   
 

### 00:07:02

   
**Tatiana Nogueira:** atual, tá? Eh, e aí, boa, é legal pensar nos usas aqui, nos cenários para ver se todos conseguem ser atendidos por essa tela. Fala aí,  
**Mateus Alcova:** Yes.  
**Tatiana Nogueira:** Renata.  
**Renato Filippelli:** tô com uma dificuldade gigantesca nesse primeira caixinha ali de elegível ao  
**Tatiana Nogueira:** Vamos lá.  
**Renato Filippelli:** fall.  
**Tatiana Nogueira:** Isso. O tá descrito na documentação, tá? Mas o elegível ao fallad que deu GRON na nova esteira ou ele não é perfil ouro ou ele teve algum refluxo na nova esteira. Então, deu falha na biometria, eh, deu problema na documentoscopia.  
**Renato Filippelli:** Então, se ele for elegível, ele vai pra nova esteira,  
**Tatiana Nogueira:** Tá tranquilo isso?  
**Renato Filippelli:** ele morre na nova esteira.  
**Tatiana Nogueira:** Ele continua na noveceira. Então, o aqui o que eu quis dizer é ele ele passou lá no no pré-filtro,  
**Renato Filippelli:** Isso.  
**Tatiana Nogueira:** ele é perfil ouro, beleza? Ele vai começar na análise de crédito na nova esteira, ele vai ter o outro filtro lá de perfil ouro, ele é perfil ouro, ele continua na nova esteira. Aí ele vai passar lá tela de oferta, documentoscopia, OTP, documentoscopia, biometrona, não teve nenhum refluxo nessas caixinhas.  
   
 

### 00:08:09

   
**Tatiana Nogueira:** Maravilha. O que a gente quer, ele fica na nova esteira. Agora teve problemas na nova esteira, ele volta pro fluxo de fall.  
**Gustavo Bertolino:** É, é que assim, a gente tem que definir bem claramente o que que é o problema, porque assim, uma coisa é ter erro, outra coisa é um gray zone, por exemplo, de uma política. Então existem cenários e e mais cenários, né, do tipo, eh, a política pode retornar erro, ah, o nosso fluxo pode ter algum erro durante essa etapa. E aí não é por conta da política, mas é por conta de algum fluxo aqui da nossa parte. Pode ter o cenário Greyzone também.  
**Tatiana Nogueira:** Eu acho que tem que detalhar melhor os refluxos,  
**Renato Filippelli:** Aquela  
**Tatiana Nogueira:** então, né? Porque não elegível,  
**Gustavo Bertolino:** Iso.  
**Tatiana Nogueira:** não perfil ouro, tá claro, né? Eh, Gayzone, acho que tá claro. Os refluxos que eu acho que tem que ficar mais claro aqui para vocês conseguirem criar, né, essa segrega essa definição. Ah, então é refluxo, vou descartar. Isso, é refluxo, vou acho que é isso, né? Porque erro, que tipo de erro vocês pensaram?  
   
 

### 00:09:08

   
**Tatiana Nogueira:** Erro tipo  
**Renan Santos:** Qualquer erro,  
**Tatiana Nogueira:** de  
**Renan Santos:** tátic em qualquer consulta, qualquer consulta pode gerar um erro que eu não tive resultado porque o tava fora do ar,  
**Tatiana Nogueira:** Tá. E aí se ele tiver al fora do ar?  
**Renan Santos:** por exemplo.  
**Gustavo Bertolino:** É, na esteira atual, na esteira atual, qualquer tipo de erro vai ser entendido como descarte  
**Tatiana Nogueira:** Então aí a a acho que o a o pensamento que a gente tem que ter é de o erro. O que que acontece hoje na esteira?  
**Gustavo Bertolino:** Ла.  
**Tatiana Nogueira:** Ah, um consultor resolve. Então ele vai ser descartado porque eu não tenho consultor para resolver. Então ele vai ser descartado porque eu não tenho consultor para resolver. Agora, ah, na esteira atual eu mando ele refazer o processo via auto serviço. Então biometria deu errado, eu mando um link de novo para ele. Então a gente vai também eh mandar um link de novo para ele poder se resolver ali no problema.  
**Gustavo Bertolino:** É que aí, tá vendo? São vários us cases,  
**Tatiana Nogueira:** Uhum.  
**Gustavo Bertolino:** então acho que é melhor a gente olhar etapa por etapa,  
**Tatiana Nogueira:** Tá bom. E foram os possíveis os programá bom,  
   
 

### 00:09:58

   
**Gustavo Bertolino:** step ali da e ver quais são os cenários para cada uma desses steps.  
**Tatiana Nogueira:** eu posso mapear. Tá bom, eu posso mapear. Mas assim,  
**Gustavo Bertolino:** Угу.  
**Tatiana Nogueira:** o raciocínio é tudo que eu preciso de um consultor ou que eu não consigo resolver na experiência atual, eu mando ele paraa esteira, paraa esteira. Na esteira nova, desculpa, gente. Tô confundindo. Eu mando ele pra esteira atual. Esse é o raciocínio, sabe? Tipo, eu não consigo resolver na nova esteira, eu mando paraa esteira atual. Então foi isso que a gente pensou. Ah, Grey Zone, o o a resolução seria mandar pra mesa de crédito. Eu não tenho uma estrutura para mandar pra mesa de crédito, então eu vou descartar ele e mandar para estatu atual, porque lá tem mesa de crédito. Eh, não é elegível perfil ouro,  
**Vinicius Rodrigues:** Sì.  
**Tatiana Nogueira:** ele é precisa de vistoria. Eu não tenho componente de vistoria ainda, nem para um, nem para um analista, nem para ninguém fazer na no portal de operações, né, no MDO. Eh, e não tenho na experiência. Então eu descarto ele e mando pra fall pra experiência atual.  
   
 

### 00:10:53

   
**Tatiana Nogueira:** E o último refluxo aí tem os cases. Então Gustavo, concordo que você acha que é melhor eu mapear quais que podem ter e provavelmente vou esquecer de algum, mas daí vocês vão me ajudando aqui a lembrar.  
**Gustavo Bertolino:** Eh,  
**Tatiana Nogueira:** Aí a gente tem que pensar, eu vou, eu tenho como resolver isso? Ah, tem. Eu consigo mandar para ele o link de novo por mensagem para refazer a biometria. Então vou fazer isso. Não posso, então vou. Não tem ninguém para fazer, não tem ambiente para fazer, então vou descartar.  
**Vinicius Rodrigues:** Entendi bem, então em qualquer ponto da esteira pode acontecer um greyzone ou um erro que a gente entende que vale a pena eh fazer refluxo pra esteira antiga para  
**Mateus Alcova:** Что?  
**Vinicius Rodrigues:** que essa proposta para que ele caia numa repescagem, né? ele possa tentar novamente agora potencialmente com auxílio de um consultor comercial que é o backoffice do MDO, né?  
**Tatiana Nogueira:** Isso.  
**Vinicius Rodrigues:** Eh,  
**Tatiana Nogueira:** M.  
**Vinicius Rodrigues:** bo aí eu vi ali que também tem um detalhe, né, que não é só reidratar a esteira antiga, também vai ter um pezinho ali de marcar na linha do tempo, que esse lead já foi anteriormente criado.  
   
 

### 00:11:59

   
**Vinicius Rodrigues:** E vi ali que tem até o link do backoffice, né?  
**Tatiana Nogueira:** Desculpa, eu lembrei que eu tenho que pegar a roupa para minha filha, mas é é esse mesmo o o raciocínio, tá? Eh, eu só queria adicionar que aqui o Renan colocou objetivo não impactar originação,  
**Vinicius Rodrigues:** Mhm.  
**Tatiana Nogueira:** mas é não impactar originação, mas também a gente expandir o público elegível, né? Eh,  
**Mateus Alcova:** О.  
**Tatiana Nogueira:** e aí acho que talvez para facilitar é hoje a gente não tá descartando eles. Todos os motivos de descarte a gente vai parar de descartar, a gente vai mandar para fallar essa regra fique mais fácil para vocês. Quer dizer, só mantém descarte do que realmente não tem solução, né, de tipo, ah, foi negado em crédito, é descarte mesmo, né? Eh, mas do resto, tudo que a gente tá descartando, que não deveria descartar, ele vira fall.  
**Vinicius Rodrigues:** Entendi.  
**Tatiana Nogueira:** É isso. Acho que talvez a gente pensar assim facilite.  
**Vinicius Rodrigues:** M.  
**Tatiana Nogueira:** E aí conforme a gente for implantando as coisas, ele não vai sendo mais fallback, ele vai sendo, né, o tratamento do da do problema. Então a gente vai ter que criar de uma forma que eu vou adaptando essa régua.  
   
 

### 00:13:01

   
**Tatiana Nogueira:** Então, quando eu for colocando mais perfis, então eu tô falando hoje que quem não é perfil ouro, eu vou mandar para fall, mas amanhã eu vou vou incluir quem tem vistoria, renda, residência, não é só perfil ouro. Então a minha regra ali vai ter que mudar. Eu também tenho que aceitar. Eu não preciso mandar para fallar de vistoria, porque eu já vou ter o componente. Então esse ponto é importante também. A gente vai criar essa, acho que vê se faz sentido para vocês também. O que hoje a gente tá descartando, né? exceto negado em crédito ou alguma outra regra que realmente é descarte, a gente vira fluxo de fallback e aí de forma eh que seja adaptável ali a os critérios para conforme a gente for incluindo mais perfis, a gente vai ajustando essa regra de quem vai para FDEC ou não. M.  
**Vinicius Rodrigues:** Pô, ficou claro. é que com o tempo a esteira vai se tornando madura o suficiente, onde vai ser poucos os pontos que realmente precisam do falla, né, que é a gente já tem alguns casos aqui, né, política de creche, por exemplo, ela tem uma similaridade muito grande com que da esteira antiga, então se se rejeitou aqui, a gente sabe que vai rejeitar lá também, que vai ser a mesma coisa, né?  
   
 

### 00:14:15

   
**Vinicius Rodrigues:** Então ficou claro titularidade,  
**Gustavo Bertolino:** É bom ponto.  
**Vinicius Rodrigues:** talvez, né, pô, é que na verdade titularidade é um pouco diferente, né? lá quando identifica que um cliente não é titular, ele ainda tem a chance de adicionar um garantidor. Então, mas ficou claro,  
**Mateus Alcova:** Boa.  
**Vinicius Rodrigues:** tá?  
**Mateus Alcova:** Eh, Renan, ali, você acha válido renomear para lead vai para fallira antiga? Não seria melhor? porque não tem muito contexto.  
**Renan Santos:** Esse é um bom ponto, cara. Eu eu gosto de chamada de antiga, mas o pessoal tem chamado muito de atual.  
**Mateus Alcova:** Ah, tá,  
**Renan Santos:** Ela ainda não é antiga,  
**Mateus Alcova:** entendi.  
**Renan Santos:** mas acho que divide melhor. Melhor antiga e nova do que a nova,  
**Mateus Alcova:** Tá.  
**Renan Santos:** porque uma vez que ela tiver rodando, as duas  
**Mateus Alcova:** É porque a atual é é que é nova agora que a gente está lançando é  
**Renan Santos:** tão  
**Gustavo Bertolino:** A nova,  
**Mateus Alcova:** atual, velho.  
**Gustavo Bertolino:** a nova agora é atual,  
**Mateus Alcova:** Aí eu buguei.  
**Renan Santos:** Sim, sim.  
**Mateus Alcova:** É.  
**Renan Santos:** Mais  
   
 

### 00:15:01

   
**Renato Filippelli:** Mas eu estressando isso aí,  
**Gustavo Bertolino:** né?  
**Renato Filippelli:** não existe fallira nova,  
**Renan Santos:** boa.  
**Renato Filippelli:** né? Esse conceito fallback esteira nova.  
**Tatiana Nogueira:** para nova que é para pra nova que a gente tá construindo.  
**Mateus Alcova:** É que você é técnico,  
**Renato Filippelli:** Então le vai para o  
**Mateus Alcova:** né?  
**Renato Filippelli:** FBEX,  
**Mateus Alcova:** É Lad vai proback. Ah, entendi. Lead FBC.  
**Renan Santos:** É, mas é é mais um esforço para explicar o que que é o fall.  
**Renato Filippelli:** mas é  
**Mateus Alcova:** Já era.  
**Renan Santos:** F é muito  
**Tatiana Nogueira:** É, eu só é eu coloquei porque daí o pessoal pode ficar achando que é na mais tipo vai cair  
**Renato Filippelli:** é  
**Mateus Alcova:** É.  
**Gustavo Bertolino:** Eh  
**Renan Santos:** genérico.  
**Tatiana Nogueira:** para um consultor,  
**Gustavo Bertolino:** Ja.  
**Tatiana Nogueira:** sabe? Tipo na esteira nova.  
**Mateus Alcova:** Ah, sim.  
**Tatiana Nogueira:** Então eu quis deixar claro que é pro pra  
**Renato Filippelli:** tá, mas eu ainda tô não saí da primeira caixinha da imagem,  
**Tatiana Nogueira:** atual.  
**Renato Filippelli:** tá? Então eu vou tentar a última vez.  
   
 

### 00:15:38

   
**Renato Filippelli:** Desculpa.  
**Renan Santos:** A tua dúvida é o elegível aqui,  
**Tatiana Nogueira:** Vamos lá.  
**Renato Filippelli:** Vai pra imagem.  
**Renan Santos:** né?  
**Renato Filippelli:** Leível ao fall.  
**Renan Santos:** Mas ah,  
**Renato Filippelli:** Sim, esteira nova. Não tá fazendo sentido esse essa  
**Renan Santos:** o sim,  
**Vinicius Rodrigues:** Угу.  
**Tatiana Nogueira:** Isso.  
**Renan Santos:** não falando.  
**Tatiana Nogueira:** Eu posso mudar a descrição.  
**Renato Filippelli:** condicional.  
**Tatiana Nogueira:** É tipo, ele é eh Ah, não, é verdade. O senhor não tá ao contrário mesmo.  
**Renato Filippelli:** É,  
**Mateus Alcova:** Ele tá,  
**Renato Filippelli:** não é,  
**Mateus Alcova:** ele inverteu,  
**Tatiana Nogueira:** É,  
**Mateus Alcova:** né?  
**Tatiana Nogueira:** tá invertido.  
**Mateus Alcova:** É,  
**Renato Filippelli:** eu tô tentando perguntar isso.  
**Mateus Alcova:** não, né? É,  
**Tatiana Nogueira:** É, é ao contrário.  
**Mateus Alcova:** tá sim.  
**Tatiana Nogueira:** Você tá certo. Ele é elegível ao fall.  
**Renato Filippelli:** Abrir.  
**Tatiana Nogueira:** Não, ele continua na esteira nova. Tá certo.  
**Mateus Alcova:** Ah, tá beleza.  
**Tatiana Nogueira:** Deixa eu ajustar aqui.  
**Renato Filippelli:** Eu tava achando que eu tava ficando louco.  
   
 

### 00:16:05

   
**Tatiana Nogueira:** Mas o conceito você entendeu, né?  
**Renato Filippelli:** Sim.  
**Tatiana Nogueira:** Eu.  
**Renato Filippelli:** É que eu tava um convergido com o  
**Tatiana Nogueira:** Tá bom. Não, você tá certo. Deixa eu ajustar já aqui o print.  
**Renato Filippelli:** outro.  
**Tatiana Nogueira:** Pera aí.  
**Vinicius Rodrigues:** Oh.  
**Tatiana Nogueira:** O Renan já tá ajustando.  
**Renan Santos:** É, eu peguei daqui,  
**Vinicius Rodrigues:** Oh.  
**Renan Santos:** tá? Só para vocês entenderam alguma coisa que a gente fez,  
**Tatiana Nogueira:** Ah, não. Quer que quer que eu ajuste  
**Renan Santos:** tá? É,  
**Tatiana Nogueira:** aqui?  
**Renan Santos:** eu ia eu ia fazer no no Miro, tá? Para caso a gente precisasse editar, mas vai demorar um pouquinho por enquanto. Vamos só deixar aqui pro print ficar  
**Tatiana Nogueira:** Tá, eu atualizo. Ai, mas não tô dando para aí.  
**Renan Santos:** certo.  
**Tatiana Nogueira:** Vou tirar, vou pôr o print lá também.  
**Renan Santos:** Alguém ia perguntar alguma coisa.  
**Vinicius Rodrigues:** Boa. Sou eu. Eh, eu entendi que a proposta é de do fall e aí, por exemplo, imaginando leads, eh, imagina um gray zone na análise de crédito, quando a gente volta pr pra estatuar, quando faz o fallck, pro cliente não muda muita coisa, né?  
   
 

### 00:16:59

   
**Vinicius Rodrigues:** Porque lá ele vai ser ele vai ser reinserido na esteira, na esteira do MDO e ele vai direto paraa análise de crédito, né? ele fica, ele passa um tempo ali cumprindo as exigências até a submissão para crédito, mas do ponto de vista do que da de experiência para ele não mudou muita coisa. Agora para os clientes que já foram até o fim da esteira, né, fizeram documentoscopia, biometria, sei lá, as inúmeras etapas, quando ele voltar, ele vai sentir o efeito dessa mudança, né? Eh,  
**Renato Filippelli:** Parece um bug. Porque tô precisando preencher tudo de novo.  
**Vinicius Rodrigues:** isso será que é  
**Tatiana Nogueira:** Sim, por isso que a gente vai acompanhar métricas para ver o quanto isso vai impactar na nossa originação,  
**Vinicius Rodrigues:** exato?  
**Renan Santos:** Mas a  
**Tatiana Nogueira:** porque a gente estimou ali a perda eh com base no transbordo que é pro consultor hoje. Então a gente tá é 40%,  
**Renan Santos:** gente  
**Tatiana Nogueira:** a gente tem 40% de transbordo. Então a gente tá e e aí com base nesse transbordo tem o end o credit que eu esqueci quantos por cento que é, tá? a gente vai acompanhar se ele tá igual ou relativamente igual, porque se tiver pior aí a gente tem que tomar cuidado, que é isso que você falou, Vinícius, eh, o fato dele tá voltando pro começo da esteira, tá impactando.  
   
 

### 00:18:12

   
**Tatiana Nogueira:** E aí outra coisa que a gente vai orientar o time comercial é acessa o portal de operações e reaproveita tudo que der daquele leíd e dados,  
**Gustavo Bertolino:** É, e ele e ele vai e assim ele ele voltando,  
**Tatiana Nogueira:** documentos, Yeah.  
**Gustavo Bertolino:** ele vai ter atuação mais do do back office para criar esse lead na esteira atual do que propriamente uma atuação dele, né, do do cliente.  
**Tatiana Nogueira:** O lead já vai tá criado, tá? Então aqui, ó, a segunda caixinha é a gente cria o lead no MDO automaticamente. Então ele vai chegar lá paraa esteira do consultor, ele vai passar de novo por uma análise de crédito, se ele ele corre o risco ainda de ser negado, tá? Daí pior ainda,  
**Renan Santos:** Olha  
**Vinicius Rodrigues:** Ja.  
**Tatiana Nogueira:** porque eh daí ele vai entrar no fluxo de descarte ou cair pra mesa de crédito lá se ele dar Greyzone. Agora se ele for aprovado, ele vai entrar. A gente colocou pro TL rodar uma query dos leads ali para eles saber quem são, eh, e direcionar, mas vai cair lá normal para eles no surprise, entendeu? Ô, Lid. Então, eh,  
**Vinicius Rodrigues:** Eh,  
**Tatiana Nogueira:** a gente, né, acabei contando a esteira aqui completa, só aí,  
   
 

### 00:19:10

   
**Gustavo Bertolino:** No.  
**Tatiana Nogueira:** aí aí a última caixinha é o consultor vai atender o lead na esteira atual, aproveitando o que der para aproveitar, que é o que tá lá na caixinha. Eh, ele vai receber a régua de comunicação da esteira atual, então ele vai receber a mensagem lá de crédito aprovado, estimulando ali escolher oferta e tal. Então, por isso que a gente vai eh pedir pro comercial entrar em contato com ele para não ficar tão perdido ali,  
**Gustavo Bertolino:** Entendi. É,  
**Tatiana Nogueira:** tá?  
**Gustavo Bertolino:** e no auto serviço, no litform, ele vai ter, ele vai seguir também a experiência ali que existe hoje,  
**Tatiana Nogueira:** É por isso que a minha ideia é começar com percentual baixo,  
**Gustavo Bertolino:** né?  
**Tatiana Nogueira:** acompanhar como vai ser esse fall. Eh, e aí o Zé, que é lá de analíticos vai ajudar a gente para a gente entender, né? Tá dando certo voltar ele do zero. Eh, né? Dá pra gente aumentar percentual de líctar a originação ou não?  
**Mateus Alcova:** Ô, ô, Tati, veja se veja essa ideia se eu tô viajando muito, visto essa questão de fallback e tentar evitar o lead de voltar para ser antiga e preencher tudo do zero.  
   
 

### 00:20:21

   
**Mateus Alcova:** Eh, e se a gente a gente sabe que ele entrou no GRE ou que ele vai pro ir pro  
**Renan Santos:** Так.  
**Mateus Alcova:** fall, a gente mostra uma tela falando que ele a partir de agora a gente vai fazer uma análise manual ali dos documentos dele e a gente vai retornar com um link de acesso, beleza? Mas aí no por baixo dos panos a gente atualiza as APIs, entendeu? levando toda o histórico dele que ele já preencheu. E aí a comunicação, não sei se é possível, pessoal, não é, né?  
**Vinicius Rodrigues:** Че  
**Mateus Alcova:** É, aí é a aplicação inserida no dado do do cliente, né? Não é legal, né?  
**Renato Filippelli:** Não,  
**Mateus Alcova:** É difícil.  
**Renato Filippelli:** aí você quer customizar a esteira atual com é o que a gente não quer fazer assim,  
**Gustavo Bertolino:** É, aí a gente não quer fazer.  
**Mateus Alcova:** Não, não, não.  
**Gustavo Bertolino:** Exato.  
**Renato Filippelli:** sabe?  
**Mateus Alcova:** Digo assim, eh, customizar estira, não, assim, ó, entendo assim, via API,  
**Gustavo Bertolino:** É,  
**Mateus Alcova:** a gente vai eh bater nas APIs antigas e inserir os dados do cliente lá. Entendeu?  
   
 

### 00:21:14

   
**Gustavo Bertolino:** mas aí  
**Mateus Alcova:** Como se assim acquisition, dá um push em acquisition, dá atualizar a lap,  
**Gustavo Bertolino:** é  
**Mateus Alcova:** a o core, eu não sei como funciona, tá gente? Mas tudo via API, a gente vai fazer isso pelo cliente, entendeu?  
**Renato Filippelli:** Não tem isso.  
**Mateus Alcova:** E aí ele vai,  
**Renan Santos:** Ja.  
**Gustavo Bertolino:** Mas aí é a gente fazer desenvolvimentos paraa esteira atual se integrar com a esteira.  
**Mateus Alcova:** tá?  
**Gustavo Bertolino:** Desculpa,  
**Mateus Alcova:** Scar,  
**Gustavo Bertolino:** fazer integrações paraa esteira nova para se integrar com a esteira atual,  
**Mateus Alcova:** entenda o sincar.  
**Gustavo Bertolino:** sendo que a esteira atual vai vai morrer. Então assim, é um esforço que no final não vai  
**Mateus Alcova:** Não, seria um syc. Seria um syc. Eh,  
**Gustavo Bertolino:** ser  
**Mateus Alcova:** eu pensei um botão lá no backofice s car,  
**Vinicius Rodrigues:** M.  
**Mateus Alcova:** entendeu? Com o que e aí faz um monte.  
**Gustavo Bertolino:** não, mas aí o botão por trás tem um monte de integrações de back end,  
**Mateus Alcova:** É sim.  
**Gustavo Bertolino:** né?  
   
 

### 00:21:55

   
**Mateus Alcova:** Não é exato. Não é simples  
**Vinicius Rodrigues:** Mas, ô Mar, reagindo a isso,  
**Mateus Alcova:** assim.  
**Vinicius Rodrigues:** cara, talvez se a se o sistema antigo fosse melhor padronizado e tivesse  
**Gustavo Bertolino:** Aí,  
**Mateus Alcova:** Ah, tá.  
**Vinicius Rodrigues:** PI melhor definidas, seria super factível. Só que hoje o que acontece, hoje a gente hoje a maior parte do processo de criação do lead acontece dentro do core. E o core ele atende a a um formato que a gente usa do front, que é o ber. Então, cara,  
**Mateus Alcova:** Ah, nossa, é muito antigo Amber,  
**Vinicius Rodrigues:** é um isso é muito antigo e são IP bem eh  
**Mateus Alcova:** velho. Caraca,  
**Vinicius Rodrigues:** bem sobrecarregados assim, sabe?  
**Mateus Alcova:** mano.  
**Vinicius Rodrigues:** Você passa lá o o qualquer entidade, ele automaticamente já consegue eh criar e registrar isso em banco. Então, hoje os as API do core elas são muito aderentes ao ao MDO, né, ao Ember. Se você tentar fazer por fora,  
**Mateus Alcova:** M.  
**Vinicius Rodrigues:** que é o que a gente hora ou outra precisava fazer, a gente sentia a dificuldade justamente eh por não ser um end point muito bem, não segue os padrões de West, né?  
   
 

### 00:22:56

   
**Mateus Alcova:** Ah,  
**Vinicius Rodrigues:** É o esse que a gente tá acostumado.  
**Mateus Alcova:** não segue.  
**Vinicius Rodrigues:** É,  
**Mateus Alcova:** Tá  
**Gustavo Bertolino:** e vários e vários acoplamentos de IDs específicos do domínio do core,  
**Vinicius Rodrigues:** na verdade isso,  
**Mateus Alcova:** bom.  
**Gustavo Bertolino:** né, que a esteira nova precisaria saber para para esse sim rolar de fato.  
**Vinicius Rodrigues:** também  
**Mateus Alcova:** Ah, legal,  
**Renan Santos:** Eu  
**Gustavo Bertolino:** E aí a coisa começa ficar meio que eh totalmente inviável,  
**Mateus Alcova:** galera.  
**Gustavo Bertolino:** assim, não escala,  
**Vinicius Rodrigues:** e é ele segue muito rate,  
**Gustavo Bertolino:** sabe?  
**Vinicius Rodrigues:** aquele rate os, né?  
**Mateus Alcova:** É  
**Vinicius Rodrigues:** É, é bem sobrecarregado mesmo.  
**Tatiana Nogueira:** na nova não, tá? Não vai ter nada disso deber não, né?  
**Gustavo Bertolino:** Não,  
**Mateus Alcova:** Não,  
**Gustavo Bertolino:** não.  
**Mateus Alcova:** não.  
**Vinicius Rodrigues:** Não.  
**Gustavo Bertolino:** Não.  
**Tatiana Nogueira:** Brincadeira.  
**Renan Santos:** dei uma dei uma resumida aqui,  
**Tatiana Nogueira:** Eh,  
**Renan Santos:** tá? Então,  
**Tatiana Nogueira:** boa.  
**Renan Santos:** enquanto a gente tava conversando ali, só pra gente entender o fluxo, tá?  
   
 

### 00:23:34

   
**Renan Santos:** Eh, quando o lead for descartado por algum motivo, eh, a gente vai exibir a na tela ali a tela de rejeit, tá, pro cliente e daí a gente vai verificar, dependendo da origem do descarte, o que que se ele pode seguir para esteira nova ou não, tá? Com base naquilo que a gente conversou aqui em cima, que é esse público aqui, tá? Eh, se ele não  
**Tatiana Nogueira:** Calma aí. O público você colocou o quê? Porque daí não sei se você ouviu enquanto você tava editando, a gente falou:  
**Renan Santos:** puder  
**Tatiana Nogueira:** "Talvez seja mais fácil simplificar o público dizendo que é quem eu tô descartando hoje. Eh, eu vou jogar para fallas ressalvas, né, de que alguns continuam sendo descartados.  
**Renan Santos:** é quase isso,  
**Tatiana Nogueira:** Tá bom?  
**Renan Santos:** mas não não deixei tão simplificado, tá? Eu botei no detalhe cada um dos itens para não gerar dúvida  
**Tatiana Nogueira:** É, talvez vha vha a pena escrever e deixar o detalhamento.  
**Renan Santos:** mesmo.  
**Tatiana Nogueira:** Não sei.  
**Vinicius Rodrigues:** Eu ia fazer uma provocação,  
**Renan Santos:** Diga  
**Vinicius Rodrigues:** cara. Não sei se você quer concluir o que você tava falando.  
   
 

### 00:24:34

   
**Renan Santos:** não. Eh, eu já tava terminando aqui, tá? Segue descartado. Se não for legível,  
**Vinicius Rodrigues:** Ja.  
**Renan Santos:** se for legível de estava com dúvida ali, né? Eh, que que a gente tinha conversado lá com comercial de alta até comercial, né? Sales planing lá. de enviar uma comunicação por e-mail mesmo, comunicação normal lá, WhatsApp, e-mail, informando pro cliente sobre o FBEC, tá? A gente não vai falar, obviamente para ele que a gente tá testando, que existe um fall e tal, mas a gente vai falar de alguma forma que tem um problema e ele vai ter que passar pela análise de crédito de novo e dali pra frente ele vai receber as comunicações da esteira antiga mesmo de análise de crédito e tal. Então a gente não precisa modificar mais nada ali, tá? Toda a comunicação passa a ser da externa.  
**Vinicius Rodrigues:** Oh.  
**Renan Santos:** Mas pode falar agora disso.  
**Vinicius Rodrigues:** Boa, cara. Eh, eu sei que o volume de leads que vão ser derivados para pra nova esteira é bem baixo, né? Devido àquelas todas aquelas condições que a gente tem na PQ e tudo mais. Então, é um número pequeno.  
   
 

### 00:25:30

   
**Vinicius Rodrigues:** E aí esse número vai ele esse número ele vai ficando cada vez menor assim que o lead vai vai avançando na esteira, que aí vai vai tendo drops ali, né? Será que não seria interessante eh, sei lá, primeiro ver como isso vai acontecer quando a gente ligar em produção e deixar receber uma massa de clientes para depois pensar na estratégia de refluxo? Porque hoje a gente pode estar pensando em implementar isso para talvez atender o número muito pequeno de cliente que não teria nenhum efeito, não seria tão significante perdê-lo, sabe? Eh, eu não sei se vocês têm números previsões do do de como vocês acham que vai acontecer em PR nos primeiros meses.  
**Renan Santos:** pensando em número, tá? A gente tem essa visão aqui doil, então que a gente tava conversando até na dele lá, tá? Eh, realmente, tá, o grupo que vai ser vai vir pro novo aí aqui já é um número baixo, pegando pela média, tá? A gente vai ter uma aprovação de crédito baixa, que vai ser aprovado nas isenções lá vai ser baixo, pode ser que o cliente abandone. Então, quem escolhe oferta é um número baixo também pela pela média que a gente tem da da antiga. Quem chega até documentos, pasta reduz mais e vai pro contrato. É pouco também, tá?  
   
 

### 00:26:58

   
**Renan Santos:** Só que esse esse grupo aqui em cima que a gente vai perder, tá? Aliás,  
**Tatiana Nogueira:** Já uns 2.000 e tanto já perde,  
**Renan Santos:** minto a gente é a gente vai perder esse elegí primeiro aqui,  
**Tatiana Nogueira:** né? É o primeiro critério.  
**Renan Santos:** né? O AB elegí aqui, né?  
**Tatiana Nogueira:** Isso já perde esses 2.000, desses 3.000 por esses 1000 já perde, né? né? Eh, ele ser vai ser descartado por enquanto. E aí a gente vai voltar, vai jogar ele proback, porque é o primeiro critério lá de não é perfil ouro. Eh,  
**Renan Santos:** Estamos pensando em Ah,  
**Tatiana Nogueira:** aí depois tá aí depois da do 1000 pros 900 tem um público  
**Renan Santos:** pessoal.  
**Tatiana Nogueira:** aqui que é eh GR Zone, né? Não sei quanto que é também vamos perder, mas tá parecendo ser pouco aqui,  
**Vinicius Rodrigues:** Угуm.  
**Tatiana Nogueira:** né? Eh, e aí a gente vai começar a colocar ele no fall 200 para baixo. Ah, não, o Gon deve estar entre esses 900 e 200, talvez, né?  
   
 

### 00:27:46

   
**Tatiana Nogueira:** Não sei. Eh, aí agora os demais aí pode dar um refluxo, que é muito provável. E aí ele também eh vai ser descartado agora, mas a gente jogaria pro Fallback. Yeah.  
**Vinicius Rodrigues:** Então é,  
**Renan Santos:** Isso.  
**Vinicius Rodrigues:** é, esse é o, então é exatamente isso. Talvez a gente pode eh pelos números ali, pô, faz sentido, realmente faz sentido implementar o refluxo, só que somente pro início da esteira. Então, por exemplo, ali tem um drop muito grande de leads aprovados em crédito. Fazer refluxo para para esse grupo de leads é muito bom isso fazer o fallo  
**Tatiana Nogueira:** O FBX dis, tá? Yeah.  
**Vinicius Rodrigues:** que quando ele for ele for retornado paraa esteira antiga, ele não vai sentir nenhum efeito da mudança, né? para ele não fez. A única coisa que ele preencheu foi o L Form.  
**Renan Santos:** É que tem outros tem outros conceitos ali, Vini. O cliente que tá mais avançado, em teoria ele tá mais engajado, tá? a gente já teve, já teve um drop muito grande,  
**Vinicius Rodrigues:** Então,  
**Renan Santos:** é um cliente que que decidiu seguir. Eh, se você for perguntar pro pro pra área de negócio, cara, a preferência deles é salvar esses que estão mais pro final da esteira do que estão no começo, porque que tá no começo, eu tenho uma chance muito grande dele dropar ainda.  
   
 

### 00:28:54

   
**Renan Santos:** Eh, dropar mesmo que eu faça o revert, mesmo que eu volte ele para este atual, ele vai dropar na estra atual, porque é a média que a gente tem lá de drop, né? Agora esse que chegou até pasta, terminou, cara, ele já tá mais engajado do que esses outros, sabe? É um lead que é comercial, vai preferir atender, área de negócio, preferir atender, porque é mais provável da gente fechar com ele, sabe? E aí esse recorte que você tá falando é justamente a nossa versão um, tá? A nossa versão um não vai ter fallback para ninguém, a gente vai perder. Por isso volume é baixo de propósito aqui, tá?  
**Vinicius Rodrigues:** Não. Sim.  
**Renan Santos:** A gente a gente não liga de perder esse essa quantidade de leites que tem aqui.  
**Vinicius Rodrigues:** Sim.  
**Renan Santos:** Só que pra gente poder aumentar e aí entra até o complemento que a TAT deu ali pro objetivo, tá? Eu vou voltar aqui, ó, que é não impacto originação, beleza? Mas expandi o público elegível, tá? Para eu poder expandir, a gente tá OK em queimar eh sei lá, 3.000 leads ali, por exemplo, no período de algumas semanas, um mês e tal, mas se eu expandir isso para 30.000 leads, talvez a gente não queira queimar 30.000 leads, descartar ele sem ter um fallback, sabe?  
   
 

### 00:29:53

   
**Renan Santos:** Acho que esse que é o ponto assim, pra gente poder expandir, a gente precisa ter uma forma de tratar esses que a gente não tem. Eu posso esperar até que a esteira nova trape, que também parte desses links vão ser tratados na em Q2 pelos ajustes que a gente tá fazendo, parte em Q3 e parte só em Q4. Talvez a gente possa fazer algo assim, só que isso isso trava a gente, sabe? A gente não consegue aumentar o público da esteira nova, eh, dependendo da esteira nova poder tratar esses clientes. Enquanto na esteira antiga, eu poderia tratar, sabe, comercial, tal. Então, é mais esse o ganho assim.  
**Vinicius Rodrigues:** Tá, tá, entendi.  
**Tatiana Nogueira:** É, se mudar esforço, Vini de desenvolvimento de tipo, ah, primeiro vamos incluir no fallone, depois vamos incluir sei lá quem. Eh, daria pra gente pensar numa priorização, porque realmente o refluxo é o que vai ter, vai impactar menos aqui. Então, a gente poderia deixar por último, até porque a gente tá prevendo eh desenvolver na experiência tratamento de refluxo alívia hubons. Então, eh às vezes vai ficar pronto antes da gente precisar descartar eh descartar não, antes de precisar jogar ele paraa estera atual,  
   
 

### 00:31:03

   
**Vinicius Rodrigues:** Uhum.  
**Tatiana Nogueira:** né?  
**Vinicius Rodrigues:** Não,  
**Tatiana Nogueira:** Então,  
**Vinicius Rodrigues:** boa.  
**Tatiana Nogueira:** se mudar esforço,  
**Vinicius Rodrigues:** Não,  
**Tatiana Nogueira:** podemos sim. Yeah.  
**Vinicius Rodrigues:** não. Legal. Eu eu acho que aqui é ou ou vale a pena implementar o refluxo ou não vale. Agora, pensando bem, é pouco importa de onde aconteceu o motivo, né? Porque de toda forma o orquestrador vai reagir a um grayzone ou algum erro e ele vai dar um comando pra gente reinserir esse lead na esteira antiga. E esse ponto de reinserção, reinserção, eu entendo que ele vai ser comum a todos, né? Ele, o, o orquestrador, ele não tem nada além da lap do daquele  
**Tatiana Nogueira:** É, na verdade eu não sei se não sei nem se a gente chama de reinserção,  
**Vinicius Rodrigues:** lead.  
**Tatiana Nogueira:** porque a gente vai descartar ele e vai criar um novo leader na esteira atual.  
**Vinicius Rodrigues:** Aham.  
**Tatiana Nogueira:** Isso que você tá chamando de reinserção.  
**Vinicius Rodrigues:** É isso. É,  
**Tatiana Nogueira:** Beleza?  
**Vinicius Rodrigues:** a gente pode dar um nome melhor, mas então o o esforço não muda muito,  
**Tatiana Nogueira:** Ah, tá.  
   
 

### 00:31:48

   
**Tatiana Nogueira:** Yeah.  
**Vinicius Rodrigues:** né? Dependendo do número de etapas. Então, é tranquilo isso.  
**Renato Filippelli:** É, de novo, a gente tá pausando o leading da esteira atual para ir pra esteira nova. A gente vai despausar o lead, não é recriar, não é criar, é despausar o  
**Vinicius Rodrigues:** Mais ou menos.  
**Gustavo Bertolino:** É mais ou menos porque ela LAP não tem criada pro pro para esse lead  
**Renato Filippelli:** lead.  
**Vinicius Rodrigues:** Tá.  
**Renan Santos:** Mas, ó, voltando aqui, tá, para aquele primeiro desenho lá,  
**Gustavo Bertolino:** congelado.  
**Vinicius Rodrigues:** É.  
**Renan Santos:** eh, é praticamente isso, tá?  
**Renato Filippelli:** É, ele ele parou num step que foi para esteira nova.  
**Renan Santos:** Se é isso  
**Renato Filippelli:** Agora a gente vai retomar ele para seguir o fluxo depois.  
**Renan Santos:** aqui, ó. A gente parou ele aqui, a gente recomeçaria aquiqui paraa frente, tá?  
**Renato Filippelli:** Isso.  
**Vinicius Rodrigues:** É, mas aí aqui tá aqui tá o ponto.  
**Gustavo Bertolino:** É,  
**Vinicius Rodrigues:** É porque entre esse onde congela,  
**Gustavo Bertolino:** mas  
**Renan Santos:** Aí  
**Vinicius Rodrigues:** quais são quais são quais são as informações que estão sendo trafegadas?  
   
 

### 00:32:39

   
**Vinicius Rodrigues:** Porque depois que a gente for descongelar, a gente só tem uma, no máximo aqui para fornecer  
**Gustavo Bertolino:** é exato.  
**Vinicius Rodrigues:** ali.  
**Gustavo Bertolino:** A gente não tem uma lap. Então assim,  
**Renan Santos:** não precisa, cara.  
**Gustavo Bertolino:** acho que recriar em termos retomar,  
**Vinicius Rodrigues:** Não, não, não.  
**Renan Santos:** Não,  
**Vinicius Rodrigues:** Nem lá, é porque ali eh, se eu não me engano,  
**Renan Santos:** não,  
**Gustavo Bertolino:** desculpa,  
**Vinicius Rodrigues:** eh,  
**Gustavo Bertolino:** retomar.  
**Vinicius Rodrigues:** o que trafega ali é só o acquisition ou é os dados de acquisition?  
**Renan Santos:** depende da onde a gente parou ali, né? Eh, depende muito da onde a gente congelou, tá? Você fez um if lá dizendo assim, ó,  
**Vinicius Rodrigues:** Ah.  
**Renan Santos:** vai paraa nova esteira e para o resto. Eu posso criar um evento falando, ah, quando esse evento for emitido, você pega a partir desse ELS e segue.  
**Renato Filippelli:** É isso.  
**Vinicius Rodrigues:** Sim.  
**Renan Santos:** Então,  
**Vinicius Rodrigues:** Não é tranquilo.  
**Renan Santos:** pode ser que seja só aquiste. Pode ser que eu tenho que pegar os dados que existem e passar na mão.  
**Vinicius Rodrigues:** É.  
   
 

### 00:33:19

   
**Vinicius Rodrigues:** É, não é exato.  
**Renan Santos:** Aí vai variar o que que o evento tem que ter de formação.  
**Vinicius Rodrigues:** Se fosse é exato.  
**Renan Santos:** Mas é basicamente isso.  
**Vinicius Rodrigues:** Só sem  
**Gustavo Bertolino:** É, eu tenho  
**Renan Santos:** Qual que são as preocupações, tá?  
**Vinicius Rodrigues:** minuto.  
**Renan Santos:** Se passar 30 dias e a pessoa for descartada depois de 30 dias, talvez ela já não esteja elegível, vamos dizer assim, né, paraa esteira antiga. Mas daí eu entendo que a esteira antiga teria que tratar, tá? A é um risco que a gente tem que correr ali, porque a gente não tem embargo aqui, né, para saber o motivos de descarte.  
**Gustavo Bertolino:** Mas é basicamente a foto do da da, vamos dizer assim, a foto do lead em momento de PQ. Ô ô Vin, só tem acquisition ali, não tem nem o nem application e nem a lap.  
**Vinicius Rodrigues:** Não, exato. É, no fim, na verdade, é, eh, acho que como já criou, acho que os dados de acquisition são usados são usados para criar o lead. Depois que cria o lead, as próximas criações são usados como base a entidade de lead, não mais acquisition. Então tá melhor ainda,  
   
 

### 00:34:09

   
**Renan Santos:** Boa.  
**Vinicius Rodrigues:** né? Porque se eu não me engano nessa etapa aqui o lead já foi criado, né? Quando a gente retomar ali, vai ser bem bem vai ser bem  
**Gustavo Bertolino:** É, já já rolou o lead completed ali,  
**Vinicius Rodrigues:** tranquilo.  
**Gustavo Bertolino:** então já teve o sy de acquisition com o o domínio do core, tá?  
**Vinicius Rodrigues:** Exato. É, vai ser bem de boa mesmo, gente. Boa.  
**Renan Santos:** Bem de boa.  
**Renato Filippelli:** Então é é retomar o lead,  
**Gustavo Bertolino:** É,  
**Renato Filippelli:** né? Não é recriar,  
**Vinicius Rodrigues:** Uhum.  
**Renato Filippelli:** não é  
**Gustavo Bertolino:** é,  
**Vinicius Rodrigues:** é retomar a  
**Renato Filippelli:** criar.  
**Gustavo Bertolino:** é quanto ao Lídia é retomada de fato,  
**Vinicius Rodrigues:** criação.  
**Gustavo Bertolino:** realmente.  
**Vinicius Rodrigues:** Eh, outra, uma última pergunta, eh, pro Lite que já fez a biometria, já fez a documentoscopia, se ele precisar, se ele precisar refazer na na no esteira atual, né, quando aconteceu o fall, ele vai conseguir, tem ou tem algum bloqueio do lado de Trust? sobre sobre isso são lápis diferentes.  
**Renato Filippelli:** É o mesmo lá para ID,  
   
 

### 00:35:05

   
**Renan Santos:** Então ele vai  
**Renato Filippelli:** então não.  
**Renan Santos:** conseguir.  
**Vinicius Rodrigues:** Mas será mesmo que não leva em consideração CPF,  
**Renato Filippelli:** Então dá lá  
**Vinicius Rodrigues:** nada específico do  
**Renan Santos:** Se levasse em consideração o CPF era até bom,  
**Vinicius Rodrigues:** cliente?  
**Renato Filippelli:** pedir  
**Renan Santos:** porque a gente ele precisaria fazer, ele já teria feito com CPF, né? Mas como é lá não deve fazer uma identificação a mais,  
**Renato Filippelli:** é o external que  
**Renan Santos:** né? Isso.  
**Renato Filippelli:** manda  
**Renan Santos:** E aí tá só eh até pegando esse esse gancho, tá? O cliente vai ter que refazer, tá? Geometria e documentoscopia e não tem não tem etapa de Pix, né, na nova lá, mas tem a telinha lá para preencher os dados bancários.  
**Renato Filippelli:** em resumo,  
**Renan Santos:** vai ter que fazer essas coisas.  
**Renato Filippelli:** é meio que o cliente parou no tempo, voltou, deu rollback,  
**Renan Santos:** Isso é  
**Renato Filippelli:** tudo que ele fez e vai começar do zero.  
**Vinicius Rodrigues:** Зат  
**Renato Filippelli:** Ele não tem, ele ele fez foi esquecido,  
**Renan Santos:** isso.  
**Renato Filippelli:** foi em outro outra vida dele. Ele vai voltar na onde ele tinha parado lá na criação do L, não vai aproveitar nenhum  
   
 

### 00:35:58

   
**Renan Santos:** Aí tem uma problemática aqui só,  
**Renato Filippelli:** dado.  
**Vinicius Rodrigues:** Sim.  
**Renan Santos:** tá? Que é a mensagem na linha do tempo que a gente colocou aqui, ó. na linha do tempo, marcação do líde da lesteira mais link para o portal de operações,  
**Renato Filippelli:** Então aí aí eu começo com questionamentos.  
**Renan Santos:** tá?  
**Renato Filippelli:** A gente vai começar a customizar e ser antiga. É isso  
**Renan Santos:** Então é uma customização, cara, a gente já tem um end point da esteira antiga que faz isso, tá? Que eu consigo bater nele, ele gera uma mensagem da linha do tempo.  
**Renato Filippelli:** mesmo.  
**Renan Santos:** O ponto aqui é que a gente tem que esse aqui foi o cenário mais simplificado já, tá, Renan? As outras opções que a gente teria era tag a que eles usam tags lá. Essa estrutura de tags é mais interna do core lá de top, não é nem core, é topap lá que gera essa segmentação, tá? Era um pouquinho mais difícil de colocar. Eles queriam tags. Eh, e a gente sugeriu a mensagem dentro do tempo, porque funciona para eles. Eles costumam ler a linha do tempo, né, para identificar o líder.  
   
 

### 00:36:50

   
**Renan Santos:** Acho que até o Tati, se eu não me engano, o Raul montou um exemplo, né, em alguma trad que seria essa mensagem da linha do tempo, né?  
**Tatiana Nogueira:** Eu coloquei no confluence velícia gostosinho.  
**Renan Santos:** no de cima aqui. Ah, aqui não precisa salvar.  
**Tatiana Nogueira:** M2 isso.  
**Renan Santos:** Colocou, você  
**Tatiana Nogueira:** Oxe, coloquei. Calma aí,  
**Renan Santos:** salvou.  
**Tatiana Nogueira:** deixa eu acessar de novo aqui. Eu coloquei e eu salvei na minha cabeça. Pera aí.  
**Renan Santos:** Beleza.  
**Tatiana Nogueira:** Eu vou pens.  
**Renan Santos:** Mas eh qual que é a ideia ali?  
**Tatiana Nogueira:** Ah, sim.  
**Renan Santos:** Tá a linha do tempo,  
**Tatiana Nogueira:** Come.  
**Renan Santos:** a gente tem uma primeira  
**Tatiana Nogueira:** Dá um pedacinho pro vovô. E posso comer?  
**Renan Santos:** mensagem,  
**Tatiana Nogueira:** É. Abre aí, por favor.  
**Renan Santos:** é o link que eu tô. Deixa eu ver se atualizando a tela agora.  
**Tatiana Nogueira:** É o mesmo. Ué, eu editei atualizar.  
**Renan Santos:** Ah, agora atualizou aqui. Tá, tá aqui. Deixa eu trocar a tela para vocês verem agora.  
   
 

### 00:37:45

   
**Renato Filippelli:** Isso na prática fica onde?  
**Renan Santos:** Ele colocou.  
**Renato Filippelli:** É tipo  
**Renan Santos:** Então a gente tem sempre que a gente cria uma application lá no par, seria o paralelo low application,  
**Renato Filippelli:** um  
**Renan Santos:** a primeira mensagem que ele faz é essa aqui, ó, de lead criado com os dados do lead e tudo mais, tá? Isso aqui só existe quando é gerado no application, a primeira mensagem do lempo padrão. A e tem mais uma aqui que é sentivo para cadastro lá. Tem algumas lá, tá? Que são default. A sugestão era colocar esse comentariozinho aqui em cima, cliente redirecionado da esteira nova. Não exatamente assim, tá? que a gente precisa colocar um link lá pro backoffice paraa LAAP que foi gerado, que essa é a ideia. Daí eles, a pessoa que for atender esse leader, eles conseguem pegar os dados que a pessoa já preencheu na na antiga, tá? E é comum o comercial mesmo preencher os dados, tipo ele entrar em contato com o cliente pelo WhatsApp, ele mesmo preencher os dados e pedindo pra pessoa, mas se ele tiver esse link, ele já tem lá uma visão de status, consegue olhar alguma informação que já tenha sido imputada.  
**Tatiana Nogueira:** Ô Renan, só pensando da gente fechar o time box aqui que é às 4. É, que que falta passar?  
   
 

### 00:38:47

   
**Tatiana Nogueira:** Porque daí acabou que aqui ficou meio que um refinamento de negócio, né? E aí seria depois legal a gente puxar um refinamento técnico para Tem a história, já que a gente fez iniciativa, tá? Acho que o Renan, eu mandei aqui o link, o Renan criou uns épicos, mas acho que a gente precisa revisar, estruturar melhor. Mas da parte de refinamento de negócio, faltou alguma coisa, Renan?  
**Renan Santos:** Podem comentar aí que eu eu já tive contexto, tá? Então para mim pode ser que tem informação em tela aqui faltando, mas na minha cabeça tem. Ser difícil de eu dizer, tá? Per  
**Renato Filippelli:** Cara, tá, acho que para mim tá claro, não tem alteração no fronte.  
**Renan Santos:** aqui.  
**Renato Filippelli:** O usuário vai ser comunicado via o caminho que tem hoje da esteira atual. Tem alguma alguma ajuste do lado da esteira atual para mandar o cliente voltar?  
**Renan Santos:** Eu entendo que eu até até colocando aqui, ó, para mim seria aqui,  
**Tatiana Nogueira:** Pode ter a tela que o Mateus mandou para mim aqui,  
**Renan Santos:** ó.  
**Mateus Alcova:** Jo.  
**Tatiana Nogueira:** uma de negativa, porque se ele tiver na experiência aí a gente já identificar ali que deu refluxo, por exemplo.  
   
 

### 00:39:56

   
**Tatiana Nogueira:** Acho que Grazone vai acontecer, então ele não vai ver a a tela de oferta, né? Ele vai ver a tela de você foi negado em crédito. É. Aí eu acho que a  
**Gustavo Bertolino:** Mas aí e e se ele entrar de novo pelo Lead Form,  
**Tatiana Nogueira:** gente  
**Gustavo Bertolino:** ele vai conseguir chegar na experiência atual ou ele vai ficar preso nessa tela da nova experiência?  
**Tatiana Nogueira:** então eu  
**Renan Santos:** Hoje ele consegue ir paraa nova.  
**Gustavo Bertolino:** É isso.  
**Tatiana Nogueira:** é  
**Gustavo Bertolino:** Não, tudo bem.  
**Renan Santos:** Ah, desculpa,  
**Gustavo Bertolino:** Ele quer,  
**Renan Santos:** desculpa.  
**Gustavo Bertolino:** ele precisa sair da nova para ir para ir paraa atual.  
**Tatiana Nogueira:** não,  
**Renan Santos:** Ele consegue, ele consegue pra antiga se ele for para de  
**Tatiana Nogueira:** isso. Tá.  
**Gustavo Bertolino:** Mas como que isso é feito?  
**Renan Santos:** forma.  
**Gustavo Bertolino:** é o novo, é o é o novo back, o novo front endirecionar  
**Renan Santos:** Não tô um pouco em dúvida o que vocês estão falando agora. Se ele,  
**Gustavo Bertolino:** pro  
**Renan Santos:** se ele tiver passado por esse fluxo de descarte, ele acessar a experiência nova, se ele vai ser redirecionado para antiga.  
**Gustavo Bertolino:** isso.  
   
 

### 00:40:40

   
**Renan Santos:** É um bom ponto. Eu não tava pensando nisso, tá? Eu, por mim, eu teria deixado ele com a visão descartado,  
**Renato Filippelli:** É,  
**Renan Santos:** mas pro cliente é ruim, né?  
**Renato Filippelli:** pelo pelo que eu entendi,  
**Renan Santos:** Porque ele não sabe essa visão de ter uma lap aqui e uma lap lá. Para ele é uma coisa só, né?  
**Renato Filippelli:** a comunicação ia ser feita de outros modos, não via tela, né? A gente não informar o cliente.  
**Tatiana Nogueira:** Ele vai receber o e-mail, mas se ele tiver é o e-mail.  
**Gustavo Bertolino:** É,  
**Tatiana Nogueira:** Mas se,  
**Gustavo Bertolino:** mas ele vai ele vai ele vai tentar acessar a o autoerviço de novo,  
**Tatiana Nogueira:** mas se ele tiver,  
**Gustavo Bertolino:** né?  
**Tatiana Nogueira:** é,  
**Renan Santos:** se ele recebeu uma mensagem falando que passando o link certo para onde ele tem que ir,  
**Tatiana Nogueira:** acho que não,  
**Renan Santos:** talvez não.  
**Tatiana Nogueira:** ele não vai acessar.  
**Renato Filippelli:** No.  
**Tatiana Nogueira:** É, a o meu ponto é, tipo,  
**Gustavo Bertolino:** Ah.  
**Tatiana Nogueira:** se ele der Grayzone, que é um do um dos leads elegíveis a cair no fall ele vai tá na experiência, eu já poderia dar negativa, mas também acho que tudo bem, ele só recebeu o e-mail falando, ó, não deu certo, segue por aqui.  
   
 

### 00:41:23

   
**Tatiana Nogueira:** Eh, agora tô pensando alto junto com vocês, tá? outro cenário de não é elegível ao perfil ouro, acho que é casado com Greyzone ali, então seria o mesmo critério ali, né? A gente eh ele não passaria da parte de análise de crédito, ele receberia a mensagem depois. Eh, e o caso de refluxo, ele pode estar lá fazendo a biometria, por exemplo, e já dá erro. Aí, nesse caso, acho que todos os cenários, OK, ele não acontecer nada em tela e ele recebeu o e-mail, mas o ideal seria, se ele tá na experiência já dar a negativa na hora, né, que daí é a telinha que o Mateus me mandou.  
**Gustavo Bertolino:** É,  
**Renan Santos:** Т.  
**Gustavo Bertolino:** o que eu tô o que eu tô pensando é o seguinte,  
**Tatiana Nogueira:** Vou consultar o Raul.  
**Gustavo Bertolino:** ele deu erro no na experiência nova,  
**Tatiana Nogueira:** Uhum.  
**Gustavo Bertolino:** aí de alguma forma ele tenta acessar o lead formí cai na experiência atual. Aí ele vai tentar fazer o preenchimento lá de novo ou não vai ter esse cenário, ele vai ser  
**Tatiana Nogueira:** Mas é o que tem que acontecer mesmo quando a gente vai redirecionar ele para fazer tudo na esteira  
**Renan Santos:** E a ele de forma ele vai sempre vai cair na estra antiga, tá?  
   
 

### 00:42:24

   
**Tatiana Nogueira:** atual.  
**Renan Santos:** Quando ele fizer uma segunda vez, porque em teoria ele não deveria ser considerado nenhum account, mas corre o risco de ser ainda, tá? Esse é um ponto de discussão até pra gente testar lá,  
**Tatiana Nogueira:** Tá,  
**Renan Santos:** mas  
**Tatiana Nogueira:** vamos marcar a segunda rodada. Daí eu já vejo com Raul essa questão também. É.  
**Renato Filippelli:** Na verdade é o BFF que direciona naquela flag que a gente criou,  
**Tatiana Nogueira:** Boa noite,  
**Renan Santos:** Eh,  
**Renato Filippelli:** né, de nova esteira ou não. ter que voltar a flag para  
**Gustavo Bertolino:** É isso, é premissa, eu entendo também. É isso mesmo. Tipo,  
**Renato Filippelli:** não.  
**Gustavo Bertolino:** na hora que for feito fall das coisas que precisa acontecer é colocar a flag lá de nova esteira pra  
**Vinicius Rodrigues:** Nessa segunda rodada Tati falou, a A gente pode discutir sobre quem vai ficar com a regra do de elegível ou não fall,  
**Gustavo Bertolino:** false.  
**Tatiana Nogueira:** Iso.  
**Vinicius Rodrigues:** tá? Ô Renan, porque você falou autoecans ali,  
**Renato Filippelli:** Orquestrador.  
**Vinicius Rodrigues:** é que você botou a L ali,  
**Renato Filippelli:** Orquestrador.  
**Vinicius Rodrigues:** cara, e é bem complexo, né?  
   
 

### 00:43:14

   
**Vinicius Rodrigues:** Porque o TX L, por exemplo, ele não escuta resultados da análise de crédito que acontece em proposa.  
**Renato Filippelli:** Não, acho que é o orquestrador,  
**Vinicius Rodrigues:** Então, por isso que eu acho que o orquestrador deveria saber.  
**Renato Filippelli:** mano.  
**Vinicius Rodrigues:** Ele pode até mandar um sinal pro Aelut Luan fazer o papel de comunicar com a antiga e tudo mais,  
**Gustavo Bertolino:** Så  
**Vinicius Rodrigues:** mas a regra de elegibilidade de fallestrador.  
**Renan Santos:** Ele ele, cara, ele já assim, ele já vai dar um sinal que é o descarte, tá?  
**Renato Filippelli:** Vai, vai.  
**Renan Santos:** O descarte da lápis seria o sinal. Eh, o orquestrador não tem regras, ele não decide quem vai ser fallou quem não vai ser fall. Aí é a aplicação que vai que vai reagir à aquele evento que vai decidir, tá? Eu não acho que aqui entra orquestração, tá? Isso aqui é um puxadinho que a gente tá fazendo para rollout,  
**Vinicius Rodrigues:** Hum.  
**Renan Santos:** por de rollout.  
**Gustavo Bertolino:** Mas é tudo bem,  
**Renan Santos:** Faz parte da orquestração jogar o L vai para ser antiga também.  
**Vinicius Rodrigues:** Sim.  
**Gustavo Bertolino:** mas la long simulation que precisa ser notificado de alguma forma, né, para pegar o lead ali e retomar ele do ponto onde ele parou.  
   
 

### 00:44:05

   
**Vinicius Rodrigues:** Sim.  
**Renan Santos:** Isso. Perfeito. Aí, aí para mim quem emite esse evento é o  
**Gustavo Bertolino:** É, é,  
**Vinicius Rodrigues:** Eh,  
**Renan Santos:** LS.  
**Vinicius Rodrigues:** o ponto aqui é quem decide que deve ir pra antiga,  
**Gustavo Bertolino:** pode  
**Vinicius Rodrigues:** né?  
**Renan Santos:** Para mim é o TLS,  
**Vinicius Rodrigues:** É,  
**Renan Santos:** tá? Mas a gente  
**Vinicius Rodrigues:** mas é agora mas você deu uma ideia que faz sentido mesmo. A poderia ouvir o evento de Discarted,  
**Renato Filippelli:** Mas, mas aí  
**Vinicius Rodrigues:** consumir as consumir as steps e  
**Renan Santos:** pode  
**Gustavo Bertolino:** mas aí,  
**Renato Filippelli:** Ah.  
**Gustavo Bertolino:** mas aí quem faz, quem centraliza essa lógica é o orquestrador novo. Aí eu concordo com o Renato de falar,  
**Vinicius Rodrigues:** poder  
**Gustavo Bertolino:** ó, é o orquestrador que tem que ditar quando que vai ocorrer um descarte, porque atualmente qualquer tipo de coisa que ocorre em termos de status ou step, o orquestrador vai lá, pega e ah, é rejeitado ou erro, ah, então descarta o lead.  
**Vinicius Rodrigues:** sim, mas é isso mesmo. o o orquestrador descarta e o auto poderia ouvir o evento de descarte e tomar decisão com  
   
 

### 00:44:51

   
**Gustavo Bertolino:** Ah, entendi, entendi,  
**Vinicius Rodrigues:** base no histórico de steps.  
**Gustavo Bertolino:** entendi.  
**Vinicius Rodrigues:** É uma é uma outra alternativa, tá? A gente tem duas aqui na mão.  
**Renan Santos:** Mati.  
**Gustavo Bertolino:** Boa, boa. Acho que é legal a gente nessa segunda rodada estressar esses cenários, mas bom ponto, Vin.  
**Renan Santos:** Boa, Mateus. Você puder lá lá paraa outra já,  
**Tatiana Nogueira:** Isso aí.  
**Gustavo Bertolino:** M.  
**Tatiana Nogueira:** É, eu também vou.  
**Renan Santos:** só para avisar a galera que eu já chegou.  
**Tatiana Nogueira:** Eu também vou.  
**Mateus Alcova:** Olha  
**Tatiana Nogueira:** Mas aí, Renan, vê, já põe recorrente. Aí, não sei se amanhã mesmo, ver quando fica melhor. Eh, eu farei amanhã pra gente já não perder, né? Ou até porque a semana é mais curta. Aí já deixa recorrente, né? que a gente falou na no retro de ter a recorrência. E aí a hoje ficou meio como refinamento de negócio.  
**Renan Santos:** Ah.  
**Tatiana Nogueira:** Amanhã eu inicio só trazendo a definição lá se joga para uma tela ou não.  
**Renato Filippelli:** M.  
**Tatiana Nogueira:** Vou falar com o Raul.  
   
 

### 00:45:36

   
**Tatiana Nogueira:** E aí a gente foca nessas definições técnicas e já estruturar a história, as histórias no giro e tal. Fechou?  
**Renan Santos:** Boa,  
**Tatiana Nogueira:** Obrigada,  
**Renan Santos:** boa.  
**Renato Filippelli:** Valeu,  
**Renan Santos:** É, olha,  
**Gustavo Bertolino:** Boa.  
**Renan Santos:** eu cortei, eu cortei baixo pra gente por causa do time box que tá,  
**Tatiana Nogueira:** gente.  
**Renan Santos:** mas vocês estão indo pelo caminho certo mesmo de discussão aí da próxima próxima etapa aqui. Eu ia sugerir fazer uma spike, tá, para alguém puxar de fato o que que precisa ser feito e aí apresentar pro time uma proposta e a gente discutir em cima dessa proposta, tá?  
**Tatiana Nogueira:** Ah, tá bom. Se for fazer isso daí,  
**Renan Santos:** É mais fácil do que todas ficarem.  
**Tatiana Nogueira:** é melhor a gente se falar na quarta, então, né, para dar tempo.  
**Renan Santos:** É, não, eu tô tô propondo mesmo, queria entender se vocês preferem assim ou a gente discutir juntos mesmo em em s,  
**Gustavo Bertolino:** Ja.  
**Renan Santos:** que daí eu pego um horário pós dele,  
**Gustavo Bertolino:** Eu é,  
**Renan Santos:** alguma coisa do tipo ali pra gente discutir  
**Gustavo Bertolino:** eu proponho a gente fazer mais uma amanhã,  
**Renan Santos:** também.  
**Gustavo Bertolino:** a gente fecha um pouquinho melhor, deixa mais redondo essa discussão que a gente puxou agora por último e aí estando ela mais redonda, aí a gente delegaria para alguém fazer esse esse spike específico para esse redirecionamento.  
   
 

### 00:46:37

   
**Renan Santos:** Boa. Vamos fazer então mais uma só para fechar negócio, que é a visão de negócio, tá? Sem entrar tanto no técnico e aproveitar para tirar dúvida com a caixa, tipo igual vocês fizeram agora, esteira, esteira antiga vai redirecionar, vai ter alteração do front, front precisar fazer alguma coisa, eh, quando vier pelo lead form, cara, tudo isso é importante considerar, tá? como cenários ali. Eu não consegui anotar tão rápido ali porque eu preciso pular para outra ali, mas a gente pode rediscutir isso no na dele. O único problema de amanhã que a agenda vai tá difícil, tá?  
**Gustavo Bertolino:** M.  
**Renan Santos:** Eu vou tentar pegar um horário que funcione para todos aqui. Eh, mas no pior dos casos,  
**Gustavo Bertolino:** Mas,  
**Renan Santos:** tendo a T,  
**Gustavo Bertolino:** mas é,  
**Renan Santos:** eu eu já  
**Gustavo Bertolino:** mas se tem essa questão da agenda, a gente pro pro plano B,  
**Renan Santos:** funciona.  
**Gustavo Bertolino:** que você que é o que você sugeriu aí, né? Alguém já puxar essa spike e já tentar fazer um estudo desse desse caminho, dessa solução, sabe?  
**Renan Santos:** Boa. Vamos então fechar isso assim que ali eu abro a spike que alguém já a gente já discutiu hoje final da tarde ou amanhã dele. Como tá todo mundo com tesque, tá? Siga com as tes que vocês estão. Não precisa parar para puxar seu spike. Amanhã na dele a gente vê quem tiver finalizando, quem tiver mais tranquilo para puxar. A não ser que terminem hoje, quiserem puxar já, tá? Aí fica como opção aí já. Beleza. Vou lá.  
**Vinicius Rodrigues:** Valeu,  
**Renan Santos:** Boa.  
**Gustavo Bertolino:** Boa.  
**Renan Santos:** Você tá nela também,  
**Vinicius Rodrigues:** falou.  
**Renan Santos:** Mari? Se entrar lá,  
**Renato Filippelli:** Ja.  
**Renan Santos:** se quiser lá, pula também que é legal pegar contexto. Valeu, galera.  
**Vinicius Rodrigues:** Valeu. Ciao.  
**Gustavo Bertolino:** Valeu, pessoal.  
   
 

### A transcrição foi encerrada após 00:48:29

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
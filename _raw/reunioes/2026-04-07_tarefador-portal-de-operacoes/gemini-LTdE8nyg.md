# ð Observações  

 7 de abr. de 2026

## Tarefador - Portal de Operações

Convidados [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com)

Anexos [Tarefador - Portal de Operações](https://www.google.com/calendar/event?eid=NzA2YTUwZDlxbGk1MjAxcm9rbTZmcnY0cXUgdHVsaW8uZnJlaXRhc0BjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.xa60elygvzhg) 

  

### Resumo

Definiram o conceito de “tarefador” como uma estrutura de transbordo para análise humana focada em situações de “gray zone” no fluxo do produto, com o objetivo de construir uma solução mais simples do que as ferramentas atuais.  
  
**Gray Zones Necessitam Análise Humana**  
A discussão inicial definiu que o “tarefador” deve lidar com “gray zones” que surgem quando a automação ou políticas falham, exigindo assim uma análise humana especializada para fraudes ou falhas de fornecedores. Essa estrutura de tarefas se limita a análises de “gray zone” e não a tarefas de consultores comerciais.  
  
**Diferenças e Registro de Decisões**  
Houve comparação entre o tarefador estático de Auto (checklist) e o dinâmico de Home (baseado em Camunda), sendo que as decisões manuais nessas tarefas são registradas no LAP com capacidade de detalhamento. A analogia de “transbordo” foi confirmada, indicando que o tarefador é para casos de exceção onde o autoatendimento não é suficiente.  
  
**Estrutura Simples e Foco Inicial**  
Foi decidido que o foco inicial será construir uma estrutura básica e simples para listar e carregar itens em “gray zone” (fila FIFO), priorizando os componentes de renda, residência e vistoria como primeiros casos de uso. A simplicidade é fundamental para evitar a complexidade das ferramentas atuais, mantendo o sistema de autoatendimento eficiente.

### Detalhes

  - **Definição e Escopo de Tarefas Pontuais**: Renan Santos iniciou a discussão sobre o conceito de tarefas pontuais, que seriam geradas apenas quando necessário para ações humanas específicas, dado o alto nível de automação existente. Aurelio Saraiva expressou uma visão ligeiramente diferente, sugerindo que o termo "tarefador" pode não ser ideal e que o foco deveria ser a criação de uma estrutura para lidar com as "gray zones" (zonas cinzentas), e não tarefas genéricas ([00:00:00](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.utj2rflz3t53)).
  - **Conceito de Gray Zones e Análise Humana**: Aurelio Saraiva explicou que o "tarefador" deve funcionar como uma estrutura para tratar situações que caem em "gray zones" ao longo do fluxo do produto, exigindo análise humana. Essas zonas cinzentas surgem quando os mecanismos de aprovação automática são insuficientes, as políticas são ineficazes ou há falhas com fornecedores externos, como em casos de biometria ou análise documental ([00:01:36](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.vvtthycck0lt)).
  - **Natureza e Escopo das Ações Humanas**: As ações humanas propostas se concentrariam em tarefas voltadas para "gray zones", como a perícia de documentos para verificar fraudes ou a avaliação de dados bancários quando um fornecedor está inoperante. Aurelio Saraiva enfatizou que o escopo deve ser limitado a essas análises de "gray zone", e não associado à formalização em geral ou a tarefas pontuais que consultores comerciais poderiam realizar ([00:02:49](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.d07mbcv4yisx)).
  - **Exemplo de Uso em Vistoria**: Erika Miwa Takahama mencionou que o componente de vistoria, que atualmente tem a análise totalmente feita pela plataforma do fornecedor, pode ser um primeiro caso de uso (teste) para o tarefador. O tarefador seria usado para notificar os analistas sobre novas vistorias que precisam de análise, operando de forma similar ao conceito de "gray zone" de Aurelio Saraiva ([00:04:02](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.bv93j8bqjf1s)).
  - **Mecânica do Tarefador em Home e Auto**: Ronaldo Dias comparou o tarefador de \*Auto\*, que se parece com um \*checklist\* estático, com o de \*Home\*, que é mais dinâmico e baseado em tarefas do Camunda ([00:05:06](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.rf15dmyx7n8c)). O tarefador de \*Home\* é mais do que apenas um marcador de conclusão, pois também registra informações detalhadas, como pareceres de risco imobiliário e valores de garantia ([00:06:19](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.s1fkta2ombff)).
  - **Registro de Decisões e Fonte da Verdade**: Renan Santos levantou a questão de como as decisões manuais, especialmente em \*Auto\*, são registradas, e se isso vai apenas para a linha do tempo. Aurelio Saraiva confirmou que o resultado dessas tarefas é salvo no LAP (Low Application) com capacidade de detalhamento, e \*Autofin\* já começou a utilizar essa estrutura ([00:07:31](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.vv4p8aioz75h)).
  - **Diferenças na Atuação da Formalização**: Renan Santos mostrou o tarefador de \*Auto\* como um \*checklist\* que não se deseja manter nessa estrutura, onde algumas etapas são marcadas automaticamente e outras exigem ação manual, geralmente do time de Formalização ([00:16:22](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.4mancaw3qhhm)). No caso de \*Auto\*, o comercial lida com a carteirização do cliente, mas a Formalização trabalha em filas, com diferentes pessoas pegando a ficha em caso de refluxo e utilizando a linha do tempo para comunicação e histórico ([00:18:20](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.tvceq6ube8z0)).
  - **Visão do Tarefador como Transbordo para Casos Especiais**: Gabriela Marques interpretou o tarefador como um "transbordo" para casos que caem na "gray zone" ou "corner cases", nos quais o autoatendimento não é suficiente e requer uma ação humana para julgamento ou assunção de risco ([00:10:23](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.u8wy2d5m3ary)). Aurelio Saraiva confirmou essa analogia, citando o processo da Serasa como exemplo, onde a análise manual especializada é feita separadamente do processo principal e por uma equipe que não está ganhando comissão ("julgamento frio") ([00:11:37](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.xknyypv55776)).
  - **Integração com o Orquestrador**: Andre Da Silva Cardoso questionou se o orquestrador faria o direcionamento para as pessoas atuarem nessas tarefas ([00:12:38](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.x7oq6ltfwe90)). Renan Santos esclareceu que o orquestrador identificará a "gray zone" e marcará a pendência, mas não fará a resolução do problema ([00:13:54](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.682ix6yvitvu)).
  - **Definição de Gray Zone em Casos de Uso**: Renan Santos sugeriu que os casos iniciais de uso (vistoria, renda e residência) devem ser tratados como "gray zone" por padrão, mesmo que não sejam um problema de análise (refluxo). Aurelio Saraiva concordou, sugerindo que tudo que depende de análise humana seja considerado "gray zone" para facilitar futuras automações ([00:14:46](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.hbty823iwfw2)).
  - **Necessidade de Simplificação e Foco no Autoatendimento**: Gabriela Marques alertou para o risco de criar uma solução complexa demais e sugeriu que o tarefador precisa ser mais simples do que as ferramentas atuais de \*Auto\* e \*Home\*, pois o objetivo é ter um sistema de autoatendimento eficiente ([00:25:03](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.qqp81htuip6l)). A intenção é que o tarefador seja um "transbordo" pouco usado ([00:26:22](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.1jkskjsr6eo9)).
  - **Definição de Escopo e Prioridades Iniciais**: Tulio Coelho Lemos Freitas destacou a necessidade de definir um escopo mais claro, já que o termo "tarefador" é muito amplo, e perguntou qual seria o primeiro foco/cliente a ser atendido, sugerindo \*Auto\* ([00:27:41](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.j1btdup4ru6n)). Renan Santos propôs que os primeiros casos de uso seriam os componentes de renda, residência e vistoria (que serão entregues no Q2), mas também biometria e documentoscopia ([00:34:44](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.pdlylsgtldg)) ([00:36:38](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.sxfiwubnh5ul)).
  - **Proposta de Estrutura Simples e Foco na Base**: Aurelio Saraiva defendeu a construção de uma estrutura básica e muito simples no início, focada em uma listagem de itens em "gray zone" (fila FIFO), sem preocupações iniciais com carteirização ou distribuição de tarefas ([00:40:10](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.k1ci9qh5stpx)). A equipe de CJ Tools deve construir essa estrutura base para listar e carregar as tarefas ([00:41:22](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.nbu18zgqk0ap)).
  - **Ações Futuras e Integração com Times**: Tatiana Nogueira informou que já está em contato com a Formalização de \*Auto\* e \*Home\* para mapear tarefas e refluxos, e irá estruturar uma conversa na sexta-feira com os \*squads\* de \*core components\* ([00:44:37](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.53j5okscl5y9)). Andre Da Silva Cardoso sugeriu utilizar uma reunião presencial de CJ Tools na próxima semana para definir prioridades ([00:47:57](https://docs.google.com/document/d/1GJImREBAKtjneTwNsSRTEJUucIXZN1_TNg6LTdE8nyg/edit?ouid=108913238464406425154#heading=h.vh0mfel9uac4)).

### Próximas etapas sugeridas

  - \[Tatiana Nogueira\] Organizar Reunião: Organizar reuniões com Aurélio, Renan, Ronaldo. Refinar priorização e definir responsabilidades.
  - \[Tulio Coelho Lemos Freitas\] Atualizar Agenda: Adicionar Zé à agenda de quarta-feira. Usar horário para dar continuidade à discussão do tarefador.
  - \[O grupo\] Definir Estrutura: Simplificar escopo focando na estrutura básica do tarefador. Incluir listagem, análise de resultado, aprovação ou rejeição de tarefas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=VD65iOZNjafHoCnegQGNDxIROAIIigIgABgDCA&detailid=standard)

# ð Transcrição  

 7 de abr. de 2026

## Tarefador - Portal de Operações - Transcrição

### 00:00:00

   
**Renan Santos:** E Rome Chico, o Ronaldo pode explicar melhor como é que é, mas a ideia seria tarefas pontuais. Então, só quando necessário, considerando que a gente tem muita automatização hoje, então muita coisa levada de forma automática, quando necessário, ação humana, a gente geraria uma tarefa para essa pessoa e aí a partir dessa tarefa a pessoa resolveria um problema específico, uma pendência, alguma coisa ali e só isso, tipo, não teria mais acesso à fit. Entendo que essa é a visão futuro, tá, defador em comparação que a gente tem agora. Aurélio pode detalhar melhor os também.  
**Aurelio Saraiva:** Tá. Eh, eu até uma visão um pouquinho diferente aqui, tá? Em geral, eh, eh, é que tal é que talvez o nome tarifador não seja tão bom, porque a gente associa com um monte de coisa, né? Eh, talvez a gente possa até pensar em outra estrutura, mas eh eu não vejo o tarefador como um tipo várias tarefas, né, que a gente poderia simplesmente cadastrar ali e a pessoa fazer, por exemplo, ah, uma tarefa ligar pro cliente, uma tarefa mandar um WhatsApp, uma tarefa sabe, verificar se os dados estão batendo ali, né, sabe? Coisas assim, sabe?  
   
 

### 00:01:36

   
**Aurelio Saraiva:** Eu não imagino o tarefador nesse sentido. Eh, na minha visão, ela tá muito mais eh como que a gente cria uma estrutura de gray zoning, tá? Eh, esse que é o ponto, tá? Gre zones, não tarefas, né? Eh, a si, porque assim, a gente tem várias análises ao longo da da esteira, ao longo do produto, né? Que eu preciso de uma tarefa humana. tá para fazer para avaliar algo que ficou numa grade zone, porque ou a gente não desenvolveu mecanismo suficiente para poder aprovar automaticamente, as nossas políticas são ineficientes, fornecedor eh travou no meio do caminho, né, eh para fazer essas análises. E aí é a gente devolve essa essas ações como zone para que uma pessoa humana tome uma decisão, né, e ela não fica com um fluxo parado, tá? Eu vou eh trazer alguns exemplos aqui. Eh, biometria, né? Biometria pode ter uma grone que a face a pessoa não bate, mas eu posso derivar para uma mesa e essa mesa vai fazer um cara crachar do documento da pessoa e vai aprovar, rejeitar. Documento, é a mesma coisa.  
   
 

### 00:02:49

   
**Aurelio Saraiva:** Documento identidade. Chegou ali, né? Eh, eu tenho o documento, eu vou fazer uma avaliação. Se eu tiver um time de perícia internamente acredito, eu poderia fazer um uma uma análise de perícia do documento para verificar se não tem fraude, tá? eh, vistoria, eh dados bancários, porque salv, sei lá, o fornecedor XPO lá ficou fora do ar, né, por alguma razão. Então, eh, são ações, né, que são derivada paraa mesa, né, porque eu eu dependo de de alguma de alguma ação, tá? Então, é isso que eu imaginava de da gente delimitar o escopo, não tarefas no geral, mas tarefas voltada a grade zone, tá? e não também associado à formalização, tá? Imagine que eh eu poderia ter uma equipe dentro da Creditas especializadas em validação de documento, independente do produto. Esse time não tá dentro de formalização, sabe? Não tá dentro da da BU. duas vezes. Eu poderia ter inclusive uma uma estrutura apartada, né, que são eh uma equipe de cinco, seis pessoas, cara, que tá chegando do documento para validar, né, de qualquer BU, de qualquer produto, né?  
   
 

### 00:04:02

   
**Aurelio Saraiva:** Ela tá aprovando, rejeitando, aprovando e rejeitando. Ela não precisa nem interagir muito com a com a proposta de pessoa. Então, eh eh tá muito nessa linha, né? Então, como é que eu crio equipes especializad ou um fluxo de tarefas para fazer essas análises manuais de GR zones, né? e não necessariamente formalização ou tarefas pontuais que o usuário, o consultor comercial poderia tá tá atuando, tá?  
**Erika Miwa Takahama:** Boa. Eh, eu ia comentar, acho que algo nessa linha. Eh, eu tenho falado com Lucas em Usess sobre o componente de vistoria. Eh, e uma das melhorias que a gente tem apontado para esse componente é a automatização da parte do backoffice, eh, que hoje a vistoria é feita, a análise é feita totalmente dentro do fornecedor, né, onde o usuário tem que ir lá, o analista tem que ir lá e e tentar e fazer análise pela plataforma. E aí a gente, eu comentei com ele justamente esse tarefador que eu acho que pode ser talvez uma primeira, um primeiro teste ali, implementação, não sei, eh, de utilizar esse tarefador para, eh, né, avisar, notificar os analistas de que existe uma nova vistoria para análise.  
   
 

### 00:05:06

   
**Erika Miwa Takahama:** Assim, é bem no caso, como o Aurélio comentou mesmo, o funcionamento seria esse, usar para eh avisar que existe, né, tipo uma gray zone lá para analisar.  
**Ronaldo Dias:** É, o meu é um paralelo aqui de alto com home. Eu não sei como é que é exatamente em alto, tá? O o tarefador de alto hoje ele me parece que é um checklist, né? Você sai marcando um tunggle e ele é diferente conceitualmente do de home. E o de home eh até confirmar me parece que é um checklist estático, né? Você tem todas as opções e eles são marcadas, não é dinâmico, né? Não muda ali o o checklist de acordo com o perfil do cliente ou muda. Você sabe o de  
**Renan Santos:** de alto, o checklist não muda.  
**Ronaldo Dias:** alta  
**Renan Santos:** O que acontece de dinamismo ali é automaticamente marcar alguma coisa com base alguma análise automática que a gente fez ou alguma isenção,  
**Ronaldo Dias:** tá boa,  
**Renan Santos:** mas ele sempre mesma ordem, mesmos itens. Yeah.  
**Ronaldo Dias:** boa. O de home ele já segue uma mecânica um pouco diferente, né? Então ele é, como ele é baseado nas tarefas do Camunda, então quando eu tenho uma tarefa de usuário no Camunda, eh, que geralmente é um cenário mais ou menos que o Aurélio falou, né?  
   
 

### 00:06:19

   
**Ronaldo Dias:** Ou a gente tem um grayone e tem que derivar para alguém atuar, ou é algo que não é automatizado e tem que derivar para alguém fazer, tá? Eh, aí você tem uma criação de uma tarefa no camunga que isso reflete no tarefador. Só que o tarefador ele tem mais responsabilidade do que só marcar que foi feito um não. Ele também registra um pouco de informação. Então, por exemplo, eu tenho uma análise de crédito, eh, um parecer de risco imobiliário, por exemplo, de um exemplo até melhor. Eh, a pessoa num sentidente fala que ela concluiu, ela fala que ela concluiu, que ela provou, que o valor do daquela garantia é X, Y, Z. ela agrega mais coisas, tendencia coisas ali dentro também, tá? Para serem vistas no futuro. Então, eh, isso se reflete na linha do tempo de forma mais consultiva, mas a fonte da verdade acaba sendo o daquela decisão, né, o tarefador, tá? É assim que home funciona hoje. Isso é mais dinâmico, tá? Eh, mas já tem essa mecânica de só aparecer de acordo com a necessidade. Você não tem tarefa de tudo, né? Eh, mas não tem o conceito que o Aurélio Presente trouxe, né?  
   
 

### 00:07:31

   
**Ronaldo Dias:** Hoje tá muito associado a uma ficha, né? A gente não tem uma mecânica de um pool de pessoas, talvez até mais cross podendo atender. Isso é seria interessante também. Aí o que a minha provocação é, eu não sei hoje como fica registrado, por exemplo, alguma decisão que que a operação tomou ali, né? Então que precisou ir pro tarefador e resolver manualmente em alto. Se isso vai só pra linha do tempo, imagino que ser uma mecânica comum. Como a nossa linha do tempo vai ter um peso diferente, talvez a gente precisaria de um outro ponto para poder registrar essas coisas que eu não sei se fica no tarifador assim como é em home ou se fica em algum outro lugar, sabe? talvez um backoffice específico mesmo. Aí a gente pode pensar um pouco nesses conceitos.  
**Aurelio Saraiva:** É, o resultado vai na tem na LAP já, tá? Pra gente tem um subrecurso pra gente salvar o resultado de todas as tarefas que são relacionado a grayon também. Eh,  
**Ronaldo Dias:** Mas ele é bem detalhado ou ele é só um rejeitado aprovado.  
**Aurelio Saraiva:** tem não dá para botar um monte de  
**Ronaldo Dias:** Dá para um pouco mais coisa?  
**Aurelio Saraiva:** informação,  
**Ronaldo Dias:** Ah, legal.  
   
 

### 00:08:31

   
**Aurelio Saraiva:** para botar várias de informação. Eh, Autofim começou a utilizar e tá tá utilizando, eles criaram lá pr eletes lá, né? Utilizaria a mesma mesmo modelo, né? Inclusive a a Lamplique também tem um recurso de notas também para colocar notas sobre sobre a operação, né?  
**Tulio Coelho Lemos Freitas:** Gente,  
**Renan Santos:** Autofim já usa essa estrutura de tarefa separada de uma ficha.  
**Aurelio Saraiva:** Eh, não, mas é que eh eles criaram ali, né? Eh, não tá dessa forma como comentou, porque a migração dele foi um pouco do exío lá para poder sair do seu esforce, né? Mas a gente não parou para olhar nessa nessa linha aí, tá? Mas assim, em termos de backend,  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** a estrutura é a mesma ainda,  
**Renan Santos:** Boa. É,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** eu pergunto porque se tivesse algo já aparecido, a gente poderia se basear, né? O o que o que o Ronaldo trouxe é interessante também, tá? Eles tm muita comunicação entre mensagens, eles trocam mensagens pela linha do tempo, né, em alta. Acho que home deve ser parecido ali.  
   
 

### 00:09:32

   
**Renan Santos:** Então, formalização avisa o que que foi feito, algum detalhe da implementação, avisa numa mensagem ali do tempo quando finaliza. Então, a tarefa em si do tarefador de alto, ela não tem eh até tem algumas que t automatização, né? uma mensagem automática, alguma coisa do tipo, mas na maior parte do tempo eles eles mesmos escrevem ele, no texto aberto.  
**Aurelio Saraiva:** Uhum. Eh, Gabi,  
**Renan Santos:** Ela falou que foi na  
**Aurelio Saraiva:** você tem a tava com a mão levantada. Não sei se a Gabi.  
**Renan Santos:** portaria ia perguntar como voltasse.  
**Aurelio Saraiva:** Ah, tá. Não vi.  
**Tulio Coelho Lemos Freitas:** Eh, essa solução que já existe hoje, pelo que vocês estão falando aí, já existe uma solução de tarefa tarefador para auto e também para home. Certo?  
**Renan Santos:** Isso.  
**Tulio Coelho Lemos Freitas:** Vocês poderiam mostrar pra gente?  
**Renan Santos:** Esteira atual.  
**Tulio Coelho Lemos Freitas:** Eh, não sei se vocês têm acesso aí, porque eu nunca vi.  
**Renan Santos:** Posso mostrar?  
**Tulio Coelho Lemos Freitas:** Não sei se a já viu.  
**Renan Santos:** Ah, Gabi voltou.  
**Aurelio Saraiva:** Ah,  
   
 

### 00:10:23

   
**Renan Santos:** Você quiser fazer a pergunta primeiro.  
**Aurelio Saraiva:** volt.  
**Gabriela Marques:** Martin, não, rapidão. Pelo que vocês estão falando e pela fala do Aurélio, eu tô entendendo que o tarefador, aí depois a gente pode pensar outro nome, né? Não precisa ser tarefador, mas vamos chamar de tarefador. O tarefador é como se ele fosse um transbordo para tipo casos que tão na gray zone ou de repente, sei lá, eu entendi que são que são corner cases, não é um tarefador com o intuito de que o time de formalização trabalhe para empurrar o cliente para uma próxima etapa ou para resolver um problema ali de um cliente. Na verdade, o cliente ele deveria se autosservir. A gente deveria ter jornadas preparadas para refluxo,  
**Ronaldo Dias:** M.  
**Gabriela Marques:** porque temos refluxo e o tarefador, o cliente, ele vem para ele em eventuais casos nos quais o autoserviço ele não é suficiente, né? Aí precisa de uma ação de uma pessoa humana, de repente para fazer algum julgamento ali para entender se uma assunção de risco, alguma coisa nesse sentido. É isso.  
**Aurelio Saraiva:** Isso é isso. E eu vou fazer até uma analogia com algo que a gente já tem com fornecedor aqui, tá?  
   
 

### 00:11:37

   
**Aurelio Saraiva:** Por exemplo, a gente tem a Cerasa. A CERASA quando a gente faz a documentoscopia ou biometria, né? Eh, eles têm um processo automatizado deles, tá? de análise, eles devolvem o IPI pra gente se tá tudo OK ou não. Só que existe cenários, né, que a gente tá contratado inclusive que deriva para uma mesa de especialista da CERASA, que é o trabalho humano, que eles vão pegar a foto que a gente mandou e alguém tá fazendo uma perícia manual ali assim, você vai rejeitar ou não aquela operação. E aí quando eh esse time, né, essa esse time ele aprovou, fez todas as análises ali que tem ali, rejeitou, né, eles devolve para IPA e segue nosso fluxo, né? O que eu tô propondo é é uma estrutura muito similar a essa, né? Coisas que eu tenho em GRone que eu não consegui automatizar para tomar uma decisão ou ficou em numa numa zona cinzenta ali, né? E eu tenho que derivar para alguém e fazer uma eh um julgamento frio, tá? E assim, o jogamento frio, que eu digo é é não é uma pessoa que tá vendendo lead,  
   
 

### 00:12:38

   
**Ronaldo Dias:** Yeah.  
**Aurelio Saraiva:** assim, eu poderia ter um time especializado, apartado da BU, fazendo essa análise, né? Ele tá tomando uma decisão fria ali, assim, não tá ganhando comissão, não tá fazendo nada, né? E é uma eu ou uma pessoa que é um time que é especializado naquele tipo de contexto para tomar essa decisão, né? Então, eh, é mais nessa linha de transbordo como você citou também, Gabi.  
**Andre Da Silva Cardoso:** Na minha dúvida é só a gente tá preparado pr as pessoas que vão fazer esses steps jogar, a gente vai ter que fazer em conjunto com outros times, né? Então, por exemplo, a pessoa que tá fazendo biometria deu errado, ela vai jogar em algum lugar pra gente poder tratar. Eh, a pessoa que tá fazendo análise, vamos dizer que deu um problema com o Pix, eh, ela vai est preparada para enviar para outro lugar. A gente tem que combinar isso com todos os outros times, né? Tem isso também, né? Ou o orquestrador poderia fazer isso,  
**Aurelio Saraiva:** Eh  
**Andre Da Silva Cardoso:** Renan?  
**Renan Santos:** O orquestrador ele vai fazer isso em relação ao que é Grayzone, né? Ele vai identificar uma greyzone, ele vai poder marcar que alguma coisa tá pendente isso o orquestrador vai fazer.  
   
 

### 00:13:54

   
**Renan Santos:** o que precisa ser resolvido quando cai em GR zone. Aí o orquestrador não faz, ele só indica que tem o GRON.  
**Andre Da Silva Cardoso:** Então beleza, eu consultaria com o o orquestrador para entender, porque na verdade a minha eu tô pensando lá do CJ Tools, CJ Tools vai ter que consultar de algum lugar para poder mostrar para alguém que precisa ser feito, né? E aí eu consultaria com o orquestrador.  
**Renan Santos:** Sim,  
**Andre Da Silva Cardoso:** Beleza?  
**Aurelio Saraiva:** Isso.  
**Renan Santos:** é essa.  
**Aurelio Saraiva:** Esse ponto, esse ponto não tá todo,  
**Andre Da Silva Cardoso:** Era só essa  
**Aurelio Saraiva:** não tá totalmente eh eh azeitado ainda,  
**Andre Da Silva Cardoso:** definido.  
**Aurelio Saraiva:** tá, André?  
**Andre Da Silva Cardoso:** Maravilha.  
**Aurelio Saraiva:** Então assim, a gente tem que pens onde que a gente vai consultar isso,  
**Andre Da Silva Cardoso:** Beleza,  
**Aurelio Saraiva:** né? Tem tem a LAP, tem o orquestrador, tem várias formas de fazer isso aí,  
**Andre Da Silva Cardoso:** beleza.  
**Aurelio Saraiva:** né?  
**Renan Santos:** É porque você vai ter tanto o Gray Zone,  
**Ronaldo Dias:** M.  
**Renan Santos:** eh, porque eu tô pegando pegando de exemplo as tarefas que a gente já teria, tá, na numa V2 aqui, por exemplo, com residência, renda e vistoria.  
   
 

### 00:14:46

   
**Renan Santos:** Então, vistoria obrigatoriamente é uma atuação humana. Hoje, eh, ele não é uma brazone. Você, você não é isento, você tem uma tarefa. Então, você teria uma tarefa que automaticamente cairia para uma pessoa humana. Você vai ter esse cenário. Eh, isso vale para documento de renda e residência também. Se a gente não conseguir automatizar, tá? Eu acho que não vai rolar, pelo que eu conversei ali com Gui, a princípio, eh, são tarefas que naturalmente cairiam para uma pessoa, então não é um cenário de GR. Nesse caso o isso,  
**Aurelio Saraiva:** É, eu a trataria como grone, tá, Renan?  
**Renan Santos:** isso,  
**Aurelio Saraiva:** Para mim é não,  
**Renan Santos:** mas não é o  
**Aurelio Saraiva:** isso,  
**Ronaldo Dias:** zone do da cheagem automática,  
**Aurelio Saraiva:** isso eu é um grzone que entra automático. É, é um grisone que fic automático grisone,  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** mas assim, grone.  
**Renan Santos:** isso  
**Aurelio Saraiva:** Por quê? Porque a hora que eu quiser automatizar, né, simplesmente eu vou automatizar e ela vai continuar caindo alguns fluxos automatizado, outros para pra mesa,  
   
 

### 00:15:30

   
**Renan Santos:** boa. Na prática, é,  
**Aurelio Saraiva:** né?  
**Renan Santos:** na prática vai ser na prática ele entra como grezone pro padrão. Eh, ele não é um grayzone de análise, né? Tipo que numa análise não funcionou nesses cenários, né? Mas construção do GR e o e você vai ter cenários de refluxo, que é o que a gente fala, né? Então que não é necessariamente uma grisone, você pode ter o refluxo, ah, que é o que hoje gera tarefas, tá? Hoje a gente chama de refluxo dada mesmo. O GR zone é uma estrutura aparecida ali, que é o que gera tarefas para pra formalização, para comercial e tudo mais. Eu acho que só é o que o compró falou, a gente não tem tão azeitado ainda como vai funcionar. Eh, e principalmente a parte de comercial, tá? A gente hoje no telefador até, desculpa, o Túlio, tinha pedido ali, eu não mostrei a tela ainda, que eu colocar aqui, a gente tem algumas tarefas que são comercial, que hoje já não são tão comuns de serem marcadas manualmente porque são todas automatizadas, mas a estrutura ainda existe, tá? Então, do que que era um trabalho de comercial mais antigo.  
   
 

### 00:16:22

   
**Renan Santos:** Então, não se apeguem tanto ao à parte manual aqui. Tudo que tem um computadorzinho aqui já são coisas automáticas, tá?  
**Aurelio Saraiva:** Что?  
**Renan Santos:** Mas isso aqui, isso deveria continuar existindo ainda lá para aquele cenário de cliente não quer falar com ninguém. Eh, desculpa, cliente quer falar com alguém, ao contrário, cliente não quer seguir a serviço sozinho, ele quer falar com alguém, ele quer que alguém ajude ele, ele quer ligar, ele quer conversar. Esse cliente vai precisar falar com alguém comercial aqui que vai entrar em contato com ele, o consultor. E esse consultor,  
**Ronaldo Dias:** M.  
**Renan Santos:** em teoria teria que conseguir subir esses documentos paraa pessoa. Se for no backoffice, OK? se for ele instruindo a pessoa lá no site, OK, mas eh no caso do backoffice, a pessoa precisaria ter tipo saber eh marcar essas coisas, tá? Tipo, olhando para hoje, tá? Se fosse backofice aqui, ele teria essas tarefas aqui de subir documento, a pessoa mandar para ele no WhatsApp e ele subiu documento e tudo mais, só que a gente trata tudo como coisa automática, porque não é uma tarefa manual, tá? Então isso aqui que é o tarefador, Túlio, hoje por isso que é diferente da estrutura que o Aurélio comentou, tá?  
   
 

### 00:17:24

   
**Renan Santos:** Aqui são é um checklist, como o Ronaldo tinha dito, de coisas que tem que ser feitas. Algumas a gente marca automático, algumas cai para alguém fazer manualmente. Então o que que comercial hoje marca aqui? Só essa essa atendimento comercial. Quando eles marcam isso aqui, a gente ajusta as filas para cair para alguém de formalização. Quando cai paraa formalização, a pessoa pega a ficha de ponto a ponta. Então ela vai analisar se o documento tal tá certo, vai analisar se a foto da pessoa que ela mandou é bate com a foto de algum birô externo. Vai fazer tudo isso manualmente até no final da atuação ali do do formalização hoje, que é a emissão do contrato, tá? Então se tudo tiver certo, eles já emitem o contrato e a e atualmente é automático, né? A gente já uma vez que é emitido, a gente já envia automaticamente pro cliente. Eh, mas antes ainda passava para um comercial, tinha mais nossa troca de tarefas, tá? Então isso aqui que é o tarefador, que é algo que a gente não quer manter, né, seguir nessa estrutura, mas só para você ter uma visão do que que é o treifador de  
**Ronaldo Dias:** Tá.  
**Tulio Coelho Lemos Freitas:** Boa. Não,  
   
 

### 00:18:20

   
**Ronaldo Dias:** Posso furar a fila,  
**Tulio Coelho Lemos Freitas:** valeu por mostrar.  
**Ronaldo Dias:** aproveitar e mostrar o de home  
**Renan Santos:** auto.  
**Tulio Coelho Lemos Freitas:** Vai, vai lá, vai lá,  
**Ronaldo Dias:** também?  
**Tulio Coelho Lemos Freitas:** por favor.  
**Erika Miwa Takahama:** perguntar uma pergunta rápida sobre esse daqui de auto. Esse aqui não entraria como uma carterização,  
**Ronaldo Dias:** Sim.  
**Erika Miwa Takahama:** tipo, é a carteira daquele consultor acabou entrando para ele, ele tem que e ajudar, né, durante toda a jornada com aquele cliente.  
**Renan Santos:** No caso de comercial funciona assim. Ele quando cai pro é caracterizado por uma pessoa do comercial e a pessoa o comercial entra em contatizado comercial, o comercial fica com esse cliente até o final. Tem tem corner cases ali que sai desse comercial, mas ele segue com esse com esse cliente até o final. Formalização não, tá? Formalização ela vai vai cair para alguém numa fila, a pessoa pega e faz: "Ah, tem um refluxo, volta pro comercial ou volta para crédito, resolve o que tem que resolver. Quando cai pra formalização de novo, é outra pessoa que pega". Aí que ele se baseia muito no histórico da ficha, né? Tipo, eles vão ver o que que foi feito antes, histórico da linha do tempo, desculpa, que é isso aqui.  
   
 

### 00:19:13

   
**Renan Santos:** Tipo, aqui não vai ter tanto porque é stage, tá? Mas eu posso mostrar um exemplo rápido aqui de que seria produção, tá? Então eles mandam mensagens assim, tipo, com várias informações do que que foi e o pessoal usa isso aqui, tipo, ó,  
**Erika Miwa Takahama:** Entendi.  
**Renan Santos:** comentário, status e emissão e análise e de análise, tipo, eles se comunicam pela linha do tempo para para pegar o histórico e tudo mais,  
**Erika Miwa Takahama:** Uhum.  
**Renan Santos:** tá?  
**Erika Miwa Takahama:** Boa. É, é que me pareceu bem carteira mesmo, né? que vai ficar bastante tempo com aquela pessoa ali,  
**Renan Santos:** É, na prática é rápido o diálo. Eh,  
**Erika Miwa Takahama:** Ah,  
**Renan Santos:** como você consegue,  
**Erika Miwa Takahama:** tá. Pensei que demorava,  
**Renan Santos:** é,  
**Erika Miwa Takahama:** tá?  
**Renan Santos:** você consegue pagar um lead no mesmo dia, né? Então você consegue atender rápido. Formalização leva, acho que eu não lembro mais a média, tá? Mas é uns 30 minutos, acho que era era menor do que a de alto fim a média para fazer a análise completa da ficha, né?  
   
 

### 00:19:58

   
**Renan Santos:** Então não é algo tão demorado assim que leva muito tempo.  
**Tulio Coelho Lemos Freitas:** Boa.  
**Ronaldo Dias:** Deixa eu mostrar rapidinho o de home aqui,  
**Tulio Coelho Lemos Freitas:** Aí vai lá de home,  
**Ronaldo Dias:** gente.  
**Tulio Coelho Lemos Freitas:** por favor, né?  
**Ronaldo Dias:** Eh, o de home vocês vão ver que ele é diferente. Por exemplo, o de alta ele fica mais integrado à ficha de um cliente, né? O de home não, ele é um MDO específico de tarefas, tá? Eh, então ele fica até apartado ali eh da ficha do cliente. E aqui ele é todo baseado nas tarefas de usuários do Camunda, né? Então o Camunda ele tem, eu não vou ter o Camunda aberto aqui, mas você tem tarefas de sistema, né, que são automatizadas e tarefas de usuário, né? E a tarefa de usuário, ela sempre tem uma fila de atendimento atribuída. Então, quando cai naquela fila de naquela naquela fila de atendimento, a nosso sistema de carterização distribui automaticamente e atribui a um responsável. Então aqui eu tô filtrando por todo mundo porque eu não tenho, eu tô em produção, tá? Eu não tenho nenhuma tarefa atribuída para mim, senão, mas se fosse no cenário eh Ronaldo de alguma área aqui específica, eu filtraria pelo meu nome e aí eu viria só as tarefas em que eu preciso atuar, tá?  
   
 

### 00:21:13

   
**Ronaldo Dias:** E aí vai de acordo com com meu escopo de trabalho ali, né? Aqui eu filtrei por risco imobiliário, porque foi até o exemplo que eu tinha dado antes, né? Então a gente tem até um perfil de cliente que a gente avalia de forma automática o a garantia, mas isso representa uns 20% da esteira. O restante cai pro para uma análise manual e aí tem áreas diferentes que atuam, né? Então, por exemplo, aqui eu tenho um cliente que é esse lead aqui, né? Esse aqui é o frame ID desse lead. Ele tá na tarefa de avaliar laudo, ou seja, a gente mandou o para um parceiro, o parceiro fez o laudo e a gente recebeu e a gente tá avaliando se esse laudo tá correto, se tem todas as informações que a gente precisa e imputa essas informações no sistema. E hoje tem um responsável que é o Igor de Souza, né? Então, se eu abro aqui, tem um formulário que o Igor consegue preencher, né? Então, ele dá um o parecer dele aqui. Eh, como não tá atribuído para mim, eu não tenho os botões de salvar, eu não tenho mais coisas, tá? E aí, dependendo do que ele marca, pode expandir mais campos aqui para ele preencher, né? Então, sei lá, reinemição do laudo, ele tem que colocar uma anotação do porque que ele tá pedindo essa reinemissão, qual que foi o problema que teve nesse laudo, que é isso a gente manda depois pro parceiro e fica registrado aqui no sistema,  
   
 

### 00:22:25

   
**Ronaldo Dias:** né? Então, ele tem essa característica de ter preenchimento de informação aqui. E para algumas tarefas essas informações refletem também na linha do tempo, né? Eh, então deixa eu pegar aqui um concluído. Vou filtrar um período aqui essa semana que senão o filtro vai longe. Eh, pegar aqui um parecer de risco imobiliário que eu acho que eu sei que essa vai. Então, ó, esse cliente aqui, ele teve o parecer aprovado, né? E aí, se eu for na ficha dele, eu devo ter lá na linha do tempo uma anotação que fala que ele foi aprovado, tá? Que eu me lembro era isso, ó. Eh, a tarefa de parecer de de risco imobiliário foi concluído por Caikuliano e a decisão foi aprovada. Tarará, ele traz o resumo aqui. Mas isso aqui é só texto, né? Texto livre. Então, até sistemicamente a gente considera o camunda e nesse caso de risco imobiliário vai até paraet. A gente tá até mais estruturado aqui nesse ponto. A fonte da verdade vira et alguns casos não tem, a gente não tá em plataforma, então vira até um pouco o tarefador vira um pouco da fonte da verdade do que aconteceu naquela, naquela etapa, tá? Então essa é a diferença do tarefador de home com de alto.  
   
 

### 00:23:54

   
**Ronaldo Dias:** Ele é bem interessante. Ele agrupa por etapa, tem como ativar a notificação slack para você acompanhar, tem como trocar responsável. Fala quando foi feito, quando terminou. bem completo.  
**Andre Da Silva Cardoso:** que tá nos likes seria útil.  
**Aurelio Saraiva:** É, o só atravessando rapidinho aí, né? Eh, eh, o que eu comentei seria um pouquinho muito parecido aí com o tarefador de home, né? Ou seja, tem uma lista, né, de tarefas que tem que ser concluídas, né? Eu tenho uma análise, eu tenho dados para preencher, eu tenho rejeitar, aprovar coisas do gênero para iniciar, né? Eh, e se eu precisar ver o detalhe da ficha, é um botão para ver a ficha completa do cliente e essa pessoa precisa atuar, né? Beleza, tá interagindo, né? Mas seria muito muito similar a isso aí, né?  
**Tulio Coelho Lemos Freitas:** Boa. Acho que esses exemplos aí ajudam a gente. Sim.  
**Gabriela Marques:** Não, eu eu só quero fazer um um comentário aí, não sei se eu vou falar besteira, que é assim, vocês mostraram aqui pra gente, acho que tanto home como alta, a forma como a gente trabalha hoje, né?  
   
 

### 00:25:03

   
**Gabriela Marques:** são as ferramentas que o que o time de formalização tem para poder, enfim, concluir algum algum tipo de operação. Eu acho que talvez eh o mindset do tarefador, apesar do Aurora ele ter comentado que é bem parecido com o de com de home, talvez seja algo mais simples, porque assim, eu não acho que a gente tem que ter um tarefador que a gente siga no mesmo formato de trabalho que existe hoje, até porque hoje eu entendo que essas atividades, essas essas ferramentas que existem são ferramentas que são essenciais pro time de formalização conseguir dar continuidade para toda e qualquer operação, que é basicamente o que eles fazem hoje, né? A gente tem processos que dependem muito de formalização para eles seguirem. Por quê? Porque hoje as nossas jornadas, nem de auto nem de home, eu acho que talvez consignado é a que esteja mais preparada, mas ainda não tanto, elas não conseguem lidar com refluxo, né? O cliente ele acaba tendo que derivar para um consultor, tanto que os nossos percentuais de alto serviço eles são baixíssimos, né? E a gente tá querendo mudar isso. A gente tá querendo ir para uma jornada no qual o cliente ele consiga se se autosservir num caminho feliz ou não. Então, talvez o tarefador que a gente tá falando, a gente possa usar tanto auto como base, né?  
   
 

### 00:26:22

   
**Gabriela Marques:** Talvez ali a forma, né? igual o Aurélio falou, ah, ele mostra exatamente tarefas concluídas p talvez a gente use, sei lá, a interface dele ou algo nesse sentido, mas eu imagino que talvez seja algo mais simples e que seja algo que a gente não vai usar tanto quanto a gente usa agora. vai ser um transbordo. Então eu preciso garantir que o que vai transbordar eu tenha uma pessoa ali que consiga fazer o o vou usar a expressão que o Aurel usou, né, o julgamento frio, mas só pra gente tomar cuidado para não ir para uma solução que ela seja complexa demais e a gente acabe fazendo um contrtrol C, conttrol V do que existe hoje, porque eu acho que não é esse o objetivo. A gente também precisa ter uma mudança de mindset para poder ter um tarefador que ele seja eficiente, mas acredito que mais simples do que o que existe hoje.  
**Tulio Coelho Lemos Freitas:** Gabi, e aí eu concordo 100%, isso vai em linha de do que eu vou falar aqui. Eu não fui fui falando eh vocês foram falando aí, discutindo, mostrando as as soluções que já existem. Foi muito bom e claro, é o nosso primeiro papo, então tá sendo, para mim já tá sendo ótimo aqui, a gente tá tocando nesse assunto.  
   
 

### 00:27:41

   
**Tulio Coelho Lemos Freitas:** Mas algumas perguntas que assim eu fui anotando aqui, tem coisa para caramba e a gente pode responder algumas agora ou pensar eh eh para um segundo papo, né? Mas assim, primeira coisa é a gente precisa definir um escopo melhor, assim, eh, que eu falo, é tipo tarefador tá muito grande, eh, existe auto, existe home, existe vistoria, existe biometria, existe documentoscopia, existe tipo um tanto de coisas. Então, uma das coisas assim que a gente deveria pensar é beleza, qual deveria ser o primeiro foco, o segundo foco? A gente vai focar primeiro nas soluções de de biometria, beleza? A gente vai olhar paraa home primeiro porque eles estão mais prontos. A gente vai olhar para auto primeiro. Eu sei que o nosso mindset não é focar eh numa solução para uma BU específica. A gente sempre tem que tá construindo, pensando que deveria servir para todas.  
**Aurelio Saraiva:** Ah.  
**Tulio Coelho Lemos Freitas:** Mas qual seria o nosso primeiro cliente? Tipo assim, quem que eu vou atender primeiro? É Autoe que tá vindo pr pra nova arquitetura. Eh, aí já abro, tá, Ren?  
   
 

### 00:28:44

   
**Tulio Coelho Lemos Freitas:** Vou vou vou falando, vou falar algumas coisinhas aqui. Aí já já abre. Eh, aí outra coisa que a gente tem que entender é tipo de onde que deveria consumir o dado? O dado já tá pronto das tarefas. Eh, a gente vai ter uma plataforma para criar essas tarefas ou as tarefas já existem e já vem prontas de algum lugar que a gente consome? Eh,  
**Aurelio Saraiva:** Ok.  
**Tulio Coelho Lemos Freitas:** outra coisa, quem deveria eh aí vai em linha de de disso que eu acabei de falar, quem deveria criar as tarefas, é algo que uma máquina tá fazendo? Tipo, é algo que, tipo, tá lá por trás dos panos ou sei lá, vai ter um gerente ali, um Aurélio, um, sei lá, uma Gabi criando tarefas para usuários específicos. Isso deveria cair para um usuário específico ou deveria cair para um pool de de usuários que quem pegar primeiro, que é um pouco que a Érica falou, tipo, a gente vai ter um é um carterizador, eh, para qual usuário deveria ir, seria específico ou um pool e alguém puxa tipo uma carterização surpresa? Eh, que mais?  
   
 

### 00:29:44

   
**Tulio Coelho Lemos Freitas:** Pera aí que eu fui anotando aqui, tá? Eu tô julgando aqui só pra gente ir pensando, tá? Talvez vocês já tenham algumas respostas. Eh, a gente deveria começar por por formalização, eh, que é o talvez o que mais uso, ou pelo comercial. Eh, esse o o usuário desse desse tarefador que a gente tá falando, ele vai poder consultar o histórico das tarefas que ele já realizou. Eh, ele vai ter alguma ação, igual vocês mostraram nos exemplos de auto de home aí, no qual ele consegue abrir uma nova tela para ver algumas informações e conseguir descrever algo e e ter alguma ação de aprovar ou reprovar. Como é que vai ser isso? Eh, para quem vai a visibilidade dessas tarefas? Só o só o usuário que vai tá aprovando ali que vai ver ou o gerente dele também vai ter que ver em algum lugar? Alguém vai conseguir consumir essa informação? Eh, porque se ficar só pro cara ali, fica meio X, a gente não vai saber se ele fez ou não quem vai consumir. Então, a gente tem que pensar na visualização maior de questão de hierarquia, de de gerência dessas tarefas.  
   
 

### 00:30:49

   
**Tulio Coelho Lemos Freitas:** Eh, que mais? Quem que deveria aí? Talvez o mais importante aqui para nesse momento agora, o cliente, né? Quem que é o stakeholder que a gente deve atender primeiro assim, né? Isso. Por que que eu falo primeiro? Porque no dia 20 de de abril a gente finaliza a entrega da Low Application. a gente deveria começar a trabalhar. Quando eu falo começar a trabalhar, é ter coisas para desenvolver ali no dia 21 pro time. 21 é feriado também, né? Mas eh pro time. Então quer dizer que a gente tem o quê? 15 dias aí eh de descovery para esse assunto. Então para deixar tarefas prontas e histórias escritas, né? Pensando no no me velocidade do time. Então quem deveria ser o nosso cliente? Eh, a gente tá a gente vai falar com o Autoeit primeiro, com formalização de Autoeit. Quem é a pessoa chave que poderia estar nos balizando?  
   
 

### 00:31:37

   
**Tulio Coelho Lemos Freitas:** Olha, vamos fazer isso, não vamos fazer aquilo. Eh, senão fica um negócio muito solto e a gente acaba não saindo do lugar. Eh, então assim, e qual a expectativa de de entrega, da primeira entrega de datas, etc. Então, tudo isso aqui eu fui anotando, foi mal ter falado demais aí, mas é que são coisas super importantes que a gente precisa ter. Eh, porque assim, querendo ou não, é um descover. Eh, é um descobro que a gente tem que fazer e é um descobro que nesse momento aqui, nesse papo que a gente tá tendo, que é o primeiro, ele tá um mar de de coisas assim, a gente precisa chegar num rio para chegar numa lagoa para chegar num, sei lá, num pesque pague pequeno ali. E a gente precisa de ajuda para saber qual que é o quem que vai nos direcionar com isso, se é esse fórum aqui mesmo. E para isso a gente precisa dessas definições. E aí, sei lá, se por trás vocês vão se os clientes, né, aqui, né, que eu imagino que seja Aurélio, Tati, Renan e Ronaldo, vão, vão se conversar para trazer essas respostas pra gente ou a gente deveria puxar papos como esse pra gente ter essas respostas juntos.  
   
 

### 00:32:40

   
**Tulio Coelho Lemos Freitas:** Eh, e sendo que data é um negócio que é importante também, então falei para caramba, mas quis jogar tudo isso aí. Bastante gente com a mão levantada aí. Vamos lá. Vai lá, Ren primeiro.  
**Aurelio Saraiva:** Ча.  
**Renan Santos:** É, eu ia partir do que a Gabi trouxe ali, tá, de que as tarefas seriam eh simples, porque a gente deveria focar no auto serviço, tá, pra maioria delas. Aí eu vou até mostrar aqui uma visão do layout que a gente tinha lá do início ainda, tá? Visão de praia, né? Eu gosto desse termo de visão de praia, que é o que em teoria, tá, a gente teria entregue em V2. Eh, em V2, não, desculpa, Q2. Em Q2, pelo que a gente alinhou, a gente teria entregue esses componentes que estão em verdinho aqui, tá? Oferta já vai ser entregue na primeira, mas a gente já teria reestruturação, teria comprovante de renda, comprovante de residência e vistoria. Eh, pensando nesses componentes novos que eu comentei lá, que eles vão ter GRON por padrão, tá? Então, renda a gente vai depender de alguém, vai ser um resone padrão.  
   
 

### 00:33:46

   
**Renan Santos:** Residência vai depender de alguém vai lhe dar zone. Pistoria sempre tem tarefas lá. Hoje não forador, né? Eh, todos eles, cara, podem ser resolvidos no outro serviço, tá? Óbvio que depende muito do tipo de eh refluxo, que é o que a gente chama ali, né? Tipo de problema. Então, o que que acontece na prática aqui? E aqui eu tô falando muito de formalização ainda, tá? Sem considerar comercial, mas vou passar o fluxo atual, né? Então, digamos que hoje eu tenho lá meus comprovante de renda para subir, eu subo, vai cair para alguém de formalização, tem uma tarefa para alguém de formalização. Essa pessoa vai conferir e vai ver se bate, sei lá, o que tá no meu no meu comprovante com que eu informei ou com que o Birô informou. Se não bateu, ela tem que pedir ou sei lá, se eu ganho mais no meu comprovante do que eu informei, o que birou informou, pode ser que eu só preciso ajustar na ficha, não preciso, não é um refluxo, tá certo? Tá OK? O comprovante vale mais do que o birô externo. Se for menos, pode ser que eu tenha que pedir pro cliente mandar um documento novo.  
   
 

### 00:34:44

   
**Renan Santos:** Eh, isso que é o que a gente chama do refluxo. Então, se eu precisar que o cliente informe mais prefação, tem refluxo. Esse refluxo de enviar um novo documento, ele pode ser feito em tela, pode ser feito em outro serviço. Eu possoar uma comunicação pro cliente, falar: "Ó, preciso que você suba um comprovante novo porque, sei lá, não bateu com o que você informou. Não sei o que, o quanto eu posso abrir informação, tá? Mas eu consigo pedir que é o que o comercial fez hoje. Hoje cai pro comercial, o comercial liga manda mensagem pro cliente, pede para mandar o comprovante. A diferença só é que é mais conversacional, obviamente, né? É uma relação melhor a pessoa conversando do que uma mensagem automática, mas dá para fazer. Direciona a pessoa pro site, eu tenho lá na mesma componente comprovante de renda lá para subir o comprovante de novo. Resolvido o refluxo, não preciso de tarefa de refluxo, mas eu ainda preciso da primeira tarefa para fazer essa primeira análise, tá? Então, eh, qual que seria o in case que eu vejo aqui? Tipo, o primeiro de case que você comentou serão esses três componentes aqui, tá?  
   
 

### 00:35:35

   
**Renan Santos:** Vistoria, ele é menos importante agora porque vistoria num era um fornecedor externo. A pessoa recebe lá no, eu não sei se eles estão notificados, tá? Direto no fornecedor, não lembro agora, mas eles acessam lá a autovist, as fotos que o cliente manda estão lá no Autovist, eles validam por lá. A única coisa que eu acho que eles fazem na relação da ficha é gerar um laudo, que a autovista gera um laudo, eles sobem esse laudo num documento, num numa ficha. Eh, isso teria que ver se precisa ser uma tarefa, se dá para automatizar, enfim, mas é o único que é mais apartado, tá? Renda e residência interna. Eh, pensando que alguém tem que revisar, eu preciso que essa pessoa receba esse documento, eu preciso que ela tenha as informações necessárias para fazer a comparação, seja lá qual for a comparação que ela tem que fazer, e que ela consiga validar, concluir uma tarefa, enfim, falar se tá certo ou não, ouciar caso tenha um problema. E aí essa esse pendenciar tá já foge do escopo do backoffice a princípio, tá? considerando que a gente poderia fazer em alerviço. Se não for feito em autoserviço, se a gente não conseguir resolver em autoserviço, aí entraria uma atuação que a gente fala que atuação do comercial hoje, do consultor comercial.  
   
 

### 00:36:38

   
**Renan Santos:** O consultor entra em contato com o cliente, eh, aí já entra num numa coisa que eu preferia deixar pro futuro, tá? atuação comercial, não puxar em Q2 ainda, eh porque depende de hã várias outras discussões pra gente entender como deveria ser o um o a opera operacional disso, tá, no backoffice. Mas seria isso aqui, acho que o minha visão aqui de uses iniciais. Tem outros possíveis grayzones que a gente tem aqui que eu sinceramente não tenho certeza de como tratar. Tipo grzone biometria. Eu não sei se eu posso simplesmente pedir pra pessoa fazer biometria de novo sem fazer uma análise manual para entender o por que deu zone, qual foi o motivo. Eh, você tem que fazer alguma coisa, comparação manual. Documentoscopia, a mesma coisa, não sei se eu consigo fazer automático, tá? Então se esses dois aqui a gente já tem. Que que a gente vai fazer hoje na V1? Descartar. Se de zone aqui a gente descarta porque não tem análise. Então seria entraria nesse scopo também já de primeiras tarefas, tá? E aí respondendo a primeira dúvida que você tirou, primeiro seria alto mesmo. Mas acho que já vale pensar em como o home atua também, porque se a gente criar uma estrutura hoje que funciona para alta e não funciona para home, é uma adaptação no futuro que a gente tem teria que refazer para ser mais agnóstico, tá?  
   
 

### 00:37:50

   
**Renan Santos:** Então home entra muito como visão. No futuro a gente vai ter home também. que que eu poderia já pensar hoje, talvez para ter no futuro. Então, faz parte do que do Discovery ali, uma decisão do Discovery, tá? Eh, acho que balizando bem isso, cara, acho que foi tua primeira dúvida. As outras eu já nem lembro mais, daí acho que melhor pegar listar certinho e tudo ali. Eh, mas outra coisa que só queria comentar antes de passar a bola aí, acho que a gente não não stakeholder assim, não é só a gente aqui, tá? eh formalização, eles têm uma forma de atuar hoje, eles vão ter uma forma diferente de atuar no futuro. Então, tem que entender com eles o que é feito hoje, o que é obrigatório hoje, o que que é regulatório hoje. Então, putz, eu preciso ter um laudo na ficha obrigatoriamente porque é regulatório, sei lá. Então, e esse tipo de coisa quem vai saber explicar é o time de formalização. Ele vai sempre confirmar isso. A gente vai dar mais mais um direcionamento aqui. Vai  
**Ronaldo Dias:** Eh,  
**Renan Santos:** lá.  
**Ronaldo Dias:** que eu ia comentar aqui, acho que você falou muito do que eu ia dizer, tá?  
   
 

### 00:38:52

   
**Ronaldo Dias:** Da gente, acho que até até a frase da do texto que a Gabi mandou ali, da gente escolher alguns casos de uso, e eu acho que na minha opinião é bem essa linha, eh, e ver qual é a estrutura necessária pra gente viabilizar isso, tá? Acho que na minha leitura, o papel do CJ TS é criar a estrutura nesse nosso contexto aqui. A implementação de cada uma desses pontos deveria ficar com com seu respectivo squad ali, porque quem tem domínio sobre aquilo, né? Mas como a gente tá criando os a base, não dá pra gente fugir de entender um pouco de como funciona, até para saber a necessidade que a gente deveria resolver, tá? E aí acho que só trazendo uma mais aqui a minha leitura que eu acho que foi até um ponto que o Túlio comentou, né? Eh, eu não iria numa leitura muito passiva em em CJ2, sabe? Vocês receberem os requisitos. Eu acho que é importante eh CJ2 eh tem um papel mais protagonista até nessa nessa construção dessa base, tá? Acho que obviamente todo mundo aqui dá input, mas a governança no final das contas é de CJ2, tá? Eh, acho que isso até ajuda pra gente não vir com uma visão muito enviezada de um determinado produto. Obviamente a gente vai olhar inicialmente pro para alto, né?  
   
 

### 00:40:10

   
**Ronaldo Dias:** Mas no futuro uma governança disso aqui não deveria ser algo específico, exclusivo de alta, tá? Aí acho que acaba quem tendo uma visão um pouco mais cross acaba sendo CJ nesse ponto, tá? Yeah.  
**Aurelio Saraiva:** Eh, eu acho que tem muita coisa, tá gente? Eu acho que a gente tá olhando para muitas coisas aí e assim, se a gente for olhar cada um desses pontos que toma procir, a gente talvez não saia do lugar, tá? Sim, gente, eu iria, você não disser, tá? Eu iria para uma estrutura muito simples, tá? O que que é muito simples? É uma listagem. Eu tenho uma tarefa, um item que ficou no magizone, eu acesso uma tela, eu analiso o resultado, aprovo rejeito e faço o que preciso, sabe? Não tem carterização, não tem distribuição, assim, gente, listagem básica no começo, sabe? Eh, a gente faz carterização, distribuição, quando essa lista começa a crescer demais, aí começa a complicar e eu preciso distribuir. Enquanto eu não tenho eh esse problema, eu não preciso me preocupar com cidção. Para mim, pode ser uma lista FIFO ali, é o último o último que entrou, o primeiro a sair, sabe?  
   
 

### 00:41:22

   
**Aurelio Saraiva:** Eh, alguém tá ali acessando, n sejam básico, F5, dando na tela, clica na tarefa, acessa, gente. Bem, bem simples, tá? E e aí a gente pode pegar um desses casos aí, por exemplo, compravante de renda, né? Vai ali, pega o que o usuário informou, coloca moda esse na tela, né? Eh, dá as ações pro usuário, avançou e terminou, tá? Eu acho que a gente tem que dar uma simplificada nesse cenário, tá? senão eh, a gente, eh, eh, existe muitas variáveis ali em volta, tá? E pode ser que tudo isso mude daqui a se meses, tá? Então, a gente precisa eh fazer as coisas andarem nesse sentido, tá? Qual que é o principal eh o escopo para CGU aqui na minha visão aqui? Construir a estrutura básica disso aqui, tá? Eh, como que eu vou listar essa essas tarefas, né? Qual que é a estrutura base que eu vou carregar as tarefas? Como por exemplo, a Érica fez ali a parte de como carregar a ficha de application, né, da Long Application.  
   
 

### 00:42:24

   
**Aurelio Saraiva:** Tem uma estrutura, tem o header, tem uma estrutura, como que é organizado, né? E assim a gente tem o wide frame para cada para para as tarefas, elas elas são iguais, sabe? Eu tenho o meolinho que eu vou mudar de acordo com o tipo de tarefa, né? Então, eh, desenhar essas estruturas, né? E depois a gente vai criando as tarefas uma a uma conforme a gente vai precisando, né? E aí os detalhes pá, da onde que a gente vai puxando essas tarefas coisas a gente, isso aí a gente pode ver durante a implementação, eh, durante o, eh, o, o, o caminhada dos processos aqui, tá? Eu acho que não é um bloqueante pra gente começar a seguir a esse processo, tá? Só para eu assim, eu só queria só pra gente aterriçar na eh no curto parada, sabe? senão eh, minha preocupação a gente olhar muita coisa e às vezes não sair também do lugar, né?  
**Gabriela Marques:** Eu eu concordo com o Aurélio, acho que eu vou chover no molhado aqui. Acho que a gente tem que tomar cuidado porque essa entrega ela pode se tornar muito grande se a gente complicar ou se ela acabar seguindo por um caminho que não deveria.  
   
 

### 00:43:31

   
**Gabriela Marques:** Então acho que tem que ser simples, eh, pra gente conseguir sair do lugar, pensar ali no curto prazo, até porque, como a Orel comentou, pode ser que daqui se meses ou até menos a gente mude o conceito do tarefador. A gente tem que operar de uma outra forma. nele, porque a gente tá mudando o nosso nosso mindset. Então, acho que a gente tem que ir por um caminho simplão aqui mesmo para poder entregar rápido. Eh, e aí talvez uma forma da gente entender por onde começar. Acho que eu e a Tati, a gente até falou sobre isso semana passada, eu não lembro o que que a gente tava conversando, mas é formalização, já tem um mapeamento dos principais casos de uso de refluxo, de gray zone, pá. Eles têm isso bastante prontinho lá. Então eu acho que a Tati já deu até uma investigada nessas coisas na semana passada ou  
**Tatiana Nogueira:** M.  
**Gabriela Marques:** retrasada, se eu não me engano.  
**Tatiana Nogueira:** Sim.  
**Gabriela Marques:** Então talvez vale a checar o que que eles possuem lá já de mapeamento para entender se eles têm um norte de onde a gente deveria começar aqui. Qual caso de uso a gente pega? Vai ser comprovante de renda, vai ser biometria? Eu acho que vale como um balizador.  
   
 

### 00:44:37

   
**Gabriela Marques:** E no meio de tudo isso a gente também toma cuidado. Eh, porque acho que ah, lembrei, porque que que a gente tá falando isso, Tot? Porque esses esses casos de formal de formalização, eles deveriam ser tratados no refluxo. Eu acho que o tarefador ele é um complemento do refluxo. Então, aí as regras do que que vai pro tarefador,  
**Aurelio Saraiva:** Ja.  
**Gabriela Marques:** elas precisam estar muito bem definidas. O que que é uma grayzone de vistoria? O que que é uma vistoria que é um refluxo que o cliente vai atuar versus o que é uma vistoria que tem que ir para um GR zone para eu ter uma pessoa humana tomando uma decisão? Então acho que essas duas coisas elas elas conversam bem e eu acho que a gente tá no timing certo aqui de poder olhar para para isso agora. E Túlio,  
**Tatiana Nogueira:** É o zoom.  
**Gabriela Marques:** todas as perguntas que, desculpa, Tapi, e todas as perguntas que você fez aqui, Túlios, elas são super válidas e são perguntas que elas vão estar dentro do nosso discovery, né? A gente vai ter que aterrizar esses pontos para poder entender qual caminho a gente vai a gente vai seguir.  
**Tatiana Nogueira:** É, a gente já fez um primeiro papo, a Érica participou comigo com o time de formalização de auto e home.  
   
 

### 00:45:48

   
**Tatiana Nogueira:** Então eles já estão mapeando em alto pelo menos. Eh, e aí acho que são dois blocos, né?  
**Aurelio Saraiva:** He.  
**Tatiana Nogueira:** Tem essa questão do que que eles fazem ali de tarefas e o que que é refluxo. Essa parte de refluxo eu já tô estruturando para conversar na sexta-feira. Daí é uma agenda que o Túo participa também e participa todas as squads de core components. Então tem coisa que dá paraa gente fazer nos componentes, né, em cada um dos componentes, que daí vai ser coisa pro Gui, coisa pro Lucas, eh, e vai ter coisa que vai ser na hub também, que daí vai ficar com a gente. Gente,  
**Renan Santos:** Acho que até para complementar ali, né? Tipo, então, eh, é bastante coisa, mas a estrutura que a gente vai criar é uma estrutura única que vai resolver esses pontos, né? Quem vai fazer de fato ã tratar como resolver cada um dos times responsáveis por cada um desses desses GRE zones, né? Eh, como eu falei ali para V1, na V1 agora a gente não tem nenhuma tarefa obrigatória que tem que passar pro humano obrigatoriamente, mas a gente pode ter visõ de documentoscopia, de geometria, de nor customer, porque são análises eh políticas de normer, política de contrato, tá?  
   
 

### 00:46:51

   
**Renan Santos:** São políticas e análises que a gente faz ali que podem não ter uma resposta. Hoje a gente vai descartar eh outras opções é a gente é cair para uma tarefa, né, que é o GR zone que a gente tem, alguém conseguir resolver isso manualmente e aí a visão de refluxo que eu tenho é pós Grezone, tá? Eh, o GRON é que gera refluxo. Primeiro cai para uma pessoa, essa pessoa marca um refluxo. Refluxo é necessidade de refazer alguma coisa que o cliente já fez, né? eh, precisa reenviar um documento, precisa reinserir alguma informação. Isso depende de uma análise a partir de uma primeiro. Então, ah, acho que não tem, que eu quero dizer com isso? Esse tarefador ele não tem que tratar refluxos, né? Ele vai tratar que grison, que depende de um humano ali para uma atuação humana. a atuação humana quando ela tendenciar, quando tiver um problema ali, ela vai resolver essa tarefa, não consegue resolver, precisa de alguma informação do cliente, aí que ela marca que aquilo é um refluxo, que é uma pendência, acho que para alta fim ela é pendência que ele chama os nome, né? Eh, e isso gera uma ação, que é o que eu comentei, pode ser resolvida pelo cliente em tela, se a gente quiser fomentar outro serviço, acho que é a ideia.  
   
 

### 00:47:57

   
**Renan Santos:** E ou se não puder alguém teria que entrar em contato  
**Tulio Coelho Lemos Freitas:** Boa. Bom, pessoal, acho que foi um primeiro bom papo. Eh, a gente vai precisar digerir essas informações aqui, eh, tentar organizar de uma forma que que faça que seja mais fácil. Inclusive as próximas discussões, a gente deve puxar vocês para um segundo papo, eh, o quanto antes, não sei se essa semana ou no início da próxima, a gente digerir isso. E aí, eu, Érica aqui, Gabi, a gente vai e e André, né, do time do CJ Tools, a gente vai evoluir esse tema e vamos dando a visibilidade e acionando vocês aí, principalmente TAT, né, que que diz que já tem uma primeira priorização ali, eh, de uso de de eh use case, né, e a gente vai se falando. Acho que é um foi um start aqui, um kickof que a gente fez e foi muito bom pelo ponto de vista de todo mundo ter trazido seus pontos. E a partir de agora a gente dá da skicof e começa  
**Tatiana Nogueira:** Não sei se a gente pode revisitar esse tema para eh tem umas agendas semanais ali com  
**Tulio Coelho Lemos Freitas:** evoluindo.  
**Tatiana Nogueira:** Aurélio, com Renando.  
**Andre Da Silva Cardoso:** aqui.  
**Tatiana Nogueira:** Acho que a gente pode dar uma organizada com Ronaldo também e aí na sexta a gente pode refinar ali priorização, quem faz o quê. Pode ser. M.  
**Tulio Coelho Lemos Freitas:** Tá bom.  
**Andre Da Silva Cardoso:** E semana que vem tem um presencial, então a gente pode sentar numa numa sala e elencar e conversar mais o imperson ajuda nesse ponto a definir prioridade, entendeu? Eu acho que vale bastante nesse  
**Tulio Coelho Lemos Freitas:** Sim, com certeza, André.  
**Andre Da Silva Cardoso:** sentido.  
**Tulio Coelho Lemos Freitas:** E ah,  
**Gabriela Marques:** Boa.  
**Tulio Coelho Lemos Freitas:** e inclusive a gente tem a gente tem, só para finalizar, a gente tem a reunião eh de CJ Tools na quarta-feira, eh já tá até marcado o presencial, a gente pode usar essa agenda que já tá marcada na quarta.  
**Andre Da Silva Cardoso:** Мая.  
   
 

### A transcrição foi encerrada após 00:50:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
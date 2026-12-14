# **ð Observações**  

 set. 2, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA5MDJUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?usp=drive_web&tab=t.hyr2pkl199iq) 

  
  

### **Resumo**

Reunião abordou divergências em dados veiculares e aprovou solução temporária via ajuste manual de cadastro.  
  
**Divergências na UEF**  
Identificou-se uma falha de integração nas APIs que causa inconsistências nos dados da Unidade Federativa. Essa discrepância tem travado o fluxo de formalização de veículos manualmente.  
  
**Solução de Contorno**  
A equipe decidiu permitir a edição manual da Unidade Federativa na etapa de formalização. O sistema será ajustado para disparar o recálculo automático da oferta após a alteração.  
  
**Aprovação do Desenvolvimento**  
Foi aprovada a implementação imediata deste paliativo para evitar a perda de vendas. O esforço foi justificado para manter a operação fluida enquanto a solução definitiva segue pendente.

  
  

### **Decisões**

## **Alinhada**

  - **Solução paliativa para divergência de UEF aprovada** Foi definida a implementação de uma solução paliativa para a divergência de UEF, permitindo a edição do campo na tarefa de formalização com acionamento de recálculo automático da oferta, enquanto a solução definitiva permanece dependente da equipe de Motores.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Atualizar Artefato: Atualizar o artefato técnico com o escopo definido para a solução paliativa, que inclui a permissão para editar a UF na tarefa de formalização e o recálculo automático da oferta.
  - \[Vinicius Rodrigues\] Criar Tarefa: Criar a tarefa específica para o desenvolvimento da solução paliativa no board com base no artefato atualizado.
  - \[Renan Santos\] Preparar Resumo: Preparar um resumo das últimas conversas e escopos para o refinamento desta tarde.

  
  

### **Detalhes**

  - **Desalinhamento da UEF (Unidade Federativa) entre APIs**: Vinicius Rodrigues detalha um problema de divergência nos dados da UEF do veículo que tem impactado a esteira. Ao criar um \*asset\*, o sistema consulta a API da Infocar 810, porém a política de contrato utiliza uma API diferente da Infocar — que é mais cara e assertiva — gerando discrepâncias que são detectadas pelo time de formalização manualmente no sistema Crio.
  - **Proposta de Solução Paliativa via Backoffice**: Para mitigar esse entrave temporariamente, visto que a solução definitiva depende da equipe de motores, que possui uma alta demanda e levaria pelo menos duas semanas para atuar, Vinicius Rodrigues e Renan Santos propõem permitir que o consultor comercial atualize a UEF do veículo manualmente via \*backoffice\* na tarefa de atendimento comercial, liberando o fluxo da esteira ([00:01:17](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.q7izpwm99s4p)).
  - **Impacto no Recálculo da Oferta**: Renan Santos esclarece que, ao permitir a edição da UEF na tarefa comercial, será necessário viabilizar também o recálculo da oferta, uma vez que a taxa do DETRAN varia conforme a UEF. O comercial precisaria de acesso a essa funcionalidade, que deve ser implementada na tarefa de atendimento, garantindo que a proposta seja recalculada corretamente sempre que o estado for alterado ([00:03:52](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.paemhm189jq9)).
  - **Gestão da Tarefa de Formalização**: Renan Santos explica que, na tarefa de formalização, o time deverá utilizar o campo de notas para registrar a UEF correta, identificada via API 810, já que o consultor comercial não possui acesso ao Crio. Essa comunicação via notas permitiria que a formalização identifique a necessidade de ajuste sem que o processo fique travado ([00:05:48](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.7tmd82lxin2)).
  - **Discussão Técnica sobre a Fonte da Verdade**: Vinicius Rodrigues questiona se a atualização do endereço de licenciamento, que já contém a UEF, não seria suficiente para propagar a alteração automaticamente para o campo \*state\*. Renan Santos argumenta que, embora o endereço da pessoa possa estar correto, o campo \*state\* do \*asset\* precisa ser alterado especificamente por ser a base do cálculo da oferta, sendo necessária a edição manual para resolver a divergência pontual, evitando inconsistências futuras ([00:06:53](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.tfuofgbscatg)).
  - **Desenvolvimento do Novo Fluxo de Edição**: Ronaldo Dias e Renan Santos discutem a viabilidade técnica da nova funcionalidade. A equipe concorda em habilitar a edição do campo de UEF diretamente na tarefa de análise de formalização, com um recálculo automático da oferta que seria disparado ao salvar a nova UEF, evitando que o consultor comercial precise realizar etapas adicionais e reduzindo o risco de erros operacionais ou esquecimentos no processo ([00:08:49](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.dorxdfk2d5be)).
  - **Avaliação da Necessidade do Paliativo vs. Solução Ideal**: Vinicius Rodrigues, Tatiana Nogueira e o restante da equipe debatem se o esforço de desenvolvimento do paliativo, que demandaria poucas horas de trabalho, justifica-se dado o volume de casos. Apesar de ser uma medida de curto prazo para um problema que deve ser resolvido definitivamente pela equipe de motores em duas semanas, a equipe conclui que a intervenção é necessária para evitar a perda de \*leads\* e travamentos no final da esteira ([00:14:04](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.q2k54mks86kn)).
  - **Conclusão e Próximos Passos**: O grupo decide avançar com a solução paliativa imediatamente. Renan Santos se compromete a atualizar o artefato com o escopo definido — habilitando a edição de UEF na formalização e o recálculo automático — e compartilhar no canal Orchestrate. O objetivo é concluir a implementação até o final do dia, permitindo que a equipe foque em outros ciclos, como o do PIX, e tratando o escopo definitivo como uma tarefa separada no \*board\* ([00:17:44](https://docs.google.com/document/d/1R0o1UFMk-8jciyYzdfYug_QXvL4CJUanrA76LkuQZnw/edit?ouid=108913238464406425154#heading=h.lrx0oj4xmhvz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wouq0T8dcrp66Rf0NH-hDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 2, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Vinicius Rodrigues:** em asset com a UEF de residência do cliente. Então, se forem diferentes, da GRE zone e acusa o UEF divergente. É, além dessa, além dessas, tem ainda também a UF, é, que a API da Infocar 810 retorna, ou seja, na hora que a gente cria um asset, a gente bate IP da Enfocar para obter os dados, mas na polícia de contrato, a gente bate em outra IPI da Enfocar, que é o MPI um pou que é um produto um pouco mais caro, mas que traz informações mais assertivas do veículo. e hora ou outra, essa política, essa política da enfocar no contrato acusa que a UEF do veículo é diferente da UEF que foi registrada em eh a gente, o pessoal lá de formalização confia mais nessa, nessa nessa IPI 810 porque ela costuma ser mais assertiva. Então qual que é o problema que tá acontecendo hoje?

**Gustavo Bertolino:** Охо.

**Vinicius Rodrigues:** Primeira primeiro problema, a UFG, ela ela ela é ela ela considera a UEF armazenada em Cet com F do cliente. Então pode ser que não o e que não acuse o F divergente, mas ainda assim a gente mande mande paraa frente um leite com a UEF errada, porque pode pode discordar da UEF da enfocar 810, mas nada na esteira barra.

  
  

### **00:01:17**

  

**Vinicius Rodrigues:** Isso é um des casamento que só é visto pelo time de formalização manualmente quando eles abrem lá o a a talinha do crio. Então hora então o que que tá acontecendo aí? O Renan pode até me confirmar. Eh, geralmente quando a gente recebe esses casos é de alguém de formalização através de decisão assistida que que vê que a informação tá errada, né? olha pro crime e fala:"Opa, pera aí, a UEF do cliente, a UEF do veículo nem é essa, a a enfocar retornou que a UEF é São Paulo e tá armazenado com MG". Então, qual que era sua proposta? Que quando ele quando eles identificarem isso, a gente quer uma forma de poder atualizar a F do veículo, né? Atualizar com essa informação certa. Qual? Eh, tem duas abordagens, né? a a ideal que a gente queria fazer, que era de forma automática para eh meio que obter esse do retorno do 10 automaticamente já atualizar esse esse esse esse essa UEF. Mas isso depende do pessoal de motores disponibilizando essa informação e eles estão com a fila muito alta lá, tá? Com isso demoraria pelo menos duas semanas. A outra proposta aí, Renan, você pode já confirmar.

  
  

### **00:02:27**

  

**Vinicius Rodrigues:** A gente quer disponibilizar pro consultor comercial fazer essa atualização manualmente via backofice. Então, hoje a gente já possibilita o cadastro do endereço do veículo, mas é do endereço de licenciamento, é o é o subcurso address dentro de asset. O que a gente quer agora é permitir eh a atualização da da dessa eh porque a gente entendeu que isso é o paliativo que resolve o problema e distrave esse Yeah.

**Renan Santos:** Yeah.

**Vinicius Rodrigues:** para ele poder continuar na esteira. Aí, Renan, se quer quiser cumprimentar alguma coisa.

**Renan Santos:** Eh, é isso, tá? A solução ideal depende de motores diretamente. A gente tem que receber o AF, a gente tem que ter a validação lá se qual foi o motivo do GR zone para poder automatizar. Eh, na paliativa a gente não depende necessariamente de motores, não significa que na paliativa a gente resolve para todos os casos, tá? Motores ainda tá com a regra errada. Motores ainda faz uma comparação sem considerar o F, entre aspas correta, que é a da 810. Então ainda seria necessário priorizar. Então seria bem na sequência, como o Renato falou ali, tá? A gente conseguiria fazer um palativo agora para não perder mais esses casos, pessoal conseguir editar, mas na sequência a gente já deveria solicitar a alteração para motores, porque motores tá fazendo a comparação incorreta lá.

  
  

### **00:03:52**

  

**Vinicius Rodrigues:** Ô, Ran, aí uma pergunta. Eh, então quem faria isso? Quem faria essa atualização é o consultor comercial, né? Assim como ele faz hoje já do endereço de licenciamento, eles costumam olhar para dados do crio.

**Renan Santos:** Isso.

**Gustavo Bertolino:** É isso que eu ia perguntar. Por que não é na lista aí ao invés do

**Ronaldo Dias:** O analista não tem não tem tela hoje de suções assistidas.

**Gustavo Bertolino:** comercial?

**Ronaldo Dias:** Essa esse campo tá só na tarefa de contato comercial, né?

**Renan Santos:** Isso. O, na verdade, esse campo ele ainda não existe. A gente vai ter que colocar porque o que tem lá é o campo do endereço completo que tá na tarefa comercial.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** a gente teria que colocar o campo de WF state também de asset. Eh, mas é na tarefa comercial porque se eu alterar o state de asset, eu tenho que recalcular a oferta. Então, o comercial teria que fazer o recálculo, que hoje a permissão tá só para comercial também, tá? E esse recálculo é basicamente pegar a mesma oferta e só reaplicar. O recálculo é necessário por causa da taxa de Detrã, tá? Taxa de Detran muda de um F pro outro.

  
  

### **00:04:43**

  

**Gustavo Bertolino:** Uhum. Recálculo da oferta dentro do da tarefa de comercial.

**Renan Santos:** Eh,

**Gustavo Bertolino:** É isso?

**Renan Santos:** isso seria do backoffice em geral, tá?

**Gustavo Bertolino:** Uhum.

**Renan Santos:** O backfice já tem essa opção lá. vai entrar em conflito um pouco com que a gente tá fazendo CJ to lá, em que as alterações de backoffice que o comercial faz são relacionadas à tarefa do cliente. Então ele só vai ficar disponível para ele alterar se a tarefa do cliente estiver pending. Então nesse cenário, a gente teria que disponibilizar um pending para ele fazer lá no modelo de backups. Mas como aqui é um parativo que a gente tá fazendo dentro da tarefa, eu só replicaria aqui a calculadora sem as regras de permissão. Então a pessoa conseguiria recalcular ali e voltar paraa formalização. Então o escopo geral seria na tarefa de atendimento comercial a gente teria que colocar campo

**Gustavo Bertolino:** Угуm.

**Renan Santos:** de UF para poder ser editado resistente lá, né, do de asset e a calculadora para poder recalcular a oferta. eh, e recálculo real, não é só simulação, tá, para poder selecionar uma oferta de novo. E e do lado de formalização, a gente até pode, é mais simples, tá?

  
  

### **00:05:48**

  

**Renan Santos:** A tarefa de formalização, em teoria, ela deveria ter uma um motivo a mais lá para explicar que a alteração de UF é é quando eu quando eu tenho que alterar só o F ou quando eu tenho que pedir pro cliente é o endereço completo, são cenários diferentes, mas isso a gente pode eh paliativo, tá? O o de comercial já resolve o de formalização, a gente consegue se virar com ele marcando o f divergente e explicando no no conteúdo do da nota

**Ronaldo Dias:** em

**Renan Santos:** qual que é o o que ele tem que ser feito,

**Ronaldo Dias:** notas.

**Renan Santos:** tá? E aí sobre a UEF seria assim também, tá? AF correta ter que vir no notas de formalização, porque de fato o comercial não tem acesso ao cripo.

**Gustavo Bertolino:** He.

**Vinicius Rodrigues:** Ô Renan, uma fiquei com dúvida aqui agora. Acho que a gente até falou sobre isso já. Eh, se o contor se o consultor comercial já identificou que o endereço tá errado ou a UF tá errada, eh, ele ele não poderia simplesmente atualizar o endereço de, a gente falou sobre isso, né? Atualizar o endereço de licenciamento e o endereço de licenciamento ser a nossa fonte de verdade e lá lá lá já também já contém a UEF, tá? E aí quando ele cadastrar, propagar essa propagar automaticamente para pra UF,

  
  

### **00:06:53**

  

**Gustavo Bertolino:** pro campo

**Vinicius Rodrigues:** é pro campo state, que é que é o campo que tá na,

**Gustavo Bertolino:** F.

**Vinicius Rodrigues:** o que ele tem que se preocupar é com direito de licenciamento,

**Renan Santos:** é que

**Vinicius Rodrigues:** né?

**Renan Santos:** você

**Vinicius Rodrigues:** Porque é isso que BSP vai ouvir mais tarde. E BSP não ouve state, a gente confirmou,

**Renan Santos:** é é que eu entendi esse ponto,

**Vinicius Rodrigues:** né?

**Renan Santos:** tá? Eh, só que tem um problema aí, porque o que que vai acontecer, né? O endereço que vai tá cadastrado ali do veículo vai ser sempre o do da pessoa, o endereço da pessoa. Então em meio que a gente já vai ter o endereço da pessoa certo com o da 810 nesse cenário, porque se não tivesse certo com o da 810, ele já teria que pedir o endereço de qualquer forma paraa pessoa, porque daí entra no campo no no formato graf divergente, sabe? Então na teoria o endereço que tá cadastrado ali já tá correto. É a f que tá incorreta, sabe? O F state tá diferente do que tá o endereço ali, porque o endereço dali já tá certo com da pessoa. Eu vou tentar montar um interfato porque a gente bateu a cabeça também é ser muito confuso,

  
  

### **00:07:42**

  

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** cara. Você tem três fs e vários cenários possíveis, tipo de um é igual ao outro diferente de do C. O o A e o C são iguais diferente do B. Tem vários cenários confusos ali, tá? Mas o nesse cenário em que a gente compara com 810, que é a correta, eu vou ter uma comparação de o f do cliente com f correta. Se ela tiver certa, eu não tenho uma divergente em que em que o veículo tá num lugar diferente. Então o veículo tá certo da pessoa. Só que eu tenho uma divergência de oferta por causa da taxa, porque o AF state tá incorreto. Então essa é a correção que a gente tem que fazer. A gente teria que alterar o F do state porque é ela que é usada hoje pro cálculo da oferta. Esse que é o ponto. Eu até pensei numa proposta da gente ignorar totalmente o F state lá de asset e usar o f do da pessoa, mas também pode dar incoerência depois de qualquer forma. É até pior, né? Porque se a da pessoa vier diferente, 810 confirmar o que o state trouxe, a gente também tem o mesmo problema. Então, na prática, o pai ativo não vai muito longe ali, cara.

  
  

### **00:08:49**

  

**Renan Santos:** Tem que ser tipo manual mesmo, tá?

**Ronaldo Dias:** Eu levantei a mão aqui, gente, porque só para pegar se eu entendi certinho. Yeah. né? O que a gente vai alterar de UEF não é necessariamente aquele formulário de edição de

**Gustavo Bertolino:** Outro

**Ronaldo Dias:** UEF que o comercial tem hoje quando diverge o endereço

**Vinicius Rodrigues:** Ok.

**Ronaldo Dias:** todo ali do veículo, né? É um, é só o F que a gente edita nesse caso, certo? Eu não sei nem se e é um outro campo,

**Renan Santos:** Isso.

**Gustavo Bertolino:** campo de asset, inclusive, não é o Isso.

**Ronaldo Dias:** não é nem no mesmo. Então seria um desenvolvimento novo. Nesse caso, não seria melhor, pensando em fluxo de desenvolvimento de quem faz ali a gente liberar essa edição para formalização fazer e formalização só pendencia pro comercial recalcular na calculadora,

**Renan Santos:** daria mais trabalho,

**Ronaldo Dias:** porque daria mais trabalho.

**Renan Santos:** mas dá para fazer. É porque eu vou ter que modificar as duas daí, né? Eu vou ter que modificar a tarefa de formalização. Eh, essa ainda vou ter que o mesmo cenário que eu tenho para comercial, vou ter que colocar ali e o Mas funciona, tá? O recálculo poderia ser.

**Ronaldo Dias:** Ah,

  
  

### **00:09:56**

  

**Renan Santos:** Mas qual Mas qual que é o risco de o comercial editar o F também lá? Só para não

**Ronaldo Dias:** eh, meu receio é,

**Renan Santos:** confundir,

**Ronaldo Dias:** pô, tô me balizando por mim, tá? Se você me pedir duas coisas, talvez eu faça uma e esqueça a outra.

**Renan Santos:** certo?

**Ronaldo Dias:** Eh, meu receio é comercial atualizar o F e esquecer de calcular a oferta, porque não vai ter trava para impedir que ele calculou,

**Renan Santos:** Dá para fazer.

**Ronaldo Dias:** não.

**Renan Santos:** Eu falo que vai dar mais trabalho, mas é só uma hora mais de trabalho. Não é para ser muito

**Ronaldo Dias:** E acho que outra, né,

**Renan Santos:** complexa.

**Ronaldo Dias:** o comercial não tem acesso ao crivo. Como é que ele sabe qual que é o F certa?

**Gustavo Bertolino:** Vai aí, vai pendenciar paraa formalização,

**Ronaldo Dias:** O formalização vai ter que digitar na linha

**Gustavo Bertolino:** fazer o o double

**Renan Santos:** Teria que fazer com notas.

**Gustavo Bertolino:** check.

**Ronaldo Dias:** do tempo lá o no notas, qual que é o F que o comercial tem que colocar. Aí entre você escrever na linha do tempo para outra pessoa digitar no sistema, me parece mais eficiente você mesmo já corrigir, né?

**Renan Santos:** Tá,

  
  

### **00:10:47**

  

**Ronaldo Dias:** Então,

**Renan Santos:** dá para ser, pode ser campo de UF na tarefa de formalização, recálculo de oferta na tarefa de comercial e e dá para colocar o

**Ronaldo Dias:** é,

**Renan Santos:** motivo também lá, tá? para ficar mais

**Ronaldo Dias:** e pensando um pouco mais aqui,

**Renan Santos:** claro.

**Ronaldo Dias:** não sei se eu aumento muito escopa, não tem hoje a calculadora lá na tarefa de comercial, certo? Direções existidas. Eu agora eu vou me contrapor ao que eu disse antes, tá?

**Vinicius Rodrigues:** M.

**Renan Santos:** Certo.

**Vinicius Rodrigues:** Yeah.

**Ronaldo Dias:** Mas eu confio um pouco mais nas áreas de risco do que nas áreas comerciais para fazer as coisas. Eh, até porque tem um conflito de interesse grande aqui de fazer as coisas acontecerem quando tá comercial. Eh, será que a gente precisa desse refluxo ou formalização poderia recalcular a oferta ou

**Renan Santos:** É, eu ia trazer esse ponto de que a gente pode recalcular de forma automática,

**Ronaldo Dias:** automático?

**Renan Santos:** só que a gente teria que teria que ter um salvar de F que faz as duas coisas para ficar muito claro ali.

**Ronaldo Dias:** É.

**Renan Santos:** Eu acho até melhor ser automático, tá? Você evita falhas, evita da pessoa talvez selecionar uma oferta diferente do que o cliente selecionou. Em teoria recálculo com as mesmas condições, né?

  
  

### **00:12:00**

  

**Ronaldo Dias:** É porque eu tô pensando até em lead time aqui também. Acho que tem uma vantagem se a gente resolvesse mais por formalização ali,

**Gustavo Bertolino:** pensando.

**Ronaldo Dias:** porque sempre que tem esse ping, né? Então, fiz uma tarefa, fui para outra, o tempo tá, o relógio tá correndo, o cliente desengajando. Então, se a gente conseguisse resolver tudo em formalização, melhor dos mundos, me

**Renan Santos:** Так.

**Gustavo Bertolino:** Mas como que a gente trigaria aí pensando na questão técnica já,

**Ronaldo Dias:** parece.

**Gustavo Bertolino:** como que a gente trigaria esse recálculo automático?

**Renan Santos:** Ah, alterou o F, salvou. Sempre que alterar o F,

**Gustavo Bertolino:** É.

**Renan Santos:** salvar, faz um recálculo só trocando a F na prática lá. Então, você vai pegar as condições que o pricing ID atual já tem, vai recalcular, eh, fazer o mesmo cálculo novamente ali com os dados, usando só o F nova. E essa UEF a gente passa, né, J? Não lembro agora se foi você, o Gustavo que fez lá, a gente passa o F como parâmetro, né? Boa. Então a gente troca o parâmetro da requisição lá em a gente não precisa trocar,

**Vinicius Rodrigues:** Beleza.

  
  

### **00:12:57**

  

**Renan Santos:** né? Vai ser automático, né? Quando eu fizer requisição nova lá via proposal, ele já vai pegar o S que tá atualizado. Então ele vai recalcular, a gente pega esse price red e salva com as mesmas funções da proposta anterior. Acho que o ponto aqui é só deixar claro na tarefa esse trâmite

**Vinicius Rodrigues:** Ja.

**Gustavo Bertolino:** É tipo,

**Renan Santos:** todo.

**Gustavo Bertolino:** é, vai ser tudo no mesmo step ali de backoffice ou de comercial,

**Renan Santos:** É, vai ser uma abinha nova ali,

**Gustavo Bertolino:** enfim.

**Renan Santos:** uma ou uma aba nova ou um um card novo ali, sei lá, chamado recálculo de oferta com base no na enfim na UF do usuário. Eh, ou de alguma forma saber que quando trocar o F existe um recálculo com esse feito. Então, talvez a gente tem que colocar ali o os dados da oferta básicos e que acho que isso não tem na tarefa. Só o resumo da proposta, eu não lembro agora se no resumo tem dados da proposta lá, mas enfim, a pessoa vai alterar e em tempo real vai alterar a proposta do cliente, ele tem que confirmar se funcionou, sabe? Mas até essa confirmação fica um pouco na dúvida se é necessário, tá? De mod, se você não deixou fazer automático, porque vai ser muito sutil eventualmente a diferença do cálculo.

  
  

### **00:14:04**

  

**Renan Santos:** Ele é necessário porque pode não ser tão sutil, mas eh para alguém olhar manualmente, ver o antes e o depois ali, talvez fique confuso, tá? E de novo um paliativo, tá? Não precisa ficar perfeito também, não precisa ter toda a informação possível. A gente avisa o pessoal lá como

**Vinicius Rodrigues:** Uma pergunta,

**Renan Santos:** fazer.

**Vinicius Rodrigues:** eh, acho que a gente falou, né, que que não dá para ir pela solução completa agora, porque levaria pelo menos umas duas semanas paraa atuação do time de motores. Beleza? Então, temos um gap aqui de duas semanas. Eh,

**Renan Santos:** Угу.

**Vinicius Rodrigues:** esse problema que a gente quer resolver de leades que vão que tenham descasada, eh, eles realmente têm um volume muito alto na esteira que não dá para esperar até até daqui duas semanas, porque a solução paliativa a gente tá a gente tá fazendo várias emendas aqui, né? Tipo assim,

**Gustavo Bertolino:** Eh Ja.

**Vinicius Rodrigues:** não é uma coisa legal. Então fico pensando se realmente vale o esforço, sabe? Porque que que eu vejo de solução ideal, tá? Eh, já me adiantando aqui, o a gente só não faz a consulta na na IPI 810 lá na criação do porque é um IPI cara, não dá para fazer para toda criação de ID.

  
  

### **00:15:12**

  

**Vinicius Rodrigues:** Então, se a gente entendeu que essa é a política, essa é a fonte de verdade, a gente deveria reconsultar isso mais tarde e atualizar esse asset antes mesmo de ir pra política de contrato, porque, ou seja, a gente faria essa atualização num step logo antes da política de contrato, atualizaria, ficaria tudo certo. Então, quando fosse para contrato, já estaria tudo certo, a a proposta estaria eh aderente. Então, o que poderia acontecer lá dentro era o F divergente, entre out entre outros casamentos. Mas as informações do veículo estariam corretas. Então, nesse mesmo ponto que a gente atualizaria o F, a gente também faria o recálculo automático da proposta. Então, seria um step dedicado para

**Gustavo Bertolino:** É, eu ia comentar justamente isso.

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** Parece um cenário em que precisa de um step separado, sabe? igual lá o de consultar o IK

**Vinicius Rodrigues:** Perfeito. Daí aí vem a provocação,

**Gustavo Bertolino:** externo.

**Vinicius Rodrigues:** Renan. Eh, é, talvez, talvez um dia se torne torne desnecessário mesmo, tá? Ô, ô, Marcelinho, esse state, eh,

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** se, e a provocação, Renan, se realmente a gente tem que atacar isso agora, tipo, quantos leads a gente, eh,

  
  

### **00:16:18**

  

**Gustavo Bertolino:** resolve

**Vinicius Rodrigues:** potencialmente resolveria nessas duas semanas,

**Renan Santos:** Não é muito,

**Vinicius Rodrigues:** sabe?

**Renan Santos:** cara, o volume que a gente teve ali, tá? Eh, comparado com débit e outros itens ali. Foi, sei lá, alguns casos que o pessoal trouxe.

**Tatiana Nogueira:** Isso quer falar que deve

**Renan Santos:** Eh, mas eh é é muito mais porque é ali de final de esteira,

**Tatiana Nogueira:** prioritária.

**Renan Santos:** né? Mais pro final da esteira ali, se a gente tivesse uma solução

**Vinicius Rodrigues:** Tem uma provocação.

**Renan Santos:** rápida,

**Vinicius Rodrigues:** Não dá, não daria para eles nos comunicarem, a gente fazer esse esse esse esse update manualmente só por essas duas semanas?

**Tatiana Nogueira:** O Renan falou

**Renan Santos:** cara. Dá para fazer isso.

**Tatiana Nogueira:** isso.

**Vinicius Rodrigues:** São poucos livros.

**Renan Santos:** Dá para fazer isso. Só que dá para fazer isso com vários outros casos, cara. E eu tenho receio de abrir uma brecha,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** o pessoal começar a pedir toda hora pra gente resolver um outro item,

**Vinicius Rodrigues:** Mas aí quem determina isso é a gente,

**Renan Santos:** sabe?

**Vinicius Rodrigues:** né?

**Tatiana Nogueira:** É, a gente faz gente que não dá o resto.

  
  

### **00:17:05**

  

**Vinicius Rodrigues:** Ah, não, isso aqui não. Isso é não

**Renan Santos:** É,

**Tatiana Nogueira:** Esse não dá.

**Gustavo Bertolino:** Ouvirem tem um ponto tipo,

**Vinicius Rodrigues:** permite.

**Gustavo Bertolino:** ó, isso aqui dá, pessoal,

**Tatiana Nogueira:** É,

**Renan Santos:** é,

**Gustavo Bertolino:** isso aqui não dá.

**Renan Santos:** é o pastel.

**Tatiana Nogueira:** mas não dá.

**Renan Santos:** Exato. A gente vai abrir ticket da Aí é ticket

**Tatiana Nogueira:** Olha o pastel. É. Eh,

**Vinicius Rodrigues:** Ah,

**Tatiana Nogueira:** deixa eu perguntar.

**Vinicius Rodrigues:** ah,

**Tatiana Nogueira:** Isso já acontece na esteira atual,

**Vinicius Rodrigues:** tá.

**Renan Santos:** tipo não.

**Tatiana Nogueira:** certo?

**Renan Santos:** Esteira atual,

**Tatiana Nogueira:** Por que que não acontece?

**Renan Santos:** a esteira atual não tem eh agora de

**Vinicius Rodrigues:** Não.

**Renan Santos:** ah estatórios resolvem manualmente isso lá quando acontece, né? Eles conseguem fazer isso na mão em formalização de refluxo para editar o f do do

**Tatiana Nogueira:** Hum.

**Gustavo Bertolino:** É, edita ficha,

**Renan Santos:** do edita ficha,

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** não é?

**Renan Santos:** né?

**Vinicius Rodrigues:** tem a permissão de edição praticamente total da ficha ali do MDO, né?

  
  

### **00:17:44**

  

**Tatiana Nogueira:** Então,

**Vinicius Rodrigues:** É bem aberta.

**Tatiana Nogueira:** porque não põe a edição

**Renan Santos:** Dá para pôr edição, que daí é o que a gente comentou, né? Eu posso editar o F na tarefa.

**Gustavo Bertolino:** É o que a gente tá é no decisão assistida.

**Renan Santos:** Eu acho que não é uma tarefa tão complexa, tá? Eh, pegando esse corpo final ali,

**Vinicius Rodrigues:** Tá bem.

**Renan Santos:** tá? for eh vou ter um campo na na análise de formalização,

**Vinicius Rodrigues:** Jo.

**Renan Santos:** uma tarefa de análise de formalização, vou ter um campo de UF. Quando eu alterar esse campo de UF, eu recalculo a oferta. Esse é o escopo dessa tarefa. E esse recálculo de oferta é bater de novo lá em em no price e salvar, tá? Então,

**Vinicius Rodrigues:** Tá beleza. Não,

**Renan Santos:** pensando em automático assim,

**Vinicius Rodrigues:** mas não é eu provoquei,

**Renan Santos:** tipo, resolve, tá? Resolve o que tem que resolver, né?

**Vinicius Rodrigues:** mas é é pensando também aqui, cara, o código hoje tá bem descartável, né? Então a gente leva 3 horas para poder fazer isso, entrega, resolve e depois a gente revê.

  
  

### **00:18:32**

  

**Renan Santos:** Isso aí, cara. Pensa que não existe limite no código.

**Vinicius Rodrigues:** Acho que é,

**Renan Santos:** Você pode fazer o que quiser,

**Gustavo Bertolino:** Código,

**Renan Santos:** né?

**Gustavo Bertolino:** código é commodity.

**Vinicius Rodrigues:** agora já era.

**Gustavo Bertolino:** Agora é,

**Renan Santos:** Eu vou eu

**Vinicius Rodrigues:** Beleza, então podem podem ir assim, né?

**Gustavo Bertolino:** eu acho que é bom descrever essa spec que a gente falou aqui toda para deixar bem certinha,

**Renan Santos:** vou

**Gustavo Bertolino:** bem redonda ali no card para quem for pegar,

**Vinicius Rodrigues:** E não,

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** inclusive sobre isso, isso é uma tese que tá ali no canal de sniper. Continua como sniper, né? Ou você quer externalizar isso para alguém?

**Renan Santos:** o paliativo.

**Gustavo Bertolino:** Угу.

**Renan Santos:** O paliativo, cara, se a gente conseguir puxar ali é melhor, tá?

**Vinicius Rodrigues:** Acho que dá,

**Renan Santos:** Acho que você já tem o escopo,

**Vinicius Rodrigues:** tá? Acho que dá.

**Renan Santos:** vamos criar as testes separadas daí, uma do paliativo, uma doitivo. Para mim o definitivo daí entra no board normal.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Eu vou atualizar.

  
  

### **00:19:14**

  

**Renan Santos:** Eu fiz, acabei de fazer o artefato, eu vou ter que alterar ele já porque a gente mudou o escopo aqui do que eu tinha passado para eu vou corrigir esse escopo ali só do da tarefa agora passar paraa formalização e a gente fazer a autorização automática, tá? Aí eu atualizo o artefato, ele vai estar com contexto já do de tudo que a gente explicou aqui e eu mando lá no canal do Orchestrate lá, tá? Depois você pega lá Vini para criar tesque específica daí tal do enfim.

**Vinicius Rodrigues:** Não. Prefeita,

**Renan Santos:** E aí eu vou usar isso também para tradu eh

**Vinicius Rodrigues:** prefeito.

**Renan Santos:** fechar com eles lá.

**Vinicius Rodrigues:** Deixa eu acho que vamos tentar entregar isso até o fim do dia, né? Que dá dá para focar nos outros ciclos ali que relacionados a

**Renan Santos:** Boa.

**Vinicius Rodrigues:** Pix.

**Renan Santos:** Fechou, galera. Era isso. Então, seguimos assim que a gente tem o refinim hoje à tarde. Mari, se você conseguir trazer algo pro refim, já levantar dúvida, qualquer coisa ali sobre os escopos acho que já pode trazer, tá? Eh, do da edição de débitos, eh, vale fazer um um resumão das últimas conversas, tá? Porque eu já esqueci de no refim de segunda ali, por exemplo, que ficou de dúvida, que não ficou, tem um resumão lá do do das notas, né, para dar uma olhada. Eh, e eu acho que eu tinha levantado o resumo disso, tá? Então me pergunte lá no Slack, uma hora eu consigo te responder ali. Talvez eu já tenha algum artefato que já agrupei essa discussão toda lá, tá? Aí pode ser que te ajude. Boa, valeu, pessoal. Ah, próximo.

**Vinicius Rodrigues:** Valeu, gente. Tem mais.

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** Valeu galera, um abraço.

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** No.

  
  

### **A transcrição foi encerrada após 00:21:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
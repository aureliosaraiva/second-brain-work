# ð Anotações  

 21 de jul. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [~~Guilherme Zangali~~](mailto:guilherme.zangali@creditas.com.br) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA3MjFUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.s0slxhz8klff) 

  

### Resumo

Daniely Luz Santos e Rudolfo Borges Oliveira discutiram o próximo encontro presencial em setembro, enquanto Aurelio Saraiva informou que não poderá comparecer devido às férias e ao início escolar da filha Sofia. Pedro Correia, Rudolfo Borges Oliveira, e Aurelio Saraiva revisaram o *board* e as atividades atuais, incluindo um *code review* do Spring, e preocupações com a validação das mudanças. Além disso, Pedro Correia e Aurelio Saraiva discutiram a prioridade da migração do Mongo para o Postgres e a adição de fila SQS para eventos Kafka. Daniely Luz Santos propôs reorganizar épicos no Jira e planeja documentar as reuniões de *onboarding*, enquanto Pedro Correia e Aurelio Saraiva priorizaram atividades do CAF em detrimento das do *backoffice*. Henrique Luiz Sousa atualizou Pedro Correia sobre o status das vagas.

### Detalhes

  - **Próximo Encontro Presencial** Daniely Luz Santos e Rudolfo Borges Oliveira conversaram sobre o próximo evento presencial, inicialmente pensado para agosto, mas confirmado para setembro. Daniely expressou alívio, mencionando a intensidade da socialização nos eventos presenciais em São Paulo, que ela descreveu como exaustiva ([00:00:00](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.9rtyb133omny)). Aurelio Saraiva, que comparece com menos frequência, relatou que mantém a energia para socializar na quinta-feira, enquanto os outros sentem a "bateria social esgotada" ([00:03:22](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.iq15y1wftshp)).
  - **Férias e Início Escolar da Sofia** Aurelio Saraiva confirmou que não participará do próximo evento em setembro, pois estará de férias em agosto e, em setembro, a filha Sofia iniciará a adaptação na escola, o que consome bastante tempo ([00:04:04](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.n7kkpcot6eb4)). Ele mencionou que Sofia não estará exposta por muitas horas no início, o que pode reduzir a frequência de gripes, ao contrário da expectativa de Daniely de que setembro traria mais resfriados ([00:05:06](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.1p3yb5h952ib)).
  - **Revisão do Board e Atividades Atuais** Pedro Correia sugeriu que a equipe revisasse o board para integrar as atividades de "discovery". Rudolfo Borges Oliveira mencionou que estava revisando um "code review" do Spring, com comentários de Aurelio Saraiva sobre adaptações de brand, e que esperava concluir e mover para o estágio de validação em breve ([00:06:02](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.hqubrk7nmisp)). Aurelio aconselhou que o código fosse para stage para acompanhamento, especialmente em relação aos "benefícios" e ao "alto fim", que são times diretamente conectados e que sinalizariam qualquer instabilidade ([00:07:24](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.8htdk7zebb7c)).
  - **Preocupações com o Spring e Validação** Rudolfo Borges Oliveira expressou preocupação com a parte de datas e time zones na nova versão do Spring e Java, que o preocupa mais do que o SQS ([00:08:21](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.4sugfn2g10kn)). Pedro Correia sugeriu que a validação dessas alterações seria mais eficaz em estágio do que manualmente, uma vez que seria muito complexa. Rudolfo concordou em observar as mudanças em estágio, mas ressaltou que a garantia total de que tudo irá funcionar perfeitamente é difícil ([00:09:37](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.cihjqf4q4lbr)).
  - **Prioridades de Migração e Novas Políticas** Pedro Correia levantou a questão da migração do Mongo para o Postgres, uma atividade que Aurelio Saraiva classificou como "prioridade 1000", indicando sua alta complexidade e que levaria pelo menos um trimestre para ser concluída devido ao grande volume de dados envolvidos ([00:09:37](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.cihjqf4q4lbr)). Aurelio também desaconselhou o uso do OPA (Open Policy Agent) no momento, pois a política de escrita recém-implementada precisa amadurecer antes de se conectar a novos serviços ([00:11:17](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.a8sd86iegaw3)).
  - **Adição de Fila SQS para Eventos Kafka** Pedro Correia solicitou esclarecimentos sobre a atividade de adicionar fila de processamento SQS para eventos Kafka ([00:11:17](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.a8sd86iegaw3)). Aurelio Saraiva explicou que, sem o SQS, uma mensagem travada no Kafka pode parar a fila inteira, pois o offset só é liberado após o processamento bem-sucedido. Rudolfo Borges Oliveira e Aurelio Saraiva concordaram que esta tarefa é viável, pois já existem exemplos no código, e Aurelio mencionou um PR que ele estava trabalhando que adiciona uma fila em uma dessas estruturas, o que pode servir de exemplo ([00:11:56](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.pgl0qmr9osuc)).
  - **Reorganização de Épicos no Jira** Daniely Luz Santos propôs separar duas atividades, as de números 25 e 26, de seu épico atual e movê-las para outro épico, deixando-as como "backlog" para que o épico em andamento possa ser finalizado ([00:12:56](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.lkt5oepl2mml)). Pedro Correia concordou com a sugestão de Daniely, que já havia as colocado no backlog, e pediu para que as atividades de descoberta fossem colocadas no Jira ([00:13:57](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.78cb9enf1oj5)).
  - **Documentação e Tarefas de Discovery** Daniely Luz Santos planeja começar um documento para consolidar as informações das reuniões de "onboarding" e com Andrew, criando um épico ou documento de refinamento para isso ([00:14:50](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.dgeh3gvqh648)). Pedro Correia pediu que ela criasse duas tarefas: uma para o documento e outra para Rudolfo Borges Oliveira conduzir a descoberta com os times de Finops e Collections. Rudolfo informou que já estava em contato com Andrew para iniciar a coleta de informações e que as tarefas de discovery teriam que ter um escopo delimitado, para que não fosse um trabalho "ad eterno" ([00:16:04](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.v5s1l7e9ot33)).
  - **Discussão sobre o Backoffice** Daniely Luz Santos trouxe uma discussão sobre o backoffice, mencionando uma reunião com Zandoná sobre o CDP que se transformou em uma conversa sobre o tema ([00:18:03](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.85burtjqe1zg)). Zandoná expressou preocupação com a adição de mais telas, citando que a equipe já abre cerca de 40 páginas para um único atendimento e preferiria soluções que as reduzissem, questionando se o backoffice substituiria o MDO ou se coexistiriam ([00:19:22](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.ojxzw8ixsay2)). Aurelio Saraiva esclareceu que a estratégia da empresa é unificar todas as ferramentas no backoffice para reduzir a quantidade de ferramentas existentes, e que abordaria este ponto com Zandoná ([00:20:41](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.6jrkn53b5sfk)).
  - **Engajamento dos Times no Backoffice** Daniely Luz Santos perguntou quais outros times deveriam ser envolvidos na fase de descoberta para o backoffice, além do Zandoná. Henrique Luiz Sousa sugeriu o time de Formalização da Sterno, que já demonstrou interesse e possui um backlog de melhorias. Aurelio Saraiva também mencionou o time de CX (Customer Experience) como um ponto de entrada importante para a comunicação e acesso às informações do cliente ([00:21:51](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.wgvhyywyefyj)). Pedro Correia alertou que o time de Formalização pode focar mais em biometria e "trust", sendo necessário filtrar os pedidos para alinhar com o escopo ([00:23:12](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.eh53xb8ge5pg)).
  - **Valoração das Atividades e Próximos Passos** Pedro Correia e Aurelio Saraiva discutiram a prioridade das atividades do backoffice versus as atividades do CAF ([00:25:55](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.2cgckhlxo3s3)). Aurelio argumentou que as alterações no backoffice não geram valor a curto prazo, pois não há ninguém usando o recurso de edição atualmente, e que sem um mapeamento de como a informação editada seria usada por outros times, a edição seria inútil ([00:27:15](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.359d8l9cjhoi)). Em contraste, Aurelio enfatizou que as atividades relacionadas ao CAF, que visam consumir dados de forma mais concreta e integrar com o time de dados, entregam muito mais valor neste momento ([00:28:24](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.y01ok7ibrtwm)).
  - **Otimização das Atividades Kafka** Aurelio Saraiva sugeriu que as atividades relacionadas ao Kafka fossem consolidadas em uma única tarefa, em vez de várias atividades separadas. Ele explicou que criar um tópico Kafka novo, uma nova edição e um novo pipeline para cada campo adicionado seria ineficiente e levaria várias semanas ([00:31:11](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.fbj4ce7xfhrt)). Portanto, uma única atividade de mapeamento e criação de um novo esquema de dados seria mais eficiente, mesmo que demande a criação de dez tópicos Kafka diferentes ([00:32:12](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.tu5gyns5to13)).
  - **Atualização do Status de Vagas** Pedro Correia perguntou a Henrique Luiz Sousa sobre o andamento das vagas abertas. Henrique informou que alguns candidatos estão finalizando a fase de "case" técnico, e que um já foi aprovado como pleno iniciante. Ele mencionou que há mais quatro candidatos para finalizar o teste técnico, e que a expectativa é que todos concluam até o final da semana ([00:33:03](https://docs.google.com/document/d/1bVORKH4jm_zPMZBmeSIRSbKbSf-FAs61kqBaEUgqSnA/edit?ouid=108913238464406425154#heading=h.7rclq0msbeoz)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eXgPm0wqRCClfF0O220-DxIYOAIIigIgABgFCA)

# ð Transcrição  

 21 de jul. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** Bom  
**Rudolfo Borges Oliveira:** Oi,  
**Daniely Luz Santos:** dia.  
**Rudolfo Borges Oliveira:** tudo bem?  
**Daniely Luz Santos:** Tudo joia. E você?  
**Rudolfo Borges Oliveira:** Graças a Deus.  
**Daniely Luz Santos:** Vamos começar mais uma semana.  
**Rudolfo Borges Oliveira:** Sim, o Imperso é no final do mês, né? Agora agosto,  
**Daniely Luz Santos:** Eh, vai ser setembro, só  
**Rudolfo Borges Oliveira:** setembro.  
**Daniely Luz Santos:** setembro que a gente teve dois eh seguidos, né? Um, dois no mesmo mês para voltar só em setembro.  
**Rudolfo Borges Oliveira:** Ah,  
**Daniely Luz Santos:** Eu  
**Rudolfo Borges Oliveira:** beleza.  
**Daniely Luz Santos:** confesso que eu estou vivendo esse momento de felicidade de só voltar em setembro.  
**Rudolfo Borges Oliveira:** Verdade.  
**Daniely Luz Santos:** Nossa, assim, São Paulo me destrói. E olha que eu morei lá 5 anos e eu vou para lá, eu volto para casa assim, outro ser humano assim.  
**Rudolfo Borges Oliveira:** Louco para voltar, né, para casa. Imagino.  
**Daniely Luz Santos:** Nossa, não, não é impor é porque é engraçado que a gente a gente costuma entra aqui, falo com você, a depois entra numa outra reunião. O impurso é muito intenso de socialização, né? E é muito engraçado porque eu acho que todo mundo acreditas tem a mesma vibe, porque chega quinta-feira você escuta as vozes assim, sabe?  
   
 

### 00:03:22

   
**Daniely Luz Santos:** Ninguém tá animado.  
**Rudolfo Borges Oliveira:** A bateria social tá esgotada, né?  
**Aurelio Saraiva:** Quem tá?  
**Daniely Luz Santos:** Exato.  
**Aurelio Saraiva:** Como assim? Ninguém.  
**Daniely Luz Santos:** Não, tô falando do Imperson, que chega na quinta-feira, a galera já não fala mais, já nem se comunica, tá só existindo.  
**Aurelio Saraiva:** Ah, eu falo com muita gente na na quinta e ainda marca um monte de reunião. Aí eu acho que  
**Daniely Luz Santos:** Você é animada. É porque você vai menos vezes, Auréliia. Aí você vive esse momento de uma forma diferente.  
**Rudolfo Borges Oliveira:** vai com a bateria mais carregada, né? Acumula energia,  
**Daniely Luz Santos:** É,  
**Rudolfo Borges Oliveira:** né?  
**Daniely Luz Santos:** é.  
**Aurelio Saraiva:** eh  
**Daniely Luz Santos:** Como  
**Rudolfo Borges Oliveira:** Você vai  
**Aurelio Saraiva:** o  
**Rudolfo Borges Oliveira:** nesse,  
**Aurelio Saraiva:** saldo  
**Rudolfo Borges Oliveira:** velho.  
**Aurelio Saraiva:** saldo é  
**Rudolfo Borges Oliveira:** Setembro.  
**Aurelio Saraiva:** positivo, né? O saldo é positivo.  
**Rudolfo Borges Oliveira:** Sim.  
**Daniely Luz Santos:** sim,  
**Rudolfo Borges Oliveira:** Você vai nesse  
**Daniely Luz Santos:** tá?  
   
 

### 00:04:04

   
**Rudolfo Borges Oliveira:** próximo de setembro?  
**Aurelio Saraiva:** Eh, não, volume de outubro.  
**Rudolfo Borges Oliveira:** Ah, boa. Ah, que tu vai estar de férias agora, né? em agosto.  
**Aurelio Saraiva:** Eh, sim, sim. É agosto tô fora e setembro. Na verdade, é por causa da guarderia da da Sofia, né, que é pra escolinha,  
**Rudolfo Borges Oliveira:** Ah,  
**Aurelio Saraiva:** né? Eh,  
**Rudolfo Borges Oliveira:** entendi.  
**Aurelio Saraiva:** começa em outubro, não começa em setembro, na verdade, metade de setembro, né? Aí o consigo ver mais tempo.  
**Rudolfo Borges Oliveira:** Legal.  
**Daniely Luz Santos:** Mas é totalmente diferente, né? Começa setembro a escola, né? Eu eu travo ainda nessa.  
**Rudolfo Borges Oliveira:** Outra.  
**Daniely Luz Santos:** Oi, Pedro.  
**Rudolfo Borges Oliveira:** Bom dia, Pedro.  
**Pedro Correia:** E aí, pessoal? Bem,  
**Rudolfo Borges Oliveira:** Tranquilo.  
**Daniely Luz Santos:** Você  
**Pedro Correia:** como vocês estão? Foram bem final de semana?  
**Aurelio Saraiva:** Tudo bem, Eu  
**Rudolfo Borges Oliveira:** Tudo bem.  
**Pedro Correia:** Hor tá melhor, cara. Como tá?  
**Aurelio Saraiva:** tô melhorzinho.  
   
 

### 00:05:06

   
**Aurelio Saraiva:** Não, não. A garran tá boa já.  
**Pedro Correia:** É,  
**Aurelio Saraiva:** Só  
**Pedro Correia:** olha  
**Aurelio Saraiva:** esperando  
**Pedro Correia:** que bom.  
**Aurelio Saraiva:** a próxima.  
**Pedro Correia:** Eu não fala isso que vai vir, hein?  
**Aurelio Saraiva:** Vai vir com certeza. Não precisa nem Não preciso nem eh implorar muito não.  
**Daniely Luz Santos:** vai ver setembro. Aurélix, aí você começa a pegar as gripe mesmo com vontade.  
**Aurelio Saraiva:** É  
**Rudolfo Borges Oliveira:** É o  
**Aurelio Saraiva:** setembro  
**Rudolfo Borges Oliveira:** primeiro ano  
**Aurelio Saraiva:** aí  
**Rudolfo Borges Oliveira:** dela na escola.  
**Aurelio Saraiva:** ainda. É,  
**Rudolfo Borges Oliveira:** É o primeiro ano na escola.  
**Aurelio Saraiva:** é,  
**Rudolfo Borges Oliveira:** Ah, então verdade.  
**Aurelio Saraiva:** é, mas eu acho que vai pegar só a partir de outubro só, porque o período de adaptação ela ela vai uma hora primeiro por dia e depois eu já pego ela já, sabe? Então, não é não não vai lá ficar 8 horas já ficar ali.  
**Rudolfo Borges Oliveira:** Não tá tão exposto  
**Daniely Luz Santos:** Eh,  
**Rudolfo Borges Oliveira:** ainda, né?  
**Aurelio Saraiva:** É.  
   
 

### 00:06:02

   
**Rudolfo Borges Oliveira:** Aqui na minha casa geralmente meu filho pega, aí depois eu pego depois a minha esposa pega. É tipo, é sempre assim, vai pegando um depois do outro. Que bom, né? Pelo menos não pega todo mundo junto.  
**Aurelio Saraiva:** Eh, melhor, né?  
**Pedro Correia:** Boa pessoal, vamos, eu acho que vale a pena gente olhar board para ver como que a gente tá e até também começar a colocar o discover dentro do board. Pode ser. Ô, Dani, você consegue puxar aí? Quer que eu puxe?  
**Daniely Luz Santos:** Tô pegando ele aqui. É porque eu tenho muito projeto aberto no giro. Tem que achar ele aqui. Um minuto. Partilhar. Acho que aqui, né? Tá no estrutural aqui, né?  
**Pedro Correia:** Uhum. Para mim esse code review aí. O Aurélio não deixou fazer code review.  
**Rudolfo Borges Oliveira:** Esse do Spring,  
**Pedro Correia:** Pô que LM não pode fazer code review,  
**Rudolfo Borges Oliveira:** tá? Acho que Aurélio  
**Aurelio Saraiva:** Po,  
**Rudolfo Borges Oliveira:** já comentou  
**Aurelio Saraiva:** pode fazer,  
**Rudolfo Borges Oliveira:** ali algumas coisas.  
**Aurelio Saraiva:** pode fazer cor de review, cara.  
   
 

### 00:07:24

   
**Aurelio Saraiva:** Só não pode aprovar. É isso aí.  
**Pedro Correia:** p\*\*\*\*. Ainda não vou fazer.  
**Aurelio Saraiva:** Você pode lá comentar, você pode comentar, que ficar, tirar dúvidas.  
**Rudolfo Borges Oliveira:** É, acho que o Aurélio comentou algumas coisas lá. Já tô dando uma olhada. Acho que tem umas coisas de adaptação ali de brand e tal, para poder passar ali o job. Mas já acho que dá para fechar isso aí hoje, já jogar ali em stage pra gente validar. Como tem muita alteração, acho que faz sentido realmente deixar um tempo ali acompanhando, né? Eu tive que mudar muita coisa de SQS porque por conta das versões de de lib é um pouco delicado,  
**Aurelio Saraiva:** É, a minha sugestão é mandar isso já preste já, tá? E aí acompanhar ali e principalmente benefícios, tá? Que durante  
**Rudolfo Borges Oliveira:** certo.  
**Aurelio Saraiva:** o desenvolvimento dele no dia a dia ali, tá?  
**Rudolfo Borges Oliveira:** Co?  
**Aurelio Saraiva:** Eh, se tiver alguma coisa, vai quebrar e eles vão gritar, tá? Outro outro time que vai gritar também  
**Rudolfo Borges Oliveira:** Beleza,  
**Aurelio Saraiva:** se tiver qualquer estabilidade é alto fim, tá?  
   
 

### 00:08:21

   
**Aurelio Saraiva:** Por quê? Porque também eles estão conectados diretamente na na parça, tá? Depende de CV1, D2, né? Então assim, são dois  
**Rudolfo Borges Oliveira:** já  
**Aurelio Saraiva:** times ali que se surgir qualquer problema, eles já vão sinalizar também, tá?  
**Pedro Correia:** E vale a pena também deixar claro, manda, manda mensagem lá no,  
**Rudolfo Borges Oliveira:** beleza.  
**Pedro Correia:** a gente tem um grupo chamado do como que é? Personado  
**Aurelio Saraiva:** Person  
**Rudolfo Borges Oliveira:** Pon serv  
**Pedro Correia:** que é era de plataforma.  
**Rudolfo Borges Oliveira:** radar.  
**Aurelio Saraiva:** não per serve assim mesmo. Não existe mais de plataforma.  
**Pedro Correia:** Bom, tá bom. É, vale só mandar mensagem dizendo que a gente vai não, mas eu acho que assim no pró tecnológico ou alguma coisa assim, vale a pena só mandar mensagem que a gente vai ajustar para quem tiver qualquer problema mandar uma mensagem.  
**Rudolfo Borges Oliveira:** Tá certo. Eu acho que minha preocupação não é nem não quer entrar muito em detalhe técnico, mas minha preocupação não é nem a parte do SQS. Eu acho que é a parte de datas, porque mudou ali a forma como o Spring trabalha com AP de datas, né, por conta da a versão do Java também.  
   
 

### 00:09:37

   
**Rudolfo Borges Oliveira:** Então, time zone, essas coisas que me preocupa um pouco mais. Aí eu vou ficar atento  
**Pedro Correia:** É, mas  
**Rudolfo Borges Oliveira:** a esses detalhes  
**Pedro Correia:** no  
**Rudolfo Borges Oliveira:** aí.  
**Pedro Correia:** Mas se até se você for querer validar tudo isso daí manualmente, vai ser muito complicado. Então, fazer isso em stage vai ser bem melhor.  
**Rudolfo Borges Oliveira:** Sim, sim. Acho que eu até rodei bastante ali e tal, mas não dá para garantir  
**Pedro Correia:** Boa.  
**Rudolfo Borges Oliveira:** não.  
**Pedro Correia:** Legal.  
**Rudolfo Borges Oliveira:** Vou dar stage observando.  
**Pedro Correia:** É, aí entendo que esses outros dois ali, Aurélio, vamos  
**Apresentação de Daniely Luz Santos:** Tur  
**Pedro Correia:** esses outros três, perdão, não fariam, a gente não precisaria fazer agora  
**Aurelio Saraiva:** Qual dos três planta?  
**Pedro Correia:** migrar mongo pro para post  
**Apresentação de Daniely Luz Santos:** Ora  
**Pedro Correia:** e  
**Aurelio Saraiva:** Esse aí, esse aí pode, isso aí é prioridade quase que eh quase que 1000, tá? Assim.  
**Pedro Correia:** Um.  
**Aurelio Saraiva:** Hã, não, assim, se v prioridade zero, prioridade zero é uma coisa, prioridade 1000 não  
**Pedro Correia:** Ah,  
**Aurelio Saraiva:** é  
**Pedro Correia:** tá.  
   
 

### 00:10:31

   
**Pedro Correia:** Ah, tá.  
**Daniely Luz Santos:** Pior  
**Pedro Correia:** Entendi.  
**Daniely Luz Santos:** que eu travei também. Eu achei que era muito prioridade.  
**Pedro Correia:** É,  
**Aurelio Saraiva:** não,  
**Pedro Correia:** também  
**Aurelio Saraiva:** não  
**Pedro Correia:** entendi isso.  
**Aurelio Saraiva:** é esse aí. É, é que esse aí a gente precisa coordenar melhor, tá? Eu acho que a gente precisa fazer um papo com o time de deita, como é que fazeria a estruturação, tem que pensar em estratégia. Eh, esse é um negócio que levaria pelo menos um quarto para fazer essa meditação, tá? É bem é bem bem bem complexo. A gente tá falando de  
**Rudolfo Borges Oliveira:** Certo.  
**Aurelio Saraiva:** um  
**Rudolfo Borges Oliveira:** Eu  
**Aurelio Saraiva:** um bloco de dado extremamente grande.  
**Rudolfo Borges Oliveira:** acho, acho que essas duas, Pedro, a da SQS dá para puxar, tem exemplos no código e essa outra 26, eu acho que eu vou conversar, aproveitar essa última, essa semana do Aurélio aqui ainda para entender que eu consigo fazer no paralelo ali pra gente matar. Fica só do mongo  
**Aurelio Saraiva:** É  
**Rudolfo Borges Oliveira:** realmente,  
   
 

### 00:11:17

   
**Aurelio Saraiva:** usar  
**Pedro Correia:** Não  
**Aurelio Saraiva:** usar  
**Pedro Correia:** entendi.  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** o Opa,  
**Rudolfo Borges Oliveira:** Aí mais  
**Aurelio Saraiva:** usar  
**Rudolfo Borges Oliveira:** complexo,  
**Aurelio Saraiva:** o OPA nesse momento também não,  
**Rudolfo Borges Oliveira:** mas  
**Aurelio Saraiva:** tá,  
**Rudolfo Borges Oliveira:** é  
**Aurelio Saraiva:** gente? Eh, não, usar o OPA também não, tá?  
**Rudolfo Borges Oliveira:** não.  
**Aurelio Saraiva:** Eh, a gente acabou de colocar uma política de  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Aurelio Saraiva:** uma política de escrita lá, né? Eu acho que ela tem que amadurecer um pouco antes da gente começar a pugar um serviço, tá? A gente não tem nada conectado nesse nesse tipo de estruturas ali, tá? Eu acho que se a gente colocar o OP ali agora ali, a gente  
**Rudolfo Borges Oliveira:** Tá.  
**Aurelio Saraiva:** vai colocar mais uma experiência de serviço que de uma estrutura de validação, de política que a gente não tem clareza ainda, tá?  
**Pedro Correia:** Tá.  
**Aurelio Saraiva:** Qual o impacto  
**Pedro Correia:** E o  
**Aurelio Saraiva:** disso?  
**Pedro Correia:** e o último ali, o que que é adicionar fila de processamento SQS para eventos do CAFCA que são consumidos?  
   
 

### 00:11:56

   
**Pedro Correia:** Não entendi muito bem isso.  
**Aurelio Saraiva:** Eh, a gente tem algumas filas, eh, alguns tópicos cáfica que a gente consome, né, que a gente consome a mensagem diretamente e não joga para um esquece, ou seja, né, se a se a mensagem do carro quer travar, né, uma mensagem do carro quer travar, ele travar, ele vai travar a fila inteira por, né, porque ele não consegue sair dela.  
**Rudolfo Borges Oliveira:** Offset fica  
**Aurelio Saraiva:** fica  
**Rudolfo Borges Oliveira:** travado,  
**Aurelio Saraiva:** fica  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** offset atrasado porque ele só ele só vai liberar o offset se ela processar com com sucesso, tá?  
**Rudolfo Borges Oliveira:** Acho que essa dá para puxar, Pedro, na semana aí fazendo paralelo com Spike, porque já tem exemplos no código lá de sendo feito dessa forma, né? Mas só adicionar mais um  
**Aurelio Saraiva:** É, tem sim. E  
**Rudolfo Borges Oliveira:** caso.  
**Aurelio Saraiva:** aí ele tem aqui, tem outro PR lá que eu tava fazendo de document, ô Rodolfo. Eh, tem um PR lá que eu tô adicionando numa fila também na em uma dessas também aí. Eh, você  
**Pedro Correia:** Tá.  
**Aurelio Saraiva:** pode pegar  
   
 

### 00:12:56

   
**Pedro Correia:** Vamos,  
**Aurelio Saraiva:** um exemplo lá  
**Rudolfo Borges Oliveira:** Beleza,  
**Aurelio Saraiva:** dos passo a passos lá também.  
**Pedro Correia:** vamos então vamos matar  
**Rudolfo Borges Oliveira:** fechado.  
**Pedro Correia:** essas aí porque não, o ganho aqui vai ser muito difícil, tá? Da gente até explorar eles. Eh,  
**Rudolfo Borges Oliveira:** Tá.  
**Pedro Correia:** mas eu acho que daqui para frente seria importante a gente começar a entender prioridade barra qual que é o impacto assim, tá? Para para que realmente a gente possa priorizar essas coisas. Aí, tu tá no mudo, tá bom?  
**Daniely Luz Santos:** Valeu,  
**Pedro Correia:** Eu  
**Daniely Luz Santos:** Pedro. Segunda-feira ainda tô entrando no corpo. Eh, que que vocês acham da gente eh pegar essas duas aqui, separar elas desse épico, jogar elas para outro épico e paraa gente conseguir depois finalizar esse que a gente tá rodando e deixar essas duas ali, tipo, backlog, sabe?  
**Pedro Correia:** eu você não tá mostrando, mas eu eu concordo.  
**Daniely Luz Santos:** Ai, desculpa. Ah, saiu, trocou a tela. Desculpa.  
**Rudolfo Borges Oliveira:** É a 25 a 26, né?  
**Daniely Luz Santos:** É  
**Rudolfo Borges Oliveira:** A gente faz  
**Daniely Luz Santos:** essas  
   
 

### 00:13:57

   
**Rudolfo Borges Oliveira:** sentido.  
**Daniely Luz Santos:** duas  
**Rudolfo Borges Oliveira:** Sim.  
**Daniely Luz Santos:** aqui. Beleza,  
**Pedro Correia:** Tá,  
**Daniely Luz Santos:** vou  
**Pedro Correia:** eu  
**Daniely Luz Santos:** colocar  
**Pedro Correia:** concordo.  
**Daniely Luz Santos:** aqui para me ajustar o gira. Só botar um tido aqui, gente, porque eu sou meio  
**Pedro Correia:** Aí eu queria voltar e olhar as outras lá também atividades pra gente conseguir focar,  
**Daniely Luz Santos:** perfeito. Ah, aqui.  
**Pedro Correia:** tá? Então a gente ainda teria essa habilitação de pers V2 como é o quê?  
**Daniely Luz Santos:** Ah, aqui é são todas que tavam  
**Pedro Correia:** Ah, tá.  
**Daniely Luz Santos:** ali.  
**Pedro Correia:** a iniciativa.  
**Daniely Luz Santos:** Eu  
**Pedro Correia:** Perdão,  
**Daniely Luz Santos:** coloquei,  
**Pedro Correia:** perdão,  
**Daniely Luz Santos:** eu coloquei ela lá. Então, meio que é tudo que tava de backlog, eu coloquei ela aqui. E aí eu acho que veria, a gente viria para cá. Acho que eu pensando na talma, eu não consegui fazer isso aqui. Isso que eu queria mostrar. Não  
**Pedro Correia:** boa.  
**Daniely Luz Santos:** tem como colocar,  
**Pedro Correia:** Mas  
**Daniely Luz Santos:** mas eu posso jogar para para discovery, né?  
   
 

### 00:14:50

   
**Pedro Correia:** isso, coloca  
**Daniely Luz Santos:** Porque o  
**Pedro Correia:** ela  
**Daniely Luz Santos:** que eu  
**Pedro Correia:** com  
**Daniely Luz Santos:** coloquei,  
**Pedro Correia:** discover, por favor.  
**Daniely Luz Santos:** então eu coloquei ela aqui, eh, eu coloquei ela aqui, eu coloquei para mim hoje eh começar aquele documento da para fechar o que foi falado na reunião de onboarding. Eh, mas eu acho que tem que juntar com o que foi falado também na reunião que tava falando sobre com o Andrew. Então, para ficar tudo num documento só, né?  
**Pedro Correia:** Sim. Então, se você puder, Dani, você consegue abrir essa essa isso daí. Eh, vamos  
**Daniely Luz Santos:** Ah,  
**Pedro Correia:** criar  
**Daniely Luz Santos:** perfeito.  
**Pedro Correia:** uma uma iniciativa, uma um épico para isso. Não precisa precisa fazer agora, tá? Só, só para você saber ou  
**Daniely Luz Santos:** Aham.  
**Pedro Correia:** se achar que é rápido fazer,  
**Daniely Luz Santos:** Não, aqui é rapidinho.  
**Pedro Correia:** que pode ser sobre discover mesmo aí se você quiser, que eu acho que faz sentido a gente ter uma atividade de discover, não sei, depois a gente pode melhorar isso.  
**Daniely Luz Santos:** Pode ser um documento de refinamento, porque daí a gente tem um um documento final que vai estar vinculado aqui.  
**Pedro Correia:** Uhum.  
**Daniely Luz Santos:** Isso foi mais fácil.  
   
 

### 00:16:04

   
**Daniely Luz Santos:** três, né,  
**Pedro Correia:** Aí,  
**Daniely Luz Santos:** por enquanto aqui, né?  
**Pedro Correia:** aham. Só que aí dentro dela eu acho, eu gostaria de gente ter duas duas tarefas aí, por favor.  
**Daniely Luz Santos:** Aham.  
**Pedro Correia:** A primeira é é se teu documento e não sei se você quer colocar como uma tarefa mesmo ou não. Aí  
**Daniely Luz Santos:** S  
**Pedro Correia:** você sente vontade. E a outra é pro Rodolfo para ele fazer o Discover junto com o time de Finops ali e também uma outra com time de service  
**Rudolfo Borges Oliveira:** com colé.  
**Pedro Correia:** é collections. Obrigado,  
**Daniely Luz Santos:** Eh,  
**Rudolfo Borges Oliveira:** Eu até pinguei já o Andre para poder pegar um segundo contato ali que o Reginaldo C férias, mas eu já tô terminando esse esse entendimento aí. Aí passo  
**Pedro Correia:** pô.  
**Rudolfo Borges Oliveira:** para Finalops.  
**Pedro Correia:** Daí já coloca isso para você. para que você possa puxar isso daí.  
**Rudolfo Borges Oliveira:** Tá fechado.  
**Daniely Luz Santos:** Finops e Collections ou tudo junto? Um para  
**Rudolfo Borges Oliveira:** Acho que um para cada, que aí eu posso posso alimentar a tesque com os detalhes que eu vou que eu tô coletando fora do que que eu vou colocar lá no confuso.  
**Daniely Luz Santos:** Bo  
   
 

### 00:18:03

   
**Aurelio Saraiva:** No.  
**Pedro Correia:** Aí, Rodolfo acho que é válido só depois a gente tentar delimitar  
**Daniely Luz Santos:** Eu  
**Pedro Correia:** um pouco qual que é o escopo de porque a gente não precisa fazer um discover ad eterno, tá?  
**Rudolfo Borges Oliveira:** Так.  
**Pedro Correia:** Tá? Eh, querendo não, então a gente tem atividades já para essa semana que são do SQS e atualização. Aí, olhando paraa semana que vem, vai que put, esse jogo tá muito rápido, a gente conseguiria puxar mais alguma coisa. Eu entendo que aqui seria o backoffice.  
**Daniely Luz Santos:** tenho uma pauta sobre bec. Coff.  
**Aurelio Saraiva:** E e o que que a gente faria em backofice também, né?  
**Daniely Luz Santos:** Exato. Eu fiz uma reunião sexta-feira que era sobre CDP e acabou virando sobre Deco com o pessoal do Zandoná. E o Zandoná trouxe uma questão, porque basicamente eles estão criando uma tela lá que traz eh se você jogar o CPF da pessoa, traz qual o NPS que a pessoa deu, quais foram as últimas reclamações da pessoa, eh através de uma visão que é mais complementar, que seria tipo mais voz do cliente e menos pessoa. e o que ela é o que ela tem de experiência com a gente.  
   
 

### 00:19:22

   
**Daniely Luz Santos:** E aí e qual foi a última comunicação que ela teve com Acreditas buscando os rodas que qual é a o ticket que teve atrelado aquela pessoa? E aí conversando com Zandoná, ele trouxe uma questão que é, ele não acha nem que aquela tela que o time dele tá fazendo faz sentido e ele falou assim que ele tem dúvida sobre o backoffice por ser mais uma tela para as pessoas. Eh, ele mencionou que eh  
**Aurelio Saraiva:** M.  
**Daniely Luz Santos:** para ele não faz sentido a gente trazer mais complexidade. Ele citou que hoje o time já para um atendimento eles eles abrem 40 páginas em média e ele não gostaria, ele gostaria de soluções que reduzam a quantidade de página que precisa abrir. Eh, foi muito questionado a o MDO versus backoffice. Ele não foi uma coisa crítica não, tá gente? É só ele foi trazendo, eu fiquei calada, deixei ele ouv, fui mais na visão de ouvinte mesmo, porque ele seria, o time dele eh seria um consumidor, não o único, mas fiquei muito mais numa visão de ouvinte. E aí uma das questões foi, tá, mas isso mata o MDO ou não? A gente continuaria convivendo com o MDO mais o backoffice?  
   
 

### 00:20:41

   
**Daniely Luz Santos:** E aí foram essas questões.  
**Aurelio Saraiva:** Eh, não faz muito sentido o que ele perguntando, porque ele tá na frente de backofice da da Creditas que a gente já tá discutindo lá, né? E ele sabe que eh todos os MDO vão converter, vão ser convertido no backup, né? Todos os MDOs vão deixar de existir parte deles, vão que vai vai ser tudo convergido, né? Eh, eu tenho reunião com ele nessa quarta-feira, eu vou reforçar esse ponto lá, tá? Porque a estratégia da CLE inteira tá focado em reduzir essas ferramentas, né? E  
**Daniely Luz Santos:** Perfeito.  
**Aurelio Saraiva:** focado em unificar tudo no backups, tá? Eh, nem preciso entrar muito discussão, mas eu eu levo esse ponto lá na na discussão novamente com ele, tá?  
**Daniely Luz Santos:** Não, perfeito. Até para eu não tinha essa visão, tipo, eu não conseguia argumentar porque eu não tinha, tipo, ah, vai substituir o o MD ou não? Mas uma coisa que eu já aprendi aí lidando com a dona é que às vezes se um assunto surge, ele queria um hiperfoco, tipo, deve ter surgido a semana a quantidade de telas e aí vira um hiperfoco dele.  
   
 

### 00:21:51

   
**Daniely Luz Santos:** Então acho que não é tão tão crítico não. Mas beleza. Aqui eu acho aqui eh pensando numa visão de meu backlog, eu preciso finalizar essa parte aqui, que basicamente é a documentação, e começar isso aqui que é discovery mesmo, né? Aqui eu preciso documental que foi discutido, mas aqui eu preciso fazer um descover com as áreas. Aí uma dúvida é seria com os Andoná? Mas quais outros times que eu puxaria? Time de cobrança.  
**Aurelio Saraiva:** Eh  
**Henrique Luiz Sousa:** Tem  
**Aurelio Saraiva:** Eh  
**Henrique Luiz Sousa:** um time de formalization  
**Pedro Correia:** Tá sobre quê?  
**Henrique Luiz Sousa:** lá da Sterno, tem que eles  
**Daniely Luz Santos:** Так.  
**Henrique Luiz Sousa:** eles estão bastante interessados em adotar o backofice, inclusive eles abriram no passado uma tradicionando biometria lá dentro, eles abriram, puxaram um papo para falar de melhorias em geral dentro do backoffice. Talvez eles tenham algum backlog legal pra gente.  
**Aurelio Saraiva:** eu acho que tá aí o time formalização, tá aí o time de CX. X, tá? Principalmente também tipo de CX, tá? Por causa que eh como um ponto de entrada ali assim de qualquer comunicação, né?  
   
 

### 00:23:12

   
**Aurelio Saraiva:** Eh, acessar essas informações de cliente, né?  
**Pedro Correia:** É  
**Aurelio Saraiva:** Eu  
**Pedro Correia:** só  
**Aurelio Saraiva:** conseguir  
**Pedro Correia:** um ponto que  
**Aurelio Saraiva:** entrar,  
**Pedro Correia:** formalização,  
**Aurelio Saraiva:** né?  
**Pedro Correia:** muito provavelmente ele vai querer olhar mais para pra biometria ali, vai ser um pouco de trusth, tá bom? Então, só pra gente pegar um pouco um pouco de contexto do que que realmente eles querem. Eu te mandei um documento que o Nati tinha feito para mim no ano passado, qual que eram as melhorias? E ali tá 100% strust.  
**Aurelio Saraiva:** Eh, a  
**Daniely Luz Santos:** Consegue  
**Aurelio Saraiva:** eh  
**Daniely Luz Santos:** me dar acesso?  
**Pedro Correia:** Já mando.  
**Aurelio Saraiva:** é bem bem bem isso mesmo, tá? Eu acho que assim, eu acho que vale uma conversa, tá? Conformização, mas tem que filtrar bastante o que eles pedem ali, tá? Porque várias conversas  
**Henrique Luiz Sousa:** F.  
**Aurelio Saraiva:** ali, é, tá certo? Ah, não poderia ter comentário, por exemplo, dentro do precoce de preço que a gente botar detalhes sobre o consignado, não poderia ter, por exemplo, eh, listar os contratos anteriores, porque a gente gostaria de visualizar algumas coisas.  
   
 

### 00:24:04

   
**Aurelio Saraiva:** Então, tinha várias coisas ali que eles querem, né, que tá no dia a dia deles da formalização de consignado e não necessariamente de uma forma  
**Henrique Luiz Sousa:** Yeah.  
**Aurelio Saraiva:** agnóstica a produtos,  
**Pedro Correia:** Sì.  
**Aurelio Saraiva:** né? Então, eh, vale uma conversa, mas tem que fazer um filtro, tá?  
**Daniely Luz Santos:** Tá.  
**Aurelio Saraiva:** na conversa com eles. que eu  
**Daniely Luz Santos:** É,  
**Aurelio Saraiva:** ped  
**Daniely Luz Santos:** eu no no formato que eu uso de documento, eu deixo um fora do escopo, que é eu eu documento que eles pediram e aí depois eu deixo lá embaixo fora do escopo, que é isso não vai entrar no escopo e explico o porquê. E daí eu coloco eles também, tipo assim, explicando claramente, porque senão fica sempre esses sentimentos de que a gente não atende 100%. E aí,  
**Pedro Correia:** Mas eu acho  
**Daniely Luz Santos:** só  
**Pedro Correia:** legal  
**Daniely Luz Santos:** para garantir  
**Pedro Correia:** encar também com o Igor. A o Igor Oliveira, não, Igor Teixeira.  
**Daniely Luz Santos:** tá  
**Pedro Correia:** Eh,  
**Daniely Luz Santos:** encerando.  
**Pedro Correia:** porque ele é o PM de trust, até pra gente conseguir não deixar de ter essas coisas, mas pelo menos eh cada um focando no seu.  
   
 

### 00:25:09

   
**Henrique Luiz Sousa:** Eh, ô, ô, Pedro, dos pontos de biometria, nós já entregamos lá, já tá tudo certo. É que no papo  
**Pedro Correia:** Ah,  
**Henrique Luiz Sousa:** que  
**Pedro Correia:** legal.  
**Henrique Luiz Sousa:** nós fizemos, eles trouxeram n coisas gerais ali de persons, né? Então, e do backoffice em si. E aí entra até no nos casos que o Aurélio comentou de ah, adicionar um comentário dentro do de  
**Daniely Luz Santos:** Eu  
**Henrique Luiz Sousa:** benefícios e mas eu lembro deles terem comentado alguma coisa relacionada a Perso  
**Rudolfo Borges Oliveira:** M.  
**Henrique Luiz Sousa:** também. Acho que acho que vale o papo para mapear isso, mas do ponto ali de biometria já tá tudo fechado, tudo certinho. Aí se de repente surgir alguma coisa, eu posso levar também pro Igor.  
**Aurelio Saraiva:** É,  
**Daniely Luz Santos:** anoto  
**Aurelio Saraiva:** se  
**Daniely Luz Santos:** tudo  
**Aurelio Saraiva:** se surgiu  
**Daniely Luz Santos:** e aí  
**Aurelio Saraiva:** alguma coisa,  
**Daniely Luz Santos:** a gente filtra.  
**Aurelio Saraiva:** é assim,  
**Henrique Luiz Sousa:** Legal.  
**Aurelio Saraiva:** se surgir alguma coisa aí, tá, gente, ali com Ester,  
**Henrique Luiz Sousa:** dire  
**Aurelio Saraiva:** eh, É, é muito mais aí com com a valência, tá?  
   
 

### 00:25:55

   
**Aurelio Saraiva:** A valência de benefício ali, tá? GPM. Eh, porque o que acontece, né? Como a gente tá falando de backofice, a gente tem um backofice de press, um backofice de consignado, são várias ferramentas ali que eles estão usando no dia a dia, né? Então tem muitas coisas que tão se faz parte da esteira do produto bem consignado, tá? Sinceramente não é não é de trust e não é nem de persa, sabe? É, é algo relacionado à esteira de, de consignado mesmo ali, tá? Que muitas vezes eles pedem pedem coisa, tá? Então, eh, é é mapear e mandar pra Vanessa, tá? A Vanessa roube ela também.  
**Daniely Luz Santos:** Beleza. Acho que do meu lado é isso.  
**Pedro Correia:** Tá. Abre ali, por favor, o backoffice. Essa estrutura de backofice, estrutura na atividade.  
**Daniely Luz Santos:** Já tava lá. Tipo assim, M.  
**Pedro Correia:** Entendi. Eu acho que aqui a gente só vale pegar e ver se faz sentido a gente começar a atacar essas coisas ou se faz sentido a gente olhar para outras coisas que são ainda estruturais, que são elas.  
   
 

### 00:27:15

   
**Pedro Correia:** Eh, aquela do CAF Galaxy que é interessante, tem emitir eventos e assim por diante, porque dessa forma a gente consegue consumir os dados de uma forma mais concreta, só que aqui em teoria gera esse valor a curto prazo, né?  
**Aurelio Saraiva:** O que o que que gera de curto prazo o essas alterações  
**Pedro Correia:** Essas daí  
**Aurelio Saraiva:** essas alterações  
**Pedro Correia:** é  
**Aurelio Saraiva:** de backups?  
**Pedro Correia:** isso.  
**Aurelio Saraiva:** Na verdade, eu eu acho que não, tá? Por quê? Tá porque não tem ninguém com recurso para com possibilidade de editar dados, tá? Dentro do backs. Hoje não tem ninguém usando esse esse recurso de edição, apesar de tá lá e dá para editar várias coisas, né? outras juntar para editar, como por exemplo endereço e talvez outras informações ali. Então assim, não tem ninguém usando. Então se eu desenvolver isso hoje, esse recurso, ninguém vai usar até que a gente mape o uso deles lá em um time CX, né? E como é que a gente reflete isso depois em outra em outras camadas aí, tá?  
**Pedro Correia:** Ah, então,  
**Aurelio Saraiva:** Eu acho  
**Pedro Correia:** mas  
**Aurelio Saraiva:** que  
**Pedro Correia:** a  
**Aurelio Saraiva:** o  
   
 

### 00:28:24

   
**Pedro Correia:** gente  
**Aurelio Saraiva:** caso  
**Pedro Correia:** poderia ter ganho, cara, com isso.  
**Aurelio Saraiva:** oi  
**Pedro Correia:** A gente poderia ter ganho dessa forma.  
**Aurelio Saraiva:** de quê? suportar a edição.  
**Pedro Correia:** É,  
**Aurelio Saraiva:** Então, mas é que tá, eh, a gente pode liberar a edição, mas se a gente não mapear como é que essa informação vai chegar pro restante da empresa, eu vou editar num ponto que não vai não vai servir para ninguém, sabe?  
**Pedro Correia:** é, no  
**Aurelio Saraiva:** Eu vou  
**Pedro Correia:** caso  
**Aurelio Saraiva:** editar eu vou  
**Pedro Correia:** iria  
**Aurelio Saraiva:** editar  
**Pedro Correia:** editar  
**Aurelio Saraiva:** eu vou digitar em PR e ninguém e ninguém vai conseguir aquela informação. É isso que eu tô dizendo, sabe? Eu, eu vou inserir mais uma tela para pro time editar e eu não vou conseguir mapear como que essa informação vai ser utilizada. a gente vai entrar naquela discussão por dentro do app, sabe? Como é que eu vou suportar a edição lá dentro? Que vai escrever na PSV2 e quem vai consumir isso aí? Ah, uns script via planilha, sabe?  
**Pedro Correia:** Ja.  
**Aurelio Saraiva:** Eh, então tem algumas coisas assim, o o CAS tem muito mais valor nesse momento, assim, ele entrega  
   
 

### 00:29:16

   
**Pedro Correia:** Ани.  
**Aurelio Saraiva:** muito mais valor porque eu pego todas as informações, eh, eu já entrego isso pro time de dados e o time de dados já consegue consumir e processar eforcar o a a os dados que vem consignado do PSV V1 e PSV V2 assim, tá? E eu acho que entrega muito mais valor do que do que o PCOF nesse momento, se a gente não tiver ninguém usando.  
**Pedro Correia:** Так. О, да. Então vamos só colocar um comentário pra gente pra gente deixar claro que a gente vai fazer isso. Ah, você já colocou ali, validar experiências, unificação. Ah, beleza. Acho que isso daí tá claro,  
**Daniely Luz Santos:** Acho que foi da última que a gente discutiu aqui em backf.  
**Aurelio Saraiva:** que, por exemplo,  
**Pedro Correia:** tá?  
**Aurelio Saraiva:** ó, a gente vai ter que pegar os dados pessoais da pessoa lá. Se a gente não conseguir entregar pro time fechito, como é que ele digita o nome, o nome social, que é o mínimo que já tem edição lá e como é que isso reflete na empresa, o restante do formulário não vai ser para muita coisa se a gente não consegue replicar o nome das pessoas para o restante da empresa.  
   
 

### 00:30:27

   
**Pedro Correia:** Tá legal? E daí tá, vamos só passar pro pro próximo daqui do CAF. Então tendo que esse daqui vai ser o próximo atividade que a gente próxima  
**Daniely Luz Santos:** Eu  
**Pedro Correia:** época que a gente vai começar a atuar, né?  
**Daniely Luz Santos:** não consigo ordenar aqui por que é prioridade, tá gente? Depois se alguém puder liberar aqui. Acho que na verdade acho que o Tedro me colocou como administradora e eu ainda não consigo. Não sei  
**Henrique Luiz Sousa:** Eu acho  
**Daniely Luz Santos:** porquê.  
**Henrique Luiz Sousa:** que aí dentro não tem como, né? É só lá no no  
**Daniely Luz Santos:** Não,  
**Henrique Luiz Sousa:** backlog.  
**Daniely Luz Santos:** mas nem no backlog  
**Pedro Correia:** M.  
**Daniely Luz Santos:** eu tava conseguindo. Mas  
**Henrique Luiz Sousa:** É.  
**Daniely Luz Santos:** tranquilo.  
**Aurelio Saraiva:** Não tem mais roupa  
**Pedro Correia:** Aí dentro  
**Aurelio Saraiva:** só  
**Pedro Correia:** tem,  
**Henrique Luiz Sousa:** É.  
**Pedro Correia:** só que daí tem, só que tem que colocar por prioridade ali, tá?  
**Daniely Luz Santos:** Ah, entendi. Tem que mexer aqui, né?  
**Aurelio Saraiva:** não  
**Pedro Correia:** Não,  
**Aurelio Saraiva:** dá  
**Pedro Correia:** não.  
**Aurelio Saraiva:** mais  
   
 

### 00:31:11

   
**Pedro Correia:** Bem  
**Aurelio Saraiva:** para  
**Pedro Correia:** no  
**Aurelio Saraiva:** rodar.  
**Pedro Correia:** meio ali.  
**Daniely Luz Santos:** Aqui não é.  
**Pedro Correia:** Não, bem no meio ali. Dani, você tá falando do épico ou das atividades, Dani?  
**Daniely Luz Santos:** Ah, tá no época aqui, ó. Tem que mexer. Aí vai. Ah, entendi.  
**Pedro Correia:** É.  
**Daniely Luz Santos:** Beleza.  
**Aurelio Saraiva:** Eh, vou dar mais uma sugestão nesse ponto dessas atividades do CAFC aí, tá? Apesar que assim, eh, eu acabei listando lá tudo que tava faltando nos eventos, tá? Então, por exemplo, isso aí tudo é que tá faltando no evento CFC, mas eh não compensa a gente fazer cada um desses é uma atividade, tá? É melhor que a gente faça uma única atividade adicionando isso de uma vez só, tá? Por quê? Porque senão para cada um desses aí a gente vai ter que gerar um tópico  
**Rudolfo Borges Oliveira:** Certo.  
**Aurelio Saraiva:** carica novo, uma nova edição, é um novo pipeline, um novo sistema de perfonamento. Para cada atividade dessa aí existe um um muito processo, né?  
   
 

### 00:32:12

   
**Aurelio Saraiva:** que levaria quase várias semanas para gente terminar isso aí, tá? Então assim, eh eh uma única atividade cáfica, tá? De mapeamento, mapear os campos, criar um novo ovo de quima, né? Eh, e mandar tudo uma vez só, sabe? Porque senão vai ter que criar aí 10 top com carro fica diferente aí para poder cada vez que vou adicionar um campo novo.  
**Rudolfo Borges Oliveira:** Tá, a  
**Aurelio Saraiva:** Sim,  
**Rudolfo Borges Oliveira:** gente  
**Aurelio Saraiva:** tem  
**Rudolfo Borges Oliveira:** registra  
**Aurelio Saraiva:** esquima  
**Rudolfo Borges Oliveira:** o  
**Aurelio Saraiva:** rég  
**Rudolfo Borges Oliveira:** esquema em  
**Aurelio Saraiva:** com  
**Rudolfo Borges Oliveira:** algum registro ou  
**Aurelio Saraiva:** eu posso eu  
**Rudolfo Borges Oliveira:** tem?  
**Aurelio Saraiva:** depois eu te puxo pra gente eu te explico como é que funciona o  
**Rudolfo Borges Oliveira:** Tá.  
**Aurelio Saraiva:** processo aí de criar esses  
**Pedro Correia:** Ah, mas  
**Aurelio Saraiva:** eventos.  
**Pedro Correia:** isso daí tem no tem no núcleo ali explicando. daí é só mandar o link que dá para conseguir entender rápido.  
**Rudolfo Borges Oliveira:** Tá  
**Daniely Luz Santos:** Pessoal, eu preciso ir paraa próxima que é da a  
**Rudolfo Borges Oliveira:** beleza.  
   
 

### 00:33:03

   
**Pedro Correia:** Não,  
**Daniely Luz Santos:** data.  
**Pedro Correia:** mas eu acho que Dani, eu acho que tá legal assim, pelo menos a gente saiu com quais são os objetivos aqui de da semana e também até conseguir dedicar quais são as próximas atividades. Eh, pessoal, só  
**Rudolfo Borges Oliveira:** Чай.  
**Pedro Correia:** um pedido, vamos começar realmente colocar as coisas dentro do do papel eh sobre discovers, tá? Acho que ainda tá um pouquinho solto, mas eu gostei da gente começar a discutir no papel também sobre isso daí. Fechado. Eh, ô Henrique, valeu, Daninho. Henrique, como estão as vagas lá?  
**Henrique Luiz Sousa:** Valeu. Eh, a gente tem alguns candidatos que estão fazendo, fechando a parte de case, né, técnico. Ã, acho que teve um que que passou, mas o no teste técnico, pelo que eu entendi, o Zagueto comentou lá que ele seria mais faixa inicial ali de pleno, né? Aí, mas enfim, pelo já tem um que que tá pelo menos aprovado e aí a gente tá aguardando os outros finalizarem. Acho que tem mais quatro para fazer teste técnico, para fechar o teste técnico.  
**Pedro Correia:** E qual que é a data de corte deles?  
**Henrique Luiz Sousa:** Hum, não, preciso dar uma olhada. Não, não tenho, não tenho essa informação não.  
**Pedro Correia:** Dá uma olhadinha só pra gente ver se pra gente conseguir pelo menos ter alguma decisão essa semana.  
**Henrique Luiz Sousa:** Tá.  
**Pedro Correia:** É, até quando eles até quando eles podem terminar. Tá fechado. Muito bom.  
   
 

### A transcrição foi encerrada após 00:34:53

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
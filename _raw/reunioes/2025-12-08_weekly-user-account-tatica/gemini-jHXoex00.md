# ð Anotações  

 8 de dez. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTEyMDhUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.snjtb2qzx6ky) 

  

### Resumo

Daniely Luz Santos informou que a reunião de priorização com o Sérgio foi produtiva, destacando que um desafio crucial levantado é a necessidade de o *single sign-on* funcionar em *web app*, *app* e WhatsApp, além da verificação de identidade para ligações, conectada à IA conversacional para venda de financiamentos. A equipe, incluindo Eduardo Costa e Daniely Luz Santos, discutiu a necessidade de um login seguro via WhatsApp e uma camada de verificação de identidade para alteração de dados, com a ideia de usar um *score* de sessão válida. Henrique Luiz Sousa atualizou que as tarefas de migração de dados foram concluídas e que a Palomo está encarregada de desenhar a experiência de recuperação de contas na web; ele e Pedro Correia discutiram o progresso. Aurélio explicou que a componentização, como a do componente de endereço, agilizará os processos, enquanto Daniely Luz Santos enfatizou que o login precisa estar alinhado com o caso de uso da IA. Eduardo Costa e Henrique Luiz Sousa discutiram o cancelamento de contas e *opt-out* de comunicação, com Daniely Luz Santos ressaltando a complexidade do *opt-in/opt-out* em nível de aplicação devido às múltiplas fontes de comunicação. Por fim, Eduardo Costa e Daniely Luz Santos alertaram que iniciativas *cross-funcionais*, como a esteira de cartão de crédito e a esteira simplificada de *auto equity* (aprovada pelo Sérgio), aumentarão a demanda por recuperação de contas e o requisito de disponibilidade do aplicativo, exigindo que o time de *User Account* garanta que seus novos componentes sigam o padrão.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Resultados da Reunião de Priorização e Visão Estratégica** Daniely Luz Santos compartilhou que a reunião de priorização com o Sérgio foi "muito boa" e tranquila, durando 30 minutos. Ela notou que o Sérgio estava confortável e muito mais participativo, e eles não precisaram discutir a razão da existência da *person*. Um desafio levantado por ele é a necessidade de o *single sign-on* funcionar em *web app*, *app* e WhatsApp, e ele também mencionou a necessidade de verificação de identidade para ligações, o que se conecta com a IA conversacional para venda de financiamentos ([00:01:54](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.f3abq3mbbjus)) ([00:06:02](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.fcgu8did74z)).
  - **Discussão sobre Verificação de Identidade e Login no WhatsApp** A equipe precisa pensar em uma forma segura de realizar o login via WhatsApp, especialmente com a evolução da IA conversacional. Eduardo Costa mencionou uma conversa anterior da Ana Lô sobre uma camada de verificação de identidade para alteração de dados em canais como o WhatsApp e a ideia de sortear perguntas para alcançar um *score* de sessão válida ([00:03:08](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.a4dg7qf1o7ii)). Daniely Luz Santos concordou que essa validação deve considerar a confiabilidade do cadastro, mencionando a ideia do *score* que já vinha sendo discutida ([00:04:47](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.v6jvfv47r92v)).
  - **Planejamento e Componentização de Software** Sérgio aprovou o planejamento e a iniciativa de construir novos componentes, como o de endereço, que seria movido de benefícios para o time. Aurélio explicou que, em vez de gerar atrasos (*delay*) para os times de desenvolvimento, a componentização na verdade tornaria os processos mais rápidos, usando componentes que já existem ([00:06:02](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.fcgu8did74z)). Daniely Luz Santos enfatizou que a IA é o assunto mais "mandatório possível" e o time precisa nascer com a nova versão do login já alinhada a esse caso de uso.
  - **Status da Recuperação de Contas** Pedro Correia perguntou a Henrique Luiz Sousa sobre o progresso da recuperação de contas na web. Henrique Luiz Sousa respondeu que Palomo está encarregada de desenhar a experiência e deve trazê-la para o time, mas ainda não há uma previsão de entrega. O time de *User Account* já está se preparando, olhando para o projeto de *account recover* e também para as melhorias em retentativa de conta trazidas pelo time de *formalization* ([00:07:17](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.b6diyzez2zbe)).
  - **Status da Migração de Dados** Henrique Luiz Sousa informou que as tarefas de migração em todos os projetos foram concluídas, incluindo as documentações. O time está validando o *script* de migração com a ideia de executar em uma amostra de 100 casos antes do alinhamento final. Eles fecharam as telas do *Green Care*, que já está redirecionando para o *backoffice* da *person*, e a migração deve ocorrer entre a semana atual e a próxima ([00:10:19](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.kwu5ylw01kpz)).
  - **Novos Projetos em Discussão: Cancelamento de Contas e Opt-Out** Eduardo Costa trouxe à tona o assunto de cancelamento de contas, que pode se integrar ao fluxo de anonimização de dados via *Personal data privacy* e, se priorizado, deve ser gerenciado pelo *User Account* ([00:11:34](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.ej3kt2ipmn4)). Henrique Luiz Sousa esclareceu que o fluxo definido de cancelamento de conta seria apenas a suspensão do login do usuário. A discussão também abordou a diferença entre cancelar a conta e fazer o *opt-out* da comunicação, sendo que o cancelamento de conta poderia incluir o não recebimento de comunicações, uma questão que seria validada com o time de *marketing*/CRM ([00:13:15](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.6smgsbr6fgvk)).
  - **Complexidade do Opt-Out de Comunicação** Daniely Luz Santos ressaltou que a questão de *opt-in/opt-out* é complexa e um problema crônico devido às múltiplas fontes de comunicação. Ela mencionou que há discussões filosóficas sobre se o *opt-out* deve se aplicar ao contato ou ao cadastro, considerando a mobilidade dos números de telefone ([00:14:38](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.f1er4sd3z3s5)). Daniely Luz Santos sugeriu que deveria haver uma gestão de consentimento em nível de aplicação e não de dados, como uma tabela de preferências para o usuário ([00:17:28](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.bsrxygm43bw9)). Eduardo Costa concordou que o *opt-out* de comunicação é o mais difícil de fazer, mesmo que o cancelamento de conta seja feito sem ele inicialmente.
  - **Impacto de Iniciativas Cross-Funcionais em User Account** Eduardo Costa levantou a preocupação de que grandes iniciativas como a esteira de cartão de crédito e a esteira simplificada de *auto equity* podem demandar ações do time de *User Account* ([00:20:00](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.smi6y697iluo)). Sérgio aprovou o desenvolvimento de uma esteira nova de *auto equity* simplificada, que será feita do zero e baseada na experiência contínua ([00:21:36](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.h9pikveu77c)). Daniely Luz Santos destacou a importância de acompanhar essas iniciativas, especialmente para garantir que os componentes de endereço e autenticação desenvolvidos pelo time já sejam mantidos no padrão ([00:22:44](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.i6gi8ucl85hj)).
  - **Implicações do Cartão de Crédito em User Account** Daniely Luz Santos e Eduardo Costa concordaram que a iniciativa do cartão de crédito, que será prioritariamente no aplicativo, aumentará a demanda por recuperação de conta ([00:23:58](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.4jovvs4abt9r)). Eduardo Costa destacou que, com a oferta de cartão e acesso a saldo, o requisito de disponibilidade do aplicativo se tornará mais vigoroso e crítico. Ele mencionou que a preocupação com a disponibilidade foi levantada internamente, e o Sérgio está à frente do projeto, mas o time de engenharia que o conduzirá ainda é incerto ([00:25:23](https://docs.google.com/document/d/1Pmg9TeK5R4muSoPUiX7H6GOqbW8gKoq6fbCjHXoex00/edit?ouid=108913238464406425154#heading=h.rm5pq54bi9ew)).

### Próximas etapas sugeridas

  - Henrique Luiz Sousa vai tentar entender se Palomo já tem uma previsão sobre quando conseguirão ter a nova experiência de recuperação de conta na web.
  - Henrique Luiz Sousa vai alinhar com o time no contexto de FINOPS e puxar um papo com operações para alinhar o fluxo de edição de dados do Green Care.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-TctkM9KqXPP6DjfVrhODxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 8 de dez. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Pedro Correia:** Bem, tudo ótimo, cara.  
**Henrique Luiz Sousa:** Pedro, bom dia. Tudo bem? Bom, e aí, como foi de férias?  
**Pedro Correia:** Foram muito boas. Pude viajar, descansei um pouco.  
**Henrique Luiz Sousa:** Bacana.  
**Pedro Correia:** Foi foi bom. Acho que cinco dias de férias são são bem bem boas assim.  
**Henrique Luiz Sousa:** Ah, já é um período legal que para descansar, né?  
**Eduardo Costa:** Olá,  
**Pedro Correia:** É, a gente podia ter mais vezes de cinco dias de férias, tinha tanto tempo assim.  
**Henrique Luiz Sousa:** Concordo. É, a gente pode dividir em três partes, né, a férias, as férias, né?  
**Pedro Correia:** É cinco. Eu acho que a outra tem que ser de 11 dias e não vou me lembrar.  
**Henrique Luiz Sousa:** Acho que tinha tem uma uma tem que ter mais que 14, não é? Um negócio assim.  
**Pedro Correia:** Eh, pode ser. Eu acho que eles devem fazer isso também para pessoa não ficar tirando 5 C 5 5 C 5 5 C C e daí pegar seis e cinco.  
**Henrique Luiz Sousa:** É.  
**Daniely Luz Santos:** Ja.  
**Pedro Correia:** Bom dia,  
**Henrique Luiz Sousa:** Bom dia, Yeah.  
**Eduardo Costa:** bom dia.  
**Daniely Luz Santos:** Oi, gente, eu posso trazer como foi a reunião de priorização com certe eh, foi muito boa.  
   
 

### 00:01:54

   
**Daniely Luz Santos:** Foi bem tranquilo. Eh, o o Forcano tava lá e ele tava com bastante dúvida de tentar entender. Então, acho que eu participei de duas reuniões com ele. Eu senti ele muito mais participativo nessa para tentar entender a visão da da person. Eh, a gente não precisou voltar em nenhuma discussão de porque que a porção existe, tipo, Sérgio tava muito confortável, muito tranquilo sobre isso. Eh, todas as iniciativas, eh, Kip the Light Zone, ele não questionou muito por conta, ele só falou sobre, é uma coisa que ele falou que também dater, não sei se ele falou em vários, mas, ah, o que que aqui poderia ser um atendimento N1 que não precisaria estar no time? Acho que depois vale ver se tem alguma coisa que a gente pode eh terceirizar ali de atendimento de de tickets, mas acho que hoje é bem pouco, né? Acho que não encaixa muito. Eh, ele falou e aí e a gente apresentou tudo. O que que ele falou de desafio? A gente apresentou que a gente tá falando de um single signol, eh, web app. E aí ele trouxe que ele quer app e WhatsApp. tem que funcionar pros três.  
   
 

### 00:03:08

   
**Daniely Luz Santos:** Eh, eles ele inclusive trouxe a questão de ligação também, que hoje a gente não tem uma forma de verificação de identidade. Aí se misturou um pouco com verificação de identidade barra eh uma visão de de login mesmo próprio. Eh, ele pediu pra gente pensar em como fazer isso por conta de IA conversacional, né? A gente tá evoluindo, a gente quer botar IA para vender eh os o os financiamentos, os empréstimos e aí ele quer que a gente tenha uma forma segura de fazer esse esse login WhatsApp, por isso que surgiu esse assunto. Pode falar, Edu.  
**Eduardo Costa:** É, sobre esse assunto, tem uma uma trad aqui que a Ana Lô abriu com algumas pessoas. Eu acho que é sobre esse mesmo tema, porque como a ideia é investir bastante nesses fluxos via WhatsApp e agentes de e tudo mais, eh, precisaria ter alguma camada para verificar se a pessoa ali que tá ou a pessoa, a gente de fato, ela ela pode de fato alterar dados ou fazer ações em nome da pessoa. E aí ela ela comentou uma funcionalidade, né, que a gente vê em outras empresas, aonde é como se fosse uma identidade de sessão, né? Você sorteia perguntas, dentro dessas perguntas, algumas precisam ser exatamente corretas, do tipo CPF, outras podem ser por aproximação, como nome de pai e tudo mais.  
   
 

### 00:04:47

   
**Eduardo Costa:** Então, seriam algumas perguntas que a pessoa a pessoa iria responder e aí se atingisse o score, ele meio que teria um uma sessão válida. Só que tem várias preocupações que a gente tem que pensar, né? Então, eh, a gente teria que garantir que uma vez que a gente valide essa origem, a gente só conceda as próximas ações para essa mesma origem. Então, teria que pensar, acho que desde P, fingerprint e coisas nesse sentido para garantir que é do mesmo lugar, né? além de todo esse mecanismo de controlar as perguntas e tudo mais. Eh, e eu acho que isso também tem relação com uma conversa que a gente teve há um tempo atrás sobre eh ter alguma política, algo nesse sentido, que dependendo da ação que fosse necessário fazer, a gente precisaria fazer uma validação política ou não, isso ia gerar uma sessão válida. Então, acho que tá tudo relacionado mais ou menos a isso, né? M.  
**Daniely Luz Santos:** Sim, sim. Inclusive eu falei para ele, né, ele tava falando a questão de de cadastro, de quanto a gente confia naquele cadastro. Eh, nessa visão, né, de pá, se eu vou usar os dados da pessoa, preciso saber se eles são confiáveis, né? E aí, eh, ele, a gente, eu mencionei a questão do score, que a gente já vem falando, né, de ter o score daquele cadastro.  
   
 

### 00:06:02

   
**Daniely Luz Santos:** E aí ele concordou, falou: "Ah, é bem nesse caminho mesmo, acho acho que a gente tá um pouco mais longe do score", mas foi bem nessa linha. Foi uma reunião muito boa. Acho que é uma das melhores que a gente teve com Sérgia. Eh, foi 30 minutos, então já ajuda bastante, né? não foi menor, mas eh ele trouxe mais isso. O Aurélio falou para ele que a gente não tem uma resposta pronta para isso, que a gente vai estudar em como qual a melhor forma de fazer, mas ele comprou todo o planejamento, a parte de ter uma iniciativa nossa de construir novos componentes, né, tipo a componente de endereço que hoje tá em benefícios a gente trazer para cá como exemplo. Eh, o Forcano questionou sobre se a gente começar a comparizar demais, não vai gerar eh delay pros times de de desenvolvimento. E a Aurélio trouxe, explicando para ele, que são componentes que já existem e no caso, a gente vai, na verdade, eh, tornar mais rápido para eles. Eles só não precisam eh se preocupar com essa parte. Acho que é isso, gente, assim, dos grandes pontos. Eh, e tá super ligada a essa tradí a Nalu puxou.  
   
 

### 00:07:17

   
**Daniely Luz Santos:** Acho que a gente depois pode fazer um papo sobre essa questão para para conseguir pensar numa solução e a gente já nascer com a nova versão do login, já nascer considerando esse caso, porque eh não sei se vocês também foram impactados, mas a é a palavra que eu mais escutei no que agora é o mais mandatório possível. Acho que eu nunca escutei tanto assim, principalmente a conversacional. Então acho que a gente precisa tá alinhado com isso.  
**Eduardo Costa:** É, parece que vai vir vai vir bem forte no tipo qualquer iniciativa que for feita, se de alguma forma não tiver uso ou algum desenvolvimento adicional para ter mais IA, vai ser questionado.  
**Daniely Luz Santos:** Vai, vai. Acho que do meu lado assim de grandes novidades. Pedro, bem-vindo de volta.  
**Pedro Correia:** Obrigado. Eh, ô Henrique, como que ficaram as conversas lá de recuperação de conto na web?  
**Henrique Luiz Sousa:** na a gente teve um papo com o Pedro e com alguém de eh Palomo.  
**Pedro Correia:** Falou, mano.  
**Henrique Luiz Sousa:** Isso e eh ela vai desenhar a experiência para trazer pro time, né? Então tá, tá meio que do lado deles. E eu já pedi pro pros meninos começarem a dar uma olhada também, baixar o projeto aqui de account recover, entender um pouco melhor pra gente já tá meio preparado.  
   
 

### 00:08:59

   
**Henrique Luiz Sousa:** Inclusive a gente tem alguns cards ali, alguns temas que a o time de formalization trouxe eh de melhorias ali no momento de contar retentativa do do das da recuperação de contas. alguns problemas que eles têm pego que a gente pode começar a olhar também. E aí eu vou vou abrir pro time já puxar algum algum ajuste nisso para já tá familiarizado também com o projeto.  
**Pedro Correia:** Muito bom. Mas a gente tem alguma expectativa de quando a gente vai conseguir ter essa essa nova experiência?  
**Henrique Luiz Sousa:** Então, ela ficou de puxar esse tema, né? Eh, não sei se nessa semana ou na próxima. Depois eu vou vou tentar entender um pouquinho mais se ela já tem uma previsão, mas não trouxe até então não.  
**Pedro Correia:** Bom, é, eu acho que vale a pena só a gente ficar próximo desse tema e por favor faça isso para a gente não perder de vista quando que ela vai entregar e e assim assim por diante, tá?  
**Henrique Luiz Sousa:** Uhum.  
**Pedro Correia:** Por favor.  
**Henrique Luiz Sousa:** Beleza.  
**Pedro Correia:** E também aproveitando como que ficou as conversas de eh as migrações que a gente tá fazendo, qual quer a gente tá, com onde a gente tá. Você consegue dar só um status para mim, por favor?  
**Henrique Luiz Sousa:** Uhum. Eh, boa.  
   
 

### 00:10:19

   
**Henrique Luiz Sousa:** A gente fechou já a as tarefas que que tinha, né, em todos os projetos e o time tava Aham.  
**Pedro Correia:** Todos estress.  
**Henrique Luiz Sousa:** E tem, ah, fechamos até as documentações agora, né?  
**Pedro Correia:** Parabéns,  
**Henrique Luiz Sousa:** Acho que tá, já estão todas concluídas. O, e o time tá validando o script que a gente vai fazer de migração. A ideia é pegar uma amostra de uns 100 casos ali, executar ela, validar o se tá tudo bem e a gente já e alinhando a a migração. A gente fechou também aquela as telas do Green Care, né? Então, Green Care Instaging já tá redirecionando pro backoffice de person de migração. Eh, eu vou alinhar com eles ali no contexto de FINOPS e já puxar um papo também com operações para alinhar o fluxo de edição de dados do Green Care.  
**Pedro Correia:** E daí a ideia é fazer essa migração essa semana ou a próxima semana?  
**Henrique Luiz Sousa:** É, eu vou combinar com eles, mas a ideia já é e assim que o time liberar o script, a gente já planejar uma data entre essa e a próxima semana mesmo.  
**Pedro Correia:** Tá? E daí nesse meio tempo da gente fazer as migrações, talvez seja essa próxima semana, finalzinho do ano e começar recuperação de conta, a gente ficaria olhando pra parte de monitoramento, tá bom?  
   
 

### 00:11:34

   
**Henrique Luiz Sousa:** Uhum. A gente tem a parte de monitoramento, tem aquele teste de carga também que que a gente tá puxando e e tem alguns algumas tarefinhas de account recovery.  
**Pedro Correia:** Excelente.  
**Eduardo Costa:** É, e além do entendimento que o time vai precisar fazer sobre o account recovery, eh, tem um outro assunto, né, que a gente teve na semana passada que é sobre o processo de cancelamento de conta, eh, que também acho que vai demandar do time conhecimento em mais coisas. Então, hoje a gente tem lá um fluxo de anonimização de dados que ele ele ele chega por um componente lá que é o personal data privacy e um possível fluxo de cancelamento de conta, ele também chegaria por esse mesmo fluxo, né? Eh, lembrando que a diferença é que a gente não anonizaria o dado, a gente só cancelaria a conta, digamos assim. Mas pelo que eu entendi, esse componente do Personal data privacy ou pelo menos esse desenvolvimento de cancelamento de contas, se de fato for priorizado, isso também entraria aqui em user account. Então, seria um contexto novo aí pro time ter eh e também conhecer um pouco mais como funciona. Tá no mudo.  
**Pedro Correia:** Desculpa, é botei de férias já esqueci para não trabalhar. Eh, esse assunto de cancelamento de conta do é aquele fórum lá da pessoal de esqueci de legal.  
   
 

### 00:13:15

   
**Henrique Luiz Sousa:** Liga, é ele mesmo, né?  
**Eduardo Costa:** É, eu participei desse encontro, mas o Henrique tá participando de todos, né?  
**Pedro Correia:** Eu lembro que ficou, a gente ainda não tinha setado expectativa de puxar isso nessa última persona.  
**Eduardo Costa:** Acho que ele tem mais contexto também. Uhum.  
**Henrique Luiz Sousa:** Sim, sim. Nós falamos aí ficou definido que o o fluxo de cancelamento de conta ia só suspender o login do usuário, né? E aí desenrolar.  
**Pedro Correia:** Nossa, vai ser bem mais fácil, então.  
**Henrique Luiz Sousa:** Uhum.  
**Pedro Correia:** E a gente ainda vai continuar mandando mensagem para eles.  
**Henrique Luiz Sousa:** Então, a gente abordou esse tema, né, sobre o optout e aí acho que ele ele teria a opção de ter ainda o continuar recebendo ou não, né?  
**Eduardo Costa:** É, é que assim, tava muito uma discussão sobre algumas pessoas, a gente tava pensando muito só no cliente, ou seja, quando você fala que você quer cancelar sua conta, você quer tirar todo o relacionamento com a empresa, inclusive comunicação e tudo mais. Eh, só que também o pessoal tava olhando do ponto de vista da empresa, que é importante a gente ainda ter essa possibilidade de impactar ele via comunicação. Eh, aí tavam surgindo algumas ideias também do tipo, às vezes a pessoa só não quer mais receber comunicação e como ela não tem opção, ela acaba cancelando a conta.  
   
 

### 00:14:38

   
**Eduardo Costa:** Então, a ideia seria ter as duas opções do tipo, eu posso só desmarcar lá para fazer um opt de comunicação e ou a parte de cancelamento de conta, que além da comunicação, eu também não conseguiria fazer mais nenhum  
**Pedro Correia:** Mhm.  
**Eduardo Costa:** login no app, etc. Mas o pessoal ficou de conversar também com o time de eh acho que o time de marketing, né, de CRM de forma geral, para ver se faz sentido essa opção de uma vez que eu cancele a conta, eu  
**Henrique Luiz Sousa:** Market.  
**Eduardo Costa:** cancelo também o a parte de comunicação. Do ponto de vista do cliente, para mim o que faz sentido, mas pessoal só vai validar com com ess com essa área que vai ser bastante impactada, né? M. É, e a ilusão, né, do tipo, não, a gente ainda vai eh eh poder mandar mensagem para ele, mas às vezes até pior, né, porque a pessoa vai ficar tipo, é, então  
**Daniely Luz Santos:** Essa é uma dúvida sobre essa parte, porque eu lembro de um problema crônico que a gente tinha de opt in opt out aqui. Acho que o Pedro foi baixar o som dele. Mas hoje a gente, se a gente fizer nesse cenário o optout, foi baixar o som, né, Fedro? Pode falar. Foi mutar e desligou.  
   
 

### 00:15:59

   
**Daniely Luz Santos:** tá rodando longe.  
**Pedro Correia:** É, tá difícil aqui ainda.  
**Daniely Luz Santos:** Tranquilo. Minha dúvida é eh se a gente hoje a gente tem alguma integração com a Brazy para isso refletir lá na Brazy, essa opchout e communication.  
**Eduardo Costa:** Acho que a gente não chegou a detalhar, mas eh eu acho que seria o maior desafio dessa iniciativa seria o outção, né?  
**Henrique Luiz Sousa:** M.  
**Eduardo Costa:** Porque acho que a pessoa que tava de ligo, ela até comentou, né, que o time lá de marketing RM, eles tem uma planilha que tem um monte de dados de pessoa e eu não sei como essa planilha alimentada. Então, eh, enfim, acho que tem muitas fontes diferentes, né, nessa parte de comunicação. Teria que estudar. M.  
**Daniely Luz Santos:** A gente tem um MD de opt in opt out que nasce e morre todo quarto assim, tipo, toda vez alguém pede e a gente desiste porque vocês precisam desenhar a solução primeiro, assim. Então, acho que só trazendo esse ponto, porque é muito complexo e tem algumas discussões mais filosóficas que são sobre o team vale pro pro contato ou pro cadastro optout, né? na verdade que tinha algumas discussões que o pessoal queria fazer, tipo, ah, se a pessoa tem dois contatos, ela pediu opt out de um contato, o outro continua ativo.  
   
 

### 00:17:28

   
**Daniely Luz Santos:** E aí tem as questões de mobilidade de telefone também, que a pessoa pode ter um telefone agora, depois ela troca de telefone e esse telefone dela antigo vai para outra pessoa. Então acho que tem umas camadas ali de filosofia que precisam ser primeiro azeitada, assim, que pra gente na época era bem complexo. Eu não acho que o MDM tem que tocar o aptin opt não tá gente? Acho que tem que ser uma aplicação. Inclusive se a person pegar, acho que faz mais sentido ter uma gestão de de oput. Acho que seria super importante.  
**Eduardo Costa:** É algo, na semana passada teve uma apresentação do Hend sobre a nova plataforma de comunicação lá Iris, né? E teve até uma pergunta sobre isso, porque lá eles têm uma entidade de contato que acho que é o individuals, né? E são e meio que lá tem toda esse fluxo de contato. Não sei se tem alguma ideia de opt in opt out. E até perguntaram se isso não deveria estar em persons para ficar centralizado e tudo mais. Então tá.  
**Daniely Luz Santos:** indivíduos é uma cópia de person, né? Tipo, a ideia, se você pegar o por que que ela nasceu, ela nasce para criar um cadastro centralizado de pessoas. Tipo, ela é bem uma cópia.  
   
 

### 00:18:42

   
**Daniely Luz Santos:** Até semana passada o pessoal tava me perguntou se me procuraram para saber, tipo, ah, indivíduos ou person, mas ali tinha alguns atributos mais específicos de communication.  
**Henrique Luiz Sousa:** Acho que o OPT em Optelado ao cadastro mesmo da pessoa, do dos contatos dela. Inclusive, ela deveria ter uma tela para falar eh eu quero receber eh e-mail marketing, eu quero receber comunicação, quero receber via e-mail, via celular, de repente até uma tabelinha ali para ela marcar os checkbox do que que ela  
**Daniely Luz Santos:** gestão de dados, né? Preferências, né?  
**Henrique Luiz Sousa:** quer.  
**Daniely Luz Santos:** as preferências.  
**Henrique Luiz Sousa:** É.  
**Daniely Luz Santos:** A gente não tem nada disso aqui hoje, tipo, e eu acho que deveria ser numa visão, não de dados, né?  
**Henrique Luiz Sousa:** Угуm.  
**Daniely Luz Santos:** deveria ser uma visão de aplicação mesmo, a gente ter uma gestão de eh a gente tinha até um nome na época que começou a ser discutido isso que a gente falava que era gestão de consentimento, assim, tipo, a gente ter isso tudo no lugar estruturado para ter uma gestão de consentimento.  
**Eduardo Costa:** É bom, mas vamos ver como desenrola. Eh, eu já tava imaginando isso. Se a gente quiser mesmo avançar em opchout de comunicação, é o mais difícil de fazer.  
   
 

### 00:20:00

   
**Eduardo Costa:** Às vezes o pessoal vai querer começar com cancelamento, sem fazer opt, mas acho que vai gerar mais fricção pro cliente. Mas enfim. Eh, aí, tipo, esse fluxo de fato de receber o pedido de cancelamento, validar se ele pode seguir ou não, eh, é em uma aplicação que hoje já existe. E a ideia era que user account começasse a olhar para isso. Account não precisaria desenvolver a parte de cancelar de fato a conta, né? Mexer lá no sistema de authentication. Isso seria o time de segurança. Mas eu acho que toda jornada ali de orquestrar, de confirmar se pode ou não e etc, eh acho que seria um fluxo para user account começar a olhar, mas eu também tenho dúvida do quanto isso tá em termos de priorização ou tá mais quente, enfim. Ok. Mas é mais de um dos assuntos aí na mesa. Aí eu fico pensando também que eh em que um vai ter iniciativas grandes e acho que de certa forma cross. Eu não sei se algumas dessas iniciativas pode acabar demandando eh iniciativas aqui. Então, por exemplo, vai ter a demanda de eh cartão de crédito que vai envolver uma estrutura nova e a esteira de auto. é bem possível que vai ter de fato uma iniciativa que lá em Autoec o pessoal vai desenvolver um fluxo novo, né, do tipo uma esteira simplificada e nova também.  
   
 

### 00:21:36

   
**Eduardo Costa:** Aí eu acho que conforme a gente vai participando dessas conversas assim muito por cima, só a gente tentar ver se algo pode impactar aqui do nosso lado, né? Eh, por ex Uhum.  
**Daniely Luz Santos:** Bem lembrado do teve autoe equity também na nova versão, né? Aprovado pelo Sérgio.  
**Eduardo Costa:** É, é. Falaram que foi tão bom o monográfico que ele até perguntou do tipo, por que que a gente não faz o mesmo para home? Aí, aí eu acho que se todo mundo já sabe que vai ser um desafio em alto, né, fazer esteira nova simplificada, acho que talvez fosse ainda mais difícil, mas eh acho que poderia ser em seguida, né?  
**Daniely Luz Santos:** Caraca.  
**Eduardo Costa:** Porque, por exemplo, uma das ideias que a gente vir fala é a questão do componente lá de autenticação, login, ATP, ser extra de benefícios e virar um componente e faria até parte de user account. Aí eu não sei se isso já seria algo a ser usado em uma dessas iniciativas e poderia pingar na gente. Enfim, acho que mais pra gente ficar de olho, né?  
**Daniely Luz Santos:** Eu acho que é importante a gente ir acompanhando o que que eles estão pensando ali, porque a gente trouxe essa iniciativa, né, da parte componentes, tá?  
**Eduardo Costa:** Угуm.  
   
 

### 00:22:44

   
**Daniely Luz Santos:** Eh, integrado endereços e autenticação, né? Então, talvez a gente trazer essas duas coisas prioritárias, se eles forem já utilizar, a gente já manter no padrão.  
**Pedro Correia:** O que que foi bom com MPT ali, Dr. Que? Não entendi. De alta.  
**Eduardo Costa:** é que eu acho que de fato vai rolar, né, o pessoal a partir de que um construir uma eh uma esteira nova de auto simplificada e ela vai ser feita do zero na parte de engenharia, né? Então eles vão começar pelos clientes que têm maior isenção, que é mais simples, tal.  
**Pedro Correia:** Угу.  
**Eduardo Costa:** Eh, pelo que eu entendi, eles vão basear muito no experiência contínua igual e benefício, sabe? Step passo a passo assim e tudo mais. Eh, e e tinha essa dúvida, né, se de fato isso iria paraa frente ou não, porque ia ter um monográfico e foi bem positivo. Aí eu comentei que o Sérgio falou até do tipo: "Ah, eu gostei da ideia, a gente deveria fazer o mesmo para home", inclusive, sabe? Tentar refazer a esteira, tentar refazer os sistemas usando plataforma e tudo mais. Eh, mas acho acho que isso seria lá paraa frente depois de ter um caso funcionando em alto ali, né?  
   
 

### 00:23:58

   
**Pedro Correia:** M.  
**Eduardo Costa:** Então, acho que provavelmente vai rolar e o cartão de crédito também tá priorizado e vai rolar. Então, eh, eu lembro de uma outra iniciativa grande que é reestruturação, que eu acho que também tá no radar aí, tal, mas a Analu disse que talvez Q1 poderia ser usado em reestruturação meio que para investir alguns componentes de base para em Q2 de fato construir ali um fluxo que impactasse os clientes. Mas também é mais um exemplo aí de iniciativa muito grande aí. Eu não sei qual delas pode impactar aqui em user account.  
**Pedro Correia:** Так. Go\!  
**Daniely Luz Santos:** Acho que principalmente recuperação de conta quando a gente fala de cartão de crédito, né? Porque a gente passa a ter um cliente que vai querer acompanhar no app e vai ser prior vai ser só no app, né? ou Eduarda, pelo que eu lembro daquela reunião que a gente teve, vai ser só no app, então a gente com esses dados de recuperação, né, acho que é bom a gente estar acompanhando, porque acho que esse vai impactar  
**Eduardo Costa:** É sim.  
**Daniely Luz Santos:** diretamente a demanda, né, aumentar a demanda de recuperação. No.  
**Eduardo Costa:** Sim, inclusive isso do cartão de crédito é até uma preocupação, porque assim, hoje o que a gente tem no aplicativo eh é importante, mas não é algo extremamente crítico.  
   
 

### 00:25:23

   
**Eduardo Costa:** Então, em termos de disponibilidade, se o app fica ali um fora algum tempinho, beleza, né? Agora, a partir momento que você oferece um cartão, que a pessoa tem acesso a saldo, etc, etc. Tipo, acho que tem um requisito mais vigoroso de disponibilidade, né?  
**Daniely Luz Santos:** Sì.  
**Pedro Correia:** Pô, espero que as pessoas estejam cogitando isso daí, cara.  
**Daniely Luz Santos:** Tem uns desafios.  
**Eduardo Costa:** Não tava. Teve uma reunião que o Zanão comentou sobre isso, tipo uma preocupação de cara que ele passou a ter assim, mas o pessoal ainda tá olhando os fornecedores para fazer essa parceria de cartão.  
**Pedro Correia:** Ah, que bom.  
**Eduardo Costa:** Não sei também qual seria o time que vai cuidar disso, né? Eu sei de algumas pessoas, mas mas vai acontecer.  
**Pedro Correia:** Cara, você pode cuidar disso.  
**Eduardo Costa:** Eu não, pô.  
**Daniely Luz Santos:** Vai lá, Ed.  
**Eduardo Costa:** Eu sei que o eu sei que o Sérgio, que é o príncipe de benefícios, ele tá muito participando disso, até escolha de fornecedor, então acho que ele vai tá à frente desse projeto, mas eu não sei assim qual time que vai conduzir isso, né? Porque é algo vai ter uma coisa totalmente nova que é essa integração com fornecedor de cartão. Eu sei que o time de vai est muito presente, né, para desenvolver a experiência. Mas tem a questão também da bu impactada, né? Porque pelo que eu entendi, vão ser clientes de auto equity. Aí eu não sei se é first low, se é top, se é na esteira antiga, nova que vai fazer. Então tem muita dúvida aí.  
**Pedro Correia:** A Dani tá por dentro, não a é a Dani Borges.  
**Daniely Luz Santos:** Oi. Cre Dani B. Só preciso de ir paraa próxima.  
   
 

### A transcrição foi encerrada após 00:27:29

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
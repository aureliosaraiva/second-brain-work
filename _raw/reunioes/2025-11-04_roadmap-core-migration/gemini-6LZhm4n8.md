# ð Anotações  

 4 de nov. de 2025

## Roadmap Core Migration

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Roadmap Core Migration](https://www.google.com/calendar/event?eid=MTUzcm1wdHRzbzllN24zYnI2ZXZvaWEzZmcgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.46o9txqtcd7c) 

  

### Resumo

Ronaldo Dias apresentou a estimativa de esforço de 8 a 10 semanas para o trabalho de "Person", classificando-o como de alto impacto e já em andamento, e mapeou o esforço dos componentes de migração "Documents", "Assets" e "LAAP", sendo este último considerado muito complexo para o cenário atual. A recomendação estratégica de Ronaldo, a "Proposta Dois", é focar em "Person" e "Assets", com a sugestão de realocar pessoas do *Auto Foundation* para "Assets", enquanto o time de *Core Migration* se concentra em "Person", visando evitar o risco de extensão do cronograma. Aurélio Saraiva e Ronaldo concordaram sobre a complexidade da migração de "LAAP" em comparação com "Person", e Eduardo Maçan expressou preocupação com a dificuldade da migração de dados necessária para a criação de uma nova estrutura estável, levando Aurélio a levantar a alternativa de reestruturar totalmente o produto com uma nova solução sem migração.

### Detalhes

  - **Status da Reunião e Participação** Eduardo Maçan mencionou que Aurélio Saraiva estava prestes a entrar na reunião. Ronaldo Dias informou que Eduardo estava de férias, e Igor, da Red Head Produtos, foi convidado como opcional e poderia participar para se inteirar dos próximos passos ([00:00:00](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.b4i9nz3utl8z)). Ronaldo planejou uma reunião de acompanhamento com Igor à tarde para alinhar as discussões, caso este não comparecesse ([00:02:14](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.4fzavzxpsggm)).
  - **Estimativa e Foco Inicial do Trabalho** Ronaldo apresentou uma estimativa inicial do time de 8 a 10 semanas de esforço para o trabalho de "Person". Ele categorizou "Person" como tendo um impacto alto e já está em andamento e estimado. Ronaldo mencionou estar pressionando a equipe para reduzir o tempo para "oito ou menos" ([00:03:29](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.vkqqympmhdcw)).
  - **Mapeamento de Esforço e Impacto em Outros Componentes** Ronaldo mapeou outros componentes de migração, classificando "Documents" como baixo esforço e baixo impacto. O esforço de "Assets" foi classificado como médio, pois já está parcialmente migrado para "Autofin", o que teoricamente facilitaria a migração para a plataforma ([00:04:40](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.2bgw458u5wh)). "LAAP" foi considerado de esforço maior e impacto grande, mas complexo de migrar devido a diferentes tipos de dados e pontos de atualização ([00:06:06](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.zhnep2n6r8do)).
  - **Recomendação de Estratégia de Migração** O cenário ideal seria seguir o plano original e focar em "Person" ([00:06:06](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.zhnep2n6r8do)). No entanto, Ronaldo sugeriu que os *stakeholders* provavelmente não aceitariam focar em um único tema, levando-o a explorar cenários de atacar dois ou três temas ([00:07:21](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.y48u6xusvrqv)). A recomendação de Ronaldo é a "Proposta Dois": focar em "Person" (impacto mais alto) e em "Assets" (esforço médio com impacto mais alto do que "Documents") ([00:08:22](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.xqxvpi1iuh2d)). Ronaldo considera "LAAP" muito complexa para ser encaixada em qualquer cenário atual ([00:09:44](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.di4995yqwwj2)).
  - **Discussão sobre a Complexidade de LAAP vs. Person** Aurélio e Ronaldo concordaram que a migração de "LAAP" é muito mais complexa do que "Person", com Aurélio sugerindo que "Person" seria "M" em comparação com "LAAP" ([00:12:11](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.v1d8ac8itmmp)). Aurélio destacou que "LAAP" possui muitas propriedades com significado incerto, dados diferentes e nomenclaturas conflitantes, o que demandaria maior esforço de refinamento e *deparas* ([00:13:24](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.y1fc0y9u1zbs)). Aurélio sugeriu uma ordem de complexidade: *Documents*, *Assets*, *Person*, *Lo Application* ([00:15:43](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.ylw98t9559k0)).
  - **Preocupações com Migração e Time Extension** Eduardo expressou desconforto com a dificuldade na migração de dados, mencionando que a simplificação para a engenharia e a criação de uma nova estrutura mais estável dependem da migração de dados ([00:15:43](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.ylw98t9559k0)) ([00:18:43](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.3bzxmb9z70uv)). Aurélio e Ronaldo concordaram que o refinamento dos outros componentes (como "LAAP") envolve um tempo considerável de *spike* para desbravar o código e entender os *deparas* ([00:17:38](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.82jux1a6c5zl)).
  - **Situação Atual e Proposta de Alocação de Recursos** Eduardo resumiu o *status* atual como a Proposta Dois (Person + Assets). Para minimizar o risco de estender o cronograma para janeiro, Ronaldo propôs reduzir a capacidade ou até mesmo pausar o trabalho em *Auto Foundation* e realocar duas ou três pessoas para focar em "Assets", enquanto o time de *Core Migration* foca em "Person" ([00:20:31](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.4gqmmc94ir1l)). Aurélio mencionou que as outras equipes que focam na redução de fricções estão fazendo melhorias superficiais (*Queen*) ([00:23:48](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.bsdl5y5dg5b5)).
  - **Alternativa de Reestruturação Total do Produto** Aurélio levantou a possibilidade de redefinir completamente a estratégia, focando em uma solução nova sem migração, tal como o ocorrido com o "Consignado" ([00:27:37](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.j1jdelffa9fs)). Eles discutiram que criar um produto de *Auto* novo envolveria menos preocupações com a migração e as integrações legadas, embora fosse mais ousado e perceptível para o negócio ([00:28:53](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.cp653z23t7j7)). Aurélio sugeriu que as mudanças em uma nova plataforma de *Loan Application* poderiam ser tratadas sem conflito com o *core* através da criação de um novo tipo de produto usando um *Enum* ([00:31:12](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.13y6i17ab62h)).
  - **Esforços Atuais de Core Migration e Auto Foundation** Ronaldo detalhou que a *Core Migration* está finalizando a estrutura inicial e a parte de *CCB*, e está atualmente trabalhando nas entidades relacionadas ao *BKF* ([00:33:34](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.j95s4iw4t4jt)). Eles também estão trabalhando em otimizações e o início da parte de "Análises" ([00:33:34](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.j95s4iw4t4jt)). Em *Auto Foundation*, a criação do *lead* está sendo finalizada neste *sprint*, com a sequência focada na migração dos próximos casos, que seria um trabalho mais manual ([00:36:04](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.909eontwovp7)).
  - **Desafios da Paralelização de Esforços** Ronaldo expressou receio em solicitar mais pessoas, temendo que isso levasse ao problema de "nove mulheres fazendo um bebê em um mês". Ele também alertou que trazer mais pessoas para o processo de mapeamento, que está sendo feito "on the go", só resultaria em mais gente para entender a complexidade do *core* ([00:26:30](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.iflsrkf6k0yc)). A mistura de dados entre as entidades tornaria a alocação de mais pessoas ineficiente, pois resultaria em muita gente trabalhando no mesmo lugar, sem a clareza mapeada do restante do trabalho ([00:37:18](https://docs.google.com/document/d/1D25teoMtFUCGFWBYN8hsAmrt7hfww2iKQy36LZhm4n8/edit?ouid=108913238464406425154#heading=h.bbytt0o0tewk)).

### Próximas etapas sugeridas

  - Ronaldo Dias irá atualizar o slide para refletir a complexidade como P, M, G, e GG e compartilhar a apresentação com Eduardo Maçan.
  - Ronaldo Dias irá tentar materializar a ideia de (1) focar em person e o restante ser mais disruptivo e (2) a ideia de abandonar a estratégia atual para refazer o produto de 'auto'.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=JwbjnZbQFjQLu6r4ue1KDxISOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 4 de nov. de 2025

## Roadmap Core Migration - Transcrição

### 00:00:00

   
**Eduardo Maçan:** Um minutinho que já o Aurélio entra aqui. Tava conversando com ele agora mexindo a minha agenda para Oi. Comecei às 8. Não, tranquilo.  
**Ronaldo Dias:** madrugou, então? Hoje você madrugou. Eita\!  
**Aurelio Saraiva:** E aí, desculpa ali, tive que telefone?  
**Eduardo Maçan:** Eh, eu falei e eu falei que eu ia pegar uma água. Eu v ver, tá tava tão eh com a cabeça na na nossa discussão que eu fui, enchi a garrafinha de água antiga e esqueci de pegar a nova. Vou pegar lá e já volto.  
**Ronaldo Dias:** Bom dia, Aurélio.  
**Aurelio Saraiva:** E aí, Ronaldo? Bom dia.  
**Ronaldo Dias:** Bom dia. Beleza.  
**Aurelio Saraiva:** Beleza.  
**Ronaldo Dias:** Dá um minutinho pro Exatamente.  
**Aurelio Saraiva:** Aí, mais um mais um dia falando de cola.  
**Ronaldo Dias:** Eu ia pôr o Edu também, mas o Edu tá de férias essa semana, então vai ser só a gente. Eu comentei com o Igor e ele perguntou se podia participar também. Coloquei ele de opcional, não sei se ele vem ou não. Pode ser que ele apareça aí também.  
**Aurelio Saraiva:** Qual?  
   
 

### 00:01:13

   
**Aurelio Saraiva:** Qual?  
**Ronaldo Dias:** Igor red head produtos.  
**Aurelio Saraiva:** Ah, tá. Oliveira, né?  
**Ronaldo Dias:** Isso coloquei de opcional.  
**Eduardo Maçan:** Ah, você colocou ali na na no invite também.  
**Ronaldo Dias:** Eu comentei com ele que a gente ia ter essa conversa aqui. Aí ele tava querendo tá tá mais a par do dos dos próximos passos. Aí ele perguntou se podia participar. Eu coloquei de de opcional ali. Ele falou que talvez participava aquele horário. Acho que ele achava que conseguiria participar.  
**Eduardo Maçan:** Pelo horário, ele achava que conseguiria ou não conseguiria? Acho legal ele ele participar.  
**Ronaldo Dias:** É, então ele achava que conseguiria, então não sei se ele vem ou não, tá? Não, não deu certeza.  
**Eduardo Maçan:** mandar uma mensagem, mandar uma mensagem para ele, porque ontem a gente conversou no final da tarde, eu comentei que a gente teria esse papo também com o grupo. Ah, bom, ele ainda não tá verdinho no slack.  
**Aurelio Saraiva:** É, o verdinho não é sinônimo de online, né? Porque o meu tá 100% verdinho em todo momento, até de férias.  
   
 

### 00:02:14

   
**Eduardo Maçan:** É, é.  
**Aurelio Saraiva:** Até de férias falar verdinho, tá no celular, fica 100% online.  
**Ronaldo Dias:** É pelo celular, né? O celular fica, né?  
**Eduardo Maçan:** Mandei um ping para ele aqui pelo pelo Slack.  
**Ronaldo Dias:** Vamos lá. Mas acho que a gente de qualquer forma dá pra gente ir começando.  
**Eduardo Maçan:** Vamos lá.  
**Ronaldo Dias:** Se ele chegar aí ele acompanha, senão depois eu dou uma repassada. Eu tenho one ano com ele. Hoje à tarde, então dá para dar uma repassada com ele também. Hoje às 2:30 eu tenho um papo com ele, já dá para dar uma alinhada no que a gente conversou aqui. Eh, eu montei uma apresentação, gente, bastante simples, tá? É só para ter um plano de fundo a gente discutir, tá?  
**Aurelio Saraiva:** Aí, ó, mais alguém que tem monitor screen?  
**Ronaldo Dias:** Exato. Não, o screen é vida, né? Só que a minha máquina tem um problema. Vocês me digam se eu tô passando um slide aí para vocês. Passou ou eu tô na tela anterior ainda?  
**Eduardo Maçan:** Tá na tela.  
**Aurelio Saraiva:** Tá na forma CR tela de boas-vindas aí, ó.  
   
 

### 00:03:29

   
**Ronaldo Dias:** É, eu não sei o que acontece com a minha máquina.  
**Aurelio Saraiva:** Passou.  
**Ronaldo Dias:** Eu tô compartilhando a tela inteira. Mesmo assim ele ele não avança os slides quando eu passo o slide. Uma loucura do da minha máquina.  
**Aurelio Saraiva:** Ah, vou deixa eu ver.  
**Ronaldo Dias:** Boa, gente. Aqui eu peguei eh o time estimou a o trabalho de person, né? Eh, considerando ali os três devs que a gente tem cor migration, tá? E o esforço ficou de 8 a 10 semanas, tá? Então aqui uma margem aí de estimativa, né?  
**Eduardo Maçan:** meses.  
**Ronaldo Dias:** Então que que eu tô fazendo já aqui, né? Dado que guideline, pô, vamos fazer mais, né? Já entramos no modo que eu tô puxando o time um pouco mais para ser oito ou menos, tá? Mas aqui é a estimativa inicial foi essa, tá? de esforço, tá? Eh, então eu meio que classifiquei aqui o esforço, né, considerando ali os três devs que a gente tem ali, o impacto. Eu, na minha opinião, person que terem um impacto mais alto aqui, senão mais alto, né, da gente entregar e algumas observações. Então, esse aqui já tá iniciado, já tá estimado pelo time, tá?  
   
 

### 00:04:40

   
**Ronaldo Dias:** Aí eu saí mapeando alguns outros, tá? Então, até com descobertas que eu fui tendo aí com o pessoal. Então, eh, documents a gente já tinha conversado antes, então o esforço a gente tem de que é baixo, tem basicamente três entidades no core que representam essa parte de documentos. Então, comparado com os outros é um esforço menor, mas o impacto a gente sabe que é baixo, né? Então, foi até o que eu escrevi ali na observação, atualmente tá centralizado em poucos end points do core. Então, em teoria trabalho menor do que talvez a gente teria nas outras nos outros componentes de plataforma, dado que eh os outros tende a ter um número maior de tabelas ou o APIs aí que eh tem relação com esses componentes, tá? O asset, eh, eu coloquei um esforço médio porque descobri que já estamos parcialmente migrados pro autofin, então uma parte considerável já foi tirada de inteligência ali do core e levado por esse novo sistema, tá? Então, já tem uma parcial, uma migração parcial aqui. Eh, não é plataforma necessariamente, mas já é algo que facilita a gente talvez ir pra plataforma. O que tá em alto refingi, teoria estaria mais simples da gente levar pra plataforma do que talvez o que tá no core que tá muito pulverizado, tá?  
   
 

### 00:06:06

   
**Ronaldo Dias:** Mas assim são menos entidades do que a gente teria ali em person e na Lap, tá? Eh, e por último, a LAAP, que a entidade talvez é um esforço maior, tá? É o impacto, entendo que é grande também. Tem muita coisa que daria pra gente reaproveitar e utilizar aqui da dela. Só que ela é uma entidade bem complexa, diferentes pontos de atualizações, diferentes tipos de dados. Então tem desde dado de eh das condições que foram aprovadas ali pro cliente, eh sete, prazo, carência, esse tipo de coisa, eh até um a parte que fala dos steps, é o momento que o cliente tá, então tem um bastante tipo de dado diferente eh dentro da LAP, tá? E aí, na minha opinião, isso torna ela bastante complexa da gente migrar, tá? Então, o que que eu pensei aqui, tá? Já adiantando, teoria o cenário ideal seria a gente seguir o plano original de focar em Perso, tá? Até eu conversei com o Edu, conversei com com Aurélio, que eu também tenho essa visão.  
**Eduardo Maçan:** Não mudou a tela, tá Ronaldo.  
**Ronaldo Dias:** Ih, mudou?  
**Eduardo Maçan:** Não. Ле.  
**Ronaldo Dias:** Não mudou. Agora vocês devem estar vendo, certo? Certo.  
   
 

### 00:07:21

   
**Ronaldo Dias:** Boa. Então, conversei ali com o Edu, com com Aurélio. Acho que o mundo ideal seria a gente seguir com person, que é um escope mais controlado, a gente tem tempo de aprendizado, colocar no ar, não tem concorrência de mexer em duas coisas ao mesmo tempo. Então, seria um um caminho tecnicamente mais OK. Só que pelo que eu peguei ali com com os stakeholders, um pouco do que eu peguei com coman e um pouco do que eu peguei com o Igor também, que acho que participou dessa discussão, eh acho um pouco provável que eles vão topar eh a gente focar num único tema. Não sei a sua percepção, hein, maçã, que aí então o que eu tentei explorar foram cenários onde a gente pelo menos ataca dois ou três temas, só que quanto mais a gente vai atacando, mais risco a gente vai  
**Eduardo Maçan:** Cara, e documents ele é, eu acho que é até um que a gente tava discutindo se valia a pena  
**Ronaldo Dias:** inserindo aqui. Sendo bem sincero, esse de três temas aqui eu acho extremamente arriscado e pouco provável que a gente consiga, tá?  
**Eduardo Maçan:** migrar ou não, né? Porque ele tanta, ele tem tanta coisa externa ali que ele, sei lá, talvez a migração dele fosse a trivial perto das demais, né?  
   
 

### 00:08:22

   
**Ronaldo Dias:** Ou não, né? Exato.  
**Eduardo Maçan:** Se faz migrar referências, talvez fosse suficiente. Não se lembro se foi o Aurélio que falou isso.  
**Aurelio Saraiva:** Ja. É, é isso mesmo, tá? Document, cara, document é documento só na, tá sendo usado só pela pelo pelo MD para analisar alguma coisa e ter comprovação de alguma coisa. Mas assim, não tem estrutura de dados, não tem muita coisa assim, sabe? Eh, é um é um repositório de documentos, então é muito mais fácil.  
**Eduardo Maçan:** Então, na verdade, a proposta três e a proposta dois em termos de de valor são exatamente as mesmas.  
**Ronaldo Dias:** É, e acho que aqui a gente só teria um complicador que a gente vai dividir o foco em mais um assunto, né? Então aqui eu coloquei um ou outro, mas na verdade tô muito mais tendencioso se fosse fazer fazer asset, né, para esse esforço médio com impacto mais alto do que a gente teria em documentos, do que talvez focar em  
**Eduardo Maçan:** А  
**Ronaldo Dias:** documentos, tá? Eh, então o que que eu pensei aqui? a gente tentar pegar duas entidades, acho que as melhores candidatas seriam person, tá? Então, a minha recomendação é a proposta dois, tá?  
   
 

### 00:09:44

   
**Ronaldo Dias:** Não é a um. Eh, e talvez ficar num 50%, talvez do que o stakeholder espera, tá? Eh, já adiantando, eu acho a LAP muito complexa para qualquer um dos cenários a gente tentar encaixar ela aqui, tá? pelo que eu analisei ali, até porque ela, principalmente a parte de steps dela depende um pouco de mudanças que a gente faria em auto foundation, se a gente quiser ter os steps bem estruturados.  
**Eduardo Maçan:** Eh  
**Ronaldo Dias:** Isso não é um retrabalho, a gente vai mapear step de coisas hoje que estão no core para depois levar isso pro pro orquestrador em auto foundation. Então assim, parece um retrabalho a gente fazer coisas agora pensando nessa fatia de step, pelo menos, tá? da que são é o os status, o ponto onde a proposta tá, pedido de empréstimo, tá?  
**Eduardo Maçan:** H, tá. Uma pergunta que que não ficou muito bem respondida, mas eu acho que eu já sei a resposta só para saber se é a mesma. Volta lá na na primeira no primeiro slide.  
**Ronaldo Dias:** Opa, essa minha máquina.  
**Eduardo Maçan:** Coitado, tem que fazer  
**Ronaldo Dias:** É, então eu tenho que trocar de máquina que eu tinha uma máquina que era muito boa. Aí o Service CD que fez eu trocar porque ela tinha perdido o suporte, já chegou uma geração nova de máquinas e a minha máquina nova, infelizmente.  
   
 

### 00:11:07

   
**Aurelio Saraiva:** Só você usar o arc, cara. Usa o arc que você vai ter o Aí você compartilha só a tela do AR. O ar funciona bem.  
**Ronaldo Dias:** Sério, pô?  
**Aurelio Saraiva:** Sim. A não receitação aqui toda semana.  
**Ronaldo Dias:** Ô, sério?  
**Eduardo Maçan:** parou de ser de ser desenvolvido, não parou?  
**Ronaldo Dias:** Então, vou fazer um teste para ver se para ver se não dá pau.  
**Aurelio Saraiva:** Recebo atualização. É. Eh, é que o ar é muito bom para um monitor de watchen, né? Porque eu consigo dividir o navegador em dois, né?  
**Ronaldo Dias:** Aham.  
**Eduardo Maçan:** Ah, não. Então foi outro que que eu que eu confundi.  
**Ronaldo Dias:** Вот.  
**Eduardo Maçan:** Eh, eu tinha algum que que era que era famoso. E o dia é feito pelo pelo pessoal do Ark. Eu não sabia disso. Eu tenho dia instalado aqui no Mac aí é é integrado com IA e tal. Ele lê seus documentos. Eu usei para fazer algumas sumarizações, algumas coisas. Mas então, a pergunta que eu ia fazer aqui é a seguinte.  
   
 

### 00:12:11

   
**Ronaldo Dias:** Eu acho que é um G, tá?  
**Eduardo Maçan:** Eh, person comparado com os demais é o quê? M ou G?  
**Ronaldo Dias:** Dando que a gente dado comparativo, porque o meu asset aqui ele não não sei quantas, qual é a ordem de grandeza, tá?  
**Eduardo Maçan:** Да.  
**Ronaldo Dias:** Mas já tem uma parte do trabalho que foi feita aqui, né? Então isso em curto o caminho, tá? A parte já foi tirada do core levado para para um outro para um outro serviço que já tá mais estruturado. Então isso encurta o caminho pra gente sair do outro lado. Então o asset seria um meio do caminho entre talvez um um documents que é muito pequeno e um person e um alap que são os maiores.  
**Aurelio Saraiva:** É, eu minha avisei um pouquinho diferente, tá? Para mim personal comparado com lap é o M, tá? Mas tipo que assim, porque assim, cara, person é que assim, person é muito eh eh relativamente mais claro, né?  
**Ronaldo Dias:** É, tem a questão dos, talvez aqui é um GG, né?  
**Aurelio Saraiva:** Ou seja, eu tenho um campo chamado nome, eu tenho um campo chamado TPF e eu tenho campo endereço. Eu sei fazer o deparo do que que tá dentro de de perto low application, né?  
   
 

### 00:13:24

   
**Aurelio Saraiva:** Eu tenho um monte de propriedade que eu não sei o que significa.  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** E aí é só essa quantidade de de propriedades aí que não sei o que significa se ela deveria estar na lap deveria estar na láp, se eu deveria criar ou que deveria que a LAP não tem todos os dados ali, cara. um pouco talvez para rodar a operação de alto é tem participantes, parceiros, tem a o o colátero  
**Ronaldo Dias:** Esse é o ponto, né? O que já existe na LAP hoje e o que a gente precisaria adicionar, porque se eu me basear no que já existe, né? Então tem o a parte de participantes e de garantia, coisa do tipo, eh, condições, o que foi aprovado e tudo mais, né?  
**Aurelio Saraiva:** as condições, né?  
**Ronaldo Dias:** Mas eu concordo com você, tem uma parte que é talvez o que deveria estar aqui não está, tá? Eí, essa talvez seja mais complexa, tá?  
**Aurelio Saraiva:** E fora e fora que eu se eu tenho muita coisa que tá com nomenclatura diferente, tá? Então até a gente chegar no entendimento que aquele valor ali é a mesma coisa do valor de lá ou é diferente os debate?  
**Ronaldo Dias:** Deparas, né?  
**Aurelio Saraiva:** Porque assim, quando a gente olha nome completo uma pessoa, cara, não tem muita dúvida dentro do corpo.  
   
 

### 00:14:35

   
**Aurelio Saraiva:** É tipo o que a gente tava olhando esses dias ali, tava cara, eu Marcelinho, mais o pessoal ali que a gente tava olhando num campo lá que era job description, description e job details. Tinha dois campos no código. O que que cada um faz? Não sabemos. Olhamos no código lá, não sabemos também. Olhamos na interface Middal também não sabemos exatamente porque os dois armazenam a mesma informação. Então, eh eh a Láp vai ter várias situações de parecer com isso, né?  
**Ronaldo Dias:** que é on est dou uma travada.  
**Eduardo Maçan:** Muito provavelmente tem dois relatórios diferentes que pegam de dos dois lugares diferentes a mesma informação em algum lugar.  
**Ronaldo Dias:** Mas assim, ou é até coisa legadas, em algum momento já foram dados diferentes e hoje é só a mesma coisa, né?  
**Eduardo Maçan:** É.  
**Ronaldo Dias:** O código vai evoluindo, vai mudando o o o funcionamento. Mas assim, me parece que asset é menor do que do que persona, tá? comparativo, mas aqui é e não estamos refinados, né, numa escala, né?  
**Aurelio Saraiva:** É, vou, é, se vou fazer uma escala, é, é, se for fazer, se for fazer uma escala aí, tá?  
   
 

### 00:15:43

   
**Aurelio Saraiva:** Em minha visão, a gente tem aí document, né? eh document, assets, personligation em termos de de ordem de complexidade, né?  
**Ronaldo Dias:** É, talvez um P, M, G e um GG, né?  
**Eduardo Maçan:** É, então atualiza, atualiza isso. Depois eh, compartilha comigo também a apresentação que acho que é uma é uma boa é um bom ponto de partida pra gente trazer essas discussões difíceis que se que que a gente vai ter que fazer. Quer dizer, eu ia dizer se a gente tiver, mas eu acho que não tem si. a gente vai ter que E aí a um ponto que o Thiago também tá eh externalizou muito desconforto com a dificuldade que vai ter para fazer migração em dados.  
**Ronaldo Dias:** Eh Ja.  
**Eduardo Maçan:** Então, na verdade, agora o o eu acho que o o maior argumento para para a favor da gente repensar nem vem do de dentro do Tiger Team, nem vem de negócio, porque de novo eu acho que a gente teria espaço para para um time extension se a gente conseguisse eh entregar ali o personário para entregar os próximos, tipo, o Aurélio acha que não seria simples refinar eh lo application enquanto a gente desenvolve persons.  
**Ronaldo Dias:** Exato.  
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** Esse esse é um dos desafios assim, porque refinar envolve meio que desbravar código, entender essas esses deparas de campo, eh, o que deveria, não deveria, o que está faltando.  
   
 

### 00:17:38

   
**Ronaldo Dias:** Então, isso demanda um tempo, não é um refinamento simples de fazer, é meio que o spike mesmo, tudo vira spike, né, desses escopos.  
**Aurelio Saraiva:** Eh, e eu acho que e é descobrir e vai descobrir que um monte de assim vai acabar descobrindo que um monte de campo, cara, ele não é usado para mais nada hoje em dia.  
**Eduardo Maçan:** é só para concluir meu raciocínio antes  
**Aurelio Saraiva:** Ele foi criado lá três anos atrás, três anos atrás por causa de um experimento. Ele tá lá sendo populado, sabe, por alguma estrutura e ele não tá servindo para nada, sabe?  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** Tem vários assim, né? Então, eh, tem que fazer esse olhar minucioso aí de aquele campo ainda preciso ainda, é usado na esteira para alguma coisa, sabe? Eh, então tem esses de não migrar por migrar, né?  
**Eduardo Maçan:** Uhum. Mas aí o meu a minha linha de raciocínio era, eu acho que assim, se a gente eh fosse capaz de entregar persona, um roadmap claro pro pros demais, eu acho que o time extension não seria nada do outro mundo de conseguir.  
**Ronaldo Dias:** Então, talvez eu mudo.  
**Eduardo Maçan:** Agora, agora, agora, ah, mas isso tá colocando em cheque essa minha aposta também, né?  
   
 

### 00:18:43

   
**Ronaldo Dias:** Вот  
**Eduardo Maçan:** Não tem, eu não tô vendo muita possibilidade da gente ter isso como, sei lá, demonstração de de valor ali. E o valor que eu tava discutindo com o Aurélio mais cedo, eu concordo, né? O valor percebido vai ser percebido na experiência e por por negócio, né? Ah, para mim assim, o valor para engenharia seria a a simplificação do do que a gente tem e o fato da gente poder começar a pensar em uma em uma estrutura nova mais confortável para todo mundo, né, e mais estável, muito provavelmente. Claro que isso tudo é dependente do de dados também em migrar, porque senão a gente tem que ficar mantendo os dois e hum M.  
**Ronaldo Dias:** Aí a gente aumenta o esforço, na verdade, né? Mas assim, então, mas eu tô vendo caminhos aqui, né? Eh, então acho que talvez uma proposta viável, acho que aí é bem factível, a gente foca in person spike para entendimento do escopo dos outros componentes, né? Eh, aí eu acho bem razoável da gente conseguir, tá? Eh, só que a meu receio é esse time extension ficar muito grande, porque principalmente se a gente for olhar a parte da LAP, ela tende a ser um tempo grande de desenvolvimento.  
   
 

### 00:20:31

   
**Eduardo Maçan:** Bom, vamos atualizando nossa nosso vamos dando comits no nosso status atual, né? Então assim, nosso status atual agora é é a proposta dois como caminho viável.  
**Ronaldo Dias:** Aham. Eu vou até  
**Eduardo Maçan:** A gente não a gente deixa a maior parte do do problema ainda para fora, que é resolver essa questão toda de long. E a gente tem todos os pontos ali de preocupação do do Thago e nossos também a respeito da do do tamanho disso. Então esse é o comite onde a gente tá nesse momento.  
**Ronaldo Dias:** só que aí tem um ponto, tá? Eu não sei se você reparou aqui, eu não acabei não passando no detalhe estrutura, impacto, tá? Eh, eu não acho que não daria para fazer só com os três devbs de eh de auto de core migration, a gente atacar os dois temas.  
**Eduardo Maçan:** Mais gente, sim.  
**Ronaldo Dias:** Tipo, provavelmente isso aqui vazaria para janeiro, tá? Eh, aí a minha proposta é pra gente minimizar efeito de vazamento, talvez tentar garantir, eh, ou eu reduzo bem o capacity em auto foundation ou até paro ao auto foundation pra gente focar nesse ponto.  
**Eduardo Maçan:** Aí você pararia, mas pelo pelos dois meses meses ou sei lá, por um mês.  
**Ronaldo Dias:** A gente tem três pessoas lá até fechar o asset.  
   
 

### 00:21:58

   
**Ronaldo Dias:** Eu deixaria person do de hoje onde tá core migration e pegaria de sei lá duas ou três pessoas, né, que é o escopo que eu tenho ali dentro de eh out foundation para olhar para asset. Aí terminou o asset, a gente teria a opção de voltar para pro foco anterior.  
**Eduardo Maçan:** Tá. É porque o o que eu acho que eh traz mesmo mais estabilidade pros times que a gente tem hoje, pra realidade que a gente tem hoje, é essa unificação do do orquestrador, porque ele aí a gente permite ter aquele time que apoia, que trabalha em colaboration com times que estão olhando questões de de negócio.  
**Ronaldo Dias:** Угу.  
**Eduardo Maçan:** Não sei como como esses times estão olhando para para uma redução de fricção, para mudanças de jornada, eles não não já não estariam implementando essa segunda estratégia de reescrita, Aurélio?  
**Aurelio Saraiva:** Eh, não, assim, o pessoal ele tá eh juntando os dois componentes, claro, fazendo algumas pequenas melhorias, mas eu não diria que vai ficar tá reduzindo um monte de fricção aqui a ponto.  
**Eduardo Maçan:** Eu eu não sei se eu me expressei bem, eu tô dizendo assim, eh, digamos que assim, se a  
**Aurelio Saraiva:** de simplificar a orquestação, tá?  
**Eduardo Maçan:** gente só tivesse esse time unificando orquestração e os outros times estão olhando paraa reescrita das jornadas, olhando no no futuro que a estratégia original que que o pessoal queria, só focar na na redução das fricções.  
   
 

### 00:23:48

   
**Eduardo Maçan:** esses times que vão focar na redução das fricções, que era estratégia de negócio ali para melhorar o produto, eles meio que já não estariam eventualmente trabalhando nessa reescrita que a gente tá propondo no alternativa.  
**Aurelio Saraiva:** Não, eles estão fazendo kin na jornada. Essas fricções que estão chamando de reduzir fricções, é mais queen, né? Eh, é um a camadinha em cima da camadinha, né?  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** Olha aí. Na verdade, existe um grande risco dessa redução de inflexão aumentar a complexidade do ecossistema de alto, né? A medida que a gente tá fazendo esse processo todo aí, a gente vai querendo camada, né?  
**Eduardo Maçan:** Pois é, porque Se a gente for propor alguma coisa diferente do que do que eles toparam fazer aqui, eh, a gente teria que de alguma maneira casar a o roadmap deles de 2000 26 com  
**Aurelio Saraiva:** Camada em camada.  
**Eduardo Maçan:** com uma estratégia de estrangulamento do do core, de sei lá, de passar a usar evoluir a plataforma e usar os dados de plataforma. Não, a gente não tem outra outro caminho que a gente poderia propor ao invés de de simplesmente falar, não, vamos continuar mantendo a plataforma e vamos criar um esforço aqui para reescrever do zero toda ao redor do core,  
   
 

### 00:24:57

   
**Aurelio Saraiva:** Yeah.  
**Eduardo Maçan:** né? Tipo, completamente em paralelo ao core, que essa também acho que vai ser difícil deles toparem de de parar o sei lá, uma coisa no caminho do que seguro você tá fazendo, né? Não, não. Então não vamos entregar nada de negócio. Vamos focar em reescrever a nossa arquitetura.  
**Aurelio Saraiva:** É, eu eu assim eu acho que tô pararindo tá? Eh, desde que a gente não tire completamente o capacity da da estrutura atual, tá?  
**Ronaldo Dias:** É o Igor até  
**Aurelio Saraiva:** Que negócio para mim, para mim assim, o pessoal deveria continuar desenvolvendo as filtros dele, criando, fazendo a redução de ficção lá, né, na jornada atual, enquanto uma estrutura paralela tá recriando produto novo, né? E assim aí é, eu não vejo o problema do da frente que tá trocando atualmente desenvolver features que enquanto eu tô fazendo imigração, né? Porque eh eu não vejo eh o time criando alguma feature que assim é muito disruptiva a ponto de eu não conseguir migrar uma jornada nova, né? Para mim é tudo que eles estão fazendo é Ken, tá? 100% da do que eles fazem para mim é Ken.  
   
 

### 00:26:30

   
**Aurelio Saraiva:** Até as petições novas fas. É isso, tá?  
**Eduardo Maçan:** Tá bom. Vamos ver se eu então a gente falou isso ontem  
**Ronaldo Dias:** O Igor levantou uma possibilidade também, tá gente? Gente, quando eu comentei um pouco com ele, dividi um pouco com ele ali da questão, ele falou que a gente poderia talvez até negociar, pegar mais gente, mas eu fico com um pouco de receio de pedir mais gente e o pessoal tentar resolver o problema como nove mulheres fazendo um bebê em um mês, sabe? Daqui a pouco.  
**Eduardo Maçan:** a ontem ontem à tarde.  
**Ronaldo Dias:** Ja.  
**Eduardo Maçan:** Eu até brinquei com eles que tava procurando o livro do Brooks aqui autografado para Mas eh eu não sei, cara. Eu acho que assim eh não é uma coisa que a gente é uma coisa que a gente resolveria mais com mais gente, com mais frentes, se a gente tivesse tudo bem mapeado.  
**Ronaldo Dias:** Exato.  
**Eduardo Maçan:** E a gente tá fazendo o mapeamento on the go. Então a gente não tem como paralelizar mais do que a gente tá paralisando agora. colocar mais gente nesse processo, só ia ter hoje mais gente para entender a complexidade do corpo. Eh, pera aí que vocês estão falando ao mesmo tempo.  
   
 

### 00:27:37

   
**Ronaldo Dias:** Exato. E começa a chegar num ponto que as entidades misturam também, né?  
**Aurelio Saraiva:** É, mas é, mas É, mas eu usaria é desculpa, desculpa, desculpa de cortei lá, acho que tá com tá com delay aqui.  
**Ronaldo Dias:** Eu tenho, eu tenho idade que todas. Pode, pode falar.  
**Aurelio Saraiva:** Tô sentindo que tá demorando para ser que chegar o alto aqui.  
**Ronaldo Dias:** Não, tranquilo.  
**Aurelio Saraiva:** O que eu ia comentar é que assim eh eh já que eles querem talvez mandar uma opção, não mandar mais pessoas, né, talvez seja o ponto da gente redefinir a estratégia como completa, certo? assim, não é trazer mais gente para fechar em um quarto, mas é trazer mais gente para fazer uma uma solução nova assim, sem migração, porque eu não preciso me preocupar com migração, né? Aí eu só preciso trazer, a gente precisa trazer mais uma pessoa de produto, mais uma pessoa de design e a gente cria mais 100% self service de auto sa do zero usando compl de plataforma porque ele consegue nada. podia aproveitar esse time aí para isso, né?  
**Ronaldo Dias:** É, é mais ousado. O resultado final é melhor, só que é mais arriscado, é mais percepí.  
   
 

### 00:28:53

   
**Aurelio Saraiva:** É mais perceptivo que pro negócio. É mais percepível que o negócio.  
**Ronaldo Dias:** Porque assim, até um do dos comparativos, né, o pouco do que eu ouvi no papo ali com eles foi muito comparativo com o consignado, né? Eh, mas o consignado é um cenário bem diferente, é tudo novo, né? O pessoal tava criando um produto do zero.  
**Eduardo Maçan:** Ja.  
**Ronaldo Dias:** Aqui a gente tem um codebase gigantesco para tentando manter retrocompatibilidade, né? Mantendo as coisas funcionando. Eh, só que é bem mais disruptivo assim, né? É, a gente literalmente aí vai ter que esbarrar em mudar coisas em em dados. Eh, se a gente falar só do core, provavelmente outros diversos outros sistemas apontam pro core, a gente talvez teria que repensar essas coisas.  
**Aurelio Saraiva:** Não, mas aí, ô Ronaldo, mas é assim, aí a gente tá falando de um produto totalmente novo, tá?  
**Ronaldo Dias:** Então, é criar um auto e novo mesmo, né?  
**Aurelio Saraiva:** Assim, na não 100%, assim, não tem estrutura de dados para migrar, cara.  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** Não tem integração com com auto com core, né? Eh, não, assim, não tem, né?  
   
 

### 00:29:52

   
**Ronaldo Dias:** Eh concordo.  
**Aurelio Saraiva:** a gente vai criar um produto novo, tá? Então, eh, tem as posibilidades, tem, mas é muito mais fácil pegar o esforço dado para criar algo novo do que para pegar 500 espalhadas pela empresa e tentar migrar elas, né?  
**Eduardo Maçan:** Eh, Aí o a gente teria que fazer um orquestrador novo também, né? A gente  
**Aurelio Saraiva:** É, mas mesmo, mas mesmo que a gente, mesmo que a gente faça um orquestrador, tá? Do mesmo jeito que foi feito lá em consignado, tá? O orquestrador é um arquivo IEMO, tá? Que eu tenho lá o Flux Mapado. Eh, assim, ainda eh ainda eh é melhor porque eu tenho uma estrutura completamente nova e depois eu consigo ir ali por lugar um orquestrador do que do que as coisas, né? Eh, então dada a situação atual.  
**Eduardo Maçan:** e qual e as mudanças que a gente tivesse que fazer para esse caminho no core no core no em na plataforma para elas seriam automaticamente retrocompatíveis com o que a gente tem hoje no no core nas integrações atuais. Ou a gente também teria que atuar no legado para manter essa para tipo se incarças que a gente fizer na plataforma?  
   
 

### 00:31:12

   
**Aurelio Saraiva:** Não, eu acho que aí não tem cinco, né? Assim, assim como consegnado, por exemplo, consegnado criou uma plataforma e não existe SNC com a estrutura legada.  
**Eduardo Maçan:** Não, beleza. Mas eu tô dizendo assim, ah, porque muda o esquema do da plataforma, a gente vai ter que criar eventualmente novos campos lá, eh, status e coisas assim em LAN Application, por exemplo. Mas a gente já tem integrações com LAN Application no core hoje. A gente não teria que manter atualizadas por conta do fato do da D application tá mudando.  
**Aurelio Saraiva:** Eh, não, não precisa porque 90% dos campos da L application são opcionais. Então, se a gente criar campos adicionais ali, tá, para estrutura nova, eles não são obrigatórios em outras estruturas como C, coisas assim, tá? São todos opcionais. E no caso step, step é ele não é fixo dentro de da low application, né? Ele é ele é uma estrutura nova, tá? Mas mesmo assim, é pra gente evitar eh conflito, por exemplo, entre uma entre um application do de auto do cor, né, e uma nova, né, a gente pode criar um product diferente lá dentro de da application, né?  
   
 

### 00:32:24

   
**Aurelio Saraiva:** Eh, nada mais é que o Enum, tá? A gente cria um enum novo lá, né? E sei lá, chama de new aut, ou seja, eu já perfurquei completamente e não tenho conflito.  
**Eduardo Maçan:** Tá bom, gente. Acho que a gente estourou.  
**Ronaldo Dias:** Acho que só acho que só um ponto bem para botar na balança aqui. Será que a gente não teria muita intersecção com outros outras plataformas? Quem conseguir nada mexeu foi mexuitas inteiras, né, para viabilizar. É o que a gente teria que botar na balança, né?  
**Aurelio Saraiva:** Tá. Sim, sim, sim. Teria, tá, teria fixo risco ter que refazer as políticas. A gente tem BSP porque teve integração contrato. A gente, cara, vai ter dados envolvido aí assim, não tem tem um monte de área, tá? Não é só só auto envolvido, tá? Mas eh mas a gente a gente consegue talvez mobilizar, né, todas essas áreas aí, né, uma grande força tarefa para acelerar as coisas, assim como fez consignado, né, porque a percepção de valor pro negócio foi altíssima.  
   
 

### 00:33:34

   
**Aurelio Saraiva:** para essa frente. Então, todo mundo, todo mundo movimentou pessoas para essa frente para poder acelerar, né?  
**Eduardo Maçan:** Aí, Ronaldo, volta lá aí. Qual que era o último slide lá? Era só no cronograma, tá?  
**Ronaldo Dias:** O último é é o roadmap que a gente tem hoje, tá? É mostrando mais ou menos o a divisão de semanas ali. Pera aí.  
**Eduardo Maçan:** E aí, eu atualiza lá o os P até GG que a gente comentou e compartilha comigo que se eu tenho, se eu se a for participar do do ano ano agora que ela tá viajando, aí eu já comento com ela.  
**Ronaldo Dias:** Eh, então quebrar quebrar em teoria não quebra nada, tá?  
**Eduardo Maçan:** E e o que que a gente fez? Eh, se a gente se a gente parar hoje, a gente quebra o quê? Ou a gente joga o quê?  
**Ronaldo Dias:** A gente começou, a gente fez a estrutura inicial e fez a parte de CCB. Corrif.  
**Eduardo Maçan:** Vai lá,  
**Ronaldo Dias:** Beleza. A gente nessa sprint atual tá finalizando ali a parte para criação do lead, cri uma foto inicial do lead de de autoecut em plataforma. Eh, e tá mexendo nas entidades que estão relacionadas à BKF, que é a BKF people, employment e address, tá?  
   
 

### 00:34:50

   
**Ronaldo Dias:** Eh, depois eu tenho é bank fácil, é bem é bem legado essa estrutura quando acredita se chamar bank fácil, então todos eles têm esse prefixo.  
**Eduardo Maçan:** B  
**Ronaldo Dias:** Eh, depois a gente tem uma parte que são otimizações, tipo, de cash, de controles, pra gente poder medir se o se não tá impactando tempo de resposta, se não tá dando aquele erro de excesso chamado HTP, é mais pra gente poder acompanhar. E a gente já teria o início aqui da parte de análises, tá? Aqui é o pouco do que eu tô apertando a galera. Provavelmente no próximo design de sprint, se eu não conseguiria fazer tudo num único ciclo, que aqui eu tô iniciando a parte de análises, eu vou tentar apertar para caber tudo aqui, tá? Eh, porque aí fica depois closing e aí tem algumas tabelas menores que são avussas, tá? Que são são muito tematizadas, mas são pouquinhas. Eh, o maior volume tá em análises e tem um pouco menos em closing aqui, tá? Então, é, seria mais ou menos esse o desenho e eu tô tentando apertar, mas assim, mais que que a gente pise no acelerador, não vai ter uma mudança da água pro vinho de cortar pela metade aqui, tipo, não deve diminuir uma sprint no final, alguma coisa do tipo, tá?  
   
 

### 00:36:04

   
**Ronaldo Dias:** Isso que a gente tem um risco, porque assim que a gente ligar, a gente vai aprender problemas também, né? Essa parte quando a gente colocar no ar, a gente vai sentir se o quanto a gente vai ter que fazer de otimizações ali, o quanto vai funcionar. da bem da forma como a gente concebeu, tá?  
**Eduardo Maçan:** Tá certo. Tá bom.  
**Ronaldo Dias:** E aí você tinha me perguntado de Auto Foundation. A out foundation eh, a gente tá fazendo a criação do lead, tá finalizando nesse nesse sprint, esse primeiro usase. E aí a sequência aqui eu deixei até em aberto, que seria já começar a migrar os próximos cases. Então daqui paraa frente começa a ficar em teoria, a gente tem que testar para ver se o modelo que a gente pensou tá genérico suficiente para atender todos os casos. Seria em teoria um pouco mais braçal o trabalho, tá?  
**Eduardo Maçan:** Tá beleza.  
**Ronaldo Dias:** Menos decepção, mais braçal, tá?  
**Eduardo Maçan:** Beleza? Mas de qualquer forma assim, mesmo que a gente mudasse a a o nosso plano e eu manteria o roadmap de Auto Foundation, mesmo que a gente mudasse nosso plano de migração do core.  
**Ronaldo Dias:** Ah, compartilhar com você aqui.  
**Eduardo Maçan:** Curioso que agora eu vejo o seu compartilhamento, mas a sua imagem mesmo travou.  
   
 

### 00:37:18

   
**Eduardo Maçan:** Eu tô ouvindo seu áudio normal.  
**Ronaldo Dias:** Caramba, a minha máquina tá, eu preciso próximo pedir uma máquina nova, ela dura a tristeza de configurar tudo de novo, né? Provavelmente se eu voltar eu volto a mexer, né?  
**Eduardo Maçan:** É, é. Voltou agora. Mexend  
**Ronaldo Dias:** É, eu até percebi que eu dou, eu fiquei meio acelerado quando eu voltei. Então, maçã, acho que é esse o cenário, tá? Eh, acho que legal que vocês trouxeram outras ideias. Se você quiser, eu posso também tentar materializar aqui também, que é um essa personear o restante e uma outra mais disruptiva é a gente talvez abandona a estratégia atual e vai numa linha de criar algo por fora, refazer, refazer o produto de alto. Só que aí a gente tem que acalmar bem a ansiedade do pessoal, porque não parece nem de perto do trabalho que a gente faz em três meses, eh, sem ficar completamente maluco, tá?  
**Eduardo Maçan:** Não, Beleza.  
**Ronaldo Dias:** Acho que é só esse o desafio.  
**Eduardo Maçan:** não.  
**Ronaldo Dias:** Belê. O lado bom é que se a gente talvez não quiser parar Auto Foundation, o Igor deixou deu a entender que a gente poderia pegar mais gente dos times stream align. Só combinar o jogo, conversar que ah, x coisa cai, que a gente vai ter menos gente fazendo, mas a gente poderia dar uma alavancada aqui.  
**Eduardo Maçan:** Mas a, mas aí o meu receio é, a gente consegue ir mais rápido com mais gente?  
**Ronaldo Dias:** Não tanto. Dá para, sei lá, duas pessoas paralisar um componente a mais. É possível tentar fazer tudo, a gente vai se perder. Era até o que eu tava comentando ali na hora que conflitou eu e o Aurélio, a gente nós temos entidades que misturam dados de múltiplas coisas. Então tem dado de pessoa, dado de garantia, dado da application, por exemplo. Se eu colocar cada um para ver um componente, vai começar a ser um muita gente mexendo no mesmo lugar, no mesmo código, vai virar uma loucura.  
**Eduardo Maçan:** M.  
**Ronaldo Dias:** E a gente não tem a clareza mapeada do resto. Foi um pouco do que você comentou também.  
   
 

### A transcrição foi encerrada após 00:39:36

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
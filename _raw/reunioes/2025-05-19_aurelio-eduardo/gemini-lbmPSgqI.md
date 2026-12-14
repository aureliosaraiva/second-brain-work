# ð Anotações  

 19 de mai. de 2025

## Aurelio / Eduardo

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://www.google.com/calendar/event?eid=bnB2YzBzdjFuZmNnaDFrMzA2bWk3aDAxcnVfMjAyNTA1MTlUMTQzMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.z7s70d50q8u0) 

  

### Resumo

Aurelio Saraiva e Eduardo Maçan discutiram os avanços e desafios na padronização do frontend na Creditas, incluindo a preferência por bibliotecas individuais, a maturidade da comunidade frontend e a definição de padrões como TypeScript. Eles também conversaram sobre a formação de uma nova tribo, seu propósito envolvendo a unificação de MDOs e gestão de ferramentas, a definição de um nome adequado e a priorização da contratação de liderança técnica como Engineering Lead e Staff Engineer. Eduardo Maçan compartilhou a experiência da Globo com a migração de Java para Go no backend e a visão sobre o futuro do desenvolvimento web com WebAssembly, além de discutir a governança de ferramentas e o papel do business owner André Zandoná.

### Detalhes

  - **Avanços no Frontend** Aurelio Saraiva e Eduardo Maçan discutiram o progresso com o pessoal de frontend, onde definiram conceitos básicos como stack e bibliotecas ([00:00:00](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.6m3mtu4756di)). Aurelio Saraiva mencionou a dificuldade de padronização devido à preferência de cada desenvolvedor por sua própria biblioteca, o que causa problemas de reaproveitamento. Eduardo Maçan concordou que essa falta de direcionamento é um contraste com o backend ([00:05:39](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.t57f6mwitbor)).
  - **Discussão sobre Bibliotecas e Frameworks de Frontend** Aurelio Saraiva esclareceu que, apesar de haver um direcionamento para React, ele próprio não resolve tudo, necessitando de bibliotecas adicionais ([00:06:35](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.h9n4n1xopmmc)). Eduardo Maçan compartilhou sua experiência limitada com frontend, notando que React foca apenas na renderização ([00:08:24](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.8cfbpw1gfrg1)). Eles debateram se React possui funcionalidades como routing, concluindo que estas são geralmente bibliotecas separadas ([00:09:16](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.ucsd20zacwgy)). Eduardo Maçan questionou o papel do Next.js, que Aurelio Saraiva explicou ajudar na organização do projeto React ([00:10:08](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.oekk5eja2rw5)).
  - **Maturidade e Evolução do Frontend** Aurelio Saraiva expressou preocupação com a rápida obsolescência das tecnologias de frontend e a tendência de migrar para novas tecnologias por motivos superficiais, sem considerar a real necessidade ([00:10:08](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.oekk5eja2rw5)) ([00:12:11](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.j9ufry7nugda)). Eduardo Maçan usou a metáfora do disco para ilustrar a diferença entre a estabilidade necessária no core (backend) e a necessidade de experimentação rápida no frontend ([00:10:53](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.1tl08snauwit)). Aurelio Saraiva mencionou que a comunidade de frontend é mais imatura em comparação com o backend ([00:07:18](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.dx0hvjikfx9q)).
  - **Padronização do Frontend na Creditas** Aurelio Saraiva informou que foram definidas algumas coisas padrão para o frontend na Creditas, incluindo requisições HTTP, validação e validação de esquema. O uso de TypeScript foi estabelecido como padrão ([00:13:10](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.8hjbap3k99ap)). Aurelio Saraiva explicou que TypeScript traz tipagem e mais segurança para o desenvolvimento frontend, com planos futuros para build nativo nos navegadores ([00:14:09](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.vm2f0mi6jncn)).
  - **Comparativo de Performance Backend: Java vs Go** Eduardo Maçan compartilhou a experiência da Globo ao reescrever sistemas de Java para Go, onde a performance final era similar, mas a simplicidade de deploy do Go era uma grande vantagem ([00:15:08](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.4hf0w5kqhnpg)). Ele expressou seu entusiasmo pelo Go e a visão de compilação para WebAssembly como o futuro do desenvolvimento web ([00:16:19](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.mv959mcdrsdg)). Aurelio Saraiva ouviu atentamente as considerações de Eduardo Maçan sobre o backend e o potencial do WebAssembly ([00:17:36](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.knhl37neb01l)).
  - **Formação de Nova Tribo e Definição de Nome** Eduardo Maçan mencionou a prioridade da formação de uma nova tribo e a necessidade de um nome melhor que "workflow experience" ([00:17:36](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.knhl37neb01l)). Ele pediu sugestões de nomes para a tribo, tendo utilizado o Gemini para gerar algumas ideias ([00:19:03](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.xrymt0r0iemf)). Aurelio Saraiva sugeriu usar o ChatGPT para essa finalidade ([00:17:36](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.knhl37neb01l)). Eduardo Maçan explicou sua preocupação em evitar nomes que carregassem vícios de outras áreas, como "customer experience" ou "CX Ops" ([00:21:11](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.dcyh0marcpy7)).
  - **Propósito e Escopo da Nova Tribo** Eduardo Maçan discutiu com Aurelio Saraiva sobre o propósito da nova tribo, que envolverá a unificação de MDOs e a gestão de ferramentas (PVM) ([00:24:07](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.4wfmi7etmoyg)). Ele mencionou a sugestão de "origination tools" como um possível foco inicial da tribo ([00:27:05](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.nc40c5wgd2gu)). Aurelio Saraiva concordou com a necessidade de delimitar o escopo, mas acredita que ele pode se estender além da originação, abrangendo também o pós-venda ([00:32:27](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.srn9z6izdkv2)).
  - **Governança de Ferramentas e o Papel do Business Owner** Eduardo Maçan mencionou uma sugestão de governança de ferramentas onde o business owner (André Zandoná) definiria quais ferramentas usar, produto acompanharia a implementação e engenharia executaria. Ele expressou a opinião de que o protagonismo da evolução deve vir de Prodtec ([00:29:01](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.9450amqduj0)). Aurelio Saraiva compartilhou a experiência anterior de um processo de avaliação técnica para novas ferramentas ([00:30:13](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.psdd2gp7kg28)). Aurelio Saraiva demonstrou ceticismo em relação ao papel de André Zandoná como business owner, mencionando um viés para o Salesforce ([00:34:28](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.2jsrg5ly11hm)).
  - **Próximos Passos e Envolvimento de Aurelio Saraiva** Eduardo Maçan informou que a próxima reunião para discutir o modelo de governança com André Zandoná ocorrerá na quarta-feira e convidou Aurelio Saraiva para participar. O objetivo é desenhar a evolução da governança de forma colaborativa entre produto e engenharia, focando nas necessidades do usuário interno e na otimização de custos ([00:31:12](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.6fxprutbdcsu)) ([00:37:35](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.9bi92wrml2eg)). Eduardo Maçan mencionou a intenção de formalizar o funcionamento ideal da tribo em um documento ([00:37:35](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.9bi92wrml2eg)).
  - **Priorização de Cargos na Nova Tribo** Eduardo Maçan informou que já foi aprovada uma vaga de Product Manager para a nova tribo. Aurelio Saraiva sugeriu priorizar a contratação de um Engineering Lead (EL) e um Staff Engineer (STF) antes de outros desenvolvedores para ajudar a definir a direção técnica da equipe ([00:39:21](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.3ewosd6tsoqs)). Eduardo Maçan concordou com a sugestão de Aurelio Saraiva sobre a importância de ter liderança técnica desde o início ([00:40:23](https://docs.google.com/document/d/1cc4q22eJxGhZginjyHmobM7NeFwuCrCX6W7lbmPSgqI/edit?ouid=108913238464406425154#heading=h.71j6nhxwemce)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ARqFJN0cnxgsR9H-aMMODxIQOA8MCwMyBwiKAiAAGAUI)

# ð Transcrição  

 19 de mai. de 2025

## Aurelio / Eduardo - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** E moça,  
**Eduardo Maçan:** E tudo bem?  
**Aurelio Saraiva:** beleza?  
**Eduardo Maçan:** Ele ele foi eh ele demorou para entrar, mas fico foi bem atento ao horário ali de fim do papo, tá, Renato? Então eu consegui voltar aqui. Eu tava preocupado se a gente fosse se estender um pouquinho na conversa lá, que de repente teria que jogar para mais tarde o nosso papo aqui, mas não foi necessário.  
**Aurelio Saraiva:** Ah, não, era tranquilo. De qualquer coisa a gente mudava aí. também.  
**Eduardo Maçan:** Então, boas notícias lá com o avanço de do pessoal de fronte.  
**Aurelio Saraiva:** É, cara, a gente conseguiu avançar algumas coisas, né? Definir ali alguma alguma algumas adrsão definir algumas eh cara, alguns conceitos básicos de, por exemplo, de stack, né, de frontend, né? Porque cara, você sabe, né?  
**Eduardo Maçan:** Foi mal, eu cliquei na, eu fui alternar a aba aqui para só para ver uma mensagem que o Cadu tinha mandado, que era para ver se era realmente de alterar a próxima reunião para amanhã, porque  
**Aurelio Saraiva:** ä  
**Eduardo Maçan:** isso me deixa mais tranquilo para falar com você também.  
   
 

### 00:03:56

   
**Eduardo Maçan:** Ele era. E aí quando eu fui voltar pra janela, eu cliquei bem no X da do browser aqui.  
**Aurelio Saraiva:** Ah, eu tô usando ar, cara. Não sei como que você tá Você tá usando Chrome ainda aí?  
**Eduardo Maçan:** Chrome.  
**Aurelio Saraiva:** É.  
**Eduardo Maçan:** É, eu tô vendo o pessoal falar bem do ar. O meu filho é é product manager lá na numa numa empresa aqui de de educação,  
**Aurelio Saraiva:** Aham.  
**Eduardo Maçan:** né? E ele tava falando, eles estavam entregando single entre os produtos da empresa. É, eu nunca tive que trabalhar com isso. Brinquei com ele, né? Que fiquei com accounts praticamente uns 15 anos em diferentes empresas. E aí ele tava dizendo que o único um bug chato que tinha aparecido lá que quando ele se logava lá abria não sei quantas telas diferentes no arc. Eu falei: "Ah, será que ele abre uma para cada redirect?" E vocês estão fazendo um monte de redirect perdido aí.  
**Aurelio Saraiva:** É, sei lá, né? Eu uso o básico dele, né? Mas assim, funciona bem, né?  
   
 

### 00:04:52

   
**Aurelio Saraiva:** Se você tem um monitor um pouquinho mais largo, tá? Ele ele é melhor do que o Chrome, tá? Em termo de  
**Eduardo Maçan:** que o  
**Aurelio Saraiva:** otimização, né?  
**Eduardo Maçan:** que oí quando ele falou que isso era uma questão, fal pô, se eles estão usando o ark para debugar, né? Tipo, se tem alguém usando o ark, então isso tá gerando ali um uma preocupação, é sinal que parece que já tem uma certa adoção, já merecia ser olhado com carinho. Vou experimentar depois.  
**Aurelio Saraiva:** Ah, cara, dá uma olhada. Vale a pena, hein? O  
**Eduardo Maçan:** Ele é baseado no Chromeium  
**Aurelio Saraiva:** é  
**Eduardo Maçan:** ou  
**Aurelio Saraiva:** no Chrome, cara. É tudo que tem no Chrome tem aqui nele, cara. Não tem nada diferente assim, né? A diferença é que ele muda toda a organização da de tela e tudo mais, né?  
**Eduardo Maçan:** é, vou dar uma olhadinha,  
**Aurelio Saraiva:** E traz umas e traz umas features interessantes aqui, né?  
**Eduardo Maçan:** mas enfim. É, eu tô aqui com o Chrome ainda.  
   
 

### 00:05:39

   
**Eduardo Maçan:** Eu cliquei no numa aba e a e como tem um monte de aba aberta, era justamente o xizinho de fechar a aba que que  
**Aurelio Saraiva:** Entendi.  
**Eduardo Maçan:** o dedo dedado ali.  
**Aurelio Saraiva:** Bom,  
**Eduardo Maçan:** tá voltando.  
**Aurelio Saraiva:** mas lá do Front, né, assim, a gente defini algumas coisas de alguma mínimo de aceitável de algumas coisas de frontend, tá, para eh para tec, tá? Eh, cara, principalmente porque assim, você deve você deve saber aí também, cara, que cada frontend tem sua própria lib, né? aquela fronte sua própria livre e cada um quer usar sua a sua própria list, né? E aí, cara, isso vira uma bagunça, né? Cada um que chega aqui dentro usa uma lip diferente e depois vira uma zona até pra gente refazer reaproveitamento de alguma coisa, tá? Então,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** a gente  
**Eduardo Maçan:** imagina  
**Aurelio Saraiva:** definiu  
**Eduardo Maçan:** que  
**Aurelio Saraiva:** o  
**Eduardo Maçan:** essa foi uma conversa que já aconteceu e acontece naturalmente em backend e em fronte ainda não. Então assim, não tem uma uma direcionamento, cada um usa o que quer, né?  
   
 

### 00:06:35

   
**Aurelio Saraiva:** É, não, cara, não é que não é que a gente tem em back, tá, cara? Emback a gente não tem, tá? Nunca a gente conversou. O ponto é que em  
**Eduardo Maçan:** Ah,  
**Aurelio Saraiva:** back  
**Eduardo Maçan:** mas a gente  
**Aurelio Saraiva:** existe,  
**Eduardo Maçan:** tem uma a gente tem ali um direcionamento para cotlin, para  
**Aurelio Saraiva:** não  
**Eduardo Maçan:** uma série  
**Aurelio Saraiva:** é?  
**Eduardo Maçan:** de coisas.  
**Aurelio Saraiva:** Tem um direcionamento para cotlin, né? Assim como, por exemplo, existe um direcionamento para React, né? Mas eh o React por si só não faz requisição HTTP, não resolve 18N, não resolve validação, sabe? Ele por si só não resolve, né? Eu preciso instalar um monte de coisas adicionais que pode ser qualquer coisa, né? Eh, o back end, né? No caso ali, por mais que a gente nunca definiu, existe meio que um consenso empírico ali, assim, a gente nunca teve tanto problema, sabe? Por quê? É meio que as pessoas naturalmente usam as mesmas coisas dentro da acreditas.  
   
 

### 00:07:18

   
**Aurelio Saraiva:** Então, se tiver alguém alguém utilizando alguma coisa diferente, né, cara, é muito pontual em algum em algum ponto, né, da empresa que não vale nem o esforço de eh gente, ó, vamos definir uma DR para vocês padronizar isso aí, sabe? Agora frontend não, frontend, cara, cada vez que chega um um dev novo que é usar uma lib diferente, né? Eh, porque o o porque a comunidade de frontend é muito mais imatura em relação ao backend, né?  
**Eduardo Maçan:** Não. E e assim, e é uma coisa que eu como tá eh eu como já tem um tempo de de cadeira nesse negócio de internet, né, eu comecei na na boa e velha época do CG Bin, né? Então  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** tudo era backend, até o front, né?  
**Aurelio Saraiva:** Hum.  
**Eduardo Maçan:** O front-end era cuspir um HTML lá  
**Aurelio Saraiva:** É  
**Eduardo Maçan:** e  
**Aurelio Saraiva:** pegar TV.  
**Eduardo Maçan:** a partir do do back end, né? Então assim, eu também, a minha evolução natural foi do back end direto pra gestão. Então assim, eu também  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** tenho, sinto um pouco de falta.  
   
 

### 00:08:24

   
**Eduardo Maçan:** Às vezes é um gap que eu tento de tempos em tempos pegar, tirar um tempinho e aprender um pouquinho de de JavaScript, de eh a última foi JavaScript, agora eu precisava pegar React para ver qual é, que eu nunca programei React. Então assim, eu tenho eh eu eu aprendo a partir dessas iterações, né? Por exemplo, eu saber que React não vai padronizar eh a as chamadas ali pro pro BFF, pro backend. Até até faz sentido depois que você fala, mas eu nunca tinha parado para pensar e também não tenho experiência  
**Aurelio Saraiva:** Não  
**Eduardo Maçan:** em primeira  
**Aurelio Saraiva:** é,  
**Eduardo Maçan:** mão,  
**Aurelio Saraiva:** é ele, ele ele serve para renderizar, só isso. Ele só,  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** ele só serve para gerenciar renderização, sabe? E aí, só que ele não é um framework, né? Ele é uma lib, uma liberização, né? Né? E uma liblexa, né? Tem muitas muitos feature, né? Mas é uma livre, né? Não é  
**Eduardo Maçan:** Mas,  
   
 

### 00:09:16

   
**Aurelio Saraiva:** um firmer.  
**Eduardo Maçan:** mas ele lida com, sei lá, ele tem houting, ele tem um monte de coisa ali de, sei lá, se eu fosse fazer alguma coisa com jungle, né, tipo que eu vou definir as  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** rotas  
**Aurelio Saraiva:** é  
**Eduardo Maçan:** e as coisas, tudo bem,  
**Aurelio Saraiva:** mais  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** ou menos, cara, porque tudo isso aí são bibliotecas à partes, ou  
**Eduardo Maçan:** Ah,  
**Aurelio Saraiva:** seja,  
**Eduardo Maçan:** é.  
**Aurelio Saraiva:** eu tenho eu tenho Reactor, ele é biblioteca pura de renderização, mas se eu quiser usar o router de outra comunidade, eu uso o router de outra comunidade. Eu não tô dependendo do do React, assim como, por exemplo, ah, eu quero gerenciar formulários, né? Eh, não necessariamente eu vou usar o React Form, né, para fazer o gerenciamento. Eu posso gerenciar isso de forma manual, usando uma livra aleatória. Então, assim, eh, existe um ecossistema com várias coisas, né, eh, ao redor do React, que são oficiais, mas não seramente eh se usa, sabe?  
**Eduardo Maçan:** E o Next onde entra nisso mesmo?  
   
 

### 00:10:08

   
**Eduardo Maçan:** Next GS que tem, ele  
**Aurelio Saraiva:** Eh,  
**Eduardo Maçan:** tem uma  
**Aurelio Saraiva:** ele ajuda a organizar o projeto, o workspace, né? Workspace do projeto do  
**Eduardo Maçan:** hum,  
**Aurelio Saraiva:** do React, né?  
**Eduardo Maçan:** né? Porque eu lembro que tinha que a gente teve uma tinha uma migração para Next lá ou do Next na na OLX que tomou bastante tempo da Só que eu não me aprofundei tanto no porquê, apesar de estar nos meus times, eu confiei na equipe ali e fui  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** apoiando, né? Mas eu  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** lembro  
**Aurelio Saraiva:** então  
**Eduardo Maçan:** que  
**Aurelio Saraiva:** quando  
**Eduardo Maçan:** tem  
**Aurelio Saraiva:** quando  
**Eduardo Maçan:** uma  
**Aurelio Saraiva:** se  
**Eduardo Maçan:** treta  
**Aurelio Saraiva:** quando se tá rolando coisa de frontend, eh, eu tenho que ficar um pé atrás, porque muitas vezes a galera só quer fazer coisa porque tá lá modinha do do negócio e e as coisas de frontend também se se defazam muito rápido, né? Então,  
**Eduardo Maçan:** não.  
   
 

### 00:10:53

   
**Aurelio Saraiva:** se você  
**Eduardo Maçan:** E  
**Aurelio Saraiva:** não eh se você não não aposta em projetos que estão mais maduros no mercado, né? Eh, cara, você em dois anos você vai ter que migrar porque não vai ter ninguém mais dando manutenção naquilo.  
**Eduardo Maçan:** não. E e eu eu já tentei usar a metáfora do disco, né, da da roda para falar sobre frontend versus backend, né, porque assim também tem outra história, se você tá imagina o disco girando aqui, a velocidade no centro do disco é bem menor do que a velocidade nas bordas do disco,  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** né? Isso é, isso vale também para um, para uma estrutura até que endang de de produto, porque assim, no, no core você depende, você quer ter previsibilidade, né, você quer ter um, né, uma eh uma evolução planejada. Você não pode sair fazendo experimentos a torta direito com o core da sua aplicação. Eh, especialmente depois que você torna se torna uma empresa grande, como acreditas, como era o LX, etc. Não dá para ir fazendo  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** já no lado customer facing, no fronte, você precisa experimentar rápido, você precisa jogar coisas fora, você precisa às vezes você eh se justifica deixar um rastro de destruição ali, né?  
   
 

### 00:12:11

   
**Eduardo Maçan:** a natureza da coisa customer facing é muito mais dinâmica do que o, né? Então assim, também tem essa esse outro fator da natureza do do problema que você tá atacando, que também induz mais essa essa bagunça, né?  
**Aurelio Saraiva:** É, se for se fosse isso aí, cara, eu diria que eu estaria feliz, tá? O problema é que muitas vezes as pessoas assim, eu acompanho, tô na comunidade front algum tempo, né? Eh, a galera se apega, ah, não, o outro firmware renderiza a 0,05 miléso de segundo mais rápido do que o anterior. Então, todo mundo vai migrar para aquele lá porque o rendere é 005 mais rápido. Aí, aí você olha o problema que a pessoa tá querendo resolver na migração. A aplicação dela nem precisa desse tempo de renderização, sabe? Esse tempo de rendização é é uma interface de bolsa de valor que tá atualizando informação ali eh em real time, sabe? É completamente diferente, sabe? Então o pessoal meio que vai é muito extremista, né, no frontend  
**Eduardo Maçan:** E curto a  
**Aurelio Saraiva:** com  
**Eduardo Maçan:** carga,  
   
 

### 00:13:10

   
**Aurelio Saraiva:** essas  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** coisas. É, cara,  
**Eduardo Maçan:** Olha pro resultado, mas não olha pro problema.  
**Aurelio Saraiva:** não olha pro problema, né? E então tem tem isso, né? E aí o que a gente fez no cara no no frontend ali foi definir algumas coisas padrões, né? Então assim, cara, se você quiser fazer requisição HTP do front, é isso. Se você precisar de validação, é isso. Eh, se você precisar validação de esquema é isso aqui. E assim por dia, definindo algumas coisas que são básicas, né, em todos os frontend aí, né, e React também e uso de TypeScript como um padrão, tá? Então fica a dica aí de se você quiser estudar alguma coisa de frontend, né? Eh, cara, é Typescript, que é o que tá eh vai substituir o JavaScript completamente aí, tá? Nos próximos anos, tá?  
**Eduardo Maçan:** Type scriptри  
**Aurelio Saraiva:** Sim. Ele roda em cima do JavaScript, tá? Ele é ele ele é transpelado hoje, tá? Mas é existe vários projetos do Chrome e da Microsoft aí envolvendo, né?  
   
 

### 00:14:09

   
**Aurelio Saraiva:** Eh, envolvendo o próprio navegador já fazer a fazer o build da do Typecript em real time, né?  
**Eduardo Maçan:** bacana. Eu eu eu acompanhava eh a distância, né? Eu sei do do que mais ou menos do que se trata. Mais ou menos porque eu imaginava que fosse só o JavaScript com um pouco mais de rigidez em relação, como o próprio nome diria, né?  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** Em relação a a tipos.  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** Porque, cara, se tem uma coisa esquisita é a é como o JavaScript trata, as conversões automáticas de valores entre os tipos dinâmicos deles, né? E aquela coisa, se você faz uma coisa igual à outra, é da verdadeira. Você faz uma coisa igual, igual igual a outra, é outro comportamento. Mas aí às vezes um string multiplicada por um número é uma outra é uma outra coisa, cara. É,  
**Aurelio Saraiva:** É  
**Eduardo Maçan:** eh,  
**Aurelio Saraiva:** bem é bem é bem caótico. Então  
**Eduardo Maçan:** cara,  
**Aurelio Saraiva:** assim,  
**Eduardo Maçan:** que  
**Aurelio Saraiva:** aí é o TSCPT veio para para resolver, né?  
   
 

### 00:15:08

   
**Aurelio Saraiva:** Ele traz uma tipagem, né? Ele traz um pouco mais de segurança na hora de desenvolvimento, né? Cara, a fora uma série de recursos aí que é de linguagem de backend, ele traz pro pro front também, né?  
**Eduardo Maçan:** então, uma das coisas que eu apostava eh na na Globo pelo porque a gente tinha lá uma questão de performance muito grande, né, e a gente reescreveu um monte de coisas de da JVM lá. Eh, tinha coisa em Java, que era o principal, tinha coisas também em, como é que chama mesmo? Aquela mais funcional lá da que também roda em cima da JVM. Fugiu, fugi o nome agora que era o nosso fronte, era escrito um indine com também em cima da da JVM, mas era outra, enfim,  
**Aurelio Saraiva:** Ah, eu  
**Eduardo Maçan:** a  
**Aurelio Saraiva:** não  
**Eduardo Maçan:** gente  
**Aurelio Saraiva:** sei.  
**Eduardo Maçan:** a gente tava escrevendo, a gente escreveu todo o backending e reescreveu em GO. E assim, no final da das contas, quando a gente comparava a performance do mesmo serviço, escrito em Java e escrito em Go, ah, a performance tava parecida. Às vezes o serviço em Java até ganhava.  
   
 

### 00:16:19

   
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** A a  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** coisa que era absurda é a simplicidade de você ter um bináriiozinho pré-compilado na imagem subir, ela já tá rodando em Então você não precisar pré-aquecer a para escalar era uma maravilha em em Gol. E aí eu fiquei apaixonado por Gol. Daí eu falei: "Putz, gol é o, eu acho que se daquela época eu decidi que se eu fosse abrir uma startup eu faria ela em Python para 90% das coisas e em go 10% que eu precisasse de escala. Mas o eu o que eu achei que seria o próximo passo seria a compilação de GO em Web ASM e fazer as aplicações, né, tipo, já que e tinha um compilador de de Gol para Web ASM. Ele falei: "Não, cara, isso aqui  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** deve ser o futuro web ASM, rodar assim, compilar  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** as coisas e rodar diretamente no no browser. Eh, me parecia ser o caminho que ia tomar o lugar eventualmente do do de JavaScript derivados por conta da da sei lá da da integração com todo o universo de backend, de build, de deploy, de testes que a gente já tinha, sabe?  
   
 

### 00:17:36

   
**Eduardo Maçan:** Então não seria mais  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** o bom e velho CG Bim lá da de gerar tudo. Você interagir com com o dom, mas assim eh com uma linguagem própria e, enfim, não tão remendada quanto JavaScript, né, cara? JavaScript foi criado para passar parâmetro paraet Java, mas enfim. Vou falar um pouquinho aqui rápido das da da das questões aqui mais pressing que estão acontecendo ali. Ah, eu acho que agora o aquele a formação dessa nova tribo ganhou ali uma uma prioridade. Eh, eu até tava falando na sexta-feira, final do dia, eu prometi para En que ia fazer isso agora na segunda, né? pegar e coletar os os as propostas de nome dessa tribo paraa gente colocar num documento paraa gente discutir e dar um nome melhor que workflow experience.  
**Aurelio Saraiva:** Ah, chat GPT, cara, explica para ele ali, pede para ele assim sugerir nome de tribe de tecnologia para resolver. res ver esses problemas aqui.  
**Eduardo Maçan:** Check. Eu fiz, mas eu não fiz com chatt. Vou fazer com ele, eu prometo. E de repente pegar. Eu tô com um monte aqui desde o do Perplexity que eu ainda tenho um tenho uma promoção de um ano grátis da Claro, eu peguei,  
   
 

### 00:19:03

   
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** né? Então eu tenho Perplex, tenho aquele outro Manus também tava fazendo o Pô, vou pôr para  
**Aurelio Saraiva:** Eu  
**Eduardo Maçan:** todos.  
**Aurelio Saraiva:** tenho, cara, eu tenho um aqui. Put, esqueci o nome aqui. Cadê? Eu vou vou te mandar pô no link, tá? É que tá, eu uso bem pouco, tá? Eu assino e eu pago 10€ por mês, né? E tenho acesso a pelo menos 15 LLM diferente no mercado entre GG GPT, Gemin e  
**Eduardo Maçan:** Legal.  
**Aurelio Saraiva:** todos. Eh, aí eu posso escolher só o o qual eu quero, né? E eu consigo testar em praticamente todos.  
**Eduardo Maçan:** Não, muito bom. E aí eu eu fiz com Gemini, eu peguei com usando o nosso aqui, né? passei as coisas, porque eu gosto de usar o Google, porque aí eu não preciso, se tem o nome do Aurélio no meio do texto, eu não fico me sentindo mal, porque se você manda para acho que é aqui, pelo menos o Gemini diz que por contrato não pode usar isso para treinar nem Então não tem nada, não vai aparecer o Aurélio Saraiva em algum bet de treinamento do  
   
 

### 00:20:10

   
**Aurelio Saraiva:** Sì.  
**Eduardo Maçan:** Então eu faço Eu  
**Aurelio Saraiva:** É por isso, por isso que eu por isso que eh eu uso o chat GPT no no dia a dia, né? E eu uso a versão paga, né?  
**Eduardo Maçan:** também.  
**Aurelio Saraiva:** Justamente, cara, não dá para botar coisas ali e os caras saíam  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** usando.  
**Eduardo Maçan:** não. E se você fizer o chat do aberto, do gratuito, sem se logar, certeza que foi.  
**Aurelio Saraiva:** Não,  
**Eduardo Maçan:** Você  
**Aurelio Saraiva:** certeza. Se você fizer ali já era. Ja.  
**Eduardo Maçan:** é já é é base de treinamento. Então, e aí o o é o que nos leva a um outro ponto importante. Ah, todas as sugestões giravam em torno de customer experience e CX Ops. E aí, por exemplo, eu conversando com o Leandro que veio do Nubank, ele falou: "Ah, no Nubank tem essa mesma área e lá se chama CXOPS, que tem também esse grande painel que as pessoas fazem microfrontends ali para suas gestão, só que tem um grande framework que organiza isso e também fala das ferramentas tipo  
   
 

### 00:21:11

   
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** sales, force, etc, etc, né? Então assim, parece o nosso escopo, mas por que que eu eu nem no canal lá eu colei numa conversa com a Ena algumas sugestões que tinha visto no Gemini lá, eu  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** evitei qualquer sugestão que tivesse Cx Ops, porque é o que eu tava comentando, acho que eu não sei se foi com você textualmente ali falando, ah, sim, que a gente o momento agora a gente dar um propósito, escrever o propósito dessa tribo sem carregar qualquer tipo de vício. Então, se a gente chamasse de customer experience, já vinha ali toda uma carga de um papel que já existe, de um conceito que já existe para dentro desse novo.  
**Aurelio Saraiva:** Não.  
**Eduardo Maçan:** E aí,  
**Aurelio Saraiva:** E custom experience é a gente vai esbarrar em coisas que não são customer experience, por exemplo, porque o usuário interno, não é não é externo. E aí entra conflito com  
**Eduardo Maçan:** então,  
**Aurelio Saraiva:** user  
**Eduardo Maçan:** mas é  
**Aurelio Saraiva:** account acquisition CX, né?  
**Eduardo Maçan:** exato. E e assim é é um usuário interno que vai usar ferramentas para apoiar.  
   
 

### 00:22:16

   
**Eduardo Maçan:** E aí que vem a sugestões da LLM, né? O sucesso do cliente final, né?  
**Aurelio Saraiva:** Por que que a  
**Eduardo Maçan:** Porque  
**Aurelio Saraiva:** gente não  
**Eduardo Maçan:** ele  
**Aurelio Saraiva:** chama  
**Eduardo Maçan:** vai  
**Aurelio Saraiva:** de  
**Eduardo Maçan:** ter  
**Aurelio Saraiva:** opst?  
**Eduardo Maçan:** hã  
**Aurelio Saraiva:** Por que que a gente não chama de opstol?  
**Eduardo Maçan:** upstol.  
**Aurelio Saraiva:** Aí, ó, bem direto. E aí assim, ó, é ferramenta, é ferramenta de operação.  
**Eduardo Maçan:** É, acho que só só a cacofonia eu evitaria, porque sto em inglês é  
**Aurelio Saraiva:** É isso. Да, да,  
**Eduardo Maçan:** uma banqueta.  
**Aurelio Saraiva:** да. Да.  
**Eduardo Maçan:** Tudo bem, não seria tão tão ruim assim. Entãoí eu vou pegar um documento. Eu fui até ver se o o Jam Board ainda existia no Google, mas eles descontinuaram no final do ano passado. Eh, eu não queria fazer colocar isso num miro. Acho que eu vou botar num num Excelzinho. No Excel não, num num sheets mesmo.  
   
 

### 00:23:07

   
**Eduardo Maçan:** E só para catalogar as sugestões ali pra gente votar ou votar não, né? pra gente decidiu uma e e  
**Aurelio Saraiva:** Ah, cara,  
**Eduardo Maçan:** seg  
**Aurelio Saraiva:** se faz, cara, manda isso no canal lá, cara. Manda aí,  
**Eduardo Maçan:** não  
**Aurelio Saraiva:** vim cat no canal e pessoal vai selecionando ali também.  
**Eduardo Maçan:** é não vou vou fazer isso. E aí essa, mas por que que esse é um ponto importante? Porque ah, eu compartilhei com você um documento também agora e a a En falou assim: "Putz, o Aurélio não tá no canal nem na discussão, ele é uma pessoa fundamental". Falei: "Sim, concorda? Deixa eu corrigir essa essa falha que foi uma coisa que a gente foi criando à medida que que as coisas foram acontecendo e reagindo, né? Sem muito planejamento. Então, o canal  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** foi criado em função da daquela primeira reunião que a gente teve em no imperson e aí você não tava, eu não copiei, colei, enfim. E aí isso veio de como é que a gente faz a governança das ferramentas, que é o outro lado dessa tribo, não é?  
   
 

### 00:24:07

   
**Eduardo Maçan:** o lado de pegar, de unificar os MDOs e é o lado de gestão das ferramentas, que é o lado PVM da história que a gente quer trazer para dentro da mesma tribo. Então tem tem duas coisas ali que eu entendo que provavelmente surgiriam dois times ou dois papéis ali dentro dessa tribo, né? É um que vindo do do que é PVM hoje e outro vindo do que seria essa unificação dos  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** dos.  
**Aurelio Saraiva:** até até até porque é assim, por mais que é na mesma cri, eu acho que são dois conceitos completamente diferentes, né? Né? Então, eh, por exemplo, eu vou, é que eu bati o olho aqui em algumas coisas rápido no documento, né? Por exemplo, onfly,  
**Eduardo Maçan:** E aí?  
**Aurelio Saraiva:** né? Por exemplo, né, cara? Offly é uma ferramenta interna, é uma ferramenta nossa para para fazer. Agora ela é ela é uma ferramenta de de operação.  
**Eduardo Maçan:** Então  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** isso é uma outra coisa que na discussão eu falei: "Olha, vamos listar o que a gente tem e vamos e vamos caracterizar o que é e o que não é".  
   
 

### 00:25:09

   
**Eduardo Maçan:** E aí o que que eu eu dei  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** de sugestão pra gente caracterizar o que é? Eh, era uma ferramenta que se integra a nossa arquitetura. Então, por exemplo, sales Force, etc. Tem integração direta com a nossa arquitetura interna. Ela é uma ferramenta que é usada por operadores, por por usuários internos da Creditas. E qual que era o terceiro critério mesmo? Deixa eu ver. Ela é usada por operadores. Ela é uma ferramenta dessas e fugiu agora. Qual que era o terceiro critério que eu tinha colocado? Por isso que eu tenho que anotar essas coisas.  
**Aurelio Saraiva:** Нет.  
**Eduardo Maçan:** Então é assim, para que a gente, por mais que tá, é porque eu tava até preocupado com outras coisas como Flagsmith, o etc, que que estavam entrando dentro do contexto de PP de PVM,  
**Aurelio Saraiva:** Perfeito.  
**Eduardo Maçan:** mas que eu acho que não seria o caso desse desse grupo novo olhar.  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** Gira também, não.  
**Aurelio Saraiva:** é,  
**Eduardo Maçan:** São ferramentas de  
**Aurelio Saraiva:** eu  
**Eduardo Maçan:** apoio.  
   
 

### 00:26:09

   
**Aurelio Saraiva:** acho, eu acho que tem um, cara, eu acho que tem um conceito, cara, que dá pra gente aplicar que separa muito bem a o que que esse time deveria estar usando, tá, cara? A ferramenta, ela tá diretamente conectada com conversão com com o cliente, cara. Se ela não estiver diretamente conectada com o cliente, né, eh, com para pelo processo de originação, o processo de atendimento cliente, ela não deveria estar dentro desse time. Por exemplo,  
**Eduardo Maçan:** Então  
**Aurelio Saraiva:** cara,  
**Eduardo Maçan:** esse foi  
**Aurelio Saraiva:** gira, gira  
**Eduardo Maçan:** também.  
**Aurelio Saraiva:** não tá, ó, gira não tá, Xut não tá, flex de mich não tá. Aí quando a gente olha, pô, flex e seis esforço, se esforço tá conectado diretamente com a experiência porque ele tá na esteira, Zorro, ele tá diretamente conectado porque ele tá fazendo a ponte de atendimento com o cliente. Eu tenho os backoffice internos. essencial paraa esteira do cliente, né? Então, se a gente separar desse desse ponto, cara, o que faz parte da originação, né, dentro da experiência do cliente versus o que não faz, por exemplo.  
   
 

### 00:27:05

   
**Aurelio Saraiva:** Aí isso cai fora, cara. Onfly gira  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** de suitch.  
**Eduardo Maçan:** uma das sugestões da N foi algo na linha de origination tools, eh, para essa para essa tribo, porque aí estariam falando de ferramentas internas e externas e integradas  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** e que a gente passaria a reguin ali o dotadline da da responsabilidade da tribo em originação que iria até a formalização, né?  
**Aurelio Saraiva:** Isso, né? E eu colocaria que aí vai assim, não até a formalização, tá? Até todo o pós-venda também, tá? todo pós-venda, por quê? O tu pode vend a gente vai pegar em casos, por exemplo, lá em collection, Finobs que a gente tem um recupero que é tipo um seis for da vida de cobrança, que é uma ferramenta de interna ali, que aí a gente tem Greencare, que é outra ferramenta paraa gestão dos contratos internos, né, que  
**Eduardo Maçan:** Green  
**Aurelio Saraiva:** faz  
**Eduardo Maçan:** Care  
**Aurelio Saraiva:** parte do Greencare,  
**Eduardo Maçan:** é a mesma do de de recrutamento, não  
   
 

### 00:27:57

   
**Aurelio Saraiva:** não  
**Eduardo Maçan:** é?  
**Aurelio Saraiva:** do e não é greenhouse, o da  
**Eduardo Maçan:** Ah, é verdade. f\*\*\*-se.  
**Aurelio Saraiva:** eh então eh a gente tem um monte de ferramenta pós, né, eh pós originação compra Por exemplo, lá em BSP, na parte de contract, né, a gente tem a plataforma do banquinho, onde as pessoas olham o contrato das pessoas, se foi assinado, não foi assinado, se for desembolsado, não foi, né? Por que não foi desembolsado transferido. Então, eh, não pegaria só a originação aí, tá? Pegaria bem mais, tá?  
**Eduardo Maçan:** Então, e aí é onde eu acho que a gente deveria delimitar bem o escopo desse grupo, eh, colocar um propósito, claro, para esse grupo e aí por assim evitar customer successes, etc, etc, CX, que eram as as a sugestões principais dos LLMs ali. E também em parte por conta desse documento. A N deu uma olhada. Isso foi uma sugestão do André. Eh, o texto veio dele e a gente fez comentários e a gente começou a trabalhar agora em cima.  
   
 

### 00:29:01

   
**Eduardo Maçan:** Ele ele basicamente sugeriu uma governança de ferramentas assim, a ele como business o eh, ficaria responsável por dizer se uma ferramenta deveria ir ou não deveria ser usada e e depois tem uma o produto ficaria responsável pela por acompanhar uma implementação ou não sei o quê e engenharia por falei: "Cara, isso é é uma estrutura de projeto Eh, eh, waterfall clássico, né? Tipo,  
**Aurelio Saraiva:** assim  
**Eduardo Maçan:** em que  
**Aurelio Saraiva:** não,  
**Eduardo Maçan:** em que  
**Aurelio Saraiva:** não  
**Eduardo Maçan:** produto  
**Aurelio Saraiva:** parece funcionar.  
**Eduardo Maçan:** em que produto basicamente é um acompanhamento de gestão de projeto e engenharia só executa e alguém antes eh interface com o negócio e toma decisões. Eh, eu acho que a é uma coisa que tem que ser e a acha que esse papel do business oer precisa ser bem desenhado. Ele precisa ser desenhado de uma maneira que se que ele seja complementar, que ele seja auxiliar a Prodtec.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Mas a o protagonismo da da, né, da evolução disso tem que vir de Prodtec.  
**Aurelio Saraiva:** Sim, sim. Até que assim, na época eu tava lá com o Rodrigo Filho, tá, a gente já tinha estabelecido ali alguns processos que não teve nenhum processo que precisou da gente, né?  
   
 

### 00:30:13

   
**Aurelio Saraiva:** mais diretamente depois, mas eh que qualquer ferramenta nova que fosse contratada, que tivesse algum tipo de conectividade com arquitetura, com algumas coisas aqui, ele deveria passar por mim e pro Zãom para uma avaliação de técnica, né, se a gente deveria ou não contratar, né, justamente até para ver se ela, a ferramenta era aderente ao que a gente imagina de arquitetura, se ela não tá duplicando o esforço, sabe, de uma algumas outras coisas assim. Então  
**Eduardo Maçan:** Da.  
**Aurelio Saraiva:** tinha umas tinha umas camadinhas extras aí que a gente tava fazendo, beleza? Tem o Bizonizal que faz a aprovação, mas também tem uma uma etapa antes que passava, por exemplo, por mim, poran seguir adiante, tá? Várias camadinhas, tá aí antes de chegar em finance, né? por exemplo,  
**Eduardo Maçan:** Então, e eu acho até que essa tem uma poque andando agora com a Gênesis que não passou por isso, né? Nem você,  
**Aurelio Saraiva:** não.  
**Eduardo Maçan:** nem  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** o, mas a POC tá lá e o pessoal fazendo em alto fim. Mas então, e aí? É, é isso.  
   
 

### 00:31:12

   
**Eduardo Maçan:** Agora a gente tá numa fase, eu não vi quando que é a próxima reunião que a gente vai ter com o com o André para gente continuar discutindo esse modelo de governança. E aí na próxima eu vou eh vou puxar você também pra gente,  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** porque a ideia é isso, a gente desenhar como é que isso evolui com uma coisa bem eh product  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** mesmo, produto engenharia, desenhando o que seria melhor, levando em conta os interesses e as necessidades do nosso usuário interno, né? Ah, o usuário interno não quer ter cinco ferramentas e cinco abas diferentes do navegador. A gente Então, vamos eh a gente cuida, né, de fazer uma o nosso portal lá de operações, né, para para diminuir isso, entendeu? Eh, mas olhando pro não do ponto de vista do problema a ser de negócio a ser resolvido exclusivamente, mas olhando também para quem eh opera isso e e pro e paraa otimização de custos dessas ferramentas da empresa, né? Acho que esses são os dois  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** os dois pontos. Então, o negócio tem que vir meio que de produto engenharia, né?  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** Eh,  
   
 

### 00:32:27

   
**Aurelio Saraiva:** também acho, eu concordo assim, se o assim, se a gente quiser delimitar os copos dessa BU por enquanto só originação, tá? Para mim faz sentido, tá? Talvez até pra gente não abraçar  
**Eduardo Maçan:** não,  
**Aurelio Saraiva:** muita coisa, né?  
**Eduardo Maçan:** eu  
**Aurelio Saraiva:** Eh,  
**Eduardo Maçan:** eu acho  
**Aurelio Saraiva:** a gente pode a gente pode começar, mas eu acho que ela vai ela vai ela vai um pouco mais além, tá? Ela vai, eu acho que tem muita ferramenta pós originação aí também, tá? Mas eh, mas eu acho que vale a gente tentar, vamos focar talvez no na originação, né, que vai pegar todas as BU aí praticamente, né?  
**Eduardo Maçan:** É, eu acho que assim, se a gente conseguir já vai ser um escopo grande para caramba. Se a gente conseguir eh progressos com ele, aí a gente traz mais coisas para dentro, né?  
**Aurelio Saraiva:** É, eu acho, eu acho que se a gente conseguir avançar ali, né, naturalmente várias das coisas que a gente vai definindo em termos de estratégia de ferramentas internas, eh, automaticamente já é absorvida por eles, né, né? por exemplo, eh, tem aquele questão da unificação de backoffice, né?  
   
 

### 00:33:27

   
**Aurelio Saraiva:** Tipo, eu nem cheguei lá em collection, mas o time de collection que é pós originação, já tá fazendo integração por si só, né? Eles já tão indo já na nessa nessa direção, né? Então eu não precisei fazer nada muito, eu só precisei dar apoio, né? Explicar o  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** conceito e tudo mais, né?  
**Eduardo Maçan:** então, então beleza. Eh, vamos debater como é que vai ser o papel desse business owner. Eh, eu acho que você tem bastante também histórico e experiência ali nas situações passadas para trazer ali para pr pra gente evitar eh pra gente a gente repetir os acertos e evitar os erros, né? Acho que essa discussão com o Rodrigo Filho ali é uma coisa que a gente pode se  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** alavancar. E o André, ele não tá, eu não senti que ele tá eh  
**Aurelio Saraiva:** Qual que  
**Eduardo Maçan:** ele  
**Aurelio Saraiva:** é o  
**Eduardo Maçan:** tá,  
**Aurelio Saraiva:** o André tanto,  
**Eduardo Maçan:** é o  
**Aurelio Saraiva:** André?  
**Eduardo Maçan:** Zandoná, o André Zandoná é a proposta que ele seja a o representante de do negócio ali, business owner dessa iniciativa,  
   
 

### 00:34:28

   
**Aurelio Saraiva:** Ah, tá, entendi.  
**Eduardo Maçan:** entendeu?  
**Aurelio Saraiva:** É, não curto muito não. Vou dizer mistério, tá? Se deixar  
**Eduardo Maçan:** É.  
**Aurelio Saraiva:** por ele, ele quer quer substituir a empresa inteira pelo se force. Ele e o  
**Eduardo Maçan:** E Renato.  
**Aurelio Saraiva:** ele e o Renato. É,  
**Eduardo Maçan:** Bom,  
**Aurelio Saraiva:** eles querem substituir emprego pelos seus forços, mas não querem defender budget para pagar um monte de consultoria para migrar tudo. Aí a hora que chega a hora que chega o dinheiro e não quer não, não, não, não. Aí não defende porque o Ca é altíssimo para fazer a migração.  
**Eduardo Maçan:** né? Não. Pois é. Mas, mas eu não entendo como é que isso consegue ser, porque eh você defender o produto, mas não defender a migração pro produto, né? Parece estranho.  
**Aurelio Saraiva:** É, então é o ponto é que assim eles querem defender, né, mas querem que a gente tecnologia e produto, construa as argumentações de para aprovação de budget, né? Aprovação de budget, essas coisas assim.  
   
 

### 00:35:23

   
**Aurelio Saraiva:** né? Eles querem que a gente seja responsável por isso. É muito fácil, né? Vai lá. Eu eu quero isso e vocês se virem em defender para para dar certo.  
**Eduardo Maçan:** Bom, mas mas vamos lá. Eh, é o que a gente tem na mesa hoje, né? Esse é o setup, ele seria o o business owner. A a a perguntou para mim, perguntou pro pro Igor, né, se a gente já devia dar uma virada para outra direção. Eu eu senti assim eh propensão dele assim realmente te de discutir uma coisa,  
**Aurelio Saraiva:** M.  
**Eduardo Maçan:** de aprender, de evoluir, de fazer assim, não segundo como as coisas sempre foram, mas, né, eh, fazendo uma, criando uma coisa que que faz sentido dentro da cultura acreditas, mas se a gente vê que chega num ponto em que a coisa não anda, a gente acho que ainda tá em tempo da da gente se manifestar ali para En também.  
**Aurelio Saraiva:** Se não tiver outra opção, eh, cara, tranquilo, né? Eu acho que é, acho que é só bom e eh você ter essa noção também, algumas coisas. Por quê?  
   
 

### 00:36:36

   
**Aurelio Saraiva:** Tá, porque isso ajuda a gente na, na, na na narrativa, n? Como é que a gente vai fazendo algumas coisas para eh para contornar talvez um viés em termos de ponto, sabe?  
**Eduardo Maçan:** Sim. Não.  
**Aurelio Saraiva:** Então,  
**Eduardo Maçan:** Eh,  
**Aurelio Saraiva:** a gente a gente  
**Eduardo Maçan:** 100%.  
**Aurelio Saraiva:** usa, ou seja, a gente não vai tão aberto, a gente já vai com já um com direcionamento para poder ajudar a ilha a uma direção também, né?  
**Eduardo Maçan:** Então, o direcionamento pra gente é isso, é uma coisa product, né? Tipo assim, é olhando pro cliente, olhando pra tecnologia, olhando pras integrações. E negócio é um stakeholder, mas não é o definidor. E aí, como é que a gente, o negócio é como é que a gente desenha isso e, e sai com esse documento que todo mundo concorda, que ser a base de como essa tribo poderia funcionar. Eh, eu eu acho que a gente não vai ter maiores problemas em fazer isso, não, tá? Até  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** porque eu acho que é uma coisa é a gente colocar algo no papel, outra coisa é as pessoas se comportarem de acordo.  
   
 

### 00:37:35

   
**Eduardo Maçan:** Pode ser que pode ser que a gente coloque o negócio no papel e a gente veja o Renato, ele se comportando de uma maneira diferente daquilo. Mas o a intenção do do papel é a gente tentar formalizar ali o que que a gente entende que seria o funcionamento ideal e lutar por isso depois. Então,  
**Aurelio Saraiva:** Não. Sim. Faz, faz sentido,  
**Eduardo Maçan:** tô te arreban aqui para para construção disso junto da junto da gente.  
**Aurelio Saraiva:** não? Legal. A gente pretende fazer algum papo aí já no Impérston já. Eh, só pra gente se programar aí. Não sei se se presencial a gente quer fazer algo aí.  
**Eduardo Maçan:** Deixa eu só ver quando que é o próximo passo do Ó, eu já vou te incluir na na quarta, às 9 da manhã daqui.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Que horas é para você? Eh, 13.  
**Aurelio Saraiva:** Quarta-feira agora.  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** Ah, para mim é vitória de boa. Que é para mim é são 10:30 da manhã.  
**Eduardo Maçan:** não, às  
**Aurelio Saraiva:** Desculpa.  
   
 

### 00:38:32

   
**Eduardo Maçan:** 9  
**Aurelio Saraiva:** 10:30 da manhã. Não, são 2:30. 2:30 não, 3:30 da manhã. 3:30 da tarde, desculpa. 3:30 da tarde. Nossa, dá um deu deu um branco agora.  
**Eduardo Maçan:** da manhã, são 3:30. É isso.  
**Aurelio Saraiva:** Sim, porque 1 hora são 1 hora 8 da manhã.  
**Eduardo Maçan:** Tá bom. Então eu tô te chamando aqui, vou te adicionar na chama Governança Sistemas. A reunião. Te enviei aqui. Eh, eu vou estar eh no escritório nesse dia, mas é isso. Eu vou ser o único iners. Eh, a tá indo nas quartas-feiras, eu vou fazer esse esforço de semana sim, semana não também,  
**Aurelio Saraiva:** Boa. É, aí  
**Eduardo Maçan:** apesar  
**Aurelio Saraiva:** a gente lá  
**Eduardo Maçan:** de  
**Aurelio Saraiva:** a  
**Eduardo Maçan:** que  
**Aurelio Saraiva:** gente  
**Eduardo Maçan:** a semana  
**Aurelio Saraiva:** combina  
   
 

### 00:39:21

   
**Eduardo Maçan:** seguinte,  
**Aurelio Saraiva:** se eh aí lá a gente combina se a gente faz alguma presencial depois no Imperso também no mundo.  
**Eduardo Maçan:** bom, eu acho que seguramente a gente vai, provavelmente vai apresentar algum algum six pager pro Sérgio, alguma coisa assim, imagino eu, mas a gente define ali. Beleza, então meu chapa,  
**Aurelio Saraiva:** Beleza. É isso.  
**Eduardo Maçan:** vamos tentar arredondar isso daí, descobrir um nome e e já defender a a chegada dos engenheiros pra gente estruturar esse esse negócio. Eles já estão contratando um PM, tá?  
**Aurelio Saraiva:** Tô cortando PM.  
**Eduardo Maçan:** Aprovaram  
**Aurelio Saraiva:** Tá,  
**Eduardo Maçan:** uma vaga aprovaram uma vaga de producto manager já.  
**Aurelio Saraiva:** tá legal. Eu acho que se se a gente fosse aprovar uma vaga aí, tentar priorizar talvez um L, tá? E um STF primeiro, tá? Eh, tipo, só pra gente não trazer deve depois aí, sabe? Deve e não tem nenhum STF para ajudar a liderar o time e ajudar a definir, sabe? Eu acho que o EL e Stef tem que ajudar a definir o que que a gente quer também em algumas coisas.  
   
 

### 00:40:23

   
**Eduardo Maçan:** Boa. É, o que a sugeriu seria você e mais dois.  
**Aurelio Saraiva:** Não, eu tô ali de apoio, né? Eu não tô ali 100%, né? Tô dividido. Mas se tiver mais dois, tá tudo bem.  
**Eduardo Maçan:** Não, pois é, mas aí assim você com muito próximo, né? Acho que a ideia  
**Aurelio Saraiva:** Não,  
**Eduardo Maçan:** seria  
**Aurelio Saraiva:** eu e sim,  
**Eduardo Maçan:** um  
**Aurelio Saraiva:** eu vou est eu vou estar bem próximo, né?  
**Eduardo Maçan:** seria ter uma uma, sei lá, um envolvimento bastante próximo durante bastante tempo até esse negócio começar a engrenar.  
**Aurelio Saraiva:** Não, não tem problema. Aí isso aí a gente a gente resolve aí. É, eu vou é que assim, eu vou eu tô tem duas iniciativas principais que tô tocando, que eu falei, né? Eh, é user account, né? E essa de backoffice, né? São as duas se cruzam muito muito fortemente.  
**Eduardo Maçan:** sim, até porque existe um back office de Tá bom então combinado vamos seguindo aí eu ia dizer bom almoço para você, mas quem almoça agora sou eu, né? Você já  
**Aurelio Saraiva:** Não  
**Eduardo Maçan:** tá quase jantando.  
**Aurelio Saraiva:** agora tá na hora da merenda. Valeu aí.  
   
 

### A transcrição foi encerrada após 00:41:36

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
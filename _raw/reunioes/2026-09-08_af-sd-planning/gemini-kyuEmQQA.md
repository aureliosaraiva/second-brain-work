# **ð Observações**  

 set. 8, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjA5MDdUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?usp=drive_web&tab=t.8t14zpj3ehdd) 

  
  

### **Resumo**

Adoção do Harness e planejamento da apresentação com estratégias da versão 2.  
  
**Uso e adoção**  
Ferramenta alcançou 28% em PRs e 31% com inteligência artificial.  
  
**Estratégia da versão 2**  
Unificação de comandos proposta para remodelagem do produto.  
  
**Processo de Rollback**  
Necessidade de estruturar e documentar o processo na PR.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição de critérios de bloqueio para o Shi** O grupo debateu, mas deixou pendente de alinhamento com stakeholders a definição dos critérios e categorias de criticidade que bloquearão PRs geradas pelo Shi.

  

## **Alinhada**

  - **Restrição da V1 a correções e planejamento da V2** O grupo definiu que a versão atual do Harness (V1) receberá apenas correções de bugs, enquanto as melhorias maiores e aprimoramentos serão incorporados em uma nova versão (V2).
  - **Remodelação e unificação de comandos na versão V2** O grupo alinhou o lançamento de uma nova versão (V2) do Harness contendo novos nomes de comandos e a unificação dos comandos plan e spec para economizar tokens.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto, Aleff Alves Porto, Daniel Gonçalves\] Criar Apresentação Harness: Desenvolver material para a agenda de amanhã demonstrando resultados reais, comandos e métricas do uso da ferramenta.
  - \[Manoel Jose De Freitas Neto, Aleff Alves Porto\] Executar Feature: Realizar a execução de uma funcionalidade para exportar dados reais para o deck de apresentação.
  - \[Daniel Gonçalves\] Convidar Stakeholders: Chamar Eduardo Costa e Aurélio para participar da discussão sobre critérios de automação e revisão de código.
  - \[The group\] Preparar Material: Realizar reunião de alinhamento para finalizar a estrutura da apresentação de amanhã.

  
  

### **Detalhes**

  - **Uso e adoção do Harness**: Daniel Gonçalves apresentou dados sobre o uso do Harness, informando que a ferramenta alcançou 28,6% de utilização em Pull Requests (PRs) e 31% de uso integrado com inteligência artificial ([00:02:44](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.mktj7op9ixl0)). O objetivo estabelecido para a semana é continuar fomentando a adoção da ferramenta e focar na agenda de boas práticas programada para o dia seguinte ([00:04:54](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.c8ps18a16cb4)).
  - **Planejamento da apresentação de boas práticas**: Manoel Jose De Freitas Neto sugeriu que, para evitar falhas técnicas em uma apresentação ao vivo, a equipe deveria criar um deck baseado em uma execução real e exportada de uma tarefa ([00:08:11](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.jnuu73g2ti2y)). A equipe concordou com a estratégia de focar em resultados práticos e Daniel Gonçalves enfatizou a importância de incluir no material as evoluções recentes do Harness, garantindo que o público associe os resultados apresentados às melhorias implementadas ([00:13:54](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.lsurmjjdopc3)).
  - **Estratégia para a Versão 2 do Harness**: Aleff Alves Porto propôs o lançamento de uma V2 do Harness, que incluiria a unificação dos comandos "plan" e "spec" para economizar tokens, além de uma nova nomeação de comandos para evitar conflitos ([00:18:22](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.owqitrq8o60g)). A equipe debateu que a V2 representaria uma mudança significativa e uma remodelagem do produto, e houve consenso sobre a necessidade de definir o término da V1 e o início da V2 como um marco de produto consolidado ([00:19:59](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.1hmm31lrqegl)) ([00:25:45](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.nlaxf4sm2p9n)).
  - **Integração e Automação de Onboarding**: Manoel Jose De Freitas Neto destacou que muitos utilizadores não configuram o ambiente corretamente por acreditarem que o Harness resolve todas as dependências automaticamente ([00:19:59](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.1hmm31lrqegl)). Foi discutida a possibilidade de integrar o Harness com o "Fredo" e o "Cloud Code" para facilitar o setup inicial, o que permitiria configurações personalizadas por tribo, resolvendo a dependência de configurações manuais ([00:21:21](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.53jj93hmr3ue)).
  - **Posicionamento do Harness frente a outras ferramentas**: A equipe comparou o Harness com ferramentas como "Super Powers", "Open Spec", "Get Ed" e "Agent Skills". A conclusão das pessoas participantes foi que o "Super Powers" é mais adequado para tarefas menores, enquanto o Harness demonstra maior eficiência em tarefas de maior complexidade, validando o modelo de trabalho que a equipe está construindo ([00:30:31](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.bzzve034i1oq)).
  - **Configuração de criticidade para validação funcional**: Evandro Chimatti de Camargo explicou que a ferramenta "Shi" pode realizar validações funcionais, mas o sucesso desse processo depende da definição de categorias e níveis de criticidade que devem bloquear ou não um PR. A equipe debateu a necessidade de criar uma matriz de criticidade para evitar o excesso de comentários e ruídos nas PRs, concordando em envolver Eduardo Costa e Aurélio para garantir que os critérios atendam às necessidades da Acreditas ([00:37:05](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.wk58i1e7r13o)).
  - **Automação de correções e papéis dos agentes**: Daniel Gonçalves, Evandro Chimatti de Camargo e Manoel Jose De Freitas Neto discutiram como tratar os "Auto-fixes" ([00:41:55](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.t1aydme5az92)). Evandro Chimatti de Camargo esclareceu que o "Shi" pode atuar no auto-review, enquanto o agente de Aurélio pode lidar com as correções para evitar colisões entre agentes ([00:43:21](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.qi61xt462mpm)). O grupo considerou manter o "Shi" como um revisor e delegar as correções ao agente de Aurélio ([00:44:21](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.mic096n51c3u)).
  - **Processo de Rollback e organização**: Manoel Jose De Freitas Neto mencionou a necessidade de estruturar o processo de rollback, que ainda não foi analisado. A equipe concordou que este processo deve ser documentado na PR e pode ser integrado ao agente do Harness no ciclo de desenvolvimento ([00:45:28](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.mcs3oqi813v7)). Daniel Gonçalves encerrou definindo que a equipe organizaria horários para a preparação do material da apresentação antes da agenda de brainstorm do dia seguinte ([00:46:55](https://docs.google.com/document/d/19ZnlSQ7KNywt5ByPayfaGxEOKqDCNFqGXOvkyuEmQQA/edit?ouid=108913238464406425154#heading=h.hjx3p12il8qv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=tY_O_0mxl3oZ87rdHJOzDxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 8, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:04**

  

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** E aí,

**Daniel Gonçalves:** E tudo certo?

**Manoel Jose De Freitas Neto:** sério, mano? Pera aí, que as coisas

**Daniel Gonçalves:** Beleza. Também descansou no feriado, hein?

**Manoel Jose De Freitas Neto:** cani, velho. Você tá em tela PH ainda, né?

**Daniel Gonçalves:** Tô vou ficar aqui a semana e eu tenho gostado de ir para São Paulo no domingo. Eu já durmo lá, acordo segunda cedo lá mesmo.

**Manoel Jose De Freitas Neto:** Bo da Eu vou domingo para da fala.

**Daniel Gonçalves:** Você fica normalmente no tipo RBMB lá perto, lapel assim.

**Manoel Jose De Freitas Neto:** Ô, a primeira vez que eu vou vai ser no Herbendo, sabe? Então, tipo, calapé, eu eu tenho um irmão que que é comissário de voovo, então ele compra passagem para mim baratinho, aí é fácil demais.

**Aleff Alves Porto:** Olá,

**Daniel Gonçalves:** Pá, bom dia,

**Aleff Alves Porto:** bom dia. Bom dia.

**Manoel Jose De Freitas Neto:** E aí, velho?

**Aleff Alves Porto:** E aí, como é que foi de feriado aí?

**Daniel Gonçalves:** Suave.

**Aleff Alves Porto:** Muito bom. Você já voltou, Dani, ou você tá tá em Minas ainda?

**Daniel Gonçalves:** Não, eu tô tô em BH ainda.

  
  

### **00:02:44**

  

**Aleff Alves Porto:** BH, né? Porque você mora em Minas, né? Só que no interior,

**Daniel Gonçalves:** É,

**Aleff Alves Porto:** né?

**Daniel Gonçalves:** vou ficar aqui a semana.

**Aleff Alves Porto:** Ah,

**Daniel Gonçalves:** Cruzeiro perdeu, ganhou aí esse fim de semana Aíou.

**Manoel Jose De Freitas Neto:** Yeah.

**Aleff Alves Porto:** ganhou, pô. Mas agora não tá valendo mais nada. Tá ganhando.

**Manoel Jose De Freitas Neto:** Ó, velho, do paradense

**Daniel Gonçalves:** Ah, eu ouvi uma parada. O Caio Jorge e Mateus Pereira bateram boca lá para quem ia bater pênalti.

**Aleff Alves Porto:** Tretaram querendo, querendo ver quem é o protagonista do time, né?

**Daniel Gonçalves:** Só ver se o Evandro vai chegar que aí o aceite me deu aqui.

**Aleff Alves Porto:** Угуm.

**Daniel Gonçalves:** Essa semana ela é mais curta também.

**Manoel Jose De Freitas Neto:** Ja.

**Daniel Gonçalves:** Eh, até pegando como base da nossa retro semana passada também a ideia não é inventar cálculo de rota aqui. Eh, da última semana para essa a gente já teve uma um aumento no uso do harness. Eh, aqui peguei um retrato, né? Mas deixa eu ir na imagem. Isso aqui é o snapshot de semana passada. Aí a gente tá em 28,6% do uso do harness, do total de PRS.

  
  

### **00:04:54**

  

**Daniel Gonçalves:** E do total de PRS com IA, que é esse verdinho, a gente já tá batendo 31%. Então, eu vejo que a gente já tá melhorando vários pontos ali de seja do uso do Harness mesmo, da experiência pro Dev, ou eh as divulgações que a gente tem feito ali no canal e tal. E eu acho que uma grande aposta pra gente é essa série de agendas que a gente vai fazer começando amanhã, né, sobre boas práticas e afins. Eh, então acho que o foco da semana, né, eh, a gente pode definir o objetivo aqui, mas eu vejo que resvala bem no moral o uso do Harnis ali, né, seja em forma de divulgação ou melhorias. E aí, beleza? ver que você chegou aí. tava começando aqui. Eh, daí, né, tipo, esse aqui são é a mesma matriz de usada de semana passada, tipo as ideias que a gente tinha tido para melhorar o uso do Harnes. Algumas delas a gente fez, outras t em andamento e outras a gente ainda não iniciou. por exemplo, publicar o release sobre redução de comentários. A gente colocou lá semana passada, eh, eu vi que o Aleff começou ali essa atividade aqui do grill se a gente vai rodar de forma autônoma ou humanop.

  
  

### **00:06:35**

  

**Daniel Gonçalves:** Eh, o Manu também tem trabalhado ali na etapa de upstream, né, pra gente aprimorar ali o lado e tal. Então, assim, acho que a gente já tem algumas coisas em andamento dada a semana pequena também.

**Manoel Jose De Freitas Neto:** F.

**Daniel Gonçalves:** Eh, o que eu acho que caberia caso a gente conseguisse, né, começar a trabalhar nessa questão dos nomes dos comandos do Harms, eh, principalmente o plan ali, né, que eu acho que ele gera de conclusão com o plan nativo do cloud code. Eh, e esse cara aqui, ele tá não tá tão genérico, mas aí eu queria um help de vocês, eh, pra gente pensar juntos como que que a gente quer contar a história daqu dessa agenda de amanhã. Eh, é uma hora de agenda. Eh, eu acho que talvez a gente precisa definir um pouco o escopo do que que eu posso dar uma introdução bem rápida ali, mas eu acho que o legal é vocês mostrarem mesmo eh os doares ali, talvez algumas atividades, talvez a gente trazer alguns resultados assim. Eh, mas aí, tipo, esse cara aqui entre hoje e amanhã, né, como a agenda é amanhã de tarde, eu pensei da gente ter bastante foco nesse material ali de apresentação, certo? Então, assim, de objetivo da semana seria esse de continuar trabalhando, né, pro moral harness.

  
  

### **00:08:11**

  

**Daniel Gonçalves:** Eh, tipo, não tenho uma atividade específica que a gente sabe que vai subir o a adoção ali, né? Tipo, um conjunto de atividades,

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** mas em relação ao objetivo seria esse, né? a gente continuar fomentando o uso do dessa ferramenta.

**Aleff Alves Porto:** Show de bola.

**Manoel Jose De Freitas Neto:** acho que a gente pode fazer é se é fazer criar como se fosse um deck. Eh, e aí eu acho que eu posso até mandar o meu o deck do playbook que eu tô criando ali para vocês darem uma olhada agora. Eu tô mandando, eu tô colocando ele no script para facilitar a vida. E aí a gente pode fazer eleger uma primeira um um um alguma pegar alguma fat e botar para fazer, sabe? talvez já fazer hoje e exportar e criar um deck em cima dessa fature, porque senão vai ficar meio meio longo e aí de repente eu acho que a gente consegue gravar um vídeo para mostrar também, sabe? E aí eu vou vou Pode falar,

**Daniel Gonçalves:** É porque é é porque deixar pra

**Manoel Jose De Freitas Neto:** fala aí. Fala aí. Eu vou pegar, eu vou pegando aqui os negócios.

  
  

### **00:09:40**

  

**Daniel Gonçalves:** gente rodar coisas ali no agenda de uma hora pode ser pode dar pau, né? Eh,

**Aleff Alves Porto:** É que também quando tá rodando, a gente vai ter no mínimo ter uma pauta, né?

**Daniel Gonçalves:** sim.

**Manoel Jose De Freitas Neto:** Isso é, então é por isso que eu tô pensando, sabe? De repente a gente faz uma faz uma execução hoje, exporta essa execução numa sessão só, cria um deck em cima dessa sessão e aí a gente vai saindo, saca?

**Aleff Alves Porto:** É, acho, acho, acho mais viável.

**Daniel Gonçalves:** Boa. Да.

**Manoel Jose De Freitas Neto:** Deixa eu. Ah, acabou de balançar aqui. Deixa eu ver se o funciona do Facebook que eu tá Ah, deixa eu mostrar aqui para vocês. Aí eu vou mostrar, eu mostro o deckzinho que eu criei, tá? Legal que ele não tá, ele não tá jando. Então aqui, ó, eh aqui tem uma sessão, tem um TLDR e como ler o deck e como ler o playbook. Depois uma sessão de glossário. Eh, então que é o Harness, que é uma esteira, o que é esse composto aqui que é um negócio aqui do próprio do próprio ebook, um registro com texto, token, cas, tal, tal, tal.

  
  

### **00:11:17**

  

**Manoel Jose De Freitas Neto:** E aí aqui tem as sessões e algumas coisas desse tipo aqui, ó, termos internos, porque os comandos aparecem com prefixo e aí vamos lá. Por que que a esteira acumula? Explicando porque você perde token no em todo em todos o em todo o seu pé, em todo seu processo. Para quem é isso daqui, né? Então, como é para lá, só o que fica fora da promessa, que é a promessa desse playbook aqui, o que é as métricas de onde a gente, de onde eu tirei tudo, eh, como ler, que tipo de documento é E aí aqui passa a ser um um começo de índice, né? Aí vamos lá para paraa sessão três, que é o que morre quando a sua sessão morre. Fala muito sobre contexto, sobre o que que vai acontecer quando você tem a sessão e a sessão morre. Então isso aqui é mais ou menos umas boas práticas. Aqui são algumas perguntas que ele vai marcando aqui mais para incentivar ele a usar. Eh, porque essa sessão custa o que custa, que é o custo dos tokens e tal, o que é o autocompat, relê, tudo, o que é que são os modelos, o que é o effort, tem muita gente que não sabe que é effort, usa o defult mesmo que se lá que é um compressor de contexto.

  
  

### **00:12:46**

  

**Manoel Jose De Freitas Neto:** Eh, o que é uma stat status line? mostra aqui o o meu status para dar como exemplo. E aqui são algumas coisas que são que começaram a começam a ser obrigatórias ou recomendadas ou escolhas suas. Então, tipo, mostra o que é o aplica algumas coisas ali e aí aqui começa um obrigatório que foi o que o pessoal de Karoline ali falou. Então, effort fixado, band skills, reboot control, comissões, status line, cloud do repositório. Aqui são as coisas recomendadas que eu fiz. Então, RPK, o Auto compact, cloud sobre agente mod, os comandos do hardness e aqui algumas escolhas que são meio que pic aqui. Eh,

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** pode falar.

**Daniel Gonçalves:** é porque esse aí tá bem mais amplo, né? Tipo, não tá tanto do Harnes, né?

**Manoel Jose De Freitas Neto:** Não, exato, exato. É, é, é isso que eu tô falando. Deixa eu mostrar o deck que eu acho que facilita a vida.

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** Esse daqui é mais é o que eu vou mostrar, o que eu vou dar pros engenheiros, sabe?

  
  

### **00:13:54**

  

**Manoel Jose De Freitas Neto:** Mas eh eu acho que a gente poderia criar algo texo voltado pro Harnet. Deixa eu só pegar o deck aqui que eu acho que a gente pode fazer um deck muito similar. Rafa eu entrei para ela aqui. Eu entrei para ela aqui. Deixa eu só só tirar minha tela. E aí é é só eu tô só mostrando isso aqui para mostrar a o que é que dá, o que é que eu tava pensando de ideia, sabe? Tipo, a gente, esse aqui é o Deck, eh, eu acho que podia fazer algo muito mais par muito parecido com esse daqui, no sentido de falar sobre exatamente pegar esse pegar esse pegar uma sessão, mostrar todos os exportar essa sessão e mostrar Yeah. todos os comandos que essa sessão utilizou, sabe?

**Daniel Gonçalves:** Ah, isso é bom.

**Manoel Jose De Freitas Neto:** É. E aí é e aí cada e aí é um deck explicando por que a gente usou essa sessão, qual foi o objetivo do comando, qual foi o resultado do comando, os tokens que o comando utilizou e assim por diante, sabe? Eh, e aí depois eu acho que vale a pena a gente dar um playbook, um playbook desse aqui que eu mostrei meio que voltar por hard, sabe?

  
  

### **00:15:28**

  

**Daniel Gonçalves:** Mhm. na boa. Acho que funciona. E além disso, eu não sei se antes ou depois eh desse deck, talvez antes, que aí a galera já consegue associar. Que um ponto que eu pensei, por mais que a gente esteja divulgando os releas notes ali, eh, o pessoal também não lê muito, né? Tipo, tem algumas reações ali, um ou outro comenta e tal. Eh, não queria deixar maçante, mas talvez no início colocar eh alguns algumas evoluções relevantes ali do Harmes, né, tipo de questões de features e outros pontos ali, tipo o comando vai lá e faz, tal, que aí para reforça também, né? Tipo, além da comunicação A5 no em release ali também mencionar tipo, ah, agora tem isso, eu tenho aquilo, tem aquilo. Eh, que aí quando for rolar esse o deck, né, com mostrando os comandos que foram rodados ali naquela coisa, aí a galera já associar. Ah, então esse aqui foi esse aqui que rodou. eh, que eu acho que conta bem a história.

**Manoel Jose De Freitas Neto:** É exato. Eu eu eu concordo. Dá até pra gente fazer um vídeo, tá? Um voice over. O Alf tava tendo a ideia de a gente fazer um curso para um curso sobre o Hardness.

  
  

### **00:16:58**

  

**Manoel Jose De Freitas Neto:** Eu acho que é bastante bacana também, velho. E a gente precisa aparecer, velho. Pô, ontem ontem eu fiz um vídeo com Rey Jane que, mano, tá coisa linda aqui, velho.

**Aleff Alves Porto:** Rein é um aplicativo. Não manjo.

**Manoel Jose De Freitas Neto:** É uma é uma biblioteca de criação de vídeo por de criação de vídeo via HTML.

**Aleff Alves Porto:** Hum.

**Manoel Jose De Freitas Neto:** mandar para vocês aqui também vocês darem melhor. Ô, ficou muito divertido.

**Daniel Gonçalves:** Mas assim, esse curso não seria para amanhã, né?

**Manoel Jose De Freitas Neto:** Não,

**Daniel Gonçalves:** seria,

**Manoel Jose De Freitas Neto:** não trabalhou não.

**Daniel Gonçalves:** tá?

**Manoel Jose De Freitas Neto:** Pra frente mesmo.

**Aleff Alves Porto:** Talvez deixar no R pro o curso.

**Manoel Jose De Freitas Neto:** É, dá para usar aquele creditas o ler de um ponto que a gente tem pra gente fazer isso aí mesmo, certo?

**Daniel Gonçalves:** É, e tipo, serve para onarding de qualquer pessoa que tiver chegando.

**Aleff Alves Porto:** Uhum.

**Manoel Jose De Freitas Neto:** M.

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** Boa. Bom, então de

**Aleff Alves Porto:** Oh.

**Daniel Gonçalves:** evoluções para o harness seria o material. Eu acho que aí é tem essa parte também de rodar ou comando aí com alguma tese que a gente vai usar para como modelo ali pro deck.

  
  

### **00:18:22**

  

**Daniel Gonçalves:** Eh, esses caras aqui ainda estão em andamento e quem sabe a gente consegue, tipo, é uma semana curta, né, quatro dias apenas, eh, quem sabe a gente consegue começar também essa questão dos nomes, dos comandos.

**Aleff Alves Porto:** Eu

**Daniel Gonçalves:** Vocês acham que pensando em evoluções pro Harness, temos um plano?

**Aleff Alves Porto:** até tenho um ponto aqui que eu tava fazendo a comparação lá com superpers e aí eu até acabei o o relatório aqui. É, eu meio que criei uma brand V2 do Harness com algumas otimizações e ela o que mais muda ali para efeito ali de quem tá atuando é porque eu também unifiquei o plan com o spec para gastar menos token e talvez a gente possa lançar esses novos nomes nessa V2, sabe? Talvez pode integrar até com o que o Manu tá fazendo aí, que vai criar novos comandos e a gente ir melhorando essa V2 e lançar uma V2 bem bem impactante mesmo. Ó, tá mudando um pouco de nome por causa de conflito. Agora a gente não tá gerando dois artefatos por causa de economia de token. Agora tem comandos de brainstorm e eu acho que faz sentido, sabe?

**Daniel Gonçalves:** É pensando aqui, tipo, pro dev ele tem que na V2 ele vai ter que instalar as coisas de novo, fazer ter uma curva de aprendizado ali conhecer working change.

  
  

### **00:19:59**

  

**Aleff Alves Porto:** Não, mas o a curva de aprendizado seria o nome, né? O ele teria que saber o novo nome dos comandos,

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** mas vão, por exemplo, vai lá e faz, já vai encadear tudo, né? E também a gente vai ter novos novos comandos com esse tipo meio que puxado pro pro upstream.

**Daniel Gonçalves:** Boa. É, eu gosto da gente porque a isso até desmistifica um pouco porque o nome ainda tá muito associado a starter kit. Eu não acho que não é isso mais, né?

**Aleff Alves Porto:** Mhm.

**Daniel Gonçalves:** Acho que é harnessitas ali. Aí a gente pode lançar isso como de fato uma remodelagem mesmo da do produto ali.

**Manoel Jose De Freitas Neto:** Tem duas coisas, se a gente falar nisso daí, tem duas coisas que eu comecei a pensar. e umas uns feedbacks que eu recebi ali com esse playbook, que é É o, eu não sei o resto, tá? Mas ali o pessoal de las eles tinham na cabeça de que o harness era só isso, era instalar o harness e vida que segue ele configurava tudo para você. Eh, e aí eu expliquei que não, não é isso. Você tem que configurar o seu seu cloud MD, o seu cloud config settings.

  
  

### **00:21:21**

  

**Manoel Jose De Freitas Neto:** Você tem o Ras, ele só vai te ajudar com o SDFC, mas tem todo um outro mundo aí que você precisa configurar também. E aí, dado que eles entenderam isso, eles perguntaram:"Ah, mas por que que eu não posso só instalar o hardness e ele faz e tem um escrito que ele faz isso? Que ele faz isso que eu achei uma ideia interessante, cara. Porque hoje a gente tem o o Ifredo e o Ifredo ele, eu não sei como é que tá a taxa de uso dele, mas pelo menos no meu contexto ninguém usa, tanto ali em collections quanto ali em LA. Eh, e aí uma das coisas que eu tentei resolver isso foi criar a guia, né? Só que se a gente parar para pensar, a gente já tem um cloud code, o pessoal já tá acostumado com cloud code, é até fácil de instalar só o harness com o cloud code, se a gente usar só o o marketplace ad e o plugin instala, né? Se a gente cria uma uma um um barra onboarding barra preset que integra com até daria para integrar com a fred facilitaria muito a utilização dos dois, sabe?

**Aleff Alves Porto:** Tipo, é, eu acho que o Fredo ainda ele não tá não tá talvez muito bem sendo usado da maneira que tem que ser, né, irmão?

  
  

### **00:22:46**

  

**Aleff Alves Porto:** Porque eu acho que a ideia dele era esse mesmo de de fazer o setup ali. A gente escolheu um meio que base da factory, que a gente já instalava lá o Cavem e alguns outros plugins, até algumas configurações também, só que eh fica assim, tipo, se a gente lançar outra versão, a gente tem a dependência da galera ir lá e fazer o bumping. E e e tipo assim, tem o o baseline, mas outras pessoas poderiam criar o próprio setup, né, tipo para cada tribo, né?

**Manoel Jose De Freitas Neto:** Pois é, eu acho que o problema não é o Fredo, sabe? Eu acho que é porque as pessoas já estão acostumadas a usarem o cloud code e apenas o cloud code. Se a gente fizer algo que usa o Fredo por baixo e ele só usa o tipo barra setups, sei lá, facilitaria muito o uso dos dois, cara.

**Daniel Gonçalves:** É tipo abstrair isso pro Dev, eu não precisa preocupar com isso, né?

**Manoel Jose De Freitas Neto:** Pô, usar o frego, p\*\*\*\*, show de bola. Acho que não.

**Daniel Gonçalves:** Concordo.

**Aleff Alves Porto:** É, e uma que o ifredo ele nem é acoplado com cloud, né?

**Manoel Jose De Freitas Neto:** Exato.

  
  

### **00:24:07**

  

**Aleff Alves Porto:** Vai que um dia a gente quer mudar de de modelo aí.

**Manoel Jose De Freitas Neto:** Pois é, bicho. E aí, p\*\*\*\*? Aí desse jeito dá. Desse jeito dá pra gente, tipo, configurar os dois, sabe? Tipo, tem, a gente tem um hardware e ao mesmo tempo a gente configura o próprio setup da pessoa.

**Daniel Gonçalves:** que é um ponto que a gente já falou há algum tempo, né, sobre assim, né, tipo cada tribe ou alguma tribe específica ou personas específicas precisam de presos do Harness, né? Aí, tipo, fica customizável ali também.

**Manoel Jose De Freitas Neto:** né?

**Aleff Alves Porto:** Да.

**Manoel Jose De Freitas Neto:** Porque meio que assim meio que a gente tá fazendo isso com design system, sabe? Design system existin, mas a gente integrou o harness é o design system, então ambos funcionam em paralelo, vida que segue, dá para usar o design system sozinho, mas a gente usa o harness com sistema system. Eu

**Daniel Gonçalves:** Boa. Então acho que assim, a gente tem esses esses pontos para semana, mas me parece fazer sentido a gente já pensar estrategicamente ali nessa V2 mesmo, né?

**Manoel Jose De Freitas Neto:** eh eu acho que inclusive a gente precisa fazer que nem as o que a o que que a Carol fez ali pro artistas, sabe?

  
  

### **00:25:45**

  

**Manoel Jose De Freitas Neto:** Definir qual é o final da V1 e o começo da V2. Eu sinto que, pô, a gente tá na V1.65 alguma coisa e a gente só vai subir PR, subir coisa para corrigir. A gente não decide alguma coisa fo terminar isso aqui. Isso daqui é V1. Eh, terminou.

**Daniel Gonçalves:** É, eu acho que assim, esses pequenas melhorias aqui, elas vão ser incorporadas nessa V2 também, né? Eh, eu acho que a gente pode tratar V2 seria quando de fato os comandos vão ter nomes diferentes e tal, que aí já aproveita que é um produto novo, sabe? Aí todo nascendo,

**Manoel Jose De Freitas Neto:** Um grande break change.

**Daniel Gonçalves:** é, todo nascendo depois daqui vai ser V2, não vai ser V1 mais

**Manoel Jose De Freitas Neto:** Green green.

**Daniel Gonçalves:** acho que a gente pode começar a tratar. Eu não sei se a gente já tá fazendo isso, né, nas versões ali, tipo versões major minor no 1. 0 x milhões ali.

**Manoel Jose De Freitas Neto:** Ah, a gente até tá, mas é isso que eu falei, sabe? A gente não tem tipo um plano de dizer até onde a ver um vai.

  
  

### **00:27:17**

  

**Daniel Gonçalves:** Mm. Beleza.

**Aleff Alves Porto:** pensando,

**Daniel Gonçalves:** Aí pode falar.

**Aleff Alves Porto:** sei lá, pensando na agenda, a gente fazeria uma call aí para montar isso?

**Daniel Gonçalves:** Eu acho justo. Eh, talvez a gente podia pegar à tarde ali alguma agenda para tipo vou montar um esqueletozinho ali, tipo, mas eu acho que esse deck aí depende muito mais do resultado ali da de rodar esse eh alguma feature que a gente vai rodar ali para pegar esse resultado. Imagin se se a gente já sabe qual que a gente quer rodar. para usar como exemplo. Se a gente conseguir rodar hoje de manhã, por exemplo, aí de tarde a gente só monta com os resultados ali.

**Manoel Jose De Freitas Neto:** Não tem nenhuma coisa ali que dá para daria para fazer ali em alto ou alguma coisa assim tipo que eles estão muito próximo da gente.

**Aleff Alves Porto:** A gente tem aquela planilha, né?

**Manoel Jose De Freitas Neto:** É, dá até para fazer uma correção de segurança que é mais rápido.

**Aleff Alves Porto:** Como é que você tá, mano? Se você quiser, a gente pode parear, velho.

**Manoel Jose De Freitas Neto:** Ah, tô muito bem, cara. Não, tô tô de boa de agenda, velho. Dá para fazer assim.

  
  

### **00:28:54**

  

**Aleff Alves Porto:** Que aí a gente grava isso aí e começa a pensar nessa parte aí.

**Manoel Jose De Freitas Neto:** Dá para fazer,

**Daniel Gonçalves:** Boa,

**Manoel Jose De Freitas Neto:** dá para conhecer.

**Daniel Gonçalves:** boa. Eh, tá. Então agora pra versão atual do Harness, A1, a gente só passa a incluir coisas que sejam correções mesmo, tal, tipo essas novas melhorias que até o ALF comentou de eh aprimoramentos ali, né, tipo juntar spec plan e e afins. Aí, tipo, a gente já vai fazer da a V2 aí.

**Manoel Jose De Freitas Neto:** Upstream Pode entrar no V2 também.

**Aleff Alves Porto:** Concordo.

**Daniel Gonçalves:** Boa. Vai ser uma um release gigante aí,

**Aleff Alves Porto:** É,

**Daniel Gonçalves:** mas é justo para ser um V2.

**Aleff Alves Porto:** mas eu acho que a mudança de nome tem um impacto, sabe? M. O mudar o nome do comando tem que ter um impacto.

**Daniel Gonçalves:** Certo? E é de fato uma nova fase da do Harnes nosso, né? Ele deixou de ser um experimento de fato agora um produto.

**Aleff Alves Porto:** Sim. É, e eu tava até com comparei com Super Powers. Ô, o Super Powers é bem bom. Gostei também. Só que ele é mais talvez para tarefas menores realmente.

  
  

### **00:30:31**

  

**Aleff Alves Porto:** Tipo, ele são, ele é uma uma skill só. Tipo, eu chamei uma skill, ela ela me traz bem bem rápido o conteúdo, mas não é focada em várias tesques ali de tarefa, pelo que eu entendi, sabe? pelo que o próprio análise deu ali,

**Manoel Jose De Freitas Neto:** Eu

**Aleff Alves Porto:** ela tipo quanto menor a tarefa o superpers é melhor. Se a tarefa for maior ele vai perdendo tanta eficiência comparado ao harness. Eu acho que o Harnes é o contrário, tipo, se a tarefa é grande, ele tem uma eficiência boa.

**Manoel Jose De Freitas Neto:** acho que dá pra gente continuar inclusive nisso aí, tá? Eh, eu acho que dava pra gente fazer o fazer a mesma coisa que você fez,

**Aleff Alves Porto:** Mhm.

**Manoel Jose De Freitas Neto:** junto com esses três caras aqui, ó. Se você puder pôr aí no na tela. Deixa eu pegar aqui esses três aí são frameworkzinhos famosos que usam que se assemelham até mais com o o nosso do que o do que o super power, sabe? Super Pers ele não ele não tem um fluxo específico, sabe? Esses aí já tem.

  
  

### **00:32:04**

  

**Aleff Alves Porto:** Show.

**Manoel Jose De Freitas Neto:** Então tem o open spec que ele é como fosse um, ele tenta ser um padrão de de SDD. Tem o Get Ed Tony, que p\*\*\*\* é bem famoso para caramba também, e ele usa muito ele. E o agente Skills, que é um bagulho do Google que, mano, muita gente gosta dessa p\*\*\*\* aí.

**Aleff Alves Porto:** Ah, esse cara é muito famoso, né?

**Manoel Jose De Freitas Neto:** p\*\*\*\*, eu aprendi no JS com ele,

**Aleff Alves Porto:** É, esse cara é f\*\*\*\*\*.

**Manoel Jose De Freitas Neto:** tá vendo, ó? Tem tipo um um todos esses todos esses três tem como se fosse um workflow e o nosso, o que é muito similar ao que a gente também tá imaginando, sabe?

**Aleff Alves Porto:** É bem bem similar, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aleff Alves Porto:** Não acho válido. Acho que a comparação fica até mais justa, porque eu acho que o Super PS ele tem outra pegada ali, tipo uma pegada mais quem quer ter o controle mesmo, tipo, ah, vou rodar só isso aqui, ah, vou vou fazer um brainstorm aqui, mas talvez nem vou gerar nada, só mais um entendimento.

**Manoel Jose De Freitas Neto:** Tem um também que é alguma coisa de é é algum workflow de um maluco que eu esqueci o nome, mas ele é o CEO do Combinator lá.

  
  

### **00:33:23**

  

**Manoel Jose De Freitas Neto:** Eu esqueci o nome do, mas ele também é muito similar, muito, faz muito sucesso e é muito similar o que a gente faz, sabe? Mas é muito voltado, não é voltado para código em si. Esses três são voltados para para projeto, para código, ó. É isso daí que eu tava pensando da gente fazer amanhã, sabe? Ó, tá vendo? Action, só que é mais elaborado, né?

**Daniel Gonçalves:** Ah, eu acho que rola por mostrar o o que que você comandou e o que que gerou de resultado, né?

**Manoel Jose De Freitas Neto:** Mhm.

**Daniel Gonçalves:** Acho que é isso mesmo.

**Manoel Jose De Freitas Neto:** É assim, já usei os três, tá? Não tenho opinião. Não tenho opinião sobre nenhum dos três. Os três são muito bons. Do dos três o melhor é o openect. Pelo menos para mim o get o getd é irritante. O open spec também é irritante, mas é menos. E o agente, E o agente, outro agente que usa lá do é tipo, sei lá o que que ele tentou fazer ali, mas não curtindo tanto.

  
  

### **00:34:59**

  

**Aleff Alves Porto:** Acho que dá para ter tarefas no board aí para ti essas comparações. Vai lá, chupa um token, mas dá, dá para rodar, né?

**Manoel Jose De Freitas Neto:** Pô, precisa usar redom. Larga a mão do que usa o red room.

**Aleff Alves Porto:** Como é que chama?

**Manoel Jose De Freitas Neto:** Red room.

**Aleff Alves Porto:** Não conheço.

**Manoel Jose De Freitas Neto:** Você vai, você vai curtir, você vai curtir para caral.

**Daniel Gonçalves:** Boa aí, Ô, Evandro, sobre o Xi, eh, não sei como exatamente tá o roadmap, mas a gente eh pensando que se a Não vai continuar mesmo com Code Rabbit, né? Dado que a gente vai conversou ali na retro, né? Tipo, a gente vai focar bem em ferramentas sem humans. Eh, você acha que com e o estado atual ou tipo perto de onde a esteja chegando, a gente consegue chegar nessa etapa de validação funcional em ambiente de periodo, tipo o deve não ter que mais verificar a implementação da I, sim, o output da da featur que é que seja tenha sido implementado, ele vai lidar no ambiente e não o código. Tá mutado.

**Aleff Alves Porto:** Você não tá mutado, parece, né? Mas não te ouvindo,

  
  

### **00:37:05**

  

**Evandro Chimatti de Camargo:** A m\*\*\*\*

**Aleff Alves Porto:** p\*\*\*\*.

**Evandro Chimatti de Camargo:** do computador pegou o dispositivo errado.

**Aleff Alves Porto:** Yeah.

**Evandro Chimatti de Camargo:** Eh, resposta curta, sim. Resposta um pouco mais extensa. Varia muito de como a gente vai configurar o processo de review. Hoje a gente tem três níveis de ah de crítica. Um é tipo rapidinho, o outro ele é um pouquinho mais crítico e o último é parecido com o assertivo do Code Rabbit, que é assim, acha pelo em ovo, entendeu? Eh, outra coisa que a gente vai precisar definir, conversar é o que que vai bloquear. Entendeu?

**Manoel Jose De Freitas Neto:** Так.

**Evandro Chimatti de Camargo:** Imagina assim que o o X rodou e aí ele achou, sei lá, 15 problemas, possíveis problemas. Eh, ele vai categorizar em cinco níveis de criticidade e é, se eu não me engano, em oito ou nove categorias, tipo bug, eh, segurança, eh estética, qualidade de código, PB Rivapó. Então, primeiro definir quais quais categorias podem ser um bloqueio, quais tipo assim, beleza, levantou um problema, mas isso aqui não vai impedir que o a fita vai pra produção.

  
  

### **00:38:13**

  

**Evandro Chimatti de Camargo:** E qual o nível de criticidade pra gente gerar essa matriz? Vão ser bloqueadores. Então, por exemplo, segurança crítico, bloqueia, segurança alto, bloqueia, segurança médio bloqueia, segurança low, avisa. Eh, code quality de medium para baixo, sei lá, nem posta, entendeu? Nem nem levanta esse problema para mim. Vai diminuir a quantidade de texto que eu vou gerar na PR. Então, talvez facilite pro dev, ao invés de ter que resolver 30 trads, resolver quatro, entendeu? E aí a gente pode confiar que o processo vai tá assim, ah, mas ele gerou um falso positivo, a gente vai refinar isso ao longo do tempo, entendeu? Mas a gente vai poder confiar no processo assim, X rodou, não achou. achou problema estrutural, não achou problema de segurança e não tem nenhum bug de médio para cima, pronto, ele vai dar o approve entrar o automerg, a gente consegue entrar na validação regional, entendeu? Mas sem definir bem esses critérios antes, e eu acho que aí é legal, nós todos, o Aurélio, eh, e quem mais vocês acharem ali que pode contribuir fortemente na visão do Acreditas de o que bloqueia, o que não bloqueia, entendeu?

  
  

### **00:39:27**

  

**Manoel Jose De Freitas Neto:** Eu a gente vai ter um um brainstorm amanhã e eu acho que vale a gente levar ess exatamente essa discussão para amanhã. E aí, nesse sentido, eu convidaria o Edu Costa paraa gente trocar essa ideia e claro também convidaria o o Aurélio. O Aurélio também precisa estar aí porque o o Edu Costa no Code Rabbit ele é além de ser o príncip, um dos principles, né? Ele também é o que mais tem, tirando o bote do Aurélio, ele é o que mais tem, como é que é o nome? Rate limit do CW. Então ele é o humano com mais rate limit, né, tirando o bote. Mas eu gostei muito dessa ideia do do Evandro e eu fiz ontem, fiz na sexta-feira, eu fiz uns uns code reviews com a Cáela do Code Rab diversas coisinhas pequenas, só que eu falei:"Pô, só comenta o que for major para cima". Aí ela comentou em lá em lá e foi sucesso. Tipo, ela fez acho que três comentários. Aí eu acho que vale a pena a gente decidir se se não tá decidido aí. Eu acho que vale dar isso na na minha opinião opcional é dar isso na mão do desenvolvedor, deixar o cara configurar.

  
  

### **00:40:54**

  

**Evandro Chimatti de Camargo:** É, dá para configurar nível de Apple, tá? Mas assim, eh, pra gente não ter que fazer 3.000 configurações diferentes na mão de uma vez, eu acho que é legal definir o que que é um padrão, assim, minimamente são. E aí a gente poder refinar a nível de repositório, falar:"Não, esse repositório aqui ele desvia do padrão da organização e ele vai funcionar desse jeito." Beleza? Aí você vai lá e escreve o XML dele e tá tudo certo, porque senão do jeito que por exemplo, eu tenho Fing de code quality nível info e low sendo postado pelo

**Manoel Jose De Freitas Neto:** Угу.

**Evandro Chimatti de Camargo:** Shi. Aí por isso que dá 30 post numa tradu

**Aleff Alves Porto:** É, tipo, a minha visão é seria essa e tipo o mínimo de comentário

**Daniel Gonçalves:** M.

**Aleff Alves Porto:** possível, só comentar coisa brusca. E aí o dev tem que olhar o PR e falar:"Ó, eu achei isso aqui, o Xi não achou". E aí ele fala:"Ó, eu acho que dá para ir fechando o Xi mais.

**Evandro Chimatti de Camargo:** Isso.

  
  

### **00:41:55**

  

**Aleff Alves Porto:** Porque se for se for o contrário, vai dar a mesma sensação de, pô, de cansaço, de revisão ali, de muito muito comentário. Eh

**Daniel Gonçalves:** Mas assim, até os apontamentos, alguns deles o Autofix corrige, né? Ou a gente seria tipo todo apontamento do X ter um mano ir lá e decidir se corrige ou não, porque se tem uma autofixa aí não importa tanto,

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** né? C'est

**Evandro Chimatti de Camargo:** É, é que a única coisa importante lembrar autofix é o seguinte, uma vez que o o X faça o autofix, aquilo que Aurel falou, ele vai se tornar um contribuidor na PR, daí não, ele não vai ter poder de aprovação, entendeu?

**Manoel Jose De Freitas Neto:** Mas sobre isso daí, eu acho que a gente tá coberto em dois sentidos. Primeiro, o para quem usa o Harness já tem o babysit lá. E segundo, eu acho que a gente podia fazer o Xi,

**Aleff Alves Porto:** Eu

**Manoel Jose De Freitas Neto:** trabalhar em conjunto com o zelador. E aí, ela o Xi, a gente trata ele como o o reviewer e apenas e o e se a gente quiser fazer com que o o XI faça o outfix também, ao invés da gente fazer o code review, o fix no próprio PR, fazer que nem o Code Rapt faz de abrir um PR em cima para ele, sabe?

  
  

### **00:43:21**

  

**Manoel Jose De Freitas Neto:** Eu acho que facilitaria a vida, mas eu concordo.

**Evandro Chimatti de Camargo:** Tá.

**Manoel Jose De Freitas Neto:** Mas eu eu sou muito mais a ideia de fazer com que o zelador faça al pizza.

**Daniel Gonçalves:** É, o Autofix,

**Manoel Jose De Freitas Neto:** Aí a gente foca no

**Daniel Gonçalves:** eu acho que pensando na arquitetura, acho que tem que ser um agente separado mesmo do revisor.

**Evandro Chimatti de Camargo:** Então, no fluxo autônomo ele já é o agente do Aurélio, entendeu?

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** Porque o XI vai ter o papel de auto review e o agente do Aurélio faz as fix. Aí você não tem essa colisão. Mas tem um outro porém, por exemplo, se você quiser que o o XI faz, porque assim, a ideia do XI ter um um autofix, eh, você poder delegar uma PR, ele fazer o auto review, o autofix e aí você ir lá revisar para dar o OK. Quando que isso faz sentido? Por exemplo, as per depende da bot, então não tá ainda casado isso, mas a minha ideia com isso no princípio é o seguinte, depende da bot vai jogar uma tag específica lá na PR e se aquele repositório tem um auto review ligado, o SH faz o auto review.

  
  

### **00:44:21**

  

**Evandro Chimatti de Camargo:** Se aquela tag tiver presente, ele faz o autofix sem ninguém precisa dar o comando e vai itterando até não ter finding, até ele aprovar a PR. Uma hora que ele aprova a PR, cara, em teoria aquilo ali tá pronto para você em mererge a única coisa é que como foi feito inteiramente por IA, num primeiro momento, a gente, né, aguardaria antes de fazer o merge. Mas não sei, eh, é algo pra gente pensar. Acho que de todos os cenários que a gente quer resolver, o agente da Auréo já faz isso hoje no geral.

**Aleff Alves Porto:** Eu

**Evandro Chimatti de Camargo:** Então eu eu nem olho, não tô nem olhando muito para autofix do chi, eu tô pensando nele mais como um bom convieer.

**Manoel Jose De Freitas Neto:** É,

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** mas eu acho que daria, mano, pra gente, tipo, tipo, que nem a Baby Cit faz hoje, dá para solicitar que o Code Rabbit faça o review. De repente, dá para solicitar que o code que o que que o TI peça o fix do uselador. Só que eu não sei como que tá isso hoje, sabe?

**Aleff Alves Porto:** eu acho A, eu acho válido isso aí, porque aí o Babysit já fica um fluxo à parte, né?

  
  

### **00:45:28**

  

**Aleff Alves Porto:** Não do cloud ali ficar escutando. Por mais que eu acho legal ali, acho ainda meio que tá muito na máquina do dev essa questão do autofix ainda. É, acho, eu gostei dessa ideia aí.

**Daniel Gonçalves:** que aí já pensando no longo prazo, de fato, a gente quer deixar de que esse fluxo autônomo seja local, né?

**Aleff Alves Porto:** Uhum.

**Manoel Jose De Freitas Neto:** Aí não podemos e não podemos esquecer do processo de rollback, né? Eu ainda não confesso que eu ainda não olhei para isso.

**Aleff Alves Porto:** Mas o processo de rollback,

**Daniel Gonçalves:** Sim,

**Aleff Alves Porto:** ele teria que ser um documento na PR, teoricamente.

**Manoel Jose De Freitas Neto:** A primeira a primeira vista a primeiro momento. Sim.

**Aleff Alves Porto:** É, beleza. Ele dá para agregar no Harness mesmo, no nosso agente.

**Daniel Gonçalves:** sim. Eu vejo ele mais aqui no development loop e não tanto no review, né?

**Aleff Alves Porto:** Boa. Tá, tá fluindo.

**Daniel Gonçalves:** Eh, beleza. Eu vou ver se na agenda de brainstorm amanhã uma hora ali o o Eduardo ele consegue participar também. Como tá meio em cima e esse povo costuma ter uma agenda bem difícil, né? Eu vou olhar ali certinho se eles conseguem.

  
  

### **00:46:55**

  

**Daniel Gonçalves:** Sen não, eh, eu olho um outro momento ali pra gente falar exclusivamente desse tema, que eu acho que é relevante pra gente definir próximos passos ali. E eu ia perguntar também, tipo, a gente tem essa agenda manhã à tarde e essa brainstorming, teoricamente é amanhã toda, né? Quase a manhã toda, tipo 12 horas ali. Vocês gostariam de ter mais tempo pra gente trabalhar em cima do material da apresentação de tarde ou tá OK ali o esse brainstorm amanhã mesmo?

**Aleff Alves Porto:** Hum. Eu acho que a gente precisa ter mais tempo, pelo menos uns,

**Evandro Chimatti de Camargo:** Este é de 30 minutos deve as

**Aleff Alves Porto:** sei lá, umas meia hora hoje, no final da tarde ali.

**Daniel Gonçalves:** Sim. Não, hoje com certeza.

**Aleff Alves Porto:** Ah,

**Daniel Gonçalves:** Eu falo é amanhã de manhã mesmo.

**Aleff Alves Porto:** tá, cara. Acho que depende do que a gente conseguir fazer hoje.

**Daniel Gonçalves:** Uhum.

**Aleff Alves Porto:** Acho que também vai ser bem natural lá. Acho que não tem tanta.

**Daniel Gonçalves:** É, tipo, não tem muito o que a gente estudar para apresentar, né?

**Aleff Alves Porto:** Uhum.

**Daniel Gonçalves:** também mostrar o que que a gente já sabe.

**Aleff Alves Porto:** Isso. Acho que por enquanto não. M.

**Daniel Gonçalves:** Beleza. Acho que de planning seria isso mesmo. Beleza,

**Aleff Alves Porto:** Show de bola.

**Evandro Chimatti de Camargo:** Fechou.

**Manoel Jose De Freitas Neto:** fe Não,

**Evandro Chimatti de Camargo:** Alô.

**Daniel Gonçalves:** valeu,

**Evandro Chimatti de Camargo:** Valeu,

**Daniel Gonçalves:** pessoal. M.

**Manoel Jose De Freitas Neto:** gente.

  
  

### **A transcrição foi encerrada após 00:49:20**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
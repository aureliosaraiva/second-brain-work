# **ð Observações**  

 jul. 23, 2026

## **1:1 - Aurelio / Daniel**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [1:1 - Aurelio / Daniel](https://calendar.google.com/calendar/event?eid=NWhnaWhmZTQ0MzhpZWVtZzVhOTZoajZmcDQgZGFuaWVsLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?usp=drive_web&tab=t.cbeb8rjlup6b) 

  
  

### **Resumo**

Reunião de alinhamento técnico sobre automação de IA e fluxo de trabalho com foco em resultados.  
  
**Automação e gargalos de IA**  
Atrasos burocráticos impedem a adoção integral de novas ferramentas de IA. A revisão humana permanece obrigatória pois bots não possuem aprovação automática total.  
  
**Progresso e limitações técnicas**  
Projetos em estágio alfa apresentam resultados satisfatórios apesar de limitações contratuais no acesso a modelos de linguagem avançados. Ferramentas atuais focam em automação de backlogs e pull requests.  
  
**Performance e integração futura**  
Bot de automação processou 50 solicitações de pull em 3 dias com foco em segurança e refatoração. A equipe avaliará a integração do Jira após o retorno de férias.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves\] Adicionar Ponto Desenvolvimento: Incluir um tópico sobre o desenvolvimento de software na apresentação da reunião de Muffle. Focar o conteúdo nas frentes de backoffice e collections.
  - \[O grupo\] Integrar Jira Loop: Agendar uma reunião após o retorno das férias do Aurelio para conectar o Jira ao fluxo de automação. Discutir a integração de tarefas complexas no sistema.

  
  

### **Detalhes**

  - **Alinhamento de Fuso Horário**: Daniel Gonçalves e Aurelio Saraiva discutiram a diferença de fuso horário entre suas localidades para coordenar melhor os horários de almoço, observando que a diferença atual é de uma hora devido ao horário de verão ([00:03:49](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.7sltqbf792wb)).
  - **Iniciativas de AI Loops e Ferramentas de Revisão**: Daniel Gonçalves relatou que a implementação da ferramenta Code Rabbit para os loops de IA da Factor está atrasada devido a processos burocráticos de diligência prévia com a Infosc. Diante disso, a equipe está testando o Gemini e o GitHub Copilot, notando que o Gemini, ao contrário do esperado, ainda não realiza a aprovação automática de solicitações de pull, mantendo a necessidade de revisão humana ([00:04:43](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.e59dt2l5kb6z)).
  - **Status do Projeto de Aurelio Saraiva**: Aurelio Saraiva informou que o progresso de seu projeto foi compartilhado com a liderança, incluindo Malu, Maçã e Ricardo, para fornecer um contexto abrangente dos resultados sem focar estritamente em aspectos técnicos ([00:06:07](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.6arpouukyegb)). O projeto ainda encontra-se em estágio alfa e Aurelio Saraiva planeja apresentá-lo para a equipe de Fation em breve, visando integrar o desenvolvimento em testes de fluxos de trabalho ([00:07:18](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.hsdnoqnr51iq)).
  - **Desafios Técnicos e Modelos de IA**: Aurelio Saraiva discutiu limitações técnicas ao trabalhar com Kotlin, mencionando que a indisponibilidade de acesso a modelos como Claude 3.5 Sonnet ou Opus via AWS Bedrock, por questões contratuais, obriga o uso de outras versões disponíveis, como o Claude 3 Sonnet, que tem apresentado resultados satisfatórios ([00:07:18](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.hsdnoqnr51iq)).
  - **Limitações na Revisão de Código e Aprovação Automática**: Daniel Gonçalves e Aurelio Saraiva concordaram que nenhum modelo de IA atual é capaz de analisar um repositório inteiro com eficácia, limitando a revisão a trechos específicos de código ([00:08:37](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.myymdjgdlrmw)). Aurelio Saraiva destacou que, embora utilize o GitHub Actions para processar revisões, as configurações da organização impedem que bots aprovem e mesclem o código sem a intervenção de um usuário humano, o que mantém um gargalo no processo ([00:09:49](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.uz8712mj0iar)).
  - **Eficiência e Papel Humano no Fluxo de Trabalho**: Aurelio Saraiva explicou que seu fluxo de trabalho automatizado gerencia a criação de backlog, refinamento e abertura de solicitações de pull, mas ressaltou que a intervenção humana permanece necessária para a aprovação final, embora o processo tenha eliminado gargalos de descoberta e especificação ([00:12:00](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.hgsz11te0m22)).
  - **Licenciamento de Ferramentas e Ausência de Participante**: Daniel Gonçalves observou que, embora o licenciamento do Gemini Assistant possua um limite de 20 usuários, as equipes têm conseguido acelerar a revisão de código com o auxílio da ferramenta, mantendo a necessidade de um revisor humano ([00:13:09](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.5m52bbdfl8qg)). Aurelio Saraiva comunicou que estará de férias na próxima semana e sugeriu que Daniel Gonçalves apresente apenas um resumo de alto nível sobre o projeto, caso seja necessário, nas reuniões subsequentes ([00:14:23](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.pfqsqarve3pa)).
  - **Métricas de Desempenho e Integração Futura**: Aurelio Saraiva apresentou resultados preliminares, indicando que seu bot conseguiu mesclar automaticamente cerca de 50 solicitações de pull em três dias, focadas em correções de segurança, refatoração e cobertura de testes. Daniel Gonçalves planeja incorporar esses dados em uma atualização para as áreas de backoffice e coleções ([00:15:32](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.ivvvuk42u8vq)). Aurelio Saraiva sugeriu avaliar a integração do Jira ao loop de automação após seu retorno das férias, focando em tarefas de refatoração e investigação de bugs, visto que funcionalidades complexas de interface ainda exigem maior evolução tecnológica ([00:16:45](https://docs.google.com/document/d/1-fCep31YDOWnbx-W17tl-CaUXEcFeODF_pzXIibcER4/edit?ouid=108913238464406425154#heading=h.gde8etvef17b)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nQ2iUuuN9JFH6vFn7CCnDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 23, 2026

## **1:1 - Aurelio / Daniel - Transcrição**

### **00:03:49**

  

**Daniel Gonçalves:** Ah, e

**Aurelio Saraiva:** E aí,

**Daniel Gonçalves:** aí?

**Aurelio Saraiva:** tudo bom? Cadê cadê você? E aí, Daniel?

**Daniel Gonçalves:** Beleza.

**Aurelio Saraiva:** Beleza.

**Daniel Gonçalves:** É quantas horas daí? É

**Aurelio Saraiva:** Ah,

**Daniel Gonçalves:** quatro.

**Aurelio Saraiva:** agora isso. Agora são qu Não, agora são 5 horas.

**Daniel Gonçalves:** Tá no horário de verão.

**Aurelio Saraiva:** Sim. Horário de verão. Horá.

**Daniel Gonçalves:** Tava na Ah,

**Aurelio Saraiva:** Em outubro passa para 4 horas.

**Daniel Gonçalves:** eu tava na dúvida. Qual horário que servia? Porque eu tava marcando no horário de almoço daqui, né?

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** Aí esse aí é um problema.

**Aurelio Saraiva:** Ah, não, mas o horário do almoço é meio-dia. É, é que assim 2 horas é horário de almoço da tarde, que é o horário agora aqui,

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** né? Só que eu almoço no horário Brasil, né?

**Daniel Gonçalves:** Ah.

**Aurelio Saraiva:** Horário meio-dia, não, horário. Horário 2 da

  
  

### **00:04:43**

  

**Daniel Gonçalves:** Ah,

**Aurelio Saraiva:** tarde.

**Daniel Gonçalves:** entendi. Mas eh acho que aqui é rápido também eh que

**Aurelio Saraiva:** Não.

**Daniel Gonçalves:** o tem aquele ponto lá, né, da dos AI loops,

**Aurelio Saraiva:** Beleza.

**Daniel Gonçalves:** que é algo que forcano vem pedindo ali paraa Factor e tal. A gente tá eh começando a rodar algumas coisas. Eh, a poque do Code Rabbit tá uma burocracia danada para sair, tipo,

**Aurelio Saraiva:** Sério?

**Daniel Gonçalves:** eh, é porque foi um batevolta e agora Infosc enviou a documentação para eles lá de do diligence, aí eles precisam retornar. Aí a gente tá esperando. Eh, mas a gente já tá testando algumas coisas com o Gemini e provavelmente a gente vai testar também com o GitHub Copilot também. Eh, só que o Jamini a gente tá na dúvida, parece que ele diferente do Code Rabbit, ele não aprova persut automaticamente, eh,

**Aurelio Saraiva:** É, eu achei meio

**Daniel Gonçalves:** ou pelo menos a gente não como é tipo ele revisa pro

**Aurelio Saraiva:** inútil.

**Daniel Gonçalves:** humano revisar de novo, né? Então, eh, ainda depende desse stat humano. Acho que o GitHub Copilot acho que ele já tem alguma coisa, eh, mas a gente ainda não sabe eh o que que rola de fazer.

  
  

### **00:06:07**

  

**Daniel Gonçalves:** Eh, então a gente vai ter que partir para algumas outras ferramentas aí para conseguir fazer o Elo funcionar. Eh, e no seu projeto, tipo, como é que você tinha pensado em ou está pensando em reportar isso de alguma forma, né? Tipo, eu v aquele aquela apresentação ali, eh, pensou em apresentar em algum lugar, tipo, alguma coisa

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** assim?

**Aurelio Saraiva:** não, eu fiz aquela aquela apresentação só para compartilhar. Eu tinha eu comentei com todo mundo com as lideranças, tá? Malu, Maçã, Ricardo, né? Sim, tá todo mundo sabendo do da da frente, né?

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** e do resultado que eu que eu acabei, eu consegui obter um resultado muito bom, né? E e aí eu fiz aquela documento, mandei mandei para eles para eles eh entenderem um pouco mais do contexto, né? Sem falar tanto técnica que isso, né? E mandar uma mensagem de explicando todo, né? E aí aproveito, já mandei para você para você ter um contexto do amplo do overview também ali, né? Para ver como tá. Mas eh a princípio eu não tenho, cara, eu não apresentei para ninguém, não, tá?

  
  

### **00:07:18**

  

**Aurelio Saraiva:** Eu devo apresentar daqui a pouco, cara, daqui a 5 minutos, o time de Fation, né, que eles vão querer colocar dentro do, eles querem colocar dentro do de uns testes dos workflow lá para fazer um, fazer uns experimentos ali, né,

**Daniel Gonçalves:** Entendi.

**Aurelio Saraiva:** também. Mas assim, eh, por enquanto não nada foi feito de apresentação,

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** porque tá bem alfa ainda. Ainda tô estruturando muita coisa ainda. Ali tem muito trickezinho ainda para garantir que as coisas sejam escritas corretamente. Eh, em termos de processo assim, né, principalmente envolvendo cotlin, né? Tô testando modelos também, cara, porque eu não tenho acesso, por exemplo, o Badrock não tem acesso a ao Sony 4.5 e nem o Ops, né? Porque eu teria que contratar a parte lá, uma p\*\*\* burocracia com a WS. Aí eu tô testando com os modelos que estão disponíveis na WS e uma versão de Sonet 3. Então, e os resultados são muito bom com a versão

**Daniel Gonçalves:** Não, pois é, tipo,

**Aurelio Saraiva:** triste.

**Daniel Gonçalves:** a revisão de código, eh, claro que se, pô, uma PR muito grande, acho que dependendo do modelo ele vai patinar, mas teoricamente a revisão de código ela é só daquele trecho mesmo, né?

  
  

### **00:08:37**

  

**Daniel Gonçalves:** Tipo, ela não os o modelo não vai ter que vasculhar o repositório inteiro, né?

**Aurelio Saraiva:** Cara,

**Daniel Gonçalves:** Tipo,

**Aurelio Saraiva:** não, cara. Nenhum nenhum modelo faz isso, cara. nenhum modelo faz isso.

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Eles são bem são bem fracos nessa nesse tipo de análise, tá? tanto Copilot, Code Rabbit. Não sei se é a configuração do Code Rabbit, ele mas no geral acabou sendo muito do que do código que foi escrito ali,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** né? Tanto que eh eu tô eu tenho eu tô usando dois duas revisões, né, nesse projeto. Uma é do Copilot e outra é do eh do Propork Flow, né? Aí eu mesmo crio a revisão e passo as instruções, né? Eu tenho tenho dois ali. A do Copal é a melhor que tem por enquanto ainda,

**Daniel Gonçalves:** Uhum. E a do copilot,

**Aurelio Saraiva:** né?

**Daniel Gonçalves:** você você conseguiu fazer ali a provar automático?

**Aurelio Saraiva:** O copil em si não prova automático, tá? Mas o o meu workflow que roda que roda o meu LLM, eu consigo aprovar com não com copality, mas via GitHub e action.

  
  

### **00:09:49**

  

**Daniel Gonçalves:** É, usando o open hands lá

**Aurelio Saraiva:** Sim. Aí eu consigo aprovar o P. Só que o que assim, o que eu expliquei também pro pro Evandro,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** tá? Eh, nenhuma, nenhum usuário do tipo botro um PR e liberar ele para M. Nenhum, tá? Por quê? A nossas configurações da ORG não permitem isso e não tem opção, assim, liberar botes. Eh, ali, o ponto é que assim, todo repositório,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** só quem pode aprovar o codeer, tá? E o codeer obrigatoriamente no GitHub no geral precisa ser um usuário humano, tá? Então assim, e a aprovação do bote pouco importa no processo, porque no final ele não serve para destravar um pé. Ele não vai servir para destravar um

**Daniel Gonçalves:** É, tipo, só vai mudar de lugar o gargalo,

**Aurelio Saraiva:** pé.

**Daniel Gonçalves:** né? Que tipo, vai ter um humano para aprovar o merge e esse humano não vai, provavelmente não vai simplesmente confiar no que o Bos fez, né? Vai ter que conferir o que que foi

**Aurelio Saraiva:** vai ele vai dar uma conferida,

  
  

### **00:11:00**

  

**Daniel Gonçalves:** implementado.

**Aurelio Saraiva:** claro, né? Não vai simplesmente apertar o merge, né?

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Assim, essa é uma limitação que eu encontrei no meu projeto aqui, tá? Então, não dá para um bote aprovar. A única forma de eu liberar para que um bote consiga provar e liberar e liberar o merge automático é se eu tirar as travas dos repositórios. Ou seja, aí qualquer um, inclusive humano, consegue vir fazer o MG eh sem

**Daniel Gonçalves:** Uhum. Ah, não, mas é assim,

**Aurelio Saraiva:** bloqueio.

**Daniel Gonçalves:** eu eu entendo que o forcan ali, o pessoal quer um loop 100% autônomo, mas eu acho que travar no mer acho que tá OK, sabe?

**Aurelio Saraiva:** Não é que eu acho que a gente vai pro estágio, né? Porque não resolveu um problema que ela ve,

**Daniel Gonçalves:** Eh,

**Aurelio Saraiva:** né? A gente tinha um problema que é pegar tudo que tava no gira, né, e fazer a galera codar rápido e beleza, tem revisão, tem no mestro, beleza, essa etapa. Chegamos no gargalo ali do do processo, né?

  
  

### **00:12:00**

  

**Aurelio Saraiva:** Ainda é um gargalo code review, tá? Ainda eh o o meu o meu

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** fluxo aqui, ele tá na ele tá no fluxo autônomo praticamente no final da esteira, né? Só que ele cria ele cria seu próprio backlog, ele mesmo refina e ele mesmo cria o pé, revisa e ele aprova. Só que eu ainda preciso do um humano que vai lá pelo menos e diz assim, ó, tá OK? Pode pode aprovar aqui, pode reimergear. Eu ainda eu ainda esbarro nesse nesse ponto aqui,

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** tá? Que que acontece nos exemplos que eu tenho feito aqui,

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** cara? Normalmente, como são perr muito pequenos, cara, praticamente eu tô confiando no no nos botes só eu só dando um approve, tá? Eu dou um approve, eu já como eu já habilitei o autom, né? Eu dou approve e quando todos os cheques passam, ele mesmo já mergia sozinho já. Então assim, eh, eu não eliminei completamente o gargalo humano ainda, mas eu eliminei todo o gargalo humano de ter que fazer descoberta, fazer spec, abrir PR, né?

  
  

### **00:13:09**

  

**Aurelio Saraiva:** O mano só tem que revisar PR,

**Daniel Gonçalves:** Ah.

**Aurelio Saraiva:** que tecnicamente também nem precisa revisar, porque eu tenho um revisor que tem um check dizendo que tá revisado e eu poderia só aprovar e confiar no no check.

**Daniel Gonçalves:** Sim. É até nesse ponto, né, o code review, eh, porque a licença do do Gemni, por exemplo, assistant, ela tá limitada, né? Acho que a gente tem só 20s. Eh, pro COD Rab também a gente vai fazer eh controlado e tal. Eh, só que eu já tenho visto, tipo, ainda não é um um aprove automático, mas a os times que a gente liberou licença, mesmo que seja do Jem de Assist, eh eles estão conseguindo aprovar PRs mais rápido,

**Aurelio Saraiva:** Угуm.

**Daniel Gonçalves:** eh porque existe a revisão ali automática, né, da assim que eu abro o PR, o Gemini já faz um check ali e eh não sei, tipo, só aprimorou A gente tem um ferramental a mais para code review, mas ainda depende do humano,

**Aurelio Saraiva:** Sim.

**Daniel Gonçalves:** sabe?

**Aurelio Saraiva:** É assim, tecnicamente o Copal tá habilitado em todos os repers, né? Eh, em vários rep tá habilitado para fazer code review automaticamente,

  
  

### **00:14:23**

  

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** né? Sem eh sem ter que iniciar, né? Só que assim, ele vai lá e comenta, mas ele não consegue ele não consegue rejeitar e nem aprovar, né?

**Daniel Gonçalves:** Mhm.

**Aurelio Saraiva:** Um PR ainda, né? Só que tá ali revisada, só que ele não deu eh o que o man teria que ver é o veredito do do copilot, né?

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** É,

**Daniel Gonçalves:** Eh,

**Aurelio Saraiva:** deixa eu ver, cara. Mas no geral é isso, eu vou ter que ir pra outra também. Mas eh, cara, eu não vou estar aqui semana que vem, eu vou tá de férias, eu vou est na próxima só, então não vou estar nesses MFLE, tá? Eh,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** se você quiser colocar no material do Muffle, eh, o que eu tô trabalhando ali, tá, em si, é o mostrar workflow ou algumas coisas assim,

**Daniel Gonçalves:** Mm.

**Aurelio Saraiva:** né? Bem alto nível, não precisa tá vendo para só se você quiser reportar ali alguma coisa, tá? Eh, fica à vontade, tá? Depois eu complemento, mas também se não quiser tudo bem.

  
  

### **00:15:32**

  

**Aurelio Saraiva:** Eu depois eu a gente na próxima a gente reposta também, tá? Só para você ter uma ideia de números aí, tá? Eh, em três dias que eu tive o bote rodando, ele emergeu pelo menos uns 50s, tá?

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** Ele conseguiu emergar em 50 PR onde de resolução de eh palha de segurança, eh refector, cobertura de teste,

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** tá? Eh, tem vários eh tipo coisas de segurança também, remoção de dados sensível em logs, né? Ele vai fazendo várias melhorias aí assim, tá? Pelo menos 50 p. Isso não tá no por request por causa daquele bug que eu que eu comentei contigo ali. Ah, a partir de ontem que começou a registrar registrar novos usuários ali, tá? Eh, métricas. Então, mas assim, mas pelo menos uns 50, pelo menos uns 50 PR já foi em mergeado basicamente automaticamente, tá?

**Daniel Gonçalves:** Uhum. Demais. Eh, eu vou adicionar tipo um bullet point só, eh, porque o foco dessa vai ser backofice e collections.

  
  

### **00:16:45**

  

**Daniel Gonçalves:** Tipo, software development, vai ter, tipo,

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** 5 minutos. É mais para mostrar que a gente tá alinhado também, sabe? sobre as frentes

**Aurelio Saraiva:** Legal. Eh, cara,

**Daniel Gonçalves:** Ja.

**Aurelio Saraiva:** se quiser a gente pode marcar uma para depois voltar de férias e a gente pode ver como que a gente conecta algumas coisas do gira no loop aqui, tá? Eh,

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** eu não eu não acho eu não acho que o processo aqui ele funciona bem para tarefas complexas, tipo uma tarefa que tem que criar uma interface gráfica, um botão na tela, eh criar features complexas, tá? Mas se o time tiver tarefas de refactor no backlog, eh, investigação de bug, coisas assim, isso funcionaria bem, tá?

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** Para esse tipo de coisa funcionaria bem, tá? Eu acho que para gente ter features, é, e coisa de interfaces assim, a gente precisa de um pouco mais de de evolução aqui ainda,

**Daniel Gonçalves:** Hum. Não,

**Aurelio Saraiva:** tá?

**Daniel Gonçalves:** beleza. Aí a gente usa recursos da factory para evoluir esses pontos aí também.

**Aurelio Saraiva:** Fechou. Então eu vou lá para para outra.

**Daniel Gonçalves:** Beleza, valeu.

**Aurelio Saraiva:** Valeu, Daniel.

  
  

### **A transcrição foi encerrada após 00:18:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
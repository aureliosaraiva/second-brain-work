# **ð Observações**  

 dez. 8, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDlUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?usp=drive_web&tab=t.ntuf9pwruyri) 

  
  

### **Resumo**

Revisão de processos definiu direcionamento para mesa de crédito e centralização de lógica no orquestrador.  
  
**Direcionamento para Mesa**  
Leads que passaram pela mesa de crédito devem retornar para ela em fluxos subsequentes sem nova análise. O desafio principal consiste em definir o passo correto para posicionar esta regra.  
  
**Centralização da Lógica**  
Gustavo propôs encapsular o mecanismo de validação no orquestrador. Consultar dados históricos via atividades tornou a abordagem de código de backend mais complexa do que usar o orquestrador.  
  
**Verificação e Unificação**  
O orquestrador mantém em memória o histórico de execução permitindo verificar se a análise foi acionada. A equipe decidiu adotar a validação no orquestrador e atualizar as cadeias.

  
  

### **Decisões**

## **Alinhada**

  - **Regra do orquestrador para histórico da mesa** O orquestrador adotará a verificação do histórico de passos do backoffice para direcionar automaticamente à mesa de crédito os leads que já passaram por ela anteriormente.
  - **Utilização de change ID na cadeia de crédito** A extensão da cadeia de crédito utilizará um novo change ID para modificar a sequência atual sem interromper o fluxo existente com erros não determinísticos.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Validar histórico de passos: Verificar a viabilidade de consultar o histórico de passos do orquestrador para identificar se o lead já passou pela mesa de crédito.

  
  

### **Detalhes**

**Regra de Direcionamento para a Mesa de Crédito**: Vinicius Rodrigues e Gustavo Bertolino discutem que todo lead que já passou pela mesa de crédito em algum momento deve ser direcionado novamente para ela em fluxos subsequentes, sem a necessidade de reexecutar a análise de crédito do zero ([00:00:26](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.7xek9ydp10o5)). Vinicius Rodrigues aponta o desafio de definir em qual \*step\* posicionar essa regra, visto que a análise de crédito ocorre em múltiplos pontos, como no início do fluxo e na troca de placa, exigindo que a validação persista em todas essas cadeias ([00:02:31](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.dknm2z2b4vlv)).

-----

**Centralização da Lógica no Orquestrador versus Código de Backend**: Gustavo Bertolino propõe encapsular esse mecanismo de validação de forma reutilizável no orquestrador para atender a diferentes fluxos ([00:03:48](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.dx81kmu1az74)). Vinicius Rodrigues avalia inicialmente centralizar a regra no código de \*backend\* junto ao novo \*step\* de limites de crédito (\*credit limits\*), visando minimizar alterações estruturais no orquestrador ([00:04:54](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.cw0dq9x6pces)). Contudo, Vinicius Rodrigues pondera que consultar dados históricos via \*activities\* tornaria a abordagem de \*backend\* mais complexa do que utilizar a estrutura nativa do orquestrador ([00:06:01](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.cfzo09q2gn29)).

-----

**Verificação de Histórico de Passagens pela Mesa**: Com base em uma sugestão de Marcelinho, Gustavo Bertolino explica que o orquestrador mantém em memória o histórico de execução, permitindo verificar diretamente se o \*step\* de análise de crédito de \*backoffice\* (\`credit analysis backoffice\`) já foi acionado anteriormente, independentemente do status final registrado ([00:07:59](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.oynedqm164b7)). Vinicius Rodrigues concorda que essa estratégia é mais simples do que buscar dados externamente, embora aponte como ponto de atenção o fato de o componente \`Gordenator\` reter o último sinal recebido por \*step\* ([00:11:08](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.t2ps5z45fqnn)).

-----

**Unificação de Fluxos e Atualização com Change ID**: Vinicius Rodrigues explica que o componente \`Credit Limiters\` será compartilhado entre diferentes cadeias, exigindo que fluxos oriundos de zona cinzenta (\*gray zone\*) que obtiverem aprovação ainda sejam encaminhados obrigatoriamente para a mesa ([00:11:59](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.8ogts8z4kbng)). Diante da complexidade de gerenciar a regra exclusivamente no \*backend\*, ambos entram em consenso para adotar a abordagem de validação no orquestrador sugerida por Gustavo Bertolino ([00:12:53](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.p10as8saiosp)). Por fim, Vinicius Rodrigues confirma que atualizará as duas cadeias existentes utilizando um identificador de alteração (\*change ID\*) para evitar erros não determinísticos durante a evolução do fluxo ([00:15:38](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?ouid=108913238464406425154#heading=h.qxo9cxmbk397)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Z47pceuE3wTUQE1khdTiDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 8, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:26**

  

**Vinicius Rodrigues:** Só um minuto aí.

**Gustavo Bertolino:** О.

**Vinicius Rodrigues:** Foi tudo bem, G?

**Gustavo Bertolino:** E aí, Vin? Beleza.

**Vinicius Rodrigues:** Demorei responder ali, cara. hora ou outra meu login, sempre que eu preciso entrar no Meet, eu preciso eh acontece eu precisar fazer o login de novo. Ai é um saco.

**Gustavo Bertolino:** Eita\! Hoje eu precisei fazer um login aqui porque inspirou a sessão, mas depois disso

**Vinicius Rodrigues:** É, não, não, quando insira, eu só falei que toda vez que eu tinha que entrar no meet aí.

**Gustavo Bertolino:** Ah, entendi. Aí, justamente nesses nessa hora inspirou o token,

**Vinicius Rodrigues:** É, exato.

**Gustavo Bertolino:** né? Boa. Eh, cara, eu acho que eu entendi seu ponto, que é justamente dado que é um fato que é todo o lead que passou uma vez na mesa, ele sempre vai ser colocado de novo por esse fluxo, nada mais justo do que começar ele pelo fluxo, eh, pela etapa ali que realmente starta esse fluxo, né? E não necessariamente rodar em crédito de novo, né? Seria,

**Vinicius Rodrigues:** Isso É,

  
  

### **00:01:29**

  

**Gustavo Bertolino:** seria essa esse o racional?

**Vinicius Rodrigues:** então é porque, por exemplo, eh, você on eu não acho que onde você colocaria essa regra se não fosse na step anterior ao a deixa eu deixa eu recapitular.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Quem tem que fazer isso é é um step.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Perfeito. Se, por exemplo, uma uma abordagem seria você fazer isso em na step de credit análisis, onde você pega o resultado, você viu que foi approved, mas você vai conferir se esse lead já passou pela mesa antes. O problema disso é que se a gente adicionar uma step depois de approed, depois de crash análisis, que é o que a gente tá pensando em fazer agora, que é adicionar aquele credit limits, a gente vai ter que mover essa regra para lá, porque o o você tem que você tem que tomar a decisão logo antes de ou você ir pro proposal plan ou você ir para pro backoffice. Concorda? Você tem que ser, tem que ser a step anterior a esse momento,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** porque as steps elas não conversam entre si,

  
  

### **00:02:31**

  

**Gustavo Bertolino:** na,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** é, na verdade, eu tinha pensado o quê? Dentro da cadeia marcar eh ter uma marcação ali para entender se para pra cadeia conseguir entender se aquele lead já passou alguma ele já numa primeira vez ele já passou pela mesa? Se sim, ele já deixa essa marcação ali e

**Vinicius Rodrigues:** Ja.

**Gustavo Bertolino:** preenchida para que Se ele tiver alguma reabertura de de análise de crédito, ele já vai fazer a ele já vai abrir os steps aqui de derivação paraa mesa, independente do resultado aqui de credit análisis.

**Vinicius Rodrigues:** Hum. Você queria fazer no orquestrador, né?

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** a regra ficar no orquestrador e só que seu fluo,

**Gustavo Bertolino:** exato.

**Vinicius Rodrigues:** por exemplo, é porque sua sua chama das chains que tem análise de crédito, mas ela não é a única chain que tem que tem crédito. Por exemplo, a gente já tem a análise de crédito lá no início do fluxo, que essa também já pode passar pela mesa. a gente vai ter análise de crédito na troca de placa e e para todas essas a a regra ela deve permanecer, né, que é passou pela mesma vez, eu sempre eu sempre derivo pra mesa.

  
  

### **00:03:48**

  

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Então essa regra ela não seria ela não seria exclusiva da sua chain, a gente teria que ter ela em vários lugares. Por isso que minha preocupação é de que isso não deveria estar na step, sabe? A step dá um sinal. Eh, cara, agora falando, mas é,

**Gustavo Bertolino:** Mas assim,

**Vinicius Rodrigues:** agora tô na

**Gustavo Bertolino:** o orquestrador ele vai ter essa esse mesmo mecanismo sendo reutilizado por vários outros workflows ou várias outras cadeias, vamos dizer assim, né?

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** Por que que isso seria um tipo,

**Vinicius Rodrigues:** Não, bom.

**Gustavo Bertolino:** porque por que não poderia ser dessa forma, sabe?

**Vinicius Rodrigues:** Não, não poderia,

**Gustavo Bertolino:** Por exemplo,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** a gente a gente poderia encapsular inclusive essa esse mecanismo, né, num lugar só para ele ser reutilizado entre as várias entre as várias cadeias diferentes.

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** Amanhã se se nascer outra cadeia amanhã, que também precise do eh trigar o mesmo fluxo, ele olharia a mesma eh ele ele ele ele teria ali como como regra essa mesma essa mesma validação, né?

  
  

### **00:04:54**

  

**Vinicius Rodrigues:** não, boa. Eu acho que acho que minha ideia era tentar talvez não ter isso no orquestrador, sabe? Eh, e ter isso.

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** É porque o que que acontece hoje? De fato, não tem lugar para não tem não tem step adequada para isso. Só que a gente tá cogitando adicionar ali na no fluxo anál de crédito aquela step de credit credit limits. Essa essa step ela já vai ter a responsabilidade de derivar paraa mesa de crédito, dar um sinal dar um sinal se o lead se o valor máximo liberado ultrapassa uma determinada alçada. Então, então já vai, a gente já vai ter essa regra lá. E eu pensei que se não dava para estender também para ter essa regra do já passou pela mesa de crédito e assim a gente ter um lugar centralizado eh em

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** código, né? Em código assim no backend, não não no orquestrador, com todas essas regras que decidem se vai paraa mesa ou se não vai. Alçada é uma delas. Eh, a gente teria, a gente só adicionaria essa do que já passou pela mesa anteriormente, né?

  
  

### **00:06:01**

  

**Vinicius Rodrigues:** Porque eu tô tô pensando em aproveitar a oportunidade para fazer dois em um, sabe,

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** e minimizar o número de alterações ali no orquestrador.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** Porque as desvantagem do orquestrador é o seguinte, eh, o que você falou faz sentido. Dá para ter um método reaproveitável que que vai vai usar essa lógica independente da chain. Só que fazer isso no orquestrador eh não é tão não é tão simples. É como fazer num step, por exemplo, né? Porque o alquestrador ele tem toda aquela tem toda aquela estrutura de de de activity. Por exemplo, como você olharia se um lead já passou pela mesa antes?

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Você teria que ter uma activity que vai consultar lá, que vai consultar os resultados anteriores, seja via step ou o que for. Ah, não, mas aqui no seu caso é o contrário,

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** né? Ele é o sinal,

**Gustavo Bertolino:** mas é isso.

**Vinicius Rodrigues:** você quando passar pela mesa, você grava um sinal, né? É,

**Gustavo Bertolino:** Exato.

  
  

### **00:06:59**

  

**Gustavo Bertolino:** Aquilo tá em memória,

**Vinicius Rodrigues:** pelo menos não teria pelo menos isso.

**Gustavo Bertolino:** não é? Aquilo tá em memória dentro do workflow. Ali não tem nada de activity,

**Vinicius Rodrigues:** É o senhor o senhor não teria activity,

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** né? Teria que ter essa estrutura global que vai ser lida por todas as chas, né? Que no é porque cada chain pode passar por crédito, pela análise de crédito manual alguma vez, né? E ela tem que dar, ela tem que guardar esse sinal de que ela passou pela mesa.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** Pô, cara, são duas alternativas, né? Acho que agora a gente entender, valear ali qual que é mais, mas você já tava pensando nessa estrutura global aí, porque hoje ela já é necessária, né? Porque a gente passa pela o fluxo, o workflow principal, ele passa pela análise de crédito, confere?

**Gustavo Bertolino:** Uhum. Sim.

**Vinicius Rodrigues:** E aí depois que sua chav,

**Gustavo Bertolino:** Aí, isso.

**Vinicius Rodrigues:** né? Caso o lead passe pela mesa de crédito. Так.

  
  

### **00:07:59**

  

**Gustavo Bertolino:** É, por exemplo, se houver uma alteração ali de situação profissional, ele vai reabrir a análise de crédito. E aí ele precisa saber que o step, o primeiro step de, ele precisa entender se tem algum,

**Vinicius Rodrigues:** Sì.

**Gustavo Bertolino:** se teve algum step ali de mesa para ele saber que de fato aquele lead eh passou pela passou pela pela análise manual. Ele tendo isso aí, ele já marca ali aquela variável como como verdadeiro, né? E aí a partir disso ele, tipo, ele marca aquilo uma única vez. Então para toda reanálise que houver, ele vai sempre olhar para essa mesma variável.

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** E aí o conjunto de steps,

**Vinicius Rodrigues:** Isso só

**Gustavo Bertolino:** ele ele tem ali, né? Ele só vai fazer uma verificação ali. Será que é em memória? Porque ele tem os steps ali, o conjunto de steps que ele já rodou,

**Vinicius Rodrigues:** tem.

**Gustavo Bertolino:** ele tem disponível, certo?

**Vinicius Rodrigues:** Então, eh, a gente não tem um histórico completo. Porque a gente aquele aquele aquele arre global de steps que a gente tem, ele guarda o último status daquela step.

  
  

### **00:09:08**

  

**Vinicius Rodrigues:** Então quando quando chegar o seu sinal de approved nessa na nova análise de crédito que foi realizada, ele vai sobrescrever o gray zone que você tinha recebido antes. Então ele não guarda o histórico das steps, ele guarda o último status para aquele step.

**Gustavo Bertolino:** Não, mas se eu ol se fazer o seguinte, ele simplesmente olha pelo step de credit análise backof, se tiver algum step daquele é porque passou a mesa alguma vez,

**Vinicius Rodrigues:** Ah, pode crer.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Uhum. E você tem acesso a Aham,

**Gustavo Bertolino:** É isso que o Marcelinho e e pelo que eu entendi,

**Vinicius Rodrigues:** entendi.

**Gustavo Bertolino:** o isso o orquestrador tem memória ali pelo histórico dele,

**Vinicius Rodrigues:** Tem

**Gustavo Bertolino:** então ele já teria isso em mãos ali para já eh ativar essa marcação, né? E aí ela ficaria ali meio que no contexto da cadeia e para qualquer outra cadeia ela poderia fazer o mesmo o mesmo esquema,

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Mas sua Aham.

**Gustavo Bertolino:** Que é o que o Marcelinho é que foi a ideia do Marcelinho, né?

  
  

### **00:10:03**

  

**Gustavo Bertolino:** Por essa por esse caminho mais simples, ó. Se tiver se teve o o step de backoffice eh credit análise backofice eh aberto ali, então quer dizer que ele passou pela mesa, não precisa nem olhar pro status.

**Vinicius Rodrigues:** Perfeito. E você tem acesso a esse histórico ali na sua team ou isso é um um uma informação exclusiva do workflow?

**Gustavo Bertolino:** Cara, acho que eu preciso dar uma olhada ali pelo eh da forma como o tá implementado ali, tá?

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Para saber se isso se isso tá disponível ali em

**Vinicius Rodrigues:** Não, boa.

**Gustavo Bertolino:** em tempo de execução,

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** Eu acredito que sim, porque assim, como que ele faz? como que o orquestrador consegue eh fazer as tomar as decisões de qual o próximo passo ali? Lógico, ele tem ele tem ele tem activity ali para activity é para rodar para para

**Vinicius Rodrigues:** É o E.

**Gustavo Bertolino:** criar o step pendente, né? Mas para saber se foi concluído alguma coisa,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** ele recebe os steps ali via evento, mas ele consegue ter um histórico do que já rodou, né?

  
  

### **00:11:08**

  

**Vinicius Rodrigues:** É, é.

**Gustavo Bertolino:** Em memória ali,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** É o Gordenator que vai ter acesso a isso, né?

**Gustavo Bertolino:** Pronto.

**Vinicius Rodrigues:** O Gordenator ele ele represa ali os os sinais recebidos dentro dessa estrutura de MAP, né, que é step para status. Inclusive, o gap que a gente tem hoje é o seguinte, né? Eh, vamos supor que se ele represar por muito tempo, pode ser que a pode ser que a gente já recebeu um sinal dizendo que foi aprovado, depois outro sinal dizendo que mudou de status. Isso é um risco que a gente corre justamente porque pelo que eu te falei, né, que ele não grava o histórico completo, é só o último sinal recebido. Mas enfim, daí G, acho que entendi seu ponto, cara. Realmente dessa dessa forma, olhando só se passou pel backofice é bem mais simples,

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** mas se tu vê que tá ficando difícil fazer no orquestrador, aí talvez a gente realinha para ver se faz sentido ter a step, tá? Mas olhando agora, sem me explicando, o castrador é bem Simples mesmo.

  
  

### **00:11:59**

  

**Vinicius Rodrigues:** Eu tava imaginando activity,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** sabe? Ter que olhar pro stor, ter que bater na lap.

**Gustavo Bertolino:** não é,

**Vinicius Rodrigues:** Não.

**Gustavo Bertolino:** eu não pensei nessa abordagem,

**Vinicius Rodrigues:** Ótimo.

**Gustavo Bertolino:** eu pensei no no que o Marcelinho tinha sugerido mesmo.

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Aí eu já criei a tarefa lá e já puxei inclusive o Harnes para tocar

**Vinicius Rodrigues:** não. Perfeito.

**Gustavo Bertolino:** aqui.

**Vinicius Rodrigues:** Uhum. E por que que eu por que eu questionei isso? Acabando o nosso tempo, né? Eh,

**Gustavo Bertolino:** De boa.

**Vinicius Rodrigues:** só só um minuto. Eh, porque eu tô o CRAT Limiters ele vai ser comum as duas cadeias, tanto quem foi eh tomou GR quanto quem foi aprovado.

**Gustavo Bertolino:** Uhm.

**Vinicius Rodrigues:** Aí, aí eu queria unificar como como vai ser um fluxo único, eu não queria ter diferenciação. Então, todo mundo passa pela AC, todo mundo passa pelo Ben e, todo mundo passa pelo credit limits. Só que tem um detalhe,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** quem passa por CR Limiters pelo fluxo de Greyzone, mesmo se a tesca dizer que foi aprovada, ele tem que passar pela mesa, porque ele tomou GRON lá em cima.

  
  

### **00:12:53**

  

**Vinicius Rodrigues:** Então o orquestrador tem que se tem que ter essa modelagem e versus que quem versus quem passou pela AC e foi aprovado, ele só ele só cai para ele só cai paraa mesa pela regra de alçada. Então aí eu falei:

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** "Putz, eh, não, não, não vai dar para unificar, eu preciso saber se ele já foi, se ele já passou pela mesa anteriormente ou porque aí eu sempre derivo pra mesa, né?" Mas enfim, aí a regra eu eu tentei centralizar num lugar, mas enquanto eu falo tô achando mais complicado do que do que a gente falou do orquestrador, cara. Sinceramente,

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** não vou.

**Gustavo Bertolino:** É, a gente pode seguir por essa abordagem que que fica aqui dentro do orquestrador. Aí se a gente entender que eh faz mais sentido colocar ali no step de de limits e aí fazer com que o Long Products faça essa inteligo, cara. Aí a gente pode realhar e refazer esse fluxo, tá?

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Acho que nada impede,

**Vinicius Rodrigues:** perfeito.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Não, tranquilo.

  
  

### **00:14:01**

  

**Vinicius Rodrigues:** É, até porque a gente o o pessoal quer posteriormente levar isso para uma política, né, e deixar a política decidir. Aí seria seria se tivesse as regras reunidas todos os limites, a gente só pegava as regras aqui e subia para uma política sem ter que alterar orquestrador, sem ter que alterar nada, né? Então, regra de alçada ia pra política. Regra se vai pra mesa ou vai pro proposo pleno já estaria na step, então vai pra política.

**Gustavo Bertolino:** Mm.

**Vinicius Rodrigues:** Eh, mas isso aí, mas aí não dá para contar com isso para tomar as decisões de agora,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** é,

**Vinicius Rodrigues:** Mas beleza, vamos, vamos nessa do orquestrador mesmo. Eu entendi que é simples, cara. O coordenator vai te ajudar com essa informação aí. Você já passou pelo pelo backoffice.

**Gustavo Bertolino:** é porque a é e até no seu fluxo que você vai fazer aí dessa dessa bifurcação aí mais específica,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** você pode aproveitar o mesmo mecanismo, cara. Tipo, ó, passou uma vez,

**Vinicius Rodrigues:** É exato.

  
  

### **00:14:48**

  

**Gustavo Bertolino:** já passou uma vez pela mesa, vai ter que derivar pra mesa de novo. Então é o mesmo mesma lógica,

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Exatamente. Acho que hoje você vai aplicar essa regra logo depois da AC, né? É, depois com assumir o resultado da da step de AC.

**Gustavo Bertolino:** Isso. Exato.

**Vinicius Rodrigues:** O que eu vou fazer amanhã é mover essa regra para depois o crit limits, porque é uma é um step que vai entrar depois à toa ali, né?

**Gustavo Bertolino:** Pronto.

**Vinicius Rodrigues:** Então a regra permanece a mesma.

**Gustavo Bertolino:** Mas, mas por exemplo, o seu fluxo vai ser uma cadeia nova também, né?

**Vinicius Rodrigues:** Na verdade eu vou alterar as duas, vou alterar as duas cadeias que existem hoje, né? A cadeia para quem toma GR zone e a cadeia para quem toma AC. Mas deve deve o que vai mudar é que quem quem passa a Covado, ele ainda pode cair na mesa, assim como o teu vai já vai poder caso ele já passou pela análise de crédito anteriormente, né? Os seus leaders aprovados em AC, eles ainda podem ir pra mesa de crédito conforme a sua nova regra.

  
  

### **00:15:38**

  

**Gustavo Bertolino:** Podem, podem.

**Vinicius Rodrigues:** O que vai acontecer é que o meu vai ter uma nova regra que vai estar no Credit Limiters que também pode levar pra mesa. Então é uma coisa ou outra deriva para mesa de crédito,

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Mas, por exemplo, em termos de implementação, você vai ter que criar, tipo, uma nova sequência ali, certo? Você não vai poder mudar o que o que existe,

**Vinicius Rodrigues:** Isso não vou poder mudar,

**Gustavo Bertolino:** certo?

**Vinicius Rodrigues:** mas é ela que eu vou editar, né? Eu tô estendendo a cadeia de de crédito.

**Gustavo Bertolino:** a cadeia hoje.

**Vinicius Rodrigues:** Eu tô estendendo ela com nova com novas regras e novas e uma nova step, né?

**Gustavo Bertolino:** Então, nessa extensão que eu que eu que eu digo, tipo, essa extensão é uma extensão mesmo, ou seja, você cria um novo change ID e cria uma nova sequência e aquela sequência antiga ela passa a não mais eh ser acionada ou você vai modificar mesmo o código dessa sequência atual.

**Vinicius Rodrigues:** Ah, não, vai ser com change ID,

**Gustavo Bertolino:** Como que como que vai?

**Vinicius Rodrigues:** não. Vai,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** vai ser na primeira na primeira abordagem.

**Gustavo Bertolino:** tá, entendi.

**Vinicius Rodrigues:** Exato. Isso aí tem precisa do change ID porque caso contrário a gente quebra o fluxo,

**Gustavo Bertolino:** Ah, entendi.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** É, então isso é exatamente.

**Vinicius Rodrigues:** Não, não,

**Gustavo Bertolino:** Senão a gente quebra o fluxo por erro não determinístico,

**Vinicius Rodrigues:** não, isso aí não.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Isso aí tá tranquilo. Isso aí tá de boa,

**Gustavo Bertolino:** Não entendi.

**Vinicius Rodrigues:** pô. Fechou, G.

**Gustavo Bertolino:** Beleza,

**Vinicius Rodrigues:** Acho que ficou claro aqui para mim. Valeu. Até mais.

**Gustavo Bertolino:** boa. Valeu,

**Vinicius Rodrigues:** Valeu.

**Gustavo Bertolino:** V.

**Vinicius Rodrigues:** Tem mais. M.

**Gustavo Bertolino:** Até mais. M.

  
  

### **A transcrição foi encerrada após 00:17:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
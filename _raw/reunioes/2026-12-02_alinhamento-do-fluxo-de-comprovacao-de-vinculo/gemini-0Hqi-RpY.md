# **ð Observações**  

 dez. 2, 2026

## **Alinhamento do Fluxo de comprovação de vínculo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br)

Anexos [Alinhamento do Fluxo de comprovação de vínculo](https://calendar.google.com/calendar/event?eid=M2k5NWpyZ2prbnV2ZDJzYXBoczI2Z202NGggbWF0ZXVzLm1hbHZhckBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?usp=drive_web&tab=t.tsmekewet647) 

  
  

### **Resumo**

Revisão arquitetural discutiu centralização de provedores via Crivo e integração direta.  
  
**Centralização de Provedores Crivo**  
Debate sobre centralizar provedores gerou questionamentos de dependência e uso de dados.  
  
**Acoplamento e Custos**  
Consultas externas pelo Crivo geraram custos e acoplamento indesejado entre motores.  
  
**Definição de Arquitetura**  
Trust manterá integração com PH3A permitindo Crivo focar em decisões.

  
  

### **Decisões**

## **Alinhada**

  - **Desacoplamento da coleta de dados externos do Crivo** A equipe alinhou que as consultas de dados externos serão realizadas diretamente via Trust como fonte para múltiplos consumidores, desacoplando a coleta de dados brutos do Crivo, enquanto as regras de decisão continuam no Crivo.

  
  

### **Próximas etapas**

  - \[Vitor Ribeiro\] Agendar Reunião de Alinhamento: Agendar reunião de alinhamento com o time de motores (incluindo Flávio e André) para discutir a nova arquitetura de dados, garantindo a presença de Aurelio Saraiva e Eduardo Costa.
  - \[Mateus Malvar\] Publicar Direcionamento: Publicar o direcionamento definido na reunião no canal de comunicação da equipe.

  
  

### **Detalhes**

**Centralização de Provedores e Flexibilidade de Integração**: Mateus Malvar abriu a pauta sobre uma decisão recente divergente de centralizar todos os provedores no Crivo, o que removeria uma integração existente da Ifactory e aumentaria a dependência de fluxo ([00:03:46](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.w89iq6wogppa)). Maria Moreira argumentou que casos de uso de fraude consomem dados sem precisar do Crivo diretamente, questionando a necessidade de criar políticas apenas para acessar dados. Vitor Ribeiro mencionou que a consulta de Trust chama diretamente a API da PH3A, um legado de 2021, e que o Crivo atua na validação de interesse, OCR e vínculo familiar ([00:05:04](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.s2dxu45ryhn1)).

-----

**Problemas com o Acoplamento ao Crivo e Estratégia de Dados**: Eduardo Costa e Aurelio Saraiva ponderaram que consultar dados externos através do Crivo gera acoplamento, custos e falta de reaproveitamento de cache entre diferentes motores. Eduardo Costa destacou que o Crivo não foi feito para coleta de dados externos, mas sim para regras de negócio, e que em Q4 estão utilizando um motor de regras interno para collections e estudando alternativas ([00:07:14](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.pnro48cx181f)) ([00:09:28](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.as13qg9ofpms)). Aurelio Saraiva recomendou seguir com integração direta sem passar pelo Crivo, visto que em Q1 planejam estruturar fontes de dados centralizadas ([00:08:18](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.cfjueeunyj7o)).

-----

**Perspectivas sobre Custos, Prazos de Drivers e Alternativas**: Vitor Ribeiro discordou sobre custos adicionais devido ao reaproveitamento de consultas na Transunion e defendeu a rapidez de duas semanas para desenvolver drivers na ferramenta ([00:13:14](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.hvme5gdytehz)). Vitor Ribeiro argumentou que o Crivo funciona bem como motor de decisão e coletor de dados, alertando sobre a necessidade de alinhar a mudança com o time de motores ([00:14:20](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.p752bwys8twq)). Aurelio Saraiva rebateu que duas semanas para alterar um parâmetro de API é um padrão alto e indesejado de dependência ([00:21:23](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.i5vd1y4ueq44)).

-----

**Preocupações com Rastreabilidade e Regras de Negócio**: Bruna Iosimura expressou preocupação com a mudança de direcionamento e a criação de múltiplas fontes de decisão após o trabalho investido em Q1 e Q4 para estruturar regras dentro do Crivo, como validação de garantidores e parentesco ([00:16:39](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.oug3zwsrwry9)). Bruna Iosimura questionou como seria feito o acompanhamento de métricas, rastreabilidade e confiabilidade das validações de vínculo familiar se o processo sair das políticas do Crivo ([00:17:32](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.y5ke3p62a649)). Maria Moreira esclareceu que a rastreabilidade e o tráfego das informações continuam sendo registrados no Decision da tribo de financial risk ([00:25:57](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.huez5wyveuzx)).

-----

**Definição da Arquitetura e Próximos Passos para Integrações**: Guilherme Malinski sintetizou que o Trust manterá a integração com a PH3A para alimentar dados expostos, permitindo que o Crivo tome decisões de negócio e que a Ifactory consuma os resultados fornecidos sem depender de fluxos cruzados ([00:26:52](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.apzpjlrf20n)). Henrique Luiz Sousa pontuou que Crivo e políticas atuam como consumidores da informação, e não como desafiantes ou substitutos ([00:27:59](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.7938oxuh3356)). Aurelio Saraiva e Luiz Morais discutiram a evolução futura para um serviço proxy de data source interno para unificar consultas externas, substituindo conexões diretas ([00:29:03](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.q72c7x1xvfks)). Vitor Ribeiro encerrou alinhando que haverá duplicidade de consulta no curto prazo com a PH3A, e agendou uma reunião incluindo Eduardo Costa e o time de motores para alinhar formalmente o direcionamento ([00:31:22](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.ll35zaklalyw)) ([00:34:22](https://docs.google.com/document/d/1kQdrFzaD7lbb5I_QgQRxs7OG7ny31aGKjq30Hqi-RpY/edit?ouid=108913238464406425154#heading=h.sk7d213161yl)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gCTAfPVktxDVNfYbJBx9DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 2, 2026

## **Alinhamento do Fluxo de comprovação de vínculo - Transcrição**

### **00:00:39**

  

**Aurelio Saraiva:** Oi, Maria.

**Maria Moreira:** Bom dia, Aurélio.

**Aurelio Saraiva:** Bom dia. Hum.

**Maria Moreira:** Oi.

**Aurelio Saraiva:** Bora. Sim. Melhor água.

**Maria Moreira:** Ah, bora.

**Mateus Malvar:** Bom dia, gente.

**Maria Moreira:** Bom dia,

**Mateus Malvar:** 5 minutinhos.

**Eduardo Costa:** Bom dia. Tudo bem?

**Maria Moreira:** Bom dia,

**Larissa Castioni:** Bom dia,

**Maria Moreira:** Bom dia, Lar. M.

**Henrique Luiz Sousa:** E aí, pessoal, bom dia.

**Mateus Malvar:** Ja.

**Henrique Luiz Sousa:** Acho que você tá falando no mudo, Malvar.

**Mateus Malvar:** Eu tô falando com meu filho.

**Henrique Luiz Sousa:** Ah,

**Aurelio Saraiva:** Eh,

**Henrique Luiz Sousa:** desculpa.

**Aurelio Saraiva:** loucura.

**Henrique Luiz Sousa:** Eu olhei, eu falei, ou ele tá falando no mudo, ou meu microfone, meu fone de ouvido já era.

**Maria Moreira:** Já tá de férias, Malvar.

**Mateus Malvar:** Tá tendo um surto de Sarna. E aí? Não tô levando ele pro paraa creche não.

**Aurelio Saraiva:** Sério? Nossa, faz anos que eu não vejo o negócio de Starlin.

**Mateus Malvar:** Exatamente.

**Aurelio Saraiva:** Eu diria que eu diria que Olha, não vou falar de idade porque vai muito tempo.

  
  

### **00:03:46**

  

**Mateus Malvar:** Eu acho que dá para começar, né? Dê lá no canal, o pessoal vai entrando aí. Eh, só trazer aqui em pauta, né, e revisar. Acho que teve um papo segunda-feira e aí acabamos acabamos tendo uma decisão que é de acho que tava um pouco diferente do que a gente tava convergindo ali na trad, que é jogar e centralizar os provedores ali todos no crio. Eh, acabava que iria tirar uma integração que aqui a Ifactory tem. E aí ia criar mais uma dependência ali com o fluxo e ia reduzir um pouco a flexibilidade. Aí eu trouxe mais um papo aqui pra gente discutir e entender, né, por esse cenário de redução, de flexibilidade, que a ideia era centralizar no inush e aí troca de provedor ou qualquer coisa do tipo, centralizaria ali e ficaria um ponto único de alteração.

**Vitor Ribeiro:** Eu eu não entendi a parte do redução de flexibilidade. Se a ideia era ficar em trust. Eh, e aí eu posso tá um pouco por fora aqui, mas a ideia hoje a gente tem que ter tudo centralizado na política.

  
  

### **00:05:04**

  

**Vitor Ribeiro:** a gente já tem a validação de interesse, a gente já tem o OCR, eh, e a gente também teria validação de vínculo familiar através do birô atual, PH3A, que a gente pretende no curto médio prazo, eh, descontinuar e colocar outro e até outras contingências.

**Maria Moreira:** Ô Vetinho, mas é porque isso é o caso de uso de fraude, né, que é tipo ronda roda política. a gente tava falando que a gente usa esses dados também sem precisar executar o crivo. Então, sempre que coloca tudo dentro da política, a gente tem que ter uma camada de, a gente só precisa de uma informação. Aí aciona o crio, tem que executar uma política ou criar uma política só para um dado para depois a gente ter acesso. ponto de de divergência que ficou é por que a gente tem que fazer isso se realmente é um direcional de arquitetura, aí beleza, a gente vai ter que criar uma política só para um dado. Mas é se tem que ter esse caminho alternativo, já que a gente já tava usando o dado direto de Trush, a gente não tá se conectando com o fornecedor, a gente tava consumindo uma informação que já vem de trush.

  
  

### **00:06:11**

  

**Maria Moreira:** Acho que aqui a discussão é principalmente sobre modelo de arquitetura e menos tipo só um caso de uso aplicado. São múltiplos casos de uso, né, pra gente não só tentar centralizar numa via.

**Vitor Ribeiro:** É que essa consulta de Trush é uma consulta aqui até ligada, porque Trush, se eu não me engano, não tá chamando. E aí, Henrique pode corriir, vocês estão chamando direto a P da PR3A, né? Vocês não batem numa política do criel para consumir os dados da PH3A, que essa consulta foi criada. Exato.

**Maria Moreira:** É isso mesmo.

**Vitor Ribeiro:** Foi criada, foi criado lá em 2021 para solução do flex antigo flex residência. É um legado, né? não é algo que a gente estava pensando para fazer as regras dentro do do motor.

**Aurelio Saraiva:** tá? Eh, bom, trazendo um pouquinho do que que a gente tá conversando em outro formula, tá? O Edu me complementa aqui, o Edu também por tá por dentro disso, tá? Eh, assim, eh, consulta dados externos tem sido um problema, tá, em diversas frentes aí que a gente tem acredita, tá?

  
  

### **00:07:14**

  

**Aurelio Saraiva:** Eh, muita gente só quer consultar os dados, né? O isso tá conectado no criel, depende de uma política do criel, né? a gente tem o cash que a gente não reaproveita entre, por exemplo, o que tá no cri, o que tá consulta direta. Aí se a gente quiser usar um segundo motor de decisão também, né, por exemplo, um concorrente do crio, né, e a gente entra no mesmo problema, ou seja, eh, eu não tenho cash compartilhado também, tá? Eh, e gera um certo acoplamento aí assim com uma ferramenta, ou seja, tem um custo atrelado ao crio que de só para usar o crio, inclusive como prox. para para fornecedor, sabe? Que é o que a gente tá fazendo aqui e em várias situações a gente acaba criando uma política só para ver a prox, né, de de fornecedor, tá? Então assim, eh, a gente tá olhando para uma para uma solução, não tá fechada ainda, né? Edu tá fechando esse ponto que é a gente vai criar alguma estrutura de data source dentro aqui dentro para consultar fontes externas que meio que vai centralizar, vai ser fonte de entrada tanto pro crio quanto para outro birô,

  
  

### **00:08:18**

  

**Claude (Creditas Engineering):** Yeah.

**Aurelio Saraiva:** quanto para outra ferramenta, quanto para quem só quer consultar dados, né, com recurso de de cash ainda, tá? A solução não tá fechada ainda, tá? Eh, então assim, hoje eu não eu não consigo dizer para vocês, ó, vamos por essa solução, porque isso não tá fechado ainda, tá? O que que eh eu recomendo nesse momento, tá? Eh, para mim não faz sentido a gente plugaro, tá? eh essa essa consulta da de birô,

**Claude (Creditas People & Governance):** Yeah.

**Aurelio Saraiva:** tá, diretamente, ou seja, eu vou reduzir flexibilidade realmente porque eu vou depender de uma política fora o curso atrelado ao processo de de consulta, né, eh, da cri em si. Eh, assim, minha recomendação é, gente, segue segue a integração diretamente via direta via direta consulta, sem passar para arquivo, tá? Porque em Q1 a gente deve trazer uma solução aí de eh pra gente começar a centralizar os data source, um ponto único também, né, pra gente ter isso um pouco mais organizado, tá? Hoje eu não diz assim, ó, vai todo mundo para cri, sabe?

  
  

### **00:09:28**

  

**Aurelio Saraiva:** A, o criv deveria rodar política apenas, né? Eh, e consulta só dados, a gente deveria estar um pouco mais abstrato isso aí, tá? Falei complementado.

**Eduardo Costa:** É, só complementando, né? O crio, ele não é uma ferramenta paraa consulta de dados externos, né? O objetivo principal do crivo é executar regras de negócio e decisão. A gente sempre usou uma ferramenta também para constar dados externos por uma facilidade, uma comodidade, porque já tinha os drivers ali dentro e também porque a gente nunca trouxe uma necessidade de talvez tomar decisões ou construir fluxos por fora do crio, né? O que está acontecendo já agora em Q4? a gente tem um motor de regras interno que a gente vai utilizar em projetos de no contexto de negociação e collections e cobrança. E a gente também está estudando eh outras ferramentas de motores que podem passar a ser uma alternativa ao crio. Então o que Acreditas enxerga é que a gente possa ter várias opções de ferramentas para tomada de decisão e não fique atrelado ao único a único player, né?

  
  

### **00:10:46**

  

**Eduardo Costa:** Inclusive essas soluções de agente de a que o time de A Factory está construindo, a gente poderia considerar que também é seria mais uma opção. E aí eu concordo que do jeito que a gente tá hoje, a gente tem um problema grande de dados, né? Tudo que o crivo usa, ele consegue ter um cash internamente. O crivo hoje, ele não consegue disponibilizar todos os dados que ele consulta num fornecedor de uma forma simples, eh, para que seja reutilizado por algum outro lugar. Então, realmente, hoje tudo que a gente tá construindo que não passa no crible, a gente tá meio que duplicando consulta, eh, duplicando esforço e tudo mais. Só que continuar deixando tudo dentro do crio, talvez vai um pouco fora desse caminho que a gente quer de ter um pouco mais de flexibilidade, não ficar tão dependente de um único player. O time de risco, risco de crédito, que hoje é quem cuida aí da integração com cri, inclusive tem reservado para um tempo para evoluir e prover uma solução de compartilhamento de dados. O que que isso significa?

  
  

### **00:11:56**

  

**Eduardo Costa:** Se a gente tiver uma integração com a PH3A de forma direta, isso poderia ser consumido pelo crio ou se o crio acessasse um dado lá direto, ele poderia retornar pra gente ficar disponível e ser acessado também internamente. Ou seja, a gente precisa ter uma solução que independente da onde o dado é coletado, a gente consiga reaproveitar depois. Eh, e inclusive se a gente continuar evoluindo e construindo integrações diretas com os players, isso traz pra gente uma flexibilidade para ser menos dependente do crio em alguns cenários. Porque eu acho que uma das dificuldades hoje que a gente teria em deixar de usar o crio em alguns contextos, e aqui eu falo alguns contextos, tá? A gente não tá dizendo que a gente em pouco tempo, nem no médio prazo, vai deixar de usar o crivo. Tô dizendo casos mais isolados. Se a gente continuar evoluindo as integrações parceiros, a gente eh reduz o o a maior dificuldade que teria ao deixar de usar o crio, que é justamente o que ele disponibiliza ali dos drivers, das integrações, né? Então eu também vejo com bons olhos a gente ter uma opção de ir na PH3A, conseguir fazer uma integração sem passar por uma política, porque se amanhã a gente quiser fazer alguma coisa diferente, a gente tem isso.

  
  

### **00:13:14**

  

**Eduardo Costa:** Então no resumo é se a gente for para esse caminho de fato, a gente vai pagar o preço no curto prazo de ter uma consulta em mais de um lugar, talvez não ter um cash apropriado, mas a gente tá querendo resolver esse problema logo em seguida para deixar de ter essas consultas duplicadas. Ah.

**Vitor Ribeiro:** Beleza. Eu discordo um pouco, Auréli, em relação ao custo adicional, porque hoje no contrato para transúion a gente tem o gap ali que a gente consegue reaproveitar a consulta dentro de determinado tempo. Então acredito que custo de operação de crio a gente não teria adicional, tá? Eh, existe também, eu acho que a Acreditas não chegou a a gente não chegou a a desenvolver e essas outras com essas outras APs ali da Transunion. Existe APS próprias pra gente recuperar só as variáveis de driver. Não lembro da gente ter construído isso aqui do nosso lado. Você passa lá o código de operação, ele retorna só as variáveis do driver. Tem diversas diversos tipos de retorno. Retorno só os resultados de critério, variáveis de driver, variáveis de política, enfim.

  
  

### **00:14:20**

  

**Vitor Ribeiro:** eh tem essas funcionalidades. O em 2026 é é é chega a ser um pouco engraçado. A gente tá falando que o Cli não é coletor de dados, pensando que lá em 2020 acreditas utilizava ele como coletor de dados apenas, né? Porque ele não era bom o suficiente para eh eh um motor de regras. Eh, até então, para mim, ele funciona muito bem como eh motor de decisão, de regras e coletor de dados também. Eu e eu vou além. Eu acho que o principal diferencial hoje da transunion, que difere dos outros players, é a rapidez em envolver drivers, né? a gente manda ali, pelo menos as a experiência que eu tenho particular e de desenvolvimento de drive, manda para eles duas semanas depois, tá pronto e a gente consegue empugar isso na política. Eh, mas se a gente entende como acreditas que ele não é um coletor de dados, aí eu acho que talvez deveria até chamar o time de motores, até compartilhar essa decisão depois também com crédito. Eh, mas é isso. Eu entendo que ainda entendo que o melhor caminho seria por lá, porque a gente conseguiria todos esses benefícios de parametrizar regras do nosso lado.

  
  

### **00:15:32**

  

**Vitor Ribeiro:** Putz, preciso fazer um agente de regra fina. entende que é mais fácil eu fazer lado que pedir para Trush ajustar isso. Eh, preciso trocar de birô, não quero PH3 a mais, quero COD e Serasa. Enfim, já temos essas consultas desenvolvidas lá. Um TR ainda teria que desenvolver eh e reaproveitamento de consulta, né? a gente já tem consultas tanto na políticas de PQ, crédito, política de contrato, enfim, que a gente consegue reutilizar ali eh dentro desse fluxo. Mas é isso, eu entendo, sei que tem um, um direcionamento que possivelmente a gente não vai continuar na transúnion nos próximos anos, né? Mas eu não sei o quanto que, como o Edu falou, não sei o quanto que isso tá perto, né? Eh, mas que direcionamento é esse de a gente começar a tirar as consultas do cri? Beleza, vamos seguir essa linha. Eu acho que só precisa alinhar com o time de motores,

**Bruna Iosimura:** Eu vou,

**Vitor Ribeiro:** tá? Tô sentindo falta aqui de alguém de motores. Acho que só precisava alinhar com eles também.

  
  

### **00:16:39**

  

**Vitor Ribeiro:** M.

**Bruna Iosimura:** eu vou até complementar o Vitinho porque eh eu tô mais decente aqui em prevenção, né? O Vitinho tem mais experiência com essa parte de desde a época que o Crio entrou até onde onde a gente tá hoje. E assim me preocupa bastante, pessoal, porque a gente veio discutindo da Nova Auto Act, principalmente a gente uma hora faz uma coisa, depois a gente faz outra. a gente gasta muito tempo, investe tempo ali, por exemplo, criando política apartada, né? Então ali foi um pedido da BiU, foi pedido do ITEC, a gente criar várias políticas apartadas, foi uma trabalheira assim bem grande ali com o pessoal de motores, a gente aqui de prevenção também justamente para atender em componentes que vocês tivessem essas respostas mais rápidas e tivessem as regras prontas para responder vocês também. E agora a gente tá mudando o o a conversa. Então em vez de olhar pra política, a gente vai olhar para um resultado do fornecedor da política. Então a política não precisa mais. Então me preocupa se vai vem que a gente tá tendo agora final do ano, a gente tá voltando atrás de informações que a gente já tinha batido antes.

  
  

### **00:17:32**

  

**Bruna Iosimura:** E outro ponto é que assim, a gente eh justamente em 2026 inteiro, eu falo aqui por mim, pelo Vitinho, meu trabalho foi muito focado aqui em criar regras dentro do crio, justamente pela dificuldade que a gente tinha de teras parametrizadas em tecnologia e trust. Então, quando a gente olhar paraa formalização ali dentro, por exemplo, eh, uma regra de assente de garantidor, pô, passava por 40 pessoas, por comercial, por trva e comercial e a gente conseguiu tradente da polícia. Yeah. política, teve que integrar, tem que teve que desenvolver driver, teve que a gente teve um processo ali para criar as regras e aí me preocupa a gente agora falar que talvez ela vai, elas vão voltar pra parte de fora, elas vão para fora de novo. Então, como que a gente faz esse acompanhamento, essa rastreabilidade da política também? Então, quando a gente fala de tirar das políticas, como que eu acompanho esse resultado, por exemplo, a Iactory, como que eu acompanho esse resultado em tempo real, em questão de disponibilidade, em questão de parentesco? Eh, como que é, a gente vai construir, a gente vai participar dessa conção de regra?

  
  

### **00:18:28**

  

**Bruna Iosimura:** Então, uma mãe, ela vai ser validada por onde? Eh, qual que vai ser o retorno dessa validação da mãe, do pai, do irmão? Qual que é confiabilidade dessa validação? Vai ser por birô, vai ser por fonte online? Então, acho que a gente tá voltando paraa coisa que me preocupou um pouco porque a gente tá voltando para definições do começo do ano que a gente falou que não queria. E aí eu tô um pouco confusa com isso, sabe?

**Aurelio Saraiva:** Tá? Eh, eu acho que a gente tem dois assuntos aqui, tá? Tá, Bruno? assim, eh, a gente não tá falando que e a gente tá tirando motores e regra do crivol e levando para fora, tá? A gente tá falando que é, a gente não quer usar o crivo somente para coletar os dados, tá? Eu sei, eu não tô tomando decisão. Eu tô, eu tô querendo uma política, tá lá dentro hoje. Eu não quero criar uma política dentro do crioo que somente vai lá pega, pega os dados sem nenhum tipo de tratamento e devolve pra gente.

  
  

### **00:19:17**

  

**Aurelio Saraiva:** É isso que eu não quero. Eu não quero ter que fazer esse ponto. Eu não tô falando que a a as decisões vão voltar para código, as decisões vão voltar para para fora aqui, tá? Então são dois momentos diferentes, tá? Eh, isso na minha opinião também não impacta motores, não impacta outras coisas também, tá? Por quê? No final do dia, tá? Se a gente desenvolve um driver, tá? Nosso interno creditas, tá? Eh, que consulta a PH a PH a PH3A, tá? Eh, esse drive ele pode ser consultado por uma aplicação interna para coletar um dado, tá? E também pode ser usado pela CRIFO para coletar o dado. Ou seja, os dois vão utilizar o mesmo fonte de dados, né? a gente pode eh a gente pode não precisar mais dos drivers de consulta de dados externos da cripo. Posso consultar isso diretamente num ponto único nosso, né, com a nossa própria camada de cash compartilhada entre entre os serviços aqui, tá assim, mas a gente não tá tirando decisões do crio.

  
  

### **00:20:15**

  

**Aurelio Saraiva:** A decisão do crio ainda continua ali dentro do processo, tá? O crivo, né, ou outra ferramenta similar ao cri e estudando talvez no próximo aí como fall, né, para contingência também, tá? eh, até para não tirar essa dependência muito forte do do CRE. Então, assim, essa primeira etapa que a gente tá querendo trazer, tirar essas consulta de dados externos da crivo, ela também corrobora com a com a nossa estratégia de tirar dependência da crio. Ou seja, se eu coloco tudo dentro da crio, quando a crio cai, ah, eu não tenho a opção, eu não tenho alternativa, sabe? Eh, eu não consigo contornar, não consigo distribuir isso para um segundo fornecedor. Eu não consigo dizer, olha, eh, eh pós originação vai usar um fornecedor, vai um fornecedor de política e a originação vai usar outro, sabe? Eh, é muito complicado porque cada um vai ter sua própria integração, não tem aproveitamento de dados, né? Então, acaba gerando uma série série de complicações pra gente, tá? Então, essa é uma primeira etapa pra gente tentar desvilar desvincular, né, o crio como coleta de dados, tá?

  
  

### **00:21:23**

  

**Aurelio Saraiva:** Mas não de regra, tá? Regra a gente tá bem alinhado aí nesse momento, tá? Eh, e aí só comentando com discordando do Vitinho ali assim, né, no ponto, né, eh, duas semanas para criar um drive não é rápido, tá? Para mim, cara, toda vez que eu tenho que falar com a cria, ele me fala que tem que duas semanas para alterar um parâmetro lá eh do retorno da IPI,

**Vitor Ribeiro:** Eu

**Aurelio Saraiva:** eu vou fazer uma atualização, cara, eu tenho vontade de eh dar uns tab no no no nos consultores da CRI que me falam isso.

**Vitor Ribeiro:** tô falando,

**Aurelio Saraiva:** Esse nível de dependência para mim é oum.

**Vitor Ribeiro:** mas eu eu faço essa comparação Auréli, principalmente ao outros players. Eu acho que se internamente a gente tiver desenvolvendo uma integração com a com de API aqui em uma semana, putz, bacana, mas principalmente comparando, sei lá, com Power Curve da Serasa, Neurotec da Trilha, Fico, enfim.

**Aurelio Saraiva:** Ah, os outros eu não sei, né? Eu comparo só duas semanas para mim padrão creditos é muito alto.

**Bruna Iosimura:** Ô gente, ô Maria, só posso responder uma coisa que eu tô pensando, né?

  
  

### **00:22:33**

  

**Bruna Iosimura:** Eh, essa questão de consultar, acho que até o Bitinho concordar comigo pra gente é decisão de negócio mesmo, que a gente vai mudar, a gente sabe, né, que tá tem algumas mudanças previstas aí para 2027 e tal. A, a minha preocupação é a gente criar duas fontes de decisão eh para usar a mesma coisa, só que de formas diferentes. Por exemplo, se a IA Factory vai decidir vínculo e a política tá pronta para decidir vínculo, por que que a gente vai ter dois lugares decidindo vínculo, né? É isso que eu fiquei confusa.

**Maria Moreira:** Não, mas não é isso, Bruna. O ponto é que tem o a PH3A que tem a fonte de vínculos. Aí pode ter outro fornecedor ou abacate, banana, o que for. Alguém vai consultar. Aí a gente tá falando que Trush já tem essa conexão e Trush conecta com o crio. Se a gente só poder consultar via crio, é ruim, porque são três camadas para acessar o mesmo dado. A gente também tá consultando de trush. O ponto aqui é não inessar um caminho de consumo.

  
  

### **00:23:29**

  

**Maria Moreira:** Então todo o crio hoje vai lá em Trust consome Trust puxa da PH3A da fonte do fornecedor. O principal ponto que a gente estava falando aqui é não precisar ter que ser só um caminho único, porque daí você inessa e aí tem que tipo ter uma política sendo que a gente só precisa do dado. Assim como acontece ali no dia a dia também de vocês. O principal ponto é esse, é não colocar, tipo, o caminho de ser só o crivo para usar a o dado, sendo que quem a gente tá usando do mesmo lugar que o crivo consome, que é de do Forn. que se integrou via Trush numa aplicação interna da acreditos.

**Bruna Iosimura:** Mas aí que eu tô com, é que aí a gente me ajuda mesmo, porque eu tô com dúvida nessa parte. Eh, você tá falando de consumir o dado, mas você vai usar esse dado para quê? Porque é isso que eu tô com dúvida. Por exemplo, ah, você vai pegar aquele dado de que, por exemplo, Maria tem esse, esse e esse vínculo, você vai usar ele para para confirmar o vínculo daquela daquela conta tal.

  
  

### **00:24:21**

  

**Maria Moreira:** Dá aquela conta.

**Bruna Iosimura:** Eh,

**Maria Moreira:** Exato.

**Bruna Iosimura:** isso a política também vai fazer isso. A gente vai ter dois lugares isso que eu tô um pouco confusa, de verdade, assim, acho que eu só não tô entendendo essa parte.

**Maria Moreira:** Não, se a política faz, beleza. O ponto é que quando é chamado o agente, eu preciso entender se aquele comprovante ele é de fulano ou de cicrano. Então,

**Bruna Iosimura:** Ah,

**Maria Moreira:** para entender se ele de um de um grau de um parentesco,

**Bruna Iosimura:** entende? Tipo assim, você vai olhar pro comprovante estrutura, né, para entender se tem algum grau de parentesco e na hora do aceite, a gente pode, por exemplo, passar pela política para falar esse comprovante que veio de pulando é do vínculo tal e a gente aceita ou não? Ou já viria um resultado,

**Maria Moreira:** é que não precisa passar pela política porque já vem o resultado da consulta. Aí meio que,

**Bruna Iosimura:** tá?

**Maria Moreira:** ah, eu tenho ali o comprovante é da Bruna Yosimura. A Bruna não é a pessoa que tá pedindo crédito, mas ela tem o vínculo de cônjuge com a pessoa que tá pedindo crédito.

  
  

### **00:25:09**

  

**Maria Moreira:** Como eu sei que tem esse vínculo? Porque é o resultado, assim como sai lá no no PDF que sai 1 2 3,

**Bruna Iosimura:** DF.

**Maria Moreira:** aí pai, mãe, blá blá, tem os códigos, é a mesma coisa, só que no lugar da gente usar o os códigos, a gente tá usando aquela informação via API e fazendo essa correlação.

**Bruna Iosimura:** Boa. E aí, só mais uma dúvida para aí, por exemplo, pra gente aqui que acompanha prevenção, a gente tem que acompanhar as métricas do mínimo detalhe. Onde eu consumiria essa informação de que a decisão foi tomada, que seguimos com aquele comprovante que tá em nome de uma mãe? Da onde a gente conseguiria?

**Maria Moreira:** Tudo tudo tá no banco de dados,

**Bruna Iosimura:** Do já,

**Maria Moreira:** tanto a entrada, quanto a saída, quanto o processamento.

**Bruna Iosimura:** tá? E aí, se eu quisesse,

**Maria Moreira:** E tem 100% dos trace também em camadas de observabilidade.

**Aurelio Saraiva:** uma uma dúvida.

**Bruna Iosimura:** tá?

**Aurelio Saraiva:** Ô Maria, eh, a gente já integrou ali com o Decision já a parte de Então,

  
  

### **00:25:57**

  

**Maria Moreira:** Já e ainda tem isso.

**Aurelio Saraiva:** tá registrado no Decision. as decisões, né?

**Maria Moreira:** Ah, eu tava tentando explicar.

**Aurelio Saraiva:** Ah, tá.

**Maria Moreira:** A gente tem o Abu chama des des chama o agente e aí o agente devolve a resposta. todo o tráfego das informações, ela passa pro Decision, que é a tribo de financial risk, que tá dentro ali, que o crio tá dentro, por exemplo, desse mesmo contexto. Então, 100% dos dados de rastreabilidade, eles estão sendo registrados.

**Bruna Iosimura:** Tá aí. Não entendi porque para mim agora ficou bem claro que são dois temas grandes de forma diferente de de duas formas diferentes que a gente pode tratar, né? Fechou?

**Maria Moreira:** Isso. Exato.

**Aurelio Saraiva:** Isso. De qualquer forma,

**Guilherme Malinski:** Aqui

**Aurelio Saraiva:** é assim, se você precisar constar os dados, tá tudo centralizado e o único serviço, né, é a auditoria para para você fazer, tá? Não precisa acessar a auditoria da CRIVA é aqui,

**Bruna Iosimura:** Bom,

**Aurelio Saraiva:** auditoria do da IA Factory é lá, não é um local só, né?

  
  

### **00:26:52**

  

**Aurelio Saraiva:** E aí você sabe exatamente quem que tomou a decisão, foi a CRIO ou se foi um agente, ali. Então tá tá centralizado, né?

**Guilherme Malinski:** E acho que dando mais clareza, ô Bru, eh, eles vão mexer ali na parte do backoffice, tá? na parte da coleta do documento ali pelo consultor, no momento que anexa vai rodar o agente de Ali depois que ele aí eu não lembro muito bem o fluxo que Malvar me mostrou ontem, mas é depois ele a gente vai resolver ali da parte do autoserviço e a análise do consultor ali em formalização, né? Mas na prática, pessoal, só para ver se eu entendi, até anotei aqui, mandei pro Henrique também, hoje Trust só tem integração ali com a PH3A. A ideia é que a gente mantenha essa integração enquanto ela funcione ali, né? enquanto a gente não descontinua essa aplicação. E se a gente for precisar de outra CODS, Zip Online, sei lá, Serasa que eu anotei aqui também que a gente pode tentar consultar alguma coisa de vínculo, a ideia é que Trust faça a integração, exponha as informações que os fornecedores devolvam e aí vai ter os dois desafiantes, vai ser o crio para tomar uma decisão e aí a factory também pode se beneficiar do resultado do fornecedor para poder incluir no fluxo de tomada de decisão dentro da EA.

  
  

### **00:27:59**

  

**Guilherme Malinski:** É isso, né? Porque daí a gente já constrói uma primeira versão da entrega do comprovante de vínculo no auto serviço pensando em usar só a PH3A por enquanto, que é o que Trust já tem integrado. No momento que a gente fala, ó, a gente vai descontinuar daqui duas, três semanas a PH3A, ou o ideal é avisar antes, né, que daí a gente tenta planejar para se integrar com outros fornecedores que podem fazer mais sentido pra gente testar e incluir nessa nova regra do cribo. incrível, só sendo tomador de decisão de negócio ali enquanto ele tiver funcionando para esse para esse cenário e o time de A também consegue se beneficiar. Perfeito.

**Henrique Luiz Sousa:** Só uma palavrinha para ajustar, não são desafiantes, né? são soluções, são caminhos ali, soluções, eh, são consumidores dessa informação. Então, eh, crio crio e políticas consomem a informação paraa tomada de decisão e aory consome a informação que eles precisam também para seguir com o fluxo, a decisão pertinente a eles, né? Mas não é a a princípio não é ideia de de desafiante ou substituição, né?

  
  

### **00:29:03**

  

**Henrique Luiz Sousa:** É só trust ser a ser a sustentar essa integração e ser a fonte para para n consumidores.

**Luiz Morais:** Aí no caso,

**Guilherme Malinski:** Sì.

**Luiz Morais:** Aurélio, opa, desculpe na tua frente, mas é bom que conecta nesse assunto aí. No caso, Aurélio, este seria um data source para esse tipo de dado aí ou mudaria essa arquitetura? Como ficaria?

**Aurelio Saraiva:** Como assim? Não, não, não entendi.

**Luiz Morais:** É, você falou que, se eu não me confundi, que no futuro, em vez dos drivers teriam data sources internos. Aí no futuro o trust, como ele fornece esse dado, seria um data source para esse tipo de informação aí.

**Aurelio Saraiva:** Eh, não, a gente teria um serviço que se conectaria a todos os serviços, no caso fornecedores externos, tá? E esse serviço ele faria o papel de prox para qualquer fornecedor, tá? Eh, então o Trust não não teria mais conexão para coletar dados diretamente do festor, ele se conectaria diretamente a esse data source, né, que é o mesmo que estaria sendo usado incrível, o mesmo estaria usando também em outras fontes também, tá?

  
  

### **00:30:11**

  

**Aurelio Saraiva:** Eh, então, eh, transferia o uso do data source também, tá? Não uma conexão direta.

**Luiz Morais:** Entendi. De toda forma seria interno, né? Então manter internamente em trust facilita essa mudança no futuro, né?

**Aurelio Saraiva:** Sim, sim. Vai, vai, vai ter que ser rescrito de qualquer jeito, né? Eh, só que eh independente do local, né? Se eu me conectar diretamente, se eu me conectar via trust ou se eu me conectar via cri, né? O nível agora é qual que é o nível de acoplamento e flexibilidade que eu quero dar nesse momento pro time seguir, né, fazendo os testes, né?

**Luiz Morais:** Isso. Só um último comentário. Eu até tava defendendo a outra opção de levar essa consulta pro drive, porque no desenho atual realmente faria mais sentido, né? eh ficar em trust essa consulta, só consulta e retorno, eh, teria basicamente a responsabilidade do drive é hoje. Só que como tem essa visão pro futuro para ter essas mudanças, então realmente não faz mais sentido a gente ir aumentando a dependência lá, onde a gente vai no futuro eh descontinuar, mudar para para ficar interno, né?

  
  

### **00:31:22**

  

**Luiz Morais:** Então, atualizando a minha sugestão aqui, eu sigo uma recomendação do Aurélio de a gente já ir alinhando essa nova arquitetura aí.

**Vitor Ribeiro:** Beleza, acho que estourou aqui já a agenda. Então, nesse primeiro momento, a gente iria numa linha de ter duplicidade de consulta com a Peg 3a, porque hoje a gente já tem no CR e vai consultar por fora, mas tá claro para todo mundo. Eh, se mês que vem a gente quiser tirar a PH3A e colocar a COD ou a Serasa, vai ter que entrar no roadmap de Trust, no backlog, concorrendo com as outras iniciativas que a gente tem ali para fazer essa consulta externa. Eh, e o principal objetivo de ter essa consulta externa seria por conta da factory, nesse primeiro momento aqui desse desse case aqui, para vocês não terem que ficar chamando o crio toda hora para fazer alguma validação. Seria isso, Maria, para você ter os dados ali para poder tomar decisão.

**Maria Moreira:** Eu acho que se a gente for muito, se for pensamento simplista, sim, mas pensamento sistêmico não, porque o principal ponto é, a gente tem vários fornecedores.

  
  

### **00:32:30**

  

**Maria Moreira:** No passado você ter um data collector universal, que é o casar transún, tudo bem, você vai vários sentidos porque você não consegue desenvolver. A gente fez integração com os API, com Infocar, com eh car Big Day, tá fazendo em uma semana. Então você não tem uma dependência de um driver, porque você consegue conectar direto, por exemplo, e você tem uma aplicação, creditas. O ponto não é tipo, é você democratizar o acesso a esse dado. Eu posso ter acesso a esse dado. E o cash existe no Não precisa cobrar dobrado, porque existe camadas nas nossas aplicações que tem um cash próprio. Se eu vou lá na PH3A lá em Trush e Bato e eles já consumiram pro CPFX, eu posso não necessariamente eu vou pagar de novo, porque se ele tiver uma camada de cash de resiliência aqui, nossa, de arquitetura. Agora, o ponto é que nem todo o cash ele deveria ser mantido, porque eu tenho que ter um prazo, porque a pessoa pode perder o vínculo, ela pode ter deixado de ser cônjuge de alguém ou então, enfim, o veículo pode ter tido uma multa X e hoje ele já não tem mais porque foi quitado.

  
  

### **00:33:30**

  

**Maria Moreira:** Então tem dados que são cacheados ou não cacheados. Então eu acho que é muito mais uma visão sistêmica, eh, pensamento sistêmico do que qualquer outra coisa. É de não ter que criar uma solução única, sendo que outras pessoas podem acessar esse dado. Vou até um pouco mais. O time de collections de portfólio, ele tá precisando agora acessar os dados da Infocar. Tipo, eles teriam que acessar o cri acessar enfocar e rodar uma política. Não, eles querem o dado bruto. Então eles têm um, a gente tem um enfocar conector, é collector que eu não sei qual que é o dos dois, que dá para puxar, puxar e todo mundo acessa porque o cash ele fica lá junto e o crio também puxa de lá. Então é muito mais sobre onde é a fonte e quem vai consumir. Pode ser diferente pessoas.

**Vitor Ribeiro:** Beleza.

**Mateus Malvar:** Всё.

**Vitor Ribeiro:** Só só o rapidinho. Eh, Malvar, Aurélio, aí eu não sei quem se é você que tá encabeçando. Eu acho que vale aí, eu acho que até invadir aqui a fronteira de motores.

  
  

### **00:34:22**

  

**Vitor Ribeiro:** Acho que vale chamar uma conversa com ele só pra gente tá todo mundo alinhado. Se for esse mesmo a definição da empresa, beleza, vamos significar nós, tá? Mas eu acho que precisa est alinhado com eles. Aí eu acho que vale puxar o Flávio ali, o André, enfim.

**Mateus Malvar:** E só uma correção,

**Aurelio Saraiva:** Beleza. M.

**Mateus Malvar:** é só uma correção assim, a gente já tá utilizando hoje porque já tava exposto em trush, tá? Eh, e já tá duplicado, então não teria

**Vitor Ribeiro:** Mas tava usando para qual? Eu não lembro de tá usando em algum processo de autoequity. Tá usando assim hoje, algumas semanas, né?

**Mateus Malvar:** isso é é muito rápido mesmo aqui.

**Vitor Ribeiro:** É, então aí eu não tava sabendo,

**Mateus Malvar:** É que muda.

**Vitor Ribeiro:** mas beleza.

**Mateus Malvar:** É boa. Mas é isso. E aí eu vou colocar lá no chat, então, e a gente vai com esse direcionamento. E e aí os próximos passos e acho que o Aurel já trouxe, né, de tipo visão de Q1, a gente tentar tirar essa duplicidade, mas pela por flexibilidade data e aí tentar tirar

**Vitor Ribeiro:** Você

**Mateus Malvar:** esse desacoplamento dos provedores e de dados externos a longo prazo. Sim. Oi,

**Vitor Ribeiro:** puxa. Posso puxar aqui uma agenda, galera?

**Aurelio Saraiva:** Pode sim. Eh, inclui o Edu. Edu que tá encabeçando essa frente,

**Vitor Ribeiro:** Ah,

**Aurelio Saraiva:** tá? Mas eh,

**Vitor Ribeiro:** mas pode colocar você também.

**Aurelio Saraiva:** então se pode me colocar também,

**Vitor Ribeiro:** Tá bom,

**Aurelio Saraiva:** tá?

**Vitor Ribeiro:** fechou. Valeu, pessoal.

**Mateus Malvar:** Falou, gente. Ч.

**Vitor Ribeiro:** Так.

**Aurelio Saraiva:** Co?

**Henrique Luiz Sousa:** Valeu,

**Bruna Iosimura:** Obrigado, pessoal.

**Luiz Morais:** Perí.

  
  

### **A transcrição foi encerrada após 00:47:49**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
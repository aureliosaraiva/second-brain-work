# **ð Observações**  

 jul. 7, 2026

## **Evolução - Processos de Data Science**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Caio Quini](mailto:caio.quini@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com.br) [Vivian Mayumi Yamassaki](mailto:vivian.yamassaki@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com) [Bruno Belluomini](mailto:bruno.belluomini@creditas.com) [Pedro Maia](mailto:pedro.maia@creditas.com)

Anexos [Evolução - Processos de Data Science](https://calendar.google.com/calendar/event?eid=MzBvOHNla3E4ZmtlbXRjdmNuY2F0MXF0c2MgY2Fpby5xdWluaUBjcmVkaXRhcy5jb20) [Notes - Evolução - Processos de Data Science](https://docs.google.com/document/d/10-WDfsG0N2JFLPPaV6lcCe4A6hxJy0hbTgFOt21pB3s/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?usp=drive_web&tab=t.h45be9777snq) 

  
  

### **Resumo**

O encontro avaliou gargalos na implantação de modelos e definiu a revisão estratégica da arquitetura atual.  
  
**Gargalos no pipeline atual**  
O fluxo de desenvolvimento sofre com atrasos na implantação, sobrecarregando a equipe de Ciência de Dados com tarefas de infraestrutura ineficientes. A dependência de múltiplos times para configuração de tópicos trava o progresso.  
  
**Desalinhamento de maturidade técnica**  
A infraestrutura de engenharia trata modelos estáticos como aplicações dinâmicas, gerando atritos com o catálogo Backstage e visibilidade de vulnerabilidades. A equipe de Ciência de Dados carece de suporte especializado para atender às demandas de teste.  
  
**Decisão de revisão arquitetural**  
O grupo definiu a necessidade de redesenhar a arquitetura ideal, priorizando a simplificação de processos e a autonomia da equipe de dados. A estratégia de monorepo será explorada para resolver problemas de escalabilidade.

  
  

### **Próximas etapas**

  - \[Caio Quini\] Mapear dependências: Listar as tarefas de desenvolvimento, as dependências e os times responsáveis para compartilhar com a equipe.
  - \[Alexandre Keller Albalustro\] Discutir arquitetura: Conduzir a análise crítica da estrutura de deploy atual e propor soluções para os gargalos de engenharia.
  - \[Felipe Dias\] Testar monorepo: Avaliar a viabilidade da estratégia de repositório único para verificar a escalabilidade e o gerenciamento de recursos dos modelos.

  
  

### **Detalhes**

  - **Desafios no processo de desenvolvimento de modelos**: Caio Quini explicou que o processo de desenvolvimento está dividido em três etapas: pré-desenvolvimento, desenvolvimento e implantação, ressaltando que a etapa de implantação representa dois terços do tempo total, criando um gargalo significativo ([00:00:00](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.kckn2oi13c53)). Caio enfatizou que a equipe de Ciência de Dados (DS) sente-se limitada por essa estrutura e que, embora o uso do Data Bricks seja uma expectativa futura, é necessário evoluir o processo atual para não depender apenas dessa transição ([00:02:27](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.3y7kf5z2thoc)).
  - **Fluxo atual de implantação de modelos**: Pedro Maia detalhou o processo tradicional de implantação, que envolve o uso da estrutura do NeuronConfig, criação de tickets para a Transunion e Creditas, testes locais (Ptest), testes de estresse via API e a configuração de tópicos no Kafka (variáveis brutas, processadas e resposta) ([00:03:40](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.f4swvugtuw3u)) ([00:06:10](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.kokik0sveyrf)). Pedro observou que, após a criação dos tópicos via Rubot, é possível realizar testes em staging, e se não houver dependências críticas, o deploy em produção permite a alimentação de dados no Redshift com latência de 5 a 10 minutos ([00:07:42](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.jmlg4n5enzjc)).
  - **Gargalos identificados na implantação**: Caio Quini apontou que a criação de repositórios e a disponibilização e consumo de tópicos no Kafka são as etapas mais críticas, levando algumas semanas para serem concluídas. Ele destacou que a forma atual de enxergar o processo acaba tornando o deploy o ponto inicial de todos os testes, o que gera ineficiência ([00:10:31](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.19m4u0vkwz7z)).
  - **Perspectiva de engenharia sobre a maturidade do pipeline**: Renato Zannon argumentou que o modelo atual de infraestrutura assume que as aplicações já foram testadas e validadas, tratando o processo como a etapa final de publicação ([00:11:43](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.8zbl2jrl83k0)). Zannon observou um descompasso entre as expectativas de engenharia para aplicações evolutivas e a realidade dos modelos de Ciência de Dados, que são frequentemente estáticos e não recebem manutenções constantes de código após a publicação ([00:13:12](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.1uhlnngu63xm)).
  - **Problemas técnicos e dívida estrutural**: Aurélio Saraiva e Felipe Dias discutiram a carga de engenharia transferida para o time de DS, mencionando dificuldades como falta de atualização de templates, vulnerabilidades presentes nos projetos, e a aplicação ser tratada incorretamente como um website no catálogo do Backstage ([00:16:00](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.3l62vvz3o1oi)). Felipe Dias reforçou que o principal atrito atual reside na utilização do Rubot para o Kafka e na visibilidade das vulnerabilidades, que agora são mais evidentes com o novo fluxo de revisão ([00:18:16](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.z1goid3a5w36)).
  - **Responsabilidade da plataforma de IA**: Alexandre Keller Albalustro reconheceu que a equipe de AI Platform tem a responsabilidade de revisitar essas dores e facilitar a infraestrutura para o time de Ciência de Dados. Alexandre enfatizou a necessidade de garantir que o time de DS tenha autonomia para realizar deploys sem atritos excessivos decorrentes de detalhes de infraestrutura ([00:19:49](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.7uy5frnuo9p8)).
  - **Capacidade técnica da equipe de Ciência de Dados**: Caio Quini destacou que o time de Ciência de Dados não possui capacidade técnica ou de pessoal para atender a todas as camadas de teste e infraestrutura exigidas sem suporte constante de outros times ([00:24:05](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.xylae1k4a11l)). Caio ressaltou a necessidade de equilibrar a preocupação com o risco técnico de implantação com o risco de negócio, como o monitoramento do desempenho do modelo em produção ([00:25:14](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.669h3qj1lewn)).
  - **Sugestão de revisão arquitetural**: Daniely Luz Santos sugeriu que, em vez de tentar resolver todos os problemas imediatamente, o grupo deve desenhar uma arquitetura ideal e identificar os pontos mais críticos que representam risco para a Creditas ([00:26:38](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.4rm0km77tv0v)). Daniely pontuou a importância de separar responsabilidades e avaliar como novas ferramentas, como o Data Bricks, poderiam suprir lacunas atuais que o time de DS não consegue desenvolver ([00:28:01](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.4joxmzqxpib4)).
  - **Desafios da estrutura de aplicações**: Aurélio Saraiva classificou como inviável a estratégia de manter "uma aplicação por modelo", devido à dificuldade de manutenção e configuração, sugerindo a necessidade de repensar a arquitetura ([00:28:01](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.4joxmzqxpib4)). Felipe Dias mencionou a possibilidade de testar uma estratégia de monorepo para melhorar a escalabilidade, embora tenha alertado que problemas de vulnerabilidades frequentemente surgem nos templates, independentemente de atualizações constantes ([00:29:12](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.xz3rw4yuyidw)).
  - **Próximos passos para a arquitetura**: Caio Quini e Alexandre Keller Albalustro definiram o fechamento da reunião, com o compromisso de Caio em listar as dependências e responsabilidades dos times e a coordenação de Alexandre com Renato Zannon, Aurélio Saraiva e Felipe Dias para liderar a análise crítica da arquitetura atual e propor soluções ([00:33:41](https://docs.google.com/document/d/1j-FI6mpsYDXYEg1ptCvN-y08MCgvS2a7kmqvGs5-aFI/edit?ouid=108913238464406425154#heading=h.ncqpasmykrav)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AC76Kmb2wchR01h7E4w3DxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **Evolução - Processos de Data Science - Transcrição**

### **00:00:00**

  

**Caio Quini:** Ó, eu também compartilhei, já vou compartilhar aqui com vocês aqui as notas. Isso aqui tá nas notas da da reunião, tá? Então todo mundo pode acessar. Que que qual que é o lance? A gente tá com duas grandes dores hoje no nosso processo inteiro de desenvolvimento, tá? Então tem uma etapa pré-desenvolvimento de modelo que é, pô, onde que eu encontro o dado? Qual que é o dado certo? Faz sentido ou não faz? Eu vou conseguir puxar isso pro meu modelo em produção? Isso é uma etapa que custa muito tempo pra gente durante o desenvolvimento. Não, não quero falar desse momento agora porque eu acho até que são pessoas diferentes e tal. Talvez as lideranças sejam as mesmas, mas o objetivo seria outro. Depois disso, a gente tem a etapa do desenvolvimento dos modelos em si mesmo, onde a gente gera os scores, valida com os times de negócio e chega naquele momento de beleza, definimos qual que é a fórmula, qual que é o score a ser entregue, isso tá aprovado pelo nosso comitê aqui, vamos seguir pro pra parte de implantação para consumir esse modelo em produção. E aí tem a parte a partir deste momento, então tô quebrando em três grandes partes aqui, que é a parte de implantação para, sei lá, seja a esteira consumir, seja os times de negócio consumirem e tudo mais.

  
  

### **00:01:15**

  

**Caio Quini:** É, é nesta parte que eu queria focar, tá bom? E aí, gente, eh, eu acho que tem muitas coisas aqui que a gente pode, a gente vai chegar num ponto, pô, sempre foi feito assim, mas talvez não devesse ter feito assim ou dá para fazer de outra forma e tudo mais. Eu quero meio que dar um panorama geral de como estão as nossas dores e meio que pedir ajuda mesmo, sabe? Porque o o ponto é o o foco do nosso trabalho aqui, que é o desenvolvimento dos modelos, ele acaba sendo no máximo 1/3 do tempo de todo o desenvolvimento e a gente tá gastando 2/3 do tempo entre início do do projeto e entrega do projeto, que é de fato a entrega de ponta a ponta. a gente tá demorando três vezes mais do que só o desenvolvimento do projeto em si. E aqui é uma etapa crucial. E aí eu acho que isso passa por muitas coisas. passa primeiro porque a gente se adequa um pouco a como as coisas são feitas em tecnologia e aí a gente não tem as capacidades técnicas necessárias para fazer isso. A gente acaba precisando de ajuda de muitos times. E aí a gente entende que os times estão sobrecarregados e, né, pegar na mão e ajudar é complexo e aí talvez a gente tenha que ir por um caminho um pouco diferente.

  
  

### **00:02:27**

  

**Caio Quini:** Ou talvez seja porque aquele processo específico não atende a nossa necessidade e tal. E aí eu falar só de como a gente se sente fazendo essas coisas, acho que não é justo. Por isso que eu abri esse fórum pra gente discutir sobre como é, como pode ser e como deveria ser. Dani, eu sei que a primeira coisa que você vai falar para mim, talvez quando você olhar isso aqui, é, mas daqui a pouco a gente vai ter o data bricks e aí a gente não vai mais ter problema. E eu eu tô contando com isso, mas assim, sendo muito sincero, gente, abrindo meu coração aqui com vocês, já a gente já ouviu isso quando ia ser o Sagem Maker, a gente já ouviu isso quando ia ser o Sagem Maker Unified Studio. E provavelmente a gente vai ouvir isso agora vai ser o Data Breaks, mas até lá a gente continua preso nisso e pode ser que não dê certo, a gente vai continuar preso nisso. Então eu queria pelo menos evoluir um pouco aqui pra gente sair do lugar que a gente tá e se lá na frente isso não for mais um problema, melhor para todo mundo, sabe? E aí eu mais ou menos criei essa lista aqui. E aí eu vou pedir, eu acho que talvez o Pedro Maia que colocou aqui, ele pode dar um pouquinho do assim, passar rapidinho sobre o que que é cada uma dessas etapas, Pedro.

  
  

### **00:03:40**

  

**Caio Quini:** E aí a gente pode ir discutindo. Eu talvez isso já seja claro para todo mundo. E desculpa se eu for redundante, mas é só para garantir o que que o que que tá aqui, que todo mundo tem o contexto da mesma coisa, tá bom? E gente, fica à vontade para me interrompendo e a gente vai falando, tá? Pode ser, Pedro. Você passa aí,

**Pedro Maia:** Show. Passo sim. Boa. Eu a gente acabou listando a etapa de uma implantação de um modelo tradicional, tá? Então meio que isso não entra muito em relação, por exemplo, aos modelos de precificação ou a préq certas particularidades, principalmente em relação ao neuron, porque eles são modelos que não utilizam a estrutura do neuroncigue, de fato, assim, utilizam algumas etapas dessa da estrutura do neuron, então meio como se fosse uma implantação de um asa, de um OP, de um renditas, etc. Eh, então a gente monta dentro da estrutura do neuroconfig a listagem das variáveis no cérebberos e também a criação do pipeline para pro modelo em produção. E e isso a gente acaba definindo as variáveis de entrada que permite a gente poder abrir um ticket na Transunion para a criação do driver da Crivo, que vai servir de input no modelo, né?

  
  

### **00:04:59**

  

**Pedro Maia:** Eh, pode me interrompendo, tá

**Bruno Belluomini:** Só um adendo aqui,

**Pedro Maia:** gente?

**Bruno Belluomini:** tipo, igual o Pedro falou, acho que aqui tá bem de um modelo mais tradicional de risco. E aí, acho que é por isso que tá envolvendo crio, transúion, porque são coisas que a gente usa lá nos motores eh que envolvem a crio. Mas e boa parte, 99% do resto da lista se aplica, por exemplo, a OPS, modelos de listagem que seria mais operacionais, coisas que são usados que não na etapa de análise de crédito, mas aí interpreta como todo o resto é mais pra gente conseguir provisionar essa escoragem para sei lá um core um core, mas mesmo core não exige mais mas qualquer outro qualquer outra aplicação querendo consumir esse modelo, tá? Só is aí dis lembrei que nem tudo passa pelo crime.

**Pedro Maia:** É isso no é eu acho que num geral acaba passando, mas e aí pro por isso que tá aí que aí acaba sendo também uma etapa que é um ticket que acaba também levando um pouco de tempo por conta da da transúion. E aí dado essa estrutura pronta, a gente se for um modelo novo, então por exemplo, acho que o o Aafin agora que a gente tá é o a primeira versão do modelo que a gente tá utilizando a estrutura do neuron, né?

  
  

### **00:06:10**

  

**Pedro Maia:** antes eh consumia ou da cerza e aí depois a gente na verdade colocou uma regra de regressão no viavo mesmo. Então a gente nunca utilizou o neuroconfig e como ele a gente tá utilizando pela primeira vez, então agora a gente tem que abrir para esse modelo novo, criar a aplicação dela dentro do Clediditas, né? Então, então dentro dessa etapa de abertura de tickets, além do ticket da transúion, a gente também abre o ticket de abertura da aplicação pro pro Creditas. Tendo essa aplicação, eh, eu acho que o dois e o três é algo que dá para fazer mais ou menos ao mesmo tempo, já que o o a etapa três são meio que testes locais. Então, a gente faz os testes via P test para garantir que a o que a gente tem na como target, né, como como predict nas nossas bases de teste, vão ser os mesmos eh resultados em produção e depois alguns testes de estresse via API no local host mesmo. Então, principalmente aqueles testes do tipo, ah, se vier tudo nulo, a gente ainda vai conseguir escorar ou até, ah, não, eu quero que essa variável realmente dê erro, dê pau se ela vier nula, porque não faz sentido ela vir nula, sei lá, um, por exemplo, um score de birô que a gente tem a base full da BVS ou que a gente tem que garantir que a Serasa, por exemplo, nos dê alguma alguma algum valor de variável, então esse é uma variável que realmente não pode vir nula e se vier nula tem que dar pau.

  
  

### **00:07:42**

  

**Pedro Maia:** Então, é basicamente nessa etapa que a gente faz alguns testes de estresse para garantir que vai tudo rodar ou vai quebrar quando eu que quando a gente quiser que quebre mesmo. Se tudo passar certinho, o que essa etapa também pode demorar um pode demorar um pouquinho, principalmente por conta do pest, mas aí a gente vai pra criação dos tópicos no repositório da Events e a abertura do desses tópicos via Rubot, né? Então, a gente cria o mais ou menos três partições de tópicos, né? Então, é um tópico para as variáveis brutas, um para elas processadas e um tópicos que é a variável resposta do modelo, né? Que é o output de do o do output do neuroconfig. E depois disso a gente pode eh hoje o conto. Isso. Foi mal, foi eu errei. Desculpa no pidentic. É isso mesmo. A gente utilizava os cérberos antes, o P dentic a gente tá utilizando desde 2024, se eu não me engano. Então eu confundi mesmo. Mas ah, quando a gente abre os tópicos via Robot, a gente já pode fazer alguns testes em staging, né? Desde que a aplicação esteja eh a aplicação da etapa 2A, ela esteja criada, a gente consegue fazer a chamada tanto no tanto no na staging quanto no dendrito em staging, chamando o modelo específico, tá?

  
  

### **00:09:17**

  

**Pedro Maia:** Se for um modelo novo, então que a gente não tem nenhuma dependência de esteira e não tem nada que vai quebrar se a gente subir em prod, a gente também pode fazer a mesma coisa em Prod, porque a gente já vai populando esse tópico em Proda etapa seis, que é a abertura do ticket pro time de DP, disponibilizar os dados que já estão no CAFCA, no headshift e também fazer a a integração, né, de sempre que bater no CAFCA, alimentar o headshift com aquele delay, acho que é uns 5 ou 10 minutos, né? Então é quase real time. Dado isso, a gente pode considerar que a uma a etapa de deploy foi completa.

**Caio Quini:** Eh, boa, Pedro. Obrigado. E aí, já abrindo para para vocês ou não? Acho que por que que eu pedi para pro time trazer esses essas etapas, gente? Porque assim, primeiro quero deixar muito claro que eu sou um grande defensor de todo esse fluxo, que é o que a gente tava brincando no começo da reunião ali, antes da galera chegar, eu e o Alê. Eu falo isso para todo mundo. Quem define onde, como que a gente faz as coisas, o que que a gente entrega, é o time de MLE, AI platform agora, né, ou data platform.

  
  

### **00:10:31**

  

**Caio Quini:** E e a gente entende que isso aqui faz muito sentido pela, né, por toda a robustez do processo, o que entrega para possibilitar monitoramento depois, rastreabilidade e tudo isso. É fundamental a gente ter isso. Por isso que eu sempre brigo contra, ah, vamos discutir cri, vamos discutir eh colocar uma forma de rodar modelos dentro das próprias Serasa. Não, gente, a gente tem uma plataforma aqui dentro de casa que que é uma o melhor que eu já trabalhei, mas isso não quer dizer também que não tenha pontos que a gente não possa evoluir, né? E eu acho que esse é o grande objetivo aqui. E aí eu acho que os principais pontos que acabam virando gargalo pra gente, eh, se não me engano aqui, eu acho que é o o ponto, é o a criação do do repositório aqui. Deixa eu ver qual que é o etapa aqui, que é o que a gente tá discutindo ali, o Aurélio e o e o Zanon. E o ponto seis aqui, que é o lance da disponibilização dos tópicos e consumo e a e alimentação dos tópicos, que esses pontos acabam demorando assim algumas semanas. E é um negócio que como eu tava tava discutindo com aelli só para todo mundo ter contexto, falou: "Pô, tá faltando um monte de coisa aqui".

  
  

### **00:11:43**

  

**Caio Quini:** E aí eu comentei, falei, talvez a forma como a gente enxergue isso seja muito diferente de como talvez a gente deveria estar fazendo e como e aí a gente precisa encontrar um ponto ótimo, porque pra gente isso é o começo de tudo. A gente começa a fazer as coisas lá dentro a partir do momento que a gente vai fazer o deploy e todos os testes acontecem depois, né? E aí talvez a gente deva pensar numa forma diferente de trabalhar. E eu queria muito também ouvir vocês e por isso que eu chamei tanta gente para esse papo, tá gente? M.

**Renato Zannon:** Deixa eu começar comentando que assim, eu acho que o modelo que a gente tem hoje, ele é muito falando do ponto de vista de eh de infraestrutura e de engenharia, tá? Eh, o modelo que a gente foi eh tem hoje desenhado, ele parte da premissa que uma aplicação já foi testada, certo? eh falando do do de ir paraa produção, né, que ela já foi testada, que ela já está validada e agora a gente tá no etapa final só de publicado, certo? Então, eh, de certa forma, eh, por isso que a gente tolera uma um delay maior, vou colocar uma burocracia maior para esse estágio, porque eu tô partindo da premissa que, cara, isso aqui é só realmente pegar um trabalho que já está concluído ou, né, num alto grau de maturidade e levá-lo paraa produção.

  
  

### **00:13:12**

  

**Renato Zannon:** É, só que no pipeline que vocês têm hoje, pelo menos nesse desenho aqui, isso é a isso é uma das etapas iniciais, tá? Eh, e aí a gente acaba invertendo isso e a gente coloca para um processo de revisão algo que ainda não tá maduro do ponto de vista da engenharia, né? Entendo que toda a pesquisa, a montagem do modelo, etc. já foi. Mas, cara, testes unitários, por exemplo, é algo que a gente esperaria já terem robusto. Testes em staging é algo que a gente pensaria já estar robusto. Documentação do ponto de vista de de pessoas técnicas que precisam entender como que aquela aplicação funciona. É algo que já deveria estar robusto nesse estágio. Então, acho que tem uma questão talvez seja tão simples quanto uma ordenação de passos aqui que a gente consegue que a gente consegue mudar. Eh, mas acho que também tem um ponto aqui que é um mism de modelos, tá? Porque tudo isso que a gente tem pensado para aplicações, parte de uma premissa que eu tenho time de engenharia por trás que vai, cara, tá dando manutenção naquela aplicação no longo prazo, que eu tenho uma expectativa de evolução daquilo no tempo, certo? que eu vou ter novos end points, novas funcionalidades e por conta disso eu preciso ter uma base robusta antes de publicar isso em produção.

  
  

### **00:14:33**

  

**Renato Zannon:** Eh, no caso dos modelos de DS, pelo que eu entendo, a gente depois que publica o modelo, a gente não é muito frequente a gente fazer atualizações naquela code base, certo? Tanto de cara de manutenção, eh, sei lá, update de dependência, por exemplo, quanto diferença de funcionalidade mesmo. Ele tá meio que pronto, certo? Eu posso até ter outro, mas cara, vai ser uma V4, uma V5, que eventualmente vai ser até outra aplicação, não vai ser a mesma. Eh, então acho que a gente tem um bismat grande aqui, que vocês acabam sentindo muito esse processo de engenharia que a gente constrói para aplicações que vão ser evoluídas no tempo várias vezes, porque vocês têm várias pequenas aplicações que são quase que estáticas, né? Então eu acho que a gente precisa repensar como isso se aplica paraos modelos de DS, tá? Eu não, eu não acho que a gente pode tentar deixar isso mais rápido, mas essa fricção foi em parte pensada para não ser rápida, porque a gente queria desincentivar a criação de múltiplas aplicações pelo mesmo time. E aí vocês estão sentindo isso?

**Aurelio Saraiva:** É, e complementando também aqui, é que me eh acho que a gente citou isso na TR, acho que o Zan citou que a gente tá jogando uma carga de engenharia pro time de vocês, né, de aplicações que normalmente não são vocês que talvez são responsáveis, né, que a gente acaba exigindo processos, tá?

  
  

### **00:16:00**

  

**Aurelio Saraiva:** Como por exemplo, eu vou pegar a aplicação que a gente tava discutindo ali, que era, se eu não me engano, Closing Probability Home Act, é isso, né? Que tava no ticket, era isso,

**Caio Quini:** Não tinha esse,

**Pedro Maia:** Isso.

**Aurelio Saraiva:** né?

**Caio Quini:** mas a gente tava falando de um Aafim V4 também, né, que é o que o pessoal comentou aqui.

**Aurelio Saraiva:** Tá,

**Caio Quini:** M.

**Aurelio Saraiva:** não beleza. Vou vou vou vou pegar esse aqui como exemplo, tá? Eh, aí aí acontece, faltam algumas estruturas no projeto, independente de de coisa, por exemplo, o ritmo do projeto tá ainda com exemplo do neuro do neuro sempre, sabe? A gente não revisou o projeto. Eh, o próprio projeto já foi replicado com inúmeras vulnerabilidades. Quem que é responsável em resolver as vulnerabilidades, né? E assim, aí o catálogo, o a a o catálogo ali assim do backstage, né? também não foi revisto, né? A aplicação tá sendo tratada como uma aplicação web, um website, né? Aí acontece, aí a gente tem outros problemas aí envolvido também, né?

  
  

### **00:17:00**

  

**Aurelio Saraiva:** Que aí é a gente acaba jogando a carga para vocês que estão só duplicando o template e querendo subir um um modelo, né? Eh, de algumas estruturas mínimas que a gente espera dentro do projeto, né, para subir um novo ambiente, né? Por quê? Porque se eu se eu não coloco essa fricção de estrutura mínima, né? Eh, quando eu for para produção, daqui a um ano vai tá igual, né? E a gente não vai ter as informações mapeadas corretamente, né? Então, só trazendo esse outro exemplo aqui que é de eh coisas que talvez não deveria ser vocês responsáveis para subir o modelo.

**Felipe Dias:** Vocês estão me ouvindo bem? Tá.

**Aurelio Saraiva:** Sim.

**Felipe Dias:** Eu quero falar sobre o que o Aurélio comentou, é que isso acontece mesmo assim, tipo, os projetos são criados ali com base no template e o a galera normalmente só se preocupa com neuroncig, né? não atualiza lista de dependências, não, não atualiza às vezes até a rota que o modelo vai ser chamado. Tipo, peguei um problema recentemente que um modelo tava chamando uma rota do neuroexample e stag muito grave assim, tipo, não ter esses processos de revisão, né?

  
  

### **00:18:16**

  

**Felipe Dias:** E agora com sem contar essa parte de vulnerabilidades que o Aurélio comentou. E acho que agora com aquele novo fluxo de revisão de adequação às PRs, a gente tá tendo visibilidade de tudo isso, né? E aí o processo ele em si, ele acaba ficando mais burocrático mesmo assim. Eh, e aí outra coisa que eu i comentar, a parte do plástica, isso o time ainda tá desenvolvendo um novo fluxo até onde eu sei. Se eu ali tiver mais novidades ali, aí você fala. Mas hoje eu acho que o o principal atrito mesmo eh ali na parte do capit, porque o pessoal não consegue utilizar o robote da mesma forma que conseguia usar anteriormente. E do restante de criação de aplicação, a galera não tem impedimento assim de criar o repositório local, por exemplo, e começar desenvolvimento até que o até que o repositório remoto seja criado, assim, isso não é um impeditivo, tá? Aí eu acho que é mais questão de de revisar o que vocês estão seguindo, cara. Так.

**Alexandre Keller Albalustro:** Ô, Fe, eh, assim, eu Fe e Lucas, eu acho que tem aqui um ponto, eh, que a gente precisa discutir até aqui como EI Platform, que é muito entender essas dores aqui, o o que o que o Aurélio e o e o Zanão estão trazendo, tá?

  
  

### **00:19:49**

  

**Alexandre Keller Albalustro:** Eu acho que a gente tem aqui uma responsabilidade como time de engenharia que cuida de toda a infraestrutura dos modelos, a gente precisa revisitar essas dores, tá? E aí, ô, ô Caio, para mim isso, esses essas dores aqui, elas até então a gente, eu pelo menos considerava que a gente tinha já passado por isso, né?

**Aurelio Saraiva:** e

**Alexandre Keller Albalustro:** Hoje você já já tinha autonomia ali para fazer o deploy do ser do das dos modelos ali usando a nossa plataforma e conseguindo botar isso em produção sem sem fricção ou minimamente com pouca ficção, tá? Eh, então assim, eu eu acho que fei e Lucas que a gente precisa aqui discutir e entender o quais são essas responsabilidades de engenharia que o Zanon e o Lucas tão tão se referindo que a gente precisa eh facilitar para pro time de de daência. A gente tem essa responsabilidade de entregar ali um do ponto de vista de infraestrutura, né? Eh, assim, eles não não deveriam estar tendo dificuldade em fazer um deploy do modelo por conta de um de algum detalhe de infraestrutura, de teste ou de qualquer outra coisa. Então, acho que tá faltando aqui talvez um um passo de a gente revisitar aqui e entregar uma experiência mais melhor pro time de ciência e dados, tá?

  
  

### **00:21:11**

  

**Felipe Dias:** Eh, só uma coisinha e rapidão, Zão. Eh, isso que o Alé comentou, tipo, eh, e o que o Aurel tinha comentado anteriormente, isso é muito com time de ciências de dados mesmo, tipo assim, definir dependências do projeto, isso a galera que precisa definir, eh, definir o que que precisa ser atualizado ali de documentação do projeto, né? Por isso que eu acho que a gente precisa, sei lá, talvez retomar um pouco ali o fluxo de desenvolvimento junto com o pessoal e reforçar ali o que é esperado, sabe? M. Yeah.

**Renato Zannon:** É, eu acho que dando dando minha opinião aqui só,

**Alexandre Keller Albalustro:** Так.

**Renato Zannon:** eu acho que é um ponto que é importante ter clareza das responsabilidades que é esperada de cada time para ter esse contrato claro, porque eh a impressão que passa quando a a gente olha repositórios antigos e aí tem eh fiz uma investigação aqui, eu encontrei mais de 20 repositórios de modelo. Eh, tem coisa com configuração do circle C ainda, sabe? Tem coisa muito antiga e que provavelmente não vai ser atualizada nunca. Eh, eu acho que a gente tem que ter a clareza se a gente vai manter esse modelo primeiro de uma aplicação por modelo, se isso é sustentável e segundo se a responsabilidade pela manutenção dessas aplicações é realmente com o time de DS.

  
  

### **00:22:35**

  

**Renato Zannon:** Se o time de DS tem o capacity e o para fazer isso, acho que é só porque tem uma tem um legado grande que está sendo criado essencialmente com cada novo modelo, tá?

**Felipe Dias:** Aham. Só para te responder isso daí da, vou te dar um exemplo aqui que é um exemplo bem antigo do Geod que tipo era muito ligado exatamente nesse contexto e o pessoal não tinha acesso a base de dados para retreinar o modelo e atualizando dependência do projeto. E aí o qual que foi a estratégia? Eh, tem um modelo geodada, então tem alguns outros modelos que estão entrando nesse mesmo cenário, tá? E tipo, precisa retreinar, não é só atualizar a dependência e tudo mais. Tipo, time de machine learning poderia, tão me ouvindo bem?

**Renato Zannon:** Agora melhorou.

**Felipe Dias:** Acho que é internet.

**Renato Zannon:** Agora melhorou.

**Felipe Dias:** É o time, o time de learning poderia atualizar ali as dependências, só que tipo, não é só atualizar dependência, porque isso pode driftar o modelo, entendeu? Então, tipo, às vezes, o modelo tem que ser retreinado.

**Caio Quini:** Ô fé, mas é que esse esse ponto, especificamente esse ponto, é um ponto que dois slacks resolvem, né? Aí o meu medo é a gente criar um processo para se proteger deste ponto, dessa exceção, aí isso virar uma regra que vira mais uma etapa.

  
  

### **00:24:05**

  

**Caio Quini:** E eu tô chamando de burocrático porque é como o time se sente no momento do desenvolvimento, sabe? E é uma coisa que eu tava falando com com o Zanom e com Aurélio e aí trazendo aqui para vocês, eh, muitas das coisas que a gente fala, putz, a gente precisa resolver esse problema aqui porque tem um risco disso aqui, dessa outra coisa acontecer. A gente vai em assim colocando mais e mais camadas de teste e tudo mais. E gente, sendo 100% transparente com vocês, o time não tem capacidade técnica e eu não acho que deveria ter para atender tudo isso com a autonomia que é esperado. Então, o que que acontece? para conseguir chegar, fazer o negócio de ponta a ponta, aí aí a gente é chato mesmo, porque a gente vai pedir ajuda pro Lucas, a gente vai pedir ajuda pro Aê, a gente vai pedir ajuda pro F, a gente sobrecarrega o Ned, aí a gente porque a gente não consegue fazer a etapa de ponta a ponta sozinho ou quando consegue é a Vivian que consegue. E eu acho que a gente tá falhando em termos de experiência quando uma pessoa, a gente não tem pessoas júnior, vai tem a Gaia, mas ela tá aqui há bastante tempo, a gente tem uma pessoa a mais júnior no time, o resto é tudo pleno, sior ou especialista.

  
  

### **00:25:14**

  

**Caio Quini:** As pessoas sofrerem para fazer o processo de ponta a ponta, eu acho que a gente precisa pensar em como isso tá sendo feito mesmo, né? E e eu concordo, existem muitas vulnerabilidades, coisas que a gente cria, mas aí eu questiono mesmo, será que isso deveria estar com a gente? Eu acho que a gente não tem, talvez não devesse ter mesmo a capacidade de atender a todo esse esse fluxo de de responsabilidades, sabe? Porque a gente tá aqui discutindo 100% a parte de colocar uma aplicação em produção e garantir que a gente não tem riscos para essa aplicação. Mas a gente falou zero aqui sobre o risco de negócio, que é uma outra preocupação que é igualmente importante pra gente, que é, pô, será que o drift impacta no negócio? Quanto que isso gera de originação? KS do modelo, tem um uma outra metade da do da moeda aqui que é igualmente importante pra gente, que é todo o monitoramento disso, sabe? Então, a gente caminhar com essas duas coisas é tá tá cada vez mais difícil, sabe? Com time mais curto assim. Então, por isso que eu queria pedir ajuda mesmo de vocês aqui para ver como que a gente consegue melhorar esse processo.

**Daniely Luz Santos:** É, gostei da brecha ser o time mais curto, porque a gente aqui tem um time curto também com alta expectativa e e as, né, generativas com crescendo cada vez mais, mas não.

  
  

### **00:26:38**

  

**Daniely Luz Santos:** Eh, eu queria trazer isso para alinhar a expectativa, que é eh por mais que o Al tenha falado, né, a gente vai levantar e vai executar, a gente ainda não sabe se a gente tem time para executar, então abrindo bem transparente aqui com todo mundo. E o que eu penso aqui é que teve algumas falas que o Zan deixou um pouco desconfortável de uma forma positiva ou não muito positiva, que é a questão de tudo que tá faltando. que o meu sentimento é que tem uma parte que vocês não deveriam, a gente tem coisas que vocês não deveriam estar executando, tem coisas que é uma absurdo a gente não ter dentro do ambiente de um modelo em produção, como os testes eh bem feitos e e funcionando, como os testes, tanto numa visão de testes unitários, mas também os testes de negócio, vamos dizer assim, os o avaliação daquele modelo numa visão de negócio. E aí com esse cenário me soa menos sobre a gente sair para resolver para vocês e mais sobre a gente desenhar o que seria uma arquitetura ideal e quais são os pontos mais críticos que a gente deveria começar assim, tipo, onde vocês não deveriam estar atuando e quais são os pontos críticos que hoje são risco para acreditas. Porque eu acho que se a gente conseguisse ter esse mapa de onde a gente tem que ir e até mesmo entender, pô, nesse mapa isso aqui é a aplicação que vai resolver.

  
  

### **00:28:01**

  

**Daniely Luz Santos:** a gente não resolve aqui dentro porque é uma coisa que a aplicação tem que tá lá em tempo de aplicação resolvendo. A gente conseguir separar, acho que desse mapa a gente consegue separar as responsabilidades e chegar num acordo de quem é o responsável eh de cada coisa e todo mundo se sentir confortável. Não ia incluir data bricks, Kyla, mas talvez com esse mapa a gente testar o que que Databaks resolveria pra gente de uma numa função que a gente não tivesse que desenvolver. Porque hoje hoje é um gap creditas, né? Ter que desenvolver uma solução, a gente não tem pessoas.

**Aurelio Saraiva:** Eh, eu queria ver só, na verdade, os próximos passos aqui, né? já passou o tempo, né? E e eu acho que eu eh eu concordo muito nessa linha aí, talvez da gente rever a arquitetura que a gente sobe esses modelos, sabe? Assim, para mim, tá, eh, sendo bem transparente com vocês, tá? Para mim é é inviável, tá? A gente subir uma aplicação para modelo, tá? Isso aí a gente vai tornar o ecossistema eh difícil da manutenção, upgrade de biblioteca, eh, é mais eh configuração de datg, é configuração iniciais, gente, é é bastante transtorno isso aí.

  
  

### **00:29:12**

  

**Aurelio Saraiva:** Tá? Então, eh, eu talvez eu queria que a gente pudesse sair daqui com algumas alguns tod listas tarefas, né? É, de repensar numa numa nova arquitetura, tá? Para subir esses modelos, né? De uma forma que não seja uma aplicação para modelo, né? Eu acho que a gente tem que olhar esse TB aí, né? E ver o que que a gente faz para viabilizar esse essa estrutura. não, tipo, não é possível que a gente tenha que subir uma aplicação por cada modelo que em si, né? Então, eh, queria que a gente presta aí com isso com essas tarefas aqui e a gente fazer um novo um novo papo daqui algum tempo pra gente rever, né, como é que tá essa proposta, né?

**Felipe Dias:** Sim. E sobre isso eu tinha até conversado com você, Aurélio, mas trazendo pro pessoal de testar ali a estratégia de monorappole para ver como que ficaria os namces e toda a parte de escalabilidade desses modelos. Então a gente teria alguma limitação de recurso dentro do do namespace. Mas antes a gente tinha eh muito mais repositório, né, porque era da aplicação do terraform, né, e a orientação de foundation era um repositório por aplicação, no caso, né?

  
  

### **00:30:30**

  

**Felipe Dias:** Então, por isso a gente chegou onde a gente tá. Mas todo esse problema que você fala assim, ah, de configuração, isso é resolvido no template, né? Só que aí a gente cai naquela parte que eu tinha comentado anteriormente, que a gente não pode definir as bibliotecas, porque as bibliotecas elas são definidas eh no momento que estão desenvolv desenvolvendo o modelo. Eh, então, por mais que eu tenha um template ali, a galera pode precisar de uma biblioteca ou de uma versão específica, entendeu? E às vezes pode até ser o caso dessa dependência específica, tá vulnerável, entendeu? E o pessoal acho que não tem visibilidade das vulnerabilidades. As vulnerabilidades aparecem agora ali no sem grap, né, no robozinho ali na parte de de staging. Eh, então acho que de próximos passos é testar o mono ali e ver se o pessoal tá tendo acesso a essas vulnerabilidades que estão sendo reportadas ali já estejagem em perview, porque era para terem acesso, entendeu? Porque quando for pra produção backlog não fica grande, entendeu? E eu acho que é isso que o pessoal tá sentindo, né? Não faz outras validações ali no ambiente de preview e de stagar na validação das ADR, tipo, não vai passar nenhuma mesmo, entendeu?

  
  

### **00:31:51**

  

**Felipe Dias:** E aí vai ser todo esse processo burocrático que o Caio comentou.

**Aurelio Saraiva:** Mas ó, ó, ô F, só comprom rapidinho, mas assim, o template já tá nascendo já com vulnerabilidade, tá? E assim, e essas vulnerabilidades elas estão visíveis no próprio GitHub, sabe?

**Felipe Dias:** Não,

**Aurelio Saraiva:** Eh, não tô nem falando de sem grap aqui na jogada, assim, tô falando de coisas básicas de dependência, né, que tá no próprio Git Hubber, né? Ou seja,

**Felipe Dias:** Tem.

**Aurelio Saraiva:** a gente não tá mantendo nem o template atualizado para nascer com eh o projeto atualizado, né? Então eh a gente tem esses problemas

**Felipe Dias:** Então, e é esse template, ele é revisado de tempos em tempos.

**Aurelio Saraiva:** aí.

**Felipe Dias:** Eh, o time já tinha zerado todas as vulnerabilidades de de todos os modelos de de datações do próprio template. E aí passa um ano assim, não tem o que fazer, tipo, vai surgir ali várias vulnerabilidades de novo, tá? Então isso que você tá vendo ali são de novas vulnerabilidades que a gente tem que priorizar e atualizar, tá? M.

**Alexandre Keller Albalustro:** Ô, ô, Aurélio, deixa eu fazer uma pergunta para você aqui, tá?

  
  

### **00:32:47**

  

**Alexandre Keller Albalustro:** Eh, quando você mencionou aqui que é inviável que que não seja uma app por modelo, hoje na nossa arquitetura nós subimos um neuron, que é a nossa aplicação, expondo o modelo ali, né, da específico que tá sendo implantado. É esse justamente esse cenário que você fala que é inviável, eu ter essa diversidade de aplicações com diversos modelos. na sua na sua concepção, seria interessante ter uma forma de eu expor esses modelos, mas como uma única aplicação, seria, é isso que você falou,

**Aurelio Saraiva:** Isso, isso mesmo,

**Alexandre Keller Albalustro:** tá?

**Aurelio Saraiva:** tá? É assim, o ponto é que a gente tem uma relação de um para um,

**Alexandre Keller Albalustro:** Beleza.

**Aurelio Saraiva:** sabe, um modelo, uma aplicação, né? E aí é isso a no tempo,

**Alexandre Keller Albalustro:** Uhum.

**Aurelio Saraiva:** né? Gera um débito técnico gigantesco aí de manutenção, né?

**Alexandre Keller Albalustro:** Perfeito, perfeito. Obrigado.

**Caio Quini:** É, você tinha erguido a mão, você já falou o É,

**Alexandre Keller Albalustro:** Eu Sim, sim, C.

**Caio Quini:** você tá com a mão erguido.

  
  

### **00:33:41**

  

**Alexandre Keller Albalustro:** Obrigado. Obrigado. Ah, não.

**Caio Quini:** Ah,

**Alexandre Keller Albalustro:** Obrigado.

**Caio Quini:** não, tranquilo. É, não, gente, eu acho que assim, primeiro para respeitar o tempo de vocês também, quero agradecer todo mundo por por est aqui e gastar a devida energia aqui. E e aí respondendo o que você perguntou, Aurélio, eu vou puxar essa tese aqui de eu vou nomear aqui, listar as o que a gente tem para fazer, as dependências, os times responsáveis e vou compartilhar com todo mundo aqui. E aí a gente, todo mundo alinhado que é aquilo, a gente pode pensar ou a gente puxa um papo para discutir o que deveria ser o TBI, ou a gente pode fazer assim que esse TBI, dando sugestões, tudo mais, possa criar esse canal e aí a gente retoma essa essa conversa de novo. Até porque assim, sendo muito sincero, essa discussão que você e o F estavam tendo agora, eu entendi por volta de 15%. Então eu acho que a gente precisa de muito mais ajuda do que vocês imaginam para evoluir nesse processo todo, sabe? Então é muito importante que a gente faça esse esse fórum aqui mais vezes, tá

**Alexandre Keller Albalustro:** Ô, ô, Caio, até Felipe, só rapidinho,

**Caio Quini:** bom?

**Alexandre Keller Albalustro:** só em, eh, ultrapassando aqui. Eh, eu vou puxar isso, tá, com você aqui, com Zanon, com o Aurélio, com Felipe, tá? Essa essa discussão da arquitetura, tá? Essa essa análise crítica atual, tá? e propor aqui algumas soluções.

**Caio Quini:** Combinado.

**Alexandre Keller Albalustro:** Vai,

**Caio Quini:** Obrigado pela pela ajuda aí.

**Alexandre Keller Albalustro:** vai lá.

**Caio Quini:** Fechou, gente. Muito obrigado pelo tempo aí e bom almoço para vocês.

**Alexandre Keller Albalustro:** Acho levantar.

**Caio Quini:** Valeu.

**Alexandre Keller Albalustro:** Desculpa, tá?

**Caio Quini:** Acho que ele tá tem 10 minutos.

**Renato Zannon:** Valeu,

**Caio Quini:** Valeu,

**Aurelio Saraiva:** Alô,

**Caio Quini:** gente.

**Aurelio Saraiva:** gente.

**Caio Quini:** Até mais. Co?

  
  

### **A transcrição foi encerrada após 00:37:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
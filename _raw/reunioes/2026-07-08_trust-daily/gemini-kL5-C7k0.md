# **ð Observações**  

 jul. 8, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MDhUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?usp=drive_web&tab=t.47ao1s310iss) 

  
  

### **Resumo**

Reunião de alinhamento técnico para padronização de documentação, observabilidade e estratégias futuras de desenvolvimento front-end.  
  
**Status de Documentação e PRs**  
Revisão da documentação focou na padronização visual. Conflitos em solicitações de envio aguardam resolução externa para evitar duplicidade de trabalho.  
  
**Desafios de Observabilidade**  
Identificada falta de registros detalhados nos componentes front-end. Decisão de manter registro interno de alinhamentos para evitar atritos com outros times.  
  
**Diretrizes de Desenvolvimento**  
Front-end demonstrou estabilidade operacional e sucesso na execução. Decisão de priorizar controle total da aplicação reduzindo dependência de Kits de Desenvolvimento de Software externos.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Criar thread Trust: Criar uma thread de comunicacao para o time Trust referente ao mapeamento de observabilidade.
  - \[Gustavo Akira Uekita\] Documentar Customer Journey Widget: Elaborar documentacao no Customer Journey Widget para estabelecer um padrao para os demais widgets.

  
  

### **Detalhes**

  - **Feriado e Cronograma de Trabalho**: Luiz Morais e Gustavo Akira Uekita confirmam que o dia seguinte será feriado em São Paulo e, conforme combinado anteriormente, não haverá expediente de trabalho ([00:00:35](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.3k3srnshl16b)).
  - **Revisão de Documentação e Dashboard**: Luiz Morais realizou a revisão da documentação criada por Thiago, propondo sugestões para padronizar elementos e recursos visuais. Luiz Morais também está acompanhando a nova esteira através do dashboard e logs, enquanto Gustavo Akira Uekita está finalizando a verificação do dashboard que está criando para a residência ([00:04:52](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.f9rfhub17hpz)).
  - **Status dos Pull Requests (PRs)**: Luiz Morais identificou que alguns PRs de Gabriel apresentam conflitos. Será aguardado que Samuel resolva esses conflitos antes de realizar uma nova revisão, visando evitar retrabalho ([00:07:45](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.t2tcutgxvxx3)).
  - **Observabilidade e Logs**: Gustavo Akira Uekita observa que os logs dos widgets não estão sendo enviados para produção ou staging, com os dados disponíveis provindo apenas do BFF (Backend for Frontend) ([00:07:45](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.t2tcutgxvxx3)). Gustavo Akira Uekita está em contato com Balcov para definir se deve haver um padrão de logs ou customizações por widget, visto que o front-end atualmente funciona como uma "caixa preta" sem logs específicos ([00:09:00](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.5p4vw2wmeb0m)).
  - **Alinhamento com Time de Core e Observabilidade**: Gustavo Akira Uekita tenta conversar com o time de Core para entender os padrões de observabilidade, uma vez que a documentação atual cobre o Data Dog Run, mas não o Data Dog Logs, gerando confusão sobre a aplicação ([00:11:32](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.peqj2zamrom6)). Gustavo Akira Uekita planeja registrar o padrão no Customer Journey Widget para servir de referência futura ([00:12:25](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.k00fgo9zins5)).
  - **Estratégia de Cobrança e Registro de Discussões**: Luiz Morais e Gustavo Akira Uekita concordam em manter uma postura prudente para evitar atrito, dado que a observabilidade não é uma prioridade imediata para outros times ([00:12:25](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.k00fgo9zins5)). Eles decidem registrar alinhamentos internamente, mas evitar discussões públicas que possam parecer falta de iniciativa ou passividade ([00:13:34](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.2tnlkjl1saug)) ([00:15:44](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.50697419fzmw)). A recomendação é não documentar formalmente alinhamentos que resultem em indefinição ou confusão, focando apenas no acompanhamento ([00:17:01](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.aepdgy8f2rql)).
  - **Desempenho do Front-end e Desenvolvimento**: Gustavo Akira Uekita destaca que o front-end atual foi implementado com sucesso, sem erros desde a criação até a execução da política. Luiz Morais e Gustavo Akira Uekita concordam que, para desenvolvimentos futuros, será priorizado ter controle total da aplicação, evitando dependência excessiva de SDKs, o que torna os testes mais fluidos e menos dependentes de deploys constantes ([00:19:16](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.yklqr6xot67f)).
  - **Fluxo de Dados e Processamento**: Luiz Morais e Gustavo Akira Uekita discutem o fluxo de dados entre renda e residência, verificando se o lead está sendo processado corretamente ([00:21:44](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.k1zshvqigvv8)). Observam que o comportamento em staging pode variar conforme a isenção de etapas, e decidem manter as questões de logs e traces como melhorias futuras (backlog) ([00:23:05](https://docs.google.com/document/d/1Zc59IF4nEnHThXjn67WQbq8xmxmYd1X9k1SkL5-C7k0/edit?ouid=108913238464406425154#heading=h.x7dx8h48veet)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=K5xIj-lbg5PhFneMezs4DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 8, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:35**

  

**Gustavo Akira Uekita:** Fala Tiago tu desligar essa p\*\*\*\*. Que isso? Texter. Entende? Aí ele vai poder que anda para Pedro três อ

**Luiz Morais:** Sabe se amanhã é feriado,

**Gustavo Akira Uekita:** Sim, amanhã é feriado.

**Luiz Morais:** feriado aí de São Paulo.

**Gustavo Akira Uekita:** É. E aí o feriado, vocês vão tirar o dia de o dia de da emenda e é o trabalho que é o combinado da última.

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** Aí amanhã não tem trabalho não.

**Luiz Morais:** Alguém aqui se eu faço um passeiozinho aqui ao redor. O último s foi para Barra do Jacuip.

**Gustavo Akira Uekita:** Justo já.

**Luiz Morais:** Eh, Jacuip,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** eh, desses nomes porque eu acho que era de indígena, né? Na Bahia tem muita,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** tinha muito indígena de dois tempos, mas lá é o mar. Aí o encontro do rio.

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** E aí no meio dos dois, onde se encontram tem uma prainha quando o rio tá baixo.

  
  

### **00:04:52**

  

**Luiz Morais:** Aí o pessoal coloca barracas lá. Aí do lado tem uns coqueirais, tem uns resortes cheios de lanche ali, essas coisas. Jetsk Henrique Não,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** vai.

**Gustavo Akira Uekita:** É, o Thago também não vai conseguir participar.

**Luiz Morais:** É, tá só, né?

**Gustavo Akira Uekita:** Nice.

**Luiz Morais:** F. Então, puxar aqui a bord.

**Gustavo Akira Uekita:** Oh.

**Luiz Morais:** Ah, foi nesse sentido. Vamos a ligar. Eu tô nesse dashboard,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** a gente tava até trocando ideia sobre isso. Eh, eh, além disso, só fiz revisão da documentação que o Thiago criou. Coloquei lá umas sugestões para padronizar os elementos, os recursos visuais. Fora o Fora isso tá seguindo aquele padrão da outra de residência, então não tem muito o que alterar pelo que eu vi.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Eu v que tem mais contexto, de repente pode ver mais algum ponto lá toda essa parte. Aí fora isso, eu fiz só review mesmo e estou acompanhando o a nova esteira aqui por aquele dashboard, logs, etc.

**Gustavo Akira Uekita:** Mhm.

  
  

### **00:07:45**

  

**Luiz Morais:** Último ponto aqui, olha os PRs do Gabriel. Só que eu vi que alguns já estão com conflitos e até que você já revisou, mas eu vou aguardar o ver se o Samuel vai resolver esses conflitos, senão vai ter que fazer outro review de novo, ficar observando aí. Ora isso da minha parte não tem mais nada também. Eu tenho um pós deles hoje.

**Gustavo Akira Uekita:** Bom, eh, da minha parte, eu basicamente estou fazendo Eu estou fazendo a última verificação do dashboard, né, que eu tô criando lá para rend residência. Eh, os logs não estão indo para produção e nem PlayStation. Na verdade, nenhum dos logs de widgets praticamente existem. Do repositório atual de widgets existem basicamente. Então, não tem muitos locks. Na verdade, nenhum lock que eu tô analisando tá indo para Wid. Se você for

**Luiz Morais:** É, é bom ver de onde o pessoal tá puxando isso daqui,

**Gustavo Akira Uekita:** analisando,

**Luiz Morais:** que aqui tem alguns logs, ó, da ponta aqui.

**Gustavo Akira Uekita:** mas é só de BFF,

**Luiz Morais:** Aí a gente pode ver a consulta só de

**Gustavo Akira Uekita:** né? Se você for ver.

  
  

### **00:09:00**

  

**Luiz Morais:** BFF.

**Gustavo Akira Uekita:** Ela tá vendo ali, ó. orchestration orchestration orchestrator do do próprio front end não tem

**Luiz Morais:** É,

**Gustavo Akira Uekita:** logs.

**Luiz Morais:** boa.

**Gustavo Akira Uekita:** Você

**Luiz Morais:** Eu achei outra coisa aqui que talvez possa ser útil,

**Gustavo Akira Uekita:** vai

**Luiz Morais:** mas eh alinhada ao acordo que a gente fez depois dele. Depois,

**Gustavo Akira Uekita:** hum eh,

**Luiz Morais:** depois dele eu falo.

**Gustavo Akira Uekita:** mas não tem padrão por enquanto nenhum dos logs lá do lá de Customer Journer Regit. Eu tô conversando com o balcov para ver se faz sentido a gente colocar um padrão ou a gente fazer isso por widget para a cada widget ter alguma coisa customizada. Eh, em relação a isso, eu preciso esperar essa parte para terminar os dashboards no monitores. Não tem como fazer dashboard monitor sem log. Eh, porque o segment ele só manda pro mix panel e pro próprio segment, ele não vai pro datador. Eu fiz alguns reviews, tive al também tô respondendo algumas dúvidas do pessoal, tô verificando algumas coisas pro time de Decisiony,

**Luiz Morais:** อ

**Gustavo Akira Uekita:** Riskolutions, não lembro mais qual é o nome específico, mas eu tive que fazer uma análise para eles sobre o que que passa em Alexandria.

  
  

### **00:10:21**

  

**Gustavo Akira Uekita:** E é isso.

**Luiz Morais:** Eh, pois dele já é, deixa eu puxar aqui algo que eu tinha visto. Vou demorar eu passo a ver se já tá aqui filtrado pelo Não,

**Gustavo Akira Uekita:** Logo de backf.

**Luiz Morais:** não vai tá. Se não me engano, tinha visto algum log aqui de da URL do Não, aqui do backs é menor para sair assim. Eh, mas pelo que eu vi,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** vocês já tá mais na frente no dashboard do que eu. Você já tem até um dashboard já puxando da parte nova. Eh, mas, eh, como é que se diz? No caso, tá puxando de onde?

**Gustavo Akira Uekita:** Não tem.

**Luiz Morais:** Não é de logs, é de quê? Do do IPM.

**Gustavo Akira Uekita:** Eh, eu tô puxando do, eu tô puxando do IPM do BFF.

**Luiz Morais:** do BFF. Só tem BFF,

**Gustavo Akira Uekita:** É, só tem BFF. Então, tô puxando BFF direto. Eh,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a única questão, a gente não tem nada de front, é front endicamente uma caixa preta.

  
  

### **00:11:32**

  

**Gustavo Akira Uekita:** Graças a Deus, não tem o que errar lá também. lá para ter erro é muito difícil, pelo menos do da parte de renda e residência. Graças a Deus. Obrigado,

**Luiz Morais:** Você sabe, você tá tendo alguma discussão sobre isso?

**Gustavo Akira Uekita:** senhor.

**Luiz Morais:** Sobre ou não? sobre o que que vai ser feito do pronte

**Gustavo Akira Uekita:** Eu tô conversando,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** eu tô tentando conversar com o cor sobre isso para para ver se eles já têm alguma ideia pronta pra gente, pelo menos só executar, né? Vocês não têm tempo de executar, a gente executa, mas aí já tá alinhado. Eh, o problema, eh, eles têm uma coisa pronta para run, dat dog run,

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** né? Tem lá as padr uma um documento sobre data do Dog run, mas não exatamente para data do Dog Logs, né? São duas coisas bem diferentes, na verdade. E isso deveria estar eh discriminado, né? A gente não pode só inferir que é o mesmo padrão de do data do RAM pro Data Dog Logs, porque não faz tanto sentido.

  
  

### **00:12:25**

  

**Gustavo Akira Uekita:** Primeiro porque são duas ferramentas totalmente diferentes. Eh, só porque é da mesma empresa não quer dizer que seja o mesmo funcionamento. E também por causa que eu não vi ninguém usar da Dog Run dentro do próprios do próprio repositório. Sendo bem sincero, todo mundo tá usando segment, então eu tô meio confuso sobre o padrão que tá sendo usado para observarilidade no frontende.

**Luiz Morais:** Eh, tu que tá conversando, já tá conversando com ele depois que terminar essa conversa aqui, aí por gentileza, registro tá lá na Só o que já o que foi,

**Gustavo Akira Uekita:** Ah, não. Quando eu terminar eu já vou colocar uma trad lá para trust,

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** pra gente já ter isso tudo mapeado. E também eu vou fazer uma documentação própria lá no Customer Journey Widget.

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** quando a gente acabar para deixar como um padrão pro resto dos widgets também, porque vai ser conversado com o pessoal de orquestration, porque no final das contas, né, não dá para cobrar muito porque a gente viu como foi apertado a entrega, né? Então, observabilidade no final das contas é uma das da parte menos importante, a mais importante, né?

  
  

### **00:13:34**

  

**Gustavo Akira Uekita:** Eh, é o famoso das

**Luiz Morais:** Como o volume tá baixo agora, acho que eles não vão se preocupar muito com isso, mas vale sempre a gente registrar essas conversas no privado,

**Gustavo Akira Uekita:** manchem

**Luiz Morais:** eh, lá no grupo, eh, até porque tá mudando e pra gente acompanhar e depois tá claro que a gente não fez forma diferente, de repente até justificar algum retrabalho se a gente tiver, né? Agora não recomendo ficar procurando a discussão no grupo, porque como tá indefinido, eh,

**Gustavo Akira Uekita:** 300

**Luiz Morais:** quem não eh,

**Gustavo Akira Uekita:** opiniões.

**Luiz Morais:** tem esse ponto e também quem não tá acompanhando muito contexto, pode assim ter a sensação de que a gente não tá querendo ter o ownership, de correr atrás, né, e e e fazer uma leitura de que a a gente tá com postura passiva,

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** sendo que é a questão de prudência para evitar retrabalho e também a gente não pode pressionar muito porque

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** ele não é a prioridade dele. Então acho que vale aquela certeza mesmo da gente ficar acompanhando, mas também ter cuidado para não parecer que a gente tá passivo sem o homenship,

**Gustavo Akira Uekita:** Ah, sim. Mas sendo bem sincero,

  
  

### **00:14:35**

  

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a gente tem tanta coisa para fazer que eu eu falei assim: "Não, gente, eu vou mandar uma mensagem, tô fazendo aqui, ao mesmo tempo já vou deixar todos os vlogs prontos. Aí quando começar a funcionar já vamos ter todos os logs em

**Luiz Morais:** que eu tô pensando aqui, se não acho não avançar muito nessas nesses nessas fontes de

**Gustavo Akira Uekita:** produção.

**Luiz Morais:** verdade, só replicar aqui o dashboard, deixar o como legado, replicar o dashboard, as consultas de back e bat no nosso back end já vão continuar funcionando, né?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** trazer alguns widgets desses desse dashboard dele aqui, puxando a querer e mata essa técnica assim, deixa no backlog como improvement,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** para mim é deixa no backlog como improvement mesmo, não tem problema. Você vai ver lá se você colocar ali service customer jord web e custom widget, né? Não vai ter nada.

**Luiz Morais:** É que é melhor a gente acompanhando eles,

**Gustavo Akira Uekita:** E eu vou

**Luiz Morais:** acompanhando eles naturalmente quando eles aumentarem a volumetria,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** eles vão sentir a necessidade de ter mais dashboard de fronte. Talvez eles mesmos consigam.

  
  

### **00:15:44**

  

**Luiz Morais:** E aí acho que a gente tem que ficar acompanhando de olho pra gente seguir é melhor do que a postura de pressionar,

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** que pressionar vai gerar atrito com eles. Ao mesmo tempo, se a gente ficar tentando mostrar que a gente tá acompanhando, fazendo, provocando discussões em grupo, vai parecer que a gente tá só eh eh pendurando neles, né, sem o o assumir nosso

**Gustavo Akira Uekita:** Sim, eu acho que é bom, é melhor a gente deixar essas discussões mais espalhadas e durante um e diluídas, né, durante o tempo, porque assim, a gente consegue ter rastro,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** rastreabilidade, a gente consegue consegue também ter insumos, caso alguém pergunte porque não existe, porque aí a gente tem a gente tem um insumo que é,

**Luiz Morais:** Uh.

**Gustavo Akira Uekita:** ó, a gente fez essa conversa aqui, essa conversa aqui, temos esses prints e a gente vai dando corpo ao a nossa discussão, né? É por causa que quer não não a gente vai ter que se defender uma hora ou outra e isso é

**Luiz Morais:** Aí,

**Gustavo Akira Uekita:** normal.

**Luiz Morais:** então, então já já repetindo pela segunda vez, é registrar, né? Não discutir nos canais, mas sempre registrar os alinhamentos.

  
  

### **00:17:01**

  

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** exceto aqueles que ficam muito tipo assim,

**Gustavo Akira Uekita:** É.

**Luiz Morais:** ah, alinhamos que não tem alinhamento e que aquele negócio muito confuso não não é bom paraa nossa imagem,

**Gustavo Akira Uekita:** Ah, não. Se for alguma coisa muito aberta assim,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** você fala assim: "Alinhamos que vai ter log agora". Como? Quando, onde? Aí é discutível. Aí não precisa,

**Luiz Morais:** Alinhamos que não tem como alinhar,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** que ninguém sabe que vai saber o que vai acontecer. O negócio conversa de bêbado aí fica

**Gustavo Akira Uekita:** Ruim. Então, na verdade passa uma ideia de desleixo,

**Luiz Morais:** ruim.

**Gustavo Akira Uekita:** né? Eh, parece deslechado, né? Quando você registra algo nesse sentido, quando eh se fosse uma decisão, por exemplo, assim, ah, não, o time de orquestração falou que vai definir um padrão até dia X. Aí, beleza, mas a alinhamos que não conseguimos alinhar e tentaremos alinhar futuramente.

  
  

### **00:17:57**

  

**Gustavo Akira Uekita:** p\*\*\*\*, aí não precisa, né? Aí aí fica meio e aí fica meio intuido, né? Pelo aí dá para inferir só por não ter tido a evolução.

**Luiz Morais:** É aquele do link biometria via link mesmo já tinha tido duas discussões sobre isso e a terceira é que não dá para fechar agora.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Então eu pensando aqui, cara, a gente discutiu, mas não faz sentido registrar esse alinhamento, porque esse alinhamento é meio que volta um passo atrás daquilo que o pessoal até tinha falado, porque Mateus tinha falado: "Ah, é fácil, é só replicar o que tem em contrat e o Aurélio falou: "É verdade, aí a faz isso em um segundo". E aí agora Mateus fala: "Não, agora precisamos parar para pensar. ficar registrando isso. Eh, mas parece pode até acontecer a transferência para parecer que a gente tá estimulando essa indefinição. Então, eu até pensei, não, vamos só acompanhando aí.

**Gustavo Akira Uekita:** Uhum. Então, pessoal, acompanhando, vamos esperar como vai se tornar essas discussões. O importante é que tá funcionando certinho os nossos frontends, o que é impressionante.

  
  

### **00:19:16**

  

**Gustavo Akira Uekita:** Eh, eh, normalmente tem que normalmente dar um errinho, etc., mas dessa vez passou liso desde da desde a criação até a CAF.

**Luiz Morais:** Graças a Deus.

**Gustavo Akira Uekita:** A CAF retornou que não conhece o documento, mas aparentemente não tem nenhuma modificação. Foi aprovado, foi para execução da política. A política a gente tá com MOC, então é GR. Gre foi para backofice, então bonito.

**Luiz Morais:** Agora, uma coisa que tava observando, aproveitar isso, se você não tiver com tempo, aí você avisa. Mas acho que tá fazendo sentido a discussão. Eh, talvez depois a gente passar pro pra equipe mesmo, pra gente ter aquela questão de adotar nossos procedimentos. Eu notei que foi mais fluido a criação de um novo widget em que a gente tem o controle total de teste local, né?

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** não tem o bloqueio do fornecedor e é bem mais fluido porque você pode testar todas as telas de uma vez sem precisar ficar fazendo deploys para testar uma parte, depois avança, deploy para testar outra, deploy para testar outra. E aí eu acredito que a gente poderia tomar isso como já uma

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** tendência. Sempre que a gente puder fazer isso,

  
  

### **00:20:31**

  

**Gustavo Akira Uekita:** possível.

**Luiz Morais:** sempre que possível a gente tentar eh e o custo for equilibrado, a gente ter o controle total, né?

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** Não delegar muita coisa pro

**Gustavo Akira Uekita:** eu concordo.

**Luiz Morais:** SDK.

**Gustavo Akira Uekita:** Eu eu gostaria que os SDKs fossem mínimos. Por exemplo, se for para ter o SDK, que seja só a parte de ah última parte de captura ou sei lá, só para que quando tiver que tirar uma foto, quando for upload, a gente faz. Para mim, esses cenários são até que OK, porque aí a gente só teria que testar coisas mesmo do STK em cenários

**Luiz Morais:** A gente poderia até mocar também, né, quando vai fazer o setup do SDK.

**Gustavo Akira Uekita:** específicos.

**Luiz Morais:** Obviamente ser stage, mas o telas, a experiência nossa, os feedbacks todos, a gente poderia agora não sei, o custo vai ser muito alto, mas em novas coisas que a gente for fazendo, a gente pode já pensar e já fazer nessa nessa pegada.

**Gustavo Akira Uekita:** Sim. Agora eu para fazer nos antigos é altíssimos.

**Luiz Morais:** É, não compensou.

**Gustavo Akira Uekita:** Agora nos novos, a gente consegue pensar, a gente consegue analisar de acordo com provider, de acordo com as coisas que vierem, a gente consegue dar um jeito.

  
  

### **00:21:44**

  

**Gustavo Akira Uekita:** A, agora a gente só tem que verificar se o o lead, por exemplo, tá passando certinho, se ele tá indo para, sei lá, pro processo em data. Se ele for para processing dat, eu acho que já não é problema mais oxo.

**Luiz Morais:** Acho que não.

**Gustavo Akira Uekita:** Graças a Deus.

**Luiz Morais:** Processo em data. E uma coisa, ver se sabe aqui, vai pro processo em data de data quando passa em renda,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** aí ele já tá liberado para subir residência ou só depois do da da análise é que ele vai para residência.

**Gustavo Akira Uekita:** Eh, e ó,

**Luiz Morais:** Test stage,

**Gustavo Akira Uekita:** o que deveria o que deveria acontecer,

**Luiz Morais:** eu tava indo direto do teste stage, eu passava nos

**Gustavo Akira Uekita:** qual é o fluxo correto,

**Luiz Morais:** dois.

**Gustavo Akira Uekita:** tá? Eu não sei se tá acontecendo produção, mas o fluxo correto e que foi conversado e foi acordado é não ter impedimentos até que o cliente não tenha nenhuma atividade de frontend. Ou seja, se tiver coleta de residência, coleta de renda, dados adicionais ou qualquer outra step de coleta, o processo em data não deveria ter vindo. Pelo menos era o que tinha sido

  
  

### **00:23:05**

  

**Luiz Morais:** É porque eu só tô vendo aqui, ó, só renda,

**Gustavo Akira Uekita:** acordado.

**Luiz Morais:** só renda, renda, renda e processinho dele tá. Não tô vendo residência.

**Gustavo Akira Uekita:** Vai, pode ser que ele seja,

**Luiz Morais:** Stage tava assim, stage tava tava indo direto,

**Gustavo Akira Uekita:** po,

**Luiz Morais:** mas aqui não não entendi porquê.

**Gustavo Akira Uekita:** pode ser que ele seja isento, tá? A gente não pode esquecer que ele pode ter sido exemplo de de residência, mas não de renda. Aí ele pode ter ter sido que ele meio que tipo,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** ah, não, o lead não precisa de residência, ele vai direto para processing

**Luiz Morais:** ó, tem umas pequenas coisas de,

**Gustavo Akira Uekita:** data.

**Luiz Morais:** OK, a gente pode usar como front, como por exemplo aqui, RLU informações aqui.

**Gustavo Akira Uekita:** Ah, sim. É, a gente vindo do Cons Job Web,

**Luiz Morais:** Isso. Eu até filtrei pelo service.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** E por exemplo aqui a gente viu que ele passou na URL de gestão de documento. Cadê? Aqui,

**Gustavo Akira Uekita:** De injeção de document document injection,

  
  

### **00:24:04**

  

**Luiz Morais:** ó.

**Gustavo Akira Uekita:** né? que é o gestion também passou por pela

**Luiz Morais:** Deixa eu ver.

**Gustavo Akira Uekita:** URL.

**Luiz Morais:** Tem de WID. Que que é aqui também?

**Gustavo Akira Uekita:** Eu vi, eu vou ser bem sincero, tem quase nada verdadeira.

**Luiz Morais:** Get get nada não. is

**Gustavo Akira Uekita:** Esse daí é de BFF. Você vai ver que tem até

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** três.

**Luiz Morais:** Vai no BF. Essa rota aqui na de fronte não. Cadê?

**Gustavo Akira Uekita:** Não, esse é de BFF.

**Luiz Morais:** default catbank detail aqui é de fronte amor aqui ó Tenho a lape.

**Gustavo Akira Uekita:** Ah, não, mas esse é o Trace. Traces, traces,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** eles existem, mas não quer dizer que eles sejam bons pra gente utilizar como como fluxo. Trace é muito difícil.

**Luiz Morais:** A consulta aqui ainda fica pesadona.

**Gustavo Akira Uekita:** É, é, três são muito primeiras não tem, eles não pegam todos, são muito voláteis, tem problemas de de consistência às vezes.

**Luiz Morais:** É melhor gente copiar algumas coisinhas daqui. Pronto,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** deixa

**Gustavo Akira Uekita:** Para mim a gente pode,

**Luiz Morais:** improvement

**Gustavo Akira Uekita:** a gente só pega o a gente só pega as nossos steps se foi completado o paint e já era.

**Luiz Morais:** aí. Deixa como te improvement. Pronto, né?

**Gustavo Akira Uekita:** Beleza, Luiz.

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** Valeu aquira.

**Gustavo Akira Uekita:** até mais, cara.

**Luiz Morais:** Até mais. Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:26:20**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
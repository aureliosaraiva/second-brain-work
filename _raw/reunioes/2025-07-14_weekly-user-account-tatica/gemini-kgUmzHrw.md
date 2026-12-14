# ð Anotações  

 14 de jul. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [~~Guilherme Zangali~~](mailto:guilherme.zangali@creditas.com.br) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA3MTRUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.tgnza1jvih3w) 

  

### Resumo

Daniely Luz Santos, Rudolfo Borges Oliveira e Henrique Luiz Sousa discutiram o clima e as condições meteorológicas em suas regiões, enquanto Aurelio Saraiva, Daniely Luz Santos e Henrique Luiz Sousa compartilharam experiências com viroses. Pedro Correia esclareceu que os dados são salvos diretamente na Person V2, e Aurelio Saraiva e Pedro Correia debateram a autenticação em jornadas de usuário, com Daniely Luz Santos questionando a marcação de dados como "trusted". Rudolfo Borges Oliveira, Daniely Luz Santos, Aurelio Saraiva e Henrique Luiz Sousa abordaram a coexistência de Person V1 e V2, e Pedro Correia e Aurelio Saraiva discutiram a migração de dados e os desafios da migração para Person V2, com Pedro Correia e Henrique Luiz Sousa levantando a questão da orquestração vs. sincronização. Aurelio Saraiva e Pedro Correia falaram sobre requisitos de validação e consistência dos dados, e Pedro Correia pediu a Rudolfo Borges Oliveira para investigar os dados e serviços de *collection*.

### Detalhes

  - **Clima e Condições Meteorológicas** Daniely Luz Santos, Rudolfo Borges Oliveira e Henrique Luiz Sousa conversaram sobre as baixas temperaturas em suas respectivas regiões, com Daniely e Henrique expressando o desejo por casas com calefação ([00:00:00](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.g407ji7doohu)). Rudolfo mencionou que em Salvador, 21°C já é considerado muito raro, enquanto Henrique notou que em Maceió, 19°C ou 20°C já leva as pessoas a usarem agasalhos ([00:04:50](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.k1ysvwm7cez6)).
  - **Saúde e Viroses** Aurelio Saraiva compartilhou que sua família pegou uma virose, que afetou a garganta dele, e Daniely e Henrique Luiz Sousa comentaram sobre a frequência de viroses em crianças que frequentam a creche e como isso afeta a saúde de toda a família ([00:05:42](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.d7r56e2tqiv1)). Henrique acrescentou que, embora seja difícil, isso melhora a imunidade ao longo do tempo ([00:08:04](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.k952ar45xc0n)).
  - **Dúvidas sobre o Fluxo de Dados Person V1 e V2** Daniely Luz Santos questionou o fluxo de salvamento de dados, perguntando se primeiro se salva na Person V1 e depois na Person V2 após a autenticação ([00:08:04](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.k952ar45xc0n)). Pedro Correia esclareceu que, atualmente, os dados são salvos diretamente na Person V2, e que a menção de V1 no material era uma abstração para simplificar o entendimento do fluxo ([00:09:22](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.lwne1zoj0kpw)).
  - **Autenticação em Jornadas de Usuário** Aurelio Saraiva e Pedro Correia discutiram que, mesmo em fluxos como "auto" e "home", a autenticação já ocorre "por baixo dos panos", onde uma conta é criada dinamicamente. No entanto, Aurelio ressaltou que a falta de validação de e-mail no início do processo pode impedir o usuário de prosseguir caso insira um e-mail inválido e tente retomar o cadastro ([00:11:23](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.slz97k3aa15t)).
  - **Marcação de Dados como "Trusted"** Daniely Luz Santos perguntou sobre a marcação de dados como "trusted" e Pedro Correia explicou que essa marcação ainda não é feita, mas está ligada ao fluxo de biometria, que exige um custo adicional e uma biometria do tipo "docerasa" (reconhecimento facial) ([00:12:26](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.btkee5u06kqm)). Eles também mencionaram que a propagação desse status ainda não existe e que a marcação "checked" é um objetivo futuro ([00:13:34](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.a4ybp9e2evmp)).
  - **Discussão sobre Monográfico e Termos Técnicos** Daniely Luz Santos propôs iniciar um rascunho de um monográfico para discutir os pontos em aberto, e Pedro Correia sugeriu incluí-la desde o início, pois ela está bastante engajada ([00:13:34](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.a4ybp9e2evmp)). Aurelio Saraiva expressou preocupação com o termo "prospect documento", indicando que ele diverge do significado de mercado e que seria melhor usar termos internos já existentes ([00:14:51](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.gjcw8qs2502l)).
  - **Coexistência de Person V1 e V2** Rudolfo Borges Oliveira perguntou sobre a coexistência de Person V1 e V2, e Daniely Luz Santos e Aurelio Saraiva confirmaram que as duas versões continuarão a coexistir, sendo a V1 uma base de rascunho ("draft") e a V2 uma base "quente" ([00:17:38](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.avpqljoevcxc)). Henrique Luiz Sousa sugeriu a alteração dos nomes para evitar a impressão de que a V1 morrerá, o que também poderia restabelecer a confiança no uso dos dados em Person ([00:18:53](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.fkcovoabiabx)).
  - **Migração de Dados e Cohorte de Clientes** Pedro Correia sugeriu que a migração para a V2 pode focar em um cohorte de clientes, como aqueles ativos a partir de 2020 ou 2022, para evitar a migração de dados antigos que já apresentam problemas ([00:19:56](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.akjagzan0kpn)). Aurelio Saraiva apresentou o guia de migração, enfatizando que migrar para Person V2 diretamente é muito complexo e que é necessário centralizar os dados PII em um ponto único antes ([00:20:59](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.7rdyz3x2u8rg)).
  - **Desafios e Soluções na Migração para Person V2** Aurelio Saraiva explicou os desafios da migração direta para Person V2, como a quebra de contratos de dados, a ausência de validações de segurança em V1, e a necessidade de propagar corretamente os tokens de autenticação ([00:28:53](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.ojieqp6ah7i1)) ([00:35:06](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.36c6qdhbbly5)). Ele propôs uma abordagem em etapas, começando pela sincronização de todos os dados locais para Person V1, seguida pela transição para escrita síncrona e, por fim, o consumo direto da Person V1, antes de migrar para Person V2 ([00:29:59](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.risomqjp3294)).
  - **Orquestração vs. Sincronização na Migração** Pedro Correia e Henrique Luiz Sousa levantaram a questão da complexidade da migração, sugerindo que uma "orquestração" por etapas seria mais viável do que uma "sincronização" total, onde tudo deveria ser migrado de uma vez ([00:39:52](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.y0ct02miq5u7)). Aurelio Saraiva concordou que o processo pode ser orquestrado e que o principal ganho é a transição de um processo assíncrono para síncrono ([00:41:54](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.chn5c69rkomg)).
  - **Requisitos de Validação e Consistência dos Dados** Aurelio Saraiva explicou que, na escrita síncrona, se a API de Person retornar um erro, deve ocorrer um *rollback* na operação do banco de dados local para garantir consistência forte ([00:42:50](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.rkr5698p31he)). Pedro Correia sugeriu que as validações de *frontend* deveriam ser obrigatórias para diminuir o impacto nas futuras migrações, com o que Aurelio Saraiva concordou ([00:48:12](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.pkzzgvao5ei0)).
  - **Inconsistências e Migração de Dados** Pedro Correia questionou sobre a coerência de políticas de validação entre V1 e V2, e Aurelio Saraiva esclareceu que V1 aceita qualquer dado, enquanto V2 possui validações mais rigorosas ([00:49:09](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.hc11r07leyvf)). Aurelio também explicou que a migração de dados para a Person V2 ocorrerá internamente dentro da Person, assumindo que os dados já estejam sincronizados na V1 e que a V1 seja a fonte da verdade ([00:52:19](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.ubf63h9v17p6)).
  - **Próximos Passos e Sugestões** Pedro Correia pediu a Rudolfo Borges Oliveira para investigar os dados e serviços de *collection* para planejar melhor as próximas migrações, e agendar uma reunião com Reginaldo para iniciar essa *spike* ([00:44:57](https://docs.google.com/document/d/13uFcCc08T-oA0S06ssE4nzpWOtSNLlzLXMPkgUmzHrw/edit?ouid=108913238464406425154#heading=h.hrhbwpeay5vs)). Pedro também mencionou que a biblioteca de validações, apesar de não estar sendo utilizada na *acquisition*, é fortemente recomendada para ser adotada para evitar problemas futuros .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=17eDuEk5p9YUAoqpxKqCDxIYOAIIigIgABgFCA)

# ð Transcrição  

 14 de jul. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** B dia.  
**Rudolfo Borges Oliveira:** Bom dia, Dani. Tudo bom?  
**Daniely Luz Santos:** E você  
**Rudolfo Borges Oliveira:** Tudo bem, graças a Deus.  
**Daniely Luz Santos:** frio que não passa.  
**Rudolfo Borges Oliveira:** É, né? Ah, eu tô, eu moro em Salvador, né? E hojeceu  
**Daniely Luz Santos:** Ah,  
**Rudolfo Borges Oliveira:** 21º aqui, tipo, é raro, raro.  
**Daniely Luz Santos:** é, é. Eu moro na serra, então eu tô com uma, duas, três bluses.  
**Rudolfo Borges Oliveira:** Te entendo. Morei dois anos em Curitiba e meu Deus do céu, sofria.  
**Daniely Luz Santos:** É exatamente essa mesma vibe daqui, eu acho.  
**Rudolfo Borges Oliveira:** Eu  
**Daniely Luz Santos:** Mas tá bom.  
**Rudolfo Borges Oliveira:** eu passei um tempo no Canadá, passei seis vezes no Canadá e acho que eu senti mais frio em Curitiba do que no Canadá. Incrível, porque lá era tudo muito preparado pro frio. Eu lembro que eu eu fiz o intercâmbio, aí eu saí da escola, ia até o shopping no centro de Toronto, por baixo, por baixo mesmo, ali subterrânea saía, você saía ali para em cima para ver neve, para poder passear, conhecer, mas dava para andar o centro da cidade toda por baixo.  
   
 

### 00:03:45

   
**Rudolfo Borges Oliveira:** em Curitiba. Meu Deus do céu, nunca passei tanto frio na minha vida como passei em Curitiba.  
**Daniely Luz Santos:** Mas esses dias eu tava conversando aqui em casa sobre isso, porque Tipo, os bares das regiões frias não são preparados pro frio e aí, tipo, é, a gente tava até falando, é, basicamente eles assumem o fracasso, né, porque  
**Rudolfo Borges Oliveira:** Sim.  
**Daniely Luz Santos:** não vai funcionar e aí vai tá vai tá frio, as pessoas vão deixar de ir pros lugares porque tá muito frio,  
**Rudolfo Borges Oliveira:** Sì, sì.  
**Daniely Luz Santos:** porque não é confortável e tipo é meio bizarro assim. Eu eu eu Mas eu gosto assim, eu queria que minha casa fosse preparada igual do Canadá. Meu meu sonho de princesa. Oi, Henrique. O Henrique também  
**Henrique Luiz Sousa:** DN  
**Daniely Luz Santos:** tá no mesma  
**Henrique Luiz Sousa:** Rodolfo,  
**Daniely Luz Santos:** mesma vibe que eu. A gente quer a casa com calefação. Se tá quente, a gente tá com a casa fresquinha. Se tá freia, a gente tá com a casa quentinha, né?  
**Henrique Luiz Sousa:** com certeza.  
**Rudolfo Borges Oliveira:** Frio só por opção, né? Quando você quiser sentir frio, você sente, né?  
   
 

### 00:04:50

   
**Daniely Luz Santos:** Aí você vai  
**Henrique Luiz Sousa:** Pois  
**Daniely Luz Santos:** lá  
**Henrique Luiz Sousa:** é,  
**Daniely Luz Santos:** fora, sente  
**Rudolfo Borges Oliveira:** Exato,  
**Daniely Luz Santos:** o frio de  
**Rudolfo Borges Oliveira:** exata,  
**Daniely Luz Santos:** boa.  
**Rudolfo Borges Oliveira:** exatamente.  
**Henrique Luiz Sousa:** exato.  
**Daniely Luz Santos:** Essa é essa é a vibe, né, gente?  
**Henrique Luiz Sousa:** Eh,  
**Daniely Luz Santos:** Ah, não dá não.  
**Henrique Luiz Sousa:** você tá onde mesmo, Rodolfo?  
**Rudolfo Borges Oliveira:** Eu moro em Salvador, cara.  
**Henrique Luiz Sousa:** Ah, então Rodolfo não sente frio nunca.  
**Rudolfo Borges Oliveira:** Tava com tava falando pr pra Daniel já amaneceu 21 aqui em Salvador. E, tipo assim, é muito raro, cara.  
**Henrique Luiz Sousa:** Aham.  
**Rudolfo Borges Oliveira:** Muito  
**Henrique Luiz Sousa:** Eu  
**Rudolfo Borges Oliveira:** raro mesmo quando dá 19, que tipo assim é uma um evento aí todo mundo sai de casa cheio de de roupa, não sei o que assim, meu  
**Henrique Luiz Sousa:** observei isso lá em Maceió também, eh, tava acho que 19, 20º mais ou menos e o pessoal na rua de blusa, assim, as crianças indo pra escola com agasalho e  
**Rudolfo Borges Oliveira:** Sim.  
**Henrique Luiz Sousa:** nós de quase de regata lá, os meus  
**Rudolfo Borges Oliveira:** Exato.  
   
 

### 00:05:42

   
**Henrique Luiz Sousa:** filhos tem com a camiseta normal, indo pra escola e a criançada toda de blusa. 20º.  
**Rudolfo Borges Oliveira:** Sentindo estranho, né, cara?  
**Daniely Luz Santos:** É o evento, né?  
**Henrique Luiz Sousa:** É,  
**Rudolfo Borges Oliveira:** É um evento.  
**Henrique Luiz Sousa:** pois é.  
**Rudolfo Borges Oliveira:** É um evento, um evento anual.  
**Henrique Luiz Sousa:** Bom dia, Pedro.  
**Pedro Correia:** E aí tudo bem?  
**Henrique Luiz Sousa:** Bom, você  
**Rudolfo Borges Oliveira:** Opa, bom dia, Pedro.  
**Daniely Luz Santos:** Arello.  
**Henrique Luiz Sousa:** orelho. Ah.  
**Aurelio Saraiva:** Gente, eu tô com a garganta meia destruída, então se eu perder a voz do caminho, alguém entender alguma coisa, você já sabe.  
**Daniely Luz Santos:** Bom dia. Melhoras aí para você.  
**Aurelio Saraiva:** Valeu. É, pegou todo mundo pegou virosa aqui em casa. A virosa que ataca uma garganta.  
**Daniely Luz Santos:** Nossa, Deus, eu fico rindo porque se seu filho já tá indo pra creche, alguma coisa assim, porque começa a conviver com outros. Ainda não.  
**Aurelio Saraiva:** Não, a gente a gente viajou final de semana e aí eu acho que acho que a Sofia deve ter pego uma virose no quando tava voltando, né?  
   
 

### 00:07:01

   
**Aurelio Saraiva:** Ela ficou doente primeiro, depois eu fiquei e depois da cabelo ficou. Ela  
**Daniely Luz Santos:** Vão que vocês vão adquirir todos os  
**Aurelio Saraiva:** ela  
**Daniely Luz Santos:** copos  
**Aurelio Saraiva:** tá bem  
**Daniely Luz Santos:** de  
**Aurelio Saraiva:** já.  
**Daniely Luz Santos:** ossos.  
**Aurelio Saraiva:** É o ponto é a Sofia, a Sofia tá tá bem ali cheio de energia, né? E a gente tá aqui cambalhado e não consegue dar atenção para ela. Ah.  
**Daniely Luz Santos:** Ótimo. Muito bom. É, é. Eu eh a Mirela que eu fico rindo assim quando os filhos dela começaram a ir pra escola toda semana eles pegavam uma gripe no dois dias depois ela tava também. E aí ficava desse jeito. Ela morria com a gripe e as crianças era dois dias já estavam ótimos. Nada aconteceu.  
**Henrique Luiz Sousa:** Eu  
**Aurelio Saraiva:** Eh, ela vai começar em setembro. Então, setembro a gente deve começar a receber uma enchurrada de de vírus e bactérias.  
**Daniely Luz Santos:** Сто.  
**Henrique Luiz Sousa:** sofri bastante com isso. E as crianças iam paraa escola no, especialmente nos primeiros anos, né?  
   
 

### 00:08:04

   
**Henrique Luiz Sousa:** Ah, era toda semana a gente tava doente, havia. E a minha e quando a minha pequena começou foi pior, né? Porque a minha pequena ia passava pro meu filho, a meu filho pegava. Aí meu filho ficava ruim, passava pra gente também. Aí às vezes meu filho ia, pegava e ficava compartilhando ali cepas de de vírus. Mas melhorou melhorou a imunidade da gente.  
**Daniely Luz Santos:** Hoje você é mais forte, né?  
**Henrique Luiz Sousa:** Eh, só que não, né?  
**Daniely Luz Santos:** Ah, aí vai pro imperson, descobre que não, né? Tem outra imunidade ali. Pega a cepa do Imperson. Gente, eu tô com uma dúvida aqui até pelo Pedro tá voltando, mas acho que o Aurélio consegue me ajudar aqui nessa dúvida que é a T chegou também. Perfeito. Eh, tava lendo, relendo o material da de benefícios ali para também ler os comentários da ENA e tudo mais. Eu fiquei com uma dúvida. Eh, hoje quando a gente só salva na na jornada da do usuário, acho que pela IF, eu acredito, a gente só salva primeiro a gente salva o cadastro da pessoa olhando na visão do novo consignado.  
   
 

### 00:09:22

   
**Daniely Luz Santos:** Primeiro a gente salva cadastro a pessoa na person V1 e aí quando ela autentica, a gente salva esse dado na person V2, correto?  
**Pedro Correia:** Só salvo na pressão V2.  
**Daniely Luz Santos:** É que ali no material tem, tipo, a gente o momento que a gente salva na V1.  
**Pedro Correia:** Ah, eu coloquei, eu dei uma abstraída ali, tá? Eu dei uma  
**Daniely Luz Santos:** Ah,  
**Pedro Correia:** simplificada  
**Daniely Luz Santos:** tá.  
**Pedro Correia:** nesse, nessa visão para ficar mais simples a entendimento.  
**Daniely Luz Santos:** Ah,  
**Pedro Correia:** Desculpa.  
**Daniely Luz Santos:** tá. Não, não, não. Só porque aí é, mas é, mas é um bom um bom ponto você ter abstraído porque daí traz para mim uma uma questão. É, hoje a pessoa, primeira coisa, ela salva na exibition, né? Aí depois a pessoa  
**Pedro Correia:** E  
**Daniely Luz Santos:** salva.  
**Pedro Correia:** benefícios não, tá? Em benefícios tem só uma parte que salta emision ali, mas é muito rápida. Tipo, eu eu nem colocaria isso daí dentro do fluxo de benefício,  
**Daniely Luz Santos:** Ah,  
**Pedro Correia:** tá  
**Daniely Luz Santos:** não,  
**Pedro Correia:** bom?  
**Daniely Luz Santos:** não, não, mas eu tô distraindo até o fluxo de benefício.  
   
 

### 00:10:16

   
**Daniely Luz Santos:** Vamos pegar auto home, ela salva naquisition e aí conforme ela completa o cadastro, ela vem paraa porção V1.  
**Pedro Correia:** Isso.  
**Daniely Luz Santos:** Eh, se se eles não alterarem a jornada de cadastro, trazendo autenticação para dentro da jornada, a gente vai manter ele salvando na porção V1 até que a pessoa se autentique. Acho que é essa é a minha dúvida principal. A gente sempre vai manter e e tipo, a gente só salva na persona se autenticar, porque aquela abstração sua funcionou muito para mim conseguir entender isso, assim.  
**Pedro Correia:** É isso.  
**Daniely Luz Santos:** É, tipo, é essa a ideia que a gente quer passar, né? Tipo, a pessoa, até porque hoje tem jornadas onde a pessoa  
**Pedro Correia:** Да.  
**Daniely Luz Santos:** obrigatoriamente autentica lá como na novo consignado, mas eles podem, sei lá, querer fazer alguma alteração lá na jornada para testar alguma coisa e aí a gente mandaria eles salvarem, tipo, sem autenticação, eles teriam que salvar dentro da persona regra, se  
**Aurelio Saraiva:** É,  
**Daniely Luz Santos:** a pessoa  
**Aurelio Saraiva:** hoje  
**Pedro Correia:** Não. Autenticado.  
**Daniely Luz Santos:** não  
**Aurelio Saraiva:** ele  
**Daniely Luz Santos:** tá autenticada,  
**Pedro Correia:** Sim.  
**Aurelio Saraiva:** isso, só que hoje o benefício é 100% dentro da V2,  
   
 

### 00:11:23

   
**Daniely Luz Santos:** dá  
**Aurelio Saraiva:** né?  
**Daniely Luz Santos:** da por  
**Aurelio Saraiva:** Então não tem não teve muito  
**Daniely Luz Santos:** ele ele é ele tá sempre Mas ele ele não tem uma jornada que ele não autentique antes de salvar na person V2, né?  
**Aurelio Saraiva:** não, não tem jornada na autenticada. Eh,  
**Daniely Luz Santos:** Perfeito.  
**Aurelio Saraiva:** teoricamente, teoricamente tá, auto e home também não tem, tá? Eles estão autenticados também. O ponto é que é feita uma autenticação eh por baixo dos panos ali, né? Eh, que a pessoa coloca o nome, e-mail, é criada uma conta dinamicamente e por baixo já tem uma conta, né? Então, teoricamente já eh tá autenticado também. Se a  
**Daniely Luz Santos:** Mas  
**Aurelio Saraiva:** pessoa  
**Daniely Luz Santos:** a gente não  
**Aurelio Saraiva:** desiste  
**Daniely Luz Santos:** tá validado, né?  
**Aurelio Saraiva:** isso, se a pessoa desiste, desiste do formulário, ah, volta dois dias depois e ela usa os mesmos dados, né? Aí ela cai no fluxo onde ela ela tem que pedir o ATP. E aí ocorre que muitas vezes, né, eh, a pessoa colocou um e-mail inválido, né, porque não tem validação, né, e ela não consegue mais seguir também, né, por quê?  
   
 

### 00:12:26

   
**Aurelio Saraiva:** Porque ela colocou um e-mail lá, eh, fake, né, só para passar a primeira vez e a segunda vez ela já não consegue avançar porque já existe um um usuário para aquele se perf. Então, assim, o fluxo  
**Daniely Luz Santos:** M.  
**Aurelio Saraiva:** de alto e home já são autoenticado, tá? O ponto é essa falha aí no começo que é a validação do do ATP.  
**Pedro Correia:** É tanto que se você voltar depois Para você retomar tua teu dado, você precisa passar pelo teu e-mail.  
**Daniely Luz Santos:** Beleza.  
**Pedro Correia:** Tem tem um  
**Daniely Luz Santos:** Eh,  
**Pedro Correia:** fluxo depois que se chama dashboard ou área logada. É pouco conhecido assim, mas depois vale a pena explorar.  
**Daniely Luz Santos:** ah, beleza. A minha última dúvida aqui, eh, aí, Pedro, você colocou lá os dados como ganhando uma marcação de trusted. Isso também é uma abstração. Hoje a gente já faz algum tipo de marcação?  
**Pedro Correia:** Nós fazemos quase, nós ainda não marcamos como truster, mas eh o fluxo de biometria justamente é pra gente marcar isso, tá?  
**Daniely Luz Santos:** a gente conseguiria sem gerar um custo, né, nesse caso, tipo,  
**Pedro Correia:** Na  
**Daniely Luz Santos:** a  
   
 

### 00:13:34

   
**Pedro Correia:** verdade  
**Daniely Luz Santos:** gente  
**Pedro Correia:** tem  
**Daniely Luz Santos:** só  
**Pedro Correia:** que ter um custo, tá? Para gerar interesting, a gente precisa obrigatoriamente ter feito uma biometria. Ã, e aí não é a biometria do do celular, tá? É aquela biometria docerasa. São biometria, fluxos de biometrias distintos.  
**Aurelio Saraiva:** Reconhecimento facial, né? Reconhecimento facial,  
**Pedro Correia:** É,  
**Aurelio Saraiva:** né?  
**Pedro Correia:** então  
**Aurelio Saraiva:** Угу.  
**Pedro Correia:** ali tem um curso, sim. Eh, e daí tem uma atividade que é para propagar o dado como trust, tá? Então, ainda não existe esse esse essa propagação de dado. Tanto que o checked também lá, que eu até coloquei como checked, eu  
**Daniely Luz Santos:** eh  
**Pedro Correia:** não sabia a melhor forma, isso daí não existe mesmo. É, foi algo que a gente vinha vem discutindo há um tempo, só que tá ali como nosso gol, assim, sabe? uma uma marca que a gente precisa ter ainda. Ne.  
**Daniely Luz Santos:** não. Beleza. Aí, eh, eu pensei em começar, com base no documento que você fez, começar o rascunho do monográfico compartilhado com todo mundo e a gente discutindo, até porque eu acho que vai ajudar a gente a discutir coisas eh que tão em aberto ainda, a gente vai discutindo nesse monográfico, mas é só nosso, assim, por enquanto, sem compartilhar com a EN ou mais acima só pra  
   
 

### 00:14:51

   
**Pedro Correia:** Eu  
**Daniely Luz Santos:** gente poder discutir mesmo, usar esse monogr gráfico para discutir e a hora que a gente tiver consentimento, tudo consolidado, a gente fechar  
**Pedro Correia:** recomendo com a tá,  
**Daniely Luz Santos:** já no início.  
**Aurelio Saraiva:** Aum  
**Pedro Correia:** né? Uhum. Porque ela tá bem afim assim de de desse projeto assim, tá bem comprada.  
**Daniely Luz Santos:** Beleza, beleza. Да.  
**Aurelio Saraiva:** O o que eu levaria discussão ali, tá? É que assim, a gente trouxe um novo termo ali que é prospect documento, tá? Eh, eu acho que a gente precisa desorganizar melhor, tá? Porque assim, no mercado prospectad são tão tá divergente do que a gente tá considerando ali, tá? Na verdade, lead telefone não qualificado, né? E proper é um lead qualificado, tá? Ou seja, ele foi passou para uma qualificação. Então assim, eh, dependendo do forum que a gente levar o o esses termos ali assim do jeito que tá no documento, tá? A gente pode ser questionado porque tá totalmente divergente do mercado. Ou seja, então acho que vale a gente só reorganizar isso, tá?  
   
 

### 00:16:08

   
**Aurelio Saraiva:** É, teoricamente o nosso o nosso lead hoje que a gente considera o lead, né, que é um lead qualificado, ele é um prospect, né? Mercadoor.  
**Daniely Luz Santos:** o time de CRM tem algumas CRM em marketing, tem umas marcações de lead completo, lead incompleto. Não sei também se poderia ser utilizado.  
**Pedro Correia:** Não sei. Eu sei que nós temos em Acquisition, tá? emision, antes de enviar para persiste um midw chamado isso é mediator. Exato. Eh, é verdade. E daí ele serve para para validar essas coisas, tá? Então, quando o lead foi iniciado, eh, atualizado e completo, Так.  
**Aurelio Saraiva:** Eh, e aí o que eu acho assim, né? Eh, eu acho que não vale a pena. Talvez a gente seria o novo termo, talvez a pegar os termos que a gente já usa internamente para alguns pontos aí, tá? Então, eh, porque eu acho que a gente pode gerar mais confusão, principalmente se a gente for entrar alguém aí e falar gente mais prósp que vocês estão falando no mercado, né?  
**Rudolfo Borges Oliveira:** Ô pessoal, pergunta eh só para entender o fluxo. Ah, então enquanto o usuário lead, ele vai tá sempre ainda, ele vai estar sempre aí na na V1 da de perso.  
   
 

### 00:17:38

   
**Rudolfo Borges Oliveira:** Ele só passa para V2 depois que ele tem algum evento de de autenticação ATP.  
**Pedro Correia:** Uhum. Exatamente. Ч.  
**Rudolfo Borges Oliveira:** Então o cenário de V1 e V2 vai coexistir com mais frequência, né, do que a gente imaginava.  
**Aurelio Saraiva:** Sim, na camada de aqui assim.  
**Daniely Luz Santos:** É, eu acho até que isso tem que no nosso monográfico tem que tá claro isso pra gente, essa coexistência dessa declaração confortável de que V1 e V2 continua, até para resolver o problema que o Sérgio trouxe de ah fazer a migração da V1 para V2, tipo, não, a gente não vai migrar V1 para V2, a V1 vai continuar lá, a gente não vai fazer nenhum tipo de migração. dela. A única migração que a gente faria é aquela migração de pessoas com contrato, né? Os clientes ativos que o Pedro colocou ali no ativos inativos, acho que são ativos, né? Nesse caso,  
**Aurelio Saraiva:** ativos e inativos.  
**Daniely Luz Santos:** ativos inativos. a gente poderia ter os ativos inativos lá, meio que a gente faz um filtro e coexiste essas duas  
**Aurelio Saraiva:** É que assim, se a gente fosse eh mudar o nome de V1 para V2, né, a V2 seria uma base quente, né, tipo  
   
 

### 00:18:53

   
**Rudolfo Borges Oliveira:** Eu  
**Aurelio Saraiva:** uma versão hot da vida, né, e a V1, ela seria um draft, person, sabe?  
**Daniely Luz Santos:** Podia  
**Aurelio Saraiva:** Eh, eu  
**Daniely Luz Santos:** inclusive  
**Aurelio Saraiva:** tô salvando.  
**Daniely Luz Santos:** pensar pessoal de alterar o nome.  
**Aurelio Saraiva:** É, tá, no  
**Rudolfo Borges Oliveira:** concordo  
**Aurelio Saraiva:** final ela  
**Rudolfo Borges Oliveira:** também.  
**Aurelio Saraiva:** vai virar um grit,  
**Rudolfo Borges Oliveira:** Concordo.  
**Daniely Luz Santos:** Vamos aí botar o nome melhor, porque até talvez a gente colocar um nome, né, pras duas para não, porque  
**Henrique Luiz Sousa:** Eu  
**Daniely Luz Santos:** V2 V1 parece muito que ela vai morrer, né? C2 existe.  
**Pedro Correia:** Мо. Não,  
**Aurelio Saraiva:** eu queria  
**Pedro Correia:** PR.  
**Aurelio Saraiva:** que ela morresse, né? Mas é o nosso flu negócio não permite isso.  
**Henrique Luiz Sousa:** acho bom também porque até porque Persons V1 já é um nome que representa algo que não é confiável pros outros produtos. Então, se a gente tem duas nomenclaturas diferentes ali, a gente eh tem a possibilidade de restabelecer a a confiança também em utilizar as os dados dentro de Persel, né? Então, eu acho que faz sentido também.  
   
 

### 00:19:56

   
**Pedro Correia:** Eh, daí só um ponto, muito provavelmente a gente vai ter um corhorte ali com relação aos dados, os dados de clientes ativos e inativos, tá? Porque não sei se faz sentido a gente ter clientes a partir de, sei lá, antes de 2020, 20, 22, sendo migrados paraa V2 ou a a gente pode pensar em antes de Person V1, que acho que foi 2020 que foi criado um coisa assim  
**Daniely Luz Santos:** Perfeito.  
**Pedro Correia:** porque assim,  
**Aurelio Saraiva:** Mas eu  
**Pedro Correia:** eh,  
**Aurelio Saraiva:** acho  
**Pedro Correia:** é  
**Aurelio Saraiva:** que aqui  
**Pedro Correia:** porque  
**Aurelio Saraiva:** é  
**Pedro Correia:** senão desculpa Auro, mas só para concluir, porque senão a gente vai ter dados da lá, que são dados que realmente tem problemas até hoje.  
**Aurelio Saraiva:** mas  
**Pedro Correia:** Mas assim,  
**Aurelio Saraiva:** o os  
**Pedro Correia:** eu acho  
**Aurelio Saraiva:** dados  
**Pedro Correia:** que a gente  
**Aurelio Saraiva:** da  
**Pedro Correia:** pode discutir depois, tá?  
**Aurelio Saraiva:** Mas dados da Bicredão lá na na LOM também tão na estrutura de Finops,  
**Pedro Correia:** Uhum. Alguns  
**Aurelio Saraiva:** tá?  
**Pedro Correia:** sim, alguns não, tá? Alguns saí, foram foram  
**Aurelio Saraiva:** Ah,  
   
 

### 00:20:59

   
**Pedro Correia:** por  
**Aurelio Saraiva:** tá.  
**Pedro Correia:** fora do sistema. Esse é o problema, porque lá tinha lá tinha contratos estruturados e a gente não tinha na época contratos estruturados, que são contratos tanto CNPJ como contrato acima na época acima de 3 milhões e então foi por fora. Eh, Aurélio, vamos puxar a discussão lá de migração de person.  
**Aurelio Saraiva:** Pode ser. Eh, todo mundo já leu aquele documento do guia lá de migração que eu tava fazendo? Ele não tá pronto ainda, tá? Tem mais detalhezinho aí, tá? Mas eh a ideia era a gente tentar usar esse tempo aqui, né, para explorar, por exemplo, os passo a passo que eu tô propondo aqui, né, e tirando dúvidas com de cada etapa, né? Então, aproveitar esse tempo aí, né? Não sei se o Rodolfo deve ter dúvida, Henrique, Dani, Pedro, né? E a gente passando por eles e e eu vou explicando com mais detalhes, né, como é que funciona cada cada processo aqui da migração, né?  
**Pedro Correia:** Uma uma sugestão que eu tinha pensado é deixar um pouquinho mais visual também. Acho que isso da bem interessante posteriormente. Não precisa fazer isso  
   
 

### 00:22:34

   
**Aurelio Saraiva:** Uhum.  
**Pedro Correia:** agora. Yeah.  
**Aurelio Saraiva:** Não, não. Beleza. Eh, deixa compartilhar o documento se vocês quiserem trabal de novo. Deixar 5 minutinhos rapidinho para você, para todo mundo ler aí. volta aqui no tempo. Bora aí.  
**Pedro Correia:** Ora  
**Aurelio Saraiva:** Bom, beleza. Eh, acho que o p o ponto aqui, tá, da do guia de imigração, tá, que eu tentei exemplificar aqui na nos passo a passo é que assim, se se o produto tá, independente de qualquer produto acredita, tá? Se ele tentar migrar para per, tá, ele vai ficar um projeto muito grande e muito complexo, tá? Eh, a gente precisa passar por algumas steps aí, né, que é de como é que eu resolvo o problema de dados PII dentro da BU, né, e centralizo ele no ponto único, tá? Então, hoje a gente tem aí, tá, dentro da Creditas, eh, dados espalhados em vários bancos de dados, né? Eh, não só em person, né? Mas só olhar o core aí, tem várias tabelas com PII, né?  
   
 

### 00:27:32

   
**Aurelio Saraiva:** Home, eh, parte disso aí é sincronizado de forma via job, background, né? Ou seja, a cada x tempo, eh, roda um script, pega todos os dados e se prodoniza com person, né? Eh, fora que os outros dados que provavelmente não deve nem estar mapeado no no fluxo de job de sincronização, né? Ou seja, eu tô salvando dados que não estão nem depresso, tá? Eh, isso aí dá para afirmar com toda certeza que que existe, tá? E e tá com esse problema, tá? Isso em praticamente todas as estruturas, tá? Eh, e aí o ponto é para V2 tem um monte que camada de adicional de segurança, tá? A gente tem camada de sequeiro de context, né? Que é uma camada de autenticação ali que exige que o usuário, usuário que esteja logado seja um consultor ou um cliente, né? Então, eh, se eu for olhar hoje nas estruturas de auto, por exemplo, né? Eh, o outro estrutura, o quando vai escrever em person, né, o a gente nem propaga o token do consultor lá do MDO pro Core e para person.  
   
 

### 00:28:53

   
**Aurelio Saraiva:** A gente não tem essa propagação, né? Personou o a informação, né? Isso não é peça um V1. Eh, já no caso já peço V2, eu acaba obrigando esse header aí, né, de autenticação sendo propagado corretamente, né, o que também aumenta a complexidade de edição, né? Eh, junto com isso aí eu tenho quebra de contrato, tá? eh quebra de contrato, que é eh eu tenho dados, né, que são validados, como, por exemplo, uma estrutura mínima de nome dada de contato, endereço, que eu tenho validação de eh de caracteres e tudo mais, né? Então, eh só que eu já vou ter quebra de contrato também, tá? E aí gera um outro problema. Ah, não, eh, o produtor, ele pode chegar e falar pra gente o seguinte, tá? qualquer produto. Aí ele vai chegar e falar, a primeira coisa que ele vai querer falar pra gente é: "Ah, eu posso migrar só etapa de crédito para V2, tá? Eh, não, você não pode migrar só etapa de crédito para V2, né? Por quê?  
   
 

### 00:29:59

   
**Aurelio Saraiva:** Porque eu vou estar trabalhando inteiro comercial, por exemplo, na etapa, na V1, né? Tudo que ele tá ali na na V1, ele não vai estar disponível na V2. Ou seja, quando chegar lá na etapa de crédito que tá usando a V2, né? Ele não vai estar usando os dados que estão lá na V1, né? Então assim, eh, isso aumenta muito a complexidade de de manutenção na esteira, né? Agora eu uso V1, agora eu uso V2, né? Eh, durante o fluxo, tá? E aí eu, nesse fluxo aí eu tenho perda de informação, né? Muito por quê? Porque a edição e do dos dados, né, eles não vão ocorrer na nas duas pessoas ao mesmo tempo, até porque eles precisariam estar validados, que não ocorre hoje na nas estruturas, tá? Então, a a proposta é a gente eh incentivar os produtos, né, a tentar normalizar isso nos seus contextos, tá? Que seria, cadê aqui umas etapas, hum, eh, que seria, por exemplo, eh, em algumas etapas aqui que eu considero bastante importante pra gente fazer o processo, tá?  
   
 

### 00:31:11

   
**Aurelio Saraiva:** Eh, a primeira coisa, né, é garantir, é a gente garantir que a sincronização de dados locais, né, todos eles estejam indo para PS, tá? Hoje a gente não tem essa essa essa garantia, tá? Então não importa se o dado está sendo escrito de forma síncrona ou assíncrona, né? Eu preciso que todo dado que esteja sendo salvo localmente esteja sendo enviado para Person, tá? Eh, uma vez que eu garanti que toda a estrutura de dados da BU esteja migrado em Persa, foi eh, a gente começa aí por uma transição de escrita síncrona, né, que é, ou seja, eh, eu vou desligar o processo de replicação de background, tá? E agora os mesmos end points lá do core, né, do MDO, coisas assim, né? Em vez de eles fazerem o processo de forma síncrona, eles vão fazer isso de forma síncrona. Então eu vou estar escrevendo sempre localmente, tá? Eu vou escrever isso local e escrever em per ao mesmo tempo. Sempre eu vou fazer esses dois processos, tá? Então, uma vez que eu consiga fazer isso aí, né, eu garantir que o que tá lá em Pon tá sincronizado realmente com com o que tá com o que tá localmente.  
   
 

### 00:32:29

   
**Aurelio Saraiva:** E isso permite com que então eu comece substituir eh internamente dentro das aplicações, né, o consumo das informações, né, ou seja, eu passo agora eh a consumir a informação diretamente de person, né, já que os dados estão sendo inscritos de forma síncrona, né, então eu consigo eh uma camada de leitura eu consigo eh escrever eh eu consigo ler diretamente de eh a informação porque eu sei que está atualizada, tá? Uma vez que eu mudei toda a centralização de de leitura de Person para V1, né, diretamente para para Pérs e não mais local, né, isso significa que eh os meus dados locais da das estruturas eles não são mais importantes. Significa que se eu der um delite na numa coluva, eu der um delite numa tabela que tem dados ai isso não deveria afetar o meu produto, tá? Por quê? que eu tô consumindo diretamente de pers de pers V1 agora, né? Quando eu chego nesse ponto aí, né, significa que eh eu já tô maduro suficiente para emigrar pra peça V2. Is aí, Henrique.  
**Henrique Luiz Sousa:** Eh, aí eu eu fiquei um pouco preocupado com relação à questão de complexidade, porque eh eles vão, beleza, vão estar sincronizando os dados com Person V1, mas eles vão ter que começar agora a fazer o controle de versão de dados para que eles possam utilizar e e trabalhar com essas informações, né?  
   
 

### 00:34:08

   
**Henrique Luiz Sousa:** E aí, nesse nesse sentido, eh, já que já está mexendo,  
**Aurelio Saraiva:** О.  
**Henrique Luiz Sousa:** eh, nesse processo, será que já não valeria pegar um de ponto a ponta assim e já ir, eh, fazendo a atualização em person os dados é lead só e vá quando esses dados já tão eh já estão autenticados ali.  
**Aurelio Saraiva:** O que acontece que dentro da esteira não existe mais lead, né? Dentro da esteira existe um cliente autenticado com a proposta, tá? OD  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** teoricamente ele só existe na camada do Aquisition até o momento que eh ele não foi pré-aprovado na PQ,  
**Henrique Luiz Sousa:** Uhum. Legal.  
**Aurelio Saraiva:** tá? No caso outra indicação.  
**Henrique Luiz Sousa:** Tá.  
**Aurelio Saraiva:** Então depois que ele já entra lá na esteira de produto, tá? Eh, ele já é uma proposta teoricamente é se caiu na esteira de alto na esteira de home é V2 já.  
**Henrique Luiz Sousa:** Tá.  
**Aurelio Saraiva:** A partir do momento  
**Henrique Luiz Sousa:** Então,  
**Aurelio Saraiva:** não existe  
**Henrique Luiz Sousa:** eh,  
**Aurelio Saraiva:** mais entre V1 e V2 aí.  
   
 

### 00:35:06

   
**Henrique Luiz Sousa:** tá. E aí, nesse cenário, por que que a gente já não começa, já não vai para V2 e já lida com os os as os desafios que possam surgir, porque acaba sendo um trabalho duplo, né? Eh, eu em em outros tempos eu já tive do lado ali de BU, de produto e quando os processos são muito complexos, né, para ser assimilados, torna mais difícil o embarque, a adoção ali, né, de cada produto. Então, eh, se a gente conseguisse um caminho onde já fosse direto pro V2, talvez facilitasse a adesão nessa nessa migração. Oh.  
**Aurelio Saraiva:** Então, eh, o caminho indo para indo para V1 é justamente para facilitar, né? Porque se eu for direto para V2, eu a B1 não vai sair de lugar, sabe? Por quê? Porque ela eh a estrutura de dados dela tá toda bagunçada, sabe? Eh, tá toda bagunçada. Aí eu vou ter que lidar com perso V1 e V2, né? Dentro do fluxo, eu vou ter que começar a bifurcar muita coisa, né? Eh, eu tenho uma camada, camadas de validações ali que eu tenho na V2 que não existem na na V1.  
   
 

### 00:36:22

   
**Aurelio Saraiva:** Ou seja, a V1 aceita qualquer dado, o V2 não aceita, né? Eu tenho que resolver problema de security contact ali de propagação de token corretamente. Eu tenho tanta coisa para para fazer para funcionar a PSV2, né? que eu preciso, eu preciso que a BU organize os dados que aí dela antes de ir dar para V2. Se ela não é capaz de organizar seu próprios dados que antes e garantir que eles estão no ponto único em si, né, eh no final eu não consigo ir para V2, né? Porque assim, quando eu for para V2, né, a V2 nada mais é porque assim depois que eu fiz todas essas etapas aqui, tá? Eu acho que eu expliquei isso pro Rodolfo, uma uma outra conversa. A BU ela fez isso aqui, tá? Gostou dessas etapa aqui, que que ela precisa para ir para V2 depois disso aqui? Trocar um header, tá? Trocar um header ali que é de agora em vez de usar V1, vou usar V2. Por quê? Porque o contrato é o mesmo. Então assim, eh não é que ela não tá preparada para usar V2 aqui, ela tá já tá impreparada, né?  
   
 

### 00:37:28

   
**Aurelio Saraiva:** A a questão é que depois a gente só vai trocar o header e a e vai passar a usar V2 aqui,  
**Henrique Luiz Sousa:** trocar o header seria trocado na nas leitura de dados, né? Mas no create e update ali não, né?  
**Aurelio Saraiva:** não seria um create update também já, porque se já tá sendo feito de escrita de forma síncrona, já eu substituo e ele passa a consumir diretamente ali, né?  
**Henrique Luiz Sousa:** Entendi.  
**Aurelio Saraiva:** Claro, tem mais algumas coisas para fazer aqui, tá? Que são mais são menores, como por exemplo, eh, eu aplicar uma validação mínima de dados, né? Eh, no MDO, tipo, eu não aceito mais o nome de qualquer jeito, e-mail de qualquer jeito, né? Eh, então, mas isso eh são mudanças pequenas até, né?  
**Henrique Luiz Sousa:** Entendi, entendi.  
**Rudolfo Borges Oliveira:** Oh.  
**Aurelio Saraiva:** P volt  
**Pedro Correia:** cair aqui. Foi mal. É, né, que eu tenho um mouse que ele, aquele da Apple, ele é muito sensível, então encosto assim nele, ele ele sai Kom.  
**Rudolfo Borges Oliveira:** Olha,  
**Aurelio Saraiva:** Ja.  
**Rudolfo Borges Oliveira:** já tinha conversado sobre isso, mas eu fiquei com uma dúvida agora.  
   
 

### 00:38:46

   
**Rudolfo Borges Oliveira:** Eh, você comentou que não dá para migrar só uma parte do da esteira, né? Tem que migrar tudo. Eu entendo que são mais tem vários componentes, né, provavelmente que consultam o o Person. a gente tem uma estratégia para poder fazer isso de forma sincronizada para não gerar impacto ou  
**Aurelio Saraiva:** Como assim?  
**Rudolfo Borges Oliveira:** eu, por exemplo, eu eu migro um componente passa a consumir os dados de peça e deixa de usar a tabela, a o os dados locais, né? E um outro segundo componente continua dando usando esses dados locais, seria um problema?  
**Aurelio Saraiva:** Eh, sim, a gente teria que criar uma estratégia para tudo ser enviado para perce  
**Rudolfo Borges Oliveira:** teria que me para subir entre as todo mundo ao mesmo tempo ali e passar ou ligar alguma flag para consumir de pés ao mesmo tempo. Beleza?  
**Aurelio Saraiva:** que entendia eh eh produto a produto, né? Porque pode ter cinco aplicações que tem dados pi, né? E cada uma delas tem que fazer imigração. Eh, e para usar person V1, né?  
**Henrique Luiz Sousa:** Mas  
**Aurelio Saraiva:** Então,  
**Henrique Luiz Sousa:** se  
**Rudolfo Borges Oliveira:** Так,  
**Aurelio Saraiva:** acho  
   
 

### 00:39:52

   
**Henrique Luiz Sousa:** o produto  
**Aurelio Saraiva:** que precisou  
**Henrique Luiz Sousa:** já salva os dados do lado dele, Aurélio, ele ele ele poderia iniciar, eh, vamos pensar na na no na esteira ali, né? Ele poderia o na parte inicial da esteira já salvar os dados de na pers V1 consumir, só que manter a replicação dele ali e na e mais paraa frente continuar com aquele dado replicado que os dados estariam teoricamente consistentes. Ele pode ir gradativamente evoluindo, né?  
**Aurelio Saraiva:** Eh, por isso que aí que tá tem a secalização, eu tenho escrito até aqui eu tenho dados locais ainda, né?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Tá.  
**Henrique Luiz Sousa:** Né?  
**Aurelio Saraiva:** Então  
**Henrique Luiz Sousa:** Se  
**Aurelio Saraiva:** assim,  
**Henrique Luiz Sousa:** os dados locais  
**Aurelio Saraiva:** e  
**Henrique Luiz Sousa:** forem removidos no final do processo de tombamento para V1, ele ainda conseguiria ir por etapas, né? E aí  
**Aurelio Saraiva:** Uhum.  
**Henrique Luiz Sousa:** facilita as entregas também.  
**Aurelio Saraiva:** Sim. Eh,  
**Pedro Correia:** Ô, Aurélio, eu não sei  
**Aurelio Saraiva:** qualquer  
**Pedro Correia:** se o o o termo sincronizado tá um pouco acaba sendo um pouco duro aqui.  
   
 

### 00:40:49

   
**Pedro Correia:** Eu vejo talvez seja um processo mais orquestrado do que sincronizado.  
**Aurelio Saraiva:** é que na no final é é sincronizado, né? Eu preciso garantir que os dados que estão salvo locais, né, estão também na peça V1, né?  
**Pedro Correia:** Mas pensa numa linha de tempo. Eu eu digo muito mais numa linha de tempo. Então, put, se tu começa, porque na minha visão a sincronização é tudo ou nada, então tem que pegar e tirar tudo de uma vez.  
**Aurelio Saraiva:** Não, mas  
**Pedro Correia:** Eh,  
**Aurelio Saraiva:** é que eu faço o processo B que acontece hoje nos produtos, né? Ou seja, Oh.  
**Pedro Correia:** não, a gente tem, ó, lá, a gente tem quatro pontos de uso de dados pessoais, digamos que sejam quatro nome, nome nome nome, tá? Então a sincronização, se a gente for ver, a gente vai ter que migrar tudo de uma vez para para rolar. Orquestração, em teoria, a gente poderia migrar a primeira, depois a segunda, a terceira e a quarta. Aí sim a gente tá estaria apto a utilizar V1, porque senão a gente teria o nível de rollout é muito mais complexo na sincronização  
**Rudolfo Borges Oliveira:** Ja.  
**Pedro Correia:** do que a orquestração. Eu acho que assim, é só é só a forma como que a gente vai fazer no final do dia, o resultado é igual.  
   
 

### 00:41:54

   
**Aurelio Saraiva:** Não, beleza. de ajuste  
**Henrique Luiz Sousa:** Acho  
**Aurelio Saraiva:** aí.  
**Henrique Luiz Sousa:** que  
**Pedro Correia:** É  
**Henrique Luiz Sousa:** o principal  
**Pedro Correia:** Ok.  
**Henrique Luiz Sousa:** ganho aqui é é ele virar do assíncrono ali do do job, alguma coisa assim pro síncrono, né? Mas eh orquestrando ali cada etapa ali do de um fluxo, eu acho que faz sentido,  
**Aurelio Saraiva:** É  
**Henrique Luiz Sousa:** né?  
**Aurelio Saraiva:** assim, dependendo do produto, ele consegue vir direto para essa etapa já tá  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** resção,  
**Henrique Luiz Sousa:** M.  
**Aurelio Saraiva:** resção para escrita assim como já consegue direto para tretar. Mas  
**Pedro Correia:** Eh,  
**Aurelio Saraiva:** aqui  
**Pedro Correia:** eu  
**Aurelio Saraiva:** depende  
**Pedro Correia:** acho que  
**Aurelio Saraiva:** de cada  
**Pedro Correia:** só  
**Aurelio Saraiva:** prov.  
**Pedro Correia:** um ponto, esse essa escrita cinco, né, a gente ainda não tá falando de não deixar de utilizar. Eh,  
**Rudolfo Borges Oliveira:** Es  
**Pedro Correia:** a gente ainda tá aqui se refere a utilizar somente eh rest. É isso,  
**Aurelio Saraiva:** Somente o quê?  
**Pedro Correia:** somente rest aqui ou não é isso?  
**Aurelio Saraiva:** Só restos.  
   
 

### 00:42:50

   
**Aurelio Saraiva:** Rest. Sim. Só IPI. Chamad de IPI. Tá. Então assim,  
**Pedro Correia:** Entendi.  
**Aurelio Saraiva:** ele vai ter que ele vai ter que mesmo request, ele vai ter que salvar no os dados locais e fazer a requisição para salvando também. Ou  
**Pedro Correia:** E  
**Aurelio Saraiva:** seja,  
**Pedro Correia:** daí se a  
**Aurelio Saraiva:** se se  
**Pedro Correia:** gente tiver erro?  
**Aurelio Saraiva:** a depi de par der erro, deveria darback na operação também do banco didático.  
**Pedro Correia:** Ah, boa. Isso é minha dúvida. Então, se tiver erro no na transação e para V2, para V1 lá, para V1 que seja,  
**Aurelio Saraiva:** Uhum.  
**Pedro Correia:** a gente tem que dar um tem tem que tem que trabalhar numa consistência forte aqui, não pode ser uma consistência virtual, é  
**Aurelio Saraiva:** Sim,  
**Pedro Correia:** isso.  
**Aurelio Saraiva:** sim. Tem que ser possível aposta. Sim.  
**Pedro Correia:** Mas daí a gente pode ter problema de latência, não? ou até problema de perda de dados, sei lá, se  
**Aurelio Saraiva:** Não,  
**Pedro Correia:** perceí  
   
 

### 00:43:40

   
**Aurelio Saraiva:** não, porque porque o MDO, né, assim, a requisição ela é ela é síncrona, tá? E o próprio cor, por exemplo, ali um tanto alto como home, tá? Eh, já devolveria o erro pro pro usuário na hora já.  
**Pedro Correia:** ele vai ele vai reproduzir o ele poderia reproduzir o erro lá numa outra serviço. Então, digamos que a gente tá no serviço X aqui e o erro foi lá em Person V1. Então o problema, digamos que o problema foi aqui, não no serviço principal, a gente estaria eh tendo problema de propagação do erro. Então o erro não seria aqui na no serviço que a gente estaria salvando mesmo, ele seria simplesmente uma um retorno de um outro serviço. É isso.  
**Aurelio Saraiva:** é o retorno do o retorno de perso, né? Porque assim, eu vou salvar, eu vou fazer um update no banco de dados da aplicação, né, local,  
**Pedro Correia:** Uhum.  
**Aurelio Saraiva:** eh, e ao mesmo tempo fazer uma uma requisição para IPA de pressa, né?  
**Pedro Correia:** Entendi.  
**Aurelio Saraiva:** E aí, se a presta retornar aí, eu deveria retornar fazer o rollback  
**Rudolfo Borges Oliveira:** Ja.  
**Aurelio Saraiva:** também do do banco da  
**Pedro Correia:** naquele teu kit tem isso daí, será  
   
 

### 00:44:57

   
**Aurelio Saraiva:** o de  
**Pedro Correia:** de fazer esse tipo, sei lá, fazer tipo um wpper ali para puxar o dado, puxar o esse componente de salvar o dado em outro outra aplicação ou  
**Aurelio Saraiva:** Não,  
**Pedro Correia:** ele  
**Aurelio Saraiva:** toquit  
**Pedro Correia:** não  
**Aurelio Saraiva:** não,  
**Pedro Correia:** faz isso  
**Aurelio Saraiva:** não. que tem acesso só a person ali, né? No caso para para chamar person,  
**Pedro Correia:** e na boa. M.  
**Aurelio Saraiva:** ele não seria muito útil, por exemplo, para a estrutura do de home, né? Se eu mesmo criar ali também, porque eh rub, né? Muita coisa em rub lá também.  
**Pedro Correia:** Aí eu tenho até mais uma outra sugestão aqui, dado que a gente tá meio no impasse ali de o que a gente poderia começar a pensar aqui. É aí, principalmente a Dani também gostaria que ela pensasse nisso. E a gente ter uma um a pode ser um documento, uma spike ali, Rodolfo, eu acho que seria legal você puxar de como que tão os dados de collection, como que estão os serviços de collection, até pra gente começar a ter assim, beleza, como que a gente vai fazer por cada uma das estruturas? Claro, cada uma delas a gente vai iterando, a gente vai melhorando, mas na primeira que é collection, cara, vamos pegar ali quais são os serviços que eles têm.  
   
 

### 00:46:17

   
**Pedro Correia:** Posteriormente vamos colocar  
**Rudolfo Borges Oliveira:** Eu  
**Pedro Correia:** quais são o nível de de eh adaptação, o nível de uso de P V1. Aí posteriormente, até para a gente criar um planinho um pouco mais bem descrito, acho que a gente ainda tá um pouquinho vago ali, tá? Tá faltando a gente aterrizar, aterriçar um pouco ali nessa parte de person. Excelente,  
**Rudolfo Borges Oliveira:** começo essa amanhã. Já tenho agenda com o Reginaldo. Ele tem, tentei marcar hoje, só que ele tinha uma entrega importante.  
**Pedro Correia:** boa.  
**Rudolfo Borges Oliveira:** Aí ficou  
**Pedro Correia:** Daí  
**Rudolfo Borges Oliveira:** para amanhã  
**Pedro Correia:** até  
**Rudolfo Borges Oliveira:** de manhã  
**Pedro Correia:** para tentar  
**Rudolfo Borges Oliveira:** já  
**Pedro Correia:** conectar  
**Rudolfo Borges Oliveira:** começar  
**Pedro Correia:** com  
**Rudolfo Borges Oliveira:** a desenhar isso  
**Pedro Correia:** nossos  
**Rudolfo Borges Oliveira:** aí.  
**Pedro Correia:** passo a passos aqui de imigração. Então talvez, putz, essas validações, será que a gente precisa ter validação frontend? Pô, olha também para um dado ali. Será que o caso do, a gente tem um caso ali de validação de e-mail e não aceita de e-mail, um exemplo é meio tosco, mas já aconteceu isso aqui em Person. Lembro no passado que não sei tava de e daí dava problema de integração.  
   
 

### 00:47:19

   
**Pedro Correia:** Pô, será que a gente consegue puxar aí até fazer um eh processo meio que de divisão? Pô, será que a gente pode pedir para data puxar quais são os dados que estão lá em collection que acabariam travando nessa nossa nessas nossas validações, começar a pegar, quebrar isso daí pra gente começar a planejar realmente a a virada.  
**Rudolfo Borges Oliveira:** Tá beleza? É, então para para subir em V1 a gente tem que mesmo que não tenha regra, mas a gente tem que considerar as regras de V2. Seria isso? As  
**Pedro Correia:** Put,  
**Rudolfo Borges Oliveira:** regras  
**Pedro Correia:** essa  
**Rudolfo Borges Oliveira:** de  
**Pedro Correia:** é uma  
**Rudolfo Borges Oliveira:** validação  
**Pedro Correia:** boa pergunta.  
**Rudolfo Borges Oliveira:** de V2.  
**Aurelio Saraiva:** eh, regras de validação estática, certo? Tá aqui essas regras de validação estática  
**Rudolfo Borges Oliveira:** Tá  
**Aurelio Saraiva:** estão dentro dessa liv  
**Rudolfo Borges Oliveira:** certo.  
**Aurelio Saraiva:** aqui e também estão dentro de peça, tá? Isso tem  
**Rudolfo Borges Oliveira:** Beleza.  
**Aurelio Saraiva:** uma paralização  
**Rudolfo Borges Oliveira:** Acho  
**Aurelio Saraiva:** ali,  
**Rudolfo Borges Oliveira:** que é  
**Aurelio Saraiva:** tá?  
**Rudolfo Borges Oliveira:** nome aí, então.  
   
 

### 00:48:12

   
**Aurelio Saraiva:** E aí até respondendo essa pergunta aqui, ô Pedro, eh, ah, obrigatório, não é? Tá, cabe, se você não quiser usar, tudo bem, né? Porém, eh, essa biblioteca aqui, né, ela tá sincronizada com perso, né? Ou seja, eh, se eu coloquei um caracter a mais lá que é aceito no nome da pessoa, né, a biblioteca frontend vai tá habilitada também, né? E aí, se você não tá utilizando ela, né, você só vai descobrir que tá dando problema no seu formulário, né, eh, quando algum cliente reclamar que não consegue cadastrar porque bloqueou  
**Pedro Correia:** Mas  
**Aurelio Saraiva:** o  
**Pedro Correia:** eu  
**Aurelio Saraiva:** nome  
**Pedro Correia:** acho  
**Aurelio Saraiva:** da  
**Pedro Correia:** que  
**Aurelio Saraiva:** pessoa.  
**Pedro Correia:** daí eu eu acho que a gente deveria começar a colocar como obrigatório saber, porque cara, um a gente já diminui esse esse processo aí.  
**Aurelio Saraiva:** Uhum.  
**Pedro Correia:** Dois, cara, a gente gastou um trabalho para fazer isso daí. Você pra gente não deixar obrigatório, a galera não vai colocar isso daí.  
**Aurelio Saraiva:** Não, beleza. Por mim eu posso, eu sou a favor de deixar obrigatório, tá?  
   
 

### 00:49:09

   
**Aurelio Saraiva:** Se vocês acham que deve defender isso também, por mim também, tá? Porque tem  
**Pedro Correia:** Sim.  
**Aurelio Saraiva:** todas as revalidações ali que são são bem útil, né? Inclusive o time de aquisition, eu passei para eles aí seis dias essa biblioteca aí  
**Pedro Correia:** Exato.  
**Aurelio Saraiva:** que ele estava  
**Pedro Correia:** Então é isso que eu ia comentar, cara. Eu acho que até que existe um exemplo, cara, se a gente começa a utilizar a partir de agora já essas validações, eh, a gente já começa a diminuir o impacto enorme ali pra gente fazer essas migrações no daqui a seis meses, que é o que é o que a gente tá planejando ali. Então,  
**Aurelio Saraiva:** com  
**Pedro Correia:** cara,  
**Aurelio Saraiva:** certeza.  
**Pedro Correia:** são seis meses de dados a mais que a gente vai deixar de de perder.  
**Aurelio Saraiva:** Com certeza. Eh, os dias já entrariam na na já conseguiram entrar na V2 tranquilamente, né?  
**Pedro Correia:** Aí, só uma dúvida, esses dados aí, eh, sabe se existe um processo de coerência de políticas ou de validações entre V1 e V2? Ou, cara, putz, o caso que aceitaria na V1 não aceita na V2 ou vice-versa?  
   
 

### 00:50:14

   
**Pedro Correia:** O que aceita na V2 não aceitaria na V1? Acho que é o caso, é o pior caso aqui.  
**Aurelio Saraiva:** É o que?  
**Pedro Correia:** Todos que aceitariam na V2 aceitariam na V1.  
**Aurelio Saraiva:** Isso aí uma ser qualquer coisa, tá?  
**Pedro Correia:** Ah,  
**Aurelio Saraiva:** Eu não sei  
**Pedro Correia:** não,  
**Aurelio Saraiva:** se  
**Pedro Correia:** tudo bem, mas  
**Aurelio Saraiva:** é eu não sei se eu entendi. A ver, a ver um acer qualquer coisa, tá? Inclusive,  
**Pedro Correia:** tá  
**Aurelio Saraiva:** eu posso mandar o nome o nome da o nome da pessoa nulo, eh, e eu sobrecrevo o nome da pessoa, tá?  
**Pedro Correia:** é normal feita qualquer coisa porque tem validação de e-mail lá, né? É, acho que é o único validação que a gente possui hoje.  
**Aurelio Saraiva:** E é que eu tenho de e-mail, mas o telefone, por exemplo, já aceita qualquer coisa também já. Mas  
**Pedro Correia:** Entendi.  
**Aurelio Saraiva:** a eh e aí o dos outros os outros camp que são string, né, todos eles  
**Pedro Correia:** Uhum.  
**Aurelio Saraiva:** aceitem qualquer coisa, né? Não tem regra nenhuma.  
**Pedro Correia:** Boa.  
   
 

### 00:51:06

   
**Pedro Correia:** Eu vou deixar aqui para para eu já me planejar para pedir pro time de da pro time de de acquisition adotar isso, ver em que momento a gente consegue já adotar isso.  
**Aurelio Saraiva:** Eh, eu acho que ele, eu eu passei para ele já que eles estavam fazendo alguma coisa, tá? Tava em outro fórum aí, eu acho que de front, eu acho que tava.  
**Pedro Correia:** Uhum.  
**Aurelio Saraiva:** E aí eu mostrei para eles a libidações e eles iam usar lá no L for porque eles iam criar uma uma forma centralizada de validação. E aí o E aí eu acho que eles vão usar, dá para fazer um check, mas eu acho que eles já tão usando já, tá? Quer dizer, estão  
**Pedro Correia:** Se tiver  
**Aurelio Saraiva:** planejando,  
**Pedro Correia:** usando, melhor  
**Aurelio Saraiva:** tão  
**Pedro Correia:** ainda.  
**Aurelio Saraiva:** planejando usar, tá? Acho que foi numa  
**Pedro Correia:** Legal.  
**Aurelio Saraiva:** semana, semana passada, acho, que teve eh na weekly de frontend, tá? E aí, eh, um outro ponto aqui, aproveitar os minutinhos finais, tá? Até para explicar aqui, eh, migração de dados, tá? Eu acho que isso, isso aqui é muito importante, principalmente ali para pro contexto de collection e filops, tá?  
   
 

### 00:52:19

   
**Aurelio Saraiva:** Como é que funciona a migração de dados, tá? Eu preciso que os dados que vão ser migrados eles estejam na V1 já sincronizado. Então por isso que precisa aquele processo sincronização, garantir que tá escrita assíncrona, né? E garantir que a pers V1 é fonte da verdade, tá? Daquela estrutura, tá? Por quê? Porque a gente vai fazer a migração para PSA V2 internamente dentro de persa, tá? A gente não vai fazer uma migração, ah, eu vou eu vou extrair os dados, por exemplo, eu vou extrair os dados da V1 para fora via script, monto o payload e mando para V2, não, né? Eu vou chamar, a gente vai criar algum point dentro de ver, né, que é migration, alguma coisa assim, que eu especifique qual que é o número da versão da V1, né, e que eu vou usar como base, né, e aí ele vai fazer a migração dos dados, né, e e possivelmente até normalizando  
**Apresentação de Aurelio Saraiva:** Tut  
**Aurelio Saraiva:** algumas coisas, tá? por exemplo, eh, eu posso já remover caracteres especiais, coisas assim, para poder ajustar V2, tá?  
   
 

### 00:53:22

   
**Aurelio Saraiva:** Então, a migração ela de corri internamente dentro de de Persa, tá? E  
**Apresentação de Aurelio Saraiva:** O  
**Aurelio Saraiva:** não por fora, tá?  
**Rudolfo Borges Oliveira:** Tá.  
**Aurelio Saraiva:** Tá claro essa parte aí que que quem vai fazer a migração é o próprio serviço de perto?  
**Rudolfo Borges Oliveira:** Tá claro, só não ficou claro como é que a gente vai identificar a versão. Sei lá, a gente alimentou a V1 com os dados de collection e aí depois a gente teve atualizações. Como é que a gente, qual versão a gente vai considerar?  
**Aurelio Saraiva:** Ah, collection que vai dizer pra gente, tá? Porque a hora que eles sincronizarem  
**Rudolfo Borges Oliveira:** Ah,  
**Aurelio Saraiva:** lá,  
**Rudolfo Borges Oliveira:** tá.  
**Aurelio Saraiva:** né, com a perce V1, né? A cada update eles vão ter que salvar a versão da da V1 que eles estão utilizando, né? Então eles vão ter uma referência  
**Rudolfo Borges Oliveira:** Tá  
**Aurelio Saraiva:** de V1  
**Rudolfo Borges Oliveira:** bem.  
**Aurelio Saraiva:** ali. Então com base naquela V1 a gente a gente consegue fazer o processo de cap. E aí depois a gente pode até discutir aqui, tá?  
   
 

### 00:54:14

   
**Aurelio Saraiva:** Em outras situações, no caso de collection  
**Rudolfo Borges Oliveira:** Perfecto.  
**Aurelio Saraiva:** e de fins, né? Ele não precisa rodar uma política, tá? Que teoricamente é contrato, né? Mas se eu precisar ter a necessidade de rodar alguma coisa que não virou contrato ainda para ver dois, né? A gente pode estabelecer que sendo de ponte de migração ele execute uma política de lá do Decision í lá, né? Eh, para saber se ele pode ou não pode fazer a migração para ver, né? Então, a gente poderia colocar uma camada adicional ali se a gente precisar, tá? Mas isso tá internamente, tá? Isso não passa por fora, né?  
**Rudolfo Borges Oliveira:** Perfeito. Aí dando um salto, só é a dúvida, na verdade, eh no futuro, quando a gente for migrar uma outra estrutura e tiver conflito de, sei lá, o mesmo person, só que com informação diferente, agora a gente confia na versão que tá em tro a gente confia na versão que tá entrando na V1, na nova versão que tá entrando no V1.  
**Aurelio Saraiva:** Aham. É  
   
 

### 00:55:19

   
**Rudolfo Borges Oliveira:** Isso  
**Aurelio Saraiva:** assim,  
**Rudolfo Borges Oliveira:** é isso  
**Aurelio Saraiva:** se  
**Rudolfo Borges Oliveira:** é  
**Aurelio Saraiva:** você for olhar hoje  
**Rudolfo Borges Oliveira:** no  
**Aurelio Saraiva:** paraa  
**Rudolfo Borges Oliveira:** outro  
**Aurelio Saraiva:** estrutura  
**Rudolfo Borges Oliveira:** estrutura,  
**Aurelio Saraiva:** de  
**Rudolfo Borges Oliveira:** evidentemente.  
**Aurelio Saraiva:** alto, tá, você vai ter várias diversões da mesma pessoa ao longo de vários tempo, tá? Por isso que eh a ideia não é a gente migrar nada na V1, né? Eh, para para V2, né? Somente o que tá lá em colégio, justamente por causa que os dados que o que tá na esteira eh se ficou no caminho,  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Aurelio Saraiva:** morreu no caminho, morreu no caminho, vai ficar na V1. É  
**Rudolfo Borges Oliveira:** Não, perfeito,  
**Aurelio Saraiva:** porque o a  
**Rudolfo Borges Oliveira:** perfeito.  
**Aurelio Saraiva:** pessoa já  
**Rudolfo Borges Oliveira:** Aí a  
**Aurelio Saraiva:** já gerou  
**Rudolfo Borges Oliveira:** collection vai ser  
**Aurelio Saraiva:** já  
**Rudolfo Borges Oliveira:** sempre  
**Aurelio Saraiva:** já  
**Rudolfo Borges Oliveira:** ali  
**Aurelio Saraiva:** virou  
**Rudolfo Borges Oliveira:** o  
**Aurelio Saraiva:** um contrato,  
   
 

### 00:55:54

   
**Rudolfo Borges Oliveira:** contrato,  
**Aurelio Saraiva:** né?  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** Pode  
**Rudolfo Borges Oliveira:** A  
**Aurelio Saraiva:** ser  
**Rudolfo Borges Oliveira:** parte  
**Aurelio Saraiva:** que assim, pode ser que a gente gera  
**Rudolfo Borges Oliveira:** o  
**Aurelio Saraiva:** com algum  
**Rudolfo Borges Oliveira:** dado mais  
**Aurelio Saraiva:** problema  
**Rudolfo Borges Oliveira:** confiável,  
**Aurelio Saraiva:** aí  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** em algum momento, né, de ah, migramos ali  
**Rudolfo Borges Oliveira:** Perfeito.  
**Aurelio Saraiva:** assim, substituindo  
**Rudolfo Borges Oliveira:** O dado mais confiável.  
**Aurelio Saraiva:** dados que estão na esteira de alguma coisa. É uma é uma chance, tá? Pinmente algum top, alguma coisa que eh que rolou aí, né? Mas se a gente chegar nesse ponto aí que gerou um problema, foi bom. Significa que os dados estão seizados entre vários B8.  
**Rudolfo Borges Oliveira:** Beleza. Так.  
**Aurelio Saraiva:** Deixa eu ver. Eu acho que é isso, gente. Do da estatudo lá de collection lá parecia bem tranquilo de fazer migração, tá? O dedo ali, né? Não parecia muito complexo do que eles tinham lá, não, tá?  
**Pedro Correia:** É, vamos ver no dia a dia, né?  
**Aurelio Saraiva:** Vamos ver um aqui.  
**Pedro Correia:** Boa. Legal. Eh, pessoal, saímos com alguns tus aqui, então muito importante pro Rodolfo aqui para puxar esse spike. Pode ser.  
**Rudolfo Borges Oliveira:** Perfeito.  
**Pedro Correia:** Excelente. Aí, eh, daí eu entendo que esse spike ele vai meio que guiar a gente paraas próximas migrações também. Eh, ô Auréli, daí eles me responderam aqui, não está sendo utilizado em exision ainda. Tá bom.  
**Aurelio Saraiva:** Não, né? Mas eles estav eles estavam considerando, né? Eu lembro que eu falei com eles de para ter a para usar a saliv, mas se se eles estão considerando não usar e fazer uma própria, eh recomendo fortemente não fazer isso.  
   
 

### A transcrição foi encerrada após 00:58:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
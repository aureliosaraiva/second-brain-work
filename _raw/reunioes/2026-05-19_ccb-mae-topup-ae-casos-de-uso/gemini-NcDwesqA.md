# ð Observações  

 mai. 19, 2026

## CCB Mãe+TopUp AE - Casos de Uso 

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Coradini Santos](mailto:mateus.coradini@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [André Nery](mailto:andre.nery@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [CCB Mãe+TopUp AE - Casos de Uso ](https://calendar.google.com/calendar/event?eid=MXFoaGM2bDY4a2I5YnZvbzE2dW5rMzc0Y24gYW5kZXJzb24uZ29uY2FsdmVzMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?usp=drive_web&tab=t.qxwgfy3wq60z) 

  
  

### Resumo

Reunião definiu prioridades de desenvolvimento, cronograma de entregas até junho e migração tecnológica via BSP Contracts.  
  
**Prioridades e Cronograma Geral**  
Foco estabelecido em entregas rápidas para atingir metas de junho. Expansão de equipe será considerada para evitar atrasos.  
  
**Arquitetura e Fluxo Operacional**  
Decisão estratégica de migrar para BSP Contracts para evitar desperdício. Esteira atual manterá produtos existentes com novas migrações planejadas.  
  
**Definição do Produto Top**  
Funcionalidade de alteração de vencimento deve integrar todos os contratos via Cédula de Crédito Bancário mãe. Regras parametrizadas garantem flexibilidade regulatória contra riscos.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[O grupo\] Criar cronograma: Elaborar cronograma reverso detalhando as entregas necessárias para atingir a meta de final de junho.
  - \[Gabi, Amanda\] Realizar reunião: Sincronizar as necessidades de capacidade e responsabilidades entre as equipes durante a reunião de quinta-feira de manhã.
  - \[Gui\] Assumir casos: Assumir a responsabilidade técnica e o acompanhamento integral dos casos de uso de crédito.
  - \[O grupo\] Mapear lápida: Mapear os ajustes técnicos necessários na lápida para suportar os novos perfis de risco.
  - \[Gabi\] Consultar Camila: Validar com Camila o tipo de aditivo adequado para reestruturar as CCBs vinculadas a CCB mãe.

  
  

### Detalhes

  - **Priorização e Cronograma**: Amanda Martins Castanheira iniciou a discussão sobre a necessidade de definir a representatividade e a prioridade dos casos de uso para determinar o desenvolvimento, defendendo o foco em resultados rápidos (quick wins) em vez de gastar tempo excessivo na ordenação estatística, com o objetivo de entregar os projetos até o final de junho. Sobre a viabilidade desse cronograma, Amanda Martins Castanheira ressaltou que, se a capacidade atual da equipe for insuficiente para cobrir todas as demandas, eles devem trazer mais pessoas para acelerar o processo em vez de comprometer o prazo ([00:02:22](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.w300lrpdv8cm)).
  - **Estrutura da Esteira e Modernização**: A equipe definiu que o trabalho deve continuar na esteira atual enquanto o time de modernização segue seu plano original, com a estratégia de que, à medida que novos perfis forem adicionados e puderem utilizar a Cédula de Crédito Bancário (CCB) mãe, eles serão migrados da esteira atual para a esteira nova ([00:03:26](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.7fbf5nc6basn)). Amanda Martins Castanheira esclareceu que, embora todos os perfis precisem ser construídos no programa de reestruturação, nem todos serão lançados no segundo trimestre devido a restrições de capacidade e à necessidade de testar a arquitetura ([00:04:46](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.13xko01n1p1)).
  - **Migração de Legado e Regras de Documentação**: O grupo debateu o tratamento de clientes que já possuem um relacionamento com a casa e desejam o produto Top, diferenciando aqueles que já possuem uma CCB mãe daqueles que operam na esteira atual ([00:05:53](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.kay6qk2l7t6b)). Amanda Martins Castanheira sugeriu que clientes internos devem ser tratados como perfil "Ouro", minimizando solicitações de documentação, como comprovantes de renda ou residência, desde que não apresentem atrasos recorrentes, visando facilitar o processo ([00:08:14](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.hmb0zc1lyt6m)).
  - **Alteração de Data de Vencimento**: A discussão abordou a funcionalidade de alteração de data de vencimento, priorizada por ser uma demanda frequente, diferentemente da reestruturação que foca em clientes inadimplentes ([00:10:21](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.2mi3kza3v9cu)). Ficou decidido que essa funcionalidade deve ser implementada na esteira atual utilizando a estrutura de CCB mãe, garantindo que a alteração de data em um contrato reflita em todos os outros contratos do cliente ([00:11:22](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.8gxkov82mmkd)).
  - **Decisão Arquitetural: BSP Contracts**: A equipe avaliou se deveria utilizar o sistema "banquinho" ou migrar para "BSP Contracts", com André Paz e André Nery argumentando que replicar estruturas no "banquinho" geraria trabalho duplicado e desperdício de recursos, prejudicando o objetivo de longo prazo de desidratar o núcleo antigo ([00:12:31](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.tt0384fy7qlg)). O consenso foi seguir com a migração para "BSP Contracts", evitando criar soluções temporárias que precisariam ser descartadas futuramente ([00:14:47](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.towclb9uu5r1)).
  - **Plano de Execução e Responsabilidades**: Foi estabelecido que "Contracts" suportará todos os perfis de risco e que as demandas de Top e reestruturação ocorrerão na esteira atual, enquanto a esteira nova focará na origem com CCB mãe ([00:15:52](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.ojmz8epk6lmc)). Amanda Martins Castanheira definiu que será criado um cronograma reverso para atingir o prazo de junho, com o time de estruturação liderando as partes de Top e alteração de data, e Gabi assumindo a responsabilidade pelos casos de uso ([00:17:27](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.iu4uvyfjcu9s)) ([00:32:58](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.zardxf3kpgm4)).
  - **Definição dos Grupos de Casos de Uso**: Amanda Martins Castanheira organizou os trabalhos em três grandes grupos: First Lower, Top-up e Reestruturação, esclarecendo que o uso de cartão de crédito é abstraído, pois todos os produtos resultarão em uma CCB mãe ([00:18:51](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.1gqtid2njn6y)). A equipe pontuou que o perfil "Ouro" é o mais avançado e que, muito em breve, espera-se que ele migre da esteira atual para a esteira nova, já contando com cartão e a estrutura de CCB mãe ([00:20:08](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.5tq5lbu7qc3r)).
  - **Mecânica do Produto Top**: A discussão detalhou o produto Top, diferenciando o "aditivo", que soma ao montante da dívida sem alterar o prazo, do "reestruturação", que consolida a dívida e alonga os prazos para reduzir o impacto na renda mensal do cliente ([00:22:29](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.lrc9khk494ag)). Amanda Martins Castanheira reforçou a necessidade de uma política flexível para esses casos, focada em não sobrecarregar o cliente com documentação desnecessária, enquanto Gabi destacou a complexidade operacional dessas variações ([00:21:09](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.rs1t595z85kj)) ([00:23:20](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.aswnspxriqhi)).
  - **Estrutura Sistêmica de Contratos**: O grupo explorou a lógica necessária para o sistema identificar se um Top é um aditivo ou uma reestruturação, sendo que, no caso de reestruturação, as CCBs não vinculadas ao cartão de crédito devem ser liquidadas e substituídas, mantendo a integridade das CCBs de cartão. Ficou claro que o sistema deve gerenciar essas relações complexas automaticamente, tratando as CCBs conforme o tipo de operação solicitada ([00:24:28](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.f7c27ak977kq)) ([00:27:26](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.gwym9owx3vme)).
  - **Parametrização e Sensibilidade Regulatória**: Amanda Martins Castanheira e o time discutiram a preocupação com uma possível má interpretação pelo Banco Central ao reestruturar CCBs originadas de cartões, o que poderia parecer uma conversão para crédito rotativo. A decisão foi manter todas as regras de negócio parametrizadas, permitindo ajustes rápidos caso a estratégia precise ser alterada, sem depender de fixações permanentes no código ([00:30:44](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.et4c8yqbdxj7)).
  - **Próximos Passos Técnicos**: A equipe planejou uma reunião técnica para quinta-feira, visando alinhar o cronograma reverso e os ajustes necessários no "banquinho" e em "Contracts" ([00:31:47](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.9oy7rqx6oqmr)). Ficou definido que toda CCB filhote deve ter um contrato aditivo vinculado à CCB mãe e que será necessário consultar Camila para validar qual tipo de aditivo é tecnicamente correto para processos de reestruturação ([00:34:19](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?ouid=108913238464406425154#heading=h.j3ej1eqku70e)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=R9XHGJHpApWMzvyr2-RCDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 19 de mai. de 2026

## CCB Mãe+TopUp AE - Casos de Uso  - Transcrição

### 00:00:00

   
**Amanda Martins Castanheira:** aqui 120 isso aí ao teria que mandar para ele certinho lá e hoje isso é tudo por slank. Tudo bem, mas aí eu acho que a gente dentro desses desses casos de uso, eu acho que seria legal a gente ter o percentual de cada um deles, qual que é a representatividade, porque isso vai ajudar a gente a definir prioridade, né, que a gente trabalha primeiro e o que trabalha depois. Tudo que é cor case eu deixaria talvez para depois dependendo do que é principalmente já são feitos manuais, né? dependendo se são feitos manuais, em último últimos casos continuem a fazer ou não. Garant o ponto que assim é lógico que a gente tem que fazer essasal, né? Mas pela começar a assim posso até, é claro. Sim, eu posso até atrás porcentagem, mas acho que não vai mudar muito a questão de prioridade. Eu lembro que a gente pensou isso pra modernização e o time de analist falou que não interferia muito. Eh, acho que dá para pegar tipo, ah, first low top é mais fácil pegar, mas dentro de first low tem que é manual também. Perfil ouro 10%.  
   
 

### 00:01:09

   
**Amanda Martins Castanheira:** Acho que valeria a gente sinalizar também, mas eu acho que a gente precisa priorizar o que permite expandir mais rápido, né? Então é, de repente tem um um grupo ali dentro de um perfil que permite oferecer cartão para mais pessoas, talvez vale a pena a gente atacar ele primeiro. É, mas assim, eu eu não não gastaria muito tempo nesse tipo de coisa, sabe? Assim, final de junho, a gente fica atacar tequil a todo mundo, sabe? Eh, então, eh, é pegar us e e resolver, pegar, resolver, sabe? Eh, então eu não eu não gastaria tanto tempo pra gente pensar em ordenar aos casum qual que é o mais fácil pra gente fazer mandando p qual que é o próximo mais fácil mandar bala mesmo, mesmo que o a percentual seja qu porque a gente precisa eh dar vazão até para pro time de cartões conseguir codar. Agora se eu pego em percentual muito mais alto, talvez esse percentual mais alto seja mais complexo fazer o time de compra que vai demorar para fazer o time de de cartões não vai conseguir avançar porque não tá pronto. Então qual que é os mais fácil a gente já libera e a galera trabalha tem que tentar pesar os quick wins ali, né?  
   
 

### 00:02:22

   
**Amanda Martins Castanheira:** O que é tá é mais fácil de entregar rápido com maior volume. É porque no final a gente tem que ter todo mundo. É, mas aí a questão é é factível a gente ter todo mundo até esse prazo? ainda tem, ainda precisamos fazer uma análise disso, né? Se se a gente entender que não cabe tudo isso até o final de, de junho, aí esses pesos de cada perfil passam a ser importantes pra gente viabilizar o máximo possível, mas vez que a gente entenda que é viável aí também eu também não iria por esse nada, para mim tem que tá pronto, tá? Então assim, tem que começar a codar e aí tá, o time já começa a fazer isso. Se a gente entende que a gente precisa de mais capacity, a gente traz para aumentar capaz para acelerar isso aí. Eu acho que não é o vamos priorizar para ver o que que a gente consegue entregar até pior. Cronograma rever é assim a data tem rápid. Então se a gente precisar trazer mais cinco pessoas dentro de pô para acelerar e e cartões, a gente traz mais cinco pessoas para acelerar. Eu acho que a gente tem que só inverter essa esse ponto, né?  
   
 

### 00:03:26

   
**Amanda Martins Castanheira:** até pro top que se for mexer na atual hoje ninguém tá mexendo, né? É. Aí aí vamos abrir esse esse capítulo agora pessoas. Então a gente vai seguir trabalhando na esteira atual. O time de modernização segue o plano. Não vamos colocar nada em risco nem acelerar nada. O único ponto é que modernização vem com CCD mãe. Sim. Então, à medida que os perfis novos forem sendo adicionados e puderem ter CCB mãe, a gente tira da esteira atual e joga para originar na esteira nova. E aí a gente vai fazendo isso até o final do ano. Aí tem um outro ponto aqui que é top. O cidadão foi lá, pegou uma CCD mãe na esteira atual, passou 15 dias, o abençoado que é um total. Aonde que ele vai pegar o top? Existe a possibilidade dele ser originado na esteira atual e 100% dos casos de uso de top serem na esteira nova ou isso é inviável? A gente vai ter que ter top na esteira atual e na esteira nova. Eh, pelo que eu te entendi o fluxo, senor daria para fazer tomamento 100% para esteira nova.  
   
 

### 00:04:46

   
**Amanda Martins Castanheira:** Você tem que incluir todos os perfícios. Aí depende, por exemplo, do programa de reestruturação, quanto que o componente ali que eles vão restruturar, né, ele vai tá ver se se nesse componente vai ter algum perfil Tá redescrito. Vai, porque assim, ela, por mais que ela faça ali tal parte, não vai ser 100% que ela vai colocar, vai ser um percentual, entendeu? Mas, mas é, mas é um concentual de rom ou uma restrição de priorização de perfil, não tem a o desenvolvimento do das partes, os não ouro, então garantidouro, vistoria, renda tal, tem que construir também que é até final de junho. Não entendi. Pera aí. Tem os outros perfis que não ouro, então que precisa de comprovante de renda, de residência, de top. E aí todos os perfis tem que ser construídos em estruturação e reestruturação não dá por dois motivos. Capace de fazer todos esses perfis de top dentro do prazo e também a questão do rollout. Então ela vai fazer todos esses perfis, mas um percentualzinho indicado pra gente testar arquitetura. Eu não vou rolar o Q2 todos esses que já colocaram.  
   
 

### 00:05:53

   
**Amanda Martins Castanheira:** Então entendo que precisa precisa existir a estela. Beleza, mas a a só você abrir a torneira, só abrir e todo mundo. Mas eh aí eu vou pegar um outro questionamento que a gente fez, uma outra monográfica que a gente consegue, sabe? Os clientes já estão dentro de casa, sabe? Já tem um contato com a gente, né? Eh, ele já tá se demonstrando, por exemplo, eh, interesse ou em mudar o os parâmetros ou pegar um top e renovar o contrato Uhum. Eh, eu preciso ainda fazer comprovação de ril, eu preciso ainda fazer pedir as outras documentações que eu já tenho deicado. Então, eu acho que a gente vai analisar o que que a gente consegue abstrair, porque tá, entendi. É que é que são dois públicos, né? Eu tenho um público que já tem uma CCB mãe e quer pegar um top. Isso é esse que eu tava citando. Esse que você tá citando. Não tá citando o público que já tá dentro de casa sem ser mãe e quer pegar um top. Aí é uma migração do legado.  
   
 

### 00:07:03

   
**Amanda Martins Castanheira:** Migração do legado. Tô falando migração do legado ligado a isenções. É que são é que é que são dois públicos. O que que a gente vai ter dentro do portfólio? Eu vou ter um cliente que ele tem uma first lower filhote, ele já tá dentro da estrutura de CCD mãe. Uhum. Esse cara quer pegar um top. Peg aí vai ser uma outra filhote, certo? Esse é um público. E eu tenho outro público que é esse cara. Ele já está dentro de casa sem uma CCD mãe. Ele tem uma CCD atual e ele quer um top. Esse cara que quer um top tem duas alternativas. Ou a gente vai deixar ele pegar top da forma como é hoje, ele não vai ter uma CCD mãe, ele segue a esteira atual ou a gente já vai aproveitar que ele pediu um top e a gente vai precisar trocar toda a documentação dele e colocar ele dentro da estrutura de CCD mãe. Eu acho que é mais complexo trocar toda a documentação dele. Uhum. e colocar ele dentro de uma estrutura de CCB mãe.  
   
 

### 00:08:14

   
**Amanda Martins Castanheira:** Tanto que esse público a princípio a gente tava assim, depois a gente fala dele. Não, beleza. Se dá um a gente for maner aí, aí segue na esteira atual. Eu acho que é mais aí a gente focar lá no começo lá se detectar que é que é um cliente novo dem a gente passa pela mão a provocação da é muito boa porque se ele já tem um first blowing que é um topup precisa de vistoria não é segmento para mim para mim todo cliente de casa é um cliente bo e aí eu até minha sugestão Não, porque é em em top o foco era tipo, ah, vamos pegar só perfil ouro. Quem que vai ser perfil ouro? Topup vai ser, né? Então eu falei, será que não deveria ser nesse sentido? Quem eu tenho isenções e aí eu flexibilizo vai entrar para nessa nova estrutura, porque daí eu aumento o público elegível, né? É que vai depender de quem entrou, né? Mas o que a gente pode fazer, todo mundo que entrou, a gente não faz esse esses outras demandas para agora. Se a vistoria tá dentro de um ano, eu não preciso repetir.  
   
 

### 00:09:21

   
**Amanda Martins Castanheira:** Se a renda tá dentro de tal período também não preciso pedir residência, a mesma coisa. Regras tem que checar com o time de político. Isso a gente tem uma coisa de ataque com time de Mas de qualquer forma, né, assim, mesmo com o time de política, eu questionaria também o pró que a gente precisa, sabe? Aí é tudo nosso, né? Porque às vezes é uma regras que a gente tem ali, sabe, que não faz sentido, porque o cliente interno nosso, cara, ele já tá pagando, tá em dia, né? Por que que por que que eu vou dificultar para ele pegar meu dinheiro para se manter mais com a gente ainda dentro da daquele? Sim, se for um cliente com atraso recorrente, beleza. Eh, é um talvez é uma outra dinâmica do processo. Uhum. Mas para mim cliente interno é um cliente ouro. E aí eu tô entendendo que todo o desenvolvimento de top, então, é na esteira atual. E aí a gente vai ter o top na atual, nova. Aí a gente vai ter o top na esteira nova e o top atual ele segue como é hoje.  
   
 

### 00:10:21

   
**Amanda Martins Castanheira:** E a gente vai ter que ter essa inteligência para cliente pedir o top. Se CCD mãe, esteira nova. Se cliente antigo, esteira atual. E é o fluxo manual horroroso que tem hoje. Mas aí depende dessa flexibilização, porque daí hoje o topo deveria virar perfil ouro, entendeu? Aí é um perfil ouro para nãoira nova. Isso. Ah, mas aí é o trabalho que a gente vai fazer para ver o quanto a gente consegue flexibilizar. comurélio que deveria ser o máximo possível de flexibilização. Sim. E aí, além do top, a gente tem alteração de data de vencimento. Uhum. São os demais. E reestruturação. Se eu fosse priorizar um dos dois, eu priorizaria data de vencimento. Uhum. Porque reestruturação é só quando o cara a princípio, né, ele tá inadimplente, a data de vencimento não. Ele pode pegar um contrato hoje, semana que vem vai falar: "Putz, vou mudar na data".  
   
 

### 00:11:22

   
**Amanda Martins Castanheira:** Mas eu posso seguir como eu faço hoje. Não dá para mudar. É ruim, né? Mas eu posso começar sem essa possibilidade. Mas hoje dá para mudar. É, hoje dá. Ele tá mudando. Então assim, não dá para tirar uma fit que já existe. Ah, tá bom. Não dá. E tercimento é bem pouco. É só reclamação assim, eu só quero mudar de vencimento porque eu tô falando de historia. Aí a gente tem que pensar, Amanda, em como fazer a alteração da data de vencimento na esteira atual uma estrutura de CCD mãe que pode ser que o cliente tenha mais de um contrato. Uhum. E se ele muda a data de um, a gente deveria refletir a mudança em todos os outros. Bom, até bom que a tá aqui agora com essa essa estrutura, essa estrutura de data de vencimento não poderia estar na CCB, porque daí eu altero nela e reflet. Isso aí é questão aí só liga. Ele tá até aqui no validar mesmo que é na esteira atual, se a gente consegue usar com a CCB mãe.  
   
 

### 00:12:31

   
**Amanda Martins Castanheira:** Quer passar no comprou? Então, quer que volta para originação? Só deixa eu fazer uma uma pergunta uns passos para trás. Desculpa. A gente tá mexendo de fato num componente que abrange todo a questão do sistema mãe. A gente tá em contras, mas ele é o ponto único. Não teria outro caminho pra gentear o tempo em banquinho para ou tô viajando? É, no banquinho. No banquinho tem até ajuste para fazer topap. Tá lá, lá. Hoje a CCB que ela tem cartão, ela tá sendo feita como um aditivo lá. Acho que pode confirmar depois o que ele mapou, mas tem um inner que a gente puxaria lá também para deixar as coisas. É, o meu ponto assim, a gente tá a gente tá colocando a carga de CCD em cima de BSP contracts também, a gente tá sentindo média longo prazo, mas as outras esteiras não estão aqui 100%. Sei lá, tão fazendo alguma coisa por fora do banquinho. Será que não vale a gente pensar em talvez nessa camada fazer essa abstração?  
   
 

### 00:13:32

   
**Amanda Martins Castanheira:** CB CCB mãe fora de compra que você fala é que não tem ninguém usando mais é só cartão não é por isso mesmo. E a gente não faz todo mundo de graar para SP contracts e ajusta fluxos que estão cha, entendeu? Então, mas é o que a gente vai fazer, vai fazer a CBM, aí vai ajustar todo o fluxo de auto equity para chamar o BSP compra. Ele tá falando de criar do zero, não chamar não chamar contra falando de criar do zero. Mas aí eu acho que uma pessoa não técnica. Posso falar uma grande, mas levantou. Eu acho que idealmente nós deveríamos ter um componente. Isso não é de pra mesa. A minha ideia é a necessidade de da data de junho. Você tá falando fazer um uma caviarinha pra gente conseguir atingir a data de julho e aí na nova esteira a gente sempre liberar essa CONI, mas não tem uma oportunidade que a gente tipo a nova esteira sempre chama contracts e a esteira atual se existe algum caminho alternativo para emitir uma CCB mãe sem ser através do componente de conjugo. É aí, mas aí aí a gente entra no outro problema que é aí sim o time de cone vai ter trabalho dobrado porque ele vai ter que fazer BS contra funcionar corretamente e ainda vai ter que fazer o puxadinho no no no banquinho para funcionar.  
   
 

### 00:14:47

   
**Amanda Martins Castanheira:** É, minha aí eu dupli trabalho. Trabalho que eu jogo fora. negócio que o time de cartões implementou dentro de contracts precisaria ser replicada para uma estrutura fora, né? Para depois seram também. É, então aí aí sim o que perdí. Fala aí, André. Eu  
**André Paz:** É, eu ia falar, na verdade,  
**Amanda Martins Castanheira:** fico  
**André Paz:** vocês acabaram chegando exatamente na colocação que eu ia fazer. Não, não faz sentido a gente replicar toda a estrutura do contrax dentro do banquinho, até porque a gente tá tentando desidratar aquela estrutura do banquinho. Aquilo ali tem uma série de problemas ali que a gente precisa trabalhar ao a longo prazo. Então, a proposta é que a gente faça a migração para pra BSP Contracts mesmo. Se a gente puxa tudo que a gente tá fazendo em BSP Contracts de volta pro banquinho e fica com dois pontos de entrada para isso, é trabalho dobrado, é trabalho para ser jogado fora depois. é um retrocesso em todo o desenho de arquitetura que a gente tá tentando construir paraa esteira nova. A gente basicamente vai transformar o plano da esteira nova na esteira antiga e nunca vai conseguir acabar essa migração.  
   
 

### 00:15:52

   
**André Paz:** Ja.  
**André Nery:** só complementando, é, eh, e também o o propósito de estrangular o core vai acabar aumentando o core, porque essa gestão de template e tudo mais vai ficar dentro do core. Então, o contexto de cartão de crédito, concreto de CCB mãe, template, lógica, tudo mais ficaria dentro do cor para ir passar pro banquinho.  
**Amanda Martins Castanheira:** Então isso fora que aí a gente se quiser, a gente não consegue eh atacar fim também. Aí ao fim tem outro modelo por fora também, tá bom? Então, parece que temos um plano. A gente vai desenvolver outros perfis dentro da esteira atual, eh, junto com o time de contracts. Contracts precisa est preparado para suportar todos os outros perfis de risco. Dentro do programa de estruturação e reestruturação, a gente vai ter toda a parte de top e reestruturação na esteira atual. Ah, altera a data, né? Primeiro, alterar a data primeiro, tá? toda a parte de COPAP e alteração de data de vencimento na esteira atual, no na esteira nova, suportando todos os perfis de risco que a gente vai originar. E aí essa galera tendo cartão ou não vai sair com uma CCB mãe e vai tá dentro dessa estrutura, tanto de contracts quanto de desses componentes de estruturação e reestruturação.  
   
 

### 00:17:27

   
**Amanda Martins Castanheira:** E aí o nosso papel aqui é que data que a gente tem que atingir, final de junho deveríamos estar com 100% desse público bolutado. Nós vamos fazer um cronograma reverso para entender o que precisa ser feito em cada um desses times pra gente atingir essa data de junho. Uhum. Queria até repassar também nas nas divisões também. Então, como a gente vai fazer essa parte de total de top e estruturação e alteração de data nova, seria o time de estruturação que faria isso, top e data de Então ficaria com time de estruturação. O nosso papel aqui, aí a gente precisa combinar com a Lu, é ajudar o time de autoepity da esteira atual, isso. A ter todos esses perfis chamando cont isso aí. Conts também vai as alterações de cont ficam fica em contat. Beleza? Então a parte de cartão ficaria só na parte da esteira de autos no fluxo atual. Exatamente. Is a gente ajudando ou a gente a gente ajudando eles. É que eu mas trabalhando lá. É. Se eu preciso preciso pensar nas pessoas que que deveram ir para a gente vai trabalhar lá o que precisa ser feito, vai ter todo esse trabalho mais mais técnico pra gente ter todos esses perfis, que é o que a gente vai passar agora,  
   
 

### 00:18:51

   
**Amanda Martins Castanheira:** eh, rapidão com vocês, rapidão. Tá, entendi. Tá bom. que basicamente a gente tem first slower, popup e reestruturação. Acho que são essas três coisas. E aí o topup ele até poderia vir com um conceito de reestruturação também, mas eu vou separar ele para não confundir a cabeça aqui. Então dentro desses três grupos, a gente tem com ou sem cartão, que pouco não importa, porque com ou sem cartão, ele tem que ter uma CCB mãe. Então o cartão dá um zoom aí para ele não vai influenciar em que tipo de contrato a pessoa vai ter. Ele sempre vai ter uma CCD mãe, independente do produto de cartão de crédito. Vai ali no tá no que eu diminui aqui. Esses grupos a gente tem ouro e não ouro. Uhum. Então são três grandes grupos. First slow and top e reestruturação. Eu vou abstrair o cartão de crédito que todo mundo vai ter que sair com o mesmo contrato. A única diferença é que quem quiser o cartão tem que sair com o contrato de cartão.  
   
 

### 00:20:08

   
**Amanda Martins Castanheira:** Resto é tudo igual. Eh, e dentro desses três grupos, a gente tem ouro e não ouro. Quando a gente fala em perfil ouro, a gente tá falando no perfil que tá mais avançado. Ele já tá dentro da esteira atual com CCB mãe, mas só para quem tem cartão. Aí, tem que ajustar. A gente precisa ajustar pros outros. Todo mundo que entrar e der o outro da esteira nova. Ele também vai estar pronto, fazendo, vai tá fazendo, né? Ele vai conseguir a CCB mãe e vai conseguir também ter um cartão. Então, talvez muito em breve o perfil ouro ele passe de para passar na esteira atual e ele já vá pra esteira nova com cartão e com seu ceremônia. Isso a gente já aí a gente zera aqui e passa para lá 3,5% dos leitads, mas em P3 a gente vai pôr todo mundo, entendeu? Mas a gente não tem nada de cartão aqui na esteira nova. Tá pronto. Vamos testar hoje. Cartão na esteira nova. Aham.  
   
 

### 00:21:09

   
**Amanda Martins Castanheira:** Vocês fizeram metade do trabalho. Mais a metade. Vaiar, né? Amém. Deus abençoe. Mas tá pronto. Então isso é first llower. E aí os outros perfis a gente tem toda aquela galera, IQ, vistoria, garantidor, eh renda, tudo que é fora do perfil ouro. E o que a gente combinou aqui é não vamos falar de percentuais e rollout, a gente vai mandar ver todo mundo dentro da esteira, dentro da esteira atual. E aí, pela sugestão do Aurélio, é como tão todos mapeados, a gente vê o que é mais fácil e o que é mais difícil. O que for mais fácil, a gente já vai mandando ver, já vai habilitando dentro da esteira, a gente deixa os mais difíceis para para depois. Eh, aí começa o top. E a parte de e o top é a mesma coisa, né? Porque é ouro e não ouro. Acho que o desafio do top aqui é precisamos ter uma política que ela seja o mais flexível possível, porque como é um cliente que ele já está dentro de casa e se ele vai tomar um top, ele está adinente, nós deveríamos pedir mínimo possível para ele.  
   
 

### 00:22:29

   
**Amanda Martins Castanheira:** Por que que eu vou comprovar renda, vistoria? Isso. Ele devia ser um conversa hoje à tarde. Ele deveria ser um perfil ouro. Aí, Amanda, se for um perfil ouro, acho que facilita muito o trabalho. É isso. Sim. Que é só tá com CCD mãe entrando na manda e que o top seja perfil ouro. É, não tem nada de pedido. A única coisa do top que a gente vai precisar tomar cuidado é que tem o top aditivo e tem o top e reestruturação. Eu tô usando os nomes atuais, tá? Não sei se a gente vai manter isso. A gente tava focando mais no aditivo agora e reestruturação no pós o top aditivo ele é sempre uma CCB filhote nova. Uhum. Então se o cliente tem um contrato, ele vai ficar com dois. Se o cliente tem dois, ele vai ficar com três. Se ele tem três, ele vai ficar com quatro. Eu vou sempre somando. Eu vou colocando mais um contrato embaixo da CCB.  
   
 

### 00:23:20

   
**Amanda Martins Castanheira:** Mãe. Uhum. Qual que é o ponto do aditivo? Ele compromete mais renda. Por quê? Porque eu não mexo na estrutura de parcela do cliente que já existe. Então, toda vez que eu tenho um top aditivo, eu não alongo o prazo da operação que já tá dentro de casa. Então, é mais uma parcela para aquele cliente pagar naquele mês. Então, a renda dele ela comprime. Uhum. Tem clientes que a gente vai conseguir fazer isso ou tem clientes que não. Acho que quando a resposta for não, e aí é uma análise de de motor, tem o topup e reestruturação. O que que o topup reestruturação faz? Ele pega toda a sua dívida, ele te dá um novo plano de parcela, ele alonga as parcelas, ele aonga o prazo, ele aonga o prazo. Então, o que você vai pegar, pagar no mês, pode ser que seja igual ou menor ao que você paga hoje, mesmo você pegando um contrato novo. Isso compromete menos a sua renda. Então você pode pegar mais dinheiro, acreditas?  
   
 

### 00:24:28

   
**Amanda Martins Castanheira:** É bom. Ao invés do cara pegar um top de cinco, ele pega um de sete. Então a gente também tem que ter essa estrutura, que é o quê? Ao invés de eu ter ah, uma CCD, vou ficar com duas, duas CCBs, vou ficar com três. Não, se eu tenho uma, eu vou ficar com uma. Se eu tenho duas, eu vou ficar com uma. Se eu tenho três, eu vou ficar com uma. O reestruturação sempre vai matar os contratos que estão embaixo da CCD mãe, tomando o cuidado para não liquidar CCB de cartão de crédito. CCB vinculado a cartão de crédito, não existe estrutura de reestruturação. É sempre aditivo. Você não posso alterar a data desse cara? Aditivo, né? Não deveria. Aliás, a gente não deveria assim, se no processo de alteração de data, por exemplo, não poderia pegar aí tudo bem aí tudo bem que até que entre aspas é até mais interessante pra gente, porque se eu tiver SCBs de top, de auto e de cartão em datas diferentes pra gente é interessante que que o boleto seja um aí tudo bem.  
   
 

### 00:25:33

   
**Amanda Martins Castanheira:** Agora, se o cara pede um topup e e reestruturação, a gente não deveria colocar as dívidas de cartão dentro desse top. Elas deveriam ficar sempre separadas. Gabi, o ftil ele é o fertilan quando eu peço um cartão, ele vai ser uma filhote. Não, são contrário. É uma filhote. Mas é uma só com com os dois juntos, o fchilot e o cartão. O cartão é um contrato separado. O cartão. Então é um fila e um cartão. Então são dois filhotes. Não, o cartão não é filhote. O cartão é o quê? É um contrato. Eles só viram acess dele se ele não pagar a fatura. Ah, é verdade. Tá bom. Uma coisa que você falou isso aí, eu fi, eu fiquei com medo, eu não tô com medo. Mas você falou agora para não tomar cuidado para não liquidar o cartão. Mas como assim então? Sim, porque se ele não pagar na fatura, a gente vai cuidar uma filhote.  
   
 

### 00:26:23

   
**Amanda Martins Castanheira:** Só que é uma receber filhote de cartão, certo? Então ele vai ter uma de alto, 100% alto e uma de cartão. Se fizer uma reestruturação, eu tenho que matar. Exato. Tenho que matar. Faço uma reestruturação. Eu pego a de alta de first row, reestruturo ela e crio uma nova. A de cartão que ficada a partir de não c\*\*\*\* de cartura, ela tem que ficar lá certinha. Se tiver uma segunda, uma terceira de cartão, elas tem que ficar todas láinhas lá. Só que tem jeito. Exato. Ficou na Gabin você sempre que sempre. Nossa, eu tenho as duas fotos já da los todo cliente que pegar um auto equity com cartão, no dia um da operação dele, ele vai sair com esses três instrumentos só. Ele vai sair pelo contrato de cartão, ele vai sair por uma CCB de mãe e ele vai sair por uma filhote de first low. O contrato do cartão não é filho desse, ele não faz parte dessa família. Outra família.  
   
 

### 00:27:26

   
**Amanda Martins Castanheira:** O cliente ele vai assinar isso, isso e isso, tá? Uhum. Aí esse cliente pediu um topup. Ele vai ter um topup aqui. Estruturas. Ah, suponhamos que é um adjetivo, tá? Ele tem dois filhos agora. Ele tem o top aditivo e tem o Topap filhote first. Tá aí esse cliente agora ele não pagou a fatura do cartão. Não paguei a fatura do meu cartão. Isso aqui é nossa rece aqui também é nossa receber. Ele tá com três filhos. Aí ele fala: "Quero um topup, tá com cartãozinho lá funcionando. Eu quero pegar mais um top." Só que aí esse popup agora que ele vai pegar é reestruturação, tá? pegar CV. Hum. Essa CCB vai matar esses dois tráos. O do cartão essa lógica é difícil. Isso vai ter que tá tudo no sistema, tá? O sistema vai ter que chamar CCB mãe, ver quais contratos estão embaixo dela, ver que tipo de popup é.  
   
 

### 00:29:21

   
**Amanda Martins Castanheira:** Se for aditivo, ele soma. Se for reestruturação, ele vai matar as CCDs que não estão vinculadas ao cartão. E vai ter uma e essa e essa CCB sistemicamente, ela tem uma marcação diferente. A gente sabe que ela liquidou a fatura do cartão, certo? Aí você deixa ela aqui, tá bom? Aí o cliente não pagou de novo o contrato do cartão. p\*\*\*, não paguei. Ele vai ter outra dessa. Vai ter outra CCB, PO, cartão. E aí a lógica do top é sempre a mesma. Se ele pegar outro topo de reestruturação, aí ele vai nascer aqui. Nasceu aqui top reestruturação. Aí entendi. Por isso que eu defendo que a complexidade não tá naadecidade tá após estatura de Aí aqui ele tem duas CCBs do cartão, uma CCB reestruturação. quer pegar uma receber CCB aditivo e não tem limite também, né, de CCB FIT, aí ela vai somar, aí ele fica com essas três, com essas quatro de renda que vai est na entendeu ô Gabi, uma coisa que a gente, não sei se a gente já já pensou, mas é assim, a pessoa tem duas receber filhote de cartão de tá pagando ali.  
   
 

### 00:30:44

   
**Amanda Martins Castanheira:** Uhum. Eh, pode ter duas ativas, mas e aí? Se ela quiser, ela não a gente não vai oferecer talvez uma opção de de ela resporar. Então isso aí é um ponto sensível. A gente tá tentando convencer a Camila, porque como ela é uma CCB que ela originou de um cartão, Camila tem medo da gente reestruturar e de repente passar uma mensagem errada pro Banco Central do tipo: "Ah, você falou pro seu cliente que não tinha rotativo, que a taxa era mais baixa, pã". Aí você foi impacotou duas CCBs que vieram do cartão, sei lá, aumentou a taxa da dele, colocou um prazo mais alto, aí acabou que virou um rotativo. Então ela tá ela tá com medo. Então no primeiro momento a gente segue assim, segue vários. É, mas aí essas regrinhas aqui, Gui, isso tudo tem que ser parâmetro. A qualquer momento a gente pode falar: "p\*\*\*, agora eu vou matar essas aqui, vou reestruturar". Então não pode ser nada fixo, é tudo parametrizado. Beleza.  
   
 

### 00:31:47

   
**Amanda Martins Castanheira:** E tem um ponto que eu queria aproveitar também, tava falando aqui com o Natan, a gente tem além das alterações do lado de contracts, eh, tem alguns ajustes que precisam fazer no banquinho também para que é que daí é o iners que ele falou, é que a gente tinha começado a conversar eh de fazer iners do lado do banquinho para para fazer essas adaptações, mas eh pela pelas outras entregas que a gente tem que fazer encontra Eu acho que a gente não consegue cumprir o prazo. Talvez a gente precisaria ou do apoio do do time do banquinho para puxar ou do do inerce de de alguém de vocês também para ajudar a gente a puxar esse essa parte do lado do banquinho. Vocês que vão falar pra gente com esse cronograma reverso aí. Vamos ver se a gente consegue fazer isso entre hoje e amanhã dia quintah quarta qu é amanhã a gente já tinha que marcar o que a gente tinha combinado ontem. A gente já fica fazendo uma conversa mais técnica. É, eu acho que entre hoje e quinta, quinta-feira nós deveríamos sentar. Uhum. Quinta à tarde é porque tem gente que vai embora, né? Quinta até a hora do almoço.  
   
 

### 00:32:58

   
**Amanda Martins Castanheira:** E vocês mostram pra gente: "Olha, Gabi, o seguinte, pra gente chegar final de junho, com tudo isso que a gente conversou dentro dessa sala, eu preciso de X pessoas aqui. A Amanda precisa de X pessoas lá, o time do cartão, consigo deslocar X pessoas para cá." E aí a gente entra num consenso de quem vai fazer o quê. Uhum. Uhum. Aí eu puxo uma perspectiva bem. Beleza. E aí, Gui? Todos esses casos de uso, eles precisam estar suportados em cont. E aí eu vou pedir para você ser o o dono desses casos de uso. Eles são seu. Você vai tomar isso aqui no café da manhã, almoço e jantar. Por isso que você tá fazendo vários desenhos para você entender bem. você é o dono desses campos de luz, o contro que você tem que suportar e a gente vai fazer todas as alterações dentro da esteira de autoecity para te dar tudo que você precisa para poder fazer isso aqui funcionar. Aí o que o En falou é vai ser muito para top, viu?  
   
 

### 00:34:19

   
**Amanda Martins Castanheira:** Ah, no B tem é o o Natã, ele tem relacionado já às atividades, mas tem bastante coisa aí. Acho que esse ponto talvez a gente depois a gente alinha também, né? Mas vai precisar e aí no ponto de vista técnico, a gente vai precisar ver mapear que tipo de ajuste a gente vai precisar fazer na lápida. Uhum. Para adicionar alguma informação, para suportar algum perfil que talvez pra gente já antecipar esse processo também, tá? Tem um ponto aqui que eu não comentei, todo mundo sabe, mas só para morrer de certeza. Toda CCB, ela tem um aditivo junto, tá? A CCB de top, tanto do cartão quanto do top, seja ele aditivo ou reestruturação, ela tem um irmão Siames. Siam que fala gêmeo é ou o irmão gêmeo é exagerci a mesa. Tá grudado, não, eles não podem se separar. O aditivo ele adita. ACB mãe, tá? Tá, tem que tá vinculado a isso. Vinculado. A CCB mãe, ela não muda, certo?  
   
 

### 00:35:37

   
**Amanda Martins Castanheira:** Você vai deixar ela aqui quietinha dentro da BS da SCD. Deixa ela lá. Gravou a mensa. Só aqui. Você não vai mexer em nada. Toda vez que você tiver uma CCB filhote, seja do cartão ou seja para um top aditivo ou reestruturação, tá? Sempre tem um contrato de aditivo que sai junto com a CCB. Por você adita a CCB mãe, certo? Que é o clon que você tá falando, tá bom? Exatamente. Então é um parzinho. Toda CCB sai com parzinho. falar de reestruturação de contrato, a gente vai ter que sentar com a Camila. Uhum. Falar, Camila, que tipo de aditivo eu uso para reestruturar uma CCB que está vinculada a uma CCB mãe? Porque hoje o aditivo ele é de valor, prazo e acho que taxa. Ele muda esses três parâmetros. Se tiver mais alguma coisa de reestruturação, não sei. Aí a gente tem que sentar com a Camila. Eu vou ter que ir pro próximo também, mas deu para deu para entender. Posso apagar? Não, tirou tirar daqui 26. 26. Tá banheiro. Tá bom. Obrigada. Obrigada pessoal. Pronto. Pode. Obrigado para ninguém nosso plano. Obrigadia, né? Cara, tem umas palavras que som, mas eu acho que gente, a gente tem coisas que a gente precisa consertar  
   
 

### A transcrição foi encerrada após 00:38:13

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
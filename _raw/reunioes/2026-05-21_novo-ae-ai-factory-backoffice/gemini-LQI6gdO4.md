# ð Observações  

 mai. 21, 2026

## Novo AE \<\> AI Factory Backoffice

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br)

Anexos [Novo AE \<\> AI Factory Backoffice](https://calendar.google.com/calendar/event?eid=M3FxbG8wNWFyb3NnbzdvOG1xMHA3M29icW8gdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?usp=drive_web&tab=t.4k5bjbv35b6e) 

  
  

### Resumo

Revisão da arquitetura de modernização, implementação de inteligência artificial e integração entre times de operações financeiras.  
  
**Modernização e Arquitetura IA**  
O plano visa converter 90% dos leads para a nova arquitetura até o final do ano. Agentes de inteligência artificial automatizam análises documentais e de crédito reduzindo intervenção humana.  
  
**Otimização Operacional e Integração**  
Automação da gestão de débitos veiculares e rastreadores visa reduzir desistências de lojistas. A colaboração interequipes deve evitar duplicação de trabalho e alinhar regras de negócio.  
  
**Governança e Documentação**  
Equipes centralizarão a documentação da arquitetura no Confluence para garantir o reuso de soluções. Ficou decidido o compartilhamento obrigatório da documentação técnica entre as equipes.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Colod\] Criar pagina Confluence: Criar uma pagina no Confluence sobre o portal de operacoes e compartilhar o link com a Maria.
  - \[O grupo\] Compartilhar documentacao arquitetura: Compartilhar a pagina do Confluence que contem explicacoes sobre a arquitetura e os agentes.
  - \[O grupo\] Analisar componentes BFOP: Realizar exercicio de comparacao para identificar quais componentes de BFOP podem ser reutilizados pelos agentes.
  - \[Tatiana Nogueira\] Adicionar Maria reuniao: Incluir a Maria na reuniao recorrente de Core Components para alinhamento de pautas.

  
  

### Detalhes

  - **Contexto da Estratégia de Modernização**: Tatiana Nogueira apresentou o plano de modernização, com o objetivo de ter 90% dos leads de auto-equity na nova arquitetura até o final do ano ([00:00:00](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.hcs8grhqjfpx)). O foco atual é testar a estrutura com diferentes perfis de leads, tendo iniciado com o perfil "ouro" no primeiro trimestre (Q1) devido à menor fricção ([00:01:11](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.udqh6ph0i542)). Para permitir essa expansão sem prejudicar a originação, implementou-se um fluxo de fallback que redireciona leads com problemas para a esteira atual, garantindo que o cliente não seja descartado ([00:02:20](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.dunerqk4zgvs)).
  - **Portal de Operações e Decisões Assistidas**: Está sendo desenvolvido um novo Portal de Operações e um sistema de "decisões assistidas" (tarefador) para apoiar o time de formalização nas análises manuais, como vistorias e comprovações de renda e residência. Tatiana Nogueira ressaltou que esse portal está sendo construído com baixo esforço de desenvolvimento, pois a estratégia de longo prazo é automatizar essas funções por meio de agentes de inteligência artificial, minimizando a intervenção humana ([00:07:24](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.fo8n5hqtxrz3)) ([00:09:39](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.rmteh25e7bv7)).
  - **Arquitetura dos Agentes de Inteligência Artificial**: O sistema opera com um agente orquestrador que fornece contexto e aciona os agentes específicos necessários para o refluxo ou reanálise do lead ([00:12:15](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.lfl58f1vswkv)). Os agentes de documentoscopia, divididos em três partes (análise de Carteira Nacional de Habilitação, comprovante de residência e validação de fraude), extraem dados automaticamente e realizam checagens, incluindo casos de documentos em nome de terceiros ([00:13:23](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.iqyaasp2pmcu)).
  - **Ferramentas e Infraestrutura de Dados**: Foram criadas ferramentas auxiliares para fornecer inputs aos agentes, incluindo a varredura de dados de leads vindos do portal, serviços de geolocalização para unidades físicas e processamento de dados de inspeção ([00:16:01](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.4uh89aewv0ow)). O time está desenvolvendo a ferramenta de inspeção para integrar dados da "Autovist", persistindo fotos e metadados de geolocalização e horário, visando superar a falta de análises automatizadas completas pelos fornecedores terceirizados ([00:17:17](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.v5eaz952v669)).
  - **Processamento de Decisões e Confiabilidade**: O sistema gera um score de análise e um nível de confiança baseado nos dados extraídos ([00:21:08](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.bx6guoriou0t)). O modelo de decisão avalia os pareceres individuais dos agentes; se um agente, como o de Carteira Nacional de Habilitação, retorna uma zona cinzenta ("grey zone"), o sistema pondera os resultados dos outros agentes para decidir se a operação deve ser flexibilizada ou transbordada para análise humana ([00:22:30](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.48gf91oh6rt5)). Um agente final ("scribe") é responsável por registrar o dossiê para fins de auditoria ([00:23:46](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.5h9dcv3cs3mu)).
  - **Gestão de Débitos Veiculares e Rastreadores**: O time pretende automatizar a gestão de débitos veiculares, pois o processo atual é manual, ineficiente e causa alta desistência dos logistas ([00:26:20](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.5bm3a75hwdzx)). A estratégia inclui incorporar o resumo de débitos diretamente na experiência do usuário e facilitar a liquidação através de API, evitando que o logista precise descapitalizar-se ([00:27:36](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.tjj0pywoopne)) ([00:30:05](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.bkx9tmi6xt25)). O fluxo de solicitação e instalação de rastreadores para perfis de alto risco também está em processo de automatização ([00:26:20](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.5bm3a75hwdzx)).
  - **Planejamento para o Terceiro Trimestre (Q3) e Integração**: O planejamento para o Q3 contempla a inclusão de perfis de débito e não-proprietários, além da meta de integrar agentes de inteligência artificial para otimizar o autosserviço ([00:08:37](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.8sqa52eh9d1o)). Tatiana Nogueira enfatizou a importância de evitar a duplicação de trabalho entre as equipes de auto-equity e auto-fin, sugerindo uma colaboração contínua nas reuniões de componentes principais para alinhar a política técnica e as regras de negócio ([00:10:49](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.fjxscwd9mthj)) ([00:32:39](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.5tlwyhjnqxs2)).
  - **Governança e Próximos Passos de Colaboração**: Ficou decidido que as equipes compartilharão a documentação da arquitetura dos agentes, inputs e fluxos no Confluence para garantir o reuso de soluções e padronização ([00:34:59](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.j4zfrsaz64jl)). Tatiana Nogueira expressou descontentamento com a dependência de conexões externas instáveis e reforçou a necessidade de desenvolver soluções internas robustas, com discussões futuras previstas sobre a implementação de biometria ([00:37:35](https://docs.google.com/document/d/1MQri-l3ehtMrzsd3cBLuKi0y86E5_Lee7DxLQI6gdO4/edit?ouid=108913238464406425154#heading=h.mihlac2d84fu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Ace1zRYyvs8fUGSVTmzVDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 21 de mai. de 2026

## Novo AE \<\> AI Factory Backoffice - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** Tá bom. É, mas daí assim, Mar, só para eu te dando o contexto, enquanto você vai abrindo o material, seria ouvir você mesmo, tá? Mas eu queria compartilhar com você eh o que que a gente tá fazendo, em qual momento que a gente tá, eh, e ver como que a gente se conecta. Basicamente é isso, tá? E quando, como, né? Eh, é, é essa conversa. Tive um papo já com o Decker, né? E não tive nenhum com você. Então, e aí não sei se tem que puxar com a Mari também, né? Então, é, é isso daí. Acho que vale a pena só te dar meu contexto antes de você apresentar. Que que você acha do que? Eu acho que sim. Eu tive até uma conversa com o Ronaldo na sexta passada sobre eh até onde que ele também se encaixa em cor components. A gente viu que tem coisa que tem muita sinergia arquitetura. Então me dá um banho de loja que acho que vai ajudar, tá? Tem um slide aqui que é meio resuminho da nossa estratégia que eu vou deixa eu compartilhar a tela já que estamos aqui, né? Boa.  
   
 

### 00:01:11

   
**Tatiana Nogueira:** Bom, eh, aqui a gente quebrou mais de forma macro, tá? O que, qual que é o nosso planejamento nesse ano, mas a gente tem o objetivo de até o final do ano 90% dos lead de autoecity estarem na nova arquitetura. E aí agora a gente não tá preocupado com esse volume, a gente tá preocupado em trazer um pouquinho de cada perfil de leads nessa nova arquitetura para ver se ela tá funcionando. Então, um a gente tem a missão de não impactar originação também. Então, a gente vai ficar Q2 e Q3 convivendo com as duas esteiras, né, o que não é muito bom, mas a gente vai ficar com isso por um tempo. Então, no primeiro quter, eh, o que a gente fez foi implantar essa nova arquitetura para leades com perfil ouro, que são aqueles leads com menor fricção. Então, eles não precisam de várias etapas ali de vistoria, renda, residência. Então, simplificou o nosso desenvolvimento aqui e já tava integrado em BSP Contracts, né? Então a gente escolheu o perfil mais simples ali pra gente desenvolver. Então, é essa primeira caixinha de eh componentes, né, que a gente criou na na experiência pro perfil ouro. Eh, a gente não tava preocupada eh em perder esses leads.  
   
 

### 00:02:20

   
**Tatiana Nogueira:** Então, como a gente colocou só 1% dos leads PQ, qualquer lead que deu problema ali, deu grayzone, deu refluxo, deu qualquer coisa, não é perfil ouro, porque a gente faz um pré-filtro para saber se ele tem mais chance de ser perfil ouro. qualquer um desses cenários a gente tava descartando e aí existia só o portal de operações pro time de CX visualizar ali eh quem era aquele cliente caso ele ligasse e soubesse e e conseguisse atender ele, conseguisse, tipo, direcionando para esteira eh atual, tá? Agora em Q2 eh a gente começa a avançar em novos perfis, tá? Então eh a gente quer trazer novos perfis, um pouquinho de cada novo perfil para testar essa arquitetura. Eh, mas antes disso, o que que a gente fez que tá mais para baixo? A terceira caixinha, esse fluxo de fallback. Então, pra gente conseguir trazer um pouquinho mais de leads, a gente criou um fluxo que ao invés de eu sair descartando quem deu algum problema, eu direciono para esteira atual. Então o cliente nem percebe, ele tá lá na experiência, a gente fala: "Eh, tivemos um problema, estamos te redirecionando, tipo isso." E aí já joga ele pra tela do loading de crédito na experiência atual,  
   
 

### 00:03:29

   
**Tatiana Nogueira:** então para reduzir as chances de perder esse cliente. Então, com isso a gente fica tranquilo em começar a expandir esse público. E aí é o que a gente está fazendo agora. Então, agora a gente eh tá, o time do Lucas tá desenvolvendo componente de vistoria do guia, a parte de renda e residência. Bom dia. Não tem problema, estamos gravando, então depois Não, não é que depois vocês podem pegar também. Não tem problema. Eh, então a gente tá bem nesse momento de ir eh ir criando esses novos componentes para testar mais um pouquinho deles. Eh, junto com isso, o que que a gente fez? Que é a caixinha lá embaixo, cartão de crédito. Desculpa, a gente tá sem adaptador, se tu conseguir projetar, porque eu acho que o teu computador projeta, né, Carol? É, é, mas eu acho que eu tenho tava sonando. Eu nem coloquei. Deixa eu ver se tá aqui. É, já tá a tela lógico. Aqui, ó. Ela tá apresentando na Vamos ver se vai funcionar, mas vamos ver se vai funcionar meu adaptador. Pode ser. Eh, então, eh, aí no meio desse caminho que a gente estava trazendo novos componentes, a gente falou: "Não, vamos trazer cartão de crédito porque tem uma meta de todo mundo eh ter todo mundo de perfil ouro, mas não, mentira, todo mundo ter cartão de crédito até o final de Q2 em auto". Então,  
   
 

### 00:04:59

   
**Tatiana Nogueira:** como a gente já tá pegando um percentualzinho de cada lead, a gente já implantou essa semana sido, quem já tá na nova já tá sendo, já tá com essaidade do Isso. A partir da semana que vem a gente tá pronto, mas não implantou ainda, né? Eh, que que eu faço para dar sinal? Tem que apertar o controle, alguma coisa. Vê se pode ser outro. Isso. Você acho que ele disse negócio é ruim, né? Vê se vê se é algum treco desse da televisão. É, por favor. Porque minha tela tá piscando aqui. Reconhecendo outra. Ah, deixa entrar, mudar a entrada. Pera aí. Controle que não tá funcionando. Não, não. Tá vendo que tá cinza do se você botar pr pra esquerda se vai. Eu tava pensando em fazer esse screen, mas aperta desse aí então de novo para ver se vai que eu mudei a entrada aqui. Eu não sei seor quer tentar no C. É porque minha tela tá piscando. É sempre um problema compartilhar tela lá no México. Cara, exramente. Você está no mesmo Wi-Fi que a TV.  
   
 

### 00:06:23

   
**Tatiana Nogueira:** Você só escolher a TV. Tudo bem. Vai. Eu vou mostrando aqui, ó. Estamos em P. Eu acho que essa tem também, mas não tem, ó. Mas aí seguindo então, gente, eu tô dando só o contexto aqui do do como a gente tá seguindo. Acho que eh o André e a Éca também, talvez o Dani não esteja muito, mas eh na estratégia de modernização a gente tá preocupado em trazer um pouquinho de cada perfil paraa nova arquitetura, tá? Então hoje a gente já tem lidos com perfil ouro, que é com menor fricção nessa nova arquitetura. Só dá 1% dos dá até menos. Eh, e aí a gente, eu tava contando pra Maria o que que a gente tá fazendo agora. Então, a gente tá trazendo componente de vistoria, renda e residência para aumentar esse pouquinho de cada eh, grupo. Junto com isso, a gente fez um fluxo de callback. Então, para eu não perder esses leads, se ele dá algum problema na esteira nova, eu direciono ele pra esteira atual. Então, não, tela. Ah, você tinha. Obrigado. Quer passar o documento para Não, ela tá na compartilhar.  
   
 

### 00:07:24

   
**Tatiana Nogueira:** Obrigada. Obrigada, Érica. Eh, então, junto com isso, a gente criou esse fluxo de fallback para ficar tranquilo em trazer um pouquinho mais de novas superfícies e não impactar a originação não perder elites. Teve essa meta aí de cartão de crédito, de todo mundo nasceu cartão de crédito até Q2. Então, a gente também trouxe essa essa feature, eh, e aí também tem um time de eh de estruturação e reestruturação trazendo top. Eh, o único que eu não citei é esse bloquinho aqui de portal de operações decisões assistidas. O que que é isso? É o novo MDO e o novo tarefador. Em outras palavras, a gente tá já trazendo essa estrutura agora em Q2 pro time de formalização. Para quê? Para ele poder continuar, aí que começa a entrar, para ele continuar atuando ali nas análises manuais de de uma vistoria da comprovação de renda e residência. Só que a gente tem um plano de futuro disso ser automatizado e aí que entram os agentes. O que que vocês estão fazendo? Já dá para gente aproveitar alguma coisa? Eh, a gente já tem algumas eh o Lucas, o Gui já estão avançando algum alguns temas de com o próprio fornecedor ali, mas será que não temos algo interno aqui?  
   
 

### 00:08:37

   
**Tatiana Nogueira:** E aí eu tô totalmente por fora. Enfim, que eu já ouvi falar que vocês estavam fazendo um de vistoria. Esse seria um ganho muito grande, porque a jornada de vistoria hoje com os com os contratos que a gente tem por fora, ela definitivamente não é ideal. AC pode falar bastante dessa jornada. É. E aí, só para finalizar aqui, para passar a palavra pra Maria. E aí em Q3 a gente vai trazer outros perfis também, que é débito e que não donos para parcerias também, provavelmente Q3, tá? Não sei se vai conseguir em Q2. Eh, e aí fechamos os perfis ali que a gente tem que trazer paraa nova arquitetura. Eh, e aí vem a missão de trazer os agentes, de se conectar aos agentes de A. Eu gostaria de fazer em Q2, mas se não der vai Q3. Por quê? A gente tá falando aqui de de focar em uma jornada de autosserviço. Para mim, eh, hoje o autosserviço é nem 1%. Como é que eu vou fazer a mágica desse autosserviço aumentar? A gente tá pensando em algumas melhorias de experiência aqui que a gente já tá fazendo. A hub que a gente vai criar que não tá ah, tá aqui no Q2, né?  
   
 

### 00:09:39

   
**Tatiana Nogueira:** Que a gente tá criando aqui em Q2 também. a hub, a gente tá criando um formato pro cliente ter visibilidade da etapa que ele tá e direcionar ele paraa ação que ele tem que fazer e poder tratar um refluxo de alos serviço, que são dores hoje. Então vai melhorar sim esse autoserviço, mas eu não vou chegar no 100%, né? Eh, então eu aposto muito nos agentes de Ajudando a gente aqui, os do Decker ali, ajudando a convencer o cliente, tirar dúvida, atuar em refluxo, mas também tem essa parte de automação que eu entendo que sejam os agentes do de backfice, eh, e aí, eh, ainda assim a gente entende que vai ter um percentual de leitades que vai precisar de um contato humano. Então a gente também vai priorizar o desenvolvimento do portal de operações e esse decisões assistidas que o tarequador pro time de crédito e pro time comercial, mas é a última coisa porque a gente espera que isso seja para um percentual mínimo. E eu acho que vai ser muito, por mais que quando for ter humano, a IA vai ter dado um parecer, é mais o humano refutar a Iá e entender do que necessariamente ele ter que fazer tudo. a gente tava discutindo muito que não precisa, não deveria ser que nem é o é hoje, sabe?  
   
 

### 00:10:49

   
**Tatiana Nogueira:** Executar tudo novamente. Mas uma uma mistura dele. Sim. E aí, só para fechar assim, a gente tá criando essa estrutura de portal de operações, decisões assistidas, mas a gente tá criando com baixo esforço. A gente tá sempre focando nisso, por quê? É um portal que a gente tá criando para humanos. Eh, então não faz sentido, se a gente tá caminhando para não ter humanos, né? Eh, eu não posso ter um grande esforço nesse desenvolvimento, tá? Então se você falar para mim, Tati, não precisa desenvolver nada pro já tem os agentes maravilhosos, ou vai, consigo reduzir seu desenvolvimento e tanto, né? Então já daria pra gente ir aproveitando. Então queria entender o que que vocês estão falando, fazendo aí do lado do backoffice. Eu acho que tem muita coisa que tem sinergia, tá? mesmo assim, eh, basicamente o que a gente fez, o processo de formalização, ele tem a as etapas muito parecidas com a etapa que acontece em autoepit, autofim, aqui é a aqui é autofim, tá? Mas eles têm 80% de sinergia. A diferença entre um e outro é que, tipo, tem mais débitos em autoegos, tem as quitações dos débitos que não tem autofim, mas a gente quer incorporar em alto fim para tirar a aflição com o lista e e o IK aí é coisa nova que realmente que também tá na Então de repente débito IQ que eu tô deixando para Q3 vai simplificar a minha entrega.  
   
 

### 00:12:15

   
**Tatiana Nogueira:** Daí o que que acontece, né? Ah, como que como que funciona o nosso os nossos agentes? Nós temos um agente orquestrador, ele é responsável por dar contexto e chamar os agentes necessários quando vai tendo refluxo, reanálise, coisa do tipo. Então, de início, se é um lead novo, ele chama todos. Ou eh se não for, é um lead que tá vindo só que é é reincidente, p\*\*\*, só preciso dar vistoria, faço só vistoria. ou preciso só da não sei. Ah, o orquestrador já faz. Tá bom. Não tem ninguém aqui. Não sei se o André vai saber responder, porque a gente tem um orquestrador também, né? Aí a gente tem que pensar como esses orquestradores vão conviver. O cada etapa do orquestrador, ele tem lá uns parâmetros que ele define qual é o próximo coisa que ele vai chamar, o que quais são os sinais que ele vai dar. Então, provavelmente ele vai ter um sinal que é chama o agente e fica esperando a resposta do agente. E aí isso é parametrizado, imagina. E aí é só combinar que que vai responder na hora que cadastrar o o o componente no orquestrador, ele vai receber isso.  
   
 

### 00:13:23

   
**Tatiana Nogueira:** Is boa. Aí nós temos o agente dois que é de documentoscopia. Eh, esse agente dois ele é quebrado em três. Quais que são eles, né? O de CNH. Então a gente a gente sabe que tem também de documentoscopia lá no time de componentes. A diferença aqui é que ele extrai todos os dados. Então ele já extrai e já e já preenche. Então ele tem essa capacidade, faz a análise do documento, dá um double check na questão de fraudes. A gente sabe que tem um berfow que faz isso. A gente tá começando até testar nossas próprias vertentes versus o BRFO. Legal. Porque no futuro tem espaço para, dependendo do risco, não precisar ter um um terceiro menos custo, uma vez que a gente tá tendo os mesmos resultados. Então a gente passa o documento fraudado que o BR falou pegou, a gente passa no nosso estampos resultados super similares. A única coisa que esse ainda não tá bom identificar as cores vermelhas da identidade. A gente vai ter que colocar um outro elemento computacional em conjunto, mas por enquanto a gente optou por não fazer isso porque tem um berflow de retaguarda. Sim. Aí a gente dividiu o de comprovante de residência em dois.  
   
 

### 00:14:33

   
**Tatiana Nogueira:** Ele analisa o comprovante de residência, eh, extrai os dados e faz a validação de fraude, residência, de residência. Então, ele já dá o parecer também. Ah, uma vez que ele faz isso, indivídu dois porque tem em nome de terceiros e tem nome e tem comprovante nominal. Por quê? A gente tá querendo tirar ficção de que se foi nomes terceiros da double check um judo a nome do pai da Tati, beleza, eu tenho confiança, vou seguir hoje. O que que acontece? Se é em nome de terceiros, pendencia e pede um documento atualizado. A gente quer tirar esse negócio, do pai da mãe, dá para pegar pelo documento já, né? Aí a gente já pega com a informação do CNH, porque eu retirei a a afiliação, cruzo com alguns dados do crivel e daí vai gerando esse parecer extra. Então o dois ele é um, mas eles são três auxiliares. Mas se o o endereço tiver diferente do que já foi cadastrado antes, ele altera? Ele dá o quê? Aí a gente vai alterar na na ficha. Legal. É, é porque a gente tava tendo uma, a gente tava analisando o a o nosso fluxo dentro de CJ Tools e aí a gente tava falando sobre uma visão digital, endereço se o comprovante fosse diferente, mas se ele fizer isso pra gente já não precis já prática, ou seja, a gente pode deixar aquela movimentação de maior fricção porque ela vai acontecer tão pouco que a gente não precisa se estressar ex.  
   
 

### 00:16:01

   
**Tatiana Nogueira:** Aí o o três é o do crio, que a gente até mudou o nome para inteligência para não confundir com o crio mesmo em si. Ah, aí só para um contexto, né? Esses são os agentes, mas a gente tem as tours que geram os inputs pros agentes. Então nós construímos algumas tools. Quais são elas? A primeira é a de pegar todos os documentos daquele cliente e as informações do lead. Pega do WhatsApp. Se ele mandar no WhatsApp. Por enquanto a gente tá pegando, como é só o tofim, a gente tá pegando do portal. Então a gente criou essa tu que faz a varredura de todos os dados do cliente documentos para mandar pro pros gemais. Quem quem quiser pega, né? Eh, aí criamos uma to do crio, que acessa o crio daquele lead e os outros crivos eh correlacionados. Uhum. Aí a gente criou uma tour de cadastro de lojas que aqui não vai para auto não vai servir, mas para autofilm precisa um era um planilhão. Tinha que saber a geolocalização da loja. Então a gente tá produtizando isso para retornar os dados da loja e o endereço e as coordenadas de latitude, longitude, usando o gecode, que já era um serviço que existia na acreditum.  
   
 

### 00:17:17

   
**Tatiana Nogueira:** Aí a outras que estão sendo criadas agora é a de inspection. Então, a gente tá pegando os dados que são salvos lá na autovistoria. Por enquanto, Autof trabalha com Autovist. A gente pega tudo da Autovist, persiste as o arquivo base 64, os dados que teve de hora que foi tirada a foto, a geolocalização, para poder cruzar com a geolocalização das lojas, enfim, pega tudo isso, é outra tu aí. a outra das AP que a gente tá criando, enfim, a gente tá fazendo tudo isso para ser pl pro gamin play e significa que qualquer coisa depois eu a gente quer muito reaproveitar 80% em autor esforço possível comprar boa. Posso te pedir para falar só um tiquinho mais dúvida no que você falou bem rapidinho, é só porque a gente é é uma das próximas prioridades de de using assets. Então se, tipo, de repente o que você já tiver, a gente pode repriorizar para não gastar tempo e refazer o que vocês já estão fazendo muito melhor. Óbvio. Boa. O que que a gente tá fazendo aqui no no inspection, né? Então aqui não tem o detalhe da at, mas eu depois mando para vocês a doc. Eh, basicamente ele pega, a gente viu que nenhum dado era persistido da vistoria.  
   
 

### 00:18:33

   
**Tatiana Nogueira:** Uhum. Então, a gente pega, se conecta eh com a autovisto, persiste os arquivos das fotos e do documento, salva todos os dados e aí o agente ele começa, ele já faz o trabalho de analisar, então ele entende se aquela placa tá correspondendo ao do crio e corresponde ao da ficha cadastrada. Ele entende se o chassi tá dentro do padrão, extrai os dados do chassi, extrai ah, né? do CRLV. É porque a autovist ela só faz nada mais nada menos do que tirar foto e armazenagem. Ah, tá bom. E eles não querem mandar foto pra gente? Não, mas a gente já se conectou já. Então não, já tem. A gente fez esse serviço. É que, perdão, só porque falaram pra gente que beleza, vocês podem até pegar f de vocês, mas as validações que a gente faz, a gente não vai dar mais, não vai fazer nada para você mais. É, não, por isso que a gente tá insistindo tanto na na no componente de historia, mas eles não, a gente pegou vários furos da apresentação deles. A análise que eles fazem mesmo é se você contratar o serviço de análise, e a gente não tem esse serviço com eles, eles têm um time de analistas lá que faz isso.  
   
 

### 00:19:48

   
**Tatiana Nogueira:** É, tanto que eles querem muito vender isso. Uhum. Eu até perguntei quanto que é automático. Ele não, a gente tem um serviço híbrido, tem uma IA que roda aqui, que analisa, mas passa sempre pela mesa. Então não faz sentido. Eu até tava provocação tava passando com Dani, com e com o Ricardo. No futuro, a autovist, na minha opinião, deveria ser muito mais só um calibrador. se eu quisesse contratar essas serviço de de análise para bater modelo contra modelo, mas eu deveria ter o a função de tirar foto, porque eu pego isso tudo que a gente fez, a as coordenadas de quem tirou o horário e persistir e alimentator e o agente que faz o trabalho, entende? eles não fazem de fato isso. Aí a gente treinou o modelo, a gente pegou alguns critérios de fraude que existem e tá treinando o modelo para ir detectando nas fotos e tal, aí ler chassi, ler o CLV, ler o ATPV, se tiver, enfim. Eh, e daí ele faz esse trabalho, uma vez que ele faz, ele faz várias, eh, tenta extrair coisas suspeitas, foto da foto, às vezes pela qualidade da imagem, a gente sabe que não foi uma foto real, que foi uma foto forçada, geolocalização, geolocalização, a gente já puxa e cruza com coordenadas do que a gente tem no geode.  
   
 

### 00:21:08

   
**Tatiana Nogueira:** Puxar se a placa, eles se batem com algum dado, porque eu lembro que fazia isso, né? A pessoa ia lá levar a placa para ver se a placa tá isso a gente bate. Ah, tá. Então aí nesse agente ele tem a to do crio, tem a to de inspection que é da autovish, e tem a to dos dados do logístico que o logista pôs e tem essa tour da loja para saber a geolocalização, porque um dos principais pontos é saber se a foto foi tirada na loja. Tem também, né? Assim como tipo para alto eco, acho que a diferença vai ser se a foto foi tirada próximo do endereço do cliente, né? Então poder vai ser bem parecido. Legal. Eh, daí a gente tem todo um ah, o que que a gente vai fazendo e daí a gente gera um score de análise, um nível de confiança de acordo com as quantidades de caracteres que vamos conseguindo extrair e dar um resultado de parecer tudo estruturado ali para como saída e ele acaba sendo o agente que por detrás faz essa análise. Mas o que eu conversei com o Lucas, que ele estão fazendo componente é esses estão embbedando, embedando, né, a experiência. Então essa parte de analisar meio que ela estaria bem conectada, porque se você é no portal de operações a gente teria que conectar isso.  
   
 

### 00:22:30

   
**Tatiana Nogueira:** Não, não precisa porque como eles estão vai a gente vai bater lá e vai pegar. Eu acho que no futuro é que a gente não precisaria da figura da autistone, mas quando da Grez zone, como que vocês tratam isso? Boa. Aí a gente sempre dá um sinal de do que que vai transbordar ou não paraa mesa. Então se precisar transbordar aí a gente vai mandar aí coloca o humano. O que que é por isso que na experiência mesmo, no caso vai flagar que tá precisa de zone e volta pro orquestrador ou isso. Exato. Aí o do nosso, deixa eu só, desculpa, não queria te tirar da da sequência que você tava, não. Passou é que tá vendo esse agente que a gente tá fazendo uma tudo paralelo. Uhum. A ideia é poder rodar o de documentoscopia em paralelo com de vistoria, com de veículo, porque as tuas que vão alimentar. Uhum. Eh, o único agente que não roda em paralelo é o seis e o sete, que é o que que a gente tá chamando. E um, né, que o ele é o um aí paralizos, outros e se é um de decisão final. Qual que é a provocação do Sérgio paraa gente ter repensado aqui?  
   
 

### 00:23:46

   
**Tatiana Nogueira:** Eu preciso de todos darem aprovados para tomar decisão. Então, por exemplo, se o de CNH deu o Grey zone, mas o do crio, da vistoria, do veículo deu aprovado e e do comprovemento de residência, será que eu não deveria ir flexibilizar? Qual foi o nível que deu de confiança? Enfim, aí a gente fez um decisor para que ele receba os pareceres dos outros e consiga fazer essa ponderação. Eh, aí depois que ele faz isso, a gente colocou um último agente chamado de sccribe, que é para se conectar com essa parte do escrever no relatório, escrever o dossiê, né, da para auditoria, enfim, conseguir registrar no portal de operações o que precisa para aprovar, porque como vai ficar híbrido, a gente tem que forçar também o trabalho humano, né? Não no portal de operações, mas no chamar a API para atualizar o É, tá uma dúvida. Porque a gente se questionou ontem, tipo, será que o portal de operações depois que não tiver atendimento humano, sempre vai ter um pouquinho, né, mas não tiver atendimento humano, ele vai ser o portal pros agentes? A gente ficou nessa dúvida. Precisa porque os agentes trabalham com com deixa tudo no back, deixa tudo no back e aí se precisar de auditoria a gente consegue extrair e acabou.  
   
 

### 00:25:07

   
**Tatiana Nogueira:** É isso é porque o forcante tinha uma visão de tipo o portal de operações é uma coisa visual, bem uma coisa bem simples, mas tipo um open code lá, cara. Uma pessoa deu um GR aqui que a gente não consegue resolver pra gente, né? Igual o chat, igual o Cloud. Eh, eu tenho usuário com CBF tal. Me traz os dados dele, traz os dados da live dele aí. Traz. É, n tá OK. Eu quero entender onde ele falhou. Falhou aqui. E aí essa ideia era mais ou menos já do portal, né? Mas e tudo isso tá rolando já? Tá em produção aí? Eh, o três e quatro. Todos estão, o e do tá em produção. Esse tá um pouquinho errado ali. A gente subiu produção terça-feira. O três e quatro estão stagando falando na hora certa. Nossa. E o cinco a gente começa semana que vem, tá? Eh, e tem mais outros que vocês estão pensando aí. Fora esse set, tem um caso especial que não se chama, tem dois casos especiais que não é agente eh de automação de experiência, que um é o rastreador, instalar o rastreador e record, inclusive eu fiquei na dúvida, eu não lembro se tem rastreador em outra.  
   
 

### 00:26:20

   
**Tatiana Nogueira:** Não tá certo, é autofim, só só fim, né? Isso. Basicamente é pros perfis de riscos alto, a gente solicita que a loja eh estale um rastreador no carro para monitoramento em portfólio. Ah, tá. Aí o pessoal passa para um time de operações que contrata a empresa que instala depois que instalou analisa se foi instalado. Aí a gente quer automatizar isso, tá? E o e o outro é o dos débitos veiculares. Esse eu quero. O que que acontece em alto fim? A experiência é muito ruim pro logista. Se tem débitos, ele vai lá no ele fulano, tá comprando o carro, chegou, encontrou, a gente encontrou os débitos, acessa todos os sites dos Detrans. Uhum. Porque não tem AP em OFIN, faz o resuminho e fala assim, ó, pessoal de OPS, entra em contato com a loja, esses são os débitos, a loja precisa pagar. O OPS vai, manda um WhatsApp porque não tem não tem na experiência embutida de autoserviço do logista. A loja ela ace, ela escolhe se ela vai pagar ou não. Se ela paga, ela manda os comprovantes, o time anexa no portal e aí formalização analisa de novo para liberar.  
   
 

### 00:27:36

   
**Tatiana Nogueira:** Uhum. O problema disso, uma é que sempre que vai pedir pendar pra loja, a loja já desiste. Então tem débitos dela, pô, dá muito trabalho. Aí você tem um time de offs e tal. O que que a gente quer fazer é incluir na experiência o resuminho dos débitos. pegar a autorização do cliente, fazer com que ele eh autorize, usa a conta bolsão da API e depois a gente já tava vendo como com as API o serviço de liquidação, liquida e desembolso, só o a diferença, né, o valor líquido. Aí com isso a loja não precisaria tirar do fluxo de caixa dela, ela teria o desconto. Eh, eu tenho um papo hoje às 10:30 com o time de formalização para eles explicarem como que é o fluxo de qu débitos e garantidor. Quer que te falar? Se você quiser, só como di para vocês duas, o Carlos do City C tá levantando isso desde o ano passado. Ele tem uma visão excelente sobre isso, de experiência e de tudo mais. O Carlos, que é o é o líder da B, foi ele que trouxe essas informações pra gente no não. E ela e essa se comprova.  
   
 

### 00:28:41

   
**Tatiana Nogueira:** A gente pegou o refluxo e conversão de quem tem débitos versus quem não tem. É 50% menor, porque o cara a principal motivo é que ele não quer descapitalizar e o e o logista sabe que tem débitos. O que que acontece? Ele é tanto que ele não transferiu o carro pro nome dele, porque ele prefere ter tudo, só vai e tá quando de fato vender. Aí o que a gente viu de experiência do mercado, eh, tem concorrentes que já fazem essa mesma coisa que a gente faz. Tem concorrente que a gente quer fazer, na verdade, tem concorrentes que até R$ 2.000 eh dispensa e libera, mas pede para que eles paguem depois receber e mandem os compravões para gravamar. A, esse não não vai valer a pena. E tem clientes que pagam inclusive pelo logista. Uhum. Não, não quando não faz nada, mas tipo, é, é isso. E aquela situação também que tinha que ter um despachante para resolver um problema. Você chegou a pegar isso? Não, eu acho que essa parte de de documentação eh inválida, assim como os débitos tinha a documentação inválida, eu acho que era documentação inválida, não tinha um negócio desse é do sítio c talvez o V pudesse ajudar mais nessa informação, mas eles aqui na acreditante que que a gente paga por ação que resolve esse tipo de problema que também é um ponto de ficção absurdo, entendeu?  
   
 

### 00:30:05

   
**Tatiana Nogueira:** Mas é écime de até que faz identific péssimo também. É altíssima ficção assim eh demora muito para resolver daí acho no o mapa geral é esse. Então todos os agentes nós estamos fazendo uma estrutura bem parecida. Agora é o sete, né? Sete não, é o seis se se que tava ali no meinho que vocês vão fazer não do débitos. É outro que não tá nem tá porque é uma experiência aí como vai contemplar não vai ser a gente mudar a fronte e tem que mudar e tem que ver contrato de liquidação faz a p é aí a nossa ideia por enquanto é só prendenciar eh aí entra várias discussões discutir com o Dani, com Ricard, com outras pessoas, a gente tem sempre a opção de se conectar com as API via Crível e se conectar com os API via eles mesmos. Eh, qual que é o modelo que faz mais sentido? Tipo, eu conversei ontem com eles, eles até sugeriram da gente fazer um teste para essa experiência direto com eles, porque sempre que eles se atualizam, não precisa o cri atualizar o módulo e não tem que ter uma interferência de um terceiro. Se cai, não sabe se foi o cria ou se foi eles. Enfim, acho que tem coisas também que a gente pode tentar aprender, mas por enquanto a gente tá indo pelo caminho mais fácil, que é tentar replicar a política de autoepec para auto fim.  
   
 

### 00:31:30

   
**Tatiana Nogueira:** no c e cons o único que eu não vi, você falou de residência, falou de vistoria, é eh renda não. E renda é esse aqui é só formalização. Hum. Nossos primeiros eh 2/3 do da squad é do tempo é voltada para isso aí o um terço. Depois quando a gente fechar esse vai paraa crédito, tá bom? E aí eh aí mesma coisa, tá? Vai ter as tools, vai ter o agente de renda e ele vai fazer a tabulação e a análise. Vai ter. A gente tava pensando em algo evolutivo mesmo, essa questão da automação, mas acho que a gente vai conseguir acelerar com os agentes. Aí a pergunta é, já dá pra gente usar o que tem ou não? Recomenda, porque o a gente o que que a gente fez até agora? Um, acho que tem que entender de fato o que que realmente é 100% dos modelos de políticas e processos entre autum. Uhum. Eh, mas a gente tá aqui, ó, quem tá em produção tá em Shadow Mobe. Uhum. A gente colocou essa semana, tá bom? Os outros casos todos os outros a gente tá fazendo back test, tá bom?  
   
 

### 00:32:39

   
**Tatiana Nogueira:** As acurações estão boas, a a maioria 92%. Então é tipo só um ajuste, a gente tá na versão 34. Tá bom. Então a gente pensa para final de três, sei lá. Eu pensaria, é, a gente quer tem que a gente quer fechar esse até julho, tá bom? E aí começar a equ em julho para fazer tudo isso. Mas tudo que a gente já validar, eu não acho que precisa, vai precisar fazer muito back test em autoepe porque o back test autoecage foi o back test se as políticas forem iguais, as regras e tal, tá? Então, você acha que vale a pena a gente eh você chama a gente ou põe uma agenda mensal? Sei lá, eu acho que a gente pode fazer uma recorrente. Eu tava com uma recorrente com o Ronaldo e o Lucas, tá? Pode ser o Core Components, pode ser o grupo de cor, tá? Se você eh Tá bom, a gente puxa porque a gente tem uma uma reunião toda sexta à tarde só de core components. Poderia ser uma pauta dessa reunião se você quiser. E aí você me eu te coloco na reunião e aí sempre que você achar que tem novidade ali e eu vou te pingando e aí né?  
   
 

### 00:33:44

   
**Tatiana Nogueira:** Ok. Você não tá bom. Mas você também recebe resumo da Mas eu acho que vai ter muita sinergia até a documentos que vocês têm a gente tentou usar, mas como não extrai os dados aí, daí a gente achou que nesse momento não valer. Por exemplo, tudo que usam documentos digitais, eu nem precisaria de um terceiro, porque a gente tá fazendo toda a validação, todos os documentos tem carecod e eu e o governo tem uma PI que eu posso bater lá para checar, sabe? Então, tipo, que 70% é digital. Se for foto não tem como fazer isso não. Com o governo não, tá? Tá só no digital. Sei que você analisasse a foto e distraísse o QR recode l aquele que recode e aí fica atrás. Ah, não. Digital eles mandam, é, eles mandam um pdfzinho que tem do aplicativo. Não fica dentro do Não, não. Tá falando digital, no caso. Ah, você tá falando da foto. Vou tirar foto da carteira. Ah, não. Aí se for tirar a foto da carteira, mas dá para ler o legal. Tá bom. Bom, então acho que assim, legal a gente tá a par aqui, é, a gente falar as nossas necessidades também para, né, depois você ver se tem alguma especificidade.  
   
 

### 00:34:59

   
**Tatiana Nogueira:** Eh, quando você achar que já dá para levar alguma coisa na agenda de Cor Compons, é só me avisar, daí a gente já leva. Eh, e aí, eh, que ah, Éric, acho que seria legal a gente pedir pro Colod fazer um uma página no confluência do portal de operações e a gente compartilhar com a Maria depois para ela ver, tipo, o que que a gente tá criando no portal de operações e o que que pode se tornar um agente depois, né? E e da experiência já tem, daí eu posso compartilhar também. Mas foi o que eu falei para você aqui, tá? É, e também eu acho que é legal se vocês tiverem tempo ou quiserem Windows, a gente tem essa página aqui no Confluência, ó, que tem explicando como é a arquitetura, o que é cada gente, como que tá os prontos, as documentações, inputs, ass. Eh, daí o que a gente tá fazendo também é garantindo que vocês sabem como é, né? Começamos a desenvolver uma coisa. Ah, mas tem aquela regra X que pro logista tal e tal. Ou a gente tá eliminando ou entendendo se faz sentido ou não. Aí a gente decidiu padronizar tudo para ou agente ou humano no único modelo.  
   
 

### 00:36:07

   
**Tatiana Nogueira:** Então tem todos os critérios para tirar vieses por muito bom. O sítio sim particular ele é muito cheio de regras específicas porque as lojas tem a loja do pacotão, tem loja que não é do pacotão, tem loja que pode entrar no pacotão, que não pode entrar no pacotão, tem loja que está no grupo, mas tem uma uma coisa extra, por isso realment, a Maria é muito chique, né? Ó, Mariana, ó, como que eu faço isso para nosso time também? Tem que vir para cá. Ah, muito bom. Só um ponto sobre tudo isso que a gente conversou aqui, mas eh pode ter cenários que, tipo, a Mari tá mapeando ali que talvez 80% do que tá em alto fim vai ser reutilizável ali para Aut, né? Mas pode ter alguns agentes específicos, tipo que a gente vai precisar dar uma especializada maior para Aut. É só pra gente garantir que a gente não vai voltar a creditas do passado nessa nova época, tipo, a se a gente não serviru para mim, então vou criar um novo aí, tipo, depois nunca mais a gente vai, é melhor evoluir o que se tem, tá? Tá bom. D é inclusive seria bom do nosso lado, a gente pode falar de componex, a gente já analisar o que se tem nos agentes e ver quem não seria contemplado pra gente trazer assim, obviamente não é para chegar para você, não, a gente vai precisar disso, não é isso.  
   
 

### 00:37:35

   
**Tatiana Nogueira:** Acho que a gente pode fazer até esse exercício na amanhã vamos fazer esse exercício de ter olhar de de BFOP, tipo, na nossa visão, o que que a gente enxerga que poderia usar e a gente repassa para vocês. Ah, eu falei a mesma coisa quando se você puder participar amanhã seria legal. Ela tava fazendo, a gente fez uma não, ela disse que tá fazendo, tão vendo uns agentes lá para pro ISC, né? Eu falei: "Puxa, de renda a gente vai fazer, será que o de renda é?" E aí começa, né? É um componente de decisão de renda. Mas como que ele se conecta para vocês não precisarem fazer? Porque já tem, eu acho que é mais isso, garantir qual que é o padrão técnico e como que vão ser os eventos de saída, a estrutura do arquivo, ó. Fechado, gente. Era isso, caria. Excelente. Nossa, vai se falando. Particularmente eu tenho um problema. Eu detesto absolutamente todo e qualquer conexão externa que a gente tem de acreditas. Nenhuma delas funciona 100%. A, acho que funciona melhor como funciona 90%. Ah, não, estamos sem conseguir falar não sei quê. O plan o autovich volta e meia dar problema, Serasaa. Então, tipo assim, tudo que a gente puder fazer de forma gênica, que a gente não tiver que sair, isso ele entrar no mérito da experiência do usuário na esteira, tendo que abrir no celular. Coisa biometria, vocês estão mencionando alguma coisa? A e biometria a gente não fez nada, mas até o Ricardo provocou, quem sabe no futuro. Mas acho que biometria nesses casos é o que a gente tá fazendo é validando o documento de identificação com os resultados da biometria também para boa. Fechado. Então agora o o Lucas me contou da planeta um, né?  
   
 

### A transcrição foi encerrada após 00:39:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
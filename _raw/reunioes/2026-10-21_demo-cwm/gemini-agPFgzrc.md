# **ð Observações**  

 out. 21, 2026

## **Demo CWM**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com)

Anexos [Demo CWM](https://calendar.google.com/calendar/event?eid=MTF2bGNzOWpzbDZhYjBnbnZjNGlhcHU5N2QgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1RltoOk7wjGwf5_O24Ua6OakeseHzpOGzxDLagPFgzrc/edit?usp=drive_web&tab=t.s4nh9iv64y5a) 

  
  

### **Resumo**

Vetorização concluída com segurança no gateway e migração para produção.  
  
**Vetorizacao de Bases de Dados**  
Processamento de ontologias concluido com quebra de arquivo e integracao no Inora.  
  
**Niveis de Acesso e Seguranca**  
Definicao de dois niveis de acesso com restricoes tecnicas no Gateway.  
  
**Migracao e Producao**  
Migracao do Inora para producao na AWS e estruturacao de comunicacao com lideranca.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Estratégia de lançamento inicial restrito** Proposta de iniciar o lançamento da ferramenta para um grupo menor (Souzo) em vez de toda a empresa, aguardando validação com Sérgio.

  

## **Alinhada**

  - **Criação de dois níveis de acesso** Adoção de dois níveis de acesso distintos para a ontologia, sendo o nível um para curadoria sem restrições e o nível dois com consulta governada e restrita.
  - **Visibilidade privada do repositório GitHub** Definição de manter o repositório do plugin no GitHub como privado, controlando o acesso de leitura e edição via IAM.
  - **Comunicação institucional sobre a ferramenta** Alinhamento para a criação de um material explicativo sobre o Inora, detalhando sua infraestrutura open-source e self-hosted para os stakeholders.

  
  

### **Próximas etapas**

  - \[Marcos Masuchi\] Atualizar Sérgio: Realizar reunião com Sérgio na quinta-feira para atualizar status do projeto e propor cronograma de lançamento.
  - \[Marcos Masuchi\] Solicitar políticas: Preencher formulário de habilitação de MCP Gateway para solicitar as políticas de acesso dos níveis 1 e 2 junto à equipe de segurança.
  - \[Evandro Chimatti de Camargo\] Publicar plugin: Publicar o plugin no ambiente de produção após a configuração das permissões.
  - \[Evandro Chimatti de Camargo\] Configurar repositório: Criar repositório privado no GitHub para o plugin e configurar o controle de acesso por IAM.
  - \[Evandro Chimatti de Camargo\] Migrar ambiente: Migrar a aplicação e os dados do ambiente de staging para a conta de produção.
  - \[Evandro Chimatti de Camargo\] Comunicar sobre Inora: Enviar comunicação oficial aos envolvidos explicando o funcionamento e a segurança do Inora.

  
  

### **Detalhes**

**Ontologia e Vetorização das Bases de Dados**: Marcos Masuchi enfrentava o problema de processar e vetorizar ontologias e relatou a Evandro Chimatti de Camargo que o trabalho foi concluído quebrando o arquivo da ontologia em 34 partes com o auxílio do Cloud e do Grock Bot. Marcos Masuchi explicou que integrou os dados no Inora e incluiu uma base de BPM em arquivo Excel a pedido de Ricardo, estabelecendo uma capa semântica tanto no Inora quanto no plugin. O consenso foi de que a estrutura técnica inicial de vetorização e integração desenvolvida por Marcos Masuchi está funcional e pronta para as etapas seguintes.

-----

**Níveis de Acesso e Restrições de Segurança no Gateway**: O problema central discutido foi a definição de níveis de acesso seguros para a ontologia e o plugin da Acreditas. Marcos Masuchi propôs dois níveis: o nível um (curadoria), com acesso irrestrito e download completo de arquivos para Marcos Masuchi, Evandro Chimatti de Camargo, Aurélio, Thiago Goncalves, Ricardo e Sérgio; e o nível dois, com limite de acesso restrito à extração de conhecimento sem download de arquivos. Evandro Chimatti de Camargo detalhou que a restrição técnica deve ser feita no MCP Gateway criando dois \*endpoints\* vinculados a um agente governado no Inora, enquanto o controle de políticas por e-mail de tripulantes deve ser operado pelo time de DefSec e Infosec com o uso da Cloudflare. O consenso foi que Marcos Masuchi abrirá o formulário necessário para solicitar a configuração das políticas ao time de segurança.

-----

**Restrição de Acesso ao Repositório do Plugin no GitHub**: A conversa abordou o problema da visibilidade pública excessiva do repositório de código do plugin na engenharia. Evandro Chimatti de Camargo sugeriu que o repositório seja mantido como privado no GitHub da Acreditas, com controle de acesso e manutenção gerenciados via IAM. Além disso, Evandro Chimatti de Camargo recomendou abrigar o plugin em uma organização restrita de executivos na Acreditas para evitar instalações acidentais por colaboradores não autorizados. O consenso estabelecido foi seguir a recomendação de Evandro Chimatti de Camargo quanto ao GitHub e à organização restrita.

-----

**Migração do Inora para Produção e Comunicação com Liderança**: O problema logístico e de segurança apontado por Marcos Masuchi envolveu a permanência do Inora em ambiente de \*staging\* e a falta de clareza institucional sobre a ferramenta para a liderança. Evandro Chimatti de Camargo orientou que a aplicação seja migrada para produção na conta da AWS, copiando os dados e encerrando o \*staging\*, seguindo os padrões do time de \*Foundation\*. Para sanar dúvidas de Ricardo e Sérgio sobre a confiabilidade do software \*open source\*, Evandro Chimatti de Camargo e Marcos Masuchi alinharam que o time preparará uma comunicação explicativa ou um fórum com Ricardo, Thiago Goncalves e Aurélio antes da reunião de Marcos Masuchi com Sérgio na quinta-feira. O consenso foi executar a migração para produção e estruturar a comunicação técnica liderada por Evandro Chimatti de Camargo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=0cna1xOa5g8nlcoLDIEVDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 21, 2026

## **Demo CWM - Transcrição**

### **00:03:29**

  

**Marcos Masuchi:** Fala, mestre Evandro. Fala, Evandro,

**Evandro Chimatti de Camargo:** Fala jovem. Eu tava quando tava esperando vocês aí que eu tô numa outra me foundation. Só um minutinho. Pera aí.

**Marcos Masuchi:** você precisa ir, cara. Você fica tranquilo aí.

**Evandro Chimatti de Camargo:** Ah, o Thiago vai conseguir entrar com a gente?

**Marcos Masuchi:** Acho que não, cara. Ele falou que ele tá resolvendo um problema aí. Não sei, talvez seja o mesmo que você tá aí no meio.

**Evandro Chimatti de Camargo:** Hum. Não, eu acho que é outra coisa, é específico de foundation mesmo. Mas você quer remarcar então amanhã?

**Marcos Masuchi:** Quer Não, eu eu não, eu eu posso ficar. Eu se quiser a gente faz. Fazemos rápido aqui, cara. Eu acho que você já

**Evandro Chimatti de Camargo:** Pera aí, boa.

**Marcos Masuchi:** tá está tá ouvindo aí.

**Evandro Chimatti de Camargo:** Sim.

**Marcos Masuchi:** Boa, Evandro, deixa eu te falar o que que eu conversei com te mostrar primeiro. Eu eu queria seguir pela apresentação que eu acho que eu consigo te te explicar melhor.

  
  

### **00:04:35**

  

**Marcos Masuchi:** Deixa eu ver. Eu falei com o Ricardo ontem,

**Evandro Chimatti de Camargo:** Так.

**Marcos Masuchi:** pera aí, onde tá essa apresentação. E cara, obrigado pela orientação lá. Eu consegui me virar aqui.

**Evandro Chimatti de Camargo:** De nada, cara. Eu fico feliz de ver que, pô, você destrinchou o bagulho lá e deu tudo certo.

**Marcos Masuchi:** Destrenchei, cara. Com as suas orientações, mais o Cloud, meu amigo, e mais o Grock Bot, tudo misturado.

**Evandro Chimatti de Camargo:** Вот.

**Marcos Masuchi:** Eu vou me virando aqui, cara. Eh, não, eu vou eu vou eu vou pela apresentação que acho que fica mais fácil, tá? Mas eu eu talvez eu repita coisas aqui que você não precisa ouvir, mas tá beleza. Eh, e aí, Thiago?

**Thiago Goncalves:** E aí pessoal, tudo bem?

**Marcos Masuchi:** Bom, cara, se precisar sair, tu não precisa ficar aqui, não, tá?

**Thiago Goncalves:** Pô,

**Marcos Masuchi:** Eu resolvo com o Evandro,

**Thiago Goncalves:** tudo bem? Eu vejo, eu acompanho pelo Gemini aqui.

**Marcos Masuchi:** tá bom?

**Thiago Goncalves:** Eu terminar deocar.

**Marcos Masuchi:** E depois me passa aí, cara, o que que se precisar de ajuda, só para saber também o que que rolou, tá?

  
  

### **00:05:49**

  

**Thiago Goncalves:** Manda sim, manda sim. Pode deixar.

**Marcos Masuchi:** Valeu, cara. Falou. Eh, vamos lá. Cara, o que que eu fiz aqui, Evandro? Eu coloquei os as 34. Na verdade, eu peguei o arquivo da ontologia, quebrei em 34. Na verdade, o o Clodo já foi quebrando, colocou no como que fala? É o Wicknor, ó. Como que você fala essa?

**Evandro Chimatti de Camargo:** Minora Да.

**Marcos Masuchi:** Wignora. Beleza. Colocou lá. Aí o que que ele fez, cara? O aquele dia o problema é que eu tava usando um label que ele não era reconhecido, então ele foi trocando todos os labels e aí ele conseguiu vetorizar cada um dos 34 antologias, tá? Ele ele ele vetorizou. Aí eu criei um MCP Gateway ou esse MCP Gateway já existia, não sei da Acreditas? Ele se ele se plugou no gateway, aí o Vinícius deu acesso para mim, então beleza. Então e aí eu criei a plugin depois e a skill. Então a skill ela bate no no que no fundo é isso aqui, cara.

  
  

### **00:06:49**

  

**Marcos Masuchi:** Eh, é esse esse slide aqui, ó. Deixa eu só diminuir um pouco mais aqui. Beleza? Então, o que que ela faz? Eh, depois eu vou falar sobre o que é o nível um curadoria. Então, qualquer colaborador aqui com a plugin, ele via créditas MCP, gateway, o SSO, ele faz uma consulta no Wiknora. O ignora busca as ontologias e devolve. E aí eu enfiei também uma base de BPM, um arquivem Excel que o Ricardo já pediu pra gente colocar junto. Criei uma capa semântica no Ignora mesmo, que ela mora no Ignora e ela mora no plugin. Ela mora nos dois lugares para para facilitar a busca no BPM.

**Evandro Chimatti de Camargo:** M.

**Marcos Masuchi:** E aí o Ignor ele tem o chamado dele aqui no llm. Tranquilo. Aí cara um ponto o que que que a gente tava o que que eu coloquei como solução aqui? uma proposta de solução pra gente criar dois níveis de acesso. Um nível que é curadoria, que vai ser eu, você, Aurélio, Thiago,Ricardo e Sérgio, que é quem vai ter acesso full a ontologia, inclusive pode baixar o arquivo,

  
  

### **00:07:56**

  

**Evandro Chimatti de Camargo:** Ja.

**Marcos Masuchi:** traz sem restrição. E vai ter um nível que a gente chama de de nível dois, que não que vai ter limite de acesso, se ele pedir para baixar o arquivo, não baixa o arquivo completo, ele só recebe o conhecimento, ele extrai o conhecimento. E aí eu entendi,

**Evandro Chimatti de Camargo:** Mhm. Угу.

**Marcos Masuchi:** cara, que, e essa é uma parte que eu precisava te passar aqui com um pouco mais de propriedade aqui, que a gente cria essa restrição. Então, tem dois pontos aqui para discutir com você. Uma, o plugin. Pelo que eu pesquisei no Cloud, como a gente tá no no Teams, não tá no no Enterprise, a gente não consegue restringir quem tem acesso ao plugin. Uma vez que você publicou o plugin, ele fica acessível para todo mundo. Não sei se é verdade isso, tá? Pra gente checar. E aí a forma da gente criar restrição é no MCP gateway. A gente cria a restrição ali. Então a pessoa vai ver que existe um plugin, mas ela não vai conseguir usar porque você vai ter as pessoas ali liberadas no no pelo SSO.

  
  

### **00:08:52**

  

**Marcos Masuchi:** E o segundo ponto é como que a gente cria essa, eu acho que já tá aqui no material também, como que a gente cria essa restrição entre são entre o nível um e o nível dois, o nível da curadoria e o nível da não curadoria, que esse é o o que é esse negócio aqui, né, que são dois níveis de acesso. Então, a curadoria vai poder fazer tudo sem restrição e o controle é um police no

**Evandro Chimatti de Camargo:** Угуm.

**Marcos Masuchi:** gateway. Eh, e o nível dois, eh, vai conhecer, né? Tem essa consulta governada, mas com com mais nível de de restrição aqui. Ah, então, cara, pendente, né? A gente precisa publicar o plugin. Ah, ajuste não ignora para os trechos desenvolvidos. Não, isso não precisa, cara. automação também não. Isso aí não. Tá tranquilo.

**Evandro Chimatti de Camargo:** Так.

**Marcos Masuchi:** Eh,

**Evandro Chimatti de Camargo:** Ja.

**Marcos Masuchi:** deixa eu ver aqui. Isso aqui tá mais detalhado. De só ver se eu tenho a capa semântica, fluo diversionamento.

  
  

### **00:09:51**

  

**Marcos Masuchi:** Eu acho que no fundo era isso mesmo, viu? Ô, Evandro, que é esse esse ponto aqui, ó, que acho que esse slide resume bem. É criar esse esse acesso no gateway. E como é que a gente restringe os dois acessos, publica o plugin e deixa o plugin restrito, se for o caso, cara. E aí, o que que nós estamos pensando aqui? Eu, só para você entender um pouco de de tempos e movimentos. Eu conversei com o Ricardo ontem, eu vou ter um papo com o Sérgio na quinta-feira para dar uma atualizada nele, em que em que status que a gente tá. E o que eu vou propor é que a gente na semana que vem, conseguindo colocar essas restrições de acesso, a gente já faça um lançamento pro o Ricardo até acha que a gente deveria lançar para Acreditas toda, usar. Eu não sei se qual vai ser a ideia do Sérgio ali, mas eu eu acho que talvez a gente devesse começar com Souzo, pelo menos começa com um grupo menor, a gente já lança paraa turma que na semana que vem e depois segue crescendo aí.

  
  

### **00:10:40**

  

**Evandro Chimatti de Camargo:** Boa. Uma dúvida doent do nível dois ali, você falou Souzo, né? Vamos pegar então os redes de todas as áreas aí. Red Plus. Eh, vamos supor que eu sei lá, eu sou red de infraestrutura Infossec, tô ali, só que eu faço uma pergunta de um tema da do BPM ali de people, por exemplo. Tem problema eu ter acesso a essa informação que seja filtrada?

**Marcos Masuchi:** Não,

**Evandro Chimatti de Camargo:** Não tem.

**Marcos Masuchi:** não,

**Evandro Chimatti de Camargo:** Ah, beleza. Então,

**Marcos Masuchi:** não deveria ter.

**Evandro Chimatti de Camargo:** tranquilo.

**Marcos Masuchi:** Até porque na ontologia e naquela planilha não tem nenhuma informação sensível.

**Evandro Chimatti de Camargo:** Tá, tá legal. Legal. Eh, porque assim, ó, dentro desse nível dois, o que eu vejo ali é para facilitar, a gente criaria um agente dentro do Inoura com essas restrições, regras, o que ele busca, o que ele deixa de buscar, o que ele pode saber, como ele vai tratar os dados, eh, evitar fazer um disclose full ali do documento e a gente publica esse agente via um MCP do Inora, certo?

  
  

### **00:11:37**

  

**Evandro Chimatti de Camargo:** Primeiro passo aí, esse MCP do Inoura que vai tá lá dentro da instância a nível de curadoria,

**Marcos Masuchi:** Pera aí. Ô Evandro, desculpa. Você pode,

**Evandro Chimatti de Camargo:** a gente vai Claro,

**Marcos Masuchi:** você pode só, eu não tava gravando, eu quero gravar a sua, pode repetir o que você falou só para ficar gravado,

**Evandro Chimatti de Camargo:** claro,

**Marcos Masuchi:** já que de repente eu vejo se eu mesmo faço isso depois, se eu consigo. No.

**Evandro Chimatti de Camargo:** boa. Eh, vamos lá. O que eu tava po. Passando pelo que eu ouvi da estrutura que você montou ali falando em termos da plataforma, pelo que eu conheço do Inora, eh, eu montaria um agente dentro do Inora, conectaria ali as bases de conhecimento que, né, a gente já separou, que você filtrou ali, montou, colocaria as instruções desse agente do que ele pode, o que ele não pode fazer.

**Marcos Masuchi:** Acho que já tem, tá? Eu criei um agente governado dentro do Minora.

  
  

### **00:12:21**

  

**Evandro Chimatti de Camargo:** Boa aí, esse agente, provavelmente você já fez isso também. Então, esse agente fica vinculado a um a um MCP de ponte dentro do INORA.

**Marcos Masuchi:** Sim,

**Evandro Chimatti de Camargo:** E esse MCP point é o que tu vai publicar no MCP Gat.

**Marcos Masuchi:** exato.

**Evandro Chimatti de Camargo:** Boa. Aí a parte de pollice, quem pode acessar o quê? você vai ter uma pollice para uma área, uma pollice para outra, uma pollice pro Souzo, uma pollice para quem não é Souzo. Isso aí fica com o time de Infosc, defsec ali. Eles criam essas pollices e quando você precisar falar, pô, eu preciso puxar quem que acessou o eh o o word model lá dia tal ou saber se fulano acessou e que dado que esse cara foi acessado. Quem vai te dar isso é o time de Infosc através da Cloud Flare.

**Marcos Masuchi:** Tá bom.

**Evandro Chimatti de Camargo:** Ah, e aí a questão do nível um para você limitar quem tem acesso, quem não tem, quem vai ter acesso ao aquela URL na plataforma lá para abrir o painel do Inoura é o pessoal da curadoria do nível um.

  
  

### **00:13:16**

  

**Evandro Chimatti de Camargo:** Então eles vão ter o e-mail nominal ali para acessar a plataforma. Quem não tiver e-mail nominal não tem acesso ao nível um da curadoria. Acabou.

**Marcos Masuchi:** Tá bom.

**Evandro Chimatti de Camargo:** Eu acho que hum o jeito

**Marcos Masuchi:** Não. Beleza. Então, então, então no fundo é assim, nós vamos ter um agente governado dentro do do Inor que ele tá vinculado a end point do MCP gateway. Aí eu vou ter dois end points, um end point para nível um, end point nível dois. Eu vou É isso, certo?

**Evandro Chimatti de Camargo:** isso é

**Marcos Masuchi:** A, só que aí a police quem quem vai quem vai controlar isso é Defsac.

**Evandro Chimatti de Camargo:** isso.

**Marcos Masuchi:** Eu peço e e bom, enfim, eu eu abro um Como é que eu peço isso para eles? É por um formulário? É por um.

**Evandro Chimatti de Camargo:** É um formulário lá no me ajuda aí. Eh,

**Marcos Masuchi:** Tá bom,

**Evandro Chimatti de Camargo:** aquele habilitar MCP.

**Marcos Masuchi:** beleza.

  
  

### **00:13:59**

  

**Marcos Masuchi:** Porque já tem um MCPG aí habilitado que eu tenho acesso já. Só que entendi. Ele vai abrir,

**Evandro Chimatti de Camargo:** Ah, sim.

**Marcos Masuchi:** ele vai abrir pro nível um e abrir pro nível dois com uma política específica.

**Evandro Chimatti de Camargo:** Isso. Na hora deles se cadastrarem lá, eles vão pegar aquele end point do nível um e cadastrar com o Creditos Word Model curadoria, por exemplo. E aí aquele end point do agente governado do nível dois, eles vão cadastrar como Creditos Word Model nível do ou só Creditos World Model. E aí na policy é onde eles vão amarrar o e-mail do tripulante para se ele vai poder ver o nível um e o dois ou só o nível um ou só o nível dois.

**Marcos Masuchi:** Tá bom. Boa. E aí, cara? O E pra gente publicar o plugin depois. Você quem faz isso,

**Evandro Chimatti de Camargo:** Então é, eu o Leandro,

**Marcos Masuchi:** tá bom?

**Evandro Chimatti de Camargo:** o Leandro consegue fazer também.

**Marcos Masuchi:** O Leandro consegue fazer.

  
  

### **00:14:41**

  

**Marcos Masuchi:** Beleza.

**Evandro Chimatti de Camargo:** É, agora falando de como a gente podia limitar um pouco mais o acesso disso, eh, tem dois pontos. Um, se a gente criar um, porque você tá ligado a Ghub, né, que você tem acesso inclusive lá.

**Marcos Masuchi:** Sì.

**Evandro Chimatti de Camargo:** Agora, gente dois níveis de de visibilidad. idade no repositório dentro da Acreditas. Pode ser interno, que todo mundo que tem acesso ao GitHub da Acreditas consegue ver, ou pode ser privado, que só os administradores do GitHub conseguem ver e quem é convidado ou adicionado diretamente pode ter acesso. Dito isso, por que que eu tô falando disso? Porque senão, dia de regra, todo mundo da engenharia vai conseguir ver o repositório lá com os dados do plugin. Não é um p\*\*\* de um problema, mas não necessariamente a gente quer que todo mundo bata o olho lá e fala: "Olha, repositório novo, deixa eu dar uma olhada". Eh, então eu sugeriria criar esse repositório de plugin lá dentro do nosso GitHub como privado e aí também controlar o acesso de quem vai poder ler ou editar ou da manutenção do repositório direto com IAM ali.

  
  

### **00:15:44**

  

**Evandro Chimatti de Camargo:** Então vai ficar um negocinho um pouco mais restrito.

**Marcos Masuchi:** pro pluginando específico.

**Evandro Chimatti de Camargo:** Isso. Isso. E aí a gente pode fazer duas coisas. uma ou a gente migra o pessoal que vai ter acesso a esse eh nível mais privilegiado de uma organização que elas estão hoje por organização principal dos executivos acreditas hoje que não vai ter acesso a nada específico dos executivos, mas é justamente uma organização onde eu coloco pessoas que precisam uma certa separação ou precisam ter acesso a um negócio que eu não disponibilizo pro resto da galera, entendeu? Aí a gente abilita o plugin nessa organização e via de regra, ninguém fora da Creditas vai ver isso por acidente ou a gente vai descobrir lá que, pô, olha aqui um plugin que tá dando match no que você tá falando aqui, deixa eu instalar para você, entendeu?

**Marcos Masuchi:** Tá bom.

**Evandro Chimatti de Camargo:** vai ficar pouco menos visível, não vai ser impossível de ser usado, mas, né, se a pessoa não sabe o que que tem e também a gente não consegue descobrir a probabilidade disso cair por acidente numa conversa e ele falar: "Olha, tem uma ferramenta chamada acredita word, pede aí pro seu administrador habilitar para você vai ser bem menor."

  
  

### **00:16:54**

  

**Marcos Masuchi:** Tá bom.

**Evandro Chimatti de Camargo:** Beleza?

**Marcos Masuchi:** Beleza. Vou tentar tocar tudo isso aí, cara. E aí eu vou eu vou te pedindo ajuda aí se eu encontrar algum bloque. Fechou?

**Evandro Chimatti de Camargo:** Sem problema.

**Marcos Masuchi:** Eu vou trocar uma ideia com o Sérgio na quinta, ver o que que caminho que ele dá para lançamento, mas eu já vou construindo isso aí que você falou.

**Evandro Chimatti de Camargo:** Tá bom.

**Marcos Masuchi:** Fechou?

**Evandro Chimatti de Camargo:** Então,

**Marcos Masuchi:** Ah, e uma uma dúvida, o o Inora tá em staging, quando a gente lançar isso, tem que fazer alguma coisa. Que que ele é open source,

**Evandro Chimatti de Camargo:** olha, não sei, sinceramente, porque eh é,

**Marcos Masuchi:** né?

**Evandro Chimatti de Camargo:** eu posso simplesmente copiar tudo paraa produção, assim, subir a mesma aplicação no na conta de produção e copiar os dados do banco e derrubar staging, por exemplo, e apagar stag ou pode manter ali. É, se você perguntar para o time de foundation o que eles preferem, provavelmente eles vão falar: "Beleza, então apaga o stage, cria foundation, migra os dados".

  
  

### **00:17:42**

  

**Evandro Chimatti de Camargo:** mais por uma questão de coesão, o que é transacional, o que é ferramenta interna que a gente usa, que é crítico, que é importante, a gente não deixa em stage, porque em qualquer momento stage eu posso derrubar o cluster,

**Marcos Masuchi:** Sim.

**Evandro Chimatti de Camargo:** pode ficar disponível, coisa do tipo.

**Marcos Masuchi:** Agora, ô ô Evandro, o Ricardo perguntou para mim ontem, falou: "Ah, pede pro Evandro mandar para mim". Mandar para mim por que o Inora e o que que eu fiz, cara? Eu peguei que você já tinha me explicado por do Inora, você queria usar que você sugeriu, eu mandei para ele, tá? Uma se você puder depois,

**Evandro Chimatti de Camargo:** Tá.

**Marcos Masuchi:** cara, porque assim, quem ouve a primeira vez, vou te eu vou te dar te dar minha visão como usuário. p\*\*\*, você falou? Eu falei: "Que m\*\*\*\* é essa?" Não sei que que é o Inora. Medo para c\*\*\*\*\*\* de colocar as coisas da Acreditas lá dentro. Só que aí quando você falou: "Ah, não, mas é cara self hosted, o negócio tá no nosso núcleo, na WS".

  
  

### **00:18:25**

  

**Marcos Masuchi:** tranquilo. Então, beleza.

**Evandro Chimatti de Camargo:** Isso.

**Marcos Masuchi:** Mas a a sensação de quem ouve o Winor a primeira vez é essa. Então, eu não sei, cara, talvez tenha um trabal uma mensagem tua junto com com Mateus, com a galera de foundation do tipo, ó, o Inora é isso, tal, nós testamos aqui, tá tranquilo, é um open source, sei lá, gerenciado pelo MIT com sei aonde, só para quando eu, porque quando eu for falar com o Sérgio, eu queria só ter um pouco disso também, entendeu?

**Evandro Chimatti de Camargo:** Tá,

**Marcos Masuchi:** para porque ele vai pensar e falar:

**Evandro Chimatti de Camargo:** tá.

**Marcos Masuchi:** "Cara, que que é um inora, né?

**Evandro Chimatti de Camargo:** Então, você acha que faz sentido a gente criar uma comunicação vindo do do time aqui ou a gente chamar um fórum ali mais seleto e colocar ali o que é,

**Marcos Masuchi:** Não,

**Evandro Chimatti de Camargo:** explicar rapidamente?

**Marcos Masuchi:** eu eu acho que vale, eu acho que vale de repente você criar uma tradicional eu. E aí coloca aí o Thago, o Aurélio e fala: "Ó, nós estudamos isso aqui e esse aqui hoje tá em stage, a gente coloca uma conta em produção e tá tudo certo. Porque aí tendo esses elementos ali, o Ricardo talvez faça algumas perguntas, eu já pego isso e eu falo mesmo com o Sérgio na quinta, eu já falo pr ele, nós estamos usando a ferramenta tal e eu vou sentir se ele vai querer um aprofundamento maior ou menor, eu acho que tá,

**Evandro Chimatti de Camargo:** Tá beleza,

**Marcos Masuchi:** vamos seguir assim,

**Evandro Chimatti de Camargo:** perfeito.

**Marcos Masuchi:** beleza? E cara, valeu aí pelo pelo mentoring ali de p\*\*\*\*, eu abri o primeiro pro request ontem,

**Evandro Chimatti de Camargo:** Tamamos junto aí,

**Marcos Masuchi:** cara, com outro assunto. Você vê a ajuda de você não tem essa mais.

**Evandro Chimatti de Camargo:** ó. Pô, daqui a pouco você me amiga de ária, cara. Cuidado.

**Marcos Masuchi:** As fronteiras já não existem mais. Mas cara, de verdade, obrigado aí pela pela tua orientação aí.

**Evandro Chimatti de Camargo:** Estamos junto. Valeu. Tchau. ครับ

  
  

### **A transcrição foi encerrada após 00:20:05**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 jun. 2, 2026

## Comitê Engineering Leadership

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA2MDJUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/12P3QkMMAn01xs19_VXA66XDWk5EBZS1NetTQcangg58/edit?usp=drive_web&tab=t.59qh6vvtcqr8) 

  
  

### Resumo

O grupo definiu arquiteturas de memória para agentes e estratégias de documentação com foco em dados organizados.  
  
**Estratégia de dados semânticos**  
A equipe priorizará uma camada semântica com escopo limitado de 20 arquivos e 80 canais para garantir qualidade. Documentar automações tornou-se responsabilidade essencial dos desenvolvedores.  
  
**Arquitetura de memória definida**  
A arquitetura de memória foi definida com camadas quente, episódica e contextual. Memória quente abrange ciclos de venda de 30 dias, enquanto a contextual integra dados do perfil 360.  
  
**Desafios na modelagem crédito**  
A arquitetura de pré-proposta depende de parâmetros de precificação definidos pela modelagem. Simulações antecipadas requerem controle rigoroso para evitar a frustração de clientes com futuras negativas de crédito.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Tiago, Nubia\] Priorizar documentação: Incluir documentação em cada automação realizada. Focar nos processos do time financeiro e compliance.
  - \[Renato Zannon\] Testar ferramenta: Experimentar o Zep para gestão de memória organizacional. Avaliar a eficácia da solução.
  - \[Thiago Goncalves\] Realizar demonstração: Apresentar o funcionamento do framework de memória na próxima sexta feira. Expor as funcionalidades principais para o time.
  - \[O grupo\] Definir arquitetura: Alinhar com a equipe de modelagem de crédito os parâmetros necessários. Estabelecer requisitos para a fase de simulação pré proposta.
  - \[Thiago Goncalves\] Enviar nome colaborador: Enviar o nome do integrante do time do Andre para o comitê via Slack.
  - \[Ricardo Forcano Garcia\] Convidar participantes: Incluir Fabio e Lucas na reunião da próxima semana via Slack.
  - \[Eduardo Maçan\] Criar diagrama arquitetura: Desenvolver um diagrama de alto nível da nova arquitetura mostrando conexões entre a plataforma MCP e as APIs.
  - \[Aurelio Saraiva\] Apresentar exemplos refluxos: Demonstrar exemplos de como o processo de refluxos ocorre na arquitetura atual de forma linear e iterativa na próxima reunião.
  - \[Ricardo Forcano Garcia\] Preparar reunião Sergio: Estruturar a pauta da reunião com Sergio focando especificamente no tema Auto Equity.

  
  

### Detalhes

  - **Importância da Documentação e Automação**: Ricardo Forcano Garcia levanta a preocupação com a falta de documentação em processos automatizados, especialmente nas áreas de finanças, compliance e pessoas. Ricardo Forcano Garcia sugere que a pessoa responsável pela automatização deve também documentá-la, utilizando ferramentas de nuvem ou agentes como apoio para reduzir o esforço manual.
  - **Estratégia para a Base de Conhecimento**: Ricardo Forcano Garcia defende uma abordagem cautelosa na expansão da base de conhecimento da Creditas, recomendando começar com um escopo pequeno, como 20 arquivos Excel e 80 canais de Slack. A proposta é priorizar a qualidade da informação e a criação de uma camada semântica antes de escalar, para evitar o risco de alimentar o modelo com dados conflitantes ou de baixa qualidade, como observado em outras empresas.
  - **Hierarquia e Capa Semântica**: Thiago Goncalves enfatiza a necessidade de uma visão hierárquica da informação, que o grupo nomeia como "capa semântica". Thiago Goncalves argumenta que a inteligência artificial tem dificuldade em navegar por dados não estruturados, como planilhas e dashboards, sem essa organização, tornando necessário criar um catálogo centralizado dos indicadores relevantes.
  - **Ferramentas de Gestão de Dados**: Existe uma divergência sobre a centralização de ferramentas. Enquanto Thiago Goncalves sugere uma ferramenta única para conectar catálogos via protocolo MCP (Model Context Protocol), Ricardo Forcano Garcia prefere um modelo descentralizado, argumentando que a informação deve residir onde é gerada, como no Slack ou no Drive, para manter a governança.
  - **Gestão de Memória e o uso do Zep**: Renato Zannon apresenta o "Zep", uma ferramenta de código aberto para gestão de conhecimento semântico que permite lidar com a validade temporal da informação. A discussão evolui para a complexidade de manter o contexto atualizado e a possibilidade de separar a memória operacional dos agentes da gestão do conhecimento organizacional, conforme sugerido por Eduardo Maçan.
  - **Arquitetura de Memória para Agentes**: Thiago Goncalves descreve uma arquitetura teórica composta por quatro elementos principais: um orquestrador de memória (para governança e retenção), Hot Memory (memória de curto prazo/sessão), Episodic Memory (intenções extraídas de conversas não estruturadas) e Contextual Memory (visão de longo prazo).
  - **Sincronização de Memória e Riscos**: Renato Zannon e Eduardo Maçan discutem a importância da atualização constante dessas memórias. Renato Zannon alerta que, se o estado da aplicação de empréstimo (LC) mudar fora da interação com o agente, o sistema precisa garantir que o agente não possua uma visão desatualizada, evitando que informações incorretas sejam repassadas ao cliente.
  - **Extração de Intenções de Dados Não Estruturados**: Ricardo Forcano Garcia e Thiago Goncalves concordam que a plataforma precisa processar conversas não estruturadas com clientes para alimentar a memória episódica. Thiago Goncalves observa que é tecnicamente viável estender os prompts existentes para capturar essas "intenções" de forma automática.
  - **Contextualização para Novos Agentes**: Aurelio Saraiva levanta a preocupação sobre como garantir que agentes iniciem atendimentos com contexto suficiente sobre o cliente, evitando começar do zero. Thiago Goncalves explica que a "Contextual Memory" será alimentada por dados transacionais e pela visão 360 do cliente para suprir essa necessidade.
  - **Diferenciação entre Visão 360 e Memória**: Thiago Goncalves esclarece que a visão 360 do cliente e a memória do agente são entidades distintas, embora conectadas. Ricardo Forcano Garcia e Eduardo Maçan reforçam que a visão 360 atua como fonte de dados para a memória contextual, sendo esta última mais dinâmica e com prazos de validade menores.
  - **Definições Finais dos Tipos de Memória**: O grupo consolida as definições: Hot Memory é definida como algo imediato ou de médio prazo (até 30 dias, abrangendo o ciclo de venda); Episodic Memory foca no histórico de conversas; e Contextual Memory integra os dados do perfil 360. Ricardo Forcano Garcia reforça que esse critério é fundamental para a performance dos agentes.
  - **Arquitetura para a Fase de Pré-Proposta**: Ricardo Forcano Garcia inicia a discussão sobre a arquitetura para a etapa de descoberta (pré-proposta), onde o cliente simula condições. Eduardo Maçan aponta que o desafio técnico é equilibrar a simplicidade de uso para usuários não identificados com a necessidade de coletar informações sem criar uma experiência excessivamente complexa.
  - **Papel da Modelagem de Crédito**: Aurelio Saraiva destaca que a dificuldade principal para essa arquitetura não é técnica, mas sim de negócio: o time de modelagem de crédito precisa definir os parâmetros (o chamado "tabelão") de precificação e taxas antes que a engenharia possa desenhar a solução, sob risco de a proposta ser baseada em suposições.
  - **Riscos de Frustração na Simulação**: Renato Zannon adverte sobre a cautela necessária ao oferecer simulações antecipadas. Com base em experiências anteriores, Renato Zannon nota que prometer taxas ou valores que podem ser negados após a análise de crédito gera frustração no cliente, sugerindo que esses dados sejam apresentados de forma controlada.
  - **Planejamento de Reunião com Stakeholders**: Ricardo Forcano Garcia planeja convocar uma reunião com áreas de produto e modelagem (incluindo possíveis nomes como Fabio e Lucas) para alinhar a estratégia de pré-proposta. O objetivo é evitar que a discussão com a liderança, como Sérgio, seja vaga ou improdutiva, focando no que é realmente necessário para execução.
  - **Considerações Arquiteturais para o Futuro**: Para a próxima reunião presencial, Ricardo Forcano Garcia propõe discutir a conexão de canais e o uso do MCP na arquitetura. Aurelio Saraiva se compromete a trazer exemplos de processos de "refluxo" (fluxos não lineares), ajudando o time a visualizar como a arquitetura deve lidar com essas iterações.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KgFwQNc-6lHpWK5Rk6hcDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 2 de jun. de 2026

## Comitê Engineering Leadership - Transcrição

### 00:00:00

   
**Ricardo Forcano Garcia:** coñecen Chin Chime Chime é bastante famosa,  
**Eduardo Maçan:** Eh  
**Ricardo Forcano Garcia:** bastante grande. Eles estén falando sobre a transforma, de etcera. Então eu fiquei con un par de ideas que quería compartir con ves. A primeira non benvindo de volta.  
**Renato Zannon:** Olá, boa tarde, pessoal.  
**Ricardo Forcano Garcia:** Como foi? Aproveitou.  
**Renato Zannon:** Deu, deu para descansar bem?  
**Ricardo Forcano Garcia:** que fantástico. Estamos comenzando esta compart un par de que participa con founders de Debor sobre e a primeira idea era a importância da documentação, não? Eh, eu fiquei refleando sobre iso, não? Porque agora mesmo temos moitos eh traballando em facer automatizações eh de todo tipo, não? Eh, na parte máis de enxeería eu pois estar menos preocupado porque eh eu seguro que ves van a garantir que temos os sistemas para facer esa documentação etc. Mas a parte do uso de cloud para fazer automatizações no time de finance ou no te de compliance o people esos tal vez deberíamos certo esforzo para garantir que cada vez que poas una automatização que traballen també a documentação entendendo que a documentação també se pode facer con cloud con cloud ou con agentes mesmos, no?  
   
 

### 00:01:38

   
**Ricardo Forcano Garcia:** Que é un traballo extra que antes ficaba pesado, não? E a gente terminaba no facendo, mas agora mesmo é o mesmoente que está facendo automatização tambén pode facer o documentação do novo proceso automatizado, não? Mas só para garantir que que ese tipo de elementos eh comamos a poner un poco más de foco na documentación. Eso esa primeira ideal para todos ves, no? Tal vez Tiago e Nubia que están máis conectados con esforço que ases corporativas están facendo nesse sentido eh remarcar un pouco iso no inclusive pensar si sentido alguna directo. Era idea relalas world modelando iso etc. A resposta foi non e tal estamos ben avançados iso e mas o time de chime de chim e eles conheci o tema un poedido porque alguna compañía fracas no intentar internal world porque foram demasiado rápido en integrar muita informação e sen a calidade necesaria e a capa semtica near no de modo que podia ter diferentes arquivos Excel  
**Thiago Goncalves:** Sì.  
**Ricardo Forcano Garcia:** con mesma data eh entr conflicto no a data una métrica num arquivo versus una métrica no arquivo. E eu acho que o que estamos facendo de comenzar pequeno, non? Vamos a comenzar con 20 Excels, vamos a comenzar con 80 canais de slack, que é a forma de fazer bem, não?  
   
 

### 00:03:41

   
**Ricardo Forcano Garcia:** E começar pequeno, vamos a testar, vamos a garantir que a calidade da informação é boa, etcétera, non? E a partir de ahí vamos a ir poco a poco aumentando o tamaño base de conocimiento e creando también capa semántica para poder dirigir eh os entendentes entes o cloud mesmo eh aos arquivos ou aos dados eh que sea necesario en cada caso, non? un poco outra idea compartir algú comentario sobre iso. Oh.  
**Thiago Goncalves:** Sim, eu tenho eh comentário e dúvidas aí, não é verdade? É, eu a gente já discutiu, eu e você, sobre aquele desejo antigo do Sérgio de hierarquia da informação da Creditas, né? como que a gente cria uma visão hierárquica sobre informações, indicadores, das eh, e afins, eh, e fazendo alguns testes ontem com Creditos Word Model e afins, né, e até pegando um pouco daquelas discussões de semana passada da Monfle também com o Sérgio, eu vejo que essa frente que a gente tinha comentado alguns meses atrás, que não era tão relevante, passa a ser bastante relevante. Eh, porque no final,  
**Ricardo Forcano Garcia:** o novo nome cap semica, mas a final do dia é o mesmo,  
**Thiago Goncalves:** exatamente, agora é capacidade,  
   
 

### 00:05:15

   
**Ricardo Forcano Garcia:** no?  
**Thiago Goncalves:** eh, capa semântica, né? Eh, mudamos o nome, mas é, no fundo é um pouco disso. Ah, então isso me parece ser bem relevante. E o que eu percebi também é que sem o contexto dos dashboards que a que o negócio compartilhou comigo, eh, pra gente colocar ali junto com a FA, e a gente ainda nem colocou tudo porque a gente tá na primeira leva que foram 16, tem aí acho que uns 30 e poucos para serem incluídos. Eh, às vezes ele dá uma perdida e me parece que ele tá buscando mais informação no contexto amplo que a gente tem do que nessa nessa hierarquia,  
**Ricardo Forcano Garcia:** Sì.  
**Thiago Goncalves:** nessa nessa capa que a gente criou com ainda meio desorganizada com as informações que o negócio nos passou das mais relevantes. E eu fiquei refletindo um pouco sobre isso desde ontem, quando eu fiz os testes, do quanto talvez faça total sentido a gente voltar à aquela discussão da da capa semântica, mas também com uma ferramenta única de compartilhamento dessa informação. Eh, porque hoje a gente tem isso de maneira desestruturada. Então, a gente tem coisas que estão no kickite, a gente tem Excel.  
   
 

### 00:06:37

   
**Thiago Goncalves:** De modo geral, por enquanto a gente conectou o que é cheits, né? Eh, mas acho que vale a gente entender se essa seria a melhor ferramenta, porque também, né? Porque se a gente organiza essa capa com um catálogo que a gente tá disponibilizando dentro de de i platform com as definições dos indicadores, o que que tem de informação relevante ali, a gente consegue conectar isso via MCPropic Direto ou de qualquer outro provider de que a gente vai utilizar para  
**Eduardo Maçan:** Ja.  
**Thiago Goncalves:** tá consumindo esse catálogo também, que por enquanto Quanto o nosso catálogo que eu tô pedindo aqui pras áreas é me preparem um documento minimamente falando o que que tem de métricas ali dentro pra gente tentar se achar, mas a gente já percebeu que a IA vai se perdendo no meio disso tudo, né? Então talvez a gente precise desse MCP com o catálogo das informações que vai ter. Isso me parece que vai ajudar no contexto de modo  
**Ricardo Forcano Garcia:** Si, eu eu concordo con iso.  
**Thiago Goncalves:** geral.  
**Ricardo Forcano Garcia:** O único é que non sei não sei se estou seguro de ter unha ferramenta única, non? Porque eu entendo, precisamos ter esa capactica, essa hierarquía e de novo, eh, para min a conclusão é que non deberíamos correr en incorporar máis informação na base de conhecimento, também porque simplemente con temos agora mesmo que pequeno, 20 arquivos Excel, 80 canais, etcétera, ya o salto é importante.  
   
 

### 00:08:13

   
**Ricardo Forcano Garcia:** que os testes que eu fez eh on foron bastante boas as respostas, não deusas métricas particulares das vius ou inclusive dados bu entendo que estaba misturando a a miña base de coñecimento pessoal con base de coñecimento do Creditas World Model, mas eu percebi una meloría clara, non? con con una base de coñecimento partida bastante pequena tal prisa en ir aumentando o contrario trataría de ir aumentando con criterio, con hierarquía e creando capa semántica ao mesmo tempo, no para garantir porque o risco es correr e logo ter una base de conocimiento que no é útil porque temos tantos dados, tant informações que no sabemos da calidade, então va a ficar eh no útil para todo o mundo e vamos a fracasar Non, mellor pouco a pouco e tal vez estamos capturando só o 20% do potencial,  
**Thiago Goncalves:** Kom.  
**Ricardo Forcano Garcia:** mas o 20% estamos facendo ben con calidade e tendo certeza de que as respostas  
**Eduardo Maçan:** M.  
**Ricardo Forcano Garcia:** son boas, etcétera, etcétera. Non esa era para min a miña conclusão. Agora que iso implica ter unha ferramenta única de acceso? Eu não sei, porque de novo o feedback de compañías foi que ras compañías un modelo descentralizado, non?  
   
 

### 00:09:30

   
**Ricardo Forcano Garcia:** que no base de conocimiento única colecta todos os dados de SL de transcri eto que es un accocentralizado a allí donde allí onde as informações residen no slack no drive etc a dúvida respecto que você falou  
**Renato Zannon:** Pô, eu eu ia até perdi os últimos desenvolvimentos aí nesse tema,  
**Eduardo Maçan:** Так.  
**Renato Zannon:** mas uma coisa que eh eu percebi investigando isso antes de sair de férias, sai de férias, é que é assim, tem empresas inteiras lidando com esse problema, certo? Sobre, eh gestão de contexto, sobre gestão de base de conhecimento, etc. E uma em particular que me chamou atenção quando eu tava investigando foi essa ZEP.  
**Eduardo Maçan:** Ja.  
**Thiago Goncalves:** Ah,  
**Renato Zannon:** Deixa eu mandar o bem.  
**Thiago Goncalves:** essa Z apareceu em nas minhas pesquisas aí  
**Renato Zannon:** É,  
**Thiago Goncalves:** também.  
**Renato Zannon:** eu dei uma boa lida. Inclusive tem uma uma versão open source do programa dele, mas enfim. Eh, e a ideia é construir uma base semântica de conhecimento que inclusive tem uma noção de validade da informação no tempo, que é algo que acho que muito rapidamente a gente vai começar a bater, né, que é a informação pode ser válida hoje e não ser válida a semana que vem, porque, enfim, como decisão rodou, etc.  
   
 

### 00:10:52

   
**Renato Zannon:** Então, ter uma base de fatos e que tem uma validade, que podem entrar em conflito entre si e um eh sobrescrever outro porque é mais recente. Acho que ter isso no design em si é algo que vai acabar sendo necessário. E aí eu fico na dúvida do quanto a gente vai querer construir isso internamente, porque me parece que é algo bastante complexo e até uma, entendo que é uma questão meio de de em pesquisa ainda, né, em desenvolvimento no mercado. Ja.  
**Thiago Goncalves:** Mas essa essa Zep, pelo que ela me apareceu no nas pesquisas sobre memória transversal aqui para acreditas, que não necessariamente ente é uma memória interna pra gente, né? a memória pros agentes que a gente tá construindo. É, de modo geral, só fiquei na dúvida se quando você aprofundou ali, ela tem essa visão de ser mais uma memória pros agentes que vão fazer atendimento e afins, ou se ela tem ela tem relação com essa construção de memória mais eh organizacional, né, mas de gestão do conhecimento.  
**Renato Zannon:** Pô, é, eu tava pesquisando mais essa linha de gestão de conhecimento, tá? Mas é uma ferramenta genérica, eh, que a princípio se promove para atender os dois casos, por mais que esse lado de atendimento ao cliente seja que eles trazem à tona no na homepage e tal, mas minha ideia é experimentar para esse lado mais institucional.  
   
 

### 00:12:19

   
**Eduardo Maçan:** É,  
**Thiago Goncalves:** Ja.  
**Renato Zannon:** M.  
**Ricardo Forcano Garcia:** Eh,  
**Eduardo Maçan:** eu acho que eventualmente A mesma ferramenta serviria para duas instâncias diferentes, né? Eu não sei se usaria a mesma instância para tentar tratar os dois casos, porque acho que o risco da gente misturar informação interna com memória de agentes é grande,  
**Ricardo Forcano Garcia:** Sì, eu acho que son dos desafios diferentes,  
**Eduardo Maçan:** né?  
**Ricardo Forcano Garcia:** no? Uno é relevante desde o punto de vista operacional, não? a a memória, contexto dos agentes operacionais que van estar falando con clientes, executando tarefas do backoffice, etcétera. O nivel de control e maturidade tem que ser ben alto. Outra cosa e o contexto organizacional que queremos ter calidos convivir con certo grado de de ego eh un pouco maior, non? Má e o desafío é distinto en as fontes de dados, etcétera, non? Non, mas eu a por exemplo nos meus testes, eu teve esse problema, não de qual é o último dado disponível, non? Porque o Cloud me me trouxe o o dado de abril, ele mesmo estaba falando que poderia buscar o o dado de maio. Então talvez no skill deberíamos ter eh deuna forma desenvolvido iso, non?  
   
 

### 00:13:35

   
**Ricardo Forcano Garcia:** tratar sempre de ter os datos máis actualizados o lar fontes de maior calidade para logo incorporar eh esa metadata a través da capa semántica, non? Mas en cualquier caso é un tema en evolu a outra idea que pod compartilhar tamén con vostedes de a miña conversa con nos founders de etcétera, é que todo o mundo ten a sensação de ir por detrás. F tranquilos no somos nosotros sensa de que parece que vamos por detráudan rápido, inclusive as compañías má avanzadas ten esa sensa de que van por detrás, no? Eh, mas eh eh porque non comentaba iso porque estos temas son moito novos, aínda non existe una solución clara eles, temos que ir traballando, evoluindo, mas o único era essa essa idea de eh no correr demasiado, no ir demasiado rápido en expansão da base de conocimiento de Greitas W mod era o punto principal avanar para conectando con iso, no? E a outra parte da memoria para os aentes e Tiago se pode compartir tal vez en 15 minutos un poco o que venimos falando nos últimos días sobre iso, non?  
**Thiago Goncalves:** Posso Posso, posso sim. Eh,  
**Ricardo Forcano Garcia:** Co?  
**Thiago Goncalves:** deixa eu vou compartilhar um aqui aquele nosso Ricardo, que a gente faz os versionamentos aí da plataforma para apresentar para pros investidores.  
   
 

### 00:15:19

   
**Thiago Goncalves:** Eh, mas acho que mais para trazer contexto para todo mundo do que a gente discutiu. E aqui tem um pouco de relação com o tema que a gente tá discutindo de memória, que no final a memória pro nosso agente aqui também é um conceito muito parecido com a memória pros e agentes de modo geral. Então aqui é parte da plataforma de como creditas, né? Deixa eu fechar isso daqui só para melhorar aí. Eh, e o que que eu queria trazer aqui para vocês, na verdade, é mais do que a gente vem discutindo em alguns temas lá também com I Factory como um todo, com II Platform, eh, os conceitos fundamentais de memória, eh, com um desenho aqui ainda mais teórico do que de fato prático, como integrar isso com só ecossistema e afins, mas pra a gente entender o que que faz sentido da das discussões que a gente tá tendo lá pro uso de memória atualmente. Qual que é o nosso estado atual? Tá eh simplificando muito aqui. Aqui tá todo o nosso ecossistema que a gente tem por enquanto de criação de agentes. Então, a gente cria agente no Leng Flow, a gente cria no Leng graph, né?  
   
 

### 00:16:35

   
**Thiago Goncalves:** Eh, estamos testando se erra, tem o CRE, mas isso daqui também provavelmente a gente vai desativar daqui um tempo. Tem o N8N e tem o o club, que ainda não temos um agente que vive lá sozinho, que não seja na nossa máquina. Eh, e o desafio é, a gente tem as factories hoje, principalmente a do Decker, construindo a um conceito de memória, eh, um conceito de memória e fatos que ontem a gente tava discutindo, na verdade, e na realidade é só uma praticamente uma replicação, na minha visão, da long. Então, a lo application se resolvendo, a memória que eles estão criando lá, talvez ela nem faça tanto sentido. Eh, mas de qualquer maneira, eh, esse agente que é criado lá, ela tem uma memória lá em C, em CX, a gente tem um agente com uma outra memória. E esses agentes, de modo geral, eles não compartilham essas memórias, essas informações que eles vão descobrindo e armazenando sobre eh o cliente. E além disso também são memórias muito episódicas, né? eh elas acontecem a cada sessão. A discussão nossa agora nesse momento é: tá, como é que a gente cria uma memória transversal, onde eu armazendo fatos sobre o cliente, mas eu também recupero informações sobre o cliente que existe nas nossas bases, porque no final a gente tem praticamente todas as informações.  
   
 

### 00:18:05

   
**Thiago Goncalves:** né? E olhando para uma visão de futuro, onde a gente vai ter agentes de front skills, a gente vai ter agentes de back end muito mais atômicos, os agentes de backends, não, né? os agentes de BEC ali, de BECOF muito mais atômicos, responsáveis por uma etapa muito específica de uma jornada, por exemplo, ou algo do tipo, não necessariamente eh esses agentes precisam ter eh toda a informação necessária. eles precisam saber daquela informação que eles precisam para executar determinada tarefa. Eh, beleza? Dito esse contexto, ah, e uma complexidade, como que a gente compartilha essa memória com agentes que são criados dentro da nossa plataforma hoje de de EI, que são principalmente os das IA Factor, mas eu tenho agentes que não estão sendo criados nessas plataformas. Eh, e tá tudo bem, porque na verdade são agentes que vão ser criados fora, talvez na Sierra, talvez em outras ferramentas, mas como eles têm acesso a a essa informação, eh, também, tá? Com isso, a gente pesquisou bastante sobre padrões de arquitetura em relacionadas a memórias e afins. Pode falar,  
**Eduardo Maçan:** Concluir, Thaago. Depois eu  
**Thiago Goncalves:** não?  
   
 

### 00:19:20

   
**Thiago Goncalves:** Beleza? Então, eh, a gente fez uma uma pesquisa sobre padrões de de arquitetura também aqui e quais são os  
**Eduardo Maçan:** pergunto.  
**Thiago Goncalves:** componentes fundamentais eh pra criação dessa memória e qual que é o papel de cada uma das memórias. A gente chegou numa conclusão que nós temos quatro tipos de memórias dentro do, na verdade, são três tipos de memória com um orquestrador eh dessa memória como um todo, né? Então eu tenho o memory orquestrator, que na verdade é uma camada de conexão entre os agentes e todas as memórias, que faz a configuração de TTLs, por exemplo, de cada uma da das memórias, garante, por exemplo, governança das memórias, retenção, resolve identidade, se precisa ter algum tipo de resolução de identidade. Então, é uma camada entre os agentes e a memória. E eu tenho hot memory, que são as memórias de curto prazo, eh assim chamadas. Eu tenho as Episodic Memories. Essa para mim é a mais interessante e talvez a mais eh diferente num primeiro momento do que a gente tem. A única informação que talvez a gente não tenha hoje dentro das nossas aplicações, plataformas e que ela pega as as informações eh desestruturadas de uma conversa e cria, que é o que chama de intentes, né?  
   
 

### 00:20:43

   
**Thiago Goncalves:** são as intenções ali sobre aquele cliente, as informações daquele cliente. E aí eu tenho a contextual memory, que nada mais é do que, na verdade, o contexto sobre aquele cliente ou sobre a jornada que ele tá eh executando e afins. Então, é uma informação mais de longo prazo, que seria a memória eh de longo prazo. Todas essas memórias elas precisam estar conectadas ao nosso ao nosso ecossistema de aplicações. que para mim é muito communication platform, né? Então, os fermentos da eh porque é muito informações que vêm da das plataformas de comunicação, dos ferramentas de comunicação e a contextual memory que eu posso trazer da da CDP, por exemplo, como uma visão 360 do cliente, onde eu tenho a grande maioria das informações e interações daquele cliente que ele já teve dentro da Creditas com eh dados de tanto de behavor quanto também dados de dados dados eh internos dos produtos que eles têm, dados de eh internos com quais campanhas eles já foram impactados, esses clientes, quando é o lead, quando foi a última visita e afim. Então tem o n informações. Daqui a pouco eu entro um pouco mais no detalhe, mas vou abrir para para mais  
**Eduardo Maçan:** Tá bom.  
   
 

### 00:22:04

   
**Eduardo Maçan:** O meu, o meu ponto é que eh agora mudou um pouquinho durante a sua,  
**Thiago Goncalves:** 19,  
**Eduardo Maçan:** a sua explicação, porque acho que a camada de baixo tava escondida aqui no momento que eu que eu levantei a mão, mas eh eu entendo que assim,  
**Thiago Goncalves:** p\*\*\*\*.  
**Eduardo Maçan:** hot memory, memória de curto prazo, coisas que estão acontecendo dentro daquele contexto imediato, daquela conversa que tá acontecendo episódico, uma síntese do do de um passado um pouquinho mais longo, que pode ter mais de uma sessão de conversa envolvida ali. E o contextual aqui da esquerda paraa direita, a gente tá colocando uma eh um nível de sedimentação, de concretização dessa memória mais alto. Então eu imagino que ali eh quando a gente tiver falando, por exemplo, de uma de um lead que tá sendo trabalhado, que tá dentro do de um de um eh de uma long, a gente tá falando de usar isso dentro dessa memória contextual dentro as informações da transação que estão acontecendo. aqui. E aí foi um gap que para mim apareceu, que a gente tá falando da do customer Data Platforma, que me parece ser uma coisa curada após essa transação com os fatos já estabelecidos, mas tem isso que a gente vai tá tratando seja por agente, seja pela transação na web, a gente também vai falando de um contexto importante que a gente tem que levar aqui.  
   
 

### 00:23:34

   
**Eduardo Maçan:** que talvez tenha sido,  
**Thiago Goncalves:** Eu  
**Eduardo Maçan:** não tenha sido levado em conta e faça parte dessa memória contextual,  
**Thiago Goncalves:** tenho dúvida se isso estaria na memória contextual ou se estaria numa conexão direta do  
**Eduardo Maçan:** acredito.  
**Thiago Goncalves:** MCP com o agente que ele pega hoje qual é o estado da LOAN application, né, e traz isso talvez para Hot Memory, porque eu entendo que o estado da Lowan Application talvez ela deveria estar dentro da Hot Memory porque a  
**Eduardo Maçan:** Sì.  
**Thiago Goncalves:** Hotmory ela pode ser tanto algo muito pontual de uma sessão de atendimento, e aí a gente não tem definição para isso ainda, mas na realidade talvez ela possa ser um pouco mais longa, que, por exemplo, a Hot Memory, eh, dentro do contexto de um agente de sales, eh aquele agente tá numa sessão de atendimento com aquele cliente, aquele cliente saiu, eh, eu posso ter um agente de, eu posso ter um agente, na verdade, de marketing que vai acessar essa memória sobre aquele cliente que pode estar na Hot Memory, talvez, eh, e afins, eh, para tá impactando ele com uma campanha de CRM ou alguma coisa do tipo. Eu tenho só dúvida de onde que isso estaria propriamente dito ou ser acessado direto via  
**Eduardo Maçan:** Tá.  
   
 

### 00:24:51

   
**Eduardo Maçan:** Não,  
**Thiago Goncalves:** MCP.  
**Eduardo Maçan:** agora que você mencionou o MCP das APIs, ficou ficou claro ali de onde isso tá no no  
**Thiago Goncalves:** É,  
**Eduardo Maçan:** diagrama.  
**Thiago Goncalves:** o contextual eles trazem que é muito mais uma visão mais de longo prazo mesmo assim, sabe? E já a low application eu vejo mais como algo que vai acontecendo durante aquela etapa. Então é um contexto geral do cliente, cara. Qual que é o score dele? Quais produtos ele já teve? Quais são os pontos que a gente sabe sobre ele? Então é uma visão mais histórica, na minha percepção, assim, se ele tem parcela em atraso, se ele não tem parcela em atraso, eh qual é o score da BVS,  
**Eduardo Maçan:** Acho que um um ponto do meu comentário se verifica,  
**Thiago Goncalves:** coisas assim, sabe?  
**Eduardo Maçan:** né? Quanto mais paraa direita nesse diagrama, mais consolidadas essas memórias são  
**Thiago Goncalves:** Sim, sim.  
**Renato Zannon:** Pô, é, meu meu comentário acho que ia na linha do da do Maçã, mas eh certeza que o time já tá pensador nisso, mas ponto muito importante aqui é a gente pensar em quão atualizada tá essa informação, porque a partir do momento que eu tenho um lugar em que eu posso ter um estado, eh, independente da L application, sobre a LAN Application, aquilo pode sair de sincronia, né?  
   
 

### 00:26:06

   
**Renato Zannon:** A gente não pode assumir, por exemplo, que toda a alteração de estado da LC vai ser a partir do agente para de modo que toda a atualização vai est lá necessariamente. Então eu posso, sei lá, ter feito algo via o agente, depois abrir meu app e fazer uma paradinha, depois voltar pra gente. Não pode acontecer do a gente tá com uma visão errada sobre qual que é o estado atual.  
**Thiago Goncalves:** Eh,  
**Renato Zannon:** Então eu eu enxergo que a gente tem que ser bem cuidadoso sobre o que que a gente considera como essa informação consolidada aqui e mais errar em partir para tu primeiro e garantir que o agente vai ter uma informação mais atualizado possível do que correr o risco de tomar decisão ali com base em informação errada e acabar, por exemplo, falando algo errado pro cliente, algo assim.  
**Thiago Goncalves:** É, eu concordo. E aí aqui eu tenho até uma dúvida nesse desenho, que aí é uma dúvida que a gente vai ter que explorar, porque no final tanto a hot memory e do jeito que ela tá desenhada aqui para mim, ela ela não precisaria existir, talvez, eh, porque eu poderia pegar todas essas informações direto das aplicações. Então, se eu já tenho essas informações organizadas ali, eu posso buscar ela direto. Não, talvez não seria onde eu começaria a atacar.  
   
 

### 00:27:25

   
**Thiago Goncalves:** Ja  
**Ricardo Forcano Garcia:** Si, mas mas o o tema es eh o que estamos tratando de fazer é ir um paso mais allá a dos dados que tradicionalmente temos estruturados dentro dos  
**Thiago Goncalves:** Sì.  
**Ricardo Forcano Garcia:** aplicativos, dos sistemas, etcétera, non? Porque como falan, calquer dado que oye está estructurado dentro de una base de dados, dentro de un aplicativo determinado, un componente da plataforma, etcétera, había lógica e conectar con ese aplicativo para accesar os dados e no temos problema, no má o punto todos esos dados no estructurados que a gente não integrendo uso deles agora mesmo como incorpor en esa capa de memoria, no? E incluindo caso típico son as conversas eh no no estruturadas con clientes, no? Mas também pode ser como os clientes interactúan os diferentes canais, no? Que entendo que en algún punto podemos ter esa información, mas não está integrado em componentes de forma estruturada,  
**Thiago Goncalves:** Eh,  
**Ricardo Forcano Garcia:** não?  
**Thiago Goncalves:** essas duas informações para mim vem dessa e dessa daqui, tá? esses dois tipos de de informação. Inclusive a Episodic Memory, por exemplo, a gente já tem uma feature na plataforma, que é uma feature que faz o resumo de todos os atendimentos realizados via plataforma de comunicação.  
   
 

### 00:28:55

   
**Thiago Goncalves:** Provavelmente estender esse prompit que já existe para ele capturar as intenções do cliente, eh, não seria algo tão complexo de se fazer. e armazenar isso, por exemplo, em um banco. A complexidade que existe numa exotic memory é muito do que o Zanon comentou, eh, que quando ele tava falando da Getszap, que foionde eu caí lá. Eh, essas eh essas episódios que memories, por exemplo, geralmente ela vai ser armazenada em um vector database, qualquer coisa do tipo, mas existiam várias regras ali. Quando eu sobreponho uma informação daquele cliente, por exemplo, que daqu que ele tá falando, ou eu acumulo todo esse tipo de informação, qual é o meu grau de confiança em relação a essa informação? Na minha primeira percepção, fazer com que a gente extraia informações úteis das conversas com esses clientes me parece ser algo relativamente simples, entre aspas. tem que ver o quanto a gente consegue tirar isso com confiança, mas a complexidade para mim tá toda na gestão dessa memória para fazer com que ela seja útil de fato, quando sobrepor, eh, quando não sobrepor, qual é o grau de confiança daquela informação e afins, mas eh é um bom ponto. Fala aí,  
   
 

### 00:30:18

   
**Aurelio Saraiva:** Eh,  
**Thiago Goncalves:** Orel.  
**Aurelio Saraiva:** eu não sei se na nas suas pesquisas aí, né, você chegou a verificar como que o mercado tá fazendo para construir essas memórias, né? fazer uma coisa construir a partir de hoje com os agentes, né? Outra coisa é eu ter, talvez eu pegar um histórico de se meses a minha base de dados estruturadas, né, com informações contextualizadas e construir essa memória, né, para ser utilizada pelos agentes, né, porque eu imagino que é momento que eu vou escalar eh escalar uma operação com agente, né, eu preciso no mínimo ter uma uma base ali, talvez certa forma estruturada, né, para não começar do zero com esse cliente, né, e talvez o esforço para produzir essa memória seja alto a ponto de ou ter que eh o cliente na ponta tá interagindo e ele não tem informação suficiente sobre o cliente,  
**Thiago Goncalves:** Uhum. Bom ponto.  
**Aurelio Saraiva:** né?  
**Thiago Goncalves:** Eh, basicamente o contextual memória. Aí depende, tá bom? todo o contexto daquele cliente que já existe,  
**Aurelio Saraiva:** Uhum.  
**Thiago Goncalves:** eles trazem isso dentro da contextual memory. Contextual memory, então informações transacionais desse tipo que a gente tava falando, que a gente já tem.  
   
 

### 00:31:28

   
**Thiago Goncalves:** Quando a gente tá falando desse contexto de memória,  
**Aurelio Saraiva:** Угу.  
**Thiago Goncalves:** de pegar as informações estruturadas que acontecem dentro de uma conversa, eh, geralmente eles estão trazendo um contexto com, sei lá, três meses ou os clientes mais relevantes ou alguma coisa do tipo. É um recorte, eh, que aí processa isso em bet para criar essas memórias de quem tá dentro de um fluxo que a gente define que a gente quer um recorte. Eh, o framework mais utilizado hoje para esse tipo de de episódic memory é o Main Zero. Não sei se vocês já ouviram falar nele, que inclusive a gente vai fazer uma demo na próxima sexta-feira, eh, aqui com o Lucas da I Factory, que já testou. Basicamente ele faz é um concorrente do do Zap mesmo. Eh, basicamente ele faz todo esse processo de gestão dessa memória episódica.  
**Aurelio Saraiva:** M.  
**Thiago Goncalves:** E aí é um pouco parecido com também a feature nova que a Tu lançou de memória. Muito similar. Só que o da Tuilio ele não faz um reprocessamento. A gente não consegue rodar um bet lá na tuilha e fazer. ele vai fazendo isso agora com todo o processo de atendimento que vai eh sendo construído, né?  
   
 

### 00:32:54

   
**Thiago Goncalves:** Então tem alguns frameworkers que ajudam nesse nesse processo aí, algumas plataformas que estão tão sendo estão com esse foco especificamente. A Mener acho que é a mais  
**Aurelio Saraiva:** Uhum. Legal. Eh,  
**Thiago Goncalves:** popular.  
**Aurelio Saraiva:** porque eu imagino que o momento que a gente quiser expandir um pouco mais a utilização, né, no mínimo a gente deveria pegar os nossos clientes e ter uma memória estruturada ali, né, eh, digamos assim, organizada, pra gente conseguir oferecer um bom atendimento para esses clientes,  
**Thiago Goncalves:** Sim, sim. Ah,  
**Aurelio Saraiva:** né?  
**Renato Zannon:** No.  
**Thiago Goncalves:** e aí eu acho que tem um ponto super importante dessa discussão que para mim é não confundir a memória com a visão 360 do cliente,  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Pois  
**Thiago Goncalves:** que para mim são coisas que são relativamente diferentes e aí vira e mexe a gente eh  
**Aurelio Saraiva:** Sim, sim.  
**Eduardo Maçan:** é.  
**Thiago Goncalves:** do ponto de vista de negócio, às vezes ali eh pode-se parecer a mesma coisa, mas são coisas diferentes.  
**Ricardo Forcano Garcia:** son diferentes pernadas  
**Thiago Goncalves:** São diferentes, mas estão conectadas.  
   
 

### 00:33:50

   
**Thiago Goncalves:** Só que geralmente a memória se alimenta da visão 360. Então, eh, não é a visão 3, a memória que vai popular a visão 360, né? Pode trazer a informação  
**Ricardo Forcano Garcia:** Entendo que avisado 360 alimenta sobre o contextual memory para  
**Thiago Goncalves:** isso,  
**Eduardo Maçan:** E cada uma dessas memórias tem uma um prazo de inspiração que eu acredito que seja menor do que a  
**Thiago Goncalves:** isso.  
**Eduardo Maçan:** informação da visão 360, né? Porque até para ela poder ser regerada com mais frequência.  
**Thiago Goncalves:** É, é isso  
**Ricardo Forcano Garcia:** para ver se eu entendi bem. Sou a simplificar mo, mas es a a melhor forma de garantir que entendi.  
**Thiago Goncalves:** mesmo.  
**Ricardo Forcano Garcia:** Hot memory seria a memória do momento, não? Quando una conversa ou un evento está acontecendo agora mesmo e o contexto daento para o tempo real poder fazer algo, não? Hot memory como nome indica, não? episodic memory. Entendo que sobretudo o tema que ver con eh conversas, não conos estruturados que tipicamente son conversas de agentes conversacionais  
**Thiago Goncalves:** Isso.  
**Ricardo Forcano Garcia:** con clientes.  
   
 

### 00:35:07

   
**Ricardo Forcano Garcia:** Ao longo do tempo van acontecendo. Temos un histórico de conversas, non? Eh, falamos episódica, es como memoria conversacional máis que episódica, porque episódica puen ser roados tambén o dado pagamento da parcela episódico, mas não é conversal, no context memory ser a conecta  
**Thiago Goncalves:** Sì.  
**Ricardo Forcano Garcia:** con 360 cliente, no traer avisado 360 cliente que ser relevante para osentes,  
**Thiago Goncalves:** É isso mesmo. Tá, tá, tá certinho. Só o hot memory aqui que ainda não existe uma uma,  
**Ricardo Forcano Garcia:** Não.  
**Thiago Goncalves:** na minha percepção, ele é um pouco mais amplo. É, ele pode ser exatamente uma memória que eu tô utilizando na minha sessão de atendimento, mas ele pode ser uma memória que é uma memória de médio prazo. O médio prazo que eu quero dizer é, a gente sabe que um cliente creditas, o fluxo de atendimento de um cliente creditas é de 30 dias, por exemplo, que é entre fazer um lead, de fato, definir se ele vai fechar ou não e afins. Então, ele pode ser uma memória que é naquela sessão do atendimento,  
   
 

### 00:36:17

   
**Ricardo Forcano Garcia:** Sì,  
**Thiago Goncalves:** mas ele também pode ser uma memória que a gente estende ao nosso fluxo do processo de venda, que pode ser compartilhado  
**Ricardo Forcano Garcia:** sería mesmo che seria mesmo que dier e a seso eh pode durar 30 días, non?  
**Thiago Goncalves:** Exatamente.  
**Ricardo Forcano Garcia:** Eh,  
**Thiago Goncalves:** Exatamente.  
**Ricardo Forcano Garcia:** de algunha forma. OK, perfecto. Eu acho iso temos que passar ao seguinte tema.  
**Thiago Goncalves:** Exato.  
**Ricardo Forcano Garcia:** Mas eh buo importante ir falando deste tema, non? Porque temos que ir facendo criterio e e comeando a criar, não os componentes para poder criar esa base que vai ser fundamental para o performance dos dosentes, non?  
**Thiago Goncalves:** Sì.  
**Ricardo Forcano Garcia:** Eh, logo naenda tres puntos que ten que ver con arquitectura, não?  
**Eduardo Maçan:** M.  
**Ricardo Forcano Garcia:** E o primeiro é essa conversa que cono durante o último imperson sobre a arquitectura para dar soporte a esa fase de consideração eh prvia a presentação da proposta, não? que temos temos una reunião eh marcada e na próxima semana no imperson para falar de iso e condio, mas não sei, talvez eh Aurélio, mas ambos estiveram nessa conversa e non não me detendría moito agora iso porque é un tema complexo e vamos a falar no inerson,  
   
 

### 00:37:43

   
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** อ  
**Ricardo Forcano Garcia:** mas simplemente mais para preparar essa reunião. Entendo que o conceito principal una cosa é o processo que a nova arquitectura de autoequity está habilitando desde o momento que temos cliente até a formalização da proposta que bastante estruturado, que luego pode ter refluxos varias queremos paralelizar a colecta de dados eter bastante estruturado e a nova arquitectura resolve iso a resolve con flexibil idade e habilitando casos de refluxo, etcétera, mas o punto é qual é a arquitectura para o que é previo a iso, não? A fase na que o cliente está simplemente facendo una simulação que é dar unha viada a tasas de créditas ou produtos de créditas en etcera?  
**Eduardo Maçan:** Sim, eu puxei essa essa conversa hoje pela manhã com o com o Aurélio, com o o Jonatas e com o Ronaldo ali. É porque eu acho que o Jonathas não conseguiu participar porque ele ficou doente. Eh, ele mandou uma mensagem depois para mim porque acho que a gente tem assim, primeiro, inseguros é um ponto em que eles estão olhando agora dentro da nova arquitetura, porque uma vez colocado o que eles têm no ar, ah, o próximo passo é como é que a gente engaja mais as pessoas para gerarem os leads ali e caírem lá.  
   
 

### 00:39:12

   
**Eduardo Maçan:** Então, é parte do design do da nova arquitetura deles também fazer essa revisão de produto. E uma diferença do de da arquitetura de seguros para para as demais de home e de altos, é que lá eles estão mais no controle fim a fim, né?  
**Ricardo Forcano Garcia:** M.  
**Eduardo Maçan:** A a um dos pontos que a gente tava discutindo hoje é que essa essa discussão ela passa bastante por por experimentos que a gente inclusive já fez no topo do funil ali em Aquisition. Então acho que eh como você disse, a discussão é um pouco complexa porque ela já teve algumas interações no passado. Do ponto de vista de arquitetura, eh a gente identificou algumas oportunidades que a gente tem ali, né? Porque essa conversa mais simplificada do cliente antes de passar para uma coisa mais estruturada de de formalização, né, de de eh originação ali que que a gente tem, a gente pode eh ter uma espécie de memória de mais curto prazo ali também, algo nesse nessa linha que a gente vai eh obtendo a partir das interações do  
**Ricardo Forcano Garcia:** Так.  
**Eduardo Maçan:** cliente. a gente pode olhar para ele. E aí eu não sei o quanto disso, Thiago, já foi implementado no passado em termos de eventos, pra gente de repente ver quantas simulações ele faz, qual foi o valor mínimo, qual foi o valor máximo, qual foi a o número de parcelas pra gente ir construindo algum contexto sobre aquele cliente antes dele passar para, né, e até pra gente direcionar ele de uma forma mais assertiva para pra fase do, olha, agora que você sabe mais ou menos, pra gente seguir adiante, te dar uma informação mais precisa, a gente vai precisar vai coletar mais dados,  
   
 

### 00:41:03

   
**Eduardo Maçan:** né? Antes da gente fazer essa transição, a gente pode construir alguma inteligência e armazenar numa camada um pouco mais volátil de informação ali. Porém, eu acho que acho que um ponto importante pra gente ter nessa discussão é avaliar um pouquinho do que já foi feito nessa nessa frente com algumas interações que a gente teve aqui, já percebemos que que aconteceram. Aí, Thiago, não sei se Ah, o Aurélio levantou a mão. Deixa ele cumprimentar.  
**Aurelio Saraiva:** Eh, E no ponto que eu trouxe de manhã ali, inclusive, ô, ô, Ricardo, que é OK, né, a gente vai puxar essa conversa, né, e para começar desenhar alguma coisa em relação a isso, né, e só que um ponto que eu comentei com maçã de manhã aí, né, que hoje a a limitação nesse ponto, né, pra gente inclusive discutir arquitetura, eh, a dificuldade não está em arquitetura, tá, Ricardo, a dificuldade aqui tá no time de modelagem de crédito, né? É esse time, né, que define ali se é se é dois parâmetros, se é 10 parâmetros, se é 15 parâmetros, eles é que tem que construir, né, uma modelagem de crédito que faça sentido pra gente flexibilizar, né, a a taxa de juros, né, para então conseguir construir as propostas, né?  
   
 

### 00:42:27

   
**Aurelio Saraiva:** Então é um ponto eh é extremamente importante a gente ter esse time muito próximo aqui, né? Porque não adianta a gente desenhar aqui uma proposta de arquitetura para suportar alguma coisa assim e o time de modelagem não está próximo e simplesmente eh não modelar, né? Porque se eles não modelar, né? Qualquer coisa que a gente faz aqui é é puro achismo de eh sem envolver sem envolver área de negócio de que é responsável por isso, tá?  
**Eduardo Maçan:** e e até a questão de produto, como é que a gente conecta isso com as experiências do cliente via agentes, né, via WhatsApp, na web. Então tem ali uma, acho que até o meu comentário antes de passar para você, Thiago, foi que a gente, eu acho que a gente como em tecar a discussão. Eu acho que a gente teve esse call de começar a puxar isso. Então a gente poderia falar: "Olha, poderíamos ter algo nessa linha, mas pra gente definir o que precisa ser construído, a gente vai precisar ter alguns direcionamentos de produto e negócio e também essa essas questões que o mais específicas ali de pring o Aurélio levantou. Então acho que esses são os pontos que a gente tem que puxar a partir daqui.  
   
 

### 00:43:32

   
**Aurelio Saraiva:** Uhum. É, essa parte de pr só rapidinho, ela é conhecida também, ô Ricardo, como tabelão, tá? Então você vai escutar esse termo aí em alguns em alguns cenários, certo?  
**Ricardo Forcano Garcia:** H  
**Thiago Goncalves:** Só, só uma dúvida aí que eu que eu fiquei no problema que a gente tá querendo resolver. a gente tá querendo fazer uma uma oferta antecipada, tipo um pré-aprovado antecipado. Fiquei na dúvida. Qual é Oh.  
**Eduardo Maçan:** Acho vale aqui uma um complemento do do reco, mas assim, o que tem o que ficou na minha cabeça é a gente precisa ter uma conversa com o cliente para ir direcionando ele sem a o compromisso de entregar documentos e etc. eh no momento em que ele tá apenas considerando um um empréstimo e tá vendo quais são as, sei lá, os limites dele ali sem muito comprometimento de informação, entendeu? M.  
**Thiago Goncalves:** Legal. Eh, eu não sei exatamente esse ajuda aqui, mas só queria mostrar para vocês bem rápido, eh, minutos sobre isso. É que se não é um cliente novo, se é um cliente que a gente já tem algum tipo de informação ou se, na verdade só é um cliente que a gente sabe que ele tem um BVS, por exemplo, um que ele tem um score da BVS.  
   
 

### 00:44:54

   
**Thiago Goncalves:** E e aí o score da BVS a gente tem para 100% das pessoas que chegam aqui no Acreditas. Eh, basicamente todas essas informações elas estão na CDP. Eu não sei o quanto que vocês conseguiriam utilizar isso ou não, né? Mas tipo, aqui é o profile, né? Que eu pego uma pessoa específica que apareceu aqui na na Creditas. Então, por exemplo, essa daqui primeira atividade dela foi há um ano, a última foi alguns segundos atrás. Então, vai atualizando isso daqui em real time, né? Se eu pego essa Mônica aqui, eu tenho uma porrada de informação dela, por exemplo. Tenho as informações de BVS, tem informação de pré-aprovado. PVS tá aqui. Informações. Iss daqui é um pré-negado, então no final não não é bom. Eu tenho um monte de coisa, inclusive eu tenho um score eh tem bastante campo, então não não sei se vou achar, mas a gente tem um score que é o score da intenção da pessoa de continuar a conversa em um é é a intenção dela de adquirir, que é um score feito pelo time deita prótas.  
   
 

### 00:46:04

   
**Thiago Goncalves:** Eu acho que essa daqui, se eu pegar esses aqui, especificamente,  
**Ricardo Forcano Garcia:** Sì, maso a parte de dados no que é importante, mas que fale comento depois que temos  
**Renato Zannon:** Bom, não, só e um comentário bem rápido,  
**Thiago Goncalves:** F  
**Renato Zannon:** só ia dizer que esse tema aí de das simulações antecipadas, a gente já fez algumas interações disso no passado e a gente até reduziu, pelo menos o histórico que eu tenho, o volume e antecipação que a gente dá, porque tem uma grande chance de frustrar o cliente, né, do tipo de você dar uma percepção para ele que ele vai conseguir uma taxa melhor ou um valor maior do que ele de fato vai conseguir depois das análises. Eu lembro disso na época que eu tava em home, então a gente até diminuiu e jogou para depois da análise de crédito, depois de laudo, etc.  
**Ricardo Forcano Garcia:** Si, iso tamén pode ser, non? Eu ao que o o problema é para a parte que acontece desde que facemos una proposta hasta que terminamos todo o proceso de originação formalização, etcétera, temos un avisado da expensa do cliente e temos una arquitectura que soporta iso falando de autoequity, mas vamos a ter para todos os produtos, non? A pregunta es para a parte previa, o proceso previa que simplificando moito sería o proceso de discovery do cliente dos produtos, as condições, o pricing da créditas quando o cliente está comando a diferentes posibilidades em paralelo, etcétera.  
   
 

### 00:47:38

   
**Ricardo Forcano Garcia:** Precisamos o mesmo precisamos ter primeiro como falaram é un pouco inevitável, não se avisado de negócio de produto de modelagem, de pren que é o que a CRDAS quere ofrecer. ao cliente que que é a conversa principal e logo depois como desde enxeñería  
**Thiago Goncalves:** Ja.  
**Ricardo Forcano Garcia:** podemos soportar iso con arquitectura adecuada, non? Mas o primeiro é o mundo complexo, não? Porque temos hai alguns componentes temos claros, não? Eh, que esa parte primeira eh, en grande medida va a ser conentes conversacionais, probablemente, non? Mas não só vai ser conentes conversacionais, vai ter un tema de multicanalidade, não? de que cliente com a olhar na web, mas logo depois resulta que o cliente a app porque foi cliente ativo 3 anos e continuaando app e logo escribe a través de WhatsApp e temos agentes conversacionais multicanalid posibilid de simula con los cabats que non falou ter sentido no ter sentido quando como todos son  
**Thiago Goncalves:** Так.  
**Ricardo Forcano Garcia:** os componentes não precisamos crear un avisado de como iso acontece porque senão é imposible entender qual é a arquitectura eh boa para  
**Eduardo Maçan:** Sinho. M.  
**Ricardo Forcano Garcia:** soportar iso no entendo moito prácticos para a reunião da próxima semana que estaba vindo que na convocatoria eh eu convoquei as pessoas deería e vinicius eh Omomar marketing mas eh eu acho que está de feras no Renato, mas desde o punto de vista de avisado negócio podemos focar no autoequity e incluir também  
   
 

### 00:49:25

   
**Eduardo Maçan:** M.  
**Ricardo Forcano Garcia:** a Fábio Lucas ou como vem  
**Aurelio Saraiva:** É,  
**Ricardo Forcano Garcia:** vocês?  
**Aurelio Saraiva:** eu acho que talvez alguém alguém de que faz a o tabelão, sabe, que faz a estratégi modelagem. É importante ter esse time junto nessa discussão,  
**Ricardo Forcano Garcia:** E quem  
**Thiago Goncalves:** Aina,  
**Aurelio Saraiva:** sabe?  
**Thiago Goncalves:** a Karina, acho que talvez seria mais adequada.  
**Aurelio Saraiva:** Ah, pode  
**Thiago Goncalves:** a Karina e alguém do time do André,  
**Aurelio Saraiva:** ser.  
**Thiago Goncalves:** né? Porque a Karina, eu não sei quem que tá cuidando disso lá agora, eu acho. Ah,  
**Aurelio Saraiva:** Cadê a gente passa nos likes depois?  
**Thiago Goncalves:** como é alto? É o o barbudo. Como é que é o nome dele? Alguém lembra? Meu Deus, esqueci. Eu mando, eu mando mando para eu mando lá no comitê. Eu sei quem que é  
**Ricardo Forcano Garcia:** por slag eu inclu a tratar de incluir a Fabio, Lucas, a ver se algú deles pode participar,  
   
 

### 00:50:06

   
**Thiago Goncalves:** esquec  
**Ricardo Forcano Garcia:** non? Eh, e falamos directamente aí na na reunião. É um tema un poco complexo, não?  
**Eduardo Maçan:** Sim. E tem até uns desafios técnicos, né?  
**Ricardo Forcano Garcia:** Eh,  
**Eduardo Maçan:** Porque eu imagino que a gente vai tratar esses usuários eh com o menor nível de de requisição de de requisitos de informação possível, já que eles estão em consideração e tal. Então, essencialmente, eles devem ser usuários anônimos,  
**Ricardo Forcano Garcia:** o sea,  
**Eduardo Maçan:** não identificados, que a gente poderia usar alguma. E aí até isso tem, não é um, óbvio que não é uma discussão para esse momento aqui,  
**Ricardo Forcano Garcia:** Ok.  
**Eduardo Maçan:** eh, mais uma questão técnica, mas isso traz alguns complicadores paraa multicanalidade, porque eh pra gente pra gente eh que começar esse relacionamento com o usuário que ainda não se identificou em um canal e levar ele pro outro canal é outra discussão. Mas mas enfim, isso é mais uma não é para agora, não é para agora. Проблем.  
**Ricardo Forcano Garcia:** Ah, resumindo, vou a convocar te auten de model e si daqu reunió vos ten oportun conversa con con produto conu para enfocar un pouco o o medo que eu teño una conversa demasiado aberta para comenzar na reuni con Sergio acabar  
   
 

### 00:51:29

   
**Eduardo Maçan:** Sim,  
**Ricardo Forcano Garcia:** focar un Eh,  
**Eduardo Maçan:** ele já foi,  
**Ricardo Forcano Garcia:** difícil e  
**Eduardo Maçan:** ele já foi bem enfático em relação a isso,  
**Ricardo Forcano Garcia:** aproveitar.  
**Eduardo Maçan:** né? na no quando a gente tocou nesse assunto ali que ele queria alguma coisa mais direcionada, menos comitê de definição.  
**Ricardo Forcano Garcia:** Sì, má devo primero que o team deu avisado producto precisa dar  
**Eduardo Maçan:** Sim,  
**Ricardo Forcano Garcia:** alguna avis  
**Aurelio Saraiva:** Ah, é que eu acho que nesse momento, né, a gente precisa trocar uma ideia para equalizar o assunto, né?  
**Eduardo Maçan:** sim.  
**Aurelio Saraiva:** Aí é eh na hora que eu te a gente for realmente executar, né? Eu não vou fazer um comitê lá com 30 pessoas para pedir autorização de todo mundo, né? Pedir a eh pedir consciência de todo mundo para poder executar o processo.  
**Thiago Goncalves:** Tá bem.  
**Aurelio Saraiva:** É assim, esse o ponto que o Sérgio tá comentando, sabe, dessa parte de eh a gente não sair do lugar da execução porque eu tenho que pegar consenso de 30, 40 pessoas, né?  
**Ricardo Forcano Garcia:** Sato.  
**Eduardo Maçan:** É.  
   
 

### 00:52:31

   
**Ricardo Forcano Garcia:** OK. Vamos a ter que fechar, non? Eh, eu queria comentar un par de temas máis sobre arquitectura, que era este tema que eu comentei nessa mesma conversa sobre a camada de conexão de canais conquistar entender un po estamos hoendo que está resolvido na arquitectura actual estamos incorporando novos elementos, ¿no? MCP, a plataforma de secure MSP e então ter un pouco un avisado de de como essas llamadas acontecen e podemos falar no próximo  
**Aurelio Saraiva:** Pode  
**Eduardo Maçan:** Sim,  
**Ricardo Forcano Garcia:** comité.  
**Aurelio Saraiva:** ser.  
**Eduardo Maçan:** acho que eh a gente pode pegar um diagrama dessa nova arquitetura e colocar estrategicamente assim ou pelo menos em alto nível, né, onde essas conexões acontecem entre o MCP e as APIs que o o orquestrador, enfim, que as low applications e outras entidades exportam. Acho que  
**Ricardo Forcano Garcia:** Perfecto. Eh, no in person e outro eh se vede lembra Aurélio também te vemos esa  
**Eduardo Maçan:** é  
**Ricardo Forcano Garcia:** conversa eh no para a parte de consideração previa mas para a parte de arquitectura que ya criamos de facer pressure testing de ese conceito de que os refluxos son ben resolvidos pela arquitectura, não?  
**Aurelio Saraiva:** Ah, tá bom. Perfeito.  
   
 

### 00:53:58

   
**Aurelio Saraiva:** Não,  
**Ricardo Forcano Garcia:** Eh,  
**Aurelio Saraiva:** a gente tá nesse momento aplicando eh refluxo dentro da esteira, tá?  
**Ricardo Forcano Garcia:** OK.  
**Aurelio Saraiva:** Então, a gente já tá validando esse processo  
**Ricardo Forcano Garcia:** Tal vez para si podemos por ejemplo ver algunos exemplos de refluxos  
**Aurelio Saraiva:** aí.  
**Ricardo Forcano Garcia:** e como acontece o proceso con los llamados as componentes de forma lineal,  
**Aurelio Saraiva:** Pode ser.  
**Ricardo Forcano Garcia:** literativa, etcétera. Pode audar a visualizar iso,  
**Aurelio Saraiva:** Perfeito.  
**Ricardo Forcano Garcia:** non? Perfecto.  
**Aurelio Saraiva:** Sì.  
**Ricardo Forcano Garcia:** E te tiña aquí iso era para dar feedback ou o que era iso?  
**Thiago Goncalves:** Ah, não. É mais para saber como é que foi a reunião com o investidor e a fins das ações  
**Ricardo Forcano Garcia:** No, no. Realmente eu no eu não t ningunha reuni serio o serio algunas reuni con con investidores estuvimos traballando un pouco en la presentación ODEC no e con idea de la parte de tecnología ter un equity history claro mais focado as slides que compart com conando falamos de ser como se traduce iso a nivel de arquitectura a nivel de data platform, a nivel de seguridad un poco que estamosendo, no hay factor de Venom son slides para tratar de explicar iso.  
**Thiago Goncalves:** Beleza. Achei que tinha tido uma apresentação específica de tec lá com vocês. Fiquei curioso.  
**Ricardo Forcano Garcia:** Perfecto, perfetto. Seguimos falando. Obrigado. Ciao.  
**Eduardo Maçan:** Gente,  
**Aurelio Saraiva:** Ja.  
**Ricardo Forcano Garcia:** Não.  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** Gente,  
**Thiago Goncalves:** Ania, tem um minuto. Да.  
   
 

### A transcrição foi encerrada após 00:55:43

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
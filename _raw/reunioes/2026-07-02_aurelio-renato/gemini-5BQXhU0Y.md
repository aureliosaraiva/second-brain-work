# **ð Observações**  

 jul. 2, 2026

## **Aurelio / Renato**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com)

Anexos [Aurelio / Renato](https://calendar.google.com/calendar/event?eid=NGc5Mm5tcHFsamtmZDRjaDBscDFxbGd0Zm5fMjAyNjA2MzBUMTEzMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?usp=drive_web&tab=t.w17tmcpjyc45) 

  
  

### **Resumo**

Arquitetura de BSP Contracts discutida com foco em modernização, padronização de fluxos e alinhamento de times.  
  
**Arquitetura e Contratos**  
A equipe adotará a ferramenta Cork para diagramação e decidiu manter a flexibilidade atual no controle de endpoints. A arquitetura de contratos permanecerá centralizada apesar das variações de fornecedores.  
  
**Integração e Dados**  
Definiu-se a priorização de dados completos em eventos Kafka para reduzir acoplamento. Processos de estruturação de dívidas serão mantidos no Auto XL temporariamente para evitar complexidade prematura.  
  
**Experiência do Desenvolvedor**  
Adoção de novos pipelines padronizados visa eliminar divergências entre projetos. O acesso ao ambiente de staging será restrito para lideranças visando maior estabilidade nos testes integrados.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Mapear fluxos arquiteturais: Montar os fluxos técnicos e de processo de cada repositório da nova arquitetura utilizando o Cork para criar artefatos visuais.
  - \[Renato Filippelli\] Atualizar ADR toolkit: Atualizar a ADR do toolkit com as informações discutidas sobre a descentralização da tomada de decisão e as restrições de endpoint.
  - \[Aurelio Saraiva\] Alinhar estratégias: Marcar conversa entre Renato, Edu, Marcelo e Marcelinho para alinhar as estratégias de modernização e reestruturação.

  
  

### **Detalhes**

  - **Visualização da Arquitetura**: Renato Filippelli levantou a necessidade de detalhar o fluxo da nova arquitetura de BSP Contracts, utilizando C4 e diagramas de sequência para facilitar a compreensão do processo para outros integrantes ([00:00:52](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.u25uce52o5hd)). Aurelio Saraiva concordou com a abordagem, sugerindo a utilização da ferramenta Cork para criar os projetos, vincular a pasta Architecture Visualization e gerar automaticamente artefatos como PlantUML e C4, sem necessidade de sair da plataforma ([00:02:53](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.k9nbymisfmn0)).
  - **Limites de Tokens na Ferramenta**: Renato Filippelli mencionou dificuldades com o limite de tokens na ferramenta de inteligência artificial, que eram consumidos rapidamente durante o trabalho. Aurelio Saraiva explicou que o consumo depende do volume de processamento e não necessariamente do número de sessões abertas, ressaltando que a ferramenta é eficiente para uso frequente, embora possua limites ([00:04:49](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.4on2k0vcjrse)).
  - **Restrições em Endpoints no Toolkit**: Renato Filippelli propôs restringir o uso de certos 'endpoints' no Toolkit para unidades de negócio específicas, visando evitar problemas em produção ([00:05:40](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.ai0rtt4y2n0c)). Aurelio Saraiva argumentou contra essa restrição, apontando que o controle granular é complexo e que, no futuro, a camada de autorização (modelo de autorização por 'endpoint') resolverá o acesso, tornando a restrição atual ineficiente ([00:07:33](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.j26hj0ypowpj)). Foi decidido que Renato Filippelli atualizará a Decisão de Arquitetura (ADR) mantendo a flexibilidade, considerando que o serviço deve controlar o acesso. Também foram identificados outros 'toolkits' existentes, como de Communication e SQS, que necessitam de atenção ([00:08:36](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.ofh2q5tba0z6)) ([00:10:39](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.1o315w34h0sj)).
  - **Uso de Plataforma EDI e Consistência de Dados**: Renato Filippelli levantou preocupações sobre a falta de padronização no uso da Plataforma EDI entre times. Aurelio Saraiva esclareceu que a replicação de dados no contexto da aplicação só deve ocorrer em casos de performance, como exemplificado no serviço Fund ([00:11:32](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.6h3ly680rgy7)). Foi discutida a importância de trafegar dados completos em eventos Kafka, em vez de apenas IDs, para evitar a necessidade de consultas constantes a bancos de dados e garantir que o ambiente analítico tenha informações suficientes sem precisar criar acoplamento direto com os bancos de dados ([00:12:36](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.wdmdjgkvj9a8)).
  - **Reestruturação de Dívidas (Debt)**: Renato Filippelli expressou dúvidas sobre o fluxo de estruturação e reestruturação de dívidas após discussões com Tati. Aurelio Saraiva explicou que o processo envolve rodar a política, chamar o Asset para registrar a dívida e replicar para o Long, sugerindo que, por enquanto, o processo seja mantido no 'Auto XL' para evitar uma amarração automática complexa antes do amadurecimento necessário ([00:16:48](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.hig3eu85iph)).
  - **Arquitetura de Contratos e Home**: Renato Filippelli questionou sobre a integração do produto Home na arquitetura de BSP Contracts ([00:18:42](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.tsvriwk12eje)). Aurelio Saraiva esclareceu que Home utilizará uma estrutura diferente com fornecedores distintos, possivelmente exigindo DocuSign além do ClickSign, mas que o serviço de contratos central permanecerá o mesmo ([00:19:41](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.7yeut9hfldwp)). Foi decidido não criar uma abstração excessiva para fornecedores no momento e manter o fluxo atual para evitar conflitos com outras frentes de modernização em andamento ([00:20:44](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.rfuhbsdxfqed)) ([00:24:03](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.ate129mlt64w)).
  - **Alinhamento de Times para Modernização**: Renato Filippelli sugeriu que a falta de unificação entre os times responsáveis por estruturação e reestruturação tem gerado desalinhamento arquitetural ([00:25:52](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.hi876ti3wv9a)). Aurelio Saraiva concordou em marcar uma reunião futura envolvendo Edu, Marcelo e o próprio Renato Filippelli para garantir o alinhamento estratégico, logo após o retorno de férias dos envolvidos ([00:27:04](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.sh9kpij55jnt)).
  - **Padronização de Pipelines e Experiência do Desenvolvedor**: Aurelio Saraiva apresentou o novo fluxo de Developer Experience criado por Edu, que visa padronizar toda a estrutura de 'pipelines' e processos de desenvolvimento, eliminando divergências entre projetos na mesma tribo ([00:27:58](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.jbvnxg8al5u9)). O plano inclui resolver as limitações de autenticação no ambiente de 'preview', permitindo testes mais eficazes, e restringir o acesso ao ambiente de 'staging' apenas para lideranças, visando estabilizar os testes integrados ([00:29:01](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.qbrqz46bh853)). Renato Filippelli concordou com a necessidade de evitar o acúmulo de 'pull requests' represados e manter a integração contínua ([00:32:55](https://docs.google.com/document/d/1wHg10onEYiwXrKDCWvqqixs5TtC-bDV65RZ5BQXhU0Y/edit?ouid=108913238464406425154#heading=h.mv1908b9xf9d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=dCgBNZ32uR4SJf8DuDaMDxIWOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Aurelio / Renato - Transcrição**

### **00:00:04**

  

**Renato Filippelli:** Hello.

**Aurelio Saraiva:** E aí, Renato? Tudo bom?

**Renato Filippelli:** Beleza.

**Aurelio Saraiva:** Tudo ótimo.

**Renato Filippelli:** Você

**Aurelio Saraiva:** E aí, visual novo? Nada de Dexter

**Renato Filippelli:** tô no meus pais.

**Aurelio Saraiva:** hoje.

**Renato Filippelli:** Tô em Guarulhos. A, eu tô com essa vista aqui. É difícil acostumar com Lu cara.

**Aurelio Saraiva:** É difícil, né? Depois de ficar muito tempo, né?

**Renato Filippelli:** É.

**Aurelio Saraiva:** Aí eu sei como é que é. Olha ara janela aqui. Eu não consigo trabalhar às vezes.

**Renato Filippelli:** Pois é, o brigador aqui fica no

**Aurelio Saraiva:** Muito muito reflexo, muito reflexo do de luz na minha cara.

**Renato Filippelli:** Ah,

**Aurelio Saraiva:** Não é nem luz no computador.

**Renato Filippelli:** é na cara. E aí tá calorzão, né?

**Aurelio Saraiva:** Aqui calor não tá derretendo,

**Renato Filippelli:** É verdade.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Eu vi umas notícias por cima que acho que mais na França, não sei,

  
  

### **00:00:52**

  

**Aurelio Saraiva:** É na Alemanha.

**Renato Filippelli:** na Alemanha,

**Aurelio Saraiva:** Alemanha tá derreteu o

**Renato Filippelli:** que tá de fato derretendo o o assalto.

**Aurelio Saraiva:** asfalto.

**Renato Filippelli:** Loucura, hein?

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** Boa,

**Aurelio Saraiva:** Ah, vamos lá

**Renato Filippelli:** cara. Eh,

**Aurelio Saraiva:** dizer.

**Renato Filippelli:** eu tô precisando e eu tô com uma dificuldade de entender. Bom, BSP Contracts tem vários contextos ali. A gente tem mais ou menos o C4 da do da nova arquitetura que a gente tá criando. Olha aquele documento que você propôs ali, né, com os componentes macro. Eu tava querendo de alguma forma começar a descer um pouco o nível um pouco mais técnico do que de

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** fato um diagrama de sequência mais ou menos, sabe? de todos os fluxos que a gente tá construindo para deixar uma visão mais clara para quem for pegar ou quem for entender. Eh, aí eu queria ver com você o que que você sugere, se faz sentido ou não. A gente tinha aquele repositório de architectury visualization, né,

  
  

### **00:01:51**

  

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** cara? Eh, a princípio meu foco seria tentar montar os fluxos, lógico, a, né, o Cloud fazendo tudo isso, eh, montar os fluxos de de cada repositório, cada um na sua caixinha, né, e depois expandir numa visão um pouco mais de processo, tipo para assinar o contrato tudo que envolve, né? Vai mexer em VSP Cont, vai passar por Templator, vai passar por SGM, enfim. Eh, eu sinto falta disso. Eu acho que vai ajudar outras pessoas também. Que que você vê desse disso que eu trouxe para

**Aurelio Saraiva:** Cara, eu acho que é sim. Não,

**Renato Filippelli:** você?

**Aurelio Saraiva:** eu eu acho que faz sentido, tá? Eh, eu mesmo não tenho visibilidade completa de tipo onde que entra o template, onde que entra o SGM, é, né? Onde que entra a Clix depois do SGM, né? Então tem uma um refluxo ali, né? Em que momento dentro do processo é feito desembolso, é feito para que resultado fic amarrado, né? Então assim, talvez tenha que fazer um desenho do Iis hoje, né?

  
  

### **00:02:53**

  

**Renato Filippelli:** Sim,

**Aurelio Saraiva:** E aí trabalhar no tubiné é um pouco mais

**Renato Filippelli:** sim. Bom, e você é aí a gente vai precisar entender e começar a tentar extrair os domínios ali, né,

**Aurelio Saraiva:** complicado.

**Renato Filippelli:** para ficar mais claro. Mas você vê alguma forma hoje de facilitar isso além do do cloud, eu lembro que você compartilhou alguns repositórios de arquitetura. Eu não sei se você já precisou fazer algo parecido e se tem alguma sugestão de alguma skill, alguma coisa.

**Aurelio Saraiva:** Eh, cara, não, não tenho, tá? Não tenho, não tenho nenhuma skill assim, não. Eh, o que eu fiz foi eh coisas muito pontuais,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** né? Eh, muito pontuais, mas sem um repositório, sem analisar repositório, né? Tipo, eu tenho eu tenho um projeto do Cork aqui, né? Olhando paraa modernização, né? Da parte da arquitetura, workflow, um monte de coisas assim, mas assim, tá tudo alto nível, né? Ele não entra no detalhe, né?

**Renato Filippelli:** Угу.

  
  

### **00:03:50**

  

**Aurelio Saraiva:** Então assim, eh, porque também não passei tanto detalhe para para ele, né? Então, o que dá fazer, cara, você pode tentar trabalhar no Cork, sabe? Não no cloud coach, tá? Tem trabalhar no Cork. E aí eu vou lá lá no Cork você pode criar um projeto,

**Renato Filippelli:** Так.

**Aurelio Saraiva:** tá? Vamos supor BSP, né? BSP Contract. Aí você pode vincular o eh a pasta do Architecto Visualization, tá?

**Renato Filippelli:** Угу.

**Aurelio Saraiva:** E e aí você vai carregando o contexto dentro do cork e pedindo para ele construir a a os artefatos para você, tá? E aí ele constrói ali, tá? Eu sei porque eu eu tô fazendo uns testes também aí, né? Ele constrói lá o planto, o ML, ele constrói o C4, ele constrói o HTML, cara. Ele ele constrói tudo, tá? E inclusive dentro do próprio cork, ele já vai dando a visualização para você de como é que tá ficando. Então não precisa nem sair dele para ver como é que ficou o o planto.

  
  

### **00:04:49**

  

**Aurelio Saraiva:** Ja.

**Renato Filippelli:** Boa. Não, fechou. Acho que já é uma boa dica. Eu acabei pegando o plano mais eh menos ilimitado, né? Porque eu tava acabando meus tokens em menos de c menos de duas horas, na verdade. Aí o pessoal habilitou lá para pra gente pedir,

**Aurelio Saraiva:** Aham.

**Renato Filippelli:** né? Aí agora, cara, parece é tipo quando troca a bateria de celular, sabe?

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** Dá uma vida mais em tudo, né?

**Aurelio Saraiva:** Não,

**Renato Filippelli:** Parece que tem muita coisa por trás.

**Aurelio Saraiva:** não é assim o eh raramente acaba o token.

**Renato Filippelli:** Você já conseguiu acabada?

**Aurelio Saraiva:** Uma vez,

**Renato Filippelli:** Não sei que Ah,

**Aurelio Saraiva:** uma vez eu acabei com o toque da semana semanal,

**Renato Filippelli:** tá. É que do semanal se você usa tipo duas,

**Aurelio Saraiva:** tipo,

**Renato Filippelli:** três vezes no dia durante a semana, ele vai acabar na quinta-feira, três dias antes,

**Aurelio Saraiva:** não, cara,

**Renato Filippelli:** né?

**Aurelio Saraiva:** eu uso umas 10, 15 vezes por dia

  
  

### **00:05:40**

  

**Renato Filippelli:** Não,

**Aurelio Saraiva:** daqui.

**Renato Filippelli:** mas da janela de 5 horas é que se seu horário é

**Aurelio Saraiva:** É, não tem uns horários aqui, mas isso é se você olhar ali,

**Renato Filippelli:** estendido.

**Aurelio Saraiva:** né? Mas eu uso umas 10 vezes assim, né? Mas eh, mas tudo depende do que que você tá mandando processar, né?

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** Depende do que você tá processando. Então tem coisas que ocupa bastante espaço, tem coisa que ocupe pouco, né? O importante é a soma depois no final, né? Não necessariamente quantas quantas sessões você abre, né? E eu abro muito a sessão,

**Renato Filippelli:** Sim,

**Aurelio Saraiva:** né?

**Renato Filippelli:** boa, cara. Eh, bom, beleza. Eu abri ali duas duas ADRs, né? Uma complementando do Microservice que você até comentou ali,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** só trazendo o contexto que eu quis dizer. Eh, quis deixar um pouco mais claro lá, é que não nem todas as funcionalidades vão vão poder ser usadas pelas BUUS.

  
  

### **00:06:36**

  

**Renato Filippelli:** Um exemplo que a gente tem é aquela aquele recurso de merge de person que é justamente

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** para ser executado em BSP para um cenário único, né? Em teoria nãoem mais ninguém precisaria usar. Eu entendo que isso é um contexto mais de autorização e não de uso de fato, mas acho que o microservice, se a gente disponibilizar ali, como que eu vejo mais complicação de tipo, o pessoal vai começar a desenvolver e vai em produção, começa a tomar denai. É ruim dessa forma também,

**Aurelio Saraiva:** Aham.

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** Mas alguém alguém tá tá usado ali já. Alguém complementou o margem?

**Renato Filippelli:** Não, eu ia implementar, o Edu falou: "Não faz isso, eu ia usar, né? Tipo,

**Aurelio Saraiva:** Aham.

**Renato Filippelli:** minha ideia era usar na na esteira". A gente já teve conversas disso e não não precisou,

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** mas o que a gente tá para criar ali, na verdade é o lap análises por conta do orquestrador.

**Aurelio Saraiva:** Tá. Sim. Mas assim, cara, eu eu não eu não vejo problema, sabe?

  
  

### **00:07:33**

  

**Aurelio Saraiva:** Eu não sei se vale a pena a gente criar uma uma restrição, tá, do que vai no tour kit ali, tá? Eh, eu acho que são a gente vai ter, eh, cara, são raríssimos os casos, sabe? Eu acho muito difícil, eh, a gente chegar num cenário que a gente consiga controlar esse end point pode e esse end point não pode, sabe? É muito micro,

**Renato Filippelli:** M.

**Aurelio Saraiva:** né? E ainda mais ali depois que eu abri o outro PR, tá? do, não sei no tu kit, sei se você viu ali, né, que eu criei uma estrutura ali já para dar autonomia de de aprovação proser dos clientes, né? Tipo, teoricamente, eh, hoje toda a aprovação acaba passando por mim, pelo Edu ali, né, em si. Mas a ideia, cara, a gente tira essa carga da gente e distribua para para BO. Então, assim, ficar um pouco mais difícil controlar que end point, né, eh, entra no kit e quem não entra, sabe? eh, que eu acho que é uma uma um controle de decisão muito fino, muito pequeno, sabe? Essa é minha preocupação, sabe?

  
  

### **00:08:36**

  

**Aurelio Saraiva:** Então,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** a gente pode criar uma DR, mas essa DR não vai ser eficiente,

**Renato Filippelli:** Não, perfeito. Faz total

**Aurelio Saraiva:** tá? Eh, mas nesse ponto aí, né? E é assim, e aí é aquele tem aquele é

**Renato Filippelli:** sentido.

**Aurelio Saraiva:** assim, quem vê que tá controlando isso aí, o próprio serviço, né? deveria ter o controle ali de quem pode executar esse end point, se ele é um end point de troublhooot, se é um end point de de resolver um pastel, coisas assim, né? Vamos supor, né? Eh, tipo, criei um point de do pastel,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** vou jogar no toqu kit, né? Poder, posso, né? Depende de onde vai ser utilizado esse negócio, né? Mas eh quem deveria est contrando os acesso ainda o ali, né? Com autorização, né? E assim e e tá tudo bem, né? Tomar um denai, né? Por quê?

  
  

### **00:09:23**

  

**Aurelio Saraiva:** Porque eh naturalmente, tá, eh o Zalon tá desenhando um modelo de autorização, para colocar uma camada de de serviços, onde a gente vai fazer a autorização por end point, tá? Então esse comportamento que você tá imaginando que poderia ocorrer no passado que no futuro, né, que ah, vou usar o end point, vou tomar um denai em produção, isso já vai acontecer, já é um caminho esperado, né, eh, de denai mesmo, sabe por quê? Porque a pessoa vai tentar, vamos supor, fazer um pet em person e ela vai tomar um den dizendo que ela não tem permissão.

**Renato Filippelli:** Вот.

**Aurelio Saraiva:** Por quê? porque ela vai ter que abrir um ticket para aí para pedir autorização para aquele end point, seja para aquela aplicação ou seja com um token de consultor, tá? Então, até aí eu não vejo. E aí eu acho que para mim gera um outro problema que é se se eu também não disponibiliza no toquit, né? Eh, significa que eh as pessoas vão criar um caminho alternativo de qualquer jeito.

**Renato Filippelli:** E a ideia do tu kit é não fazer isso.

**Aurelio Saraiva:** É, e sim, se eu se eu e cara, o pessoal vai criar vai ser criativo, ele vai criar um client na no na sua aplicação, que eu não vou ter controle, não vou ter visibilidade também.

  
  

### **00:10:39**

  

**Aurelio Saraiva:** Então, é melhor que eu tenha centralizado ali, mesmo que eh de forma estranha, né, do que de forma descentralizada, né? A gente já tem inclusive alguns casos aqui. Descobri, tá fazendo mapeamento de catálogos aqui da das aplicações, né? Descobri que existe um um outro to kit. Olha só que legal.

**Renato Filippelli:** de fim ops. Não é esse ou

**Aurelio Saraiva:** Não, não de fins, né?

**Renato Filippelli:** não?

**Aurelio Saraiva:** Tem um de FOPS que eu já sabia, né? Eh, mas tem um de communication.

**Renato Filippelli:** Ah,

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** é.

**Aurelio Saraiva:** tem um específico lá para communication. Inclusive tem um outro toquit de SQS também para padronizar infra de SQS.

**Renato Filippelli:** Tô

**Aurelio Saraiva:** também communication,

**Renato Filippelli:** bom.

**Aurelio Saraiva:** né? Ou seja, tem uns turquitos aí para matar,

**Renato Filippelli:** Boa. Não, fechou. faz sentido. Eu vou atualizar lá a DR com essa informação e eu vou fechar.

  
  

### **00:11:32**

  

**Aurelio Saraiva:** tá?

**Renato Filippelli:** Eh, boa.

**Aurelio Saraiva:** O outro,

**Renato Filippelli:** Aí eu eu criei uma do plataforma Edi.

**Aurelio Saraiva:** isso, o outro do platform,

**Renato Filippelli:** Plataforma EDI é mais pra gente,

**Aurelio Saraiva:** tá?

**Renato Filippelli:** não sei se teve tempo de dar uma olhada, né? Mas é, cara, é, cada time tá usando de uma forma, né? Comunication, eu tenho certeza que não sabe nem que que essa plataforma é de, mas enfim.

**Aurelio Saraiva:** Comunque questi tem um problema sério ali. Eh, mas não, eu acho que faz sentido, tá? Só que eu acho que a gente tem que estabelecer eh alguns critérios e trazer exemplos de utilização de alguma de algumas coisas, tá? Por exemplo, cara, eh eu não deveria estar replicando dados no meu contexto, né? exceto, tá? Se exceto se eu tiver falando de performance, tá? Então, se eu tiver performance, problema de performance, eu tenho que persistir os dados do meu contexto para poder otimizar o processo, tá? Um exemplo aí é lá em fund, tá? Lá em Fund, cara, eu tenho os dados de perspilados dentro do serviço.

  
  

### **00:12:36**

  

**Aurelio Saraiva:** Por quê? Porque é feita uma query monstruosa para poder gerar um arquivo eh otimizado. Então não dá para ter o plataforma edit de person e ter que bater no IPI para construir isso memória, né, e fazer uma requisição toda vez, tá? Então esse é um exemplo, tá? Então acho que a gente tem que trazer exemplos desses pontos aí, o que que é válido, o que que não é válido, tá? Outro exemplo, né? Eh,

**Renato Filippelli:** M.

**Aurelio Saraiva:** eventos, eh, eventos cáficas e anêmicos. Tá? O que que eu quero dizer com isso? Eh, é muito ruim eu mandar um evento cáfica só com o ID,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** sabe? No final do dia eu vou ter sempre bater no ID point para construir alguma coisa ou tomar uma decisão, sabe? Então, eh, é importante que eu trafegue todos os dados no Cafka, tá? Agora existe um outro problema que é a forma como a gente tá construindo o evento cáfic eh, tipo, tem lugares que a gente tá construindo evento cáfica eh baseado numa ação, quando coisa uma ação ocorreu dentro do sistema, outros toda vez que dá um update, outros toda vez que dá um create, sabe?

  
  

### **00:13:48**

  

**Aurelio Saraiva:** Então tem momentos diferente e formas diferentes de mandar eventos cáfica tá outros são enviados somente para fins analíticos, né? Então tem uma despadção nos eventos cáficas que a gente precisava organizar aí, né? Mas essa eu ainda não sei o que eu vou fazer ainda, tá? Mas eu acho que assim, dentro desse ponto do plataforma de eh eu acho que não dá pra gente limitar os eventos cáficas, tá?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Eh para trafegar somente a ID e para fazer com que a aplicação que tá consumindo vender na aplicação para consumir alguma alguma informação ali, tá?

**Renato Filippelli:** Não,

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** perfeito.

**Aurelio Saraiva:** isso isso isso geraria problema inclusive pro ambiente

**Renato Filippelli:** Acho que sim.

**Aurelio Saraiva:** analítico.

**Renato Filippelli:** Eh, acho que eu dei um exemplo ali de da Lap não adianta a gente passar só plataforma Edit, tem que passar o producte, subproduto, algumas informações mais macro, não detalhe, justamente para ter essa capacidade, né,

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** de de quem for consumir precisar bater toda hora. tem que ter algum algumas informações, se não é de fato não somente o plataforma

**Aurelio Saraiva:** Isso.

  
  

### **00:14:47**

  

**Aurelio Saraiva:** Mas os cáficos eles também eles geram tabela no ambiente analítico, tá? Vou vou dar um exemplo aqui, tá? Person, tá? Person a gente tem um evento lá que é o person updatelo inteiro, tá? Tudo que tudo que tem dentro de presso, a gente manda, tá? Que que isso acontece? Isso é consumido pelo ambiente analítico e isso aí é transformado em tabela. Isso é inserido automaticamente como se fosse uma tabela e sobrescrevendo eh registros que são atualização, tá? Ou seja, né? a gente não eh o obeto analítico, ele não se conecta ao banco de dados diretamente, eles apenas consomem evento, porque a gente vai construindo tabela baseado nos eventos em si, tá? Isso acontece com várias aplicações que a gente tem dentro da Creditas, tá? a gente tem número de aplicações. Então, eh, quanto menos informações eu coloco ali, isso faz com que o ambiente analítico, a gente não consiga consumir o usar o evento cáfica e faz com que o time de dados tenha que criar uma réplica direta com o banco de dados, fazer um DMS.

  
  

### **00:15:47**

  

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Aí toda vez que eu quero fazer uma mudança no banco de dados, eu não consigo porque eu quebro o ambiente analítico. Então,

**Renato Filippelli:** Não

**Aurelio Saraiva:** aí aí eu gero outro problema aqui. Então, só para trazer esse cenário também para você, tá?

**Renato Filippelli:** perceb

**Aurelio Saraiva:** que do quão ruim às vezes é a gente passar pouca informação nos eventos. Por quê? Porque força faz com que o evento seja inútil num pro ambiente analítico, tá? Ele pode ser útil para uma outra aplicação, para comunicação, outra aplicação, né? Mas ele acaba sendo inútil por um ambiente analítico. E aí o analítico vai ter que fazer o quê? Se plugar diretamente as tabelas do banco de dados, né? Eh, e aí corre o risco de criar o acoplamento, que a gente já tem bastante, né? Não

**Renato Filippelli:** Sim. Boa.

**Aurelio Saraiva:** falta

**Renato Filippelli:** Beleza, cara. Acho que é isso aí. Falando de core components, eu não sei se eu vi que você já interagiu ali com a TAT no NR.

  
  

### **00:16:48**

  

**Renato Filippelli:** Putz, qual que é o nome? Sem estruturação e reestruturação.

**Aurelio Saraiva:** sobre o débit ali.

**Renato Filippelli:** É, acho que esse é um do um dos pedaços ali, tá? Não sei se o quão eh o que eu quero dizer assim, eh eu tô com muita dúvida do do de ponta a ponta como tá funcionando, eh, como vai funcionar a estruturação, reestruturação, tá? Acho que o Edu tava mais perto, né? Ele tá de férias. Aí a Tati trocou minha ideia com ela essa semana. Ela falou que ia pedir uma ajuda sua, talvez de entender um a nível mais macro, se tá tudo fazendo sentido ou não paraa nova arquitetura.

**Aurelio Saraiva:** Tá. É, eu vou eu vou dar uma olhada no macro ali assim,

**Renato Filippelli:** Eh,

**Aurelio Saraiva:** mas eh ela pediu uma ajuda mais pontual rápido ali assim no na parte de débito, né, que ela não tava sabendo como lidar, né?

**Renato Filippelli:** tá

**Aurelio Saraiva:** Mas aí o eh o Zandonar, não, não é o Zandonar,

**Renato Filippelli:** Não.

**Aurelio Saraiva:** é outro Zandoná da vida aí, eh tava passando flux ali, aí para mim faz sentido,

  
  

### **00:17:40**

  

**Renato Filippelli:** Eh,

**Aurelio Saraiva:** sabe? Vai rodar política, né? Eh, depois a gente vai chamar asset para popular, né, chamar o end point lá que vai registrar a as dívidas diretamente no asset, né? E e vai ter que ter algum processo que replica a dívida de asset para dentro de long, tá? Tá. Esse aí e aí eu até deixei na na créd lá. Eu vou achar a trad depois te mandar ali, tá?

**Renato Filippelli:** Não, eu vi,

**Aurelio Saraiva:** E ah,

**Renato Filippelli:** eu

**Aurelio Saraiva:** você viu? Ah, tá. que a gente pode otimizar esse processo em algum momento,

**Renato Filippelli:** vi.

**Aurelio Saraiva:** sabe? Que a populando o long diretamente, né, de forma automática, se eu tenho o vínculo, né? Só que eu acho que a gente precisa amadurecer um pouquinho mais aí, entender um pouquinho mais.

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Acho que tá muito sério pra gente criar essa amarração aí de automatização. Então é melhor que a gente coloque ali no autoe XL, né?

  
  

### **00:18:42**

  

**Aurelio Saraiva:** E ele faça esse processo, né? Bate lá em asset, né? A atualiza. Depois de atualizar atualiza lap também, né? E aí a LAP não precisa ter todos os dados, tá? A LAP é ela tem um consolidado, tem os valores macros, né? Só para poder isso ser de referência para cont,

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Boa. Aí, falando de contracts, a gente chegou a trocar uma ideia na sexta sobre eh limites, né, de contracts, de banking, de las eu acho que esse assunto a gente precisa de alguma forma eh tentar já começar,

**Aurelio Saraiva:** Ja.

**Renato Filippelli:** porque quando a gente for falar de home, eu não tenho a visão de fato do que que aonde vai encaixar, por exemplo, pós eh contrato, um contrato de home, se a gente vai usar o fluxo que tem hoje, que eu não sei como funciona, ou se a gente vai criar uma nova estrutura com novo fornecedor.

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** Sabe que que você tem de

**Aurelio Saraiva:** Então quando chegar em home é uma outra estrutura com outros fornecedores, tá? Só que as mesmas aplicações,

  
  

### **00:19:41**

  

**Renato Filippelli:** de

**Aurelio Saraiva:** tá? Possivelmente eh contract, a gente vai passar pro contract, tá? Ah, talvez existe uma diferença ali da a conta da click ser diferente, tá? Então, eh, eu não sei se se é BSP Contract ou se vai ser o GS, eh,

**Renato Filippelli:** SG?

**Aurelio Saraiva:** SGM,

**Renato Filippelli:** GM e isso já tá no

**Aurelio Saraiva:** SGM, né,

**Renato Filippelli:** SGM.

**Aurelio Saraiva:** que aí lá vai ter que especificar qual que é a conta da Click para tilizar, né,

**Renato Filippelli:** Mas por que outra

**Aurelio Saraiva:** para poder fazer a assinatura. É, eu não não tenho certeza se é outra conta,

**Renato Filippelli:** conta?

**Aurelio Saraiva:** tá? Eu tenho quase certeza em que é separada, tá? Mas eu acho que é importante ter essa capacidade aí, tá? eh contas de click diferente para produtos diferentes, tá? Então eu acho que a gente vai ter essa defocação, mas o serviço é o mesmo, tá? O provedor é o mesmo. Eh, existe outros cenários, mas é que eh os cenários menos prováveis acontecer no curto prazo, no médio prazo, né?

  
  

### **00:20:44**

  

**Aurelio Saraiva:** Que é mexa com se conectar a BSP, tá? BSP Contract. Eh, por quê? Porque lá eles usam o Docsign, tá? Então, eh, em algum momento a gente vai passar via BSP Contas, então a gente vai ter que ter o Docine aí como opção também de de provider,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** tá? Mas só trazendo assim, tá? Não precisa pensar nada disso aí, só para falar que a gente pode ter outros provedores de assinatura, não só click science, tá? Eh, então, mas também não precisa pensar numa mega extração para ser agnóstico a fornecedor, tá?

**Renato Filippelli:** Угу.

**Aurelio Saraiva:** Eh, desembolso, tá? Desembolso não acontece via banquinho, tá? E não acontece pela mesma conta de desembolso que acontece hoje ali. Isso vai ser viap, é um outro fornecedor. Só que só que eu tenho um serviço ali que tem que centralizar o desembolso, sabe? E esse serviço ele tem que tá saber se ele dá. Se eu trabalho, se eu tô falando com o home, eu vou para esse provedor.

  
  

### **00:21:49**

  

**Aurelio Saraiva:** Se eu tô falando com o home, eu vou por esse provedor aqui para fazer o desembolso. Eu ten que conhecer ali.

**Renato Filippelli:** Ne.

**Aurelio Saraiva:** O onboard é o mesmo, né? O board é o mesmo. O Gravam é que muda um pouco. Eh, home é um processo de cartório, né? Que eu preciso ir lá da baixa e fazer os processos ali. Então, talvez seja um processo manual, não sei como é que é. Isso não é automático, tá? Então, só para trazer uma visão assim, tá? No final, o fluxo segue pelas mesmas plataformas, só que dentro delas a gente tem distinção de o caminho

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** seguir.

**Renato Filippelli:** Beleza. E isso tá muito linkado também a de fato banking, né? Acho que a gente fala de contracts, BP contracts, mas eh a gente vai ter que ter atuação do pessoal também de de las, né?

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** Nessa parte de cara,

**Aurelio Saraiva:** Sim. Cara, assim, eh,

**Renato Filippelli:** eu vejo

**Aurelio Saraiva:** eu tô eu tô na dúvida se a parte desembolsa, tá, e gravam realmente é é bank, tá, ainda,

  
  

### **00:22:52**

  

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** tá? Porque eh no final a gente não usa nada da CD aí, pera, a gente não usa nada de CD, a gente não faz pagamento via CD. A gente tem um contrato lá, vamos supor Itaú, chama IPI do Itaú e fazer transferência. Tá, via a CP a mesma coisa. Eu tô chamando um fornecedor específico ou tá fazendo transferência. Não tô fazendo via CD nada, sabe? Eh, a única coisa que talvez a gente tenha o vínculo direto com SCD é o Gravam. Por quê? Porque o Gravam tá lá que quem é dono do veículo é acredita eh CD e não acredita fintec, né? Mas então eu tenho dúvida. Ter que reorganizar aí, ter que pensar um pouquinho, né?

**Renato Filippelli:** Boa. Mas isso de fato ainda tá em discovery produto também ou nem

**Aurelio Saraiva:** Cara,

**Renato Filippelli:** começou.

**Aurelio Saraiva:** nem começou ainda, tem que avançar.

**Renato Filippelli:** É, tomou no Q3, né? A ideia Q4 tem 1%. Então é,

  
  

### **00:24:03**

  

**Aurelio Saraiva:** É,

**Renato Filippelli:** eu já falei pro Gui

**Aurelio Saraiva:** não é, mas mas eu acho que ter essas definições, tá, não impacta, por exemplo, não ter essas definições não vai impactar a gente na na migração, tá? Eh, porque basicamente a gente vai seguir ela do jeito que tá, tá? eh, e vai fazer pequenos ajustes. A gente não vai reformular nada muito grande em termos desse contexto, tá? Agora, agora em Q3, em Q4, tá? Isso pro quê,

**Renato Filippelli:** Так.

**Aurelio Saraiva:** cara? Porque tem, a gente tava até discutindo ontem comal, cara, assim, tem tanta coisa de modernização rolando ao mesmo tempo que uma coisa entre o conflito com a outra. Então, se eu começar, se eu assim, a gente nem começou a mexer nesse nessa fronteira pós contratos ainda. Claro, a gente conseguiu fazer algumas otimizações ali, né? Mas a gente não entrou a fundo para entender as aplicações, entender o domínio, separar alguns contextos, né? Cara, a hora que a gente entrar ali, a gente provavelmente vai entrar em conflito com a originação,

  
  

### **00:24:59**

  

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** com processos ou não não origem assim, tá? Mas com as integrações ou de fluxos, né? E pode ser que se eu mexer nesse cenário, eu impacto a a virada de de modernização e eu impacto também reestruturação também. Então, talvez a gente tem que tomar um pouquinho de cuidado para não abrir tanta frente de modernização ao mesmo tempo. Algumas coisas a gente simplement, cara, deixa lá do jeito que tá porque não vale a pena, né? Não vale a pena, senão a gente,

**Renato Filippelli:** Sì.

**Aurelio Saraiva:** senão a gente não sai do lugar e não há e não, não, e assim e não tem token que salve a

**Renato Filippelli:** Boa. Eh, cara, acho que faz total sentido assim,

**Aurelio Saraiva:** gente.

**Renato Filippelli:** pensando em pequenos passos, né? Ninguém, tipo, não tinha uma forma centralizada de chegar em SCD. A gente começou a centralizar no no contracts, não é a melhor forma, mas pelo menos tá todo mundo ali. Quando a gente for pensar em quebrar domínios, fica mais fácil de quebrar domínios porque tá todo mundo ali.

  
  

### **00:25:52**

  

**Aurelio Saraiva:** Mhm. Sim,

**Renato Filippelli:** Então, é aos poucos, né?

**Aurelio Saraiva:** e ainda mais que a gente tirou o vínculo também de mandar o pelo recebendo o a application. Isso simplifica bastante. Por quê? Porque a gente amarra a as alterações sem que eu gerecto em quem tá integrado.

**Renato Filippelli:** Boa. Fechou. Aí, você falou de várias frentes de modernização. Um dos pontos que eu vejo que tá dando bastante fricção e deu meio que uma desvirtuada assim foi eh que é estruturação, reestruturação e fortil. Cara, tinha que ser mais ou menos o mesmo time, porque como tava em definição de arquitetura, muitas coisas não saiu da plataforma de orquestrador, não saiu da plataforma de da nova arquitetura,

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** mas um tem outra ideia e outro tem outra. Então, não sei como vai ficar no final. Acho que a gente de fato vai conseguir entregar, mas não sei o quão linear eh vai tá a arquitetura pensando nesses dois nesses dois tipos de produtos, sabe? Talvez se fosse o mesmo time rodando, a gente teria menos velocidade e mais qualidade, pensando assim,

  
  

### **00:27:04**

  

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** mas eu acho que também teria o ponto que é muito contexto para um time só. Muita é é bem é muito complexo ali a parte de resteração.

**Renato Filippelli:** É.

**Aurelio Saraiva:** Tem muito tem muitos subscenários, né? Eh, mas eh, cara, vamos tentar marcar uma conversa. Quem tá à frente é o cara, o Edu vai voltar semana que vem de férias, vou esperar de voltar e aí a gente faz um papo aí.

**Renato Filippelli:** Sim,

**Aurelio Saraiva:** Quem que tá à frente lá eh de Stef? É o Marcelinho. O Marcelinho, não, o outro Marcelo,

**Renato Filippelli:** Marcelo.

**Aurelio Saraiva:** né?

**Renato Filippelli:** É, eu já troquei o nome do Marcelo para Marcelinho também.

**Aurelio Saraiva:** O outro Marcelo, tá? É, eu acho que a gente pode fazer um papo aí, tá, cara? eu, Edu, Marcelo, você sabe o Marcelinho, se ele tiver voltado de férias, né? Então, pra gente ver se a gente tá alinhado em alguma algumas estratégias, ver o que que a gente precisa fazer aí,

  
  

### **00:27:58**

  

**Renato Filippelli:** Fechou.

**Aurelio Saraiva:** tá?

**Renato Filippelli:** Beleza. Oreg da minha parte é tudo isso. Se você tiver alguma coisa, acho que eu roubei todo o tempo, né? Mas enfim, eh,

**Aurelio Saraiva:** Não, não, não, cara. Não tenho,

**Renato Filippelli:** pode me pingar.

**Aurelio Saraiva:** não tenho nada não assim. O, só compartilhando um, um ponto aí, o, não sei se você viu aquele workflow que o Edu criou, né, o D experience.

**Renato Filippelli:** Não.

**Aurelio Saraiva:** Você não chegou não?

**Renato Filippelli:** Qual worksci?

**Aurelio Saraiva:** Se aí a Aham. Ah, tá.

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** Eh, ontem a gente fez uma reunião e a gente vai definir ele como um padrão para crias todas, todas as aplicações quem e aí eh a gente vê que vai padronizar toda a estrutura de pipeline desenvolvimento, né, de todas as aplicações. Então, cara, a gente não vai dar margem eh para um time trabalhar de forma diferente, né? Tipo, a abrir o PR, ele vai para stage ou vai para B preview, sabe?

  
  

### **00:29:01**

  

**Aurelio Saraiva:** roda o teste antes de mandar para stage ou manda direto para stage sem rodar os testes. Tipo, quando rodar para quando mandar fazer o merge, faz primeiro deploy em stage ou e depois faz deploy em prod ou faz deploy os dois ao mesmo tempo ou faz deploy só em prod. Então a gente meio que vai padronizar todo esse processo aí, né? Só para comentando com você assim,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** tá? E meio que vai forçar um padrão para todo mundo aí,

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Sim, velho. Ar

**Aurelio Saraiva:** E aí para porque a gente tem muita de cara muita divergência aí de projetos dentro da mesma tribe tão com pipeline

**Renato Filippelli:** bastante.

**Aurelio Saraiva:** diferente, né? Acaba gerando problemas aí. E aí um ponto também que a gente vai resolver também ali, cara, é o ambiente de preview, tá? O ambiente de preview hoje, a nossa limitação hoje no ambiente preview é autenticação. Então o dev não consegue mandar um ambiente preview, por exemplo, de person fazer uma chamada direto pro de preview para testar se point retorna a variável nova ou não, né?

  
  

### **00:30:10**

  

**Aurelio Saraiva:** O que que ele tem que fazer?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Ele tem que fazer depois para passar pelo Cong, porque a aplicação exige que tenha que tenha autentificação pelo Cong. Então a gente vai vai resolver esse ponto aí, né? E meio que a gente vai forçar com que o aumento de stage fique estável,

**Renato Filippelli:** Perfekt.

**Aurelio Saraiva:** ou seja, né? Eh, a gente não vai permitir deploy em ambiente de stage de pernas, né? Claro, tem tem as exceções, né?

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** Então vai ser vai ser especificado alguma algumas exceções para fazer teste de integração, né? Mas a gente quer tirar essa eh esse comportamento de processo que o time leva como padrão, sabe? que eu passo. Tem que fazer os testes pelo menos individual, né?

**Renato Filippelli:** Bom, aí teria uma branch de staging. A ideia é

**Aurelio Saraiva:** Não, não seria o mesmo processo que a gente tem hoje,

**Renato Filippelli:** isso,

**Aurelio Saraiva:** né? Seria que aquele aprovação lá, o aprove lá, sabe, de mandar presteio.

**Renato Filippelli:** mas aí ainda acaba sendo feature

  
  

### **00:31:56**

  

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** branch.

**Aurelio Saraiva:** sim. Ainda acaba sendo future brand, né? Mas eh o ponto é que aí essa aprovação ela não ficaria liberada para todo mundo, né? ficaria especificamente só para algumas lideranças autorizar autorizar o deploy da branch e ambiente stage para fazer teste. Ok. Fica mais fácil, por exemplo,

**Renato Filippelli:** Boa

**Aurelio Saraiva:** vamos supor que cara a gente precisa fazer um teste, um teste, por exemplo, vai rolar hoje, né? Não sei se é em stage, né? Que vai rolar os testes,

**Renato Filippelli:** stage

**Aurelio Saraiva:** teste integrado é stage, né? Aí, cara, tem um monte de componente, ó. Tem pers, tem asset, tem proposal,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** tem lication, tem orquestrador, tem docum, tem trust. Cara, eu tenho que falar para todo mundo, a gente, ó, eu preciso que 20 times parem de trabalhar aqui, 20 aplicações parem de trabal pare de fazer deploy para estabilizar e garanta que tá todo mundo na master atualizado para conseguir ter um teste estável ambiente de stage, cara.

  
  

### **00:32:55**

  

**Aurelio Saraiva:** É um calço.

**Renato Filippelli:** Ontem a gente começou a fazer para o ISP contra, tinha alguma feature flag diferente, precisou fazer do zero. Mas

**Aurelio Saraiva:** É a É é é a Fit Flag não vai resolver.

**Renato Filippelli:** eh

**Aurelio Saraiva:** F que a gente não vai resolver esse ponto, mas você vai dar trabalho.

**Renato Filippelli:** é o que eu tento trazer pro time é sempre eh como são novas features, eh cara, fez uma validação inicial, já manda pra master, não fica represando o PR com o cuidado de não quebrar. outras coisas, né? Mas como são novas features de decisão assistida que a gente tá fazendo, eu tentei minimizar dessa forma com o pessoal, mas não é todo mundo que compra essa briga não. Pessoal gosta de fazer e prs e e juntando num numa branch tudo e depois faz uma perzona, sabe?

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** Aí eu começo a me dar mos

**Aurelio Saraiva:** fantástico isso.

**Renato Filippelli:** nervoso.

**Aurelio Saraiva:** Fantástico isso, né? Aí depois não consegue fazer o deploy porque tá muito grande, ninguém revisa,

**Renato Filippelli:** Eh,

**Aurelio Saraiva:** nem consegue aprovar.

**Renato Filippelli:** é isso. Fechou.

**Aurelio Saraiva:** Fechou. Vou lá paraa hora.

**Renato Filippelli:** Valeu,

**Aurelio Saraiva:** Valeu aí.

**Renato Filippelli:** valeo.

**Aurelio Saraiva:** M.

  
  

### **A transcrição foi encerrada após 00:34:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Las notas  

 abr 15, 2026

## AI Platform - Conectores MCP

Invitado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Archivos adjuntos [AI Platform - Conectores MCP](https://calendar.google.com/calendar/event?eid=MHU0bmVwYjY2YmJ1aTQwbXYzMXF2ODhna3QgcmljYXJkby5mb3JjYW5vQGNyZWRpdGFzLmNvbQ)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?usp=drive_web&tab=t.kyvbrvu98ia7) 

  
  

### Resumen

La reunión se centró en la arquitectura y habilitación del Protocolo de Comunicación del Modelo (MCP) para la interoperabilidad, discutiendo las bibliotecas, la implementación de la aplicación y la definición de protocolos de transporte y autenticación, junto con la seguridad.  
  
**Revisión de Arquitectura MCP**  
Se revisó la arquitectura propuesta de MCP, que incluye agentes, un AI Gateway con LLM y servidores MCP específicos para cada aplicación. Esta estructura busca mejorar la seguridad y soportar tecnologías diversas, siendo cada aplicación responsable de su propio servidor MCP.  
  
**Implementación y Bibliotecas MCP**  
Se acordó que la implementación de MCP será mediante la inyección de una biblioteca en el servicio existente para exponer los protocolos HTTP y MCP. El desarrollo de SDK para MCP es esencial para exponer las funcionalidades al protocolo, proponiéndose Fast MCP para Python.  
  
**Protocolos, Autenticación y Pruebas**  
Es crucial definir el protocolo de transporte (como J RPC) compatible con la infraestructura existente y cómo se propagará el usuario autenticado a través de MCP. El equipo reportó progreso positivo en las pruebas de conectividad de Redshift con Cloud Work.

  
  

### Próximos pasos

  - \[Thiago Goncalves\] Crear Hoja Ruta: Crear hoja de ruta de aplicaciones, utilizando la base de Aurelio. Proporcionar visibilidad del calendario de componentes y monitorear progreso.
  - \[Thiago Goncalves\] Definir Accesos: Trabajar con Zan para desarrollar de forma iterativa el modelo de permisos de acceso de tripulantes. Priorizar colectivos, comenzando por Analytics e Ingeniería.

  
  

### Detalles

  - **Discusión de MCP y Arquitectura Propuesta**: La conversación comenzó con una visión de los beneficios de la interoperabilidad del Protocolo de Comunicación del Modelo (MCP) y la necesidad de abordar la alta cantidad de \*tokens\* y las consultas específicas a la base de datos. Se revisó la arquitectura propuesta para MCP, que incluye agentes (como el \*cloud code\* o \*cloud cowork\*), un \*AI Gateway\* con un LLM y \*security proxy\*, y servidores MCP específicos para cada aplicación ([00:02:04](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.jm2i9z5yc11l)). La propuesta sugiere que cada aplicación sea responsable de su propio servidor MCP para manejar mejor la seguridad y apoyar tecnologías diversas como Python y Kotlin ([00:03:51](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.bpezprht4aua)).
  - **Bibliotecas y Esfuerzo de Desarrollo de MCP**: Se discutió la necesidad de definir bibliotecas específicas para los servidores MCP, ya que aunque existen SDK oficiales para lenguajes como Kotlin y TypeScript, cualquier persona podría querer usar una biblioteca no homologada, lo que podría generar riesgos ([00:03:51](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.bpezprht4aua)). Para Python, se propuso el uso de Fast MCP debido a su alto nivel y rapidez para crear servidores, aunque se reconoció que otros lenguajes como Kotlin y TypeScript requerirían un esfuerzo adicional de codificación para crear ese mapeo. El desarrollo de SDKs para MCP en Kotlin, TypeScript, y Python es necesario para el equipo de ingeniería para exponer las funcionalidades al protocolo ([00:05:46](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.svx9hyfpfnvj)).
  - **Implementación de MCP a Nivel de Aplicación**: Se aclaró la implementación de MCP, indicando que, en lugar de crear una aplicación MCP única o un clúster para todas las aplicaciones, la idea es inyectar una biblioteca dentro del servicio existente. Esta biblioteca extendería las aplicaciones existentes al exponer tanto el protocolo HTTP como el protocolo MCP, permitiendo que la misma aplicación se ejecute con dos \*pods\* (uno HTP y otro MCP) ([00:09:20](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.pul6gkaz2e6)) ([00:11:56](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.t9gidtzbmz4h)). Se acordó que la arquitectura ideal busca desacoplar los componentes, aunque el riesgo es generar legado y acoplamiento con estructuras de equipo cambiantes ([00:13:06](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.o1q8z5cmdgpk)).
  - **Priorización de Aplicaciones y Habilitación de Protocolo**: Se discutió que el esfuerzo principal radicaría en definir qué exponer en cada aplicación, ya que habilitar el protocolo MCP no es un esfuerzo considerable en la mayoría de las aplicaciones Kotlin ([00:14:05](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.vea58vmxaa0e)). Surgió la duda sobre si se debe actualizar el lenguaje de la aplicación antes de agregar la biblioteca MCP, con la sugerencia de acelerar la prohibición de conectores MCP en versiones antiguas para reducir riesgos de seguridad. Se identificó que, de la arquitectura total, solo falta habilitar los SDKs en las aplicaciones para el acceso al componente ([00:15:22](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.g2y40clkcvbv)).
  - **Definición de Protocolo de Transporte y Autenticación**: Un punto clave a definir es el protocolo de transporte (por ejemplo, STD IO o J RPC), ya que esto debe ser compatible con la estructura del núcleo y la infraestructura existente ([00:18:08](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.bixnpo21wi0r)). Se destacó la necesidad de definir cómo se propagará el usuario autenticado a través del MCP, ya que la dependencia de la capa de autenticación actual pasa por el \*Kong gate\* ([00:22:22](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.aqfuxwpnaezd)). Se sugirió seleccionar una aplicación en el flujo principal para discutir y expresar este proceso de autenticación ([00:23:48](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.z5a3yzj19egh)).
  - **Pruebas de Conectividad de Datos y Confianza del Proceso**: Se informó sobre el progreso positivo en las pruebas de conectividad, específicamente al conectar \*Redshift\* con \*Cloud Work\*. Se ha implementado un script de instalación simplificado y se están realizando pruebas, aunque inicialmente solo en Mac ([00:23:48](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.z5a3yzj19egh)). El equipo está seguro del proceso y está trabajando para habilitar la instalación de manera simplificada en Windows ([00:25:30](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.9z8ufpw12s77)).
  - **Próximos Pasos, Visibilidad y Desafíos de Seguridad**: Los próximos pasos incluyen generar un \*roadmap\* que mapee los dominios y defina los usuarios a nivel de base de datos y sus reglas de acceso. No se requerirá habilitar el MCP en todas las aplicaciones, sino en un grupo de aproximadamente 15 que son las principales ([00:16:47](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.7dqefwgzln3j)) ([00:27:07](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.d7xztoskbnbo)). El principal cuello de botella será la gestión de permisos de acceso, ya que actualmente se realiza de forma manual y no existe una herramienta específica ([00:28:27](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.8ctqubyn4hys)). Además, el modelo de seguridad para la nueva arquitectura de agentes y conectores MCP es un tema pendiente que requiere colaboración con \*Infosec\* ([00:29:59](https://docs.google.com/document/d/1mSusUVnmNDWKBzBhQNiAcSaZX3pWSPDQMpGqHqbvzGw/edit?ouid=108913238464406425154#heading=h.ai2x4ah9y8u)).

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8zI6T3jV9EFsLCOw4qTcDxIVOAIIigIgABgDCA&detailid=standard&screenshot=false) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.**  
*

# ð Transcripción*  
*

 15 abr 2026

## AI Platform - Conectores MCP - Transcripción

### 00:00:00

   
**Thiago Goncalves:** op cada se benefícios e principal de ser interoperabilidad problema do RP é o elevado de de tokens e real consulta específica no banco de dados a tem alguns riscos de exposi de indevida de dados entendo. Es que me va a preguntar eso para entender. MSP nativa deentes, por los redes son asistentes que pued hacer uso delas. Sim, exatamente. Mas eu consigo me comunicar utilizando protocolos, mas MCP hoje é o principal deles. Perfeito. Eh, conceito que a galera costuma misturar quando falando de MCP é dos frameworks, C de fun. Então, a galera fala, ve MCP, eu quero usar uma C. Só que aí son paradigmas diferentes, tipo os frameworks tipo L chain e outras permitem a prototipação mais rápida e aí não precisa determinadas tools porque tem disponíveis só utilizar a CLI eh acaba exigindo ambiente isolado porque tem acesso a ao projeto inteiro e a execución de função tamb consegue utilizar junto dentro junto para MCP. Eh, o principal a principal vantagem dela é a latcia baixa. Então, para aplica que precisas mais rápidas é uma abordagem melhor. Aí aquí basicamente a arquitetura proposta de MCP ruim para car não precis todos os clientes.  
   
 

### 00:02:04

   
**Thiago Goncalves:** Então ten o Low, o cloud code, pode ter um agente específico o cloud cowork, um agente externo que tipo assim, ah, a gente vai fazer uma parceria com consumir nosso. Então, esentes. A segunda camada é o AI Gatory, onde a gente tem um LLM, onde ficaria security proxy y nessa camada a gente consegue acessar os modelos fundacion para acessar os LMO de uso. Inclusive a gente tem um MCP que o MCP de communication que a gente criou para ir a factory e a gente todo controle de de qual é o acesso a determinadas funcionalidades da da aplicação e por lá consegue acessar os os modelos fundacionais. Então aqui é o LMM Proxy, os MCPs e os agentes também. Aham. Por meio do LLM, por meio do AI Gator, a gente proposedores que ali, Cloud PNA, etc. E os MCPs corporativos, então tipo MCP da Amazon, da Tu conectar para eh levar internas. Aqui son externas aqui. Externas. Eh, belza. Y ter camada só onde ficar os servidores MCPs. E aí a proposta é que cada aplicação seja responsável por seu servidor MCP a gente consegue lidar com as questões de segurança mais facilmente paraar melhor sim.  
   
 

### 00:03:51

   
**Thiago Goncalves:** Eh, e também porque na acreditas a gente tem tecnologias diferentes, tem Python, cotlin eh quando a gente lá no nível da a gente precisa definir quais são as bibliotecas que v ser utilizadas no contexto desses servidores MCPs porque esas bibliotecas MCT e etc mlin oficiais, mas pode vir uma pessoa aquí falar, eu quero usar uma biblioteca que homolog algo do tipo, for a gente e sei lá nos dados coisas do tipo. Então a ideia é que a gente tenha uma lista de quais são para ser utilizados e esses servidores MCPs ser construídos em cima do backend de acredit aplica que a gente tem. No sé si entendí, o sea, no pasemos en una mudanza tal cual esa camada intermedia. Eh, vamos a coser uno de L para entender, ¿no?, cómo es el proceso. unente a través de la IDLM queres llamar un componente que pueda ser eh a través de la LLM antes de procesar directamente a persona de que pasar a través de cuál de eso sería eh aquí un exemplo de tecnologia vai então personagem a gente usar linguagens aquí no exemplo. ¿Por qué temos que dividir por lengu? Porque cada linguagem eh utiliza una biblioteca diferente. Então eu posso até o protocolo MCP tem uma SDK para n linguagem.  
   
 

### 00:05:46

   
**Thiago Goncalves:** para Python a gente propondo MCP porque é mais alto nível na hora de criar um servidor o time consegue criar mais rápido precisa codificar tanta coisa e utilizando STK mais baixo nível tem um esforço maior de codifica pensa pensa que aquí eh son protocolos no necesariamente infraestrutura que que al lógico que cuando un protocolo a traducir o llamada do agente o lenguaje do componente iso iso. O Aurélio falar or de só deixa trazer um ponto aquí todos o MCP Coting SDK MCP Type  
**Aurelio Saraiva:** Hm.  
**Thiago Goncalves:** Script uma una necessidade de desenvolvimento do time da engenharia. Então a engenharia vai precisar tanto ali construir, né, as suas aplicações e construir o código, digitar o código das funcionalidades que v estar expostas pro pro MCP, por exemplo. Quando a gente falando do Fast MCP, daqui é um outro caminho. O Fast MCP framework que pega o protocolo que a gente tem hoje via usando open API e meio que transforma isso num mcpotocolo MCP a gente consegue conectar via MCP. A gente fez esse teste na factor, a gente testando algumas coisas chamando  
**Aurelio Saraiva:** H  
**Thiago Goncalves:** IP y transforma IPI que no caso es claro, ¿no? protocolo para transformar a llamada llamadoente en una llamada IPI concreta.  
   
 

### 00:07:38

   
**Thiago Goncalves:** Caso de Cotlin maior, mas no final das perunas o que que sendo feito aqui é é um mapeamento, né, da ali das chamadas das ferramentas a partir dos agentes para APIs que end points que nós temos ali na API. Então nessa camada faz esse esse mapeamento y aí nessa proposta aquí o que está sendo feito é delegando para cada um que vai expor, né, parons ou acquisition, quem tiver a PI que que precisa ser consumida, vai ser ter a responsabilidade de criar essa camada, né? Aí usando ali o o a a abordagem no caso que é Python a gente em dados por exemplo ser muito comum a gente usar o F MCP estamos quem tiver usando Typescript ou Cotlino eer esforço adicional para criar esa mapeamento. Mira pregunta es en el caso de Cotlin no va que tenemos los componentes en Cotlin que no van a mudar nadaos acceso a CPI correspondent aquí imaginemos que temos no sé eh 100 servicios expostos a través de IP en C no eh lo que estamos teniendo aquí son eh en un extremo e un único protocolo para transformar todo en cosas distintas. Nosotros tenemos son 100 pesas distintas, una para cada uno de los componentes. Nos casos aquí o que falou até de fazer discover mapo que tem aplicação.  
   
 

### 00:09:20

   
**Thiago Goncalves:** Então desenvolvedor tem que fazer quase nada fala assim transforma aí eh utilizando o protocolo MCP.  
**Aurelio Saraiva:** É, eu acho falar termina,  
**Thiago Goncalves:** que rapid  
**Aurelio Saraiva:** termina.  
**Thiago Goncalves:** segenário acaba adicionando muito ruído por agente. Então lá na Factory, quando o pessoal expus tudo que já existia, o pessoal viu que o desempeno ficou legales foram lá e codificar uma específica proiz melhor usando MP nesse caso lá, mas fala aí que eu acho que você também vai complementar essa  
**Aurelio Saraiva:** É, eu acho que assim o ponto aquí talvez ficou claro,  
**Thiago Goncalves:** visão.  
**Aurelio Saraiva:** e dá entend que a gente vai ter uma aplicação MCP única cotlin para todas as aplica cotlin eh ou às vees d entender de que ten aplica para cada aplicação. Por exemplo, ten aplicación MCP por para por perso, só que aquí na verdade o que que ten serviço de perso. O que fazendo injetando dependcia,  
**Thiago Goncalves:** Mhm.  
**Aurelio Saraiva:** uma biblioteca dentro do serv de person que al de expor o protocolo HTP, eu vou expor os MCP tamb criando aplica nova nesse processo,  
**Thiago Goncalves:** Exatamente.  
**Aurelio Saraiva:** né? Eu tô estendendo as aplicações  
   
 

### 00:10:39

   
**Thiago Goncalves:** É isso mesmo, Aurélio.  
**Aurelio Saraiva:** existentes.  
**Thiago Goncalves:** Aqui é a visão mais alto nível mesmo do C4. Eh, masar no a ser que no  
**Aurelio Saraiva:** No,  
**Thiago Goncalves:** entendo, ¿no? o aplica y aplica esto es una forma de accesar aplicado  
**Aurelio Saraiva:** eso  
**Thiago Goncalves:** exactamente más intendo que que están falando que en algunos casos vamos a querer ter caminos de acceso directos a una aplica porque te sentido va a ser de forma vertical directa más al mismo tiempo queremos tener también como un acceso universal para todos aplicativos de docotlin que puede ser también usado más o performance dependiendo que acar puede ser melor un camino que otro. Sim, se quiser agregar aplica eh daría para abstrair iso no nível do white ll enxerga cada to de cada ferramenta e agrega a gente poderia criar uma aplicação nova, por exemplo, para home para expor tudo que home, mas aí tem esforço de desenvolvimento. Mas tem tem um ponto aí que o Aurélio trouxe que eu tenho dúvida de qual que vai ser a melhor estratégia. Acho que a gente vai aprender, né, que de fato aqui no desenho ficou parecendo que eu tenho um cluster MCP para todas as aplicações, né?  
   
 

### 00:11:56

   
**Thiago Goncalves:** E não vai ser isso, mas também ao que extremamente ineficiente ser um por aplicado de domínios que eu acho que a ideia que Aurélio  
**Aurelio Saraiva:** Não, não, não.  
**Thiago Goncalves:** coment  
**Aurelio Saraiva:** Na verdade no Thaago, na verdade o que o que acontece a gente injetar uma biblioteca dentro de sabe?  
**Thiago Goncalves:** Ah, tá.  
**Aurelio Saraiva:** Biblioteca abrir porta HTP y abrir porta MCP.  
**Thiago Goncalves:** Sí,  
**Aurelio Saraiva:** Eu vou ter dois pod rodando núcleo,  
**Thiago Goncalves:** exactamente.  
**Aurelio Saraiva:** un pod que HTP y pod que ser o MCP. Mesma aplicación.  
**Thiago Goncalves:** Obrigado. Aplica exatamente aplicación. Ah, mas iso vai ser toda que não vai precisar de toda, né?  
**Aurelio Saraiva:** No.  
**Thiago Goncalves:** A minha dúvida era, não, agora então você vai precisar porque imagina o portal de operações que vai ter que ter que conta de opera desculpa agente que resolver problema de backofice e no limite precisa acessar todos os componentes de auto equity, por exemplo. Uhum. Certo. Então se o quando a gente fala aplicação é componente também, tá?  
   
 

### 00:13:06

   
**Thiago Goncalves:** Então, se tem que injetar uma biblioteca no nível do componente, talvez todos os componentes vão ter que ter uma injeção. E aí a minha dúvida é, aí em cima de cada componente vai ter uma caixinha de MCP ou você vai ter uma caixona de MCP? Uma caixinha em cada aplicação. Exatamente. Aurinha cada uma. Tava diferente que entendi primeiro.  
**Aurelio Saraiva:** Mhm.  
**Thiago Goncalves:** É porque eu tava nessa linha, eu tava achando que daria pra gente, por exemplo, lá em Fisk, risk tem n componentes, tem n aplicações. Eu achei que daria pra gente colocar uma caixinha em cima do MCP, uma caixona, para expor várias coisas. É o que o Felipe falou aí você pode construir isso e agregar construir  
**Aurelio Saraiva:** É só que só que a gente muda com frequência as estruturas de time,  
**Thiago Goncalves:** aí  
**Aurelio Saraiva:** estrutura de aplicação e aí a gente comea a gerar legado de acopamento aí com contexto que dinmico, né?  
**Thiago Goncalves:** es un poco concepto de microservicios desde el punto de vista de arquitectura. Eh, luego tenemos cuál es o esfuerzo de desenvolvimiento de cada cosa.  
   
 

### 00:14:05

   
**Thiago Goncalves:** Siamos eso a un lado, el punto de vista de arquitectura, o ideal es desacoplar, ¿no?, eh, cada uno de los componentes o seu propio forma de ser acresados e que tiene transversal o más ligero posible porque se empieza a meter cosas, empieza a acoplar, luego version. Ah, eu acho que estaba viajando aquí mismo. Faz sentido. Pero a mí hipótesis de partida era esa, que vamos a hacerte añadir algo a cada componente para poder ser acresado con alguna cámara transversal. Cuando entendí que todo era camada era un poco Okay, más o menos entendí. Sí,  
**Aurelio Saraiva:** Eh, na melhor cenário, tá? Eh, pessoal,  
**Thiago Goncalves:** cabron  
**Aurelio Saraiva:** assim, melor cenário aquí, basicamente todas as aplicações cotonas seguidos, algumas estou fora, mas assim, no geralas est muito parecidas, né? Eh, uma vez que a gente faz uma aplicação, né, relativamente tranquilo a gente replicar isso de forma rápida em várias aplicações, né? Não é um esforço tão grande habilitar o protocolo MCP. O talvez o esforço maior aqui em definir o que que eu quero expor em cada aplicação e habilitar habilitar, eu posso habilitar 10 aplica aquí, cara, una semana fácil, né?  
   
 

### 00:15:22

   
**Thiago Goncalves:** Só tem um detal vers de linguagem, por exemplo, a aplicação usando versaliz saca aí, tipo assim, faria sentido a gente só adicionar o ali o a biblioteca para habitar a porta MCP ou a gente teria que atualizar primeiro a linguagem para tipo reduzir risco de segurança y aí a gente adiciona.  
**Aurelio Saraiva:** Ah, iso aí que tomar decis o que que se prrequisito ou não, né?  
**Thiago Goncalves:** En general, en ese traído eu trataría de acelerar o de prohibir los conectores MSP porque es problema que hayat antes de pensar enentes MSP que tenemos versiones antigas más podríamos haber resolvido ya en office no si no vamos a a fase de vagar muto o proceso de desenvolviento de los conectores, ¿no? Porque entendo que entonces queremos criar esto más a día de hoy, ¿qué tenemos criado de toda esta arquitectura? Verdado, ¿no? Sí, tem tudo. Falta criar componentes. Isso falta habilitar os SDK na aplicación, que falou LM con MC ya temos, ¿no? Y estas tres caixas también temos. Parcialmente temos aqui e aqui já temos. Só faltaria essa essa parte aqui. Aqui temition, aplicação que já tá com MCP habilitado.  
   
 

### 00:16:47

   
**Thiago Goncalves:** Aqui tem algumas alguns componentes que já tem. A gente já começou eh communication também já expos una aplicación. Sería sería bueno ver un mínimo calendario para entender cuándo hay gente va a tener toda esta camada feita y esta camada externa feita e cuando hay gente va a tener todos os componentes con o acceso entra iso entra ali nos próximos passos que tipo assim a gente eh consenso que utiliz como camada neutra eh centralizar governan no LLM e uso dessas bibliotecas diferentes, mas o que tem aberto ainda é mapear o os domínios, que é o que você tá falando. Eh, a gente defini os usuários a nível de banco de dados, tipo assim, ah, que que vai fazer? Então, por exemplo, no na PO que a gente fazendo MCP do Rift, a gente vendo que a gente vai ter que ter muito cuidado por identidade de acesso. Então esse é um trabalho que a gente precisa tipo assim, ah, uma vez que a gente priorizou a aplicação, a gente tem que priorizar regra de acesso e o que ela vai expor uma dúvida, a gente falando aqui de MCP para aplicas, mas quando a gente fala, por exemplo, de MCP para aplicações externas, a gente estava discutindo na em software development que tem uma discussão do MCP do Figma, por exemplo, não fica no no domínio do do time de dados aqui.  
   
 

### 00:18:08

   
**Thiago Goncalves:** que esse é o MCP que na verdade a a a empresa disponibilizando pra gente. Mas entra ali, ó, entra no MCP corporativo. apando MCP corporativo alp do Figma por exemplo então Figma só que a gente quer usar a gente vai a gente vai entrar aqui assim como a  
**Aurelio Saraiva:** No.  
**Thiago Goncalves:** WS qualquer serviço externo que que disponibiliz MCP server nessa a ideia futura o acesso para esses MCPs externos para gente saber o que que a galera acessando porque hoje ah Você sai uma chamada daqui para acessar lá, aí ele passa por ali. É pra gente saber o que que o pessoal tá usando, porque hoje a gente não tem controle. E essa e quando você fala ali essa caixinha, que que significa essa caixinha? Que que é aquilo? São os MCPs de terceiros. Então, mas não tem uma caixa, na verdade, certo? Não tem uma, você não tá, não tem um repositório que tá representa só uma representação de governança. Então, ok.  
**Aurelio Saraiva:** F. Dúvida aquí, tá? É que OK, a gente tem o protocolo MCP, né, mas a gente falou qual o protocolo de transporte, né, e para gente definir porque a gente tem STD IO,  
   
 

### 00:19:27

   
**Thiago Goncalves:** Ah.  
**Aurelio Saraiva:** a gente tem protocolo baseado en J RPC, así uns protocolos que a gente precisa definir iso iso claro, inclusive ver si o a estrutura do núcleo suporta es protocolos,  
**Thiago Goncalves:** depender do caso de uso,  
**Aurelio Saraiva:** Sí.  
**Thiago Goncalves:** mas por exemplo no LFW consegue habilitar isso tipo facilmente assim qual protocolo que quer utilizar fica opcional mesmo de quem tá criando workflow Acho que é  
**Aurelio Saraiva:** Sim, a infraestrutura nossa talvez não suporte algumas coisas, tá? É isso que dizendo, sabe? a gente que avaliar,  
**Thiago Goncalves:** No.  
**Aurelio Saraiva:** ver se a gente vai precisar de evolução no núcleo para alguns tipos de protocolos, tá? Porque hoje a quando a gente fala principais aplica em cima do do Cong, tá? Elas pas pelo Kong, tem toda una camada de autenticação que passa pelo Kong gate, que propaga todo usuário, né?  
**Thiago Goncalves:** Aha.  
**Aurelio Saraiva:** Eh, agora se eu ten o protocolo MCP Cong, eu vou ter que passar por alguma camada que ter que propagar usuário autenticado. Eh, e aí talvez quear pelo ingress do núcleo,  
**Thiago Goncalves:** Hum.  
**Aurelio Saraiva:** né? Só quera estrutura sabe o autentica camada entisa pensar nesses detales de de  
   
 

### 00:20:49

   
**Thiago Goncalves:** Eh,  
**Aurelio Saraiva:** comunicación.  
**Thiago Goncalves:** sim. Eh, parte de autenticação, a princípio ficaria ali no light lnm, mas acho que a gente ainda pode discutir, mas essa questão de protocolo,  
**Aurelio Saraiva:** depas aplicações, tá? O  
**Thiago Goncalves:** sim, sim, eu só comentar sobre essa questão de imita ali do núcleo, é só fazer o deploy no linko certo,  
**Aurelio Saraiva:** fm.  
**Thiago Goncalves:** mas dá pra gente discutir, mas acho que é um ponto importante, mas a gente tem que deixar isso bem claro porque vai dar para centralizar iso. Okay. Esto que está vendo para accesar os componentes de os aplicativos. Luego temos la parte de de dados. Sí. Eh, inclusive, na verdade, acho que já tem algumas novidades. É, é, mas a parte de dados a gente qual que sendo a estratégia a gente tá com aquele desenho fácil aí dar para ver que tem o desenho daqu era só era aqui. O que que eu tô marcando aquí? a gente discuss protocolo de de comunica que ponto importante. Eh, aí a gente criar um roadmapis aplica e como que a gente expantes pra gente expor a gente ir acompanhando también.  
   
 

### 00:22:22

   
**Thiago Goncalves:** o que Aurelio faló que ser relativamente rápido crear esas bibliotecas en cada uno de los componentes para eh porque una vez que fas una resto es similar para ese caso típico de fase conentes, ¿no? Eh se movi todo esas y o Aurélio está concordando aquí. Então sim, com certeza.  
**Aurelio Saraiva:** concordar para criar que para gente processo.  
**Thiago Goncalves:** Eu tenho só uma dúvida. Infelizmente Zan conseguiu ver porque o Zan troue alguns pontos de de alteração que a gente teria queer em Alf também, né, Aurélio? Se não me engano, também falou sobre isso, que acho que é um ponto também relevante, né, que para garantir um determinado nível de acesso pelas funcionalidades que a gente quer liberar esse acesso dentro da aplicação e afin  
**Aurelio Saraiva:** Sim, hoje a as aplica backend Elas tem uma dependência da camada de autentica. Eu não preciso conhecer o token do usuário, mas eu preciso concerte de usuário que sendo eh propagado. Informa ho devolve pra gente con gate. precar cómo que eso va a ser propagado no MCP, ¿sabe? Eso precisa estar claro, porque precisa definir o protocolo de transporte, sabe?  
**Thiago Goncalves:** Mhm.  
   
 

### 00:23:48

   
**Aurelio Saraiva:** se vai ser em cima do J RPC, se vai ser SDD IO, o que que a gente vai usar de de protocolo, sabe?  
**Thiago Goncalves:** sugerir pegar alguma aplicação que no flow para expressar fluxo a que a gente discutir  
**Aurelio Saraiva:** Sim, sim,  
**Thiago Goncalves:** iso  
**Aurelio Saraiva:** a gente depois acho que só para gente como aquí pra gente trabalhar depois, tá?  
**Thiago Goncalves:** no minutos. Ok. Aham. Posso tentar simplificar uma quer mais um sobe ali um sobe um tem esse aqui. Tem o anterior ali que é o do teste que a gente tá fazendo. Pode subir que são os vídeos que a gente fez aqui. Ah, eu acho que esse aqui facilita un pouco qual coisa a gente mostrar esta vimos custos. Ah, a gente viu por cima, mas acho que como você perguntou, eu fiquei na dúvida se você queria ver de novo. Mas esse basicamente aqui o que que a gente fazendo? A gente conseguiu conectar o headshift com cowork, a gente conseguiu testar, inclusive implementar um script para instalação ser muito simples. Fiz o teste, várias pessoas fizeram teste ainda, só em Mac. A gente tentando, estamos trabalhando no Windows e ali a gente ter um headshift service isolado para que a gente serv pela role de acesso da pessoa voltado para enta.  
   
 

### 00:25:30

   
**Thiago Goncalves:** Aí vai ter lá o meu acesso que seria, por exemplo. E aí a gente terminando de testar algumas coisas, inclusive hoje a gente liberou, se não me engano, pr pro Mateus, né, fazer o primeiro teste. A gente liberou para um cliente de analíticas fazer os primeiros testes. É, então aqui a gente tá bem confiante que tá indo. Deixa uma dúvida de usuário. Eu quero fazer uma pega um caso real. Eu quero fazer uma quer num banco de dados de WhatsApp que esqueo pegar todas as conversas de ontem, por exemplo. Uhum. É por aqui. É por aí. Essa base vai ser de Trusted que você vai ter acesso aqui. Ah, essa base vai est dentro de trusted e pelo head shift eu entro aqui. O ponto é que para meio posso trocar pro tem problema nenhum masago que tenham também por isso que a gente parque o percentual de ser para analíticas a maioria só que a gente teve que comear com con o Mac para gente conseguir testar que demora muito para construir acho que semana que vem comigo mais preocupado com a galera que eu É o problema a gente tá combinando com servid como fazer instalação e afin porque acaba tendo um nível uma camada um pouco diferente fazer uma instalação na máquina no terminal tem para fazer instalação, mas super simples basicamente rodar mas é porque precisa instalar algumas reras configura que precisa a gente tem duas opções.  
   
 

### 00:27:07

   
**Thiago Goncalves:** Script, tem uma outra que fez que usando MCP bundle, você arrasta no cloud e instala. Aí testei funcion porque acesso, mas é a proposta. Isso é legal. É, mas a gente tá tentando trabalar aqui de maneira super rápida pra gente habilitar isso bem de uma maneira muito simplificada. Assim, hoje eu fiz uns testes, por exemplo, conseguir rodar algumas coisas. Perfecto, perfeito. Trabal para fechar tres cosas. Primero, eh me gustaría si podemos ver a Sync eh una dos slides con un poco de visaudo roadmap calendar la parte principalmente de componentes aplicativos, ¿no? Las próximas semanas vamos a hacer una camada intermedia, las bibliotecas a niveles componentes, algo de alto nivel, eh, no tiene que ser el mundo y esta parte de aquí también hablamos eso más para tener un poco de visibilidades, ¿no? Esa pregunta va a surgir de como estamos progresando con un pouco de visibilidades. Tenas dúvidas sobre iso. Eh, a gente vai ser exaustivo nas aplicações. Todas aplicações créditas vão ter uma parte MCP ou a gente escolher algumas podemos fazeras temos 300 aplicações no que 540 acho  
   
 

### 00:28:27

   
**Aurelio Saraiva:** Mas a gente precisa de todas, gente. A gente tá falando aí que a gente tem umas 15 aplicações que as principais e o restante satélite. Eh, o MCP conectar todas as aplica porque algumas aplicações elas são prox de aplica sabe no sentido  
**Thiago Goncalves:** que es ese número de aplicaciones. calendario tú sería este calendario inclusive no sabemos si te sentido  
**Aurelio Saraiva:** bypasse.  
**Thiago Goncalves:** no no es un tema no para motud luego hecho que o agargalo en todo esto va a ser dos cosas a la primera eh los permisos de acceso porque problema es que no tiene un modelo de de permiso no no tenemos en geral para acreditas ahora mismo feito de forma manual No tenemos ferramenta, estamos mudando eso más y no tenemos específicamente para todo eso va a ser eh hogar galón, ¿no? Porque en una semanas vamos a tener toda arquitectura rodando, cuando va a ser másentado no vamos a poder desplegar porque no vamos a saber qué nivel de acceso va a tener cada uno tripulante. Claro, ese tema deberíamos pues ir traballando con sano, fa para también forma un poco iterativa, ¿no? también eh tal vez no se trata de resolver pues todos los tripulantes en la primera versa no más podemos pasir por colectivos comenzando por los teams de analytics, de de ingeniería, etcétera, ¿no?  
   
 

### 00:29:59

   
**Thiago Goncalves:** Sí. Y luego otro tema es todo modelo de seguranza, ¿no? De todo esto que es un tema que falamos para programa de Infosecando dentro del programa de Infosec realmente ainda no tenemos una línea específica de cómo eh diseñar y desenvolver todo modelo de seguranza para toda esa arquitectura nueva de ayentes eh conectores MSP, etcétera. en eso eventualmente puede ser también un gargalo porque hay gente no va a querer asumir o risco de desplegar determinadas cosas si no tenemos un modelo de seguranza listo, ¿no? Pronto. Talvez seja onde eu ten un pouco mais de dúvida de como vão ser as coisas assim, sabe? De fatto a gente precisa estressar un pouco mais discussiva ao que dever trabalhar pertos de fal para comar a focis que va ser lo complexo modelo de seguran interesante traballo vamos ahí avanzando. Aí o que que pensando de roadmap inclusive é pegar Aurélio aquela sua base lá que você tem das aplicações e a gente fazer um roadmapado naquelas bases. Mas aí depois a gente conversa nocron aquí tamb valeu pessoal,  
**Aurelio Saraiva:** Bon,  
**Thiago Goncalves:** obrigado. Valeu Aurélio.  
   
 

### La transcripción finalizó después de 00:31:26

  

*Esta transcripción editable se ha generado por ordenador y puede contener errores. Los usuarios también pueden cambiar el texto después de que se haya gene
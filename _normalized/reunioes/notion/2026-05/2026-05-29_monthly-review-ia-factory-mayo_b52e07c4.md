---
title: Monthly Review IA Factory - Mayo ‣
date: 2026-05-29
datetime_madrid: "2026-05-29 14:00"
datetime_brt: "2026-05-29 09:00"
source: notion-meeting-notes
notion_page_id: 36fed3be185b805498e5caaab52e07c4
notion_url: "https://app.notion.com/p/36fed3be185b805498e5caaab52e07c4"
series: Monthly Review AI Factory
type: Comitê
language: EN
topics: [IA & Agentes, FinOps & Custos, MCP, Backoffice]
people: []
has_summary: true
has_transcript: true
transcript_words: 8343
raw: _raw/reunioes/2026-05-29_monthly-review-ia-factory-mayo/notion-b52e07c4.md
raw_id: reu-2026-05-29-monthly-review-ia-factory-mayo
---

# Monthly Review IA Factory - Mayo ‣

## Resumo

### Action Items
- [ ] Manu to circulate summary from Anthropic/AWS meeting
- [ ] Team to coordinate with FA regarding cybersecurity initiative and agent platform control
- [ ] Schedule workshop with Anthropic
- [ ] Evaluate MCP connection opportunity with Anthropic for Creditas
- [ ] Consult with Bia and Jean about developer adoption strategy
- [ ] Collections team to finalize CAPTA API integration for credit card payments (target: next week)
- [ ] Launch V7 architecture for Sales (expected this week)
- [ ] Expand Sales eligibility from 10% to 60% (June 1st)
- [ ] Launch Collections agent in new architecture during Imperio week
- [ ] Deploy Harness to all engineering (June 1st, with 100% adoption target by July 1st)
### Reunión con Anthropic y AWS
- Meeting held with Anthropic and AWS at Creditas with valuable insights
- **Three pillars of AI transformation journey:** People (fundamental for other pillars to work), Processes (hyper-efficiency), and Products (developing things never thought possible)
- Anthropic is B2B focused, not B2C - interested in enterprise solutions
- **Software development insights:** Teams at Anthropic are smaller, with some individuals owning entire products end-to-end
- AI is not yet mature for automatic commits or PRs to production - humans still required in code review loop
- Design with Claude is not yet 100% mature
- **MCP distribution opportunity:** Anthropic open to evaluating MCP connection with Creditas if we have a use case
- Banco MCP layer connects via Open Finance - potential business opportunity
- **Products launched:** Opus 4.8 and Claude Security (commercial extension of Claude Mythos)
- Multi-agent architecture with skills is the direction the market is following
- Anthropic's focus products for enterprise: software development and cybersecurity
- Mercado Libre identified as benchmark for AI use in software development
- Creditas ranked in top 10% of \~30 clients in Brazil
### Métricas de Tokens y Costos
**Costos de APIs (modelos):**
- Gemini applications: highest cost, predating IA Factory creation
- Estimated sources: BP models, insurance, summaries and transfers (communications team)
- April costs: \~\$15,000 USD
- May projected costs: \~\$24,000 USD
- **Major increase:** Bedrock/Claude Sonnet jumped from \$1,300 to \$7,800
- Agent Flex identified as potential driver of increased costs
- Cost alerts in place but no hard blocking during experimentation phase
- Considering consumption limits outside Factory to create friction for model selection
**Consumo de tokens:**
- May: 16 billion tokens vs. April: 10 billion tokens (57% growth)
- Estimated Cloud and GitHub Copilot: 2+ billion additional tokens
- Total: \~18.5 billion tokens monthly
- Cannot track Gemini chat tokens (part of Workspace package)
**Costos de licencias:**
- GitHub Copilot, Anthropic, Perplexity tracked
- Claude licenses: 715 active, projected reduction of 58 in June
- Managing unused licenses actively
**Costo total consolidado:** \$49,037 USD en mayo
### Transformación Cultural
- **Four major initiatives running in parallel:**
- IA Conecta: Second cohort for Cloud license holders
- Estação IA: Open forum with 600+ participants, high engagement
- Data hackathon: Completed in May, another planned for next month
- Leadership training: Principals and managers focused on problem-solving with AI themes
### Sales Agent (AutoEdit)
**Scope:**
- Currently at 10% eligibility within AutoEdit funnel
- Expanded horizontally from approval to closing the deal
**Key evolutions:**
- Can now send biometrics, request missing documents, receive documents, validate photo quality
- Can place documents and complementary data in correct locations
- Closing deals independently with minimal errors
- Improved quality methodology to verify correct pricing and loan rule compliance
- **Follow-up implementation:** Proactive re-engagement with personalized messages when clients stop responding
- Audio understanding: Can process WhatsApp audio and respond with text
- Expansion to 50% eligibility on June 1st
**Current focus:**
- **V7 architecture:** Single agent with skills and tools - main bet for improving conversion
- Expected deployment this week or next
- Expansion from 10% to 60% eligibility
- Automating quality evaluation and automatic debugger
**Performance:**
- Conversion holding steady at \~20% (not improving)
- Productivity and automated deal completion improving significantly
- Nearly at consultant level for automated deal completion
**Discussion points:**
- Need to analyze consultant performance difference between WhatsApp-only vs. phone calls
- Phone negotiations may create conversion uplift that needs investigation
- Need deeper intelligence on when/why phone calls are used and their impact
### Collections Agent
**Expansion and performance:**
- Scaled to 60% of volume (100% of 1-4 range, 50% of 1-30 range)
- **Transfer rate improvement:** Reduced from 25% to 12% this week
- Achieved through negotiation/flexibility/postponement skills, knowledge base improvements, and prompt evolution
- Final target: 5-7% transfer rate with full agent deployment (expected in \~2 weeks)
- Meeting or exceeding conversion at both conversation start and safra end
- Testing expansion to 31-60 day range (different policies/discounts)
- CX agent created with prompt and knowledge base, testing in staging
**Architecture migration:**
- Moving from LangFlow to LangGraph for more efficient code
- Will enable file reading (current #1 transfer reason)
- Will enable new CX agent without rework
**Payment methods:**
- PIX and Boleto already implemented (highest conversion)
- Credit card integration in progress with CAPTA provider
- Planning to add scheduling capability for future payments
- Planning due date modification for recurring late payers
**Model selection:**
- Using GPT 5.2, not Claude
- Tested GPT 5.5 but too high latency and cost
**Top transfer reasons:**
- #1: File sending (to be resolved with architecture V3)
- #2: Credit card (CAPTA integration in progress)
- Resolving these two would achieve 5% transfer rate benchmark
**Performance data:**
- AI + transfer flow outperforming old operation at both contact point (39% vs lower) and final safra (59% vs \~49%)
### Casos de Uso Auto High-End
**Focus:**
- Automating risk processes for formalization and credit
**Architecture:**
- Multi-agent approach with 6 specialized agents in shadow mode
- Each agent specialized: document analysis, inspection analysis, client profile interpretation, etc.
- Agents run in parallel, then send insights to decision agent
- Componentized approach allows flexible reordering of workflow
**Development approach:**
- Developing in LangFlow first, then migrating to LangGraph when consolidated
**Performance:**
- Average accuracies near 90% with backtest data
- More conservative than human analysts (transferring cases analysts wouldn't)
**Next evolution:**
- Building comprehensive datasets with fraudulent files and practical knowledge
- Connecting with memories for more intelligent, context-rich decisions
- Datasets will include data from AutoEquity, Home, and AutoFim
### Software Development - Harness
**Recent evolutions:**
- New Harness plugin version with 14 commands consolidated into 4 generic, scalable commands
- AI context creation for all Creditas repositories
- Spike/plan/test commands for development cycle macro stages
- Automatic version checking when dev opens terminal
- Starter kit adopted beyond C2C (AutoFim B2C, AutoEquity)
- PRD command for PMs to standardize Jira task descriptions
- Sensei CP: code quality sensor
**In progress:**
- MCP Gated in CloudFlare with InfoSec for secure MCP distribution
- Kotlin pattern and Pipeline Design incorporation into Harness
- Figma-to-Cloud handoff for design
- Testing direct Figma-to-code development in B2C and C2C squads
- Cross-squad portal agent consolidating pipelines, queues, metrics
- Testing CodeRabbit for PR reviews with YAML
**Rollout plan:**
- All Hands on May 17th communicated new development approach to entire Product Tech team
- Ambassador session today with staff and ELs from each squad for detailed explanation
- **Harness available to engineering on June 1st**
- **Target: 100% effective adoption by July 1st**
- Significant change for 140-150 developers across all squads
**Adoption sentiment:**
- Minimal detractors so far - only 1-2 people from one team with concerns
- Most developers excited to test and experiment
- Low volume of resistance currently
- \~10-15 teams had under 20% AI utilization, but majority already using in some form
- Plan to work with People team to monitor feedback and support adoption
### Próximos Pasos en AI Loops
- Discussion about implementing AI loops in engineering (similar to sales/collections)
- Concept: Agent fixes legacy code, deploys to production, observes, creates loop for continuous improvement
- Not yet implemented but good evolution point
- First automation testing: automatic bug fixing throughout tail instead of manual intervention
- Good results in automatic code standardization tests

## Transcrição

Vamos! Iba a decir ya el tema de hoy, realmente el tema de la década o del século, ya no sé. No, más de 12 meses no aguanto con un mismo tema, eh, si puede ser algo de que a 12 meses máximo después ya este negocio que os agente es take over. porque no puedo más. Al mismo tiempo, como hablamos serio, el tema va mudando cada tres meses, porque es Programming Engineering, Harness Engineering, ahora AI Looks.
¡Memory! ¡Memory! ¡Word Model!
¿Podemos? No, no, puede ser un minuto, un minuto. ¿Alguien tiene algo que decir? ¿Alguna cosa que pueda hablar en ese minuto? ¿Alguna broma artificial? ¡Gracias por ver el video!
¿Has hablado con Anthropique? No, no lo he hablado. Podemos hablar aquí. Ayer yo, Masuki y Renato tuvimos una reunión con... con Anthropic y con AWS en Acreditas. Fue muy bien, la reunión, tuvimos bastante insight interesante aquí. Sí, confieso que lo hice aquí. ¡Qué suerte, Álvaro! Muy bien. Voy a circular. Manda el resumen.
Manu, sí, creo que tuviste mucho insight, hablaste un poco sobre la cultura, sobre los tres pilares de la jornada que ellos están... Antropic está creando una jornada de transformación mundial con tres pilares. El primer pilar es un pilar de personas, que para ellos es fundamental para que los otros dos pilares funcionen. El segundo pilar es un pilar de...
HIPER EFICIENCIA PROCESO PROCESO Y PRODUCTO PROCESO Y PRODUCTO PROCESO No, el tercero que era el producto, ¿no? Entonces, personas, proceso y producto. Eso, personas, procesos, productos. Y el segundo era procesos, donde traes super eficiencia desde el punto de vista de procesos. Y el tercero, productos, donde empiezas a desarrollar cosas que nunca pensabas que desarrollarías.
Entonces tuvimos estas trocas, hablamos bastante también sobre la parte de software development con ellos, de cómo estaban haciendo la estructura del equipo también, hasta allá adentro. Creo que tuvieron algunos ensayos interesantes. Ellos ya están en un nivel de tener equipos menores, personas que casi son dueños de...
de productos, y también hubo un insight interesante de una discusión que tuvimos aquí internamente sobre AIA, de modo general, ya está madura, por ejemplo, para comitar o hacer PRs automáticos, llevar código para producción de manera automática. Ellos, allá, aún no lo hacen. Entonces, hubo un incidente interesante.
Es la única parte del desarrollo de software que ellos colocan un humano dentro del flujo para validar, hacer el code review, testar y así. ¿Qué más, Masuki y Renato? Me pareció interesante que comentaran sobre el diseño, que el diseño es un tema al que Claude aún no es 100% maduro, y hemos visto eso en la práctica.
las experiencias que hemos tenido. Evoluciona, pero aún no es 100% maduro. Comenzamos a comentar sobre usar Antropic como un canal de distribución nuestro. la idea de tener un modelo de negocio como OpenAI, que es muy enfocado en B2C, ellos son B2B, entonces no quieren tener un marketplace, pero al mismo tiempo comentaron que si nosotros tuviéramos alguna idea...
en usar un MCP conectado a Creditas como a Cloud y que a gente puede hacer eso. Yo lo vi interesante también para pensar dentro de nuestro proyecto de distribución. Ellos comentaron que el mercado... Disculpa, Rafael. Ellos dijeron que si tenemos interés en colocar un MCP con conexión Antropic, que hablemos para que ellos avalíen eso. Sí, es un formulario. Ellos liberan un MCP y ahí a gente diseña un caso de uso donde un cliente puede entrar.
en el Cloud y se conecta a Acreditas. Y esto se conecta a un negocio que Jota mandó ayer para mí, que me pareció muy interesante, que es un layer que se llama Banco MCP, en el que se conecta... con el MCP en la camada de Open Finance. Entonces, creo que hay una conversación para nosotros en ese sentido. Ellos dijeron que el Mercado Libre es el benchmark que ellos conocen en uso de IA para el desarrollo de software.
También comentaron sobre productos que lanzaron ayer, lanzaron Ops 4.8 ayer. lanzaron algunos productos que, en realidad, son plug-ins a lo que tienen hoy, que es Cloud Security, que es una extensión de Cloud Mythos. que ya está comercial. Les mandarán un webinar que explica cómo podemos usar Cloud Security, que es una instalación más en backend, creo que tiene que envolver al equipo de Foundations aquí.
Hablaron sobre arquitectura multiagentes con skills, que este es el camino que está todo el mundo siguiendo. Yo no participé ayer de la reunión de AI Sales, pero sé que hubo una discusión. con relación a eso. Ellos hablan de equipos en la Antrópica, hay equipos de una persona, son personas que se construyen de inicio a fin, como Thiago.
Tiago mencionó... Yo, una persona. No es el modelo de Product Owner, Técnica Lead. Ellos comentaron que hay muchos times que es una persona mismo, Ricardo. Depende, siempre depende del proyecto. De la arquitectura que usted está trabajando con, etc. Él dijo que es una persona en el lab, Simasul.
¿Es un proyecto de Labs? No, al contrario. ¿Es un proyecto de Labs? No es un proyecto de Labs. Es un proyecto científico. Y en cuanto a productos, dependiendo del equipo, hay personas que son solo una. Es un oximorón, un timbre de una persona es un oximorón.
Bueno, voy a hablar un poco de lo que he oído, el foco de él. Aprendí a hablar de Clóvis, la primera cosa que aprendí fue a hablar de Clóvis. Segundo, que son focados en enterprise, B2B. Entonces, el interés de Anthropic es vender para B2B, no para B2C. Entonces, los productos que consideran que ya tienen PHD para ofrecerles a las empresas son...
de desarrollo de software, como dijo Mazuki y Thiago, y cybersecurity. Eso fue lo que me quedó en la mente. Dijeron que ya tienen los mejores productos para poder hacer eso y ofrecer el B2B a las empresas. El resto es redundante, que es lo que Mazuki y...
Comenten con FA, el tema de Cyber Security comenten con FA para coordenar con él. de nuestra iniciativa de control de agentes, de plataformas de agentes. Entonces, Renato dijo, vamos a marcar este negocio ayer, ¿no crees? Marcar un workshop con ellos.
Y creo que eso fue todo, fue una conversación muy productiva. Hice una pregunta al final para él y le dije que le daría un feedback real aquí, porque ellos elogiaron bastante el nivel de pregunta que hicimos allí, la profundidad de los temas. Da un feedback para nosotros, ¿dónde piensan que estamos? Están en el top 10, el top 10%. Y creo que tienen 30 clientes en Brasil. En fin, creo que les gustó. Hicimos hasta una brincadeira. Hicimos hasta una brincadeira. Entonces, ustedes tienen 10 clientes y nosotros el top 10.
Exactamente. Somos el top 10 de nuestros clientes. Depende de la comparación con el boticario. Exacto, depende de la comparación. Pero bueno, todo bien. ¡Vamos, gente! ¡Vamos! ¡Vamos, gente! Me caí aquí, no sé si se dieron cuenta. Gente, voy a pedir un favor. Si me caí, ¿alguien de las EA Factors puede tocar? La Internet aquí aparentemente está un poco...
Estábil, ¿está? Pero vamos allá. Ustedes están llegando hasta Leitón, ¿no?
Vamos a pasar aquí a una visión general sobre varios temas, yo coloqué 10 minutos para Factored 6, pero en realidad es al contrario, perdón Dekker. un tempinho a más para de collections que tienen bastante información interesante allí. Después vamos a hablar de software development y también truste la pauta aquí para hablar sobre el MCP del Redshift de primeros testes, cuánto que a gente está gastando allí de costos en relación a
al Redshift, primeras impresiones y el mayor desafío que ya identificamos en relación al MCP con el ambiente analítico. Y próximos pasos en relación a esa... Aquí tenemos un resumen general, creo que vamos a hablar de la mayoría de los puntos aquí, así que no voy a pasar por todos ellos. Quería traer un destaco para la parte de transformación cultural.
Esta es una frente que, en mi visión, está avanzando aquí muy rápido también, y hay bastantes cosas sucediendo en paralelo. Entonces, tenemos cuatro grandes frentes que sucedieron en mayo y que van a continuar ahora. en abril, que es el IA Conecta, entonces tuvimos la segunda turma dirigida a las personas que tienen licencias Cloud. Hay la estación IA, que ya es un foro un poco más abierto.
que sucedió en la última semana, y tuvimos más de 600 participantes, una adhesión muy alta. Tuvimos un rocatón de datos, y vamos a tener un rocatón de datos en el próximo mes, créditos como un todo. Y estamos teniendo la capacitación de liderazgos, principios y gestores, con el enfoque en resolver problemas, pero que también estamos aprovechando para traer todas las temáticas de A en este grupo, entonces un trabajo muy fuerte del equipo de...
de la gente y de las personas que están involucradas en esta frontera como un todo.
Bueno, todo el mes ahora voy a comenzar a traer en la monthly review la visión de métricas de tokens y costos relacionados a IA. Y aquí vamos a dividir en dos fronteras. Una que son los costos de tokens de consumo de las APIs de los modelos que utilizamos hoy.
que es diferente del consumo de tokens que tenemos, por ejemplo, de nuestras licencias de Cloud, de Minari o de Perplex, o cualquier otro tipo de herramienta. Generalmente este costo de tokens de la API está relacionado con los agentes que estamos creando, agentes de back-office, son procesos que consumen directamente.
tokens de los modelos para la automatización de algún proceso, y no para el uso personal como herramienta de fuerza de trabajo. El costo más alto hoy es el costo de Gemini, de la aplicación de Gemini. Este costo no viene antes de la creación de IA Factory.
como un costo ya relativamente elevado. Aquí estamos investigando para entender el detalle de dónde viene este costo, pero nuestra hipótesis es que la gran mayoría de este costo viene de los modelos que implementamos antes, algunos modelos de... de BP, por ejemplo, que ya estaba utilizando, seguros también, que ya roda algún tiempo y usa Gemini, y también una frente que a gente llama de resumidas y transferidas.
que es del equipo de comunicación, que hace el resumen de todos los atendimientos. También tiene una ficha de transferencia de atendimientos con competencia. Desde que creamos la fábrica, este costo también se está subiendo. con un gano de escala de la fábrica con uso. En abril, nos cerramos en torno a 15.000 dólares de costo. Ahora, en mayo, nos prevemos cerrar en la faixa de 24.000.
El mayor aumento entre abril y mayo fue el de BadRock y específicamente el uso de Cloud Sonnet. Aquí estamos investigando de dónde viene este costo, que fue un aumento muy substancial aquí, salió de \$1.000, \$1.300, para \$1.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000, \$2.000.
7.800 dólares. Aquí hay algunos testes que hicimos dentro de Factors. Nosotros provocamos a Factors de usar modelos más avanzados, testar algunas cosas. pero no son el causador de este aumento. Los test fueron relativamente cortos. Puede haber tenido algún efecto, pero fue pequeño. Hoy identificamos a un agente que se llama Agent Flex. Probablemente es un agente...
del equipo de comunicación, que es uno de mis equipos también, y estamos entendiendo aquí cómo podemos ser más eficientes desde este punto de vista de gestión de costo. del consumo de las APIs. Hasta entonces, todavía no trabajamos con una limitación muy fuerte de estos costos.
¿Qué quiero decir con una limitación fuerte? Tenemos algunos alertas. y cuando superamos un threshold, pero todavía no bloqueamos, porque todavía estamos en la fase de experimentación, de prueba, así que no queremos crear ningún bloqueo en este momento. Pero ahora estamos empezando a pensar...
que, a excepción de la fábrica, tal vez vamos a limitar un poco el consumo para crear algún tipo de fricción y que las personas piensen que ese modelo es el mejor para esa determinada solución. Así que estamos mirando aquí, estamos muy cerca en relación a estos costos de tokens de las APIs. En relación a la cantidad de tokens que estamos consumiendo,
mensualmente. Entonces, vemos un crecimiento de consumo de tokens desde enero, distribuido por las N plataformas que consumimos, los modelos de... de LLM, atingimos el consumo que podemos inferir con mucha certeza, que son estos consumos de tokens de las APIs. 16 billones de tokens ahora en mayo versus 10 billones de tokens en septiembre.
en abril, un crecimiento de 57% en el consumo de tokens. Y tenemos una estimación en relación al consumo de tokens de Cloud y de GitHub Copilot. en más de 2 billones de tokens. Así que estamos dando alrededor de 18 billones y medio de tokens que estamos consumiendo mensualmente. ¿Qué es lo que no podemos traer aquí para esta...
para esta análisis. Entonces, no podemos traer para esta análisis el consumo de tokens de Gemini, el chat de Gemini que usamos aquí dentro de Acreditas. Este es el único que no podemos traer aquí, ni estimar. y ni de un punto de vista de costo, ya hemos conversado con Google aquí, porque está dentro de nuestro pacote de Workspace, así que no se diferencia de lo que usamos en Media Drive y así.
Tiago, son un tema, si torna de vuelta, son un minuto, ¿eh? Claro. Más, como vamos a ver, como vamos a hallar esta slide todos los meses, He dicho que los conceptos básicos son costo, dólares y tokens, que son las dos cosas que la gente quiere medir. Luego tenemos dos tipos de conceptos.
las apis y las licencias, tal vez deberíamos oír el costo total de apis y más licencias, porque el costo total de mayo no fuera los 24.000, tenemos que sumar el costo de las licencias. Sí, porque está en el siguiente slide. Ah, ok, ok. Está en el siguiente slide. Pero yo puedo traer un consolidado total. La gestión siempre es la misma, gente. Gestión, gestión. No se puede gerenciar cosas de esa forma.
¿Cuánto gastó en un mes? Tiene que tener un número, y tiene que ser un número solo. ¿Cuánto gastó en un mes pasado? Primero slide, evolución histórica. do despesa desta porra, então 21 mais 3 mais 200, olha, estou fazendo aqui 3 cálculos, 26 mil, e na página anterior eram 23, que também tinha que fazer 4 cálculos, porque senão aparecia só lá no recuadro.
total 50.000 dólares, es eso, más o menos, entonces una curva que muestre los 50.000 dólares hoy, cuánto era hace un mes, dos meses, tres meses, cuatro meses, con toda la profundidad histórica que usted tenga, claro, es súper relevante esto, no se puede, yo no consigo gerenciar la empresa así.
Tiago, ¿no consigues gerenciar la empresa? Ah, sí, no consigues, imposible, no puede ser. ¿Cuánto gasto? 12 más 2 más 7, 400. Después tengo otros que no están aquí, que están en otro lugar y tengo después. Cara, no existe eso. Es muy simple, cara. 50 mil dólares.
Acabó. Sí, deberíamos oyer. Custo total, que una parte es consumo de APIs, otra parte es gasto de las licencias. Luego, oyer el total de uso de tokens, que una parte es de consumo de APIs y otra parte de las licencias. Ya adiciono en el material para compartir ahora una visión consolidada aquí con los dos, pero da 49.037 aquí en el mismo marco.
En la página siguiente, si pasa ahí de nuevo, entonces, para fechar ahí. Esto es el costo de licencias. Así que básicamente es GitHub Copilot, Anthropic y Perplexity. Yo no traje el Gemini aquí, porque el Gemini, como comenté, está dentro del paquete del...
de Google Workspace y ellos no pueden separar el consumo de uno o de otro. Por ejemplo, los tokens consumidos en Clot es lo que estaba en la otra página, que es 1.900.000 o algo así. y \$900 de tokens que vienen del GitHub Copilot y del Cloud. Los dos. El mayor costo es el de Cloud, que estamos expandiendo. Atingimos 715 licencias.
pero ya tenemos aquí una visión de que en junio tendremos una caída de 58, que son los movimientos, y también comenzaremos a gestionar a quienes no están utilizando, a remover algunas licencias, etc. Perfecto. Maravilla.
Bueno, voy muy rápido aquí. Entonces, solo recordando, estamos en AutoEdit, texto, FirstLoan, TripleEdit, entonces estamos en un corte de nids dentro de AutoEdit. Ese recorte es más o menos de 10% de elegibilidad dentro del deslize de AutoEdit. Tenemos planes de expandir, pero por el momento estamos en ese recorte. La diferencia es que ahora, antes nos daríamos aprobados hasta que el cliente diera sí a nuestra propuesta.
Y ahora vamos desde los aprobados hasta cerrar la pasta. Entonces, expandimos horizontalmente el caso. Entonces, vamos a nuestras evoluciones. Nuestra primera evolución es esta, vamos hasta la pasta. ¿Puede mantenerme ahí? Puede, por favor. No, no, puede mantenerlo. Ah, puede mantenerlo. Nuestra primera evolución es ir hasta la pasta, entonces podemos enviar biometría, podemos saber cuándo falta documento y pedirle al cliente, podemos recibir documento, ver si la foto está mínimamente buena,
Conseguimos poner el documento en el lugar correcto, conseguimos poner los datos complementarios en el lugar correcto. Y parte de esta solución ya la combinamos con BackOffice, que en el futuro vamos a emigrar para ellos. Pero el punto es que estamos conseguiendo cerrar la pasta solos, uno o otro engasgo aún, en un caso más complejo, pero ya hemos avanzado. Otra cosa, segunda cosa que hicimos según el Bullet, fue que mejoramos un poco nuestra metodología de calidad.
Y ahora nuestra metodología de calidad también verifica si pasamos los precios ciertos, si está obedeciendo las reglas del empréstimo, sí o no. esta segunda evolución, y la tercera evolución que hicimos en este periodo, en realidad son varias evoluciones en relación a la conversión. Después les mostraré en el gráfico, pero nuestra conversión está andando de lado.
No hemos podido evolucionar de esos 20% de conversión, pero durante este mes hemos hecho varias intentaciones para llegar allí. Entonces, algunas de estas intentaciones. Hemos implementado el follow-up. que es cuando el cliente deja de conversar con nosotros y nosotros retomamos la conversación. O si el cliente dice que quiere conversar más tarde, agendamos un nuevo comienzo de conversación para, no sé, en dos días, a las diez de la mañana.
Y es muy bueno, hacemos esto con mensajes personalizados, como si fuera un vendedor, dejando al cliente curioso o recordando. Así que está muy bien el diseño de esta solución. Esta fue una de las intentadivas. Aún estamos mensurando para ver si resultó bien, porque solo hay una semana en que implementamos esto. La segunda cosa que hicimos es entender el audio de los clientes, porque podemos enviar un audio a WhatsApp y podemos entender y responder con un texto.
Hicimos algunas mejoras más técnicas, porque teníamos problemas de descasamiento de buffer y otros problemas, y fuimos arreglando algunos problemas. El 1 de junio, que es la segunda fecha que viene, vamos a aumentar para el 50% del grupo legível. para tener más N, para no flotar tanta conversión y para intentar aprender un poco más rápido. Estas son nuestras evoluciones. Nuestro foco actual es...
Como estamos andando de lado en la conversación, y puede ser que hemos mejorado un poco, pero aún creemos que estamos un poco atrás, estamos yendo a una arquitectura V7. La expectativa... La expectativa de Timera es de hoy, pero creo que durante la semana que viene tendremos esta arquitectura V7 funcionando. Esta es nuestra principal apuesta para la conversión, cambiar para esta arquitectura nueva que es Single Agent.
llena de habilidades y de herramientas. El segundo foco es expandir de 10% a 60% nuestra legibilidad. Entonces, primero vamos a esta arquitectura nueva y luego ya estamos listos para expandir para los tres comprobantes. Y tercero, estamos haciendo una mejora en el método de trabajo de automatizar nuestra evaluación de calidad y traer un debugger automático de los problemas. Este es un poco de lo que está sucediendo en Sales.
Puedes pasar, Ti. Y entonces, creo que no quiero prolongarme mucho en este slide, sé que los números son pequeños, pero solo recordando a todos, la primera línea es la productividad, que es cuántos clientes atendemos, la segunda línea es la conversión de la IA, más la consultora, y la tercera línea, que es la que importa, es la conversión de la IA pura.
Estas dos flechas, A y B, son sólo para mostrar que, convencidos a contacto, estamos andando de lado, pero puede ser que este gráfico mejore por las mejorías nuevas que hemos hecho, pero que aún no hemos conseguido... para maturar los números y en el B, muestra que a lo largo del mes hemos evolucionado bastante en la pasta completa automática. Estamos muy próximos ya al nivel del consultor con el agente solo.
El resumen de todo es que, infelizmente, en la conversión, el contacto convencido está yendo de lado. La gran apuesta para eso es la arquitectura V7, que inclusive converge bastante con... con que el mercado está haciendo para mejorar la calidad de la respuesta AI.
Eso es todo, gracias Aurelio. Algo que creo interesante para tener aquí, si pudiéramos tener una comparación. Hablaste de la arquitectura V7. ¿Cuál es la conversación de la V1, V2, V3? ¿Cuánto está evolucionando en relación a lo anterior? Porque no está claro para mí aquí en qué momento hemos mudado de una versión a otra y cuál fue el impacto de una mudanza que hicimos en IA. O sea, tendremos que hacer mejoras durante mucho tiempo, todo el tiempo.
Pero... ¿Cuál es el impacto de esta mejoría? ¿Fue de 1%? ¿2%? Creo que es bueno traer esta comparación. Ese número es más gerencial, pero por ejemplo la V7 va a entrar en AB, y vamos a tener bastante claro si la V6 está mejor o la V7 está mejor. Pero bueno, buena sugestión, solo que su voz está un poco... Disculpa Sash, puedes hablar. Acaba, acaba, acaba. No, no, le dije a Aurelio que su voz está un poco lejos, no sé si tiene algún micrófono o algo.
¿Estamos comparando igual con igual? ¿Los consultores son consultores que también están en Whatsapp únicamente y no hacen ligación?
con todas las funciones disponibles. Entiendo, pero ¿cuál es la presencia de la ligación aquí en el constructor? Siempre es un número un poco complicado, pero en las análisis que hice en el pasado, 50% de ellos son correctos. Eso es bastante. Yo haría análisis ahí, turma, entre... Habría que hacer un análisis que tenía que ser hecho por la organización de vendas, más que tenga un impacto en lo que la gente hace aquí en IA. ¿Por qué?
Porque puede ser que el problema sea que hacer la conversión de cliente vía WhatsApp y exclusivamente con texto. A gente no ten feito un crack de code. Y entonces, por tanto, tenemos un problema un poco previo al problema de IA versus consultor. Entonces tengo IA versus consultor y consultor WhatsApp exclusivo versus con teléfono.
Si el constructor está haciendo la ligación de teléfono y tiene una pieza de toolkit diferente, que yo entendí que el constructor tiene, pero eso es atacar otro problema diferente. Ese es otro problema. ¿Cuáles son las cosas que el consultor está sintiendo más relevancia para esa ligación y que están creando un uplift? Creo que sí que tenemos que investigar un poco más.
Renato, creo que sería importante que ustedes también estén por encima de esto. Una de las diferencias de las conversaciones que encontramos es que en la comparación es eso, tiene aquella cosa, él até bota negociaciones, ¿cómo es que se escribió la DECA? Negociaciones humanas, ¿no?
Donde el consultor dice, ah no, cierra ahí, cierra ahora, por favor, ¿entendió? En una ligación, hace diferencia en el impacto de la conversión, por ejemplo, ¿entendió? Entonces, lo hicimos, pero no tenemos el número exacto aquí. Vamos a ver si de repente podemos separar, porque realmente no hay ningún consultor en vendas en Autoapt que solo haga texto.
No tenemos eso, ¿entiendes? Está todo bien, pero tienes inteligencia, Renato, que siempre siento que podemos hacer 100 veces más, ¿vale? No tienes que tratar de un computador que es una cosa u otra, eso sería muy fácil. Y no es eso que a nosotros nos gusta, lo que estoy intentando entender es cuándo entra la ligación, por qué entra la ligación, cuál es el insight que nos retiramos de esa ligación, qué es lo que está sucediendo en esa ligación, en cuál fase del proceso que está sucediendo la ligación.
los clientes que no tienen ninguna presencia de ligación, cuál es la conversión entre ellos y los que tienen alguna presencia de ligación. ¿Sabes? Creo que hay mucha inteligencia, que yo entendí que se puede romper de muchas formas, pero necesitamos llegar al insight.
No es solo, oh, ok, voy a pujar una cuella y a ver cuál es el resultado. Tengo un insert que estoy buscando que creo que todavía no tenemos. Creo que la aprobación es genial. Creo que vamos a trabajar juntos si hacemos un test o si analíticamente podemos descubrir este papel de la conexión, este efecto de la conexión.
Bueno, vamos a empezar por el recapitulado. Creo que la misión ya está clara para todo el mundo y donde estábamos allí en la última montaña. Estábamos con un 23% de la faixa, con un transbordo aproximado de 25%. Había una conversión acima de la operación, pero no en todas las pequeñas faixas de la gran faixa 1 a 30.
5 a 14, por ejemplo, estaba abajo de la conversión, de la operación, y nos estabamos definiendo aún sin usar el modelo 5.2. ¿Qué hemos evolucionado aquí? En términos de volumen transbordo, hemos escalado al 60% del volumen. 100% de 1 a 4, 50% de 1 a 30%, reducimos el transbordo de 25% a 12% y esto sucedió esta semana específicamente con la implementación de la esquila de negociación.
de flexibilización y postregación, además de mejoras de base de conocimiento y prompt que ocurren a través de nuestros Evolve, de nuestros Judges. Aquí fue una reducción de transbordo bien legal que conseguimos. Voy a anticipar un poco el siguiente paso, pero en nuestro transbordo final del agente, que debe suceder en unas dos semanas,
que nos prevé cerrar con 5 a 7% de transgordo. La parte de la conversión la mostraré mejor en el siguiente slide, pero atingimos la conversión tanto en el inicio de la conversación como en el final de la sáfraga. Comenzamos aquí a avanzar para 31 a 60, una vez que estamos batiendo conversión de 1 a 30, entendemos que este agente tiene capacidad para...
negociar una faixa un poco más avanzada, pero dentro de 31 a 60, hablamos un poco ayer, tenemos una política un poco diferente, la política de descuento, base de conocimiento. Así que estamos alineando todo esto y todavía solo testando, solo en ambiente de staging, nada en producción. También comenzamos con el agente de CX, ya creamos el prompt, ya creamos la base de conocimiento, ya estamos testando exhaustivamente aquí a través de M&I.
Y han dado buenos resultados, todavía no han subido para el staging ni para la producción, porque todavía no hemos subido para la nueva arquitectura. que voy a hablar un poco más adelante, pero básicamente vamos a salir del Langflow para el Langreq. En términos de modelo, hasta Thiago estaba comentando sobre el Cloud y tal, nunca llegamos a usar el Cloud aquí.
Optamos por el 5.2 debido a los testes que hicimos en el pasado. Testamos el 5.5, que es el mejor modelo del GPT, pero mostró una latencia mucho mayor, es decir, una demora mayor para responder. además del costo más elevado, así que desligamos el 5,5% y continuamos con el 5,2%. Foco actual, ahí sí, voy a hablar un poco ahora de la migración de la arquitectura, básicamente estamos saliendo de una arquitectura
que iniciamos todo nuestro proceso de creación de agentes en LangFlow, y vamos a LangRef. No sé si necesito entrar en el técnico aquí, pero básicamente LangFlow es la herramienta que nos ayudó, y nos ayuda aún, obviamente, a crear los agentes, a crear el ambiente donde los agentes están.
Pero esta creación, por ser no-code, es decir, que el código es hecho por él mismo y eso trae una ineficiencia en la hora de escribir ese código. Entonces, yendo a Landgraf, que Shikali condujo aquí, junto con la ayuda de Aurelio, la idea es que esta arquitectura sea más eficiente, con menos códigos, que no serían necesarios.
Y también va a viabilizar la lectura de archivos, que es nuestro primer motivo de transbordo hoy. Por eso comenté hace poco que nuestro transbordo hoy está en 12%, debe caer a la casa de un 7%. o hasta el 5% y también va a viabilizar un nuevo agente de CX. No es que no pudiéramos hacer un agente de CX en el flow, pero decidimos, optamos por esperar esta mudanza de arquitectura.
para crear al agente de CX ya en la nueva arquitectura, no hay retrabajo después de cambiarlo, ¿sí? El cartel de crédito. El cartel de crédito es el segundo mayor motivo de transbordo. Estamos en contacto con los proveedores de cartón de crédito. Ellos no tenían una API estructurada junto a ellos. Estamos ya en una fase de prueba. Ya conseguimos estructurar mejor. Creo que la semana que viene tendremos
¿Quién es el proveedor de esto? Se llama CAPTA. Esto es lleno de K con A. Puedes pasar el nombre correcto después.
Está bien. Está bien. Entonces, además del cartel de crédito, avanzar a 31 a 60, finalizar esta estructuración de políticas, como comenté recientemente. La idea es que vamos a producir el 10% de la facha en la semana del imperio, todos juntos en la sala, así como el roll-out del agente de CX.
iniciar 10% de este agente en la Semana del Impeco. Además... Disculpe, volviendo al menú de pagamento. Además del cartón, ¿qué tenemos ahora mismo? Hoy en día tenemos prácticamente todo lo que el humano puede hacer en esta faixa, y lo podemos hacer también. Empezamos con Pix y Boleto, que era lo más relevante.
El tercero más relevante es el cartel, pero nosotros... Entendido. Entonces tenemos ya PIX y boleto, que nosotros conseguimos pasar para el... para el cliente. Entonces el cliente dice, ok, quiero pagar. ¿Qué quiere, boleto o PIX? ¿Entonces le pasa un copiacola de PIX o qué pasa?
Él siempre comienza por el PIX, porque el PIX tiene una conversión mayor, porque paga en el día. ¿Copiar y colar o qué es eso? Él pasa el código del PIX para copiar y colar, y ya pasa separado para facilitar el copiar y colar también. Claro, claro. Y boletos también, la misma cosa. Claro. Hay más dos otras cosas que estamos enfocando aquí, es la parte de agendamiento. Entonces, la idea es crear una estructura que permita contactar al cliente después, cuando él diga, no, no puedo pagar ahora.
¿Quieres un boleto? No puedo. ¿Quieres cartón? No puedo. También no puedo postregar, solo puedo el 10 de diciembre porque solo recibo el 10 de diciembre. Entonces voy a agendar aquí para llamarte el 10 de diciembre y te enviaré un mensaje el 10 de diciembre. Es algo que la operación no hace hoy.
Y la alteración de la fecha de vencimiento. La idea es viabilizar la alteración de la fecha de vencimiento a través de nosotros. ¿Para qué? Este mismo ejemplo que les di para las casas de atrás recorrientes. es decir, el encuentro del salario del cliente versus el vencimiento de su boleto. Por ejemplo, hoy es el día 1 y él sólo recibe el día 10 y su boleto ya se venció.
La idea es avaliar que él realmente sólo paga el día 10, todos los días, todos los meses paga atrasado, pero paga el día 10. Entonces, la idea es que para estos casos específicos, alteremos la data de vencimiento. Y un último boleto que yo no puedo… André… ¿Sí? Ah, no, termina, termina. Rápidinho, Sergio, a gente conversó ontem sobre aquel agente de BI.
Ya senté con el equipo aquí para empezar a priorizar esto. Espero que en el próximo mes tengamos algo. que le está pasando 24-7 las noticias, ¿sabe el canal de las noticias 24-7? Es el tipo que está explicando lo que está sucediendo, cómo estamos performando, etc.
puja los datos de BI y explica lo que está sucediendo. Perfecto, hemos probado hasta una plataforma externa aquí, pero el punto es que necesitamos preparar mejor nuestros datos. Así que estamos actuando en eso aquí. Cuando escucho Plataforma Ensoña, así que no lo voy a intentar. Disculpa, perdona Ricardo. El tema no es pegar un fornicidor. Está bien, exactamente. La gente se inspira en el mercado y tal. Aquí estoy hablando para garantizar un archivo de texto TXT en base a la información que está disponible.
No voy a estar dando... No estoy dando acceso a todos mis datos, a mis conversaciones, a mis documentos, para un tercero. No, no, no. Está perfecto. Este es el camino, pero es la inspiración. Y ahí, solo para garantizar, estamos lanzando mensajes a los equipos, porque después vamos a conversar todos, pero necesito esa innovación.
descentralizada, que vos estés en cosas para garantir que hacemos esas minipoques, ¿no? Ricardo. Sí, no, justo un comentario en ese sentido, ¿no? Para todos Squads. Como desde el punto de vista de arquitectura estamos evoluiendo en la dirección de tener un agente grande que gerencia skills, más que tener varios agentes especialistas.
tenemos que comenzar a hallar o garantir que esos skills podemos reutilizar, que no estamos reinventando a roda las diferentes cosas para hacer skills que son los mismos o muy similares. Perfecto, ese fue un insight de la conversación de ayer también, con Antrópica, Antrópica dice la misma cosa.
Daniel, ¿conseguimos pasar un poco más rápido aquí en estos otros slides? Conseguimos, voy directo al punto aquí, entonces miren para el gráfico de abajo a la derecha, este que estamos tocando aquí en términos de transbordo. El primer lugar es envío de archivos, que comenté hace poco, que la V3 va a atacar. El segundo lugar es cartón. Matando estos dos puntos, vamos a un transbordo de 5%, que era nuestra misión inicial.
Y sinceramente es un benchmark muy bueno porque en el mercado no hemos visto un transbordador tan pequeño. Puedes pasar. Aquí, Sergio, son dos datos de safra, el primero de encima. cuando entramos en contacto con el cliente y él paga por cualquier modo de pagamiento. Entonces, la línea sigue el contacto que tuvo, sea con IA, sea IA Transbordo, sea bot, bot y operación.
Y así sigue creciendo, pero el cliente puede pagar de todas formas, en cualquier canal o servicio y tal. Y abajo no, abajo él pagó en el mismo canal que entró en contacto. Es solo una diferencia de análisis. Me gustó traer a Caio, que es el BP de automotor, inclusive con la ayuda de Swaybill.
Espera, explícale un poco mejor, que no lo entiendo. Me está gustando, pero necesito una explicación. El punto cero es la data de vencimiento de una parcela, imagino. No, no, no. Es el punto de contacto con el cliente. Entonces, yo entré, o él entró en contacto conmigo, o yo entré en contacto con él, y ahí cuántos pagaron ya, el cero allí es cuántos pagaron ya en el día cero del contacto.
Así que la línea verde oscura, mirando el gráfico de arriba, es la línea del IA, el IA más transbordo. y luego corre hacia el final y queda muy parecido con las otras líneas de allí. Disculpe, en realidad queda más alta que las líneas de la operación.
La coloración no fue muy buena, pero la roja es la operación y la verde oscura es el flujo de aire. Esto puede ser que él entró en contacto con nosotros el día cero. no pagó boleto y pagó por autocura, por ejemplo. Entonces aquí es cualquier modo de pagamiento. En la línea de abajo... Perdón.
Vamos a hacer más explicativos en el gráfico, eso primero. Segundo, yo haría dos gráficos diferentes, uno enfocado en la data de contacto y otro enfocado en la data de pagamento, cuando el pagamento estaba previsto. Entonces, empezar en la data de pagamento.
¿Qué sucede? Si contactas antes de la operación, obviamente subirá más rápido. Hay un poco de cosas extrañas que me gustaría hacer un doble clic. Pero lo que está pasando es que el insight es vermelho y negro, que son las dos líneas que están overlapadas abajo.
Esa es la operación antigua. ¿Cierto? No. Ah, eso, eso, perfecto. Sí, sí, sí. Es una operación antigua que tendía a parar el 49%, está hablando, y ahí después, el verde claro. y el verde oscuro, esto es la operación nueva NA y la operación nueva NA más el transbordo. Más el humano que queda después, exactamente. Más el humano que queda después, está bien.
Y lo que mejor performa ahora mismo ya más trasborda. Es lo mejor. Exactamente. Está claro. Tanto en el inicio con 39% tanto en el final con 59%. Y abajo un escenario parecido en términos de quién es mejor, 16 contra 31, pero eso es todo, perfecto. Vale, entendió mi negocio. Y después comenten lo gráfico, gente, que si no queda en el negocio de izquierda y no tiene nada que ver con el negocio que estamos hablando aquí a la derecha.
Está bien. Puedes pasar, T. Y aquí súper rápido... Tenemos que mudar para ver el software development. No entendí, fue con disculpas. Tienes que cerrar aquí para que podamos pasar por software development. 15 segundos para cerrar. Ya está. Acabó. Vamos.
Perfecto. Gente, yo voy a hacer dos minutos de María aquí, por lo menos, para que pasemos a la oficina y luego directo a software development. Perfecto. Bueno, entonces, estamos aquí con casos de uso de alto fin. La idea es hacer la automación de los procesos de riesgo, tanto de formalización como de crédito.
Nuestra evolución fue trabajar en tools que puedan ser conexiones en nuestro MCP para los agentes. Entonces, creamos tools de documentos, de conexiones con CRIVO, con los datos de vistoría, datos de la tienda, en fin, debitos vehiculares. y todavía estamos en un modelo de una arquitectura multiagente, no un single agent con skills, cada uno con su especialidad. Entonces, actualmente estamos con seis agentes en Shadow Mode.
son orientados a la documentoscopía, a análisis de vistoría, por ejemplo, interpretación del perfil del cliente, etc. Todos ellos ruedan en paralelo y después mandan un decisor, él toma la decisión a partir de los insights de los anteriores. Exacto, Dekre, tuvimos esta discusión, principalmente por la especialidad que se tiene aquí, pero lo que está faltando para que nuestro flujo esté totalmente en producción son los débitos vehiculares y el agente decisivo.
Así que básicamente, creo que el principal punto de atención es que decidimos hacer una componetización de agentes. Cada agente es muy específico. Con eso, todos rodamos en paralelo para tomar una decisión con un final. Esto hace que después queramos cambiar la orden de cómo actúa en la esfera.
y yo podría tener toda la decisión en el inicio, por ejemplo, de acuerdo con las evoluciones del producto en el futuro. Creo que estos son los principales insights de los resultados hasta entonces. Chido, ¿puedes pasarme uno, por favor? Una pregunta, ¿qué están hablando en el anterior? ¿Qué están hablando?
No, solo una pregunta aquí. Arquitectura integrada, n8n más landflow más servidor msgp en autof... Caraca. Osandona acaba de falar que emigraron de LandFlow para... para... disculpa... LandGas. para Langrath, porque aquí no estamos yendo directamente para Langrath, estamos en Langflow. Generalmente primero hacemos todo el desarrollo en Langflow y después vamos a Langrath cuando está un poco más consolidado.
Porque hoy, si hiciéramos eso, no se necesitaría, ¿sabes? Se generaría un atraso de desarrollo crítico. ¡Gracias! De nada. Entonces, básicamente, de los resultados principales, nuestras acuracias medias de cada agente, por el momento, todos con datos de backlash, estamos esperando reflexionar.
en el ambiente analítico de Shadowmode, están cerca del 90%. ¿Dónde es que nos acostumbramos a pecar abajo del 90%? Aquí estamos siendo más conservadores en los agentes versus el analista. Entonces, los casos en los que estamos transbordando, el analista no habría transbordado. Este es el principal punto, que creo que es positivo, porque ahora sería iterar y garantizar que va a conseguir trabajar
Bueno, creo que otra mensaje legal es que hemos aprendido mucho con Ocear, entendiendo cómo funciona, y la evolución principal que queremos trabajar en el momento es la construcción de dataset, ¿no? Entonces, básicamente, tenemos los prompts siendo muy especializados con buena base de conocimiento, pero ahora vamos a un paso de evolución, que es montar una estructura de dataset que consiga...
colocar archivos fraudados, en fin, y toda una base de conocimiento práctica que existe en Acreditas, conectado también con las memorias, y ahí los agentes van quedando más inteligentes para conseguir tomar una decisión con más contexto y robustez. Nuestra idea es montar estos datasets con bases de datos o archivos tanto de AutoEcury como de Home y de Autofim, en lo que es componente común, lo que ya podríamos conseguir
cuadronizar, por ejemplo, los principales riesgos de alavancas que se tienen para tomar la decisión final. Sí, estábamos alineados.
No necesitamos entrar en eso, pero es más o menos el modelo general, creo que todo el mundo puede consultar después qué palacios hicimos, nosotros y quién está en la producción. Yo aprovecharía los últimos cinco minutos para ver el software de Velomem porque relevante lo que va a acontecer en los próximos días.
¿Quieres hablar, Sony? Vamos, vamos. Buenos días, chicos. Vamos a pasar directamente a las evoluciones desde el último Monthly Review. Tenemos una nueva versión del plugin de Harness. Dentro de este plugin tenemos 14 comandos consolidados en solo 4 para dejarlo lo más genérico posible y escalable. Aquí tenemos un AI context donde va a...
crear archivos de contexto para todos los repositorios de Acreditas. Y ahí esta barra spike, barra plan, barra test, son comandos específicos para el ciclo, enfocando en macro etapas del ciclo de desenvolvimiento. Lo importante es resaltar que creamos una automación en la que cada vez que el Dev abre un terminal, consultará nuestro repositorio para ver si hay una nueva versión de este hardware.
Durante este último mes, el starter kit ya fue adoptado fuera de C2C, ya lo testamos en la escuadra donde yo también actúo, que es Autofim B2C y AutoEquity. También creamos un comando barra PRD para PMs, que es la padronización de las descripciones de tasks en Jira, Épico, Iniciativa, Spark, Store, etc.
Y también creamos aquí un Sensei, un CP, que es un sensor de calidad de código. Ahora, ¿cuáles son los próximos pasos? Voy a enfocar en este segundo ítem primero, que es... el MCP Gated en CloudFare que está en construcción, que es un Apoc junto con InfoSec, que es justamente un habilitador para distribución segura de MCPs. Entonces, hay varios BIOS que necesitan de integración de nuevos MCPs y eso va...
va a habilitar, ¿bien? También tenemos la incorporación del Kotlin de Aurelio y Pipeline Design en el hardware. Básicamente, existe un padrón de código que Aurelio creó y necesitamos incorporarlo al propio hardware, ya escribir el código. y adaptar con este nuevo padrón de escritura y también el diseño, que es una frente que estaba siendo hecha por Manuel y por Carol Design.
Vamos a incorporar aquí también para hacer el handoff de Figma para el cloud, ¿sí? Aprovechando este tema de Figma en el cloud, ya estamos testando en la escuadra de B2C y C2C el desarrollo, donde... Dave sólo hace el comando, mira directamente a Figma y escribe el código. Está funcionando bien, pero hay algunas cosas que le da una alucinada, a veces se cambia el código.
en fin, mas estamos en ajustes, ¿tá? También tenemos la creación de un agente portal, aquí la visión CrossFit acredita, entonces va a consolidar pipelines, fios, métricas en un portal interno compartilable. Y por final vamos a testar una nueva herramienta que es el CodeRabbit para Rebuild PR con Yada. Hoy utilizamos el CorePilot y este fornecedor es...
especializado en hacer reviews de PR y tal, y ahí cuando se habla de... No, yo quería decirte, aprovechar la última minuto aquí para destacar el plan de expansión, que creo que es lo más importante ahora para el próximo... Nosotros tenemos el roadmap del roll-out de Harness y tuvimos All Hands de Project Tech, donde comunicamos la nueva manera de desarrollar software para todo el equipo de Project Tech.
Eso fue el día 17 de agosto. Tenemos una agenda con embajadores, que es hoy en la tarde. Estos embajadores son los staffs y ELs de cada escuadrón, donde vamos a explicar en detalle cómo funciona, sacar dudas, hacer... una instalación en vivo o realizar algunas pruebas para que entiendan. Justamente para no moderar mucho el equipo de software de desarrollo cuando expandamos. Esta expansión y este Harness van a estar disponibles para ingeniería en el día 1.
Google segunda fera, y ahí vamos acompañando esta adopción, pero la meta es tener 100% de adopción efectiva en el primer día de julio. ¿De acuerdo?
Eso remarcar que esto es una mudanza bien relevante en la forma de trabajar de un time de 140-150 desenvolvedores en todos los squads. Es un objetivo ambicioso, pero acreditamos que estamos preparados para poderlo hacer en las próximas cuatro semanas.
¿Cuáles son los detractores contra los aportadores? Hasta el momento recibí pocos feedbacks de todos mis equipos, solo un equipo que se preocupó un poco y pensó si este era el camino correcto. básicamente de todas las personas allí, una o dos sólo, la gran mayoría allí, algunos bien empolgados para testar, experimentar. Entonces, no veo aquí un volumen muy alto de literadores en este momento. Tengo hasta una conversación al final del día aquí.
con todas las lideranzas para colectar feedback y entender si ellos pegaron algún feedback muy negativo, cuáles están siendo los puntos de preocupación. Me parece un volumen pequeño. Gracias, Aurelio.
con el equipo de Pipo. Tal vez mucha gente no venga a reclamar directamente con nosotros, no venga a cuestionarnos directamente, pero cuestionen Pipo. Pipo es una fuente de datos para que podamos igualizar esto y entender cómo está. Está bien, chequen ahí por favor, que a veces se atorna mejor, que no se quejan, no es ni detractor, ni supporter, y eso es un drag. Alguien que no es un supporter para este tipo de mudanzas.
Pero bueno, felicidades por el esfuerzo y suerte en este proceso. Sergio, solo un comentario rápido. Aurelio y Sonny me corrijan también. Hicimos una lista de las 50 cosas que tenemos sobre la adopción de IA en general. Y hay conexión con este tema. Si no me equivoco, creo que 10 o 15 solo tenían una utilización bajo de 20% de IA.
Entonces, en el fondo, la mayoría de alguna forma ya lo estaban utilizando. Entonces puede ser una próxima de este indicador, de quién es el dragger, el detractor y demás. Vamos a conversar con People aquí para ver si rodamos alguna campaña o cuál es la mejor estrategia para acompañarnos y traemos en la próxima montaña también esta… Antes de rodar una campaña, yo creo que el mensaje para People es estar cerca de los desarrolladores para tratar de escuchar, de traer feedback de ellos.
Sí, voy a conversar con Bia aquí, con Jean, para ver qué hacemos de acción. Bueno, perfecto. Bien, chicos, solo faltó la parte del MCP del Redshift, pero yo pongo en el resumen ejecutivo un parágrafo sobre eso. Ricardo, una pregunta, aquí del mismo modo que en el lado del negocio estamos hablando de los lupes, como la evolución natural, el contexto...
Contextual, Harnessing, Loops. ¿Tengo equivalente a los Loops aquí en Ingeniería?
En los AI Looks vos estás referiéndose, sales, precursors... Exactamente, al final sería... Yo coloco a gente... Imagínate que te entregas un legado que tienes que reforzar, un código legado que tienes que reforzar. Sabes lo que tienes que hacer, pero está feo, sucio y demás.
O sea, pones a una agencia que arruma. Sólo que no arrumas y lo dejas todo perfecto. Y ahí arrumas, pones en producción, observas, creas un lupo para hacer mejoras, ¿no? Ese tipo de cosas. No, no debe de existir. No, aún no estamos en eso. Aún no estamos en eso, pero va a ser un buen punto para evolucionar por delante. Yo creo que lo primero que estamos comenzando a testar de mayor grado de automatización es lo que vamos a hablar de...
que lo ha hecho ahora en KTLEO, que es All-On-Tail de Vagues, como podemos automatizar directamente en lugar de ficar siempre a lo longo de la cola. Perfecto. Aureliano, habla ahí.
de manera adecuada y ha funcionado muy bien. He hecho algunos test aquí, que creo que tal vez sea un primer paso para ponerlo en loop y garantizar que nuestras aplicaciones siempre estén padronizadas automáticamente. Tengo buenos resultados aquí ya. Bueno, que bueno, en breve tendremos una nueva plataforma con el objetivo de tener un tercio del código que tenemos hoy, Aurelio, hay que matar código ahí, hay un montón de código que está ahí muerto.
Es un zombi de código que nadie usa, que esto está ahí, en fin.
Comenzando con el número de aplicaciones, ¿no? Bravo. Paso. Abrazo. Ciao. Ciao. Ciao. Abrazo. Ciao. Ciao. Ciao.

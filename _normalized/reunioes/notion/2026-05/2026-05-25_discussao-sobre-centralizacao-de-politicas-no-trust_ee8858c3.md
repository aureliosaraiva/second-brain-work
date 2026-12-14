---
title: Discussão sobre Centralização de Políticas no Trust ‣
date: 2026-05-25
datetime_madrid: "2026-05-25 19:26"
datetime_brt: "2026-05-25 14:26"
source: notion-meeting-notes
notion_page_id: 36bed3be185b8057a5c8d71eee8858c3
notion_url: "https://app.notion.com/p/36bed3be185b8057a5c8d71eee8858c3"
series: Avulsa
type: Discovery técnico
language: PT
topics: [Arquitetura, Nova esteira, Observabilidade]
people: []
has_summary: true
has_transcript: true
transcript_words: 4183
raw: _raw/reunioes/2026-05-25_discussao-sobre-centralizacao-de-politicas-no-trust/notion-ee8858c3.md
raw_id: reu-2026-05-25-discussao-sobre-centralizacao-de-politic
---

# Discussão sobre Centralização de Políticas no Trust ‣

## Resumo

### Proposta de Centralização
- Nova sugestão para encapsular coleta e verificação política dentro do Trust
- Simplifica para quem integra o componente, abstraindo detalhes de Season, Crate Experience ou Crivo
- Padronização: mudanças em parâmetros acontecem em um único lugar
### Desvantagens e Riscos
- Preocupação com instabilidade de plataforma que não está sob controle direto da equipe
- Risco de participar de War Rooms para problemas que não são necessariamente da equipe
- Trust passaria a ter mais pontos sem controle direto, similar a Serasa e Decision
### Uniformização de Políticas entre Produtos
- Discussão sobre se políticas de biometria e documentoscopia são iguais para todos os produtos
- Existem variações entre produtos: HOME aceita comprovante de 90 dias, AUTO de 30 dias
- ACERTA aceita documento físico, TOFIN não acepta comprovantes de internet local, mas TOEFC acepta
- Benefício de unificação: facilita mudanças como adição de segundo provedor de biometria
### Arquitetura de Política Proposta
- Política centralizada única com ramificações de acordo com regras específicas
- Discriminação por produto ou BU dentro da política
- Facilita atualizações específicas para uma BU sem reconfigurar chamadas
- Modelo já implementado para autoequity com Serasa
- Política única de documento não estruturado que valida renda, residência, certidão de nascimento, matrícula
- Separação por tipo de documento é possível dentro da mesma política
### Detalhes Técnicos de Implementação
- Trust fornece de forma padronizada qual é o produto para as políticas
- Endpoint novo para iniciar processo de validação
- Trust deve persistir apenas a decisão executada, a política em si, e status (aprovado, rejeitado, grey zone)
- Resultado disponibilizado via evento e API GET
### Sistema de Eventos
- Decision já emite evento quando decisão é executada
- Necessidade de manter transparência e não expor detalhes de plataforma (DES vs Credit Experience)
- Problema atual: evento de biometria aprovada do Trust não reflete execução política
- Proposta: criar evento de resultado de política, separado do evento de captura
- Dois status: um da captura em si, outro da análise de política
- Dois eventos para evitar regressão com consumidores existentes como Benefits
- Sugestão: qualquer edição de identidade manda evento, similar a Person ou Application
### Parametrização e Flexibilidade
- Uso de Product Type como parâmetro para bifurcação de regras de negócio, não centro de custo
- Exemplo: centro de custo pode ser o mesmo mas produtos diferentes (esteira legado AUTO vs AUTO modernização)
- Trust fará de-para entre produto recebido e parâmetros enviados
- Flexibilidade para orquestração: executar política após fase XPTO ou apenas se cliente não foi rejeitado
### Observabilidade
- Preocupação enfatizada sobre ter visibilidade caso algo dê errado, já que Trust passa a ser responsável
### Action Items
- [ ] Enrique e Fernando ajudarão a mapear próximos passos
- [ ] Criar política coordenada com equipe de Motors
- [ ] Disponibilizar endpoints para acionar e consultar resultado
- [ ] Mapear detalhes técnicos para equipes que já estão construindo spike de residência
- [ ] Fernando e equipe de Motors criarem o driver
- [ ] Avançar com regras de negócio
- [ ] Garantir observabilidade na implementação
- [ ] Prazo: um mês para conclusão

## Transcrição

y llamando a la política. Y la sugestión nueva es hacer esto dentro de Trust. Entonces encapsulamos tanto la coleta como... esta verificación política. En mi lectura veo pros y contras en las dos abordajes. Acionar a través de Trust me parece que simplifica bastante...
es quien está integrando el componente, porque no necesito conocerlo, probablemente lo voy a conocer, pero no necesito necesariamente conocer The Season, Crate Experience, sea lo que está rodando por debajo, Crivo. Simplemente hablo con Trust y obtengo mi resultado. Así que creo que esto es una padronización y simplificación de quien consume. Y creo que ahí entra también el punto...
Lo que Aurelio trajo es que tenemos la compadronización también, que si cambiamos un parámetro de algo, lo cambiamos en un solo lugar, no lo subvertimos. Por otro lado, creo que también hay desventajas. Veo un poco la dolor que Enric trajo, en caso de alguna instabilidad de plataforma,
nos quedamos en medio de un camino de algo que no tenemos tanta gerencia. Yo veo un poco de esa dora, yo veo a nosotros en un BOP, en un War Room, un problema que no necesariamente es nuestro. Pero veo otro punto que no sé si es maduro o no, así que quería validar con ustedes. ¿Hoy las políticas que verifican biometría, documentoscopía, son iguales en todos los productos?
¿o tenemos una variación de política para cada producto? Porque eso podría ser un factor que sería más interesante abrir o llamar, si no está padronizado. o si puede haber mucha diferencia entre los dos. Aquí es duda, porque si es muy diferente, pasa a ser una desventaja tenerlo centralizado en Trust.
Ahí, Bru, até por eso que yo troce a ti también, yo tenía colocado un vídeo antes que él te troce para dar esa fuerza, porque una vez que la política quien es dono es el componente, tendría una regla que todas las V.E.Os que fuesen a utilizar el componente usufruirían de la misma regla, independiente del producto.
Si HOME quisiera usarlo para colectar la residencia o la renda, nuestro componente aquí tendría una misma regla del cribo para todo el mundo. Así que, como usted comentó, el score tal y tal es aprobado, reprobado y rezo. O una segmentación de eso para producir dentro de la misma política. Da para hacer, pero creo que afecta un poco más a Gaza y a Fernando.
Pero esta duda, ¿hoy es una regla para cada producto o no? No, no para todo. Pero, por ejemplo, vamos a poner la residencia que estamos hablando más, ahí es muy específico. Por ejemplo, si el cliente quiere pegar un documento físico, que va a ser el caso de ACERTA, que va a validar para nosotros, tiene el ROME de 90 días, nosotros aquí de alto son 30.
Entonces, no sé si es posible parametrizarlo, creo que sí, pero es más de política, de validez del documento. Algunas, por ejemplo, la TOFIN no acepta pruebas de Internet local, pero la TOEFC acepta. Entonces, hay algunas novedades, pero la regla en sí, por ejemplo, la CERTA nos va a dar tres parámetros sobre el documento.
Eso va a ser igual para todo el mundo. va a ser la misma toma de decisión, la biometría también, cambia poca cosa. Cuando es home, yo considero la data, los 90 días del comprobante, cuando es auto, trato de otra forma, y ahí a gente consigue parametrizar la llamada también.
Esa unificación de la política para todos los productos, para todos los segmentos, yo creo que hace bastante sentido, y ella es un poco independiente de quién se llama, en realidad. En realidad sería bueno porque, por ejemplo, hoy estábamos con la parte de biometría, estábamos colocando segundo proveedor y tuvimos dificultad porque, si fue B, nos arrumamos en beneficios, pero en alto E, alto F, no podíamos cambiar porque la política no estaba lista.
Entonces, realmente es un problema no estar unificado cuando hay estos poréns. ¿En relación a colocar parte de la política dentro de la llamada de Tres? No veo problemas, porque entonces realmente se siente trágico como un centro de verdad, porque es una de las cosas que realmente no me gusta.
Fue un poco confuso, porque si se analiza la teoría, Trash debería tener las decisiones en relación y hacer sus propios decisiones. en sí sobre las cosas, por ejemplo, tanto en relación a los llamados CERASO como en relación a los llamados otros fornecedores. En relación a POPs, que no son directamente nuestros o conectados a nosotros,
Hemos tenido bastantes golpes en relación a eso. Por ejemplo, Decision en sí ya fue un golpe nuestro. Entonces prácticamente tenemos cosas que ya no están relacionadas con nosotros. Y abren Box para nosotros. Serasa por sí sola también es un gran centro de Box nuestro. Sería más un punto que no tenemos tanto control, pero no sé si sería realmente un gran...
Es un gran problema, pero entiendo los trade-offs. Pero no soy tan contra la idea de poner dentro del tranche solo el peixe. Solo no me gusta la idea de poner un controler también, porque por ejemplo otro endpoint, ¿es necesario? ¿Sería llamado en otro momento o podríamos llamarlo luego después del término de algún...
de nuestro proceso de captura.
por el documento, la cintura del contrato, ¿sabe? Entonces, hace sentido. Pero, Aurelio, hay una duda. Para nosotros no sería mejor que después de la colecta ya fuese ejecutada la política para ver el resultado de esto? Porque una vez que esto está sucediendo en background, a la hora que el producto necesite ese resultado, no tiene que esperar más por la ejecución.
¿O hay algún escenario que no atendería? Hay, pero necesitamos tener capacidad de orquestación.
costo diferente. Entonces, yo solo puedo querer ejecutar esta política después de pasar una fase XPTO. Entonces, yo tengo en ese momento que yo podría solo no llamarla si el cliente fuese rechazado. Hoy, si voy a analizar, básicamente vamos a ejecutar enseguida. Pero yo no puedo construir la esfera amarrada, fixa, la ejecución. Mira, hace biometría, ya ejecuta. Entonces, yo saco esa flexibilidad del negocio de orquestar y tener esa capacidad. Que es una de las grandes reclamaciones que hemos tenido a lo largo de mucho tiempo.
Esa capacidad de flexibilización que está todo amarrado. Yo solo quiero hacer un comentario, creo que están entrando en los detalles más técnicos aquí, pero quería traer aquí hoy la política en sí. Dejamos una política centralizadora, ya hemos hablado un poco de esto en el presencial, una política que genera sus intermedios de toma de decisión. ¿Qué significa esto?
Básicamente tiene una política principal que la ramifica de acuerdo con algunas regras específicas. Por ejemplo, como fue dado un ejemplo de home, de auto-apps, por ejemplo. dependiendo de si tengo una regla específica dentro de la BU que necesito paralelizar y tomar una decisión específica para esa análisis, entonces vamos a dejar eso dentro de la política. Entonces, ser una política única, centralizada...
y que a través de la llamada podamos discriminar, ya sea por el producto, en fin. Estamos siguiendo mucho esta línea. ¿Por qué? Primero porque hacemos una llamada, configuramos una llamada única, digo llamada como política, una única política. Y segundo, que yo consigo trabajar mucho más fácil si yo quisiera hacer una actualización específica dentro de una certa BIO. Entonces, entró, por ejemplo, una normativa que yo necesito validar para HomeEquity, alguna información específica.
La llamada ya está construida, la toma de decisión se va a validar de acuerdo con esa política. Así que es mucho más fácil, tanto por el lado de la orquestación, como por el lado de la toma de decisión también, aquí de la regla de negocio para ser construida.
Y acabó eso paralizando. Incluso eso es lo que hicimos en la política de autoequitismo al final del año pasado para Serasa. La llamada de política fue, pero reconstruimos toda esa veía de toma de decisión para esta B.U. Estamos siguiendo siempre esa línea, una política centralizada con las tomas de decisión específicas para la B.U.
Lo que yo hago, yo paralelizo las tomadas de decisión de una principal.
¿Qué es cosa de género? Y él acionó en la política. Acionó en la política. Cuando un hojao de biometría o de motoscopía ya sé cuál es el producto, yo siempre fornezco de forma patronizadora cuál es el producto para las políticas y ahí adentro hacemos la segmentación del proceso.
O sea, al final, el transporte es solo un proceso de ejecución, ¿sabes? ¿Por qué? En general... de una cierta forma transparente el camino para quien está ejecutando.
El próximo me incomoda un poquito, pero está bien. ¿Y el punto con respecto al resultado de la política? El endpoint regresará de forma síncrona, hay políticas que son síncronas, va a ser asíncrono, Trust debería escuchar el resultado de la política y salvar esa información del lado de Trust.
¿Tenemos que ofrecer un endpoint de get para estos resultados, para todo el mundo?
Entonces, en el final, Edgepoint solo da un comienzo en el proceso. El resultado, yo entiendo que debería persistir en Trusted también, pero no el resultado completo. Yo creo que Trusted debería salvar solo la decisión que fue ejecutada, la política en sí, ¿sabe?
de dónde está la decisión y, al máximo, un campo con el estatus de aprobado, rejectado o rezonado de la vida. Pero yo entiendo que ese tipo de guete ya existe, porque, teóricamente, cuando se trata de biometría, debería existir. Por el B.O.I.D. ¿no lo tenemos?
No, hay el guete de la biometría, no hay nada de política en ella. No, no, no hay nada, pero teóricamente yo ya tengo los editors, ¿sabes? Ah, incluiría en esos de la biometría, pero aún así, si solo salvamos el Decision ID de ahí... No vamos a ofrecer información de ejecución a los consumidores. Los consumidores tendrán que tomar decisiones.
¿Su producto quiere consumir alguna información adicional?
Esa es la base de la decisión. Ustedes, al lado de ustedes, han ejecutado la política, salvaron cuál fue el eje de la decisión, y salvaron el estatus principal.
Sólo para ver si tengo el flujo correcto aquí, entonces tenemos la colección, el validate en sí, que sería este nuevo endpoint que tendríamos, inicia el proceso de política. ¿Cierto? El resultado lo propagamos probablemente en un evento interno, pero también lo disponibilizamos en un evento de Trust. Ah, no sé.
Decision, Trust Decision o algo de ese tipo, y disponibiliza en la API para obtener via GET también más detalles. Porque como es así... El evento se ejecuta, ya existe hoy. ¿Ya tiene? Para los dos modelos. Cuando una decisión es ejecutada, ya emite el evento a la propia plataforma de decision.
Independientemente de si el producto o el trancho que está llamando ya tiene un efecto cásico. Sé que hay un DecisionMade, ¿será que las Bios conectarían en ese DecisionMade directo del 10? Porque ahí ellos pasan a tener que saber... Donde trigomos aquí, ¿verdad? Eso es lo que estaba pensando, si no debería haber una traducción.
Porque para quien está llamando, entiendo que estamos abstrayendo plataformas. Si estás usando Query Experience o estás usando DES, es diferente, ¿cierto? Pero si yo disponibilizo el resultado en un evento que viene de DES... o de Credit Experience, perdí ese efecto de transparencia, ese efecto caixa preta que tengo. Sí, todavía hay ese detalle.
Pero yo creo que en este caso, por ejemplo, el...
Cuando ejecutamos la política, la política debería tener varias pruebas. Entonces, dentro de la biometría, tendré cuál es la prueba, cuál es el día de la decisión y cuál es el resultado. Entonces, teóricamente, el producto no necesita escuchar la decisión, puede escuchar el evento de biometría.
Cuando llegue un evento de biometría aprobado de un producto X aquí, sé dónde debería consultar el resultado final. Este evento es el AP de Trust que emite, este de biometría. Sí. Ah, entonces es eso. Espera, hay un punto. Hoy ya tenemos el evento de biometría aprobada con los estatus de tránsito, pero esta biometría aprobada de tránsito no vale nada.
porque no hay ejecución política hoy, el aprobado que colocamos fue la recomendación que Cerasa hizo también. Y entonces atrevimos eso a los scores que el equipo de fraude... En el pasado nos pasó, pero el equipo de fraude puede, en cualquier momento, alterar el score en la política y Trust no va a saber. Inclusive, hoy podemos estar hablando de que hay...
Biometría aprobada, sólo que para la política es Grey Zone. Entonces, este es un gran problema, una dolor que nos sentimos desde el inicio de la biometría. Sí, tendríamos que tener otro evento de biometría, ¿no sería posible? Este es el retorno del ofrecedor, ¿no es verdad? Sí, tendríamos que tener un evento de resultados de política, alguna otra cosa, actualización en la biometría, algún detalle así que podamos...
¿Repasa ahora sí el resultado de la política y el Decision AID, por ejemplo? Porque cuando terminamos la captura de biometría y abrimos el fornecedor, terminamos la biometría. Entonces, no aceptamos ningún tipo de modificación adentro de él. Entonces primero tendríamos que abrir para esta parte de actualizaciones. Segundo, podría haber otro evento, sí, o podríamos cambiar primero, pero no lo recomiendo.
para representar que la decisión fue tomada sobre esa biometría. Y también que la biometría en sí tiene algunos estatus que no son exactamente de Greyzone. aprobado y reprobado. También tenemos a X-Pirate y a Rejected by Atemps, que son detalles de captura. Entonces, es ver si tenemos otro estatus.
tener el estatus de decisión mismo, ya que si vamos a colocar dentro de la propia geometría esta parte. Y es eso. Podríamos adicionar otro evento, pero tendríamos que modificar un poco el flujo que ya existe.
y para afuera, o sea, procesos internos dentro del propio centro de tranche hace sentido permitir algunos procesos descritos, ¿por qué? porque es auditado, es una regla de negocio y no es una edición arbitraria.
Fue bien en ese punto que yo estaba con duda aquí, pero Akira ya tocó un gran parte, Aurelio ya trajo parte de la respuesta de la duda. Quiero entender exactamente cómo quedaría este estado final, si vamos a entregar todo lo que entregamos hoy y buscar la política.
adicionar, en lo que ya entregamos hoy, enviar el evento después de la política, donde ya entregamos el evento con ese resultado, tanto de la biometría como de la política. ¿O si enviaríamos este segundo evento, un evento pos-biometría y luego otro evento pos-resultado de la política? ¿Y si...?
que es otro punto que, por lo que veo, no necesita ser definido todavía, es el estado de la biometría, si realmente vamos a alterarla o si vamos a... simplemente no fecharla antes del resultado de la política.
Yo creo que tendría dos estatus, el de la captura en sí, para decir que finalizamos la captura y todo salió bien con la análisis de nuestro proveedor. y posteriormente tendríamos otros datos de análisis que serían de la propia política. Dos análisis, como si tuvieramos dos resultados mismos, separaríamos. Sería muy bueno para evitar la regresión porque ya tenemos muchos datos anteriores y si mezcláramos tendríamos que refactorar muchas cosas.
Es mejor añadir un campo con el resultado de la política. Yo creo que es muy bueno. Ahora, sobre el evento. ¿Nos mandamos el evento después de tener este nuevo dato? ¿Porque entonces enviamos un evento solo o enviaríamos dos eventos? Necesitamos continuar con lo que existe hoy, porque Benefits, por ejemplo, ya está consumiendo estos eventos.
Los dos eventos harían más sentido, porque evitamos la regresión y no aumentamos el segundo evento. Evita la repaturación, el coste, para que podamos implementarlo mejor. Bueno, voy a dar una sugestión, pero voy a tomar un minuto aquí, ¿vale?
Cualquier edición de identidad manda evento, actualice el campo y manda evento Así como hacemos hoy con Person, Person o Application O sea, mi evento es una copia de la identidad Debe consumir persa un lobo de queixo, gente, el volumetrio de ellos es mucho mayor que el de vosotros Entonces, al final, gente, el proceso de vosotros podría ser simplificado con un único efecto, ¿ok? Pero, gente, queda en casa de vosotros, vosotros exactamente, de todos los escenarios
Mi único miedo es con respecto a la esfera de beneficios que tenemos hoy, que hubo un evento de biometría para hacer la parte de... de Biostep, ¿no? Algunas veces hicimos un multigreyzone, no un greyzone, un expirant y se calmaron un poco, pero no sé cómo está actualmente. Pero pensando en eso, no veo ningún problema.
Creo que la biometría y la documentoscopia tienen esa complejidad de cambiar lo que ya está funcionando, que hay gente consumiendo, pero, por ejemplo, para los comprobantes podemos ya... seguir esta línea que realmente simplifica mucho.
cuando en realidad solo queremos hacer que dos servicios se comuniquen de forma círcula. Es decir, solo quiero avisar a otro servicio. Y dado nuestra volumetría, no debería ser un problema. Tal vez, si más tarde tuviéramos un volumen mayor, todavía tendríamos estrategias, por ejemplo, para lidiar. Por ejemplo, puedo crear tópicos Kafka segmentados por el producto. Puedo, por los parámetros que están dentro del árbol, ¿sabes? Entonces puedo crear, no un tópico, ¿sabes?
Pero es... Me he olvidado el nombre del...
Particiones. Particiones. Puedes crear particiones específicas de acuerdo con el tipo de computador y otros parámetros. Entonces, hay una estrategia para resolver esto. Hasta que lleguemos a una necesidad, necesitamos separar el evento porque la volumetría está muy alta y comprometida.
que es la misma cosa que yo hablo también de las aplicaciones ¿Hace sentido fragmentar las aplicaciones? No, no hace sentido Nuestra biometría hoy no necesita hasta que lleguemos a esa edad tenemos que fragmentarla como el tránsito Podría crear una específica biometría, específica para redes, específica para documentos copiados pero aún así
Yo no necesitaría llegar a ese nivel en el estado actual.
Bueno, solo para cerrar, seguimos con la creación específica para rendir residencia de una política, tendremos que disponibilizar estos endpoints para accionar y consultar el resultado, ¿cierto? Tenemos un trabajo coordinado con Motores pensando en esta política, en esta estrategia que comentamos, una política única.
parametrizable para cada tipo de análisis que queramos hacer. Ahí, Fernando, una duvida, ¿tá? En aquella idea que hablamos en Persson, como aquí en Trust estamos hablando de documentos no estructurados, Podría tener una política de documento no estructurado, que valida la renda, la residencia, la incertidumbre de nacimiento, la matrícula.
En fin, hay otros documentos en HOME también que podrían pasar por este flux. Podría tener una política en la que puedo anexar mi componente de documento no estructurado en ella y hacemos la división por producto tranquilo de ahí. HOME es tal regla, como la que Bruna trajo, 90 días de validez.
alto es 60, podemos construir así, para ser una política unificada con todo. Conseguimos, podemos separar por usuario. De acuerdo con usuario, el centro de recursos también da, si no me engano. Pero también lo conseguimos. Creo que el único desafío aquí es el nivel de separación que hacemos, porque creo que el usuario va a ser siempre el mismo, porque va a ser usuario de Trust.
Sería por centro de costo, pero usted puede tener una análisis en el centro de costo de alto para la renda de un modo y en el centro de costo de home. De otro modo, y vas a recibir, no sé, renda en esa misma política, pero puedes recibir una matrícula en esa misma política. ¿O es mejor separar la política que cuida de renda de la política que cuida de matrícula?
Yo separaría también, por documento. No sé, hasta donde podamos dividirnos allí, pero sería uno para cada casa allí mismo. Tengo un sentimiento mixto aquí, porque centralizar para nosotros es más sencillo, el punto de vista de implementación para nosotros es el mejor de los módulos, pero no sé si la gestión no se convierte en algo muy complejo dentro del crivo, con una ramificación muy grande.
Nosotros, teniendo la ciencia que podría tener una regla diferente para cada BU, podríamos crear separadamente en vez de... Esto en una política, pero adentro cada casa tiene su propia regla, eso da tranquilo. Entonces, si se quiere tener este escenario de reglas diferentes para cada B.U. o por tipos de documentos, da para hacerlo en una sola política.
Sólo que ahí adentro la gente va direccionando.
Mi duda es sólo en relación al centro de costo y algún otro parámetro. Esto sería enviado por quien está llamando, ¿no? Vamos a disponibilizar, vamos a poner esto en la API, y ahí, por ejemplo, alto quien va a pasar para API el centro de costo, ¿cierto?
Debería ser.
Pero eso no está explicado en ningún lugar, ¿vamos a mapear esto en Trust? No, es que voy a especificar, yo tengo el producto, ¿no?
¿No recibimos el producto? ¿Se ha auto-configurado? Pero no necesariamente es ese el mismo centro de costo, el parámetro enviado. Creo que podemos traducirlo. Vamos a hacer un depárate de nuestro lado aquí entonces. Sí, creo que es importante hacer un depárate. Sí. Y otro punto es que...
Yo no sé cómo quedó en el caso de Autostereo, hay algún caso aparte, porque así, teóricamente no deberíamos hacer bifurcación de reglas de negocios, ahí es más para Fernando, por el centro de costo. Entonces, el centro de custom no necesariamente debería ser el parámetro para bifurcar las reglas del negocio. Yo debería explícitamente, primero en nuestro modelo que estamos diseñando ahora, debería explicitamente enviar un parámetro en la ejecución política que es ProductType.
¿Por qué? Porque usamos el ProductType para especificar lo que yo quiero hacer, bifurcación adentro. A veces, dentro del mismo centro de cuesta, hay productos que son diferentes. Por ejemplo, es un caso que está ocurriendo ahora. Tengo la cinta actual de alto, y la cinta nueva de modernización. Teóricamente, el centro de cuesta es el mismo, porque es el mismo de alto.
Sólo que yo tengo una regla diferente porque tengo una estera diferente que debería tener esta flexibilidad. Sólo que uno lo estoy llamando de Product Type Autorefin porque es el legado como fue creado y el otro lo estoy llamando de Product Type Autoext, o dentro de consignado.
Podría tener productos diferentes dentro de consignado, pero es parte del beneficio también. es como dice el nombre, es solo para gerenciar el coste. Esto de aquí de nuestro lado es bien flexible, si se queda más, en realidad, si fuera más correcto. separado por Product Type, en vez de usuario o centro de costa, también da tranquilo aquí de nuestro lado.
lo que ustedes estén haciendo ahí, ¿ok? Porque esa discusión es para gerenciar la discusión, no necesariamente. Es que hoy nos acabamos haciendo esto hasta que funcione, porque estamos en un proceso que viene hasta limitado dentro de una estructura. Sí, hoy lo único que tenemos, porque recuerdo que tenemos una política unificada, es la de que lo hacen y que lo miramos por el usuario, así como las otras no son así.
Creo que SPC es una de las primeras, de hecho, ahora, estas cruces.
Y nosotros aquí en Trust no tendríamos que lidar con algunos detalles internos, solo consultaríamos la política por Product Type o Product Name, ya que hay otros lugares que usan Product Name también. ¿Quieres saber nuestra política? ¿Cual es la más simple? Gracias. Integración.
Bueno, terminado. Solo voy a pedir ayuda después a Enrique y a Fernando también para los próximos pasos, para ya intentar adelantar esta creación. para liberar el componente y ya tener disponible la consulta para el resultado, y esta parte técnica de accionar el endpoint para la consulta, después si me ayudas a mapear para los niños que ya están construidos, que ya están haciendo el spike de la residencia, y ya vamos a puxar el refinamiento.
Vamos a intentar entrar con este detalle también, ya nace de este modo, y solo solicitamos a Fernando Jimotor y a su equipo esta creación del driver. Ya vamos adelantando las reglas también, para dejarlo todo en su lugar. Para dar tiempo, ¿no? Hay un mes, solo hay un mes para terminar, ¿sabes qué es lo que pasa? Y entonces, creo que te pido con cariño aquí, gente. Mucho cariño. Observabilidad.
a este punto, porque si no, es aquella, si da mal, tenemos que conseguir dar visibilidad de eso con facilidad y pasamos a ser responsables.
La verdad es que es solo una abordaje diferente para resolver el problema.
No, porque esto es bueno, porque en fin, hoy en alta solo da para llamar la política de contrato a consulta de todo, esto es malo. Por eso dije que el modo correcto es este, termino, puedo ejecutar, puedo conseguir el resultado y ya puedo hacer algo antes, pero yo ya lo entendí.
¡Gracias a todos por su ayuda! ¡Buena semana y nos vemos en los próximos pasos!

---
title: Discussão sobre Fluxo de IK Externo e Integração BSP Contrax ‣
date: 2026-05-28
datetime_madrid: "2026-05-28 19:07"
datetime_brt: "2026-05-28 14:07"
source: notion-meeting-notes
notion_page_id: 36eed3be185b803c971efaf05f537ac6
notion_url: "https://app.notion.com/p/36eed3be185b803c971efaf05f537ac6"
series: Avulsa
type: Discovery técnico
language: PT
topics: [Nova esteira, Contratos, Backoffice, Orquestração]
people: []
has_summary: true
has_transcript: true
transcript_words: 3615
raw: _raw/reunioes/2026-05-28_discussao-sobre-fluxo-de-ik-externo-e-integracao-bsp-contrax/notion-5f537ac6.md
raw_id: reu-2026-05-28-discussao-sobre-fluxo-de-ik-externo-e-in
---

# Discussão sobre Fluxo de IK Externo e Integração BSP Contrax ‣

## Resumo

### Itens de Ação
- [ ] Desenhar o fluxo completo do processo de IK externo na nova arquitetura
- [ ] Definir como será feita a notificação para BSP Contrax quando o boleto for recebido
- [ ] Criar um step pendente no fluxo para aguardar o documento de IK externo
- [ ] Definir se as informações de IK serão persistidas na LAPE antes da geração do contrato
- [ ] Avaliar a criação de um endpoint específico ou evento para sinalização de recebimento do boleto
- [ ] Verificar se o campo de IK está sendo salvo no Core ou apenas em documentos
- [ ] Desenhar como será feito o represamento em Contrax até receber o boleto
### Fluxo Atual de IK Externo no Sistema Legado
- Analista de formalização identifica IK externo através da política e marca no MDO
- Informações incluem: tipo de IK (interno/externo), responsável pela quitação, e valor
- Após geração e assinatura do contrato, aparece botão para solicitar pagamento
- Durante este período, equipe comercial solicita o boleto para quitação ao cliente
- Cliente envia boleto que é anexado no sistema
- Analistas usam planilhas para enviar boleto externo para BSP fazer a quitação
- Todo o processo atual é manual, com comunicação por Slack e WhatsApp
### Problema do Timing do Boleto
- Boleto expira em 2 dias, enquanto contrato expira em 5 dias
- Se solicitar boleto antes da assinatura, corre risco de vencer antes do desembolso
- Estratégia legada: solicitar boleto após assinatura para garantir proximidade com desembolso
- Necessário equilibrar entre ter informações antecipadamente e evitar boletos vencidos
### Persistência de Dados e Integração
- Campo de IK existe no MDO mas não está sendo persistido na LAPE atualmente
- Discussão sobre salvar informações de IK na LAPE antes da geração do contrato
- Necessário enviar informações estruturadas para BSP (valor da dívida, tipo interno/externo, documento)
- Documento precisa ser salvo em documentos para obter [document.id](http://document.id) na LAPE
- Após assinatura, fluxo precisa interromper desembolso até receber o boleto
### Diferenças entre Nova e Antiga Arquitetura
- Orquestrador ficará na nova arquitetura (LAPE), não na antiga
- Antiga arquitetura não pode se beneficiar do orquestrador, o que deixa de fora trabalho atual
- Para perfil ouro não é necessário aguardar IK, mantém fluxo automático
- Para perfis que não passam pela política, será necessário novo fluxo com BSP Contrax
- MDO pode ser reaproveitado para leads que não são perfil ouro
### Soluções Propostas e Discussões Técnicas
- Centralizar informações para conferir e pagar a operação
- Enviar parâmetro de IK para filtrar quais leads têm IK e permitir automação dos que não têm
- Usar estrutura de steps na LAPE para registrar etapas, mesmo que não orquestradas
- Criar step pendente de documento após assinatura e antes de disbursement
- BSP Contrax deve reagir às atualizações de step na LAPE
- Considerar processo de pagamento de IK como uma tarefa delegável
- Necessário definir onde serão exibidos todos os boletos para pagamento
### Desafios de Implementação
- Contrax atualmente envia automaticamente para fila de desembolso após assinatura
- Não existe endpoint para liberar pagamento de forma programática
- Primeira implementação na Pisteira teve que travar liberação manualmente via Postman
- Botão de solicitar pagamento não fica disponível quando automatizado
- Para antiga arquitetura, cliente não usa autoserviço, tudo é via WhatsApp com consultor
- Mudar fluxo para pedir boleto via site demoraria mais e exigiria alinhamento comercial

## Transcrição

en contrax, ya vamos a solicitar el desembolso. Y si hay un I.Q. externo, tendremos que entender que hay un I.Q., pero el boleto, en vez de enviarlo a contrax, va a ser un analista de informalización que va a estar recibiendo por un envío manual, ¿entendió? Yo acho que es sólo para...
Sólo sobre eso. Me influencia un poco. Hoy, una vez que se llama Contrax, yo hago la emisión del contrato aquí adentro y solicito las asignaturas. para los clientes, para los participantes allí. Una vez que asina, él ya entra para la fila de desembolso, a no ser que tenga alguna marcación de que tenga I.Q.
El IK interno para Topap ya lo tenemos, pero el IK externo no existe, por eso es manual en la esfera actual. Entonces se entendería que hay un I.Q. externo, pero no lo pasamos al banco, sino entre los analistas. en caso de que el equipo de cartones no salve esta información en la lápida. Si lo salva, seguirá el mismo fluxo de la nueva arquitectura. No sé, solo para alinear quienes son los caminos que se pueden seguir.
Yo creo que es menos esfuerzo si necesitan salvar esa información en el app, creo que no hay mucha discusión sobre eso, pero si necesitamos formar una regla para seguir, para nosotros aquí no hay ningún impacto también. Hola, André. Só para entender, en la estera antigua, actual, legada,
El IKI está marcado por la análisis de formalización de álbumes, ¿no es así Miguel? Sí, hay un botón allí. Bueno, y este campo, nosotros no persistimos en la LAPE. Yo entiendo que hoy no. Bien, entonces, si nosotros llamamos a BSP Contrax, todo el lead de primera generación...
¿Va a caer en un flujo manual para verificar el IQ?
En el externo, sí, sería. Allá en la fila manual de TBSP. ¿Pero todo el lead de primera originación iba a caer en esta fila manual? Porque si no mudamos el IK va a presumirse que no tiene IK.
Si mandamos el parámetro que tiene que ir por este botón, la única cosa que no tendríamos disponible para el equipo de BSP directamente es el boleto. Sólo que de ahí, internamente, ya sabrían dónde buscar esa información para poder quitar y anexar el código de barras, que de ahí es en aquella planilla que ellos usan hoy.
porque sabemos si hay o no y el valor. Pero quien manda el boleto para la quitación es el cliente, entonces tenemos que esperar a que se envíe. ¿El boleto es enviado antes o después del contacto? Antes de generar el contrato. En realidad... Antes de generar el contrato ya sabemos cuál es el banco y cuál es el valor de la dirección. En realidad...
Hoy hay una estrategia legada por los analistas que, después de generar el contrato, es solicitado el boleto para quitación porque está cerca del desembolso, no hay riesgo de ganar el boleto. cuando llega a la banquilla, pero es una estrategia legada hoy, solo para eso, pero podemos ser antes, ya tenemos antes las informaciones, pero sucede después.
de débitos, y allí ponemos el valor y otras informaciones, el documento con boleto del cliente, si es el caso, cuál es el creador, si es externo o interno, y allí podemos saber todos estos detalles. Eso, y ahí da para hacer eso, en el momento que solicitar una generación de contrato aquí en Contrax y for informado que tiene un I.Q. externo, debe ser también ser enviado allí el DOC AEDINALAP para gente consultar en Contrax y mandar para el banquillo.
para ser todo en conjunto, ¿sabes?
Es que hoy hay un problema, hoy hay una orquestación en el legado, yo mando el contrato al cliente y él lo asigna. Y ahí fica una otra persona en formalización aguardando para solicitar el pagamento. Por eso que pede el boleto después que el cliente asina, porque yo ya tengo un aprove para pagar, para quitar la dívida. Porque yo creo que el contrato expira en 5, pero el boleto en 2.
Puedo generar un contrato en la segunda, el cliente tiene hasta la sexta para asignar el contrato, pero si me manda el boleto en la segunda y solo asigna en la sexta, no puedo quitar el boleto, tengo que pedirlo de nuevo. Entonces, no sé, es muy complicado pensar cómo sería.
Sólo para visualizar que hoy aquí en el MDL hay este campo aquí. Este campo aquí. ¿Ven que lo está quitado? No. Y aquí marcamos el IK, el interno y el interno de IK. Y ahí colocamos el valor del IK. Esta información generalmente la tendríamos antes de generar el contrato.
¿No sería más fácil enviar esta información? Depende mucho del analista actualizar estas informaciones en el momento. Pero haría sentido persistir en la lab, en el flujo actual por el CORE. y cuando se llama BSP Contra, ya tenemos ese valor persistido en la lápida.
Porque con este tipo de información podemos llegar hasta a la política, ¿no? No sé si la historia antigua depende del cumplimiento de alguien o si él ya tomaría eso de... en alguna política, ¿sabe? Hoy es manual. Hoy él mira en la B3 el valor que devuelve, que es la consulta de la política que devuelve, y anexa en el MDO. Pero junto con estas informaciones de André, ellos también van a la ficha de DOCS y anexan el boleto para la quitación.
Sería todo eso entonces, ¿verdad? ¿Está salvando solo en el Core este archivo? ¿Lo sabes, André? ¿O va para documentos también? Yo creo que salvando cosas en el documento, no lo sé, tengo que confirmarlo. Es solo el flujo contrario que hace en algunos documentos. Si vas a los documentos, aplicas al Core, pero no al contrario.
Tendríamos que tener ese flujo, porque necesitamos el document.id en la lápiz, no sería el core, ¿verdad? Tras lo que comentaba Aurelio, siento falta de diseño, de flujo, para quedarme más claro. Antes de generar el contrato, tenemos todas estas informaciones. El cliente envió o el consultor pidió.
Entonces, creo que es un proceso, antes de llamar a BSP Contracts, sumarizar esto dentro de la API. ¿Quién va a tomar el gatillo posterior de este archivo? ¿Va a llegar por dónde? ¿En el MDO también? ¿O no? ¿Quién va a pagar de facto? ¿Quién va a actuar encima de este... ¿Es el banquillo? No, es el banquillo, allá en BSP. Voy a diseñar, vamos a hacerlo juntos, que Renato está diciendo una cosa y es verdad.
Para él entender si tiene o no, hoy por fuera él hace un jeito, cuando esté en BSP Contras a gente tiene que... ¿Es por eso que estamos discutiendo aquí? No, es que hoy es manual, ¿no? Hoy las personas se conversan. Pasen el archivo a través de Slack, ponganlo en la tarjeta, es muy manual, no es sencillo. Pero no debería cambiar, ¿no? Ese es mi punto.
Podría no cambiar, pero creo que estamos en un camino en el que puede hacer sentido cambiar y quedar igual a la antigua y a la nueva historia. Yo creo que operacionalizando de otro lado, para quien está en el banco, es extraño también. Tienes un flujo que es de un modo, y otro flujo que es de otro modo, y el producto es el mismo.
Para quien está en BSP no cambia tanto, ¿verdad? Sí, solo un detalle, creo que no necesitamos intentar y querer automatizar. Creo que en este momento necesitamos centralizar.
para conferir y pagar esta operación, ¿no? Mi provocación fue más para que pudiéramos tener un filtro de este delegado. Yo creo que enviar el documento antes sería muy complejo para ajustarse. Pero solo mandando el IK para referenciar, podríamos filtrar cuáles son los leads que tienen IK y cuáles no tienen IK. Para, no sé, automatizar el proceso de leads que no tienen IK, pueden ser automatizados.
ser pagos de forma automática, y los que hay aquí caerían en el flujo manual, como es ahora.
Independientemente de cualquier caso, todo va a caer en el manual, no hay automatizado aquí. El punto es que solo saber si es un IK no es suficiente, hay que enviar las informaciones para BSP de forma estructurada. con el valor de la deuda, con información interna o externa, ¿sabes? Y no solo un parámetro tipo, es I.Q. y después la persona corre atrás del consultor, ¿sabes? Para preguntar, ¿y ahí? ¿Cuál es el boleto que yo pago aquí?
Yo creo que en este proceso es lo que necesitamos organizar y priorizar.
Y el principal problema también no es solo salvar las informaciones. Hoy, contra, si funciona aquí, ¿cómo? Me expliqué, una vez que yo llamo, y ese cliente asina el contrato, él ya va a entrar en la fila de desembolso en BSP. Pero yo solo pido el boleto externo después de que ya haya asignado el contrato. Entonces, después de que haya asignado, tendría que esperar para solicitar el desembolso, mientras estoy colectando este boleto externo y salvando esta información en la lápida.
porque de ahí medio que yo ya tengo un approve del cliente, de lo que yo voy a quitar para él y ya puedo mandar para la fila del banquillo. Entonces yo creo que aquí también hay un trabajo de contractos. Pero no sé cómo lo haría para ser alegado, porque hoy ya hay una fila de liberación allí. Ellos siguen presionando un botón para solicitar el pago. Sólo si disponibilizáramos un endpoint para eso y en ese botón...
que hiciera eso también, ¿sabes? Una vez que entiendo que hay un cliente externo, y sé que solo puedo pedir ese cliente externo después de que lo asigne, Yo voy a tener que generar el contrato en Contrax, esperar a que el equipo de liberación agarre el boleto para la quitación y anexarlo a la MDO, una vez que se anexa, yo salvo este Dock ID en el lápiz para que Contrax entienda que recibió esto.
Ahí yo solicito el pagamento de la compra. Esa traba ya me ataca que tengo, que a gente usó eso en la pisteira en el comienzo. El primer pagamento, nos detuvimos la liberación. No sé cómo se detuvieron, recuerdo que Natha dijo que no se podía detuvir, porque eran... Después se detuvieron, no sé cómo se hizo, pero se hizo. Fue un negocio muy artesanal, solo para validar y quedó la encarga de ingeniería de rodar una película.
Ah, vi a Postman, la misma, la lembreí. Ah, entiendo. Vi a Postman, la misma.
Es que hoy el botón, si el cliente pasa por el flujo de IBSP Complex o solicita un pagamento, no queda disponible, ¿no es mejor? Eso es, porque hoy es automático, no tenemos esta orquestación preparada y ni eso en el banco, por lo que Natalia había comentado. Esto es para conseguir nada, es solo para el día siguiente, es un agendamiento.
Si solicitan, yo les pagaré.
No estoy viendo un camino que dé para fugir mucho de alguna cosa en esta línea. Si antecipamos el pedido del boleto. El boleto, antes de la asignatura, corremos el riesgo de que el boleto gane hasta llegar al desembolso y tenemos que pedir de nuevo. Entonces, es un problema.
Así que tiene que ser más o menos como es hoy. Imagino que es el escenario optimizado aquí para evitar el boleto vencido. Entonces, después de la asignatura, si el análisis de la formalización cumplió con que tenemos una deuda, Tenemos que interrumpir el proceso, no dejar el desembolso hasta que recibamos el boleto.
El punto es que no tenemos en la lápiz, de inmediato, en el momento de la creación de contratos, el boleto de este cliente. Él viene después. ¿Cómo pasamos esto a Contracts? ¿Actualizo Alap y hago un patch de Contracts o algo así? ¿Bato en un endpoint específico para analizarlo? ¿Emito un evento?
¿Cómo que a gente va a sinalizar que yo tengo este archivo ahora? O eso no, a gente no hace eso sistémicamente aquí por archivo.
Sí, no sé. Solo un minuto, estoy con la campaña aquí. Hoy estamos acionados por Endpoint, si no me equivoco, en la esfera antigua. Llamamos a Endpoint para la generación de contratos, y de ahí vamos actualizando los pasos, si está pendiente, si está concluido, y solo va actualizando para...
para el resto de los pasos. Solo si se creara un paso nuevo, no sé. Y encontrar que se entiende ese paso.
Sólo que pensando que el orquestador no está en la estera antigua, pero eso tendrá que estar en la nueva estera, en la Lapa. el orquestador tendrá que tener eso. Fue la primera cosa que hablamos, que el orquestador iba a solicitar el desarrollo, la asignatura, tenemos que dejar eso bien flexible, bien modular.
Pero entonces la antigua arquitectura no puede beneficiarse del orquestador, entonces va a dejar fuera el trabajo que hiciéramos ahora.
Y en ese camino que necesitas colectar el boleto, todavía no está en el banco, ¿verdad? Aún no. Una vez que colecto ese boleto, en ese momento en que el cliente ya lo ha asignado, y yo ya gire un contrato para él, ahí...
Este boleto es enviado al equipo de BSP que realiza la quitación del boleto, de este Q, y hace el desembolso del valor restante para el cliente.
Sí, creo que tenemos que diseñar este flujo en el BSP Contract, o en el API, para que cuando lo recibas, sea notificado para el BSP Contract de seguimiento. No veo de otra forma, no.
En realidad es la tela de emisión. Una vez que la tela de emisión está lista para generar un contrato, voy a solicitar la generación de contrato a través de Contrax. Él tendrá que esperar, si hay algún alerta en la lápide de que hay un IK externo, el envío de este Dockerd en la lápide.
Pero no sé si es Contrax que va a tener que oír, si se entiende. Déjame abrir el MDA aquí, va a estar más legal de verlo. Después lo dibujamos en Contrax, lo que Renato dijo, para que quede más claro, y lo compartimos. Déjame abrir el MDO aquí y va a ser mucho más fácil.
¡Esperen que mi VPN cae! La VPN de ustedes demora mucho para abrir también, la mía demora casi un minuto para abrir, es increíble. La mía demora mucho para subir y es muy rápida para caer.
Tengo que ver cómo vamos a hacer este encuentro. Porque si en el banco no hay esta función de esperar, vamos a hacer un gato.
Un saludo.
Vamos a tener que represar contra que sea de alguna forma. Sí, va a tener que ser eso. Pero resumiendo todo aquí, hoy cuando hay un IK externo, ellos se identifican por la política, ellos vienen aquí al campo del IK.
Si está quitado o no, informa que no, tipo de IK externo, responsable por la quitación va a ser agente, y el valor del IK. 10 mil de financiamiento que falta pagar. Una vez que salva estas informaciones aquí, el analista de formalización genera un contrato
de este cliente, este contrato es enviado al cliente para asignar, una vez que asigna, esta tela aquí cambia, una vez que el cliente asigna, esta tela aquí va a cambiar. y va a aparecer apenas un botón aquí abajo, yo creo que es solicitar el pago. Durante ese momento, hace un refluxo para el equipo comercial solicitar el boleto para la quitación.
de esa dívida. El cliente envía, anexa aquí. Una vez que el anexa, estamos listos para solicitar el pago. El equipo de informalización usa sus planillas para enviar este boleto externo para que el equipo de BSP pueda quitarlo.
Una duda, ¿no haría sentido, después de la asignatura del contrato por cliente, ya exibir una pantalla solicitando el boleto para la quitación de la equidad? pensando en la experiencia del componente de contractos. Él asignó. En la próxima etapa, cuando él tenga el IK, ya le pedimos que lo uploadara a este archivo. Y ya...
salvo en documentos y actualizando a lápiz o nuestro propio componente? El problema es que para antistera antiga, esto aquí es todo fuera del autoservicio. Es como un consultor en Whatsapp. Para esta nueva creo que debe ser así. Para la antigua no va a funcionar. Pero la antigua tiene un componente de...
La parte de ella que hace la asignatura, ¿verdad? Sí, pero todo es de alto, no usan nada de los métodos. Entendido. Pero aún así, podrían usar el micrófono de frente para solicitar el boleto en su experiencia, ¿verdad? Adicionaría ese componente, es que el componente no existe, ¿verdad? No existe todavía. Teóricamente existe, pero podrían añadirlo a la experiencia y juntarlo.
Y cambiaría mucho el flujo, porque hoy el cliente está directo en Whatsapp con el consultor. Tenemos que tener un alineamiento con el equipo comercial para enviar un enlace al cliente, abrir el sitio y enviar el boleto. Así demorará mucho más. ¿Pero no lo inscribes en la pantalla ya? No, lo inscribo en Whatsapp. O BSMS. Hoy es BSMS, si no me equivoco. Hoy está BSMS.
El ya no abre la, después que el ya cae con el computador, el esquece el site, ya es este.
Creo que tenemos que reposar esto del encuentro, que es lo que Ronaldo y vosotros hablaron, tenemos que guardar algo, no sé qué, tenemos que diseñarlo para hacer una sugestión. No sé si aguardamos un evento de alta, diciendo que ahora hay un IK externo, que puede solicitar el pago, no sé. No tengo ni idea de cómo es. Pero tendremos que repesar, porque para la nueva arquitectura esto tendrá que suceder. Una vez que el cliente asina, yo voy a pedir el boleto de IK para quitar.
Y ahí yo puedo mandar esa curva en fin.
Bueno, entonces eso cambiaría el flujo de cómo está la experiencia de BSP Complex en el MDO, ¿verdad? Entonces debería solicitar el pago para todos los líderes allí. Y se impacta hasta el perfil oro también, si no me engano. El perfil oro no lo necesitaría, porque ya no tiene IK. Entonces no tenemos que esperar esa información, no tenemos que cambiar ese flux.
Una vez que está aprobado en todos los criterios de la política, es aquel gatillo todo. Ahora, para lo que no está aprobado en la política, que es el gatillo que se llama generación de contrato en BSP Contrax, hacemos este flujo nuevo. UxoNova sí, ¿no? Reaproveita todo lo que hay hoy acionando ContraX. Creo que no es el principal problema. Es más salvar los datos en la lápida y el represamiento en ContraX para que usen.
los endpoints, no sé. Como está el MDO allí, fue estudiado por BSP Contracts. Pero lo que no es el perfil oro, mantiene igual el MDO. Entonces se puede reaprovechar, ¿entendió? Obviamente va a haber este ajuste para llamar, pero creo que da para reaproveitar casi toda la tela que tiene y no pasar por contra.
no está utilizando una serie de orquestadores y demás de ahí, podemos usar la estructura de Step para eso, ¿sabes? Algunos pasos no van a ser orquestados por el orquestador, ni en la historia nueva, ni en la antigua, lo que sucede después del contracto, no va al orquestador, pero hemos registrado estos pasos en el labio, ¿correcto Renata? Dependiendo de que estas cosas sucedan en el labio.
Entonces, podemos continuar utilizando esta estructura. En algún momento habrá una tarea humana de back-office, tal vez, que fue creada luego después de una acción a través de BSP Contract. Pero quien lo concluye es un proceso de la antigua tienda. El proceso de la antigua tienda es el botón de liberar el pagamento, ¿sabes? Puede ser esta etapa que toca en la lápiz y concluye esa tarea o ese paso. Y BFP Contract escucha estas alteraciones y cuando las libera, sigue el flujo.
Este sistema es bien auditado, sabemos quién apretó el botón, todo el proceso, así que podría ser usado como una camada también. O sea, dejamos un poco más cerca la estructura nueva. Aprovecho para decir una cosa. No, yo prefiero el paso que es más visible, cómo resolvemos este problema, ¿no? Entonces, una vez que tengo el contrato de generación concluido, sabemos que fue generado el contrato.
Una vez que yo tenga los signatures concluidos también, que es lo que antes asinó, yo voy a tener que tener una step pending, cuando él alerta que tiene que ir. Entonces tendré que tener un documento pendiente y que concluyó este y que esté listo para llamar a Step de DisruptMate. No recuerdo el nombre del step en inglés que ustedes pusieron. DisruptMate. Eso es. y estamos listos para poder llamar el pagamento de este contrato en el banco, enviando todos los datos.
No hace sentido. Para mí, en realidad, el MDO es el que va a necesitar entender, grabar este step concluido, ¿no? Y el de SP contra tiene que reagir a la actualización del step de la lápiz. Sí. ¿Hace sentido o no? No entendí lo que dijiste. ¿Hace sentido o no? Sí, hace sentido. Y otra cosa que tal vez haga sentido también es que...
el proceso de pagamento de los IKEA podría ser una tarea también. que podamos delegar también, porque en algún lugar vamos a tener que exibir estas informaciones para concluir.
Exhibir todos los boleos para pagar. ¿Dónde se van a exhibir todos los boleos para pagar? Hay que pensarlo, pero es una opción. Necesito ir a otra. De acuerdo. Vamos a diseñar aquí y haremos un retorno. Boa.

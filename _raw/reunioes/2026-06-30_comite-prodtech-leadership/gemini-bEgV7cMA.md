# **ð Las notas**  

 jun 30, 2026

## **Comitê ProdTech Leadership**

Invitado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) <pedro.freitas@creditas.com.br> [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com)

Archivos adjuntos [Comitê ProdTech Leadership](https://calendar.google.com/calendar/event?eid=b3Nic2hxZGVoZjhvMGViZTRxbW9pcjVxdWlfMjAyNjA2MzBUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

  
  

### **Resumen**

La reunión abordó protocolos de seguridad y la gestión de herramientas técnicas junto con estrategias de colaboración tecnológica.  
  
**Gestión de vulnerabilidades técnicas**  
Se definió un enfoque estratégico para la seguridad mediante escaneos automatizados y pruebas de penetración, priorizando vulnerabilidades críticas para mitigar riesgos de exposición pública y movimiento lateral.  
  
**Control de acceso operativo**  
Se acordó implementar permisos de solo lectura para usuarios no técnicos en la herramienta de observabilidad, permitiendo auditar y ajustar los accesos actuales para proteger información sensible.  
  
**Evolución en desarrollo tecnológico**  
Se formalizó el uso de modelos colaborativos para gestionar dependencias y se logró que 80 por ciento del código sea generado mediante inteligencia artificial para aumentar la productividad.

  
  

### **Próximos pasos**

  - \[El grupo\] Formalizar gestión vulnerabilidades: Establecer el flujo de trabajo para la gestión de vulnerabilidades post-incidente y confirmar los riesgos con los equipos de ingeniería.
  - \[El grupo\] Revisar aplicaciones públicas: Analizar las 80 aplicaciones expuestas públicamente para determinar si su visibilidad es correcta por diseño o si requieren cambios arquitectónicos.
  - \[El grupo\] Controlar acceso Datadog: Implementar permisos de solo lectura para usuarios que no pertenecen a ProdTech con el fin de mitigar riesgos de seguridad.
  - \[Thiago Goncalves, El grupo\] Evaluar herramientas analíticas: Identificar si la falta de características analíticas en herramientas de backoffice está causando la necesidad de acceso a Datadog por parte de equipos no técnicos.
  - \[El grupo\] Contactar usuarios Datadog: Contactar a los 70 usuarios de producto para evaluar su uso de Datadog y decidir si se revocan o mantienen sus permisos de acceso.
  - \[Thiago Goncalves\] Organizar talleres ecosistema: Realizar sesiones de capacitacion con las areas de ingenieria y otros departamentos para explicar el funcionamiento del ecosistema tecnologico.
  - \[Thiago Goncalves\] Estructurar repositorios: Adaptar la organizacion de los repositorios hacia una cultura de codigo abierto e incluir guias sobre pruebas y configuraciones locales.
  - \[Marcos Masuchi\] Compartir documento planificacion: Distribuir el documento con los resultados principales del PI Planning en el canal de comunicacion correspondiente.
  - \[Ana Lucia\] Finalizar material ingenieria: Completar la version preliminar de la escala de ingenieria integrando a todas las tribus.
  - \[Ana Lucia\] Compartir material ingenieria: Enviar el material finalizado al equipo de ingenieria para su revision en la proxima agenda.

  
  

### **Detalles**

  - **Contexto del Clima y la Reunión**: Les participantes conversaron brevemente sobre las variaciones de temperatura y los eventos climáticos inusuales en diversas regiones como Alemania, España y Brasil, contextualizando esto dentro de las preocupaciones generales sobre el cambio climático y la necesidad de adaptación. Ricardo Forcano Garcia dio inicio formal a la revisión de temas del comité, enfocándose inicialmente en el proceso de gestión de vulnerabilidades.
  - **Enfoque de la Gestión de Vulnerabilidades**: Fabricia Doria presentó una propuesta para un proceso de gestión de vulnerabilidades centrado en el periodo posterior a incidentes, específicamente para aquellas vulnerabilidades expuestas públicamente. El objetivo es orquestar la detección, análisis y priorización mediante escaneos automatizados y pruebas de penetración, trabajando en conjunto con las tribus para definir los pasos de corrección.
  - **Etapas del Application Security**: Se delinearon tres etapas complementarias para la seguridad de aplicaciones: el mapeo de riesgos durante el diseño (antes de escribir código), la revisión de código (incluyendo pruebas estáticas y dinámicas durante el desarrollo) y, finalmente, las pruebas de penetración en el entorno de post-producción.
  - **Automatización de Pruebas de Penetración**: El equipo busca transicionar de pruebas de penetración manuales y recurrentes hacia una simulación de ataques más automática y "agéntica". El alcance actual se limita a APIs públicas, servicios, puertos expuestos, subdominios, registros DNS y certificados o secretos con credenciales filtradas.
  - **Criterios de Severidad y Priorización**: Renato Zannon aclaró que la propuesta se enfoca en vulnerabilidades que el equipo de Infosec puede confirmar como explorables públicamente, priorizando aquellas catalogadas como críticas o altas. Para determinar esta criticidad, se utiliza una calculadora basada en la metodología CVSS, que evalúa factores como la facilidad de explotación remota.
  - **Gestión de Movimientos Laterales**: Ricardo Forcano Garcia sugirió que, además de las entradas expuestas, se debería priorizar la mitigación del movimiento lateral de atacantes dentro de la red. Renato Zannon confirmó que este aspecto forma parte de los esfuerzos en seguridad defensiva, seguridad en la nube y segmentación de red.
  - **Aplicaciones Expuestas Públicamente**: Marcos Masuchi consultó sobre el volumen de aplicaciones expuestas y si esto era intencional o un error. Renato Zannon estimó que cerca de 80 de las 400-500 aplicaciones están expuestas, aclarando que algunas lo están por diseño, mientras que otras requieren revisiones de arquitectura para restringir su acceso.
  - **Cultura de Seguridad**: Ricardo Forcano Garcia enfatizó la necesidad de fomentar una cultura organizacional donde los equipos entiendan los riesgos de exponer código, bases de datos o servicios, para garantizar que solo se publique aquello estrictamente necesario. Marcos Masuchi apoyó la idea de cerrar los accesos desde la construcción ("by design") para evitar aumentar el potencial de exposición.
  - **Estrategia de Honey Pots**: Ricardo Forcano Garcia propuso la implementación de aplicaciones falsas o "señuelos" (canaries) dentro de la arquitectura, diseñadas para detectar comportamientos anómalos y accesos indebidos, ya que los incidentes son inevitables a pesar de las barreras de seguridad.
  - **Procesos de Notificación y Respuesta**: Fabricia Doria y Renato Zannon discutieron la necesidad de establecer un flujo claro de notificaciones y responsabilidades cuando se descubre una vulnerabilidad. Se busca evitar el caos y asegurar que los equipos de ingeniería sepan exactamente cómo reorganizarse para tratar estas vulnerabilidades.
  - **Equilibrio en la Priorización**: Ana Lucia y Fabricia Doria debatieron sobre el nivel de severidad necesario para que una tarea "salte la fila" de prioridades. El consenso apunta a un punto medio: tener clasificaciones claras donde ciertas vulnerabilidades críticas requieran acción inmediata sin cuestionamientos, mientras que otras entren en el flujo regular de priorización de las tribus.
  - **Dashboards de Seguridad**: Fabricia Doria informó que, para mejorar la visibilidad, se está desarrollando un tablero (dashboard) de seguridad para que cada área de ingeniería pueda monitorear sus vulnerabilidades de manera clara, evitando la imposición de números absurdos de corrección en tiempos imposibles.
  - **Naturaleza Continua del Proceso**: Renato Zannon y Ricardo Forcano Garcia enfatizaron que el proceso de gestión de vulnerabilidades es continuo y no una limpieza de backlog única. El objetivo es integrar estas correcciones en el planeamiento trimestral y mantener una comunicación constante entre Infosec y las áreas de ingeniería.
  - **Control de Acceso a Datadog**: Fabricia Doria planteó preocupación por el uso de Datadog, la herramienta de observabilidad, por parte de un número considerable de personas de áreas no técnicas, lo cual presenta riesgos de exposición de información sensible en los logs.
  - **Acceso a Herramientas Técnicas**: Ricardo Forcano Garcia y Ana Lucia argumentaron que no se debe restringir el acceso basándose únicamente en una etiqueta de "no técnico", ya que roles intermedios a menudo requieren estos datos. Ricardo Forcano Garcia sugirió enfocarse en la sensibilidad de los datos y en comprender el motivo del uso de la herramienta por parte de esos equipos.
  - **Plan de Acción para Datadog**: Thiago Goncalves propuso una solución operativa: para personal fuera de ProdTech, se implementarán permisos de solo lectura (read-only) para paneles específicos. Además, se auditarán los casos de uso de las 70 personas que tienen acceso actualmente para determinar si necesitan una herramienta alternativa o si el acceso debe ser revocado o ajustado.
  - **Perspectivas sobre Datos y Herramientas**: Eduardo Maçan y Thiago Goncalves discutieron cómo la falta de funciones analíticas adecuadas en las herramientas de backoffice obliga a los equipos a usar Datadog para análisis. Se mencionó que el proyecto con DataBricks podría ofrecer soluciones más simplificadas para cubrir estas necesidades analíticas en el futuro.
  - **Resultados de PI Planning**: Marcos Masuchi presentó resultados de la última PI Planning, destacando un aumento en las dependencias, en gran parte debido a los programas Motofin y Autofin. De las 117 dependencias identificadas, 29 serán resueltas mediante InnerSource.
  - **Institucionalización de InnerSource**: Marcos Masuchi señaló que el InnerSource ahora está formalizado, lo que ha generado que los equipos pregunten de manera intencional si es posible usarlo, integrándolo de forma más natural en sus procesos. Thiago Goncalves añadió que se realizarán workshops para educar a las áreas sobre cómo navegar el ecosistema tecnológico, mejorando la documentación y los repositorios.
  - **Riesgos de InnerSource**: Ana Lucia y Ricardo Forcano Garcia discutieron que el InnerSource no debe utilizarse como una forma de enmascarar problemas de dotación de personal (staffing) ni para crear dependencias innecesarias solo para paralizar el trabajo. Ricardo Forcano Garcia subrayó que el objetivo es minimizar dependencias, no aumentarlas.
  - **Coherencia y Estándares**: Eduardo Maçan advirtió sobre la importancia de mantener la coherencia en el código cuando varios equipos contribuyen vía InnerSource. Ricardo Forcano Garcia concluyó que se deben definir estándares (ADR) y trabajar en la evolución de los "starter kits" para optimizar el desarrollo a largo plazo.
  - **Objetivos de productividad y entrega**: Ricardo Forcano Garcia enfatiza la importancia de garantizar que los cambios en los métodos de trabajo tengan un impacto positivo, específicamente en la productividad, la capacidad de entrega, la velocidad y la agilidad de respuesta. Thiago Goncalves respalda esta dirección y propone avanzar con la agenda establecida .
  - **Planificación del tercer trimestre y métricas de negocio**: Thiago Goncalves introduce el tema principal para la reunión del jueves sobre el plan del tercer trimestre (Q3), enfocándose en analizar las métricas de productividad para comprender sus impactos . Ricardo Forcano Garcia señala que, aunque existen métricas para medir el trabajo intermedio, es necesario priorizar la medición del impacto real en el negocio .
  - **Logros en generación de código mediante IA**: Thiago Goncalves informa que el equipo ha cumplido un objetivo audaz establecido a principios de mes, logrando que el 80% del código producido a final de mes sea generado mediante inteligencia artificial . Esta transición representa un cambio cultural rápido y fuerte . Aunque aún se debe determinar si este método es la manera más óptima de trabajar, Thiago Goncalves menciona que algunos equipos están mostrando indicadores tempranos interesantes, los cuales servirán como base para profundizar el análisis en futuras discusiones .

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=nTW10XrmA8qDaKWX1mGwDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las nota
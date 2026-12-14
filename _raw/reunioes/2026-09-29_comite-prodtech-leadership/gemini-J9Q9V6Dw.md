# **ð Las notas**  

 sept 29, 2026

## **Comitê ProdTech Leadership**

Invitado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) <pedro.freitas@creditas.com.br> [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com)

Archivos adjuntos [Comitê ProdTech Leadership](https://calendar.google.com/calendar/event?eid=b3Nic2hxZGVoZjhvMGViZTRxbW9pcjVxdWlfMjAyNjA5MjlUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

  
  

### **Resumen**

Revisión de integración y piloto de inteligencia artificial y gestión de accesos  
  
**Piloto de inteligencia artificial**  
Piloto de inteligencia artificial automatizó interfaces y traspasos. Uso de modelos Claude en frontend.  
  
**Acceso a interfaces de programación**  
Personal no técnico debe gestionar peticiones mediante ingeniería. Se implementará herramienta para gestión de accesos.  
  
**Planificación de migración**  
No se debe iniciar ejecución sin contratos firmados. Se permiten reuniones para refinamiento de planificación.

  
  

### **Decisiones**

## **Requiere más debate**

  - **Evaluación de escala de ingeniería sabatina** Se acordó ejecutar una prueba de concepto de 30 días para evaluar la viabilidad de una escala de ingeniería de fines de semana antes de definir cambios contractuales.

  

## **Acordada**

  - **Gestión de acceso a APIs no técnicas** Se estableció que el personal no técnico debe gestionar el acceso a APIs internas mediante la contraparte de ingeniería correspondiente.
  - **Modificación del horario de service desk** Se aprobó cambiar el horario de operación del equipo de service desk a un turno de 9:00 a 18:00 horas como experimento.
  - **Restricción de inicio para proyectos sin contrato** Se estableció que ningún proyecto iniciará formalmente ni recibirá accesos a sistemas antes de la firma del contrato respectivo, permitiendo únicamente reuniones de refinamiento de planificación.
  - **Migración de plataforma de catálogo agéntico** Se aprobó trasladar la plataforma de catálogo agéntico del equipo de collections a una estructura cross dentro del equipo de soporte.

  
  

### **Próximos pasos**

  - \[Marcos Masuchi\] Enviar resumen grabación: Enviar a Ana Lucia el resumen de la grabación sobre el dimensionamiento de la integración con Sior.
  - \[Marcos Masuchi\] Programar reunión técnica: Coordinar una reunión con Aurelio, Eduardo Maçan y Daniel para explorar los detalles técnicos del piloto R.
  - \[Aurelio Saraiva\] Definir kit inicial: Consultar con Daniel los requisitos técnicos necesarios para la creación del starter kit.
  - \[Thiago Goncalves\] Programar reunión MCP: Agendar una sesión de 15 minutos con Aurelio para discutir la masificación de los MCP.
  - \[Eduardo Maçan\] Enviar información BPM: Compartir la información sobre la nueva versión del BPM de forma asíncrona con el equipo.
  - \[El grupo\] Investigar metodologías ágiles: Elaborar una lista de empresas de referencia para comparar metodologías de trabajo en equipos híbridos entre humanos y agentes.
  - \[Marcos Masuchi, Fabricia Doria\] Ajustar cadencia: Evaluar cambios en la frecuencia de planificación para el trabajo con agentes. El estudio se enfocará en definir nuevas dinámicas de equipo.
  - \[El grupo\] Investigar benchmarks: Realizar una búsqueda de referencias sobre el uso de inteligencia artificial. El grupo consolidará estos datos para su aplicación dentro de la Factory.
  - \[Marcos Masuchi\] Apoyar taxonomía: Organizar horarios de atención para resolver dudas sobre la taxonomía y ontología. El objetivo es brindar soporte a quienes no han completado la tarea antes del viernes.

  
  

### **Detalles**

  - **Sizing de integración con Sior**: Marcos Masuchi informó que, durante las revisiones mensuales, a petición de Sérgio, se solicitó acelerar el cálculo del tamaño de la integración con Sior para anticipos, tratándolo con una mentalidad de apuesta en lugar de un flujo normal. Ana Lucia solicitó ser incluida en la agenda de este tema.
  - **Piloto de inteligencia artificial en desarrollo frontend**: Marcos Masuchi detalló que el piloto ejecutado durante aproximadamente dos meses en la escuadra logró que el 80% del equipo de producto utilizara épicas con inteligencia artificial al 100%, y del 80% al 90% de las interfaces se diseñaran sin intervención humana utilizando modelos como Opus de Claude y herramientas de Cloud. Adicionalmente, el 100% de los documentos de traspaso y las solicitudes de extracción para la construcción desde cero con Lemon Pie o la migración del legado Greenstone se realizaron mediante inteligencia artificial. Como próximos pasos, Marcos Masuchi solicitó una reunión técnica con Aurélio Saraiva, Eduardo Maçan, Daniel y Ronaldo para estructurar un kit de inicio y una estrategia de despliegue general.
  - **Agentes autónomos para captura de características y gestión de errores**: Marcos Masuchi y Carolina Gancev comentaron sobre un nuevo piloto que desarrolla un agente para capturar características mediante Datadog y sugerir pruebas AB y solicitudes de extracción. Carolina Gancev señaló que la automatización del embudo superior para tratar errores y deudas técnicas sirve como insumo para el descubrimiento continuo, anunciando una prueba de concepto con Bird. Tras registrarse un error que superó el bucle, Marcos Masuchi y Ricardo Forcano Garcia aclararon que el enfoque principal debe ser el desarrollo de características, reservando el manejo de errores para el mantenimiento autónomo. Igor Oliveira e Eduardo Maçan discutieron la viabilidad de usar agentes para migrar sistemas de diseño legados bajo una validación visual humana.
  - **Acceso a interfaces de programación de aplicaciones para personal no técnico**: Renato Zannon planteó el incremento de solicitudes de áreas operativas y de negocios para acceder directamente a las interfaces de programación de aplicaciones internas para automatizaciones, careciendo de políticas definidas de propiedad y separación granular de permisos. Ricardo Forcano Garcia y Aurélio Saraiva concluyeron que, debido a la falta de separación estricta entre lectura y escritura en la mayoría de las aplicaciones, el personal no técnico debe gestionar estas peticiones a través de su contraparte de ingeniería en la escuadra. Fabricia Doria añadió que se implementará una herramienta en el cuarto trimestre para la gestión de accesos agénticos y una política mínima provisional. Asimismo, Aurélio Saraiva propuso acelerar los protocolos de contexto de modelo, apoyado por Ana Lucia, quien indicó que estos optimizan el consumo de tokens en comparación con las conexiones directas a las interfaces de programación.
  - **Prueba de concepto de escala de ingeniería de nivel 1 para fines de semana**: Ana Lucia anunció que en octubre se ejecutará una prueba de concepto de escala de ingeniería para cubrir fines de semana en los equipos de banca de la sociedad de crédito directo y consignado, evaluando posibles modificaciones en los contratos laborales con el área de personas. Fabricia Doria complementó que el horario de atención del servicio de asistencia se ajustará de 9:00 a 18:00 horas debido a que solo el 6% de las activaciones ocurrieron fuera de esa ventana en los últimos seis meses, incorporando también al equipo de seguridad de la información en la prueba de concepto.
  - **Planificación del proyecto de migración de seguros Air Compass**: Nubia Basso advirtió sobre la falta de contratos firmados que impiden iniciar formalmente el proyecto esta semana, recomendando evaluar riesgos antes de utilizar máquinas sin la formalización jurídica. Ricardo Forcano Garcia determinó que no se debe iniciar la ejecución ni otorgar accesos a sistemas sin la firma del contrato para mantener presión en el proceso, permitiendo únicamente reuniones de trabajo orientadas exclusivamente al refinamiento de la planificación. Eduardo Maçan y Nubia Basso confirmaron que dichas reuniones se limitarán al alineamiento para la fase de evaluación sin involucrar accesos ni ejecución.
  - **Migración de la plataforma de soporte de catálogo agéntico**: Igor Oliveira anunció que la plataforma de catálogo agéntico utilizada para colecciones y resolución de llamadas se migrará a una estructura transversal dentro del equipo de soporte de la Fundación de Apoyo. Ana Lucia y Fabricia Doria explicaron que esta centralización busca evitar desarrollos aislados, detallando que Mateus, desarrollador creador de la plataforma, se trasladará el 15 de octubre al equipo de desarrollo dirigido por Thiago Gonçalves, mientras que el equipo de herramientas de soporte asumirá la sustentación de la plataforma. Aurélio Saraiva y Eduardo Maçan aclararon que los agentes de enrutamiento se complementan con las soluciones de corrección autónoma.
  - **Repensar la cadencia y metodología de trabajo en un entorno agéntico**: Marcos Masuchi, Ana Lucia y Thiago Gonçalves reflexionaron sobre la necesidad de adaptar los modelos de priorización, planificación trimestral y cadencia de los equipos ante la integración de agentes de inteligencia artificial, transitando hacia el uso de características y tareas más independientes. Marcos Masuchi mencionó el desarrollo de agentes de automatización para la gestión del portafolio de proyectos. Renato Zannon, Aurélio Saraiva y Eduardo Maçan advirtieron sobre la necesidad de ser cautelosos con las tendencias de mercado impulsadas por creadores de contenido, priorizando referencias reales de empresas frente a la adopción ciega de metodologías superficiales. Fabricia Doria contrastó la postura conservadora en seguridad de otras empresas financieras con el enfoque equilibrado de gobernanza que busca la empresa.

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=97yylg52E6OBaBftm3upDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las nota
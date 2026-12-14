---
title: Comitê ProdTech Leadership
date: 2026-09-29
datetime_madrid: "2026-09-29 20:08"
datetime_brt: "2026-09-29 15:08"
source: gemini-meet-notes
drive_id: 14iaY4Pkdkxv8O_PEzGIw_sPAMUtovI6wsq9J9Q9V6Dw
drive_url: null
owner: ricardo.forcano@creditas.com
language: null
guests: [Ana Lucia, Aurelio Saraiva, Carolina Gancev, Eduardo Maçan, Fabricia Doria, Gabriela Marques, Igor Oliveira, Marcos Masuchi, Nubia Basso, Renato Zannon, Ricardo Forcano Garcia, Thiago Goncalves]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-29_comite-prodtech-leadership/gemini-J9Q9V6Dw.md
raw_id: reu-2026-09-29-comite-prodtech-leadership-2
---

# Comitê ProdTech Leadership

## Resumo

Revisión de integración y piloto de inteligencia artificial y gestión de accesos

**Piloto de inteligencia artificial**
Piloto de inteligencia artificial automatizó interfaces y traspasos. Uso de modelos Claude en frontend.

**Acceso a interfaces de programación**
Personal no técnico debe gestionar peticiones mediante ingeniería. Se implementará herramienta para gestión de accesos.

**Planificación de migración**
No se debe iniciar ejecución sin contratos firmados. Se permiten reuniones para refinamiento de planificación.

## Detalhes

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

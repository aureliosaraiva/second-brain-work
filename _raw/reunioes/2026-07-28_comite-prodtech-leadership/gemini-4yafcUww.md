# **ð Las notas**  

 jul 28, 2026

## **Comitê ProdTech Leadership**

Invitado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) <pedro.freitas@creditas.com.br> [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com)

Archivos adjuntos [Comitê ProdTech Leadership](https://calendar.google.com/calendar/event?eid=b3Nic2hxZGVoZjhvMGViZTRxbW9pcjVxdWlfMjAyNjA3MjhUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

  
  

### **Resumen**

La reunión definió prioridades estratégicas para seguros y reorientó los objetivos técnicos para Auto Equity.  
  
**Estrategia para seguros**  
El enfoque principal se consolidó en la jornada de consideración para seguros. El precio resultó ser el factor determinante en la decisión del cliente.  
  
**Prioridades Auto Equity**  
Se decidió priorizar las pruebas de presión de la nueva arquitectura sobre el desarrollo de jornadas específicas. Esta iniciativa se renombró oficialmente para reflejar su alcance técnico.  
  
**Funcionalidades y documentación**  
Se aprobó integrar la simulación de cuotas mensuales en el desarrollo prioritario. Además, se validó la automatización de la documentación técnica en plataformas internas.

  
  

### **Próximos pasos**

  - \[Carolina Gancev\] Analizar insights jornada: Analizar el historial de investigaciones de los ultimos 3 anos para extraer conocimientos sobre la jornada de consideracion del cliente. Preparar un material resumen para presentar y discutir en el proximo comite.
  - \[El grupo\] Reunirse con Sergio: Programar una reunion con Sergio para la proxima semana. Colaborar con el equipo para evolucionar la jornada de consideracion de seguros durante esta semana.
  - \[El grupo\] Integrar funcionalidades componente: Definir la estrategia para implementar la fecha de vencimiento y la eleccion de cuotas dentro del componente actual. Evaluar la viabilidad de estas funcionalidades para incluirlas en la arquitectura.
  - \[El grupo\] Mapear casos refluxo: Identificar los 10 casos de refluxo mas frecuentes en la jornada de origination de Auto Equity. Analizar si la nueva arquitectura resuelve cada uno de estos casos particulares.
  - \[Carolina Monden Braga, Renato Zannon\] Revisar implementación skill: Analizar juntos la mecánica de implementación de la skill para documentar artefactos. Evaluar posibles mejoras en el proceso de generación de URLs y proyectos en Google Cloud Platform.
  - \[Carolina Monden Braga\] Compartir solución Rangers: Presentar la herramienta de documentación de HTML en el grupo de Rangers. Fomentar el uso del registro en Confluence para los artefactos producidos.
  - \[Carolina Monden Braga\] Evaluar escalabilidad estructura: Analizar con el equipo si la arquitectura basada en Google Apps Script es escalable para toda la compañía. Determinar si existen caminos más prácticos para el despliegue a gran volumen.

  
  

### **Detalles**

  - **Enfoque en la jornada de consideración**: Marcos Masuchi y Eduardo Maçan discutieron el enfoque estratégico de la "jornada de consideración", concluyendo que para seguros, la capacidad de simular y estimar el valor de la cuota es un factor determinante para el cliente. Carolina Gancev confirmó, basándose en investigaciones previas, que el precio es el principal impulsor de la decisión en este producto.
  - **Cambio estratégico para Auto Equity**: Ricardo Forcano Garcia definió la dirección estratégica: el equipo se centrará en la jornada de consideración para seguros. En cuanto a Auto Equity, la prioridad será escalar la nueva arquitectura y realizar pruebas de presión (pressure testing) de los flujos, postergando el desarrollo de una jornada de consideración específica para este producto hasta evaluar si la nueva arquitectura cubre las necesidades de flexibilidad.
  - **Priorización de funcionalidades de simulación**: Ana Lucia planteó la necesidad crítica de permitir que el cliente simule ofertas basándose en el valor de la cuota mensual que puede pagar, una funcionalidad que actualmente falta en el motor de precios. Aunque inicialmente estaba planificada para el cuarto trimestre, Marcos Masuchi y Ricardo Forcano Garcia acordaron incorporar este desarrollo al backlog prioritario a partir de agosto como parte de la iniciativa de pruebas de presión.
  - **Rebranding del proyecto de Auto Equity**: Para evitar la confusión sobre el alcance, el proyecto anteriormente llamado "Jornada de consideración de Auto Equity" será renombrado a "Pruebas de presión (pressure testing) de reflujos de la nueva arquitectura". Este equipo tendrá un backlog priorizado enfocado en resolver casos donde la arquitectura actual presenta limitaciones ante las necesidades del cliente.
  - **Análisis de la jornada del cliente**: Carolina Gancev se comprometió a recopilar y analizar el histórico de investigaciones de los últimos tres años para mapear la jornada de consideración. El objetivo es identificar los puntos donde los usuarios comparan tasas, confirman decisiones con terceros y, en última instancia, entender las necesidades de flexibilidad que deben integrarse en la herramienta de simulación.
  - **Definición de reflujos**: El equipo debatió la semántica de los "reflujos" (refluxos). Carolina Gancev y Marcos Masuchi destacaron la importancia de distinguir entre reflujos operativos (errores en documentos, biometría, etc.) y cambios iniciados por el cliente (como editar el valor de la cuota o el monto del préstamo). Se identificó como un punto crítico de pérdida de conversión el hecho de que algunos clientes abandonan el proceso al inicio por no poder ajustar la cuota a sus necesidades.
  - **Ampliación del alcance de la simulación**: Gabriela Marques sugirió incluir la elección de la fecha de vencimiento como parte del alcance de las nuevas funcionalidades de simulación. Se enfatizó la necesidad de alinear esta opción con estrategias de negocio, concentración de pagos y gestión de cobranza.
  - **Validación de la arquitectura**: Renato Zannon aclaró que la imposibilidad actual de simular cuotas no es necesariamente una limitación de la nueva arquitectura, sino una funcionalidad que no se había priorizado anteriormente. Se confirmó que, una vez implementada, la nueva arquitectura deberá permitir estas ediciones de manera fluida.
  - **Siguiente paso operativo**: Gabriela Marques y Marcos Masuchi informaron que se realizarán reuniones con el equipo de producto y con Sérgio esta semana para alinear los próximos pasos. Además, se confirmó que el equipo de formalización ya tiene priorizado el trabajo en la edición de propuestas, lo cual facilitará la flexibilidad en la jornada.
  - **Propuesta de documentación de artefactos**: Carolina Monden Braga presentó una solución para organizar los artefactos HTML generados a través de Cloud. La propuesta consiste en utilizar una habilidad (skill) para publicar automáticamente estos documentos en Confluence, permitiendo que sean accesibles y navegables sin salir de la plataforma.
  - **Revisión técnica de la solución de documentación**: Renato Zannon apoyó la iniciativa de documentación, pero solicitó revisar la implementación técnica (uso de Google AppScript y GCP) para asegurar que el proceso sea escalable y manejable ante un gran volumen de usuarios.
  - **Gobernanza y desarrollo ciudadano**: Igor Oliveira y Ricardo Forcano Garcia discutieron sobre la diferencia entre la gobernanza de ingeniería para sistemas core y el "desarrollo ciudadano" para tareas operativas diarias. Se acordó mantener la iniciativa de documentación enfocada exclusivamente en organizar los artefactos, separándola del debate sobre gobernanza de desarrollo ciudadano.
  - **Conclusiones y próximos pasos**: Ricardo Forcano Garcia cerró la sesión reiterando el plan de acción: ejecutar las pruebas de presión y las mejoras en la arquitectura para Auto Equity, continuar con la jornada de consideración para seguros y difundir la nueva práctica de documentación de artefactos tras una revisión técnica adicional.

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=3Lf9MfHfKhgaPlcSSaQ6DxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las nota
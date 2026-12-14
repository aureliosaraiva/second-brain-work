---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-02-26
datetime_madrid: "2026-02-26 15:16"
datetime_brt: "2026-02-26 11:16"
source: gemini-meet-notes
drive_id: 14swOcMHAw8cDxGIYFRpq5kxhEEFBy5WxS2JNwPRma4U
drive_url: "https://docs.google.com/document/d/14swOcMHAw8cDxGIYFRpq5kxhEEFBy5WxS2JNwPRma4U/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas]
absent: [Erika Miwa Takahama, Gabriel Mocelin]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-02-26_daily-cj-tools-backoffice-platform-squad/gemini-NwPRma4U.md
raw_id: reu-2026-02-26-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Naionara Ramos De Maceda, Andre Da Silva Cardoso, Eduardo Alves Leonardo y Mariana Munari Sampaio revisaron el estado del desarrollo del componente y las pruebas del servicio, con Naionara Ramos De Maceda completando las pruebas y Mariana Munari Sampaio terminando el desarrollo del componente. Se priorizó una versión simplificada y acelerada del menú, con Andre Da Silva Cardoso describiendo una estructura que incluye un menú desplegable para cada negocio principal del portal, lo que implica que los desarrolladores deben continuar con su trabajo actual, ya que la estructura básica será reutilizada. Surgió una confusión sobre si el menú debe desarrollarse en el proyecto *Backoffice* (para permisos y contenido) o en *Backoffice Platform* (para el *frontend*), lo que llevó a Andre Da Silva Cardoso a sugerir contactar a Mateus Alcova para resolver dudas técnicas y abordar la alta carga de trabajo y priorización del equipo en una próxima reunión de liderazgo.

## Detalhes

- **Introducción y Ausencias**: La reunión comenzó con saludos de los participantes, incluyendo Mariana Munari Sampaio, Naionara Ramos De Maceda, Andre Da Silva Cardoso y Eduardo Alves Leonardo. Se mencionó que la participación se retrasaría unos minutos mientras esperaban a más personas. Andre Da Silva Cardoso informó que Tuá había enviado un mensaje indicando que no podría asistir, y Naionara Ramos De Maceda mencionó que Erika tampoco.
  - **Actualizaciones sobre Pruebas y Desarrollo del Componente**: Naionara Ramos De Maceda compartió que continuó probando el servicio, y le funcionó correctamente, por lo que estaba preparando la solicitud de extracción (pull requests) para el personal de servicio y Aurélio. Eduardo Alves Leonardo mencionó que el desarrollo en el que estaba trabajando dependía de la finalización de una tarea, pero continuó el desarrollo para al menos tener el componente listo. Mariana Munari Sampaio informó que terminó el desarrollo del componente y conversó con Mateus sobre la integración en otros sistemas, lo cual es similar a la situación del menú.
  - **Validación de la Parte Responsiva del Componente**: Mariana Munari Sampaio señaló que es necesario verificar con Érica la parte de la respuesta del componente para asegurar que no se rompa nada, aunque aparentemente todo está bien. Andre Da Silva Cardoso explicó que conversó con Maçã, quien priorizó que el menú se hiciera lo más rápido y simple posible, lo que implica un menú con un elemento para cada uno de los negocios del portal. La implementación inicial (PoC) será usando \*read only\* para la visualización de la lista de elementos.
  - **Estructura del Menú Simplificado**: Andre Da Silva Cardoso describió la estructura simplificada del menú, donde cada negocio principal del portal tendría un menú desplegable con sus puntos específicos, citando ejemplos como "Auto act MDO" y "Autofim MDO". Se decidió acelerar al máximo la entrega de la versión más simple del menú, que incluirá un punto que lleva a su propio servicio. Andre Da Silva Cardoso enfatizó que los participantes deben continuar con lo que están haciendo, ya que la estructura básica será utilizada.
  - **Dudas sobre la Estructura de Proyectos (Backoffice)**: Eduardo Alves Leonardo preguntó sobre el proyecto \*backoffice\* y la pantalla de inicio mostrada, para entender la integración. Naionara Ramos De Maceda aclaró que existen dos proyectos: \*Backoffice\*, que gestiona la configuración de autenticación y lo que aparece en el menú, y \*Backoffice Platform\*, que contiene el \*frontend\* y los proyectos migrados. Naionara Ramos De Maceda explicó que el \*header\* se haría en \*Backoffice Platform\*, mientras que el menú (su contenido y permisos) se configuraría en el proyecto \*Backoffice\*.
  - **Necesidad de Trabajar en Ambos Proyectos para el Menú**: Eduardo Alves Leonardo planteó que probablemente tendrían que crear el menú en ambos proyectos. Naionara Ramos De Maceda estuvo de acuerdo, indicando que \*Backoffice\* define lo que se muestra y las permisos, mientras que \*Backoffice Platform\* manejaría el estilo. Mariana Munari Sampaio mencionó que Mateus le comentó que el desarrollo se haría dentro de \*Platform\*, lo que generó confusión debido a la existencia del otro proyecto.
  - **Manejo de Dudas Técnicas y Colaboración**: Andre Da Silva Cardoso recomendó a los desarrolladores contactar a Mateus Alcova si tienen dudas técnicas que impidan el progreso, para evitar perder tiempo innecesariamente. Naionara Ramos De Maceda solicitó que si se explica el funcionamiento de la estructura, la incluyan en la conversación, ya que desea entenderlo. Eduardo Alves Leonardo mencionó que enviará un mensaje a Mateus y que, si es necesario, incluirá a todos para que reciban la explicación.
  - **Discusión sobre Carga de Trabajo y Priorización**: Naionara Ramos De Maceda mencionó que la están resolviendo las llamadas de \*autofim\* con Vin, lo cual es otro problema debido a la capacidad reducida del equipo. Andre Da Silva Cardoso reconoció que la carga de trabajo es excesiva para un equipo de tres personas con muchas tareas y \*tickets\* del portal de operaciones. Andre Da Silva Cardoso se comprometió a abordar la priorización con Maçã y Ronaldo en la próxima reunión de liderazgo, asegurando que la intención no es que nadie sufra \*burnout\* ni trabaje horas extras.

---
title: "[User Account] Daily"
date: 2026-03-05
datetime_madrid: "2026-03-05 14:55"
datetime_brt: "2026-03-05 10:55"
source: gemini-meet-notes
drive_id: 18mG56FQPlLyJctDS-0_FsCetXpjRCrLvra9oKtmpQ3w
drive_url: "https://docs.google.com/document/d/18mG56FQPlLyJctDS-0_FsCetXpjRCrLvra9oKtmpQ3w/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-05_user-account-daily/gemini-oKtmpQ3w.md
raw_id: reu-2026-03-05-user-account-daily
---

# [User Account] Daily

## Resumo

Lucas Souza y Rudolfo Borges Oliveira discutieron las dificultades en la gestión de datos del producto Romels y confirmaron la necesidad de la pantalla de datos adicionales y ambos ATPs. Andre Da Silva Cardoso, Lucas Souza y Erika Miwa Takahama concluyeron que el componente de gestión de usuarios (User) es responsable de la pantalla de edición de datos catastrales, con la creación de usuarios potencialmente a través del Lead Form y la edición manejada por el equipo. Además, Rudolfo Borges Oliveira y David Alves Pereira informaron sobre el progreso en sus tareas respectivas, acordaron priorizar el "flujo feliz" de autenticación y David Alves Pereira confirmó que la estructura de paquetes seguirá el estándar de la plataforma *backoffice* en Auto Fin.

## Detalhes

- **Problemas con la gestión de datos en el producto anterior (Romels)**: Lucas Souza y Rudolfo Borges Oliveira discutieron las dificultades previas en la gestión de datos de Romels, un producto que era una asociación entre Creditos LX y OLX. Las actualizaciones de datos, como los cambios de valor o dirección, se gestionaban a través de planillas por parte de OLX, lo que resultaba en una base de datos desactualizada y poco confiable. La asociación finalizó en septiembre, y la OLX proporcionó una "foto" final de la planilla de datos, dejando al equipo con la tarea de validar y corregir la información, lo que generó mucha frustración.
  - **Aclaración sobre la pantalla de datos adicionales y ATPs**: Lucas Souza confirmó, tras comunicarse con Aurélio, que la pantalla de datos adicionales es necesaria y que ambos ATPs (Tokens de Acceso Personal, por sus siglas en inglés) también lo son. Esta confirmación surgió después de una discusión previa sobre si el componente de autenticación debía incluir una pantalla de edición de datos catastrales antes de que se activara el ATP.
  - **Definición de la responsabilidad de la pantalla de edición de datos catastrales**: El equipo concluyó que la responsabilidad de la pantalla de edición de datos catastrales, aunque no pertenece directamente al componente de autenticación, debe ser asumida por el componente de gestión de usuarios (User). Andre Da Silva Cardoso argumentó que la edición de datos es fundamental para User, ya que este es utilizado por múltiples productos (Auto Equity, Auto Fin, etc.). Erika Miwa Takahama notó que la pantalla de datos catastrales se asemeja a un formulario de leads de beneficios, lo que complejiza la decisión de quién debe ser responsable.
  - **Propuesta para la creación y alteración de usuarios**: Andre Da Silva Cardoso sugirió que la creación de usuarios podría seguir realizándose a través del Lead Form mediante un \*endpoint\* de creación de usuarios. Sin embargo, la alteración o edición de datos de usuarios sería manejada por el equipo, manteniendo la creación de usuarios fuera de su responsabilidad directa, pero asumiendo la alteración. Lucas Souza acordó que si el usuario se crea en este contexto, entonces tiene sentido que el equipo se encargue de la edición.
  - **\*\*Estrategia para el \*roadmap\* y la entrega de autenticación\*\***: El equipo acordó priorizar la evolución de la entrega del "flujo feliz" de autenticación para pruebas, y luego mapear la pantalla de edición de datos como una secuencia. Rudolfo Borges Oliveira mencionó que el \*roadmap\* está creciendo, pero la priorización será un factor clave.
  - **Actualizaciones sobre las tareas de desarrollo de Rudolfo Borges Oliveira**: Rudolfo Borges Oliveira informó que concluyó la alteración de Yai a Creditos Y y la generación del Ride de \*micro front-end change\* (231). Aunque encontró un problema con el \*pipeline\* que se está resolviendo, realizó el PR y el \*merge\* según lo acordado con David Alves Pereira. Ellos dividieron las tareas, con Rudolfo Borges Oliveira tomando las tareas de \*assets\* y David Alves Pereira continuando con las de \*authentication\*.
  - **Problemas de datos en el componente de Person y la propuesta de solución**: Rudolfo Borges Oliveira analizó problemas con \*voice\* y SGM; no encontró errores en \*Sgmoud\*, pero notó problemas relacionados con la validación de comportamiento de claves, específicamente al intentar registrar múltiples direcciones del mismo tipo (como "home"). El equipo acordó que estos problemas, incluida la lógica de error, deberían ser manejados por Catalon, ya que las modificaciones podrían no ser simples, y la misma solución se replicaría para los datos de contacto.
  - **Progreso de David Alves Pereira con ATP y estructura de paquetes**: David Alves Pereira reportó que completó dos revisiones de código para la creación de la estructura de paquetes del ATP. Tras consultar con Alcova, se confirmó que la intención es seguir el mismo estándar de estructura de paquetes del \*backoffice platform\* utilizado en Auto Fin, que es el modelo más reciente.
  - **\*\*Advertencia sobre la estructura de \*frontend\* y la estandarización\*\***: Rudolfo Borges Oliveira advirtió a David Alves Pereira sobre la necesidad de tener cuidado con la parte de \*frontend\*, ya que la decisión de usar una biblioteca más ligera para externalizar (\*CR\*) fue clave, y no la que se había utilizado previamente en Person. David Alves Pereira estuvo de acuerdo en que para las nuevas dependencias se debe consultar al equipo, pero la estructura de paquetes para el \*backend\* seguirá el patrón del \*backoffice platform\*.
  - **Desafíos en el desarrollo de un nuevo componente y apoyo de Mateus**: El equipo reconoció que están siendo el primer componente "real" en un \*widget\* sin ejemplos, lo que ha generado dificultades. Sin embargo, destacaron el buen soporte que han recibido de Mateus, quien les ha brindado apoyo constante, especialmente en los desafíos de la interacción con el \*frontend\*. David Alves Pereira señaló que aún quedan muchas actividades por crear para el OTP (One-Time Password) en lo que respecta a las reglas de negocio.

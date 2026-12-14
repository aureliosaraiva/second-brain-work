---
title: "[User Account] Daily"
date: 2026-03-04
datetime_madrid: "2026-03-04 14:49"
datetime_brt: "2026-03-04 10:49"
source: gemini-meet-notes
drive_id: 199Ey7CT5yyT3dDwzgFmAsIkt0SATfkQaUgzAVNnkQJo
drive_url: "https://docs.google.com/document/d/199Ey7CT5yyT3dDwzgFmAsIkt0SATfkQaUgzAVNnkQJo/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, User Account Squad]
absent: [Henrique Luiz Sousa, Lucas Souza]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-04_user-account-daily/gemini-AVNnkQJo.md
raw_id: reu-2026-03-04-user-account-daily
---

# [User Account] Daily

## Resumo

Rudolfo Borges Oliveira decidió seguir con el patrón de Crédito para el proyecto actual, a pesar de ser antiguo, e implementó un PR para la autenticación; mientras tanto, David Alves Pereira informó haber dedicado más tiempo a la migración de la base de datos legada de Consignado y al trabajo en la activación de SGM de la factura V2, además de coordinar una reunión con Truster para definir puntos de activación. El equipo, incluyendo a Rudolfo Borges Oliveira y Andre Da Silva Cardoso, estuvo de acuerdo en adelantar la discusión sobre la duplicidad y unicidad de claves para evitar problemas futuros, y se decidió que David Alves Pereira coordinaría con Samuel sobre el trabajo de migración completado y se enviarían casos problemáticos antiguos al equipo de Cateló. Finalmente, se planteó que liberar la edición de nombres a los consultores reduciría el trabajo del equipo, aunque Erika Miwa Takahama completó las adaptaciones de pantalla para OTP, pero mantiene una duda sobre la necesidad de la pantalla FAC y la confusión acerca de implementar una pantalla de datos adicionales dentro del componente OTP.

## Detalhes

- **Ajuste en la Implementación de PR y el Uso de Créditos**: Rudolfo Borges Oliveira comentó que están siguiendo el patrón de Crédito para el proyecto actual, aunque sea un método antiguo y tenga problemas, ya que resulta más ligero. Anteriormente, Rudolfo Borges Oliveira había entendido que seguirían el patrón de Bex, pero el equipo decidió cambiar la estrategia a Crédito, lo cual requiere una reescritura parcial del código ya implementado. También mencionó que abrió un PR para la creación del componente de autenticación y planea finalizar hoy toda la estructura de paquete BFF para la autenticación.
  - **Estado de la Migración de la Base de Datos Legada y Activación de SGM**: David Alves Pereira informó que pasó más tiempo anoche para finalizar la migración de la base de datos legada de Consignado, con unos 20,000 registros pendientes. También se encontraron algunos problemas de error 401, lo que requirió un ajuste que se había comentado anteriormente. Además, David Alves Pereira inició el trabajo en la activación de SGM de la factura para la versión V2 y programó una reunión con Truster para definir los puntos específicos de activación y el proceso de seguimiento.
  - **Discusión sobre Duplicidad y Unicidad de Claves**: Rudolfo Borges Oliveira sugirió adelantar la discusión sobre la duplicidad y unicidad de claves, ya que esto podría ser un punto crítico en el proyecto. Andre Da Silva Cardoso estuvo de acuerdo, indicando que decidir esto pronto facilitaría la comunicación con otros equipos y evitaría tener que rehacer trabajo en el futuro, lo cual podría causar frustración.
  - **Coordinación de la Migración con Samuel y Casos de Soporte**: El equipo decidió que se debe coordinar con Samuel para informarle sobre el trabajo de migración que se ha completado, ya que Samuel pudo tener un contexto previo sobre cómo se planeaba implementar el punto final de migración en varios servicios. David Alves Pereira se comprometió a hablar con Samuel una vez que las \*flags\* de activación estén operativas para explicarles los cambios y los casos problemáticos que surgieron durante la migración. Se discutió que los casos reportados eran antiguos, y se determinó que se debería enviar estos casos al equipo de Cateló para que ellos investiguen por qué están apareciendo ahora.
  - **Discusión sobre la Permisión de Edición de Nombres por Parte de los Consultores**: Rudolfo Borges Oliveira planteó la cuestión de que a los consultores se les había desactivado la capacidad de editar nombres y datos básicos de los clientes, y el flujo de trabajo se redirigió al \*backup\*, pero los consultores ya no tienen acceso a la alteración del nombre. El equipo considera que liberar la edición de datos personales, aunque haya auditoría, sería más fácil y reduciría el trabajo del equipo, ya que actualmente los consultores deben buscar ayuda para hacer ajustes en los datos. Andre Da Silva Cardoso preguntó sobre la facilidad para revertir los cambios en caso de errores de los consultores, y David Alves Pereira confirmó que, dado que el usuario tiene permiso para editar, también podría corregir un nombre equivocado y que la auditoría está vigente.
  - **Adaptaciones de Pantalla para OTP y Discusión sobre la Pantalla FAC**: Erika Miwa Takahama informó que completó las adaptaciones de pantalla para la vista de escritorio y móvil, y que ahora están disponibles en Figma, pero surgió una duda sobre la pantalla FAC (Factor de Autenticación). Erika Miwa Takahama preguntó si se había tomado una decisión para la primera versión, ya que Beneficios usaba FAC y se había discutido dirigir el flujo a la recuperación de cuenta. Rudolfo Borges Oliveira aclaró que hay una discusión abierta sobre la posibilidad de permitir la alteración de la reclamación después del inicio de sesión, lo que podría eliminar la necesidad de la pantalla FAC, pero también señaló que la pantalla de datos probablemente tendrá que existir.
  - **Confusión sobre la Implementación de la Pantalla de Datos Adicionales**: Erika Miwa Takahama expresó confusión sobre si se debe implementar una pantalla de datos (que parecía ser un formulario de Beneficios) dentro del componente OTP, ya que el cambio de nombre no encaja en el flujo de OTP (One-Time Password). Rudolfo Borges Oliveira estuvo de acuerdo en que la alteración de nombre no es parte de OTP y que la pantalla es más similar a un componente de datos adicionales. Finalmente, Erika Miwa Takahama decidió esperar antes de agregar la pantalla a Figma, ya que todavía hay discusiones en curso sobre el tema.

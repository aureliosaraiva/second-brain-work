# ð Las notas  

 may 18, 2026

## SALA 31 AI Factory - Software development

Invitado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Sone \[Fabio Sonehara\]](mailto:fabio.sonehara@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com)

Archivos adjuntos [SALA 31 AI Factory - Software development](https://calendar.google.com/calendar/event?eid=NDQ0dHBzcDlzNm5tN3A3cDhxdWIxcGdyNWsgcmljYXJkby5mb3JjYW5vQGNyZWRpdGFzLmNvbQ)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/1vpMxxEUgbGy-ctoi5trmWDlQ7R7S-dME7USEH3dgeHI/edit?usp=drive_web&tab=t.ulz1fyzdzz51) 

  
  

### Resumen

Revisión técnica de procesos para la estandarización mediante Harness y automatización con comandos de agentes especializados.  
  
**Configuración técnica de Harness**  
La implementación de Harness requiere ejecutar un comando específico para generar 10 archivos canónicos por repositorio en Python.  
  
**Estandarización y arquitectura**  
Se integran los Registros de Decisiones de Arquitectura en el flujo. Los proyectos desnormalizados requieren refactorización antes de adoptar el nuevo estándar.  
  
**Automatización mediante agentes**  
El flujo de trabajo se divide en 5 etapas optimizadas mediante comandos para historias, errores y diseño. Los agentes definen requisitos y contratos de integración.

  

*Califica este resumen:* [Útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) o [Poco útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)

  
  

### Próximos pasos

  - \[El grupo\] Ajustar Repositorios: Integrar la estructura de documentos canónicos y el ADR a los repositorios de módulos template. Asegurar que sigan los estándares definidos para nuevos proyectos.

  
  

### Detalles

  - **Agenda y resumen de la pipeline**: Sone (Fabio Sonehara) presentó la agenda de la reunión, la cual incluye una revisión de la pipeline en operación, las métricas actuales, el kit de inicio, el plan sobre el uso de Figma y los aprendizajes para los próximos pasos. Se detalló que para que cualquier equipo utilice la herramienta Harness, deben ejecutar el comando \`barra ai complex\` en sus repositorios para generar 10 archivos canónicos por repositorio: dos archivos de contexto y ocho documentos canónicos, siendo Python el lenguaje soportado actualmente ([00:00:00](https://docs.google.com/document/d/1vpMxxEUgbGy-ctoi5trmWDlQ7R7S-dME7USEH3dgeHI/edit?ouid=108913238464406425154#heading=h.3haevtla4q3e)).
  - **Estandarización de repositorios y documentación de arquitectura**: Sone (Fabio Sonehara) explicó que el proceso genera artefactos esenciales para iniciar el trabajo en cada repositorio. Se discutió la integración de los Registros de Decisiones de Arquitectura (ADR) dentro de este flujo. Se aclaró que, si un proyecto está desnormalizado, debe someterse a una refactorización antes de la implementación del estándar, aunque los nuevos proyectos o aquellos que utilicen repositorios de plantillas base deberían seguir esta estructura organizada desde su creación ([00:07:07](https://docs.google.com/document/d/1vpMxxEUgbGy-ctoi5trmWDlQ7R7S-dME7USEH3dgeHI/edit?ouid=108913238464406425154#heading=h.yxpnctxz6zjc)).
  - **Etapas del flujo de trabajo**: Sone (Fabio Sonehara) describió las cinco etapas que componen el flujo de trabajo: descubrimiento e investigación, refinamiento, implementación con pruebas, validación de calidad y entrega del requerimiento (PR). Para gestionar este proceso, se utilizan los comandos \`barra spike\` o \`barra e\` para desglosar el trabajo en historias, utilizando agentes de investigador o planificador para facilitar la ejecución ([00:09:34](https://docs.google.com/document/d/1vpMxxEUgbGy-ctoi5trmWDlQ7R7S-dME7USEH3dgeHI/edit?ouid=108913238464406425154#heading=h.5wwsos48f5dl)).
  - **Uso de comandos de agentes y especificación**: Sone (Fabio Sonehara) detalló los comandos disponibles para el desarrollo, incluyendo \`tex story\` para historias completas, \`bug\` y \`design\` para frontend y técnico. Al utilizar estos comandos, los agentes, como el agente de especificación, actúan para definir requisitos obligatorios y flexibles, desafiar hipótesis y mapear contratos de integración, utilizando una estructura base de conectores para asegurar la calidad ([00:09:34](https://docs.google.com/document/d/1vpMxxEUgbGy-ctoi5trmWDlQ7R7S-dME7USEH3dgeHI/edit?ouid=108913238464406425154#heading=h.5wwsos48f5dl)).

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7dayfikcQk1MsZNfuqIjDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.**  
*

# ð Transcripción*  
*

 18 may 2026

## SALA 31 AI Factory - Software development - Transcripción

### 00:00:00

   
**Sone \[Fabio Sonehara\]:** prédio assim garamos Chicos, bem legal. para conseguir identificar e só quer fazer esse integrado num único fronte e afin para facentar esse processo para estamos todos o sí no Vamos, vamos. Boa tarde a todos aqui só para dizer que o time como desenvolvedor ser a nossa agenda. Vamos falar un pouquinho sobre a pipeline que está em operaqu nossas métricas, o starter kit, o plano de falar sobre o tema de Figma, os aprendizados que queremos levar para o Hendes y próximos passos. Bom, primeiro falar un pouquinho da pipeline, de como está funcionando. Basicamente quando qualquer squad nova for rodar o nosso harness, eles precisam rodar em todos os repositórios dele esse comando que chama barra ai complex que basicamente gerar 10 arquivos canônicos por repositório e aí isso só roda uma vez e destrava todo o resto, aquí a gente trouxe um pouquinho mais de basicamente ele gera dois arquivos de contexto, um agro cloud. e oito documentos canônicos, cada uno com seu propó linguagem python que a gente suporta moment inferior assim não confiável talvez talvez prepar Mas pelo que o Alex comentó que mesmo assim entende que ser un problema ser teste grande a princípio  
   
 

### 00:07:07

   
**Sone \[Fabio Sonehara\]:** funcionando es para cada repoos que son los artefactos que los van a a servir para poder comenzar a traballar sobre y y cómo hay un proceso de cría do antefatos que ya le repositorio que son agents contestal No entiendo para operasente sobre repo, no cloud que cloud eh esse md porque o mdrão de mercado, né? que traduce. Okay. Y luego resto es un poco a configurar proyecto, ¿no? Proyecto architecture guidelines. Vamos aquele ADR a memória da arquitetura entraria aquí como cai nacional aqui. Sim. Só que aquí está lendo o padrão do projeto. Se o projeto tiver tiver desnormalizado, por exemplo, por que a gente tem como padristrado como dealidad no pegar que juntar essas informações. Então se tiver pronto ele entraria aqui como caixinha também para um mdo. Não necessariamente, então precisa ser primero ser feito refactorado y después solar certo si fuera un proyecto novo completamente decidido porque entiendo aquí estamos aproveitando un repor de informasado proyecto arquitectura, estamos abstrayendo toda esa informado en estos ocho documentos canónicos para que os puedan operar así fuera un repo de explicado todos debería  
   
 

### 00:09:34

   
**Sone \[Fabio Sonehara\]:** igual debería partir ADRs o intentía definido project overview no que queremos pase en ese proyecto luego ADR para entender a gente tem repositórios que son templates para gerar outros projetos então muito provavelmente os repositórios de módulos template teria uma base dessa dessa estrutura aí já organizada já seguind os padrões també hoje não tem assim precisamos ajuste aí. OK. Boa de novo, só para referir eh passar que esse esse compas uma vez, né? E aí entra na própria pipeline que a gente chegou a mostrar útima de maneira mais marca, comparando antes, depois agora entrando realmente no detal de como funciona. Bom, a gente ainda continua quebrando cinco macas, né? Então, discover, investigar, anticodar, refinamento, tpec formal e testável, o build implementar com teste primeiro, palet gate, validar qualidade de padres e a entrega PR do padritas. Então, como nós utilizamos, como deve estar utilizando entug para comear ele utilizar um dos comandos que barra spike ou barra e aquí eh o refinamento do da da spike ou vai quebrar em histórias de maneira máxima. Aqui esses comandos v utilizar esses dois agentes spike investigador ou planner, tá? E aí roda e aí tem a gente embaixo deles a gente usa esse artefato aqui spik. E aproveitei de como estrutura base todos os conectores que nós utilizamos beleza? Então assim, utilizando esses dois comandos, avaliar o output, ver se pode partir pro refinamento da da história ou da spike geral. entendendo que validado aí pode rodar uma desses um desses quatro. Então temos tex story, que história bem mais completa, né? Tem bug, design que voltado para frontend e técnic e ado técnico, né? E aí cuando utiliza um desses comandos, alguns utilizos menos, mas de maneira gerales v utilizar pelo menos pilar de refinamento, esses agentes vai ter agente spec que vai especificar o que obrigatório, que pode ser flexível desafiar algumas hipóteses, mapear contratos de integra Yes.  
   
 

### La transcripción finalizó después de 00:12:02

  

*Esta transcripción editable se ha generado por ordenador y puede contener errores. Los usuarios también pueden cambiar el texto después de que se haya gene
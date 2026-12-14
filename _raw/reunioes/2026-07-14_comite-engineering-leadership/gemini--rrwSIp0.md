# **ð Las notas**  

 jul 14, 2026

## **Comitê Engineering Leadership**

Invitado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com)

Archivos adjuntos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA3MTRUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/19oFh-mnLOZ2muO7fNh5pLESBwQE4Xk6Kq7Q-rrwSIp0/edit?usp=drive_web&tab=t.wp9l3cx5w88u) [Notas de Gemini (Portugués)](https://docs.google.com/document/d/1JYZoPAKc1wJzmBfeUKQYhVjExkQboqlFAkjp8rW4FWM/edit?usp=meet_tnfm_email) 

  
  

### **Resumen**

La reunión analizó el recorrido web y la integración de agentes mediante una nueva ventana emergente técnica.  
  
**Priorización del recorrido web**  
El enfoque principal se centró exclusivamente en el recorrido web omitiendo el formulario de clientes potenciales para optimizar el tiempo.  
  
**Agentes de originación conversacionales**  
La integración de agentes conversacionales presentó desafíos en el escritorio debido a la dificultad de redirigir usuarios hacia aplicaciones externas.  
  
**Ventana emergente técnica implementada**  
Se decidió implementar una ventana emergente en el escritorio para la gestión de agentes utilizando la infraestructura del backend existente.

  
  

### **Detalles**

  - **Discusión sobre Lead Form frente a Web Journey**: Eduardo Maçan sugirió la posibilidad de omitir la sección del formulario de clientes potenciales (Lead Form) para avanzar con la reunión, siempre que esta se condujera de manera eficiente. Thiago Goncalves aclaró que la intención original al inicio de la jornada era centrarse específicamente en el recorrido web (Web Journey), aunque observaron que la conversación había derivado hacia otros temas.
  - **Integración de agentes conversacionales en la originación**: Eduardo Maçan planteó la necesidad de integrar agentes conversacionales durante el proceso de originación. Aunque se discutió la opción de dirigir al cliente hacia WhatsApp, Eduardo Maçan señaló que implementar esta transición en un entorno de escritorio no resulta una tarea trivial para los usuarios.
  - **Propuesta de implementación técnica de interfaz**: Como alternativa para optimizar la experiencia en escritorio, Eduardo Maçan propuso la implementación de una pequeña ventana emergente (pop-up) en la esquina de la pantalla. Respecto a la infraestructura técnica, Eduardo Maçan confirmó que el backend para gestionar esta ventana sería el mismo que el utilizado para la integración general de los agentes ([00:01:12](https://docs.google.com/document/d/19oFh-mnLOZ2muO7fNh5pLESBwQE4Xk6Kq7Q-rrwSIp0/edit?ouid=108913238464406425154#heading=h.bmquqhaseb9b)).
  - **Bienvenida e incorporación de participantes**: Fabricia Doria se unió a la reunión, saludando a los demás asistentes y notando que tanto Thiago Goncalves, Eduardo Maçan como Ana Lucia se encontraban en un momento de reflexión ([00:01:12](https://docs.google.com/document/d/19oFh-mnLOZ2muO7fNh5pLESBwQE4Xk6Kq7Q-rrwSIp0/edit?ouid=108913238464406425154#heading=h.bmquqhaseb9b)).

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=cYXEkpUXBnNE0N8iKkOVDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.****  
***

# **ð Transcripción***  
*

 jul 14, 2026

## **Comitê Engineering Leadership - Transcripción**

### **00:00:00**

  

**Thiago Goncalves:** de forme, enfim.

**Aurelio Saraiva:** E aí,

**Thiago Goncalves:** E aí,

**Aurelio Saraiva:** gente?

**Thiago Goncalves:** beleza?

**Eduardo Maçan:** até acho que assim dá para eh se for bem conduzida parte, dá para pular a parte do lead for,

**Thiago Goncalves:** É, não, com certeza.

**Eduardo Maçan:** mas não é sobre lead

**Thiago Goncalves:** Na verdade, tipo, o que eu tinha entendido lá no começo da jornada era para era para ter um foco mais na jornada web mesmo lá na gente tendo aquelas primeiras discussões. Aí depois que que eu vi que virando mais por conversa n coisas.

**Eduardo Maçan:** É uma uma coisa que a gente estava conversando em outro fórum ali, né? eh mais sobre a integração do do dos agentes conversacionais na originação do que do que nisso, mas acho que similar é um mix, né? Na verdade, a gente até tava falando de que você pode usar o agente no no WhatsApp e uma primeira implementação durante a originação poderia ser direcionar o cliente pro WhatsApp, mas você poderia abrir um popupzinho ali na no cantinho da da tela dele, o que funcionaria muito bem no desktop. E jogar pro WhatsApp no desktop não é uma coisa tão trivial.

  
  

### **00:01:12**

  

**Thiago Goncalves:** Mhm.

**Eduardo Maçan:** E esse o backend dessa janelinha seria o mesmo inteligas coisas na hora de integrar Ne.

**Thiago Goncalves:** con

**Fabricia Doria:** Oi pessoal, boa tarde. Tudo bem?

**Ana Lucia:** Tarde. Sí.

**Fabricia Doria:** Qual situação? Nossa, as caras pensativas.

  
  

### **La transcripción finalizó después de 00:01:52**

  

*Esta transcripción editable se generó por computadora y puede contener errores. Los usuarios también pueden cambiar el texto después de que se 
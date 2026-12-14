# **ð Observações**  

 out. 13, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Murillo Sampaio Leite](mailto:murillo.leite@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjEwMTNUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?usp=drive_web&tab=t.ehdgbxm5ns7g) 

  
  

### **Resumo**

Transição da plataforma com refatoração estrutural e alinhamento de cronograma.  
  
**Transição da Plataforma**  
Alinhamento da condução temporária da plataforma até sua estrutura definitiva.  
  
**Refatoração e Repositório**  
Criação de repositório separado para refatoração e migração manual de evoluções.  
  
**Arquitetura e Cronograma**  
Organização de pacotes via LangGraph com entrega prevista para o dia 16.

  
  

### **Decisões**

## **Alinhada**

  - **Passagem temporária da plataforma** A plataforma terá uma condução temporária até sua acomodação definitiva na estrutura de corporate tooling sob a responsabilidade de Mocelin.
  - **Refatoração em repositório separado** A equipe adotou a refatoração da estrutura de agentes em um repositório separado para permitir a entrada de outros times sem impactar o ambiente de produção de collections.
  - **Uso do LangGraph na arquitetura** A arquitetura utilizará o LangGraph para coordenar e executar o fluxo de negócios dos agentes.
  - **Estratégia de suporte e publicação de agentes** O time de suporte gerenciará o núcleo da aplicação de forma agnóstica, enquanto as engenharias farão o upload de seus próprios agentes dentro da estrutura.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin\] Migrar código: Migrar o código desenvolvido pelo Mateus para o novo repositório da estrutura de agentes.
  - \[Henrique Luiz Sousa, Gabriel Mocelin\] Migrar Collections: Migrar as funcionalidades de Collections para a nova estrutura de agentes.
  - \[Lucas Souza\] Comunicar atraso: Comunicar qualquer atraso na entrega prevista para o dia 16 através do canal do time.

  
  

### **Detalhes**

  - **Alinhamento sobre a Transição da Plataforma**: Eduardo Maçan inicia a reunião com o objetivo de alinhar a condução e a passagem temporária da plataforma até que ela alcance seu destino definitivo na estrutura de corporate tooling sob a responsabilidade de Gabriel Mocelin. Henrique Luiz Sousa participa representando o time de core components para integrar o catálogo e tornar a plataforma agnóstica. Diante da ausência de Igor, marcado como indisponível, a equipe avança no alinhamento necessário para garantir a continuidade do trabalho ([00:00:26](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.io4hbp1av43k)).
  - **Refatoração da Estruturação e Repositório Separado**: Seguindo as orientações de Aurélio definidas em reuniões presenciais, Henrique Luiz Sousa explica que a prioridade atual é a refatoração da estrutura de agentes para viabilizar a entrada de outros times. Um repositório separado foi criado para evitar impactos no que o time de collections já utiliza em produção ([00:04:03](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.c1isn6p4hwgx)). Gabriel Mocelin aponta que um commit específico foi clonado, o que exigirá a migração manual (cópia e colagem) das evoluções recentes feitas por Mateus Teixeira Castro (cerca de 15 itens), visando minimizar o tempo de inatividade. A expectativa é iniciar a migração dos componentes centrais e de collections a partir da próxima semana ([00:05:12](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.mv7cfev9swmy)).
  - **Arquitetura de Pacotes e Utilização do LangGraph**: Henrique Luiz Sousa detalha que a mudança estrutural consiste na organização de pacotes para comportar todas as habilidades por contexto. A coordenação dos processos utilizará o LangGraph, conforme reforçado por Gabriel Mocelin, que compara a arquitetura à utilizada no backoffice, mantendo os elementos separados em pacotes ([00:07:17](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.ank7rn65soyt)). O suporte central da aplicação, agnóstico aos contextos, será mantido pela equipe de suporte, permitindo que as engenharias implementem seus agentes de forma independente ([00:08:08](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.ytk1hb2sja5)).
  - **Cronograma de Entrega e Impacto de Férias no Suporte**: Lucas Souza repassa a data-alvo de entrega para o dia 16 (sexta-feira), pontuando que eventuais desvios serão comunicados pelo canal ([00:08:08](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.ytk1hb2sja5)). Henrique Luiz Sousa alerta que Samuel iniciou um período de duas semanas de férias, deixando temporariamente apenas Gabriel Mocelin no time de core components, o que poderá gerar atrasos pontuais em chamados devido à priorização do desenvolvimento dos agentes. Gabriel Mocelin ratifica que um pequeno ajuste no prazo de sexta-feira já está alinhado com Igor, mantendo o foco integral na conclusão da entrega ([00:09:31](https://docs.google.com/document/d/17cI_EgOBH8urX_CRFDDT0LzdiUR0u5I5_sBsSv8KqxU/edit?ouid=108913238464406425154#heading=h.79xq97a0kiyv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Ek0kkQ082npGBaFtb9OgDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 13, 2026

## **KTLO Agent Platform - Transcrição**

### **00:00:26**

  

**Gabriel Mocelin:** Bom dia, Ja.

**Mateus Teixeira Castro:** Opa, bom dia.

**Eduardo Maçan:** E aí,

**Gabriel Mocelin:** Маس

**Eduardo Maçan:** Marcelinho, bom dia. Bom dia, Mateus.

**Mateus Teixeira Castro:** Bom dia. Bom dia,

**Gabriel Mocelin:** Igor, quem tá puxando assim para apoio ele não vai ver.

**Eduardo Maçan:** Vai, el negó

**Gabriel Mocelin:** Ele colocou como mayb, né? Vamos ver. Mas tá out of office, talvez, sei lá. Saí, precisava sair e fazer alguma coisa e não sabia se ia chegar a tempo.

**Eduardo Maçan:** É bom, como não temos. Ah, tá, tá. O Henrique tá tá convidado,

**Gabriel Mocelin:** Uhum.

**Eduardo Maçan:** Aurélio e ele que falaram que não. Rafael também tá. É porque acho que o a aqui a gente só tem metade da quer dizer, a gente tem 2/3, né, do dos 3/3 necessários ali. Eu não tô com detalhes também ali do do time de cataló de de cor components, que é que o Henrique que representaria bem,

**Gabriel Mocelin:** อือ

**Eduardo Maçan:** mas eu entendo que aqui é um alinhamento pra gente falar dessa.

  
  

### **00:02:34**

  

**Eduardo Maçan:** O Lucas, o Lucas tem esse cont esse alinhamento pra gente fazer essa passagem de de bastão e ali a

**Gabriel Mocelin:** А

**Eduardo Maçan:** condução da plataforma até ela chegar no lugar definitivo dela, né? Так. Mais um checkpoint, pelo que eu entendi. E aí, Henrique? Falei de você três vezes seu nome, sem apareceu.

**Henrique Luiz Sousa:** apareci, fuiado aqui. Bien,

**Eduardo Maçan:** É, bom dia. É que eu que a gente tava falando aqui que o Igor puxou e não e disse que tá meio tá may ali, né? não sei se vem ou não. Aí eu entendi que isso daqui seria o tema da nossa passagem eh temporária ali até a plataforma chegar no destino dela e, enfim, o que a gente precisa fazer, alinhar aqui nesses para esse trabalho ter continuidade, né, que é basicamente o a a gente ia fazer o o trabalho de catóol ali do

**Henrique Luiz Sousa:** Угуm.

**Eduardo Maçan:** dos times do time do Henrique. eh ter um lugar onde morar dentro dessa plataforma. Com isso, a gente estaria avançando um pouco a discussão de torná-la não específica e aí isso uma meio que com prazo de validade até o Mocelin e ali assumir a a plataforma dentro da estrutura de corporate tooling.

  
  

### **00:04:03**

  

**Eduardo Maçan:** Eh, esse é o meu entendimento do acordo.

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** E aí a gente só precisaria operacionalizar agora. E onde que a gente está nesse momento?

**Henrique Luiz Sousa:** Uhum. Boa. Eh, a gente teve na na semana passada ali no final do Imperson, uma agenda com o Aurélio, onde a gente tinha ali algumas a a sugestão dele, né, de como que a gente estrutura essa aplicação para permitir que outros times embarquem também. E e aí a gente definiu ali que o primeiro passo,

**Gabriel Mocelin:** Ja.

**Henrique Luiz Sousa:** então, que nós faríamos era a refatoração, né, do dessa da estrutura de agentes para organizar as coisas de uma maneira que fosse viável que os outros times entrem também. Então, a gente tá bastante focado nisso agora. Então, a a eh estamos trabalhando para concluir nessa semana, né, como como Vzer aí a essa reestruturação, né, do projeto. E aí a gente criou um repositório eh separado para não afetar o que o pessoal lá de collections eh já utiliza, né, o que já tá em em produção.

  
  

### **00:05:12**

  

**Henrique Luiz Sousa:** E nesse repositório separado a gente já tá desenhando ali essa nova estrutura. Estamos estamos focados ali em provisionar ambiente também, né? O Melin tá atuando junto com o Gabriel aí nessa nessa demanda.

**Eduardo Maçan:** Era

**Henrique Luiz Sousa:** E bom, mas enfim, é isso. Eh, essa uma vez que a gente fecha essa estruturação aí, a partir da semana que vem a gente já tá com a expectativa de trazer as coisas de de core components para dentro e precisa também migrar as de collection, né?

**Eduardo Maçan:** minha pergunta.

**Gabriel Mocelin:** Exato.

**Eduardo Maçan:** Okay. Eh, porque assim, se a gente tá fazendo uma coisa separada de collections, a gente depois vai ter que eh vai ter que migrar é assim mesmo? A gente teria como fazer a modificação no que Collections fez e integrar direto lá

**Gabriel Mocelin:** É, é o, a gente clonou em um certo momento, então a gente pegou um comite específico e clonou o repositório. E eu até tô olhando aqui o que o Mateus tá subindo após isso, que é uma coisa que a gente vai ter que migrar.

  
  

### **00:06:12**

  

**Gabriel Mocelin:** Então vai ser um contrtrol C, conttrol V de código do que o Mateus tá evoluindo. Eh, aí estratégia mesmo vai ter o mínimo de down time ali, eh, nessa migração, porque se a gente começar a se mexer ali na estrutura, eh, o buraco ia ser um pouco mais embaixo. Por isso a gente apartou, né? O Aurélio sugeriu que a gente apartasse em um em um repositório separado e depois o que o Mateus evoluir, a gente traz em seguida. Mas não deve ter tanta coisa. O Mateus só subiu uns 15s, mas coisa pouca por enquanto, né? Mas é tranquilo isso aí.

**Mateus Teixeira Castro:** Que isso, pô?

**Gabriel Mocelin:** A gente consegue puxar.

**Eduardo Maçan:** E alguma alguma mudança radical aí ou sei lá, digna de nota, pelo menos na na arquitetura do agente? E acho que a gente tava conversando sobre isso, Henrique, mas eh sobre o os caminhos para essa primeiro para ele poder hospedar todas as skills que os outros times estão fazendo, inclusive o nosso, e depois para ele ser uma coisa independente, né?

  
  

### **00:07:17**

  

**Henrique Luiz Sousa:** Uhum.

**Eduardo Maçan:** Isso já tudo alinhado.

**Henrique Luiz Sousa:** É, eu acho que o o radical ali é a é é é mais a organização de pacotes mesmo, né, que que tá sendo feita. Mas uma vez que essa reorganização seja concluída, a gente vai conseguir comportar todas as skills ali por contexto, né?

**Eduardo Maçan:** E aí a gente vai usar o Lengflow para para coordenar e fazer o o loop do negócio.

**Henrique Luiz Sousa:** É o L graph,

**Eduardo Maçan:** Ah, desculpa,

**Henrique Luiz Sousa:** né?

**Eduardo Maçan:** Lraph. É,

**Henrique Luiz Sousa:** É,

**Eduardo Maçan:** é,

**Gabriel Mocelin:** É isso.

**Eduardo Maçan:** eles botaram leng em tudo nesse negócio aí, de vez em quando.

**Gabriel Mocelin:** É leng field, Leng graph, L flow. Eh, complexo.

**Eduardo Maçan:** Não,

**Gabriel Mocelin:** Eh,

**Eduardo Maçan:** mas eu eu pensei em um, falei outro.

**Gabriel Mocelin:** se de qualquer forma,

**Henrique Luiz Sousa:** eh.

**Gabriel Mocelin:** mas a estratégia da arquitetura mesmo é muito similar ao que a gente fez lá com o backoffice, eh, com a com a criação do backoffice. Então, tá tudo separado para pacotes e e tudo mais.

  
  

### **00:08:08**

  

**Gabriel Mocelin:** A ideia é que a gente, que o time aqui de suporte fique com o suporte do core da aplicação, do que é efetivamente eh agnóstico aos contextos e ferramentas dos agentes e as engenharias consigam subir seus agentes ali dentro. Essa é a estratégia.

**Eduardo Maçan:** Beleza. Mandando uma mensagem aqui pro Igor, apesar dele tá parece que tá desligado ali.

**Lucas Souza:** Ele mandou uma mensagem pro time de produto de manhã falando que hoje ele ia tá off.

**Eduardo Maçan:** Ah, então deve ter tido alguma alguma

**Lucas Souza:** e algum imprevisto, mas a ideia que ele tinha passado pra gente era isso mesmo, é ser um touch point para ver como que tá, se tem algum alguma previsão de impacto ali no nas estimativas. A gente tá trabalhando inicialmente com o target date do dia 16, que é sexta-feira, mas a gente vai avisando vocês do andanse se vai rolar dia 16 meses ou se vai precisar de um diazinho a mais ou outro. A gente vai comunicando pelo canal.

**Eduardo Maçan:** Boa. Alguma preocupação, alguma coisa que eu pudesse ajudar vocês em algum ponto ou estamos por enquanto tudo, como disse uma placa num posto de gasolina lá na na minha cidadezinha uns anos atrás, tudo sobre controle.

  
  

### **00:09:31**

  

**Lucas Souza:** controle.

**Henrique Luiz Sousa:** É, só tem um ponto assim de de alerta aqui que eh em Core Components a gente tá só com o Gabriel, né? O Samuel começou as férias agora essa semana.

**Eduardo Maçan:** M.

**Henrique Luiz Sousa:** E aí a gente vai eh a gente tá priorizando, né, o desenvolvimento do agente. Pode ser que algum chamado, alguma coisa ali deê uma atrasada, alguém deu uma algum grito aí, né? Mas a gente vai tentar equilibrar para atender os chamados e e não prejudicar a entrega.

**Eduardo Maçan:** Quanto tempo de férias ficar fora?

**Henrique Luiz Sousa:** São duas semanas.

**Eduardo Maçan:** Tá bom. Tá dentro do Se fosse três, eu ia falar, aproveitar para dar o recado. Vamos tentar combinar de tentar fazer em em férias de 15 ou 10, né? E mas beleza, tranquilo.

**Henrique Luiz Sousa:** Boas.

**Gabriel Mocelin:** Bom, mas a gente vai sair do do outro lado, assim, talvez escape aqui o prazo de sexta-feira, mas é uma coisa já alinhada com com o Igor, assim, por conta das férias e e do parttime ali na no desenvolvimento ali por parte do Gabriel, mas eu tô 100% focado aqui em resolver isso.

  
  

### **00:10:37**

  

**Eduardo Maçan:** Beleza.

**Gabriel Mocelin:** Fechando a agenda.

**Eduardo Maçan:** E só para e só para não deixar a história contada pela metade, na minha cidadezinha uma vez o posto de gasolina acho que foi vendido, né? E eles botaram uma faixa tecido branco escrito em letras vermelhas sobre nova direção, tipo sobre a direção, né?

**Lucas Souza:** Perfeito, perfeito.

**Eduardo Maçan:** Aí aí o pessoal pegou assim e pintou e pintou de branco em

**Lucas Souza:** Manteve o padrão, né?

**Eduardo Maçan:** cima da do R. E aí ficou rosinha. Já dava para ler ainda. Nós estamos sob nova direção. Mas ficou ali. Eu nunca esqueci isso, cara. Eu ri. Eu rolei de ri quando vi a placa. Estamos sob nova direção, mas pintada.

**Lucas Souza:** Quem manda é o povo.

**Eduardo Maçan:** Ah, gente, vamos lá, então. Então, acho que da minha parte era isso. Se vocês estão alinhados ali, vamos que vamos mergulhar no problema aí e e sair com a solução do outro lado. Valeu,

**Henrique Luiz Sousa:** Boa.

**Eduardo Maçan:** gente.

**Lucas Souza:** Show.

**Gabriel Mocelin:** Perfeito. Valeu, gente.

**Mateus Teixeira Castro:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:11:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
---
title: Reunião de Alinhamento - Mercado de Capitais e Fundos ‣
date: 2026-06-02
datetime_madrid: "2026-06-02 13:57"
datetime_brt: "2026-06-02 08:57"
source: notion-meeting-notes
notion_page_id: 373ed3be185b80f298b7edc16a2ff158
notion_url: "https://app.notion.com/p/373ed3be185b80f298b7edc16a2ff158"
series: Avulsa
type: Alinhamento
language: PT
topics: [Funding & Fundos, Kanastra, Arquitetura, Backoffice]
people: [Fabio]
has_summary: true
has_transcript: true
transcript_words: 1070
raw: _raw/reunioes/2026-06-02_reuniao-de-alinhamento-mercado-de-capitais-e-fundos/notion-6a2ff158.md
raw_id: reu-2026-06-02-reuniao-de-alinhamento-mercado-de-capita
---

# Reunião de Alinhamento - Mercado de Capitais e Fundos ‣

## Resumo

### Tarefas
- [ ] Fabio criar canal no Slack e compartilhar notas da reunião
- [ ] Mapear todos os domínios e criar diagramas de fluxo e narrativas completas explicando como as partes se relacionam
- [ ] Incluir alguém de controladoria (Karina ou Kaiki) no grupo de trabalho
- [ ] Aurelio participar das reuniões para garantir que a arquitetura seja redefinida adequadamente
- [ ] Definir os domínios de mercado de capitais (despesas, PDD, cobrança, fundos) na arquitetura
### Progresso
- Já existe documentação detalhada de atividades, prazos, erros e processos
- Claudio tem bastante contexto sobre as operações
- Estrutura atual de fundos:
	- Angata está operando com a empresa em alguns fundos
	- Fundo com Alimini está ativo
	- Fundo com Apex vai encerrar em alguns meses
	- Fundo com Daycoval apresenta grande desafio mas com pouco volume
### Bloqueios
- **Falta de definição de domínios na arquitetura**: Os domínios de mercado de capitais, fundos, despesas, PDD e cobrança não estão criados na arquitetura atual, o que impede modernização e gera funcionamento como empresa tradicional
- **Informações esparsas e não consolidadas**: Várias partes do negócio estão em lugares separados, dificultando visão completa
- **Problema de recursos humanos**: Tiago é o único ponto de contato (single point of contact) com ajuda de Maíra, concentrando todas as operações, erros e correções em uma única pessoa
- **Processos lentos de correção de erros**: Demora 2 dias para entender onde estava o erro em batimentos internos
- **Conciliação atrasada**: 2 milhões de carteira estão sem conciliação há 5 dias porque Tiago teve que parar para fazer outra tarefa
- **Falta de coerência de informação**: Quando informações não estão coerentes entre diferentes entidades, ocorrem erros que exigem muitas pessoas para corrigir ao invés de atacar a causa
- **Complexidade da operação com Canastra**: Operação é mais complexa devido aos warehouses e camadas de fundos de gestão sobrepostas
- **Falta de processo estruturado**: Não há processo claro para checar e corrigir erros rapidamente, mesmo que APIs sejam implementadas
- **Falta de visualização completa**: Equipe não consegue visualizar o funcionamento completo do fluxo, necessitando de diagramas e narrativas mais visuais

## Transcrição

¿Cuáles son los dominios que entran aquí? ¿Un dominio de despesas, de PDD, de cobranza, de dónde están los fondos? Hay varias cosas que se conectan, pero que están en lugares separados y esparsos y eso no nos ayuda a estar todo bien consolidado. Piense en grande aquí este negocio.
No es sólo resolver un problema específico, sino tener una estructura más adecuada. Hoy tenemos a Angata y a otros jugadores distintos. Angata está con nosotros en algunos fondos. En un fondo con Alimini, hay un fondo con Apex que se va a morir, yo ni lo atacaría. Literalmente se va a morir en unos meses.
y el otro que es con Daycoval, ahí tendréis un gran desafío, pero con poco fondo con Daycoval. Disculpa Aurelio, voy a leer ahí enfrente. para me involucrar en otras reuniones también que no sea solo...
sobre el asunto técnico, porque necesitas tener una visión completa del funcionamiento del Flux para poder hacer esto reflejado en la tecnología. Entonces podemos acabar perdiendo información si nos quedamos en un contexto muy específico de tecnología.
con muchas dependencias en tecnología, finanzas, controladoría, etcétera, se necesita tener narrativas completas, textos que expliquen el proceso completo y diagramas de fluxos. para que identifiquen los diferentes dominios. Me parece que estamos tocando el mercado de capitales con una empresa un poco más tradicional en ese sentido. Hay que modernizar la tecnología del mercado de capitales de uno solo lado también.
Podemos exigirle a Turma que haga un negocio contra el mando de archivos SCB para resolver el problema contra la duría, explicando cuáles son las facturas, pagando la factura sin preaviso. Tiene una coherencia en el sistema, que me parece que nos está faltando, en parte porque la gente no está consiguiendo visualizarlo todo. Entonces hay ese trabajo, Fabio, de mapearlo todo y ver cómo se relacionan las partes, me parece que es importante.
Diagrama y narrativa. ¿Hace sentido? Sí, hace sentido. Y ya tenemos una buena parte lista. Incluso, después, Aurelio, puedo pasar con contexto. Mi Claudio aquí ya tiene bastante contexto. Puedo pasar a todos, pero tal vez haya una parte más visual que esté faltando para entender. Pero detallamiento, actividad, actividad, qué hacemos, cuánto tiempo lleva, dónde están las dos, dónde están los errores, esto ya lo tenemos bastante detallado.
En la dinámica específica con Canastra, la operación con ellos es más nerviosa porque tienen los warehouses y encima de los warehouses se colocan las camadas de fondos que son de gestión. Entonces, una cosa da palo en todo y para todo. Una cosa que no tocamos hoy y que no cobré, porque prefiero ver el mapeamiento completo antes, es el tema de las personas. Sólo Tiago, que está allí, estaba en esa reunión, él es el single point of contact con la ayuda de una niña, que es Maíra.
Todo lo que explota, todo lo que da pal, y esa cosa del trial and error, tiene que checar, intenta ceder, no dio cierto, vuelve, soltó la cuota. Nosotros aquí tomamos el error con los batimientos internos, les avisamos. Puta, no vimos, vamos a entender, lleva dos días para ver dónde estaba el error.
Todas estas cosas están en aquel único chico. Él incluso usa algún apoyo de pocos equipos externos, pero que no están dedicados. Y él para todo lo que estaba haciendo. Estaba conciliando la cartera a parte de la sección que no fue conciliada. 2 millones.
Está ahí, hace 5 días. Porque él tuvo que parar para hacer otra cosa. Eso para acabar aquí, que tengo un poco de hard stop. Mas los ejos... El fluxo. Los ejos son un problema... Es un problema de coherencia, cuando la información no está coherente o ejo acontece, si todo estuviese coherente en las diferentes entidades.
con información real-time, no tenía errores, no tenía problemas, no hay tanta gente que quiera lanzar corpos para arrumar un problema y no atacar a causa de un problema. Creo que estamos hablando de la misma cosa. Mi punto es, la API no es la bala de plata, va a tener errores. Si no hay un proceso para chequear rápido y corregir rápido con las personas para atacar cada cosa, o los agentes, o lo que sea, ¿cuál es el proceso para eso?
El proceso de trabajo. Ellos no saben qué hay que hacer. El proceso de trabajo. Ellos no saben qué hay que hacer. supernuevas todo el tiempo y no se ve. Sí, pero perdón, disculpe, yo creo que tiene un punto previo es que ni los dominios ni los dominios están quedados a nuestro lado. Aurelio, si yo pego y pregunto ¿dónde están los dominios de mercado de capital, de fondos?
A gente no tiene eso en nuestra arquitectura. No existe eso. Entonces, de la misma manera que en algún momento descubrimos que no tenemos un archivo asociado al crédito, pero tenemos un crédito con un archivo asociado a ellos. Eso era un problema arquitectural, no había personas, había un borrower que tenía un archivo asociado a un crédito.
Cuando descubrí eso, pensé que tenía que hacer arquitectura. Ahora tomen eso y lo lleven para este lado. ¿Cuáles son los dominios que están ahí adentro? Tienen que definir. Tienen que tener una CCB. que tienen parcelas, que están en un fondo o fondo de unas despesas, de unos prestadores de servicios. Los dominios de la parada no están criados en nuestra arquitectura.
Como no están criados, por resto, todo es una empresa tradicional. ¿Por qué? Porque una empresa moderna no se puede quedar si el dominio es criado. Y por eso me interesa mucho que Aurelio se envuelva para garantir que la gente no redefine nuestra arquitectura.
caballo, puta mosca, que no redefine nuestra arquitectura, son un lado de clientes y es que tenemos también otro lado de Marketplace que son los investidores. Un abrazo ahí gente, chao, chao. Vale, muchas gracias. Fabio, Fabio, crea un grupo de, de un canal de Slack y compartió por aquí las notas de reunión y vamos ahí coordinando todo el mundo.
Yo tengo un montón también. Así que desde que estamos hoy... Si quieres, yo puedo enviarlo. Vale, entonces envíalo. Me parece que de los que estamos aquí todos, lo único que faltaría sería pegar a alguien de controladoría, que no sé si sea Karina o Kaiki. Uno, dos, dos. Para no tener muchos, que sea uno, dos, dos.
¡Un abrazo!

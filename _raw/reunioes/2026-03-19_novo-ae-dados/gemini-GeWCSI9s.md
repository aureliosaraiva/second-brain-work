# ð Observações  

 19 de mar. de 2026

## Novo AE \<\> dados

Convidados [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Cintia Soares Da Silva](mailto:cintia.soares@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Kauann Henrique De Oliveira~~](mailto:kauann.oliveira@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Mirella Rodrigues~~](mailto:mirella.rodrigues@creditas.com) [~~Ana Peres~~](mailto:ana.peres@creditas.com.br) [~~Matheus Andrade~~](mailto:matheus.andrade@creditas.com) [~~Damares Gois~~](mailto:damares.gois@creditas.com)

Anexos [Novo AE \<\> dados](https://www.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjAzMTlUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) 

Registros da reunião [Transcrição](?tab=t.1jm1hdl6rnwm) 

  

### Resumo

A discussão sobre o mapeamento de eventos da CDP e Martech identificou desalinhamento com os requisitos de marketing e padrões de nomenclatura, forçando a decisão de agendar uma reunião de acompanhamento para definir o padrão da CDP.  
  
**Eventos Desalinhados com Requisitos**  
A proposta de eventos de *backend* não está alinhada com os requisitos da CDP e do marketing, exigindo tratamento adicional e esclarecimento sobre a estrutura JSON para a conformidade com o padrão da CDP. Foi observada divergência no padrão de nomenclatura, pois a proposta não segue o formato *lower case* e carece de parâmetros obrigatórios da CDP.  
  
**Ajustes na Estrutura de Eventos**  
Preocupação foi levantada sobre o evento genérico *low application step*, mas a documentação foi atualizada para incluir o *step name* no nome do evento, resolvendo o problema de filtragem do *step* específico. A equipe precisa decidir se ajusta o padrão da CDP ou se os eventos devem ser ajustados para atender ao padrão atual da CDP.  
  
**Necessidade de Padrão e Traços**  
A definição do padrão de eventos requer a participação de Aurélio, Dani e Fabrício, levando à decisão de agendar uma reunião específica na próxima semana para definir o padrão da CDP. Foi notado que a documentação carece de eventos *Identify* para dados PII e traços do usuário, sendo necessário o envio de eventos *Track* e *Identify* em paralelo.

### Detalhes

  - **Discussão sobre o Mapeamento de Eventos da CDP e Martech**: Renan Santos iniciou a reunião solicitando uma atualização sobre o mapeamento de eventos necessário para a CDP e Martech. Marina Prevot informou que uma proposta de eventos de \*backend\* foi montada por Aurélio, mas não está alinhada com os requisitos da CDP. Também foi observado que o formato atual não funcionará para o marketing, e eles precisariam de tratamento adicional, como na Segment ([00:01:05](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.91x9o2ebb4w9)).
  - **Necessidade de Esclarecimento sobre Estrutura de Eventos**: Marina Prevot sugeriu que, se o fluxo for mantido, a equipe de marketing precisará das telas do novo fluxo para apontar quais informações são necessárias nas plataformas ([00:01:05](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.91x9o2ebb4w9)). Eles notaram que a estrutura JSON proposta por Aurélio está sendo discutida com Fabrício, pois ela não está em conformidade com o padrão da CDP ([00:03:18](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.9vviiqa4j4je)).
  - **Divergência nos Padrões de Nomenclatura e Parâmetros da CDP**: O padrão da CDP requer \*lower case\* e uma estrutura de parâmetros específica, incluindo campos obrigatórios como \*BU\*, \*Journey\*, e \*application\*, que estão faltando ou têm nomes diferentes na proposta de Aurélio ([00:03:18](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.9vviiqa4j4je)). A equipe precisa decidir se ajusta o padrão da CDP ou se os eventos devem ser ajustados para atender ao padrão atual da CDP ([00:04:21](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.xjv2j9c77uo4)).
  - **\*\*Preocupação com Eventos Genéricos de \*Step\*\*\***: Marina Prevot expressou preocupação com o evento \*low application step\* ser muito genérico. Ela e Max Barroso notaram que as plataformas de marketing, como a Braze, têm dificuldade em filtrar múltiplos parâmetros (como \*BU\* e \*step\*) em um único evento, o que complica o trabalho de segmentação ([00:04:21](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.xjv2j9c77uo4)).
  - **\*\*Atualização na Estrutura de Eventos de \*Step\*\*\***: Renan Santos e Marina Prevot observaram que a documentação foi atualizada para incluir o \*step name\* como parte do nome do evento, o que resolve o problema de filtragem do \*step\* específico para as equipes de marketing ([00:07:41](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.vbemi5hi3yba)). No entanto, ainda há uma questão sobre o uso de \*product name\* no lugar de \*BU\*, que é o padrão da CDP ([00:08:26](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.xb83kkw4o8dc)).
  - **Discussão sobre a Padronização de Nomenclaturas**: Renan Santos levantou a questão de que a proposta de Aurélio visa padronizar a nomenclatura com base na estrutura usada no novo orquestrador (LAAP) para evitar inconsistências observadas em sistemas legados. Se o \*product name\* for usado no lugar de \*BU\*, todas as configurações existentes precisariam ser alteradas, embora isso seja viável ([00:08:26](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.xb83kkw4o8dc)).
  - **Necessidade de um Padrão Agnóstico e Abrangente**: Marina Prevot destacou a importância de um padrão agnóstico que atenda a todas as BUs, já que a CDP lida com dados de todas elas. A estrutura com base na LAAP pode funcionar para Auto, Benefícios e Home, mas o futuro da Autofin e Homefin é incerto nessa nova estrutura ([00:10:05](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.pj2rk3ze0l8d)).
  - **Reunião de Acompanhamento Necessária para Definição de Padrões**: Foi concluído que a definição da estrutura de eventos não pode avançar sem a participação de Aurélio, Dani e Fabrício ([00:06:27](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.fm2hrvlxypc0)) ([00:11:56](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.en0mgm9fcca8)). Renan Santos concordou em agendar uma reunião específica na próxima semana, provavelmente na terça-feira de manhã, para definir o padrão da CDP, o que inevitavelmente levará a dois formatos rodando em paralelo durante a transição ([00:11:56](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.en0mgm9fcca8)) ([00:30:40](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.4ho3s3itmkj9)).
  - **\*\*Identificação da Necessidade de Mapeamento de Dados PII e \*Identify\*\*\***: Marina Prevot mencionou que a documentação atual não inclui eventos de \*Identify\* da Segment, que são cruciais para dados PII (como e-mail, CPF, telefone) e traços do usuário (como valor de crédito aprovado) ([00:13:48](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.o4nvkvivnfzr)). Eles usam eventos \*Identify\* para obter informações atualizadas (\*fresh\*) para o CRM ([00:14:40](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.8svcyhjys2du)).
  - **\*\*Uso de \*Identify\* e \*Track\* em Paralelo\*\***: Foi confirmado que, para muitas situações, a aplicação precisará enviar dois eventos (\*Track\* e \*Identify\*) em paralelo, pois o \*Identify\* é usado para dados do perfil da pessoa (traços) e o \*Track\* para dados do evento ([00:15:38](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.1x9l1zntntnr)). Max Barroso compartilhou que a Braze tem um recurso de "contexto" que pode mitigar a necessidade de converter tudo para atributos ([00:16:47](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.nrkhpt3fw9nq)).
  - **Dificuldades e Complexidades na Migração de Dados Legados**: A equipe de Marketing compartilha que o catálogo de atributos e eventos atual é complexo, com muitos dados vindos de origens legadas e tratamentos (\*pets\*) ([00:18:01](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.2mdl2aruxy1f)). Eles solicitaram uma lista separada de dados essenciais e complementares para a V1 e V2 do novo projeto, pois muitas réguas de CRM dependem desses dados ([00:18:53](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.snd2taanpmif)).
  - **Dependência de Dados de Outras Áreas e Cálculos de Data Science**: Victor Valar esclareceu que alguns atributos cruciais, como \*return probability\* e \*last lead status\*, são gerados por modelos de Data Science e injetados via \*ETL reverse\*, e não diretamente pela esteira da aplicação ([00:22:19](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.kjg7ru5i1u2g)). Isso indica a necessidade de mapear a responsabilidade de cada atributo, já que eles não são gerados apenas pela esteira ([00:23:21](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.hllhui3s7csy)).
  - **Definição de Próximos Passos e Prioridades**: Marina Prevot resumiu que o ideal é documentar todos os traços e eventos, suas fontes e proprietários, e se consomem do Core ([00:24:14](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.11ycutprmhzh)). Eles concordaram em focar no que é essencial para o MVP (V1) até 6 de abril, que será um teste limitado ([00:35:05](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.tu9dfgyjbwiq)). A maior parte do trabalho de CRM e \*Identify\* será focada na V2 ([00:36:17](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.rzzpfdaigkix)).
  - **Preparação da Documentação para a Reunião de Terça-feira**: Max Barroso se comprometeu a trabalhar com Vini para mapear o que é necessário para a Braze e as plataformas de marketing antes da reunião de terça ([00:37:35](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.o4ddqlju4u0g)). Eles também podem começar a testar eventos fictícios no ambiente de \*staging\* da Braze para verificar a segmentação ([00:31:52](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.nlg108o80o82)).
  - **\*\*Discussão sobre Padrões de Eventos de \*Front-end\*\*\***: A equipe discutiu se o \*front-end\* deve usar a \*Lib\* (\*event track\* ou \*segment\*) diretamente. Marina Prevot alertou que os eventos de \*front\* de Benefícios são inconsistentes e não devem ser replicados, mas o \*front-end\* não é um \*blocker\* imediato ([00:38:43](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.io7uovhrhe1)). Victor Valar reforçou a necessidade de usar a \*Lib\* porque ela atua como \*wrapper\* do Segment e é crucial para resolver o \*user ID\* ([00:42:27](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.dhllrxac1lc9)).
  - **\*\*O Papel da \*Lib\* na Resolução de \*User ID\*\*\***: Victor Valar explicou que a \*Lib\* é fundamental para a resolução do \*user ID\*, convertendo o \*personal ID\* e outros identificadores em um \*user ID\* unificado ([00:42:27](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.dhllrxac1lc9)). A equipe confirmou que o \*Person ID\* é o identificador ideal, pois a Segment agrupa pessoas, e não \*leads\* ([00:44:23](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.k9rz2fz1zt12)).
  - **\*\*Preocupação com a Coleta de Dados Incorretos no \*Front-end\*\*\***: Marina Prevot e Victor Valar concordaram que, para evitar o salvamento de dados incorretos (como e-mail ou telefone não verificados), o \*user ID\* deve permanecer anônimo até que a verificação dos dados PII seja concluída ([00:45:25](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.yur7i1mggu2e)). Marina Prevot enfatizou que a mudança para o \*Personal ID\* não deve comprometer esta regra ([00:47:17](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.ltehufnpco22)).
  - **\*\*Impacto de Mudanças de Padrão no Mix Panel e \*Dashboards\*\*\***: Foi reconhecido que qualquer mudança no padrão da CDP exigirá uma alteração na \*Lib\* e um retrabalho significativo, incluindo a necessidade de refazer \*dashboards\* no Mix Panel, um ponto que deve ser considerado na migração ([00:49:15](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.1ltxogk3s82l)). Renan Santos afirmou que este é um bom momento para repadronizar a nova esteira para que ela sirva de exemplo para o futuro ([00:50:17](https://docs.google.com/document/d/1jyefAWe4U-9j_AY73Pb0S68fV0LvgS9HLgyGeWCSI9s/edit?ouid=108913238464406425154#heading=h.s98br8hzqmn1)).

### Próximas etapas sugeridas

  - Renan Santos irá agendar uma reunião, preferencialmente na terça-feira de manhã, com Aurélio, Dani e Fabrício, incluindo Marina Prevot, Max Barroso e Vini, para discutir e definir (1) o padrão de eventos na CDP e (2) os traços de identify.
  - Max Barroso irá compartilhar com Renan Santos o catálogo de 'traits' e eventos que o time de marketing usa hoje.
  - Max Barroso fará um documento, junto com Vini, mapeando quais 'traits' e eventos são essenciais e quais são complementares para que o time de marketing possa discutir na reunião de terça-feira.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=GlSxtpz7gcWP5iZ3YevDDxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 19 de mar. de 2026

## Novo AE \<\> dados - Transcrição

### 00:00:00

   
**Renan Santos:** Eh,  
**Max Barroso:** Mir  
**Renan Santos:** pô, beleza.  
**Marina Prevot:** Cheguei,  
**Renan Santos:** Então,  
**Marina Prevot:** gente.  
**Renan Santos:** na última,  
**Marina Prevot:** Atrás.  
**Max Barroso:** M.  
**Renan Santos:** boa tarde. Tranquilo, eh, no último, então, a gente falou muito mais de base de dados para analíticos e tal. Eu lembro que no penúltimo,  
**Max Barroso:** M.  
**Renan Santos:** e esse teve um resumo que eu posso pegar de exemplo aqui, só um segundo, eh, a gente ficou de fazer um apeamento, né, de dos eventos que CDP e Martec precisariam que existissem ali, que a gente viasse prosseguement. Só deixa eu ver se eu consigo pegar certinho se era só isso. Mas sobre isso, vocês vocês já sabem se foi feito esse map?  
**Marina Prevot:** Boa. Eh, o Aurélio, ele montou uma proposta de eventos de backend, só que não tá muito de acordo com o que o pessoal da CDP aceita. Então isso é uma coisa que eles precisam conversar ali entre eles para ver se faz sentido, se não faz sentido, se funciona, se não funciona.  
**Max Barroso:** Всё.  
**Marina Prevot:** Do lado de marketing, de toda maneira, da maneira como ele montou não funciona.  
   
 

### 00:01:05

   
**Marina Prevot:** A gente precisaria, se ficar dessa forma, a gente precisaria tratar depois esses eventos, seja na segment para enviar para as plataformas de outra forma. Dito isso, que que eu sugiro? Se vocês pudessem mandar as telas do fluxo novo pra gente, se já tiver, a gente aqui do lado de marketing consegue apontar o que que a gente vai precisar que chegue nas plataformas.  
**Renan Santos:** É isso aqui, né?  
**Marina Prevot:** Não é esse,  
**Renan Santos:** Mas deixa eu ver se eu acho  
**Marina Prevot:** mas pode ser que seja uma outra versão do que eu vi.  
**Renan Santos:** que é,  
**Marina Prevot:** Deixa eu pegar o que eu tenho aqui.  
**Renan Santos:** eu lembro que era num doc que ele mandou, né? que eu achei que era esse,  
**Marina Prevot:** É num doc. É num doc, sim.  
**Renan Santos:** então eu não salvei aqui.  
**Marina Prevot:** Eu vou achar aqui.  
**Renan Santos:** Então, se você tiver  
**Marina Prevot:** Eu até fiz uns comentários lá falando exatamente disso, ó. Ó,  
**Renan Santos:** aí,  
**Marina Prevot:** o padrão da CDP, né, como a gente usa hoje, é um pouco diferente. Então, tem que entender. Deixa eu ver se eu acho aqui.  
**Renan Santos:** eu achei um workor, mas que gira.  
   
 

### 00:02:09

   
**Marina Prevot:** Inclusive, achei estranho que a Dani não entrou porque ela comentou que a gente precisaria falar sobre isso hoje aqui.  
**Renan Santos:** É,  
**Marina Prevot:** Então,  
**Renan Santos:** ela não desconfirmou também. Tá, então pode ser que ela apareça  
**Marina Prevot:** tá bom. A gente pode esperar. ver se ela aparece, porque realmente a gente precisa fazer esse acordo ali,  
**Renan Santos:** ainda.  
**Marina Prevot:** se a gente muda esses eventos para terem a estrutura da CDP ou se eles chegam dessa forma e a CDP vai ter que tratar os dados para mandar para marketing.  
**Renan Santos:** histórico aqui de Achei proposta de estrutura de  
**Marina Prevot:** Isso. Esse daí.  
**Renan Santos:** eventos.  
**Marina Prevot:** Esse daí mesmo.  
**Renan Santos:** Beleza. Eh, só para eu entender aqui a documentação, campus base de  
**Marina Prevot:** Ó, ele chegou a responder aí. O,  
**Renan Santos:** um.  
**Marina Prevot:** eu também não tinha visto. Fabrício fez mais comentários.  
**Renan Santos:** Ah, boa. Eh, mas só para atender aqui, então a gente tem campos base, mas tem aqui aqui que são os eventos de fato, né? Ele falou, ó, low application creator,  
**Marina Prevot:** Isso não.  
**Renan Santos:** vai ter um título do evento que é basicamente que é o nome  
   
 

### 00:03:18

   
**Marina Prevot:** Então isso que isso que tá sendo discutido, essa estrutura da Jason não tá de acordo com a CDP,  
**Renan Santos:** da  
**Marina Prevot:** então tem que ver o que que eles vão ajustar, o que que eles não vão. Deve ser essa discussão aí do Fabrício com Aurélio nos comentários.  
**Renan Santos:** boa. O que que é o de acordo aqui? Deixa eu dar uma olhada por comentário. Esse aqui é esse, né?  
**Marina Prevot:** Boa. Tem várias coisas, tá? Eu já posso te adiantar. Primeiro é sobre lower case, né? A CDP trabalha com lower case, a CDP trabalha com uma estrutura de parâmetros diferentes. Ela tem alguns parâmetros obrigatórios que não estão aí, como BU, Journey, application, né? O que ele tá chamando ali de product name, por exemplo, a gente chama de BU.  
**Renan Santos:** Tá, deixa eu pegar um de exemplo que você falou, lower case que você diz é o aqui tá em Kase,  
**Marina Prevot:** Não,  
**Renan Santos:** não poderia ser Kase, é isso o nome da chave do objeto ou é  
**Marina Prevot:** o para é o parâmetro geralmente a gente usa snake case. Isso é um dos comentários que ele fez, mas o próprio nome do evento aí, né, tá em tá em upper case ali application created.  
   
 

### 00:04:21

   
**Renan Santos:** e precisa est em  
**Marina Prevot:** Hoje o padrão da CDP é assim de novo,  
**Renan Santos:** lorquismo.  
**Marina Prevot:** é uma conversa entre eles se eles vão ajustar o padrão da CDP, mudar o padrão da CDP ou se eles vão ajustar o evento para que fique no padrão da  
**Max Barroso:** Так.  
**Marina Prevot:** CDP.  
**Renan Santos:** É, confesso que  
**Marina Prevot:** Mas o problema não é nem esse, tá, René? Isso é só detalhe.  
**Renan Santos:** beleza.  
**Marina Prevot:** O grande problema para mim,  
**Renan Santos:** Esse é mais difícil  
**Marina Prevot:** tá? Eh, desce um pouquinho aí nos eventos.  
**Renan Santos:** jogo.  
**Marina Prevot:** O que mais me incomoda dessa estrutura?  
**Max Barroso:** Eu  
**Marina Prevot:** Desce mais um pouco. Desce mais um pouco.  
**Renan Santos:** Você tem um específico aqui que você acho que acabou aqui na verdade.  
**Marina Prevot:** É o de step. É o evento de step.  
**Renan Santos:** Ah, aqui embaixo.  
**Marina Prevot:** Esse cara,  
**Renan Santos:** Step.  
**Marina Prevot:** esse cara é o que me incomoda, porque as plataformas que eu trabalho não trabalham bem, né? O Max até pode falar pela braze, né? não trabalham bem quando você precisa filtrar mais de um parâmetro para fazer alguma coisa. Então, se você não tem um evento do step específico e vira um evento genérico, low application step para todos os steps, fica muito difícil da gente trabalhar essas informações dentro eh das nossas plataformas.  
   
 

### 00:05:35

   
**Marina Prevot:** E  
**Max Barroso:** não consigo segmentar. Tipo, se vê um arrei, por exemplo, dentro,  
**Marina Prevot:** aí,  
**Max Barroso:** eu não consigo pegar o segundo objeto,  
**Renan Santos:** Ah. A rei é difícil da gente fazer mesmo,  
**Max Barroso:** tá?  
**Renan Santos:** mas objeto você conseguiria pegar.  
**Max Barroso:** Objeto.  
**Renan Santos:** Volta  
**Marina Prevot:** por exemplo,  
**Renan Santos:** aqui.  
**Marina Prevot:** ou ele filtra a BU ou ele filtra o step. Ele não ia conseguir filtrar Bu e step no  
**Renan Santos:** É que o é que ele tem o step name aqui que é o que você quer.  
**Marina Prevot:** mesmo.  
**Renan Santos:** É o etapa específica. Essa aqui é a etapa DPQ. Eu teria sempre o mesmo título, né? Mesma mesmo title aqui de evento e na e nas propriedades eu especificaria que ele é um PQ.  
**Marina Prevot:** Isso  
**Renan Santos:** tá dizendo que não dá para olhar PQ e Auto?  
**Marina Prevot:** em algumas aplicações não,  
**Renan Santos:** Aliás,  
**Marina Prevot:** a gente não, algumas plataformas não,  
**Renan Santos:** desculpa,  
**Marina Prevot:** elas não trabalham bem com filtrar vários parâmetros.  
**Max Barroso:** na Braz eu até conseguiria,  
**Renan Santos:** mas por exemplo,  
**Max Barroso:** mas eu acho que daí limitaria as outras  
   
 

### 00:06:27

   
**Renan Santos:** mas dando exemplo,  
**Max Barroso:** plataformas.  
**Renan Santos:** você quer saber se é de autoecut um evento de PQ e se foi aprovado ou reprovado.  
**Marina Prevot:** Exato.  
**Renan Santos:** Você teria que ter um evento autoectado outro Autoe PQ aprovado.  
**Marina Prevot:** Não, não. A gente consegue ter um nível. Então, como a gente trabalha hoje para facilitar?  
**Renan Santos:** Oh.  
**Marina Prevot:** a gente tem um evento de PQ e aí a gente a gente também manda um traço do usuário dizendo que ele foi aprovado pra gente tentar fazer uns contornos, né? Mas a gente precisaria de uma coisa um pouco mais específica para que a gente conseguisse fazer os tratamentos.  
**Renan Santos:** Tá, eu não vejo assim essa discussão é ruim aqui porque precisa da Aurélio, tá? É muito específica com ele. Eu já tinha falado com o Ronaldo até que a gente ia depender dele aqui,  
**Marina Prevot:** Sim.  
**Renan Santos:** tá? Eu não acho, depende muito do que o Aurélio tá prevendo ali de padronização, tá? Eh, mas talvez não seja tão problemático eu conseguir fazer um evento não tão genérico, no caso aqui de steps, tá? Se for uma necessidade ali, a gente teria, porque eu eu sinceramente não sei exatamente o porquê a gente optou por ter esse evento mais genérico.  
   
 

### 00:07:41

   
**Renan Santos:** Eh, mas o que eu tava entendendo aqui, ó, é que o nome do evento de fato, ele vai ter um event name que eu não entendi o que que Ah, tá, desculpa.  
**Marina Prevot:** Ah, isso é novo.  
**Renan Santos:** Esse aqui é o igual.  
**Marina Prevot:** Isso é  
**Renan Santos:** Ele ele vai ter um step,  
**Marina Prevot:** novo.  
**Renan Santos:** então o evento você vai saber que ele é um evento da etapa que tá aqui embaixo.  
**Marina Prevot:** Ah, tá.  
**Max Barroso:** P  
**Marina Prevot:** Isso é novidade, tá?  
**Renan Santos:** Eta inclusive a novidade para mim que eu acabei de olhar e não  
**Marina Prevot:** Não, não tinha isso daí antes.  
**Renan Santos:** tava assim também.  
**Marina Prevot:** É,  
**Renan Santos:** Ou eu olhei outra?  
**Marina Prevot:** eu acho que o Fabrício e o Aurélio devem ter  
**Renan Santos:** Ah, desculpa, eu tava olhando. Que que eu tava olhando aqui?  
**Marina Prevot:** negociado.  
**Renan Santos:** Ou eu cliquei? Deixa eu apertar um contrtrol z Ah, aqui, ó. Desculpa, eu tava olhando exemplo, por isso, ó.  
**Marina Prevot:** Isso, mas não tinha esse embaixo.  
**Renan Santos:** Eh,  
**Marina Prevot:** Isso, isso é novo. Ele realmente eles realmente colocaram depois, tá?  
   
 

### 00:08:26

   
**Renan Santos:** é, então o evento você teria o step name, que é isso aqui, PQ performance.  
**Marina Prevot:** Isso aí.  
**Renan Santos:** Então você sabe que é PQ.  
**Marina Prevot:** Aí funciona pra gente. Isso funciona pra  
**Renan Santos:** Perfeito. Aí você só teria que filtrar pelo product,  
**Marina Prevot:** gente,  
**Renan Santos:** que aqui tá new auto act, mas não vai ser new auto act, tá? Já adianto aqui vai ser auto act só,  
**Marina Prevot:** tá?  
**Renan Santos:** não vai ter esse new, mas eu não vou vou atualizar aqui porque dele é doc,  
**Marina Prevot:** Aí só aí tem que ver se vai mudar pro padrão da CDP,  
**Renan Santos:** tá?  
**Marina Prevot:** que hoje é BU, que a gente chama esse esse parâmetro. Por que que isso é importante, tá, Renas? da da gente saber, porque todas as nossas configurações usam esse critério bu.  
**Renan Santos:** MB.  
**Marina Prevot:** Então, se isso muda para product name, a gente vai ter que mudar todas as configurações, o que não tem problema, a gente só precisa saber pra gente se programar para fazer. Então tudo que muda, a gente vai ter que mudar por aqui  
**Renan Santos:** É,  
**Marina Prevot:** também,  
**Renan Santos:** eu acho que ele tá trazendo muito uma padronização dos eventos CFCA que a gente já usa, tá?  
   
 

### 00:09:19

   
**Renan Santos:** Que é porque assim, qual que é o problema de usar, não sei se é bem um problema,  
**Marina Prevot:** provavelmente.  
**Renan Santos:** tá? Mas o problema de usar BU para um evento que vai para um lugar e usar outro nome pro outro é que eu perco a valorização. A gente já tem esses problemas hoje, tipo lá em acquisition, o mesmo campo tá com nome, aí vai pro core, tá com nome diferente. Vocês que tem mexe com dados deve perceber isso também,  
**Marina Prevot:** Sim,  
**Renan Santos:** sabe?  
**Marina Prevot:** é bem difícil.  
**Renan Santos:** Aí na lap vou criar com nome diferente, tipo, eu nunca sei se o low amount é a mesma coisa que o low a não sei o que lá que é um outro nome. Então a gente tem essa dificuldade.  
**Max Barroso:** M.  
**Renan Santos:** O que que ele tá trazendo aqui muito provavelmente tá eh apatizando a nomenclatura que a gente tá usando hoje no  
**Marina Prevot:** Boa.  
**Renan Santos:** adquestrador novo, por isso que tá dessa forma.  
**Marina Prevot:** Eu acho que faz sentido se o DP usar o padrão do CA Cafk.  
**Renan Santos:** Não, não é nem do Cafa,  
**Marina Prevot:** Desculpa.  
**Renan Santos:** é da LAAP. A a low application, ela define lá quem que é o produto que seria a PU, por exemplo, pelo nome,  
   
 

### 00:10:05

   
**Marina Prevot:** Hum.  
**Renan Santos:** por esse product name, já é o nome que a gente usa lá. Eu nem tenho certeza se é name ou type, tá? Mas enfim,  
**Marina Prevot:** Tá.  
**Renan Santos:** eh, tem um default  
**Marina Prevot:** Aí eu tenho uma preocupação.  
**Renan Santos:** lá.  
**Marina Prevot:** Eu acho que é importante a gente ter uma um padrão que sirva para todas as BU, né, e não só para alto, porque CDP trabalha dados de todas as BUs, então a gente precisa de um padrão agnóstico,  
**Renan Santos:** Funcionaria.  
**Marina Prevot:** sabe?  
**Renan Santos:** É, pensando aqui em eh home, deixa eu pegar por específico aqui,  
**Marina Prevot:** Угуm.  
**Renan Santos:** tá? Benefícios já usa lap, então ele essa se a padronização for com base na Lap, eles já já poderiam eh aproveitar disso. Auto já usa a LAP parcialmente, muito tá no core, mas já usa. Então, e agora na estrutura nova seria 100% aqui tipo plataforma. Eh, home em algum momento vai entrar nessa mesma estrutura. Autofim já usa láp. O único problema de Autofim é que é diferente. Eles usam lápiz, usa B0 e a gente usa B1. Eh, e aí eu acho que autofim, homef não sei nada, tá?  
   
 

### 00:11:06

   
**Renan Santos:** Faça ideia que se eles que que eles usam autofim. Acho que seria uma coisa muito pro futuro eles entrarem aqui nessa estrutura, tá? Eu sei que a gente tá falando de out home, eh, depois talvez incluir benefícios ainda nessa estrutura para daí talvez autofim. Então, acho que tá um pouquinho mais distante. Se isso for um problema, aí tem a gente teria que rediscutir, tá?  
**Marina Prevot:** He.  
**Renan Santos:** No pior dos casos, talvez um uma estrutura para cada um, mas o Aurélic vai saber se explicar melhor,  
**Marina Prevot:** In insurance para gente não vai usar,  
**Renan Santos:** tá? Quem que já usa, quem que vai usar no futuro.  
**Marina Prevot:** né?  
**Renan Santos:** Usa também,  
**Marina Prevot:** Porque é outra usa.  
**Renan Santos:** cara. Eles eles vão pass não, mas eles vão passar a usar.  
**Marina Prevot:** Ah, tá. Não,  
**Renan Santos:** Só que assim, bem bem inicial,  
**Marina Prevot:** se todo o show,  
**Renan Santos:** tá? tá em discussão ainda como que eles vão usar e tudo mais,  
**Marina Prevot:** se todo mundo começar a usar,  
**Renan Santos:** mas  
**Marina Prevot:** a gente pode pensar num padrão que que faça sentido para isso. Aí é só entender com o CDP como que isso vai funcionar, porque vão ter duas padrões lá rolando ao mesmo tempo.  
   
 

### 00:11:56

   
**Marina Prevot:** Isso é muito um projeto deles,  
**Renan Santos:** vai é vai  
**Marina Prevot:** sabe? Então não dá pra gente discutir isso sem Aurélio e e Dani e Fabrício,  
**Renan Santos:** precisar.  
**Marina Prevot:** sabe? Isso é muito uma conversa que a gente precisa ter com  
**Renan Santos:** Beleza? E isso aconteceria de qualquer forma,  
**Marina Prevot:** ele.  
**Renan Santos:** tá? qualquer mudança aqui vai gerar um dois formatos rodando em paralelo, porque nenhuma dessas mudanças vai acontecer para todo mundo de uma vez,  
**Marina Prevot:** Deixa eu não.  
**Renan Santos:** vai ser sempre gradual. Então,  
**Marina Prevot:** Tranquilo.  
**Renan Santos:** eventualmente teriam dúvidas.  
**Marina Prevot:** Ah, só a gente entender isso, tá? aqui para marketing. Como vai ter essa mudança, a gente vai ter que mudar bastante coisa aqui porque, enfim,  
**Renan Santos:** Mas, mas eu sugestão,  
**Marina Prevot:** M.  
**Renan Santos:** segue lá nos comentários, vê o que que Aurel respondeu e baixe nessa tecla assim, tipo, obrigatoriamente a gente tem que usar essa estrutura ou a gente pode usar a nomenclatura padrão que a gente tem hoje. Daí você explica lá, tipo, ó, onde você colocou o product name, a gente usa bu e o e a e até string que vocês usam, acho que é diferente lá, né?  
   
 

### 00:12:49

   
**Marina Prevot:** É,  
**Renan Santos:** Porque lemos agora se é ah,  
**Marina Prevot:** é autoe equity, home equity, insurance benefits que  
**Renan Santos:** esse é até um problema porque ele já é autoect e na e pra LAAP  
**Marina Prevot:** vem.  
**Renan Santos:** autoect esteira antiga é auto refim, esteira nova vai ser autoect, então vai ter essa diferenciação,  
**Marina Prevot:** Eu  
**Renan Santos:** tá? E enfim, acho que vale essa discussão. Esse essa doc  
**Marina Prevot:** acho que eu já compartilhei com você,  
**Renan Santos:** aqui  
**Marina Prevot:** Max, mas  
**Max Barroso:** Eu olhei aqui e não tô achando  
**Renan Santos:** mandar aqui. Deixa eu ver,  
**Marina Prevot:** não  
**Renan Santos:** ó. Se eu mandar aqui, ele já deixa eu compartilhar com todos da agenda aqui,  
**Max Barroso:** meus  
**Renan Santos:** tá?  
**Marina Prevot:** show.  
**Renan Santos:** Eh, só vou colocar, vou compartilhar como comenter daí, tá?  
**Max Barroso:** tá não.  
**Renan Santos:** E daí depois eu eu inclusive gostaria de não ter acesso de escrito aqui porque agora  
**Max Barroso:** Eu  
**Renan Santos:** a pouco eu já achei que eu tinha mudado alguma coisa, então não quero não quero atualizar nada descrção.  
**Marina Prevot:** É, eu até tenho asas de edição, mas eu só comentei ali para não mexer em nada.  
   
 

### 00:13:48

   
**Max Barroso:** eu vou ficar mais de commenter também só para tipo visualizador diria, só para tipo putar também alguma bosta aqui pro time de market também não. Então, para mim é bu, enfim, só até essas noções para passar pro time  
**Renan Santos:** Boa, boa.  
**Marina Prevot:** อ  
**Renan Santos:** É, não é mais para usar,  
**Max Barroso:** depois.  
**Renan Santos:** manter esse documento como fonte da verdade do ponto de vista do que o Aurélio tá trazendo, tá? e aí meio que colocar ele como tipo, ah, deixar ele atualizar conforme for discutido do que todo mundo atualizar. A gente pensar  
**Marina Prevot:** note tem evento que não tá aí que são eventos da segment de Identify,  
**Renan Santos:** melhor.  
**Marina Prevot:** que são eventos que mudam o registro do perfil da  
**Renan Santos:** Eh, eu ia perguntar isso porque aqui, por exemplo,  
**Marina Prevot:** pessoa.  
**Renan Santos:** ó, eu eu lembro que tinha um esquema de dados PII, alguma coisa assim, e a gente tinha que enviar via identify, a gente podia enviar e via track, né? Tem esse esquema.  
**Marina Prevot:** Sim,  
**Renan Santos:** E eu não sei exatamente quais são esses dados PIS,  
**Marina Prevot:** sim.  
**Renan Santos:** tipo, ideias, eu imagino que não, né? Mas tipo,  
**Marina Prevot:** é e-mail,  
   
 

### 00:14:40

   
**Renan Santos:** purpose é só coisa mais pessoal,  
**Marina Prevot:** CPF, telefone, coisas nesse sentido.  
**Renan Santos:** né? Então nos exemplos aqui não tem aparentemente,  
**Marina Prevot:** Eh, a gente precisa do valor aprovado em crédito,  
**Renan Santos:** tá?  
**Marina Prevot:** a gente precisa saber se em que step desse ser ele está, né? Isso, isso são coisas a nível de pessoa, né? Não, a nível de evento. A gente trabalha com as duas coisas.  
**Renan Santos:** É que são isso varia, pode variar, tá? a maioria dessas informações, aí não sei se o ideal é identify e eu tenho que reidentificar, reenviar esse identify toda vez que eu terar ou  
**Marina Prevot:** A gente usa o identify para pegar informação mais fresca,  
**Renan Santos:** não.  
**Marina Prevot:** geralmente. Então isso a gente usa muito em régua de CM.  
**Renan Santos:** Mas vocês conseguem pegar do eventos  
**Marina Prevot:** É o lest approved date leste, tipo,  
**Renan Santos:** de  
**Marina Prevot:** a gente pega um monte de leste, coisas ali. Isso como como o CRM trabalha hoje, tá?  
**Renan Santos:** vocês conseguem pegar do evento do evento track,  
**Marina Prevot:** A gente depende,  
**Renan Santos:** no caso, né, do do por exemplo você  
**Marina Prevot:** depende. Falei, tem toda a lógica de como as réguas estão montadas dentro da ferramenta e são alimentações da ferramenta,  
   
 

### 00:15:38

   
**Renan Santos:** com  
**Marina Prevot:** tá? Muitas coisas a gente precisou adaptar por conta do que a ferramenta tinha capacidade de fazer. Então, muita coisa a gente envia como traço e não como  
**Renan Santos:** Bom, isso aí tinha que tá no mapeamento também, tá? Quais dados tê que ir como traço,  
**Max Barroso:** Ja.  
**Marina Prevot:** evento.  
**Renan Santos:** quais vão como evento, em que momento esse traço tem que ser atualizado ou não. Porque no ponto de vista da aplicação que está enviando esse evento, eu vai ser vou ter sempre que mandar dois eventos, um de track e outro de identify.  
**Marina Prevot:** Para muitas coisas, sim, tá? Porque é isso, o evento a gente usa para uma coisa e o e o traço para outra. Max, a gente já tá com algum alguma doc ali de todos os trades que a gente recebe, de todos os eventos que a gente recebe?  
**Max Barroso:** Sim, tem o catálogo, né?  
**Marina Prevot:** Compartilha com o Renan esse nosso  
**Max Barroso:** Não sei se claro  
**Marina Prevot:** catálogo  
**Renan Santos:** Manda lá naquele canalzinho nosso. Acho que a gente tem um canal novo aí. Eu sei  
**Max Barroso:** de  
**Marina Prevot:** aí. Esse é o Esis Renan.  
**Renan Santos:** Ла.  
   
 

### 00:16:47

   
**Marina Prevot:** E aí tem algumas coisas novas que a gente precisa pro transacional, quando mudar pro transacional que a gente já tava solicitando. Mas o catálogo,  
**Max Barroso:** Eu tenho, desculpa, podear, mas depois eu complemento.  
**Marina Prevot:** mas o catálogo é o que a gente usa hoje, é iss para poder fazer a virada. E aí quando a gente fala de desligar a customer a e mudar o transacional para braze, a gente precisa de mais algumas informações que a gente vai pedir aí que a gente já pediu algumas coisas paraas BUUS,  
**Renan Santos:** Так.  
**Marina Prevot:** tá? Para serem implementadas, coisas de tipo contrato assinado, que são dados que já estão inclusive aí nessa nessa sugestão do Aurélio, né? A gente precisa saber quando a pessoa deixa de ser cliente. A gente precisa saber quando um contrato é fechado e qual que é o valor desse contrato.  
**Max Barroso:** Eu  
**Marina Prevot:** Então, algumas coisinhas que eu acho que ele já até incluiu aí.  
**Max Barroso:** tenho uma boa notícia na Brazy. Ela atualizou e ela criou o chamado de contexto. Então, hoje talvez nem tudo precise eh tem que ver o back de vocês e tal, como é o funcionamento aí, mas tipo, eu consigo analisar os eventos e até determinar qual é o primeiro, qual é o último que chegou, qual é o dado que mudou, esse tipo de coisa, sem precisar ser atributos ou sem eu precisar converter para atributos.  
   
 

### 00:18:01

   
**Marina Prevot:** Atributo Ren é o que a gente puxa do identify, tá?  
**Max Barroso:** Isso.  
**Marina Prevot:** A gente puxa do identify na segment transforma o parâmetro do identify como um trate ou como um atributo. E o evento é evento. A gente só puxa o evento direto a segment. Yeah.  
**Renan Santos:** Tem pouca K, tá? Tem que separar da tabela aqui. Ia falar que tem pouco  
**Max Barroso:** Ah, não. Aquele não.  
**Renan Santos:** atributo.  
**Marina Prevot:** Não tem muito. O nosso projeto de migração da BR foi cabuloso,  
**Max Barroso:** Quebrado.  
**Marina Prevot:** cara. A gente fez muita coisa.  
**Renan Santos:** É,  
**Marina Prevot:** A  
**Renan Santos:** eu acho que muita coisa pode ser que a gente não tenha aqui,  
**Max Barroso:** É,  
**Renan Santos:** tá?  
**Max Barroso:** tem muita coisa que é realmente pega o de um evento tratado e tal.  
**Marina Prevot:** PET  
**Max Barroso:** Então, tem coisas que vem de outros lugares mesmo, de atel reverso, que alimentava as pets, tem muita coisa aí que vai cair, tá? Isso a gente já tá ciente.  
**Renan Santos:** Que que que você perde isso aqui, cara?  
**Max Barroso:** É de onde tá a CC que tá vindo da segment.  
   
 

### 00:18:53

   
**Marina Prevot:** era uma tabela que foi criada para alimentar a nosso CRM antigo que era responses. Então são produtos de dados.  
**Renan Santos:** Eh,  
**Marina Prevot:** M.  
**Renan Santos:** vocês têm uma visão de tudo que tá aqui é necessário, tudo que tá nessa tabela é necessário. Digo assim, é necessário pensando numa esteira nova, vamos dizer assim, eu preciso de todas as formações ou elas estão aqui porque no passado foram adicionadas para este antiga e a gente tem que manter porque a esteira antiga usa  
**Marina Prevot:** A gente tem uma relação, acho que do do projeto da Brace, do que que é essencial, é uma outra planilha, a gente pode te mandar e do que que é complementar, porque tem réguas que rodam hoje e aí se você virar sem mandar isso, a régua vai quebrar. E tem coisas que são, ah, a gente às vezes faz réguas pontuais com isso, mas a gente não necessariamente tá fazendo agora. Então eles podem te passar essa relação do que que é essencial e do que que não  
**Renan Santos:** Pô, tem muita coisa que a gente talvez não tenha,  
**Max Barroso:** Isso.  
**Renan Santos:** tá? Coisa de stop não vai ter. Isso aqui parece muito estruturado com base em traz informação lá,  
**Max Barroso:** Isso.  
**Renan Santos:** né?  
**Max Barroso:** muitas a maioria do cor que era ele lá  
   
 

### 00:20:03

   
**Renan Santos:** É o discard reason a gente a princípio não  
**Max Barroso:** Ja.  
**Marina Prevot:** Eh, o mais importante,  
**Renan Santos:** teria.  
**Marina Prevot:** tá? CRM hoje não se comunica sem saber se a pessoa foi descartada do consultor. Isso é a base para qualquer disparo do CRM. Então, ou a gente muda essa regra e a gente não precisa mais dessa regra para comunicar CRM, ou a gente tem como obrigação mandar isso, senão o CRM não funciona.  
**Renan Santos:** Mas acho que é é proposital, tá? A gente não quer ter o motivo e a gente também tá comprado de não falar com esses clientes do pós e tal, porque a gente não vai conseguir tratar eles na esteira de qualquer forma. A princípio, tá? V1. Tô falando só de V1.  
**Marina Prevot:** Sim, sim. Para ver um não é tão grave, tá, Renan? A gente já sabe que a gente não vai falar com aquelas pessoas, mas quando migrar é muito importante,  
**Renan Santos:** Eh  
**Marina Prevot:** porque boa parte da nossa conversão hoje vem em CRM, porque as pessoas abandonam o fluxo e CRM vai lá e, cara, volta aqui, né, termina. Então a gente perde essa originação, né, a longo prazo, se a gente não trabalha com isso.  
   
 

### 00:21:09

   
**Renan Santos:** esse, desculpa, como é que vocês sabem da quem vi isso aqui? Ou ou ou base é gravado isso. A base é esse destination não que é o link da  
**Max Barroso:** Isso,  
**Renan Santos:** segmento também as  
**Max Barroso:** isso. Tá vindo é tudo da  
**Renan Santos:** perguntas.  
**Max Barroso:** seg.  
**Marina Prevot:** A destination é destination não é source  
**Max Barroso:** Ah, desculpa.  
**Marina Prevot:** Max é a source segment.  
**Max Barroso:** Eh, tem que trocar ali  
**Renan Santos:** Ah,  
**Marina Prevot:** A essa essa source pro de data science é um produto de dados de data science que eles  
**Renan Santos:** não.  
**Marina Prevot:** fazem alguns cálculos. Tem que ver se eles consomem da cor. Então assim, tudo tem que ver se consome da corord. M.  
**Renan Santos:** Lembro se eu tenho acesso aind. Deixa eu testar aqui. Segment muito chato para logar. Não preciso de autenticação. Toda vez que eu ia logar no segmento, eu tenho um celularzinho em casa que é só para isso. Eu tava sempre sem bateria, cara.  
**Marina Prevot:** O número de AF codes.  
**Renan Santos:** Aí eu não é aí eu não conseguia não conseguia autenticar. Eu desistia.  
   
 

### 00:22:19

   
**Renan Santos:** falar: "Ah, não vale a pena ligar o celular, vai demorar um tempão, deixa quieto." Eu eu delegava, procura alguém que tem acesso eu vou conseguir agora.  
**Victor Valar:** Yeah.  
**Max Barroso:** Pera aí que eu tô acessando aqui também.  
**Renan Santos:** Só vou esperar dar o inspiração aqui porque eu não vou dar tempo de copiar. Vai trocar o código 2 minutos, mas eu talvez não tenha acesso à coisas internas lá, tá? Eu não sei bem como é que funciona o ponto.  
**Marina Prevot:** Ah, a gente te ajuda.  
**Renan Santos:** Ah, não, tá aqui. Boa. É que tem umas coisas ali que eu sinceramente nunca vi em alta assim. Tipo aqui tá por exemplo, ó,  
**Max Barroso:** M.  
**Renan Santos:** return probability. Valor do return probability. Eu nem sei o que que é esse return probability. Eu não sei se é esteira de auto que envia isso  
**Victor Valar:** Não é auto que envia certain probability,  
**Renan Santos:** mesmo,  
**Victor Valar:** isso é é um cálculo que o modelo de DS produz e aí a gente ingere aí  
**Renan Santos:** pô. Aí eu tô entendendo que a maioria é, ó.  
**Victor Valar:** para  
**Renan Santos:** List lead stavegad na esteira.  
   
 

### 00:23:21

   
**Renan Santos:** Eu não acho que a gente vi essas coisas da esteira atual, tá? Pode ser que pegue de algum outro lugar. L.  
**Victor Valar:** é eles eles consomem de várias tabelas para produzir inputs desse modelo.  
**Renan Santos:** Entendi. Então são dados que a gente grava em tabela naturalmente e alguém pega esses dados para poder enviar pro segment  
**Marina Prevot:** Assim,  
**Victor Valar:** Isso. Na verdade,  
**Renan Santos:** aqui,  
**Victor Valar:** eles eles pegam os dados para calcular o modelo, deixam o modelo na tabela e a gente faz a injeção aí pelo Etel reverse.  
**Renan Santos:** tá? Porque aí acho que aqui tem um um mapeamento a mais para fazer, tá? Tipo, quem que é o responsável por cada um desses atributos aqui? Porque talvez não seja só a esteira, tá? Tipo, a gente tá replicando o cinema, mas talvez esses dados sejam gerados por outras outros, não é bem produto, né? Outras áreas.  
**Marina Prevot:** esse dado é gerado pelo de data de data science que tem que ver se eles consomem da cor.  
**Renan Santos:** Ah, boa. É, tem que ver que que tem no par que eles usam hoje, que daí não teria mesmo. Ou não teria ou mudaria o  
   
 

### 00:24:14

   
**Marina Prevot:** Então sim,  
**Renan Santos:** nome.  
**Marina Prevot:** o ideal aqui é montar uma documentação com tudo, todos os traços, todos os eventos, de onde vem, quem é o dono e se consome da cor. Eu acho que esse aqui é o mapeamento.  
**Renan Santos:** Boa. Muita coisa aqui de Low. Desculpa, não ia falar que muita coisa de low a gente também não teria porque top, né, contrato da último,  
**Marina Prevot:** o tudo,  
**Renan Santos:** não sei se é só topup ou sem return aqui  
**Marina Prevot:** tudo que é leste, tá?  
**Renan Santos:** também.  
**Marina Prevot:** Por que que a gente usa isso? Tudo que é les ele, se a gente tá trabalhando com uma pessoa que tem mais de um lead, né, na ou na história dele ou mais de um lead em bu, as ferramentas às vezes têm dificuldade de entender isso quando a gente trabalha só com um evento. Nem nem sempre dá pra gente trabalhar com a data do evento. Então a gente precisa ter esse leste ali no perfil da pessoa pra gente saber qual que é o contrato que está sendo trabalhado nesse momento, né, pra gente poder comunicar a pessoa. você garante que você pega o mais recente e não um que ele tentou fazer, sei lá, um mês atrás, sabe? Isso é só para garantir a recência da informação.  
   
 

### 00:25:28

   
**Marina Prevot:** Mas é de novo é um puxadinho, tá, Renan? A gente fez isso pensando em limitações da ferramenta que a gente tinha na época. Então, se a gente conseguir que a estrutura funcione do jeito que precisa, talvez não precise desses puxadinhos. M.  
**Renan Santos:** É,  
**Max Barroso:** Eu compreendo que muitas coisas eram puxadinho mesmo assim que a gente tinha  
**Renan Santos:** algumas coisas você  
**Max Barroso:** limitações na respostas e tipo precisava migrar também porque era acho que era, se não me engano, era uma o custo responses enorme, era mais de R milhão deais para renovar o contrato. Então a gente começou a puxar os dados ali das PS e tal, ó, vamos levar is trabalhar com alguns produtos de dados, alguns atributos a mais, mas eu acredito que muita coisa pode ser renovada assim também.  
**Renan Santos:** Boa. É muito, muito aqui de top, talvez a gente já não tenha no começo. Eh, e nem sei se onde ficaria, tá, esses dados de top, porque Top vai para uma estrutura diferente de times, estão criando do zero também lá, estruturação, topup e tal. Então, pode ser que gerem bases novas. Eh, hoje a gente tem uma API top que ela não vai existir para depois, pelo menos não aqui na nossa implementação da esteira, tá?  
   
 

### 00:26:37

   
**Renan Santos:** Como ela é, eles vão criar do zero. E tem muita coisa que tava no core e dados que veio de top, porque acho que daia vai pegar, a gente não teria acquisition channel é lá de aquisition, a gente não teria em lap, né? Tipo, essa informação não vai pra lap, fica só lá. Isso aqui, por exemplo, last lead status, não sei bem lest de quando, né? Onde é que vai ser consultado para saber qual foi o último, mas são status da aqui ainda tá PQ, crédito, rejeição de PQ e RID, pode ser que seja mais específico, né? Mas isso dá para pegar da Laporicamente.  
**Marina Prevot:** Eh,  
**Renan Santos:** Lap tem steps, né?  
**Marina Prevot:** é,  
**Renan Santos:** Só que talvez mudaria o tipo a  
**Marina Prevot:** é pegar o último evento de step e jogar nesse traço de identify. Basicamente é isso.  
**Renan Santos:** descarte que a gente teria da Lap, né? Que tem a descarte ali, communication.  
**Marina Prevot:** Mas esse descarte da Lap não é o descarte do consultor, esse é o é descarte da aplicação, certo?  
**Renan Santos:** Vai ser a mesma coisa, né? A descarte na aplicação no futuro vai ser láp  
**Marina Prevot:** Vai  
**Renan Santos:** descartado.  
   
 

### 00:27:38

   
**Renan Santos:** Hoje tem application no Cor que também é descartada lá,  
**Marina Prevot:** não,  
**Renan Santos:** né? Tipo, a gente sincroniza e lav lá, né?  
**Marina Prevot:** mas aí esse descarte da Lon é não vamos mais trabalhar com essa pessoa, certo?  
**Renan Santos:** Não, o descarte da LAN, eu não sei se ela ela não sei na verdade como que a gente colocaria regras, tá? No no no do core hoje a gente tem regras de embargo que a gente fala, né, que que indica se a pessoa pode criar ou não ou pode reviver ou criar uma nova nova novo empréstimo, né, nova proposta, nova application ou se ela pode reviver a application anterior. No conceito do core hoje tem esse reviver, eu consigo descartar e depois voltar ao status.  
**Marina Prevot:** Sì.  
**Renan Santos:** Eu não sei se a LAP tem, vai ter isso também no futuro. Imagino que sim, porque não vai existir outro lugar para ter esse conceito de reviv,  
**Marina Prevot:** Tá, é só entender esse conceito, tá?  
**Renan Santos:** sabe?  
**Marina Prevot:** Porque hoje quando a gente usa discarded nos nossos traços, aí a gente tá falando de descarte de fila de atendimento. A gente não tá falando necessariamente de descarte de  
**Renan Santos:** É a mesma coisa.  
**Marina Prevot:** proposta.  
   
 

### 00:28:36

   
**Renan Santos:** Quando ele descarta no MDO, por exemplo, manualmente lá, a proposta é descartada.  
**Marina Prevot:** Ah,  
**Renan Santos:** Quando ele revive a proposta,  
**Marina Prevot:** tá,  
**Renan Santos:** ele volta o status como revivido.  
**Marina Prevot:** tá bom. Não.  
**Renan Santos:** É,  
**Marina Prevot:** Beleza,  
**Renan Santos:** é para ser mais ou menos a mesma coisa aqui, tá?  
**Marina Prevot:** show.  
**Renan Santos:** O que o que você não vai saber é se é uma proposta que foi descartada e não pode ser revivida ou se é uma proposta que foi descartada e pode ser revivida. Isso não tem informação, porque quem quem vai definir essa informação é um outro, tipo a gente vai buscar outras informações para saber, sabe? Acho que hoje não fica gravado um um nenhuma base, né? É, mas enfim,  
**Marina Prevot:** Beleza.  
**Renan Santos:** são várias coisas aqui que teria que mapear, tá? do que que é o que que é função da o que que a a low application deveria enviar ou não, o que que deveria ser buscado em bases mesmo, mas fica muito questão de responsabilidades aqui, tá? Quem que deveria enviar esse? Eu tô entendendo que tudo isso aqui tem que vir, né? SP  
**Marina Prevot:** Tem muito identify aí, sim.  
   
 

### 00:29:29

   
**Renan Santos:** lá.  
**Marina Prevot:** E aí pode ser enviado por backend, pela própria aplicação, né? Tem coisa que vem de front, tipo esses dados de telefone, essas coisas já vem de do próprio front. Eh, depende. Então, a gente tem que mapear mesmo. E aí, por isso que eu acho que próximos passos, assim, a gente realmente precisa de um papo com a Dani, com o Aurélio, pra gente definir essa estrutura. a gente passa as necessidades aqui de de CRM e de mídia paga. Mídia paga eles já sabem, né? mais de CRM aqui no caso e a gente planeja como vai ser isso, porque vai dar bastante trabalho.  
**Renan Santos:** Boa. Então, sugiro puxar um papo à parte mesmo. não esperar até a próxima quinta-feira, tá? O Arelli não tá aqui nem hoje, nem amanhã, tá? Tá,  
**Marina Prevot:** Você  
**Renan Santos:** tô fora, tá? A partir de segunda ele volta, então disponibilidade com ele. Acho que a partir de segunda, se conseguir uma agenda que ele consiga participar, já dá para puxar. Eh, acho que no mínimo teri ele a Dani ali, mais vocês aí de Martec, eh, pode me incluir opcional, o Lucas também aqui, enfim, Ronaldo, mas acho que quem vai conseguir ajudar mesmo, quem é requisito para essa estar presente nessa nessa agenda é o  
   
 

### 00:30:40

   
**Marina Prevot:** consegue puxar para dar uma prioridade nisso,  
**Renan Santos:** Aurélio.  
**Marina Prevot:** para dar um peso, porque se não sei se a gente puxar, a gente consegue colocá-los nessas agendas.  
**Renan Santos:** Ah, conseguir, vocês têm que conseguir. Não era para ter ter algum problema, mas eu posso puxar também.  
**Marina Prevot:** Se você puder,  
**Renan Santos:** Eh,  
**Marina Prevot:** eu agradeço.  
**Renan Santos:** o Vou pegar um horário então que o Aurélio tem agenda e incluir vocês  
**Marina Prevot:** Que aí vem  
**Renan Santos:** ali, mas vocês podem se organizar.  
**Marina Prevot:** e  
**Renan Santos:** É que agenda Aurélio é pior, para cá, por exemplo, olhando pra semana que vem, só na terça-feira de manhã.  
**Marina Prevot:** pode ser terça de manhã. Bora lá.  
**Renan Santos:** A segunda, ele não tem nenhum horário na agenda disponível, tá? Talvez ele consiga encaixar, mas não tem nada disponível.  
**Marina Prevot:** Vou avisar a Dani aqui inclusive que a gente vai puxar esse horário.  
**Renan Santos:** Dag.  
**Marina Prevot:** Pode pôr o Fabrício também, acho importante. E aí Max, é bom o Vini participar também, tá? Você e o Vini.  
**Max Barroso:** Tá, eu deixo ali a página também.  
**Marina Prevot:** Como  
   
 

### 00:31:52

   
**Renan Santos:** Eh  
**Marina Prevot:** vocês?  
**Renan Santos:** Eh coloquei aqui quem eu librei Depois pega o agenda e pode atualizar, tá? Eu já vou colocar opcional todos que estão com bloqueio de agenda aqui. Aí a gente se organiza menos Aurélio, obviamente que precisa participar e a Dani que tá, apesar de tá com conflito, eu vou manter, tá? Tô entendendo que ela deveria participar. Ah, e aí vocês adicionam mais pessoas lá depois, tá? O essa agenda é para falar especificamente então de dados de identify,  
**Marina Prevot:** É para falar de padrão,  
**Renan Santos:** certo?  
**Marina Prevot:** como vai ser o padrão eh de eventos na CDP, se ele vai mudar ou não. Se ele mudar,  
**Renan Santos:** Так.  
**Marina Prevot:** a gente mapeia o que precisa ser mudado e entende a complexidade e o tamanho do projeto. E aí a gente pode já entrar no detalhe de identify, que ele não tá mapeando identifi aí.  
**Max Barroso:** E um ponto aqui, acho que um adendo também para depois eh ter 100% de certeza do que funciona no NARAZ, tá ligando com as outras plataformas. Claro, é que eu posso começar a testar aqui também Mari, Ren criar ali esses eventos já meio que fiquícios dentro da Brazy.  
   
 

### 00:33:40

   
**Max Barroso:** de staging para ver o que eu consigo segmentar mesmo, ver o que eu consigo trabalhar, porque a gente sabe que às vezes ali tem algumas limitações, né? Então também depois que a gente definir alguns eventos, alguns tipos de funcionamento, eu posso utilizar ali o Liquid, utilizar a linguagem programação proprietária ali da Brace para ver o que a gente consegue também utilizar mais dinâmico ali e não gerar retrabalho também para todo mundo, tá?  
**Marina Prevot:** Então, deixa eu ver. A ideia é entender se o CDP vai mudar o padrão para seguir o que o Aurélio desenhou. Se sim, entender o tamanho do que muda para CRM. É quantos times estão envolvidos, que precisa ser moldado e como e por fim como ficam os traços de identify que nos  
**Victor Valar:** Eu acho que é bem importante,  
**Marina Prevot:** estão não  
**Victor Valar:** Fabrício, est nessa reunião, tá? Na verdade, acho que se não tiver na reunião, eu acho que ela não deveria acontecer.  
**Renan Santos:** Ele tá com não working hours aqui,  
**Victor Valar:** É,  
**Renan Santos:** mas aí a gente manda lá no canal e revisa quem que vai conseguir.  
**Victor Valar:** é,  
**Renan Santos:** É o horário que o horário  
**Marina Prevot:** É porque ele tá em outro fuso. Provavelmente é por isso.  
**Renan Santos:** pode.  
   
 

### 00:35:05

   
**Victor Valar:** é,  
**Max Barroso:** É o usad,  
**Victor Valar:** é,  
**Max Barroso:** né?  
**Victor Valar:** é porque tá rolando umas divergências ali entre Fabrício e Aurélio, então não sei se trazer só o Aurélio para fazer essas definições vai ser suficiente, tá?  
**Renan Santos:** Só deixa terminar a descrição. Já dou uma olhada de novo.  
**Marina Prevot:** Acho que tá fora do fundo. Que é isso? enquanto não definir esse padrão, a gente não sabe bem ficar cego do que como a gente vai seguir. Então é isso, vamos conversar e e ver como que fica daqui pra frente. O que que a gente precisa levar aqui do nosso lado, só para reforçar? São essas esses mapeamentos, né, do que que é evento, do que que é traço, o que que é essencial e o que não é, certo?  
**Renan Santos:** Acho que é isso, principalmente o que é essencial, eh, já olhando tanto o bloquinho para V1, que que é essencial para V1, que quanto a gente conseguir reduzir na V1, melhor. E e daí pra pro futuro, se todos ali eu preciso obrigatoriamente pro futuro ou tem algum outro ali que eu poderia eh desconsiderar,  
**Marina Prevot:** Boa.  
**Renan Santos:** por exemplo,  
**Marina Prevot:** V1.  
   
 

### 00:36:17

   
**Marina Prevot:** Você tá considerando o teste que só é só pros lisouro ali,  
**Renan Santos:** de abril, isso até a data de 6 de abril,  
**Marina Prevot:** tá?  
**Renan Santos:** o que que seria obrigatório. E aí, lembrando que um teste vai passar poucos leads só para validar se a arquitetura funciona e não vai ficar ligado por muito tempo passando leads. Seria só esse teste inicial,  
**Marina Prevot:** E aí, a V2 seria o  
**Renan Santos:** mas P2 a gente já começaria a incluir algumas outras coisas,  
**Marina Prevot:** quê?  
**Renan Santos:** tá? não tem uma um teoscopo fechado ainda, mas a gente vai aumentar features. Então, eu consegui colocar features na aplicação que me permitem ter clientes diferentes do perfil ouro. Então, o cliente que é que não é isento de algum documento, por exemplo,  
**Marina Prevot:** Tá.  
**Renan Santos:** eu vou colocar uma feature para que ele envie esse documento, então eu posso tentar passar esse cliente também. e entre outras melhorias que a gente vai ter essa questão de  
**Marina Prevot:** Tá.  
**Renan Santos:** dados.  
**Marina Prevot:** Então eu acho que CRM é mais para V2, né, Max? A gente entendido que V1 não impacta CRM.  
**Max Barroso:** É bem, eu acredito que sim, tá? Acho que é mais é discutir mais tipo e essa definição também do que vai ser identifiad, que vai ser track para tipo eu penso que tipo, putz, tem coisas ali que a talvez a gente esteja mandando com identify porque hoje tá esse funcionamento meio pets,  
   
 

### 00:37:35

   
**Max Barroso:** meio meio braze e tipo talvez passa tudo ser evento e a gente fazer alguns trabalhos aqui dentro de quase eventos da Brace para entender melhor, enfim.  
**Marina Prevot:** Então assim, não se preocupe tanto com V1, tá, Renan? É mais, é mais V2, mas como é muita coisa, é legal a gente já mapear porque vai demorar pra gente fazer por aqui. Eh, Max, você consegue fazer essa doc pra gente conversar na  
**Max Barroso:** Sim,  
**Marina Prevot:** terça?  
**Max Barroso:** eu vou conversar com Vini agora e aí a gente faz esse mapeamento daí do que a gente precisa  
**Marina Prevot:** Tá.  
**Max Barroso:** ali para trabalhar.  
**Marina Prevot:** Se precisar de ajuda para explicar pro Vini, pode me chamar, tá?  
**Max Barroso:** Tá.  
**Marina Prevot:** Qualquer coisa me chama.  
**Max Barroso:** Tá. Então beleza.  
**Marina Prevot:** M.  
**Max Barroso:** Pode deixar.  
**Renan Santos:** Bom, vou manter então a agenda às 9 de terça-feira, tá? Eu tô me incluindo como opcional nela, desde que ele consiga consiga participar. Acho que eu eu me viro ali com gravações, tá? E aí fica à vontade para adicionar mais pessoas. Acho que eu deixei liberado aqui.  
**Max Barroso:** M.  
**Renan Santos:** Eh,  
   
 

### 00:38:43

   
**Marina Prevot:** M.  
**Renan Santos:** acho que até aqui fechou. Não sei se vocês têm algum outro assunto de dependência nossa que era isso. Eh, no front ali a gente tem um uma discussão ainda para ver se vai usar o Vent track ou segmento diretamente. Eh, por quê? Porque na esteira atual a gente usa track, em benefícios eles não usam. E a gente tá se baseando muito em microfrontins que já foram criados benefícios. Inclusive alguns a gente não vai modificar, a gente vai usar o original que benefícios outros.  
**Marina Prevot:** Tá  
**Renan Santos:** Então a gente não teria uma padronização muito clara pro front,  
**Marina Prevot:** esse.  
**Renan Santos:** mas eu entendo que o front não é blocker para vocês nem nada,  
**Marina Prevot:** Então, ah,  
**Renan Santos:** né?  
**Marina Prevot:** lembra só que eles só aqueles três eventos de mídia que a gente precisa manter via eventar que é o lead porque vem da de acquisition, mas tem o PQ e o AC,  
**Renan Santos:** Mas é esse entendido que é o de backend a gente pega mesmo,  
**Marina Prevot:** né?  
**Renan Santos:** precisa ser especificamente do front.  
**Marina Prevot:** Esse vai continuar track, né?  
**Renan Santos:** É sim API,  
**Marina Prevot:** Ap show.  
**Renan Santos:** no caso.  
**Marina Prevot:** Não, esse aí é legal não mudar.  
   
 

### 00:39:42

   
**Marina Prevot:** Agora os de front, só tem uma coisa que eu noto, tá Renan, os eventos de fronte de benefits não correspondem muito à realidade, tá? Eles são muito discrepantes do back end. Então, só tem que validar se for fazer direto, porque lá eles têm tanta diferença, tá tão esquisito assim. Então eu entendo não querer usar event, mas é só garantir que a coleta tá precisa e não copiar exatamente o que eles fazem lá do jeito que tá hoje.  
**Renan Santos:** Mas o track não garante que o dado vai correto, né?  
**Marina Prevot:** Não. Eh, assim, Fronte sempre vai ter diferença, a gente sabe disso, tá? Mas o que eles fizeram lá realmente tá muito discrepante da realidade. Quando eu precisei analisar alguma coisa, eu não sei se a Elibe tá certa, tá, mas é só o baseline do que a gente tem hoje. Então é só garantir, enfim, a qualidade do que a gente coleta ali. a gente pode testar, ver qual que coleta melhor, enfim, entender  
**Renan Santos:** Não é que é que resumindo bem,  
**Marina Prevot:** que  
**Renan Santos:** a libr ela só padroniza propsta propriedades e tudo Mas acho que ela não faz nenhuma validação adicional. A a a API mesmo, ela faz, ela tem uma validação, ela inclui o ID,  
   
 

### 00:40:51

   
**Marina Prevot:** é  
**Renan Santos:** eh, o ID unificado, tudo mais lá, mas a LIB ela não tem esse papel, tá? A Lib ela mais padronização. Então, se tá errado o volume de eventos que eles estão emitindo, é algum erro da emissão deles lá.  
**Marina Prevot:** boa. Uma  
**Renan Santos:** Só que tem delas que a gente não vai consegu fugir,  
**Marina Prevot:** coisa,  
**Renan Santos:** tá? Acho que documentoscopia, biometria, que que é feito lá, vai ser exatamente o evento que eles enviam. Não tem muito  
**Marina Prevot:** uma coisa que eu noto sobre a liba bem,  
**Renan Santos:** seguro.  
**Marina Prevot:** tem times que não, que falam que, ah, não, eu não consigo mexer porque isso vem da Lib e já meio que tá chumbado.  
**Renan Santos:** Tem times que vão lá na liga e atualizam para que eles precisam e tem times que não, tipo, tá lá  
**Victor Valar:** Tam.  
**Renan Santos:** aberto.  
**Marina Prevot:** É, não é só para entender qual que é a função da Lib, né? Cada um faz de um jeito. É só essa minha meu questionamento.  
**Renan Santos:** É que a a libha um dono lá no início, tá? Quando ela foi criada. Era era o PNG.  
   
 

### 00:41:43

   
**Renan Santos:** PG tinha um cuidado para para aprovar os PRs, para definir e tudo mais. Uma vez que deixou de ter dono, eh, deixou de ter padrão.  
**Victor Valar:** Então não deixa.  
**Renan Santos:** Então,  
**Victor Valar:** Então eu sou eu sou dono.  
**Renan Santos:** não, não, mas eu digo assim, eh, você não aprova todos os perg,  
**Marina Prevot:** อ  
**Renan Santos:** entendeu?  
**Victor Valar:** Não, não, não, não. Eu não posso.  
**Renan Santos:** Se é então tipo,  
**Victor Valar:** Eu sou dono não oficial. Eu não sou não sou oficial.  
**Renan Santos:** se é que existe um fala, eu preciso de um campo novo nesse evento aqui eles vão lá e colocam o campo novo, a gente aprova e beleza, não vou ficar questionando se não é seu.  
**Victor Valar:** É, exatamente. Não, na verdade eles são acquisition é o masedor.  
**Renan Santos:** Então,  
**Victor Valar:** Inclusive eu tô fazendo um PR aqui agora para essa negócio,  
**Marina Prevot:** Sim.  
**Victor Valar:** mas eh para suportar o personal ID, que é que é um dado que or quer mandar aí nessa  
**Marina Prevot:** E aí,  
**Renan Santos:** ó, então a chamã  
**Marina Prevot:** Val, que que você acha?  
**Victor Valar:** iniciativa.  
**Marina Prevot:** Você acha que vale manter o Líbio ou manda direto?  
   
 

### 00:42:27

   
**Marina Prevot:** Você que tá mais habituado com a aplicação,  
**Victor Valar:** Não entendi que que que eu  
**Marina Prevot:** ele tá falando de eventos de fronte nessa nova esteira.  
**Victor Valar:** acho.  
**Marina Prevot:** se manda pela event track libreto para  
**Victor Valar:** Eh, não tem que usar a liberar  
**Marina Prevot:** segment.  
**Renan Santos:** A gente a gente vai usar parçamento.  
**Victor Valar:** a lib. A lib é um rapper em volta desta segment, então não tem porque não usar.  
**Renan Santos:** Alibia  
**Victor Valar:** E a Lib tem o papel de resolver userino. Essa é uma das  
**Marina Prevot:** Ah, isso é importante, tá, René?  
**Victor Valar:** principais.  
**Marina Prevot:** Essa resolução de Uered é bem importante pra gente.  
**Victor Valar:** E pelo que eu entendi do que o horário tá querendo fazer, ele tá querendo mandar só o personal ID como ID de identificação. E aí, por isso inclusive que eu tô mexendo, fazendo um PR aqui para justamente fazer com que a LIB suporte o  
**Marina Prevot:** Tá, mas ele,  
**Victor Valar:** personal.  
**Renan Santos:** e fronte também,  
**Marina Prevot:** mas só uma dúvida,  
**Renan Santos:** né?  
**Marina Prevot:** Val, isso não vai mexer no user ID que a gente tem hoje, né?  
**Renan Santos:** deveria  
**Victor Valar:** Ali o personal ID vai se resolver em user ID.  
**Marina Prevot:** Tá, ele vai virar o user ID.  
   
 

### 00:43:27

   
**Renan Santos:** isso.  
**Marina Prevot:** Ah,  
**Victor Valar:** Isso,  
**Marina Prevot:** tá.  
**Renan Santos:** Boa.  
**Victor Valar:** isso.  
**Renan Santos:** Final.  
**Victor Valar:** É,  
**Marina Prevot:** Não,  
**Renan Santos:** Finalmente  
**Marina Prevot:** é porque se a gente perde esse user aí de segment,  
**Victor Valar:** finalmente.  
**Marina Prevot:** a braze caga totalmente assim, ela  
**Victor Valar:** É, não, a ideia  
**Renan Santos:** é que o user de nunca foi padronizado, né? Esse era o problema maior mesmo paraa LIB, assim, a gente não tinha um padrão de ardia, eh, tanto que a LIB tinha que definir lá, né? A gente, esse da Liba parte, né, Val? Não é nenhum base de produto.  
**Victor Valar:** É uma base a parte. A gente teve uma atualização desse serviço um tempo atrás, acho que um ano atrás, essa era uma lâmpida que rodava lá na WS, mas o Fabrício refez esse serviço. Agora é uma é uma PI lá no núcleon. Eh, e aí tem uma base que que é uma PI justamente para resolver esse user ID. E aí você pode fornecer diversos IDs e ele retorna, ela retorna em user ID. Então você pode dar o jacante ID, você pode dar applyer ID, pode dar CPF, e-mail, telefone,  
   
 

### 00:44:23

   
**Renan Santos:** uma uma dúvida aí sobre user no contexto de vocês, tá? Eh, o person ele pode ter uma person para várias lápis. Eh, para vocês faz mais sentido ser a person mesmo, a pessoa tela associada o ID que identifica a pessoa. Mesmo que ela entre no na na faça, sei lá, várias outras vezes, ela passa por educação, você sabe que foi a mesma pessoa que passou. É isso,  
**Marina Prevot:** Sim,  
**Renan Santos:** né? É. Então,  
**Marina Prevot:** sim.  
**Renan Santos:** o pers é o ideal mesmo.  
**Marina Prevot:** Na segment a gente agrupa pessoas e não leades. O lead a gente faz de outra forma.  
**Renan Santos:** Mas aí o pô, e o que você tá fazendo, Valar? Vai pegar esse person ID direto da LIB. Não precisa que o as aplicações front mandem esse person ID. É isso.  
**Victor Valar:** Não, não. É, as aplicações ainda precisam enviar quando elas for vão, quando qualquer aplicação vai enviar um evento, você envia os dados do evento, mais algum identificador pr você ter pelo menos um. Eh, ele pode ser e-mail, telefone, CPF, Geent ID, appar e agora eu tô incluindo o Person ID. Então, toda vez que envia um evento, tem que ter pelo menos um desses.  
   
 

### 00:45:25

   
**Victor Valar:** A não ser que você em algum step anterior isso já aconteceu e aí que aí que entra lip. Se algum step anterior no fronte alguém já enviou um evento com essa identificação,  
**Marina Prevot:** Eh,  
**Victor Valar:** o próprio ST segment já salva o user ID ali e nos cooks no local storage.  
**Renan Santos:** Não,  
**Victor Valar:** Não precisa ficar reenviando em todos os eventos isso.  
**Marina Prevot:** só uma coisa importante, a gente fez um ajuste na época da migração Brazy, que era o user ID, ele só era enviado em evento, né? Eh, ficava anônimo ID até de fato ali a conclusão do lead. A gente não tava mandando user ID em nenhum evento anterior. Isso continua valendo.  
**Renan Santos:** mano. Hoje vai ter atual.  
**Marina Prevot:** É, então não manda. É isso que eu tô falando. Continua assim. Vai continuar assim. Anônimo. Usar ID até a pessoa fazer o lead. Quando a pessoa faz o lead, aí manda o  
**Victor Valar:** Não, não. O que o que o que o que aconteceu nessa mudança é que é o seguinte, a gente tava criando user ID antes da gente saber se o e-mail ou se o telefone da pessoa estavam certos.  
**Marina Prevot:** Isso.  
   
 

### 00:46:19

   
**Victor Valar:** Mudou. Então agora o pessoal antes antes de ter a verificação de e-mail ou verificação de telefone eh a gente manda ela unverified cellphone, né? Unverified email. Aí e aí a gente usa só ela não vai para isso. Aí depois quando essa verificação acontece de fato, aí sim a gente cria o user adin.  
**Marina Prevot:** Bom, isso continua, né?  
**Victor Valar:** Sim. Mas aí com o person, né?  
**Marina Prevot:** Assim  
**Victor Valar:** Se você tem o person e não é não tem um unverified personal ID, não precisa, né?  
**Renan Santos:** Tá, esse campo não é obrigatório não,  
**Marina Prevot:** aqui.  
**Renan Santos:** né? Ser personal ID no user ID para todos os eventos,  
**Victor Valar:** Não,  
**Renan Santos:** né?  
**Victor Valar:** não é, é obrigatório ter um identificador, mas a LIB faz justamente o papel de não tornar obrigatório em todo o envio,  
**Renan Santos:** Так.  
**Victor Valar:** porque ela salva nos cooks e aí ela verifica se tá no cook, isso antes e adiciona automaticamente para você.  
**Marina Prevot:** É, é que é que eu lembro que a partir do momento que ele salvava useria, ele salvava o CPF e o telefone, mesmo que eles estivessem errados. Então a gente fez isso para ele não salvar nenhum dado errado.  
   
 

### 00:47:17

   
**Victor Valar:** É,  
**Marina Prevot:** Eu só preciso que isso continue valendo, tá? Que a gente não salve dado errado ainda, porque senão a gente manda e-mail pras pessoas erradas. Yeah.  
**Victor Valar:** é isso. Precisa aí, precisa ter ali uma validação na no formulário, sim, né? Precisa acontecer igual a gente fez para qual foi qual produto que a gente fez isso a última vez, eu já nem lembro mais. Acho que foi na ã consegui nada novo. Acho que foi isso,  
**Marina Prevot:** Não foi na Braz,  
**Victor Valar:** né?  
**Marina Prevot:** a gente mudou para todas as BU.  
**Victor Valar:** Ah, bom. Então é  
**Marina Prevot:** Então é só garantir que com essa mudança do person isso continua valendo,  
**Victor Valar:** isso.  
**Marina Prevot:** tá? Aí não tem nenhuma alteração nesse sentido.  
**Victor Valar:** É, eu acho que não, porque a gente vai criar com base no Personal ID, né? Se for se utilizado só o personal ID, eu não sei em que momento que ele é gerado, não sei quando que.  
**Renan Santos:** varia,  
**Victor Valar:** E aí?  
**Renan Santos:** varia conforme a BU, cara.  
**Victor Valar:** É isso.  
**Renan Santos:** E nem toda BU vai, acho que toda BU hoje tem, né?  
   
 

### 00:48:08

   
**Renan Santos:** Talvez seguros não tinha ali, mas se eles estão indo para lá, eles vão ter vou ir para person, mas acho que eles já tão usando a person também. Eh, não, beleza. Aí, enfim, vocês que definem, tá? Eh, eu perguntei muito essa questão do usid porque no passado eu pesquisei lá doc lá deles e tinha um problema com você passar um user ID direto no track, porque uma vez que você passa ele, você não consegue substituir, coisas assim, sabe? Isso o user ad eh não o que a gente ajusta lá no na liv o a o stk da segment ele tem um dois formatos para você passar, né? Um é o objeto e com esse objeto ele mesmo gera o user adfine o user ad e tem uma opção em que o primeiro parâmetro é o user ad. Aí tinha alguma coisa que relacionar a isso que a gente queria usar na época, mas se usasse uma vez que marcasse, você não conseguia sobrescrever depois, enfim. Mas detalhes passado já não sei se faz sentido  
**Marina Prevot:** que era por conta desse desse negócio de se você salvava o user ID com CPF errado,  
**Renan Santos:** isso.  
**Marina Prevot:** ele ia salvar esse CPF errado e não ia mais mudar.  
**Victor Valar:** É, acho que era isso aí mesmo.  
   
 

### 00:49:15

   
**Renan Santos:** Boa. E outro problema de usar o CPF comer disck que eu tá pegando CPF da pessoa como identificador também, né? Não era tão mal. Mas enfim, o tô eu tô olhando muito pra antiga aqui, tá? Que é o que eu que é o que tem implementação na nova a gente vai variar, tá? A gente vai ter o microfone change ali de documento, de identidade e deetria, que eu não vou atualizar ele para usar o a libra. Então ele vai continuar enviando evento qualquer que seja o evento que ele envia hoje. Inclusive se hoje lá tiver dizendo que a BU é benefit vai ter esse problema, tá? E a gente não vai conseguir lidar com isso porque o time responsável não vai mexer nessa  
**Marina Prevot:** É, e aí que eu digo,  
**Renan Santos:** aplicação  
**Marina Prevot:** gente, de novo, voltando pro mesmo ponto. Se for mudar o padrão da CDP, vai ter que mudar para LIB também.  
**Renan Santos:** por fronte diz, né?  
**Marina Prevot:** É porque senão vai entrar coisas inconsistentes ali.  
**Renan Santos:** Isso é de boa, mas eu definiria a partir do que vocês forem discutir no back mesmo na terça-feira lá, se for mudar a muda, a gente muda a libre, porque mudar libre é mais fácil, né?  
   
 

### 00:50:17

   
**Renan Santos:** Imagina só perto histórico,  
**Marina Prevot:** É,  
**Renan Santos:** talvez de, sei lá,  
**Marina Prevot:** vai, vai ter uma quebra ali.  
**Renan Santos:** vai ter um monte de dash, vai ter um monte de dashbard, talvez que é que eu tô pensando na amplitude, né? Mas imagina que o mixpen já tenha também um monte de dashboard, considerando aqueles valores que vão ter que ser alterados  
**Marina Prevot:** Totalmente. E aí vem o segundo ponto da migração,  
**Renan Santos:** para  
**Marina Prevot:** tá? Não é só CRM e mídia paga. Também tem o mix panel. A gente vai ter que refazer todos os dashes ali. Então, levar isso em consideração também.  
**Renan Santos:** beleza?  
**Marina Prevot:** M.  
**Renan Santos:** É, uma vez que seja definido, depois a gente puxa essa alteração para lib, pro front, para para todo mundo usar lib, enfim, a gente ver o que fica melhor.  
**Marina Prevot:** Combinado.  
**Renan Santos:** O bom é que esteira nova pode ser feita do zero, ela pode aproveitar para fazer repadronizar e tal, seja com lib, sem lib, a gente já seguir com uma estrutura é melhor que dá para usar de exemplo do futuro para outras, tá?  
**Marina Prevot:** total. Eu acho que a gente tá usando coisas legadas há muito tempo e a gente vai ter oportunidade de refazer tudo agora.  
   
 

### 00:51:15

   
**Marina Prevot:** Isso realmente é muito bom.  
**Renan Santos:** Acho que só tá comprado com a ideia mesmo do front usar eventos segment e tals, com liv, sem liv, independente, porque produto usa isso no mixpor e é o único caminho que eles têm hoje para poder trackar, né? Então, view de tela e no mínimo os cliques nos botões da tela, a gente precisa enviar mesmo ainda esse evento, independente do padrão,  
**Marina Prevot:** Sim.  
**Renan Santos:** para que eles consigam acompanhar lá no futuro.  
**Marina Prevot:** É, mas é importante ter padrão,  
**Renan Santos:** Deixa mesmo.  
**Marina Prevot:** senão eles não vão conseguir montar os dashboards direito e não vão ver do jeito certo,  
**Renan Santos:** Ah, mas é MVP. MVP, sabe? Tipo, a gente monta agora, eles montam o dashbo por S para agora e sabem que é temporário.  
**Marina Prevot:** entendeu?  
**Renan Santos:** Então, no futuro, eles, ó, em algum momento a gente vai refazer alguma coisa aqui de estrutura, o desper vai precisar ser refeito. Então, acho que não tem tanto problema com  
**Marina Prevot:** Tem tem um pouquinho para de custo,  
**Renan Santos:** isso.  
**Marina Prevot:** tá?  
**Renan Santos:** Ah, é baixo. É baixo. Boa. Beleza, fechou. Então, na terça a gente conversa.  
   
 

### A transcrição foi encerrada após 00:52:25

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 jul. 27, 2026

## **core-component- tech alignment**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA3MjdUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?usp=drive_web&tab=t.cansf1e3t6uo) 

  
  

### **Resumo**

Discussão sobre falhas técnicas e observabilidade resultou na decisão de priorizar melhorias de infraestrutura e funis.  
  
**Análise de falhas técnicas**  
Erros de política e instabilidade na fila de aquisição indicam falta de métricas para diagnóstico preciso. O sistema carece de dados para isolar causas raiz definitivas.  
  
**Problemas de visibilidade funil**  
Falhas na tela de dados bancários e discrepâncias em dashboards dificultam o rastreamento do funil. Identificou-se uma queda de 92% entre as etapas de PIX e contrato.  
  
**Priorização de infraestrutura focada**  
A prioridade foi alterada para focar exclusivamente na melhoria da observabilidade e métricas antes de realizar qualquer correção técnica corretiva.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Solicitar suporte Acquisition: Contatar o time de acquisition para investigar falhas de emissão e visibilidade de dados.
  - \[Renato Filippelli\] Investigar logs: Analisar registros de erro marcados como informativos no sistema de Auto Equity.
  - \[Mateus Alcova\] Corrigir tela branca: Investigar e solucionar o travamento na interface após a etapa de dados bancários.
  - \[O grupo\] Mapear eventos: Verificar junto aos especialistas a configuração de envio de eventos de etapa para o Mixpanel.
  - \[O grupo\] Analisar drop funil: Identificar as causas da queda acentuada de 92 por cento de usuários no funil entre Pix e contrato.
  - \[Marcelo Rodrigues (Marcelinho)\] Solicitar acesso: Pedir liberação para a réplica da base de dados da LAP visando melhor diagnóstico.

  
  

### **Detalhes**

  - **Problemas Técnicos e de Política**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli discutiram falhas recentes no processamento, incluindo um erro de política onde variáveis do output foram removidas, causando erros no sistema devido à obrigatoriedade desses dados, situação que já conta com um pull request de correção enviado por Edu. Adicionalmente, foi abordado um comportamento anômalo ocorrido na segunda-feira na fila de aquisição (Aquisition), onde um "restart" do pod restabeleceu o funcionamento, sugerindo uma falha na ação de completar o fluxo que ainda carece de métricas suficientes para um diagnóstico definitivo ([00:00:08](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.5xfkrckc3mmm)).
  - **Investigação do Problema de Aquisição**: O grupo analisou as dificuldades técnicas identificadas no processo de segunda-feira. Marcelo Rodrigues (Marcelinho) confirmou que, após análise, não houve falha na emissão de eventos via Kafka, pois os dados foram recebidos corretamente. O problema foi isolado no produto Auto Equity ("Autoec"), enquanto outros produtos como Payroll operavam normalmente. Marcelo Rodrigues (Marcelinho) está refinando as métricas com auxílio de inteligência artificial para obter evidências mais claras e pretende solicitar suporte ao time de aquisição para investigar a visibilidade do lado deles ([00:01:54](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.bil8ebz00mej)).
  - **Redirecionamento de Prioridades**: A equipe debateu a necessidade de reorganizar as prioridades atuais para focar no aumento da quantidade de leads e na elegibilidade dos clientes, em detrimento de atividades futuras. Renato Filippelli sugeriu colocar o "Spike" da "Persons V2" em espera ("standby") para concentrar os esforços da equipe em melhorias de infraestrutura e observabilidade, visando maximizar a origem de leads na jornada atual ([00:03:47](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.3e1141bfdpl8)).
  - **Análise da Falha na Tela de Dados Bancários**: Mateus Alcova relatou um erro de interface onde usuários enfrentam uma tela branca após o processamento de dados bancários. Com base em um relatório de análise de Kidela, que utilizou métricas de performance da API do navegador via DataDog, observou-se que o sistema retorna um erro 409 de conflito, indicando que o usuário tenta finalizar um passo de forma indevida ou que o redirecionamento falhou. Marcelo Rodrigues (Marcelinho) e Mateus Alcova destacaram que a ausência de uma visão de funil nas ferramentas de observabilidade dificulta a identificação precisa da causa raiz ([00:06:28](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.o2oithqlkwxm)).
  - **Avaliação do Funil e Dashboards**: Marcelo Rodrigues (Marcelinho) e Mateus Alcova compararam dashboards da esteira antiga e da nova, apontando problemas de nomenclatura que dificultam a identificação correta da esteira. Foi identificada uma queda significativa (92% de drop) entre as etapas de Pix e contrato, onde também estão localizadas as políticas de aprovação. O grupo enfatizou a necessidade de cruzar os dados de backend com as visualizações do funil para determinar se a evasão dos usuários é decorrente de recusas automáticas de política ou de falhas na interface ([00:14:51](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.8q9fwksyzm26)).
  - **Integração de Eventos e Rastreamento**: Foi discutida a falta de envio de eventos de "step" para o Mixpanel através do Segment e "User Track". Renato Filippelli observou que a equipe envia todos os eventos do Auto Equity para o "User Track", mas suspeita de falhas no mapeamento de destino ou nas configurações da fonte ("source"). Foram mencionados Víctor Valar e Fabrício, do time de dados, como responsáveis por essas integrações. Ficou estabelecido que, para que o funil seja rastreado corretamente, os eventos precisam estar devidamente cadastrados e configurados no sistema para evitar o descarte automático dos dados ([00:18:20](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.q5cu93bbyxj)).
  - **Próximos Passos e Alinhamento**: Para concluir, o grupo concordou que a prioridade imediata é melhorar a visibilidade das métricas e o funil de conversão antes de qualquer tentativa de correção técnica, evitando ações baseadas em suposições. Marcelo Rodrigues (Marcelinho), Renato Filippelli e Mateus Alcova decidiram levar essa discussão para a reunião diária ("daily") para alinhar os próximos passos e buscar o acesso necessário à base de dados da LAP para facilitar o diagnóstico dos problemas ([00:29:15](https://docs.google.com/document/d/1mXBUUuLtBcDRW6mywGV2h6holm_7lFbiGPBxm0Wruag/edit?ouid=108913238464406425154#heading=h.wv8jtipzvai5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_F-UvzbC2dFouHN2o2LJDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 27, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:08**

  

**Marcelo Rodrigues (Marcelinho):** Bom dia.

**Renato Filippelli:** Ei, Marcel, beleza?

**Marcelo Rodrigues (Marcelinho):** Beleza aí.

**Renato Filippelli:** Beleza.

**Marcelo Rodrigues (Marcelinho):** É, cara, eu tive que ficar empurrando aqui, mano, para sair o pósmo, hein, cara. Galera não tá mais nem aí, cara. Qual é teu número? Ah, meu lado, ó. Vê aí. Caramba, velho. E aí?

**Renato Filippelli:** Mas que que afinal foram vários problemas? É isso? Mais um, não é

**Marcelo Rodrigues (Marcelinho):** Foi mais de um. Aquele outro lá da o o que veio no meio da semana,

**Renato Filippelli:** verdade?

**Marcelo Rodrigues (Marcelinho):** aquele lá era o problema na política. Erraram a mão lá e tiraram minhas variáveis do output.

**Renato Filippelli:** Aham.

**Marcelo Rodrigues (Marcelinho):** Aí começou a capotar porque é obrigatório até no no dentro do 10 começou a dar erro, né? Que é obrigatório ter aquele minhas variáveis.

**Renato Filippelli:** M.

**Marcelo Rodrigues (Marcelinho):** Aí o Edu já mandou até um PR corrigindo.

  
  

### **00:01:03**

  

**Marcelo Rodrigues (Marcelinho):** Eu mandei aqui também, soltei o coiso para lá. Aí ele fez um melhor lá, fal o teu. Agora o outro problemático é o de segunda-feira, cara,

**Renato Filippelli:** Já

**Marcelo Rodrigues (Marcelinho):** que a gente não sabe. Eh, lembra aquele exition? Não foi aquele problema do pod, cara. O,

**Renato Filippelli:** que

**Marcelo Rodrigues (Marcelinho):** tipo, o restart coincidiu, né? Quando ele deu restart lá, ele foi. Eu acho que tem alguma coisa aí, tá? Mas não foi aquele fato que eu falei de completed, sabe? O problema não tava na emissão do evento, o problema tava na ação do fonte de completar. Então tem alguma treta que tá impedindo acho que a tela de completar, talvez tá dando algum erro no leador, impedindo completar, entendeu? Quando ele entra nesse estado de falha ali, aí você dá o restart no pód, ele volta a funcionar.

**Renato Filippelli:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Agora, onde é isso? Não tem métrica suficiente para isso.

  
  

### **00:01:54**

  

**Marcelo Rodrigues (Marcelinho):** Eu tava coletando aqui, cara. Fique cozinhando aqui, ó. Tem mando o token aí com aí a o óculos. É devagarzinho também para análise, viu, cara? O FOR era bom. O óculos eu não senti força não, cara. Não,

**Renato Filippelli:** Ну что?

**Marcelo Rodrigues (Marcelinho):** ele dá umas patinadas monstra, cara. Ele confunde. Eu achei estranho, cara.

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Não tive boa experiência não, pelo menos para análise, mesmo rolando com a skill do Systematic Debuging.

**Mateus Alcova:** Bom dia,

**Marcelo Rodrigues (Marcelinho):** Bom

**Mateus Alcova:** pessoal.

**Renato Filippelli:** E aí,

**Marcelo Rodrigues (Marcelinho):** dia,

**Renato Filippelli:** Mati? Hoje é só nós.

**Mateus Alcova:** Tranquilo. Ô, Marc, você tá falando de qual o problema, cara?

**Marcelo Rodrigues (Marcelinho):** o do BOP da segunda-feira.

**Mateus Alcova:** А

**Marcelo Rodrigues (Marcelinho):** Tem alguma treta lá, acho que lá do lado de Aquisition, cara.

  
  

### **00:02:36**

  

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Aí ia pedir pro, eu tava coletando aqui mais evidência aqui para mandar para ele, porque tipo não foi primeiro a gente tinha achado que era problema na emissão do evento, no Cafkaa, né? no emitido Kafca não era abrindo os números aqui, tudo que foi emitido foi recebido.

**Renato Filippelli:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Então, tipo, a emissão tá batendo, não tem não teve falha de emissão do evento. O que, o que teve uma queda só para autoec, inclusive tava medindo lá vários. Foi só em autoe que teve uma queda, payroll tava normal, eh tinha outros produtos que estavam normais também. Então,

**Mateus Alcova:** Crack.

**Marcelo Rodrigues (Marcelinho):** eu tô cozinhando mais a métrica aqui com com a IA aqui, eh, para dar um ajustezinho ali para deixar mais clara a evidência ali, né? Porque às vezes tem sido meio verbosa ali. E aí eu vou pedir uma ajuda de novo lá para pessoal de acquisition lá para ver, porque é do lado deles lá, não é do nosso assim, tipo, cara, tem alguma coisa do lado de vocês, né?

  
  

### **00:03:47**

  

**Marcelo Rodrigues (Marcelinho):** Não tá emitindo aí. precisa melhorar a visibilidade lá do lado deles, né?

**Renato Filippelli:** Boa. Vocês têm algum ponto pra gente trocar uma

**Marcelo Rodrigues (Marcelinho):** Então, eh,

**Renato Filippelli:** ideia?

**Marcelo Rodrigues (Marcelinho):** que que a gente, o que que falta pra gente focar? tava conversando com o MAT desse ponto da gente focar assim, cara, vamos ver o que que tem que fazer de atividade e dar suspende nas outras pra gente focar nessa parte aí de aumentar a quantidade de leads.

**Renato Filippelli:** Mhm.

**Marcelo Rodrigues (Marcelinho):** E aí a gente precisava ver o que que falta ali, o que que tá em ainda pendente, né? O o Vini me marcou numa trad ali, mas eu não consegui ainda retomar. Ele pediu ajuda ali para evoluir.

**Renato Filippelli:** Isso na na visão de trazer mais leades na jornada, né? O que que a gente pode fazer para trazer mais leaders? Além do que a gente tá puxando,

**Marcelo Rodrigues (Marcelinho):** Isto

**Renato Filippelli:** sei lá, de fallback, essas coisas, algo mais técnico,

**Marcelo Rodrigues (Marcelinho):** não até não,

**Renato Filippelli:** a gente

  
  

### **00:05:02**

  

**Marcelo Rodrigues (Marcelinho):** até esse mesmo assim. Será que a gente consegue reorganizar pra gente,

**Renato Filippelli:** Podzie.

**Marcelo Rodrigues (Marcelinho):** o time todo atacar essa parte para acelerar de repente, a vez da gente ficar olhando algumas outras coisas futuras? Porque eu acho que algumas atividades em andamento são importantes, mas não são para agora.

**Renato Filippelli:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Acho que a gente tem esse essa grande treta agora que é essa questão da de aumentar aí a quantidade, né? E para aumentar a quantidade tem que aumentar a elegibilidade,

**Renato Filippelli:** Aham.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** É, eu acho que a gente pode tentar pegar mais insight aí, tem que ser na da, né, com todo mundo.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Ja.

**Renato Filippelli:** Mas é uma boa provocação que de fato a gente pode fazer ainda para para tentar virar a jogada, né? Tentar originar mais. Yeah.

**Mateus Alcova:** H

**Renato Filippelli:** Tá pensando um pouco mais macro, a gente tem a questão da Persons V2, mas sinceramente entrar agora vai ser loucura, vai mexer bastante coisa. Ainda tô no spy que tem alguns pontos ali de motores gravar informação da política em person.

  
  

### **00:06:28**

  

**Renato Filippelli:** Para mim, a gente nunca chega no consenso, mas eu vou dar um standby naquela spike de person, sabe? que eu tô fazendo ultimamente é melhorias mais de de infraobservabilidade. Acho que a gente teria ficar mais de olho

**Marcelo Rodrigues (Marcelinho):** Sim, tô sentindo um bocado disso mesmo.

**Renato Filippelli:** nisso.

**Marcelo Rodrigues (Marcelinho):** É, principalmente ali Auto acte tá gravando um monte de log de erro como info. Eu não sei da onde tá vindo isso.

**Renato Filippelli:** Ah, eu vou pegar. Você já fez alguma análise? Senão eu jogo no cloud aqui

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** para

**Marcelo Rodrigues (Marcelinho):** não chega a fazer

**Renato Filippelli:** boa.

**Mateus Alcova:** É, do lado do front end, eu acho que o Kidela tela branca depois de dados bancários lá. Muito estranho, cara. E aí ele deixou um PDF assim do análise que ele fez com Cloud mais eficaz. Ele colocou aquelas métricas de performance, né? Quando, tipo, essa métrica é é uma API do browser, cara. Eu fiquei bem, falei: "Nossa, que da hora". Eh, performance enquanto Mark.

  
  

### **00:07:46**

  

**Mateus Alcova:** Eh, e aí o DataD consegue coletar isso e saber ali o tempo que a tela montou, sabe? Esse tipo de coisa assim.

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** E aí ele mandou um relatório completo aqui antes de sair, cara, de férias. Aí tem, eu vou vou est investigando isso aí também para dar fazer esse ajuste, porqueente tá correndo todos os dias, sabe, com alguns usuários. Isso é complicado também.

**Marcelo Rodrigues (Marcelinho):** Então tem um tem um outro também aí, Mate, aquele outro aquele do travamento, né? Eu ainda não parei para testar também. Por isso que eu tava falando, esse tipo de coisa, será que é melhor a gente segurar e focar nas outras coisas?

**Mateus Alcova:** É, então aí eu fico eu eu fico na dúvida se isso também não tá impedindo de originar,

**Marcelo Rodrigues (Marcelinho):** Tipo,

**Mateus Alcova:** sabe? Eh, essa é a

**Marcelo Rodrigues (Marcelinho):** aí é só a gente olhar lá onde, qual que é essa tela?

**Mateus Alcova:** questão.

**Marcelo Rodrigues (Marcelinho):** É só a gente olhar no data do Dog e ver se teve drop nessa etapa.

**Mateus Alcova:** Sim,

**Marcelo Rodrigues (Marcelinho):** A gente já descarta na largada.

  
  

### **00:08:49**

  

**Mateus Alcova:** é a tela processiona dados pós dados bancários, entendeu? Ela não consegue montar ali, né? Tá ficando uma Deixa eu pegar o relatório que ele mandou.

**Marcelo Rodrigues (Marcelinho):** Так. Se a gente tiver a maior parte dos drops ali,

**Mateus Alcova:** aqui. É, tem que dar uma olhada no funil mesmo. Acho que o não sei se o teria que melhorar o funil lá do que o Raul colocou no Mixperon, por exemplo, e colocar essa tela lá daí, eu acho, para ter essa noção maior.

**Marcelo Rodrigues (Marcelinho):** Sim, mas dá para ver pelo dat dog também,

**Mateus Alcova:** Sim, dá.

**Marcelo Rodrigues (Marcelinho):** né? Eh, vamos lá. Deixa eu colocar uma semana.

**Mateus Alcova:** Ó, eh, dá para filtrar o pelo erro aqui, sabe que o Kiddo tá fazendo também? Nossa, aconteceu vários dia 26, cara. Ah, entendi. Agora é que não é usuários únicos, é por erros. Eh, tem que teria que filtrar por usuários únicos.

**Renato Filippelli:** Qual que é o

**Mateus Alcova:** aqui

**Renato Filippelli:** comportamento?

  
  

### **00:10:34**

  

**Mateus Alcova:** ele

**Renato Filippelli:** Eu fiz um teste stage, não sei quando. Aí ficou demorou um minuto daquele loading de dados bancários,

**Mateus Alcova:** ele

**Renato Filippelli:** aí depois ele foi pra frente. É isso ou não?

**Mateus Alcova:** é aquele load de dados bancários, o load de análise do Pix ou da confirmação do Pix?

**Renato Filippelli:** Uhum.

**Mateus Alcova:** Sabe dizer, ó? Porque o Pix ele dá análise.

**Renato Filippelli:** da análise.

**Mateus Alcova:** Ah, tá. Então não é, pelo menos você vê algum feedback, né? Eh,

**Renato Filippelli:** Aham.

**Mateus Alcova:** esse cenário é ele ele confirma a o dado, o Pix dele e aí ele não consegue avançar

**Renato Filippelli:** Aham.

**Mateus Alcova:** assim, ele fica travado, Renato. Eh, basicamente ele vai, quer dizer, ele vai para uma tela branca depois disso aí. Aí ele clica em voltar porque ele acha que deu algum erro, sabe? Aí ele cai na tela de dado de confirmação de novo.

**Renato Filippelli:** M.

**Mateus Alcova:** Aí ele fica clicando e e dá erro porque ele tá ele já avançou de de do step dele, né?

  
  

### **00:11:41**

  

**Mateus Alcova:** Aí dá um 4, eu retorno um 409 de conflito mesmo. Tipo, ele tá tentando finalizar um step onde ele não deveria, sabe? Muito estranho, cara.

**Marcelo Rodrigues (Marcelinho):** É, tá difícil observabilidade aqui também,

**Mateus Alcova:** Ok.

**Marcelo Rodrigues (Marcelinho):** né? Tem uma outra visão. aqui, né? Para gente saber essa queda aqui, a gente não consegue ver visão funil, né? Dog

**Mateus Alcova:** né? Complicado aqui essa visão, ó. Que que só para você entender, vou mandar um link aí, Marcelinho, veja se vai esse link aí. Eu tô tentando filtrar aqui, melhorar o filtro eh por grupo de usuário aqui.

**Renato Filippelli:** Não dá para ver no

**Mateus Alcova:** Usuários únicos. É,

**Renato Filippelli:** run.

**Mateus Alcova:** então essa é no run mesmo. Deixa eu ver. Carregar aí. Ó lá, ó. Clica em visualize as. Coloca list. Então eu coloquei top list aí. Isso aí tem vários aí no dia 26, ó.

  
  

### **00:12:44**

  

**Mateus Alcova:** Mas eu acho que isso foi usuário, um usuário só tentando. Eh, o, eu não sei se ele grava

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** por

**Marcelo Rodrigues (Marcelinho):** então a gente precisa atacar isso mesmo. M.

**Mateus Alcova:** Ó lá, ó. Dá para ver a láp do cara, ó. 3BC. A láp dele. Deixa eu ver a de baixo se é 3BC também. Ó lá, 3BC também. Então assim, o mesmo usuário tentou várias vezes, sabe? Tipo,

**Renato Filippelli:** Keep expected banking get

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** é, isso aí é um erro que, como posso falar? Eh,

**Marcelo Rodrigues (Marcelinho):** É, ele tentou completar, né? Falou: "Não, você não pode fazer isso agora, né?" Tipo,

**Mateus Alcova:** isso é um erro,

**Marcelo Rodrigues (Marcelinho):** já foi

**Mateus Alcova:** é um erro mapeado pela aplicação, tá, Renato? quando ele tenta finalizar um step onde ele não está,

**Marcelo Rodrigues (Marcelinho):** feito.

**Mateus Alcova:** sabe? Eh, ou seja, ele clicou em voltar e a a tela não, o guarda de rota não soube redirecionar ele pro paraa tela anterior, sabe?

  
  

### **00:13:55**

  

**Renato Filippelli:** Aqui processing data não é um step de back end, né? Só se for de front,

**Mateus Alcova:** Isso é de front. Exatamente.

**Marcelo Rodrigues (Marcelinho):** Fronte esses,

**Mateus Alcova:** É no front.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Exato.

**Renato Filippelli:** tá?

**Mateus Alcova:** Tipo, ele tá tentando eh ele tá tentando avançar ali, coisa que ele não pode. Basicamente ele tá tá tendo que aguardar as políticas, né? E ele não não tem step para ser finalizado, entendeu? de

**Renato Filippelli:** M.

**Mateus Alcova:** customer.

**Marcelo Rodrigues (Marcelinho):** É, eu tô assim aí eu aqui tô sentindo muito a questão de, cara, eu não eu não sei ler as observabilidades aqui de forma fácil, Tipo, sinto muita falta assim, visão de funil, essas coisas. Acho que tá muito pobre nesse sentido. E aí vai ser difícil a gente conseguir atacar alguma coisa se a gente nem tem

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** métrica.

**Mateus Alcova:** Concordo. Eh, tá muito no achismo, né? ou a gente caçando coisas, né, Marcelinho?

  
  

### **00:14:51**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que sim, cara. A gente tem que ter alguma coisa, ó. Por exemplo, esse aqui, ó. Esse aqui é da esteira antiga. É, na verdade não, acho que é da lead formos dois. Quer ver? Ah, não. Tá aqui. Conversão. Cadê? É o dashboard. Aí, peguei errado. É que tá, isso é outra coisa complicada também. Tá tudo misturado os nomes. Você não sabe se é esteira antiga, se é esteira nova. Acho que a nova mesmo deve ser essa aqui. Mas, ó, tá vendo, ó? Ó o funil, ó. Como mostra certinho, ó. Você consegue ver onde tem drop, ó. Aí dá para você ver onde que tá, onde que caiu mesmo. Só que esse daqui é o da esteira antiga.

  
  

### **00:15:46**

  

**Mateus Alcova:** O Raul criou da nova.

**Marcelo Rodrigues (Marcelinho):** Precisado.

**Mateus Alcova:** Teria que só deixa eu pegar aqui.

**Marcelo Rodrigues (Marcelinho):** Eu acho que é esse aqui,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** o da nova, né?

**Mateus Alcova:** é isso aí, ó.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Lá, ó.

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Oferta.

**Mateus Alcova:** não, não,

**Marcelo Rodrigues (Marcelinho):** Mas ali de forma até oferta.

**Mateus Alcova:** não,

**Marcelo Rodrigues (Marcelinho):** Aí aqui é o quê? Oferta posta completa. Completa. Será que é antigo? Acho que é antigo também.

**Mateus Alcova:** tá, é antigo também.

**Marcelo Rodrigues (Marcelinho):** Pode ser antiga

**Mateus Alcova:** Pera aí, deixa eu pegar do Raul aqui.

**Marcelo Rodrigues (Marcelinho):** também.

**Mateus Alcova:** Eh, ó, vou mandar um link aí para você aqui. Esse é o chama novo AE mesmo.

**Renato Filippelli:** Угу.

**Mateus Alcova:** complicado é que ele ele colocou Pix e ele colocou contrato. Então, ó lá.

  
  

### **00:16:42**

  

**Marcelo Rodrigues (Marcelinho):** É, tem uma queda grande aqui, hein?

**Mateus Alcova:** É, então dá para ver essa queda grande, tá vendo? Mas o complicado é de eh não, os componentes de vistoria e tal, tá antes de Pix, né?

**Marcelo Rodrigues (Marcelinho):** Vor é sim, né?

**Mateus Alcova:** É, então.

**Marcelo Rodrigues (Marcelinho):** É isso aqui.

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** É, não lembro agora. Vixe, historia tá.

**Mateus Alcova:** É, acho que tá antes de Pix. Eh,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** tá entre dados dados adicionais ali,

**Marcelo Rodrigues (Marcelinho):** é verdade. Tá. É,

**Mateus Alcova:** ou antes ou

**Marcelo Rodrigues (Marcelinho):** cara. Ó, olha esse drop. Olha esse,

**Mateus Alcova:** depois.

**Marcelo Rodrigues (Marcelinho):** ó. Realmente, eu acho que isso a gente precisa atacar, hein, cara. Ó,

**Mateus Alcova:** Exatamente, cara.

**Marcelo Rodrigues (Marcelinho):** 92% de drop, cara.

**Mateus Alcova:** É assim,

**Marcelo Rodrigues (Marcelinho):** Encontrar

  
  

### **00:17:28**

  

**Mateus Alcova:** eh,

**Renato Filippelli:** É que isso aí é muito tela, né?

**Mateus Alcova:** e isso é

**Renato Filippelli:** Então passa a política vai cair no Greyzone nesse caso.

**Marcelo Rodrigues (Marcelinho):** é isso também,

**Mateus Alcova:** tem telas antes,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** tá, Marcelinho? Isso aí eh entre um e o outro ali, tá? Eh, tem a procção dados, tem é mais isso mesmo.

**Marcelo Rodrigues (Marcelinho):** do Pix entre Pix e contrato.

**Mateus Alcova:** Isso, isso tem aguardando as políticas, né,

**Marcelo Rodrigues (Marcelinho):** Sì.

**Mateus Alcova:** executarem. Então, aí eu acho que a gente poderia editar e colocar tá precisando dados aí também

**Marcelo Rodrigues (Marcelinho):** É que chamou muito atenção aqui o negócio,

**Mateus Alcova:** para

**Marcelo Rodrigues (Marcelinho):** cara. A gente pode cruzar com os dados lá. E por isso que precisava de dados de backend pra gente ver aqui questão da política para tirar esse número, né? Porque aqui, por exemplo, olha, olha a entrada de funil,

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** cara. 50%, 56, ó, já só de OTP, cara.

  
  

### **00:18:20**

  

**Marcelo Rodrigues (Marcelinho):** Na verdade é só, na verdade nem a questão do ATP, é a questão do, ah, não faz sentido para mim oferta, né? E aqui o resto, ó, fica em torno de 20, ó. Tô 16

**Renato Filippelli:** M.

**Mateus Alcova:** Sim,

**Renato Filippelli:** Qual que é o o mix panel? Ele pega da onde?

**Mateus Alcova:** ele pega do page viw do segment que eu tô enviando,

**Marcelo Rodrigues (Marcelinho):** 4.

**Renato Filippelli:** Tá do segment aí.

**Mateus Alcova:** Renato.

**Renato Filippelli:** O segment a gente via via via event track e só

**Mateus Alcova:** Isso é basicamente sim.

**Renato Filippelli:** track. Tem um outro lá, não tem?

**Mateus Alcova:** Um outro não é só Ah,

**Renato Filippelli:** V trck.

**Mateus Alcova:** é segment e track. Só

**Renato Filippelli:** Tá.

**Mateus Alcova:** isso.

**Renato Filippelli:** E no segment a gente acho que já teve essa conversa em tô lembrando até na época do consignado de ler eventos

**Mateus Alcova:** Sim. Legal.

**Renato Filippelli:** cafos do back end,

**Mateus Alcova:** Ah.

**Renato Filippelli:** mas na prática a gente tá mandando pro segment todo o evento de step,

  
  

### **00:19:20**

  

**Marcelo Rodrigues (Marcelinho):** Então, eu tava tentando procurar isso aí,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** cara. Eu fiz, mandei ele fazer esse levantamento aqui, mas também aí parei porque outras

**Renato Filippelli:** Tá lá na lap. Eh,

**Marcelo Rodrigues (Marcelinho):** prioridades,

**Renato Filippelli:** a gente tá mandando todos os eventos de autoe para para event, porque hoje o customio tá pegando esses

**Marcelo Rodrigues (Marcelinho):** ó.

**Renato Filippelli:** eventos.

**Marcelo Rodrigues (Marcelinho):** Então, mas o evento de step não vai, pelo que entendi, ó.

**Renato Filippelli:** Não, mix panel não, mas para event se mix panel pega de 20 track, dá para fazer o mapeamento.

**Marcelo Rodrigues (Marcelinho):** Eh, não, mas aqui, ó, é através do sempre do coiso. Sim, mas quer ver, ó, o sai do gate. Ah, cadê conclusão? O gap está confirmando lá de for application user track segment. Ele fez uma análise aqui para ver porque que não tá chegando lá. Segment the bugger filtrando por esse. Se aparecer lá mais um mixpan filtro. O que ele identificou aqui que não tá chegando lá, ó.

  
  

### **00:20:29**

  

**Renato Filippelli:** É o user track que a gente manda, então, talvez seja outra aplicação, mas acho que é o evento,

**Mateus Alcova:** Talvez sim, viuato? User track eu não não conheça, cara. Não

**Renato Filippelli:** Marcelinho. 99% a gente não tá filtrando nenhum step.

**Mateus Alcova:** conheço.

**Renato Filippelli:** A gente viu isso três semanas atrás.

**Marcelo Rodrigues (Marcelinho):** 99% o quê?

**Renato Filippelli:** de chance de a gente a gente tá mandando pro user track todos os eventos de step do Auto equity, sabe? Talvez ele que não tá indo paraa frente para outras aplicações. Talvez seja um mapeamento no user track ou no customo, não sei.

**Mateus Alcova:** Pode ser,

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** viu?

**Marcelo Rodrigues (Marcelinho):** então isso. Boa. Bem lembrado. Eu acho que é isso mesmo.

**Mateus Alcova:** Porque

**Marcelo Rodrigues (Marcelinho):** Ele ele chegou a falar aqui que tava enviando, tava chegando, mas não tava eh mandando paraa frente, cara. Tem aqui ficou muito grande aqui. Teve muita

  
  

### **00:21:23**

  

**Mateus Alcova:** então eu acho que talvez tem que ser pelo formato que precisa ser enviado. Ó, vou mandar a documentação para vocês.

**Marcelo Rodrigues (Marcelinho):** tiração.

**Mateus Alcova:** Pera aí. Otrack tem eventos fixos, sabe? Eh, formatos de eventos fixos, né? Ih, vou precisar trocar minha senha. Pera aí.

**Marcelo Rodrigues (Marcelinho):** Ó, segue mente, repassa pros destinos configurados nessa source. Mix pelan se conectado. Ó, user track dispatcher dispatching para lá. O evento side de um application com sucesso. Gate correto chamada HTP disparada. Isso descarta de vez a hipótese de file no lado de L application. Conclusão: gap confirmado lado de fora de L application. User track, segment ou mapeamento de destino mixpion na source crit backend. Os eventos irmãos dessa pipeline chegam normalmente no mixpanel do application step created não. Mesma rota menos o código spet. Então a diferença tem alguma configuração específica desse nome de evento a partir de user track segment diante. Esse user track aqui tracker eu acho que deve ser o event track lá que eles mudaram acho que alguma coisa de nome ele pegou assim.

  
  

### **00:22:44**

  

**Marcelo Rodrigues (Marcelinho):** Mas o fato é esse mesmo, ó. Tem alguma configuração lá que não tá chegando, porque eu lembro que o o caramba, esqueci o nome agora, cara. O PNG, mano, ele tava construindo isso aí,

**Renato Filippelli:** Nossa,

**Marcelo Rodrigues (Marcelinho):** cara. Desenterreiro. PNG, cadê você?

**Renato Filippelli:** Saudades.

**Marcelo Rodrigues (Marcelinho):** Ele falava disso daqui que se não tiver lá, ele entra num negócio de descarte lá. Se ele não tiver na no cadastro,

**Renato Filippelli:** Aham.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Quem que co Esse é um ponto que eu sempre tento lembrar, falo que a gente precisa documentar, esqueço. Essas integrações de de eventio

**Mateus Alcova:** Mateus Malvo. Não, Mateus não. Como que é?

**Renato Filippelli:** Washington Tom,

**Mateus Alcova:** Não é Mateus também não. Caraca. Eh,

**Renato Filippelli:** não é o Tom. É communication ali.

**Mateus Alcova:** não,

**Marcelo Rodrigues (Marcelinho):** Como é o nome mesmo lá No.

**Mateus Alcova:** tentando lembrar aqui.

  
  

### **00:23:56**

  

**Mateus Alcova:** Tá, vamos ver em nova e dados o

**Marcelo Rodrigues (Marcelinho):** Em teoria tinha que tá atualizado aqui o o

**Mateus Alcova:** канал.

**Marcelo Rodrigues (Marcelinho):** Joners Cross tá aí. Deus dará forme frontend Devil,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** cara.

**Mateus Alcova:** ficou pra gente isso aí. Cadê? Ó, tá aqui em cima. Pera aí, galera. Víctor Valar, Fabrício,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renato Filippelli:** Hã,

**Mateus Alcova:** não, desculpa.

**Marcelo Rodrigues (Marcelinho):** comunicação.

**Mateus Alcova:** Eh, qual era a dúvida mesmo? Entre qual, Renato? Desculpa.

**Renato Filippelli:** sei lá. É a partir de algum lugar chegando no

**Mateus Alcova:** Ah,

**Renato Filippelli:** final.

**Mateus Alcova:** tá.

**Marcelo Rodrigues (Marcelinho):** Ah, é direita.

**Mateus Alcova:** Então isso,

**Marcelo Rodrigues (Marcelinho):** O time deita que tá responsável.

**Mateus Alcova:** isso mesmo.

**Marcelo Rodrigues (Marcelinho):** Ah, o Vitor Valar.

**Mateus Alcova:** Eles que entendem bastante isso. Víctor Valar, o Fabrício.

  
  

### **00:24:49**

  

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renato Filippelli:** Tchau, Mat.

**Marcelo Rodrigues (Marcelinho):** Clicou na aba errada aí, cara. Tá dando. Ah, tá, terminou. Pode. O M. Ele fechou o alerta.

**Mateus Alcova:** Aí, precisei resetar a senha aqui. Caiu.

**Marcelo Rodrigues (Marcelinho):** E olha só, falando nele, ó. PG a partir de

**Mateus Alcova:** N.

**Marcelo Rodrigues (Marcelinho):** segment. É que aqui eu não tenho acesso na no seguinte, mas eh para confirmar com eles lá.

**Mateus Alcova:** É, deixa eu agora tentar pegar o a documentação, né? Meu Deus, que demora. Dox aqui, ó. Tem um pad. específico para enviar para lá com B específico, né? Aí você tem que escolher o tipo de evento ali e enviar dessa forma,

**Marcelo Rodrigues (Marcelinho):** Mas é que o ponto é que tem que tá cadastrado também o evento lá no menu.

**Mateus Alcova:** sabe?

**Marcelo Rodrigues (Marcelinho):** Se não tiver cadastrado, ele ignora.

**Mateus Alcova:** É, aí tem a lista de eventos cadastrados, né?

  
  

### **00:27:21**

  

**Mateus Alcova:** Isso que eu quero dizer.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Então, e tem um bord aí de como você precisa enviar também quando é, é, já tá certinho ali. Então, eu tenho dois daí que é Page View e eventos normais assim, que é esses outros aí, né? Deixa eu ver como eu eu envio o PV viw. Pera aí, deixa eu pegar na aplicação. Ah, eu uso eu uso algo do segment daí que eu eu envio um evento, uma função chamado ponage, cara. Ali, ó, ponto page. Ali também tem o método. Aí é coisa de frontend mesmo, um pouco mais para cima ali, ó.

**Marcelo Rodrigues (Marcelinho):** Isso

**Mateus Alcova:** Tem o Isso é isso mesmo. Então eu envio o ponto page e o ponto track,

**Marcelo Rodrigues (Marcelinho):** aqui.

**Mateus Alcova:** que é o track é a função que aí eu uso os eventos abaixos ali para para disparar o o track, sabe?

**Marcelo Rodrigues (Marcelinho):** Sim, mas tem até outros eventos que até de back end mesmo,

**Mateus Alcova:** Eu

**Marcelo Rodrigues (Marcelinho):** né? Tipos de evento, seria o track mesmo, né?

  
  

### **00:29:15**

  

**Mateus Alcova:** acho que sim.

**Marcelo Rodrigues (Marcelinho):** Isso que é complicado, ó. Esse tipo de métrica aqui quebra as pernas, né? Porque se você coloca assim, ó, você vai ter que especificar na mão cada etapa para fazer ele desenho de

**Mateus Alcova:** Sì.

**Marcelo Rodrigues (Marcelinho):** funil. Aí não funciona bem com esse evento cross que a gente tem, né, de de negócio. Cara, eu tem outra maneira também, cara. A gente tem alguma réplica por aí que alguém criou, a gente só precisa pedir acesso na base de da LAP, cara, que eu falei para eles não fazerem isso, mas fizeram.

**Mateus Alcova:** Ah, uma réplica, né? Sim, eu já ouvi falar dessa réplica aí também. Esport numa planilha ainda. Так.

**Marcelo Rodrigues (Marcelinho):** É, então essa réplica aí a gente precisava ter acesso até para trble shooting no application, mas eu não sei onde é. Bom, acho que no geral é isso, né? A gente tem que levantar lá o que que acho que o primeiro ponto é a gente levantar a métrica daqui. É uma visão melhorada aqui com essa questão dos drops aqui. Isso realmente tá chamando atenção, mas precisa saber ali se tem drop de muita recusa. Se é muita recusa ou se é problema na tela. gente poder atacar direito isso

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** aqui. Tem mais algum ponto?

**Renato Filippelli:** No.

**Mateus Alcova:** Não seria mais esse mesmo.

**Marcelo Rodrigues (Marcelinho):** É, vamos tentar levar isso para dele lá dele, então a gente debate lá, porque acho que se a gente ficar atacando coisa que a gente nem tem certeza que é,

**Renato Filippelli:** Fechou.

**Marcelo Rodrigues (Marcelinho):** a gente não vai conseguir o ponteiro,

**Mateus Alcova:** É

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** boa.

**Renato Filippelli:** Boa. Fechou.

**Mateus Alcova:** Valeu então,

**Renato Filippelli:** Valeu.

**Mateus Alcova:** galera.

**Renato Filippelli:** Até já.

**Mateus Alcova:** Até já.

**Marcelo Rodrigues (Marcelinho):** Vamos ver que mais.

**Mateus Alcova:** M.

  
  

### **A transcrição foi encerrada após 00:32:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
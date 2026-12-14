# **ð Observações**  

 out. 9, 2026

## **Urgente - Leadtime propostas Consignado**

convidado [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Maria Luíza Amado Servilhano](mailto:maria.servilhano@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com)

Anexos [Urgente - Leadtime propostas Consignado](https://calendar.google.com/calendar/event?eid=Mzl0djV0dm5rZWI2MG8ybWxmNjdvOGNtYjYgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?usp=drive_web&tab=t.m2fv6jlaokqy) 

  
  

### **Resumo**

Otimização de performance e redução de latência debatidas via métricas e ajustes de infraestrutura.  
  
**Otimização do Pré-Filtro**  
Uso de cache reduziu o tempo de processamento. Itens removidos da política de proposta.  
  
**Latência e Métricas**  
Infraestrutura externa causou lentidão no modelo de preço. Necessidade de métricas customizadas discutida.  
  
**Custos e Abortamento**  
Consultas demoradas devem ser abortadas para evitar custos. Curva de conversão definirá pontos de corte.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Interrupção de consultas por tempo limite** Foi debatida a implementação de um ponto de corte no motor para abortar consultas tardias que não convertem, condicionada à evolução prévia da otimização de gargalos.

  

## **Alinhada**

  - **Simplificação da política de proposta para testes** Ficou acordado reunir na segunda-feira para criar uma política de proposta simplificada, incluindo preços, com o objetivo de testar o impacto no tempo de resposta.
  - **Abertura de canal dedicado e suporte analítico** A equipe definiu abrir um canal temporário dedicado e acionar o Henrique para estruturar a análise detalhada dos dados de tempo de resposta.
  - **Meta de redução de tempo de resposta** A liderança estabeleceu o compromisso de fazer os números de tempo de resposta caírem drasticamente até o final da semana seguinte.

  
  

### **Próximas etapas**

  - \[O grupo\] Criar política simplificada: Desenvolver uma política de proposta simplificada com preços na segunda-feira para execução de testes.
  - \[Ana Lucia\] Agendar reunião técnica: Abrir um tópico ou agenda para discutir os gargalos de tempo no sistema.
  - \[Ana Lucia, Henrique\] Analisar dados técnicos: Avaliar os dados apresentados no material para compreender a origem das lentidões nas propostas.
  - \[O grupo\] Implementar métricas monitoramento: Construir métricas personalizadas em cada etapa da aplicação para identificar gargalos de processamento em tempo real.

  
  

### **Detalhes**

  - **Otimização do Pré-Filtro e Política de Proposta**: Andre Sanches Baliulevicius relatou um aumento no tempo de processamento no pré-filtro ([00:00:01](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.9br866td5vg7)). Para mitigar o problema, Gus revisou o uso de cache nas consultas, o que reduziu o tempo durante os testes. Além disso, os itens adicionados anteriormente ao pré-filtro estão sendo removidos da política de proposta para diminuir o tempo de execução, concentrando a política apenas na execução de modelos. Sérgio sugeriu testar uma política simplificada sem rodar modelos, e Andre Sanches Baliulevicius propôs coordenar essa ação com Kina e com o retorno de Rafa na segunda-feira ([00:01:06](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.mlbmva1us9as)).
  - **Latência e Comportamento do Modelo de Preço**: Ana Lucia sugeriu o uso de um fallback do tabelão caso o tempo de processamento do modelo de preço seja o gargalo. Andre Sanches Baliulevicius explicou que o modelo de preço executa três modelos internos consolidados no final ([00:02:16](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.1epjfqqxq0z3)) e apontou que, embora o modelo execute em milissegundos, o retorno para o motor demora de dois a três segundos. Caio comentou sobre a velocidade de execução, mas a latência foi atribuída à infraestrutura externa da Transunion, cujos gráficos apresentados por Gus mostraram lentidão inexplicável em determinados horários sem justificativa de volume ([00:03:05](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.i0zt7t2dum7e)).
  - **Visibilidade de Métricas e Diferenciação de Jornadas**: A equipe discutiu a falta de métricas precisas para cada etapa do processo de geração de propostas. Ana Lucia e Leandro Zacarias debateram se o atraso provém da política de proposta ou de etapas anteriores ([00:04:17](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.15ko9t9hltn)) ([00:05:57](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.846az3bb42jz)). Leandro Zacarias enfatizou a necessidade de construir métricas customizadas na aplicação para monitorar o tempo exato entre o início da chamada e a conclusão do evento, substituindo estimativas subjetivas ([00:06:31](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.xtbrtsbu8ldv)). Andre Sanches Baliulevicius e Leandro Zacarias reconheceram que as urgências operacionais frequentes costumam eclipsar tarefas estruturais de engenharia ([00:07:20](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.fnbxf9mb8wf4)). Adicionalmente, Flávio Costa Schechter destacou a importância de separar a jornada IF da jornada de Carteira de Trabalho, visto que a jornada de Carteira de Trabalho exige tempos de resposta mais rápidos devido à concorrência de mercado ([00:08:08](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.smj2ic1a0tgd)).
  - **Metas e Prazos para Redução de Tempo**: Ana Lucia propôs abrir um canal temporário específico para tratar do tema até o final da semana seguinte, contando com o apoio de Henrique para analisar os dados disponíveis sem buscar uma perfeição inviável ([00:10:01](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.fe0cjgi10xl5)). Ana Lucia expressou preocupação de que os tempos de processamento atuais prejudicam severamente a competitividade, visto que o ranqueamento depende de taxa e velocidade. Andre Sanches Baliulevicius alertou sobre o incômodo de receber propostas de simulação com atraso e várias mensagens de WhatsApp de empresas desconhecidas, observando que concorrentes frequentemente enviam propostas rápidas sem cálculos precisos ([00:10:39](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.p7bhekr1oj7m)).
  - **Custos de Consulta, Conversão e Abortamento de Requisições**: Ana Lucia e Igor Oliveira discutiram a regra de que as taxas propostas não podem ser aumentadas posteriormente, devendo ser honradas ou reduzidas ([00:11:19](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.lua0xq0mi18)). Igor Oliveira argumentou que consultas que ultrapassarem um limite de tempo, como 20 ou 30 segundos, deveriam ser abortadas para evitar custos desnecessários com consultas sem conversão. Ana Lucia explicou que já existe um filtro interno estruturado com o apoio de Ciência de Dados para evitar que todo o volume da Carteira de Trabalho atinja o motor, protejendo a lucratividade ([00:12:24](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.v75xt0vwql6m)). Andre Sanches Baliulevicius concordou que, após otimizar a performance, analisar a curva de queda de conversão por tempo de resposta ajudará a definir o ponto ideal de corte ([00:13:16](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.wdlqlxtyebxf)).
  - **Próximos Passos e Alinhamento de Recursos**: Ana Lucia adicionou Aurélio à agenda para revisar a transcrição e fornecer apoio na semana seguinte ([00:13:16](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.wdlqlxtyebxf)), enquanto Andre Sanches Baliulevicius sugeriu incluir Gus também. Devido a restrições de equipe relacionadas a tarefas de migração, Leandro Zacarias tirará férias, deixando Ana Lucia como o ponto focal de engenharia para as discussões. Igor Oliveira informou disponibilidade após estar ausente na terça-feira ([00:14:01](https://docs.google.com/document/d/1YMSr3YHS7poZZbV0dSr5fQCTHIh2tw_ns5kE4GPcLmo/edit?ouid=108913238464406425154#heading=h.eage5rhcbwpl)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=pLhUzYwDzGJ4n8jsQ0VeDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 9, 2026

## **Urgente - Leadtime propostas Consignado - Transcrição**

### **00:00:01**

  

**Andre Sanches Baliulevicius:** E aí, Flávio,

**Flávio Costa Schechter:** Tava reunião agora.

**Ana Lucia:** Hello. Se

**Flávio Costa Schechter:** Aê,

**Andre Sanches Baliulevicius:** calma que tem muita coisa nessa sexta-feira ainda.

**Flávio Costa Schechter:** feriadão, feriadão.

**Andre Sanches Baliulevicius:** Eu vou eu vou poder ficar rapidinho. Não sei se vocês estão no próximo monográfico, mas daqui 10 minutos tem outro,

**Ana Lucia:** não, eu não tô.

**Andre Sanches Baliulevicius:** tá?

**Ana Lucia:** Graças a Deus.

**Andre Sanches Baliulevicius:** Vamos,

**Flávio Costa Schechter:** Graças também não.

**Andre Sanches Baliulevicius:** vamos.

**Flávio Costa Schechter:** Tampouco estou.

**Andre Sanches Baliulevicius:** Monográfico, não,

**Flávio Costa Schechter:** M.

**Andre Sanches Baliulevicius:** Mr. Tô até perdido.

**Ana Lucia:** É, não, não tô. Eu só participo da das Bus, eu só participo da de benefícios e aí eu participo das 350 que tem com tecnologia.

**Andre Sanches Baliulevicius:** É,

**Ana Lucia:** Depois

**Andre Sanches Baliulevicius:** deixa eu, deixa eu falar o que o que e é que ontem o pessoal de motores me mostrou alguns estudos que tavam fazendo, né? Então depois eu acho que pode chamar o GZ, ele compartilhar. Flávio, a gente percebeu um gap, um aumento de tempo lá no pré-filtro, né?

  
  

### **00:01:06**

  

**Andre Sanches Baliulevicius:** A gente percebeu, fala Igor, tudo bom?

**Igor Oliveira:** Bom dia,

**Andre Sanches Baliulevicius:** E aí o pessoal de o Gabs fez uma revisão lá de usar cash, das consultas e tudo mais para não ter que E aí nos testes isso baixou muito tempo do pré-filtro já é alguma coisa. Outra coisa é que tudo que tava colocando no pré-filtro, eh, e talvez isso tenha gerado um aumento, porque a gente colocou mais coisas lá que antes não rodavam, a gente tá tirando da política de proposta, então vai reduzir o tempo ali também, né? E aí a política de proposta ela tá muito vazia, só sobra a parte de rodar modelo mesmo. E aí o Sérgio fez aquela provocação da gente pegar um pedaço e testar sem rodar modelo nem nada. Aí a gente tem que combinar com a com a Kina. Peço que segunda-feira a gente já se reúne, o Rafa volta a segunda pra gente fazer uma política muito simplificada, inclusive com preço pra gente fazer um teste para ver se isso muda alguma coisa.

  
  

### **00:02:16**

  

**Andre Sanches Baliulevicius:** Mas pelo que eu tinha visto nos

**Ana Lucia:** Não dá para usar o fall do tabelão, porque se o modelo for, se o problema for o tempo do modelo de pricing, eu,

**Andre Sanches Baliulevicius:** é

**Ana Lucia:** se eu não me engano, lá na plataforma tem um fallão que processa mais rápido em

**Andre Sanches Baliulevicius:** tá,

**Ana Lucia:** teoria.

**Andre Sanches Baliulevicius:** pode ser, pode ser essa a opção.

**Ana Lucia:** Entendeu?

**Andre Sanches Baliulevicius:** É que tem vários modos, porque o modelo de prem roda três modelos por trás, né,

**Ana Lucia:** Uhum.

**Andre Sanches Baliulevicius:** para que consolidam no final no modelo de preço.

**Ana Lucia:** Mas você trouxe a Leandrosó antes, eu sei que você vai ter que sair, então vou adiantar minhas perguntas para você. perdãou passar na frente.

**Andre Sanches Baliulevicius:** Opa.

**Ana Lucia:** Eh, você trouxe ali na call muito provavelmente a gente estava falando de uma questão de tecnologia.

**Andre Sanches Baliulevicius:** Não, que eu não consigo enxergar,

**Ana Lucia:** Aí eu queria só tá só para mim

**Andre Sanches Baliulevicius:** que vocês precisam me ajudar a enxergar quando, por exemplo, esse tempo do modelo,

  
  

### **00:03:05**

  

**Ana Lucia:** entender se se você tem alguma informação para compartilhar.

**Andre Sanches Baliulevicius:** né? Não, não, não tenho. O que eu tenho que o que o Gus trouxe é que, por exemplo, chama o modelo, o Caio fala o modelo rola daqui em milissegundos, mas a volta do modelo pro motor demora um 2 segundos, 3 segundos, demora mais. E aí eu não consigo enxergar isso, saber por quê? é a latência da infra lá de da Transunion, né, por exemplo, que que tá dando problema. Semana passada, por exemplo, o Gus me mostrou uns gráficos de tempo de resposta da Transunion, começou a ficar lento e foi durante algumas horas, do nada não tinha mais volume que justificasse isso, aumentou uma lentidão,

**Leandro Zacarias:** Угуm.

**Andre Sanches Baliulevicius:** depois normalizou sozinho. Eles estavam falando com a Transunion. Então tem essa parte de infra e de comunicações que eu preciso da ajuda de vocês. Não, eu não consigo interpretar isso. Mesmo que eu enxergue, eu não consigo interpretar, né? Não tenho a capacidade de interpretar corretamente sem a gente olhar junto, porque a gente olha um pedacinho, ah,

  
  

### **00:04:17**

  

**Leandro Zacarias:** Угуm.

**Andre Sanches Baliulevicius:** o crio devolveu e tinha que esperar uma resposta, demorou x segundos. A gente juntas a gente consegue olhar isso todo, né? Às vezes o cri devolveu, mas nem saiu lá da infra da transô.

**Leandro Zacarias:** E e e dentro do crio, né, dentro da política, você tem uma uma cascata de de tempos, né, que a gente precisa verificar,

**Andre Sanches Baliulevicius:** Eh,

**Leandro Zacarias:** que pode ser.

**Andre Sanches Baliulevicius:** eh,

**Leandro Zacarias:** É,

**Andre Sanches Baliulevicius:** no caso do consignado,

**Leandro Zacarias:** assim,

**Andre Sanches Baliulevicius:** a política de proposta ela é não tem quase nada, tá tudo concentrado na política de contrato,

**Leandro Zacarias:** Aham.

**Andre Sanches Baliulevicius:** né? Então a política de contrato demora mais mesmo e também estamos olhando para ela.

**Leandro Zacarias:** อum

**Andre Sanches Baliulevicius:** Mas aí o desafio é política de proposta, né? Pra gente responder rápido pro cliente

**Ana Lucia:** Mas para mim não tá claro se o problema é a política de proposta ou até chegar na política de proposta,

**Andre Sanches Baliulevicius:** pode ser.

**Ana Lucia:** porque tem o filtro e tem e tem a proposta.

  
  

### **00:05:06**

  

**Leandro Zacarias:** simum

**Andre Sanches Baliulevicius:** É o filro.

**Ana Lucia:** Quando a gente olha aquela visão que as meninas mostraram,

**Leandro Zacarias:** M.

**Ana Lucia:** para mim não tá claro o que que tem lá dentro. Eu não sei se vocês têm essa visão, como é que eles chegaram naqueles números.

**Andre Sanches Baliulevicius:** Não foi surpresa ali para mim também.

**Leandro Zacarias:** Угу.

**Andre Sanches Baliulevicius:** Eu eu eu não sei exatamente aqueles números lá.

**Ana Lucia:** Tá.

**Flávio Costa Schechter:** Depende da jornada também, né?

**Andre Sanches Baliulevicius:** Ah,

**Flávio Costa Schechter:** Vou falar aqui.

**Andre Sanches Baliulevicius:** que tem a jornada IF e a jornada É verdade.

**Ana Lucia:** É, eu acho que primeira coisa vale a gente assim que mesmo eu abro um temper só pra gente tratar desse tema, pingar as meninas que prepararam o material para entender aquele número e eu e a gente coloca o Henrique também, que o Henrique ajuda a gente a criar os analíticos.

**Leandro Zacarias:** Угу.

**Ana Lucia:** Acho que a primeira coisa a gente precisa quebrar a visão CTPS,

**Andre Sanches Baliulevicius:** É.

**Ana Lucia:** depois entender aqueles números que a gente viu.

  
  

### **00:05:57**

  

**Ana Lucia:** É só da política de proposta ou é o tempo da gente rodar o filtro e aplicar a política de proposta,

**Leandro Zacarias:** Não é até, eu acho que é até gerar a proposta ali.

**Ana Lucia:** né?

**Leandro Zacarias:** É até ter até o preço,

**Ana Lucia:** Tá.

**Andre Sanches Baliulevicius:** Eh,

**Leandro Zacarias:** até ter o preço.

**Ana Lucia:** Uhum.

**Leandro Zacarias:** Acho que o que o que o que a gente falha é que a gente não tem a métrica exata de cada pedacinho, do quanto a prepou até a próxima de cada evento que aconteceu.

**Andre Sanches Baliulevicius:** é e as lacunas,

**Leandro Zacarias:** Eh,

**Andre Sanches Baliulevicius:** né?

**Ana Lucia:** Mas a gente tinha a gente tinha o time de analys,

**Andre Sanches Baliulevicius:** Os os eu vou falar para mim limbo,

**Leandro Zacarias:** Aham.

**Andre Sanches Baliulevicius:** porque eu não enxergo,

**Ana Lucia:** eles puxavam,

**Andre Sanches Baliulevicius:** né?

**Ana Lucia:** é que eles começaram a simplificar as queres.

**Andre Sanches Baliulevicius:** Mas nunca teve certo aqueles números.

**Leandro Zacarias:** É que eles é que eles é que eles puxam,

**Andre Sanches Baliulevicius:** A gente nunca conseguia.

**Leandro Zacarias:** né? É, eles eles fazem uma inferência.

  
  

### **00:06:31**

  

**Andre Sanches Baliulevicius:** É,

**Leandro Zacarias:** Acho que tem que ter uma métrica customizada na aplicação e e monitorando entre o início de uma chamada e até receber o evento ou fim da execução pra gente saber exatamente qual o gargalo.

**Andre Sanches Baliulevicius:** é isso.

**Leandro Zacarias:** Todos toda vez que a gente atacou de forma subjetiva, ah, vamos diminuir o tempo de consulta de propostas, ah, melhorou, aí beleza, aí perde prioridade porque melhorou, aí depois esse assunto vai voltando, aí volta, aí é outro gargalo.

**Marcela Mele Lucato Siffert:** Yeah.

**Leandro Zacarias:** Só que a gente nunca tem certeza qual é o gargalo. Acho que é só vai saber exatamente qual o gargalo se a gente construir um um uma métrica customizada em cada etapa, ó, assim, ó.

**Andre Sanches Baliulevicius:** E que não seja só essas estimativas,

**Leandro Zacarias:** B dar certeza. Exato.

**Andre Sanches Baliulevicius:** aproximações que a gente enxergue de verdade,

**Leandro Zacarias:** Exato.

**Andre Sanches Baliulevicius:** né?

**Leandro Zacarias:** Pra pra gente falar exatamente, a PRP levou 1.3 segundos na 95% dos casos, né? Então a gente tem 5% aqui que levou dois. Se a gente não tiver esse número exato, a gente vai ficar sempre discutindo esse assunto e ele vai se vai retornando, retornando.

  
  

### **00:07:20**

  

**Leandro Zacarias:** A gente melhora um ponto ali e depois volta a discutir a mesma coisa. É assim, eu já participei dessa conversa aqui, acho que três ou quatro vezes, a gente não chegou numa conclusão porque a gente ataca um ponto, melhora, mas nunca cria um monitoramento detalhado de cada etapa, né? A gente tem que priorizar isso.

**Andre Sanches Baliulevicius:** Et

**Leandro Zacarias:** E aí eu até falo na na nas agendas de originação ali, acho que produto tem que ter acessibilidade de de olhar, pô, esse aqui é um problema muito grave, então vamos deixar isso aqui de lado agora e vamos atacar essa parte que é engenharia,

**Andre Sanches Baliulevicius:** Eh,

**Leandro Zacarias:** né? Totalmente engenharia, que é criar esse essa esse ferramental, né? de de de consulta de de de métricas do ETAD em tempo real.

**Andre Sanches Baliulevicius:** você falou um bom ponto, Zaca.

**Leandro Zacarias:** Hum.

**Andre Sanches Baliulevicius:** A gente tá sempre tão afundado nas urgências, nas emergências,

**Leandro Zacarias:** Heum.

**Andre Sanches Baliulevicius:** que as coisas vão vão ficando, né? Eh, eh, e às vezes são urgências que ganha 1 milhão a mais,

  
  

### **00:08:08**

  

**Leandro Zacarias:** Sim.

**Andre Sanches Baliulevicius:** 500.000 a mais não muda ponteiro nenhum e a gente não tá olhando para e coisas estruturais grandes para permitir um bom crescimento. E e não tô falando, não tô julgando ninguém, tá?

**Leandro Zacarias:** Sim. Eu também não.

**Andre Sanches Baliulevicius:** Tô tô fazendo uma autoanálise aqui até eh mas acho que é para todos

**Leandro Zacarias:** Total. Eu também faço parte do problema porque eu também não tô precisando isso e não tô ajudando o produto a ter essa

**Andre Sanches Baliulevicius:** nós.

**Leandro Zacarias:** sensibilidade, né? Acho que inclusive por questões de não tá conseguindo participar de todas as agendas ali que de originação.

**Andre Sanches Baliulevicius:** Eh, acho que o Flávio colocou um ponto bem bem interessante aqui da gente inclusive separar o que é jornada IF do que é jornada carteira de trabalho, porque a jornada da carteira de trabalho cada segundo, cada meio segundo faz diferença mesmo para aparecer lá pro cliente. A jornada IF é a gente com o cliente, só não tem a concorrência ao mesmo tempo. Então isso talvez não seja o nosso maior problema.

  
  

### **00:09:04**

  

**Andre Sanches Baliulevicius:** Não é que não é para olhar, né? Mas não é o nosso maior problema.

**Leandro Zacarias:** E o volume é pequeno, né?

**Andre Sanches Baliulevicius:** E se a gente identificar que a gente cresceu na jornada IF e lá é que demora um pouco mais e a gente tá olhando um tempo médio falando que é tudo, às vezes talvez a gente nem tenha piorado na jornada da CTPS. E depois que o Flávio falou, me veio isso à cabeça.

**Leandro Zacarias:** Sim.

**Ana Lucia:** Tá bom? Eu acho que assim, ó, que que eu vou sugerir aqui de próximos passos? Eu vou abrir um temp específico desse tema. Não vou colocar 300 pessoas, vou fazer um fórum mais restrito possível pra gente tentar ser bem diretivo. Eu nem tinha visto a mensagem no Benefits. A Tati me mandou aqui, gente, aquele canal é difícil de acompanhar,

**Andre Sanches Baliulevicius:** Eu também não. também não.

**Ana Lucia:** tá? Eh, então eu vou abrir um temp, não? Eh, aí eu vou colocar o Henrique para ajudar a gente, mesmo com os números que ele tem, que podem não ser perfeitos, porque também tem o risco agora da gente,

  
  

### **00:10:01**

  

**Leandro Zacarias:** M.

**Ana Lucia:** nesse momento querer buscar a perfeição de uma coisa que a gente não fez até agora e a gente não sair do lugar.

**Andre Sanches Baliulevicius:** E não chegar a lugar nenhum.

**Ana Lucia:** Acho que assim, a gente tem que ter uma meta até final da semana que vem, esses números precisam cair drasticamente.

**Leandro Zacarias:** Sim,

**Ana Lucia:** Como é que a gente vai chegar lá? Eu ainda não sei,

**Andre Sanches Baliulevicius:** É.

**Leandro Zacarias:** mas eu acho que a gente não pode depois deixar de lado.

**Ana Lucia:** tá? Concordo,

**Leandro Zacarias:** Melhorou e não criar esse porque a gente sempre deixa de lado essa segunda parte,

**Ana Lucia:** concordo,

**Leandro Zacarias:** né?

**Ana Lucia:** concordo.

**Andre Sanches Baliulevicius:** Ya,

**Leandro Zacarias:** Uhum. M.

**Ana Lucia:** Vamos dar um jeito e eu vou me comprometer pra gente dar um jeito, como não sei, o tétris, a mágica,

**Andre Sanches Baliulevicius:** não, estamos junto.

**Ana Lucia:** o X,

**Andre Sanches Baliulevicius:** Gente,

**Ana Lucia:** sei lá. Eh, mas eu acho que assim, a gente tem que ter um compromisso de que até sexta-feira da semana que vem esses números têm que cair absurdamente.

  
  

### **00:10:39**

  

**Ana Lucia:** Que que isso quer dizer? Ainda não sei, mas o número tá bizarramente alto. Eu de fato tinha na minha cabeça que a maior parte das propostas a gente mandava em até 5 segundos,

**Leandro Zacarias:** Угу.

**Ana Lucia:** porque foi um trabalho que a gente fez lá atrás e a gente falou que que era isso que tava acontecendo. Aqueles números ali tiram a gente muito forte da concorrência, porque o ranking é por taxa e tempo. A nossa taxa, vamos combinar, não é das melhores comparado no mercado.

**Leandro Zacarias:** Угу.

**Ana Lucia:** E aí, se a gente também não tem o melhor tempo,

**Leandro Zacarias:** Eu

**Ana Lucia:** a gente perde muito volume ali na entrada.

**Andre Sanches Baliulevicius:** Não faz, se vocês fizerem uma simulação, só dou um aviso, vai ser um saco,

**Ana Lucia:** Acreditas,

**Andre Sanches Baliulevicius:** porque você meses depois vocês vão Ah,

**Ana Lucia:** não manda proposta para mim. Eu tô, eu sou sempre barrada.

**Leandro Zacarias:** tô recebendo até agora.

**Andre Sanches Baliulevicius:** é. Tá,

**Igor Oliveira:** E tem outro,

**Andre Sanches Baliulevicius:** mas é um saco,

  
  

### **00:11:19**

  

**Ana Lucia:** É.

**Igor Oliveira:** né?

**Andre Sanches Baliulevicius:** tá? Porque meses depois você vai continuar recebendo um monte de WhatsApp de empresa que você nunca ouviu falar. Isso é muito chato,

**Leandro Zacarias:** É.

**Andre Sanches Baliulevicius:** mas se você fizer experiência, você vai perceber que tem um monte de gente que eu acho que não calcula nada mesmo.

**Leandro Zacarias:** Eu também

**Andre Sanches Baliulevicius:** É meio do que o Sérgio falou,

**Leandro Zacarias:** acho.

**Andre Sanches Baliulevicius:** porque só manda uma proposta,

**Leandro Zacarias:** É isso.

**Andre Sanches Baliulevicius:** só pinga lá meio que na hora.

**Leandro Zacarias:** E nada a ver com o que você pediu, né? Tipo assim,

**Ana Lucia:** É,

**Andre Sanches Baliulevicius:** É isso também nada a ver do que com o que pediu.

**Leandro Zacarias:** um chute,

**Ana Lucia:** eh,

**Igor Oliveira:** F.

**Ana Lucia:** sim. Só que tem um negócio que a gente precisa lembrar, não sei se a regra ainda é essa, lá do começo do produto. Quando a gente envia alguma taxa na proposta,

**Leandro Zacarias:** você tem que Uhum.

**Andre Sanches Baliulevicius:** Não pode aumentar depois.

  
  

### **00:11:52**

  

**Igor Oliveira:** Так.

**Ana Lucia:** você tem que honrar ela ou baixar, você não pode subir.

**Andre Sanches Baliulevicius:** É, é, tem isso.

**Ana Lucia:** Tem esse detalhe,

**Leandro Zacarias:** Mas você pode ner.

**Ana Lucia:** tá? Yeah.

**Leandro Zacarias:** também.

**Ana Lucia:** Pode. E a gente nega,

**Leandro Zacarias:** Então,

**Ana Lucia:** a gente também não é toda a proposta que depois a gente aprova.

**Leandro Zacarias:** mas acho que esses casos aí que eles mandam assim no chute,

**Andre Sanches Baliulevicius:** Mas aí não adianta nada, né?

**Leandro Zacarias:** ele nega depois, né?

**Andre Sanches Baliulevicius:** Mas aí não adianta nada,

**Leandro Zacarias:** É,

**Andre Sanches Baliulevicius:** porque a gente só vai ter mais custos.

**Ana Lucia:** É.

**Leandro Zacarias:** sim,

**Igor Oliveira:** Não converte não.

**Andre Sanches Baliulevicius:** Se ele escolher nossa proposta,

**Leandro Zacarias:** sim.

**Andre Sanches Baliulevicius:** a gente negar depois,

**Igor Oliveira:** Mas se esse é o ponto que eu queria trazer também.

**Andre Sanches Baliulevicius:** vai ter custos.

**Ana Lucia:** É.

**Igor Oliveira:** Eu tava conversando eh com a Tati ontem inclusive sobre esse assunto e e depois de um certo tempo a gente não devia nem consultar porque senão a gente tá pagando consulta à toa porque não vai converter.

  
  

### **00:12:24**

  

**Igor Oliveira:** O cara que não recebe nos primeiros segundos ali, não tem porque a gente gastar dinheiro com consulta com esse cara. Então, eh, acho que tem que fazer uma inteligência melhor mesmo, tanto no motor quanto nas conexões com o motor para evitar custos e excedentes. Mesmo que a gente melhora a performance, ainda vai ter os outliners, né?

**Ana Lucia:** É, mas aqui tem duas etapas, tá, Igor? Não sei se você tem essa visão no consignado.

**Leandro Zacarias:** Угу.

**Ana Lucia:** A gente tem um filtro interno justamente para nem ficar gastando com crio motor, porque o volume ali é bizarro. Se tudo que vem da CTPS batesse no crio, o produto não se pagava. Basicamente é isso.

**Andre Sanches Baliulevicius:** Ne.

**Ana Lucia:** A gente não tinha nem lucro.

**Andre Sanches Baliulevicius:** Ne.

**Ana Lucia:** Então a gente tem um filtro que é ali com o time de DS e etc. Ajudou a gente a montar e tudo. Então ali a gente já tira uma galera.

**Leandro Zacarias:** Pré pré pré pequeno.

**Ana Lucia:** Aí o que a gente manda pro pro crio para fazer uma proposta já é uma base filtrada.

  
  

### **00:13:16**

  

**Igor Oliveira:** Ah, eu sei, mas eu tô falando no crio, se passar de um tempo, tinha que abortar, não fazer mais consulta, porque não faz sentido, né? 20 segundos, 30 segundos. Por que que eu vou devolver uma proposta pro cara se ele não vai converter?

**Ana Lucia:** Uhum.

**Igor Oliveira:** Enfim,

**Ana Lucia:** Tá bom.

**Igor Oliveira:** isso aí.

**Andre Sanches Baliulevicius:** É legal ver essa curva de conversão por tempo.

**Ana Lucia:** Yeah.

**Andre Sanches Baliulevicius:** Primeiro acho que a gente tem que olhar onde estão os gargalos de tempo e melhorar mesmo.

**Igor Oliveira:** Eu

**Andre Sanches Baliulevicius:** Mas o ponto do Igor, uma vez isso evoluído, a gente vê a curva de queda de conversão por tempo de resposta e e corta no ponto ótimo, né? Acho que isso aí faz sentido também.

**Igor Oliveira:** vou ter que sair para mf agora,

**Ana Lucia:** Eh,

**Andre Sanches Baliulevicius:** É, eu também.

**Igor Oliveira:** mas de ação aqui é um grupo de trabalho para pra gente conseguir achar o

**Andre Sanches Baliulevicius:** Eu também.

**Ana Lucia:** vai lá.

**Igor Oliveira:** problema.

**Ana Lucia:** E eu adicionei o Aurélio nessa agenda aqui.

  
  

### **00:14:01**

  

**Andre Sanches Baliulevicius:** Bom.

**Ana Lucia:** Eu sabia que ele não ia conseguir entrar para ele poder ver a transcrição.

**Andre Sanches Baliulevicius:** Ah,

**Ana Lucia:** Mandei uma mensagem pedindo,

**Andre Sanches Baliulevicius:** põe o Gus também que a senha ele já vê.

**Ana Lucia:** Mandei uma mensagem para ele pedindo um help.

**Andre Sanches Baliulevicius:** Se você

**Ana Lucia:** na semana que vem. Hoje ele não vai conseguir, mas semana que vem vê se ele consegue dar um apoio pra gente também.

**Andre Sanches Baliulevicius:** valeu, valeu.

**Ana Lucia:** Bom, mas acho que é isso, gente. Não sei se vocês têm mais alguma coisa talvez aqui pra gente alinhar. Acho que próximos passos é abrir o tempo e pingar o Henrique e pedir para ele ajudar a gente a avaliar os números ali.

**Andre Sanches Baliulevicius:** Boa.

**Ana Lucia:** Tá bom?

**Igor Oliveira:** Quem do nosso lado vai ficar locado?

**Andre Sanches Baliulevicius:** Eu tenho, eu vou pulando lá já,

**Ana Lucia:** Por enquanto não temos head countso por conta do tema de banguelas e da migração do

**Andre Sanches Baliulevicius:** né?

**Ana Lucia:** admin para serving. Tudo isso tem data e a gente não tem como mexer.

**Igor Oliveira:** Orelha,

**Ana Lucia:** É,

**Igor Oliveira:** põe um canhão.

**Ana Lucia:** eu pedi um help aqui pro Aurélio pra gente ver. por enquanto. Assim, eu ia usar com a A gente vai interagindo na trad.

**Leandro Zacarias:** Угу.

**Ana Lucia:** Zaca entra de férias também. Semana que vem eu fico como ponto focal de engenharia na discussão e aí eu que vou me virar aqui dentro para ver o que que a gente faz.

**Igor Oliveira:** Bom, pode me puxar, tá na terça-feira, só que eu tô off, mas depois da semana inteira eu tô aqui.

**Ana Lucia:** Tá bom. Tranquilo. Valeu, gente.

**Andre Sanches Baliulevicius:** Fechou.

**Ana Lucia:** Obrigada.

**Andre Sanches Baliulevicius:** Valeu,

**Ana Lucia:** Beijo.

**Flávio Costa Schechter:** Valeu, Okay.

**Andre Sanches Baliulevicius:** pessoal.

**Ana Lucia:** Tchau.

  
  

### **A transcrição foi encerrada após 00:15:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
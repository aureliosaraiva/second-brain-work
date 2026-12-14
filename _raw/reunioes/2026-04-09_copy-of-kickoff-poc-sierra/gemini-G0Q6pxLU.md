# ð Observações  

 9 de abr. de 2026

## Kickoff | POC Sierra 

Convidados [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com.br) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [~~Ricardo Forcano Garcia~~](mailto:ricardo.forcano@creditas.com)

Anexos [Kickoff | POC Sierra ](https://www.google.com/calendar/event?eid=N2VmMzgzbXFlZTQ2azkyZDhldm5zMTRnMXEgZGFuaWVseS5zYW50b3NAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.q14pj1mesyyp) 

  

### Resumo

O kickoff da POC da Sierra estabeleceu a metodologia do Teste C, complementando o Teste AB, para comparar a IA da Sierra com a conversão humana em negociações, focando na arquitetura de agentes e mitigação de alucinações via WhatsApp.  
  
**Início da POC Sierra**  
A Prova de Conceito (POC) com a Sierra foi iniciada como o Teste C para comparar a performance de IA especializada com a conversão humana na Factory de Sales. A POC utilizará a mesma jornada e aplicações do agente interno, visando atingir taxas de conversão iguais ou superiores às humanas.  
  
**Integrações e Fluxo Inicial**  
O foco inicial da POC são clientes 'Premium' de Auto Equity, com comunicação exclusiva via WhatsApp. O agente da Sierra necessita integração com as APIs de aplicação, Loan Application e audiência para iniciar o contato ativo e devolver o cliente para a esteira de formalização. O time discutiu a possibilidade de expansão do escopo para a jornada completa (fim a fim) em uma segunda etapa.  
  
**Aprendizados e Sucesso da POC**  
O principal aprendizado visa entender a arquitetura de agentes (único ou multiagentes) e estratégias de prompt para mitigar alucinações e prompt injections. O sucesso da POC foi definido como atingir 100 atendimentos convertidos, mantendo o mesmo nível de conversão atual dos consultores humanos.

### Detalhes

  - **Kickoff da Prova de Conceito (POC) da Sierra**: A reunião marcou o início da POC com a Sierra, visando avaliar a performance de soluções especializadas em IA conversacional em comparação com as factories de Creditas ([00:02:31](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.40s6sgzaqh7)). O principal objetivo é aprender e validar a plataforma da Sierra, que é um grande \*benchmark\* no assunto, para entender como seus aprendizados podem ser internalizados e para comparar sua performance com a conversão alcançada pela Factory ([00:05:03](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.5c1dhhnv0j25)). A POC é o Teste C, que complementa o Teste AB (comparação entre o agente interno e a operação humana) em andamento na factory de Sales ([00:06:29](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.axuhoqciiwuj)).
  - **Metodologia de Teste e Comparação**: O teste da Sierra (Teste C) será executado seguindo o mesmo princípio da Factory de Sales e competirá em igualdade de condições com o agente interno da Creditas, utilizando a mesma jornada e as mesmas aplicações. A intenção é que a Sierra atue como uma variável adicional, sendo um fornecedor externo e especialista na área ([00:06:29](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.axuhoqciiwuj)). A hipótese central é que o agente de IA da Sierra deverá ser capaz de conduzir conversas e converter clientes via WhatsApp com taxas de conversão comparáveis ou, idealmente, melhores do que as conversões humanas ([00:09:50](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.5qkbhascor9u)).
  - **Objetivos de Aprendizado com a Sierra**: A parceria com a Sierra visa entender como uma solução especializada pode apoiar a construção de IA conversacional, aproveitando sua experiência como referência na área ([00:08:30](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.6tpk2tavxyyx)). Há um foco intenso em aprender sobre a arquitetura de agentes (agente único ou multiagentes), a camada de orquestração, estratégias de \*prompt\*, manutenção de contexto e como mitigar alucinações e problemas como \*prompt injections\* ([00:09:50](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.5qkbhascor9u)). Outros pontos de aprendizado incluem a avaliação e monitoramento de métricas de qualidade e a estrutura de times mais eficiente para esse tipo de desenvolvimento ([00:11:15](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.k2al5gy0z0ey)) ([00:13:25](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.kectbd2g3fu)).
  - **Integrações de Sistema Necessárias**: Para a POC, o agente da Sierra precisará integrar-se com três ferramentas: a API de aplicação (referente ao contrato e proposta do cliente), a API da Loan Application e a API de audiência. A API de audiência foi criada pela Factory para selecionar e rotear clientes da esteira de crédito para comunicação, embora a origem exata (Acquisition ou Core) do cliente seja incerta ([00:11:15](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.k2al5gy0z0ey)) ([00:23:06](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.iqvasooygonz)). O time espera que a Sierra possa sugerir as melhores arquiteturas e integrações, questionando até mesmo se o caminho de integração via MCP (Microservice Component Platform) é o mais ideal ([00:19:48](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.jfkt9tm6fxbb)).
  - **Caso Inicial e Fluxo do Cliente**: O caso inicial da POC focará em clientes de Auto Equity, especificamente os clientes "Premium" de tripla isenção, com crédito pré-aprovado. A comunicação será exclusivamente via WhatsApp, sem voz. O fluxo esperado é que, após a aprovação na esteira de crédito, o agente da Sierra inicie o contato ativo, conduza a negociação, e ao ser bem-sucedido, devolva o cliente para a esteira para a etapa de formalização (documentação e assinatura) ([00:14:27](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.ifvkczzhh0mn)).
  - **Discussão sobre a Expansão do Escopo (End-to-End)**: Houve uma discussão sobre a possibilidade de expandir a POC para a jornada completa (fim a fim) no futuro, mas o foco inicial permanecerá na etapa de negociação ([00:15:32](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.h7f8fmpiqqer)). Sugere-se que, para uma segunda etapa, o desafio poderia ser expandir a complexidade da jornada, como a coleta de dados pessoais ou a cobrança de assinatura de contrato, em vez de focar apenas no desembolso, que é uma etapa mais simples ([00:20:58](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.dekjdiipusjr)). Essa expansão permitiria à Creditas aprender sobre a solução de problemas complexos e refluxos, acelerando o aprendizado da Factory ([00:21:55](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.bmte7sig9yym)).
  - **Composição do Time e Métricas de Sucesso**: O time principal para a POC será composto por Fabrício D'Morison Da Silva Marinho (líder técnico) e Felipe Bergamin (líder de negócio), com Daniely Luz Santos oferecendo suporte para desbloqueios ([00:23:06](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.iqvasooygonz)). Eles atuarão em regime de \*part-time\* com compromisso semanal, devido à metodologia de trabalho da Sierra ([00:25:23](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.vrk9y4hhhr6f)). A meta de sucesso foi definida como atingir 100 atendimentos convertidos pelo agente de IA, mantendo o mesmo nível de conversão atual dos consultores humanos ([00:23:06](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.iqvasooygonz)).
  - **Próximos Passos e Agenda**: O kickoff oficial com a Sierra está agendado para a próxima quinta-feira ([00:30:26](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.54mebzvxx6ex)) ([00:32:48](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.tju760yfpidg)). Antes disso, Thiago Goncalves sugeriu que Fabrício e Felipe realizem uma imersão com o time interno (incluindo o Decker e o Hdeec) para entender a arquitetura e o contexto da Factory, permitindo que cheguem à reunião com dúvidas mais focadas ([00:31:34](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.pk28cgf3dfb9)). É importante, contudo, manter um isolamento inicial entre o trabalho da Sierra e o da Factory, para garantir que as comparações de performance sejam válidas ([00:29:25](https://docs.google.com/document/d/1lSps2lgqf_dq2TUVrTrK_unPjSqRv5kCzgeG0Q6pxLU/edit?ouid=108913238464406425154#heading=h.vu05lvrvezse)).

### Próximas etapas sugeridas

  - \[Daniely Luz Santos\] Comunicar Jornada: Garantir que a visão completa da jornada fim a fim seja comunicada à equipe Sierra.
  - \[O grupo\] Revisar Conteúdo: Ler o artigo e assistir vídeos relacionados enviados por Ricardo.
  - \[Thiago Goncalves\] Marcar Conversa: Tentar agendar um papo com o CEO Brian da Sierra no evento em São Francisco.
  - \[Thiago Goncalves\] Adicionar Participantes: Incluir Fabrício e Felipe na reunião retro de IA de sexta-feira.
  - \[Thiago Goncalves\] Ajustar Reunião: Conversar com Ricardo sobre manter o timing da reunião de terça-feira.
  - \[Fabricio D'Morison Da Silva Marinho, Felipe Bergamin\] Obter Contexto: Dedicar tempo com a equipe interna para entender a arquitetura e as conexões da factory.
  - \[Thiago Goncalves\] Fornecer Contato: Compartilhar o contato da pessoa Hdeec com Daniely.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=n4-dvmY9PCYDqL6glvb0DxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 9 de abr. de 2026

## Kickoff | POC Sierra  - Transcrição

### 00:00:00

   
**Thiago Goncalves:** Что? E aí, Dani? Tudo bem? Mas ok, tudo bom?  
**Marcos Masuchi:** Beleza,  
**Thiago Goncalves:** Fala,  
**Marcos Masuchi:** tranquilo.  
**Thiago Goncalves:** Felipe.  
**Felipe Bergamin:** E gente, boa  
**Thiago Goncalves:** Boa  
**Felipe Bergamin:** tarde.  
**Thiago Goncalves:** tarde.  
**Felipe Bergamin:** Internet acabou de cair. Tô rodeando o celular aqui, então acho que se a conexão ficar ruim, é por isso, tá?  
**Thiago Goncalves:** Beleza. Ah, só falta o Fabrício e o Alé, né? Ricardo não vai conseguir.  
**Daniely Luz Santos:** Aha.  
**Alexandre Keller Albalustro:** Boa tarde, pessoal. Tudo bem?  
**Thiago Goncalves:** quer dar um pingzinho no fã só para ver se ele  
**Daniely Luz Santos:** Да. Vou compartilhar minha tela aqui enquanto isso.  
**Fabricio D'Morison Da Silva Marinho:** Tá. Boa  
**Daniely Luz Santos:** É para abrir isso.  
**Thiago Goncalves:** Boa tarde, Fabrica.  
**Daniely Luz Santos:** Joia.  
**Fabricio D'Morison Da Silva Marinho:** tarde,  
**Daniely Luz Santos:** Bora lá, gente. Botar aqui a apresentação.  
   
 

### 00:02:31

   
**Daniely Luz Santos:** Eh, bom, eh, vamos, enfim, fazer o nosso kickoff eh, da POC da Sierra. Eh, prazer, Felipe. Acho que a gente nunca trabalhou juntos e acho que principalmente, né, acho que queria convidar aqui Thiago e Mazuk, se puder passar o máximo de percepções também pra gente conseguir compartilhar o máximo com eles. Eh, eu tentei fazer uma apresentação para ficar mais fluida essa comunicação, mas o que é aquele mesmo documento que a gente eh discutiu no in person, tá? Só transformei num PTT.  
**Marcos Masuchi:** Boa. Legal. Yeah.  
**Daniely Luz Santos:** Eh, e aí, gente, eh, acho que trazer aqui uma uma visão que não tá aqui para começar. A gente hoje tem as factories, eh, eh, acontecendo, né, a factory de sales e a de é collections que fala agora esqueci o nome.  
**Alexandre Keller Albalustro:** CX collectiv.  
**Daniely Luz Santos:** Collections se collection.  
**Thiago Goncalves:** collection  
**Daniely Luz Santos:** Obrigada. Eh, e a gente tá fazendo, tentando aprender o máximo ali dentro das factors, que o objetivo em si, né, a gente conseguir comparar o consultor e a factor, né, quanto que a gente tem de performance, quanto que a gente melhora eh a questão de redução de custo.  
   
 

### 00:03:45

   
**Daniely Luz Santos:** E aí que surge quando a gente olha pra apox da é o nosso, né? A gente tá fazendo teste A, B, não, o A é a automatização, né? Na verdade, quanto que a gente consegue automatizar o fluxo, o B é o quanto que a gente consegue p um agente conversacional ali dentro do dentro da jornada da Creditas e ter uma melhor performance. E o C é como que a gente consegue pegar uma empresa que é referência em a conversacional. Serra é uma das eh grandes referências em conversacional e testar e aprender com ela pra gente ter todos os cenários possíveis, né, quando a gente pensa em nessa jornada de eh melhorar o atendimento, tornar mais rápido o atendimento, mas também ter uma gestão, uma redução de custo ali dentro da das comunicações com os clientes. E aí aqui que surge a ideia é começar com o case, o mesmo case que o time do Decker tá rodando lá dentro do ambiente eh da factory de seos. Eh, e aí qual é o objetivo, né? Acho que só para reforçar também. Pode falar  
**Thiago Goncalves:** É, deixa só complementar essa essa essa introdução sua, Dani, que você fez muito bem,  
**Daniely Luz Santos:** ti  
**Thiago Goncalves:** pessoal.  
   
 

### 00:05:03

   
**Thiago Goncalves:** Bom, acho que vocês sabem como o que é factory, qual que são os objetivos ali e aí a a Dani já complementou, mas um dos grandes objetivos aqui, complementei na fala da Derne, é colocar vocês para competir com a factor também. A gente de fato quer aprender aqui com quem é especialista nesse assunto, eh, para entender o que que a gente pode, eh, colher de aprendizados da Sierra e afins, pra gente trazer isso para dentro de casa também e obviamente também validar a plataforma, entender se é uma plataforma que a gente poderia considerar no futuro. Então tem vários aprendizados aqui, mas o nosso foco principal, como a Dani comentou, é conseguir comparar também performance deles com performance do que a gente tá fazendo, dado que eles são um grande benchmark. Então, qual vai ser, olhando para uma empresa que é um grande benchmark no assunto, a conversão, por exemplo, dele, se comparar com a conversão que a gente tá atingindo? Aí a gente sabe o quanto a gente tem de oportunidade para chegar lá. Então, eh, eu tô super empolgado para essa FOC, inclusive para conhecer a plataforma deles, porque eu acho que que eles têm bastante conhecimento, então acho que vai ajudar muito a gente a acelerar tudo que a gente tem aqui do ponto de vista de e a conversacional, principalmente a curva de aprendizado nossa.  
   
 

### 00:06:29

   
**Thiago Goncalves:** Então, acho que esse é o objetivo principal da POC, que é o que a Dani vai tratar agora, tá?  
**Felipe Bergamin:** Só uma dúvida, eh, o, o agente teoricamente, né, o agente que a gente que a CA vai construir, ele vai meio que competir emo de igualdade com o nosso agente. Eu quero dizer, vai ser a mesma jornada, a mesma esteira, eles não vão atuar em nenhuma consultoria de modelo de atendimento nem nada. É literalmente o agente, né?  
**Thiago Goncalves:** É literalmente ó, gente. Eh, a quando a Dani comentou, né? Dani quer falar daquele teste ABC.  
**Daniely Luz Santos:** Pode, pode  
**Thiago Goncalves:** Quando comentou se a gente vai ter um teste A,  
**Daniely Luz Santos:** ir.  
**Thiago Goncalves:** um teste B, um teste C. É, é, é o teste AB que a gente tá fazendo lá na factory. É o quê? A gente tá comparando a conversão do agente que a gente tem com a operação. Então, a gente tá rodando um teste AB lá. De fato. Aqui a gente tá colocando mais uma variável que é o C, que é com fornecedor externo e especialista no assunto.  
   
 

### 00:07:23

   
**Felipe Bergamin:** Okay.  
**Thiago Goncalves:** Então, quando ela falou do teste A, B e C, eh, é como se fosse um teste AB, só que agora com uma com uma empresa ali, por isso que seria o C. Então, é para rodar exatamente a o mesmo princípio da da factor de seias.  
**Daniely Luz Santos:** na idealização. A gente também pensou nessa questão, Felipe, que é se eles mudarem aqui dentro da factory, a gente também precisa mudar. Então, a a gente tá usando as mesmas aplicações que eles. A ideia é a gente consumir a mesma aplicação. São duas aplicações, eh, uma que foi feita lá dentro da factory e a outra que é a Loan Application, que é que é dentro da Creditas mesmo, que é a aplicação que gera as propostas. Eh, e a ideia que a gente quer trabalhar é que competindo de igual para igual, que eles, se eles alterarem lá, a gente expande. Você vai ver que eles têm um grupo bem específico. Se eles expandirem lá, a gente vai conseguir expandir com a mesma rapidez, a gente não ter que fazer nenhum ajuste. Então, a gente pensou numa jornada que fosse mais fácil e fluida eh para isso. Eh, aqui só trazendo para vocês um contexto, né?  
   
 

### 00:08:30

   
**Daniely Luz Santos:** Eu acho que é meio claro para todo mundo, mas só para eh deixar todo mundo na mesma página, né? a gente busca aqui trazer mais escalabilidade. Hoje a gente tem limitação, né, do horário dos consultores. A gente para de atender os clientes hoje por conta eh de do de seu atendimento hoje totalmente dependente humano. A gente tem uma grande oportunidade com IA, né? Todo mundo aqui sabe que a gente tem essa oportunidade. Então a gente quer testar e aprender cada vez mais como utilizar e essa oportunidade de ter a parceria com a Sierra, que é uma grande referência dentro de IA conversacional. Depois se vocês quiserem, é legal dar uma olhada no YouTube, assim, eles têm vários vídeos explicando, eles eles meio que botaram como referência para eh ensinar como fazer e a conversacional, assim, acho que foi um dos grandes pontos deles. Então, o objetivo dessa POC é a gente conseguir entender o como uma solução especializada pode apoiar na construção, né? Então, a gente já tem uma começando com todos os os principais os melhores especialistas da Creditos, né, que estão lá dentro da factory. Agora a gente quer pegar uma solução super especializada, já pronta para uso e testar o quanto que isso melhora pra gente, o quanto é viável utilizar isso nos fits de venda, como que a gente, gente, desculpa, eu faço um minuto, como que a gente garante que isso funcione quando a gente pensa nas etapas de venda?  
   
 

### 00:09:50

   
**Daniely Luz Santos:** a a hipótese que a gente traz, né, que é o a gente vai conseguir conduzir uma conversa via WhatsApp e converter o cliente tendo as eh conversões comparáveis. Eh, eu vou até acrescentar porque o o o Ricardo trouxe que é a gente espera que seja melhor, na verdade, do que as conversões do humano. Então aqui a gente tem expectativas que IAS tenha uma conversão melhor do que a do humano. Eh, e aí o que que a gente quer aprender aqui, né? Porque eu acho que um dos pontos que a gente trouxe que é a gente tá tá se aproximando de uma de uma empresa super especialista que se porta como referência no assunto. E a gente quer aprender também muita coisa. A ideia aqui é a gente eh esse time conseguir aprender e a gente ir entendendo que faz sentido compartilhar com as féas. Eu acho que tem uma tem uma parte que a gente quer que eles aprendam também, né? Eh, mas aí conforme a gente for entendendo, a gente levar alguns aprendizados também para eles. Então, é arquitetura de agentes, se eles, se a gente trabalha com a essa visão, né, de ter um único agente ou ter multiagentes dentro da jornada para conseguir resolver os problemas do cliente, a camada de orquestração em si, quaisão, qual a melhor estratégia de prompt, como que faz manutenção de contexto, como que faz a condução do cliente, como que evita repetições, textos longos?  
   
 

### 00:11:15

   
**Daniely Luz Santos:** Eh, como hoje a gente já sofre hoje nas factories, eh, qualidade e alucinações, né, técnicas, como que eles hoje usam para eh avaliar, mitigação de problemas em prompt, prompt injections, eh, filtros, quais são as camadas extras, avaliação e monitoramento, métricas de qualidade, de como eles estão acompanhando e como eles estão monitorando essas comunicações. a gente entender quais qual é quais são as métricas que eles usam hoje nos evaluations deles, eh como que vai funcionar essas integrações entre sistemas, né? Aqui a gente tá falando de três ferramentas que a gente precisa integrar, né? aí pra gente mandar as pessoas. a LOA, a LOA API, que é onde tem as informações daquela proposta do cliente e eh a API de audiência, que é a API criada lá pelo time eh da Factory. Eh, também queremos entender estruturas de times.  
**Marcos Masuchi:** Desculpa rapidinho. O que que essa page de audiência faz?  
**Daniely Luz Santos:** Sim.  
**Marcos Masuchi:** Que tipo de informação tem lá tem dentro e ela conecta em qual  
**Daniely Luz Santos:** Eh,  
**Marcos Masuchi:** componente?  
**Daniely Luz Santos:** ela basicamente ela vai foi uma foi feita lá dentro da factory só para roubar clientes da esteira.  
**Marcos Masuchi:** Ah,  
   
 

### 00:12:24

   
**Daniely Luz Santos:** Ela vai pegar os clientes que estão na esteira e mandar pra gente poder comunicar com informações que  
**Marcos Masuchi:** ela, mas aí ela vai,  
**Daniely Luz Santos:** precisa.  
**Marcos Masuchi:** mas ela pega cliente do qu de person. Qual é o componente? Vocês sabem? D vem.  
**Daniely Luz Santos:** Eh,  
**Thiago Goncalves:** Eu  
**Daniely Luz Santos:** eh, o, eles vão pegar o diretamente da Low Application, da L application, não, da Exition,  
**Marcos Masuchi:** algum componente de acquisition que tá olhando o cliente que ele criou um lead no lead  
**Thiago Goncalves:** tenho dúvida se é acquisition ou se é Eu tenho dúvida só se ele pega de Acquisition ou  
**Daniely Luz Santos:** Porque  
**Thiago Goncalves:** é do próprio MDA antigo, não, como é que é o nome lá do core. É porque basicamente o que que ele pega ali,  
**Marcos Masuchi:** Ah,  
**Thiago Goncalves:** ele rouba e ele seta quais são as características do cliente. Então é um cliente de tripla isenção e a cliente premium e a é o  
**Marcos Masuchi:** ouro.  
**Thiago Goncalves:** cliente ouro. Aí ele pega a parte desse cliente para entrar na jornada conversacional e parte vai lá pr pra jornada tradicional. Eh, eu não sei exatamente da onde que ele pega, qual etapa,  
   
 

### 00:13:25

   
**Marcos Masuchi:** Tá bom.  
**Thiago Goncalves:** se ele já pega ali deition ou se ele pega do core.  
**Daniely Luz Santos:** É,  
**Thiago Goncalves:** Mas é  
**Daniely Luz Santos:** eu acho que eu viajei falando aquisition,  
**Marcos Masuchi:** Beleza.  
**Daniely Luz Santos:** até porque ele é já um cliente com crédito aprovado,  
**Thiago Goncalves:** isso.  
**Daniely Luz Santos:** né? Não sei se ali na em Acredit a gente não pegaria esse cliente. Então é, realmente tava eh aí uma outra coisa que a gente quer, acho que aqui tem um ponto importante que é a gente criou as estruturas das factores de uma forma que como fazia sentido pra gente. A gente quer entender para el com eles qual a melhor estrutura desses times também, né? Eles a gente esperava que eles fossem pedir mais pessoas, eles pediram um líder técnico e um líder de negócio para atuar e ser as pessoas referências. Então, a gente quer tentar entender como que funciona e como que a plataforma deles funciona, os eh os frameworks se são reutilizáveis, a capacidade de acelerar para novos cases, se a gente quer depois tentar trazer o case de CX para dentro do desse ambiente também. Então, a ideia aqui são a gente quer de alguma de uma forma global, né, a gente quer entender como que é o o a forma como eles trabalham para entender se é a melhor forma pra gente também.  
   
 

### 00:14:27

   
**Daniely Luz Santos:** Eh, então qual que é o case inicial, né? A gente vai focar em autoequity, a comunicação via WhatsApp, então não tem eh voz nesse caso. O recorte de clientes são esses clientes premiums, né? Clientes aprovados na esteira de crédito. O primeiro empréstimo eh isenção tripla, sem comprovação de renda, residência e vistoria de veículo. O fluxo esperado, né? A aprovação, após a aprovação da esteira, o agente já inicia esse contato ativo via WhatsApp. Ele conduz uma conversa de negociação e finaliza a etapa de negociação. Basicamente, a hora que ele precisar mandar as documentações, devolve pra esteira novamente. Então, a gente quer começar com esse pedaço aqui, que é a comunicação em si de negociação, garantir que o cliente vai seguir na esteira e aí quando ele der o OK, a gente passa pro time de negociação para de de formalização. Eu acredito, né, gente, que é a etapa que vai depois.  
**Marcos Masuchi:** Ô Dani,  
**Felipe Bergamin:** emissão de  
**Marcos Masuchi:** mas só um ponto pra gente, ó.  
**Felipe Bergamin:** contrato só  
**Marcos Masuchi:** Vai lá, Felipe, fala aí, depois eu falo.  
   
 

### 00:15:32

   
**Felipe Bergamin:** tava complementando que ela que ela comentou. Mas P.  
**Marcos Masuchi:** Ah, então o que eu tava pensando é assim, a gente sempre que fala da do case, até até quando discute a factory de sales, a gente fala que a nossa a nossa missão macro é fim a fim, né? É fazer uma venda do início até o final. Só que aí a gente teve uma escolha que é pegar um pedaço específico, que é esse pedaço aqui, até a condução da conversa e da negociação. Eu não sei, talvez vha a pena para para no caso da da Sierra, quando a gente for ter as conversas com ele aí, Dani e Thiago e o time, a gente falar da missão que a gente quer no fim da no médio longo prazo, vai, digamos assim, só que ao mesmo tempo não tirar o foco dessa dessa etapa aqui. Certo? Faz sentido o que eu tô falando, né?  
**Daniely Luz Santos:** Sim, sim. Acho que é super importante até para eles entenderem, porque a gente compartilhou com eles até passando um status para vocês, eh, eu consegui a aprovação para compartilhar com eles as conversas, como que as conversas acontecem. Então, acho que é legal passar para eles que não em algum momento vai ser emitwend porque ali tem coisas das etapas que acontecem via WhatsApp que era bom eles terem essa visão também.  
   
 

### 00:16:41

   
**Daniely Luz Santos:** Então, eh, eu vou garantir que amanhã a gente, eh, eles estão para, a gente tá negociando a data ainda aqui com eles, mas assim que eu fechar a data, eu passo para, eu garanto com eles que a gente vai eh deixar claro essa visão que vai ser a jornada por completo.  
**Thiago Goncalves:** Mas eu gosto dessa provocação do Masuk aqui, que eu acho que é interessante.  
**Daniely Luz Santos:** Sì.  
**Thiago Goncalves:** A gente tem um objetivo específico agora e inicial, mas eu acho que a gente poderia combinar com eles, até porque também a gente tá pagando aí a poque, né? Tudo bem, é um valor íntimo e simbólico perto do que eles queriam. Eh, a gente poderia combinar com eles, não sei se é possível, a gente falar, cara, a gente quer uma segunda etapa. Aqui a gente tá querendo comparar uma coisa, mas a gente quer uma segunda etapa e até o final do funil para ver o que eles fazem, pra gente aprender sem a nossa a nossa a nossa facture chegar até o final do funil ainda que eles não vão chegar, tipo, como será que eles vão fazer isso, né? Eu acho que é um ponto interessante essa do assim.  
**Daniely Luz Santos:** Tem um ponto de  
**Thiago Goncalves:** Porque aí talvez ele solucione isso de uma forma que a gente nem tava imaginando.  
   
 

### 00:17:46

   
**Daniely Luz Santos:** atenção.  
**Thiago Goncalves:** E pô, pode ser uma solução muito boa que ajude o Decker a encortar o caminho, mas tem um objetivo  
**Marcos Masuchi:** É porque eles podem.  
**Daniely Luz Santos:** tem um ponto de tem um ponto de atenção e benefício que  
**Marcos Masuchi:** Vai lá, vai lá,  
**Daniely Luz Santos:** é é porque assim ela ela pode ser uma atenção e pode ser um benefício paraa factory no futuro,  
**Marcos Masuchi:** Dani.  
**Thiago Goncalves:** Да. M.  
**Daniely Luz Santos:** que é o ponto que eh muito a gente não tem um um ambiente se é o service de MCPs hoje para conexão ou IP em si.  
**Marcos Masuchi:** Sim.  
**Daniely Luz Santos:** E aqui a gente pode trazer um trabalho maior para ter que esperar, né? como a gente não tem eh as pessoas das áreas, desculpa, as pessoas das áreas eh criando, então pode ser que seja um benefício a gente já fazer esse mapeamento e entender os o a os desenvolvimentos que a gente tem que solicitar para as áreas, tipo a aplicação que a gente vai ter que solicitar alguma coisa para documentação, pro time de formalização e tal. Eu acho que isso é bem benéfico para todo mundo. Só só trago que não vai ser tão rápido por conta de, né, ser uma área que a gente ainda não explorou, pode ser que tenha coisas para desenvolver.  
   
 

### 00:18:56

   
**Daniely Luz Santos:** Acho que vale a gente entender.  
**Marcos Masuchi:** Sim, mas é que mas eu um ponto assim para começar é isso que você tá que você colocou na tela. É isso aí. Eles vão começar assim. E aí no no desenrolar, vamos pensar um cenário muito positivo para serra. Eles eles resolvem esse problema em uma semana que a gente tá aqui um mês, né? O decker começou aí o time, então um mês, um pouco mais, talvez do que isso, dois meses. Aí eles vão querer um desafio adicional e a gente vai entendendo esses esses robo blocks que você colocou, Dani. De repente a gente vai ter que desenvolver uma coisa nova. Isso é um isso é muito positivo, porque a gente vai est aprendendo coisas diferentes, mas ao mesmo tempo é legal começar pequeno, entre aspas, e ver como que eles desenrolam isso aí, né? eles, mas mais o time  
**Daniely Luz Santos:** Perfeito.  
**Marcos Masuchi:** aqui.  
**Daniely Luz Santos:** Aí o Thiago coloca uma coisa aqui no chat que também é bem legal, que é a gente não sabe como eles vão pedir, né? Aí eles podem pedir, ah, conecta diretamente na PI que você já tem e tal.  
**Marcos Masuchi:** Exato, exato,  
**Daniely Luz Santos:** Eu acho que vale vale super a gente trazer esse ponto para  
   
 

### 00:19:48

   
**Marcos Masuchi:** exatamente. Eles podem eles,  
**Daniely Luz Santos:** eles.  
**Marcos Masuchi:** eles podem e devem estar num nível conceitual do tema diferente do que a gente tá. E, ou seja, tem coisas que a gente nem sabe que existem eles já sabem e vão e vão mostrar,  
**Daniely Luz Santos:** Exato.  
**Marcos Masuchi:** né?  
**Thiago Goncalves:** É, inclusive a vai ajudar a gente a pensar se o NCP é o melhor caminho mesmo,  
**Daniely Luz Santos:** Perfeito.  
**Thiago Goncalves:** porque eles podem chegar e falar, pô, a gente tá tendo uma impressão aqui que sim, parece que, pô, quando é o MCP tá sendo melhor e tudo mais, mas eles podem chegar e falar, cara, o MCP tá sendo só perca de tempo, a gente tá fazendo tudo assim. E aí a gente, pô, legal.  
**Felipe Bergamin:** Eh, uma pergunta aqui, né? Eu não tenho 100% do contexto da IA Factor, que eu não participo dos fóruns, mas eh a gente tem a ideia de só aumentar a o o agente autônomo ali conforme a gente aumenta esse perfil ouro de triple isenção. Ou a gente também pretende que esse agente faça, por exemplo, né, uma coleta de dados eh pessoais de residência, esse tipo de coisa, que é uma das etapas do nosso processo, porque seria talvez, ao invés de eu pensar no ponto a ponta, eu também subir para uma complexidade maior ali de negociação, né, uma possibilidade, não sei se ficou claro.  
   
 

### 00:20:58

   
**Felipe Bergamin:** Ne.  
**Thiago Goncalves:** ficou eh na desculpa, Daniel, posso responder essa? Nia factory. E o foco tá sendo esse inicialmente, mas a ideia é ser ponta a ponta lá do começo ou até o final. eles só delimitaram o problema para conseguir atacar uma parte do problema mais específico. E aí comecendo até com um caso um pouco mais simples, que é o triple isenção, para a acelerar a curva de aprendizado em cima do uso da IA, aí depois começar de fato aí para casas mais complexas e afins. Mas é um caso até que poderia ser um cenário nessa segunda etapa,  
**Felipe Bergamin:** Eh Porque aqui  
**Thiago Goncalves:** né, da do que a gente falou de ir até o final.  
**Felipe Bergamin:** é  
**Thiago Goncalves:** A segunda etapa pode ser, cara, agora é completo lá da coleta do documento ou até tudo, sabe? Aí a gente vê mesmo.  
**Felipe Bergamin:** invés de ir até o final do perfil ouro, a gente abrange o a etapa, sei lá.  
**Thiago Goncalves:** Grande outros casos é colocar em casos mais  
**Daniely Luz Santos:** Esse é esse é um outro olhar interessante também, né, que é tipo em vez de expandir tendo que pegar várias novas aplicações,  
**Felipe Bergamin:** Entendi.  
   
 

### 00:21:55

   
**Thiago Goncalves:** é  
**Daniely Luz Santos:** eu expandi pegando mais perfis, né? né? Conforme eu aprendo, em vez de pegar mais jornada, né? Isso, isso é bem legal também. É uma ótima oportunidade.  
**Thiago Goncalves:** ô Felipe, eu acho que esse daqui é um ponto super bom mesmo. Acho que você como cara do negócio, você vai conseguir dizer até onde que, pô, isso aqui vai me impactar mais, isso aqui vai ser mais interessante. E eu concordo com você, talvez até o final, cara, é um processo que a gente vai automatizar numa etapa muito simples, que é fazer o desembolso,  
**Felipe Bergamin:** Tá?  
**Thiago Goncalves:** o pagamento, sei  
**Felipe Bergamin:** Porque se a gente não vai automatizar o contrato,  
**Thiago Goncalves:** lá.  
**Felipe Bergamin:** isso vai ficar ainda lá em formalização. Depois disso, a gente emite o contrato, envia, já envia automaticamente pro cliente e o cliente pode assinar automaticamente. Então, eh, o máximo que a gente teria ganho aqui é a gente treinar um agente para cobrar assinatura, para perguntar porque que o cliente não assinou, esse tipo de coisa, sabe? Então,  
**Thiago Goncalves:** É, é. E aí talvez expandir vai gerar uma curva de aprendizado que vai ajudar a acelerar a facture, porque aí é onde vai começar os problemas mesmo, os refluxos e um monte de bo lá.  
   
 

### 00:23:06

   
**Daniely Luz Santos:** A gente realmente precisava de alguém de do negócio aqui para trazer a visão.  
**Thiago Goncalves:** Init.  
**Daniely Luz Santos:** Muito bom. Eh, então acho que acho que também é algumas oportunidades que a gente vai entendendo e por isso você vai ser a pessoa líder de negócio para entender. E a ideia também trazendo aqui a explicação, acho que na próxima traz aqui, mas eh a ideia é que o Fabrício seja essa pessoa técnica que vai fazer essas conexões, que vai conectar ali com o time do Aurélio na Low Application, com o time da Ei Factory. E você vai ser essa pessoa de negócio, entendendo qual é uma qual que a gente tem que seguir aqui. Então acho que vai ajudar bastante porque que tá dando um problema ou outro. Então temos um um green team aqui porque o Fabrício é muito bom também e acho que vai ser a dupla dinâmica. E aí, né, a gente só voltando, a gente já fui falando isso, mas só para repetir aqui, a gente as conexões para esse usage necessárias são a a conexão com a Twin no application e a essa API de audiências criadas pela criada pela factory. Eh, e a gente deu uma ajustada na métrica de sucesso. Quando a gente olha lá na Factory, eles colocaram lá uma primeira meta de de 10. A gente colocou aqui uma primeira meta de 100 atendimentos convertidos ao agente GA.  
   
 

### 00:24:27

   
**Daniely Luz Santos:** Eh, mantendo, né, a gente quer manter, não quer só chegar no 100, mas a gente quer manter a mesma conversão hoje que tem o consultor, né? Então, não é só bater aquela meta e sim a gente manter o mesmo nível de conversão. Eh, o time vai ser vocês dois como foco principal. Eu continuo apoiando vocês para algum algum desbloqueio que precisar também. E é isso, gente. Eu terminei com uma motivação, mas é porque minha minha IAC fez a apresentação aqui, ela tava animada.  
**Marcos Masuchi:** É bom, né? Isso. O não, e até até eu também eu sou zero motivacional, cara. Eu e é bom que a I às vezes puxe a gente para ser isso.  
**Thiago Goncalves:** Isso, que isso, cara?  
**Daniely Luz Santos:** Mas é isso,  
**Marcos Masuchi:** Hã,  
**Daniely Luz Santos:** gente. A gente vai construir o futuro de vendas aqui.  
**Marcos Masuchi:** não, eu dei eu eu particip alguém participou do workshop ontem da que do o Felipe tava, eu pedi um feedback da pro cowork do meu workshop. É muito interessante, cara. Ele deu um feedback do que do que do que foi bom, do que não foi bom, da fala.  
   
 

### 00:25:23

   
**Marcos Masuchi:** É muito legal. Mas assim, eh, eu acho que é o ponto que a Dani falou, cara. O o Fabrício aí, Felipe, o o Keller entendo que tá parttime, né, Keller? Você vai você tá olhando outras frentes também, certo? É, já tá em outras frentes aí.  
**Alexandre Keller Albalustro:** É.  
**Marcos Masuchi:** E o o Agora eu queria eu queria só resgatar esse ponto. Felipe e o Fabrício vão estar 100% aqui ou não? Como que vai  
**Daniely Luz Santos:** Ah,  
**Marcos Masuchi:** ser?  
**Daniely Luz Santos:** o pessoal da deles pediram part time. Eh, isso porque eu acredito que muita coisa vai estar executando lá pelo time deles.  
**Marcos Masuchi:** Vamos lá.  
**Daniely Luz Santos:** Eles pediram eh um compromisso de semanal por enquanto. O que eu passei para eles na última reunião é que a gente quer acelerar, então precisando, tipo, ah, se o time precisar eh dar mais atenção e tal, a gente a gente conversa aqui entre nós e a gente tenta fazer com que tenha mais atenção. Mas eles falaram que para esse início eh semanal não no tipo é muito mais eles pegando as coisas, pedindo pra gente, a gente vai voltar com trabalho para casa, devolve para eles.  
   
 

### 00:26:26

   
**Daniely Luz Santos:** vai ser meio que esse caminho,  
**Marcos Masuchi:** Bra.  
**Daniely Luz Santos:** mas seria partime por enquanto. E acho eh pelo pela forma que eles trabalharam, eles falaram até não, máximo que a gente precisaria era duas vezes por semana. Então vamos acompanhar o quanto que eles vão, como que vai acontecer. como eles rodam com muitas áreas, né, então imagino que ele já tem uma um formato bem estruturado.  
**Marcos Masuchi:** Vamos. E aproveitem aí, Fabrício e Felipe, pô, um baita frente aí importante que que estamos bem bem entusiasmados aí, cara. Acho que vai ter bastante aprendizado legal aqui, porque realmente Ah, uma coisa que eu ia falar que é é parênteses total, é o Vira e mexe, o Ricardo manda no nosso canal lá da Efector algumas coisas do blog da Sierra. Eu me inscrevi no Blog da Serra e toda semana eles mandam coisas legais. Se vocês não fizeram ainda aí, se inscrevam, cara. Vem muita coisa nova. Ele desenvolveram agora um PCI de e-commerce. Tem coisa que não tem muita relação com que a gente faz, mas é legal para cacete, cara, que eles são eles são fera mesmo. Tem umas tem umas talkers do CEO deles também que acho que é é Brian, se não me engano, que é um cara fera também.  
   
 

### 00:27:28

   
**Marcos Masuchi:** Bacana. trabalhar com eles também vai ser vai ser uma oportunidade paraa gente aqui. Gente, aqui.  
**Thiago Goncalves:** O BR inclusive vai est no evento que eu vou semana semana que vem, não, começo do próximo mês lá em São Francisco. Acho que eu vou semana, semana que vem, não, começo do próximo mês lá em São Francisco, eu vou tentar marcar um papo com ele para para conhecer um pouco mais.  
**Marcos Masuchi:** Boa. Ah.  
**Thiago Goncalves:** Legal. Eh, pô, ia só complementar o Massuk aqui falando que, putz, é um projeto, cara, acho que é aqui tem uma boa oportunidade da gente conhecer e aprender com eles também, mas também acho que que é um pouco diferente do que vocês estão fazendo no dia a dia. Então, é até legal para desbravar um pouquinho outros ares ali e dar uma distraída, né? Porque o nosso dia a dia às vezes ele é meio pesado. Isso daqui vai ser vai ser um negócio legal. Eh, eu ia até comentar, eu não sei se vai fazer muito sentido no começo, mas tô pensando aqui, mas que eu acho que seria legal a gente acompanhar via, a gente já tá acompanhando pela Dani, eh, a no BPM de A nosso lá, que que na retro de A, nossa, eu acho que faz sentido.  
   
 

### 00:28:32

   
**Thiago Goncalves:** Eu vou adicionar o Fabrício e Fabrício e Felipe ali também ou um dos dois só  
**Marcos Masuchi:** Eu tinha pensado a mesma coisa, eu acho uma linha,  
**Thiago Goncalves:** para vocês pouparem. Mas só para Ah,  
**Marcos Masuchi:** tem uma linha  
**Thiago Goncalves:** só para contestar. Desculpa, só para contextualizar vocês aqui. Toda sexta-feira a gente faz uma retro de todas as frentes estratégicas de ar que a gente tá tocando dentro da Credit. Então tem um representante de cada frente lá. Aí se vocês quiserem eh vocês dois podem entrar, fica super à vontade e a gente começa a fazer um acompanhamento lá também quando eu começar de fato. Mas aí eu adiciono vocês, aí vocês definem, tá? Se quiser um só por causa de uma questão de tempo também, super  
**Felipe Bergamin:** Perfeito.  
**Thiago Goncalves:** tranquilo.  
**Felipe Bergamin:** Para mim é ótimo porque acho que é bom eu tá contextualizado, né, 100% com a eu tenho one ones recorrentes com o Decker, mas acho que é uma atualização diferente, né? M.  
**Thiago Goncalves:** Esse daqui tem um ponto importante, tá? também até ainda bem que você colocou isso.  
   
 

### 00:29:25

   
**Thiago Goncalves:** Eh, a gente a gente quer influenciar o mínimo possível, tipo, num primeiro momento, a aí a facture do deck, pra gente manter um pouco de isolamento entre elas, para que, tipo, o que a a sierra tiver fazendo não impacte lá, até pra gente conseguir ter comparação, né? Porque se eu for lá falar para eles tudo que a Serra tá fazendo e eles vão lá e mudam tudo, a gente não vai ter o comparativo de do de como a gente tá fazendo com o que a serra tá fazendo.  
**Felipe Bergamin:** Perfeito.  
**Thiago Goncalves:** Então vale ter um ponto de atenção ali quando a gente for fazer essas trocas com o Decker, eh, para não influenciar muito nas decisões deles agora só no começo, né? Depois com certeza a gente quer fazer isso,  
**Felipe Bergamin:** M.  
**Thiago Goncalves:** mas no começo não. E aí eu acho que de próximo passo aqui, talvez eu não sei,  
**Felipe Bergamin:** M.  
**Thiago Goncalves:** Dani se você já ia falar de próximo passo com eles. Boa, então vou deixar você falar de próximo  
**Daniely Luz Santos:** Primeiro só, gente, depois vocês leem e assistam os vídeos do artigo que o que o Ricardo mandou,  
**Thiago Goncalves:** passo.  
**Daniely Luz Santos:** porque é uma funcionalidade da Siera que o que o Ricardo recomendou que a gente testasse.  
   
 

### 00:30:26

   
**Daniely Luz Santos:** Acho que acho que na POC provavelmente eles eh não sei se eles vão liberar pra gente,  
**Thiago Goncalves:** Что?  
**Daniely Luz Santos:** mas é bem legal assim, parece bem à frente do que a gente tá vendo de IA assim, é bem interessante. Eh, outra coisa é os próximos passos. Na terça-feira a gente tem uma reunião com o Ricardo. Eu tinha marcado para para segunda com o pessoal da Sierra, só que eles pediram para ajustar eh o convite. A gente tá tentando achar um horário porque, né, em Personas dificuldades de janela, só que eles só querem fazer na quinta-feira. Eu tô tentando puxar paraa sexta-feira agora. Aí eles ficaram de me responder. Talvez a gente consiga, porque eu queria já fazer um um papo que cofre com vocês, com eles, para apresentar vocês para eles e eles poderem tirar dúvidas e entender um pouquinho e começar já mão na massa. Então, tô tentando fazer entre eh fazer na sexta, mas se não der certo aí, provavelmente vai ser quarta ou quinta-feira da semana que vem a gente vai ter esse papo com eles, mas eles já deram OK pra gente seguir. Eh, só passando um status para você, Thiaguk. Eh, até sexta-feira de libera o contrato, eh, que tá parado, tá travado em Deagle.  
   
 

### 00:31:34

   
**Daniely Luz Santos:** Por enquanto o contrato da Sierra.  
**Thiago Goncalves:** Ô Dani, eu tô pensando aqui, eu não sei o quanto é efetivo fazer amanhã isso, porque talvez seja mais efetivo o Felipe e o Fá fazerem uma imersão, uma horinha, duas horinhas com o Decker e com o Hdeec, por exemplo, para eles entenderem um pouco da arquitetura, o que que eles estão fazendo lá e afins. que vão ser aonde eles vão ter que conectar e tudo mais. E aí talvez o KCO fica um pouco mais efetivo, porque aí tanto o Felipe quanto já podem ir com dúvidas.  
**Daniely Luz Santos:** Perfeito.  
**Thiago Goncalves:** Eh, então, embora a gente tenha o papo na terça-feira com o Ricardo, eu acho que vale vale primeiro Fabrício e o Felipe gastarem um tempo com o time interno aqui para pegar um pouco mais de contexto. Eh,  
**Daniely Luz Santos:** Perfeito,  
**Thiago Goncalves:** e aí o o Ricardo,  
**Daniely Luz Santos:** perfeito.  
**Thiago Goncalves:** o Ricardo ele tá bem a par aqui, né? Tudo que a gente tá conversando e combinando, eu tô atualizando ele também. Eu vou dar uma perguntada para ele se ele quer manter ou se ele prefere manter essa conversa, a gente puxar assíncrono depois do depois do KP com a Sierra, porque aí a gente já vai ter mais coisa para mostrar, porque senão a gente vai mostrar basicamente o que ele já tá sabendo assim.  
   
 

### 00:32:48

   
**Daniely Luz Santos:** a mesma coisa.  
**Thiago Goncalves:** Mas eu converso com ele, se ele se ele  
**Daniely Luz Santos:** Perfeito. Eh,  
**Thiago Goncalves:** prefere.  
**Daniely Luz Santos:** a reunião até vi aqui que ela já puxou e eu já pedi para incluir vocês, tá gente? Já tá, vocês já estão no convite na quinta-feira pra gente fazer esse kickof com eles. Então, a gente deixa na quinta e eh vou tentar agilizar Ti, depois você poder passar o ar da outra pessoa que não é o Decker, que eu não sei quem é. Eh, e aí eu já puxo um papo com eles para talvez me person tentar puxar um papo pra gente falar e  
**Thiago Goncalves:** É o quê?  
**Daniely Luz Santos:** tal.  
**Thiago Goncalves:** Ah, o Redec que eu falei.  
**Daniely Luz Santos:** É, é,  
**Thiago Goncalves:** Ridec.  
**Daniely Luz Santos:** não sei quem é essa pessoa se mandar pedi pro também. Perfeito, gente. É isso. Obrigada aí. Bora para cima.  
**Felipe Bergamin:** Tchau, pessoal. Obrigado, viu? Co?  
**Marcos Masuchi:** Oha,  
**Daniely Luz Santos:** Valeu,  
**Marcos Masuchi:** pessoal.  
**Thiago Goncalves:** Valeu,  
**Marcos Masuchi:** Yeah.  
**Thiago Goncalves:** ciao.  
**Fabricio D'Morison Da Silva Marinho:** Mhm.  
**Alexandre Keller Albalustro:** Tchau.  
   
 

### A transcrição foi encerrada após 00:33:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
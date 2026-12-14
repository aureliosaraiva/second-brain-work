# **ð Observações**  

 jul. 13, 2026

## **Arquitetura evolução componente débitos veiculares**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Arquitetura evolução componente débitos veiculares](https://calendar.google.com/calendar/event?eid=NzFuN2owYXNhdnBybWRhaWlpOWNyNWphdjEgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?usp=drive_web&tab=t.jd8vsyjulhh6) 

  
  

### **Resumo**

Discussão sobre arquitetura para débitos veiculares e definição de estratégias para o novo fluxo de contrato.  
  
**Desafios técnicos e operacionais**  
A arquitetura atual causa descarte de clientes e ineficiência operacional pela ausência de integração com dados de débitos. Limitações técnicas impedem o processamento estruturado no motor de decisão, demandando consultas externas.  
  
**Estratégia de implementação técnica**  
A política de contrato foi fragmentada em módulos especializados para otimizar o fluxo e evitar reprocessamento. A implementação ocorrerá em duas fases distintas para viabilizar a entrega rápida e posterior escalabilidade.  
  
**Experiência da interface oferta**  
O novo componente de resumo garante transparência sobre os débitos e deduções durante a formalização contratual. A funcionalidade de edição foi descartada nesta entrega inicial para priorizar a velocidade do desenvolvimento.

  
  

### **Próximas etapas**

  - \[Eduardo Costa\] Implementar filtros débito: Implementar as regras de seleção de débitos veiculares diretamente no código para a primeira entrega da nova esteira.
  - \[O grupo\] Criar tela resumo: Desenvolver um componente dedicado para o resumo da proposta e a edição de ofertas pelo cliente.
  - \[O grupo\] Configurar backoffice BSP: Adicionar os detalhes de débitos veiculares no painel de backoffice para facilitar o processo de pagamento pelo time de formalização.
  - \[O grupo\] Definir fluxo revisão: Mapear a integração técnica entre a nova tela de revisão de ofertas e o orquestrador de fluxos.
  - \[Eduardo Costa\] Definir estrutura contrato: Identificar campos específicos e a estrutura de dados do contrato na LAP. Disponibilizar essas informações para o time de componentes.
  - \[Renan Santos\] Exibir débitos portal: Implementar a exibição dos débitos no portal de operações da BSP. Utilizar as definições da estrutura do contrato para configurar o layout da interface.

  
  

### **Detalhes**

  - **Problema com débitos veiculares na nova arquitetura**: O fluxo atual em Forest Loowan, sob a nova arquitetura, descarta clientes ou os move para uma esteira antiga quando débitos veiculares são detectados, pois a política de contrato gera uma "zona cinzenta" (gray zone) que não possui tratamento implementado. É necessário informar o cliente sobre a existência desses débitos e sobre a redução no montante do crédito recebido, garantindo que o cliente esteja ciente e concorde com os termos ([00:00:00](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.6691jadvzmfd)).
  - **Impacto operacional na equipe de formalização (BSP)**: A falta de acesso aos dados de débitos gera um processo duplicado e ineficiente, onde a equipe de formalização da BSP precisa consultar sites e APIs manualmente para aplicar regras de pagamento a cada caso, demandando uma solução que forneça esses dados automaticamente ([00:01:18](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.a3ihujg34on9)).
  - **Desafio técnico de integração com o Crivo**: A equipe discutiu as dificuldades de integrar os débitos ao Crivo, dado que o motor de decisão não processa bem listas de dados, operando melhor com o modelo de chave-valor. O Crivo enfrenta problemas ao tentar retornar dados estruturados, como IDs e vencimentos, em vez de atuar apenas como um tomador de decisão ([00:01:18](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.a3ihujg34on9)).
  - **Proposta de solução via acesso externo ao Crivo**: Foi apresentada a ideia de consultar os débitos através de uma API externa, utilizando um desenvolvimento já existente da equipe de Asset. A abordagem inicial propõe manter as regras de seleção de débitos fora do Crivo, salvando apenas os dados filtrados e necessários para pagamento na "Low Application" ([00:03:56](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.4my9hyauqmss)).
  - **Fase 1 e Fase 2 da implementação de débitos**: Na primeira fase, a lógica de seleção de débitos será implementada em código para permitir a entrega rápida. Na segunda fase, planeja-se evoluir para uma política dedicada no Crivo, que acessará os dados coletados via "driver" e retornará apenas a lista de IDs dos débitos a serem pagos ([00:06:30](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.ncfg0irhp4ex)).
  - **Desagregação da política de contrato**: Foi acordado que a política de contrato deve ser fragmentada em políticas menores e especializadas (documentos, biometria, débitos). A política de contrato original passará a atuar como um agregador final, consultando os resultados das políticas específicas, o que evita a necessidade de reexecutar todo o processo ([00:09:01](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.stkzx845p7sv)).
  - **Urgência na liberação de Topup (CCB mãe)**: Existe uma urgência para entregar a funcionalidade de Topup na nova esteira, pois, no momento, qualquer lead com débitos é descartado sem possibilidade de fallback, resultando em perda de oportunidades de negócio ([00:11:22](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.rlhteb1muu2v)).
  - **Integração dos dados de débitos com o portal de operações**: Ficou decidido que a coleta dos dados de débitos deve alimentar a "Low Application" com detalhes suficientes para que a informação seja exibida no portal de operações, facilitando o trabalho da equipe da BSP ([00:12:38](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.7qrrwcenyvoz)) ([00:25:32](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.jxpcnnxb18tt)).
  - **Necessidade de uma tela de resumo da oferta**: Para que o cliente visualize os débitos e as deduções antes da assinatura do contrato, a equipe discutiu a criação de uma tela de resumo. O consenso é criar um novo componente de oferta/resumo, em vez de manter a informação dentro do escopo rígido de contratos ([00:15:30](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.61sw6vn6hsij)).
  - **Funcionalidade de edição na tela de resumo**: Houve um debate sobre permitir que o cliente edite a proposta (valor, parcelas) na tela de resumo. Para a primeira entrega, foi decidido não incluir a funcionalidade de edição para simplificar e acelerar o desenvolvimento, focando apenas na exibição clara das condições da oferta ([00:17:18](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.pwm9onr430hs)).
  - **Histórico e extração da tela de resumo**: A tela de resumo estava historicamente integrada ao contrato para garantir que os dados exibidos fossem exatamente os que seriam formalizados, evitando erros de sincronização. A equipe pretende extrair esse componente para torná-lo flexível e reutilizável, garantindo a consistência das informações através da versão da "Low Application" ([00:20:19](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.qif1lldfdhpx)).
  - **Responsabilidades e escopo de entrega da equipe de reestruturação**: A equipe de reestruturação fará uma mudança no componente de contrato existente como medida de curto prazo para viabilizar a entrega de débitos. Futuramente, planeja-se a criação de um componente separado para o fluxo de "offer review" e revisão de dados ([00:28:15](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.v3hlxez3ct3)) ([00:35:14](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.tzw4ncve7lwn)).
  - **Responsabilidades da equipe de Pricing e Asset**: Ficou definido que a equipe de Renan Santos assumirá a tarefa de criar a tela de visualização no backoffice para a BSP, utilizando os dados processados pelo Asset. Essa tarefa é considerada de interesse comum e será priorizada conforme a necessidade ([00:36:16](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.8njhq9ktk28h)).
  - **Ajuste na política de contrato para tratar Grayzone**: Para evitar que o sistema continue descartando leads automaticamente na "gray zone" da política de contrato, a equipe precisará alterar o comportamento do orquestrador ou da política de contrato, permitindo que o fluxo siga caso a questão do débito seja resolvida ([00:40:28](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.yirqzirjy91k)).
  - **Processo de pagamento e validação manual**: O grupo concluiu que, mesmo após a aprovação da política de contrato, o fluxo atual de pagamento (onde a BSP realiza a validação manual) servirá como garantia de controle, pois a equipe da BSP identificará os débitos no momento da formalização, não havendo necessidade imediata de novas travas automatizadas pré-BSP ([00:43:05](https://docs.google.com/document/d/1qt9kUpMn2Mk_QHuFLV0ogdgwWsa6O1FBF7RlPLs_4p0/edit?ouid=108913238464406425154#heading=h.lvoqvhomabhk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3lLM-39B88k1JEH_zlYFDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 13, 2026

## **Arquitetura evolução componente débitos veiculares - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** Só um jogo aí.

**Eduardo Costa:** Então assim, só trazendo, recapitulando sobre o problema, né? Hoje em Forest Loowan, na nova arquitetura, os débitos veiculares são consultados na política de contrato, quando de fato existe, é retornado um gray zone. E como a gente não implementou nenhum fluxo para tratar isso, a gente tá descartando esse cliente. Não sei se necessariamente descartando, mas movendo o fall para esteira antiga, né?

**Renan Santos:** Isso.

**Eduardo Costa:** A gente não segue na esteira atual.

**Ronaldo Dias:** Isso.

**Eduardo Costa:** Eh, quando a gente fala de top na esteira nova, a ideia era já ter na primeira entrega o tratamento desses débitos. E quando a gente fala de tratamento, isso envolve mudança na experiência, porque a gente precisa informar o cliente que existem débitos e que esses valores vão ser quitados pela Credditas e esse valor vai ser reduzido do montante que ele receberia. Então, não é só uma questão de integração entre sistemas, mas isso tem que chegar para que o cliente tenha ciência disso e concorte.

**Renan Santos:** Kom

**Eduardo Costa:** Eh,

**Renan Santos:** M.

**Eduardo Costa:** beleza. Aí a primeira entrega que a gente iria fazer para para Autoeco de Top na Nova Esteira seria continuar usando débitos nessa mesma política de contrato. Só que a gente precisava que a política de alguma forma retornasse pra gente quais são esses débitos, né?

  
  

### **00:01:18**

  

**Eduardo Costa:** porque a gente precisa exibir isso pro cliente. Eh, existe também uma segundo objetivo de ter acesso aos débitos a serem pagos para que a gente informe isso ao time de BSP, eh, time de formalização lá da BSP, porque hoje eles fazem o pagamento manual e como hoje eles não têm acesso a nenhum dos débitos, é um processo todo duplicado. quando chega lá na BSP, eles têm que fazer uma consulta do zero lá nas APIs, eles abrem o site, consultam os débitos, aí eles têm que aplicar uma regra para saber o que tem que pagar ou não. Então, se a gente já vai, se a gente já soubesse quais são os débitos a serem pagos, a gente pode já informar o cliente o valor e a gente já poderia deixar registrado isso para que o time de BSP, na hora que ele fosse fazer o pagamento, ele também não tivesse esse trabalho a mais. Aí o que tem gerado bastante dificuldade em fechar essa solução é que como o número de débitos ele

**Renan Santos:** F.

**Eduardo Costa:** é muito volátil, um cliente pode ter, sei lá, 10 multas e a gente vai quitar as 10 multas, tudo bem, o crio, ele tem problemas de trabalhar com essa forma de listas, né, seja na hora de enviar dados ou receber. Eh, não tem um tipo de dados lista, é sempre chave valor.

  
  

### **00:02:35**

  

**Eduardo Costa:** E aí a gente passou as últimas semanas quebrando a cabeça do tipo como que o crio retornariam, quais os débitos, os valores, os IDs, vencimento e todas essas coisas. Além disso, a gente tava indo para uma solução aonde o cri a gente, o crio ia retornar um monte de informação de output e a gente usaria isso para alimentar sistemas

**Ronaldo Dias:** Não.

**Eduardo Costa:** e tudo. Yeah. Mais e aí é um pouco estranho porque o crivo deixa de ser só um tomador de decisão de aprovei provado ou não, para ele, sei lá, eh retornar dados estruturados e aí é um é um é um certo problema. Então aí a gente tem tem tido bastante dificuldade para fechar uma solução. Aí a gente tinha algumas ideias sobre, mas antes disso quer falar sobre Aurélio? Yeah.

**Aurelio Saraiva:** Eh, Eu tô, eu tô na dúvida ainda, ô Edu, o que que a gente tá que que tá bloqueado ainda, né? Porque assim, para mim e esse ponto de crio retornar dado, a gente já tinha resolvido já assim, cara, crio não vai retornar dado nenhum, né? Ou seja, a gente vai consultar direitos da P, né? E aí eh onde que a gente tá travado aqui? Eu não tô tô na tô na dúvida aqui, né?

  
  

### **00:03:56**

  

**Eduardo Costa:** Tá, a gente chegou a levar numa reunião na semana passada uma ideia que era justamente isso

**Aurelio Saraiva:** Ainda

**Eduardo Costa:** de vamos aproveitar um desenvolvimento que foi feito por um outro time, onde a gente consegue acessar ZA API por fora do crivolo. Vamos consultar esses dados externamente sem depender do crio. eh gerou algumas discussões eh sobre o fato de eh a regra de seleção dos débitos serem pagos fica fora do crio, né? Porque numa primeira ideia a gente faria tudo fora do crio para depois evoluir. Mas eu acho que esse ainda é o caminho que a gente deveria seguir e que eu iria propor aqui. baseado no primeiro momento a gente não vai conseguir ter as regras de seleção de débito dentro da política, mas um segundo momento sim, porque para isso a gente teria que evoluir algumas questões de drivers para que eles consigam internalizar essa regra. Eu vou compartilhar um desenho aqui, mas você pode falando.

**Aurelio Saraiva:** Uhum.

**Eduardo Costa:** M.

**Aurelio Saraiva:** Não, eh, porque assim, eu lembro desse ponto aí, né, da gente, OK, a redecisão não vai tá na cria, tá? E assim, em último caso, né, se a gente quiser colocar alguma coisa na cria, a criveria retornar o ID da dívida, né, pra gente classificar.

  
  

### **00:05:20**

  

**Aurelio Saraiva:** E só que quem coleta os dados, quem trabalha com todo processo de dados estruturados, é o é acets, né? Ou seja, CRI vai tomar uma decisão, né? E vai retornar os IDs,

**Ronaldo Dias:** aqui.

**Aurelio Saraiva:** né? Que são prioritários para para serem pago.

**Renan Santos:** Что?

**Aurelio Saraiva:** Mas nada além disso, né?

**Eduardo Costa:** Isso aí, assim. Eh, então o que a gente tinha proposto e eu acho que é para onde a gente deve seguir, eh, numa primeira fase seguir isso que Aurélio disse. Então, eh, hoje ACT já tem um desenvolvimento que foi feito para ele conseguir consultar os débitos na ZAPI e ele consulta todos esses débitos e ele salva Yeah. internamente. Então ele consegue salvar as edidas API e vencimento, valor, ele consegue categorizar ali nos tipos, né? Eh, e aí a ideia é que asset tivesse todos os débitos, mas quando a gente fosse salvar na low application, a gente salvaria só o que é filtrado, ou seja, só o que a gente vai aceitar pagar, porque aí faz sentido, o asset tem esses débitos, mas na operação de empréstimo eu vou considerar só esse pedaço dos dos débitos, porque o o restante eu não vou pagar.

  
  

### **00:06:30**

  

**Eduardo Costa:** Como pra gente seguir na ideia que o Aurélio falou que ah, a política ela ela vai acessar esses débitos e só vai ela vai decidir quais débitos vão ser pagos e retornar só uma lista de IDs. Para isso, a gente tem que evoluir algumas questões de drivers e coisas assim. Numa primeira entrega, o que a gente tinha proposto é que essa regra ficasse em código mesmo, que é a gente tem todos os débitos, sei lá, tem 10. E aí eu vou decidir desses 10, cinco vão ser pagos. Isso vai ficar no código provisoriamente, tá? Isso seria a primeira entrega que essa parte em laranja. E aí dessa forma, uma vez que tem o filtro,

**Ronaldo Dias:** a gente achar a

**Eduardo Costa:** a gente só vai inserir na L application o que vai ser de fato deve ser pago.

**Ronaldo Dias:** gente colocar

**Eduardo Costa:** Já na fase dois é bem parecido. A gente continua decidindo o momento de constar os débitos por fora, isso vai ficar salvo em asset. E aí a gente chamaria uma política do crio, que a minha sugestão é que ela fosse dedicada ao contexto de débito veicular. a política ela conseguiria acessar esses débitos que foram coletados a partir do driver e tudo mais. Ela teria a regra lá de escolher quais tem que ser pagos e aí ela poderia retornar de fato só à lista com os IDs que têm que ser considerados e aí a partir desses IDs a gente insere na low application.

  
  

### **00:07:47**

  

**Eduardo Costa:** Eh, e aí eu acho que o que muda muito é que nessa segunda fase a gente teria uma política só para débitos. E eu acho que a gente tem que seguir por esse caminho. Uma coisa que o Lucas comentou que ele espera é que a gente tenha um componente de débitos e que isso seja flexível. E aí, qual que é a minha preocupação do jeito que a gente tá seguindo hoje? O débito tá dentro da política de contrato. Por algum motivo eu decidi consultar débitos na análise de crédito ou até mesmo no livro inform. Eu aceito pagar o preço lá no topo de funil. Hoje não dá. Eu vou ter que tirar uma regra que tá dentro de uma política e reimplementar em outra. Se a gente tiver uma política isolada de débito, a gente consegue chamá-la em qualquer momento. É a mesma abordagem que a gente seguiu para os outros tipos de isenção. Pelo que eu entendi, a gente tem uma política de vistoria, uma política de isenção de renda, isenção de, enfim. Então a gente consegue manusear isso de uma forma bem fácil, assim, devolente. Então, eh, e, e, então era por esse caminho que, que a gente tava considerando seguir mesmo, eh, fazendo a coleta por fora e depois sugerindo que tivesse Yes. Política nova.

  
  

### **00:09:01**

  

**Aurelio Saraiva:** Ô Edu, na na sexta-feira a gente teve uma reunião, não lembro quem que tava agora aqui, acho que nem o Renan, nem o o Ronaldo tava. Ah, o Ronaldo tava tinha recusado aqui, mas eh cara, e a gente tava com com o André lá, né, L de risco,

**Ronaldo Dias:** Pega B

**Aurelio Saraiva:** né, e o Vitin, tá? E a gente acordou nessa reunião aí, tá, que a política de contrato ela vai e deveria ser quebrada, tá? Então isso não deveria ser um bloque para ninguém, tá? Vai ter uma política exclusivamente para documento, uma política exclusivamente para biometria, uma exclusivamente para débito, sabe? Tudo separadas, tá? Eh, não significa que a gente não vai ter a política de contrato com Big Bang. A diferença é que a política de contrato Big Bang, ela vai consultar o resultado das políticas anteriores, né? Ou seja, ela vai ser um grande eh tomador de decisão ali, assim, ó. Eu executei 10 políticas pequenas, eu vou olhar o resultado 10 políticas e a política de contrato ela vai eh tomar uma decisão sobre isso aí e não reexecutar tudo novamente, tá?

  
  

### **00:10:07**

  

**Aurelio Saraiva:** Então assim, nessa reunião, cara, a gente saiu de lá acordado que isso seria quebrado, tá? Então só só para alinhar, tá? Isso não deveria ser um bloque e também, tá? Eu acho que talvez o bloque execução nesse ponto agora.

**Eduardo Costa:** Tá bom. F.

**Ronaldo Dias:** Boa. Eh, Edu, acho que só uma dúvida aqui, eh, na estratégia inicial ali que você mostrou no primeiro desenho, a ideia era entrar naquele fluxo de asset quando a gente tivesse um grayzone, tá, de contratos. Eh, com o motivo de débitos veiculares,

**Eduardo Costa:** É,

**Ronaldo Dias:** certo?

**Eduardo Costa:** e aí esse é um ponto ruim dessa solução provisória, porque a gente ficaria fazendo essa consulta em dois momentos, né?

**Ronaldo Dias:** Tá

**Eduardo Costa:** na política.

**Ronaldo Dias:** bom.

**Eduardo Costa:** Uma, uma vez que ela identifica que tem débito, a gente consultaria por fora para ter acesso a tudo e tomar todo a decisão. Já numa fase dois,

**Ronaldo Dias:** Ó,

**Eduardo Costa:** a gente pode fazer esse fluxo antes da política de contrato. Então,

**Ronaldo Dias:** tem,

**Eduardo Costa:** ah, eu vou checar débito, aí a gente faz isso, né? E aí a política de contrato, ela vai consultar isso e agregar junto com outras decisões.

  
  

### **00:11:22**

  

**Ronaldo Dias:** tá? Não, porque eu tô trazendo essa questão porque assim, bem que ter o trabalho de motores, mas talvez seja até relativamente rápido,

**Eduardo Costa:** M.

**Ronaldo Dias:** eh, a gente talvez seja um desafio de priorização, mas a gente talvez já nascer num formato mais próximo, pelo menos do da isenção que você comentou ali, né, da gente já olhar no crio a isenção separado de contrato e derivar esse processo a partir disso, porque senão você vai, beleza, você pode usar a política no crio como ela é hoje. Eh, mas você vai ter todo um trabalho de analisar que o lead caiu por aquele motivo, né? Então,

**Eduardo Costa:** É,

**Ronaldo Dias:** talvez vale.

**Eduardo Costa:** o receio é que a a nossa ideia é liberar

**Ronaldo Dias:** Pode falar, pode falar.

**Eduardo Costa:** top a partir de CCB mãe na Esteira nova nessa semana. Enquanto a gente não implementar nenhuma dessas soluções, tudo que tiver débito a gente vai descartar, né? E aí existe um problema que a gente não tem fallback nessa esteira, porque a esteira antiga não não a esteira antiga de Topap não vai saber tratar a CCB mãe, então a gente vai perder de fal.

**Ronaldo Dias:** Aham. Tá. A ideia seria tipo encurtar o prazo,

**Eduardo Costa:** Eh,

**Ronaldo Dias:** realmente, talvez na solução um, porque não depende de motores, fica mais alto contido aqui,

  
  

### **00:12:38**

  

**Eduardo Costa:** isso é uma solução que,

**Ronaldo Dias:** né?

**Eduardo Costa:** por mais que gera esforço, não tem dependência, a gente conseguiria fazer tudo por aqui. Enquanto que na fase dois tem também a questão de para ser a solução definitiva, a forma como a política consultaria os dados teria que ser a partir de um driver que ele ainda não existe, a gente teria que criar

**Ronaldo Dias:** Tá. Não, beleza, né?

**Eduardo Costa:** ele.

**Ronaldo Dias:** Acho que aí já justificou a gente ter um ter um caminho mais curto prazo aqui. M.

**Eduardo Costa:** E aí também tem a ideia que a Tati tava conversando com o time de BSP formalização, que uma vez que eu consiga ter os dados de débitos veiculares na Low Application com mais detalhes, eh que a gente pudesse exibir essas informações no portal de operações ali onde a gente já tem os dados da proposta, porque vai ajudar eles quando eles forem fazer o processo de pagamento lá na BSP.

**Ronaldo Dias:** Acho que faz sentido ali, né? Tem a ver com com as condições, eh, dívidas, entra junto ali, né? Afeta o líquido que o que o cliente recebe, né?

**Eduardo Costa:** Eh, e existe também um ponto que se a gente fizer a coleta dos dados eh por fora do crio, isso facilita o processo pra gente seguir posteriormente, não sei quando a gente poderia, de fazer esses pagamentos de forma automática, porque a gente teria acesso a todos os IDs específicos e as integrações ali que a gente já consultou.

  
  

### **00:14:10**

  

**Eduardo Costa:** Eh, e eu acho que o caminho que a gente vai seguir vai ser esse, não logo no começo, mas que a gente consiga automatizar isso também, porque é o que o time lá de Alto Fim vai fazer até o fim do mês, que é conseguir pagar automaticamente. Então, é como se a gente tivesse uma conta com as API com crédito e aí a gente vai usar essa conta na nossa PI que a gente consegue pagar ali um montante de débitos.

**Aurelio Saraiva:** Всё.

**Eduardo Costa:** através de APIs também.

**Ronaldo Dias:** Boa. E pro cliente vai aparecer na no resumo da proposta ali.

**Eduardo Costa:** Então,

**Ronaldo Dias:** Como que ele vai saber que ele tem esses débitos e que o líquido dele vai ser menor? Porque a tela de oferta ele viu lá no começo, né, da jornada. Aqui ele já tá mais pro final. Vocês chegaram a pensar em algo?

**Eduardo Costa:** vai ser nessa tela de zoom Yeah. proposta que é antes do do contrato de fato, vai ser basicamente recapitular ali as conduções, mas no caso de haver débitos, aí vai ser vai ser adicionado ali. Eh,

**Ronaldo Dias:** Так.

**Eduardo Costa:** aí daria inclusive para deixar não dá para criar algumas experiências. Você pode colocar o valor total ou colocar separado por categorias maiores do tipo você tem X de PVA, Y de molta, Z de licenciamento, coisas assim.

  
  

### **00:15:30**

  

**Eduardo Costa:** Eh, não sei se a gente iria querer exibir detalhe por detalhe de débito, mas também seria possível. O que eu não sei que eu preciso confirmar com o pessoal aqui, porque hoje essa tela de resumo até então era uma que fica meio que integrada a parte de contrato, né, PSPC.

**Ronaldo Dias:** Isso.

**Eduardo Costa:** Inclusive, para exibir ela, tinha que ter criado um contrato. Aí a ideia é que a gente aproveitasse para de fato criar uma tela nova, que seria uma tela nova de resumo, que não dependesse de já ter um contrato gerado. Eh, mas eu não sei se isso evoluiu. Eu sei que o pessoal no começo ficou um pouco resistente, queria reaproveitar o que já tinha para diminuir tempo, mas eh enfim, não sei se o Renas sabe mais sobre isso.

**Renan Santos:** É, eu ia até perguntar se estava olhado com contract para modificar a tela lá, porque você tá dentro do scopo de contract hoje. Eu acho que não deveria, tá? para mim ou o que que

**Aurelio Saraiva:** que assim, se for ter esse se for ter esse aí lá,

**Renan Santos:** tem boa.

**Aurelio Saraiva:** cara, isso não vai ter no copo de cont cara, a gente tem que barrar, não vai sair,

**Renan Santos:** Então é,

**Aurelio Saraiva:** sabe?

  
  

### **00:16:34**

  

**Ronaldo Dias:** Eh

**Aurelio Saraiva:** Eh,

**Renan Santos:** tem que não não é aproveitar.

**Aurelio Saraiva:** isso vai ter que ser criado um componente novo e ser componente

**Renan Santos:** Beleza, a gente tem isso em layout, cara. Foi previsto em layout lá, mas nunca foi criada a tela, tá?

**Aurelio Saraiva:** Угуm.

**Renan Santos:** Era uma tela que apareceria antes de ir para contrato, antes de gerar contrato, eh, que seria específico para oferta, tá? Então, não é contract, ele mostra um resumo dos dados que vão para contrato, tem várias coisas lá. A de oferta seria a oferta que a pessoa selecionou. Acho que ali eu concordo, tá? Se um componente novo de oferta. Para mim, o escopo é de pricing, o mesmo escopo de oferta ali, a tela pricing, offer, sei lá o nome do time, vai ficar no mesmo escopo, só a diferença que é um componente a mais que vai aparecer mais no final da lista. E aí a questação que a gente tinha era adção de dados, né? Se a gente vai ter ou não, porque é uma discussão, tá? Se vai permitir que a pessoa edite a oferta ali já, porque era um assunto que tá vendamento. Não sei se já tá no escopo dessa questão dos débitos ou não.

  
  

### **00:17:18**

  

**Renan Santos:** Eh, mas se já tiver também ficaria nessa tela para permitir que o cliente volte paraa tela de oferta para editar.

**Ronaldo Dias:** É, eu acho que para uma V1 eu não colocaria edição, tá?

**Renan Santos:** É,

**Ronaldo Dias:** Eu acho que até pelo time que o que o Edu tá trazendo,

**Renan Santos:** é que eu eu falo porque na lista que a Tati tem lá já tem,

**Ronaldo Dias:** que o time tá perseguindo, né?

**Renan Santos:** cara, edição de dados e uma das edições que eles estavam discutindo era sobre edição da proposta. Eh, e vai casar os times,

**Ronaldo Dias:** Sim,

**Renan Santos:** entendeu? Se a gente for priorizar isso. Então,

**Ronaldo Dias:** acho que não, hein, mano.

**Renan Santos:** talvez fique,

**Ronaldo Dias:** mais paraa

**Aurelio Saraiva:** Mas o que tipo de dados eles estão querendo editar?

**Renan Santos:** não entendi com a oferta

**Ronaldo Dias:** frente.

**Aurelio Saraiva:** Que dados que eles estão querendo editar? Não, não.

**Renan Santos:** só é de proposta,

**Aurelio Saraiva:** Se for não, se for só a oferta, tá OK. OK.

**Renan Santos:** né?

**Aurelio Saraiva:** Isso,

**Eduardo Costa:** É valor,

**Renan Santos:** para poder selecionar de novo o Isso.

**Aurelio Saraiva:** se isso se for a proposta,

  
  

### **00:17:55**

  

**Eduardo Costa:** valor e planos de parcel.

**Aurelio Saraiva:** valor,

**Eduardo Costa:** Yeah.

**Aurelio Saraiva:** parcela, coisa assim, o que o que não pode ter nessa tela aqui,

**Renan Santos:** É bem simples.

**Aurelio Saraiva:** edição de nome, edição, edição de telefone,

**Renan Santos:** Não, isso não

**Aurelio Saraiva:** endereço, coisas assim. Agora, se for só oferta,

**Renan Santos:** vai.

**Aurelio Saraiva:** isso aí tá tá dentro do que a gente tava planejando no começo já até meses atrás, né? Então, ou seja, a tela de resumo, ela tem o botão editar oferta, né, que permite a pessoa fazer upgrade, né, ou reduzir o valor se ela precisar, né, mudar a parcela, essas coisas assim,

**Renan Santos:** Boa.

**Aurelio Saraiva:** né?

**Renan Santos:** Então, eh, mas só tô dizendo,

**Ronaldo Dias:** Ja.

**Renan Santos:** eu concordo que não precisa estar amarrado com o que o Edu tá fazendo, mas é uma coisa que vai casar com que a gente vai puxar talvez aqui, tá? Talvez os times eh se acertem

**Aurelio Saraiva:** Tá, isso é aí só leve em consideração que aí,

**Renan Santos:** aí.

**Aurelio Saraiva:** cara, aí não tem muito assim, se a gente for pro cenário de editar os dados, tá?

  
  

### **00:18:39**

  

**Renan Santos:** Não,

**Aurelio Saraiva:** Editar a proposta ali,

**Renan Santos:** não vai por enquanto não.

**Aurelio Saraiva:** não, editar a proposta, né? Editar proposta, eh,

**Renan Santos:** B

**Aurelio Saraiva:** a gente inevitavelmente vai ter que separar esse componente, tá? Vai ter que extrair de dentro de contract.

**Renan Santos:** Ah, não, mas é eu nem considero o mesmo componente, cara. O resumo de contas é só um resumo, tipo, ó, é isso aqui que vai pro contrato, beleza? Não é, eh, são, talvez seja desnecessário, olhando pro fluxo.

**Ronaldo Dias:** Ele vai ficar redundante, eu acho,

**Renan Santos:** Eh,

**Ronaldo Dias:** com quando a gente tiver um nosso dedicado.

**Renan Santos:** mas é que a gente

**Aurelio Saraiva:** esse porque na verdade é é eh eu vou tirar aquele componente de resumo,

**Renan Santos:** a

**Aurelio Saraiva:** eu vou criar um segundo componente de resumo, né? Vou tirar de de lá e eu vou colocar a a edição da proposta no na tela de resumo.

**Renan Santos:** boa.

**Aurelio Saraiva:** É tudo num componente só. Ou seja,

**Renan Santos:** Acho que é,

**Aurelio Saraiva:** a tela de resumo e a alteração da proposta é um componente só,

  
  

### **00:19:25**

  

**Ronaldo Dias:** Não é

**Renan Santos:** eu acho que é só confirmar se dentro do que vai para contrato é

**Aurelio Saraiva:** né?

**Ronaldo Dias:** táando.

**Renan Santos:** é que tem um problema ali, tá? Aí não sei, o Edu talvez tenha um histórico melhor, tá? A informação que vai pro contrato de fato, às vezes não é o que o cliente viu na tela de oferta. Se ele levar um dia para fazer, mudou o que ele selecionou lá com o que de fato vai pro contrato, porque tem um esquema de OF e tal. Aí não sei se isso afeta a tela. se a gente se a tela que a gente vai mostrar é baseada na oferta que o cliente selecionou ou se a tela que a gente vai mostrar é baseado no que a gente vai de fato levar pro contrato, ela vai ficar mudando, recalculando a cada dia, sabe? Acho que esse é só uma dúvida, uma das dúvidas e a segunda é se tem informações dessa tela de contrato que são necessárias e não tem relação qual oferta que eles colocam lá. Eu não lembro agora de cabeça o que que tem tanto lá.

**Aurelio Saraiva:** Uhum.

**Ronaldo Dias:** É pouca coisa, mas taxa, valor prazo, eh,

**Aurelio Saraiva:** É o o o histórico,

**Ronaldo Dias:** é pouquíssima coisa.

  
  

### **00:20:19**

  

**Aurelio Saraiva:** tá? Por que que essa tela foi criada, tá? Eh, a primeira integração era consignado, tá? E consignado usava um end point lá que era um freestyle, eu digo assim, porque a gente mandava todos os dados, tá? eh os dados abertos, ou seja, os dados eh aberto eh poderiam ser diferente dos dados que realmente assine o contrato. Por quê? Porque eu tenho um monte de processo ali que é manual de replicação de dados de um campo pro outro, tá? Eh, então assim, poderia ter sido construí uma tela separada, né? Mas a tela separada o que que ela ia fazer? Ela ia consultar dados diretos de persa ou direto de um application, direto dos outros componentes. né? Só que não necessariamente, tá? Eh,

**Ronaldo Dias:** Acho que travou para todo mundo ou travou só para mim?

**Renan Santos:** Não, você falou não falou não necessariamente,

**Aurelio Saraiva:** travou muito,

**Ronaldo Dias:** Não necessariamente.

**Renan Santos:** fez uma pausa,

**Ronaldo Dias:** Aí você pausou e é isso aí.

**Renan Santos:** aí você concluiu.

  
  

### **00:21:16**

  

**Aurelio Saraiva:** tá? Então, eh, assim, a pessoa e o time iria criar a tela de resumo, tá? Baseado nos dados de person, dados de pr dados de application, tá? Eh, só que momento que eu consulto os dados de plataforma a partir disso aí, vou mostrar mostrar essa tela, a probabilidade na hora que eu gerei o contrato eh era diferente porque poderia ter erros erros de processo de desenvolvimento de copia nome daqui, copia, envia para contract, copia endereço daqui e copia para contract, sabe? E aí é a informação na tela de resumo ia ser diferente da informação do contrato, tá? por causa de todo versionamento de PS, de versionamento de long, versionamento de um monte de coisa, tá? Então é, vamos levar essa tela de resumo para dentro de cont ela vai ser exibida somente com aquilo que eu mandei para contract, tá? Isso muda hoje. Por quê? Porque contract é criado a partir de uma versão da LAP, ou seja, a gente manda só a LAP e uma versão específica. Ou seja, quando eu vou criar a tela de resumo do cliente, eu consigo usar a LAP e a versão da LAP, ou seja, a informação que eu tô exibindo ali, é a mesma que eu tô mandando de certa forma para contract, tá?

  
  

### **00:22:33**

  

**Aurelio Saraiva:** Ou seja, eh, eu tenho menos erro de depara, sabe? Olha, peguei uma versão errada de uma pessoa, peguei uma versão errada da Lap, né, e tudo mais, né? Então, por isso que foi feito diferente na época e agora a gente vai querer separar esse processo aí, tá? Não sei se ficou claro o contexto assim.

**Renan Santos:** Acho que sim,

**Aurelio Saraiva:** Não é que era para ficar lá dentro mesmo, não tá? Era por causa desse contexto lá de

**Renan Santos:** cara.

**Aurelio Saraiva:** consegnado.

**Ronaldo Dias:** É porque ela ela ela gerava uma foto mais real da coisa,

**Aurelio Saraiva:** poderia estar

**Ronaldo Dias:** né? É.

**Renan Santos:** Mas acho que a questão é mais bater, cara, para mim é design isso aí. É só bater que informação, a gente vai ter em tela que que precisa,

**Aurelio Saraiva:** divergente.

**Renan Santos:** o que que não precisa. eles confirmarem ali, aí sim a gente tira de contrato e cria essa tela nova. Acho que funciona bem, tá?

**Ronaldo Dias:** Boa.

**Renan Santos:** A a proposta até era bem parecida com a antiga lá, o cardzinho com o valor que foi selecionado e tal.

  
  

### **00:23:18**

  

**Renan Santos:** Não tinha não entrava tanto em detalhe de taxas, mas tem um botãozinho pro pro modalzinho de taxas lá. Então funciona igual. E a opção para editar, né, para para retornar pra tela de oferta. Tendo que entra ali. Aí entraria só esses copos de débito, porque esse não tava previsto, acho que nunca foi leado,

**Ronaldo Dias:** Ob,

**Renan Santos:** tá? Se tiver débitos, como que a gente vai zir em tela? Isso aí também passaria por design dependent. Yeah.

**Ronaldo Dias:** mas acho que só pra gente aproveitar o time box aqui. E e também só garantir que o entendimento tá nivelado ali, né? Eh, acho que da solução ali da evolução da da solução que o Edu propôs para mim faz sentido, certo? It's Eu acho que talvez a gente só teria ali uma questão que acho que tá mais em aberto e a gente definiu aqui, mas não definiu como implementar, que eu acho que é a experiência do cliente, principalmente com essa questão do do resumo, né? Eh, não sei se fica com estruturação, reestruturação ou se a gente teria que encontrar um time ali para entrar nisso. Vocês pretendem puxar isso, Edu? Acho que isso não ficaria pronto paraa expectativa que vocês têm dessa semana ou vocês teram que ser muito rápidos.

  
  

### **00:24:34**

  

**Renan Santos:** Esse esse ponto até posso falar, tá? É até engraçado, porque o o Edu tá puxando uma coisa que seria originalmente nossa aqui, tá? que é alteração em asset,

**Ronaldo Dias:** Eh

**Renan Santos:** débito, deveria ser nosso. E a gente tá pensando em puxar uma coisa que seria originalmente de pricing, que é a tela de adição de oferta e tudo mais. Eh, só que não tem esse time de Price ainda, pelo menos acho que não avançamos na discussão lá de ter um time para puxar. Só se se ficar tudo com a gente é muito. Então eu concordo continuar porque ele tem o contexto de asset ali e a gente troca, tá? criar uma tela nova de oferta relacionada aos dados que vai ser em Pricon, a gente poderia puxar aqui. Eh, só que eu não sei se ficaria algo para reestruturação. Acho que eles sairia. Não sei se o Edu tá representando reestruturação aqui ou se eles vão estar tocando outra coisa, como é que funciona. Acho que é mais alinhar, porque eh até queria um resumão aqui do que a gente decidiu, porque a Tati queria que a gente fizesse a questão de colocar no backoffice essa informação para que o time lá consultasse, que acho que o falou um pouco no começo para pessoal não precisar pegar direto, bater de novo lá no no na esqueci o nome do fornecedor, mas bater no fornecedor,

  
  

### **00:25:32**

  

**Eduardo Costa:** Запий.

**Ronaldo Dias:** Zapei.

**Eduardo Costa:** Yeah.

**Renan Santos:** né, né,

**Ronaldo Dias:** É, eu acho que teria que tá ali na primeira na primeira ali do resumo da proposta mesmo,

**Renan Santos:** os dados.

**Ronaldo Dias:** que é o que mostra as condições, né?

**Renan Santos:** Isso.

**Ronaldo Dias:** Agora

**Renan Santos:** Mas resumindo aqui a proposta, a proposta do Edu,

**Ronaldo Dias:** quem isso

**Renan Santos:** tipo, que que a gente faria ali? Os dados ficariam em, certo? A gente teria todos os dados em asset, eh, todos os dados que a Zap retorna ou já estaria filtrado com só o que eu preciso seja pago? Primeira dúvida,

**Eduardo Costa:** em seriam todos e os filtrados seriam na low

**Renan Santos:** L application teria o srado,

**Eduardo Costa:** application.

**Renan Santos:** mas a L application teria informação eh completa do que eu preciso passar para eles lá, que é basicamente a guia do pagamento, valor,

**Aurelio Saraiva:** Gente,

**Renan Santos:** data e

**Aurelio Saraiva:** que vou precisar sair aqui, tá?

**Renan Santos:** descritivo.

**Aurelio Saraiva:** Mas o T bem alinhado aí, tá bom,

**Renan Santos:** Ô,

**Aurelio Saraiva:** gente?

**Renan Santos:** beleza. na láp a gente teria todos esses dados ou porque eu eu tô pensando assim,

  
  

### **00:26:16**

  

**Ronaldo Dias:** Beleza.

**Renan Santos:** vou criar uma tela para exibir lá no backoffice. Eu vou usar só os dados da LAP, vou precisar dos dados de Jet também,

**Eduardo Costa:** teria tudo na low application.

**Renan Santos:** tá? Tudo que a gente precisar ter na application tá bem fácil de fazer,

**Eduardo Costa:** Eu não se eu não sei se a Low application ela vai ter o dado

**Renan Santos:** tá?

**Eduardo Costa:** estruturado, mas eu acho que no pior dos casos tem um campo lá em na L application do débito que é o

**Renan Santos:** Você

**Eduardo Costa:** description que aí dá para colocar lá.

**Renan Santos:** colocaria tudo,

**Eduardo Costa:** É tipo ecimento,

**Renan Santos:** colocaria tudo na descrição,

**Eduardo Costa:** traço, alguma coisa. Aí fica tudo lá.

**Renan Santos:** tá? Não tem problema. Eh, dependendo do jeito que vi, só vai mudar como que a gente formata para aparecer no backoffice. E se a gente vai ter uma tela de fato, você vai colocar aí nas notas lá, que é o como eles usam hoje, tá? Acho que em relação a isso, tranquilo. A BSP vai acessar o backoffice para poder ver quais são. Seria isso, fluxo.

**Eduardo Costa:** Entendi.

**Renan Santos:** BSP teria que acessar o backoffice para poder ver para aquele ali específico quais são as os

  
  

### **00:27:18**

  

**Eduardo Costa:** Sim,

**Renan Santos:** débitos, tá?

**Eduardo Costa:** sim.

**Renan Santos:** Talvez seja, como é específico para BSP nesse caso, talvez vale ter uma tela parto mesmo.

**Eduardo Costa:** Eu

**Renan Santos:** Não precisa ser no notas, né? que o notas é mais amplo para todo mundo

**Eduardo Costa:** acho que é bom ter uma tela à parte,

**Renan Santos:** ali,

**Eduardo Costa:** porque o recurso de débitos poderia ter ali dentro não só os débitos veiculares, mas as informações de Q, né, que vão fazer parte do mesmo subrecurso ali.

**Renan Santos:** tá?

**Eduardo Costa:** Então, quando tiver que interno ou externo,

**Renan Santos:** Beleza,

**Eduardo Costa:** eu exibiria tudo tudo dentro dessa tela,

**Renan Santos:** beleza? Ficaria uma tela parte aí quando quando a gente identificar que tem débito, vocês comentaram sobre a questão do cliente. Esse eu não tava sabendo o que a gente ia fazer, né? do cliente poder escolher. É aquela escolha que a gente faz na esteira atual dele escolher se ele quer pagar ou se acredita, se paga e desconta do valor?

**Eduardo Costa:** É, hoje na esteira atual tem essas duas opções, mas na nova a gente não vai dar a opção de ele pagar. A gente só vai informar do tipo, você tem débitos,

**Renan Santos:** Tá,

**Eduardo Costa:** eu acredito ou pagar e aceite isso e avance ou desista.

  
  

### **00:28:15**

  

**Ronaldo Dias:** Se

**Renan Santos:** tá,

**Eduardo Costa:** Não,

**Renan Santos:** tem aí.

**Eduardo Costa:** não tem outro jeito.

**Renan Santos:** Essa tela seria a tela de resumo que hoje não tem alguém teria que criar

**Eduardo Costa:** É, eu eu confirmei com o Zonato aqui do time de reestruturação.

**Renan Santos:** ali.

**Eduardo Costa:** Eh, hoje e eles estavam indo na linha de alterar o componente de contracts para conseguir fazer entrega. Eles chegaram até alterar ali para que ele consiga ler os débitos, incluindo a questão do IQ interno, que é o que tem top, né,

**Renan Santos:** Mhm.

**Eduardo Costa:** e que seria alterado lá para conseguir exibir os débitos veiculares. Acho que eles foram nessa linha muito pensando em quero fazer a entrega de top, mais do que de fato eh já vou fazer uma evolução para ter o componente separado, que é o que faz sentido.

**Renan Santos:** Mas eu não entendi. Eu achei que vocês iam seguir sem sem débito, né? Só só com lead que tinha o IQ interno,

**Ronaldo Dias:** Não.

**Renan Santos:** beleza. Mas o lead que tinha débito,

**Ronaldo Dias:** V1, V1,

**Renan Santos:** vocês não vocês não iam

**Ronaldo Dias:** V1, V1. Agora tá, tá ligando desse jeito,

**Renan Santos:** fechar.

**Ronaldo Dias:** mas eh a ideia inicial era que já fosse o pacote completo.

  
  

### **00:29:25**

  

**Ronaldo Dias:** Esse foi um corte de escopo por prazo mesmo,

**Eduardo Costa:** É, e a ideia é ativar os débitos veiculares o quanto

**Ronaldo Dias:** sabe?

**Renan Santos:** Tá?

**Eduardo Costa:** antes.

**Renan Santos:** E que daí depende disso tudo que a gente falou aqui, backofice, asset, fazer tela pro cliente lá, certo?

**Eduardo Costa:** É, aí eu acho que talvez a gente possa fazer uma primeira entrega alterando nesse componente

**Renan Santos:** Você

**Eduardo Costa:** visual antigo de resumo, sabe? Porque para disponibilizar o componente novo, tal, acho que vai demorar um tempo a mais, né?

**Renan Santos:** diz lá no de contra ti mesmo.

**Eduardo Costa:** É. Yeah.

**Renan Santos:** Ah. Não vejo problema se o Gui tiver com espaço lá para puxar, porque lá é bem restrito para eles fazerem,

**Ronaldo Dias:** É que eu acho que tá feito já, né? Colocar item de

**Eduardo Costa:** ele,

**Renan Santos:** né?

**Eduardo Costa:** mas se tiver que mudar, eles não vão fazer, vai ser o time de reestruturação que faria

**Renan Santos:** Per,

**Eduardo Costa:** nerers.

**Renan Santos:** tá,

**Ronaldo Dias:** dedo.

**Renan Santos:** não tá feito. Até lá, tá feito, Renando, mas ela não tem ainda essa informação dos débitos lá, né?

**Eduardo Costa:** É, ele disse, eu vou parar para olhar, mas ele disse que já foi feita uma mudança lá para ele eh ter acesso aos

  
  

### **00:30:17**

  

**Renan Santos:** mostrando

**Eduardo Costa:** débitos. É que ele só exibir débitos que não são IQ, tá? É.

**Ronaldo Dias:** É, eu acho, eu não vejo o problema de nascer dessa forma e a gente ter o compromisso de refazer, né, de de mudar, né? Acho que aí é tranquilo. já tá algo que já tá no nosso radar, tem um componente dedicado mesmo.

**Eduardo Costa:** É, e fora que assim, eu tava até na dúvida se como não numa primeira entrega, mas depois a ideia é que a tela de resumo você possa editar. Eh, eu fiquei até na dúvida se isso seria um componente novo do zero ou se é o mesmo componente de proposal. Mas a diferença é que pro Pousel ele poderia ter tipo e status ou experiência, sabe? Uma que é a primeira exibição, a outra que é o resumo,

**Renan Santos:** Para mim é uma extensão.

**Eduardo Costa:** porque é ele vai mexer na proposta.

**Renan Santos:** É uma

**Eduardo Costa:** Se ele for editar,

**Renan Santos:** extensão,

**Eduardo Costa:** ele vai tudo no proposo, ele vai fazer tudo lá. E aí eu não sei se precisaria criar todo um componente novo, sabe? Podia ser dentro do de proposal mesmo,

**Renan Santos:** é que ele tem que ser um componente novo só porque são duas telas em momentos separados.

**Eduardo Costa:** tá?

  
  

### **00:31:35**

  

**Renan Santos:** Quando quando a gente tem, por exemplo, contract, contract tem três telas, ó, mas como é tudo em sequência, é um componente só com as três telas, é dentro do escopo deles. No caso, tem outras telas, não, o TP, tem várias telas, biometria, enfim, como vai ser separado pro orquestrador tem que ser diferente porque eu tenho que exibir uma tela no final que eu não posso exibir o mesmo componente de proposal, até poderia, tá? Mas eu vou ter que voltar o a step de proposal lá paraa frente. Eu vou ter que ter uma step a mais que ela poderia acionar o mesmo componente, tá? e dentro do componente vocês, sei lá, passar uma marcação de que aquela é um eh é revisão,

**Ronaldo Dias:** É uma revisão,

**Eduardo Costa:** Угуm.

**Ronaldo Dias:** sei lá, é um ajuste,

**Renan Santos:** por exemplo,

**Ronaldo Dias:** edição, sei lá.

**Renan Santos:** passar pro front e o front decidir qual tela exibir de acordo com essa revisão. Então isso no sentido do componente ser o mesmo, ter uma tela de revisão, acho que funciona. Aí a diferença é que eu teria uma oferta, tela de oferta, né? E lá no final teria tipo um oferta barra revisão,

**Eduardo Costa:** Sei lá.

  
  

### **00:32:30**

  

**Renan Santos:** review, alguma coisa assim.

**Eduardo Costa:** É,

**Renan Santos:** Então funciona,

**Eduardo Costa:** tá bom.

**Renan Santos:** mas porquestrador é uma step a mais, tem que ter todo o fluxo de ter uma step a mais que ele tem que poder voltar para step interior. Aliás, nesse caso não precisaria voltar para step anterior, né?

**Eduardo Costa:** Não poderia só atualizar as condições e seguir.

**Renan Santos:** Porque você está fazendo uma, é,

**Eduardo Costa:** M.

**Renan Santos:** ele conclui a revisão e você mesmo me diz depois que tiver concluído revisão, eu posso ir para o orquador vai saber se revisão for concluída, eu posso ir para contrato, por exemplo. Seria cenário.

**Ronaldo Dias:** É, acho que só teria que rodar política de contrato Yeah. novo, porque pode passar do valor máximo de 30.000. Acho que esse é o

**Renan Santos:** Então eu tô eu tava nessa dúvida se essa tela precisa rodar depois da política de contrato ou antes,

**Ronaldo Dias:** ponto.

**Renan Santos:** considerando que eu tô falando de proposta, mas acho que é depois porque vai ter a política de de débitos ainda, né,

**Ronaldo Dias:** É,

**Renan Santos:** Rand?

**Ronaldo Dias:** hoje como o débito tá rodando dentro de contratos, ela teria que rodar depois.

**Renan Santos:** Isso. Então teria que fazer, né?

  
  

### **00:33:19**

  

**Renan Santos:** Então o orquestrador teria que seria praticamente um fluxo aí,

**Ronaldo Dias:** É.

**Renan Santos:** né? Uma vez que você faz a revisão de dados. É que esse é um problema até que eu falei mais cedo, Ronaldo, mas na deles que tinha saído já que a gente tem que descobrir como é que o orquestrador vai fazer, porque a gente tem, hoje o orquestrador ele reage só a mudança de status, que é basicamente uma estética que foi concluída. Nesse caso, eu tenho que reagir à alteração de dados, a não ser que a tela me informe especificamente o que ela fez, né? Tipo, o cliente concluiu e qual que foi a decisão, mas o orquestrador não tem isso. O decisor tem step foi concluída, qual que é a próxima step? Nesse caso, se ele for concluído editando dados, a minha próxima step é passar de novo por política de contrato. Se ele concluir sem editar dados, a step é diferente. Teria que ver se se vai ser status novo, se vai ter um campo a mais. Acho que é um é um ponto adicional também,

**Ronaldo Dias:** Sì.

**Renan Santos:** tá?

**Eduardo Costa:** E aí, só um ponto de atenção, quando de fato for criado esse esse offer review, hoje as experiências de oferta de forow e topup são totalmente diferentes visualmente.

  
  

### **00:34:16**

  

**Eduardo Costa:** Então existe a chance de continuar sendo até a tela de

**Ronaldo Dias:** Да.

**Eduardo Costa:** revisão ser coisas diferentes, que eu acho que não deveria, né? a gente deveria tentar juntar mais as coisas, mas o time de design já falou que pelo menos na primeira tela de proposta faz sentido ser diferente, porque são experiências diferentes mesmo.

**Renan Santos:** É,

**Eduardo Costa:** E aí eu acho

**Renan Santos:** a revisão também vai ser diferente Porque a informação é diferente,

**Eduardo Costa:** que é porque

**Renan Santos:** né? Dependendo do que a pessoa selecionar para para

**Eduardo Costa:** vai ter a questão lá do o contato,

**Renan Santos:** topar.

**Ronaldo Dias:** K.

**Eduardo Costa:** o contrato que vai ser quitado e

**Renan Santos:** Isso vai ter que ser uma tela adicional mesmo.

**Eduardo Costa:** assim.

**Renan Santos:** Para mim a tela de first low deveria seguir depois o layout de top, tá? Porque ela vai ser uma versão simplificada de top. Ao meu ver,

**Eduardo Costa:** Uhum.

**Renan Santos:** seria tipo, é que Topap tem um tem que selecionar um pouquinho, enfim, são várias experiências dentro, né? Para mim o show seria uma mais. Aí vocês simplificariam assim, mas enfim, acho que é com despois, cara. Por enquanto vocês vão conviver com tela duplicada, né?

  
  

### **00:35:14**

  

**Renan Santos:** Eu falo vocês, mas acho que você nem é pring, né? É que o time não existe, cara. A gente não bater o martelo, daí é fica bola dividida, né? Quem que

**Eduardo Costa:** É, mas assim, naquela ideia de divisão,

**Renan Santos:** faz?

**Eduardo Costa:** eu acho que o time de reestruturação ele vai seguir inicialmente mais pela ideia de alterar o componente de contrato. E aí sobre criar o novo componente aí,

**Renan Santos:** Só que aí você abriu uma dúvida para mim, cara.

**Eduardo Costa:** hum,

**Renan Santos:** Eh, se vai ser um componente diferente de revisão, para mim reestruturação vai ter que criar esse componente diferente para TopAP, de revisão para TopAP. É.

**Ronaldo Dias:** você

**Renan Santos:** O orquestrador faz a parte de orquestração e tal ali. Eh, e talvez a questão da edição de first low ainda fique com a gente. Seriam telas diferentes, né? Tipo,

**Eduardo Costa:** Sim.

**Renan Santos:** ainda teria um trabalho de de reestruturação para essa parte da tela também.

**Ronaldo Dias:** É porque acho que a revisão de um contrato de top pode ter informações diferentes do que existe para um de for low, né? Low tende a ser mais simples,

**Renan Santos:** Isso.

**Ronaldo Dias:** eu acho,

  
  

### **00:36:16**

  

**Renan Santos:** O first é bem bem simpleszinho,

**Ronaldo Dias:** né?

**Renan Santos:** cara. É bater em pricing só.

**Ronaldo Dias:** Chegou.

**Renan Santos:** E o que tá em price ali a gente usa de dados para mostrar em tela, que é o price salvo na lap. É só isso. Não tem nada adicional.

**Eduardo Costa:** Bom, mas assim, de tudo isso que a gente falou, eh, tem alguma coisa que a ideia era entender o o que que o time de components que mexe com asset teria que fazer no curto prazo, alguma coisa assim, porque acho que quase tudo que a gente falou, o time de estruturação vai precisar precisar fazer aqui para conseguir garantir essa entrega, né?

**Renan Santos:** A gente vai ter mudança no orquestrador. Aliás, desculpa, V1 que você falou que é só mudança em contrato, não tem nada pra gente fazer aqui em relação à experiência do cliente e nem asset, porque você vai estar puxando a gente teria que fazer só a parte da BSP lá, que é o backofe, isso ficaria para nós.

**Eduardo Costa:** Так.

**Renan Santos:** Eh, V2,

**Eduardo Costa:** Yeah.

**Renan Santos:** a gente teria uma tela à parte de edição de dados. Aí a gente faria essa edição de dados de first law e reestruturação faria essa visão de edição de dados para eh top.

  
  

### **00:37:25**

  

**Renan Santos:** Acho que seria seriam essas as diferenças aí, tá? Você tá

**Ronaldo Dias:** Tá mutado.

**Eduardo Costa:** Uma vez que a gente vai seguir em ter uma primeira entrega com Sutanas API por fora do crio e com isso a

**Renan Santos:** mutado?

**Eduardo Costa:** gente tem acesso aos dados detalhados, eh já na primeira entrega a gente conseguiria disponibilizar os débitos no portal de operações pro time da BSP.

**Renan Santos:** Isso. Esse faz parte da primeira entrega.

**Eduardo Costa:** Aí, isso é algo que o seu time conseguiria fazer no curto prazo,

**Renan Santos:** A gente não é nem questão de conseguir, a gente reprioriza aqui, cara. A gente pode fazer e que prioriza porque a Tati já tava com essa ideia e facilita o fato da Tati

**Eduardo Costa:** tá?

**Renan Santos:** CPM nos dois times agora para ela eh oferecer,

**Eduardo Costa:** Sim.

**Ronaldo Dias:** É,

**Renan Santos:** mas a gente consegue puxar aqui sim, tá? Só que a gente tem uma

**Ronaldo Dias:** eu acho que é do nosso interesse também, Renan, porque isso aí eu acho,

**Renan Santos:** dependência.

**Ronaldo Dias:** eu não tenho número para falar com certeza, mas eu chutaria que esse também deve ser um número importante aí de Greyzone, da política de contrato.

**Renan Santos:** É assim,

**Ronaldo Dias:** Tem um ajuste no orquestrador também, né?

  
  

### **00:38:22**

  

**Renan Santos:** cara.

**Ronaldo Dias:** A gente hoje tem o GR zone do contrato tá descartando pro Fallback, né?

**Renan Santos:** É, não,

**Ronaldo Dias:** A gente teria que deixar de ter comportamento.

**Renan Santos:** não deixa de ser um, não deixa de ser um perfil que a gente já tinha mapeado, que a gente teria que fazer de qualquer forma, cara. Então, é interesse pra gente, né? Eh, a gente faria essa parte do, só que a gente tem dependência da do Preciso saber certinho como que vai ficar. exemplo só, tá? Qual o campo da lap vai ficar a informação e como ela vai ficar ali para bater com um designer só rapidão para ver como é que essa tela ficaria, porque eu tava imaginando inicialmente uma tabela. Se eu for pegar os dados de ácid, eu consigo fazer uma tabela, um campo para cada informação. Se for pegar da, eu já não consigo fazer a tabela, porque a LAP vai vir uma descrição,

**Eduardo Costa:** Угуm.

**Renan Santos:** eh, num campo único, então vai ficar muda informação. Talvez eu faça só uma listagem. Então, para bater o que que vai ser esse layout, a gente precisa ter certinho a informação como vai ficar. Nada me impede de pegar de asset também, cara. Se você tiver uma lista, por exemplo, ali, tô imaginando você fazer uma lista na LAP, para cada para cada débito, você vai ter um campo de inscrição, né?

  
  

### **00:39:22**

  

**Renan Santos:** Mas eu imagino que vai ter um identificador desse débito, seria um identificador lá de, por exemplo, se eu tiver uma forma de olhar na lap quais são a lista e com o identificador e eu buscar em asset para pegar o dado completo, eu consigo fazer uma tabela mais completa, deixar tudo separadinho. Então acho que é mais ter essa,

**Eduardo Costa:** Угуm.

**Renan Santos:** por isso que eu tenho que entender certinho como que vai ficar a estrutura do contratinho ali para ver como que a gente propõe isso em na tela.

**Eduardo Costa:** Tá bom.

**Renan Santos:** Aí uma vez você tiver essa informação, acho que te traz para cá. Por enquanto nem falei desse assunto pro time ainda, cara. da gente, acho que aó citei assim, mas não é uma tarefa ainda pra gente fazer para essa semana, pelo menos. Mas assim que você finalizar, a gente cria tarefa. Acho que não é nada absurdo, é uma tarefa só, não vai ser um médico novo com várias coisas. Eh, e a gente alinha aqui como

**Eduardo Costa:** Eh,

**Renan Santos:** priorizata.

**Eduardo Costa:** e do jeito que a gente vai fazer essa primeira entrega, que vai ser tudo por fora do crio, na teoria é muito fácil ativar isso para foran também.

**Renan Santos:** Eu

**Eduardo Costa:** Não sei se faria sentido ativar essa solução temporária que tem consulta duplicada, tem alguns pontos ou a gente esperaria chegar na fase dois para ativar para for low.

  
  

### **00:40:28**

  

**Eduardo Costa:** Acho que serve para pensar.

**Renan Santos:** acho que já daria para dar,

**Ronaldo Dias:** É,

**Renan Santos:** cara. Não vejo o problema,

**Ronaldo Dias:** é só que pensando só um ponto de será que a gente não vai ter que devolver pra política de

**Renan Santos:** tá?

**Ronaldo Dias:** contrato que os débitos estão certos

**Renan Santos:** Certo? Em que

**Ronaldo Dias:** Tá resolvida essa questão dos débitos,

**Renan Santos:** sentido?

**Ronaldo Dias:** porque a primeira passada em contrato, ela vai dar Grayzone, por isso.

**Renan Santos:** Você acha que vai ter que ter umação manual ali ou

**Ronaldo Dias:** Será que não teria que ter alguma coisa do tipo,

**Renan Santos:** não?

**Ronaldo Dias:** ó, eu resolvi o débito e agora tá certo? Eu mando tipo um, nem que seja uma variável de input pra gente não ter que ir por driver para dizer que agora tá OK.

**Renan Santos:** Mas o que que o que que é resolver o débito? Isso que eu tô na dúvida, tipo que eu busquei os débitos e tem uma lista filtrada de

**Ronaldo Dias:** Eh, declarei pro cliente,

**Renan Santos:** débito,

**Ronaldo Dias:** tá filtrado, tá resolvido. Não sei se isso deveria dar grezone na política também.

**Renan Santos:** mas a gente a gente vai ter declarado pro cliente ainda na política de contrato.

**Ronaldo Dias:** É, não, eu tô pensando porque pode ter mais motivo.

  
  

### **00:41:22**

  

**Renan Santos:** É só depois.

**Ronaldo Dias:** Eu acho que a gente depois de acertar isso vai rodar, vai dar grison na política de contrato. A gente vai ter a jornada ali certinho. Eu acho que a gente deveria passar de novo pela política de contrato, porque pode ter bado alguma coisa ali no meio do caminho que

**Renan Santos:** É, o que eu sei é que a política de contrato hoje ela identifica que tem débitos, ela vai dar grison,

**Ronaldo Dias:** isso.

**Renan Santos:** ela não deixa passar. A gente vai tá mudando, se a gente quiser seguir de forma automática, a gente vai tá mudando o conceito até do perfil ouro. Perfil ouro, eu li sem débitos, né? Pelo que eu entendi lá. Então tem que mudar a política de contrato. Só que acho que ela não eh ela passaria a provar.

**Ronaldo Dias:** Será que ela passa a provar nesse caso?

**Renan Santos:** Para mim, mesmo que tenha débitos, ela aprova, ela passa.

**Ronaldo Dias:** E aí a gente cria o step de débito depois para travar o fluxo,

**Renan Santos:** Eh, é que não tem, né? Já é,

**Ronaldo Dias:** porque senão ele vai liberar o contrato, né?

**Renan Santos:** mas a longo prazo é o que a gente quer, né?

**Ronaldo Dias:** É, sim, sim.

  
  

### **00:42:16**

  

**Renan Santos:** Que vai de forma automática. Hoje tá desligado lá já. A gente não tá passando o contrato,

**Ronaldo Dias:** Concordo.

**Renan Santos:** mas bom, acho que é uma discussão, hein,

**Eduardo Costa:** Mas vocês acham que seria um problema eu seguir mesmo recebendo

**Renan Santos:** cara?

**Eduardo Costa:** GRON?

**Renan Santos:** É que se reser great zone a gente descarta hoje, né? A gente não deixa passar.

**Ronaldo Dias:** teria que não descartar é um caminho,

**Eduardo Costa:** Não é não, isso a gente a gente vai mudar lá no orquestrador,

**Renan Santos:** É isso.

**Ronaldo Dias:** mas acho

**Eduardo Costa:** pelo menos para reestruturação. Vai vai ter que mudar

**Renan Santos:** É, mas mas não orquestrador,

**Eduardo Costa:** isso,

**Renan Santos:** a política de contrato é a política que barra hoje a gente teria que mudar na política. Vocês vão fazer isso para para

**Eduardo Costa:** não.

**Renan Santos:** topar.

**Eduardo Costa:** Se a eh se a política retornar Grayzone, eu poderia entender o por Grayzone e se foi por débitos, eu sigo.

**Renan Santos:** É que não tem esse detalhamento hoje,

**Eduardo Costa:** No.

**Renan Santos:** cara. Hoje o que acontece é dentro da política eles podem ter um gray zone, mas que esse gray zone não influencia na cisão final. E aí a gente segue.

  
  

### **00:43:05**

  

**Renan Santos:** Eh, a gente ainda não tem um, inclusive é um um problema que a gente tem para resolver na sequência, tá? De gerar uma tarefa. Ao invés de descartar no GRON, eu gero uma tarefa para seguir. Ou como você falou, não gera uma tarefa, mas sabendo que é de débito, eu sigo. Mas na minha concepção, deixa de seguro. Se eu se eu resolvi os débitos, eu vou eu já vou eh deduzir isso ali do valor final, eu só tiro da política que isso aí não é resol deveria passar automático, né?

**Ronaldo Dias:** É,

**Renan Santos:** Ela deixa de validar.

**Ronaldo Dias:** eu acho que ele passa a provar quando é GR zone. Quando é GR não,

**Renan Santos:** Passa a provar.

**Ronaldo Dias:** quando é quando tem débito. Eu acho que essa seria a mudança. Só que a gente tem que ter um step que garanta que a gente tá resolvendo realmente o a questão do de eu não sei se preciso do step, né?

**Renan Santos:** Tem tem uma step debits payment quem depois da assinatura de contrato,

**Ronaldo Dias:** Só que é depois,

**Renan Santos:** não sei se isso que você tá falando,

**Ronaldo Dias:** né? Não,

**Renan Santos:** é porque

**Ronaldo Dias:** mas acho que nem precisa não. Pensando bem, não precisa realmente,

  
  

### **00:43:50**

  

**Renan Santos:** VCP

**Ronaldo Dias:** mas tem que tem essa mudança no contrato. Eu acho que ele passa a provar esse

**Renan Santos:** é que o débit payment, o que que eu entendi que acontece lá,

**Ronaldo Dias:** perfil.

**Renan Santos:** né? Como o pagamento hoje é manual da BSP, eh, a gente vai lá, a gente chega nessa etapa hoje, eles identificam que não tem débito nenhum porque nenhum contrato da nova tem débito e eles só passam para onbarda, né, conclui. Quando passar a ter um um lead que tem débito, eles têm que parar nessa etapa de débit payment lá em BSP, que daí é o que o processo que o Edu falou.

**Ronaldo Dias:** Isso é,

**Renan Santos:** Então, já tem uma validação manual do lado de BSP para mim resolvo, tá?

**Ronaldo Dias:** eu acho que pré pré-BSP eu acho que não teria só só mudança do conceito na política mesmo. Então acho que realmente não tem nada,

**Renan Santos:** É pré isso.

**Ronaldo Dias:** não parece ter nada. Eu que tava querendo complicar demais as coisas

**Renan Santos:** Pré BSP vai ter o resumo lá na tela de contrato,

**Ronaldo Dias:** aqui.

**Renan Santos:** que é o que o cliente vê antes, né? Então o cliente olha lá que vai ter esse essa informação de débitos que a gente vai pagar e ele decide seguir assinar o contrato. Então tem uma trava mais do lado do cliente até do que nós.

**Ronaldo Dias:** Boa, gente. Eu preciso fugir para almoçar que eu tô com visita. Um amigo meu veio almoçar comigo. Preciso,

**Eduardo Costa:** lá.

**Ronaldo Dias:** preciso partir. Falo, senhores.

**Eduardo Costa:** Tá bom. Valeu, T mais

**Renan Santos:** Valeu, M.

  
  

### **A transcrição foi encerrada após 00:45:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 ago. 25, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MjVUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?usp=drive_web&tab=t.22z7bbdm6joy) 

  
  

### **Resumo**

A reunião abordou melhorias operacionais, ajustes técnicos na revisão de propostas e a integração de dados financeiros.  
  
**Otimização da reunião diária**  
O time revisou a dinâmica da reunião diária para aumentar a objetividade e estabeleceu limites visuais para o Trabalho em Progresso.  
  
**Estratégia de dados financeiros**  
A equipe decidiu que a tela de revisão consultará diretamente o endpoint de propostas para evitar a duplicação de dados na Aplicação de Empréstimo.  
  
**Alinhamento de infraestrutura técnica**  
Discussões sobre infraestrutura e migração de banco de dados confirmaram que a execução dessas tarefas complexas requer o envolvimento de múltiplos times.

  
  

### **Decisões**

## **Alinhada**

  - **Limites visuais de tarefas definidos** Os limites visuais para a quantidade de tarefas nas colunas 'Code Review' e 'On Hold' foram definidos para evitar o acúmulo de trabalho paralelo e gargalos no fluxo.
  - **Pausa na implementação do IK externo** A implementação do IK externo está pausada estrategicamente até que a tela de revisão seja liberada, evitando a complexidade de conciliar os dois processos no rollout.
  - **Estratégia de busca de dados definida** A estratégia de arquitetura foi definida para que a tela de revisão de contrato busque dados diretamente do 'Proposal', seguindo o padrão já utilizado na tela de oferta.
  - **Armazenamento de valores brutos mantido** O armazenamento de valores brutos (como IOF e Detran) na LAP foi mantido, pois a informação é considerada relevante para o backoffice e o armazenamento é tecnicamente viável.
  - **Envolvimento do time de DevOps definido** A migração do banco de dados será conduzida com o apoio e envolvimento direto do time de DevOps, visando tratar o problema de forma estruturada em vez de buscar soluções isoladas.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=XAgHo-140XcVU10jpmBtDxIWOBABMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=XAgHo-140XcVU10jpmBtDxIWOBABMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Atualizar planilha débitos: Registrar o mapeamento dos débitos técnicos na planilha do Marcelinho conforme discutido.
  - \[Mateus Alcova\] Validar PR Raul: Verificar se o PR do Raul foi aprovado e associado à tarefa correta. Concluir a tarefa marcando-a como finalizada caso a validação esteja correta.
  - \[Renato Filippelli\] Revisar contexto: Reavaliar as dúvidas pendentes mencionadas nas threads para garantir que todos os pontos foram esclarecidos.
  - \[Mateus Alcova\] Documentar débitos técnicos: Incluir o resumo sobre a retenção de dados de pricing de 5 meses no Confluence da equipe.
  - \[Marcelo Rodrigues (Marcelinho)\] Notificar Aurelio: Marcar Aurelio na thread referente à documentoscopia para acompanhamento.
  - \[Gustavo Bertolino\] Implementar drawers: Desenvolver os componentes dos dois drawers de informações para a fase 1 da revisão.
  - \[Mateus Alcova\] Ajustar PR: Modificar a tarefa em code review para adequar ao novo cenário discutido.
  - \[Vinicius Rodrigues\] Reabrir PR: Reabrir a solicitação de pull e realizar o ajuste para apontar para o novo campo de cálculo.
  - \[Mateus Alcova\] Atualizar gateway: Alterar a consulta para buscar os débitos diretamente no endpoint em vez do GraphQl e renderizar os dados na tela.
  - \[Gustavo Bertolino\] Integrar widgets: Iniciar o controle na Hub para rotear corretamente os widgets de contratos e ajustar a conclusão do proposal review.
  - \[Renato Filippelli\] Alinhar migração: Realizar o alinhamento transversal com o time de DevOps para a migração da família do banco de dados.
  - \[Mariana Munari\] Enviar ticket: Enviar o ticket relacionado aos erros de timeout no canal de comunicação da equipe no Slack.

  
  

### **Detalhes**

  - **Problemas de agrupamento de documentos na Air Factory**: Marcelo Rodrigues relata dificuldades no fluxo da Air Factory, pois a mudança na intenção causou a perda do agrupamento de documentos. Como resultado, o time não consegue identificar quais documentos estão vinculados à última intenção, tornando necessário inferir os IDs dos documentos durante a validação.
  - **Estrutura e duração da Daily Standup**: Renan Santos e o time discutem a necessidade de otimizar a Daily Standup, visando encerrá-la em um tempo mais curto. Foi decidido adicionar Raul à dinâmica da reunião e implementar o uso de uma ferramenta de contagem de tempo para garantir a objetividade ([00:00:47](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.wc0wwg5hj8eq)).
  - **Status da tela de revisão de proposta**: Mateus Alcova informa que o endpoint para a tela de revisão de proposta está em \*code review\*. Há uma discussão pendente sobre a filtragem de status de débitos (\*pending\* vs. \*approved\*) ([00:02:15](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.vx0s6jsan4cf)).
  - **Gestão de logs e observabilidade**: Renato Filippelli comunica que o time de Foundation criou um índice para logs, evitando estouros de capacidade. Renato Filippelli se compromete a atualizar a planilha de débitos técnicos de Marcelo Rodrigues, embora destaque a necessidade de evolução em analytics e observabilidade com o time de data product ([00:03:18](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.l0t19qjlwj9h)).
  - **Adição de campos à revisão de proposta**: Vinicius Rodrigues discute a inclusão de novos campos, como IOF e custos adicionais, na tela de revisão. O grupo debate se devem armazenar percentuais ou derivar esses valores por cálculo para evitar inflar os dados da aplicação ([00:03:18](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.l0t19qjlwj9h)).
  - **Ajustes nos testes de pressão (Pressure Test)**: Marcelo Rodrigues informa que reduziu a sensibilidade dos testes de pressão e solicita a ajuda de Mariana Munari para validar as alterações, ressaltando o foco na estrutura do teste ([00:05:35](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.uea4xz3mbuzl)).
  - **Atualizações de interface e logs**: Gustavo Bertolino está mapeando a hub bar para a revisão de proposta, enquanto Mariana Munari investiga alertas e logs na tela de OTP para atuar durante a manhã ([00:06:37](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.o5llvqpvgv48)).
  - **Tarefa de design de Raul**: A equipe discute uma tarefa envolvendo a inclusão de títulos e subtítulos nas etapas do cliente na hub. Mateus Alcova se compromete a verificar se o \*pull request\* já foi aprovado e concluído ([00:08:06](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.m5mf17weffjf)).
  - **Gestão de carga de trabalho (WIP limits)**: Renan Santos implementou marcações visuais de limites de \*Work In Progress\* (WIP) no quadro para evitar o acúmulo excessivo de tarefas em \*code review\* ou \*on hold\*, incentivando o time a priorizar a conclusão de itens pendentes ([00:09:53](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.u4f35slskboq)).
  - **Status da API externa**: Renan Santos e Vinicius Rodrigues esclarecem que o desenvolvimento da API externa está pausado, pois a prioridade atual é a finalização do orquestrador para a tela de revisão, visando facilitar o \*rollout\* ([00:10:51](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.bfuleyibhcb1)).
  - **Pendências sobre distrato**: Tatiana Nogueira esclarece que a questão do distrato não é um bloqueador para as iniciativas atuais e será tratada posteriormente com Renan Santos e Erika Miwa Takahama ([00:11:39](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.hpqgfpvw87he)).
  - **Arquitetura de dados - Pricing versus LAP**: Gustavo Bertolino expressa preocupação com a estratégia de replicar dados na Loan Application (LAP). Renan Santos contextualiza que o Pricing retém dados por apenas 5 meses, o que pode impactar o backoffice. Aurelio Saraiva contribui explicando que o Pricing é a fonte de dados padrão para produtos como Auto, Home e Consignado ([00:12:31](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.a1zuwc86hymr)) ([00:15:55](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.gzrd5ullk8q)).
  - **Decisão sobre fonte de dados para revisão**: O time decide que a tela de revisão deve consultar diretamente o endpoint de propostas, seguindo o padrão da tela de oferta, para evitar a duplicação desnecessária de dados na LAP. Ficou definido que a LAP armazenará apenas valores brutos essenciais, e não percentuais derivados ([00:17:55](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.qa3sxsc745az)) ([00:22:32](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.gpqug14q7w5u)).
  - **Registro de débitos técnicos**: O grupo decide registrar a questão da retenção de dados de 5 meses no Pricing na planilha de débitos técnicos de Marcelo Rodrigues para acompanhamento futuro ([00:26:40](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.81ksuqrg94vk)).
  - **Alinhamento sobre IA e Air Factory**: Renan Santos sugere que as dúvidas sobre a resolução de IA na docoscopia sejam tratadas separadamente ou no canal de comunicação correspondente, sem ocupar tempo da reunião diária ([00:27:29](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.7pj613ugmrg0)).
  - **Revisão de tarefas pendentes**: Renan Santos e Gustavo Bertolino organizam as tarefas do épico, priorizando a fase 1 da revisão de proposta e movendo a fase 2 para um novo épico para maior clareza ([00:28:22](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.lubafz1rgcuv)).
  - **Integração com novo endpoint**: Mateus Alcova planeja ajustar seu trabalho em \*code review\* para consumir o novo endpoint de simulação em vez de buscar dados via GraphQL, simplificando a arquitetura ([00:31:53](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.op8wwroqdyn8)).
  - **Exibição de cálculos financeiros**: A equipe confirma que o novo endpoint disponibiliza os cálculos de juros e encargos, eliminando a necessidade de o frontend realizar esses cálculos manualmente ([00:34:15](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.bei7s58n8mhf)) ([00:36:45](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.bmmsrlmeiyaa)).
  - **Roteamento da Hub Bar**: Gustavo Bertolino e Mateus Alcova discutem a lógica da Hub, que precisa ser inteligente o suficiente para redirecionar o usuário corretamente entre os fluxos de revisão e contrato, integrando-se aos componentes desenvolvidos por outros times ([00:38:57](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.dxe5bp5r10ec)).
  - **Planejamento de testes**: Renan Santos define a meta de ter o ambiente de \*staging\* pronto para testes até amanhã, focando na integração das novas funcionalidades ([00:41:34](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.wtl47ufr4mtv)).
  - **Atuação de Mariana Munari e problemas de timeout**: Mariana Munari relata ter aberto um ticket para problemas de \*timeout\* na análise de garantia. Renan Santos orienta que, além do ticket, é recomendável reforçar a comunicação no canal de \*Slack\* para priorização ([00:43:32](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.wfecqbbg0r6v)).
  - **Migração de banco de dados e DevOps**: Marcelo Rodrigues traz uma necessidade de migração de banco de dados (Terraform). O time conclui, com a concordância de Renato Filippelli e Gustavo Bertolino, que esta é uma tarefa não trivial, de natureza \*cross-team\*, e que deve envolver o time de DevOps para garantir a execução correta, não sendo uma atividade ideal para o modelo de \*sniper\* isolado ([00:46:48](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.j225w9th4ug6)) ([00:50:25](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.a615z316dmcm)).
  - **Encerramento e feedback da Daily**: Renan Santos finaliza a reunião, validando que a extensão do tempo da Daily foi útil para resolver bloqueios, mas recomenda retornar ao formato breve. Sugere para o futuro a possibilidade de realizar \*asynchronous dailies\* caso o time sinta necessidade, mantendo o foco na produtividade ([00:52:58](https://docs.google.com/document/d/1VPIB622w7kTX5xD71JicPyXo1i3GUesa5I-MKHm0nbs/edit?ouid=108913238464406425154#heading=h.4ktgrjwqfh33)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XAgHo-140XcVU10jpmBtDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 25, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** Bom dia,

**Marcelo Rodrigues (Marcelinho):** que eu tava um dia,

**Renan Santos:** Bom

**Marcelo Rodrigues (Marcelinho):** é que eu tava vendo lá pro time de Air Factory lá.

**Vinicius Rodrigues:** Hum.

**Renan Santos:** dia.

**Vinicius Rodrigues:** Ah, é, vai mudar bastante, né?

**Marcelo Rodrigues (Marcelinho):** Pelo é até que nem tanto,

**Vinicius Rodrigues:** Não tem nem intenção.

**Marcelo Rodrigues (Marcelinho):** né? É só pular intenção. Me chama atenção.

**Renan Santos:** Falando nisso, eu concluí a lá que eu lembro que eu comecei a escrever e não sei se eu confirmei lá que eles podiam fazer o esquema.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Sen preciso da dooscopia. Acho que o Henrique mandou

**Marcelo Rodrigues (Marcelinho):** Não pode fazer, mas só que assim, a treta que tá rolando agora é que como é que eu sei quais são os documentos,

**Renan Santos:** lá.

**Marcelo Rodrigues (Marcelinho):** entendeu? Eh, a quando a gente faz a intenção, ela agrupa esses documentos lá dentro. Então, eu só pego a última intenção rolada. Agora não tenho mais esse agrupador.

**Renan Santos:** A a teria que fazer por conta própria.

  
  

### **00:00:47**

  

**Renan Santos:** Não adianta ter uma step adicional que vai puxar, né? Eu não tenho como saber o

**Marcelo Rodrigues (Marcelinho):** Não, não, não tem nem problema para, o problema é pra gente, é o trap de los step a coleta,

**Renan Santos:** documento.

**Marcelo Rodrigues (Marcelinho):** no step seguinte você faz a validação. Aí nessa de fazer a validação, eu vou ter que inferir, vou ter que identificar quais são os IDs em documents que foram referentes a esse último pelad aqui para mandar para documentos.

**Aurelio Saraiva:** Que que tá rolando, ô Natalinha?

**Marcelo Rodrigues (Marcelinho):** É aquela factory.

**Renan Santos:** Vamos,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** vamos, vamos deixar proposta só paraa gente manter o que a gente falou na na ontem.

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Renan Santos:** A gente fez uma retroorâle,

**Aurelio Saraiva:** Beleza.

**Renan Santos:** daí a gente falou que a daily tá demorando muito antes da hora que a gente tá trazendo os pontos antes da

**Marcelo Rodrigues (Marcelinho):** Perd.

**Renan Santos:** hora.

**Aurelio Saraiva:** É isso. É verdade, né? Geralmente é ele aqui que sempre bastante informação depois pós dele.

**Renan Santos:** A isso. Mas o o pó vai continuar ainda.

  
  

### **00:01:34**

  

**Renan Santos:** A gente só quer terminar daily antes do daily, que é o é o problema de ontem.

**Vinicius Rodrigues:** Boa. Daí, Renan, onde que fica lá aquela opção de standup

**Renan Santos:** Ah,

**Aurelio Saraiva:** Sor

**Renan Santos:** boa. Os três pontinhos na direita ali,

**Vinicius Rodrigues:** aqui?

**Renan Santos:** na segunda linha lá lá na direita no na tela.

**Vinicius Rodrigues:** Ah, na direita. OK.

**Renan Santos:** Isso. Eh,

**Vinicius Rodrigues:** Ah, começar a reunião

**Renan Santos:** rápido já tá.

**Vinicius Rodrigues:** rápida,

**Renan Santos:** Bota um minuto.

**Vinicius Rodrigues:** pô. Aí tem que selecionar alguém aqui, não, né?

**Renan Santos:** Isso.

**Vinicius Rodrigues:** Tem que eliminar algumas pessoas,

**Renan Santos:** Você você Ah,

**Vinicius Rodrigues:** talvez,

**Renan Santos:** dá para eliminar já elimina,

**Vinicius Rodrigues:** né?

**Renan Santos:** então,

**Vinicius Rodrigues:** T. Certo. Aí da play.

**Renan Santos:** cara. Não, não ignora o Raul lá, tá? Porque eu acho que a a tesque pegou é uma tesque de desmovimento que a gente tem que refinar e tal. Vale passar por ela. Apesar dele não tá aqui,

**Vinicius Rodrigues:** Então vamos adicionar o Raul aí.

  
  

### **00:02:15**

  

**Renan Santos:** a gente dá uma olhada.

**Vinicius Rodrigues:** É um minuto para cada.

**Renan Santos:** É um minuto para cada até 1 minuto no máximo.

**Vinicius Rodrigues:** Como é que ficou?

**Renan Santos:** Ele vai dar um tempo quando a gente chegar.

**Vinicius Rodrigues:** Tá. Então,

**Renan Santos:** Vamos testar se o meu pode tirar

**Vinicius Rodrigues:** bom, pela primeira vez tem que ajeitar, né? Bora.

**Mateus Alcova:** Olha,

**Renan Santos:** aí.

**Mateus Alcova:** eu primeiro top. Eh, bom, galera, o tá em coach review, então, o end point da tela de revisão de proposta. Eh, falta incluir, eu tô incluindo agora aqui os débitos. E aí, Renato, eu fiquei com uma dúvida na parte dos débitos ali, que tem um status pending. Aí eu não sei se vai virar approved e se eu precisaria filtrar pelos approveds, tá? Isso para você. Eh, e aí eu tô puxando a tarefa de integrar o end point em tela. Eh, e aí já de acordo com aquela PR que tá em CVW, eu criei uma branch nova e já tô atuando ali para mostrar em tela. E tem toda a discussão que rolou sobre o end point, tal, eh, na parte de conditions da LAP lá e tudo mais.

  
  

### **00:03:18**

  

**Mateus Alcova:** Aí eu Mas deixa pro Vinicius aí. E é isso aí, galera. M.

**Vinicius Rodrigues:** Boa, Renato.

**Renato Filippelli:** Ã, o pessoal de Foundation criou um índice, um índice lá de logos, então a gente não vai ter mais estouro por enquanto de logos de introdução. Eu vou atualizar a planilha do Marcelinho de débitos técnicos para deixar isso mapeado. É, isso é curto prazo, né? Mas a gente precisa de fato evoluir no eh na questão de analytics e observarilidade de negócio com o time ali de data data product, mas eu vou deixar isso uma peda ali na linha do Marcelinho que é de débitos técnicos, tá? No resto dele. E agora eu não lembro da outra que ah contexto. Cara, eu tinha criado essa ontem, mas acho que não faz sentido, né?

**Renan Santos:** Acho que a gente já fez,

**Renato Filippelli:** Preciso dar uma revisitada.

**Renan Santos:** já pegou o contexto assim, né, que eram algumas dúvidas que a gente tratou em algumas trads aí, mas confirma depois se tinha alguma outra dúvida.

**Renato Filippelli:** Tá beleza.

**Renan Santos:** M.

**Vinicius Rodrigues:** Boa. Eh, então vou pegar a tesca de adicionar os novos campos ali dentro de conditions.

  
  

### **00:04:23**

  

**Vinicius Rodrigues:** Então, a gente adicionou o campo de IOF, é, custos adicionais, total, pagamento total. E aí, além desse, tem um pricing, hoje retorna um objeto que são esses mesmos valores, só que em porcentagem, né? o quanto que eles correspondem em porcentagem a um valor financiado. Aí eu abri ali na no na na trad onde eu botei o PR para review, se a gente tem que também armazenar esses valores em porcentagem na low application dentro de conditions. Eh, eu eu tô eu tô evitando ter que armazenar lá porque eu acho que é uma informação que pode ser derivada. E eh nós mesmos podemos fazer o cálculo, não precisaria armazenar, assim como o Pricing também não armazena, sabe? Ele só ele só deriva essa informação na hora de dar o output, mas a gente pode alinhar isso no pós dele ou no assin ali, tá?

**Marcelo Rodrigues (Marcelinho):** Bom, esse aí da direita eh tá em C de review, eu precisava só de uma força de vocês aí para para mandar pra frente, mas é uma C lá porque a gente tem o teste unitário do pressure test, né, que gera o relatório e tudo mais, tá? Eu preciso, eu ativei lá porque ele não não tava na esquera, tá?

  
  

### **00:05:35**

  

**Marcelo Rodrigues (Marcelinho):** Eh, aí qualquer alteração no pressure test, ele roda de novo na esteira. Eh, aí lá embaixo na em development, esses inhold aí ainda tô parado ali, eu despriorizo aí por um pouco enquanto esse da de documentoscopia, eu tô ajudando o time de factory, aí a gente pode eh falar no póst dele ali desse ponto eh pro time lá de Efector conseguir fazer a captura. Eh, esse de cima aí, eu só vou pedir uma ajuda aí para você, Mariana, para testar isso daí que eu reduzi a sensibilidade, só para você ver se faz sentido. E eu tô focado aí nessa estrutura aí do pressure test.

**Tatiana Nogueira:** Marcelinho a factory de backs.

**Marcelo Rodrigues (Marcelinho):** Oi, desculpa. E factory.

**Tatiana Nogueira:** Backo legal.

**Marcelo Rodrigues (Marcelinho):** Isso, isso. Uhum.

**Gustavo Bertolino:** Bom dia,

**Vinicius Rodrigues:** Boa Bom, Diego, sua vez aí,

**Gustavo Bertolino:** pessoal.

**Marcelo Rodrigues (Marcelinho):** Desculpa, eu falei, eu falei errado de sinal de atendimento do cliente.

**Vinicius Rodrigues:** tá?

**Tatiana Nogueira:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** Alo.

**Vinicius Rodrigues:** Boa.

  
  

### **00:06:37**

  

**Vinicius Rodrigues:** Vai lá, Gol. Um minutinho.

**Gustavo Bertolino:** Hum, boa. Eh, tô vendo a parte mais de eh após o step de revisão de proposta ali, como que vai ficar na hubar ali o as telas de do contrato que o pessoal de BSP inclusive tá fazendo alguns PRs. Então eu tô olhando mais nesse nesse trecho, tá? Nesse pedaço que é importante pra gente ter ali o a fase um do do revisão. Pode falar.

**Tatiana Nogueira:** Vai lá, depois eu falo no póst dele.

**Vinicius Rodrigues:** Foi boa.

**Gustavo Bertolino:** Oi, Mari.

**Mariana Munari:** Bom dia. Essa que tá em desenvolvimento, eu não avancei muito, que é a questão do drop na tela de OTP. Eu tava tentando me localizar, entender a parte dos logs que dos dos alertas, né, que estão vendo no Slack para eu tentar atuar aí hoje pela manhã. Vou ver se eu consigo dar mais uma olhada nessa tarefa. É isso.

**Tatiana Nogueira:** Mariana, estou na expectativa daí ser uma virada aí de conversão pra gente. Vamos ver se tem alguma coisa.

**Vinicius Rodrigues:** Beleza. Avançando aqui então pro Raul. Você quer falar?

**Renan Santos:** Eu nem sei o que é isso,

  
  

### **00:08:06**

  

**Vinicius Rodrigues:** Renan

**Renan Santos:** cara. Clique aí para nós ver. Eu só vi que apareceu a carinha dele aí, mas não é teste de design,

**Renato Filippelli:** Eh, cara,

**Renan Santos:** tá?

**Renato Filippelli:** acho que nem vale a gente falar se ele não tá aqui.

**Renan Santos:** Incluir texto subtítulo.

**Vinicius Rodrigues:** é.

**Renan Santos:** Mas é que é uma tes que tá inclus review, cara. Eu queria entender se tem um PR aberto mesmo,

**Vinicius Rodrigues:** Eu

**Renan Santos:** porque ele não avisou a gente ali, tá? Dá uma olhada na data,

**Vinicius Rodrigues:** acho, eu acho que é dado é na planilha.

**Renan Santos:** fazendo o favor do porter.

**Erika Miwa Takahama:** Não, eu acho que eu sei o que que é. Eh, naquela parte ali de baixo da hub, né,

**Vinicius Rodrigues:** Não.

**Erika Miwa Takahama:** que tem a a ação next action. Na parte de baixo tem os steps, né, de as etapas que o cliente tem que fazer. E aí em cima dessas etapas ele queria colocar um título, um subtítulo para explicar que são as etapas do cliente. E eu acho que, se não me engano, ele já criou a PR, tá?

**Mateus Alcova:** Não, acho que já tá até merergeado,

  
  

### **00:08:56**

  

**Aurelio Saraiva:** M.

**Mateus Alcova:** se não meu Ah,

**Erika Miwa Takahama:** Так.

**Mateus Alcova:** se eu provei isso aí. Se se foi isso aí mesmo, táica?

**Renan Santos:** É, por isso que eu queria ver só a data em que ele abriu, porque como ele não participa aqui para dar um contexto, eh, vai ficar preso nessa tesc review, a gente não vai ver. Então, se já foi concluído, vale só confirmar. Se puder fazer, Mat, então, já que você aprovou, confirma se o PR foi aprovado, se realmente tá associado com essa tes aqui e daí só conclui pra gente,

**Mateus Alcova:** Tá.

**Renan Santos:** marca como done.

**Mateus Alcova:** Tá

**Renan Santos:** Depois tem que ver com ele lá como é que foi funcionar esse processo,

**Mateus Alcova:** bom.

**Renan Santos:** né? Porque eh principalmente quando tiver teste envolvido ali no que eles trouxerem lá, né, para poder concluir boa. Eh, só um ponto aí instante que o Renato até colocou ali, o minuto tá radical, é um teste, tá? O minuto foi para algumas pessoas é tranquilo, tem uma tese ou duas, pro Marcelinho tem cinco teste que ele talvez pega um pouco. Eh, eu ia até comentar, tá? Eu coloquei aquelas marcações das colunas de limite, ela não trava, né?

  
  

### **00:09:53**

  

**Renan Santos:** Não trava o limite, mas só para ficar claro, tá? Porque a gente tava, eu olhei, esses dias tava com oito tesque desenvolvimento, eh, on hold, a gente tem seis tesque, tá, em onde e tava com bom tanto em code review também. Aí eu marquei um limite ali só para ficar visualmente aquele vermelhinho, só para lembrá-los, tá? da gente quando a gente em code review tentar dar uma olhada um pouco ali para dar uma focada para o sego tá em onde

**Ronaldo Dias:** Yeah.

**Renan Santos:** por muito tempo. Tinha uma tesque do do Kid acho que tava ali, que é aquela que a gente falou lá. Eh, no fim a gente não voltou nela. Eu marquei don ali e tirei do caminho, tá? Se o problema aparecer de novo, a gente revisa, mas só para ter esse cuidado, tá? Não deixar acumular tanta coisa, eh, e não ter tanta coisa em paralelo também, tá? Mais mais por isso, beleza? Aí pode falar, tá? Tia, marquei aqui o que que a gente combinou ali de pós delno

**Tatiana Nogueira:** Eu vi que não falou nada do IK externo. Queria saber se tá pronto, se não tá.

  
  

### **00:10:51**

  

**Vinicius Rodrigues:** Então,

**Renan Santos:** a gente pausou,

**Vinicius Rodrigues:** h, é,

**Tatiana Nogueira:** Pausa.

**Renan Santos:** né?

**Vinicius Rodrigues:** tá pausado.

**Tatiana Nogueira:** Por

**Vinicius Rodrigues:** É, é.

**Tatiana Nogueira:** quê?

**Vinicius Rodrigues:** Não é porque basicamente aquilo que a gente alinhou na se foi na quinta ou na sexta, tá tá relativamente pronto,

**Tatiana Nogueira:** Hum.

**Vinicius Rodrigues:** só falta a parte do orquestrador. Daí eh o eh a gente ainda tem que validar a parte do orquestrador para tela de

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** revisão.

**Tatiana Nogueira:** Ah, tá bom.

**Vinicius Rodrigues:** Então não vale juntar as duas coisas porque pode confundir e deixar deixar um pouco mais difícil fazer o rollout.

**Tatiana Nogueira:** Vai.

**Vinicius Rodrigues:** Então a gente combinou, eu tôando, tô dando apoio pro pessoal pra gente conseguir liberar isso quanto antes. Libera a tela de review,

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** eu volto pra última tesque alterar o orquestrador e daí a gente pode ligar aí que que é externo também, tá? Mas toda aquela parte já já abriu uma uma contato comercial depois da assinatura e uma atividade de

**Tatiana Nogueira:** Tá.

**Vinicius Rodrigues:** de libera de liberação, né, de formalização,

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** já tá feita e testada também.

  
  

### **00:11:39**

  

**Tatiana Nogueira:** Tá bom. Eh, e aí eu mandei lá na trad que o distrato não é um blocker aqui, que a gente pode iniciar sem ter o distrato. E a gente trata isso como uma outra iniciativa aí, eh, para eu mapear primeiro ali com o Renan, com a Érica, e aí depois a gente traz pro time aqui. Eh, que que fal? Temos previsão de terminar essa edição aí para conseguir entrar com aqui.

**Gustavo Bertolino:** Eh,

**Tatiana Nogueira:** Pergunta difícil,

**Gustavo Bertolino:** é,

**Tatiana Nogueira:** né?

**Gustavo Bertolino:** não tenho, não tenho uma estimativa não.

**Tatiana Nogueira:** Tá bom.

**Renan Santos:** Pô,

**Tatiana Nogueira:** Eh,

**Renan Santos:** mas a gente é isso que eu ia falar,

**Tatiana Nogueira:** mas tem coisa para refinar ainda ou tá tudo refinado?

**Renan Santos:** tá? A gente não tem uma estimativa, a gente pode buscar uma, tá? Vamos dar uma olhada quantas tesques faltam, só para confirmar se a gente tem tesque para criar ainda, se tem alguma coisa nova, porque eu vi que a gente discutiu algumas coisas e no fim, ao longo do dia, ontem a gente te matou, né? O campo em pricing novo. Vin subiu lá um campo no no kit.

  
  

### **00:12:31**

  

**Renan Santos:** Entendi que resolve um problema nosso ali que a gente tava tendo para talvez usar o proposal, né? Eh, mas vale dar uma olhada lá o que que tem to ainda de tela de revisão. Eh, e o teste, tá? O teste até o o Henrique pediu pra gente fazer junto na quarta-feira,

**Mateus Alcova:** M. M.

**Renan Santos:** que eu chutei para ele ontem uma chamativa de que até quarta-feira a gente teria algo já para testar, tá? Eh, mas aí vocês me digam se tem muito mais tesques do que eu tô imaginando, porque eu não cheguei a ver ainda o eco ali, tá? Ou se não, ou se a gente ainda tem leva mais alguns dias aí, tá? É, pensando mais em definição, tá? Tem coisas que ainda não tão definidas que não tá claro, que a gente talvez vai acabar gerando mais testes aí. A gente pode fazer assim que depois ali, tá? Eh, eu anotei aqui algumas coisas que a gente combinou de pós da ali, tá? Eh, a tava falando ali de armazenar dados de condition na Lap, que era uma das

**Gustavo Bertolino:** É isso que isso que tá me incomodando.

**Renan Santos:** dúvidas.

**Gustavo Bertolino:** A gente tá replicando a gente tá indo para essa estratégia de replicar dados na LAP, mas aí hora ou outra surge algum outro campo que a gente entende se precisa fazer um cálculo no BFF ou se precisa replicar na LAP também, sendo que tem o responso de simulação ali já sendo usado no na etapa de oferta, né?

  
  

### **00:13:57**

  

**Gustavo Bertolino:** Eu eu tô ainda um pouco reticente com relação a essa estratégia, sabe?

**Renan Santos:** É dando

**Gustavo Bertolino:** Por que que a gente o mesmo o mesmo esquema de que de de que é feito ali em

**Renan Santos:** um

**Gustavo Bertolino:** tempo de oferta, sabe?

**Renan Santos:** boa.

**Gustavo Bertolino:** Acho que a gente tá meio que perdendo um rumo da dessa dessa iniciativa assim para eh colocando essa replicação que acaba gerando alguns overheads aqui,

**Renan Santos:** Boa.

**Gustavo Bertolino:** sabe?

**Renan Santos:** Que o que eu queria comentar aqui só antes dar para dar um contexto geral, né? Tipo, a gente entendeu lá que pricing guarda eh os dados por 5 meses apenas. Então, se depois de 5 meses se bater depoint do Price lá no Price, ele não vai retornar nada. O dado não não existe mais. Eh, olhando pro nosso contexto ali de tela, becos é um problema maior mesmo, tá? Porque o beco eu posso olhar daqui seis meses uma ficha, eu deveria ter os dados ali aparecendo.

**Gustavo Bertolino:** О.

**Renan Santos:** O que vai paraa tela de revisão não é importante que fique gravado eternamente. A gente não tem essa necessidade ali porque é só durante os máximo de 30 dias que o cliente a gente vai ter disponível.

  
  

### **00:14:58**

  

**Renan Santos:** Então, para isso a gente poderia tranquilamente bater em pricing, tá? Nesse nesse escopo do front ali, porque essa informação sempre vai tá disponível pro cliente, né? Nesse cenário, quando a gente for falar de backofice, que acho que daí não tá não tá necessariamente dentro do escopo dessa entrega, aí é um problema que acho que a gente pode tratar a parte, tá? E lá no backoffice eu vou ter informações que eu não tenho. No backoffice eu preciso do percentual de tudo? Talvez não precise, talvez eu precise da de de uma informação mais básica. Se eu quiser o detalhado aí, acho que o pessoal comentou na tradicção através de uma base, né, de de eventos lá. Não vai ter tipo via API, mas vai ter uma base. Então talvez dá para separar um pouco as coisas nesse sentido, tá? Pra tela do cliente eu poderia usar tranquilamente pr. Se a gente tá vendo que eu tenho que usar percentual de muitas coisas e colocar tudo na lap, talvez a gente volta pro modelo e que a gente pega os dados de láp de de pric mesmo, sabe? Sem pegar os que estão na lap registrada. pega o price, bota no price e retorno os dados de pring. Talvez seja uma opção melhor, tá?

  
  

### **00:15:55**

  

**Renan Santos:** Do que copiar todos os dados paraa LAP. Só que se a gente teria que ter os dados da LAP é melhor por outro motivo, aí acho que funciona, tá? Copia todos que forem usar. Não dá para ter metade, né? Tipo, vou mostrar na tela uma parte que eu pego de price, uma parte que eu pego da lápis, acho que isso é ruim. Aí não sei. Acho que a Aurélio já vai falar.

**Aurelio Saraiva:** É isso.

**Renan Santos:** pedir para ele comentar mesmo.

**Aurelio Saraiva:** É assim, eu acho que dá para pegar assim, no caso, quando é alto, tá? Alto, home, consignado, a gente consegue consultar diretamente de prise todo, tá? Eh, até tava uma falando com o Renato, né? O Renato também abriu uma matéria comigo ali, tava questionando também esse ponto aí da das condition ali, né? Propriedades, né? E eu até comentei assim, cara, eh, por que que tem esses campos na lap tá duplicado se eu tenho perded, tá? esses campos ali, eh, eles estão muito mais para atender a cenários que a gente, o que o motor de cálculo não é nosso, tá?

  
  

### **00:16:47**

  

**Aurelio Saraiva:** Então, assim, a gente quando o Price a gente persiste ali o o Price, a gente replica as informações,

**Renan Santos:** Ja.

**Aurelio Saraiva:** né, para criar uma estrutura básica ali, né, de de informações na Lap, tá? Eh, mas a gente tem outras situações onde não é price que calcula, sabe? Eh, é um banco Santander, por exemplo, numa parceria com sítio si é lá em Hentel, né, que eh é o outro banco que faz o cálculo e assim, ou seja, eu recebo o valor bruto, eu salvo diretamente na Láp ali a estrutura básica de de uma de uma proposta, né, e o sorce ali, né, tem um campo chamado sorce ali na nascondition,

**Vinicius Rodrigues:** Так.

**Aurelio Saraiva:** né, que diz que aquela informação não veio de price, ela veio de outra estrutura, né, então eh Eh, eh, só trazendo esse contexto aqui, né, de assim, por que que alguns campos a gente persiste outros não, sendo que prese tem tudo, por que que eu eu não só salvo o ID, né? Então, tá muito mais por esse sentido, tá? Mas assim, dentro dos produtos de autoet, homeet, tá? eh autofim consignado, tudo passa por price.

  
  

### **00:17:55**

  

**Aurelio Saraiva:** Então, eh,

**Mateus Alcova:** M.

**Aurelio Saraiva:** a gente pode usar o IG Price para consultar qualquer coisa. Se a gente não quiser usar o a lap, perfeito, não usa a láp, tá? Eh, isso talvez eh melhore aí a consistência de da onde pegar as informações sempre, tá?

**Vinicius Rodrigues:** Boa. Eh, então agora é que an ontem a gente teve essa mesma discussão, né? se gente se devíamos usar buscar de pricing ou alimentarlo o application com os campos que ainda faltam para suficiência ali para t de review. Então o que que que nós temos agora? Então eu tenho um PR que adiciona esses novos esses campos em conditions. Então passou a conhecer, por exemplo, Detran, eh, IOF e acho que se eu não me engano mais dois. E e aí a discussão em toda ali girou em torno se a gente também tinha que armazenar esses mesmos valores, só que em porcentagem, que é um campo que teoricamente pode ser derivado, né? É, basta dá para fazer um cálculo rápido ali e ter essa mesma informação sem precisar registrar. Eh, mas aí dito isso que o Aurélio falou e confirmando que a gente pode bater em pricing, talvez a gente possa mudar estratégia.

  
  

### **00:19:12**

  

**Vinicius Rodrigues:** Eh, já que a gente entendeu que não não é ideal o BFF fazer esses cálculos de porcentagem e ter uma fonte mais segura aqui, no caso, seria pricing, a gente pode voltar a consultar de pricing. E aí acho que eu até até daria sequência nesse meu PR, porque ele já adiciona esses campos que hoje são importantes ali para alto, né, mas que ainda não estão na low application. É,

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** tem,

**Ronaldo Dias:** é esse é o ponto que eu i levantar.

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** Tá,

**Vinicius Rodrigues:** É.

**Ronaldo Dias:** sei se hisorâ tem visibilidade disso. Eh, pelo que a gente ficou, detectou aqui, descobriu, né? Eh, Pricing manten as simulações por 5 meses. Pra operação, pro uso normal da operação, acho que esse ponto é tranquilo. Mas pensando numa visão de backoffice, alguém que possa vir olhar depois de 5 meses, essa informação das condições, se a gente não replicar na LAP, ela ficaria vazia no sistema, que a gente perderia a informação lá em price. A gente viu isso como um ponto de preocupação de alguém abrir uma operação de 5 meses atrás e não ter mais dado lado de quais ofertas, quais as condições que foram ofertadas naquele período, sabe?

**Aurelio Saraiva:** É que assim, eh, Sim, tem essa limitação pela volumetria ali, tá?

  
  

### **00:20:30**

  

**Aurelio Saraiva:** Eh, mas tinha uma um ponto que eu tinha trazido um tempo atrás, tá? Quando a gente começou a implementar isso, que é eh tudo que tiver conectado à LAAP, né, deveria não ser removido a cada pelos 5 meses, deveria ser persistência ali, tá? Provavelmente isso não foi desenvolvido ainda, né, que é criar essa camada de interconexão aí, né, para saber o que que pode ser arquivado ou não. Mas assim, de qualquer forma, nada é perdido aqui, tá? Tá, Ronaldo? Então, mesmo que daqui a 5 meses eh pare de funcionar, né? É, é essas informações existem, tá? E e tinha uma uma frente ali que era para consultar essas informações de outra fonte,

**Gustavo Bertolino:** อ

**Aurelio Saraiva:** né? Não tão rápida quanto o aplicativo ali, né, como a aplicação, mas para disponibilizar isso mais rápido, eh, de via de via point também, tá? Então assim,

**Ronaldo Dias:** Так.

**Aurelio Saraiva:** dá para continuar seguindo mesmo depois de 5co meses no PCOF aí, tá?

**Renan Santos:** ia comentar, né? O backfice pega os dados que estão em condicion.

  
  

### **00:21:32**

  

**Renan Santos:** Eh, talvez o usuário do backofice não precisa ter todos os dados que pring talvez o que tá em condition já hoje, que é o que a gente mostra aí, já seja suficiente pensando em seis meses para trás, sabe? de uma uma antigo nem eu nem sei na verdade se o pessoal olha, tá? Se eles fazem algum comparativo desse tipo, né, de olhar as condições da da da proposta antiga, alguma coisa do tipo assim, mas o que o que eles olhariam, provavelmente é o que já tem ali em conditions, né, que é esse essa estrutura aí. Então, eh, é como o Gustavo falou ali, tá? A gente pode tratar isso num outro cenário, não depende da nossa, não, não é escopo dessa entrega de agora. O que é escopo aqui é a questão do percentual, tá?

**Vinicius Rodrigues:** Kom.

**Renan Santos:** Eu acho ruim a gente calcular percentual, por mais que seja só matemático, até pegando o exemplo da tela que o Mat esta tava mostrando, se eu resolvo falar, cara, eu não preciso mostrar registro do Detran na tela. Aí eu tiro o registro do Detran e vai ficar um percentual quebrado, vai ficar um 100% embaixo, a soma não bate porque tem informações que não estão ali, sabe? E a gente eh pode se perder nesses cálculos.

  
  

### **00:22:32**

  

**Renan Santos:** O ideal seria pegar tudo pronto, né? Toda informação que tá aí deveria vir pronta de price,

**Vinicius Rodrigues:** Mais

**Renan Santos:** né?

**Gustavo Bertolino:** Então tá aqui na tela de oferta já é feito dessa forma. Low propose é fachada e ele pega tudo de price, ele não faz, ele não realiza cálculo nenhum.

**Renan Santos:** Esse percentual aí a gente a gente pega o que pricing traz também.

**Gustavo Bertolino:** Esse percentual inclusive o que não, a única coisa que não pegava aí de pring era esse juros acroado aí que agora Pricing passou a absorver também.

**Mateus Alcova:** É, a dúvida que fica agora é, ô Vini, é se a gente vai requisitar direto o pricing agora nessa tela aqui.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** É,

**Renan Santos:** não sei.

**Vinicius Rodrigues:** é, são duas são são duas formas, tá? Eh, aí, aí a gente só tem que decidir, vale a pena armazenar a a os valores em porcentagem dentro de conditions, assim, porque a gente vai inflar conditions com com muita informação e e essa não é informação que só é relevante paraa camada de apresentação.

**Gustavo Bertolino:** Eu

**Vinicius Rodrigues:** Eu acho que conditions tinha que ter eh se concentrar em armazenar a informação, a informação bruta ali, né? Tipo o valor de Iof, o valor da taleta de cadastro, porcentagem para para dentro de conditions não é tão relevante.

  
  

### **00:23:51**

  

**Gustavo Bertolino:** não acho que tem que fazer em condition,

**Vinicius Rodrigues:** Se a gente tá a outra.

**Gustavo Bertolino:** você tem que fazer da mesma forma que oferta. Essa é a minha resposta.

**Vinicius Rodrigues:** Vô,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** você fala bater em price, né? Então, dito isso, eh, dá, a gente pode, hoje a tela de oferta, ela é toda, ela, ela comunica com Price através de proposa. A gente pode fazer a mesma coisa para revisão de contrato, onde ele a gente vai bater, onde a gente vai buscar os dados da proposta pelo pelo Price ID via proposal também para não ter que fazer tudo via graph eh e aí aumentar muito mais o escopo, sabe? Aí mantém a consistência com a tela de oferta. Inclusive o retorno de de uma simulação que hoje que é retornado por proposo é exatamente o retorno de uma consulta por por ID. A diferença é que em um retorna n ofertas, no outro retorna uma a uma condição só, né? Então a gente já a gente já teria praticamente tudo pronto,

**Mateus Alcova:** É,

**Vinicius Rodrigues:** tá?

**Mateus Alcova:** e já dá para pensar no cenário futuro, que é a nossa simulação aqui, né, que vai ser a edição.

**Renan Santos:** conexão com proposo igual,

  
  

### **00:24:53**

  

**Gustavo Bertolino:** É, a simulação vai justamente bater no mesmo point de simulations que oferta

**Mateus Alcova:** É,

**Renan Santos:** né?

**Mateus Alcova:** é,

**Gustavo Bertolino:** bate.

**Mateus Alcova:** já deixa preparar o cenário para para editar aqui e trabalhar com valores,

**Renan Santos:** Boa. Vamos, vamos fechar assim.

**Gustavo Bertolino:** É aí a única diferença que em vez do do elemento ali de arrastar

**Mateus Alcova:** né?

**Gustavo Bertolino:** para mudar o valor, ele vai editar ali e dentro do rint

**Aurelio Saraiva:** e

**Gustavo Bertolino:** colocar.

**Renan Santos:** Vamos fechar assim então. Tela pega de proposal, assim como a tela de oferta faz.

**Mateus Alcova:** Что?

**Renan Santos:** Aí a gente resolve esse problema de ter que colocar coisa no láp adicional aí. E e BFF e BFF não, desculpa, backoffice a gente discute depois ainda.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** A princípio o problema não existe ainda porque a gente não tem 5 meses de quando a gente chegar nos 5 meses, a gente vê ali o que que que vai acontecer de fato, se aquelas informações são insuficientes, tal, da gente ajusta. Beleza, fechamos aqui

**Vinicius Rodrigues:** Vocês só uma pergunta,

**Renan Santos:** então

**Vinicius Rodrigues:** acha e vocês acham relevante manter esse PR que armazena essas outras informações ou a gente pode descartar isso?

  
  

### **00:25:58**

  

**Vinicius Rodrigues:** Não,

**Renan Santos:** dos percentuais.

**Mateus Alcova:** Não,

**Vinicius Rodrigues:** dos valores brutos, IOF, Detran dentro da

**Renan Santos:** Ah, mantém, já que já tá com pé re,

**Vinicius Rodrigues:** LAP.

**Renan Santos:** acho que não tem tanto problema. Não sei o que você acha, não é livre ali, né, o conditions também pra gente colocar alguma informação adicional,

**Mateus Alcova:** TR

**Renan Santos:** né? Esse caso é bruto mesmo, não é?

**Aurelio Saraiva:** É, se for bruto sim, mas eu acho que é e eu eu só pensar nesse ponto aí, né? Seção é útil só para apresentação, né? Como tava comentando, né?

**Renan Santos:** É, nesse caso,

**Aurelio Saraiva:** Vale a pena né?

**Renan Santos:** acho que não.

**Aurelio Saraiva:** É só só pensar nesse ponto.

**Renan Santos:** Nesse caso é o valor é e vai ser e ele vai para vai ser útil pro back,

**Vinicius Rodrigues:** Não fechou. Então isso vai aparecer

**Renan Santos:** né? Então esses dados adicionais também vão aparecer no back.

**Vinicius Rodrigues:** lá.

**Renan Santos:** Beleza?

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** A gente tinha outros pós, tá? Eh, só que já deu o horário. Então a gente tinha um que é o status do débito, que acho que a gente já tinha falado que seria CC ali, né?

  
  

### **00:26:40**

  

**Renan Santos:** Mati e Renato, você conseguem resolver a C, né?

**Mateus Alcova:** Sim, tranquilo. M. Yeah.

**Renan Santos:** Beleza. falar primiro

**Renato Filippelli:** É, é essa parte do backoffice,

**Renan Santos:** não.

**Renato Filippelli:** a gente precisa cadastrar o débito técnico. Quem que pode fazer isso?

**Renan Santos:** Ah. a avaliar ali se vai precisar de mais dados.

**Renato Filippelli:** É de dos 5 meses de

**Renan Santos:** Eu eu nem diria que é técnico,

**Renato Filippelli:** pricing.

**Renan Santos:** cara. Para mim é negócio, tipo, eu preciso ter essas informações do backoffice, não sei se eu preciso, além das que já estão em condition, sabe?

**Renato Filippelli:** A gente precisa revisar isso, não ficou para depois.

**Renan Santos:** Ficou, mas bom,

**Renato Filippelli:** Então precisa cadastrar isso lá para se a gente não esquecer,

**Renan Santos:** mas então acho que fica lá no,

**Renato Filippelli:** né?

**Renan Santos:** dá para cadastrar no confluence lá, né? Não como tesquec, mas no confluence lá de que a gente tem.

**Renato Filippelli:** Não, na plan. É isso. Na plan do Marcelinho.

**Renan Santos:** Pô, alguém puxa ali na planilha não confluência lá,

  
  

### **00:27:29**

  

**Gustavo Bertolino:** na planilha. Não

**Renan Santos:** cara.

**Mateus Alcova:** É um espaço no confluência de débitos,

**Renan Santos:** É só incluir lá que esse ponto aí do dos 5 meses lá,

**Marcelo Rodrigues (Marcelinho):** Ко

**Mateus Alcova:** mas deixa que

**Gustavo Bertolino:** entendi.

**Renan Santos:** acho que um resumo daquela tradiz.

**Mateus Alcova:** eu eu incluo aqui para deixar

**Renan Santos:** Boa. Eh, D, T, você tinha umas dúvidas sobre a tela de revisão da sobre revisão ali, era só sobre entrega ou tinha alguma outra coisa do que eu tá.

**Tatiana Nogueira:** Não só isso.

**Renan Santos:** Eh, acho que ainda fica pra gente fechar aqui, tá? Vamos conversar ali depois. Eh, dá para conversar agora no pós mesmo, depois vou deixar por último esse pra gente só e listar aí, tá? Quantas testes faltam pra gente ter algum estimativo ali para passar pro para negócio, tá? Eh, tinha um assunto da IA do começo da Cal, mas acho que a gente pula também, né, Marcelin? Dá para seguir a C lá, né? Qualquer coisa, Aurélio, eh, se quiser ter mais contexto, acho que não sei se ele tá naquele naquela conversa específica no canal conversa, se lá o que que era, mas ele pode entrar lá.

  
  

### **00:28:22**

  

**Renan Santos:** Mas eram umas coisas de como que a vai resolver do comitoscopia

**Aurelio Saraiva:** Tá bom.

**Renan Santos:** lá.

**Marcelo Rodrigues (Marcelinho):** É.

**Aurelio Saraiva:** Não podemos falar cinco ali só.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** Eh, só me marca na trad ali acompanhada

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** Boa.

**Aurelio Saraiva:** também.

**Renan Santos:** Eh, aí fechou, tá? Para pra maioria. Eu queria só trocar uma ideia sobre sniper aqui e esse pós do da revisão ali, só pra gente estimar, tá? Podemos começar com o da revisão. Quem não quem tiver back para outra pode pro lado, tá? Eu vou na sequência. Eh, deixa eu achar aqui a nossa

**Vinicius Rodrigues:** M.

**Renan Santos:** aqui. Deixa eu expandir. Não sei nada aqui. Boa. Então, a gente tá com algum andamento aqui. Eu não consigo ordenar aqui por qual foi criada depois, tá? Mas olhando para cá, acho que a taxa tá aí. É o a tem uma, 2 3 4 5 6 7 tem oito testes ainda, tá?

**Gustavo Bertolino:** Não, mas tem fase um e fase dois aí,

  
  

### **00:30:12**

  

**Renan Santos:** É,

**Gustavo Bertolino:** Renan.

**Renan Santos:** ah,

**Gustavo Bertolino:** Acho que prioridade é fase um,

**Renan Santos:** tá misturado. Ah, agora que eu vi aqui.

**Gustavo Bertolino:** né?

**Renan Santos:** Então, um, dois, eu tô tendo três testes aqui, cara. Fazer um pendente ali que estão desenvolvimento, tá?

**Gustavo Bertolino:** É beleza. Esses dos modais acho que a Mari que tinha levantado a mão de que não tinha feito essa parte. Aí o Mate até colocou esse ponto aí para para também a gente resolver pra fase um. Ã,

**Renan Santos:** Ah, boa. de dúvida que a gente

**Gustavo Bertolino:** o o edit de o novo edit eu entendi que já tá já tá pronto, né?

**Vinicius Rodrigues:** Scaffold.

**Renan Santos:** fala

**Mateus Alcova:** Sim, é tela tudo pronto. Só só integrar com o ed point agora e os modais ali de dúvidas mesmo

**Gustavo Bertolino:** Isso.

**Mateus Alcova:** sobre eh débitos e um outro que eu esqueci ali. Deixa eu ver. Eh, total é receber, né? É mais um textinho apresentando. Nada demais.

**Renan Santos:** Esse

**Gustavo Bertolino:** Valor valor que, né?

  
  

### **00:31:16**

  

**Renan Santos:** model

**Mateus Alcova:** Ah, valoritar. Acho que não tem valor aitar no de modal.

**Gustavo Bertolino:** Então,

**Renan Santos:** aqui, ó, tem um tem esse

**Gustavo Bertolino:** mas é o que você é o que você falou.

**Mateus Alcova:** Ah, tem, desculpa. É o débits,

**Renan Santos:** izinho,

**Mateus Alcova:** né? Valor que tá débits.

**Gustavo Bertolino:** Isso é o que você trouxe ontem. Ô, ô,

**Mateus Alcova:** Isso, isso

**Gustavo Bertolino:** Mat.

**Renan Santos:** mas tá lutado.

**Mateus Alcova:** mesmo.

**Renan Santos:** Ah, tá aqui, ó. Não, isso aqui é mudar. Ah, aqui, ó.

**Gustavo Bertolino:** É o de cima.

**Renan Santos:** Total receber.

**Mateus Alcova:** Isso é não estão leotado,

**Renan Santos:** Beleza.

**Gustavo Bertolino:** Isso.

**Mateus Alcova:** tá? Ah, digo, digo não tá implementado em tela, tá, Renan? Esses dois drawers é,

**Renan Santos:** Aquela tesque de baixo lá é para esses dois drawers aqui.

**Mateus Alcova:** vou até tirar um print aqui e salvar lá.

**Renan Santos:** Boa.

**Gustavo Bertolino:** Tá,

**Mateus Alcova:** Pera aí.

  
  

### **00:31:53**

  

**Gustavo Bertolino:** eu posso puxar e e aí depende de alguma coisa.

**Renan Santos:** Fechou.

**Gustavo Bertolino:** Essa depende da sua tela de review, né? Ô,

**Mateus Alcova:** Ah, não.

**Gustavo Bertolino:** Mat,

**Mateus Alcova:** A tela de review já tá acodada, então você consegue criar um componente mocado, tá? Eh,

**Gustavo Bertolino:** ó.

**Mateus Alcova:** tranquilo.

**Gustavo Bertolino:** Tá? E os dados que vão alimentar vão ser os dados de débito, certo?

**Mateus Alcova:** Isso eh isso.

**Gustavo Bertolino:** Lá da lá

**Mateus Alcova:** Eu já agora tudo tudo vai mudar, né? Agora eu tinha uma PR em Code Review,

**Gustavo Bertolino:** aí.

**Mateus Alcova:** aí agora eu vou ter que voltar ela paraa dev, porque agora o montante dela não vai vir mais da Lap. E sim, é vir de um ed point de de get simulations da low application proposal, certo?

**Gustavo Bertolino:** Não, mas esses débitos vem da Lap, eles não vem

**Mateus Alcova:** Isso vem e aí eu vou ter que mudar o nome,

**Vinicius Rodrigues:** F.

**Gustavo Bertolino:** da

**Mateus Alcova:** entendeu, da carry. Eh, tipo, só para deixar claro que é

**Gustavo Bertolino:** Tá.

  
  

### **00:32:43**

  

**Gustavo Bertolino:** Então tem uma dependência com com a chamada de BFF,

**Mateus Alcova:** só isso. É,

**Gustavo Bertolino:** certo?

**Mateus Alcova:** eu vou ter que ajustar a minha PR, minha a minha tarefa que tá em code review. a perra inteira. Vou vou ajustar pro esse novo cenário agora, entendeu?

**Renan Santos:** Boa. Foi feita assim, Renato, da tua dúvida lá. Então, a tela já tá pronta,

**Mateus Alcova:** Eh,

**Renan Santos:** a parte do fronte com dados mocados. O que o Mateus tá fazendo é trocar o que é dado mocado pelo que vem da da PI. Aí ao invés de pegar da lap vai passar a pegar via proposal, que a gente conversou. Ah, esse modalzinho, ele vai continuar pegando a lap,

**Mateus Alcova:** isso,

**Renan Santos:** que é onde tem os débitos ali. Daí é uma tesca à parte, não é essa que tá em envolvimento. E esse aqui é um modalzinho mais simples.

**Mateus Alcova:** isso aí.

**Renan Santos:** Acho que tá fazendo as duas, né? Isso. Tirar o print das duas aqui, né? para colocar na minha história.

**Mateus Alcova:** Isso é bem simples.

  
  

### **00:33:23**

  

**Renan Santos:** Boa,

**Mateus Alcova:** Dá para fazer tudo de uma vez só

**Renan Santos:** boa.

**Mateus Alcova:** ali.

**Renan Santos:** Esse modal de baixo já vai ser feito nessa história que você tá falando, que é que tem informações de price, né?

**Mateus Alcova:** Exato. Exato.

**Renan Santos:** Beleza.

**Mateus Alcova:** Eh, eu acho que tudo vai vir eh, o montante completo vai vir desse novo end point e ao invés da lap, né? Acho que eu só vou mudar o gateway, né? Ao invés de bater no graphic L, eu vou bater no end point e eh popular os dados,

**Vinicius Rodrigues:** Daí, Mate, ó,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** um uma facilidade agora,

**Renan Santos:** Ле.

**Vinicius Rodrigues:** né? Você pode replicar a o pr o mesmo point de simulação. A diferença é que agora é um get, mas as informações são as mesmas,

**Mateus Alcova:** É.

**Vinicius Rodrigues:** tá? inclusive a a os campos que alimentam a tela de oferta, que é exatamente essa tela que a gente tem aqui. Eh, vai ser fácil para você conhecer o o que significa cada um dos campos,

**Mateus Alcova:** É, eu acho que vai ficar bem mais simples. Agora eu já tenho um esquema lá,

  
  

### **00:34:15**

  

**Vinicius Rodrigues:** né?

**Mateus Alcova:** aí eu vou me basear nisso. Eh, eu já tenho, é só vou injetar os dados bancários, dados de veículo e débitos. São três camadas que eu vou injetar nisso. Eh,

**Renan Santos:** Tem que ter eh regulatório,

**Mateus Alcova:** eh,

**Renan Santos:** Renat.

**Mateus Alcova:** deveria

**Renan Santos:** Tem que mostrar todas as taxas,

**Renato Filippelli:** Mas ali na seleção,

**Renan Santos:** né?

**Renato Filippelli:** na primeira vez,

**Mateus Alcova:** ter,

**Renato Filippelli:** a gente já teria essas informações também, né? Já estão lá.

**Renan Santos:** Já tem lá. Eu acho que sempre que a gente exibe oferta, talvez pro cliente, tem que deixar detalhado todas as taxas

**Mateus Alcova:** né? Tem até umas taxas.

**Renato Filippelli:** Ah,

**Mateus Alcova:** Renan, dá um zoom aí. Eh,

**Renan Santos:** ali.

**Mateus Alcova:** eu não sei se quem tá compartilhando é você mesmo. Eh, ali, ó, aquelas letrinha pequena, ó. Valor financiado são comprados juros. Esse aí me pegou, cara. Eu tinha esquecido.

  
  

### **00:35:04**

  

**Mateus Alcova:** Isso aí também. 5.24%. E o total de juros ainda ali, ó, 74.000.

**Renan Santos:** Mhm.

**Mateus Alcova:** Isso

**Renato Filippelli:** mas eu tô tô com uma dúvida de negócio se hoje já é mostrado Porque se a gente tá criando campo novo,

**Mateus Alcova:** aí.

**Renato Filippelli:** então não é mostrado hoje na seleção de proposta,

**Renan Santos:** Ele é mostrado na seleção, eh,

**Renato Filippelli:** mas não

**Renan Santos:** tudo tudo tudo vindo de pricing e detalhado, parecido com que tá aqui,

**Renato Filippelli:** detalhado.

**Renan Santos:** tá? Só que a tela que tá em oferta hoje, ela é antiga, então ela é um modal diferente, ela tá num DS diferente, o design system ali, então tem tá sendo recriada do zero por conta design system, a parte pro Masalmente ela é bem parecida com a tela de oferta,

**Renato Filippelli:** Uhum.

**Mateus Alcova:** Isso

**Renan Santos:** o que tem lá as mesmas informações. Acho que isso aqui é novo, tá? Essa linha aqui é nova.

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** não, não é,

**Renan Santos:** Esse isso aqui também não.

**Mateus Alcova:** não é Renan,

**Vinicius Rodrigues:** já tem já tem.

**Mateus Alcova:** é antigo.

  
  

### **00:35:47**

  

**Renan Santos:** Ah, boa.

**Mateus Alcova:** É tudo antigo.

**Gustavo Bertolino:** oferta tenho

**Renan Santos:** Então, então é exatamente

**Mateus Alcova:** É, é só trazendo um contexto, Renato,

**Renan Santos:** igual.

**Mateus Alcova:** é que na tela de oferta lá a gente criou um edpost que

**Gustavo Bertolino:** Bem,

**Vinicius Rodrigues:** Eh

**Mateus Alcova:** inicia uma simulação, né? Então ele brinca com valores ali, a todo tempo ele tá gerando, enviando post e de acordo com o valor escolhido. E o retorno é todo esse essas taxas em tela, entendeu? Agora a gente tá num outro cenário, é um cenário final já da esteira e a gente precisa consultar o que ele escolheu lá atrás. E aí entrou toda essa discussão desde finalzinho da semana passada, da onde a gente pr os dados, eh, se tem que levar para conditions, da LAAP e etc. E enfim, só dando histórica. M.

**Vinicius Rodrigues:** Aí só um ponto, eh, hoje esse esse esse campinho aí que mostra o total de juros, que é nesse texto, hoje a gente faz essa esse essa conta por conta própria. Essa conta por conta própria é sacanagem, né? a gente faz essa operação por conta própria.

  
  

### **00:36:45**

  

**Vinicius Rodrigues:** Eh, aí ontem o pessoal de pricing já passou a disponibilizar esse campo,

**Mateus Alcova:** Sì.

**Vinicius Rodrigues:** esse campo calculado. O que a gente vai fazer eh como a gente vai usar, como a gente vai expor agora um um end point que traz as mesmas informações que simulation e usa o mesmo mapper, usa as mesmas transformações, eh já vai nascer tanto o tanto a simulação da da tela de oferta quanto essa quanto essa quanto esse novo point já vai usar esse campo novo, tá? que traz calculado, porque a gente arranca isso de proposo.

**Mateus Alcova:** Si.

**Vinicius Rodrigues:** Então, já estamos seguindo no caminho certo. Agora, bora concentrar aqui sobre o tempo de de acho que a proposta era essa, né? Eh, tempo para entrega, porque eu acho que deixa eu falar no meu lado,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Да.

**Vinicius Rodrigues:** O end point tá praticamente, o end point tá pronto, tá? Porque foi um PR que eu abri e acabei fechando. Então vou reabrir o PR, fazer esse ajuste para apontar pro campo novo. Daí o Mateus já tem insumos para criar o seu BFF ali para alimentar a tela. Uma vez isso sendo feito,

**Mateus Alcova:** Isso,

  
  

### **00:37:44**

  

**Vinicius Rodrigues:** que que o que faltaria pra gente conseguir entregar entre hoje e

**Mateus Alcova:** tá?

**Vinicius Rodrigues:** amanhã?

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Parte final ali.

**Mateus Alcova:** falta eu só não falta só eu mudar o o gate ali,

**Gustavo Bertolino:** Pode falar.

**Mateus Alcova:** né? Ao invés de eh requisitar carriers no plataforma Graphic, eu só vou consultar os débitos lá. Eh, vou vou bater virash no seu end point da eh get em simulation lá e me basear no esquema. Então, acho que eu entre hoje e amanhã eu finalizo isso também. Eh, e já renderizo os dados em tela, né? São duas tarefas pendentes aí.

**Vinicius Rodrigues:** E aí, Igor, aquela parte que você estava comentando ontem de que é fazer o controle no BFF para apontar pra rota certa também já tá tá

**Gustavo Bertolino:** Não, eu nem iniciei.

**Vinicius Rodrigues:** OK.

**Gustavo Bertolino:** Eu preciso iniciar para para ver como que que vai ficar essa parte de chamar os widgets lá de contracts, os widgets que o pessoal tá fazendo lá.

**Renan Santos:** que é esse aqui de

**Gustavo Bertolino:** É,

**Renan Santos:** cima?

**Gustavo Bertolino:** então na conclusão do proposal review, eu preciso fazer com que a hubi, e a e o e o CJ web consiga roteiriar para pro widget, certo, né?

  
  

### **00:38:57**

  

**Mateus Alcova:** É o CJ. J web, Igo, ele já vai eh ele vai ser inteligente, né? Que nem eu falei, eh ele vai pegar o próximo step que é pending. Então, quando a gente subir em stage toda essa modelagem de novos steps, a o a parte da do controle de fluxo no frontend já vai ser inteligente de enviar. Eh,

**Gustavo Bertolino:** É,

**Mateus Alcova:** são duas dúvidas,

**Gustavo Bertolino:** mas eu mas eu preciso ver questão da hub ali,

**Mateus Alcova:** né?

**Gustavo Bertolino:** ô,

**Mateus Alcova:** Isso é a hub que é a principal, né,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** que é a nova regra para exibir e aonde mandar o usuário, né?

**Renato Filippelli:** Ah.

**Gustavo Bertolino:** Porque aí eu vou passar a chamar o componente ali do pessoal de contracts que eles já estão reformulando também, eles estão até fazendo uma convivência ali, pelo que eu entendi.

**Renato Filippelli:** Já tá desenvolvido. Quer dizer,

**Mateus Alcova:** Isso,

**Renato Filippelli:** tá em PR. Isso

**Gustavo Bertolino:** É, mas aí eu preciso fazer a cola para saber se preciso de algum ajuste, alguma coisa a mais ali, tá?

**Mateus Alcova:** né? Eu acho que seria ideal a gente mergiar o da Renata o quanto antes.

  
  

### **00:39:47**

  

**Renato Filippelli:** tago.

**Mateus Alcova:** Eh, ela mandou até mensagem para mim aqui, eh,

**Gustavo Bertolino:** Inclusive o step que ela tá se baseando lá,

**Mateus Alcova:** com

**Gustavo Bertolino:** contractew não é contract, é proposal review, né? Então tem coisas ali que a gente precisa ainda

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** eh juntar para saber se se tá certinho ali, se tá se tá casando as coisas.

**Mateus Alcova:** Concordo.

**Gustavo Bertolino:** Por isso que essa eu entrar ali na hub, ah, beleza, vai para vai para precisa fazer essa mexida para redirecionar para esse para essa rota aqui que vai chamar os widgets que o pessoal tá mexendo ali da parte de

**Renato Filippelli:** É, então,

**Gustavo Bertolino:** cont.

**Renato Filippelli:** desculpa isso. A Renata já tá fazendo, Gu.

**Gustavo Bertolino:** Beleza?

**Renato Filippelli:** Acho que eu preciso até testar,

**Gustavo Bertolino:** Mas assim,

**Renato Filippelli:** né?

**Gustavo Bertolino:** a gente precisa fazer a cola, né? Tipo, ó,

**Renato Filippelli:** Não,

**Gustavo Bertolino:** o

**Renato Filippelli:** isso a Renata já tá fazendo. É isso que eu tô falando.

**Mateus Alcova:** Eh,

**Renato Filippelli:** Ela já tá nas PR fazendo justamente isso.

  
  

### **00:40:40**

  

**Gustavo Bertolino:** ST

**Mateus Alcova:** eh.

**Renato Filippelli:** Se for step novo, ele direciona pro pro ID. Se for legado pro

**Mateus Alcova:** Então, Gu, foca na hubão.

**Renato Filippelli:** microfront.

**Mateus Alcova:** Cara, acho que a hub ela não tá fazendo, Renato, que tem também teria que redirecionar, tipo assim, ó. Ó,

**Gustavo Bertolino:** Ela tem que conhecer o step novo.

**Mateus Alcova:** a ideia é a tela de review agora.

**Gustavo Bertolino:** É isso. R não tem desconhecimento

**Mateus Alcova:** Ah, o na hub, né, o o Raul,

**Gustavo Bertolino:** ainda.

**Mateus Alcova:** ele pensou em eh ter tudo centralizado no passo de

**Renato Filippelli:** a tela de review. Ah, entendi.

**Mateus Alcova:** contrato. Então, o o passo de contrato agora,

**Renato Filippelli:** M.

**Mateus Alcova:** ele vai ter que ser inteligente de, tipo, preciso mandar para review ou preciso para mandar para contrato e enfim, tenho que saber aonde, qual step mandar o cliente,

**Gustavo Bertolino:** É,

**Mateus Alcova:** sabe?

**Gustavo Bertolino:** senão ele entra no loped review de novo, entendeu? É esse o ponto ali da hub que a gente precisa olhar.

  
  

### **00:41:34**

  

**Mateus Alcova:** É, é. Então acho que boa, tá muito amarrado a tarefa da Renata também. Eh, eu acho que eh seria bom a gente focar no review nesse PR da Renata. Ela colocou Futter Flag, se não me engano. Aí dá para mergear logo e enviar pra Prod. Isso. Se der tudo certo.

**Renan Santos:** Boa. Eu reduzi aqui o escopo então do épico, tá? Pra gente focar esse épico só em revisão. Tirei as testes que são fase dois, movi para um eco novo, a gente tem uma visão um pouquinho mais clara aqui, tá? Eh, acho que assim, não fechamos hoje, provavelmente nem é a meta, tá? Não precisa correr para fechar hoje. Acho que vamos fazer com calma ali, mas imagino que a a para amanhã talvez a gente já consiga testar, tá? Eu consideraria que esse essa tesquezinha de modal aqui pro teste não é obrigatório, então a gente pode deixar ela por último ali. E concluindo todas que estão aqui com exceção dessa habilitar change, que acho que isso aqui que é o que vai pra produção depois, né? Concluindo isso aqui,

  
  

### **00:42:38**

  

**Gustavo Bertolino:** Isso aí habilita os steps novos lá em Prod,

**Renan Santos:** a gente já bom, a gente já consegue fazer o testing staging e já confirma essas luves que a gente tá aí sobre o PR da Ana Renata,

**Gustavo Bertolino:** tá?

**Renan Santos:** sobre o que que foi feito lá, foi feito aqui para ver se tá tudo amarradinho. Então, beleza, vamos focar nisso aqui. Eh, se surgiu alguma outra coisa lá, cara, eh, me marque ali qualquer coisa, me deixa que não seja desse assunto, né, de outros assuntos. A gente vai tentando tratar com sniper ou prossgando aqui, tá? E é isso, tá? Vamos focar ali. Eu vou avisar o Não, vou não vou avisar agora, né? Mas vou falar pro Henrique lá que a gente tem uma estimativa de testar amanhã. Aí depois a gente pega, a gente tem amanhã o a o refim à tarde, tá? Pega o horário da tarde ali para testar, só coloca o pessoal de de contact também. Eh, mas se não der na daily amanhã a gente alinha. Se na daily a gente entender que ainda falta alguma coisa, não dá para testar, chegamos. Se já tiver tudo pronto e puder testar, a gente testa.

  
  

### **00:43:32**

  

**Renan Santos:** Só ficar mais ou menos para esse caminho ali, tá?

**Gustavo Bertolino:** Boa.

**Renan Santos:** Fechamos. Aí por último, eu só ver, Mari, como é que tá, como é que foi ontem a o dia de snipe? Foi tranquilo, muita coisa. Eu vi que o Marcelinho ajudou bastante ali também para entender algumas coisas lá do do bote que tá tá melhorando ali, né? e que deu deu umas respostas boas, mas de tarefas novas assim, tipo, surgiu alguma coisa que tá atuação tua ou é mais por enquanto tá nas análise ali, Slack ou retri

**Mariana Munari:** Marcelinho abriu uma tarefa do relacionada ao banco de dados. Acho que eu não vou saber explicar exatamente. E acho que de relevante também eu conversei com o Renato, aí eu abri um ticket pro pessoal que tava dando time out, acho que em duas lapas, na no step de análise de garantia. Aí eu não sei se eu tenho que mandar o ticket para eles no canal, naquele Risk solution, ele já cai direto para eles no board deles.

**Renan Santos:** Se for ticket mesmo, cai direto para eles. É sempre bom dar uma reforçada se a gente quiser priorizar, mandar lá no canal falar:"Pessoal, estamos com uma prioridade aqui, mas para para validar assim, mas não não obrigatório, tá? Mas o Vinicius falou:

  
  

### **00:44:52**

  

**Renan Santos:** "Cai, mas vale a pena". Então acho que talvez vale levar lá, até porque a comunicação é mais fácil, tá? Pelo slack,

**Mariana Munari:** Uhum.

**Renan Santos:** ele é mais rápido do que ficar conversando pelos comentários do do ticket lá.

**Mariana Munari:** Beleza. Vou mandar lá. Então, acho que de relevante foi isso. Eu não cheguei a atuar nessa tarefa do banco e como eu comentei também não avancei muito naquela da do OTP.

**Renan Santos:** Tranquilo.

**Mariana Munari:** Aí eu tô tentando me pode

**Renan Santos:** Acho que é preocupado. Ah, não,

**Mariana Munari:** falar.

**Renan Santos:** foi mal. Eu falei para de você que tá meio travando. Até vi o Renato fazendo achei que era.

**Mariana Munari:** É, minha internet tá ruim.

**Renan Santos:** Mas eh não, mas deu para entender assim. Você vai comentar que se tiver alguma dúvida sobre prioridade daí avisa, tá?

**Mariana Munari:** Угу.

**Renan Santos:** Porque às vezes surge alguma coisa, quando você tá trocando uma tesca ali, já surge uma outra lá na no na nock, aí a gente verifica porque realmente é ruim você tá com uma tesque rodando, mas né, tipo ah, para jogar apanhar, desenvolver e e ficar tipo posto de mar voltar para deck e vai deixando de lado, tá?

  
  

### **00:45:51**

  

**Renan Santos:** Mas vai, vai tentando entender ali sempre o que que é mais prioritário, o que que é mais importante. Talvez um alerta seja mais importante daqueles lá que a gente vê que tem ação manual, eh, vale a pena focar ali, enquanto essas tesques ali que a gente tá com tesque ficando de lado. Só que se a tesque for algo muito crítico, às vezes vale deixar de lado um pouquinho slack e focar nela até finalizar, sabe? Então, se você tiver alguma dúvida ali sobre o que priorizar nesses casos, traz pra gente ali que a gente vai tentando ajudar com priorização.

**Mariana Munari:** Beleza. Так.

**Renan Santos:** Boa,

**Marcelo Rodrigues (Marcelinho):** Acho que a gente vai precisar dar uma ajuda pra Mari, viu?

**Renan Santos:** galera.

**Marcelo Rodrigues (Marcelinho):** Desse negócio da migração do É só trocar só trocar a família do banco de dados. É simples. O problema é que eu acho que tá em terraform ainda no application porque eu abri lá o DLC e não tem nenhuma DLC de PG, só tem uma lá dev.

**Renan Santos:** Se for terraform,

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** o que o que muda é que a gente tem que abrir aquele outra tesque lá no terraform do lápis para poder atualizar, né?

  
  

### **00:46:48**

  

**Renan Santos:** ou você tá pensando,

**Marcelo Rodrigues (Marcelinho):** nem sei como faz, na verdade.

**Gustavo Bertolino:** É, eu acho que deveria envolver devotes aí,

**Marcelo Rodrigues (Marcelinho):** Vamos ter que ver com o time de Devops.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** não é?

**Marcelo Rodrigues (Marcelinho):** a gente vai ter que envolver o time de Devops para ver como é que faz essa parada aí.

**Gustavo Bertolino:** Eu acho que não é uma coisa que a gente tem que fazer assim meio que sozinho,

**Marcelo Rodrigues (Marcelinho):** É, não, não tem nem como.

**Gustavo Bertolino:** não.

**Marcelo Rodrigues (Marcelinho):** Ele não tem como fazer sozinho porque não tem. Acho que o repositor de terraform já foi até arquivado.

**Renan Santos:** Você

**Marcelo Rodrigues (Marcelinho):** Eles devem ter migrado lá

**Gustavo Bertolino:** É, eu acho que assim, a gente leva necessidade para eles,

**Marcelo Rodrigues (Marcelinho):** para

**Gustavo Bertolino:** eles de eles têm que dar uma ferramental, um problema uma solução ali, né? Acho que não é da nossa alçada ficar arrumando solução assim.

**Marcelo Rodrigues (Marcelinho):** É verdade,

**Renan Santos:** acha que dá para tratar assim que isso no canal G mesmo?

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:47:26**

  

**Marcelo Rodrigues (Marcelinho):** É, abri um ticket, né? É, acho que abriu um ticket lá só para eles, né?

**Renan Santos:** Mas é o ticket já ticket para que assim que que eu peço para eles lá, por

**Marcelo Rodrigues (Marcelinho):** Para a gente precisa migrar pra família nova e aí precisa entender se isso daí que que precisa.

**Renan Santos:** exemplo,

**Marcelo Rodrigues (Marcelinho):** A gente precisa primeiro mover para lá para depois migrar. Como que é?

**Renan Santos:** tá? Quer falar primeiro ou

**Marcelo Rodrigues (Marcelinho):** Mover para dentro do

**Renato Filippelli:** É,

**Renan Santos:** não?

**Renato Filippelli:** eu acho que talvez seja interessante eu ou Marcelinho,

**Marcelo Rodrigues (Marcelinho):** LC.

**Renato Filippelli:** puxar esse aí, porque tem muita coisa cross e e Tem muita indefinição. Acho que não é uma atividade muito trivial para sniper não. Então a gente tem gira para isso. Talvez eu consiga pegar ticket.

**Marcelo Rodrigues (Marcelinho):** É, é que é que assim, eu acho bom, tá,

**Renato Filippelli:** Eh,

**Marcelo Rodrigues (Marcelinho):** Renato, eh, ter o pessoal do time tentando puxar e a gente auxiliando para não ficar sempre independente.

**Renato Filippelli:** é que é uma vez isso, não é?

  
  

### **00:48:14**

  

**Marcelo Rodrigues (Marcelinho):** Não é uma coisa de todo mundo assim.

**Gustavo Bertolino:** É,

**Renato Filippelli:** Não é trivial.

**Gustavo Bertolino:** eu concordo com o Renato. Eu acho que não é uma coisa de sniper assim, é uma coisa muito cross mesmo, que precisa do envolvimento deles e não é uma coisa tipo de um dia pro outro assim.

**Renan Santos:** Ó,

**Marcelo Rodrigues (Marcelinho):** Não, beleza. Mas eu acho que assim,

**Renato Filippelli:** Ja.

**Renan Santos:** eu se não

**Marcelo Rodrigues (Marcelinho):** se ficar dependendo sempre de liderança, a gente não vai sair do lugar, cara.

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** Isso é uma atividade técnica,

**Gustavo Bertolino:** não de não não de liderança,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renato Filippelli:** Ja.

**Gustavo Bertolino:** mas de envolver o time devolves e uma coisa que a gente sabe que não é uma não é não é o que anda rápido,

**Renato Filippelli:** É sógestão,

**Gustavo Bertolino:** sabe?

**Renato Filippelli:** tá gente? Mas Marcelinho, o que eu acho que é esse aí é uma vez só que a gente vai executar. Depois ele entra. A ideia é entrar no esquema de DLC normal, sabe? como a Lô a Lop ficou muito fora.

  
  

### **00:48:51**

  

**Renato Filippelli:** Acho que a gente tem muita coisa para avaliar de impacto. Acho que é esse ponto que eu quis trazer aqui é um pouco mais complexo, sabe?

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Mas é que eu vejo como trabalho de formação.

**Renan Santos:** eu vou Não é,

**Marcelo Rodrigues (Marcelinho):** Desculpa.

**Renan Santos:** eu vou eu vou entrar no nesse ponto, tá? Se não tem uma restrição eh forte ali de que eu preciso de uma, sei lá, o ticket tem que ser aberto para alguém stff ou stff tem que fazer alguma coisa específica, acho que pode entrar pro sniper, tá? Considerando que o que o sniper vai fazer é abrir o ticket. Ele vai abrir o ticket, a gente vai ter o apoio de um staff,

**Marcelo Rodrigues (Marcelinho):** Да.

**Renan Santos:** ele vai abrir o ticket, vai acompanhar o ticket e o conhecimento é válido, cara. Tipo, eu, por exemplo, não sei o que que tem que ser feito. Eh, isso tem que tá registrado, cara. A gente tá lembrando agora que, pô, tem que abir para Devolps porque DevOps tem fazer tal coisa. Acho que é legal sniper pega ab ticket, depois conclui a eh porque eu posso ter um outro sistema depois que preciso fazer a mesma coisa, conclui uma documentação, por exemplo, alguma coisa.

  
  

### **00:49:43**

  

**Renan Santos:** Mas aí eu concordo, acho que é um ticket, é o sniper que puxaria com apoio do ST, tá? É, o ST apoiando ali,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** mas esse trâmite ali de abrir ticket e tal é legal que a gente saiba,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renan Santos:** cara, porque é o que o Marcelinho falou, vai um dia que tá o Marcelin não tá aí, tá de férias, Renato tá doente, como é que eu vou fazer?

**Renato Filippelli:** Nossa,

**Renan Santos:** O time tem que saber o Desculpa,

**Renato Filippelli:** tava me querendo deixar

**Renan Santos:** Renato.

**Renato Filippelli:** doente.

**Renan Santos:** Então, o Renato tá de férias, Marcelinho tando ali.

**Renato Filippelli:** Marcelinho tá de

**Renan Santos:** Mudar o exemplo. É que os dois férias é um exemplo muito real assim,

**Renato Filippelli:** férias.

**Renan Santos:** mas mas assim, é só para ser exagerado mesmo, mas pode acontecer da gente não ter vocês disponíveis. Renato tá no evento. Melhor Marc de férias Renato tá no evento lá nos Estados Unidos lá

**Renato Filippelli:** Não, beleza. Acho que acho que é mais eh esse em específico não é trivial,

**Renan Santos:** e

**Renato Filippelli:** tá gente?

  
  

### **00:50:25**

  

**Renato Filippelli:** que eu quero dizer, tipo, não tá no escopo de credit, a gente pegou um legado de low application que ele tá muito fora. Acho que é mais esse ponto que eu quis trazer aqui.

**Renan Santos:** tem jeito.

**Renato Filippelli:** Não é uma coisa que, por exemplo, auto equity lo seria diferente.

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** Já tem DLC, já seria tudo via CLitas que a gente poderia fazer aí. Tudo bem. Eu acho que poderia ser um um caminho normal, mas é como sugestão aqui. Não não tô querendo

**Renan Santos:** Não, tranquilo. Mas assim, ó, se vocês conseguirem puxar ou você o Marcelinho, a gente conseguir confirmar agora,

**Renato Filippelli:** de

**Renan Santos:** acho que OK. Aí vocês assumem a teste ali, a foca outras coisas. Se vocês tiverem na dúvida a se vai dar para puxar, porque vai ter que fazer com outras coisas, talvez é legal ela puxar e vocês só apoiam.

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** consigo puxar.

**Marcelo Rodrigues (Marcelinho):** é que assim,

**Renato Filippelli:** Preciso alinhar cross bu.

**Marcelo Rodrigues (Marcelinho):** então é,

**Renato Filippelli:** É mais respon.

  
  

### **00:51:07**

  

**Marcelo Rodrigues (Marcelinho):** é, é que aquele, o ponto que eu quis dizer assim, eh, a gente precisa eh envolver as pessoas também para aprender nele como as coisas funcionam, entendeu? Acho que faz parte de formação também. Acho que não é só essa questão de, ah, tipo, tá ocupado fazer, dá para colocar aqui, é só abrir chamado e fazer. Mas, pô, e aí o time tá aprendendo? A Mari, por exemplo, tá tá experimentando esse negócio novo e vendo, putz, olha, dificuldade, tem a dor, faz parte do aprendizado. A gente precisa dar uma empurrada também, porque isso vai trazer o quê? Uma visão de, ah, o que que é um terraform, mesmo que seja o básico, entendeu? O time que vai guiar, na verdade, é DevOps. A gente não vai fazer nada, não tem uma atuação do nosso lado, a gente não tem nem acesso. Eh, a missão é simples, é só mudar o o coiso lá dentro e transformar isso daqui para DLC, que pode ser opcional, né? Na verdade, eu acho que o ideal seria a gente tratar isso em algum momento, né?

  
  

### **00:51:59**

  

**Renan Santos:** Boa. Vamos seguir então, Mari. Continua. vai com a Tesquec ali, eh, pede apoio ali nas trades pro Marcelinho ou pro Renato,

**Marcelo Rodrigues (Marcelinho):** Nice.

**Renan Santos:** só para entender o caminho, né? Tipo, qual canal a gente, eh, qual ticket a gente abre, né? como que abre esse ticket para develop que qual é a dúvida específica que a gente quer levantar para eles ali e enfim, aí vamos semando, mas pode ir seguindo com a tesquec até até o a conclusão e qualquer dúvida que o pessoal tirar no prédi lá e e você não souber responder, envolve o Marcelinho e o

**Marcelo Rodrigues (Marcelinho):** Eu vou pegar aqui o

**Renan Santos:** Renato.

**Marcelo Rodrigues (Marcelinho):** endereço lá do onde que é o

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** ticket.

**Renan Santos:** Fechamos aqui então, galera. Acho que em relação a daily standup tá OK. Em relação ao pós talvez ainda não. O pós ainda tá tá mais extenso, mas esse é um pouquinho foi um pouco diferente mesmo, cara. Vamos vendo aí ao longo da semana porque a gente tava com muito, a gente parou aqui para fazer uma um extra mesmo para avaliar ali revisão que a gente poderia fazer um refim.

  
  

### **00:52:58**

  

**Renan Santos:** Ontem, por exemplo, a gente pulou agenda, então não pulou agenda, na verdade, a gente fez,

**Gustavo Bertolino:** Não,

**Renan Santos:** falou falou sobre outros assuntos.

**Gustavo Bertolino:** acho que fez um exemplo.

**Renan Santos:** Isso, falou sobre outros assuntos ali. Eh, acho, acho que acho que foi útil aqui, tá? sair um pouquinho mais organizado, eh, e vai ajudar aí pro pro restante do dia. Eh, mas o ideal é evitar, cara, o possivelmente a gente é exato, isso que eu comentei. Então, eu consegui ficar aqui porque a minha próxima agenda, Tati, Ronaldo, estão lá, eles conseguem me representar lá, eu pego um resumo com eles, tá? Mas eventualmente a gente pode ter uma outra agenda que não dá para pular, a gente não consegue fazer um póst com todos aqui disponíveis, mas vocês conseguem, tá? Se vocês quiserem, tipo, pesquisar, ficar, não depende e não depender de de alguém que não vai tá não vai conseguir ficar aqui, é sempre viável, tá? É aquele é aquele ponto que a gente falou, a dele é opcional. Eh, por acaso tá todo mundo aqui, porque todo mundo tá envolvido no assunto que a gente tá, mas se fosse um assunto muito eh não tão relevante para todos, poderia sair.

  
  

### **00:53:52**

  

**Renan Santos:** Então, acho que isso funcionou bem, tá? Quem precisou sair saiu, quem quis continuar continua. Então, nesse ponto tá tá tranquilo, tá? Eh, talvez num próximo rép a gente fale disso de novo.

**Gustavo Bertolino:** Eu não vou direito.

**Renan Santos:** A gente pode tentar resolver algumas coisas mais assim que, né? É isso aí, cara. Tem que ter a dele. O Renato queria toda cinc lá. A gente não ia nem se ver mais, cara. Mas isso é engraçado, cara, porque esse assunto sempre vai e vem, tá? Aproveitando que cancando um minuto, eu fecho as 11. Lá atrás tinha um cara também no de alto que ele ele era ele fazia tipo igual o Renato Renato já acostumou agora, mas o Renato nas primeiras deles que ele falava:"Não, cara, tem que resolver essa dele em 10 minutos e acabou, vamos embora trabalhar." E o cara também tinha essa pil, ele não gostava de ficar falando muito no na dele assim, tipo deles longas. Só que a liderança da época gostava, eles gostavam do contato, tipo, pô, poder conversar toda manhã, aquele primeiro assunto que a gente fica 5 minutos, 10 minutos ali falando sobre outros assuntos lá, o cara, nossa, o cara odiava assim, trazer o feedback pra gente lá, tá, pô.

  
  

### **00:54:46**

  

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** Não, não dá, cara. A gente tem que resolver e voltar a trabalhar, tá? Então, vamos sempre aliando esses conflitos aí, tá? Solta os bote para fazer dele. É a dele assim que a gente já teve, não sei se vocês já tinham lá os outros times, o Mateus, Renato e a Mari, mas a gente já fez uma dele assim que era só na sexta. Na sexta era assim, que é o que o Vini falou,

**Mateus Alcova:** Ah,

**Renan Santos:** a galera postava lá e não tinha muita

**Mateus Alcova:** acho que fazia, fazia na quarta,

**Renan Santos:** interação.

**Mateus Alcova:** eu acho, para quebrar uma semana no meio

**Renan Santos:** Boa.

**Mateus Alcova:** ali.

**Renan Santos:** Se quiserem eh como sugestão, a gente pode pensar também pro pro futuro, tá? fazer um dia assim que para pular

**Mateus Alcova:** É, cara, e deu certo, viu? na nas entreg entregas mais pegadas assim.

**Renan Santos:** dele.

**Mateus Alcova:** Eh, a gente resolveu isso por conta das entregas pegadas mesmo na época. Eh, tipo, tem na semana ali um assim que lembro que o seguir lá no trabalhador foi assim também algumas

**Renan Santos:** Boa. Então fica aí a sugestão. Se acharem que é necessário,

**Mateus Alcova:** vezes.

**Renan Santos:** a gente discute aí, vê se não muda o horário da dele algum dia, se não faz alguma cinta. Fechou. Agora tenho que ir para outra que eu tentei mesmo.

**Mateus Alcova:** Valeu,

**Gustavo Bertolino:** Valeu,

**Renato Filippelli:** Valeu,

**Gustavo Bertolino:** pessoal.

**Renan Santos:** Valeu.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Mateus Alcova:** valeu,

**Gustavo Bertolino:** Ab.

**Renan Santos:** Amanhã na dele a gente alinha aqui o cor.

**Mateus Alcova:** galera.

**Vinicius Rodrigues:** Valeu,

**Renan Santos:** Então é mais.

**Vinicius Rodrigues:** valeu.

**Mateus Alcova:** Falou.

**Vinicius Rodrigues:** M.

**Mateus Alcova:** M.

  
  

### **A transcrição foi encerrada após 00:56:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
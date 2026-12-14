# **ð Observações**  

 nov. 23, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMjNUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?usp=drive_web&tab=t.hq3gk4l9bbcz) 

  
  

### **Resumo**

Revisão de regras de férias e alinhamento de fluxos para edição de renda e UEF.  
  
**Regras de Férias Trabalhistas**  
Debate sobre limitações da legislação CLT quanto ao fracionamento e prazos de férias, contrastando com modelos de outros países e órgãos públicos.  
  
**Fluxo de Edição de Renda**  
Avaliação dos fluxos de edição de renda, exigindo recálculo automático de ofertas e encaminhamento para a mesa de crédito.  
  
**Ajustes de Prazos e Arquitetura**  
Simplificação da implementação imediata com a calculadora no atendimento comercial para cumprir o prazo estipulado de 30 de novembro.

  
  

### **Decisões**

## **Alinhada**

  - **Direcionamento obrigatório para mesa na edição de renda** Ficou acordado que toda alteração de renda acionará o motor de crédito e será derivada obrigatoriamente para a mesa.
  - **Exigência de nova seleção de proposta após alteração** Ficou definido que o fluxo exigirá uma pendência de seleção de nova oferta (proposal choice) após o recálculo decorrente de alterações.
  - **Priorização da entrega de edições por prazo** Ficou decidido focar na simplificação e entrega das edições de dados para o prazo de 30 de novembro, aceitando débito técnico e adiando alterações na macroarquitetura.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Ajustar agenda: Configurar as permissões de acesso do Renato no calendário de orquestração.
  - \[Vinicius Rodrigues\] Revisar PR: Analisar os comentários deixados por Marcelo na tarefa de edição de residência.
  - \[Vinicius Rodrigues\] Alinhar front end: Discutir com Luiz as pendências da interface de front end para a edição de renda.
  - \[Vinicius Rodrigues\] Atualizar tarefa: Informar na tarefa que o time de dados atualizou o esquema de eventos com participantes e coletores.
  - \[Marcelo Rodrigues (Marcelinho)\] Relatar erro Harness: Enviar um relatório ao suporte técnico do Harness sobre falhas recorrentes na abertura de PRs.
  - \[Mariana Munari\] Revisar trabalho do Luiz: Analisar as tarefas e os PRs de front end desenvolvidos pelo colaborador Luiz.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar Air Factory: Analisar as solicitações de merge pendentes da equipe de Air Factory.
  - \[Marcelo Rodrigues (Marcelinho)\] Testar exclusão proposta: Validar se a exclusão da oferta selecionada na plataforma LAP é possível tecnicamente via PATCH.
  - \[Ronaldo Dias\] Alinhar com Tati: Validar com a Tati a estratégia de fluxo e o tratamento de exceções para casos de troca de UEF.
  - \[O grupo\] Implementar escolha oferta: Desenvolver a lógica de sistema para que a alteração da UEF obrigue o comercial a selecionar uma nova proposta.
  - \[Renan Santos\] Discutir refinamento: Discutir o fluxo completo de edição de dados na reunião de refinamento da quarta-feira com Gustavo e Mateus.
  - \[Marcelo Rodrigues (Marcelinho)\] Alinhar arquitetura: Conversar com Aurélio sobre os impactos na macroarquitetura da plataforma.

  
  

### **Detalhes**

**Ajustes de Calendário e Acesso**: Tatiana Nogueira relatou dificuldades de acesso e transcrição, enquanto Renan Santos explicou que as modificações devem ser feitas na agenda do calendário de orquestration, permitindo que Tatiana Nogueira e Ronaldo Dias façam os ajustes necessários. Ronaldo Dias comentou sobre o retorno de Mat e G, previsto para o dia seguinte, gerando alinhamento sobre os dias de férias.

-----

**Discussão sobre Regras de Férias Trabalhistas**: Ronaldo Dias, Renan Santos e Vinicius Rodrigues debateram as limitações da legislação CLT quanto ao fracionamento e prazos de férias, contrastando com modelos de outros países e órgãos públicos onde há contagem apenas em dias úteis ou maior flexibilidade de escolha ([00:00:48](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.iebal8dxwsa0)). Ronaldo Dias ponderou que a flexibilidade total pode expor colaboradores a práticas abusivas em empresas sem o devido cuidado interno, enquanto Renan Santos mencionou que as férias coletivas em dezembro também geram impactos operacionais ([00:01:38](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.lc0woh12vs5)).

-----

**Status da Cadeia de Edição de Residência e Endpoints**: Vinicius Rodrigues informou que a cadeia de edição de residência está funcional após testes e que aguarda apenas os ajustes apontados por Marcelo Rodrigues (Marcelinho) para subir para produção ([00:03:38](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.4ykl9mmvjj7i)). Vinicius Rodrigues também mencionou a necessidade de tratar regras de escrita nos endpoints da mesa e atualizar uma tarefa sobre o retorno de participantes e coletores ajustado pelo time de dez ([00:04:36](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.9mpfnreddwxe)).

-----

**Problemas com a Ferramenta Harnes e Mudanças no Orquestrador**: Marcelo Rodrigues (Marcelinho) relatou instabilidades na ferramenta Harnes ao abrir PRs e informou que está testando stacks para depreciar o uso do register no orquestrador e adotar o workflow com get version nativo para resolver problemas de tempo de processamento dos leads ([00:05:33](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.vju3notkuccz)). Adicionalmente, Marcelo Rodrigues (Marcelinho) corrigiu um bug de TopUp que não era reconhecido na esteira e alinhou com Vinicius Rodrigues a divisão das atividades de edição de renda ([00:06:50](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.s4gvebhmzty0)).

-----

**Integrações e Front-End no Garantidor**: Mariana Munari apresentou as tarefas em code review referentes à última parte do garantidor na hubí e integração com WhatsApp, além de detalhar a troca de placa no front-end do garantidor. Vinicius Rodrigues sugeriu que Mariana Munari assumisse a revisão dos PRs do front-end do Luiz, otimizando o foco da equipe ([00:07:47](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.ao20x0qmpf7m)).

-----

**Contexto e Objetivos da Edição de Renda**: Ronaldo Dias retomou a discussão sobre os dois fluxos de edição de renda conversados com o time de crédito na quinta-feira, destacando o fluxo menor focado na análise de renda como um ganho rápido ([00:08:48](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.8gjrfwikwan4)). Renan Santos questionou o impacto do campo de renda confirmada na calculadora, ao que Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues esclareceram que a calculadora atualmente ignora esse campo e que há necessidade de revisar a precedência no proposal ([00:09:58](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.7ptwflh0ow06)).

-----

**Necessidade de Recálculo e Direcionamento para a Mesa de Crédito**: A equipe debateu se a edição de renda exigiria um recálculo automático de ofertas ou o retorno para a análise de crédito manual ([00:11:40](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.vxcrb3jkc8z)). Vinicius Rodrigues, Ronaldo Dias e Marcelo Rodrigues (Marcelinho) argumentaram que, devido a mudanças no perfil de risco e limitadores de política, a alteração de renda obrigatoriamente precisa passar pelo motor de crédito e ser derivada para a mesa, especialmente quando há aprovações manuais anteriores que impedem aprovações automáticas sequenciais ([00:13:27](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.oc1oufiiegax)).

-----

**Estruturação do Workflow para Casos de Edição de Renda**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) explicaram que o workflow será construído com uma cadeia separada dedicada a edições, contendo motor e mesa integrados para garantir a atualização do cluster de risco e controle de tentativas ([00:15:07](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.5dphswhi7ekx)). Tatiana Nogueira ponderou que passar pela política seria ideal para aliviar o volume de trabalho da mesa ([00:15:48](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.ugssn7zfh5a7)).

-----

**Definição de Etapas e Tratamento de Pendências na Esteira**: A equipe discutiu como o proposal plan calcula o valor máximo liberado sem passar pela mesa de limites e se a isenção de comprovante de renda deve rodar novamente ([00:18:07](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.op8zfskpuvw1)). Marcelo Rodrigues (Marcelinho) e Renan Santos apontaram complexidades decorrentes de edições livres no meio da esteira, avaliando se a aprovação de tarefas deve reabrir a cadeia de edição de renda ou gerar pendências de controle ([00:19:37](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.9ytz5x188cej)).

-----

**Sequenciamento do Orquestrador e Novas Steps**: Renan Santos, Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues mapearam a ordem de execução no orquestrador para a edição de renda, compreendendo o fluxo de motor, mesa, proposal plan, limit e seleção de oferta ([00:21:45](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.mh0xcdqsclre)). Marcelo Rodrigues (Marcelinho) confirmou que a step limit já está integrada no A, enquanto Renan Santos pontuou a necessidade de reabrir a seleção de ofertas após o recálculo ([00:22:28](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.udbf06j03t28)).

-----

**Tratamento da Seleção de Ofertas e Interação Comercial**: A equipe debateu como o cliente ou o comercial deve lidar com a nova seleção de oferta após o recálculo de renda, visto que alterações de taxas e parcelas podem impactar a percepção do usuário ([00:23:44](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.heaor4ki5rzr)). Renan Santos sugeriu o uso de uma tarefa de oferta pendente para evitar que o lead avance sem escolher uma nova condição válida, enquanto Marcelo Rodrigues (Marcelinho) confirmou que o comercial pode concluir o processo se houver atendimento ativo ([00:26:12](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.how70cj9b8j4)).

-----

**Revisão do Escopo e Viabilidade do Quick Win de Renda**: Ronaldo Dias manifestou preocupação com o aumento de complexidade do que inicialmente era considerado um ganho rápido, envolvendo escolhas de ofertas, recálculos e geração de contratos ([00:28:38](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.5fdlyhb3b6on)). Renan Santos e Vinicius Rodrigues debateram se a solução deve ser entregue em fases, integrando a tratativa completa de reabertura de cadeia e isenções ([00:29:23](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.oksif3b3b5h7)).

-----

**Análise de UEF e Reflexos no Valor Líquido e Bruto**: Ronaldo Dias comparou o cenário de edição de renda com o recálculo de ofertas por alteração de UEF ([00:31:32](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.1d5xvysfk4kg)). Vinicius Rodrigues e Renan Santos explicaram que a mudança de estado altera as taxas do Detran e afeta diretamente o valor líquido liberado ao cliente devido ao teto do valor total financiado ([00:32:34](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.hvosk4v125ju)). Vinicius Rodrigues detalhou as distinções entre a UF de licenciamento e a UF de emplacamento ([00:36:12](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.v4dt1fsv8o66)).

-----

**Validação Prática dos Impactos de Taxas de Detran via Simulador**: Vinicius Rodrigues realizou uma simulação ao vivo na calculadora para demonstrar que, ao alterar o estado de Minas Gerais para Tocantins com taxa adicional de R$ 393, o valor líquido liberado ao cliente diminui de R$ 74.462 para R$ 74.132, mantendo o total financiado no teto permitido ([00:43:22](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.wp5hksipbuet)). Ronaldo Dias e Renan Santos discutiram alternativas de fallback entre o uso de simple plan e maxized para lidar com esses ajustes de precificação ([00:41:33](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.mvitohmb3c7g)) ([00:46:06](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.nlkc6jjmhjt7)).

-----

**Estratégia de Resolução para Alterações de UEF e Renda**: A equipe avaliou se deve automatizar a escolha da oferta ou exigir a intervenção do comercial por meio de pendências, visando evitar falhas na esteira antiga ([00:47:05](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.ju04lx4ty47s)). Renan Santos sugeriu remover a condição selecionada na LAP e exigir a conclusão da step de sales contact para forçar a nova seleção de oferta ([00:49:59](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.mzso6cosgijm)) ([00:51:50](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.4qh0ftbf8b4m)). Ao final, Vinicius Rodrigues e Ronaldo Dias confirmaram que a edição de UEF ocorre estritamente dentro do contexto de decisões assistidas e sales contact backoffice ([00:53:15](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.qniuqsafju7y)).

-----

**Fluxo de Edição de Dados e Escolha de Ofertas**: Renan Santos e Marcelo Rodrigues (Marcelinho) debateram a necessidade de abrir uma nova etapa no fluxo sempre que houver alteração de campos específicos como o F e a escolha da oferta. Vinicius Rodrigues sugeriu incluir um bloco na aba de edição para exibir uma prévia da calculadora, assegurando que a equipe comercial selecione obrigatoriamente outra oferta antes de prosseguir ([00:57:17](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.k4u7kjqqrm7i)). Marcelo Rodrigues (Marcelinho) apontou a complexidade de travar edições após a aprovação no customer, limitando modificações à formalização, a menos que etapas específicas sejam estruturadas ([00:58:50](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.btxetg6rhmru)). A equipe confirmou que o uso de DIFF foi abandonado em novas evoluções, adotando o conceito de steps para cada alteração realizada por persona ([01:00:27](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.7z1pj27pw9fk)).

-----

**Centralização de Tarefas e Regras de Reabertura Comercial**: Renan Santos defendeu que as telas de edição sejam centralizadas no backoffice ou em listas de tarefas, eliminando a tarefa legada de decisão assistida do comercial para evitar fontes duplicadas de acompanhamento ([01:01:13](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.30m8xe13mnmd)). Marcelo Rodrigues (Marcelinho) destacou a dificuldade operacional quando clientes entram em contato para alterar dados após o avanço do fluxo ([01:01:57](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.7u919xc0j7s6)). Como alternativa, a equipe avaliou a implementação de um botão de reabertura para o comercial efetuar edições e concluir o processo gerando uma nova step. No entanto, Vinicius Rodrigues ponderou que essa abordagem enviaria um sinal de atualização ao orquestrador de forma idêntica à edição avulsa, exigindo maior refinamento do fluxo ([01:02:32](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.pdjvinnjojbc)).

-----

**Alinhamento de Prazos, Arquitetura e Próximos Passos para o Refinamento**: Renan Santos remeteu a discussão detalhada do fluxo de edição para a reunião de refinamento (refin) reagendada para quarta-feira, com a participação de Gustavo e Mateus ([01:03:10](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.s4hihy3jeycg)). Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram se as regras deveriam ser centralizadas em um mecanismo de plataforma (como LAP Product e BFF), embora o modelo ideal exigisse validação com Aurélio ([01:03:48](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.z2x492r4twif)). Vinicius Rodrigues lembrou que existe um compromisso de entrega de todas as edições acordado por Ronaldo com a gestão superior para o dia 30 de novembro ([01:05:09](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.bezcu88k2w5r)). Diante da restrição temporal, Marcelo Rodrigues (Marcelinho) e Renan Santos decidiram simplificar a implementação imediata com a calculadora no atendimento comercial, aceitando assumir débito técnico temporário para cumprir o prazo estipulado ([01:05:50](https://docs.google.com/document/d/1oekI3EcN47l37U87etyaXJFcA4jJF2Vz_LQBtyHBZpU/edit?ouid=108913238464406425154#heading=h.35rayugswwy1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=a3_1VOQO7Y1KhkIGh224DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 23, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** entrar.

**Vinicius Rodrigues:** He.

**Renan Santos:** Então,

**Tatiana Nogueira:** E aí eu pego a Já pus para

**Renan Santos:** putz, eu vou até aproveitar aí. Eh, não, depois eu faço aqui, mas tem como,

**Tatiana Nogueira:** transcrever,

**Renan Santos:** é, tem como vocês alterarem também, tá?

**Tatiana Nogueira:** então tentei,

**Renan Santos:** Depois eu mostro ali.

**Tatiana Nogueira:** eu não consegui, mas tá bom. Yeah.

**Marcelo Rodrigues (Marcelinho):** E aí,

**Renan Santos:** Esse vai ser bom.

**Marcelo Rodrigues (Marcelinho):** vendi? Volta.

**Renan Santos:** Boa. Valeu. Eh, tem duas agendinhas lá, Tati. Tem uma agenda que é a tua, pessoal, e tem uma outra que é do calendário de orquestration. Se alterar nessa do calendário, você consegue fazer a modificação, tá? Você e o Ronaldo consegue alterar de orchestration. Ronaldo consegue alterar. Vocês dois consegu alterar também e o de Ronaldo consegue alterar. Eu coloquei o o Renato lá, acho. Mas eu ajusto aqui agora.

**Ronaldo Dias:** Boa, boa. Eu tava meio bugado que eu achei que o o Mat e o G voltavam hoje.

  
  

### **00:00:48**

  

**Ronaldo Dias:** Eles voltam amanhã, né? os dias quebrados de férias ali, o acabou não voltando na segunda, volta na para voltar na terça.

**Renan Santos:** Isso é que essas regrinhas chata, né, cara, de CLT, tipo, você não pode tirar depois da quinta, tem seus dias certo, o recorde dia específico, né, acaba fazendo essas quebras estrela.

**Ronaldo Dias:** Tavam tentando subir um projeto de lei aí, mas acho que não passa nem a pau de férias contar só dia útil aí.

**Renan Santos:** B,

**Ronaldo Dias:** É isso pra empresa não é bom.

**Renan Santos:** né?

**Ronaldo Dias:** Para nós é bom,

**Renan Santos:** Exato.

**Ronaldo Dias:** né?

**Renan Santos:** Ia ser bom pr Mas acontece

**Ronaldo Dias:** Colabrador é bom.

**Renan Santos:** com Não,

**Vinicius Rodrigues:** Minha esposa trabalha na na desculpa de falar Renato i comentar que minha esposa trabalha na

**Renan Santos:** não. Tranquilo. Pode falar.

**Vinicius Rodrigues:** prefeitura e lá é assim só conta dia útil então dá mais de um mês,

**Ronaldo Dias:** Caraca,

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** aí é bom,

**Renan Santos:** Eu ia falar que Europa eu acho que o pessoal tem o esquema de,

  
  

### **00:01:38**

  

**Ronaldo Dias:** hein?

**Renan Santos:** eu não sei se PJ aqui também, né? esquema de você escolher o dia, né? Você além de poder, além de não contar final de semana, você consegue pegar dia picado, tipo, ó, eu quero tirar dois dias de férias, tira só dois e no feriado, eu quero tirar férias do feriado, tipo, você vai usando os dias de férias como quer, sabe? Não tem essas regras de volume ali, mas imagina que, bom, não sei, cara, não sei se para empresa é pior nesse caso, porque é alinhamento, né? É,

**Ronaldo Dias:** Eh,

**Renan Santos:** seria mais ou menos nosso padrão de trabalho aqui que a gente fala,

**Ronaldo Dias:** o dia

**Renan Santos:** pô, sexta-feira precisar, beleza, a gente se organiza, sabe? Acho que depende muito do filme.

**Ronaldo Dias:** pingado ele é problemático pro colaborador, porque trabalhamos empresas que tão tem um cuidado com com o funcionário, mas tem lugar que não tem. E aí pode fazer a pessoa usar o dia de férias no dia mais perverso possível,

**Renan Santos:** Forçar,

**Ronaldo Dias:** pingadinho. Tipo, você vai pegar um dia, você não pega, você não pega mais de um dia de férias, sabe?

  
  

### **00:02:31**

  

**Renan Santos:** tá? Mas é que se eu não me engano é a pessoa que decide aqui não, né? Aqui no Brasil tem, por mais que a gente escolha,

**Ronaldo Dias:** É um combinado,

**Renan Santos:** é um combinado,

**Ronaldo Dias:** né?

**Renan Santos:** mas a na por lei é empresa que decide, né? Tanto que tem aquelas férias que eu acho horrível, que é forçar a pessoa a fechar em dezembro. Você tem que tirar 15 dias de férias de tal data porque vou fechar a empresa,

**Ronaldo Dias:** coletiva.

**Renan Santos:** férias coletivas ruim, né?

**Ronaldo Dias:** Eu já peguei coletivas que que era me liquidado quase.

**Renan Santos:** Aí é bom.

**Ronaldo Dias:** Aí é bom que é umas férias adicionais aí. É bom, mas eram curtinhas as coletivas,

**Renan Santos:** Não t essa s aqui.

**Ronaldo Dias:** mas foi há muitos anos atrás. Sindicatos metalúrgicos é forte, né? O sindicato não segue as regali aí. Mas vamos lá, gente.

**Vinicius Rodrigues:** Beleza, então vamos pro board. Eh, tá. Vamos lá. Não tá em C de Ah, essa aqui, eh, o Marcelinho deixou alguns comentários ali no PR, eh, vou dar uma olhadinha, mas é referente ali a à cadeia de edição de residência.

  
  

### **00:03:38**

  

**Vinicius Rodrigues:** Na prática tá funcionando, tá? Testei bem. A gente agora só fazer os ajustes que o Marcelin com ali e já dá para subir. E aí logo pr aí a gente combina em que momento liga pra produção. Tenho que alinhar ali como ficou a parte da do front end, tá? Que o Luiz pegou. Eh, em paralelo, eu tô fazendo aqui a parte do workflow para edição de renda, que foi aquilo que a gente conversou ali no na sexta. Eh, confesso que eu acho que eu fiquei com um pouco de dúvida de qual foi a solução que a gente saiu da reunião. Eh, não sei se é ficou confuso ali no final, se é o Kick Win. Até tentei conversar com Marcelinho, mas a gente achou mais prudente fazer outro, alinhar isso rapidamente, tá? Só pra gente não, só para não ficar com dúvida. Eh, mas eu ten um desenho macro aqui, independente do ponto que a gente for atacar. Beleza? Essas duas aqui eu vou essa aqui, cara, na verdade eu tenho que tirar ela da da frente.

  
  

### **00:04:36**

  

**Vinicius Rodrigues:** Ela ela é referente a crédito, que as são as regras de escrita nos end points ali da mesa. Tenho que ver que que eu faço com ela, se eu vou dar continuidade ou não. E essa aqui o bloqueio sumiu. Eu só vou atualizar a tesc aqui com eh só dizer só esclarecendo ali que o time de 10 já atualizou o esquema dos eventos e agora já traz no retorno ali os participantes e os collectors.

**Ronaldo Dias:** Boa.

**Vinicius Rodrigues:** Beleza?

**Ronaldo Dias:** No pós dele a gente discute um pouquinho ali, mas eu tinha na minha cabeça, tá? Que a gente faria primeiro o quick win, que é aquele na análise de renda.

**Vinicius Rodrigues:** Boa. É,

**Ronaldo Dias:** E a gente pode bater certinho se só eu fiquei com esse entendimento e se entendemos o

**Vinicius Rodrigues:** é. Não, acho que é

**Ronaldo Dias:** exatamente o o que que a gente acabou discutindo muito mais o outro, né?

**Vinicius Rodrigues:** não. Boa, fechou. A gente pode falar rapidamente no fim, mas acho que o Marcelinho também tinha entendido que era isso.

  
  

### **00:05:33**

  

**Vinicius Rodrigues:** Boa do Luís. Vou dar uma olhadinha então, tá? depois a dele entender como tá sper dele aqui. Vai lá, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Eh, bom, vamos lá. Eh, ainda tô, eu tô apanhando um pouco ali com o Harnes, ele fez uma, eu não sei, vira e mexe às vezes dá uns probleminhas, tal. Vou até mandar um repórter lá pro pessoal lá que do nada às vezes ele dá não consegue fazer eh abrir PR. Aí tem que ficar aqui, não passa você porque fica jogando comando para eu fazer. Aí depois ele consegue, sei lá, ele tá dando umas viajadas assim, não sei se já passou por isso. Eh, me atrasou um pouquinho ali, mas eu tô tocando aquela parte do orquestrador ali de pra gente já finalizar aquelas mudanças do que a gente já viu do de como funciona o change ID. Eu já tô depreciando tal, eu tava só testando as stacks ali, tá? Pra gente já subir com esse negócio aí e depreciar. Então, parar de usar o register e a gente usa o workflow lá, get version nativo lá e aí já resolve todos os problemas que a gente já tem no fluxo ali, né, de do tempo, né, que do momento que vai processar, né, e os leads já recebem imediatamente as mudanças.

  
  

### **00:06:50**

  

**Marcelo Rodrigues (Marcelinho):** E o outro ponto eh, um bug que surgiu lá de TopAUP, não tá reconhecendo Top direito na esteira. Aí eu também tô Isso daí já tá até corrigido lá também. Vi outro probleminha do Harn ficar dando empurradinha lá, mas ele ele foi para um caminho tal, aí não gostei. Depois eu alterei esse caminho para simplificar um pouco.

**Vinicius Rodrigues:** Edição

**Marcelo Rodrigues (Marcelinho):** Aí só tô fazendo esse ajuste aí e já libero lá também para review. Toc. Isso daí são mais prioritários. Aí depois, Vin, eu queria combinar com você como é que eu toco lá, o que que a gente vai tocar de separar, né, as atividades ali do edição de endereço, já que mudou um pouco lá da nossa conversa, né? Não tem mais aquela de crédito.

**Vinicius Rodrigues:** de endereço é de renda.

**Marcelo Rodrigues (Marcelinho):** Eh, desculpa, de edição do de renda.

**Ronaldo Dias:** de renda.

**Vinicius Rodrigues:** Boa. Acho que no poo dele se a gente se a gente for prático, dá para dá para falar.

  
  

### **00:07:47**

  

**Vinicius Rodrigues:** Boa. Então, passando aqui paraa Mari.

**Mariana Munari:** Bom dia. Essas que estão em pod review é a última parte da do garantidor na hubí a tarefa da integração com WhatsApp. V, se você puder dar uma olhada depois, eu te marquei de novo lá. E aí essa que tá em desenvolvimento, eu puxei que é a troca da placa, né, do no garantidor, só que aí é só a parte do fronte, né, só para deixar ela meio que já pronta. Aí o que eu tô, o que eu consegui fazer já deixar pronto para vocês. E acho que por enquanto não tem nenhum impedimento na parte do fonte. Então acho que é isso. Segu desenvolvimento.

**Vinicius Rodrigues:** Beleza. Acho que o Mateus, Raul e Renato. Tranquilo. Eu ia fazer uma sugestão, Mari. Eh, em vez de eu parar para olhar as tescas do front Luiz, será que você podia fazer isso e entender como é que tá e e inclusive revisar os PRS?

**Mariana Munari:** S. Mhm.

**Vinicius Rodrigues:** Boa. Daí bom que tu foca no front, pô.

  
  

### **00:08:48**

  

**Vinicius Rodrigues:** Acho que do board é isso, pessoal.

**Marcelo Rodrigues (Marcelinho):** Eh, tem só o review lá do que tá pendente lá do pessoal do de Air Factory, tá? Eu vou até marcar na prédio ali, se vocês puderem dar uma olhada para adiantar, não conseguir parar para ver também.

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** Boa. Mas turma, o que que eu voltando ali no tema do de renda, eh, até para dar contexto para todo mundo, na quinta-feira a gente conversou com o pessoal de crédito e discutiu dois fluxos possíveis, né, de edição de renda. Tinha um fluxo, acho que a gente nem comentou tanto no detalhe aqui, mas era o fluxo de editar renda quando eu estou na tarefa de análise de renda, que era meio que um quick win aqui que a gente viu, porque era um fluxo bem mais simples. E tinha o outro fluxo que é esse de cima aqui, né, que a gente acabou discutindo, que era quando eu altero a renda eh via comercial, meio que a qualquer ponto ali. E aí isso desenrola uma série de processos,

  
  

### **00:09:58**

  

**Renan Santos:** M.

**Ronaldo Dias:** né? Eh, eu tinha ficado na minha cabeça, meu entendimento, pra gente focar primeiro nesse menor, porque ele já traz um ganho. O pessoal até citou: "Pô, descartei hoje dois clientes que eu eu rejeitei, na verdade, né? dois clientes que eu poderia ter aprovado se eu pudesse ter modificado a renda dele. Eh, e acabei tendenciando para refazer. Não que esse outro não seja importante também, mas esse por ser menor já temos um ganho em trazer em fazer ele mais rápido. Pode falar aí, Renan.

**Renan Santos:** Isso aí é análise de renda. Análise de renda não, desculpa, é na análise de renda mesmo ou na análise de crédito? Esse segundo baixo,

**Ronaldo Dias:** Análise de de renda.

**Vinicius Rodrigues:** Render. Ja.

**Renan Santos:** editar a renda do cliente na análise de renda.

**Ronaldo Dias:** Isso

**Renan Santos:** Mas o que que é editar renda que eles trazem ali? Porque a gente tem um campo de renda confirmada, que é onde eles colocam a renda confirmada. Isso não conta como edição, a renda confirmada?

  
  

### **00:10:53**

  

**Ronaldo Dias:** é que tem que recalcular a oferta depois disso,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Ah, tá.

**Ronaldo Dias:** Porque

**Marcelo Rodrigues (Marcelinho):** E essa questão da renda confirmada, acho que ele ignora, ele dá um top um lá, né? Inclusive, uma dúvida que eu tenho aqui, a calculadora não olha para esse renda confirmada,

**Vinicius Rodrigues:** Hoje não,

**Renan Santos:** Acho que não.

**Vinicius Rodrigues:** ó. Renda informada.

**Renan Santos:** Não sei para que que serve.

**Marcelo Rodrigues (Marcelinho):** então não serve para nada.

**Renan Santos:** Então é, não sei para que serve mesmo.

**Marcelo Rodrigues (Marcelinho):** Eu acho que a gente vai ter que revisar tudo isso daí,

**Vinicius Rodrigues:** Serve para nada.

**Renan Santos:** Pref.

**Marcelo Rodrigues (Marcelinho):** porque acho que a gente tá vacilando nesses detalhes, porque o ideal acho que seria ter essa ordem de precedência lá no, talvez no proposal.

**Vinicius Rodrigues:** E aí, como como geralmente quem atualiza a renda não consegue ver como isso reflete na proposta, eles nunca perceberam que não muda comprometimento de renda, não muda nada, né?

**Renan Santos:** Mas aí a pessoa nesse olhando pro cenário de baixo aqui, ele vai editar a renda, ele ainda não depende do outro fluxo de cima que é passar para anália é fazer a recálculo aqui

  
  

### **00:11:40**

  

**Ronaldo Dias:** Eh,

**Renan Santos:** mesmo?

**Ronaldo Dias:** a ideia era fazer o recálculo aqui mesmo.

**Renan Santos:** É que eu tenho que voltar paraa oferta igual mesmo se eu recalcular, porque isso aqui roda depois normalmente pode rodar depois do cliente selecionar uma oferta.

**Ronaldo Dias:** Isso. Mas a ideia é que o cliente ele veja isso ou na tela de revisão ou via construtor ali em algum momento. É mais um quick win, não é o ideal.

**Renan Santos:** Entendi.

**Ronaldo Dias:** A ideia não seria reabrir o o step de proposal choice?

**Renan Santos:** Tá, vai ser um recálculo automático de ofertas e tá beleza.

**Ronaldo Dias:** Isso.

**Renan Santos:** Acho que é tranquilo fazer. A gente já fez isso paraa edição de UEF na tarefa de análise de formalização. Aí só tem um problema que às vezes não dá para escolher a mesma oferta. Não sei se a gente resolveu lá já na WEF, que lá a gente mostra um erro na tela.

**Vinicius Rodrigues:** Hum.

**Renan Santos:** Eh, se a gente dar para escolher a oferta mais próxima, alguma coisa assim, né?

**Vinicius Rodrigues:** Eh, então esse é o, eu ia comentar sobre isso.

  
  

### **00:12:30**

  

**Vinicius Rodrigues:** Não, escolher a oferta mais próximo não é tão simples assim. Eh, a gente teria que pensar nesse nesse nesse nesse mecanismo de ajustar a oferta para caber ali de acordo com os novos limites, né, que inclusive renda entra como novo limite. E aí essa seria minha pergunta, como que a gente trataria esses casos de de de eh falta de oferta depois da atualização?

**Renan Santos:** Boa. Acho que então se é complexo, cara, eu não faria nessa. Faz o quiqueen só com o que funciona. O que der para fazer no automático, faz automático. Se der com descart daí, que é o que já acontece hoje, pelo que eu entendi. Até que a gente tem o completo, porque o completo vai dar para fazer, né? O completo ele refaz oferta porque o próprio consultor ali vai escolher, o próprio analista de crédito vai escolher, né?

**Ronaldo Dias:** É,

**Renan Santos:** Afer,

**Ronaldo Dias:** a gente quis fugir de jogar paraa tarefa de análise de crédito. Eu acho que se a gente não conseguir um cálculo automático, tipo um adjusted da vida, alguma coisa assim, para ele chegar em alguma condição,

  
  

### **00:13:27**

  

**Vinicius Rodrigues:** Eh

**Ronaldo Dias:** eh, talvez tenha que jogar para análise de crédito para eles poderem fazer um controle manual do que precisa ser feito.

**Marcelo Rodrigues (Marcelinho):** Eu acho que o correto é análise de crédito.

**Renan Santos:** cara, se jogar R.

**Marcelo Rodrigues (Marcelinho):** Rol, lembra que a gente falou, elas falaram que tem alteração e pode ter mudança e se atingir certo valor e não vai poder,

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** tem que ser reanalisado. Então, acho que o que é jogar lá, né?

**Vinicius Rodrigues:** Inclusive a dúvida que eu fiquei que eu tentei entender com Marcelin era justamente sobre isso. A gente no início a gente entendeu que depois que atualiza a renda tem que passar pela política, porque isso isso isso isso pode mudar o o perfil de risco e outros limitadores. Então, quando a gente foi na ideia de, pô, e se eu eh cortar caminho e ir direto pra mesa, aí surgiu essa dúvida, pô, mas política não era obrigatória? Então, a gente tá vendo que ainda é ainda vai ser obrigatório tanto a política quanto a atuação da mesa para recalcular essa oferta aí em caso de que não pudesse ser automático, né?

  
  

### **00:14:25**

  

**Renan Santos:** Tá, nesse cenário acho que nem tem muito sentido mexer então porque toda alteração de renda deveria rodar na área de crédito de novo.

**Marcelo Rodrigues (Marcelinho):** Então, uma alternativa pra gente não ter que mexer lá com motores, você não ia ter que colocar lá grezone e nossa, ia dar uma rolo, seria a gente nessa situação, mesmo que o motor falar aprovado, a gente deriva pra mesa.

**Vinicius Rodrigues:** A gente faz isso.

**Ronaldo Dias:** Exato.

**Vinicius Rodrigues:** Isso aí.

**Ronaldo Dias:** É isso que eu ia sugerir,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** É um controle.

**Ronaldo Dias:** porque eles não vão responder tão rápido para mudar isso aqui no ritmo que a gente precisa.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Mas o que que teria que mudar,

**Ronaldo Dias:** Então,

**Renan Santos:** doutor?

**Ronaldo Dias:** porque vai passar pelo motor e o motor pode aprovar.

**Renan Santos:** Mas qual que é o problema se ele aprovar dentro da regra dele? Se ele aprovar esse

**Marcelo Rodrigues (Marcelinho):** É porque se eu tiver uma aprovação manual anterior, eu não posso aprovar automaticamente na segunda.

**Renan Santos:** Ah, tá,

**Marcelo Rodrigues (Marcelinho):** Tem essa regra que a gente não implementou ainda.

  
  

### **00:15:07**

  

**Renan Santos:** tem uma regra deles, tá?

**Ronaldo Dias:** É. E aí o motor hoje não sabe lidar com isso.

**Renan Santos:** Que eles têm que fazer lá.

**Vinicius Rodrigues:** Nossa, entre outras regras,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** né? Até limite de edição de renda que o pessoal comentou,

**Marcelo Rodrigues (Marcelinho):** Várias.

**Vinicius Rodrigues:** você não pode aturar a renda múltiplas vezes e derivar pro motor,

**Renan Santos:** Quantas vezes pode editar?

**Vinicius Rodrigues:** senão o pessoal vai brincando até conseguir passar, né?

**Renan Santos:** Pô, então você já passou pelo manual,

**Vinicius Rodrigues:** Boa.

**Renan Santos:** não pode ir pro automático. Eu lembro que eles queriam que fosse pro automático, né, para não ficar caino no manual sempre, mas com limite. É isso que vocês falaram, né? Tem, sei lá, três vezes que pode rodar automático e depois cai pra mesa algo nessa lima, porque daí tem que ser implementado no motor. Isso

**Vinicius Rodrigues:** Então, a regra vai ser mais branda nesse sentido, que é se é uma edição de renda sempre deriva pra mesa

**Renan Santos:** se a gente acho que procreen facilita,

  
  

### **00:15:48**

  

**Vinicius Rodrigues:** ou

**Marcelo Rodrigues (Marcelinho):** Precisa

**Ronaldo Dias:** Sim,

**Renan Santos:** cara. Não precisa motor. Daí onde o Ronaldo colocou motor,

**Ronaldo Dias:** nesse não,

**Renan Santos:** não colocaria. E daí não depende.

**Ronaldo Dias:** mas não precisa realizar,

**Vinicius Rodrigues:** não, o motor precisa.

**Ronaldo Dias:** precisa reatualizar cluster de risco, esse tipo de coisa.

**Marcelo Rodrigues (Marcelinho):** rodar de novo. O motor precisa rodar de novo.

**Tatiana Nogueira:** É, pel desculpa,

**Marcelo Rodrigues (Marcelinho):** Aí depois a única coisa que a gente ignora o resultado e abre pra mesma.

**Tatiana Nogueira:** é, pelo que eu entendi,

**Renan Santos:** Entendi.

**Tatiana Nogueira:** hoje vai paraa mesa, mas se puder passar na política seria o ideal, né? Porque daí a gente tira mais um trabalho da mesa.

**Renan Santos:** É só fica meio ruim de gente ficar identificando, né? Não sei se é ruim, mas na minha cabeça você tem que identificar se essa vez que rodou ele já passou para um manual

**Vinicius Rodrigues:** Eh,

**Renan Santos:** antes para poder cair.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Pois é,

**Marcelo Rodrigues (Marcelinho):** vamos ter que pegar todas essas e e jogar como input lá.

  
  

### **00:16:27**

  

**Marcelo Rodrigues (Marcelinho):** Mas é que o ponto é assim, a gente não pode rodar sem o motor porque senão não rola atualização de perfil de risco, entendeu? Então, chamar o motor precisa ser chamado independente da solução.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Eu não digo na no eu digo no retorno,

**Marcelo Rodrigues (Marcelinho):** A ideia é que a gente chamaria o motor

**Renan Santos:** onde a gente decide se vai para manual ou não para criar novo step.

**Vinicius Rodrigues:** é

**Renan Santos:** Ali a gente vai ter que ver se já rodou uma manual primeiro para poder rodar manual de jogo. Вот

**Vinicius Rodrigues:** boa. Inclusive,

**Marcelo Rodrigues (Marcelinho):** não precisa.

**Vinicius Rodrigues:** é, não é, é, é, então entendi o ponto do Renan, né, é que teoricamente,

**Marcelo Rodrigues (Marcelinho):** Seria sempre manual esse, né?

**Vinicius Rodrigues:** não é porque é porque o Renan tá perguntando assim, né, quando eu rodar o motor, eu tenho que eu tenho que entender se é um cenário se é um cenário padrão da primeira da primeira vez ou é um cenário de edição que eu tenho que eu tenho sempre que derivar pra mesa.

  
  

### **00:17:09**

  

**Vinicius Rodrigues:** Mas, eh,

**Ronaldo Dias:** Eh

**Vinicius Rodrigues:** mas a gente a gente já vai construir o workflow de uma forma com a cadeia separada, que essa cadeia ela só é ela só usada para casa de edição. Aí tudo,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** tem tudo lá dentro,

**Renan Santos:** Что?

**Vinicius Rodrigues:** motor,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** mesa. Eh, a gente pensou, fez assim porque sonho. Aí depois a gente dá o histórico, tá, Renan? Mas facilita bastante aí esses casos de edição.

**Ronaldo Dias:** boa então. seria esse formato aqui, né, no alterou a renda, motor, mesa. E aí a gente tem o ajuste para usar aqui no cálculo da do proposal o renda confirmada, que foi o que a mesa feriu aqui, né?

**Vinicius Rodrigues:** É, aí é um ponto. Eh, pera, acho que eu não entendi o quando vai pro motor automaticamente, né? Primeiro passo é pro motor,

**Ronaldo Dias:** Isso pra mesa,

**Vinicius Rodrigues:** do motor cai pra mesa.

**Ronaldo Dias:** indiferente do resultado.

**Vinicius Rodrigues:** Boa mesa. Aí tem proposal plan,

  
  

### **00:18:07**

  

**Renan Santos:** Tem

**Vinicius Rodrigues:** porque é só no proposal plan que é é definido qual que é o valor máximo liberado. A mesa não faz isso, tá? A mesa define limitadores. E e aí como fica a parte ali da comprovação da e da isenção? A gente roda também.

**Renan Santos:** que rodar de novo.

**Ronaldo Dias:** Nesse caso,

**Renan Santos:** M.

**Ronaldo Dias:** essa alteração, ela não precisa de isenção e comprovação, porque em teoria o analista de crédito tá alterando porque foi o que ele conseguiu confirmar.

**Vinicius Rodrigues:** Ah, perfeito. Faz sentido.

**Ronaldo Dias:** Então ele ele olhou o documento e falou: "Ó, eu não vi 10, eu vi oito".

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** Então em oito essas são as condições que ele teria que ter, né? Aí é, esse é o fluxo que a gente tá fazendo aqui para recalcular essas condições.

**Vinicius Rodrigues:** Então, na prática,

**Renan Santos:** Aí não cai pra mesa também,

**Vinicius Rodrigues:** a renda cai para

**Renan Santos:** né? Não cai pra mesa de novo, né? não vai rodar nem a isenção, ele vai ser isento de comprovante de renda automaticamente.

  
  

### **00:18:59**

  

**Renan Santos:** Seria algo assim,

**Ronaldo Dias:** Na verdade, não, né? Ele mandou, nesse caso aqui, ele mandou,

**Renan Santos:** tá?

**Ronaldo Dias:** ele mandou um comprovante e eu vi um e eu vi um valor diferente do que ele tinha me falado lá no

**Renan Santos:** Mas essa nova Ah,

**Ronaldo Dias:** começo,

**Renan Santos:** tá. É só não rodar as step, é só não rodar as steps novas ali.

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** não, mas esse pão do Reno é importante, né? Porque em algum momento a gente a gente tem que dar o check na step de de renda. A gente vai dar o check depois na na em que momento

**Renan Santos:** Ela vai estar com o check aí, né?

**Ronaldo Dias:** É, ele, a pessoa vai alterar a renda e vai aprovar e aí ele vai seguir pro pro

**Vinicius Rodrigues:** vai aprovar. Ah,

**Ronaldo Dias:** fluxo.

**Vinicius Rodrigues:** entendi,

**Marcelo Rodrigues (Marcelinho):** Então é que isso que é complicado,

**Ronaldo Dias:** Meu entendimento?

**Marcelo Rodrigues (Marcelinho):** né? A depende de quem alto, eu ten um comportamento diferente.

**Vinicius Rodrigues:** cara.

  
  

### **00:19:37**

  

**Marcelo Rodrigues (Marcelinho):** A gente não previa isso em STV.

**Vinicius Rodrigues:** É verdade.

**Renan Santos:** Não é nem quem altera,

**Marcelo Rodrigues (Marcelinho):** Isso é um problema.

**Vinicius Rodrigues:** Como que a gente é?

**Renan Santos:** né? Depende de onde altera nesse caso, porque o comercial pode alterar a renda, aí é um comportamento e aqui é o time de crédito alterando a renda e é o segundo comportamento, né?

**Marcelo Rodrigues (Marcelinho):** Isso é,

**Renan Santos:** A diferença do time de crédito é que é uma tarefa mais específica,

**Marcelo Rodrigues (Marcelinho):** então depende do time. É,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** exato. O que tá ferrando é que assim, desde o início lá, toda a estrutura que a gente combinou lá, não tava previsto que ia ter uma edição a lavonte aí no meio da esteira. Isso que tá quebrando tudo.

**Vinicius Rodrigues:** Sim, mas nesse caso aqui, eh, quando aprovar a tarefa, a gente tem que entender se vai seguir o fluxo padrão ou se vai reabrir a cadeia de renda, correto? E aí o critério pra gente fazer isso é ent é ver se a gente chegou, se recebeu o sinal de edição, correto?

  
  

### **00:20:21**

  

**Vinicius Rodrigues:** Se tiver se tiver o dado sujo, a gente Opa, pera aí, ele aprovou, mas eu tenho que eu tenho que dar check na tarefa, tá? OK. Mas eu tenho que reabrir a cadeia de de renda, de edição de renda,

**Renan Santos:** Mas,

**Vinicius Rodrigues:** correto?

**Renan Santos:** mas é isso,

**Ronaldo Dias:** E se for e se for uma pendência às invés da usar aprovação,

**Renan Santos:** é isso que eu ia falar.

**Ronaldo Dias:** se a gente for usar uma pendência, não é mais simples de controlar.

**Renan Santos:** É estranho a aprovação gerar uma gerar uma um retrabalho, porque que vai ficar meio confuso assim, tipo, aprovou, mas não aprovou.

**Marcelo Rodrigues (Marcelinho):** Mas masa, tá? a gente já tá com produção assim, por exemplo, se formalização foi lá e editou um valor, por exemplo, endereço ou e-mail, tem que rodar de novo no customer,

**Renan Santos:** Mas a gente aprova a tarefa.

**Marcelo Rodrigues (Marcelinho):** mas não não volta Yeah.

**Renan Santos:** F.

**Marcelo Rodrigues (Marcelinho):** para ele mesmo,

**Renan Santos:** Ah, entendi. F.

**Marcelo Rodrigues (Marcelinho):** ele reabre no customer.

**Renan Santos:** Tá,

  
  

### **00:21:01**

  

**Marcelo Rodrigues (Marcelinho):** Então, às vezes tem uma tarefa que pode ser reaberta por causa de uma ação da de uma analista de formalização, inclusive.

**Renan Santos:** tá, foi aprovado. Mas é que é, tá certo, porque nesse caso não volta aqui é igual. Então, faz sentido que ele vai voltar para cá,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Certo?

**Renan Santos:** Só que ele não vai voltar para cá, mas ele pode cair ainda no motor, pode cair no proposal, na mesa de novo, depois ele pode ser descartado.

**Marcelo Rodrigues (Marcelinho):** Então, mas o que que a gente tem feito, tá? A gente tem bloqueado as tarefas. Então, por exemplo, ah, tá rolando a análise de formalização agora comercial, você não consegue mais editar lá naquela sua tela, a gente trava a tela, aí simplifica, porque aí qualquer edição ali a gente já sabe que é controlada, que é só do time de tá atuando mesmo. E ali a gente faz só a reabertura parcial do que aquele time impactaria e não a completa do comercial, né?

**Vinicius Rodrigues:** Так.

  
  

### **00:21:45**

  

**Renan Santos:** Bom, então acho que funciona. O fluxo é análise de renda a prova. Como tem alteração de dados? O orquestrador vai entender que tem que rodar o motor de novo. Depois o motor vai rodar. É que mesa é antes do proposal plan, né? Só só para confirmar. É, vai rodar mesa depois da mesa propos plano,

**Vinicius Rodrigues:** Isso

**Renan Santos:** motor mesa propos plano. E dali paraa frente você eh como foi?

**Marcelo Rodrigues (Marcelinho):** Não é prop antes,

**Renan Santos:** É isso.

**Vinicius Rodrigues:** não é,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Não,

**Vinicius Rodrigues:** então é que tem dois propos plan agora tem nesse ponto,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** tem um propos tem o pré-mesa e o proposalop que é onde onde é feito a escrita do valor máximo liberado. A esteira tá ficando complexa,

**Renan Santos:** boa.

**Vinicius Rodrigues:** gente.

**Marcelo Rodrigues (Marcelinho):** porque tá complexa até só para dar esse contexto,

**Vinicius Rodrigues:** Já não é mais. Eh,

**Renan Santos:** Valeu.

**Marcelo Rodrigues (Marcelinho):** René, é porque o time de crédito quer que passa todos os pra mesa.

  
  

### **00:22:28**

  

**Marcelo Rodrigues (Marcelinho):** Tem alguns que eles já sabem. Aí esse limitador de serve operação, se ele for excedido, já descarta, nem vem para mim.

**Renan Santos:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Por isso que tem esse outro.

**Renan Santos:** Aí a gente fez mais tap adicional,

**Vinicius Rodrigues:** step

**Renan Santos:** tá? Mas o nome dela na proporção pleno também não, né? Nome diferentes daí, né? Ah, tá beleza.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Depois me atualizo.

**Marcelo Rodrigues (Marcelinho):** acho que vale até a gente colocar outro nome ainda, né? Falando com é que a gente só

**Renan Santos:** Mas qual que é o nome da step? Não tem.

**Vinicius Rodrigues:** eh limit. Eita\!

**Marcelo Rodrigues (Marcelinho):** chutou assim, mas a gente não implementou ainda, né?

**Vinicius Rodrigues:** Não,

**Ronaldo Dias:** Não tá improveitado.

**Vinicius Rodrigues:** já temos já,

**Marcelo Rodrigues (Marcelinho):** Já tá. Ah,

**Vinicius Rodrigues:** já tá no A.

**Marcelo Rodrigues (Marcelinho):** já tá.

**Vinicius Rodrigues:** Mesa já tá no A.

**Renan Santos:** Ah, a Iá já trouxe para mim ali já que tem step novo limit.

  
  

### **00:22:58**

  

**Marcelo Rodrigues (Marcelinho):** Caramba,

**Renan Santos:** É que eu não sabia que era aí,

**Marcelo Rodrigues (Marcelinho):** verdade.

**Renan Santos:** mas eu já tinha visto.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Mas o nome é é limit.

**Marcelo Rodrigues (Marcelinho):** limit. Verdade. É.

**Renan Santos:** Boa. Beleza. Então vai rodar mesa de proposal plan. Eh, da depois do proposal plan não tem nada. Ah, é que daí tem que escolher a oferta de novo porque eu rodei o proposal plener. Tem que ser feita uma seleção de oferta de novo. Talvez tenha que reabrir a oferta.

**Vinicius Rodrigues:** Então, eh, é, aí que entra um ponto, a gente falou sobre isso na reunião da sexta e aí aí a gente só tava imaginando o comercial e com em contato com o cliente. É a hipóxia já é o comercial, o próprio comercial alterando calculadora,

**Renan Santos:** Mas não faz não faz diferença.

**Vinicius Rodrigues:** só que aqui

**Renan Santos:** Ainda tem que ter uma oferta aberta, né, tipo customer, né, para ele concluir daí. Não, não que tenha que ter, né?

  
  

### **00:23:44**

  

**Renan Santos:** Mas pela lógica deveria ser uma step custom que nem o comercial pode concluir,

**Vinicius Rodrigues:** é não é,

**Renan Santos:** o cliente pode concluir.

**Marcelo Rodrigues (Marcelinho):** Tak.

**Renan Santos:** Sì.

**Vinicius Rodrigues:** então é porque na primeira vez que a gente falou sobre isso tinha o papel do comercial, entendendo que precisava atualizar renda. aqui nesse Kick win, a edição acontece só em formalização. Então, não necessariamente tem um consultor comercial com aquele cliente em contato e aí se edita, c quem quem é que quem é que vai fazer esse papel de atualizar, de escolher as ofertas, né, de de mudar a oferta, que é como a gente tinha planejado inicialmente.

**Renan Santos:** Pode ser o próprio cliente. O único problema é que se ele já selecionou uma oferta antes, que é muito provável, muito provável exagero, tá? Mas é, pode acontecer.

**Ronaldo Dias:** Nesse caso,

**Renan Santos:** Eh,

**Ronaldo Dias:** nesse caso é ele já escolheu, a certeza ele enviou um comprovante de renda,

**Renan Santos:** ah, é porque depois comprovante de renda, né? É, então ele já escolheu uma oferta,

**Ronaldo Dias:** então ele já escolheu oferto.

  
  

### **00:24:29**

  

**Renan Santos:** ele tem no mínimo ele tem que saber que a oferta dele vai ser alterada ou por que foi alterada, senão vai ficar estranho pro usuário, né? Escolhi uma oferta,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renan Santos:** cheguei na minha etapa, apareceu a oferta de novo, sabe? De algum aviso tem que ter para ele para para confirmar isso.

**Vinicius Rodrigues:** quer que deriva pro comercial,

**Renan Santos:** Então, não sei, cara. Não sei se a gente se é o comercial, não sei se a tela de oferta tinha que ter uma informação a mais. Eh, não sei se ele deveria receber só uma notificação de customo,

**Vinicius Rodrigues:** tá?

**Renan Santos:** por exemplo, explicando ali, tipo, ó, tua oferta foi reprficada, alguma coisa assim, devida renda, tem que ver com crédito barra comercial aí, né? Como que a gente explica pro cliente isso, né?

**Vinicius Rodrigues:** E e é, eu acho que é agora é mais barato mandar para comercial, né,

**Ronaldo Dias:** Eh

**Renan Santos:** Sim,

**Vinicius Rodrigues:** do que do que a gente fazer todo esse trâmite aí da comunicação automática.

**Renan Santos:** concordo. Só que ainda abriria uma tarefa customer oferta, eh, deriva pro comercial, o cliente ainda poderia selecionar a oferta.

  
  

### **00:25:24**

  

**Renan Santos:** Mas eu concordo que pelo menos se o comercial chegar antes, o, o ele avisa o cliente porque fica explicado, né? Mas pode acontecer do cliente também ver lá que tem que escolher uma oferta de novo e só escolher de novo.

**Vinicius Rodrigues:** O

**Renan Santos:** É que a galera se apega a taxa, tá? Eles vão ver que a diferença. Tipo, é comum o pessoal ver a diferença, tipo, pô, olhei a tela e tava tal taxa, agora eu vi e a taxa mudou, porque é uma reprodificação, pode mudar taxa, pode mudar várias coisas.

**Vinicius Rodrigues:** Pode mudar perfil de risco.

**Marcelo Rodrigues (Marcelinho):** Mais que taxa eles olham parcela.

**Renan Santos:** É valor de parcela.

**Ronaldo Dias:** Tá, Parcelo.

**Marcelo Rodrigues (Marcelinho):** Valor da mensal. É,

**Renan Santos:** Isso tá meio talvez. Então a gente tem aqui, é que eu não sei se dá pro e-commerce, é porque se a gente não colocar uma tarefa pendente, o risco é o cliente fechar as outras tarefas e seguir sem escolher uma oferta e ficar salvo na LAP uma oferta anterior que não é da represação, sabe?

  
  

### **00:26:12**

  

**Vinicius Rodrigues:** Mas não tem problema, né?

**Ronaldo Dias:** Quando ele sai do proposal play,

**Vinicius Rodrigues:** É.

**Ronaldo Dias:** não fica marcado uma

**Renan Santos:** São duas coisas diferentes, né? Eu tenho uma salva na lap que é a o máximo, que é o max condition. E eu tenho a condição e tem a condição que é a pessoa escolheu. Então o que que eu vou fazer? O que que vai acontecer aqui? O usuário caiu na tela de oferta. Eh, ele foi aprovado em proposal plan, salvou o máximo. Ele foi na tela de oferta, selecionou oferta, salvou a oferta dele. Quando a gente refizer tudo isso aqui, o sistema vai atualizar o máximo, mas a oferta dele vai tá lá ainda, a não ser que a gente tire em algum momento, tá? removamo. Eh, talvez tem que remover porque já é uma precificação que não faz sentido e tem que adicionar uma nova. Aí quem adiciona uma nova vai ter que ser o cliente, entendeu? Ou o comercial, dá para ele colocar. O ponto é aqui, pro orquestrador saber que isso é pendente ainda, tem que ter uma tarefa de oferta pendente.

  
  

### **00:27:03**

  

**Renan Santos:** Eu colocaria, cara, como deve ser um volume baixo de usuário, putz, ah, usuário, a gente vê, cara, como é que vai ser essa reação e tal, a gente vê se o a reação do comercial a esses leads é rápida, por exemplo, e o lead não chega ali antes. Enfim, tem que ver se a pessoa vai reclamar. Eu tô só deduzindo, né, que ele vai ver a diferenças, tá? Mas acho que a gente não se preocuparia muito com isso, só colocaria ali no final que tem que ter a abertura de oferta ali, tá?

**Marcelo Rodrigues (Marcelinho):** Verdade. Até porque o comercial, se ele tiver em atendimento comercial, o comercial consegue completar para ele também. 34.

**Renan Santos:** É, mas ele, eu lembro que as regras que a gente fez lá pro comercial editar justamente era baseado em tarefas de customer abertas. Enquanto tem uma tarefa de customer aberto, o comercial pode editar. Ou quando ele tem uma tarefa dele lá, tarefa comercial, alguma coisa, ele não edita em qualquer momento, tá? Tem que ter uma custom aberta e acho que no revision lá ou revisão lá também ele consegue editar, tá?

  
  

### **00:27:57**

  

**Renan Santos:** Então, se não tiver open,

**Vinicius Rodrigues:** Passa

**Renan Santos:** nem o comercial consegue fazer edição de oferta, tá? A não ser que a gente já tenha mudado, é que eu tô falando do passado, né? Isso. Aquele esquema de tarefas que a oferta tá dentro da tarefa. Tinha uma ideia de tirar do tarefa de novo e jogar pra tela aberta. Aí eu não sei se a gente fez, tá?

**Marcelo Rodrigues (Marcelinho):** fizemos e tá aberto.

**Renan Santos:** É, não, não, não lembro. Ô, aí tem que

**Marcelo Rodrigues (Marcelinho):** Só que é a gente trava só até o final ali de noer customer, mas o noer customer aí você não pode mais mexer.

**Renan Santos:** Ah, perfeito. Mas se ele não tivesse Ah, mas ainda tem o orquestrador, cara. Tô falando pelo comercial, mas o orquestrador tem que saber também. Ainda tem uma tarefa para

**Vinicius Rodrigues:** Então, a solução São

**Marcelo Rodrigues (Marcelinho):** É, mas acho que acho que é isso mesmo que o Ren falou, tipo, bota e testa. Vamos fazer isso, senão a gente vai sair do lugar.

  
  

### **00:28:38**

  

**Vinicius Rodrigues:** e e abre oferta.

**Renan Santos:** abre a oferta no final da vida.

**Vinicius Rodrigues:** Beleza. Então fica essa pendência de escolher uma um proposal choice aí. Boa. Acho que é isso,

**Renan Santos:** É isso. Isso.

**Vinicius Rodrigues:** então.

**Renan Santos:** Isso tudo é o Pin. É o outro lado.

**Ronaldo Dias:** É,

**Renan Santos:** É.

**Ronaldo Dias:** já tô achando menos quicken agora.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Pois é.

**Ronaldo Dias:** Já tô achando menos.

**Renan Santos:** É ficar assim,

**Ronaldo Dias:** A gente tinha saído na cabeça inicial,

**Renan Santos:** ó.

**Ronaldo Dias:** a gente falou assim: "Não, a gente troca lá, recalcula e vida que segue." E o cliente vê na revisão, que não acho o fim do mundo também, tá? Eh, só que agora tem um monte de coisa no meio do caminho,

**Renan Santos:** É. cliente vê na revisão ainda não daria certo, cara,

**Ronaldo Dias:** que teria que marcar uma escolhida,

**Renan Santos:** porque teria que é a isso,

**Ronaldo Dias:** nem que seja uma mais próxima possível do que ele viu ali.

  
  

### **00:29:23**

  

**Renan Santos:** no mínimo a gente teria que fazer uma escolha por ele que daí substitui só aquela step de oferta que eu falei no final ali, só substitui isso.

**Vinicius Rodrigues:** Sì.

**Renan Santos:** O restante todo eu tenho que fazer.

**Marcelo Rodrigues (Marcelinho):** Só, só que eu acho pior, né? Porque aí ele já vai cair na geração de contrato e aí você não tem mais o que fazer. Você vai descartar o lead,

**Renan Santos:** Então, ele vê na revisão,

**Marcelo Rodrigues (Marcelinho):** você não tem opção de editar mais.

**Renan Santos:** né?

**Ronaldo Dias:** Ele consegue,

**Renan Santos:** Ele vai ver na revisão.

**Ronaldo Dias:** ele consegue ajustar na revisão.

**Marcelo Rodrigues (Marcelinho):** Isso não.

**Renan Santos:** Ele ajusta na revisão,

**Marcelo Rodrigues (Marcelinho):** Então, mas se não tivesse, se a gente escolhesse automaticamente, passasse desse step, ele ia já gerar o contrato. A gente não tem cancelamento de contrato hoje. Então é obrigatório a gente ter revisão mesmo.

**Renan Santos:** não é?

**Marcelo Rodrigues (Marcelinho):** Propos review.

**Ronaldo Dias:** Ah, não,

**Renan Santos:** Revisão obrigatória.

**Ronaldo Dias:** mas a revisão é ela é obrigatória.

  
  

### **00:29:53**

  

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** Obrigatório. Daria certo. O Acho Mas acho que tem aí entra a dificuldade de fazer escolha automática, que é o que o Vini falou. Acho que não é simples, tipo, bater no adjusted lá e pegar uma oferta da Justice, tipo

**Vinicius Rodrigues:** N é, a gente teve uma conversa com o Marcelo e e cara,

**Marcelo Rodrigues (Marcelinho):** Não dá certo. É.

**Vinicius Rodrigues:** não é tão simples assim, principalmente porque nossa esteira tá muito baseada no simple e no Max, né?

**Renan Santos:** isso aí. O olhando pro quicken a parte dele já é a solução principal lá, né? Pelo que eu entendi, é voltar paraa análise de crédito. A gente tá voltando mesmo no quicken, por mais que seja por baixo dos panos ali, né?

**Vinicius Rodrigues:** Bom ponto. É, é, é,

**Renan Santos:** Aí não sei se não vale fazer o merg.

**Vinicius Rodrigues:** eh, eu acho que esse kckwin, na verdade, ele é ele é porque tem vão ter duas formas de reagir edição, a edição de residência. Essa é a forma como quando a edição acontece na análise de renda, que a gente não precisa passar por uma coleta.

  
  

### **00:30:43**

  

**Vinicius Rodrigues:** Agora, quando a edição é feita pelo comercial, aí nessa cadeia vai ter que ter novamente a isenção e a coleta.

**Renan Santos:** M.

**Vinicius Rodrigues:** que não que não que são steps que não estão nessa nessa cadeia que a gente tá conversando aqui agora. Então acho que no fim é um kick win, mas é já é a primeira etapa da da tratativa de adição de renda, né? A segunda é essa essa segunda cadeia aí que inclui isenção e coleta.

**Renan Santos:** Mas dado todo esse processo que a gente fez, o que que tem a mais para fazer na solução completa que tava desenhada em cima ali? Tipo, tem muito mais coisas. Eu não vejo muito além disso mesmo, porque o que a gente tá fazendo já é voltar pro

**Ronaldo Dias:** Só muda, só muda que abre, pode fechar algum step que pode já tá aberto no de cima e ter que rodar a política de isenção pra coleta. ali, né? Ou não do documento.

**Renan Santos:** dizer assim,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** é que da dá para fazer em vez de queen faz em fases, né?

  
  

### **00:31:32**

  

**Renan Santos:** A gente já vai pra solução completa, mas faseada, faz uma primeira fase sem fechar step, sem é basicamente isso que a gente fez, sem fechar step, sem rodar isenção de novo. Foi isso que

**Ronaldo Dias:** Eh, mas agora pensando aqui um outro cenário, tá gente? Eu tô com vocês aqui, mas eu tô acompanhando uma trad lá no Temp Rollout Arquitetura Novos Perfis, que a Nai tava colocando a o recálculo de oferta quando tem edição de UEF, do mesmo jeito que a gente faz na tarefa de formalização. E lá eu já tinha visto em formalização alguns casos que não chega num valor e aí eles descartam e caiu no mesmo cenário aqui.

**Renan Santos:** Não é,

**Ronaldo Dias:** E aí,

**Renan Santos:** não é descarte, porque lá em formalização eles conseguem fazer a pendência pro comercial e o comercial consegue editar a oferta daí, né, que é edição de oferta, é seleção. Ele tem que selecionar uma oferta na no no na calculadora aqui.

**Ronaldo Dias:** tá?

**Renan Santos:** Seria mais ou menos a mesma coisa. Tipo, se ele editar o F, eu deveria, é que a gente tinha falado até disso, né?

  
  

### **00:32:34**

  

**Renan Santos:** Eu deveria forçar ele a escolher uma oferta também. O problema é que eu tenho que primeiro rodar a edição da UEF, finalizar ela para ela ser UF registrada para daí abrir como uma pendência a escolha de uma oferta, sabe? Como se escolher oferta, não, como não, né? Escolher oferta proposal choice. Eu deveria abrir um proposal choice automático, né? Para editar isso, a gente faz automação, a gente pega uma proposta automaticamente, mas quando dá erro, não tem que fazer Tem que o comercial selecionar uma oferta nova, sabe? Só que aí tem dois problemas, né? Tem a questão, dois problemas, não, desculpa. Esse erro da formalização, ele já é dois processos, né? Ele troca o F e tenta recalcular. Quando dá o erro,

**Ronaldo Dias:** Isso.

**Renan Santos:** ele já trocou o F. Ele só dá o erro no recálculo. Então, basta escolher a oferta. Aqui seria teria que ser algo parecido com isso, sabe? Eu troco o F, tento recalcular automático, se der erro, eu falo: "Pô, você tem que selecionar uma oferta nova, alguma coisa assim".

  
  

### **00:33:28**

  

**Ronaldo Dias:** É, eu só preciso garantir que a o consultor vai conseguir editar oferta. Porque é uma tarefa diferente, né?

**Renan Santos:** Se ele tá,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** eu não sei como ficou, né, mas se ele tá editando a UEF, se ele tá com permissão para editar o F nesse momento, ele deveria ter permissão para editar oferta também, né?

**Ronaldo Dias:** É.

**Renan Santos:** Mais ou menos mesma regra ali de antes no customer, alguma coisa assim, né?

**Vinicius Rodrigues:** Eh, eu, eu tava até tentando responder a Tati aqui, tá? antes da dele. Esse caso específico, o cliente selecionou o o a oferta que ele selecionou é o valor máximo liberado. Antes a UEF tava Minas, depois o comercial alterou para Tocantins. A a taxa do do de Tocantins é mais alta, então não tem como a gente conseguir precificar com o mesmo valor líquido e com o mesmo número de parcelas. Por isso que comercial não consegue eh recalcular. Aí é como o Renan comentou, né? É comercial, nesse cenário tem que voltar com com o cliente, falar: "Ó, a gente vai ter que pegar um valor menor porque a taxa a taxa do do do Detran desse novo estado que você nos passou é maior e a gente tem que encaixar essa taxa.

  
  

### **00:34:36**

  

**Ronaldo Dias:** Mas esse caso a gente não deveria focar no valor, tá? A gente não consegue saber o o valor bruto,

**Renan Santos:** assim não,

**Ronaldo Dias:** né? Para saber o valor,

**Renan Santos:** mas dá dá para fazer,

**Ronaldo Dias:** você tem que saber o valor líquido.

**Renan Santos:** né? É porque se ele pegou, por exemplo, o valor máximo e aí aumentou aumentou a taxa, significa que o valor máximo diminuiu, ele tem disponível. É isso, né? B Ele tem,

**Vinicius Rodrigues:** Eh, pera, vai lá,

**Renan Santos:** ele tem 50.000 disponível no qual que era o, enfim, qual que é o Paraná aqui.

**Vinicius Rodrigues:** tá.

**Renan Santos:** Aí trocou para boa.

**Vinicius Rodrigues:** Era Minas e depois foi Tocantinhos. Vai lá.

**Renan Santos:** Era Minas, daí trocou para Tocantins. Ele não tem mais 50 disponível, ele tem menos porque vai descontar desse disponível. É isso.

**Vinicius Rodrigues:** Isso a taxa desconta é porque a quando você a taxa,

**Renan Santos:** A taxa desconta do valor disponível.

**Vinicius Rodrigues:** Renan, eh, isso implica até no IOF,

**Renan Santos:** Boa.

**Vinicius Rodrigues:** então tem um efeito cascato ali.

  
  

### **00:35:20**

  

**Renan Santos:** Aí eu não tenho 50 disponível, tenho que baixar. para um valor máximo novo.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Daria para fazer isso. Tipo, ele tem ele tem 50.000 eh no em 60 parcelas, eu pego o novo valor máximo em 60 parcelas.

**Vinicius Rodrigues:** Sim. Cara,

**Renan Santos:** Se não tiver 60 parcelas,

**Vinicius Rodrigues:** é,

**Renan Santos:** que é o problema. Eu ten será que eu vou para 54?

**Vinicius Rodrigues:** é,

**Renan Santos:** Será que eu reduzo mais valor para dar 60? Tipo, aí é o problema de precificação de price, mano. M.

**Vinicius Rodrigues:** inclusive, cara, enquanto você falava, eu lembrei aí, Ronaldo, cara, a gente não tá recalculando o valor máximo liberado depois cataliza o F. Aí o valor máximo é o valor máximo liberado que a gente tem lá gravado na LAP, que é o o Max Conditions. ainda tá com a tá, ainda tá com o Detran anterior, a gente só tá tentando escolher uma nova oferta por ele. Então esse ponto que o Renan falou faz sentido, mas pra gente fazer isso, a gente tem que ter encontrado qual o valor máximo para essa com essa

  
  

### **00:36:12**

  

**Ronaldo Dias:** com essa nova,

**Vinicius Rodrigues:** nova.

**Renan Santos:** Cara,

**Vinicius Rodrigues:** Isso tá errado desde a UEF,

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** pelo jeito da UEF anterior, tá? Que agora são duas UFs, tá, Renan? é o F principal e o que começ altera é o F de licenciamento e eh

**Renan Santos:** Ah,

**Vinicius Rodrigues:** formalização formalização altera o f de emplacamento,

**Renan Santos:** não. Beleza. Ah, tem. Ah, não, agora não entendi.

**Ronaldo Dias:** Eh

**Renan Santos:** Tem duas UFs além da UF do endereço lá.

**Vinicius Rodrigues:** não o tem o f de emplacamento que é aquela que vem do birô aí aí só formalização altera.

**Renan Santos:** Certo.

**Vinicius Rodrigues:** O que comercial altera é o F de licenciamento, que é quando o é a gente trata o F divergente, que é quando o cliente, por exemplo, quer transferir o veículo para outro estado.

**Marcelo Rodrigues (Marcelinho):** É tipo UF,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** onde será licenciado o veículo, né?

**Vinicius Rodrigues:** isso aqui no B.

**Marcelo Rodrigues (Marcelinho):** Onde que vai licenciar? Onde você quer?

**Vinicius Rodrigues:** É, é, cara, mudou muito.

  
  

### **00:37:00**

  

**Vinicius Rodrigues:** Então, ah, seu carro tá em São Paulo, mas você quer transferir para Minas, que é onde você mora? Então vamos transferir. Aí a gente já precifica baseado no estado de minas, mesmo que o cliente ainda vai transferir o veículo. Inclusive tem cliente que nem transfere, tá? Eh, depois que pede um topup dá o maior a, mas tem cliente que nem transfere, mas funciona a operação funciona.

**Ronaldo Dias:** Mas

**Renan Santos:** Mas aí em asset a gente tem as duas agora.

**Vinicius Rodrigues:** Tem sempre, sempre teve, né? Eu tem uma F de licenciamento, que é um endereço de licenciamento e aquela UF padrão que que fica

**Renan Santos:** Ah, tá.

**Ronaldo Dias:** que é a de emplacamento.

**Renan Santos:** Não, mas o Mas então é o F do endereço que a gente tá mudando ali,

**Vinicius Rodrigues:** no comercial, altera o FD, o endereço. Formalização altera o FD em placacamento, que só é só imputado via birô.

**Renan Santos:** não tá certo?

**Marcelo Rodrigues (Marcelinho):** O complicado é que perdeu a semântica.

**Renan Santos:** Então,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Yeah.

  
  

### **00:37:42**

  

**Vinicius Rodrigues:** é.

**Renan Santos:** tá.

**Ronaldo Dias:** Mas galera, me perdendo aqui nos conceitos, talvez, tá? Mas vamos lá. do que eu sei, a taxa do Detran, ela afeta o valor líquido, não o valor bruto que eu tô solicitando.

**Renan Santos:** Isso é o líquido.

**Ronaldo Dias:** Então, por exemplo, se eu cheguei lá e pedi R$ 10.000 na na Creditas, se eu tô na UF de São Paulo ou na UEF de Minas, o valor que eu tô pedindo continua sendo 10.000. O que muda é que talvez em um eu receba 9200 na minha mão e no outro eu vou receber 900.

**Vinicius Rodrigues:** Beleza. É isso aí.

**Ronaldo Dias:** É isso. Então,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** nesse caso, se eu troco a o f e recalculo, eu eu sempre deveria conseguir chegar numa proposta.

**Renan Santos:** Что?

**Ronaldo Dias:** O meu valor líquido vai mudar,

**Vinicius Rodrigues:** Então é porque quando eh isso

**Marcelo Rodrigues (Marcelinho):** Não necessariamente.

**Ronaldo Dias:** mas pode ser menor,

**Marcelo Rodrigues (Marcelinho):** Gente,

**Ronaldo Dias:** mas o que eu tô pedindo, o valor solicitado deveria ser o mesmo.

**Vinicius Rodrigues:** então é é que o o o problema é a forma como a gente faz isso.

  
  

### **00:38:40**

  

**Vinicius Rodrigues:** Se você chamar o Max, de fato, você vai chamar o Max agora com o novo Detran e você vai ver que vai diminuir o valor líquido deliberado pro cliente. Só que o que a gente tenta fazer é o seguinte, a gente chama o Simple Plan falando, ó, eu quero que você faça uma nova simulação. Simple Plan, eh, simple, é o simple, né? Simple Play de novo.

**Ronaldo Dias:** Sem problema até banda agora aqui.

**Vinicius Rodrigues:** Voland. É a segunda vez que eu falo simple plan, cara. Eh, a gente chama o simple falando, ó, eu quero esse número de parcelas, eu quero esse valor. Quando ele tenta fazer, quando ele tenta simular, ele não encontra, porque agora você não tem mais aquele valor líquido liberado que eu tô, que eu tô tentando simular,

**Ronaldo Dias:** Mas aí você falou,

**Vinicius Rodrigues:** entendeu?

**Ronaldo Dias:** será que eu não deveria? Tá, é que se eu for no max, eu vou ignorar o o que o cliente tava valor

**Vinicius Rodrigues:** O valor solicitado. É,

**Ronaldo Dias:** solicitado, tá? Deveria ser um simpl mesmo, tá certo?

  
  

### **00:39:35**

  

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** não é tão é é

**Ronaldo Dias:** não é tão simples.

**Renan Santos:** É, eu tô eu tô tentando lembrar, cara, se é isso mesmo. V certeza que o Max troca com a troca do F.

**Vinicius Rodrigues:** não troca. Vai o o o Max o Max é

**Marcelo Rodrigues (Marcelinho):** Max é o máximo, né?

**Renan Santos:** Mas a o F não é só taxa, ele não é igual o bruto, ele não afeta só o bruto, porque a eu lembro que tinha um esquema que a gente falava que, sei lá, o bruto é as taxas que a gente cobra mais além do líquido disponível pro cliente. Essas taxas podem ser maiores. Que que isso afeta na prática? Afeta a parcela. Ele vai conseguir pegar o mesmo valor total, mas pagando mais caro,

**Vinicius Rodrigues:** Não,

**Renan Santos:** porque tem mais taxa envolvido.

**Vinicius Rodrigues:** não é não necessariamente.

**Renan Santos:** O L, tá?

**Vinicius Rodrigues:** você também tem o limite do valor total financiado. Então, a taxa do Então, eh, se você já tiver muito próximo desse limite, o que e você vai perceber uma diminuição no valor liberado para você, o valor líquido, porque você tem um teto no valor máximo que você pode liberar.

  
  

### **00:40:32**

  

**Vinicius Rodrigues:** Se com se com a nova taxa do Detran você supera esse limite, você vai ter que diminuir o valor líquido para conseguir eh para conseguir encaixar essa essa taxa mais alta. Esses problemas só acontecem com leads que estão lá no já já bem próximo dos limites, tá? Que é esse esse cliente Cané tá tratando. O cliente selecionou o valor máximo liberado para ele. Então, nesse nesse nessa opção é difícil encaixar essa taxa maior eh tentando eh manter o mesmo valor líquido, né?

**Ronaldo Dias:** Porque ou você aumenta o prazo para caber esse valor ou você eh se ele tiver tudo no máximo do máximo, vai ter que reduzir um pouco o valor.

**Vinicius Rodrigues:** Isso aí que tá o problema, né? Inclusive, pô, daria, por exemplo, se o cliente selecionou 54, eh, mas tem a opção de 60, daria para escolher 60. Mas a gente pode fazer isso pelo cliente, não dá, né? Não dá para trocar o número de parcelas pelo cliente sem uma comunicação.

**Ronaldo Dias:** É que ele é aí é um pouco de experiência,

**Vinicius Rodrigues:** No.

  
  

### **00:41:33**

  

**Ronaldo Dias:** não acho que não é o ideal, mas o cliente ele vai revisar no fim do processo, ele não vai assinar o contrato sem sem ver,

**Renan Santos:** É, deveria,

**Ronaldo Dias:** né?

**Renan Santos:** é, ele vai ter opção de confirmar que ele vai perceber alguma coisa,

**Ronaldo Dias:** É.

**Renan Santos:** mas se ele não perceber também, putz, ele segue eh se ele não perceber na revisão,

**Ronaldo Dias:** É porque será que não deveria?

**Renan Santos:** né?

**Ronaldo Dias:** Talvez pensando aqui,

**Renan Santos:** Eu

**Ronaldo Dias:** tá? А a gente tenta calcular o simple. Não deu porque o cliente tá no no máximo ali. a gente tentar rodar um um adjusted nesse caso ou maxed,

**Renan Santos:** o uma coisa do Max,

**Ronaldo Dias:** não sei.

**Renan Santos:** cara, se eu não me engano, o Vini pode confirmar, tá? O Max ele vai tentar a parcela 60 primeiro. Se não tiver 60 ele vai tentar 54, se não tiver 54, ele vai tentar 48. existe opção. O Max é sempre eh pela parcela mais alta, ele vai reduzindo.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Tal talvez a gente possa resumir isso de uma forma mais simples.

  
  

### **00:42:33**

  

**Renan Santos:** Eu ignoro a oferta do cliente porque eu vou acabar trocando de qualquer forma, vai trocar parcela, vai trocar valor e jogo sempre no máximo de novo, como a gente faz na oferta da estera antiga. Você tá na na tela de oferta nova é isso também. A gente mostra pro cliente sempre valor máximo, não que ele selecionou. Na antiga que o usuário pode voltar paraa tela de oferta várias vezes, por exemplo, sempre que ele volta tá o valor máximo selecionado. Ele tem que reduzir e escolher de novo, sabe? A gente a gente mostra na hub lá o que ele escolheu. Talvez ir pro máximo direto, entendeu? Se ele selecionou 24 x R$ 5.000, eu tive que trocar o F, eu vou botar máximo por 60 de novo, entendeu? E ele tem que ir na tela de revisão voltar o que ele queria inicialmente. É uma uma proposta da a gente não precisa ficar tentando chegar no valor certo do nosso lado, que acho que aí é uma questão de price, né? Que price já tem isso lá, né?

  
  

### **00:43:22**

  

**Ronaldo Dias:** É que é que o máx o máximo ele vai mudar até o valor que o cliente colocou.

**Renan Santos:** Ó, desculpa aí, eu eu deixei a rodando aqui, ó. Diz ela que afeta só o bruto, tá? O líquido que cai na conta do cliente não muda. Eh, aí eu tenho que ver porque ela escreveu monte aqui. Eu não sei da onde que ela tirou, tá? De qual conversa e tudo mais, mas eu lembro de a gente ter discutido alguma coisa assim, tá? Aí, mas eu confirmaria, não vou pela pelo que a gente conversou aqui. Ela pegou na tradonation, o Vinícius explica que o valor estado da simulação linda, mas pode ser coisa que a gente achou na época ainda e mudou,

**Ronaldo Dias:** Não é,

**Renan Santos:** tá?

**Ronaldo Dias:** o ideal era ver código mesmo e ver como ele de fato se

**Vinicius Rodrigues:** Ó,

**Ronaldo Dias:** comporta.

**Vinicius Rodrigues:** eu tenho eu tenho aqui um uma calculadora, ó. Eh, vamos simular o valor máximo para Minas. E aqui acho que até já tá, tô no tô no max aqui.

  
  

### **00:44:19**

  

**Vinicius Rodrigues:** Valor máximo liberado para ele é 74.000 462. Inclusive, quero até ver aqui qual a taxa do Detran. Eh, pô, vai ser difícil achar, hein? Mas é additional.

**Renan Santos:** Control F aí, cara.

**Vinicius Rodrigues:** Não dá,

**Renan Santos:** O nome do ER,

**Vinicius Rodrigues:** cara.

**Renan Santos:** acho que é, né?

**Vinicius Rodrigues:** Não é, é aqui, ó. Additional aqui, ó. R$ 393.

**Ronaldo Dias:** 393 Eu

**Renan Santos:** Ah, de vez

**Vinicius Rodrigues:** Então, lembra aí, lembrem que é 74.000 1 e o valor total financiado é

**Renan Santos:** manda,

**Ronaldo Dias:** não vou lembrar.

**Renan Santos:** copia.

**Ronaldo Dias:** Abre uma guia nova.

**Renan Santos:** É, não copia e manda aqui do texto só para só não com mensagem aqui.

**Ronaldo Dias:** Duplica a guia aí ou copia também. Pode ser.

**Renan Santos:** Tá fácil copiar o

**Marcelo Rodrigues (Marcelinho):** É, poi Duplicar guia aí mesmo.

**Vinicius Rodrigues:** É verdade, né?

**Renan Santos:** Mas ele vai pedir para você fazer tudo de novo.

**Marcelo Rodrigues (Marcelinho):** É só só o token.

**Renan Santos:** Acho que do cliente, né?

**Marcelo Rodrigues (Marcelinho):** É precisa colar o token.

  
  

### **00:45:07**

  

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Só

**Vinicius Rodrigues:** tô quentar fácil aqui. Tem que ser ligeiro aqui. Preciso não pegar meu token aí e sair brincando, hein?

**Ronaldo Dias:** Já memorizei, já.

**Renan Santos:** Ei, aqui aí já tá gravado aqui.

**Marcelo Rodrigues (Marcelinho):** já tô pedindo aqui,

**Renan Santos:** Tá gravado.

**Marcelo Rodrigues (Marcelinho):** ó.

**Renan Santos:** Tá gravado. Vho, já era.

**Vinicius Rodrigues:** Eh, deixa eu ver se ele tá tudo certinho aqui, tá? Eh, agora, meu Deus do céu, eu tinha pegado qual estado? Minas. Vou pegar Tocantins, que é mais alto.

**Renan Santos:** Mas os dados do cliente estão exatamente iguais, cara.

**Vinicius Rodrigues:** É o defult,

**Renan Santos:** Tá, fechou.

**Vinicius Rodrigues:** ó.

**Renan Santos:** Tá,

**Vinicius Rodrigues:** Eh, com com Minas Gerais,

**Renan Santos:** ele muda um pouquinho mesmo.

**Vinicius Rodrigues:** valor líquido liberado, 74.462. Para Tocantins, líquido liberado, 74.000. 1327 teve o total financiado segue mesmo porque ele é

**Ronaldo Dias:** Mas o total financiado segue o mesmo.

**Vinicius Rodrigues:** o teto financiado.

**Renan Santos:** Ele tira do L.

**Vinicius Rodrigues:** Aí como a taxa aumentou, ele teve que diminuir no líquido librado pro cliente.

  
  

### **00:46:06**

  

**Renan Santos:** Boa. Fechou. Tá errado. M.

**Vinicius Rodrigues:** E eu e o Vinício do passado também, né? Mas

**Ronaldo Dias:** É, a gente não consegue simular em pricing. O o valor solicitado nesse caso é o mesmo, certo?

**Vinicius Rodrigues:** aqui eu tava usando o Max. Não, ele não olha pro valor solicitado.

**Ronaldo Dias:** Ah, tá.

**Vinicius Rodrigues:** Да.

**Ronaldo Dias:** Então ele não tá no simple. Mas, turma, pode não ser o ideal. Acho que a gente pode bater com a Tati ali, mas eu acho que vale como um tratamento para esses casos, que talvez seja uma exceção, um caminho mais simples da gente tenta no simple. Se não consegue, a gente ajusta. Eu não sei se o Max Mized, porque ele vai, o Max porque ele vai jogar pro teto do valor que a pessoa pode pegar. E não é bem isso. Acho que era legal a gente tentar preservar o valor que a pessoa solicitou no

**Renan Santos:** Mas eu faria como como fallback,

**Ronaldo Dias:** adjusted.

**Renan Santos:** tenta o simple, mesma parcela,

  
  

### **00:47:05**

  

**Ronaldo Dias:** Pode ser.

**Renan Santos:** mesmo valor, mesma parcela, mesmo mesma quantidade de parcelas e mesmo valor selecionado. Se não, se der erro, se não der para escolher por algum motivo, joga pro Marx como Falber.

**Vinicius Rodrigues:** Cara, escolher escolher um trocar a oferta total, trocar a oferta pelo cliente, tipo, vai ver o cliente pedir um valor menor, a gente vai aumentar o valor, vai pode aumentar o número de parcelas ou diminuir.

**Renan Santos:** Ah, o ideal é como eu falei,

**Ronaldo Dias:** Ne.

**Renan Santos:** o ideal se der erro, cliente escolhe. Aí é fallback pro cliente escolher. Eu tô indo no cenário de que a gente quer automatizar tudo nessa primeira entrega aí. Aí seria esse maximizer, tá?

**Vinicius Rodrigues:** E é aqui a gente combinou que quando quando tiver edição de renda, o o cliente tem que escolher uma oferta de novo. Não deveria ser o mesmo aqui para troca de UEF para ela,

**Renan Santos:** Ele tem não, ele tem mesmo.

**Vinicius Rodrigues:** pô.

**Renan Santos:** Eli a gente tem que escolher essa. Pode ser. Eu acho que faz a mesma regra pros dois.

  
  

### **00:48:02**

  

**Renan Santos:** Reabre a oferta daí, sabe? é que

**Ronaldo Dias:** Só que aí tem um ajuste na tem um ajuste

**Vinicius Rodrigues:** É, cara, não é simples, né?

**Ronaldo Dias:** na hub, tem comunicação, tem um monte de coisa pra gente

**Renan Santos:** é como é o comercial editando nesse cenário,

**Ronaldo Dias:** Eh,

**Renan Santos:** é que tem o de formalização também, né, que é pior. O de formalização teria que passar pro comercial, comercial validar com cliente. Quando é comercial editando, ele mesmo tem que confirmar com o cliente. Óbvio que a gente joga muito na mão, isso que eu falo, joga muito na mão do comercial resolver. pode não resolver, ele pode alterar a oferta e o cliente não saber ir pro máximo, enfim, pode trocar a oferta do cliente. Eh, ele tem essa liberdade, a gente não tem controle ali, tá?

**Ronaldo Dias:** pensar. Ja.

**Vinicius Rodrigues:** Eh O,

**Renan Santos:** Que eu o que eu coloco é que o orquestrador só tem que indicar que é necessário escolher uma nova oferta. A forma dele fazer isso é o proposal choice e pending, né?

  
  

### **00:49:01**

  

**Vinicius Rodrigues:** é, acho que eh só uma opinião, tá? Acho que é interessante a gente pensar numa solução legal para não ter erros novamente ali com formalização e comercial, porque a tá pegando isso justamente porque, pô, deu deu um, eles acharam que já tava funcionando a a precificação na edição de endereço, na edição de licenciamento, não tava e aí voltaram pra gente, né? Agora a ligou aí apareceu esse novo erro, que na verdade é um erro já previsto, só não só não foi eh explicado, né? Por isso que vai ser interessante a gente conseguir chegar num uma solução legal aqui, até para não ter que voltar nisso depois, tá? Porque a gente poderia pensar, pô, tem o fall para nova esteira, mas isso tá se tornando uma opção cada vez menos acessível, dado que o lado que a esteira antiga vai morrer em breve, né?

**Renan Santos:** Ó,

**Vinicius Rodrigues:** Já deveria

**Ronaldo Dias:** Так.

**Renan Santos:** minha visão é que na Lap eh, a gente deveria resolver tudo na Lap, independente de quem altera. Hoje o problema é que formalização altera numa tarefa de formalização específica, uma implementação específica lá, né?

  
  

### **00:49:59**

  

**Renan Santos:** Então essa que a gente tá fazendo na Lap, ela tem que prever todos os cenários. Se eu tô alterando, não importa exisamente quem tá alterando, importa quando, né? Se eu tô alterando pós no customer, tem que rodar no customer. Se eu tô alterando antes, enfim, tem que saber o quando ali, mas sem diferenciar por quem é por quem tá fazendo alteração. Então aí você vai ter esse esquema, tipo, sempre vai precisar escolher com oferta. Aí como que eu faço escolha com oferta? A gente decide se vai pro cliente ou se vai pro comercial. Só que para eu fazer isso só pro comercial e não ir pro cliente e o orquestrador conseguir travar, eu vou fazer um step novo de escolha de oferta interna,

**Ronaldo Dias:** E na esteira antiga,

**Renan Santos:** alguma coisa assim.

**Ronaldo Dias:** as áreas da operação eles ajustam a oferta ali, que eles rodam a calculadora no fim do processo o tempo todo.

**Vinicius Rodrigues:** o o tempo todo. M.

**Renan Santos:** Vá o tempo todo.

**Ronaldo Dias:** Será que é o caminho mais simples não é?

  
  

### **00:50:45**

  

**Ronaldo Dias:** Vamos dar uma calculadora na tela ali pro para quem tá alterando e pegou esse cenário, ajustar na mão e a vida segue, porque a pessoa vai ter mais senso crítico do que a gente tentando True.

**Renan Santos:** Então aí entra eh o P ponto disso é que

**Vinicius Rodrigues:** Pronto.

**Renan Santos:** eu tenho que deixar claro para eles que nesse cenário tem que alterar a oferta, porque eles podem eles podem não fazer isso.

**Ronaldo Dias:** Sim,

**Renan Santos:** Esse é o ponto. Eles podem seguir sem alterar oferta. Esse é é isso que a gente tem que evitar, sabe? De alguma forma sistemicamente ali.

**Ronaldo Dias:** talvez associar na tela. a gente associa na tela o a troca da UEF com uma simulação.

**Renan Santos:** Dá para fazer. Só que aí o que eu falei é sequencial, né? Preciso salvar o F primeiro para depois a oferta ser recalculada e pegar esse F

**Ronaldo Dias:** Entendi.

**Renan Santos:** novo.

**Vinicius Rodrigues:** É, hoje o inclusive o Ronaldo já já tem já tem a trava, né, Ronaldo? Lembrando que hoje o Comercial não vai conseguir avançar na step de seos contact porque a gente a gente sempre tenta e recalcular antes dele conseguir concluir a step, né?

  
  

### **00:51:50**

  

**Vinicius Rodrigues:** Foi a forma como a gente fez para ter um gate ali.

**Renan Santos:** Cara, eu não tava considerando que tinha uma step.

**Ronaldo Dias:** Isso é sales

**Renan Santos:** Se tem uma step, a gente resolve nela.

**Vinicius Rodrigues:** Não, não tem. É, é.

**Ronaldo Dias:** contact.

**Vinicius Rodrigues:** tem seus contex, né?

**Ronaldo Dias:** Ela só só avança dela agora se recalcular agora.

**Renan Santos:** Isso. Só avança. Isso. Só avança. É,

**Ronaldo Dias:** А

**Renan Santos:** mas eu digo só só faz só permite avançar se tiver uma oferta selecionada, porque a gente pode, o que que a gente pode fazer quando trocar o F? Eh, a gente tem que remover a oferta que o cliente colocou na lápis. Vocês tem como remover lá, tá? Vocês tem um delite? Tem. Ah, então eu removo a oferta que o cliente selecionou e eu só deixo concluir a step.

**Marcelo Rodrigues (Marcelinho):** o step, né? Tem como remover a step, cancelar step, você fala remover a opção ou não,

**Renan Santos:** Não cancelar a proposta

  
  

### **00:52:28**

  

**Vinicius Rodrigues:** O Renan queria remover o objeto de de proposta escolhida na

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** escolhida,

**Vinicius Rodrigues:** Lap.

**Marcelo Rodrigues (Marcelinho):** Ah, pode ser também, né? Daria, né? Acho que para excluir não daria.

**Vinicius Rodrigues:** É.

**Renan Santos:** mas tem como remover.

**Marcelo Rodrigues (Marcelinho):** Tecnicamente um pet lá, eu acho que dá para remover. É, precisamos testar.

**Vinicius Rodrigues:** É, tem que ver se não é um pet exclusivo,

**Renan Santos:** Faz um pet vazio,

**Marcelo Rodrigues (Marcelinho):** Tenho certeza?

**Vinicius Rodrigues:** né?

**Renan Santos:** alguma coisa. Mas só para explicar,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Não tenho certeza.

**Renan Santos:** é só para explicar qual que é a ideia, né? Trocou o F. Eh, e poderia fazer com renda também, tá? Alteração de renda também poderia ser, porque eu sei que tem que reprficar. tira a nesse, mas nesse caso aqui, né, trocou o F, tira da lap a condição selecionada e aí a gente no backoffice, né, eu só permito concluir a step de sales contacto. Aí a gente consegue trabalhar até com erro, né, mais fácil ali alguma informação em tel e tal.

  
  

### **00:53:15**

  

**Vinicius Rodrigues:** E a a as edições de de UF sempre vão acontecer dentro de dentro de contexto de de ser os contact ou ou o comercial pode fazer isso a qualquer qualquer momento, dado que o leite pode estar na sua carteira e aí não necessariamente tem uma step associada a isso.

**Renan Santos:** Não sei dizer como ficou, cara. Aí antes dos seus content a gente tinha as tarefas.

**Ronaldo Dias:** Ah,

**Renan Santos:** se as tarefas ainda existem. Eh, lá eu acho que não tinha opção de UEF nas tarefas ainda. Não sei se mudou ou não.

**Ronaldo Dias:** a edição da UEF tá só no sales contact,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** S vocês

**Vinicius Rodrigues:** porque a aba só tá verdade.

**Ronaldo Dias:** só tá lá.

**Vinicius Rodrigues:** A a a edição de endereço acontece dentro da abinha lá,

**Ronaldo Dias:** Isso.

**Vinicius Rodrigues:** dentro da tarefa de seus contos.

**Ronaldo Dias:** O que eu tô pensando aqui, não sei se funcionaria, é talvez até com treinamento com comercial. Comercial. Izou, a gente tentou recalcular automático, não conseguiu. Nesse caso aqui, será que se ele viesse aqui e recalculasse e escolhesse uma oferta mais aproximada ali, será que ele não conseguiria avançar quando ele completasse a outra tarefa?

  
  

### **00:54:19**

  

**Renan Santos:** Sim, essa é a ideia.

**Ronaldo Dias:** Porque aí fica a critério dele. Ah, putz,

**Renan Santos:** Você

**Ronaldo Dias:** mudou R$ 10 aqui. Eu eu vou seguir desse jeito ou eu, sei lá, vou me alinhar com o cliente de que a gente mudou a condição dele porque mudou a a UEF dele e isso ajusta aqui, sabe?

**Renan Santos:** bom, eh, acho que funciona. Só ia perguntar se tem um exemplo de como que tá a edição de UEFA aí, porque não tá nessas tarefas, então, né?

**Ronaldo Dias:** Tá no Decisões assistidas, tá aqui, ó.

**Renan Santos:** do assist.

**Vinicius Rodrigues:** É porque aquelas tesques lá, ô Renan, são tesques eh de cliente em que o comercial pode fazer por ele.

**Renan Santos:** Certo.

**Vinicius Rodrigues:** A a edição de UF só acontece numa decisão assistida, que é aquela seus context backofs,

**Renan Santos:** É que essa aí é a edição do endereço, né?

**Vinicius Rodrigues:** que é o que comercial,

**Ronaldo Dias:** Ja.

**Vinicius Rodrigues:** o F que o comercial altera é aqui.

**Renan Santos:** Certo, cara. Essa aqui, ah, agora entendi. É o que você falou que ele já altera agora para reprficar mesmo que ele quando o cliente vai transferir, né?

  
  

### **00:55:32**

  

**Vinicius Rodrigues:** Isso, isso aí.

**Renan Santos:** Aliás, cara, na verdade eu tô um pouco na dúvida, mas acho que é quando o cliente não transfere, né? Porque ó,

**Vinicius Rodrigues:** Quando

**Renan Santos:** o cliente tá em São Paulo, o carro tá em Minas, eh, a gente precificou por São Paulo.

**Vinicius Rodrigues:** inicialmente foi,

**Renan Santos:** Se ele se ele vai transferir para São Paulo, ele pagaria a taxa de São Paulo, que já é o que a gente precificou. Mas o carro tá em Minas ainda. Tipo, sei se deu para entender. Em teoria não tem recálculo de de

**Vinicius Rodrigues:** então tem tem então tem dois cenários que é Eh,

**Renan Santos:** O problema é quando ele vai manter o carro no estado que já tá.

**Vinicius Rodrigues:** isso aí ele tem que fornecer o endereço completo.

**Renan Santos:** OK. Perfeito. Aí agora fechou.

**Vinicius Rodrigues:** Aí você de fato a a taxa do detrano muda, mantém o a aí a muda quando ele vai eh transferir o veículo, né? Tem essa intenção de transferência, né?

**Renan Santos:** Ah, tá. O F é fer o contrário.

  
  

### **00:56:25**

  

**Renan Santos:** Então, ele é de São Paulo, o carro tá em Minas, a gente precificou por Minas. Se ele vai transferir para São Paulo, tem que trocar convertido.

**Vinicius Rodrigues:** Perfeito. Isso aí.

**Renan Santos:** Fechou. Eh, e putz, mas daí é f\*\*\*, né, cara? Porque ele altera ali. Aí ele Aí eu não é que eu achei que eu achei, Marcelinho, que era aquela nossa ideia. uma step que é permite editar tudo na lap e depois concluir lá, sabe? Eu achei que era isso. Se conf não lembrei que era o que já existe.

**Marcelo Rodrigues (Marcelinho):** Então, até daria pra gente fazer isso travando na tela, sabe? ação, é só a gente combinar o jogo, se quiser, se for simplificado. É porque assim, a gente foi entregar do jeito mais simples, porque até agora todas as edições que a gente fez lá, a de endereço e a outra não teria, não tinha esse impacto, né? Essa aqui já é mais delicada. Essa aqui talvez a gente precisa regular mais.

  
  

### **00:57:17**

  

**Vinicius Rodrigues:** Sim.

**Renan Santos:** É que é que se for pegar pela lógica, cara, a gente tem renda. Que que eu tenho que fazer? Eu tenho que abrir uma step nova que é efeito disso. Se eu alterei o F,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** eu tenho que abrir uma step nova que é feita alteração de F, que é a escolha do oferto. Não tem para onde fugir. A gente tá tentando de algum jeito não reabrir a escolha do oferta, tipo simplificar, sabe? Mas não é o ideal. Por isso que a gente tá gerando um monte de dúvida aqui.

**Marcelo Rodrigues (Marcelinho):** É, não,

**Renan Santos:** Nem era reabrir oferta.

**Marcelo Rodrigues (Marcelinho):** eu acho que assim é necessário.

**Renan Santos:** É, reabre que o próprio comercial conclui.

**Marcelo Rodrigues (Marcelinho):** Concordo.

**Vinicius Rodrigues:** Inclusive, eu acho que que a da nessa própria aba de edição já deveria ter ali um bloquinho que ficasse Claro, pro comercial que não tem não tem como manter eh seguir com a mesma oferta. E ele e dá a gente dá para ele a opção de qual ele vai selecionar para seguir, ou seja, uma prévia da calculadora ali mesmo, sabe?

  
  

### **00:58:07**

  

**Vinicius Rodrigues:** Para porque aí a gente consegue controlar, ó, você só sai dessa edição se você escolheu o F e conseguir e conseguir escolher outra oferta.

**Renan Santos:** que cara, para mim, essa edição que tá na tarefa dele não deveria est ali, deveria est lá no no na lápis. É que agora tá ali, a gente vai manter, pelo que eu entendi, para simplificar,

**Vinicius Rodrigues:** Como? Como assim?

**Renan Santos:** né?

**Vinicius Rodrigues:** Tá lá na lap.

**Renan Santos:** Porque a qual que é o problema? Eu tenho uma tarefa de formalização que edita um dado, eu tenho uma tarefa de de comercial que edita outros dados,

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** aí eu tenho uma tela de tarefas que edita outros dados.

**Vinicius Rodrigues:** M.

**Renan Santos:** Eh, eu tenho edição espalhada em outro lugar, sabe? Ideal era ficar tudo num lugar só ou no tarefinhas ali, que é o que a gente já tem hoje, ou, enfim, direto na lap, enfim, porque a gente fez o já,

**Marcelo Rodrigues (Marcelinho):** Então, mais ou menos assim,

**Renan Santos:** enfim,

**Marcelo Rodrigues (Marcelinho):** a ideia a gente ia colocar lá na no Lap Editor, sabe?

  
  

### **00:58:50**

  

**Marcelo Rodrigues (Marcelinho):** Editor de Lap,

**Renan Santos:** certo?

**Marcelo Rodrigues (Marcelinho):** vamos centralizar lá. Só que aí já era outro problema, cara. Eu não quero que depois que aprovou, por exemplo, no customer, eu não posso mais mexer nisso. Tipo, aí deixa com formalização. Então, pra gente simplificar as outras entregas, a gente fez isso. Por isso que criou nas duas telas, que é comercial, pode editar só até ali no customer. Depois que passar no customer, você não pode mais editar. Só quando formalização fizer uma análise que ele consegue ir lá editar. É mais para simplificar aquelas outras entregas. Mas a gente precisa ver se a gente adequa aqui. Isso que é difícil. a gente teria que escolher aqui qual que é a interface de porque acho

**Vinicius Rodrigues:** Sim.

**Renan Santos:** É

**Marcelo Rodrigues (Marcelinho):** que de interface tanto faz realmente, sabe? Mas a questão é como que eu travo para a pessoa não editar no momento que ela não pode, por exemplo, comercial não pode editar depois que foi paraa formalização.

  
  

### **00:59:40**

  

**Marcelo Rodrigues (Marcelinho):** Acho que é isso que tá faltando, essa trava sabe que qual a etapa, a macroapa do lead, ele tá no comercial ou ele tá com formalização? Porque se eu tô em comercial, se eu tô em formalização, ele tá fazendo validação e o comercial tá mexendo aqui, cara, vai dar um impacto gigante, entendeu?

**Renan Santos:** É, entendi. É.

**Marcelo Rodrigues (Marcelinho):** que aí você não sabe se a edição é do próprio do comer se é se é do próprio comercial ou se é de formalização.

**Renan Santos:** Eu

**Marcelo Rodrigues (Marcelinho):** Aí você não sabe o que que você reabre, porque se formalização mexe, ela não vai reabrir a própria atividade dela. Ela já tá fazendo, então a dela não precisa reabrir, mas se o comercial mexe, ele aí precisa reabrir.

**Renan Santos:** tinha imaginado que a gente teria tarefas específicas para edição de cada dedição de endereço. Eu tenho uma tarefa de edição de endereço, customers. Customer que ele não vai ver em tela, mas é uma tarefa customer. Eu vou preciso editar renda.

**Marcelo Rodrigues (Marcelinho):** Então a gente tem steps para isso.

  
  

### **01:00:27**

  

**Marcelo Rodrigues (Marcelinho):** A ideia é que a gente criou lá, a gente só não criou o pending dele. Quando você clica em editar lá, a gente só não criou o pending porque a gente tava com medo do eco, sabe, de atrasar e pending complete ao mesmo tempo e ele inverter lá e zoar alguma coisa. Então a gente imitou só o completed, né? Então semanticamente é isso, é como é uma tarefa para cada. O personal deita lá de edição, ele lança uma step. Tanto que a gente não fez pelo caminho do DIF, a gente não tá fazendo DIF mais a gente abandonou o DIF, tá? Novas evoluções, a gente mexe com step.

**Renan Santos:** Tá. É, então, putz, eu tenho que me atualizar mais para entender aí.

**Vinicius Rodrigues:** Eh, mas eh mas é mas o que Renan queria uma um um extra, né? A gente já tem a step, mas acho que o Renan queria que dentro do backoffice essa step tivesse ali e ali dentro daquele step,

**Renan Santos:** Sim. Aquela lista.

  
  

### **01:01:13**

  

**Vinicius Rodrigues:** ele só tivesse aqueles determinados campos para editar.

**Renan Santos:** Exato. Naquela, naquela lista de tarefas que o Marcelinho eh que o Ronaldo mostrou ali, eh, ter uma ali edição de endereço, edita endereço ali, sabe? Não, na tarefa do comercial,

**Vinicius Rodrigues:** É.

**Renan Santos:** a gente tá ali tudo. Aí fica tudo centralizado. E aí eu consigo colocar a própria calculadora ali, igual a gente tá falando, em vez de botar lá na tarefa do comercial, eu coloco aqui, porque aquela tarefa do comercial de transistida, ela não deveria existir mais, cara. Pelo que eu me lembro, agora que eles têm caracterização,

**Vinicius Rodrigues:** S.

**Renan Santos:** eh, eles estão olhando carterização, tarefas. Eh, quando surge uma tarefa de decisão assistida, fica uma outra fonte que eles têm que ficar acompanhando para ver se existe alguma coisa. Então, já não era para ter mais.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Aquilo ali passa para Exato.

**Marcelo Rodrigues (Marcelinho):** não é não é decisão assistida, né?

**Renan Santos:** Aquilo ali passa para tarefas, entendeu?

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Acho que o

  
  

### **01:01:57**

  

**Marcelo Rodrigues (Marcelinho):** mas é o complicado.

**Vinicius Rodrigues:** mas É.

**Marcelo Rodrigues (Marcelinho):** A gente não tem, por exemplo, hoje tá controlando tudo no step, certo? E aí a gente não tem o step do comercial,

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** a gente só fez aquela gambiarra lá

**Renan Santos:** mas não precisa não precisa ser step comercial. Tipo, se eu gerar uma pendência de UEF, eu gero uma step de UEF ou uma step de endereço. Enfim,

**Marcelo Rodrigues (Marcelinho):** pro cliente,

**Renan Santos:** a gente vê isso,

**Marcelo Rodrigues (Marcelinho):** customer.

**Renan Santos:** uma step customer. Não não é pro cliente,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Renan Santos:** mas é uma step customer. O cliente não vai alterar ele, o comercial que vai alterar.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Então é igual,

**Marcelo Rodrigues (Marcelinho):** não funciona.

**Renan Santos:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Mas o problema é quando o cliente entra em contato fala: "Ah, ô, mas eu esqueci de alterar tal coisa".

**Vinicius Rodrigues:** Isto É

**Marcelo Rodrigues (Marcelinho):** Aí eu não tenho uma step, entendeu? Esse é o problema.

**Renan Santos:** Pô, aí eu concordo que é reabertura.

  
  

### **01:02:32**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Eu eu tenho que permitir que o comercial reabra.

**Marcelo Rodrigues (Marcelinho):** Reabertura. Exato.

**Renan Santos:** Aí a gente tinha conversado sobre o botão reabrir, lembra? Que era um botãozinho daquelas tarefas.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** Reabre, edita, conclui. Aí eu faço uma step e conclu,

**Vinicius Rodrigues:** mas,

**Renan Santos:** sabe?

**Vinicius Rodrigues:** mas é e mas é porque isso é, entendi. A gente falou sobre isso, né?

**Marcelo Rodrigues (Marcelinho):** isso,

**Vinicius Rodrigues:** Só que eh só que a gente falou isso no contexto de edição de dados, né? Que a gente tá tentando fazer isso como forma de simplificar,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** mas na verdade não muda nada a edição, né? Porque foi do nada. Alguém reabriu uma tarefa. do nada tá editando dado pro orquestrador.

**Marcelo Rodrigues (Marcelinho):** Isso é que

**Vinicius Rodrigues:** Pô, velho, deu na mesma. Eu recebi um sinal dizendo que você atualizou alguma informação, mas para esse não,

**Marcelo Rodrigues (Marcelinho):** assim, desculpa,

**Vinicius Rodrigues:** ele falar que para esse contexto aí a gente pode refinar e entender se faz sentido.

  
  

### **01:03:10**

  

**Renan Santos:** Vamos falar no no refim. Hoje eu manti viagendo, não não dretei. Eu só alterei a de retro para quarta-feira, que daí o Gustavo e o o Mas estão por aí. Aí a gente fala no Rinho com mais detalhes sobre o fluxo todo de edição, como que ficou, o que que tá pendente,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** acho que é melhor pode ser.

**Marcelo Rodrigues (Marcelinho):** Então, a o problema que eu acho que pega aqui, René, é que assim, o selalor fala o que que tá pendente para avançar no fluxo. Ele não fala quando pode abrir ou não uma tarefa.

**Renan Santos:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Essa é a treta.

**Renan Santos:** Mas o é quando é, entendi. Tá.

**Marcelo Rodrigues (Marcelinho):** Aí é a tela,

**Renan Santos:** Quando pode

**Marcelo Rodrigues (Marcelinho):** né? Aí a tela vai ter que determinar. Por isso que a gente tá colocando regra na tela. Então a gente separou ali.

**Renan Santos:** tá,

**Marcelo Rodrigues (Marcelinho):** Só que o problema é que o que que eu tô sentindo?

  
  

### **01:03:48**

  

**Marcelo Rodrigues (Marcelinho):** A gente tá colocando regra na tela e aí a como é que fica?

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Entendeu?

**Renan Santos:** ela tem que ela tem que ficar ela vai ficar replicando regras.

**Marcelo Rodrigues (Marcelinho):** A gente não tem um ponto centralizado.

**Vinicius Rodrigues:** É.

**Renan Santos:** A gente já faz muito isso, cara.

**Marcelo Rodrigues (Marcelinho):** Cada canal que você conectar é insustentável.

**Renan Santos:** de o isso já já acontece com

**Marcelo Rodrigues (Marcelinho):** Aí, será que a gente não deveria centralizar isso em alguma mecanismo do próprio LAN Product?

**Renan Santos:** isso.

**Marcelo Rodrigues (Marcelinho):** Inclusive, agora tá tudo no, tá num sistema só LAN Products.

**Renan Santos:** Deveria o auto low,

**Marcelo Rodrigues (Marcelinho):** Se a gente faz algo plataforma,

**Renan Santos:** o auto low do long deveria manter essa regra porque aí a consulta lá, o front consulta lá. O ideal era ficar centralizado ali assim.

**Marcelo Rodrigues (Marcelinho):** isso ou depo genérico mesmo, agnóstico a produto que cai nele, ele distribui lá dentro para qual produto que é e aplica a sua regra.

**Renan Santos:** É, G. Entendi. Pode certamente, mas tem que passar por produto, né?

  
  

### **01:04:29**

  

**Renan Santos:** Em algum momento em alguma, algum nível tem que passar por por a visão do produto.

**Marcelo Rodrigues (Marcelinho):** Porque porque aí, por exemplo, os o BFF ele não fica, tem saber por produto, ele acessa o mesmo point e pronto. Aí através do LAP ele sabe qual produto, você resolve lá e te fala qual que é. Então você não tem duplicidade nem no front, nem em A, nem nada.

**Renan Santos:** Sim, acho que é o ideal.

**Marcelo Rodrigues (Marcelinho):** Mas é outra treta de arquitetura grande,

**Renan Santos:** Sim,

**Marcelo Rodrigues (Marcelinho):** né,

**Renan Santos:** sim, sim,

**Marcelo Rodrigues (Marcelinho):** pra gente falar.

**Renan Santos:** sim. Eu vou pular para outra aqui também. Eh, mas falamos do refim,

**Marcelo Rodrigues (Marcelinho):** Beleza?

**Renan Santos:** então, às 15, eu acho. Pera aí.

**Marcelo Rodrigues (Marcelinho):** Isso. 15.

**Renan Santos:** Boa, fechou. Aí eu falei com a Tati, o foco é edição de dados mesmo, tá? Então vamos tentar resolver isso da melhor forma possível.

**Vinicius Rodrigues:** Não, beleza.

**Renan Santos:** Gustavo e Mateus, voltando amanhã a gente coloca edição de dados também.

  
  

### **01:05:09**

  

**Renan Santos:** Se a gente, isso aí que você comentou, Marcelinho, se a gente já quiser ir para para uma arquitetura melhor, de repente já aproveita o capacity todo para já fazer do jeito certo,

**Marcelo Rodrigues (Marcelinho):** É, né?

**Renan Santos:** cara. os caricar jogando com mais débito.

**Marcelo Rodrigues (Marcelinho):** É que aí é que a gente vai ter que conversar lá com todo mundo, né? Que aí impacta a macroarquitetura da plataforma. Aí tem que falar com Aurélio. Vou vou puxar aqui Aurélio e o Renan para ver que eles acham.

**Renan Santos:** Tá, fechou.

**Vinicius Rodrigues:** e sem sem contar que tem uma a gente tem uma estimativa, né, de entrega das edições que que o Ronaldo tá combinou lá com com alguém mais acima que é até 30 de novembro. Então a gente tá correndo para conseguir cumprir essa data,

**Renan Santos:** Ah,

**Vinicius Rodrigues:** tá?

**Marcelo Rodrigues (Marcelinho):** Essa treta é 30 de novembro,

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** tudo, todas as edições,

**Vinicius Rodrigues:** acho que independente de como vai ser feito, né? Tem que tá tem que tá no Ha.

  
  

### **01:05:50**

  

**Marcelo Rodrigues (Marcelinho):** entendeu? Por isso que a gente tá tentando cortar o caminho,

**Renan Santos:** tá.

**Marcelo Rodrigues (Marcelinho):** entendeu? Inclusive, acho que vou deixar até essa conversa para depois. Depois a gente vai pensar nisso,

**Renan Santos:** Deixa então. Tá, tá.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Vamos então. Vamos focar,

**Marcelo Rodrigues (Marcelinho):** Melhor não misturar,

**Renan Santos:** como eu tenho o prazo,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** vamos focar no prazo ali do refim, o que que a gente consegue fazer dentro do prazo? Depois a gente pensa, vai, vai, vai gerar dívida de qualquer forma. tem que fazer aí.

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** Não precisa ir pro ideal,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** cara. Vamos resolver. Qualquer coisa, bota uma calculadora lá na tarefa do do atendimento comercial. Agora ele já dito oferta,

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** já carre calcula ali mesmo antes de concluir. Enfim, eh, vamos simplificar.

**Marcelo Rodrigues (Marcelinho):** mandei aqui, ó, tá nesse nessa planilha, tá as coisas ali, o que que a gente vai entregar e o que ficou para depois.

**Renan Santos:** Beleza, eu vou pular para uma outra agenda aqui que é mais cross e de vez em quando é legal participar ali, né?

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Renan Santos:** A gente se fala mais tarde.

**Vinicius Rodrigues:** Valeu,

**Renan Santos:** Valeu,

**Vinicius Rodrigues:** valeu, Renan.

**Renan Santos:** galera.

**Marcelo Rodrigues (Marcelinho):** Aleluia.

**Vinicius Rodrigues:** Yes.

  
  

### **A transcrição foi encerrada após 01:06:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
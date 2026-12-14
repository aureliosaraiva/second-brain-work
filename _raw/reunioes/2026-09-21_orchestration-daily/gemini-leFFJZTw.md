# **ð Observações**  

 set. 21, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA5MjFUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?usp=drive_web&tab=t.bg3makbq1m77) 

  
  

### **Resumo**

Atualizações técnicas e debates de fluxos e validação de tela de contratos  
  
**Atualizações de desenvolvimento e investigações**  
Desenvolvedores relataram andamento em telas, testes e correções de bugs. Equipe investigou lead B2B inesperado na esteira.  
  
**Debate sobre edição de contrato**  
Equipe debateu a viabilidade de toaster para edição de contratos. Decisão definiu atualizar texto na tela prévia de assinatura.  
  
**Formalização e alinhamentos finais**  
Discussão abordou casos extremos de formalização e débitos técnicos. Equipe estruturou cronograma para próximas agendas de refinamento.

  
  

### **Decisões**

## **Alinhada**

  - **Substituição de toast por texto na tela de assinatura** O time alinhou abandonar o uso de toast na edição de contrato e utilizar um texto fixo na nova tela de assinatura para indicar a aprovação da proposta.
  - **Cancelamento da tarefa de toast no backlog** Ficou acordado o cancelamento da tarefa de implementação do toast de confirmação para alteração de contrato no sistema.
  - **Tratamento de exceções via débito técnico** O tratamento de exceções do fluxo de análise de formalização manual foi definido como débito técnico para resolução pontual via tickets.
  - **Consulta de asset na revisão de proposta** A tela de revisão de proposta deve consultar o endpoint de asset para verificar e exibir alertas sobre a existência de IQ.
  - **Atualização automática baseada em convergência** A atualização automática do campo de alienação ocorre em qualquer situação do fluxo automático, desde que haja convergência entre os valores das flags.

  
  

### **Próximas etapas**

  - \[Mateus Alcova ou Gustavo Bertolino\] Testar tela: Realizar o teste da funcionalidade na tela completa. Verificar se nao ha erros apos a habilitaçao do botao de editar.
  - \[Gustavo Bertolino\] Desenvolver backoffice: Implementar a tela do backoffice para inserçao de dados de alienaçao. Seguir o padrao de desenvolvimento da aba de garantia.
  - \[O grupo\] Testar fluxo formalizacao: Validar o fluxo de formalizaçao no ambiente de teste. Comunicar a equipe de formalizaçao apos a conclusao dos testes no stage.
  - \[Mateus Alcova\] Corrigir erro BFF: Finalizar a correçao do erro de travamento identificado no BFF. Validar o funcionamento apos a correçao final.
  - \[Mateus Alcova\] Alinhar prioridades: Definir e alinhar as prioridades de trabalho para a semana. Comunicar os proximos passos para a equipe.
  - \[Erika Miwa Takahama\] Avaliar texto contrato: Analisar a viabilidade de padronizar a mensagem de proposta aprovada no componente de contrato. Verificar se o texto pode ser aplicado de forma fixa em todos os cenarios.
  - \[O grupo\] Registrar Alterações: Registrar a alteração de proposta nas notas ao concluir a confirmação na tela de revisão.
  - \[Gustavo Bertolino\] Implementar Consulta Asset: Codificar a consulta ao campo de alienação no endpoint de ativos para exibir a informação na tela de edição.
  - \[O grupo\] Alinhar Layout: Alinhar com Érica e Raul o layout da seção de alienação para a tela de confirmação de edição.
  - \[Renan Santos\] Atualizar endpoint: Incluir o dado de IQ no servico de ativos para permitir a consulta correta na edicao de propostas.
  - \[Renan Santos\] Exibir alerta: Adicionar um aviso na tela de revisao informando que o cliente possui o indicador de qualidade.
  - \[Renan Santos\] Adicionar campo opcional: Inserir a informacao de IQ na aba de veiculos dentro do resumo da proposta para facilitar a visualizacao.

  
  

### **Detalhes**

  - **Atualizações de Desenvolvimento da Mariana Munari**: Mariana Munari relatou o andamento das telas em desenvolvimento, indicando a necessidade de testes adicionais para garantir que nenhuma alteração tenha passado despercebida na tela completa. Mariana também mencionou pendências no backlog sobre edição de contratos e a análise de logs de alertas do canal sniper para bugs de vistoria ([00:00:19](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.mdvchd2gepqt)).
  - **Atualizações de Gustavo Bertolino sobre Vistoria e Alienação**: Gustavo Bertolino explicou que assumirá a tarefa de vistoria, relatando avanços na investigação de um erro no front-end em eventos de retry relacionados ao refluxo de clientes na tela. Gustavo também informou que o BFF para a tela de backoffice de dados de alienação está em code review, preparando a implementação na aba de garantia ([00:00:19](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.mdvchd2gepqt)).
  - **Atualizações de Mateus Alcova sobre ATP e Correções no BFF**: Mateus Alcova finalizou as tarefas de melhoria do ATP e relatou a criação de uma tarefa de correção de bug no BFF, originada por um erro gerado quando usuários tentam finalizar uma etapa incorreta devido ao uso do botão de voltar do navegador. A correção já está em code review ([00:03:08](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.lhie02ojojz4)).
  - **Atualizações de Vinicius Rodrigues sobre Regras de Skip no Back-end**: Vinicius Rodrigues detalhou o andamento da última tarefa de QA no back-end, explicando a alteração na regra de skip para direcionar a análise ao novo campo de alienação. Vinicius destacou a inclusão de uma condição para verificar o produto antes de aplicar a regra, prevenindo falsos positivos em reestruturações ([00:04:28](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.ispi6a1q8v04)).
  - **Investigação de Lead B2B Inesperado**: Renan Santos relatou uma investigação sobre um novo lead B2B que ingressou na esteira sem passar adequadamente pelos critérios da pré-qualificação, pontuando que equipes de motores e esteira foram acionadas para apurar a falha no fluxo ([00:05:37](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.pl3k2lsdpoxn)).
  - **Debate sobre a Viabilidade de Toaster para Edição de Contrato**: A equipe discutiu se deveria implementar um toaster de confirmação após a edição de contratos. Renan Santos argumentou que a troca de widgets remove o código anterior, tornando a solução tecnicamente complexa e desnecessária, pois a transição para a tela de contrato já serve como confirmação. Raul Sobota e Vinicius Rodrigues ponderaram sobre a importância de redundância para tranquilizar participantes ([00:06:30](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.5r9em8x9qh3k)) ([00:10:47](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.7hf4eac5zw2)).
  - **Alternativa de Mensagem na Tela Prévia de Assinatura**: Diante da complexidade do toaster, Gustavo Bertolino sugeriu atualizar o texto fixo da nova tela prévia de assinatura para informar que a proposta foi aprovada. Erika Miwa Takahama e Raul Sobota apoiaram a ideia por ser uma solução simples que atende à necessidade de reforço visual sem alterações estruturais drásticas ([00:12:53](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.mawy8nsuk17x)) ([00:24:07](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.ivcq266ibed8)).
  - **Dinâmica de Funcionamento do Modal de Edição de Oferta**: A equipe alinhou o comportamento do modal de edição de propostas, esclarecendo que as simulações ocorrem livremente dentro do modal e que a gravação definitiva e a persistência na lápis ocorrem apenas no momento da confirmação, redirecionando o fluxo para o resumo da revisão ([00:29:18](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.l93u5gxudr4x)).
  - **Sugestões de Melhoria nas Telas de Carregamento**: Vinicius Rodrigues sugeriu a adoção de telas de carregamento mais contextuais e dinâmicas, inspiradas em aplicativos de entrega, para manter a atenção de usuários durante processamentos assíncronos. Raul Sobota e Renan Santos discutiram a importância de calibrar o tempo de exibição para permitir a leitura adequada das mensagens ([00:33:23](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.20bdgd9i4twk)).
  - **Limpeza do Board de Tarefas e Alinhamento de Alienação**: Vinicius Rodrigues e Gustavo Bertolino confirmaram que o salvamento do campo de alienação será implementado como um botão separado na aba de garantia. Em seguida, Renan Santos revisou o board e decidiu cancelar a tarefa referente ao toaster de contrato, visto que o alinhamento foi resolvido via texto na tela de assinatura ([00:36:26](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.hukk9b4ujxy9)).
  - **Validação Técnica de Versões da Lápis na Alteração de Propostas**: Vinicius Rodrigues enfatizou a necessidade de garantir a validação completa do fluxo onde a alteração de proposta gera uma nova versão na lápis, servindo de base para o orquestrador decidir o direcionamento da esteira. Mateus Alcova comentou sobre cenários envolvendo débitos e perfis de clientes ([00:38:50](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.ez0xrnjflowb)).
  - **Discussão sobre Zona Cinzenta (Grey Zone) e Histórico no Backoffice**: Renan Santos e Vinicius Rodrigues debateram os riscos de casos em zona cinzenta ou análises manuais de formalização gerarem ruídos ou duplicidade de trabalho quando clientes alteram propostas. Renan avaliou a inclusão de registros em notas, ponderando sobre a necessidade de evitar poluição na timeline do sistema ([00:40:08](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.91ofwfww9dz3)) ([00:45:01](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.u1xnfosxrvlj)).
  - **Definição sobre Casos Extremos (Corner Cases) para o Lançamento**: A equipe avaliou a complexidade de cobrir exaustivamente todos os fluxos de reexecução e pendências na análise de formalização para esta entrega. Gustavo Bertolino e Vinicius Rodrigues concordaram que esses casos são raros e que, para o primeiro rollout, o sistema descartará leads com status diferentes de aprovação nestes cenários específicos, adiando evoluções mais complexas para fases posteriores ([00:49:12](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.14f5cr68s8c4)) ([00:55:33](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.a422utqb610i)).
  - **Bloco de Formalização e Débito Técnico**: O problema discutido envolveu a necessidade de garantir que a execução da etapa de análise de formalização manual após a revisão de propostas espelhe o primeiro bloco de execução. Renan Santos apontou que eventuais falhas com o \*fallback\* gerarão tickets a serem atendidos manualmente, motivo pelo qual a questão foi registrada como débito técnico ([00:57:34](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.f4q18dpqz6yq)). Renan Santos propôs criar um novo subfluxo (\*subworkflow\*) para a análise manual que replique o comportamento inicial, mas pulando especificamente a etapa de revisão para evitar reabri-la em loops ([01:00:49](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.kebrlwsm7eua)), o que Gustavo Bertolino confirmou estar alinhado à programação baseada em máquina de estados ([01:01:37](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.448zgikzkqf6)). O consenso foi registrar o \*fallback\* como débito técnico e estruturar o subfluxo ajustado.
  - **Testes de Front-end e Sincronização de Versões**: O problema abordado consistiu na coordenação entre as entregas de front-end e as atualizações de back-end nos ambientes de \*stage\* e produção. Vinicius Rodrigues mencionou que a tarefa de front-end com os botões está pronta para testes por Mariana Munari ([01:02:25](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.4blxjzhmyzk7)). Gustavo Bertolino e Mateus Alcova discutiram a necessidade de subir o código mais recente de Mariana Munari para produção utilizando uma \*feature flag\* para permitir a liberação antecipada do front-end. Vinicius Rodrigues enfatizou a necessidade de sincronizar a atualização do ID do orquestrador com a liberação do botão de mudança de oferta ([01:03:02](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.fzgymakr7qbu)), resultando no consenso de aplicar a \*feature flag\* e sincronizar as subidas.
  - **Tarefas e Endpoints de Alienação de Ativos (IQ)**: A discussão centrou-se na estruturação de tarefas de desenvolvimento e \*endpoints\* referentes à alienação de ativos (IQ) e exibição de dados no back-office e na tela de revisão de propostas. Renan Santos e Gustavo Bertolino revisaram a necessidade de expor dados de ativos no \*endpoint\* \`get\` V1 para verificar se o cliente possui débitos ou alienação ([01:04:00](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.k27w9gnw6unj)) ([01:08:36](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.yrmp59rlrqr1)). Vinicius Rodrigues destacou que o \*endpoint\* deve ser consultado sempre que a tela for renderizada para lidar com dados que já possam ter sido preenchidos ([01:05:24](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.8x1isakzcp9u)). Sobre a atualização automática, Vinicius Rodrigues explicou que o sistema atualiza o campo sempre que os valores convergem (falso com falso ou verdadeiro com verdadeiro), independentemente da aprovação da política, deixando o campo nulo quando não preenchido automaticamente para que a equipe realize a análise manual de divergências com base no documento do veículo ([01:10:22](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.qnufytecn0t6)). O consenso definiu a obrigatoriedade dos \*endpoints\* e a manutenção da lógica de convergência para o preenchimento.
  - **Próximas Agendas de Refinamento e Fluxo de Garantidor**: O tópico tratou do planejamento das próximas entregas e agendas de refinamento da equipe. Renan Santos informou que o refinamento do dia revisará perfis de clientes e tags na camada de serviço (SL), enquanto a quarta-feira será dedicada ao fluxo de garantidores e participantes. O fluxo de garantidor foi apontado como a próxima grande entrega técnica para o quarto trimestre, descrita como um fluxo complexo que exigirá desenho de etapas para múltiplos participantes submeterem dados, execução de análises e solicitação de documentos ([01:13:04](https://docs.google.com/document/d/1qzakCUG3Rp_k1gWaQJaWkWxnbVMi_iQuk5rleFFJZTw/edit?ouid=108913238464406425154#heading=h.bkbmbs7l3e17)). O consenso estabeleceu o cronograma para os refinamentos mencionados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=po3T1IcXOBZAXYxV4JmvDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 21, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:19**

  

**Renan Santos:** M. M.

**Vinicius Rodrigues:** Beleza, vamos lá. Ah, Mari, dai.

**Mariana Munari:** Bom dia. Eh, essa que tá em desenvolvimento, acho que eu vou passar, não sei se pro Mateus ou pro Gustavo. Acho que vale o teste de mais alguma pessoa para ver se eu não deixei passar nada na tela completa, né, que agora já habilita o botão de editar. Ah, que tá em backlog é aquela questão do da do edit de contrato, né, do time de contas. Eu não cheguei a confirmar com o Raul a questão de se a gente vai fazer ou não aquele aquela parte do do toaster, né? E fora isso, eu já tô olhando alguns logs do do canal de alerta lá da parte do sniper, que eu já vou puxar também a os bugs de vistoria que tá com E é isso. Tak.

**Vinicius Rodrigues:** Perfeito. Bom, o Renan não tá por aqui, né? Mas acho que ele segue com as mesmas tarefas aqui nesse board. Marcelin tá off hoje. Vai lá, Gas.

**Gustavo Bertolino:** Boa. Essa tarefa aí do da parte vistoria é o é justamente a tarefa que eh a Mária vai pegar para dar continuidade ali. Eu consegui fazer mais, consegui mais alguns avanços ali, tá?

  
  

### **00:01:55**

  

**Gustavo Bertolino:** na sexta mesmo para funilar melhor ali a investigação e até coloquei uma proposta de de correção ali, tá? É um evento ali que o front, o inspection não tava enviando, que é o de retry, é de retrited, né, de retratamento ali, que é justo que bate justamente com os casos de refluxo ali de de e de onde onde o de refluxo não, mas de eh reentrada do do cliente ali na tela, tá? Então isso já permite ter um uma um uma

**Renan Santos:** M.

**Gustavo Bertolino:** correção mais mais assertiva ali para para esse problema, tá? Aí das outras é a parte de qu tá a tela ali do backoffice pro pro analista conseguir inserir ali o dado de alienação, tá? Já tem a parte do BFF aí já tá em code review. Aí eu já vou partir pra tela ali mesmo, tá? É bem parecido com a vai ser na mesma aba de garantia inclusive, tá? E na minha parte é isso.

**Tatiana Nogueira:** Só uma coisa,

**Mateus Alcova:** Eh,

**Tatiana Nogueira:** eh, quando tiver pronto dá um toque que daí tem que alinhar lá ou manda direto lá no canal, né, só para alinhar com pessoal de formalização,

**Gustavo Bertolino:** É, vamos testar.

  
  

### **00:03:08**

  

**Gustavo Bertolino:** É, vamos testar aqui primeiro em stage,

**Tatiana Nogueira:** tá?

**Gustavo Bertolino:** tá, Tati? esse fluxo e aí a gente avisa ali para vocês.

**Mateus Alcova:** Eh, boa pessoal, bom dia. Do meu lado, referente ao ATP, eu finalizei as tesques ali de melhoria. Eh, aí sigo acompanhando também. Eh, só que aí como eu finalizei na sexta, na parte da tarde assim, aí eu acabei na na investigação que eu tava fazendo, nas coisas que eu tava fazendo aqui, surgiu essa tarefa que é basicamente um erro que eu mesmo coloquei no BFF para quando o usuário ele tenta finalizar um step que ele não está. Aí eu vi um grande número em vários steps, sabe? tipo, ele dando esse erro em vários steps. Aí eu criei essa tarefa aí, esse bug e aí analisei aqui a causa. Eh, não dá para ter certeza que é um voltar no navegador e e ele fica travado e ele tenta eh clicar ali. Eh, mas já tá em codw e eu tô validando, já vou finalizar também, tranquilo. Aí já vou alinhar os próximos passos aí da prioridade da semana, tá?

**Vinicius Rodrigues:** Beleza.

  
  

### **00:04:28**

  

**Vinicius Rodrigues:** Bem, eh, comigo eu tô tocando a última tarefa ali de Q lado do back end, então que basicamente a gente só tá alterando a regra de skip para passar a olhar para o novo campo que nós criamos, né, que é o campo com a marcação se tá alienado ou não. É, daí eu aproveitei para colocar uma condição que primeiro a gente olhe pro produto, aí se fora a gente e faz a regra baseado no novo campo lá no Lion. Se não foran, aí a gente sempre da análise de Q. Eu fiz isso porque só para evitar qualquer problema ou um falso positivo para reestruturação, por exemplo, porque agora a regra não se baseia mais no reserno que, né, que a gente tinha garantia de que viria false do motor. Agora é uma composição do desse reserno com com a flag de K que vem do front end. Então eu achei melhor, achei mais seguro fazer assim, mas não muda muita coisa, tá? Para first low e para reestruturação permanece a mesma coisa.

**Renan Santos:** Só, só uma, uma dúvida aí.

**Vinicius Rodrigues:** E acho não

**Renan Santos:** Você falou que agora é a composição da regra na condicional. A gente olha as duas coisas.

**Vinicius Rodrigues:** não na não é é composição da regra para alimentar o campo.

  
  

### **00:05:37**

  

**Renan Santos:** Ah, tá,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** tá. Fechou.

**Vinicius Rodrigues:** mas na regra a gente só olha pro pro novo campo mesmo, pro pro Lion lá. Lion Lian é Lian Lion.

**Renan Santos:** Você fala Lion mesmo ou é L?

**Vinicius Rodrigues:** É, acho que é Alian.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** né? Tanto, tem tanta variação, mas é isso. Beleza. Acho que do board é isso.

**Renan Santos:** Tem uma comigo,

**Vinicius Rodrigues:** Mais algum ponto?

**Renan Santos:** eu acho, cara,

**Vinicius Rodrigues:** Opa,

**Renan Santos:** que eu troquei aí.

**Vinicius Rodrigues:** aqui.

**Renan Santos:** Eh, mas é mais investigação. Eu mandei algumas mensagens, tô esperando para ver se eu tenho retorno aí, tá? Eu puxei para não ficar perdido, mas se demorarem para mim responder, eu boto de novo para Tdu ali, alguém puxa, tá? Eh, eu nem lembro o que que é, tá?

**Vinicius Rodrigues:** É,

**Renan Santos:** Eu sei que eu só Ah,

**Vinicius Rodrigues:** pingou um B2B lá, né, na navaitura, né?

**Renan Santos:** é o lead que apareceu novo lá que não é aquele que a gente já tinha visto esses dias lá,

**Vinicius Rodrigues:** Perfeito.

  
  

### **00:06:30**

  

**Renan Santos:** surgiu um novo que que passou. Então eu perguntei, a gente perguntou em acis se era algum problema lá parecido com aquele anterior e a eu perguntei para motores também se é alguma coisa, se eles conseguem verificar por que passou, porque mesmo que tenha, mesmo que pitb tenha errado para vir pra nova esteira, ele tem que ter passado errado pela PQ ou pulou direto da PQ, né? Então é isso que eu tô para confirmar.

**Vinicius Rodrigues:** Boa. Fechou. Bu

**Renan Santos:** Beleza. Aí eu não tenho pós dele. Aqui a gente tem dois temas. Eu agrupei um que é a dúvida do toast do contrato. Se alguém tiver fácil aquele e a gente já bate a a com Raul aqui. Mas eu ia sugerir pra gente não fazer, tá? Mas eu queria o Figma só pro Raul saber do que tá falando. Sejando esse aí. Exato. Eh, cara, assim,

**Gustavo Bertolino:** M.

**Renan Santos:** para fazer isso aí, a gente até conversou na quinta ou sexta semana passada, né? É um pouco complexo, tá? Porque são widens diferentes. É, é um widget que tá completando ação e eu tô mostrando no outro.

  
  

### **00:07:33**

  

**Renan Santos:** E não faz muito sentido o contrato saber que eu completei uma ação para mostrar um toast. Eh, e aí tem e tem outro e tem um outro ponto que daria para fazer, né, tipo de rodar um toast por cima e talvez só mudar as telas e o to ficar, que é comum quando você tá dentro do mesmo componente ali, né, do mesmo da mesma estrutura. Só que nesse caso, como a gente troca de widget, a troca de widget é praticamente remove todo o código de um e coloca o outro. É quase, é uma remoção, né, mas na prática lá, né, você remove tudo, né? Então vai junto esse touchezinho,

**Mateus Alcova:** Sim.

**Renan Santos:** não tem uma camada onde que a gente poderia ter, tá? Aí eu, esse aí eu achei que daria para pular, porque no Kes, o fato de ir para a próxima tela já é uma um tipo de confirmação, né? Eh, até porque a gente tem esse problema com todos os outros, tá? Nenhuma outra tela tem um toach que confirme quando pula pra próxima.

**Erika Miwa Takahama:** Mas

**Raul Sobota:** Acho que era bem isso na época foi para reforçar que a pessoa tinha tinha ido, mas se subentende que se você chegou na tela de contrato, deu certo, né, a política aqui, né?

  
  

### **00:08:32**

  

**Raul Sobota:** Então acho que a gente só queria era uma redundância só para reforçar isso, mas acho que tranquilo de de pular.

**Erika Miwa Takahama:** qual que era o problema que a gente gostaria de resolver aqui, Raul? Não lembro. Acho que eu tava por fora desse assunto. Так.

**Raul Sobota:** Vou tentar relembrar aqui. É qualquer coisa o o Gustavo pode me complementar, mas é uma acho que era de uma pessoa que ela ajusta depois que ela ajusta O, e ela tem que passar, ajusta as condições do contrato e ela tem que passar de novo pela política.

**Renan Santos:** dos dois casos,

**Raul Sobota:** Eu acho

**Gustavo Bertolino:** É,

**Renan Santos:** né, na verdade. M.

**Gustavo Bertolino:** perceba que ela vai pra tela de reprocessando de processando dados, né? Então, por exemplo, quando ela cai para tela de assinatura, ela pode meio que tomar um, do ponto de vista de fluxo de informação, ela pode tomar um susto, né? Pô, mas eu fui paraa assinatura porque ela pode estar retomando o pode reentrar ali na experiência, né? E ela ela simplesmente vai ser já jogada pr pra tela de assinatura. Aí eu entendi que era mais um reforço mesmo, uma redundância, como o Raul falou, ó, eh, a sua proposta tá aprovada, você já tá na tela de assinatura.

  
  

### **00:09:40**

  

**Gustavo Bertolino:** mais para dar essa essa essa esse reforço pro cliente, tá? Eu acho que o contexto era esse.

**Erika Miwa Takahama:** Eh, entendi. O os componentes geral, alguns não são todos, né, mas alguns eles possuem já uma tela de sucesso própria. Será que não faz sentido a gente trazer essa tela de sucesso aqui também? E aí rodou ali o load e falou tipo:"Beleza, suas condições foram aceitas, você pode continuar". Aí coloca o botão de continuar e ele vai pro componente de contrato.

**Renan Santos:** é que a própria tela de revisão já é uma tela de confirmação assim,

**Gustavo Bertolino:** Exato.

**Renan Santos:** tipo, eh, voltando no contexto ali, tá? A gente vai confirmar os dados e depois de confirmar, que é isso aí, ó, o usuário confirmou, ele confirma e vai para aquela tela de até na dúvida da tela de load aqui, tá? Mas acho que a gente tem essa tela de loading porque já é de contract lá, contratos sendo gerado, emissão de contrato, alguma coisa assim, não é a nossa processando dados ali. Eh, mas ele vai clicar, ele já tem aquela tela, ele clica para confirmar e a tela acho que dá a entender, não sei, olhando pelo escopo dela, que eu não lembro inteira, que a próxima etapa é o contrato ou pelo menos é a última etapa, alguma coisa assim, né?

  
  

### **00:10:47**

  

**Renan Santos:** Eh, é, confirma as posições proposta, falta pouco paraar o contrato. Então, tipo, é uma tela pré já contrato, acho que não tem tanta eh vale como reforço mesmo, mas não é obrigatório assim, não é nada que vá surpreender o usuário por conta do clique. Se acontecesse de forma automática, que seria o caso do, aliás, já acontece hoje, tá? Hoje se ele terminar o Pix lá, antes da gente ter revisão de contrato, se ele terminasse o Pix, ele ia pra tela de revisão do contrato, e a tela de revisão do contrato ia pro contrato. Então, a gente não mudou muito o esquema ali, tá? É que aqui agora são diferentes. Quando eu tava na de contrato lá, aquele pré-contrato dentro do mesmo ID, até daria para fazer um negócio assim, tipo, seu contrato foi emitido, alguma coisa. Agora quando a gente troca de não dá para manter o tor lá.

**Vinicius Rodrigues:** Eh, mas eh eu eu não sei Se se é bem isso, porque veja bem, a quando ele ali quando ele altera a oferta, a gente tava até discutindo na acho que na quinta que a gente vai dizer uma mensagem que tá sujeito à revisão porque ele alterou. Quando ele clica em avançar,

**Renan Santos:** Certo,

  
  

### **00:11:45**

  

**Vinicius Rodrigues:** aquele load ainda é nosso, porque é o load de processando dados, porque a gente tá executando política, uma etapa automática que é análise de contrato.

**Renan Santos:** certo. Entendi.

**Vinicius Rodrigues:** Então assim, poderia ter duas saídas dessa dessa análise, né, que é, beleza, deu certo, minha a proposta foi alterada ou também ou que a proposta eh não foi

**Renan Santos:** Vai para dar manual,

**Vinicius Rodrigues:** ajustada.

**Renan Santos:** né?

**Vinicius Rodrigues:** Então, para um cliente que tá em dúvida se alterou ou não, quando ele chega na tela de contrato, pode soar su soar soar um pouco estranho, sabe? Tipo, é foi uma grande ruptura. ele não teve uma confirmação de que a proposta foi ajustada e que agora ele vai seguir paraa etapa de contrato. Então, talvez eu veja que essa tela que a Érica sugeriu, né, que essa tela que a gente tem alguns componentes, eh, seria de grande ajuda pro usuário de entender que ele concluiu, que que a mudança, que a proposta foi alterada e que agora ele vai avançar paraa etapa de contrato.

**Gustavo Bertolino:** Mas só cortando, Raul, veja que a gente tem uma tela nova de assinatura, né? Talvez a gente tá meio que se precipitando porque talvez essa tela nova de assinatura seja esteja mostrando justamente o que a gente quer agora, tipo mostrar que realmente deu certo a proposta e que ele tá apto para assinar o contrato, porque lá hoje,

  
  

### **00:12:53**

  

**Vinicius Rodrigues:** Mas é porque desculpa,

**Gustavo Bertolino:** lá hoje a gente,

**Vinicius Rodrigues:** desculpa se f

**Gustavo Bertolino:** tipo, tem essa tela onde ele clica e aí ele vai para pro iframe da experiência ali de assinar o contrato.

**Vinicius Rodrigues:** Mas é porque essa tela prévia de assinatura não fala que a mudança de proposta foi concluída,

**Gustavo Bertolino:** É, né?

**Vinicius Rodrigues:** você tá assinando o contrato. Mas acho que isso é um detalhe, né? Mas fala lá,

**Gustavo Bertolino:** Mas se se lá tiver mencionando a proposta foi aprovada, acho que já seria suficiente, né?

**Raul Sobota:** Você diz a gente abordar o sua proposta foi aprovada e agora é a hora de assinar seu contrato. Sei lá.

**Gustavo Bertolino:** É porque na nova experiência de assinatura, Raul, agora eles têm um edit lá mostrando uma tela prévia, né? Do tipo,

**Raul Sobota:** Aham.

**Gustavo Bertolino:** eh, assinem seu contrato e só que eu não sei a mensagem que tá lá, tá? Aí ele clica, aí ele vai pro iframe da Click Sign, entendeu?

**Raul Sobota:** Tá.

**Gustavo Bertolino:** Então tem uma telinha prévia ali que poderia ter nessa tela uma mensagem, ó, sua proposta foi aprovada, você está apto a assinar o contrato agora e tudo mais, entendeu?

  
  

### **00:13:47**

  

**Gustavo Bertolino:** Então acho que atenderia, sabe? Eu tenho que ver como que tá lá essa tela, que eu não tô com nenhum lead de stage aberto agora, mas isso já poderia ser embutido nessa tela, eu acho, sabe? ao invés de ser um toaster, colocar como parte do texto ali para facilitar, sabe?

**Raul Sobota:** Tá, tô pensando aqui.

**Renan Santos:** Eh, a gente tem nessa linha que o Gustavo trouxe, tem a hubo ser uma tela nova, né? A gente pode, em vez de jogar para loading, jogar para hub. Eh, que é esse cenário inclusive de loading não deu tempo, ou caiu para análise manual, alguma coisa assim, que acho que tá aí, né? É, que não foi aprovado automático, né? Que ele caiu para análise manual. Então, tem essa opção. Mas a confirmação, eu entendi agora o ponto. Vocês estão falando que pá, eu troquei a oferta aqui e saí da tela. Eu quero ter certeza que a oferta foi trocada. Isso que seria o touche ali. A gente pode tentar colocar o touach na própria tela de review antes de redirecionar, tá? Eh, porque ali que é a conclusão, é o retorno daquela tela antes da gente redirecionar que a gente altera a proposta, que é isso aí inclusive.

  
  

### **00:14:52**

  

**Renan Santos:** Eh, aí não, aí quando tá amarelinho ele só trocou na tela, né? Mas quando ele clica em continuar ou confirmar, sei lá o que que é, é confirmar. Yeah. A gente vai fazer a request para salvar a proposta. Depois que salva a proposta que a gente sai da tela. Dá para salvar a proposta, mostrar o tost. Aí segura 3 segundos e redireciona, sabe? Alguma coisa nessa linha. Aí você consegue ter a confirmação de prop, eu não sei se o texto é esse, né? Proposta alterada, qual que é o texto exato ali, tá? Mas seria uma opção. Se não usar a hub. A hubading também, tá? igual o do processando dados ali. Eh, mas de novo, acho que se for para processando dados e for automático, faz diferença, tá? proposta para contrato. Eh, dá para testar depois fica se tá gerando essa confusão mesmo ou não. Eu tenho algumas opções.

**Erika Miwa Takahama:** Eh, só ia comentar da sugestão do Gustavo. Eh, se você clicar no meu rostinho, Raul, aí no Figma, eu tô na página como que é a tela de contrato e a com Widgets, é Widget, não, com WFAM.

  
  

### **00:15:55**

  

**Erika Miwa Takahama:** E aí tem essa mensagem assim em cima do título. Daria para mudar ela realmente colocar alguma coisa de tipo eh não sei crédito aprovado, não sei.

**Gustavo Bertolino:** é, a sua proposta foi aprovada,

**Erika Miwa Takahama:** Mas eh

**Gustavo Bertolino:** né? Porque essa é essa a informação que a gente tá eh discutindo aqui, né?

**Erika Miwa Takahama:** daria eh só que aí teria que talvez customizar isso para nossa esteira aqui de de autoequet, né?

**Gustavo Bertolino:** Угу.

**Erika Miwa Takahama:** porque a gente também tem essa tela para outras outros componentes, outros deus e não faria sentido essa mensagem em outros fluxos. Eh, mas eu acho que funciona e eu eu também não sei se eu gosto tanto do touche, tá? A gente usa pouco touche aqui na nossa no nossos componentes, assim, eu preferia acho que ou usar uma mensagem de erro daquela tela lá de sucesso que a gente tem mesmo, ou talvez realmente nessa mensagem aqui. Mas aí eh acho que é se pensar aí. M.

**Raul Sobota:** Tô voltando aqui, gente. Tô pensando, na verdade, cara, o que que a gente poderia poderia fazer, porque eu acho que assim, talvez a gente tá sendo muito, sei lá, muito conservador com alguma coisa que a gente tá falando que ela é sujeita à reanálise.

  
  

### **00:17:17**

  

**Raul Sobota:** A gente não tá falando que ela vai ser ela é sujeita, né? que ela vai passar por isso. Eu acho que o o pior cenário aqui é uma pessoa que ela é que ela é reprovada. Uma pessoa que tá aprovada e ela vai cair na tela da do contrato. Essa essa é a dor, né?

**Renan Santos:** Só Só é só um complemento aí,

**Raul Sobota:** Essa é essa hipótese.

**Renan Santos:** tá? Reprovada vai ser muito pouco provável que ela seja. Ela dita oferta dentro do que é a oferta aprovada para ela.

**Raul Sobota:** Tá.

**Renan Santos:** O ponto de voltar paraa análise, talvez cair paraa análise manual, é o valor. Eh, ela não vai, ela não vai ser reprovada. Ela pode estar pedindo um valor maior e alguém vai fazer. Eh, o risco aqui, na verdade, da até ser mais granular, tá? O risco é se a pessoa vier,

**Raul Sobota:** Ага.

**Renan Santos:** tipo, um fluxo totalmente automático e chegar aqui e aumentar o valor,

**Raul Sobota:** Так.

**Renan Santos:** porque se ele se ele passa pela pela política de contrato hoje com valor muito alto, acho que obrigatoriamente ele já cai para análise manual. Então, o problema é eu passar com valor baixo automático, chega aqui e aumenta o valor.

  
  

### **00:18:18**

  

**Renan Santos:** Eh,

**Raul Sobota:** Угу.

**Renan Santos:** aí eu teria que cair para uma análise manual. Essa análise análise manual é só uma conferência, é só para garantir que a automática realmente não errou em nada e a gente não tá liberando o valor muito alto de forma

**Raul Sobota:** Sì.

**Renan Santos:** errada para alguém. Por exemplo, a gente fez uma implementação de Q e o IQ tá incorreto e vai pagar a pessoa ou sei lá, alguma implementação errada, algum ajuste errado que a gente fez aqui, talvez tá passando o valor muito alto.

**Raul Sobota:** Угу.

**Renan Santos:** Então é questão de risco só, tá? Eh, mas a pessoa não vai ser reprovada. Que pode acontecer cair para uma análise manual e demorar um pouco, demora um pouco para ela ser aprovada. Essa acho que é o é o pior cenário assim, tipo, para pessoa, porque ela vai cair para uma análise de de formalização. Hoje é rápido a análise de formalização, tá? A gente não demora tanto para fazer uma análise porque são poucos casos, mas num volume grande pode levar. A gente não tem ideia do tempo que levaria aqui, tá? Até a pessoa ser atendida. Então é difícil ter essa previsão, mas mas é só esse ponto, tá?

  
  

### **00:19:08**

  

**Renan Santos:** Ela não vai ser reprovada,

**Raul Sobota:** Так.

**Renan Santos:** ela vai voltar lá pra etapa de análise de de análise manual

**Gustavo Bertolino:** contrato formalização.

**Renan Santos:** lá de formalização. Quando for aprovado lá manualmente, a gente passa automático direto pro contrato. Daí sem passar para revisão.

**Mateus Alcova:** Mas isso pode gerar um refluxo daí, né? De certa forma?

**Renan Santos:** Não é impossível,

**Mateus Alcova:** Não,

**Renan Santos:** cara. Não é impossível.

**Mateus Alcova:** não é impossível não é impossível.

**Renan Santos:** É porque se eu falei, a gente tá fazendo uma conferência. Se a gente for fazer uma conferência e verificar que tem algum problema, alguma inconsistência de que a política de política automática ali, né, a aprovação automática propõe incorretamente e tem que fazer algum ajuste que depende de algum refluxo, então é vários cenários para chegar nisso, tá?

**Mateus Alcova:** para chegar nisso,

**Renan Santos:** Mas pode acontecer,

**Mateus Alcova:** né? Faz sentido.

**Renan Santos:** pode acontecer de ter um refluxo. Aí talvez tem que ser um pouco mais complexo a nossa regra, tipo, de ah, quando rolar o refluxo, talvez eu tenha que passar pela revisão de revisão de novo, sabe?

  
  

### **00:19:56**

  

**Renan Santos:** Revisão, a tela de revisão de novo. Mas eu começaria assim, tá? A gente vai testando ver se vai acontecer muito ou não. Não, eu não acho que acontece muito assim de alguém que já foi aprovado, principalmente na análise automática, porque se for aprovado na automática, ele já tem muito pouca restrição de cair na manual e não ser aprovado na manual.

**Raul Sobota:** Так.

**Renan Santos:** Se ele já foi aprovado na manual anteriormente, ele já teve uma conferência, eh, não olhar o valor valor mais alto ali, mas já teve uma conferência. A diferença que vai cair de novo pra mesma conferência. Uma coisa talvez interessante pra gente ter aqui eh colocar uma nota de quando a pessoa alterar a oferta para para quando cair para formalização, análise manual, eles saberem porque que voltou para eles lá, né? Porque o fluxo deles não fica tão claro hoje ali do o que que rola, tá? Acho que isso seria interessante ali para mas também opcional, tá? Pro futuro aqui, mas não vejo muito problema. Eu ia até comentado o que o R falou lá. Acho que talvez a gente tá sendo muito preciosista assim, tipo, de achar que o usuário vai ficar muito confuso agora. A gente não tem muita certeza ainda, né?

  
  

### **00:20:58**

  

**Renan Santos:** Pode ser que ele fique, mas a gente não sabe ainda com em quais cenários.

**Vinicius Rodrigues:** Não, não tem como medir isso, né?

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Tipo,

**Renan Santos:** difícil. É, você vai você vai medir, tipo, sei lá, você vai ter muita gente chegando em contrato e não assinando. Aí ela não tá assinando porque, sei lá, ficou na dúvida de qual que é a oferta, mas a oferta tá lá no contrato, se ela rolar lá vai tá a mesma coisa que ela selecionou aqui, tá lá, ela consegue verificar essa divergência.

**Vinicius Rodrigues:** desculpa lá. Yeah.

**Raul Sobota:** Não, acho que o o quant é difícil teria meio uma hipótese. Assim, se igual o Rena falou, poucas pessoas eh assinassem o contrato, daria para pegar um quality, tipo, fazendo uma uma pesquisa ali, perguntando, né, conversando com as pessoas e tentando identificar tipo essa dor. Mas só mais um ponto aqui sobre essa essa questão. Eu acho que a gente tá eh o foco é esse daqui, essa galera que vai que editou em alguma coisa e ela tá sujeita a reanálise. E a nossa hipótese que isso possa causar um ruído se a pessoa for direto para pro contrato. Mas pelo que eu entendi, essas pessoas aqui eh pode ser que elas elas sejam aprovadas direto e aí vai

  
  

### **00:21:58**

  

**Gustavo Bertolino:** Угуm.

**Raul Sobota:** pro pro contrato e aí entra esse caso. Mas tem essa hipótese também, essa não é nem hipótese, né, essa possibilidade dela não ser aprovada automaticamente. Não sei como que qual que seria mais provável, né? Mas ela ela veria isso daqui. Suas informações estão em análise e a gente vai te avisar. Depois ela é aprovada e daí quando ela clicasse aqui, ela não vai mais pro resumo, ela pula direto pro contrato. A não ser que aqui a gente desse esse feedback, a gente aproveitasse a hubo. Então, olha, você, a gente não fala isso, né, no que a pessoa está numa análise manual, mas a gente tá falando que a gente tá analisando suas informações, que foi a edição do do resumo do contrato. Se a gente conseguisse personalizar aqui também pode poderia ser um caminho, tipo falar:"Olha, só, né, essa proposta que estava em reanálise foi aprovada e agora você vai pra assinatura do contrato."

**Mateus Alcova:** aquele textinho lá de contrato que nem a Érica mostrou, daria para colocar cair no topo, talvez, né?

**Renan Santos:** Mas daria trabalho, cara, porque você que que acontece quando eu reviso a proposta, eu vou jogar pro formalization análise.

  
  

### **00:23:06**

  

**Renan Santos:** Se formalization análise for concluída, eu já vou criar step de contrato. É isso, né?

**Gustavo Bertolino:** Ja. Exato.

**Renan Santos:** O fluxo ali trabalho

**Gustavo Bertolino:** O backof se aprovou, ele vai cair direto lá pro pros steps seguintes e aí se der tudo certo,

**Renan Santos:** no boa.

**Gustavo Bertolino:** ele vai cair, ele vai pra pra tela de contrato.

**Renan Santos:** Porque daí a gente tem um problema de time, né? Enquanto tá enrodando formalization análisis, eu tenho que mostrar um load, tenho que mostrar ali que tá em análise, seria um texto em análise. Eh, eu posso jogar para hub, então quando tiver em análise, eu colocar sua proposta tá em análise, alguma coisa assim, que ele vai estar sem o contrato disponível. Eh, só que quando mudar o status para contrato, eu não sei que foi por causa de uma revisão de oferta. Eu sei que o contrato tá ativo. É esse texto aí, ó. contrato se seu crédito. Não faz sentido eu adaptar o texto, porque eu não tenho uma step específica desse cenário. É, e essa tela tá na Step de contrato só, entendeu? Teria que fazer uma verificação a mais para saber se teve alteração de ofertas, se passou pela revisão, tipo, dá para fazer, cara, mas dá um dá um trabalhinho assim e vai ficar meio confuso, tá?

  
  

### **00:24:07**

  

**Renan Santos:** o o fluxo ali. Eh, eu eu iria com texto

**Mateus Alcova:** Eh, talvez

**Gustavo Bertolino:** É, eu eu ainda vou pelo caminho da nova tela de assinatura, ela tem um texto que acomode isso, sabe? Tipo, ó, sua proposta foi aprovada. Então, se ele caiu naquela tela, a premsacia é que ele passou pela aprovação lá da condição que ele escolheu, independente se ele editou, se tava em reanálise ou ou não, entendeu? Eu entendo que se ele cai na e mesmo no cenário da hub, se ele cai na hub de repente e e de repente aparece o botão de assinar contrato, ele já tinha feito a revisão de proposta ali, ele já tinha feito uma uma revisão com edição de proposta. Então ele tá ele ele tá ciente de que ele eh confirmou ali que tava em reanálise e quando veio o quando apareceu o botão para ele, aí essa tela prévia poderia informar ele que de que a proposta foi aprovada. Acho que isso, na, no meu entendimento, resolveria esse, esse esse buraco que vocês estão vocês estão eh preocupados, né, de o cliente ter algum tipo de de lacuna ali.

**Renan Santos:** É que essa tela prévia, ela tem que ser uma step nova, cara.

  
  

### **00:25:21**

  

**Gustavo Bertolino:** Não,

**Renan Santos:** Ou a gente vai, ou a gente vai a tela prévia que você tá falando,

**Gustavo Bertolino:** mas a tela prévia já existe de de assinatura.

**Renan Santos:** é de falar que eu que alterou a oferta. Então,

**Gustavo Bertolino:** De assinatura.

**Renan Santos:** mas aí eu aí eu tô modificando o o componente de contrato para usar uma referência de uma outra componente ali de oferta

**Gustavo Bertolino:** Não, não, eu eu não, eu não quero mudar nada da implementação, não. Eu quero simplesmente colocar na tela prévia de assinatura a informação de que a proposta foi aprovada naquele caminho que a gente tinha falado agora, tipo, tipo, em vez de tentar colocar alguma alterar algum tipo de step ali na tela prévia de assinatura de contrato, colocar a informação de que a proposta foi realmente aprovada, independente de ele ter feito ali a edição de contrato ou não, ou independente de ele ter passado por uma análise manual,

**Renan Santos:** A tua sugestão é ter um um texto fixo nessa Essa tela aqui,

**Gustavo Bertolino:** em qualquer situação ele isso não é essa Essa tela tá,

**Renan Santos:** igual a Era tinha falado lá, em vez de falta pouco.

**Gustavo Bertolino:** é a outra lá que a gente já tem. Essa tela tá defasada,

**Renan Santos:** Ah, sim, sim.

  
  

### **00:26:11**

  

**Gustavo Bertolino:** por isso que é importante a gente atualizar aí.

**Renan Santos:** Beleza. Beleza. aquela K que eu tinha mostrado que é uma anterior.

**Gustavo Bertolino:** Aqui isso, aquela tela é a tela, a nova experiência de assinatura. Nela tem aquela tela que ele confirma e aí ele vai pro iframe de da Click Sign, onde ele realmente assina. Então lá poderia acomodar essa informação e e seria uma uma oportunidade para remover essa lacuna que que a gente tá discutindo, pelo menos no meu entendimento, tá? Aí não teria tantas mudanças drásticas.

**Renan Santos:** Ja.

**Gustavo Bertolino:** Aí se a gente quer evoluir alguma coisa ali, mudar e realmente deixar mais redundante a informação, aí a gente poderia evoluir a a o fluxo ali, mas por hora a gente poderia atacar naquela tela ali, sabe? Colocar um texto fixo mesmo.

**Raul Sobota:** Eu concordo porque eu acho que é uma solução simples assim para quem passa liso lá vai meio

**Gustavo Bertolino:** Isso.

**Raul Sobota:** que ah meio redundante talvez porque a pessoa já tava ali, já tava tudo aprovado e ela vai ir lá de novo ver que tá aprovado, mas para quem passa por isso daí pode ser um reforço de que deu certo, que ia paraa reanálise, né?

  
  

### **00:27:15**

  

**Raul Sobota:** Então,

**Renan Santos:** É, então a gente teria que então alterar eh revisar com contract ali o texto, tá? Da do componente de contracto que Érica consegue alinhar. É, na verdade cont Érica, né? Então já já própria Érica avalia ali se dá para usar esse texto em

**Gustavo Bertolino:** Já deu

**Renan Santos:** todos os cenários. Se tiver que fazer uma verificação para ver se é autoep para mudar o texto, até não é tão problemático, porque eu lembro que a gente teve que fazer isso na nessa tela aqui, por exemplo. Eu não sei se na nova é necessário, tá? Porque nessa aqui tinha um esquema de falar que você vai receber SMS e na outra BU não era SMS, era e-mail. Então já tinha uma verificação de BU lá. Eh, não sei se na nova foi feito algo assim, mas se já foi feito aqui, talvez não seja complexo fazer lá, tá? Eh, assim, beleza, se todo mundo concorda, OK? Eu ainda acho muito preciosismo, tá? Eu acho que uma frase que o usuário vai passar batido não não faria diferença, tá? Mas eh acho que vale colocar, se for possível ali a gente pelo menos eh se resguarda aqui caso ocorra ali, tá?

  
  

### **00:28:19**

  

**Renan Santos:** Aí não precisa de t, não precisa da modificação, seria só alterar a frase de de contract lá para E aí outro outro ponto, Érica, daria para ficar fixo, né? Eu não preciso colocar essa frase só quando passar por edição na tela de revisão, só quando editar a proposta,

**Erika Miwa Takahama:** Eh,

**Renan Santos:** tipo todos os cenários.

**Erika Miwa Takahama:** dependendo do texto, acho que dá para deixar padrão.

**Renan Santos:** É que se for sua proposta foi aprovada.

**Gustavo Bertolino:** É porque a proposta é aprovada,

**Erika Miwa Takahama:** Eh,

**Renan Santos:** É,

**Gustavo Bertolino:** não vai, não vai para outras BU, não vai interferir, né?

**Renan Santos:** é que na por que que eu acho até o Vini falando que é que é chato? Mas cara, é que se você olhar o processo fluido mesmo, você tá ali, editou tua oferta, leu lá proposta reanálise, você confirmou, você confirmou, você foi para contrato. Eh, cara, do ponto de vista do usuário, é muito pouco provável que ele pens:"Pô, será que a minha oferta foi alterada mesmo para gerar o contrato? Era anterior ou não?" tirou o contrato. Erro você tem que fortalecer, tipo, cara, não consegui alterar tua oferta, que era o que você esperava.

  
  

### **00:29:18**

  

**Renan Santos:** Eh, gereito contrato errado, alguma coisa assim, né? Contrato oferta anterior. Aí, beleza. Mas pegando pelo fluxo, acho que tipo é muito pouco, eh, enfim, acho que não não geraria essa dúvida, mas de novo, achismos, tá?

**Erika Miwa Takahama:** Mas e por exemplo,

**Renan Santos:** Eh,

**Erika Miwa Takahama:** se eu sou um usuário que eu editei umas condições aí salvei, mas na verdade, putz, esqueci, eu queria trocar de novo.

**Gustavo Bertolino:** Não,

**Erika Miwa Takahama:** Ele não vai conseguir voltar.

**Gustavo Bertolino:** mas aí é aí é edição. Ô Érica, aí ele volta na edição ali sem ainda sem ainda ter confirmado.

**Renan Santos:** a gente tinha discutido isso, né? Se a gente ia deixar ficar em loopling ali, toda hora que edita, volta pra proposta, edita e volta de novo. Ou se a gente deixar editar uma vez, pelo que eu tô entendendo aqui, a gente fez uma vez só, né?

**Gustavo Bertolino:** Não,

**Raul Sobota:** É uma vez.

**Gustavo Bertolino:** vejam A gente pode,

**Raul Sobota:** M. É.

**Gustavo Bertolino:** ele pode simular quantas vezes ele quiser dentro do modal ali, mas uma vez que ele confirmou ali,

  
  

### **00:30:02**

  

**Renan Santos:** Tá.

**Gustavo Bertolino:** aí não tem como voltar.

**Renan Santos:** É isso. Depois de confirmar, é que em teoria depois de confirmar a gente faz ele voltar aqui, Érica, mas ele não sabe para ele, ele tá confirmando para ir pro contrato. A gente roda um load ali e genérico, porque a gente não é que a gente voltou uma etapa, a gente tá rodando de novo a análise, sabe?

**Gustavo Bertolino:** Ja.

**Renan Santos:** Não é necessariamente voltar. Ele não vai voltar e refazer o que ele teve que fazer. a gente só tá rodando uma etapa de análise automática de novo, que eventualmente pode gerar uma uma etapa de análise manual se não for aprovada, que eventualmente pode gerar um refluxo de outras coisas, mas não é necessariamente que ele está voltando atrás e vai refazer a mesma coisa, sabe? A gente inclui uma análise nova ali.

**Erika Miwa Takahama:** Eu não sei se é um comportamento meio estranho, parando para pensar agora, porque você tá numa tela, a de revisão, você abriu um modal em cima que é de para eh alterar a edição. E aí quando você clica em confirmar, a gente tá direcionando ela para uma outra tela extremamente diferente, assim, que é o longe,

**Renan Santos:** Não tem.

**Erika Miwa Takahama:** né?

  
  

### **00:30:59**

  

**Renan Santos:** Você abre o modal, seleciona uma oferta nova, conclui e fecha o modal. A conclusão é dentro do modal. fechou o modal, ele vê já o resumo de novo, que é alteração.

**Erika Miwa Takahama:** Ah, tá, tá, entendi.

**Renan Santos:** Então, ah,

**Erika Miwa Takahama:** Tá,

**Raul Sobota:** O modal não é confirmar,

**Erika Miwa Takahama:** agora ficou claro.

**Renan Santos:** acho que acho que

**Erika Miwa Takahama:** Tá,

**Raul Sobota:** ele é salvar as alterações.

**Erika Miwa Takahama:** beleza.

**Raul Sobota:** Então você fica simulando ali quando você,

**Gustavo Bertolino:** Eh, Ja.

**Raul Sobota:** tipo, ah, essa que eu quero, gostei dessa aí você salva,

**Erika Miwa Takahama:** Ah, perfeito.

**Raul Sobota:** aí atualiza o teu resumo do contrato dele,

**Erika Miwa Takahama:** Tá

**Raul Sobota:** muda a tagzinha ali e tal.

**Renan Santos:** cara, isso aí, isso aí é ótimo, tá? Do que eu tinha falado, até melhor do que a ideia que eu tinha dado antes lá, tá? Eh, aqui você já tem a confirmação de que a proposta foi alterada, tá? Na hora que você fecha o modal, nem precisa fazendo clique aqui. Que seria o caso do Toucho. A sua proposta foi alterada.

  
  

### **00:31:37**

  

**Renan Santos:** É que eu que eu entendi que vocês querem aprovado, né? Mas é isso.

**Raul Sobota:** Isso.

**Renan Santos:** Sua proposta foi alterada já dá para saber que essa é proposta nova, sabe? Não vai voltar. Talvez aqui que gera dúvida do sujeito a reanálise. Como tá sujeito a reanálise aqui, pode ser que a pessoa pense:"Pô, ainda não tá certo que esse 47 vai cair". Aí talvez que gera dúvida lá, tá? Aí eu concordo que putz, teria que ter uma confirmação depois, tá? olhando para esse para esse fluxo aqui, mas não não mexeria em nada, tá? Para mim mantém assim e a gente coloca lá no contrato a confirmação lá, a proposta provada, enfim. Eh,

**Vinicius Rodrigues:** Eh

**Renan Santos:** mas só para ter essa confirmação, tá? O que dá para fazer também é ele quer um reforço desse bloco aqui de proposta lá naquela primeira tela do seu contrato, mesmo componente aqui, sen

**Erika Miwa Takahama:** Não sei se eu entendi a a própria mensagem da

**Renan Santos:** esse cardzinho, um cardzinho que é o resumo da o quanto recebe,

**Erika Miwa Takahama:** Ah,

**Vinicius Rodrigues:** อ

**Renan Santos:** parcela e taxa,

  
  

### **00:32:30**

  

**Erika Miwa Takahama:** lá no corporante de contrato.

**Renan Santos:** é um pouco antes do do antes de exibir o contrato lá.

**Erika Miwa Takahama:** Não sei porque ele vai ver as condições de novo. acabou de ver, né? E aí vai saber, ah, não, eu quero clicar alguma coisa para, sei lá,

**Renan Santos:** É que ele vai ter que clicar lá,

**Erika Miwa Takahama:** editar de novo.

**Renan Santos:** né? Já tem lá a tela que ele tem que clicar lá também de novo.

**Erika Miwa Takahama:** Não, mas você tá falando de trazer esse bloco de valores lá pro de contrato Eu

**Renan Santos:** É para essa aqui, ó. assine seu contrato para finalizar pedido. Acho que é muita coisa aqui. Muita coisa.

**Erika Miwa Takahama:** acho que é melhor manter o foco aqui das orientações. O usuário já nem lê as orientações hoje em dia. Imagina com outro bloco aqui.

**Gustavo Bertolino:** É, eu só levantei o ponto de colocar o a proposta aprovada aí para tentar salvar esse caminho ainda de ter essa informação redundante, mas para mim eu também eu seguiria da maneira como está, tá?

**Renan Santos:** É só o Vir que vai ler isso aí.

**Gustavo Bertolino:** Yeah.

  
  

### **00:33:23**

  

**Vinicius Rodrigues:** Pô, Vin é chato, hein, cara. Pô, se você quiser, se vocês quiserem testar algum design que é que é muito muito específico, me chama que eu vou falar não, ó, para mim não ficou claro, mas brincadeiras à parte, de toda forma, mais à frente ele vai ter as mesmas informações no contrato,

**Renan Santos:** Ja.

**Vinicius Rodrigues:** né? Então, não dá para negar que ele não sabia e tudo mais. Eu só parece que a gente convergiu aqui, né, para pra solução. Só uma um um uma sugestão. Eh, eu acho que talvez no futuro daria pra gente aproveitar aquela própria tela de loading para mostrar as para mostrar informações muito na pegada do iFood, sabe? Pô, ele já vai ver aquela aquela tela de load enquanto a análise tá sendo processada. Talvez ali já daria para dar algum alguma dica do que vai acontecer, tipo, ah, estamos atualizando sua proposta, logo mais você vai seguir pr assinatura de contrato, então aproveitar aquele espaço que já que ele já tem a atenção retida ali, né? Então fica a dica aí para talvez a gente possa adotar essa abordagem em alguma vez. M.

**Raul Sobota:** Acho que é um ponto excelente assim, porque hoje em dia a gente vai muito pro genérico que funciona, mas acho que daria para reforçar mais assim, tipo, estamos confirmando suas condições, depois atualiza para estamos preparando o seu contrato, na hora que você cai no contrato já tá contextualizado,

  
  

### **00:34:46**

  

**Renan Santos:** Olha

**Raul Sobota:** né? Você já deu,

**Gustavo Bertolino:** Угу.

**Raul Sobota:** já falou tudo isso durante ali.

**Renan Santos:** aí, eu já dei a ideia da hub se tela de load, hein, cara. Vocês não gostaram lá atrás, será que vamos voltar com ela aí? Boa, pessoal. Você falou do iFood, cara, eu pedi hoje e a tela de load tem uns bonequinhos andando assim, ó, carregando as comidas e tal.

**Gustavo Bertolino:** É,

**Renan Santos:** Isso que eu falei lá, bota o carrinho acelerando ali.

**Gustavo Bertolino:** e acho que aquilo não é um uma coisa só do front, né? É uma coisa que ele vai se baseando no que ele vai carregando no back end, né?

**Renan Santos:** Mais ou menos. A gente dá um fake ali, mas é quase isso só,

**Mateus Alcova:** Ja.

**Renan Santos:** aliás, saber também, tá? O load no m lá que ele fala, estamos fazendo não sei o quê, estamos fazendo sei o quê. Cara, às vezes o bec já foi e ele tá fazendo ali só para poder ter as frases todas, porque você tem que dar tempo da pessoa ler as frases. Então, a gente a gente já fez isso aqui também, tá, de a já, já teve essa ideia já.

  
  

### **00:35:41**

  

**Renan Santos:** Eu falei:"p\*\*\*\*, mas o load é muito rápido, pessoal, mas não dá para segurar um pouco para dar tempo de ler a frase para dar?" A gente já ter

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Tem que tem que ser no tempo do usuário,

**Renan Santos:** visto isso.

**Vinicius Rodrigues:** né? Às vezes,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** às vezes o processamento é muito rápido,

**Gustavo Bertolino:** pô.

**Vinicius Rodrigues:** mas o usuário tem que tem que entender, ter tem que ter tempo para ler.

**Renan Santos:** E cara,

**Vinicius Rodrigues:** Eu como eu como gosto de ler,

**Renan Santos:** mas é,

**Vinicius Rodrigues:** tem que ter tempo para ler.

**Renan Santos:** mas a a ECR roua de falar, cara, mas era um conceito de design. Você eh mesmo quando é muito rápido, você tem que dar um você tem que usuário tem que achar que alguma coisa está acontecendo, alguma coisa assim, cara, que era o conceito que a gente usou lá atrás, tá? Mas veio do designers que a gente tinha que deixar lento, não era área de negócio, cara. Deve ter sido o Aquino lá. O Aquino deve ter vindo vindo com essa ideia de algum lugar.

**Raul Sobota:** Ah, certeza.

**Renan Santos:** Boa, pessoal. Aí eu ia só acho que a dição é isso, tá?

  
  

### **00:36:26**

  

**Renan Santos:** Aí fechou pros designers aqui. Pedir só pros de ficarem pra gente ver ali só o que falta de tesque. Eh, a gente já libera vocês para só para garantir que a gente fecha até quando a gente fecha aí, porque daí tem dois temas novos paraar e

**Vinicius Rodrigues:** Ô, ô, Renan, eh, eh, tem, tem. Ah, a Érica saiu. Eu ia falar da telinha lá, né? Não precisaria alinhar com ela o layout paraa edição da da confirmação de

**Renan Santos:** hotel.

**Vinicius Rodrigues:** alienação.

**Renan Santos:** Ah, não.

**Vinicius Rodrigues:** É isso.

**Renan Santos:** A gente lê alta e manda para ela confirmando

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Então eu eu tô seguindo o mesmo padrão do da do da aba de garantia.

**Vinicius Rodrigues:** perfeito. Ah, não. Show. É que também não tem muita margem para onde ir,

**Gustavo Bertolino:** V é

**Renan Santos:** isso.

**Vinicius Rodrigues:** né? É, é um campo com salvar.

**Renan Santos:** Isso é uma aba embaixo.

**Vinicius Rodrigues:** Fechou. É verdade. Perfeito.

**Renan Santos:** Uma aba embaixo igual aquela com campo lá que acho que fica na mesma na mesma coisa.

  
  

### **00:37:06**

  

**Vinicius Rodrigues:** É verdade. Perfeito.

**Gustavo Bertolino:** fica na mesma aba e é um campo a mais ali que que vai ser colocado.

**Vinicius Rodrigues:** Perfeito. Mas aí é outro salvar, né? Não é um salvar pros dois campos.

**Renan Santos:** É outro lá.

**Gustavo Bertolino:** É outro salvar.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Eu

**Vinicius Rodrigues:** E aí que tá? Precisa se salvar.

**Gustavo Bertolino:** Então é um salvar, mas ele tipo ele vai acionar só o que é o o só o campo de alienação, né?

**Renan Santos:** faria separado, cara. O outro campo tem o esquema de salvar proposta,

**Gustavo Bertolino:** Dois botões.

**Vinicius Rodrigues:** Eh, perfeito.

**Gustavo Bertolino:** Ah,

**Renan Santos:** tem outras coisas. Faz separado.

**Gustavo Bertolino:** é.

**Renan Santos:** Por isso que eu eh a gente pode falar disso agora. Se você tiver um link fácil aí de algum link de uma análise, eu já abro aqui também, a gente vê junto, tá? Eu vou abrir o board primeiro aqui, só pra gente ver o acho que tava falando de edição de proposta.

**Gustavo Bertolino:** Deixa eu ver se isso.

**Renan Santos:** Agora é começar por ele então, porque a gente tem aqui eh tá em aberto aqui, tem esse desenvolvimento.

  
  

### **00:37:54**

  

**Renan Santos:** Esse aqui é o que você comentou, né, Mari, que vai passar para alguém. Aí tem que ver quem puxa ali, se é o Vini, se é um o eh esses remover de ID, imagino que seja rollout já. Então pula ele t que a gente tava conversando agora vai morrer, dá para cancelar ele então e a gente combina ali com a Erica, porque lá em cont, putz, talvez tem que alinhar com contract lá pra gente fazer ners lá, mas p\*\*\*\* uma troca de frase cara, não acho que vai precisar, tá? Aí Aurelio lá, mas do nosso lado morre aqui, não precisa mais assim proposta provável. E daí tinha que esse mapear eventos, cara. Não sei porque que ele tá nesse épico, que é o que tá em validação lá com com o Renato. Eh, depara de eventos da EST. Ah, tá. Eu lembro o que que é isso aqui. Tá, tá. Mas já tá em validação. Acho que não é blocker pra gente. Então, no fim não tem nada mais, né? É fechar essa tesque aqui. Essa aqui vai ser cancel. Já vou cancelar agora.

  
  

### **00:38:50**

  

**Vinicius Rodrigues:** tá bem, né?

**Renan Santos:** Вот

**Vinicius Rodrigues:** porque eh eu já fiz a já já validei, né? Mas é importante a gente eh fazer uma validação completa agora do do usuário trocando a proposta, a proposta, perdão, para isso gerar uma um uma nova versão da LAP e ser capturado pelo DIF, que é o DIF que que faz a persistência. Então, persistência não, perdão, é o DIF que que decide decide o fluxo ali a partir da mudança ou não da proposta,

**Gustavo Bertolino:** Vai,

**Vinicius Rodrigues:** né? Perfeito.

**Mateus Alcova:** Muito bom, Vini. Acho que acho que tem vários cenários, tão, né? Tipo os os tipos do cliente também. A a você tem débito,

**Renan Santos:** Так.

**Mateus Alcova:** esse tipo de coisa influencia também, né? Igual a dúvida da Mari.

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** não, mas espera aí.

**Mateus Alcova:** Tá,

**Gustavo Bertolino:** Se tem débitos aí não entra no escopo aqui do edição, né?

**Vinicius Rodrigues:** É aquibição já tá já tá feito, né?

**Mateus Alcova:** tá.

**Vinicius Rodrigues:** que é onde débitos é verdade onde aparece

**Renan Santos:** Foi mal, eu tô eu tô cancelando a teste lá, mas eu deixei um comentário para explicar o por que a gente tá cancelando.

  
  

### **00:40:08**

  

**Vinicius Rodrigues:** ô ô. Eu tô mais preocupado agora é com putz é com com os cenários eh o com cenário de Greyzone,

**Renan Santos:** É fluxo.

**Vinicius Rodrigues:** porque pro pro cara que foi aprovado na política de contrato, tá tudo certo, né? Ele foi aprovado a primeira vez, cai paraa revisão, se ele alterar, a gente executa novamente a política e ele vai ser aprovado novamente. Mas pro cara que Oi,

**Renan Santos:** Não automático. Não necessariamente automático.

**Vinicius Rodrigues:** desculpa.

**Renan Santos:** Depende do valor. Se ele jogar um valor mais alto, ele cai paraa análise manual,

**Vinicius Rodrigues:** Não, perfeito.

**Renan Santos:** tá?

**Vinicius Rodrigues:** E é se é para esse caso, se cair GRE zone, fica fica claro que é porque a proposta ultrapassou o limite ali, mas e pros cenários eh que ele recebeu que ele recebeu ele na primeira execução da política identificou um grayzone eh de algo que é tratado manualmente. E aí quando ele for passar pela revisão e mudar a proposta, o GRON vai aparecer de novo, porque tem alguns grayzones que a gente trata manualmente, mas o GRON não sai. Eh, não dá, não dá, não dá nem tempo, né, da da do birô eh eh para reprocessar isso.

  
  

### **00:41:11**

  

**Vinicius Rodrigues:** E aí, como fica pro analista, ô Renan?

**Gustavo Bertolino:** Você

**Vinicius Rodrigues:** Tipo, ele vai pegar o lead e vai ficar na e se for outra pessoa, né, ele pode ficar na dúvida se aquele se aquele caso já foi tratado. Pode gerar duplicidade de trabalho.

**Gustavo Bertolino:** fala que não vai ter uma marcação ali para analista saber que que é uma simples reexecução da da política por conta

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** de alteração de proposta.

**Renan Santos:** É, então aí aí que eu falei da nota,

**Vinicius Rodrigues:** F.

**Renan Santos:** tá? Acho que a gente pode incluir nas notas eh que o usuário fez uma alteração de proposta na revisão de na tela de revisão. Aí ele sabendo desse padrãozinho, tipo, ó, sei lá, alterou proposta na tela de revisão e caiu para reanálise, sei lá, alguma coisa assim. Eh, é que caiu para reanálise, a gente não vai saber ainda, né? Mas enfim, eu Só coloca nas notas lá. A gente fez alteração da proposta, eles fica fica claro, cara. É, notas vai ser praticamente uma linha do tempo, tá? É a nossa comunicação do sistema com as pessoas, das pessoas entre as pessoas.

  
  

### **00:42:08**

  

**Renan Santos:** É o que a gente faria no MDO. Alguém ia pedir para nós, pô, mas quando o usuário ter oferta, não dá para colocar na linha do tempo aqui pra gente saber que usuário troca oferta? Dá. É isso. Notas.

**Vinicius Rodrigues:** Mas,

**Renan Santos:** seria o mesmo cenário.

**Vinicius Rodrigues:** mas aí a gente já faria isso agora nessa entrega.

**Renan Santos:** Eu acho que, cara, não, eu não bloquearia a entrega para fazer isso. Dá para deixar a tesc ali, ela não é blocker, tá? Sobe sem ela. Mas aí sim, quando o usuário editar a oferta na se possível, cara, quando ele confirmar só, né? Não não para cada edição de oferta, ele pode lá simular várias vezes. Quando ele confirmar,

**Vinicius Rodrigues:** Sim,

**Renan Santos:** nessa confirmação a gente pega a proposta nova e coloca nas notas lá. A cliente fez a operação de proposta.

**Vinicius Rodrigues:** sim. Até porque a gente só identifica mudanças persistidas, né? Mudanças ali em tela a gente não nem consegue recuperar,

**Renan Santos:** Mudança ali é persistiva pelo.

**Vinicius Rodrigues:** não. Aquele lá a gente não persiste, né? São simulações feitas direto com pricing,

  
  

### **00:42:56**

  

**Renan Santos:** Olha,

**Vinicius Rodrigues:** mas a gente não tem isso.

**Renan Santos:** eu acho que quando salvar, Sim. A gente abre o modal, altera a oferta e salva. Esse salvar já salvou na lápis.

**Vinicius Rodrigues:** Ah, não. Perfeito. Esse salvar sim.

**Renan Santos:** Beleza.

**Vinicius Rodrigues:** Não é esse que a gente quer. É esse. Quando ele salvar,

**Gustavo Bertolino:** Não, pera aí. Confirmar é o que a gente vai usar para colocar em notas.

**Renan Santos:** S.

**Gustavo Bertolino:** O salvar alterações vai ficar ali em loop,

**Renan Santos:** Isso é,

**Vinicius Rodrigues:** não.

**Renan Santos:** mas assim,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** ó,

**Gustavo Bertolino:** entendeu?

**Renan Santos:** salvar alterações,

**Vinicius Rodrigues:** É isso mesmo.

**Renan Santos:** ele sempre que eu salvar guarda na lápis. Se eu abrir de novo modal salvar, ele vai guardar pr de novo na lápis.

**Vinicius Rodrigues:** Não. Perfeito.

**Renan Santos:** Ali é nesse fluxo. Quando eu confirmar lá na tela de revisão mesmo ali que eu quero gravar em notas, o usuário alterou a proposta. Se ele não alterou, não coloca nota nem nada, ele vai direto para contrato. Acho que seria só ali,

  
  

### **00:43:32**

  

**Vinicius Rodrigues:** Hum. Desculpa,

**Renan Santos:** tá?

**Vinicius Rodrigues:** mas acho que eu não entendi. Eh, porque a a mudança da proposta acontece quando ele clica lá em salvar alterações.

**Renan Santos:** Isso.

**Vinicius Rodrigues:** Isso é então nesse momento que deveria disparar a altera a a publicação em notas.

**Renan Santos:** Então eu não, eu eu não queria fazer aí porque se ele ficar alterando várias vezes,

**Gustavo Bertolino:** Mas aí eu vou eu eu vou Exato.

**Renan Santos:** eu vou botar várias notas,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** entendeu?

**Vinicius Rodrigues:** entendi.

**Mateus Alcova:** várias notas, né?

**Vinicius Rodrigues:** Então,

**Mateus Alcova:** É isso mesmo.

**Vinicius Rodrigues:** você quer,

**Renan Santos:** Aí eu

**Gustavo Bertolino:** E assim o front ele sa o front ele sabe quando teve uma alteração ou não de proposta,

**Vinicius Rodrigues:** você quer.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Tá,

**Gustavo Bertolino:** No salvar,

**Vinicius Rodrigues:** então.

**Renan Santos:** isso,

**Vinicius Rodrigues:** Sim, perfeito. É quando concluir a step,

**Gustavo Bertolino:** no confirmar.

**Vinicius Rodrigues:** né? A step concluída com a mudança de propósito, a step de review.

**Renan Santos:** mas aí você abriu um bom ponto agora, Gustavo. Fronte salvaria em notas?

**Gustavo Bertolino:** O front acionaria o subcurso notas lá da LAP e faria salvar isso lá em

  
  

### **00:44:11**

  

**Renan Santos:** Eu acho que eu acho que tem que tá

**Gustavo Bertolino:** notas.

**Renan Santos:** no bolo ali do que o back faz, cara.

**Vinicius Rodrigues:** Será?

**Renan Santos:** Já o o sal o confirmar deveria só confirmar porque ele vai concluir uma step. Fronte não chama nada no confirmar, né? Hoje ele só conclu,

**Mateus Alcova:** Sì.

**Gustavo Bertolino:** Isso.

**Renan Santos:** né? Ele deveria concluir step e quem tá eh reagindo a isso que deveria colocar nas notas, né?

**Vinicius Rodrigues:** O o problema é que que quem salva é propôel e proposalo, esse salvar é o mesmo salvar da tela de oferta.

**Mateus Alcova:** Ne.

**Vinicius Rodrigues:** Então a gente estaria colocando dentro de propôo regras de quando salva ou não ou não em notas.

**Renan Santos:** Mas é que tem duas coisas aí,

**Mateus Alcova:** M.

**Renan Santos:** né?

**Mateus Alcova:** M.

**Renan Santos:** Eu tenho salvar, ó, tô salvando a proposta ali no modal, alterando várias vezes. Eu não fiz nada, não tô colocando em notas,

**Vinicius Rodrigues:** Ah\!

**Renan Santos:** eu tô passando por proposito e gravando na lápida.

**Vinicius Rodrigues:** Uhum. Verdade.

**Renan Santos:** Quando eu confirmar o front vai concluir Step orquestrador vai. Ah, é o pestrador daí só, né?

  
  

### **00:45:01**

  

**Vinicius Rodrigues:** É,

**Renan Santos:** Quando eu concluo step,

**Vinicius Rodrigues:** daí é só isso.

**Renan Santos:** ele que vai ver o DIF e tal, tá? Então não dá certo mesmo. Não dá pro questador fazer, cara. Deixa isso para depois. Então não é também obrigatório.

**Vinicius Rodrigues:** É, e outra coisa é um histórico, né? A pessoa pode lá no histórico e ver que a a etapa de revisão de proposta

**Renan Santos:** Foi rejected, né? Que vai aparecer lá. Que que vai aparecer?

**Vinicius Rodrigues:** não foi concluída.

**Renan Santos:** Tá,

**Vinicius Rodrigues:** Então, se se é uma análise de formalização depois da revisão de proposta, eh ele sabe que o LD já avançou, eh já passou por por formalização anteriormente,

**Renan Santos:** tá? mesmo usuário editando ou não a proposta vai ser sempre completed ali a step,

**Vinicius Rodrigues:** vai ser sempre complita de uma ação de usuário.

**Renan Santos:** tá?

**Gustavo Bertolino:** É, mas vai ter a diferença entre o usuário que não alterou,

**Renan Santos:** Fechou boa.

**Gustavo Bertolino:** ele vai direto para contrato lá, pras pros steps de contrato,

**Renan Santos:** E o outro vai rodar formalization.

**Gustavo Bertolino:** ó. Isso aí. Isso vai ter no histórico ali do do do Black Ops.

  
  

### **00:45:44**

  

**Renan Santos:** Fechou?

**Mateus Alcova:** Então,

**Vinicius Rodrigues:** Não fechou.

**Mateus Alcova:** mas esse ponto a gente poderia indicar talvez uma facilidade maior pros consultores, né? Um feedback em tela lá no backoffice,

**Renan Santos:** É,

**Gustavo Bertolino:** É,

**Mateus Alcova:** tipo Ah,

**Gustavo Bertolino:** mas eu acho que é evolução,

**Renan Santos:** é,

**Gustavo Bertolino:** mas porque senão a gente vai ficar segurando muito a muito a o a entrega,

**Mateus Alcova:** sim. Não, para c\*\*\*\*\*\*. É. Ah,

**Gustavo Bertolino:** entendeu?

**Renan Santos:** a longo prazo isso vai vir naturalmente,

**Mateus Alcova:** tinha falado.

**Renan Santos:** tá, cara? Porque você explicar para uma pessoa ali deles que,

**Mateus Alcova:** É.

**Renan Santos:** ah, existe esse histórico e você pode interpretar o histórico, talvez uma pessoa se consiga explicar, cara. Agora, se pegar 20, 30 pessoas ali é difícil, cara, porque para nós é difícil histórico, tá? Stóric modifica, não é tão claro. E não é só isso. A gente várias vezes a gente tá falando para eles, não, eles conseguem ver pelo histórico, mas para nós tá muito fresco assim sobre cada step e tudo mais.

  
  

### **00:46:26**

  

**Vinicius Rodrigues:** É verdade.

**Renan Santos:** Para eles ainda não.

**Vinicius Rodrigues:** Так.

**Renan Santos:** No começo eles vão se bater bastante com isso,

**Mateus Alcova:** Sì.

**Renan Santos:** cara. Idealmente a gente deveria deixar descrito bonitinho cada coisa que aconteceu. Eh, só que a gente quer evitar que o notas vire timeline. Isso é a timeline lá, tá? A timeline do do da esta antiga é isso. Cada coisa que o sistema faz, ele bota lá uma mensagem nova e fica uma timeline gigante com um monte de mensagem repetida de sistema e tal. a gente tá querendo evitar algo do tipo,

**Vinicius Rodrigues:** Ja.

**Renan Santos:** só que de fato a pessoa tem que saber no mínimo em que step dá e tudo mais e que aconteceu.

**Mateus Alcova:** Boa. M.

**Renan Santos:** Só vocês comentaram do cenário, seria isso aqui, né? Revisão de proposta com edição, análise. Ah, aqui de novo automático aqui, ó. Automática de fonização contratos. Aí eu vou ter um cenário desse aqui que é aprovado automaticamente na área de formalização, revisão de proposta da coição. Aprovar eh zone

**Gustavo Bertolino:** Razone na automática.

**Renan Santos:** zone na análise de formalização.

**Gustavo Bertolino:** E aí, backs?

  
  

### **00:47:32**

  

**Renan Santos:** Deixa eu fazer separado aqui, ó. Depois eu fazer uma mais um minutinho aqui. Mas tá aprovado análise deção automática, visão de proposta sção contrato. provado na automátic. prisão de proposta com edição, aprovado na análise de formalização automática contrato.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Aí, esse aqui o segundo vai ser manual, eh, way zone na análise de formatização automática. Aí eu faço aprovado. Análise de formalização manual, contratos. Eh, aí o cenário que vai ser o cenário chato pra gente, que é o aprovado análise de formática, visão de proposta condição, GR zone na análise de formalização automática, seria o grey zone na análise de formalização manual

**Gustavo Bertolino:** O que que seria Grazone ali na manual? seria o cenciamento.

**Renan Santos:** seria penciado. iniciar análise de chavalização manual, porque o problema aqui é que vai variar conforme a pendência, não tem muito o que fazer aqui, depende da pendência. Pendência aqui pode ser usuário resolver alguma coisa ou comercial,

**Gustavo Bertolino:** Ah, tá.

**Renan Santos:** eh, mas na prática ele faz o looping, né? Eu volto, volto para análise de manual e concluío.

  
  

### **00:49:12**

  

**Renan Santos:** Eh, putz, mas eu testaria um cenário disso aqui só, tá? O meu receio aqui é só se o orquestrador vai saber lidar com isso quando eu chegar nesse cenário aqui manual e alguém tendenciar. O orquestrador vai gerar a sequência, a atividade comercial, por exemplo, comercial conclui, vem para cá, daqui, vai paraa frente sem passar para revisão ou ele não vai saber fazer.

**Vinicius Rodrigues:** Não tem suporte a isso. O a eh ele executa a política de contrato,

**Gustavo Bertolino:** Olha,

**Vinicius Rodrigues:** se der gray zone, manda pra formalização e formalização tem que aprovar. Se formalização rejeitar, se for qualquer coisa diferente de aprovação, o lead eh é descartado.

**Renan Santos:** Tá. Então você tem um problema.

**Vinicius Rodrigues:** Era, então é era para ser assim ou vocês esperavam ter um loop entre formalização e comercial?

**Renan Santos:** Talvez precise, cara.

**Vinicius Rodrigues:** Por quê?

**Gustavo Bertolino:** então, mas se ele tá numa etapa aí,

**Vinicius Rodrigues:** О.

**Gustavo Bertolino:** ele é ele é ele não ele não recebe aprovar na de backoffice. O que o que o que dá o que daria para fazer?

**Renan Santos:** Eh, esse cenário que é o pior, tá? Ele ser aprovado automático e alguém fazer a reanálise e entender que a automática deu errado e tá errado.

  
  

### **00:50:19**

  

**Renan Santos:** Mas eu concordo com você que putz, descarta. Então, só que pensa que eu posso descartar esse lead. Esse lead não existe este antiga. Eu vou descartar esse LED aqui e esse lead voltou. revive dele já nessa etapa eu tenho que conseguir fazer o qualquer fluxo a partir daqui a longo prazo.

**Vinicius Rodrigues:** Угу.

**Renan Santos:** Tipo hoje eu beleza, posso descartar, ele vai para antiga, mas se não tiver antiga, eu tenho que concluir, não dá para eu botar ele num black block só porque eu não tenho a feature de fazer o looking, sabe? Tem tem que ser possível fazer, só que daí a gente pode fazer como adicional. Ah, hoje não não é possível, a gente coloca como uma opção adicional. Daí tem um desenvolvimento adicional, tá?

**Vinicius Rodrigues:** Talvez um cenário onde ele ele mudou a proposta. Oh. alguma coisa para, sei lá, ele escolheu um valor muito alto, que é o corn case nosso, né? Tipo,

**Renan Santos:** Isso

**Vinicius Rodrigues:** ele ultrapassou o limite, aí ele vai ser negado por formalização, mas ainda dá daria para não o limite estipulado

**Gustavo Bertolino:** Mas ele não ultrapassa o limite,

**Renan Santos:** é que ele não ultrapassa o limite, sabe?

  
  

### **00:51:12**

  

**Gustavo Bertolino:** Vin.

**Vinicius Rodrigues:** pela pela política e pela e pela e pela análise feita pelos analistas, não o limite máximo,

**Renan Santos:** Ah, sim, sim.

**Vinicius Rodrigues:** o limite da política.

**Renan Santos:** Boa. É, sim, mas também ele não passaria porque o o a a política em si, ela vai cair para análise manual. Então, ela tem um limite,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** o limite dela é 50.000 acho. E ele pediu 70 aqui agora. Eh, ele cai para análise manual. Política vai dar grone, ele cai para análise manual. Análise manual sempre pode aprovar,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** porque se se a gente tá falando que ele pode pegar 70, ele pode pegar 70. Já foi aprovado isso lá no início.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Eh, o que pode acontecer é chegar aqui, eu descobri que ele tem o HE, que eu não tinha descoberto automática porque deu algum erro. Eu posso descobrir que ele tem uma AE divergente que automática não pegou.

**Vinicius Rodrigues:** Ah, então você tá preocupado com correção da primeira execução da das análises de formalização.

**Renan Santos:** Isso. Exato. Por isso que eu falei que esse é mais problemático, porque eu vou ter outros cenários aqui que são uma cópia desse aqui.

  
  

### **00:52:02**

  

**Renan Santos:** Deixa eu fazer aqui que é no cenário em que eu vou pegar manual desde o começo. Aprovado na anáisea de formalização manual. Eh, revisão de proposta sem edição, vai direto manual e automático e manual com manual. Ah, tá aqui. Tá certo. Então, esse aqui é menos problemático. Esse aqui seria o paralelo. Pera que eu tô confuso aqui se deveria ter mais um. Eh, aprovado automático, sem edição, contrato. Aprovado no automático, com edição. E aprovado no automático de novo. Aprovado com automático com edição. Razone, aprovado normal. Beleza. Aqui eu dei os três. Aprovado normal de finalização. Ah, o problema seria aqui, ó. Parece diferente, né? Esse sétimo aqui, ó, aprovado na análise manual. revisão de proposta para edição resone na análise de humanização automática. Esse pendenciado seria muito pouco provável de pendiciar porque eu já passei para uma análise manual, eu já fiz a conferência, mas de novo ele não é impossível porque eu posso ter feito, usuário levou três dias para aprovar, virou o mês e eu tinha agora um débito para cadastrar.

  
  

### **00:53:25**

  

**Renan Santos:** Ainda não seria pendência na verdade porque ele já pode cadastrar hoje na mão lá o débito.

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Mas vamos dizer que surgiu uma divergência nova nesse meio tempo, né, entre revisão e voltá. Então ele pode acontecer, tá? E eu tô entendendo que ambos não tão cobertos. Qualquer gray zone que a gente tiver aqui nessa análise hoje não tá coberto. É isso, né?

**Gustavo Bertolino:** É qualquer qualquer status diferente de approve para tarefa de backofice vai gerar um descarte do lead ali. M.

**Renan Santos:** Boa. Eu acho que assim, a gente não sabe se vai acontecer, tá? Eu tô supondo que pode acontecer. Eh,

**Vinicius Rodrigues:** É, mas a gente tá abrindo, a gente tá abrindo brecha para isso, né? Porque antes o nosso grande guardi é a política de contrato.

**Renan Santos:** sim.

**Vinicius Rodrigues:** Antes da tela de revisão a gente executava política de contrato e logo em seguida a gente já encaminhava para para contrato. Agora a gente tem um meio, a gente tem essa tela de revisão e assim hoje a proposta é 7 dias, então diminui a chance, né? Quando a gente aumentar o tempo de uma proposta ativa, pô, o cara pode ficar em revisão ali por dias e nesse meio tempo vi vir multa, sei lá, vim outras outros impedimentos, né?

  
  

### **00:54:34**

  

**Vinicius Rodrigues:** Então é um bom ponto aí, Renan.

**Renan Santos:** Isso. Então, cenários não cobertos. Vou colocar aqui pendência

**Mateus Alcova:** Ô Vin, você fala além de 7 dias,

**Vinicius Rodrigues:** Isso é eh eh a preocupação é tipo nesse no eh agora a gente deu

**Gustavo Bertolino:** no intervalo de 7 dias.

**Vinicius Rodrigues:** isso dentro do intervalo.

**Mateus Alcova:** dentro do intervalo de 7 dias,

**Gustavo Bertolino:** É porque aí ele pode ficar segurando a revisão ali e nesse meio tempo algumas coisas virem à tona,

**Mateus Alcova:** tá?

**Gustavo Bertolino:** né?

**Mateus Alcova:** Sim. É tomar uma multa, né? Exato.

**Gustavo Bertolino:** É.

**Mateus Alcova:** Faz sentido.

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** Caraca, velho. Que que casa, hein, galera? p\*\*\* m\*\*\*\*. Nossa, muito bom, cara.

**Vinicius Rodrigues:** Ô Renan, sendo bem sincero, não é mais fácil a gente ir pelo caminho que a gente sabe que é o mais adequado, que é eh também para para essa execução da formalização, depois da revisão ter o mesmo loop e formalização comercial, porque se tiver alguma coisa para tratar, eles tratam ali, sabe?

**Renan Santos:** É, é isso, é isso que falta aqui, tá?

  
  

### **00:55:33**

  

**Renan Santos:** Eh, só que eu tô por pensa assim, ó. Se eu tiver lá no futuro uma pendência que não vai pro comercial, vai pro cliente. Hoje a gente não tem de informalização, tá? Toda pendência de formalização vai pro comercial, mas pode ser que eu inclua uma nova que vai pro cliente. Agora vai tá resguardado aqui que essa nova também vai funcionar nesse cenário.

**Gustavo Bertolino:** Ora,

**Renan Santos:** Esse é o ponto. Ou tem que mapear todos os cenários possíveis aqui também e todos os cenários possíveis lá na primeira, sabe?

**Vinicius Rodrigues:** Bom, verdade.

**Renan Santos:** Essa que é, esse que é meu ponto assim, tipo, posso fazer agora o que tem no cenário hoje, só que se eu modificar lá, eu tenho que modificar aqui. Deveria ser um espelho do que eu faço no no outro, sabe?

**Vinicius Rodrigues:** Det

**Gustavo Bertolino:** eu acho que é muito corner case para uns para uma para um para um primeiro rollout. Assim, eu acho que no no nessa primeira entrega a gente poderia simplesmente descartar o lead para esse

**Renan Santos:** Вот.

**Gustavo Bertolino:** cenário, porque ele ele é muito específico, ele é bem pouco provável de acontecer. Aí a gente pega eh numa evolução aqui nos próximas eh nas próximas entregas, a gente poderia focar nesses corner cases, sabe?

  
  

### **00:56:34**

  

**Gustavo Bertolino:** Porque assim,

**Vinicius Rodrigues:** Eu Eu

**Gustavo Bertolino:** até o penciamento, ele não deveria fazer esse penciamento. Ele deveria fazer o rejeitar, o rejeitado ou reprovar lá na tarefa, porque senão ele não cancela nem sequer outras tarefas que podem estar pendentes, podem estar em aberto lá pro pros analistas e posso pode gerar um um ruído lá também, né, do tipo aquelas tarefas de com em aberto ali.

**Renan Santos:** Так.

**Gustavo Bertolino:** Eh, é, se bem que vai ser descartada, né? Ah, então não, acho que não tem esse risco não.

**Vinicius Rodrigues:** E e aí tem tem um ponto de atenção aqui, tá? Eh, esse ponto você comentou, G, pô, ele não deveria fazer tal coisa em tela porque gera ruído. Então, se não deveria, o o próprio sistema também não deveria exibir. Então, eh, acho que a a eh tem essa preocupação, né? a gente só, a gente só, só habilita aquilo que ele tem que ele tem acesso naquele contexto. Então é esse esse é o risco de ter de ter a mesma a mesma atividade de formalização para

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** tratar tratar revisões de proposta agora.

**Gustavo Bertolino:** várias coisas.

  
  

### **00:57:34**

  

**Vinicius Rodrigues:** E mas eu concordo com o Renão. Acho que o ideal mesmo seria alcançar esse essa caixinha de formalização, né, que é executada tanto na primeira vez e quanto depois da revisão de proposta. Essa caixinha contempla tudo, contempla a formalização com contrato comercial. Então, toda a regra aplicada aqui na eh antes da revisão também é aplicada depois, porque é a é o mesmo bloco de execução, né?

**Gustavo Bertolino:** Sim.

**Renan Santos:** Bom, vou deixar como nota mesmo que aqui eu não tô enxergando, mas é porque tá com tema escuro, mas acho que ele pegou o bloco, eu não tenho certeza para testar com isso, no caso. Acabou. O problema é o não tá errado. Tá ideal aqui que segunda a execução da etapa de análise de falização manual fosse seja deixa espelho da primeira derivada análise manual precisa ser aplicado aqui também concordamos em subir dessa subir sem essa derivação agora Ah, colocar aqui, mas vamos cadastrar como débito técnico. futuro del Isso aqui que é o meu problema, porque que eu queria resolver isso no sistema,

**Mateus Alcova:** M.

**Renan Santos:** tá? Eh, hoje eu posso descartar o L porque ele tem um fall. No futuro eu vou ter que atender esse L de qualquer forma.

  
  

### **00:59:37**

  

**Renan Santos:** Então, vai gerar ticket, a gente vai ter que resolver na mão sempre que acontecer. É para ser pouco, acontecer pouco. Então, mas é importante saber que se o volume por algum motivo for grande aqui cenário, a gente vai ter que ficar atendendo pontualmente cada um desses casos. Fechou?

**Gustavo Bertolino:** M.

**Renan Santos:** Concordam Isto.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Deixa eu confirmar aqui.

**Mateus Alcova:** Nessa primeira entrega, então teria algum no frontend alguma forma de evitar que isso ocorresse? Eu acho que não, né? Tipo assim, e tela de low de skeleton, mas por baixo a gente viu que tem um surgiu um débito pro cara ali e a gente manda direto para alguma recusa, não deixa ele simular, mas não faz sentido, né? H,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Não,

**Vinicius Rodrigues:** Eh.

**Renan Santos:** não tem muito o que fazer, cara.

**Mateus Alcova:** é,

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** não tem muito o que fazer não.

**Renan Santos:** Eh, aqui aqui vai contra o que eu expliquei pra Érica lá, né? Tipo, lá eu falei para ela,

**Mateus Alcova:** Uhum.

**Renan Santos:** não, a gente não tá voltando etapa, a gente tá criando uma nova,

  
  

### **01:00:49**

  

**Vinicius Rodrigues:** Угу.

**Renan Santos:** só que é um problema para nós.

**Mateus Alcova:** Sim.

**Renan Santos:** Eu tô criando uma nova que é igual a primeira, ela tem que ser uma cópia da primeira, né? Tudo que a primeira faz, essa nova tem que fazer também até refluxos,

**Mateus Alcova:** Угуm.

**Renan Santos:** né? Então, talvez, talvez eu devesse voltar. É porque não dá para voltar, né? Não existe conceito de voltar ali. Mas a aí aí acho que é um ponto do orquestrador lá, cara, como que a gente lida com subfluxos. Eu entendo que a análise formalização ele é um sub subfluxo subworkflow, né, que a gente falava lá, ele tem que ser seu próprio subworkflow. Eh, então quando eu uma análise de formalização manual surge, eu tenho que acionar esse subflow de análise de manual de formalização.

**Gustavo Bertolino:** É exato.

**Renan Santos:** Eh, e ele ele é sempre o mesmo, mesmo que seja lá no final ou aqui, ele é sempre o mesmo. Vou acionar ele de novo e ele tem que saber que tudo é possível ali dentro daquele bloco, sabe?

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** O o único problema disso é evitar a revisão de ofertas de novo depois.

  
  

### **01:01:37**

  

**Renan Santos:** Como que ele vai saber que porque nessa sub fluxo dele ele vai até o contrato, né? Ele sabe que ele pode voltar e avançar até o contrato, porque ele sabe que continua. Então, enfim,

**Gustavo Bertolino:** Não, mas nesse nesse loop ele não reabriria mais revisão de contrato,

**Renan Santos:** isso é isso que eu falo,

**Gustavo Bertolino:** ele só ficaria nesse Sì.

**Renan Santos:** ele não é exatamente igual, né? Porque o primeiro habilita a revisão de contrato, o segundo não habilitaria. Ele não é exatamente o mesmo fluxo, ele é quase completo. Ele só pularia a etapa de revisão.

**Vinicius Rodrigues:** É, é porque é que é é que esse bloco de formalização contempla até a o fim da análise de formalização. Aí cabe a quem chamou,

**Renan Santos:** Ah, fechou.

**Vinicius Rodrigues:** eh,

**Renan Santos:** Ótimo.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** abrir ou não a revisão,

**Renan Santos:** Boa.

**Vinicius Rodrigues:** né?

**Renan Santos:** Perfeito.

**Gustavo Bertolino:** a gente a gente repete inclusive o alguns steps dentro de loops específicos porque é um é um uma programação baseada em estado em máquina de estado, né? Então, tipo,

**Renan Santos:** Sim.

**Gustavo Bertolino:** aquele primeiro bloco lá,

  
  

### **01:02:25**

  

**Vinicius Rodrigues:** Hum.

**Gustavo Bertolino:** ele já foi de abrir revisão, entendeu?

**Renan Santos:** Fechou. Tá. Vou salvar aqui então.

**Gustavo Bertolino:** Se eu não se eu não tô se eu não tô errado.

**Mateus Alcova:** Eu

**Gustavo Bertolino:** É isso, né,

**Vinicius Rodrigues:** É isso.

**Gustavo Bertolino:** Vini?

**Vinicius Rodrigues:** Não, isso mesmo. Exatamente isso. Daí capacete para testar.

**Renan Santos:** Fechou.

**Vinicius Rodrigues:** Eh, como que a gente tá? É tipo,

**Mateus Alcova:** eu tô tô dentro aí, Vini. Bora e você aí se precisar.

**Vinicius Rodrigues:** ó, fechou. É porque é da da de fronte. Eh, que eu entendi, a tesca tá pronta, né? test com o botão e tudo mais. É isso,

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Mariana. Acho que a gente só precisa testar mesmo.

**Mariana Munari:** Sim.

**Vinicius Rodrigues:** Então, fechou.

**Mateus Alcova:** até falado para mar de colocar Yeah.

**Mariana Munari:** M.

**Mateus Alcova:** alguma flag para ela pelo menos entregar o lado dela,

**Renan Santos:** Ja.

**Mateus Alcova:** né?

**Gustavo Bertolino:** É,

**Mateus Alcova:** Tipo, não,

  
  

### **01:03:02**

  

**Gustavo Bertolino:** pera aí.

**Mateus Alcova:** eu eu pegar a gente pegar algo da tarefa da Mara, entendeu? Tentando contornar isso.

**Gustavo Bertolino:** É, tá codificado e tá implementado em stage, mas precisa subir lá o código, o último código, a última, o último PR da MAR em Prod, que é referente ali a à tela de edição.

**Mateus Alcova:** É, subiu,

**Gustavo Bertolino:** Então,

**Mateus Alcova:** ele já habilitou, né?

**Gustavo Bertolino:** é,

**Mateus Alcova:** Subiu, habilitou.

**Gustavo Bertolino:** a gente subiria com uma flag e aí isso permitiria a gente fazer a subida do front já de antemão,

**Mateus Alcova:** Ne.

**Gustavo Bertolino:** certo?

**Vinicius Rodrigues:** E tem que sincronizar as duas coisas, né? Porque eu tenho que subir o ID do orquestrador e subir o botão de mudança de oferta, né?

**Gustavo Bertolino:** Eh,

**Renan Santos:** Boa. Vamos. Eu tenho, eu queria pular para, para outra agenda ali. Eh, queria só falar do IQ, mesmo esquema que a gente fez aqui de tesques faltantes, tá? Só deixa eu pegar uma tesque aqui.

**Gustavo Bertolino:** sobre o botão lá de atualizar. Realmente, eu tava olhando aqui agora, realmente faz eh já tá envzado dessa forma, né?

  
  

### **01:04:00**

  

**Gustavo Bertolino:** De cada campo tem um botão específico para atualizar ali.

**Renan Santos:** Boa. Então, a gente tem validação, desenvolvimento. A gente tem aqui, ó, backs, campo de tábula de linha na análise de formalização, que é o que a gente falou aqui. Então, já tem a tesc. Considera a permissão asset alienation editoralização. Boa. Isso aqui é só nosso, não muda nada de chamado, então sóar noation lá. Expor linha no get de A7 V1 para revisão de proposta.

**Gustavo Bertolino:** Isso aí a gente entendeu que não é prioridade, tá Ren?

**Renan Santos:** Isso aqui era aquele para mostrar na televisão lá,

**Gustavo Bertolino:** que era most isso

**Renan Santos:** tá? Ele depende de layout, né?

**Gustavo Bertolino:** é a Érica ficou de passar como que ficaria isso lá na revisão, né? caso o cliente seja identificado como cliente que tem.

**Renan Santos:** Cara, tô na dúvida se a Érica que ia fazer, porque a pronte pro cliente é com Raul, tá? Normalmente, talvez ela fosse alinhar com ele, mas vale confirmar que aqui depende do slide. colocar aqui um comentário. que

**Gustavo Bertolino:** Porque se se for necessário mesmo, aí eu teria que também codificar essa parte, né?

  
  

### **01:05:24**

  

**Gustavo Bertolino:** Além do da parte do backoffice, eu pegaria também essa parte para consultar ali o novo end point de novo campo de de asset para para quando tiver algum tipo de alienação, a gente colocar a informação ali no na tela de edição.

**Renan Santos:** Ah, boa, boa, boa. É, então eu tô errado aqui, tá? Essa aqui eu faria já, tá? Porque esse aqui é só o get trazer os dados de lig também. Eu já faria isso aqui porque lá no Beofice vocês tinham passado a hora que eu falei por aqui uma tarefa Mas deixa eu pegar um qualquer aqui. Então, eh, a gente tem que exibir se tá ativo ou não lá. É esse get aqui, né, para eu poder colocar no backofice se tá ativo ou não.

**Gustavo Bertolino:** se tá ativo. a gente vai consultar no backofice para que a gente possa eh lidar com cenários em que ele já teve o campo preenchido,

**Renan Santos:** Então,

**Gustavo Bertolino:** né?

**Renan Santos:** meu ponto é lá pra tela lá. Deixa eu pegar aqui a gerenciador atividade. Qualquer uma que não seja defí.

**Vinicius Rodrigues:** você fala porque tem que exibir o campo sempre que a tela for renderizada, né? Porque pode ter vindo preenchido, a pessoa pode ter preenchido e recarregou a tela.

  
  

### **01:06:41**

  

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** Ação tem que sempre exibida, né?

**Gustavo Bertolino:** Tem que ser sempre consultado.

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Send point.

**Vinicius Rodrigues:** não. Perfeito.

**Renan Santos:** Deixa eu pegar uma tarefa de formalização aqui, porque daí fica mais claro o exemplo,

**Gustavo Bertolino:** Vai pelo vai pelo filtro ali,

**Renan Santos:** que são dois locais que eu vejo.

**Gustavo Bertolino:** Renan.

**Vinicius Rodrigues:** Ja.

**Renan Santos:** Achei que ia ter mais fácil.

**Gustavo Bertolino:** Mais fácil.

**Renan Santos:** Não, aqui, ó. Conttrol V, cara. Fornalização. Nossa, só a dame fazendo formalização aqui. A gente vai ter aqui num campo, achei que até aqui no resumo, né? Essa aqui é a atividade de formalização. A gente já não colocou aquele do

**Gustavo Bertolino:** tá na aba de garantia aí, ó.

**Renan Santos:** Ah, ótimo. Carab. Então aqui, ó, eu tenho essa, ó. Os caras botaram até uma mensagem aqui ativou as tarefas só professor.

**Vinicius Rodrigues:** É claro. Pera aí.

**Renan Santos:** O vai ter um vai ter uma mais aqui, um outro bloquinho aqui igual esse de cima, né,

  
  

### **01:07:35**

  

**Gustavo Bertolino:** Isso.

**Renan Santos:** para colocar se ele se ele é falso ou true.

**Gustavo Bertolino:** Isso aí.

**Renan Santos:** Só que ele já vai ter que vir com o valor se tá marcado lá em as de falso ou true. Então esse get é necessário para essa tela aqui já.

**Gustavo Bertolino:** Se ele ele pode não, ele não seente vai est preenchido lá, tá? Eu posso o o backofice, o backoffice aqui pode fazer um pode fazer um uma consulta e pode vir nula. E aí ele vai ter o trabalho de verificar se esse lead tem realmente que e aí ele vai fazer a a análise e a decisão dele e vai preencher esse campo aí e atualizar.

**Renan Santos:** pode vir nulo, mas assim, para eu saber se ele tá nulo, eu tenho que fazer o get igual o get, esse end point de get, ele tem que existir de qualquer forma,

**Gustavo Bertolino:** Sim,

**Renan Santos:** porque uma hora que eu salvar,

**Gustavo Bertolino:** sim.

**Renan Santos:** se eu atualizar a tela, ele tem que vir salvei, né?

**Gustavo Bertolino:** Isso, exatamente.

**Renan Santos:** Então o get ele é tá fechou.

**Gustavo Bertolino:** O get é mais para esse para esses cenários, tá?

**Renan Santos:** Então eu acho interessante ter o get aqui. O que seria bom, mas opcional é lá no resumo da proposta na aba de veículo, ele poderia vir aqui também sendo um dado de, tá?

  
  

### **01:08:36**

  

**Renan Santos:** Não sei exatamente onde aqui, porque a gente tem detalhes e valores. Acho que talvez no detalhes aqui. Poderia ser um campo aqui, por exemplo, de não sei o que significa e qu financiamento, alguma coisa assim, mas opcional aqui, tá? Aqui é menos importante, só que é legal para porque com esse campo aqui eu não preciso enfiar ele lá numa tag, necessariamente. Tenho ele na própria ficha daí, sabe? Se ele é IQ ou não. Então esse esse eu acho que seria legal de ter como opcional, uma tesca para fazer depois, tá? Mas aqui para para análise é obrigatório ter o get ali, tá?

**Gustavo Bertolino:** Sim.

**Renan Santos:** Então o end point em si acho que precisa. O que eu tava na dúvida lá que eu falei que precisaria de layout é lá na tela, que eu acho que é o que tá dizendo aqui de contexto, ó, tipo a tela de revisão, opa, de voltar aqui, a tela de divisão de proposta precisa exibir um alerta informando que o possui qu isso aqui não tem tesque ainda, né? que é o mostrar na tela de revisão de proposta um bloquinho de texto lá informando que o usuário vai ter e depois que ele assinar ele vai ter que formar boleto, sabe?

  
  

### **01:09:37**

  

**Gustavo Bertolino:** É,

**Renan Santos:** Isso aqui é o que não tem tesque

**Gustavo Bertolino:** é, seria, seria essa tesque, né? expor o é que talvez o título não esteja não esteja adequado,

**Renan Santos:** não Mas é que

**Gustavo Bertolino:** mas é fazer com que essa esse essa tela de de edição de proposta consulte o get ali de asset para pegar esse campo e ver se se o se o cliente tem débito ou não,

**Renan Santos:** Ah,

**Gustavo Bertolino:** se tem ik ou não.

**Renan Santos:** tá. Então acho que aqui eu confundi com o nome porque para mim expor ali no get de asset é

**Gustavo Bertolino:** É, não é, o título não foi feliz aí,

**Renan Santos:** o Mas eu preciso das duas técas,

**Gustavo Bertolino:** tá?

**Renan Santos:** né? Eu preciso do cor linha lá e preciso dessa aqui,

**Gustavo Bertolino:** É que o a o get existe,

**Renan Santos:** né?

**Gustavo Bertolino:** ele só vai trazer o campo ali a mais,

**Renan Santos:** Boa.

**Gustavo Bertolino:** entendeu?

**Renan Santos:** Vou terar o nome só aqui,

**Gustavo Bertolino:** Isso.

**Renan Santos:** então.

**Gustavo Bertolino:** O, desculpa, o título não foi feliz mesmo.

**Renan Santos:** É. Ah, aqui seria aqui,

**Gustavo Bertolino:** consumir o get ou expor o isso

  
  

### **01:10:22**

  

**Renan Santos:** ó, exibir alerta informando que ela sua equip. Ah, erado. Inspir na revisão de proposta um alerta firmando possui que externa. aqui. Agora eu posso deixar meu comentário aqui. aqui. M.

**Gustavo Bertolino:** Ô V, e como que tá sendo feita a atualização? do campo lá no no fluxo automático, você tá atualizando só pro approved ou você tá deixando para atualizar em qualquer em qualquer resultado da política?

**Vinicius Rodrigues:** A gente atualiza em a gente em qualquer situação, desde que os valores convejam, né, a flag que esteja com o mesmo valor do resnal e resnal e q, porque é aquele ponto que a gente comentou, né? É,

**Renan Santos:** M.

**Vinicius Rodrigues:** não faz sentido a gente não escrever quando der um grezone em outra regra.

**Gustavo Bertolino:** Isso. Yes.

**Vinicius Rodrigues:** Eh, então a gente forçaria o cara a trabalhar mais, sendo que a gente já tinha informação computada.

**Gustavo Bertolino:** Então,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** mas são os dois cenários em que vem a proved, não é? É o cenário em que as duas informações convergem, não é?

**Vinicius Rodrigues:** Convergem é fals false com tru true.

**Gustavo Bertolino:** Mas isso não tem rela isso não tem relação com o approve do da da política para aquele critério.

  
  

### **01:12:15**

  

**Gustavo Bertolino:** Você não olha isso.

**Vinicius Rodrigues:** Não, não olha porque a gente não tem nem a gente hoje a gente nem tem integração com com as regras. A gente não lê regra, resultado de regra. Então a gente foi mais simples nesse nesse nesse nessa situação,

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** tá go? Se convergiu,

**Gustavo Bertolino:** Tá.

**Vinicius Rodrigues:** eu eu entendo que pô tá tá tudo certo, então eu vou marcar como alienado ou não alienado. O nu significa que não foi analisado, né?

**Gustavo Bertolino:** Sim. Quando, então quando chegar para anál pra tarefa manual ali de backofice, esse campo sempre vai est nulo,

**Vinicius Rodrigues:** Vai.

**Gustavo Bertolino:** porque ele não foi preenchido automaticamente.

**Vinicius Rodrigues:** Perfeito. E aí ela vai ela ela antes de ver o campo nulo, ela primeiro ela vai ver lá no no PDF do crio que o veículo tem uma divergência,

**Gustavo Bertolino:** Isso aí ela vai te é aí ela vai fazer a análise dela por fora e aí vai verificar se preenche

**Vinicius Rodrigues:** né? Perfeito.

**Gustavo Bertolino:** com control ou falso mesmo. É isso aí.

**Vinicius Rodrigues:** Isso. Perfeito. Então tá certo.

**Renan Santos:** Boa.

  
  

### **01:13:04**

  

**Renan Santos:** Fechou. Então, eh, acho que é o o foco são essas duas aí, fechar a edição e fechar a IQ, teste e tudo mais. A gente mantém o refim de hoje, tá? No refim de hoje, eu quero só fazer um review de um tema que a gente só falou lá atrás. Acho que nem cheguei a trazer para vocês, cara. Fiz tudo assim que ele que é o de eh perfil perfis uma coção que vou ter aqui, ó, perfis de clientes na lá, tá? A gente vai retomar isso aqui só para relembrar o que que era. Questão de uma questão de tags lá, tá? Então o refim de hoje vai ser esse aqui na SL. Na quarta-feira a gente faz os refim de garantidor, tá? Fluxo de garantidor que daí a próxima entrega. Isso aqui também é uma próxima entrega, tá? Mas o garantidor é bem maior do que esse aqui, tá? Esse aqui é relativamente simples, perto do que vai ser o garantidor. Garantior vai ser bem chato, tá? um fluxo novo, por mais que não tenha tela, tá? Não vai ter tela pro usuário subir ainda, mas vai ter toda a questão de steps pro garantidor, para que não é bem garantidor, são participantes, né? Para vários participantes subir dados, eh, rodar as análises, pedir documento, tem um monte de coisinha lá, cara, vai ser bem complexo, tá? E daí é o próximo entregável nosso, é, é, é que quatro já combinei com não tinha fal não tinha como entregar esse mês ainda, né? Porque a gente ainda vai pegar a visão de negócio, desenhar ali, que vai ser bem chato o fluxo, né? Bater bem certinho. Eh, então, mas é o próximo grande entrega que a gente vai ter aqui em Orquestration paralelizado ainda com algumas outras coisas, tá? Que a gente vai tentar trazer aos poucos ali. Tem bastante coisa, coisinha menor que a gente tem que trazer também, tá? Então, é só para avisar aí. Fechou? Até mais. Então,

**Gustavo Bertolino:** Beleza.

**Renan Santos:** vou aproveitar esses 8 minutinhos lá na outra agenda.

**Mateus Alcova:** Fechou.

**Renan Santos:** Valeu, galera.

**Vinicius Rodrigues:** Valeu,

**Mateus Alcova:** Valeu, galera. Abraço.

**Vinicius Rodrigues:** Us.

  
  

### **A transcrição foi encerrada após 01:14:53**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
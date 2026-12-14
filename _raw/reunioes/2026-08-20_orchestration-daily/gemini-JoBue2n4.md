# **ð Observações**  

 ago. 20, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MjBUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?usp=drive_web&tab=t.i5jx5tspy725) 

  
  

### **Resumo**

Reunião alinhou validação de leads e ajustes técnicos para otimizar fluxos e infraestrutura do sistema.  
  
**Validação de Dados Obrigatórios**  
Leads incompletos serão evitados exigindo o número de endereço na entrada. Essa medida garante consistência entre fluxos e elimina a necessidade de correções manuais posteriores.  
  
**Otimização de Arquitetura e Builds**  
Melhorias técnicas incluem otimizações no pipeline de build e centralização de dados bancários via GraphQL. A padronização de integrações entre pacotes será formalizada através de registros arquiteturais.  
  
**Tratativa de Riscos Operacionais**  
O monitoramento de erros e o tratamento de cenários com saldos negativos exigirão análise adicional das regras de negócio vigentes. A equipe foca em mitigar falhas operacionais sistêmicas.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Adicionar botão de arquivo: Implementar um botão na listagem da proposta para abrir arquivos em uma nova aba. Assegurar que o componente de visualização utilize o recurso pronto no pacote de documentos.
  - \[Gustavo Bertolino\] Investigar erros técnicos: Investigar os alertas pendentes na fila de mensagens mortas do Auto Ls e analisar os erros não determinísticos ocorridos no Temporal. Verificar o status de descarte das propostas que apresentaram falha.
  - \[Marcelo Rodrigues (Marcelinho)\] Atualizar documentação técnica: Corrigir a documentação sobre a estrutura de sinal externo de refluxo. Ajustar as referências para garantir que a sinalização ocorra corretamente em caso de alterações no ativo.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar solicitações de pull: Concluir a revisão do pull request referente ao bug de configuração do filtro. Implementar a cobertura de testes pendente para assegurar a consistência do relatório.
  - \[Gustavo Bertolino, Mariana Munari\] Validar requisitos da tela: Realizar uma conferência conjunta das especificações técnicas da tela de resumo. Validar se os componentes implementados estão em conformidade com os requisitos definidos.
  - \[Mateus Alcova\] Criar registro de decisão: Elaborar um documento de decisão arquitetural referente à integração e organização entre pacotes. Estabelecer diretrizes formais para evitar problemas de manutenção futura.
  - \[Mateus Alcova\] Enviar detalhes card: Compartilhar via Slack as especificações da tarefa que cria o endpoint focado na tela de review.
  - \[Mateus Alcova\] Disponibilizar cards trabalho: Entregar as tarefas em andamento para conferência e revisão de escopo.
  - \[Mateus Alcova\] Compartilhar contexto débitos: Enviar o link da discussão sobre débitos com Thais Matos e Eduardo Costa para o time.
  - \[Gustavo Bertolino\] Debater valores negativos: Alinhar com Renan e Tati como proceder diante de casos onde o débito é maior que o valor solicitado.

  
  

### **Detalhes**

  - **Investigação de Leads sem Número de Endereço**: Gustavo está investigando por que leads estão sendo criados sem o número do endereço na nova esteira de "acquisition". A causa raiz identificada é que o formulário de "returning" permite a criação sem esse campo obrigatório, e a recomendação é que o time de Acquisition torne o campo obrigatório na fonte para evitar problemas de validação posteriores.
  - **Estratégia de Validação de Dados**: A equipe discutiu se a validação de dados obrigatórios deve ocorrer via exceção ou via flag no pré-filtro. Como o processo de criação da "lap" é assíncrono, identificaram que erros na criação podem levar à perda do lead sem que o "Low Simulation" consiga processar o erro, tornando a validação obrigatória na entrada fundamental ([00:03:55](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.oo51rf8g3257)) ([00:06:21](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.w2ku1whec1cf)).
  - **Tratativa para Leads do Tipo "Returning"**: Ficou alinhado que tanto os leads de "first flow" quanto os de "returning" devem ser tratados de forma consistente. A solução priorizada é garantir que o campo de número do endereço seja preenchido na entrada, eliminando a necessidade de correções manuais ou tratativas posteriores nas esteiras, inclusive na esteira antiga ([00:07:10](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.lwchb6yvu1mh)).
  - **Consulta sobre Política de Isenção de Residência**: Gustavo está alinhando com o time de motores a questão da política de isenção de residência, que atualmente permite a aprovação de leads mesmo com a ausência do número de endereço, buscando entender se é possível rejeitar automaticamente esses casos ([00:10:06](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.5iladfv4oom)).
  - **Monitoramento de Erros e DLQs**: Para lidar com falhas operacionais, Gustavo vai monitorar os erros na DLQ (Dead Letter Queue) do AutoLs e os erros não determinísticos do Temporal. O time decidiu manter o monitoramento e, caso o volume de casos aumente, avaliarão a necessidade de investimentos adicionais na correção ([00:10:55](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.wagjoviqdwyf)).
  - **Estrutura de Refluxo Automático**: Marcelo está trabalhando em uma estrutura genérica de "refluxo automático" para que o orquestrador reaja a mudanças em ativos (assets). O design foca na notificação de alterações de ativos dentro da "lap" para disparar os processos necessários de forma eficiente ([00:13:11](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.tec6qh3ie9yv)).
  - **Melhorias nos Filtros e Cobertura de Testes**: Marcelo identificou um bug na configuração do filtro de caminhos (paths) que forçava a execução de testes completos em cada alteração. Ele abriu um Pull Request para corrigir isso e está implementando testes adicionais para garantir uma cobertura completa no relatório ([00:14:55](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.mt3lagixbc61)).
  - **Componentização da Tela de Resumo**: Mariana está finalizando a componentização da tela de resumo de proposta, que inclui a atualização e configuração da biblioteca do novo sistema de design ([00:15:57](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.n8ohm0gojzma)).
  - **Endpoint de Dados para a Tela de Review**: Mateus está desenvolvendo uma query GraphQL específica para a tela de revisão, centralizando a busca de informações de ativos (assets) e dados bancários de forma eficiente em uma única requisição para alimentar a tela ([00:17:04](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.q4aphll6sdxc)).
  - **Otimização do Pipeline de Build**: Mateus relatou que o tempo de execução do Quality Gate nos PRs atingiu 40 minutos devido ao crescimento do monorepo. Para mitigar isso, ele está trabalhando em uma técnica de "matrix" nos testes para reduzir significativamente o tempo de processamento ([00:18:14](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.4q3hnfux4vw3)).
  - **Debate sobre Arquitetura de Pacotes**: Vinicius e Mateus discutiram a conveniência de pacotes consumirem clientes de outros pacotes. Vinicius defende o reuso de clientes que não carregam regras de negócio para evitar duplicação, enquanto Mateus alerta sobre os riscos de acoplamento e manutenção. Eles concordaram em documentar as diretrizes dessas integrações através de ADRs (Architecture Decision Records) para evitar subjetividades ([00:20:55](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.4y6iwesbllcv)) ([00:27:55](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.wmb16s4t60la)).
  - **Dados Bancários na Proposta**: Foi confirmado que os dados bancários (agência e conta) estão disponíveis na "lap" e podem ser consumidos pelo novo endpoint criado para a tela de revisão, garantindo que todas as informações necessárias estejam presentes na tela sem precisar de cálculos complexos adicionais no front-end ([00:28:51](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.nkoogfe7jo)) ([00:30:47](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.l2mh03u5assf)).
  - **Análise de Riscos com Débitos**: Vinicius levantou uma preocupação sobre cenários em que débitos superam o valor solicitado pelo cliente, o que resultaria em um saldo negativo na tela de revisão. Gustavo pretende discutir com Renan e Tati como proceder com essa regra de negócio, visto que a integração de débitos foi uma adição recente que não estava totalmente mapeada no escopo inicial do card ([00:35:38](https://docs.google.com/document/d/1CzwVLoEaky8LtY91RwB3GPOGtQMtH0XcQxLJoBue2n4/edit?ouid=108913238464406425154#heading=h.wb3dsknyu6a6)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=scRW9Htj5gZFF1HZzB7KDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 20, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** Bom, vou iniciar por mim aqui. Eh, eu sigo ali na investigação daquele eh lead com sem o endereço, sem o número de endereço. Eu puxei duas trades ali com o pessoal de Acquisition para entender se o formulário deles para returning, que é um pouquinho diferente do LDF padrão, ele trava o cliente eh se ele não passar número ou se tem algum furo aí, porque o os dados em que existem um tom sem número. Então isso foi a causa ali, a origem do problema, né? o le acabou indo eh sendo criado na nova esteira sem o número de endereço. E aí depois eh posteriormente ele passou pela política de isenção de residência. Aí eu também puxei essa outra trado, porque lá tem um endereço com número, embora o endereço da LAP esteja pegando o endereço que realmente foi gravado, que é sim o número. Então eu puxei essas duas trades com aquision e o time de motores para entender melhor esse esse caso, tá? Pode falar,

**Vinicius Rodrigues:** Boa. E aí daig um ponto bem importante é que a gente não deveria ter aceitado

**Gustavo Bertolino:** Vin.

**Vinicius Rodrigues:** criar essa person porque tem uma informação ausente, né?

  
  

### **00:01:22**

  

**Vinicius Rodrigues:** Então na na parte ali de criação a gente requisita vários campos.

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** Talvez a gente só não não tornou obrigatório o campo número, né, na hora de salvar o endereço.

**Gustavo Bertolino:** Aham. É, foi uma das possíveis soluções que eu coloquei ali como como caminho,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** tá? no próprio card,

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** eu eu deixei ali e na tradu com ali no canal mesmo, eu já coloquei essa possibilidade, tá?

**Vinicius Rodrigues:** Ah, bom. Ah, legal.

**Marcelo Rodrigues (Marcelinho):** Mas aí a trava para person seria global todos os produtos

**Gustavo Bertolino:** seria para quem entra pela nova esteira, né, na criação ali de uma person,

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** de uma versão, né, ele já ele já verificaria essa essa questão do número porque atualmente tá flexibilizado.

**Marcelo Rodrigues (Marcelinho):** Então, mas é dentro de

**Vinicius Rodrigues:** da Mas aí, Marcelinho, eh eh é que tem dois caminhos,

**Marcelo Rodrigues (Marcelinho):** person.

**Vinicius Rodrigues:** né? O nosso é o é é o caminho dos leads que vem por acquisition.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** O pessoal lá do outro de restricting eh vem por vem por vem por outro canal.

  
  

### **00:02:16**

  

**Vinicius Rodrigues:** Então a gente só travaria nesse nesse para quem vem por aquisition,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Mas o ponto é que eh mas é em em person isso é dentro de acquisition essa validação que você

**Gustavo Bertolino:** Não, não. Ô,

**Marcelo Rodrigues (Marcelinho):** fala.

**Gustavo Bertolino:** Marcelinho, dentro de do AL a gente faria essa validação do número também,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** porque atualmente ele tá ele tá ele tá flexível.

**Marcelo Rodrigues (Marcelinho):** entendi.

**Gustavo Bertolino:** Então é o que o Vini falou,

**Marcelo Rodrigues (Marcelinho):** Mas a gente descarta.

**Gustavo Bertolino:** ó, a gente poderia ir lá no Ael e ajustar isso também, deix tornar isso obrigatório para já na na entrada ali na na entrada

**Marcelo Rodrigues (Marcelinho):** Угу.

**Gustavo Bertolino:** do da criação do lead na nova esteira da Lap, né, ele já não permitia a criação. No.

**Marcelo Rodrigues (Marcelinho):** Поли. fala que não é elegível e jogar para esteira antiga.

**Gustavo Bertolino:** Não, não, tipo, é, aí eu já não sei como que a gente poderia proceder, mas tipo, ter essa amarração logo na entrada ali do da criação do lead, entendeu?

  
  

### **00:03:09**

  

**Gustavo Bertolino:** dentro do dentro do

**Vinicius Rodrigues:** Nesse caso, nesse caso,

**Gustavo Bertolino:** Ael

**Vinicius Rodrigues:** Ô, aí você tá falando na L porque é também no Ael, né? Mas a gente faria também do nosso lado.

**Gustavo Bertolino:** do nosso

**Vinicius Rodrigues:** É porque foi foi um foi um lead de Ael que falhou.

**Gustavo Bertolino:** lado.

**Vinicius Rodrigues:** Eu não, acho que eu não entendi essa parte.

**Gustavo Bertolino:** Não, o lead ele entrou pelo Auto Ls, é o AL,

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** e aí ele entrou e conseguiu criar o lead sem o número, entendeu?

**Mateus Alcova:** Caraca,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** E aí uma das uma das formas da gente não permitir isso mais seria

**Mateus Alcova:** que doido isso, velho.

**Gustavo Bertolino:** justamente no autons, que tô chamando aqui de Ael, travar esse número também,

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Eu tô aqui tá falando na L.

**Gustavo Bertolino:** É, eu tô us,

**Vinicius Rodrigues:** Eu tô pensando, pô, a L é outro nome para restruct,

**Gustavo Bertolino:** eu tô não tô usando a terminologia que o que

**Mateus Alcova:** Que que é? Que que é o A,

**Vinicius Rodrigues:** mas a L é é feito não

  
  

### **00:03:55**

  

**Mateus Alcova:** velho?

**Gustavo Bertolino:** o Renato até colocou aqui.

**Vinicius Rodrigues:** faz sentido. E eh hoje quando chega um um campo ausente a gente a gente entende que não é possível criar uma lap, criar uma PON, criar uma asset. Então a gente só eh lança um exception, então a gente eh daria erro, né, e acabaria descartando. Eh nem criaria essa lap, né,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** ele daria erro.

**Gustavo Bertolino:** não, não, não chegaria a criar

**Vinicius Rodrigues:** Aí tem que ver o que aconteceria nesse nessa situação, né? Porque não tem lápis para descartar. Eh, mas pô, é boa boa pergunta. Eu não sei se é síncrono essa parte da criação,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** porque se for síncrono aí já vai aí, acredito que vai dar erro, o low simulation vai escritar esse erro e já vai direcionar para pra antiga,

**Gustavo Bertolino:** Porque esse ciclo de de criação não tá amarrado com aquela flag de true ou false no final

**Vinicius Rodrigues:** sabe?

**Gustavo Bertolino:** das contas do pré-filtro.

**Vinicius Rodrigues:** Tá, tá. Você só só cria controle.

**Marcelo Rodrigues (Marcelinho):** É logo depois,

**Gustavo Bertolino:** E aí não,

  
  

### **00:04:46**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** pera aí. É,

**Marcelo Rodrigues (Marcelinho):** Primeiro roda o filtro,

**Gustavo Bertolino:** aí se tiver,

**Vinicius Rodrigues:** E perfeito.

**Marcelo Rodrigues (Marcelinho):** depois roda essa regra.

**Gustavo Bertolino:** beleza. Então a criação ela é independente do desse buleano aqui que fala pro pro Long Simulation,

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** ó, tá a tá tá tá iniciada a criação da do lead na nova esteira.

**Marcelo Rodrigues (Marcelinho):** Não é que assim, o indicador da PQ só fala assim:"Olha, é possível colocar aí autoactilas vai decidir se vem para dentro".

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** Aí ele olha a feature flag, o percentual e se quiser uma regra adicional também olha.

**Gustavo Bertolino:** isso.

**Marcelo Rodrigues (Marcelinho):** Nesse ponto a gente podia falar não, não é elegível porque não tem um o número.

**Gustavo Bertolino:** Mas assim,

**Marcelo Rodrigues (Marcelinho):** A gente

**Gustavo Bertolino:** o end point que cria, ele na verdade é um end point de pré-filtro,

**Marcelo Rodrigues (Marcelinho):** joga

**Gustavo Bertolino:** certo? O end point que que low simulative requisita para de fato criar startar a criação do da lap nova esteira é aquele end point de pré-filtro, não é?

  
  

### **00:05:37**

  

**Marcelo Rodrigues (Marcelinho):** então, mas deveria estar antes de pedir para criar, certo? Não deveria ter uma um cheque lá antes. Se essa informação é obrigatória, a gente tem que ter um cheque antes de elegibilidade.

**Vinicius Rodrigues:** Hum. tá tá fazendo,

**Marcelo Rodrigues (Marcelinho):** Por quê?

**Vinicius Rodrigues:** você tá falando um, tá dando uma sugestão, né, de de

**Marcelo Rodrigues (Marcelinho):** Isso. uma sugestão pra gente resolver rápido essa parada aí agora,

**Gustavo Bertolino:** А

**Marcelo Rodrigues (Marcelinho):** mas só que e aí a gente começa a olhar volumetria. Será que vale a pena a gente tratar esse tipo de coisa? Aí a gente é importante a gente metrificar essas coisas, né?

**Mateus Alcova:** É,

**Gustavo Bertolino:** É, pelo que

**Mateus Alcova:** você falou da exception, né, Vini?

**Marcelo Rodrigues (Marcelinho):** Ok.

**Mateus Alcova:** Eh, você falou da Inception,

**Gustavo Bertolino:** M.

**Mateus Alcova:** né,

**Vinicius Rodrigues:** Oi.

**Mateus Alcova:** que dá. Seria bom a gente olhar para ela também no Data Dog e os logs lá, né?

**Vinicius Rodrigues:** É, também hoje hoje o número não sei porque não entrou nessa, né, mas hoje quando falta alguma informação a gente lança um exception.

  
  

### **00:06:21**

  

**Vinicius Rodrigues:** Talvez a gente a gente até perde esse lead, porque tem um detalhe aqui, né? Depois que ele passa pela flag, eu acho que a criação do da da lap da do asset do pron, ela acontece de forma síncrona. Então o lance simulation não vai mais escutar e eh eh esse erro, então a gente perdeu perdeu aquele lead,

**Gustavo Bertolino:** Exato. É, é esse o ponto.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Eu tava perguntando se tava trelado ao pré-filtro ou não,

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** porque se tivesse ele só retornaria um false e aí o Long Simulation pegaria isso e falar:"Não, preciso criar então no na esteira antiga".

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Como esse processo é assíncrono, aí a gente perdeu mesmo. Aí low simulation vai inclusive ser informado, ó, true,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** tipo, tá com a nova esteira agora. E lá ele, o autoactil los não conseguiu se resolver.

**Vinicius Rodrigues:** Sim, mas a ideia do Marcelin também é boa, né?

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Porque a gente só só passa pelos acquisition e e vê se todos os obrigatórios estão preenchidos,

**Gustavo Bertolino:** tem que e verifica.

  
  

### **00:07:10**

  

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Mas é importante só a gente eh de alguma forma metrificar isso pra gente conseguir ver depois drop do funil.

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** Ah, por que que tá elegibilidade mais baixa, tal? Mas enfim,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** isso acho que que a gente não vai conseguir resolver essa parada aí tão simples.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Não é criar uma tela para fazer isso

**Vinicius Rodrigues:** é, mas o mais importante já chegou até citou,

**Marcelo Rodrigues (Marcelinho):** agora.

**Vinicius Rodrigues:** né? O número não já devia ter vindo preenchido desde aquis.

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** A falha tá ali,

**Gustavo Bertolino:** É isso que eu eu ia levantar.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Ele não pede, né?

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** Número pede

**Marcelo Rodrigues (Marcelinho):** Ele pede o número da casa.

**Gustavo Bertolino:** mas então essa essa hipótese que eu tô que eu levantei lá pro pessoal de aquis.

**Vinicius Rodrigues:** número.

**Gustavo Bertolino:** Pessoal, esse form aqui para return que é muito parecido comform padrão,

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** Ah, o outro ali

**Gustavo Bertolino:** ele tá eh ele tá permitindo porque é um return esse caso,

  
  

### **00:07:48**

  

**Vinicius Rodrigues:** Вот.

**Gustavo Bertolino:** tá? Por isso que ele é, ele também tem essa peculiaridade.

**Marcelo Rodrigues (Marcelinho):** foi

**Gustavo Bertolino:** E aí por isso que eu levantei a bola lá pro Aquisí, porque a gente não tem que ficar tratando esse tipo de de dado, sendo que é o primeiro goleiro ali, ele que deveria barrar e não permitir sem número, porque é um dado obrigatório para esteira aqui, entendeu?

**Marcelo Rodrigues (Marcelinho):** returning, cara. deveria entrar na esteira

**Gustavo Bertolino:** Sim, a gente concordou de fazer isso,

**Marcelo Rodrigues (Marcelinho):** nova

**Gustavo Bertolino:** returning e first low. A gente a gente alinhou de fazer esse esse esse essa tratativa para esses dois lead, para esses dois tipos de lead.

**Marcelo Rodrigues (Marcelinho):** não.

**Gustavo Bertolino:** Por quê? porque é um um cliente que não tem contrato ativo em nenhum produto e também não tem contrato quitado. Ele não é um quitado, ele só preencheu uma primeira vez o litform, saiu e depois retornou novamente. Então ele não tem nenhum tipo de caracterização diferente de um fortilowa em termos de crédito,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** entendeu? Então,

  
  

### **00:08:41**

  

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Gustavo Bertolino:** por isso que a gente decidiu lá naquele filtro lá de repetition, a gente entendeu que, ah, return pode passar também,

**Marcelo Rodrigues (Marcelinho):** Uhum. É, fica

**Gustavo Bertolino:** só que o returning quando ele volta,

**Marcelo Rodrigues (Marcelinho):** sentido.

**Gustavo Bertolino:** ele volta pro lead para esse lead form, para essa rota de revisão. Então, eu tô achando que nessa rota ele tá, ele tá Tá, tem um furo aí, ele não tá, ele tá, ele não tá verificando os dados obrigatórios ali de endereço. Por exemplo, ele deixou pass deixou passar o cliente ali no lead formere,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Gustavo Bertolino:** por exemplo, coisa que não acontece no leitad formão, né?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que o ponto é aí realmente, né? Esse número tá aí, né? Eu acho que resolve até paraa esteira antiga, porque esteira antiga ela deve ter algum processo manual que cai lá quando não tem esse número. Eles nem sabem

**Gustavo Bertolino:** E foi o que aconteceu,

**Marcelo Rodrigues (Marcelinho):** disso.

**Gustavo Bertolino:** esse lead mais tarde foi paraa esteira antiga e conseguiu dar prosseguimento inclusive com com o número que tava faltando de endereço.

  
  

### **00:09:33**

  

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** Eh

**Marcelo Rodrigues (Marcelinho):** e a galera bota acho que algum número lá aleatório.

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** Pode ser isso.

**Gustavo Bertolino:** então, mas aí eles corrigiram na ficha, né? Eu imagino,

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** imagino.

**Marcelo Rodrigues (Marcelinho):** mas se a gente resolvesse essa parada lá e já deixasse como obrigatório pro cliente preencher,

**Gustavo Bertolino:** Ah, sim. Aí morre esse processo.

**Marcelo Rodrigues (Marcelinho):** resolvia nas duas esteiras.

**Gustavo Bertolino:** É, morre esse processo manual,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** inclusive na na esteira antiga.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** É um bom ponto.

**Vinicius Rodrigues:** na antiga cairia para preparação,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** né, que quando não tem uma ficha completa.

**Gustavo Bertolino:** É por isso,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** lembrei.

**Gustavo Bertolino:** por isso que eu não levantei essa esse não levantei esse caminho de ir por low simulation, porque na verdade o ideal seria corrigir lá na fonte, né,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Gustavo Bertolino:** lá no na primeira entrada,

  
  

### **00:10:06**

  

**Marcelo Rodrigues (Marcelinho):** concordo.

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Eu ten razão. É, acho que é isso mesmo. Esse é o caminho mesmo. Primeira alternativa.

**Gustavo Bertolino:** E aí uma outra frente que eu tô trabalhando é justamente com o pessoal lá de motores para entender,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** ó, tipo, isso aí deveria ser rejeitado por ele faltar o número ali do endereço na política de isenção, né, de de residência, porque ele passou. Então, foi uma outra uma outra questão que eu levantei lá com eles e que eles ainda vão estou

**Marcelo Rodrigues (Marcelinho):** então.

**Gustavo Bertolino:** estou no aguardo para para ter uma resposta deles.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Mas é isso,

**Marcelo Rodrigues (Marcelinho):** Boa.

**Gustavo Bertolino:** tudo

**Vinicius Rodrigues:** muito.

**Marcelo Rodrigues (Marcelinho):** É muita treta,

**Vinicius Rodrigues:** Eh, é.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Mas aí só, só para,

**Gustavo Bertolino:** isso.

**Vinicius Rodrigues:** só para aproveitar a oportunidade de de atuação assim. Eh, então o o o Google meio que identificou que o problema identificou que é um problema exclusivo para para aquele LF review, né, que é o Z returning.

  
  

### **00:10:55**

  

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** E aí, Aquisão tá mandando informação faltante ali, não tá

**Gustavo Bertolino:** É minha minha principal hipótese,

**Vinicius Rodrigues:** mandando

**Gustavo Bertolino:** porque cara, tipo, em acquisition, os dados que foram gravados desse lead tá sem o número, então não tem como eles responderem algo diferente,

**Vinicius Rodrigues:** perfeito. Aí como é um como é um volume muito baixo,

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** eu acho que aí não sei é o o você dá insumo para eles tentar corrigir e a gente monitora isso ou a gente tem que ficar em cima para essa correção sair o quanto antes? Porque sabe, eu tô perguntando assim mais de de atuação nessas situações, quando a gente fica com problema do outro time, se a gente só tem que relatar e falar e e passar a monitorar esse tipo de problema ou precisa investir tempo e ou até sugerir um iners para tentar corrigir,

**Gustavo Bertolino:** É, minha visão,

**Vinicius Rodrigues:** sabe?

**Gustavo Bertolino:** como é volume muito baixo, eu acho que vale por enquanto a gente jogar bola fala para eles, ver o que eles podem fazer, ver se eles têm capacity e a gente monitorar aqui do nosso lado para ver se novos casos ocorrem. Se o volume de caso começar a aumentar, aí a gente começa a puxar a bola de ter um inerce ou alguma coisa eh do nosso lado, tá?

  
  

### **00:12:04**

  

**Gustavo Bertolino:** V, eu penso dessa

**Vinicius Rodrigues:** Boa. Uhum.

**Gustavo Bertolino:** forma.

**Vinicius Rodrigues:** Não faz sentido mesmo.

**Gustavo Bertolino:** Bom, beleza. Eh, aí de resto, tô vendo ali as alertas, né? tem acho que três mensagens ali numa na DLQ do do autoecutilas. E aí eu vou dar uma olhada. E também aqueles ah aqueles erros não determinísticos do temporal que tem eh alguns algumas lápis ali no temporon com falha. Eu preciso dar uma olhada também para entender se foi descartada já a lap e tudo mais, tá? Então é isso.

**Marcelo Rodrigues (Marcelinho):** Bom, coisa para caramba.

**Gustavo Bertolino:** Vai

**Marcelo Rodrigues (Marcelinho):** Rolando ao mesmo tempo e abrindo cada vez mais, né? Eh, bom, tô estudando a estrutura ali de refluxo automático.

**Gustavo Bertolino:** dar

**Marcelo Rodrigues (Marcelinho):** Eu mandei no ali no canal, se vocês puderem olhar ali, eu vou ficou meio escondido, né? Foi ontem à noite que eu mandei. Eh, mas com a solução já pensando da estrutura de sinal externo de refluxo, tá? A ideia ser genérico, né?

  
  

### **00:13:11**

  

**Marcelo Rodrigues (Marcelinho):** Uma estrutura que você recebe um sinal de alteração de alguma coisa, então ele fala:"Ó, alterou tal coisa". E aí o orquestrador reage a isso. Isso é importante porque no pressure test, que nem eu tinha falado, a gente vai precisar fazer pelo menos aquela primeira parte de então essa solução tá focada no mínimo. Ela criaria estrutura e focaria só na mudança deete. Quando você muda um asset na lap, ele sinaliza para dentro do orquestrador, tá?

**Gustavo Bertolino:** que seria mudar a garantia em si ou dados da garantia.

**Marcelo Rodrigues (Marcelinho):** eh mudar eh na verdade o caramba,

**Gustavo Bertolino:** Marcelinho,

**Marcelo Rodrigues (Marcelinho):** será que eu agora falando aqui em coisa, eu vou dar uma revisada ali se ele colocou não,

**Gustavo Bertolino:** já serve para ambos, tipo, mudar um dado específico da garantia que tá ali permanece ou que ou da mudança da garantia como como

**Marcelo Rodrigues (Marcelinho):** porque

**Gustavo Bertolino:** um todo.

**Marcelo Rodrigues (Marcelinho):** mudança de versão da garantia deveria acionar, só que eu tô achando que eu apontei pro não é errado.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Eu acho que lá na na doca ficou personantes.

  
  

### **00:14:08**

  

**Marcelo Rodrigues (Marcelinho):** Eu preciso ajustar isso só na doca agora que estão me ligando,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** cara. Eh, tem que ser a diet,

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** na verdade. Eu vou trocar isso na doc, tá? Mas entenda a mesma a mesma estrutura lá. Ele é uma

**Gustavo Bertolino:** A estratégia, a estratégia,

**Marcelo Rodrigues (Marcelinho):** operação

**Gustavo Bertolino:** tipo, mudou a versão, ele já pingaria um sinal.

**Marcelo Rodrigues (Marcelinho):** isso eu eh que eu na solução acho que tá para eh para participantes,

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** mas tá errado. Tem que ser asset, porque o que a gente combinou era o asset trocar e não o participante mudar. Mas você mudou qualquer coisa no nó ali de baixo,

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** ele ele recomputa para justamente reabrir e colocar fazer, né, o que tem que fazer. É, o ponto é assim,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** a gente não eh definiu ainda no sistema inclusive o que fazer, né, quando reabrir. Aí a gente vai reprocessar alguma coisa.

  
  

### **00:14:55**

  

**Marcelo Rodrigues (Marcelinho):** Então não tem nem definido ainda.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Eu vou ver aqui como é que a gente vai fazer para pelo menos mocar isso aí para mostrar que olha, tá tendo uma reação, tal, a gente, enfim, é muita coisa para ver em pouco tempo, né? Eu acho que o prazo que eu coloquei ela ficou apertado mesmo por causa disso. Eh, bom, tiveram algumas outras melhorias aí que eu mandei, tá? Eh, tem um outro também do filtro de peffs, do, eu percebi que tem um bug ali no filtro de dos pefs, é esse mesmo que ele tá rodando toda vez aquele teste completo em qualquer alteração que você faz no adquistrador. Aí é um, é por causa de um bug mesmo da configuração, tá? Esse aí eu acho que eu já até abri o PR aqui, vou confirmar, mas eh eu acho que eu vou precisar de review dele já. É, tá tá aberto o PR aqui. Eu não sei se eu postei lá. Eh, enfim, vou só revisar isso aí, mas acho que já tá para para review, tá?

**Gustavo Bertolino:** О.

  
  

### **00:15:57**

  

**Marcelo Rodrigues (Marcelinho):** E esse daí quando eu rodei o teste, eu percebi que tava faltando uma cobertura. Então vai ser aí que eu também tô implementando pra gente ter um relatório zerado, então não ficar lá ó, seis cenários não testados, vai gerar pergunta lá, né? Questionamento para gente rodar. Mas aí já fiz local e tá funcionando.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Tô só acertando detalhes também. Vou mandar outro PR também para isso, tá? Eu acho que é tudo isso daí, tudo relacionado a esse mundo do pressure test.

**Gustavo Bertolino:** Vai lá, Mari.

**Mariana Munari:** Bom dia.

**Gustavo Bertolino:** Bom dia,

**Mariana Munari:** Eh, eu tô trabalhando na parte da componentização da tela de resumo. Eh, eu fiz algumas alguns componentes ontem eu finalizei, né, atualização e configuração da LIB, novo design system. Aí, agora eu tô trabalhando nesse último componente. Aí depois eu vou montar só o layout mesmo, juntando todos os componentes. Aí depois a próxima ali, eu acho que tem algumas algumas configurações a mais, né, que você abriu, né, Gustavo? Aquela em log,

**Gustavo Bertolino:** É,

  
  

### **00:17:04**

  

**Mariana Munari:** né?

**Gustavo Bertolino:** acho que é bom vamos fazer um um feito e conferido aqui, Mari, só para ver se tá casando com que com o que tá especificado aqui para para ir fechando as arestas assim, sabe? É mais para fazer um double check mesmo.

**Mariana Munari:** Beleza. na minha parte é isso.

**Gustavo Bertolino:** Boa.

**Mateus Alcova:** Bom,

**Gustavo Bertolino:** Vai lá,

**Mateus Alcova:** galera,

**Gustavo Bertolino:** má.

**Mateus Alcova:** bom, da minha parte, eh, eu tô no ed point aqui do de trazer os dados para paraa Mari, né, em tela. Eh, eu já consegui reutilizar ali as partes das condições, né? Eh, reutilizar assim, eu movi para Sherd, né, todo o esquema lá de pring, por exemplo, e tudo mais. E aí agora, eu, como eu criei uma carry específica paraa tela, eh, eu tô indo em cada plataforma, tipo na parte de débitos ali em asset para pegar informação do veículo. É em asset, né, que fica informação do veículo, né, eh, o nome dele, as condições que a tela informa, né? Eh, enfim, eu tô populando a carry ali para tudo que a tela precisa.

**Gustavo Bertolino:** Essa

  
  

### **00:18:14**

  

**Mateus Alcova:** Eh, tô indo com base na

**Gustavo Bertolino:** se se a tela precisar apresentar dados de asset,

**Mateus Alcova:** lap.

**Gustavo Bertolino:** é no backend de asset que você precisa, Mat,

**Mateus Alcova:** Isso,

**Gustavo Bertolino:** para

**Mateus Alcova:** isso mesmo. Eh, é que existe essa carry lá no plataforma grafic, aí eu consigo conectar tudo em uma carry só, entendeu?

**Gustavo Bertolino:** А

**Mateus Alcova:** Eh, aí eu consigo trazer tudo que a tela precisa.

**Gustavo Bertolino:** Да.

**Mateus Alcova:** Eh, bom, tô bem focado nisso aí em paralelo. Eh, eu, galera, tá rolando um várias coisinhas, né, no Widgit ali que eu notei. Eh, por exemplo, eu fui abrir as PRs lá, né, poxa, e adicionando os pacotes novos que eu passei pra don, eh, sobre o propósito do review, né, eh, os pacotes de API e tal, com eh tem essa estrutura, né? E basicamente esses PRs demoraram tipo 40 minutos para rodar o o Qual Gate. Eh, que que isso quer dizer? Tipo, o repositório cresceu, né? né? O mono cresceu bastante e tem muito teste unitário sendo executado, por mais que é em em sete trads ali rodando em paralelo, eh, não foi o suficiente, né?

  
  

### **00:19:31**

  

**Mateus Alcova:** Eh, e aí eu puxei esse step técnico embaixo aí em paralelo mesmo, eh, que a ideia é criar uma matrix ali dentro do dos testes mesmo, eh, e tentar, eh, separar mais, sabe? tipo, tentar diminuir ainda mais esse tempo. Eh, então tô conversando com o Cloud aqui quando eh eu guardo coisas da tarefa principal, tá? Para ajustar. Yeah.

**Vinicius Rodrigues:** Boa. Ah, tá. Não tem tesquec ali eh, no meu nome, mas eu tô eh ontem eu atuei para entender o o processo completo de IQ, né, como é na esteira antiga e como vai ser essa nova esteira. Então, a gente identificou ali algumas atividades que precisam ser feitas, precisa liberar aba de débitos pro time de BSP ali nos dados da proposta. Eh, e também tô vendo um detalhe ali que faltou no design que eu já alinhei com a Érica, onde a gente não adicionou o botãozinho para poder ver o arquivo. Ele vê a listagem, vê quais o nome do arquivo, mas consegue abrir o arquivo, né? É, em outra aba. Então, hoje eu vou focar nisso aí porque isso é isso é necessário para liberar e querer pro pessoal, tá?

**Gustavo Bertolino:** Boa.

  
  

### **00:20:55**

  

**Gustavo Bertolino:** Bom,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** fechamos aqui,

**Mateus Alcova:** Vini, sobre isso aí.

**Gustavo Bertolino:** pessoal.

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** Опа.

**Mateus Alcova:** Ouv sobre isso aí, já tem um recurso pronto lá em no pacote de documents,

**Gustavo Bertolino:** Чо?

**Mateus Alcova:** tá? Tanto cloud quanto só colocar acho que eh no front

**Vinicius Rodrigues:** Perfeito.

**Mateus Alcova:** mesmo componente lá, mas end points, tal, tem tudo pronto para isso.

**Vinicius Rodrigues:** Ah, boa. Exato. Exatamente. inclusive é eh eh essa essa essa essa esse lance, né, do, por exemplo, agora vai ser o package de débitos acessando o client do package de documents, né? Eh, na no quando eu fui repassar a spec ali com Kauan, a gente tava debatendo sobre isso, porque eh ali no entendimento do pessoal de backoffice,

**Mateus Alcova:** M.

**Vinicius Rodrigues:** packages não deveriam consumir outros packages, mas na minha visão e fui a que eu segui, eu até argumentei com ele ali que eh, por exemplo, o package de de débitos, ele não precisa implementar o seu próprio client, dado que docum já oferece isso e o client é o mesmo. É, o client não carrega regra de negócio.

  
  

### **00:21:59**

  

**Vinicius Rodrigues:** O client é literalmente a integração com com os end points ali, sabe? E daí eu fiz isso,

**Mateus Alcova:** Sì.

**Vinicius Rodrigues:** por exemplo, na hora de anexar na na hora de anexar arquivos. Então, reaproveitei desse mesmo client. O o o detect, não é o detect, né? Mas o o link ali do do backoffice hoje já permite isso, essa integração package com package.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** E aí eu tô seguindo assim porque, cara,

**Mateus Alcova:** Aham.

**Vinicius Rodrigues:** eu não vi não consegui ver argumento para falar que eu pô não deveria apontar pro package de outro serv ou para outro package,

**Mateus Alcova:** É, isso é um pouco perigoso,

**Vinicius Rodrigues:** sabe?

**Mateus Alcova:** tá, Vini? Porque assim, ó, imagina é a ideia é a gente separa os domínios mesmo, né? E aí se por acaso,

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** como se a gente for nessa linha que tiver fazendo manutenção, mudar lá o end, tipo assim, ó, tô no tô trabalhando aqui em document, alterei algo no end point aqui de client, eh, ele não tem a noção que vários outros clients utilizam esse mesmo ed point de document, entendeu?

  
  

### **00:22:58**

  

**Mateus Alcova:** Aí vai quebrar um em outro local que,

**Vinicius Rodrigues:** Certo.

**Mateus Alcova:** tipo, o cara nem imagina, sabe? Eh, porque ele não tá vendo na telinha dele ali, sabe, no pacote dele.

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** Eh, por isso que talvez seria bom alguma coisa de Sheard ou Common ali, né? Eh, mas é um bom ponto.

**Vinicius Rodrigues:** Hum.

**Mateus Alcova:** É tipo, vai evoluindo a a arquitetura,

**Gustavo Bertolino:** Kom.

**Mateus Alcova:** né? E cada vez mais a gente precisa conversar sobre isso aí, né?

**Vinicius Rodrigues:** Tá, tá. Tá beleza. É,

**Mateus Alcova:** Esse é o ponto que mais para mim pega assim,

**Vinicius Rodrigues:** sim.

**Mateus Alcova:** porque você não sabe quais são os pacotes que tão utilizando algum recurso seu, sabe? Eh, e não deveria ter esse essa preocupação, sabe? Eu tô criando um package porque ele é independente ali. Eh, ele tá usando os end points que tá aqui nessa caixinha, sabe?

**Vinicius Rodrigues:** Hum.

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Tá.

**Mateus Alcova:** é mais para mim esse é o que pega assim.

**Vinicius Rodrigues:** Eh, eh, eh, eh, acho que eh é que a gente não tem um um um espelho eh no

  
  

### **00:23:58**

  

**Mateus Alcova:** He.

**Vinicius Rodrigues:** backend geralmente a gente não faz assim, né? A gente não tem esse conceito de packages isolados onde tá tá tô

**Mateus Alcova:** Hum. Sim. É um pouco diferente,

**Vinicius Rodrigues:** entendendo agora.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** Não, beleza. Eh,

**Gustavo Bertolino:** Mas não pode,

**Mateus Alcova:** Eh

**Vinicius Rodrigues:** acho que pode falar não perguntar se se que que se se o mat acha que

**Gustavo Bertolino:** pode falar, V.

**Vinicius Rodrigues:** esse para fazer esse get do document, né? Já deveria então fazer num num client à parte aqui dentro dentro do package de débit.

**Mateus Alcova:** é porque daí deixa eu vou dar uma pensada aqui porque vai desencadear um monte de necessidades, né? também,

**Vinicius Rodrigues:** Exato. Exatamente.

**Mateus Alcova:** porque você vai criar o client no seu lado,

**Vinicius Rodrigues:** É replicar replicar esquema,

**Mateus Alcova:** aí vai tipo, beleza, o que vai ser reutilizado, então eh,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** vai ser o que vai ser reutilizado é o gat, sei lá, tipo, dá para estressar isso e entender

**Vinicius Rodrigues:** Ah, então inclusive tem um ponto, eh, os nomes, eu não acho.

**Mateus Alcova:** melhor.

  
  

### **00:24:54**

  

**Vinicius Rodrigues:** O gateway é a camada mais gator é a é a é a camada que você que o service se integra. Agora esqueci, eu esqueci a terminologia.

**Mateus Alcova:** Isso, isso mesmo.

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** boa.

**Mateus Alcova:** É gateway,

**Vinicius Rodrigues:** Não.

**Mateus Alcova:** tipo, tô requisitando um serviço externo fora aqui do do meu repositório,

**Vinicius Rodrigues:** Ah, boa. Aí vem aí aí um ponto. Eh, os services de do package de débitos,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** tá tá tá consumindo os o gate. Eu sei que eu tô consumindo a camada mais próximo do serviço externo que tá sendo consumido, porque esse eu entendi que não carrega regra de negócio.

**Mateus Alcova:** Tá. Sim.

**Vinicius Rodrigues:** a outra camada que é o que é o BFF do do package, aí não faz sentido mesa consumir porque o BFF serve dados só pro package. Então tô reproveitando só o gate ele mesmo que para mim não ter que fazer o mesmo processo de para consumir o mesmo serviço,

**Mateus Alcova:** Hum.

**Vinicius Rodrigues:** sabe?

**Mateus Alcova:** Aham. Bacana.

**Vinicius Rodrigues:** Então acho que aí menos mal também, tá? E eh acho que o que não o que não dá para fazer é um package consumir o o BFF de outro,

  
  

### **00:25:46**

  

**Mateus Alcova:** Sim.

**Vinicius Rodrigues:** né? Eh assim, de forma direta.

**Mateus Alcova:** É, talvez, ó, eh, o que o pessoal fez aqui já que o acho que o Gu fez aqui, ó, CPI Gator, né? Ele colocou lá, você colocou lá em Shard, né, Go? No

**Gustavo Bertolino:** É, ele,

**Mateus Alcova:** BFF,

**Gustavo Bertolino:** eu acho que ele tá num pacote dentro de BFF, ele tá num pacote que você permite exportar o gator

**Mateus Alcova:** né?

**Gustavo Bertolino:** diretamente.

**Mateus Alcova:** Então,

**Vinicius Rodrigues:** É, mas é porque CP é porque CP é um serviço mais isolado,

**Mateus Alcova:** mas é diferente,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** mais isolado.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** Exato. Faz muito mais

**Vinicius Rodrigues:** documents é uma entidade,

**Gustavo Bertolino:** e ele é isso.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** E assim, o gator em si,

**Mateus Alcova:** sentido.

**Gustavo Bertolino:** eu deixei ele shared. Por quê? Porque alguma outra, algum outro pacote que pode querer usar esse gate e não precisar importar outras coisas do BFF de Sherid, entendeu?

**Mateus Alcova:** Sim.

**Gustavo Bertolino:** Então,

  
  

### **00:26:33**

  

**Mateus Alcova:** Maravilha.

**Gustavo Bertolino:** tipo, eh, vários packags podem usar esse mesmo gate para não precisar ficar replicando a mesma integração de de back end com mundo externo,

**Mateus Alcova:** Ah, acho que eu vi uma visão antiga.

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** Deixa eu fazer o download de master aqui. Entendigo.

**Gustavo Bertolino:** Mas o a maneira como eu fiz ali, acho que se você importar o Sher Bff, você já consegue acessar o esse gate compartilhável para que para que você não precise ficar

**Mateus Alcova:** Sim, sim, com

**Gustavo Bertolino:** criando vários importes ali.

**Mateus Alcova:** certeza.

**Vinicius Rodrigues:** Вот.

**Gustavo Bertolino:** Você faz um import só e pega os esquemas desse gate aí compartilhado e tudo mais, tá?

**Mateus Alcova:** Aham. Mas beleza. Acho que é um bom ponto de estressar isso aqui nessa no que no que foi feito ali, né?

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Mas então aí o o Vini seguiria nessa nessa abordagem que ele que ele sustentou ali com o Kauan? Como que como que seguiria?

**Mateus Alcova:** Acho que por hora pode seguir, mas tipo tem tem eh esse problema assim que pode acontecer, sabe? Se alguém mudar o end point, ele não vai ter essa noção que utiliza em outro package, né?

  
  

### **00:27:55**

  

**Gustavo Bertolino:** M.

**Mateus Alcova:** Eh, tá fora da do seu contexto ali, sabe? Sua caixinha ali.

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** Eh, eu vou estressar esse ponto,

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** Vinel. Eu trago para você

**Vinicius Rodrigues:** não, mas faz sentido, Mat.

**Mateus Alcova:** mais.

**Vinicius Rodrigues:** que acho que principalmente acho que você que tá ali mais a eh mais à frente do fronte, né,

**Mateus Alcova:** Uhum.

**Vinicius Rodrigues:** acho que a essa ADRs em relação a à integração entre packages, organização, facilitaria muito, né, porque acho que hoje é muito subjetivo,

**Mateus Alcova:** É, faltou.

**Vinicius Rodrigues:** né,

**Mateus Alcova:** Sim,

**Vinicius Rodrigues:** a gente, pô, um pode entender de uma forma,

**Mateus Alcova:** sim,

**Vinicius Rodrigues:** outro pode entender de outra, mas com o ADR é uma combinação que a gente faz em conjunto e fica marcado e fica escrito em pedra ali, né?

**Mateus Alcova:** sim,

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** cara.

**Vinicius Rodrigues:** seguir por esse caminho, mas acho que vale sim,

**Mateus Alcova:** Uhum. Um ótimo ponto,

**Vinicius Rodrigues:** tá?

**Mateus Alcova:** uma ótima necessidade para criar DR também. Vou anotar

  
  

### **00:28:51**

  

**Gustavo Bertolino:** Ó, aproveitando que vocês estão aqui,

**Mateus Alcova:** aqui.

**Gustavo Bertolino:** eu vou usar o póst dele também para perguntar uma questão lá para tirar uma dúvida sobre a tela ali de review. Aquela questão do dos dados de débito, a gente vai puxar do da LAAP também o front na ele vai puxar da LAP daquele campo, daquele subobjeto

**Mateus Alcova:** Debets. Não. Eu eu pensei nisso, tá go?

**Gustavo Bertolino:** dept

**Mateus Alcova:** Eu não sei se se tá certo ou

**Gustavo Bertolino:** na quebra que eu fiz. Não sei se isso tá tão explícito na nas tesques ali do dessa tela. Eh, vou fazer um double check porque aí precisa contemplar, né? Não só pegar o os dados ali de cálculo,

**Mateus Alcova:** beleza.

**Gustavo Bertolino:** né, de price, mas também teria que pegar esse esse valor do débito, né?

**Mateus Alcova:** É, vai ter que fazer um cálculo ali, né?

**Gustavo Bertolino:** Não, não um cálculo, mas ele pegar isso e trazer aqui para para essa tela, porque cálculo aí seria o da alçada de pring trazer isso calculado, entendeu?

**Mateus Alcova:** Ah, entendi. Beleza. achava que teria que ocorrer alguma subtração ali também, tá?

  
  

### **00:30:03**

  

**Gustavo Bertolino:** É, mas tipo, você que tá puxando essa parte do do BFF,

**Mateus Alcova:** Mas

**Gustavo Bertolino:** backend para alimentar essa tela, você tá você falou que tá buscando os cálculos de pricing,

**Mateus Alcova:** isso

**Gustavo Bertolino:** a simulação e tudo mais, reaproveitando que já existe. E esse campo aqui você vai alimentar com o campo, com aquele subobjeto de de débitos da Lápis, certo?

**Mateus Alcova:** isso mesmo.

**Gustavo Bertolino:** Mais cálculo, eu entendo que não deveria ser feito

**Mateus Alcova:** Tá. Não, beleza. É o que eu falei do cálculo,

**Gustavo Bertolino:** aqui.

**Mateus Alcova:** é mais tipo valor e solicitado e total a receber. Acho que eu tenho isso, né? Essa é a dúvida.

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Total a

**Marcelo Rodrigues (Marcelinho):** se não tiver

**Mateus Alcova:** É uma subtração, tá vendo? Então é 30.000 -

**Gustavo Bertolino:** é para para efeitos de

**Mateus Alcova:** 2846,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Так.

**Mateus Alcova:** né?

**Gustavo Bertolino:** apresentação, talvez faça sentido mesmo, né, realmente.

**Marcelo Rodrigues (Marcelinho):** Uhum.

  
  

### **00:30:47**

  

**Mateus Alcova:** É.

**Gustavo Bertolino:** Ô, ô, ô. Aí, Mat, ô, Mari, também se vocês puderem dar uma olhada no card que vocês estão atuando só, acho que é mais no card do MAT, né, ô Mat? Para contemplar essa,

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** para ver se tá documentado ali, contemplado na spec, tá, do card, mas eu eu acredito que você já esteja fazendo,

**Mateus Alcova:** Tá.

**Gustavo Bertolino:** né, dessa forma,

**Mateus Alcova:** Eh, o que eu notei,

**Gustavo Bertolino:** certo?

**Mateus Alcova:** Gu, é que não tinha uma tarefa para trazer os dados, tipo, o end point de trazer os dados. Por quê? Eu acho que foi, acho que foi muito na linha de reutilizar as coisas que já existem,

**Gustavo Bertolino:** Угуm.

**Mateus Alcova:** né? Eh, eu acho que daí o talvez o que faltou é que, tipo, além de reutilizar, precisaria ter mais dados também, né? Por exemplo, dados bancários,

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** os veículos. Então,

**Gustavo Bertolino:** tá.

**Mateus Alcova:** assim, precisa ser um end point focado para essa tela, sabe?

  
  

### **00:31:39**

  

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Tá.

**Mateus Alcova:** aí eu acabei criando essa tarefa que cria um end point focado pra tela. Eh, foi mais isso que eu fiz assim.

**Gustavo Bertolino:** Tá,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** tá. Então beleza.

**Mateus Alcova:** e aí?

**Gustavo Bertolino:** Tem.

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** É, então acabou passando na minha quebra ali contemplar esses outros dados também,

**Mateus Alcova:** Ã,

**Gustavo Bertolino:** porque não é só os dados da simulação, né?

**Mateus Alcova:** sim. É, não é só os dados da simulação.

**Gustavo Bertolino:** É.

**Mateus Alcova:** Isso mesmo. Tem dados bancários ali.

**Gustavo Bertolino:** Beleza.

**Mateus Alcova:** Eh, até um ponto,

**Gustavo Bertolino:** Tá.

**Mateus Alcova:** né? Ele é tudo mascarado, né? Onde eu vou conseguir isso também? Eu vou conseguir isso. Consigo na lápis também, pessoal. O agência conta,

**Gustavo Bertolino:** Os dados bancários,

**Mateus Alcova:** não lembro agora.

**Gustavo Bertolino:** os dados bancários estão gravados,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Gustavo Bertolino:** o Pix, né?

  
  

### **00:32:21**

  

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Tá, tá,

**Gustavo Bertolino:** Eles eles estão na lap,

**Vinicius Rodrigues:** tá na lap,

**Mateus Alcova:** tá na lap também,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** na lá é o agência conta,

**Mateus Alcova:** né? Perfeito.

**Marcelo Rodrigues (Marcelinho):** não lembro. Acho que tá também,

**Vinicius Rodrigues:** É, tem também.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Sim, tem sim,

**Vinicius Rodrigues:** É a a a netrin que fornece,

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** porque é,

**Mateus Alcova:** A netrin é verdade,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** né?

**Mateus Alcova:** netrin fechou.

**Gustavo Bertolino:** então nessa etapa já vai ter preenchido, tá, Mat? Mas cara,

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** me passa esses cards para eu dar uma olhada, fazer um double check ali, porque realmente precisa eu na quebra eu deveria ter ter contemplado isso também.

**Mateus Alcova:** Tá.

**Gustavo Bertolino:** Acabou, acabou passando.

**Mateus Alcova:** Não, tranquilo, pô.

**Marcelo Rodrigues (Marcelinho):** Essa mesk,

**Gustavo Bertolino:** M.

**Mateus Alcova:** Que é isso?

  
  

### **00:32:48**

  

**Marcelo Rodrigues (Marcelinho):** essa mes acontece no BFF.

**Mateus Alcova:** Sim, no BFF ele vai buscar na LAP mesmo e fazer toda a junção, tá, Marcelinho? M.

**Marcelo Rodrigues (Marcelinho):** อือ

**Vinicius Rodrigues:** Oh. Yeah.

**Mateus Alcova:** Eh, só foi uma tarefa, na verdade eu vou te passar no slack aí, tá? Que é isso aqui que eu tô atuando mesmo,

**Gustavo Bertolino:** Tá bem.

**Mateus Alcova:** ó. Aí eu deixei explícito ali que

**Gustavo Bertolino:** Tá

**Mateus Alcova:** precisava.

**Gustavo Bertolino:** beleza.

**Vinicius Rodrigues:** Um ponto, eh, vocês estavam questionando que de que de ter um um novo end point para alimentar essa tela, né?

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** Correto?

**Gustavo Bertolino:** não novo end point, mas reaproveitar o que já é usado por por proposal choice e proposal plane, né? Só que agora a gente entendeu o quê?

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** que o edit vai ser um novo edit,

**Vinicius Rodrigues:** Да.

**Gustavo Bertolino:** mas a gente vai reaproveitar as chamadas de backend para eh fazer a simulação e também gravar a proposta, né, que é o que já existe aí.

**Mateus Alcova:** Ja.

**Gustavo Bertolino:** Só que essa tela de review aqui, ele tem mais dados, né?

  
  

### **00:33:50**

  

**Gustavo Bertolino:** Então aí o MAT contemplou isso numa uma tarefa a parte ali para também ter essa eh essas chamadas no BFF ali, BFF desse e o wid

**Vinicius Rodrigues:** Então,

**Gustavo Bertolino:** novo.

**Mateus Alcova:** É,

**Vinicius Rodrigues:** BFF vai ter uma chamada para consumir os dados bancários e outra para consumir

**Mateus Alcova:** não, não,

**Vinicius Rodrigues:** hum Ah,

**Mateus Alcova:** Vini, assim,

**Vinicius Rodrigues:** não. Tá sim.

**Mateus Alcova:** ó.

**Vinicius Rodrigues:** É tudo tá tudo na lap, né?

**Gustavo Bertolino:** É isso.

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** Basicamente essas informações.

**Gustavo Bertolino:** Tá tudo na lapisição única,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Uhum. Não,

**Mateus Alcova:** é graças ao plataformer Graphicl que vai fazer várias requisições no final das contas,

**Vinicius Rodrigues:** não. Perfeito.

**Mateus Alcova:** tá,

**Gustavo Bertolino:** Ah.

**Mateus Alcova:** Vin?

**Vinicius Rodrigues:** Não, não.

**Mateus Alcova:** Vai vai bater em asset, eh, em débitos,

**Vinicius Rodrigues:** Perfeito.

**Mateus Alcova:** eh, na própria LAP, né, para requisitar. Mas aí é uma carry, entenda assim, ó, é uma carry específica pra tela,

**Gustavo Bertolino:** Угу.

  
  

### **00:34:31**

  

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** tá?

**Vinicius Rodrigues:** Não.

**Mateus Alcova:** E boa.

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** Ah, e aí o que é compartilhável no final das contas, tá? Só para entendimento, Gu, também é mais o share de pricing, tá? Da precificação e das plataformas. Eu tô tentando trazer tudo para shareord. Isso, o esquema, desculpa, o esquema eh, como funciona ali e tal.

**Gustavo Bertolino:** M.

**Mateus Alcova:** Eh, porque assim, a gente não bate direto em price, então não tem como reutilizar um ed point de price, sabe? A gente bate no plataforma grafical, então a gente cria, é ideal criar isso que pode entrar numa DR também, por isso que é importante a DR de novo, né? Eh, seria ideal você ter car específicas pro seu widgate, porque senão, se você começa a compartilhar eh quando quando eu crio uma carry no graphic, eu consigo criar uma função que abstrai uma carry já existente. É isso que eu tô fazendo. Eu tô criando funções para cada widgate, né? Cada widget tem suas funções ali que chama uma carry que é get low application. Ela é única lá no plataforma grafikel, né?

  
  

### **00:35:38**

  

**Mateus Alcova:** Eh, e aí seria bom tá especificando legal isso, né?

**Vinicius Rodrigues:** Ô, agora uma dúvida. Eh, ô, Már, vai, vai um pouquinho ali paraa direita para mim ver a tela de simulação.

**Mateus Alcova:** Uhum.

**Vinicius Rodrigues:** Eh, ah, boa. O valor mínimo hoje hoje. de como que a gente determina o valor mínimo? Já vem da já é uma informação gravada já na lap. O máximo eu sei que tem que a gente tem o o máximo que ele pode solicitar. O mínimo acho que a gente o mínimo acho que é o mínimo que a gente assumiu aqui, né? Que se eu não me engano é 5.000.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Eu não sei se

**Gustavo Bertolino:** o mínimo é 5.000, mas se eu colocar um valor menor pring já não vai estabelecer ali um uma trava

**Vinicius Rodrigues:** eh boa.

**Gustavo Bertolino:** também?

**Vinicius Rodrigues:** E aí eu aí eu levo outro questionamento. Eh, na tela inicial de oferta, eh eh pricing é a fonte de verdade para tanto para mim para máximo, né? Porque a gente não contempla débitos. Agora a gente contempla débitos. Tá na telinha ali mostra débitos a pagar.

  
  

### **00:36:41**

  

**Vinicius Rodrigues:** E se o cliente selecionar um valor menor do que a própria dívida que ele tem que quitar, o que que vai acontecer? Tá vendo ali, ó? Porque pode ficar negativo, né? Na hora que você fazer a subtração, ó.

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Eh, IQ é IQ é um grande ofensor aqui, tá? Às vezes, às vezes o IQ consome quase o valor total que o cliente vai eh líquido que o cliente tem acesso. Eu tô pensando, se ele selecionar um valor muito baixo, aí Pricing aprova, porque porque Price não olha para esses débitos. Eh, a política também vai aprovar, mas pro o cliente não vai receber, não vai ficar negativa a conta, né? Porque o débito é maior do que o valor solicitado.

**Gustavo Bertolino:** É porque essa iniciativa dos débitos entrou meio que junto com essa iniciativa do propós o review, né?

**Mateus Alcova:** Eh É exato.

**Gustavo Bertolino:** Eu não tava eu não tava contemplando essa questão do débito com esses corner

**Mateus Alcova:** V.

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** cases. Eu vou ter que eh é agora agora,

**Vinicius Rodrigues:** E já tá, é,

**Mateus Alcova:** Mas

**Vinicius Rodrigues:** tá rolando, né? Porque já, inclusive, já chegou até um débito ali.

  
  

### **00:37:35**

  

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** agora já entrou, já já subiu, né? Então tem que refazer a questão aqui desse dessa análise,

**Mateus Alcova:** é, e eu acho que depois dá uma olhadinha também no canal,

**Gustavo Bertolino:** sabe?

**Mateus Alcova:** vou mandar um link aqui da da conversa, mas lá no no temp lá do do Rollout nosso, né, que tem o o a Thís Matos. trouxe um negócio bem interessante que daí o o Eduardo Costa fez uma review absurda assim a fundo sobre os débitos e tal. Eu acho que tem umas alterações também nisso. Seria bom a gente pegar contexto, sabe? Vou mandar o link o link aqui. Eh, mas Vini, é por agora o editar tranquilo, né? Acho que vai vir nas próximas semanas, né? Aí acho que tem como a gente ficar ciente disso, né?

**Gustavo Bertolino:** Mas na própria revisão, que é sem alterar dados, pode vir um valor um valor de débito maior do que o que ele solicitou,

**Mateus Alcova:** Um débito, um débito maior, né? Faz sentido.

**Gustavo Bertolino:** né?

**Mateus Alcova:** Uhum. Imagina negativo,

  
  

### **00:38:33**

  

**Gustavo Bertolino:** Então a eu vou eh é que é que andou muito junto

**Mateus Alcova:** velho. Você dê menos 5.000.

**Gustavo Bertolino:** mesmo a questão do débitos e a questão aqui desse dessa iniciativa de propós review. E aí, a princípio, eu não sabia, não tinha essa essa clareza de que já ia entrar a questão do aqui

**Mateus Alcova:** Hum. Tá.

**Gustavo Bertolino:** para contemplar, tá? Nessa tela.

**Vinicius Rodrigues:** Hum. Ó,

**Mateus Alcova:** Beleza.

**Vinicius Rodrigues:** mas meu ponto, tá? Eu acho. que faltou regra em algum lugar na política de contrato, talvez, porque não deveria permitir chegar na revisão num cenário onde o valor é

**Gustavo Bertolino:** um valor maior,

**Vinicius Rodrigues:** negativo,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Faz sentido,

**Gustavo Bertolino:** Sim.

**Mateus Alcova:** V.

**Gustavo Bertolino:** Bom, eu vou levantar esse ponto ali com o Renan e com a Tati para ver como que a gente vai seguir, porque realmente agora os débitos já entraram. quando tinha feito o mapeamento ali, o Discovery ainda não tava eh a gente não tinha isso

**Mateus Alcova:** Угуm.

**Gustavo Bertolino:** eh ali já no ar, né? Então eu acabei não dando tanta eh não não não dediquei tanto tempo nessa parte aqui, porque eu imaginei que não entraria adeptos aqui por enquanto, por mais que estivesse aqui no no cardzinho aqui do Figma, tá?

**Mateus Alcova:** Вот. Acho que é isso então, né,

**Gustavo Bertolino:** Beleza,

**Mateus Alcova:** galera?

**Gustavo Bertolino:** fechou, pessoal. Bom trabalho,

**Mateus Alcova:** Valeu igualmente aí, pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** Valeu,

**Mateus Alcova:** Bom dia,

**Vinicius Rodrigues:** gente.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Vinicius Rodrigues:** M.

  
  

### **A transcrição foi encerrada após 00:40:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 nov. 30, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMzBUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?usp=drive_web&tab=t.llkju2ox9bcl) 

  
  

### **Resumo**

Reunião abordou fluxos de renda e ajustes arquiteturais via priorização de entregas técnicas.  
  
**Ajustes de Renda e Orquestração**  
Correção na renda herdada e testes na cadeia do orquestrador garantiram avanços nos fluxos. Decisão única focou na adoção de estrutura existente para evitar problemas arquiteturais.  
  
**Tratamento de Leads B2B**  
Investigação de leads B2B sem marcação de pré-elegibilidade revelou falhas na tabela de aquisição. Ajustes na pré-qualificação foram planejados para filtrar o tipo oferta.  
  
**Organização de Prazos**  
Foco direcionado à conclusão das tarefas de edição de dados e renda até quarta-feira. Refinamento de placa foi adiado para otimizar o cronograma.

  
  

### **Decisões**

## **Alinhada**

  - **Esconder botão TopAP na edição comercial** O botão para TopAP na edição de dados será escondido para comercial, evitando problemas com workflows diferentes do orquestrador.
  - **Referência de renda confirmada na LAP** A LAP passará a apontar para a renda informada e, nas atualizações da renda confirmada, apontará para a nova renda, com proposal e backoffice ajustados para consultar essa referência.
  - **Remoção temporária da validação de garantia** A validação de garantia será deixada para uma versão posterior sem validação inicial para evitar travas no fluxo.
  - **Uso de feature flag para edição** Será utilizada uma feature flag no código para ocultar na tela o bloco de edição, permitindo subir o PR sem bloquear o merge.
  - **Chave de idempotência no subrecurso de crédito** O subrecurso de crédito usará o ID de análise como chave de idempotência, reabrindo quando houver um ID diferente e retornando conflito caso seja o mesmo.
  - **Adiantamento do refinamento de placa** O refinamento da alteração de placa será adiado para focar nas entregas de renda.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Ocultar Botao: Esconder o componente de edicao quando o operation type for top.
  - \[Renan Santos\] Investigar PR: Analisar a causa do status de falha no GitHub para o Pull Request.
  - \[Vinicius Rodrigues\] Ajustar Sincronizacao Renda: Alterar o L application, proposal e backoffice para referenciar a renda confirmada.
  - \[Mariana Munari\] Criar Endpoint Garantia: Desenvolver o endpoint para troca de garantia no products.
  - \[Mariana Munari\] Alterar BFF: Modificar o backend para suportar a nova estrutura de troca de garantia.
  - \[Erika Miwa Takahama\] Concluir Mensagens: Finalizar a implementacao das mensagens e fechar o close ate amanha.
  - \[Gustavo Bertolino\] Implementar Feature Flag: Adicionar uma flag no codigo do backoffice para gerenciar a visibilidade da edicao de renda.
  - \[Gustavo Bertolino\] Testar Orquestrador: Validar a cadeia completa de orquestracao com novos sinais de renda e situacao profissional.
  - \[Marcelo Rodrigues (Marcelinho)\] Otimizar Reanalise: Desenvolver solucao para permitir a reanalise de credito.
  - \[Marcelo Rodrigues (Marcelinho)\] Tratar Idempotencia: Implementar tratamento para evitar duplicidade no subrecurso de limitadores.
  - \[Mateus Alcova\] Abrir PR Orchestrator: Submeter alteracao para que a politica de isencao retorne aprovado no orquestrador.
  - \[Mateus Alcova\] Atualizar LAP: Referenciar a versao da persona na analise da L application para o step de isencao de renda.
  - \[Ronaldo Dias\] Investigar Leads B2B: Analisar a falta de leads B2B na nova esteira e cruzar logs para identificar falhas.
  - \[Ronaldo Dias\] Tratar PQ: Solicitar ao Henrique que configure a PQ para que o tipo offer não participe do sorteio de 1 por cento.
  - \[Mateus Alcova\] Criar PR Redis: Criar um PR para ajustar a política de crédito no ambiente remoto do Redis.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar Imperson: Revisar e parametrizar a agenda do imperson para que o person seja aproveitado ao criar um novo lead.
  - \[The group\] Refinar Placa: Realizar o refinamento da tarefa de verificação de placa na quarta-feira.
  - \[Renan Santos\] Automatizar Alertas: Discutir com o time de Components formas de automatizar a organização dos alertas de erro no canal.
  - \[Renan Santos\] Monitorar Reestruturação: Adicionar o Vinicius Rodrigues ao canal de alertas para monitoramento da reestruturação.
  - \[The group\] Reagendar Reunião: Adiar a reunião geral agendada para o final de semana ou para a próxima semana.
  - \[Renan Santos, Marcelo Rodrigues (Marcelinho)\] Conversar sobre impressora: Discutir detalhes sobre a nova impressora adquirida.
  - \[Renan Santos\] Criar bonecos 3D: Desenvolver modelos 3D dos integrantes baseados nas fotos de perfil atuais.
  - \[Vinicius Rodrigues\] Atualizar foto perfil: Alterar foto de perfil para possibilitar a criação do boneco 3D.

  
  

### **Detalhes**

**Tarefas Pontuais, Regras de Ocultação de Botões e Revisão de Código**: Renan Santos comentou sobre a execução de tarefas pontuais para automação e ajustes, destacando a necessidade de ocultar o botão de TOP quando o tipo de operação for TOP, pois o orquestrador atual ainda não suporta esse fluxo ([00:01:30](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.2o887or5stb7)). Houve uma discussão sobre falhas em verificações do GitHub e Keybot, com Gustavo Bertolino sugerindo que solicitações de pull extensas podem estourar o orçamento de revisão de código, embora Renan Santos tenha apontado que a alteração em questão é pequena ([00:05:16](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.rujmhwxmc7mc)).

-----

**Correção da Renda Confirmada Herdada e Ponteiros na Entidade de Aplicação**: Vinicius Rodrigues explicou que o sistema estava herdando incorretamente a renda confirmada de operações anteriores da pessoa, sendo necessário alterar para que a entidade de aplicação aponte para a renda correta associada ao objeto de resultado de análise ([00:05:58](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.5jdv76ukd3ef)). Marcelo Rodrigues (Marcelinho) levantou preocupações arquiteturais de que o uso excessivo de ponteiros na entidade de aplicação pode torná-la uma estrutura genérica de referências, mas o grupo concordou que, como a alteração utiliza uma estrutura existente, ela se mostrou mais viável ([00:07:17](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.oac8k37wyz48)).

-----

**Desenvolvimento do Endpoint e BFF para Troca de Garantia e Placa**: Mariana Munari informou que abriu uma solicitação de pull em rascunho para criar o endpoint de troca de garantia e placa no microsserviço de produtos, além de atualizar o BFF e realizar ajustes no frontend ([00:08:13](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.2qaq6p51ek47)). Marcelo Rodrigues (Marcelinho) orientou Mariana Munari a enviar a solicitação de pull para validação da equipe sem a necessidade de esperar aprovação prévia para evitar travamentos operacionais ([00:09:04](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.ulrh7uypcuoj)).

-----

**Testes em Estágio da Cadeia de Orquestração para Alteração de Renda**: Gustavo Bertolino relatou que implementou os novos passos para alteração de renda e situação profissional, estando atualmente testando a cadeia do orquestrador em ambiente de estágio com foco no refluxo ([00:10:54](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.imcq8nt5e7v)). Vinicius Rodrigues mencionou que a tela de crédito de refluxo exibe ícones visuais associados a erros e que um cartão específico será criado para tratar esses ajustes de layout posteriormente ([00:12:13](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.a4k2bh3bjgxq)).

-----

**Limitações da Reanálise de Crédito e Validação de Isenção de Renda**: Marcelo Rodrigues (Marcelinho) apontou que a entidade de crédito atual não permite reanálises automáticas ou manuais após uma aprovação registrada, exigindo uma solução arquitetural para contornar esse bloqueio ([00:13:13](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.kgygy4dkm21d)). Mateus Alcova explicou a implementação da isenção de renda com o preenchimento da renda informada na pessoa e atualização do resultado de análise, enquanto Vinicius Rodrigues sugeriu o uso do recurso de simulação em Redis criado por Marcelo Rodrigues (Marcelinho) para definir saídas de políticas ([00:14:15](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.70aaaebjv0fp)).

-----

**Acompanhamento de Tarefas e Organização de Entregas na Planilha**: Renan Santos apresentou o painel de controle e a planilha de acompanhamento, revisando o andamento das tarefas de renda, garantia e edição de dados. Gustavo Bertolino esclareceu que as solicitações de pull de aplicação longa estão implementadas e que usará uma flag de recurso no código para evitar reter entregas caso o orquestrador não esteja finalizado ([00:17:36](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.ek6k5rqogx1f)) ([00:19:23](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.oxdagwgz4g8p)).

-----

**Sincronização de Fluxos de Renda e Tratamento de Idempotência**: Gustavo Bertolino e Mateus Alcova alinharam os fluxos de validação de renda informada e situação profissional para garantir que o processo de isenção acione corretamente a validação sem duplicar esforços ([00:21:53](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.6v0cqn65scac)). Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues debateram o uso de chaves de idempotência baseadas no identificador de análise para reabrir subrecursos de análise de crédito em reexecuções ([00:23:44](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.tumtvf57xakl)).

-----

**Centralização de Tarefas no Jira e Prazos para Edição de Dados**: Renan Santos e Marcelo Rodrigues (Marcelinho) discutiram o uso de automações com habilidades do Harness para criar tickets no Jira ([00:25:25](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.3wjvr86zfn3q)). Renan Santos detalhou a meta de entrega para a edição de dados pelo comercial até quarta-feira desta semana, englobando endereço, telefone, nome e os novos fluxos de renda ([00:27:04](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.knuxl5bappd4)).

-----

**Investigação de Leads B2B sem Marcação de Pré-Elegibilidade**: Ronaldo Dias relatou que nenhum lead B2B (excluindo Serasa e PicPay) entrou com a marcação de pré-elegibilidade de 1% nos últimos sete dias, investigando possíveis falhas na tabela de aquisição e nos metadados de entrada ([00:27:54](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.np1wtkbwgyk6)). Renan Santos e Marcelo Rodrigues (Marcelinho) levantaram a hipótese de que as chamadas possam estar vindo do tipo oferta em vez de aquisição, fazendo com que o orquestrador legado ignore o redirecionamento para a nova esteira ([00:32:46](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.x61u0340oyze)).

-----

**Ajustes na Pré-Qualificação para Filtrar Leads de Oferta**: Ronaldo Dias planejou solicitar a Henrique que ajuste a pré-qualificação para excluir o tipo oferta do sorteio de 1%, evitando marcações incorretas em simulações ([00:34:46](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.53h8unhpff13)). Renan Santos e Gustavo Bertolino lembraram que a tabela de leads possui o campo de fluxo do orquestrador para rastrear tráfego para a nova arquitetura ([00:35:36](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.kc523up7ugdm)).

-----

**Chaves de Idempotência e Gravação de Entidades de Crédito**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram o tratamento de chaves de identificação para reabrir o subrecurso de análise de crédito em aprovações manuais e automáticas ([00:36:24](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.kpohpbsu2n4k)). Vinicius Rodrigues confirmou que a gravação da entidade de aprovação de crédito deve ocorrer exclusivamente por meio de propostas longas, mantendo solicitações de pull abertas para essa finalidade ([00:38:57](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.nccnlbxyrzie)).

-----

**Padronização de Nomes e Uso de Mocks no Redis para Políticas**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino debateram a adoção de nomenclaturas padronizadas versus nomes genéricos para identificadores em subrecursos ([00:40:38](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.y0zh8kuyxe7t)). Marcelo Rodrigues (Marcelinho) explicou o funcionamento do sistema de simulação em Redis para políticas de crédito, detalhando como parametrizar saídas e reutilizar dados de pessoas ([00:42:06](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.3tm968o2ass4)).

-----

**Adiamento do Refinamento de Placa e Foco nas Tarefas Atuais**: Renan Santos propôs pular a sessão de refinamento agendada para focar no desenvolvimento das edições de renda e dados, transferindo a discussão sobre troca de placa para quarta-feira ([00:49:09](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.4emtox35dyn9)). Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino concordaram que a alteração de placa exige a reexecução de etapas como análise de crédito e cálculo de limite de financiamento ([00:50:03](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.7gwpz2nj8guv)).

-----

**Retomada de Temas e Cronograma de Entrega**: Renan Santos reafirmou o foco na conclusão das tarefas de edição de dados até quarta-feira e a retomada posterior de temas como garantidores e tags de repetição ([00:52:45](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.xtxr8j9y7wao)).

-----

**Automação de Alertas na Fila de Mensagens Mortas**: Renan Santos agendou uma reunião com a equipe de componentes para discutir a automação do processamento de alertas na fila de mensagens mortas e a organização de canais de notificação ([00:53:40](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.1ise3twraqqs)). Mateus Alcova e Gustavo Bertolino destacaram a importância de incluir alertas de reestruturação nessa organização e relataram o uso de rotinas para segmentar os avisos ([00:55:25](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.tghvuhmxqkqa)).

-----

**Delimitação de Responsabilidades entre Equipes e Impactos de Reestruturação**: Vinicius Rodrigues, Renan Santos e Gustavo Bertolino discutiram a divisão de responsabilidades entre o time de produtos de empréstimo e a equipe de reestruturação no tratamento de erros ([00:57:03](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.f36yefcnecws)). Gustavo Bertolino explicou que dados desatualizados de pessoas em processos de reestruturação gerados no passado acabam impactando o fluxo da nova esteira ([00:58:25](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.a6ds2zrabioi)).

-----

**Reagendamento de Pauta e Foco em Renda**: Marcelo Rodrigues (Marcelinho) sugeriu transferir a discussão de um ponto da pauta para quinta ou sexta-feira. Em seguida, Mateus Alcova e Vinicius Rodrigues concordaram que a prioridade do dia deveria ser concentrada na frente de renda, com o objetivo de concluir essa etapa e realizar testes rigorosos ([00:59:17](https://docs.google.com/document/d/1PewYA2bVsQgvXyoImaYbTeJ2leJIpyyPjRCBCg7xdvo/edit?ouid=108913238464406425154#heading=h.r0y6e8rbnhv2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=4OJi70BhG5REc2_HppjcDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 30, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:01:30**

  

**Renato Filippelli:** Ho.

**Marcelo Rodrigues (Marcelinho):** passar. M.

**Vinicius Rodrigues:** Bom dia, Vinicius.

**Marcelo Rodrigues (Marcelinho):** Então, Vinicius, a reabertura lá, ela impacta,

**Tatiana Nogueira:** Bom dia,

**Marcelo Rodrigues (Marcelinho):** bom dia. Ela impacta a aprovação manual também, né? Vem.

**Vinicius Rodrigues:** principalmente, né? Porque a gente precisa voltar paraa Grayzone, né? Se precisa ter o Ray Zone paraa mesa poder assumir e alterar os

**Renato Filippelli:** M.

**Vinicius Rodrigues:** limitadores.

**Gustavo Bertolino:** Bom dia, pessoal.

**Marcelo Rodrigues (Marcelinho):** Obrigado.

**Renan Santos:** Ah.

**Ronaldo Dias:** Bom dia, galera.

**Gustavo Bertolino:** Bom dia, Marcelo.

**Renan Santos:** Bom dia,

**Marcelo Rodrigues (Marcelinho):** Bom dia,

**Vinicius Rodrigues:** Acho que falta apenas o Mateus, né? Mas tá para começar. Ah, entrou.

**Mateus Alcova:** Bom dia.

**Marcelo Rodrigues (Marcelinho):** Já.

**Gustavo Bertolino:** Bom dia,

**Ronaldo Dias:** Bom dia,

**Vinicius Rodrigues:** Boa. Beleza. Vamos dar início. Então, que técn quer falar alguma coisa?

**Renan Santos:** Eh, sim, eu tô pegando essas tesquezinhas mais pontual, galera, para não tirar muito o foco de vocês ali. Eh, despretenciosamente, tá? Eu tô jogando lá naquela eazinha que eu comentei que eu ia automatizar umas coisas e eu tô mais tentando fazer ela resolver de forma automática espontual do que necessariamente correndo para resolver, tá?

  
  

### **00:04:19**

  

**Renan Santos:** Esse aqui é aquela é uma complemento da edição que a gente liberou para comercial, ainda tava disponível, ainda está, na verdade, como choli, né? tá disponível para TopAP também, mas a gente conversou lá, a Mariana me explicou que TopAP ainda não funciona na edição porque eles precisam alterar o orquestrador primeiro, né? Então eles poderiam já a parte de backofice é a mesma coisa, eles já poderiam editar lá, só que não surtiria efeito porque o registrador não vai tomar as decisões que precisa tomar, são workflows diferentes. Então para evitar eh problemas ali, a gente vai deixar escondido o botão quando for operation type for top, tá? É uma bem simples, imagino ali para fazer essa essa regra, tá? Eh, eu eu vou olhar o código agora que eu não tinha visto no que ela fez. O Edu já provou, mas eu até falei com algumas pessoas, eu tô usando o layout novo do GitHub, tô me batendo um pouco ali, tá com vermelhinho e eu não faço ideia que que vermelhinho. Aí esses dias o Kauan me mostrou lá um esquema para para ver do lado ali o status.

  
  

### **00:05:16**

  

**Renan Santos:** Eu vou só dar uma olhada depois, mas tá estranho. Eu não sei o que que é esse check faltante, tá? Não consegui descobrir, mas aí eu vou tentar ver lá o que que é. Eu acho que não é falta de approve. já tá com approve e ele não tá pedindo mais approves, ele tá vermelhinho no cheque. Então acho que é só daqui a pouco eu vou subir a min descobrir o que que é.

**Gustavo Bertolino:** É, eu tomei um vermelhinho do Keybot quanto ao budget de review dele, tá? Então tem que ver umas tem que ver essas coisas que não necessariamente é do código, sabe?

**Renan Santos:** Pois é, mas não tá nos comentários. Ele fala aqui, ó,

**Gustavo Bertolino:** É,

**Renan Santos:** três cancelados. Eu não só o botão tá merge when ready.

**Gustavo Bertolino:** é, pode ser isso.

**Renan Santos:** Tipo, ele não tá bloqueado para fazer o merge,

**Gustavo Bertolino:** É,

**Renan Santos:** mas eu não sei o que que falta para ficar red. Então, essa aqui é a dificuldade. Mas enfim,

  
  

### **00:05:58**

  

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** talvez se seja o que O que o Renato falou mesmo, tipo, às vezes o PR é muito grande, ele estoura o budget de de code review ali e marca esse vermelho aí, sabe?

**Renan Santos:** Boa. Não, não, não é para ser o caso aqui. Depois eu descubro ali se, se for algo recorrente, eu aviso vocês aí seção.

**Gustavo Bertolino:** Ah, que seu PR é pequeno, né?

**Renan Santos:** É, tem três operação,

**Gustavo Bertolino:** É, é.

**Renan Santos:** enfim, não é realidade, tá? Então, por isso que eu tô puxando para tirar do do caminho.

**Vinicius Rodrigues:** Bora, B. Beleza. Eh, pô, eu eu tô puxando ali as alterações paraa gente dando um passo atraso, né? Na sexta-feira a gente discutiu para ver aquele lance de eh a gente saber eh pra gente não usar a renda confirmada que vem que vem da Personal, né? essa essa renda confirmada herdada de outras operações. É, então, inicialmente a gente planejava em remover essa formação, mas remover é hoje não é permitido, não tem essa opção, a gente teria que alterar o L application, mas a gente encontrou um meio termo que é hoje a LAP, ela já tem dentro do objeto análisis result um um objeto income, onde você consegue referenciar a LAP referencia uma determinada passion comedy.

  
  

### **00:07:17**

  

**Vinicius Rodrigues:** Então ele aponta exatamente pra pessoa e pra renda. Então, qual que que a gente eh decidiu? Eh, inicialmente a LAP ela vai apontar pra renda informada. Depois, então, toda vez que a gente altera, toda vez que tiver um update na renda confirmada, a LAP aponta para essa nova renda. Então, lá em proposal, o que a gente tem que fazer é simplesmente olhar pra pra renda que a LAP conhece, que a LAP referencia. Então, foi uma boa solução aí que a gente encontrou, que vai resolver bem aqui o nosso problema, tá?

**Marcelo Rodrigues (Marcelinho):** Eu

**Vinicius Rodrigues:** Então, já tô alterando a L application, já tô alterando proposal, tô alterando também um backoffice para poder fazer esse esse sync.

**Marcelo Rodrigues (Marcelinho):** acho que atende,

**Vinicius Rodrigues:** Belê?

**Marcelo Rodrigues (Marcelinho):** mas a gente ainda tem um problema que a gente precisa discutir, tá? A nível de arquitetura. Eu acho que não escala muito bem isso aí porque perde concisão, tá? Mas eh depois a gente pode falar disso. Eh, basicamente a gente vai ter que criar ponteiro para tudo na person, por exemplo, a gente não vai poder gravar nem nome, nem outros dados, sabe?

  
  

### **00:08:13**

  

**Marcelo Rodrigues (Marcelinho):** Acho que não é uma solução tão boa assim precisar entender,

**Vinicius Rodrigues:** Ah, ah, boa. Sim. Uhum.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Ah, não. Sim.

**Marcelo Rodrigues (Marcelinho):** Mas é detalhe.

**Vinicius Rodrigues:** Acho que é de fato o padrão não é sair fazendo referências para pressam, porque senão a lap vai virar um um um ponto um uma entidade de

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** uma entidade de ponteiros.

**Vinicius Rodrigues:** ponteiras.

**Marcelo Rodrigues (Marcelinho):** exato.

**Vinicius Rodrigues:** Mas como a estrutura já existia na Lap, é, ficou mais barato fazer isso,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** né? A gente já tem tudo pronto, é só é só fazer a parte da escrita.

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**Vinicius Rodrigues:** Boa,

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** fechou. Passar pra Mariana agora.

**Mariana Munari:** Bom dia. Na sexta, como a gente conversou que precisaria criar um point, né, para troca da garantia, para troca da placa, acabei puxando essa parte de para criar esse point no products. E aí, Marcelinho? Eu te mandei o PR. em draft, em draft, só para você validar se tá no caminho certo ou não.

  
  

### **00:09:04**

  

**Mariana Munari:** E aí, enquanto isso, eu tô fazendo a alteração no BFF, como a gente tinha conversado, que mudaria a forma que estava sendo feito.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mariana Munari:** E aí,

**Marcelo Rodrigues (Marcelinho):** boa. É, não precisa me esperar também, né, que foi travando coisa.

**Mariana Munari:** eh,

**Marcelo Rodrigues (Marcelinho):** Qualquer coisa pode mandar e pedindo ajuda pro time.

**Mariana Munari:** tá beleza. Aí, eh, não sei se alguém puder, eu eu não sei se eu aindo que eu não sei se tá no caminho certo.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Mariana Munari:** Pô, eu queria saber se realmente é da forma que eles estão fazendo.

**Vinicius Rodrigues:** Bom.

**Mariana Munari:** Por isso que eu não queria mandar para review nenhum.

**Vinicius Rodrigues:** Ah, não, mas tranquilo. É lá, é lá que a gente olha e fala se tem um caminho melhor. Tá tranquilo.

**Mariana Munari:** Beleza. E aí eu tô aditando essa df e aí eu vou alterar alguma coisa, algumas coisinhas no fronte também por conta dessas alterações. E é isto.

**Renan Santos:** Eh, já tem layout lá,

**Vinicius Rodrigues:** p\*\*\*\*.

  
  

### **00:09:55**

  

**Renan Santos:** Mariana que aquele aquela marcação para ver se já tem uma ideia do que vai ser feito ali,

**Mariana Munari:** Não, essa parte vai ficar para depois, né?

**Renan Santos:** tá? Ah, a gente não puxou isso aí, tá? Fechou. Então aqui a gente tá fazendo, fechando a parte do fronte da troca de garantia, o back end ali também já para fazer o o que precisa fazer no orquestrador e na sequência.

**Mariana Munari:** Não,

**Renan Santos:** Ah,

**Mariana Munari:** não. É a parte do só do end point mesmo. orquestrador. Ainda não puxei.

**Renan Santos:** tá. Táí. Tem mais uma orquestrador. Fechou.

**Erika Miwa Takahama:** Mas as mensagens eu tô puxando, tá? Eh, tô rodando aqui o close também para me ajudar. E aí acho que até amanhã hoje. Amanhã já já fechamos isso.

**Renan Santos:** Beleza.

**Vinicius Rodrigues:** Boa. Bele, passando para Gustavo.

**Gustavo Bertolino:** Boa. Eh, tem o PR lá de de steps novos de sinal para alteração de renda e situação profissional.

  
  

### **00:10:54**

  

**Gustavo Bertolino:** Eu voltei eles para ahã para ficar pro per ficar ativo e do back o do backoffice também. Eu tô validando esses perrs porque já tenho a cadeia do orquestrador ali pronta, tá? Então tô testando agora em stage essa cadeia. E aí de primeiro testando só a cadeia ali, forçando o os steps para ver como ele se como essa cadeia se comporta de refluxo, né, a partir da dos sinais ali. E aí logo em seguida eu vou testar já partindo do backoffice, fazendo as alterações de renda e situação ali para para que então eu tenha o cenário point completo ali. E aí o próximo passo seria pegar o PR do Marcelinho ali referente àquela mudança de limitadores para juntar essa parte também validar e aí a gente já teria, acredito eu, todos os insumos ali para para essa cadeia nova de renda e paraa pród. Então aí a gente pode até trocar ideia, Marcelinho, se você quiser, pra gente validar cenários ali e tudo mais, tá? M.

**Marcelo Rodrigues (Marcelinho):** Ah, beleza.

**Vinicius Rodrigues:** p\*\*\*\*, boa. Tem com Renan tem esse.

  
  

### **00:12:13**

  

**Vinicius Rodrigues:** Acho que essa aqui ainda envolve a que esse aqui é referente à tela de crédito de refluxo, né? Não tenho certeza, mas eu acho que eu tô seguindo o padrão ali do da tela de oferta, né, para refluxo. Então ainda mostra aquele aqueles íconezinho vermelho que remetem mais a erro, mas o Renan deixou como mais um um mais em alerta ali, então um sinal em laranja e tudo mais. Eh, vou fazer essa alteração depois que a gente, como não é prioridade, eu vou deixar vou vou criar um card ali para deixar isso para depois, tá? Eh, como envolve só layout, mas a tela de refluxo, de crédito, toda a orquestração tá pronta. O que a gente, o que impede de subir é só esses pontos aqui de renda confirmado

**Renan Santos:** O que o que que é essa história dele ali? Desculpa, se puder clicar só para ela, é o que você explicou agora ou é aquela a gente falou de já fazer no design novo,

**Vinicius Rodrigues:** dentro da descrição. Então, eu chutei que é isso, né? Mas pode ser a evolução também que ele já havia falado.

  
  

### **00:13:13**

  

**Renan Santos:** tá? Beleza. É,

**Vinicius Rodrigues:** Mas beleza.

**Renan Santos:** é que ele criou como história para tipo desenvolvimento já, né, no se fosse de design até faria sentido.

**Vinicius Rodrigues:** Ah, boa. Ah,

**Renan Santos:** Vou ver com ele depois.

**Vinicius Rodrigues:** boa. Faz sentido. Não. Леза.

**Renan Santos:** Hai.

**Marcelo Rodrigues (Marcelinho):** Bom, eu tô trabalhando essa parte ali do desse levantamento para já a gente já otimizar aí essas essas coisas de do da reanálise, né? Porque hoje a antidade de crédito não permite a reanálise. Se aprova uma vez já fica registrada e você não consegue aprovar a segunda. Isso vai impactar o tanto manual quanto automático, né? Eh, enfim. Aí eu tô analisando essa solução. Eu coloquei a outra para holding porque ela não é prioridade agora, né? Então, eh, que é justamente aquela parte do conflito da placa, né? A nossa ideia é, se tiver alguma coisa para cair, aquela análise de conflito lá com toda reconhecimento do PAUP e, enfim, lá e dá pra gente segurar na operação por por uns dias aí.

  
  

### **00:14:15**

  

**Marcelo Rodrigues (Marcelinho):** E é isso. Isso.

**Vinicius Rodrigues:** Beleza.

**Mateus Alcova:** Bom, pessoal, aqui do meu lado, conforme o Vinicius falou, né, a gente eh conversou na sexta sobre a renda e aí de alteração aqui pro meu lado, pessoal,

**Vinicius Rodrigues:** Le

**Mateus Alcova:** eh então quando as políticas eh elas retornam a a prided ali, né, eh a ideia de eu pegar a renda informada e colocar na persa como confirmada, a além disso, né, a ideia também é criar essa cadastrar na LAP, né, no análise. esse result dela e apontar pra versão da persona, né? Então, eu já fiz isso na parte de do step de incoming skip validation, tá? E aí eu só vou precisar abrir uma PR no Orchestrator pra política retornar approved, eh, essa política em si desse step. E aí eu já tô testando aqui os cenários, tá? Eh, e já mando para review também. Assim que a gente fizer o merge aí, eh, a outra tarefa que tá em dev ali basicamente é a renda confirmada ali por parte do comprovante, né, de renda eh no backoffice lá.

  
  

### **00:15:34**

  

**Mateus Alcova:** Então, quando ela ela retornar aprovada também, a ideia é a gente fazer a mesma coisa. Então, já tem boa parte feita, só falta essa questão de atualizar a LAP. Então, eu vou puxar de quando mergar. Ah, do step de income skip validation. Pode falar, Vinicius.

**Vinicius Rodrigues:** Boa. Sobre o warm, Mateus, você se refere à política de de isenção,

**Mateus Alcova:** de isso.

**Vinicius Rodrigues:** de de renda. Eu acho que como essa política não recebe parâmetro, você não vai conseguir parametrizar, você não vai conseguir definir definir dado um input,

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** retorne uma saída. Por isso que hoje o padrão é sempre retornar rejected, né?

**Mateus Alcova:** entendi.

**Vinicius Rodrigues:** Mas a outra alternativa é você usar o recurso que o Marcelinho criou, onde via West você já você já define o output para uma determinada person. Então, se você já tiver uma person, uma person previamente criada, você consegue definir qual que vai ser o output de qualquer política.

**Mateus Alcova:** Hum,

**Vinicius Rodrigues:** E aí tem toda lá,

**Mateus Alcova:** legal.

**Vinicius Rodrigues:** tá toda a documentação.

  
  

### **00:16:37**

  

**Vinicius Rodrigues:** Se você pedir para ir, ele ele te explica como faz,

**Mateus Alcova:** Nossa,

**Vinicius Rodrigues:** tá?

**Mateus Alcova:** perfeito. Vou então não precisaria deixar algo cravado lá, né? Só usar um aqui.

**Vinicius Rodrigues:** É isso.

**Mateus Alcova:** Tá bom,

**Vinicius Rodrigues:** É porque hoje a gente a gente só tem um resultado,

**Mateus Alcova:** vou fazer isso.

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Aham,

**Vinicius Rodrigues:** Então ficou ficou reject pro defult pra gente poder testar o fluxo todo.

**Mateus Alcova:** entendi. Vou dar uma analisada aqui, então. Valeu,

**Vinicius Rodrigues:** Boa. Fechou. E isso tem uma do Renato aqui. Não sei se ele quer falar.

**Renato Filippelli:** Não.

**Vinicius Rodrigues:** Não. Boa. Então é isso, pessoal.

**Renan Santos:** Eh, vamos dar uma risada no planilhão lá que a gente tem, surgiram umas coisas novas ali só pra gente se encar com que a gente já tem envolvimento e para eu poder levar pro giro que falta. Tô compartilhar aqui. Eita. Bom, o endereço a gente tinha concluído semana passada. Dá para enxergar aí.

  
  

### **00:17:36**

  

**Ronaldo Dias:** Aqui sim,

**Renan Santos:** Deixa eu pegar 120 segundos.

**Ronaldo Dias:** mas agora agora ficou melhor.

**Mateus Alcova:** Boa agora. Bu

**Renan Santos:** Dava para enxergar, mas melhorou aqui. Nem eu tava, eu olhei na telinha que vocês estão vendo aqui, ela fica parece menorzinho, mas acho que é o tamanho. O de renda. Esse aqui ainda não tá finalizado, né? A gente tá fechando esses pontos que você comentou ali, né? É tudo sobre essa tarefa de renda ainda,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** né?

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** M.

**Vinicius Rodrigues:** A a o que tinha planejado tá feito. É só falta questão da renda confirmada, da renda, perdão, da desse c da renda confirmada, né? Porque a gente descobriu que ele tá herdando da peça antiga.

**Renan Santos:** que é esse itinho de baixo aqui, né?

**Vinicius Rodrigues:** Isso. Exato.

**Renan Santos:** Beleza,

**Vinicius Rodrigues:** Vin mate do de baixo.

**Renan Santos:** beleza? Então, tá quase fechando garantia. A gente tá ainda em desenvolvimento aqui com a parte do pront.

  
  

### **00:18:32**

  

**Renan Santos:** Como é que a gente tinha separado isso aqui?

**Ronaldo Dias:** Acho que

**Gustavo Bertolino:** É o o item quatro é garantia.

**Renan Santos:** A

**Gustavo Bertolino:** É o que tá com a Mari, né?

**Renan Santos:** gente tinha mudado o negócio aqui para para separar o que era papo.

**Ronaldo Dias:** a gente tinha criado um específico para isso que acho que tava como Marcelinho.

**Renan Santos:** Tava com Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Opa,

**Renan Santos:** Será que perdeu no histórico aqui?

**Vinicius Rodrigues:** É porque ali,

**Marcelo Rodrigues (Marcelinho):** pi. Ah,

**Vinicius Rodrigues:** ó,

**Marcelo Rodrigues (Marcelinho):** não,

**Vinicius Rodrigues:** deixou validação para V2, né?

**Marcelo Rodrigues (Marcelinho):** isso. Eu joguei ela para baixo.

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** Lembra que a gente falou que se uma coisa tem que cair,

**Ronaldo Dias:** então boa.

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** é melhor cair esse.

**Renan Santos:** Tá. Ah, entendi que você tinha perguntado se dava para retorizar ali.

**Marcelo Rodrigues (Marcelinho):** A gente vai sem validação primeiro e faz na nova, porque tem muita coisa,

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** tinha um monte de coisa que não tinha me ligado também que tem trava só tudo isso.

  
  

### **00:19:23**

  

**Renan Santos:** Esse aqui eu vou deixar a V Mari. Se a Mari finalizar antes aqui, ela já pode puxar. que é o que é uma parte das dúvidas que ela tá ali. Aí a gente tem a questão do edição de dados de renda pelo comercial. Essa parte inicial aqui a gente já fechou, né, pessoal?

**Gustavo Bertolino:** Ah,

**Renan Santos:** Que é do fronte.

**Gustavo Bertolino:** sim, já tem implementado os PRs ali, tá? A questão agora é testar junto com o a cadeia nova aqui do orquestrador,

**Renan Santos:** Ah,

**Gustavo Bertolino:** que é o que é que é basicamente o item dois ali.

**Renan Santos:** tá. Mas já você falou que tem os perross, mas eles estão verjados. Que dúvida tá aberto aí.

**Gustavo Bertolino:** Não estão abertos.

**Renan Santos:** Ah, então tá doido.

**Gustavo Bertolino:** Eu,

**Renan Santos:** Beleza.

**Ronaldo Dias:** É code reviv

**Gustavo Bertolino:** o do Long Application eu posso merergear, mas o do backups eu tenho que esperar o o a o os testes ali do orquestrador, tá? Eu posso colocar uma uma feiture flag para já adiantar esse esse PR também,

  
  

### **00:20:16**

  

**Renan Santos:** Acho, acho melhor,

**Gustavo Bertolino:** tá?

**Renan Santos:** né, do que você ficar segurando BR. Pode ser defag ali no código mesmo,

**Gustavo Bertolino:** Tá beleza.

**Renan Santos:** nada muito rebuscado. Eh, porque aqui o importante assim, se não tiver funcionando o orquestrador, não tem problema, desde que ninguém edite. Então, é só não mostrar na tela ainda. Deixa o código pronto,

**Gustavo Bertolino:** Sim.

**Renan Santos:** deixa uma flag para não mostrar na tela esse bloco de edição. Aí acho que já resolve. Aí não precisa ficar segurando.

**Gustavo Bertolino:** Bom,

**Renan Santos:** Então,

**Gustavo Bertolino:** vou fazer isso.

**Renan Santos:** fechou. E aí você tava com a spike lá do que que se fechou, né?

**Gustavo Bertolino:** Isso.

**Renan Santos:** Qu aí do

**Gustavo Bertolino:** A Spike, sim, já tô implementando a cadeia já para ter a a os os o refluxo ali, tanto de de validação de isenção de renda como a reanálise de crédito. Yeah. alteração que for de situação profissional.

**Renan Santos:** Boa. Fechou o escopo lá. Você tava com umas dúvidas da sexta ainda, né?

  
  

### **00:21:04**

  

**Gustavo Bertolino:** É, aí a gente definiu já um um caminho, tá?

**Renan Santos:** Boa.

**Gustavo Bertolino:** Tá,

**Renan Santos:** Perfeito.

**Gustavo Bertolino:** tá fechado isso.

**Renan Santos:** Aí só passar rápido aqui por essas para eu ver aqui. Trefa de renda. Secar renda confirmada, aquela que a gente tinha começado, né?

**Mateus Alcova:** Isso aí ela teve uma adição, né, que agora é também a colocar o análisis.comincomalap. Isso já tá tá em review.

**Renan Santos:** Beleza.

**Mateus Alcova:** Tô testando aí.

**Renan Santos:** Isso.

**Mateus Alcova:** Eu dei mais duas aí.

**Renan Santos:** Tô no mesmo pacote aqui.

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Mas ali,

**Renan Santos:** Fechou.

**Vinicius Rodrigues:** Mateus, eh, pera, vai, volta lá embaixo,

**Mateus Alcova:** é,

**Vinicius Rodrigues:** por favor. Essas de mudar proposal e essas últimas duas eu já puxei também, tá?

**Mateus Alcova:** é, pode. É verdade. A gente troca pro Vin ali, Renan, por favor. Acho que é as duas últimas, né?

**Renan Santos:** อ

**Vinicius Rodrigues:** Bom,

**Mateus Alcova:** Não.

**Vinicius Rodrigues:** aí fechou.

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** boa.

**Vinicius Rodrigues:** essas também já tá já tão, já tô para abrir o PR aqui.

  
  

### **00:21:53**

  

**Vinicius Rodrigues:** Acho que hoje pela manhã a gente ainda já consegue entregar tudo.

**Gustavo Bertolino:** Eh,

**Mateus Alcova:** Bo.

**Gustavo Bertolino:** é uma dúvida. Quando eu lá na minha tarefa de backs, quando o comercial for alterar a rinformada, ele vai se aproveitar desse s aí que vocês estão implementando.

**Mateus Alcova:** Pai. Pai. Se porque você vai, eu lembro de dos refinamentos, você vai alterar desde a cadeia do income skip validation pro proposal plan,

**Gustavo Bertolino:** Posso?

**Mateus Alcova:** não é?

**Gustavo Bertolino:** É, pode acontecer de eh disparar, vai disparar a validação de renda em qualquer uma das duas alterações,

**Renan Santos:** Так.

**Gustavo Bertolino:** ou renda informada ou situação profissional. E aí,

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** nesse caso, disparando a o fluxo de isenção de renda, ele vai eh ele vai fazer a validação dessa desse

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** skip. Se não tiver aprovado, se não for aprovado, ele vai entrar naquele bloco de validação automática e validação manual.

**Mateus Alcova:** Isso aí na manual.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Mas então aí nesse aí quando abrir esse step de skip validation,

**Marcelo Rodrigues (Marcelinho):** A regra tá ali dentro do provid

  
  

### **00:23:00**

  

**Gustavo Bertolino:** vai ter algum tipo de de sobrescrita do do reino informada?

**Marcelo Rodrigues (Marcelinho):** aprovados.

**Vinicius Rodrigues:** Isto.

**Mateus Alcova:** Se for aprovado.

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** Sim.

**Gustavo Bertolino:** Tá.

**Marcelo Rodrigues (Marcelinho):** Porque a ideia do skip é você foi aprovado, então.

**Gustavo Bertolino:** Isso,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** exato.

**Marcelo Rodrigues (Marcelinho):** então aqui confirmada.

**Gustavo Bertolino:** Não é só para saber se na minha,

**Marcelo Rodrigues (Marcelinho):** Vai só

**Gustavo Bertolino:** no meu escopo aqui, eu preciso adicionar alguma coisa, mas pelo que eu tô entendendo, vocês já estão atuando nessa parte, então não precisaria fazer mais nada no do lado ali de LAN Products,

**Mateus Alcova:** Exato. Não, não, não precisaria. A ideia é não precisar mesmo.

**Gustavo Bertolino:** tá bom?

**Marcelo Rodrigues (Marcelinho):** Vamos combinar essas fronteiras, né? Senão a gente vai uma coisa.

**Gustavo Bertolino:** É porque senão aí,

**Mateus Alcova:** É verdade.

**Gustavo Bertolino:** tipo,

**Marcelo Rodrigues (Marcelinho):** É.

**Gustavo Bertolino:** a pode ser que no meu fluxo ali você eh o o que vocês estão implementando não não aciona nada.

**Marcelo Rodrigues (Marcelinho):** Uhum. M.

**Gustavo Bertolino:** E eu precisaria correr atrás dessa dessa atualização dessa sobrescrita também.

  
  

### **00:23:44**

  

**Renan Santos:** อ

**Gustavo Bertolino:** Um outro ponto,

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** Marcelinho, sobre os limitadores lá, porque eu acho que na descrição da tarefa que eu coloquei não tá explícito ali tão claro a questão de usar o análisis ID como uma chave de depotência ali, tá? Prak. que sempre que seja reacionado aquele aquela aquele step de limitadores, ele precisa de alguma forma reabrir o status do desse subrecurso de de limitadores, né?

**Vinicius Rodrigues:** Pô, acho que acho que a gente pode discutir esse esse lance no pós eh bom.

**Marcelo Rodrigues (Marcelinho):** Eh É,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** mas a gente a gente já já Ah,

**Vinicius Rodrigues:** sim. No é no pós técnico,

**Marcelo Rodrigues (Marcelinho):** é um do dia.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** tá.

**Vinicius Rodrigues:** É que é é porque aí vai voltar para aquele que a gente conversou,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** não foi? Que acho que o Gustavo, Marcelinho, que é é justamente de potência. A gente precisa de um ID para diferenciar o que que é retentativa e o que que é uma execução nova.

  
  

### **00:24:33**

  

**Marcelo Rodrigues (Marcelinho):** É só que a preta aqui na manualmente você não gera isso,

**Gustavo Bertolino:** Isso

**Marcelo Rodrigues (Marcelinho):** né? Se bem que você não precisa ter de potência, não.

**Gustavo Bertolino:** é seria

**Vinicius Rodrigues:** О.

**Marcelo Rodrigues (Marcelinho):** É que eu tô com esse mesmo problema aqui nessa tesca que eu tô vendo, entendeu? Tô com esse mesmo problema. Eu não posso simplesmente abrir a porteira aqui também para reanálise sem fazer um tratamentozinho ali de indepotentes. Mas enfim, ideia

**Renan Santos:** Beleza, eu vou esperar fechar dele aqui que eu quero pegar o resumo do que a gente conversou, tá? Mais a planilha e CL vai verificar o que que vai pro giro aqui disso, o que que já tem, que que falta, tá? E tal, pra gente olhar só no giro, tá? Não ficar com dois board aqui.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** É, eu acho que tá tudo no giro, não tá não, pessoal.

**Renan Santos:** Ah, provavelmente sim. Eu só quero organizar ali conforme a visão que a gente tem aqui,

  
  

### **00:25:25**

  

**Mateus Alcova:** Tá só.

**Gustavo Bertolino:** Eh Ja.

**Renan Santos:** que daí a gente olha sempre pelo épico lá e fica um pouco mais fácil.

**Mateus Alcova:** Ah, boa. Entendi. Não. Beleza.

**Renan Santos:** A gente não precisa ficar atualizando a planilha mais,

**Mateus Alcova:** É

**Renan Santos:** que senão dá dois trabalhos da planilha era para ser sóado mais no início.

**Vinicius Rodrigues:** Boa. Mas agora só desculpa,

**Renan Santos:** Sì.

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Vinicius Rodrigues:** vou te falar, meu vou te falar. Yeah.

**Marcelo Rodrigues (Marcelinho):** Também tava pedindo. O que que eu fiz, tá, para não escapar daquela questão de harness? Eu falei: "Ó, usando as skills do Harness, crie um PR lá no giro." Eu falei assim, ele foi lá e criou mesmo sem ter refinado, essas coisas, até parte de spike que ele só para o PR, sabe?

**Renan Santos:** É, se ele vai pegar do plugin,

**Marcelo Rodrigues (Marcelinho):** E ele

**Renan Santos:** ele vai acabar pegando product, que é o que o pessoal usa mesmo. Então é o mesmo que a Tú de produto ali que funciona.

  
  

### **00:26:05**

  

**Marcelo Rodrigues (Marcelinho):** isso é, então eu tava fazendo sempre o refinamento, fazendo na ordem, só que aí demorava para criar teste do giro. Eu não tô antecipando dessa forma, né?

**Renan Santos:** É, o único cuidado,

**Marcelo Rodrigues (Marcelinho):** Mon de clarification.

**Renan Santos:** o único cuidado é que, tipo, pô, eu fiz a skill para poder fazer isso, ela aplicar ali algumas coisas além do harness. Eh, aí ela não fez umas coisas, eu perguntei: "Eh, verifica por que você não fez as coisas que estão na skill." Falei: "Ah, eu ignorei, eu decidi não fazer". Só falou assim, falei: "p\*\*\*\*, como é que eu forço você para não ignorar então e colocar que tem uma regra lá no topo de seguir as regras?" Mas eu falei, pô, para na minha cabeça skill já era isso já,

**Marcelo Rodrigues (Marcelinho):** Tak.

**Renan Santos:** tipo, segue as regras que eu tô colocando, né? Aí, enfim, tem que cuidar que às vezes eles dão eles dão dão uma desviada, mas a a base é essa mesmo. C tshir eh, ficou um a parte

**Erika Miwa Takahama:** É, eu tinha um pós, mas se vocês tiverem outro mais importante, pode tocar e aí eu posso falar no canal.

  
  

### **00:27:04**

  

**Erika Miwa Takahama:** É que eu pensei que não tinha mais

**Renan Santos:** Não, eu acho que o Vine ia comentar alguma coisa, mas aí a gente vê o que que traz primeiro. Mano, deve ter alguma coisa também. Eu para hoje não ia trazer nada, né? Eu só ia trazer a questão do do da edição de de dados. Eh, o que que a gente consegue fechar hoje, que hoje seria o último dia do prazo, a gente passar lá, né? Então, a edição de endereço já tá fechada, já tinha telefone, nome e tudo mais.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Eh, e a gente implementa hoje a parte de renda do análise de crédito. Aí conforme a gente avançar um pouco mais aí no atendimento, tá? A gente pensar quando que a gente consegue entregar, se até amanhã, até quarta, só pra gente poder passar um prazo pro restante ali. Acho que sendo o importante é que seja a semana ainda, né? Acho que daí é menos mal assim, a gente adiar alguns dias. Eh, então se a gente conseguir fechar até quarta com garantia é difícil, né?

  
  

### **00:27:54**

  

**Renan Santos:** Toda hora a gente descobre uma coisa nova, mas eh só pra gente já explicar o que que tá disponível, o que que entra em em que ordem aqui, tá?

**Ronaldo Dias:** É, esses eu já ventilei que a gente passaria depois, tá? Porque a gente já tava na perspectiva de não chegar, mas é importante, se a gente conseguir uma data firme, eu vou atualizando ali a a galera, tá? Eh, gente, o meu jogo rápido, eh, mais para ver se vocês têm no radar. A gente abriu na segunda-feira da semana passada, eh, na PQ e os leades de B2B, que não fossem Serasa e PicPay, 1% deles, viriam com a marcação de pré-elegível. Na minha cabeça, seria algum pô a mais de cliente que tá vindo como pré-elegível, iria lá pro pro regra de repetição, se desse certo segue. E a gente pegava aquele pldos 18% via Flagsmith e o lead ia criar e ia seguir o barco, porque o tratamento em teoria estaria mais no portal do parceiro. É, estou tentando pegar com motores ainda uma lista completa de todo mundo que veio com essa marcação pr ver se o N foi muito pequeno, que que pode ter acontecido, porque na prática de segunda para cá, com esse 1% não entrou ninguém.

  
  

### **00:29:20**

  

**Ronaldo Dias:** Aí, só para morrer de certeza, será que eu fui inocente? Tem alguma outra trava mais que a gente tá fazendo do nosso lado que pode possa estar restringindo B2B? Vocês têm algo de cabeça?

**Renan Santos:** Como que você tá identificando o B2B para saber se tem ou não tem?

**Ronaldo Dias:** Eh,

**Renan Santos:** Porque não tem na lap, tá?

**Ronaldo Dias:** não tem na lap, tá?

**Renan Santos:** a identificação de C de análise de análise

**Ronaldo Dias:** Você tá falando isso análise ou isso PQ? Para análise de dados, eu tô pegando o dado da tabela mediator, que é a base de acquisition, e lá tem o system, que é o entry point system. E aí eu pego sece e B2B API ou B2B portal, não lembro muito bem o os nomes, mas é é os nomes que são usados. E eu cruzo isso, o Acquisition ID com o Acquisition ID da Lap. Eh, quando o product type lá for auto equity, se eu tiro essa origem, né,

**Gustavo Bertolino:** Que

**Ronaldo Dias:** os filtros de origem, encontro leads, tá? O problema está quando eu adiciono esse filtro para especificamente essa origem.

  
  

### **00:30:19**

  

**Ronaldo Dias:** Nenhum cliente entrou nos últimos 7 dias.

**Renan Santos:** Tá.

**Ronaldo Dias:** Aí é mais para ver se vocês têm alguma ideia.

**Renan Santos:** Eh,

**Ronaldo Dias:** Se não tiver, deixa que eu investigo, porque pode ser que tenha coisa em motores também. Assim, o o Henrique passou um exemplo de acho que uns cinco,

**Renan Santos:** o mais provável, tá?

**Ronaldo Dias:** seis casos ali. Eu olhei na não no visualizador de proposta, nenhum deles tinha proposta de do novo auto equity.

**Renan Santos:** é o mais provável que seja deles lá,

**Ronaldo Dias:** Então aí,

**Marcelo Rodrigues (Marcelinho):** Eu acho que é lá mesmo.

**Renan Santos:** tá? Vocês sabem, a gente tem, é que é que depende também do volume, tá? Se ele tá, se o volume é muito baixo, é que putz, uma semana não, uma semana não era para depender do volume.

**Ronaldo Dias:** então eu acho que deveria ter pingado alguém mesmo com volume muito baixo.

**Renan Santos:** Deveria ter pegado alguém, sim,

**Ronaldo Dias:** Entrou

**Renan Santos:** porque o o que que a gente tem ali, né? PQ, se ele tá vindo PQ, eh, ah, foi mal, se ele tá vindo PQ aprovado para estera nova, que a gente passa ainda é um filtro de repetição.

  
  

### **00:31:11**

  

**Renan Santos:** Aí tem que ver se desses B2B alguns são repetição, pode ser que tenha alguns.

**Ronaldo Dias:** um pouco também,

**Renan Santos:** Eh,

**Ronaldo Dias:** né?

**Renan Santos:** aí ele sai sai da conta. Eh, e daí ali sim a gente pega 18% do público geral. Eu acho que o mais provável é que nem tá chegando, nem tá passando por pela PQ,

**Marcelo Rodrigues (Marcelinho):** P, né?

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Ne.

**Ronaldo Dias:** É.

**Renan Santos:** Eu não sei se a gente tem log pós PQ de quem veio. Acho que tem como ver, né? Quem veio como porque é o resultado da pequena. Eu consigo ver porque é da serra antiga lá. Você consegue ver a lista de nos logs datadog a marcação de nova esteira. Só que eu acho que ele não vai ter lá nesse log.

**Ronaldo Dias:** B.

**Renan Santos:** É. Ah, tem sim, porque a gente passa o CC,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** se eu não me engano log não,

**Marcelo Rodrigues (Marcelinho):** mas o system não,

**Renan Santos:** a gente passa o que ele Não,

  
  

### **00:31:53**

  

**Marcelo Rodrigues (Marcelinho):** esse aí é o system lá.

**Renan Santos:** a gente passa o que ele precisa para identificar esse cara.

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** Eu acho é um dos dois lá. Curce ou system, mas acho que é o CCE.

**Ronaldo Dias:** Esse log eu acho que a gente tá usando no dashboard do datadog, porque lá tem um controle de shared de quanto tá vindo pra nova arquitetura.

**Renan Santos:** Вот

**Ronaldo Dias:** Vou dar uma olhada lá, mas foquem aqui, tá gente? Esse do B2B é um extra mais para ver se vocês tm algo no radar. Eu já pedi a lista completa de motores de quem saiu com essa marcação, até para ter uma ideia mais clara de volume. E vou tentar dar uma cruzada com esses logs, tá? Mas aí se eu ver que enroscou, sei lá, putz, dizer que hipoteticamente B2B tem algum dado a menos do que a gente tem pro lead que não é de B2B e aí tá dando erro na criação do lead. Aí eu aciono vocês para para pedir um help ali. Mas eu tô achando que é mais que não tá chegando.

  
  

### **00:32:46**

  

**Gustavo Bertolino:** Mas Eh,

**Renan Santos:** Mas ele te passou uma lista de leades que passaram pela PQ com marcação de

**Ronaldo Dias:** Qual marcação? É bem, eu tô, eu pedi essa lista, ele me passou cinco, seis casos aí.

**Renan Santos:** tá.

**Ronaldo Dias:** Se foram só cinco, seis casos aí, pode ser. que realmente não ter tido volume realmente, mas isso foi no começo da semana passada que ele me passou.

**Gustavo Bertolino:** Mas esses leads são,

**Marcelo Rodrigues (Marcelinho):** É.

**Gustavo Bertolino:** tem a marcação offer ali no em algum campo ah

**Marcelo Rodrigues (Marcelinho):** Hum.

**Gustavo Bertolino:** desses tipos de lead,

**Marcelo Rodrigues (Marcelinho):** Boa, hein?

**Gustavo Bertolino:** porque assim, lá em Laan Simulation,

**Marcelo Rodrigues (Marcelinho):** Ah, não, não.

**Gustavo Bertolino:** que é o orquestrador eh onde tem a bifurcação ali, o orquestrador legado, eu acho que ele não tá nem entrando na lógica ali de jogar paraa nova esteira. Ele vai pra offer e ele e ele entende que aquele lead de B2B sendo offer,

**Renan Santos:** Oi,

**Gustavo Bertolino:** ele nem entra na no fluxo ali def de bifurcação pr pra esteira nova, viu?

**Ronaldo Dias:** Ah,

  
  

### **00:33:38**

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Ronaldo Dias:** então não é só não é só pré elegibilidade,

**Marcelo Rodrigues (Marcelinho):** mas é que é outro caso. É que o outro caso não,

**Ronaldo Dias:** então tem outro critério. Desculpa, Marcel.

**Marcelo Rodrigues (Marcelinho):** mas é outro caso. Esse é assim,

**Ronaldo Dias:** Tá.

**Marcelo Rodrigues (Marcelinho):** são só os deulação. Quando você faz uma simulação que você nem tem lead criado emition,

**Gustavo Bertolino:** Isso. Exato.

**Marcelo Rodrigues (Marcelinho):** ele chama o offer só para simular, mas B2B não, ele pode simular à vontade,

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** realmente não deveria reagir. Quando ele vem na simulação, você clica em efetivar, ele vai chamar de novo acquisition. Aí o lead vai entrar pro acquisition.

**Gustavo Bertolino:** Hum, entendi, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Aí ele ganha um um lead ID lá e cria uma lá.

**Renan Santos:** Mas pode ser que eles estão pegando errado, Marcelinho, porque esse que é o ponto, Gustavo. Eles eles passaram leitades que chegaram com a marcação, mas essa marcação tá vindo por causa do offer, sabe?

  
  

### **00:34:15**

  

**Renan Santos:** Um tipo offer lá,

**Gustavo Bertolino:** É,

**Renan Santos:** não é leite que passa off.

**Ronaldo Dias:** Será que roda PQ pro tipo Oper?

**Gustavo Bertolino:** e roda,

**Ronaldo Dias:** Ai, nossa,

**Renan Santos:** Rode,

**Marcelo Rodrigues (Marcelinho):** Roda,

**Ronaldo Dias:** rotou.

**Renan Santos:** rode.

**Marcelo Rodrigues (Marcelinho):** roda.

**Ronaldo Dias:** Caraca.

**Marcelo Rodrigues (Marcelinho):** Entendi o ponto. É,

**Gustavo Bertolino:** mas o o meu medo é se essa vem de novo nesses leads e aí o Long Simulation

**Marcelo Rodrigues (Marcelinho):** faz sentido.

**Gustavo Bertolino:** tá olhando de novo essa marcação e tá se precipitando ali.

**Renan Santos:** Ah, não, não, isso não acontece.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** não tem como.

**Renan Santos:** Quando Quando ele roda PQ de novo,

**Gustavo Bertolino:** tá,

**Renan Santos:** daí com o tipo certo, ele faz uma recepção.

**Gustavo Bertolino:** tá bom.

**Marcelo Rodrigues (Marcelinho):** É, é porque assim, é basicamente ou você passa a resquition ID ou você passa o offer, entendeu? Não é, não é os dois,

**Gustavo Bertolino:** Ah, é disjunto.

**Marcelo Rodrigues (Marcelinho):** é um ou outro,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** é uma chave que você passa.

  
  

### **00:34:46**

  

**Marcelo Rodrigues (Marcelinho):** Ele faz basicamente um ifr no início, aí ele fala: "Não, essa aqui é nossa senão ele só aceita que existe uma ID para mim".

**Ronaldo Dias:** А Mas esse é um ponto, acho que eu posso pedir pro pro Henrique então tratar na PQ pro tipo offer não participar do um sorteio de 1%.

**Marcelo Rodrigues (Marcelinho):** Boa. É verdade,

**Ronaldo Dias:** Pode ser tem isso,

**Marcelo Rodrigues (Marcelinho):** porque eu volume é bem grande, viu?

**Ronaldo Dias:** porque senão é senão vai ficar marcando lá como elegível e na prática o cliente tá

**Renan Santos:** Uma

**Ronaldo Dias:** só simulando ainda.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Bem lembrando.

**Ronaldo Dias:** Boa, gente. Então, mas a ideia não é tirar o foco de vocês dessa parte da edição, tá? É, isso aqui é um tema que a gente tá tentando ver se consegue avançar em paralelo.

**Renan Santos:** dica também, Ronaldo, na a gente marca o lead nova esteira ou esteira antiga ali na no cor, né? tabela de leads lá e no power provavelmente você tem o se também em algum lugar lá.

  
  

### **00:35:36**

  

**Renan Santos:** É uma forma de ver também se tá chegando alguém com no esteira tua, esqueci o nome do campo,

**Ronaldo Dias:** Boa que você me passou,

**Renan Santos:** alguma coisa flow lá, não é nova esteira,

**Gustavo Bertolino:** Eh,

**Renan Santos:** é tipo,

**Ronaldo Dias:** eu tenho uma query que eu tô usando esse campo do do core para pegar quem fechou via fall.

**Renan Santos:** boa. É a mesma.

**Ronaldo Dias:** Então,

**Renan Santos:** Daí quando tá true lá no início é que ele foi derivado enquanto está true, né? que a gente modifica depois.

**Gustavo Bertolino:** Ah.

**Renan Santos:** Mas se ele caiu como true ali e tem CC BB também dá uma boa olhar.

**Gustavo Bertolino:** É, na tabela lead tem o lapy orchestrator flow ali. O,

**Renan Santos:** Yes.

**Gustavo Bertolino:** essa é a marcação, tá

**Ronaldo Dias:** Boa. Não, essa eu já já tenho a querer montada aqui.

**Gustavo Bertolino:** boa.

**Ronaldo Dias:** Mas beleza. Valeu, galera.

**Gustavo Bertolino:** Aí sobre o ponto que eu ia falar, eh, Marcelinho, é sobre aquela questão,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Gustavo Bertolino:** a tarefa que você puxou ali de adequar o subrecurso credit análisis.

  
  

### **00:36:24**

  

**Gustavo Bertolino:** Eh, eu acho que não tá tão explícito na na tarefa, na description dela, a questão de usar o análise edi como chave ali para identificar se é uma retentativa o que tá chegando ali ou se é uma ou se é um refluxo de fato para reabrir o subrecurso, sabe? Porque ele tá sem uma vez que ele tiver proved ele não ele não abrir não reabriria, né?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** E aí ah,

**Marcelo Rodrigues (Marcelinho):** eu cheguei a levantar. Valeu.

**Gustavo Bertolino:** tá. Não. Beleza.

**Marcelo Rodrigues (Marcelinho):** Mas o a que o ano ID ele ainda existe quando aprovação manual, entendeu?

**Gustavo Bertolino:** Ah, saquei.

**Marcelo Rodrigues (Marcelinho):** Então ele não resolve.

**Vinicius Rodrigues:** Mas mas é é mas é que a aprovação manual você tem você tem um um end point específico para você para você aprovar manualmente que é o end point que a gente chama via

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** backoffice o lance é você tem que saber diferenciar na hora de reabrir o recurso, o um reabrir o o recurso credit análisis ele tá aprovado e agora ele precisa ir para outro status ou até mesmo aprovado, né?

  
  

### **00:37:19**

  

**Vinicius Rodrigues:** Mas ele precisa ir para approva de rejector grison depois de aprovado, que essa é a regrinha, né? que é quando você vai permitir isso. Por isso que a gente falou,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** se você tiver um um ano ID novo que difere do que tá gravado, aí você reabre porque você entende que é uma nova reexecução da análise de crédito.

**Gustavo Bertolino:** análise.

**Marcelo Rodrigues (Marcelinho):** isso mais em manual. Como é que eu faço?

**Vinicius Rodrigues:** Mas toda análise manual passa por uma análise automática antes. hoje.

**Marcelo Rodrigues (Marcelinho):** Então essa regra que a gente vai seguir mesmo,

**Vinicius Rodrigues:** O,

**Marcelo Rodrigues (Marcelinho):** a gente já combinou com motores de colocar o in lá,

**Vinicius Rodrigues:** então a gente

**Marcelo Rodrigues (Marcelinho):** porque é bom,

**Vinicius Rodrigues:** combinou.

**Marcelo Rodrigues (Marcelinho):** enfim,

**Vinicius Rodrigues:** Ah, boa. Então, a gente tinha alinhado que sim, né,

**Marcelo Rodrigues (Marcelinho):** não Ah,

**Vinicius Rodrigues:** que a gente, apesar da política não tá preparada para responder GRON, se o L já passou por lá,

**Marcelo Rodrigues (Marcelinho):** é,

**Vinicius Rodrigues:** a gente ainda ia mandar pra mesa.

  
  

### **00:38:08**

  

**Marcelo Rodrigues (Marcelinho):** ia mandar para lá, ia gerar um outro anid e depois ia chamar mesmo que ele fala provado. Você manda Grazone, né? Como joga.

**Vinicius Rodrigues:** É pra gente no nosso nosso a gente sabe que tem que mandar pra mesa, né?

**Marcelo Rodrigues (Marcelinho):** Ah, pô, então vocês resolveram a treta aqui que eu tava que eu tava caçando. Como que a gente faz isso daí para duplicar e tal?

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então o ANID se já tiver o mesmo anid não pode.

**Gustavo Bertolino:** Aí não reabre.

**Marcelo Rodrigues (Marcelinho):** Tive diferente é continua retornando conflito,

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** né? Boca hoje.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Boa. Valeu. Ótimo. Eu vou vou render aqui. M.

**Vinicius Rodrigues:** Aí acho que a ideia é deixar esse subcurso reaproveitável para outras outros produtos, né? Mas eu acho que se algum outro produto tiver uma regra diferente, que não necessariamente sempre vai ter um ano aí de para fazer poder fazer essa diferenciação, eh, aí talvez eles vão ter que sobrescrever essa lógica.

  
  

### **00:38:57**

  

**Vinicius Rodrigues:** Meu único receio é é o campo de, por exemplo, outra outra outra outro produto, não ter id, mas ter outro uma um atributo diferente que significa que tem um significado parecido, sabe? Só não quero que o CR análises infla de vários atributos específicos pro produto.

**Marcelo Rodrigues (Marcelinho):** É, é, é que eu acho assim, tem um outro Um ponto também que eu fiquei preocupado que é assim, hoje qualquer um escreve lá, né? A gente não deveria travar o sistema, falar não,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** olha,

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** eu só aceito de no proposal.

**Vinicius Rodrigues:** vocês vocês só dão o proposel.

**Marcelo Rodrigues (Marcelinho):** É, a gente só deveria gravar essa entidade aí de aprovação de crédito pelo longo proposal, certo?

**Gustavo Bertolino:** a partir do L propos.

**Vinicius Rodrigues:** Ah, boa. Então, eh, é porque não deu tempo, tá? Eh, os PRs inclusive eu abri e deixei como closet, mas a ideia é justamente essa. Proposel consegue abrir e só backoffice consegue aprovar e rejeitar na nos end points de aprovação manual, de análise manual.

  
  

### **00:39:54**

  

**Vinicius Rodrigues:** Mas aí que qualquer coisa a gente reabre esses end points, tá? Perdão, a gente reabre esses PRs, mas o PR tá, o PR abriu, só não tive tempo para para testar.

**Marcelo Rodrigues (Marcelinho):** Ah, beleza. A ponta já tá fechada assim, tipo, já tá num gatilho ali para fechar.

**Vinicius Rodrigues:** Boa. Tá no radar. Exato.

**Marcelo Rodrigues (Marcelinho):** Beleza. É, acho que acho que deu certo. Então eu vou rever aqui.

**Vinicius Rodrigues:** Em vez de chamar de Anaid,

**Gustavo Bertolino:** Oh.

**Vinicius Rodrigues:** Marcelinho, coloca um um atributo genérico, né? E aí, tipo,

**Marcelo Rodrigues (Marcelinho):** Mas o é é que o nome lá dentro na análises ID já que tem.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** não tem, você vai ter que criar.

**Gustavo Bertolino:** não tem. É,

**Marcelo Rodrigues (Marcelinho):** A gente já tem uma entidade

**Gustavo Bertolino:** é esse,

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** essa é a ideia, Marcelinho, dentro do subcurso a gente criar esse campo de identificador, né, para que ele armazene e você consiga fazer a o mecanismo de depotência.

  
  

### **00:40:38**

  

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Vinicius Rodrigues:** É, problema é que ainda não existe, você vai ter que criar.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** É daí que vem talvez usar o nome genérico,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** que é mais tipo um potência,

**Marcelo Rodrigues (Marcelinho):** lembro que tava é que a gente já tem um último nó,

**Vinicius Rodrigues:** alguma coisa assim.

**Gustavo Bertolino:** Mas, ô,

**Marcelo Rodrigues (Marcelinho):** a gente já tem um outro nó que já tem esse nome. Acho que análise aí. Lembra que é o resultado que vem lá das políticas?

**Gustavo Bertolino:** sim.

**Marcelo Rodrigues (Marcelinho):** Um outro nó para outro outro intuito.

**Vinicius Rodrigues:** Sim, sim.

**Gustavo Bertolino:** OK.

**Vinicius Rodrigues:** Mas e você vai conseguir reaproveitar esse aí? Será?

**Marcelo Rodrigues (Marcelinho):** Não, não reaproveitar,

**Gustavo Bertolino:** Você

**Marcelo Rodrigues (Marcelinho):** mas o nome a ideia do nome colocar o mesmo na lista aí de

**Vinicius Rodrigues:** Ah, perdão, entendi.

**Marcelo Rodrigues (Marcelinho):** conceito, né?

**Gustavo Bertolino:** não quer usar o mesmo nome dentro do subrecurso. É isso?

**Marcelo Rodrigues (Marcelinho):** Não vou usar usar para padronizar assim para saber o que que é,

  
  

### **00:41:23**

  

**Gustavo Bertolino:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** porque senão a gente vai criar um monte de nome e a gente não sabe o que que é.

**Gustavo Bertolino:** Entendi. É, então vai na direção oposta do que o Vini tá propondo, porque o Vini tá propondo o nome mais genérico para lidar com contextos mais cross de BU, né? Ô V.

**Vinicius Rodrigues:** É, pois é. É. o conseguir.

**Gustavo Bertolino:** Mas veja,

**Marcelo Rodrigues (Marcelinho):** duplication aqui.

**Gustavo Bertolino:** V, todas as todas as BUUS vão usar a mesma o o a mesma estrutura, né, do DS que vai devolver um análisis ID, né? Teria um cenário diferente?

**Vinicius Rodrigues:** Então isso para pra

**Marcelo Rodrigues (Marcelinho):** Inclusive, não precisa ser incrível. Não precisa nem ser incrível.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Se você rodar lá,

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** entendo que ele Já o o Anaidi, ele é criado já até ser incrível, né?

**Vinicius Rodrigues:** Boa. É na camada do do 10,

**Gustavo Bertolino:** É, na camada do 10.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** Ness.

  
  

### **00:42:06**

  

**Gustavo Bertolino:** se rodou uma coisa de um um sistema de trust lá, o 10 tá respondendo que é uma um resultado de política,

**Vinicius Rodrigues:** Não, perfeito.

**Gustavo Bertolino:** né,

**Vinicius Rodrigues:** Não é exclusivo paraa política,

**Gustavo Bertolino:** com com o padrão é com o padrão dele ali de response e tudo mais,

**Vinicius Rodrigues:** né? Boa.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Perfeita. Acho que vai, acho que vai segurar bem as pontas aí para boa parte dos produtos, né?

**Marcelo Rodrigues (Marcelinho):** Acho que é mais simples. Se a gente deixar tudo muito genérico, cara, aí vai desandar, entendeu?

**Vinicius Rodrigues:** Sim, sim. Boa.

**Marcelo Rodrigues (Marcelinho):** Porque a gente depress no futuro e

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Marcelinho, aquela estrutura de Oirimock que você aprimorou, você tem a doc dela para eu Ah,

**Marcelo Rodrigues (Marcelinho):** ela tá no próprio se perguntar lá dentro pro Cláudio,

**Gustavo Bertolino:** tá.

**Marcelo Rodrigues (Marcelinho):** ele consegue ler nos vídeos e vir lá. Mas ela é bem simples, tá? É só você colocar, se você quiser parametrizar. Eh, acho que hoje só tá a política de crédito, se eu não me engano.

  
  

### **00:42:59**

  

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Eh, se você quiser adicionar para outra política, tem, é só você ver lá como é que funciona nessa de crédito e replicar para essa nova política. Aí, uma vez que você faz isso, aí você não precisa mais mexer, aí você faz só via,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** porque qual que é a ideia você colocar basicamente uma tagzinha falando assim: "Olha, eu quero que para esse valor aqui você vai tentar primeiro buscar lá na chave do redis. Se você não encontrar, aí sim você assumir esse padrão aqui. É só isso que ela fala, entendeu? É só esse código que você precisa alterar lá dentro.

**Vinicius Rodrigues:** É, eu dei de dei entender pro Mat ali que não precisava, era só fazer view, mas tem esse passo antes, Mat.

**Mateus Alcova:** Eh, eu acabei de ver ca aqui, cara. Eu preciso criar PR. Eh,

**Gustavo Bertolino:** É,

**Mateus Alcova:** porque você fez em residência,

**Gustavo Bertolino:** Vai,

**Mateus Alcova:** né?

**Gustavo Bertolino:** vai.

**Mateus Alcova:** Não tem de renda.

**Vinicius Rodrigues:** Isso é fazer o mesmo para renda, bem parecido.

  
  

### **00:43:50**

  

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Isso aí

**Mateus Alcova:** E aí depois eu mando o RH,

**Gustavo Bertolino:** É,

**Mateus Alcova:** né? Form Gu,

**Vinicius Rodrigues:** Ла.

**Mateus Alcova:** né?

**Gustavo Bertolino:** mas de qualquer forma tem que abrir o PR justamente ter esse cenário lá no ambiente remoto do rediz, né?

**Marcelo Rodrigues (Marcelinho):** uma vez só.

**Gustavo Bertolino:** Вот.

**Mateus Alcova:** Isso.

**Marcelo Rodrigues (Marcelinho):** É, uma vez só você abriu. Aí, pronto, essa política agora você consegue customizar à vontade. E aí, a primeira coisa, como é que a gente faz? Aí a gente inverte a ordem, né? Primeiro a gente cria um personf CPF. Pronto. Aí você pega esse person e você faz um put lá no nesse redice.

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** E aí você colocando essa chave no red com que você quer mocar, que inclusive você pode falar output da política. Eh, você consegue nãoar tudo lá dentro.

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** Você fez o parâmetro ali é só criar o lead, porque quando ele for criar o lead, o person não vai deixar você criar uma nova, ele vai aproveitar aquela.

  
  

### **00:44:40**

  

**Marcelo Rodrigues (Marcelinho):** Então ele vem com o mesmo personal ID e bate para a chave que separa entre

**Mateus Alcova:** Fit Ja.

**Marcelo Rodrigues (Marcelinho):** colocar lá no lap editor isso daí porque ele já poderia ir lá e criar a porção com

**Gustavo Bertolino:** E já parametrizar conforme você quiser,

**Marcelo Rodrigues (Marcelinho):** CPF.

**Gustavo Bertolino:** né? Pelo que você passa ali,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** né? Ah. Seria legal mesmo.

**Marcelo Rodrigues (Marcelinho):** E na verdade pegar o lapisito e colocar dentro do dec.

**Gustavo Bertolino:** Hum. É, tem outra coisinha que a gente tava planejando, mas não paramos para fazer.

**Marcelo Rodrigues (Marcelinho):** Ah, fechou aqui. Dá certo. Eu só vou ver um negócio aqui que eu tenho que ver negócio da agenda do imperson lá que me perguntaram. precisar revisar aqui.

**Gustavo Bertolino:** Beleza.

**Renan Santos:** Boa. Fechamos então. Eh, depois, enfim, acho que vamos na a gente tem a agenda do refinamento hoje. Vocês vão vocês vão querer usar agenda para algo ali que ainda falta tá pendente para refinar. A gente pode pular ela.

  
  

### **00:45:52**

  

**Vinicius Rodrigues:** Já tá bem claro como a gente vai orquestrar a edição de placa. Aí, Marcelinho, não sei se já fez algum.

**Marcelo Rodrigues (Marcelinho):** abrir placa. Putz. Eh, não. Então, a gente, ah, deixa eu pensar.

**Renan Santos:** Já tem algo no orquestrador disso,

**Marcelo Rodrigues (Marcelinho):** A gente

**Renan Santos:** né?

**Vinicius Rodrigues:** Não, mas a gente não vai. É, mas a gente não vai usar aquele.

**Renan Santos:** Vou usar,

**Vinicius Rodrigues:** É, é que ela é baseada no DIF, né?

**Marcelo Rodrigues (Marcelinho):** é aquele baseado no DIF e foi feito para testar lá.

**Renan Santos:** mas a Mas a ordem mas a ordem dele lá não mudou alguma coisa?

**Gustavo Bertolino:** Ah, foi o primeiro inclusive, né?

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** Muda, né? Porque a gente mudou várias coisas aqui também.

**Marcelo Rodrigues (Marcelinho):** p\*\*\*, foi totalmente chute. E acho que ele abre uma só lá com É, precisa rever esse do orquestrador. Não puxei mesmo não. Esse daí tem que placa altera muita coisa.

**Gustavo Bertolino:** Mas para mudança de placa, a gente vai a gente vai reaproveitar essa estrutura de DIF por campo.

  
  

### **00:46:43**

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** porque lá inclusive depois a gente vai deletar isso aí.

**Gustavo Bertolino:** É porque tem o sinal de asset data collecting, né, lá no na planilha.

**Marcelo Rodrigues (Marcelinho):** Ah, você collecto?

**Gustavo Bertolino:** É, a gente se iria se basear nesse nesse step, né, para fazer o orquestrador entender que houve uma mudança de placa, né?

**Marcelo Rodrigues (Marcelinho):** Mas isso aí é novo. Esse step não é usado hoje.

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** A solução lá que foi colocada,

**Gustavo Bertolino:** Exato.

**Marcelo Rodrigues (Marcelinho):** ela faz o DIF. Ela ela trata pelo DIF, que nem é o proposal, sabe?

**Gustavo Bertolino:** Sim,

**Marcelo Rodrigues (Marcelinho):** Ela não usa esse ela automaticamente já gera.

**Gustavo Bertolino:** sim.

**Marcelo Rodrigues (Marcelinho):** É isso que a gente não quer seguir,

**Gustavo Bertolino:** Exato.

**Marcelo Rodrigues (Marcelinho):** senão vai bagunçar o É,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** Era,

**Marcelo Rodrigues (Marcelinho):** na verdade é mudança de placa.

**Gustavo Bertolino:** Vai ser a mudança de placa vai ser pelo sinal de date

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** collect, não vai ser pelo pelo pelo DIF de dados.

  
  

### **00:47:29**

  

**Marcelo Rodrigues (Marcelinho):** não, a gente não fez, né, a de asset não foi a mudança de placa.

**Gustavo Bertolino:** Não fizemos

**Marcelo Rodrigues (Marcelinho):** É a de teste foi até outra.

**Vinicius Rodrigues:** era o que mesmo de veículo?

**Marcelo Rodrigues (Marcelinho):** Putz, eu não lembro.

**Vinicius Rodrigues:** Era, rodava titularidade. Não, rodava titularidade ou cara, mas rodava alguma coisa de asset. Угуm.

**Marcelo Rodrigues (Marcelinho):** Não era asset porque senão o GIF ia ter que fazer. Ah, não, acho que era asset, talvez só pelo ID do Asset, talvez. Yeah. Porque assim,

**Renan Santos:** você tem que verificar,

**Marcelo Rodrigues (Marcelinho):** a gente não lê,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** a gente não verifica o asset de fato, a placa dentro do asset, entende? Eu acho que a gente talvez seja, pode ser que seja mudança de placa, mas só o acet ID, vendo se o acet ID mudou.

**Renan Santos:** Na versão de que a gente usa, não, a placa também não é chave ainda, né? chave primária.

**Marcelo Rodrigues (Marcelinho):** A nossa, é, a,

**Renan Santos:** A nossa é se você tentar,

  
  

### **00:48:21**

  

**Marcelo Rodrigues (Marcelinho):** é, a nossa joelha.

**Renan Santos:** tipo, por exemplo, qual que é o processo que a gente faz lá no início lá de quando v a gente vai criar o asset, eu passo a placa pra nossa PI e ela verifica se já existe essa placa relacionada a um asset e ela cria tipo um creator update, alguma coisa assim ou

**Marcelo Rodrigues (Marcelinho):** Ah, é uma boa pergunta. Eu acredito que sim, né? Ele vai lá e confere a placa.

**Renan Santos:** porque a troca a troca de garantia depende de asset nesse sentido,

**Marcelo Rodrigues (Marcelinho):** Ele não tem como duplicar.

**Renan Santos:** né? Eu preciso, se não existe um preciso criar. Se não existe um aset para aquela placa, se já existe, eu preciso pegar o ID dele. Aí imagino que tem alguma coisa na CPI relacionada, mas acho que é o precisaria. Mas é um bom ponto, talvez tenha que refinar mesmo, cara, essa questão da placa aí. Mas eu focaria nos outros, Vini primeiro.

**Vinicius Rodrigues:** Oi,

**Marcelo Rodrigues (Marcelinho):** Eh

**Renan Santos:** O da placa eu acho que dá para deixar um pouquinho para depois, cara.

  
  

### **00:49:09**

  

**Renan Santos:** Eu tô um pouco na dúvida ali de qual que pelo prioridade que a gente fez lá, o da placa era o último, tá? Então eu focaria nas edições de renda. Agora renda, aquela questão que a gente tá mexendo ali com renda, m, eh, renda confirmada e tal, aí eu pularia esse refim de hoje,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** tá,

**Vinicius Rodrigues:** boa. Entendi.

**Renan Santos:** para vocês poderem focar ali à tarde na no desenvolvimento.

**Vinicius Rodrigues:** Ah.

**Renan Santos:** E a gente deixa para refinar essa questão da placa ou se a gente se adiantar num pós dele aí, eh, se a gente conseguir entregar mais rápido do que a gente imagina ou no refri partí, tá? A gente pode fazer ou assim também quando alguém chegar nessa tesque para refinar, porque para mim quem vai puxar ela é quem fechar a primeira aí, tá? Não tem muito não tá com cerinha necessariamente, tá?

**Marcelo Rodrigues (Marcelinho):** oestrador,

**Renan Santos:** Parece que tá

**Marcelo Rodrigues (Marcelinho):** né? É porque a gente vai ter que ver todos esses steps aí, cara. Por isso que eu falei, putz, vamos deixar aí a verificação de placa para depois, porque tem um monte de detalhezinho.

  
  

### **00:50:03**

  

**Marcelo Rodrigues (Marcelinho):** A gente começou a encostar ali em ver, putz. No.

**Renan Santos:** pegando aqui o macro, cara, alteração de placa. uma vez que eu alterei. Aí eu tô ignorando a parte que eu falei agora de se identificar se a placa já existe, achar o asset. Eu vou trocar o asset na lap. Uma vez que eu troque o asset da lap, eh, eu vou rodar a análise de crédito e toda a sequência que vem ali. Análise de crédito, talvez cair para manual, se necessário,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** proposal plan,

**Marcelo Rodrigues (Marcelinho):** Abre tudo

**Renan Santos:** oferta, até oferta. Eh, a gente talvez tenha que fazer o vistoria de novo.

**Vinicius Rodrigues:** Então tem que fazer,

**Marcelo Rodrigues (Marcelinho):** não.

**Renan Santos:** Ele mudou.

**Marcelo Rodrigues (Marcelinho):** e muda tudo.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Vai ter que fazer tudo,

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** na verdade, porque você vai ter que fazer proposta, vai ter que fazer titular idade,

**Renan Santos:** não. Então é é coisa isso,

**Marcelo Rodrigues (Marcelinho):** você vai ter que mudar tudo.

  
  

### **00:50:45**

  

**Renan Santos:** isso titularidade com historia.

**Marcelo Rodrigues (Marcelinho):** Você vai ter que fechar o garantidor, se ele tiver, se bem que a gente não vai tratar garantidor por enquanto, né?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Então é depois.

**Gustavo Bertolino:** vai ter que rodar de análise de crédito pra frente, porque assim, rodou o LT,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** vai ter que mudar o LT, pode mudar o LTV. TV pode mudar.

**Marcelo Rodrigues (Marcelinho):** Muda tudo.

**Renan Santos:** Não.

**Gustavo Bertolino:** Eh,

**Renan Santos:** Sim, sim. Vai.

**Gustavo Bertolino:** perfil de risco.

**Renan Santos:** É, é que eu não, eu falo que não é de, não é tudo porque análise de renda não muda quando troca a placa,

**Gustavo Bertolino:** Ah, sim,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** então não precisa rodar o renditas.

**Gustavo Bertolino:** sim.

**Renan Santos:** Flex residência não muda. São dois que a gente chama ali. O coisas lá de de é

**Marcelo Rodrigues (Marcelinho):** Biometria.

**Renan Santos:** tr uma congelada aqui.

**Marcelo Rodrigues (Marcelinho):** Opa,

**Renan Santos:** Voltei.

**Marcelo Rodrigues (Marcelinho):** opa.

**Gustavo Bertolino:** Estamos te estamos te ouvindo

**Renan Santos:** Boa.

  
  

### **00:51:24**

  

**Marcelo Rodrigues (Marcelinho):** trol de novo.

**Gustavo Bertolino:** agora.

**Mateus Alcova:** É,

**Renan Santos:** Comp.

**Gustavo Bertolino:** Ele caiu.

**Mateus Alcova:** você você tá travado.

**Renan Santos:** Ah, caí de novo.

**Mateus Alcova:** Você tá travado, mas sua voz tá saindo.

**Renan Santos:** É que ele faz isso. Ele primeiro trava, depois de um tempinho ele trava total. Agora volte a Mas o

**Marcelo Rodrigues (Marcelinho):** Ô, isso aí não é termotó não, cara. Tá tendo problema de penquar muito a o coiso

**Renan Santos:** pode ser, cara. É, o Mac é direto.

**Marcelo Rodrigues (Marcelinho):** e

**Renan Santos:** Eu tenho, eu comprei um um com a basezinha dele com coisinha lá, mas cara, assim,

**Marcelo Rodrigues (Marcelinho):** ô louco.

**Renan Santos:** mesma coisa que nada.

**Gustavo Bertolino:** Caramba.

**Marcelo Rodrigues (Marcelinho):** Próxima comprar uma uma geladeirinha para ele,

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** não lembro, cara. Então, quando aqui pega sol, tem uma época do ano que no verão pega sol, bate aqui na parede.

**Marcelo Rodrigues (Marcelinho):** Olha,

**Renan Santos:** Eh, cara, quando eu pegava sol no Mac, ele travava direto, cara. Porque eu não percebo, tô na reunião, vem ilumina aqui, eu não vejo.

  
  

### **00:52:10**

  

**Renan Santos:** Aí o veio começa a travar, cara. É, ele tá batendo sol esquenta mais,

**Mateus Alcova:** É,

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** caramba,

**Renan Santos:** É bizarro.

**Marcelo Rodrigues (Marcelinho):** ainda bem que eu não tenho Mac aqui, cara. Ia morrer aqui.

**Gustavo Bertolino:** Calorzão,

**Renan Santos:** Aí demora,

**Mateus Alcova:** é Marcelinho.

**Gustavo Bertolino:** né?

**Mateus Alcova:** Угу.

**Renan Santos:** mas não é Mac não.

**Marcelo Rodrigues (Marcelinho):** É frito,

**Renan Santos:** Acho que não são todos, cara. O meu é um pouquinho mais antigo ele e ele é de um esquema de um pouquinho diferente dos outros que acredit você pegou. Ele não é daquele M1,

**Marcelo Rodrigues (Marcelinho):** ó.

**Renan Santos:** ele é de um que era Intel Chip. Ele tem uma construção um pouquinho diferente. Eh, pode ser por isso,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** né? É, acho que não se

**Renan Santos:** Boa. Vou. Eu tenho o ventiladorzinho dele aqui, ó. É que eu até então não tava precisando usar. Isso aqui era o ventilador dele.

  
  

### **00:52:45**

  

**Renan Santos:** Aí eu comprei o cooler e o cooler não fez diferença. Agora vou ter que devolver o ventilador para ele ali.

**Mateus Alcova:** Бо

**Renan Santos:** Fechou, galera. Então o pulamos o refim hoje. Eh, na quarta a gente fala da placa daí, tá?

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** Da da parte back, né? continua com as tescas ali. Aí quem se liberar primeiro pode puxar, fazer esse refim rápido aí do do que que seria essa ordem da placa ali, só definir certinho o que que precisa rodar ou não, se a gente não tá esquecendo nada, né? E e fechou para essa semana depois que a gente a gente chutando aqui que a gente fecha boa parte da edição na quarta-feira, tá? a gente já volta a puxar os temas da semana que a gente deixou de lado lá, garantidor e e tags de repetição,

**Gustavo Bertolino:** Dor

**Renan Santos:** tá? Então, a gente retoma esses temas ao longo da semana. Sobre sniper, eh, a gente ia come voltar essa semana, a gente não voltou ainda, tá?

  
  

### **00:53:40**

  

**Renan Santos:** A ideia era recomeçar. Hoje a gente vai deixar ainda como tava, tá? Então, se surgiu algum alerta, algum BOP, a gente se organiza ali para ver quem que quem que acompanha iso, que vale ficar acompanhando mais por cima. Amanhã eu marquei uma reunião com o time de Components, que é uma segunda sessão de uma conversa que já teve antes lá. pra gente ver se eles já não conseguem assumir parte disso. Então, que sentido, não que eles vão lá no nosso canal ver o que é delqu rodar, ter lá na mão, reprocessar a mão, eh, se eles já conseguem pensar algum tipo de automatização, automatização e organização, tá? a gente já tem coisas que que caque, a gente roda o processo automático, só que esse alerta ainda chega para nós lá no no canal, a gente ainda tem que ir lá ver se rodou automático ou não ou se ainda tá, tem essa dificuldade ainda.

**Mateus Alcova:** Kom.

**Renan Santos:** Então gera volume, gera essa ação manual de verificar. A minha ideia é que vê se eles já conseguem de alguma forma automatizar isso pra gente em dois sentidos, né?

  
  

### **00:54:35**

  

**Renan Santos:** Só trazer pro canal se mesmo h processamento depois de tentar reprocessar XZ, por exemplo, não funcionar. Aí ov até deu uma ideia, a gente pode deixar mais longo o tempo da do alerta, né? Tipo, esperar um tempinho a mais para não alertar já na primeira vez que cai na DLQ, enfim, algumas ideias ali, tá? A minha ideia é ver se eles já conseguem ajudar a gente com isso. Considerando que eles já têm disponibilidade para ajudar a gente com isso e eles conseguem dar uma organizada ali, ajudar a organizar o canal de alertas, eh, talvez a gente nem traga sniper ainda essa semana, tá? Se eles falarem: "Pô, legal o contexto de vocês, mas agora eu não consigo fazer nada". Eh, pô, daí a gente conversa ali na quarta-feira, tá?

**Gustavo Bertolino:** M.

**Renan Santos:** Na quarta-feira a gente conversa para talvez assim que passar o furacão aqui de edição de dados a gente voltar a fazer, né? Aí eu acho que na fila tava o mat, era era o mat ouvini que tava na agenda. Mas era o mat que era o da dessa semana,

  
  

### **00:55:25**

  

**Mateus Alcova:** Isso é essa semana era eu daí.

**Renan Santos:** né?

**Mateus Alcova:** É exato.

**Renan Santos:** Boa. Aí ma eu te chamo lá,

**Mateus Alcova:** Beleza.

**Renan Santos:** a gente se alinha, tá?

**Mateus Alcova:** Perfeito.

**Renan Santos:** Mas por enquanto até quarta-feira ali,

**Mateus Alcova:** Cara,

**Renan Santos:** foco total aqui na edição didática.

**Mateus Alcova:** nessa reunião não esquece de reestruturação, não, viu? Que impacta a gente ali, o canal de alerta, né?

**Renan Santos:** Tem alerta de reestruturação também.

**Mateus Alcova:** também é boa.

**Renan Santos:** Isso, pô. Não tinha pensado,

**Mateus Alcova:** Isso mesmo.

**Renan Santos:** cara. Não tinha colocado ninguém lá. Mas eu vou,

**Mateus Alcova:** Não, digo assim,

**Renan Santos:** eu

**Mateus Alcova:** não é colocar pessoas, mas lembrar que, tipo, eles também eh a maioria dos alertes ali, tipo, uma grande porcentagem são deles também, sabe?

**Renan Santos:** tá, eu vou, é, não é,

**Mateus Alcova:** No workflow.

**Renan Santos:** é porque eu não coloquei ninguém. Eu vou colocar pelo menos o Vini lá, o L deles, cara. pelo menos para ele ficar por dentro lá, porque eles também não olham.

  
  

### **00:56:08**

  

**Mateus Alcova:** Ja.

**Renan Santos:** Eles nunca olharam, na verdade.

**Gustavo Bertolino:** É, eles estão no canal de alertas, mas a gente tem que pingar eles de maneira mais explícita, sempre quando tem algum alerta ali e referente a top.

**Renan Santos:** Aquela aí, a nossa pega láp, né?

**Gustavo Bertolino:** É, o que que eu fiz? Eu eu deixei uma uma rotina do Cloud para olhar ali toda e

**Mateus Alcova:** M.

**Gustavo Bertolino:** qualquer alerta vermelho e aí quando ele sempre segmenta. Ah, se é top, ele já deixa dentro da análise ali se é top ou não, se é reestruturação ou não, porque aí já pode,

**Marcelo Rodrigues (Marcelinho):** Inclusive

**Gustavo Bertolino:** o time de NR já poderia olhar e falar: "Ah, pô, dado que a análise aqui tá mostrando que é de reestruturação, eles já poderiam atuar de maneira proativa, né,

**Renan Santos:** Beleza.

**Gustavo Bertolino:** sem a gente ficar pingando eles, entendeu?

**Marcelo Rodrigues (Marcelinho):** salve porque acho que ficou duplicado agora, né? Tá o meu bubu e o celular.

**Gustavo Bertolino:** Eh, É exato.

**Marcelo Rodrigues (Marcelinho):** precisava ver se eu se eu desligo o meu, eu desligo o seu.

  
  

### **00:57:03**

  

**Marcelo Rodrigues (Marcelinho):** Eu tenho aquele eu tenho mais token, né, também. Aí não sei se e talvez incorporar o que você tenha no para melhorar o meu, para não gastar seus tokens aí.

**Gustavo Bertolino:** Mhm.

**Vinicius Rodrigues:** Mas é difícil essa parada, né? Porque, por exemplo, teoricamente nosso time que cuida do Low andan Products, cuida do da Lapí vai ter erros que vão atingir leades de

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** reestruturação. Eu tô na dúvida em que momento a gente assume mesmo sem reestruturação e e qual esse outro outro momento que é reestruturação que tem que trabalhar, sabe?

**Renan Santos:** Aí é um problema arquitetural da divisão dos times,

**Vinicius Rodrigues:** Essa Pois é,

**Renan Santos:** cara.

**Vinicius Rodrigues:** cara.

**Renan Santos:** Eh,

**Vinicius Rodrigues:** propôs ou não é nosso, mas eh

**Renan Santos:** propôs ou não propôs ou teoric? Então, mas é mesma coisa.

**Gustavo Bertolino:** Teoricamente é deles, mas a gente atua.

**Renan Santos:** proposta deles,

**Marcelo Rodrigues (Marcelinho):** teoricamente isso Tam.

**Renan Santos:** mas tem lead,

**Vinicius Rodrigues:** tá. Então,

**Renan Santos:** tem pode cair o lead nosso lá.

**Vinicius Rodrigues:** ó,

  
  

### **00:57:53**

  

**Gustavo Bertolino:** Mas eu entendi que é o seguinte, V. Qualquer coisa que for referente à reestruturação, eles analisam primeiro e aí se tiver alguma coisa referente a nós, ah, foi uma implementação de vocês aí,

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** pessoal. Aí,

**Vinicius Rodrigues:** Entendi.

**Gustavo Bertolino:** aí a gente atua.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Foi uma coisa mais arquitetural,

**Renan Santos:** Isso

**Marcelo Rodrigues (Marcelinho):** Pronto.

**Vinicius Rodrigues:** né, que não que não que pode impactar leades além deles. Aí aí é com a gente.

**Renan Santos:** é,

**Vinicius Rodrigues:** Boa.

**Renan Santos:** eu tô seguindo assim,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** Faz sentido.

**Renan Santos:** cara. Lige a top,

**Vinicius Rodrigues:** Boa.

**Renan Santos:** eles resolvem qualquer que seja o problema.

**Marcelo Rodrigues (Marcelinho):** Cada um cuida o seu. É,

**Vinicius Rodrigues:** É boa.

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** depois você direciona mesmo.

**Vinicius Rodrigues:** É verdade.

**Renan Santos:** Se for restruct lá,

**Vinicius Rodrigues:** Faz faz sentido.

**Renan Santos:** né?

**Gustavo Bertolino:** É.

**Renan Santos:** Aí,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** aí se eles entenderem que não conseguem resolver, não sabem como resolver alguma coisa nossa, aí a gente atua.

  
  

### **00:58:25**

  

**Vinicius Rodrigues:** Boa. Faz sentido. Boa.

**Marcelo Rodrigues (Marcelinho):** É porque senão a gente vai ficar puxando tudo, entendeu?

**Gustavo Bertolino:** é que é o que tá acontecendo,

**Marcelo Rodrigues (Marcelinho):** o propóso,

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** que é o que tá acontecendo com o sniper da semana,

**Marcelo Rodrigues (Marcelinho):** é,

**Gustavo Bertolino:** tipo, eh, a gente fazia as análises ali, via cloud ou eh manualmente mesmo fazendo o DIP, e aí depois a gente constatava que era de de reestruturação. Aí, tipo, isso pode, isso é melhor se inverter, né? eles fazem uma análise prévia, aí falar: "Ó, pessoal, a implementação que vocês fizeram aí, eh, aí eles passariam pra gente."

**Vinicius Rodrigues:** É, e a maior parte dos erros geralmente é dado errado. Eh, e quando é e quando é e quando é o cribo a gente já todo mundo sabe,

**Gustavo Bertolino:** Tem o

**Vinicius Rodrigues:** né? Já é vai afetar todo mundo.

**Gustavo Bertolino:** que ocorre muitas vezes é que eles em reestruturação tem leads que são aproveitados lá do passado, então tem uma person desatualizada,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** sem algum campo ali e isso acaba impactando aqui a o fluxo da nova esteira, sabe?

  
  

### **00:59:17**

  

**Vinicius Rodrigues:** Boa. Perfeito. Boa leitura.

**Renan Santos:** Beleza, galera, fechamos. Então,

**Gustavo Bertolino:** Boa.

**Renan Santos:** vou cancelar a agenda aqui. A gente segue aí.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Qualquer coisa assim.

**Marcelo Rodrigues (Marcelinho):** Só mais um ponto. Tem um anã com todo mundo aqui. Claro.

**Gustavo Bertolino:** Nossa, verdade,

**Marcelo Rodrigues (Marcelinho):** Hoje é melhor empurrar para depois.

**Gustavo Bertolino:** cara.

**Marcelo Rodrigues (Marcelinho):** Então para lá paraa quinta,

**Gustavo Bertolino:** Melhor, Marcelinho.

**Mateus Alcova:** Melhor é, vamos,

**Marcelo Rodrigues (Marcelinho):** a sexta.

**Gustavo Bertolino:** É.

**Mateus Alcova:** é,

**Marcelo Rodrigues (Marcelinho):** Eu vou ver a agenda aqui.

**Mateus Alcova:** vamos focar hoje em renda, né? Né, Vin? Vamos tentar fechar isso,

**Marcelo Rodrigues (Marcelinho):** Boa.

**Mateus Alcova:** testar bem.

**Gustavo Bertolino:** Olha

**Vinicius Rodrigues:** É, vamos lá.

**Mateus Alcova:** Fechou.

**Marcelo Rodrigues (Marcelinho):** Deixa eu pegar agenda aqui então.

**Vinicius Rodrigues:** Eu tô curioso para saber que que que é esse fundo aí, Marcelino, sua casa nova. A gente vai vai conhecer aos poucos aí.

**Marcelo Rodrigues (Marcelinho):** Ah, casa nova já é minha impressora 3D.

  
  

### **00:59:53**

  

**Gustavo Bertolino:** que legal.

**Marcelo Rodrigues (Marcelinho):** Tá com fo.

**Vinicius Rodrigues:** Olha aí.

**Mateus Alcova:** Aê, cara,

**Vinicius Rodrigues:** Eu eu falei assim,

**Mateus Alcova:** que da hora, velho.

**Vinicius Rodrigues:** será que Marcelinho escolheu a lixeira para ser o O background dele, pelo amor de Deus. Mas não é uma impressora 3D.

**Marcelo Rodrigues (Marcelinho):** É que ficou muito claro,

**Mateus Alcova:** Que lixiro,

**Marcelo Rodrigues (Marcelinho):** né? Ó,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** mas é que o sol ali é fora,

**Mateus Alcova:** Uma calidade absurda aí. Ah,

**Marcelo Rodrigues (Marcelinho):** ó.

**Vinicius Rodrigues:** Olha só quanta luz,

**Mateus Alcova:** é o sol ali,

**Marcelo Rodrigues (Marcelinho):** Bate aqui.

**Vinicius Rodrigues:** cara.

**Marcelo Rodrigues (Marcelinho):** Não tem cortina,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** não tem nada aind tá tá só o o ar condicionado ali.

**Vinicius Rodrigues:** boa, ó. Chique demais,

**Renan Santos:** Saudade só

**Vinicius Rodrigues:** cara.

**Mateus Alcova:** cara. Que top, velho. Parabéns.

**Vinicius Rodrigues:** Nó.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** Parabéns demais,

**Mateus Alcova:** Muito legal.

**Marcelo Rodrigues (Marcelinho):** gente.

**Vinicius Rodrigues:** cara.

**Marcelo Rodrigues (Marcelinho):** E aqui as platira tá meio bagunçada ainda.

  
  

### **01:00:17**

  

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** Oh.

**Mateus Alcova:** é legal ter suas coisinhas mesmo,

**Vinicius Rodrigues:** Ó,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Ah, é invertido,

**Mateus Alcova:** Bom demais.

**Marcelo Rodrigues (Marcelinho):** cara. Tá difícil no bagulho parece negó

**Vinicius Rodrigues:** cara, eu jurava que você tava na área externa. Você acredita? Na moral, achava. É.

**Marcelo Rodrigues (Marcelinho):** s, mas não tá tão claro porque dá muita diferença, né?

**Renan Santos:** porque tá sem os móveis ainda também,

**Marcelo Rodrigues (Marcelinho):** E tá sem cortina também.

**Vinicius Rodrigues:** О.

**Renan Santos:** né, cara? Daí as paredes branca reflete bastante,

**Marcelo Rodrigues (Marcelinho):** Ele tá fazendo e não é verdade,

**Renan Santos:** né?

**Mateus Alcova:** verdade.

**Renan Santos:** Pô, eu botei essa porcaria aqui atrás, ó, que é um, esse aqui não dá para ver, né? Um armário aqui, cara. Escureceu o quarto de jeito absurdo. Eu não esperava, cara, porque a janela é aqui, ela já é pequena e é um troço fechado. Deu uma escurecida assim que eu já eu já não gostei do lugar. Ele tipo no no desenho,

  
  

### **01:00:50**

  

**Mateus Alcova:** Caraca.

**Marcelo Rodrigues (Marcelinho):** caramba,

**Renan Santos:** ficou, pô, perfeito. Espacinho vai ficar bom,

**Marcelo Rodrigues (Marcelinho):** ficar lindo,

**Renan Santos:** cara. Coloquei ele ali,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** olhei, cara, que quarto escuro que ficou, pô. Pô,

**Vinicius Rodrigues:** H

**Mateus Alcova:** Mas parece,

**Gustavo Bertolino:** Ah.

**Renan Santos:** dá muita diferença.

**Mateus Alcova:** mas parece que você ficou mais claro agora, Renan. Parece que tipo, beleza, ficou escuro ali,

**Renan Santos:** É que eu tô,

**Mateus Alcova:** mas e propagou para para você assim.

**Renan Santos:** é, eu, exato, eu tô mais perto da janela aqui porque eu tô,

**Mateus Alcova:** É,

**Renan Santos:** tô torto ainda,

**Mateus Alcova:** entendi.

**Renan Santos:** porque eu comprei uma mesa nova que a minha tá, tô com receio dela cair aqui que tá com as pernas bamba já, cara.

**Mateus Alcova:** Ah, é legal, legal.

**Renan Santos:** Aí eu vou vou trocar e vou repaginar o quarto aqui em algum momento.

**Mateus Alcova:** Uma mesa nova importante.

**Renan Santos:** Só preciso chegar chegar tudo.

**Mateus Alcova:** Legal. Legal.

**Renan Santos:** Pô, você depois vamos falar de impressor aí, Marcelo.

  
  

### **01:01:21**

  

**Marcelo Rodrigues (Marcelinho):** Opa. Rão.

**Renan Santos:** Eu eu acabei comprando também.

**Marcelo Rodrigues (Marcelinho):** Ah, aí sim,

**Mateus Alcova:** Ô louco.

**Vinicius Rodrigues:** А

**Gustavo Bertolino:** Ó os caras,

**Marcelo Rodrigues (Marcelinho):** ó.

**Gustavo Bertolino:** velho.

**Marcelo Rodrigues (Marcelinho):** Aí sim.

**Mateus Alcova:** Ô louco, que isso?

**Gustavo Bertolino:** Todo mundo,

**Mateus Alcova:** Vamos montar um business aí então, galera.

**Renan Santos:** Não, não,

**Gustavo Bertolino:** todo mundo.

**Renan Santos:** mas é,

**Mateus Alcova:** Vamos.

**Renan Santos:** mas eu comprei com essa ideia mesmo,

**Marcelo Rodrigues (Marcelinho):** Interessant.

**Renan Santos:** tá, cara? De de preferir uma rendinha aí. Eh,

**Mateus Alcova:** Legal.

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** porque a comprei para comprei a minha esposa comprou uma eu falei: "p\*\*\*\*, já vou pegar uma também porque se se der boa dela vender eu já já tenho duas". Exato, cara.

**Mateus Alcova:** Todo mundo builder.

**Renan Santos:** Vai ser daqui um tempinho.

**Mateus Alcova:** Exatamente.

**Renan Santos:** Vocês vão vai tá aqui do ladinho aqui. Vou poder mostrar assim, tipo, em algum em algum canto aqui eu vou vou deixar uma pelo menos aí.

**Marcelo Rodrigues (Marcelinho):** eu vou ver se eu boto uma porta de vidro aqui.

  
  

### **01:01:56**

  

**Marcelo Rodrigues (Marcelinho):** Acho que outra coisa que tá zoando também, que tá estudando o vídeo aqui agora, rodando assunto completamente o vídeo aqui agora é por causa da camisa preta. Ele tira a média do do ambiente e ele estoura.

**Gustavo Bertolino:** Ah, da luminosidade. Olha,

**Marcelo Rodrigues (Marcelinho):** É da lumina.

**Renan Santos:** Volta

**Mateus Alcova:** Nossa,

**Marcelo Rodrigues (Marcelinho):** Camisa escura.

**Gustavo Bertolino:** ele e ele vê que sua camisa é escura,

**Mateus Alcova:** nem imaginava algo assim, cara.

**Marcelo Rodrigues (Marcelinho):** É isso.

**Gustavo Bertolino:** então ele tenta jogar mais luz no restante do do vídeo. É isso.

**Marcelo Rodrigues (Marcelinho):** É porque a câmera ela não sabe eh qual a intensidade

**Renan Santos:** é que não é não é automático. É não não é intencional. Acho que isso aí é questão de de ótica mesmo,

**Marcelo Rodrigues (Marcelinho):** é de onde?

**Renan Santos:** né? Có

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** Para caber naquele range lá, eu tenho que pegar e achar, né? Aí ele sempre acha a média. Ele tenta tá sempre o padrão. Então você coloca coisa muito escura aqui, ele ele estoura no fundo.

  
  

### **01:02:38**

  

**Marcelo Rodrigues (Marcelinho):** Ele acha, ele tenta achar com a média, né? E aí camisa preta levar para cima.

**Gustavo Bertolino:** olha,

**Marcelo Rodrigues (Marcelinho):** Aí, fatura.

**Gustavo Bertolino:** pode crer. Por isso que tá tipo estourado de luz assim no restante ali, né?

**Vinicius Rodrigues:** p\*\*\*\*, muito bom, da próx próxima próximo, próxima calzinha e a gente vê como é que ficou a cozinha. Tu vai mudando?

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Passe Mostra o robô lá limpando,

**Mateus Alcova:** Muito bom, cara.

**Gustavo Bertolino:** Ô, mas a obra tipo finalizou até acabamento e tudo.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Você tá agora só colocando os móveis?

**Marcelo Rodrigues (Marcelinho):** Já mandamos para cá no fim de semana, né? No foi nesse sábado aí que a gente terminou tudo, né? É,

**Gustavo Bertolino:** Olha que legal.

**Marcelo Rodrigues (Marcelinho):** na verdade já tava uns dias trabalhando ali na sala, né, que vocês viam ali,

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** mas agora terminou de colocar. Agora já tem o sofá, tem a mesa,

**Gustavo Bertolino:** Olha que legal,

**Marcelo Rodrigues (Marcelinho):** já coloquei até a árvore de Natal já.

  
  

### **01:03:24**

  

**Mateus Alcova:** Aí, cara,

**Vinicius Rodrigues:** Ah.

**Gustavo Bertolino:** cara.

**Mateus Alcova:** que que legal.

**Marcelo Rodrigues (Marcelinho):** Não abri tudo, né?

**Mateus Alcova:** Você fez,

**Marcelo Rodrigues (Marcelinho):** Eu abri metade dos galhos só quando eu tenho também.

**Mateus Alcova:** você fez um espaço de churrasqueira assim, Marcelinho, ou não? Também. Ah, aí, galera,

**Marcelo Rodrigues (Marcelinho):** Isso aí ó.

**Mateus Alcova:** bora pegar um avião aí, quem sabe. Bora,

**Vinicius Rodrigues:** Aí eu tô top,

**Gustavo Bertolino:** É fazer um churrasco lá.

**Mateus Alcova:** bora. Fechou,

**Marcelo Rodrigues (Marcelinho):** Ai boração aí.

**Vinicius Rodrigues:** pô.

**Mateus Alcova:** então. Bora, Marcelinho. Assar a carninha aí, cara.

**Marcelo Rodrigues (Marcelinho):** Olha como é aqui com

**Mateus Alcova:** Que coisa boa.

**Vinicius Rodrigues:** Ó, para mim tá fácil. Só eu só tenho que cruzar a Bahia, eu chego na casa do Marcelinho. O problema é a Bahia, né? quer mãe não faz isso.

**Gustavo Bertolino:** É super grande,

**Marcelo Rodrigues (Marcelinho):** tá pequeno,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Hã?

**Mateus Alcova:** Muito bom,

**Renan Santos:** Boa.

**Mateus Alcova:** velho.

  
  

### **01:03:51**

  

**Gustavo Bertolino:** Cara,

**Renan Santos:** Se der tempo até o final do ano, aí eu pego a foto de perfil de vocês e tento fazer um bonequinho 3D de cada um para mandar.

**Marcelo Rodrigues (Marcelinho):** Ô louco,

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** Ó,

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** eu gosto da ideia, hein, cara. Vai ficar legal no instante ali. Bora.

**Renan Santos:** Vou vou vou ver pela foto de perfil.

**Marcelo Rodrigues (Marcelinho):** Ó,

**Mateus Alcova:** Ah,

**Renan Santos:** Você tem que tem que tá de acordo.

**Mateus Alcova:** tá,

**Vinicius Rodrigues:** vou trocar a minha,

**Marcelo Rodrigues (Marcelinho):** já tá aqui,

**Vinicius Rodrigues:** então. Vou trocar a minha.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Espero trocar.

**Mateus Alcova:** fechou.

**Renan Santos:** Espera trocar. Tem que táar de acordo. É que a minha vai demorar um tempão para chegar ainda, então não sei se chega pro final do ano, mas daí faço.

**Marcelo Rodrigues (Marcelinho):** E o Fernando vai est tocando violão, né? Não,

**Renan Santos:** Dá para fazer?

**Marcelo Rodrigues (Marcelinho):** no 3D.

**Renan Santos:** Dá para pirar aí. Boa. Valeu, galera. Vou pra próxima. Até mais.

**Vinicius Rodrigues:** Valeu,

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** Bo pessoal,

**Vinicius Rodrigues:** gente.

**Gustavo Bertolino:** pessoal.

**Mateus Alcova:** abraço.

**Vinicius Rodrigues:** Nice.

**Mateus Alcova:** M.

**Gustavo Bertolino:** No trabalho.

  
  

### **A transcrição foi encerrada após 01:04:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 nov. 24, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMjRUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?usp=drive_web&tab=t.yxc1692h2xj1) 

  
  

### **Resumo**

Reunião de alinhamento cobrindo atualizações de rollouts e fluxos de renda via regras de precedência.  
  
**Rollout e Fluxo Inicial**  
Prioridade reorganizada para edição de dados visando impacto na conversão. Tarefa first low definida como concluída.  
  
**Regras de Renda**  
Decidido manter campos separados e usar renda confirmada por regra de precedência. Sincronização automática aplicada na isenção.  
  
**Tratamento e API**  
Definido o uso de código HTTP 409 para requisições duplicadas. Equipe seguirá utilizando o método POST no fluxo de renda.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação do fluxo de reanálise de renda** A escolha do fluxo para reanálise de crédito e comprovação de renda na edição comercial ficou pendente de validação com o time de crédito.
  - **Encaminhamento de regras de renda ao crédito** A proposta de regras para alteração de renda e situação profissional será encaminhada ao time de crédito para validação definitiva.

  

## **Alinhada**

  - **Prioridade na estratégia de rollout** A equipe reajustou a estratégia de rollout para priorizar a edição de dados em vez do garantidor.
  - **Conclusão do first low e separação do topup** A equipe decidiu marcar o first low como concluído e isolar o tratamento de topup para a equipe do Ronaldo.
  - **Separação dos campos de renda** Ficou acordado manter os campos de renda informada e renda confirmada separados por enquanto.
  - **Utilização da regra de precedência para renda** A equipe determinou o uso contínuo da regra de precedência para o tratamento de renda em vez de sincronização direta de campos.
  - **Regra de precedência de renda** O sistema utilizará a renda confirmada nas propostas e, caso esteja vazia, recorrerá à renda informada, sincronizando os dados na tarefa de skip validation de renda.
  - **Padronização de etapas de coleta** Foram definidas as etapas específicas \`income collecting customer\` e \`asset collecting customer\` para padronizar a coleta de dados de renda e garantia.
  - **Exclusão da etapa contraction boarding** A etapa antiga \`contraction boarding\` será removida e descontinuada do sistema por estar totalmente sem uso.
  - **Uso do anid para idempotência e reanálise** O time adotou o identificador \`anid\` para garantir a idempotência e diferenciar retentativas de novas análises de crédito.
  - **Restrição de gravação do credit analysis** O time determinou que a gravação no subrecurso \`credit analysis\` será restrita exclusivamente ao serviço \`low application proposal\`.
  - **Rejeição de posts duplicados com erro 409** O \`low application\` rejeitará requisições duplicadas com o mesmo \`anid\` retornando um código de status HTTP 409 de conflito.
  - **Manutenção do método POST para endpoint** O time alinhou a utilização do método HTTP POST para as operações do endpoint de análise de crédito.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Merge Residência: Integrar o PR de endereço à produção e realizar o merge do front-end correspondente.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisão Bug Topup: Solicitar a revisão do time para a correção do erro relacionado ao reconhecimento de top-ups.
  - \[Marcelo Rodrigues (Marcelinho)\] Alertar Equipe Catelan: Notificar o time de Catelan sobre o bug identificado no reconhecimento de top-ups.
  - \[Ronaldo Dias\] Alinhar Topup: Marcar Renan na thread ou enviar mensagem privada para tratar do problema de top-up.
  - \[O grupo\] Definir Edição Renda: Finalizar o escopo da tarefa de edição de renda e realizar uma Spike posterior para definir o fluxo de reanálise de crédito.
  - \[Renan Santos\] Criar tarefa: Desenvolver nova tarefa para permitir a edição de campos de renda no workflow.
  - \[Renan Santos, Marcelinho\] Sincronizar dados: Implementar o espelhamento automático do valor da renda informada para a renda confirmada na tarefa de skip validation do sistema Renditas em casos de isenção.
  - \[Marcelinho\] Atualizar precificação: Modificar a regra de busca de renda nas aplicações de proposta para priorizar o campo de renda confirmada, utilizando a informada apenas quando o primeiro estiver vazio.
  - \[Renan Santos\] Criar etapas: Criar as etapas Income Collecting Customer e Asset Collecting Customer para lidar com alterações de renda e placa do veículo no workflow.
  - \[Renan Santos\] Excluir Contraction Boarding: Excluir o item de Contraction Boarding por estar totalmente depreciado e sem uso no CRM.
  - \[Vinicius Rodrigues, Gustavo Bertolino\] Revisar Greyzone: Verificar se o orquestrador ignora o estado de Greyzone na análise de crédito e se ele precisa de tratamento específico.
  - \[Gustavo Bertolino\] Implementar Edição Renda: Implementar a inclusão dos campos de renda mensal, situação profissional e detalhamento de atividade profissional no modal de edição do backoffice. Assegurar que o campo de detalhamento seja de preenchimento obrigatório condicionado à escolha da situação profissional instável.
  - \[Mateus Alcova\] Desenvolver Validação Biométrica: Desenvolver as tarefas pendentes de sincronização de rendas e a regra de inclusão de proposta para confirmar a renda. Executar os procedimentos de validação biométrica automática conforme as definições estabelecidas na reunião.
  - \[O grupo\] Validar Fluxo Crédito: Apresentar a proposta de fluxo de análise de crédito ao time de operações de crédito para obter a validação e feedback. Garantir que o modelo proposto esteja alinhado com as necessidades operacionais e regras de crédito antes de prosseguir com a implementação.
  - \[Vinicius Rodrigues\] Adicionar campo ANID: Adicionar campo no servico Low Application para registrar o identificador da analise de credito correspondente a cada versao.
  - \[Vinicius Rodrigues\] Implementar validacao de ANID: Implementar logica no Low Application para rejeitar requisicoes de analise de credito contendo um identificador ja processado, retornando erro 409 de conflito.
  - \[Vinicius Rodrigues\] Restringir endpoint de analise: Restringir o endpoint de analise de credito do Low Application para permitir escritas apenas quando a requisicao for originada pelo servico Application Proposal.
  - \[Vinicius Rodrigues\] Workflow de renda: Dar continuidade ao processamento do fluxo de renda.

  
  

### **Detalhes**

**Atualização do Endereço de Residência e Priorização de Rollout**: Vinicius Rodrigues informou que a tarefa de edição de endereço do titular está pronta e aguarda apenas a subida do workflow para produção, sendo necessário habilitar o orquestrador e, posteriormente, o front. Ronaldo Dias explicou que a prioridade foi reorganizada pós-férias para focar na edição de dados em detrimento da funcionalidade de garantidor, visando maximizar o impacto na conversão para a base de usuários atual ([00:01:22](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.cxhdeb3b28mz)).

-----

**Desenvolvimento de Placas em Garantia**: Mariana Munari relatou que está finalizando os testes da tarefa de troca de placa de veículos em garantia, aplicando a verificação com \`if staging\` conforme o padrão estabelecido ([00:03:30](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.puxn0slrkxxt)).

-----

**Atualização do Temporal e Correções de Topup**: Marcelo Rodrigues (Marcelinho) relatou que realizou testes com o Temporal workflow, utilizando a versão nativa (\`workflow get version\`) para garantir que leads já existentes na esteira sejam capturados corretamente ([00:08:25](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.6p1m0n2v0erz)). Além disso, Marcelo Rodrigues (Marcelinho) identificou e testou uma correção para um erro de \`topup\` que assumia incorretamente valores falsos na esteira antiga e nova ([00:09:14](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.wqj72istdlis)).

-----

**Alinhamento de Tarefas e Fluxo de First Low**: Renan Santos e Ronaldo Dias revisaram o andamento das tarefas de edição de endereço e formalização, destacando problemas de duplicação de débitos em simulações de \`topup\` ([00:12:12](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.d4mnkritpl6i)). Ficou acordado colocar o status como concluído para \`first low\` e deixar os ajustes de \`topup\` para investigações posteriores com o time do Clou ([00:13:18](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.5j6mg4s20a0k)).

-----

**Tratativa de Erros de Precificação e Divergência de UF**: Vinicius Rodrigues e Renan Santos discutiram os erros de precificação na tarefa de formalização e o uso de \`fallback\` para o comercial quando ocorrem divergências na UF de licenciamento ([00:15:51](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.dvgy2rnjjzjq)) ([00:18:38](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.u9czdc1apsjk)). Ronaldo Dias e Renan Santos detalharam que a alteração de endereço do veículo na tarefa de contato comercial aciona um gateway para o recálculo automático da oferta ([00:21:03](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.pxgu561nx106)) ([00:23:03](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.z790fdao2ov)).

-----

**Escopo Inicial de Edição de Dados Profissionais e de Renda**: Renan Santos e Vinicius Rodrigues discutiram a inclusão da edição de dados de residência e renda na tela do comercial no Lap ([00:25:25](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.3n67suhoppqp)). Vinicius Rodrigues sugeriu postergar a paralelização dessa frente até que o escopo de reanálise de renda esteja totalmente consolidado ([00:26:16](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.3bf8xgz68oc)).

-----

**Campos Editáveis e Regras de Reanálise por Status Profissional**: Renan Santos explicou que os campos editáveis na edição de dados incluem renda mensal, situação profissional e detalhe da atividade, destacando que mudanças na situação profissional (como de CLT para autônomo) exigem uma nova reanálise de crédito devido à alteração no perfil de risco ([00:31:55](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.is1ph8vnsiyc)).

-----

**Fluxo de Validação de Renda com Renditas**: Renan Santos e Vinicius Rodrigues analisaram o fluxo para alteração de renda, que inclui rodar o \`renditas\` para verificar isenção. Se o cliente for isento, não é necessário comprovante, mas a precificação deve ser refeita; se não for isento, o processo exige a comprovação e reanálise de crédito ([00:28:47](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.moe2oppz53hl)) ([00:36:11](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.abigl5g5fmc1)).

-----

**Independência entre Reanálise de Crédito e Comprovação de Renda**: Vinicius Rodrigues e Gustavo Bertolino esclareceram que a reanálise de crédito pode rodar de forma independente com base na renda informada, sem depender do envio prévio do comprovante, embora a tarefa de análise de renda exija o documento ([00:41:15](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.58154h9ixaij)).

-----

**Gestão de Renda Informada versus Renda Confirmada**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) abordaram a complexidade dos campos de renda informada e renda confirmada na entidade \`person\`, explicando que a precificação passará a considerar prioritariamente a renda confirmada pela mesa de crédito ([00:44:49](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.2euqqwv0wsul)) ([00:49:00](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.o7enfqj819ex)).

-----

**Sincronização Automática de Renda na Isenção**: Renan Santos e Marcelo Rodrigues (Marcelinho) propuseram que, quando o \`renditas\` aprovar a isenção do cliente, o sistema deve copiar automaticamente o valor da renda informada para o campo de renda confirmada ([00:53:47](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.fnir1dswcqey)).

-----

**Regra de Precedência para Utilização de Renda**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino concluíram que o melhor caminho para evitar dessincronizações é manter os campos separados na estrutura de dados e aplicar uma regra de precedência lógica, utilizando a renda confirmada quando disponível, ou recorrendo à renda informada nos cálculos de precificação e nas integrações ([00:55:14](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.c7f6omua1xh1)) ([00:58:06](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.zfb5n6j14rsf)).

-----

**Regras de Precedência de Renda e Sincronização**: Renan Santos, Vinicius Rodrigues, Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) discutem a regra de precedência de renda, definindo que na tarefa de \`skip validation\` de renda deve ocorrer a sincronização da renda informada com a confirmada ([00:58:46](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.ksmkpz8xcwtg)), utilizando a confirmada e recorrendo à informada caso esteja vazia em \`proposal\` ([01:00:16](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.7x86od1xo7ba)). Marcelo Rodrigues (Marcelinho) assume a implementação dessa precedência para produtos com essa ordem ([00:59:27](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.s9w9rb7ezq0z)).

-----

**Controle de Troca de Garantia por meio de Steps**: Renan Santos e Marcelo Rodrigues (Marcelinho) abordam o fluxo de troca de garantia, explicando que o orquestrador lida com as alterações por meio de \`steps\` como \`pending\` e \`completed\` ([01:01:25](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.xt7prmjjuqoz)). Marcelo Rodrigues (Marcelinho) detalha o conceito de \`dirt\` (dado sujo), onde um \`step\` emitido marca uma variável interna indicando que a análise anterior precisa ser reavaliada no momento oportuno do processo ([01:03:11](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.m43cevr7y5w8)).

-----

**Regras de Edição de Dados e Restrições na Análise de Formalização**: Marcelo Rodrigues (Marcelinho) explica que edições de dados de clientes são permitidas até a etapa de \`our customer\`, momento em que a tela é travada, permitindo novas edições apenas dentro da tarefa de análise de formalização ([01:04:12](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.1loax607764)). O orquestrador é programado para ignorar \`steps\` emitidos durante a formalização para evitar refluxos para si mesmo ([01:05:04](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.8iqeyqfnysdh)).

-----

**Tratamento da UF de Emplacamento e Licenciamento de Veículos**: Renan Santos e Vinicius Rodrigues discutem a diferenciação entre a UF de emplacamento original (obtida via bureau) e o endereço de licenciamento para precificação de ativos e baixa de gravame ([01:10:28](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.b36jmq7frigf)). Define-se uma regra de precedência onde, caso o endereço de licenciamento esteja preenchido, a precificação utiliza essa nova UF ([01:12:11](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.tc7ms4j215rn)); caso contrário, utiliza-se a UF original do emplacamento ([01:11:24](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.iqmlhf8pzx9y)) ([01:13:00](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.ken00gbzl5ma)).

-----

**Decisão sobre Nomenclatura de Steps de Coleta de Ativos**: Os participantes debatem a padronização dos nomes dos \`steps\` para troca de garantia e edição de veículos, avaliando termos genéricos versus específicos ([01:15:41](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.gqr699otx6of)) ([01:17:25](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.hpktshwpd2ew)). Diante da necessidade de diferenciar fluxos entre produtos como \`auto\` e \`home\`, decide-se utilizar nomes específicos como \`asset collecting customer\` no BFF para evitar impactos cruzados indesejados ([01:18:07](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.2nlq17uc4l6l)).

-----

**Riscos de Processamento Assíncrono e Mecanismos de Diferenciação**: Marcelo Rodrigues (Marcelinho) alerta sobre os riscos de atrasos assíncronos (\`SQS\`) na emissão de \`steps\` e a janela de leitura do orquestrador, o que pode fazer com que o fluxo avance para a geração de contrato antes de perceber uma alteração de dados ([01:21:06](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.dzl2sz3t4td6)) ([01:23:38](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.w1zei7jfcbzs)). Embora o uso de uma verificação de diferença (\`diff\`) seja apontado como uma solução mais segura ([01:25:08](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.4mn80pu42jyf)), a equipe decide manter a abordagem simples baseada em \`steps\` de edição por ora ([01:25:47](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.3mhd7fogtyae)).

-----

**Remoção de Etapas Descontinuadas e Tratamento de Erros de Gray Zone**: A equipe confirma a descontinuação e remoção de etapas antigas como \`contraction boarding\` que não são mais utilizadas no CRM ([01:26:32](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.hbssg3yj71b)). Marcelo Rodrigues (Marcelinho) relata um problema ocorrido em produção onde uma resposta de \`Gray Zone\` no \`New Customer\` travou o fluxo por falta de tratamento ([01:27:29](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.gk9qpjs3bphi)), alinhando que casos assim devem ser direcionados para análise do time de crédito no backoffice ([01:28:15](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.yhasqpa76isz)) ([01:29:40](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.sc9r72r4d6yc)).

-----

**Validação do Posicionamento de Etapas de Cartão de Crédito**: Renan Santos, Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues e Gustavo Bertolino discutem a posição da etapa de análise de crédito de cartão (\`credit card analysis\`) no fluxo, avaliando se ela deve ocorrer após a revisão de proposta pelo cliente (\`proposal review customer\`) para refletir alterações de valores ([01:34:41](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.1t4nw5vzcko1)) ([01:36:36](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.v4205iuqky8b)). A equipe decide manter a estrutura atual e observar se surgem problemas operacionais antes de realizar alterações ([01:36:36](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.v4205iuqky8b)) ([01:40:20](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.7z953il9wwrd)).

-----

**Divisão de Tarefas e Atribuição de Desenvolvimento**: Renan Santos organiza a distribuição de tarefas na planilha, definindo que Gustavo Bertolino ficará responsável pela tarefa de edição de dados de renda no backoffice, enquanto Mateus Alcova assumirá outras duas tarefas associadas ([01:41:05](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.x9h718iefdy0)) ([01:42:29](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.h7tpt2u06xta)), deixando pendentes as análises que dependem de validação com o time de crédito ([01:41:55](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.p3z3pvx4e00j)).

-----

**Regras de Validação e Preenchimento de Dados Profissionais e Renda**: Renan Santos detalha os requisitos para a inclusão de campos de dados profissionais (renda mensal, situação profissional e detalhamento da atividade) no modal de edição do backoffice. O detalhamento da atividade profissional torna-se de preenchimento obrigatório condicional à seleção de uma situação profissional instável ([01:44:25](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.a2m44lu8feg6)).

-----

**Emissão Seletiva de Steps baseada em Alterações no Front-End e BFF**: Vinicius Rodrigues, Renan Santos e Marcelo Rodrigues (Marcelinho) discutem o cuidado necessário no BFF e no front-end para garantir que a emissão de \`steps\` ocorra apenas quando houver alteração efetiva em campos específicos, como e-mail, telefone ou renda ([01:46:03](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.c5tzvv7r2p8m)) ([01:48:04](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.j969gtl98fn3)), evitando disparar eventos redundantes quando campos inalterados forem salvos ([01:46:40](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.r9564ijivhti)) ([01:50:34](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.rjll9mswwonn)).

-----

**Regras de Atualização Profissional e de Renda**: Gustavo Bertolino levantou dúvidas sobre a emissão do step de renda ao alterar a situação profissional, ao que Renan Santos esclareceu que a emissão do step só é necessária se houver alteração no tipo de renda, enquanto mudanças apenas na situação profissional sem alteração de renda estável para instável não exigem step ([01:52:35](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.t78r0brqa0da)). Renan Santos pontuou que qualquer alteração de renda emite o step, regra que será levada para validação junto ao time de crédito ([01:53:19](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.39t5fk3f3y71)).

-----

**Contextualização do Sub-recurso de Análise de Crédito**: Vinicius Rodrigues apresentou o contexto do recurso LAP e do sub-recurso \`cred analisis\`, explicando que este possui status como \`grayzone\`, \`approved\` ou \`rejected\` e armazena os limitadores definidos pela mesa e pelo motor ([01:55:00](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.80va8btt5mon)). Vinicius Rodrigues detalhou que a sobreescrita de limitadores só é permitida enquanto o status estiver em \`grayzone\`, sendo bloqueada após a aprovação ou rejeição ([01:56:26](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.vehtuwqnajhf)).

-----

**Identificação de Reanálises de Crédito e Retentativas**: Vinicius Rodrigues apontou o problema de diferenciar sinais duplicados (retentativas) de novas análises de crédito (refluxo), propondo o uso do \`ANID\` para garantir a idempotência ([01:59:53](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.rf9znlhw1ipp)). Gustavo Bertolino elegeu o \`ANID\` como o melhor candidato para gerenciar essa colisão de identificadores, permitindo rastrear a versão exata da análise de crédito ([02:00:57](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.nqx5mro2ug60)).

-----

**Validação da Premissa de Análise Automática**: Vinicius Rodrigues questionou se a reanálise de crédito sempre passa obrigatoriamente pela análise de crédito automática antes da manual, ao que Marcelo Rodrigues (Marcelinho) confirmou que o recálculo exige refazer o perfil de risco por meio da análise automática ([02:08:29](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.mgvyn4molef0)) ([02:11:32](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.ap1c243wbwjn)). Mateus Alcova sugeriu manter o campo do identificador agnóstico para cenários futuros, mas a dependência do \`ANID\` foi mantida para vincular o sub-recurso ([02:09:34](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.4wp8h3b7d3r)) ([02:12:34](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.wd8lhawykk3s)).

-----

**Restrição de Gravação ao Proposta**: Marcelo Rodrigues (Marcelinho) sugeriu restringir as gravações do \`cred analisis\` exclusivamente para o serviço de proposta para garantir maior confiabilidade e evitar que múltiplos serviços manipulem o estado diretamente ([02:14:45](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.m587kfjnin1z)). Vinicius Rodrigues ponderou sobre a semântica dos endpoints, avaliando se seria necessário criar um endpoint de reabertura específico ou reutilizar a estrutura existente ([02:15:41](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.ltzleut9v9zj)) ([02:17:27](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.grqxzqs3clxm)).

-----

**Decisão sobre Tratamento de Duplicidade no Aplicativo**: Marcelo Rodrigues (Marcelinho) argumentou que criar um endpoint de reabertura transfere complexidade desnecessária para o consumidor, sugerindo que a validação do \`ANID\` ocorra diretamente no aplicativo principal ([02:21:31](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.w2k5ld6pf966)). Vinicius Rodrigues e Gustavo Bertolino concordaram que o aplicativo principal deve rejeitar requisições POST enviadas com um \`ANID\` já gravado e processado ([02:22:15](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.hesv20kvduk)).

-----

**Definição do Código de Status HTTP para Conflitos**: Vinicius Rodrigues propôs o lançamento de uma exceção com o código HTTP \`409\` para requisições com \`ANID\` duplicado ou em conflito de estado, o que foi endossado por Mateus Alcova e Marcelo Rodrigues (Marcelinho) como a abordagem correta para tratar eventos aleatórios ou duplicados ([02:23:07](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.z6l1maexgnft)).

-----

**Consulta ao Guia de Estilo de API**: Vinicius Rodrigues buscou na documentação interna da arquitetura o Style Guide para verificar as diretrizes de nomenclatura e o uso adequado de métodos HTTP como POST, PUT e PATCH ([02:24:50](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.6fm3xvv5yah8)). Vinicius Rodrigues leu as especificações de protocolos HTTP na documentação para avaliar se o método POST atende ao cenário de criação e atualização parcial ([02:27:20](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.oruro9w62qi5)).

-----

**Conclusão sobre a Utilização do Método POST**: Vinicius Rodrigues, Mateus Alcova, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino avaliaram as restrições teóricas entre POST e PATCH para o sub-recurso ([02:28:35](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.v82ghvveskyx)). Diante da ausência de restrições rígidas no guia de estilo da arquitetura que invalidassem o uso, Vinicius Rodrigues encerrou a discussão definindo que a equipe seguirá utilizando o método POST para prosseguir com o fluxo de renda ([02:31:43](https://docs.google.com/document/d/14BR8yEV1lFAwQd76vctRDiHzZWflDL6yKhwdDW_ebYo/edit?ouid=108913238464406425154#heading=h.riyg2vc7wygi)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=aOLVXg--bCvIshq2TAjKDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 24, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** Vamos lá. Não sei se o Renan vai atrasar. Vamos puxando o bord aí.

**Renan Santos:** Yeah.

**Ronaldo Dias:** Bora.

**Tatiana Nogueira:** Ah, chegou.

**Ronaldo Dias:** Chegou.

**Tatiana Nogueira:** Só invoquei

**Vinicius Rodrigues:** Alguém consegue consegue puxar,

**Ronaldo Dias:** Quem consegue?

**Vinicius Rodrigues:** por favor?

**Tatiana Nogueira:** a que Marcelinho Mariana,

**Marcelo Rodrigues (Marcelinho):** Posso puxar?

**Renan Santos:** Bom dia, galera.

**Ronaldo Dias:** Bom dia, Tatiana.

**Renan Santos:** Bem-vindos aí,

**Tatiana Nogueira:** bom dia.

**Vinicius Rodrigues:** Bom dia,

**Tatiana Nogueira:** Tatiana.

**Renan Santos:** Mateus.

**Mateus Alcova:** Bom dia,

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** mano.

**Marcelo Rodrigues (Marcelinho):** aqui. Eh, bom, tem algumas tesques aqui do Luiz, eu não sei se eh como que ficou aqui, Vinicius. Tem aqui são as de tem umas de endereço e tem uma, tem umas de garantidor ainda.

**Vinicius Rodrigues:** garantidor.

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** A de endereço dele tá pronta, só tá a só precisa aguardar eu subir o o workflow pra produção. Então já abriu o PR agora pela manhã, eu vi que tu aprovou, Marcelinho. Então primeiro a gente habilita o orquestrador e aí quando assim que a gente entender que tá na hora, a gente habilita o front e aí então a gente já teria edição de residência em produção, tá?

  
  

### **00:01:22**

  

**Vinicius Rodrigues:** Então dá para fazer isso ainda pela manhã. As as de orquestrador, cara, eu não revisei porque eu eu diminui a prioridade. Eu tô tentando resolver esses esses blocos aí e aí quando tiver um tempinho dou uma olhadinha ali em como ficou o front de garantidor.

**Gustavo Bertolino:** O front é controlado por flag.

**Vinicius Rodrigues:** O do qual front do Ah,

**Marcelo Rodrigues (Marcelinho):** Pront, eu acho.

**Ronaldo Dias:** É, nesse caso,

**Vinicius Rodrigues:** é o de residência.

**Ronaldo Dias:** é

**Vinicius Rodrigues:** Se quando subir tá valendo.

**Gustavo Bertolino:** Ah, quando subiu o front. P

**Vinicius Rodrigues:** É isso.

**Ronaldo Dias:** do garantidor, pessoal, se vocês quiserem mudar para onde, porque não é prioridade, tá?

**Marcelo Rodrigues (Marcelinho):** Acho melhor.

**Ronaldo Dias:** Acho que até importante ali pro Mateus, pro pro Gustavo tapar. Eh, eu sei que a gente falou muito de do garantidor e tudo mais. você sairam, tava no corre da nada do garantidor, mas a gente tá vendo mais o impacto da edição de dados eh do que do garantidor. Então, pensando em estratégia de rollout, é melhor eu ter a edição de dados e uma conversão equivalente pro público que eu já atendo, do que trazer um novo público que vai cair também por essas questões que a gente já tem do público geral.

  
  

### **00:02:36**

  

**Ronaldo Dias:** Então, a gente deu uma reorganizada aqui pós saída de férias de vocês para botar uma energia maior no na edição de dados ao invés do garantidor, tá? Acho que o Renan até colocou ontem algumas comigo, a gente colocou flegado e botou em on, então acho que essas essas acho que a gente flegou, né? Ou não, não tá em code review.

**Marcelo Rodrigues (Marcelinho):** Então essa tá pregada, mas Tem de review, mas ela é edição de endereço, ó, do titular.

**Ronaldo Dias:** Ah, do titular normal,

**Renan Santos:** É, o que for edição não tem aí a gente revisa, tá? que for garantidor,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Essa isso.

**Marcelo Rodrigues (Marcelinho):** precisa revisão.

**Vinicius Rodrigues:** Essa é o que é o que tá aguardando eu mandar o workflow para produção.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** Ah, só faltou remover a flag,

**Renan Santos:** mas eu vou eu vou morrer os outros dois aqui.

**Marcelo Rodrigues (Marcelinho):** então vou tirar, né?

**Renan Santos:** No.

**Marcelo Rodrigues (Marcelinho):** Eh, cadê?

**Ronaldo Dias:** Remove flex.

**Marcelo Rodrigues (Marcelinho):** Não tem tudo isso boa.

**Ronaldo Dias:** Segunda opção.

**Marcelo Rodrigues (Marcelinho):** Fechou.

  
  

### **00:03:30**

  

**Marcelo Rodrigues (Marcelinho):** Então esse aqui eu vou colocar redit to prod. Beleza? Aí depois move.

**Ronaldo Dias:** О.

**Marcelo Rodrigues (Marcelinho):** Boa. Vamos lá.

**Renan Santos:** Já movi para as outras as aqui. Só legar aqui.

**Marcelo Rodrigues (Marcelinho):** Maria.

**Mariana Munari:** Bom dia. Eu tô seguindo com o desenvolvimento da tarefa que tá ali em desenvolvimento, né, na coluna de desenvolvimento, troca de placa do que tá em garantia. Eu tô fazendo os testes, na verdade, para finalizar e passar paraa frente para vocês. Aí é mais a parte do fronte, tá? Só para lembrar.

**Marcelo Rodrigues (Marcelinho):** Boa. Esse aqui, Mariana, eh, você consegue colocar um if staging?

**Mariana Munari:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Já tá subindo assim.

**Mariana Munari:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Mariana Munari:** tá seguindo o padrão das outras que o Luiz criou.

**Ronaldo Dias:** não precisa não precisa represar o código nesse caso, né?

**Mariana Munari:** Aham.

**Marcelo Rodrigues (Marcelinho):** Boa. Muito bom, Mate, que que você fez aí, Mate?

  
  

### **00:04:32**

  

**Mateus Alcova:** Não fiz nada,

**Ronaldo Dias:** Curtiu as férias.

**Mateus Alcova:** curti as feras. Muito bom.

**Marcelo Rodrigues (Marcelinho):** Eita, nova estrutura. Não sei o que que tem aqui em um hold precisa ver com ele. Ah,

**Gustavo Bertolino:** É isso.

**Marcelo Rodrigues (Marcelinho):** perão, uma migração perto B2.

**Gustavo Bertolino:** Isso aí era questão da person, né,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Gustavo Bertolino:** que foi superiorizada.

**Vinicius Rodrigues:** Boa. Eh, então, residência, eh, já vou fazer o MED do PR e aí na sequência faço o M do Fronte. E em desenvolvimento temos renda. Renda. Eh, ontem a gente combinou o jogo ali de como vai ficar o desenho, como ficou o desenho final da do edição de renda. No fim a gente nem vai nem eu tô adicionando a descrição aí ainda, tá? Eh, da Spike, mas eh no fim nem ficou bem uma edição, né? Porque é mais um refluxo que o que o analista vai fazer ali na análise de renda. E esse e esse refluxo com motivo específico que vai ter um resolution type interno, vai entregar uma uma ação interna nossa aqui, que é passar pela C, passar pela pela mesa e abrir um e abrir a tesque de a tesque de escolha de oferta como refluxo.

  
  

### **00:05:56**

  

**Vinicius Rodrigues:** Eh, aí só tô tratando um detalhe aqui que é o seguinte, pra mesa poder a gente adicionou lá na na LAP aquele subcurso credit análisis que aí que que ele tem os status de GRON e approved e é ele que controla, é ele que guarda ali quais são os limites definidos pela política e os limites definidos pela mesa. Eh, ele tem uma trava em que depois que ele tá aprovado, na teoria não tem não, hoje a gente não tinha reanálise, correto? Tipo, não tinha que não tem eh não tem como você sobrescrever os limitadores depois que já tá aprovado. Agora, então agora que a gente vai ter uma reanálise de crédito e esse lead pode passar pela mesa de novo, a gente tem que eh editar essa regra para meio que reabrir a análise de crédito, meio que reabrir esse subcurso. Daí eu só tô tentando ajustar aqui para para pensar na melhor forma de fazer esse reopen, tá? Porque do ponto eh na LAP é fácil fazer isso. Só tô pensando no lado do Lucation Proposal, porque no proposal ele ele vai receber um sinalzinho de que a análise de crédito foi aprovada, mas ele ele não ele tem que saber diferenciar se é uma análise de crédito padrão do fluxo padrão ou é uma reanálise de crédito.

  
  

### **00:07:16**

  

**Vinicius Rodrigues:** Então, é esse esse ponto que eu tô tentando refinar melhor para fazer essa essa reabertura da análise de crédito na Lap. E por que isso? Porque se eu se eu se eu recebo um um segundo approvou um segundo GRON, eu tenho que ter eu tenho que saber diferenciar se aquilo é uma reanálise ou se aquilo é um sinal replicado de uma de uma única análise. Então, eu tenho que saber diferenciar todos os cenários, sabe? Eh, então tô tentando refinar isso melhor pra gente garantir uma consistência aí, tá? Mas não tá fácil. Tô tô brigando com Cláudio aqui pra gente chegar em algum lugar.

**Tatiana Nogueira:** Mas você pensou isso aparecer em algum lugar no portal de operações?

**Vinicius Rodrigues:** Não, não, isso é tudo backend,

**Tatiana Nogueira:** Depende.

**Vinicius Rodrigues:** tudo pro sistema funcionar.

**Tatiana Nogueira:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** A gente pode conversar aí, V qualquer coisa.

**Vinicius Rodrigues:** Beleza, fechou.

**Marcelo Rodrigues (Marcelinho):** Eh, opa, saiu aqui.

**Gustavo Bertolino:** Sì.

**Marcelo Rodrigues (Marcelinho):** Eh, eu coloquei já para review lá, fiz os testes lá na no detalhe lá do Temporal.

  
  

### **00:08:25**

  

**Marcelo Rodrigues (Marcelinho):** Então, tá funcionando. Já fiz replay, puxei replay de produção, rodei, vi que não quebrou nada, tá? Então tá seguro pra gente subir. Só teve alguma questão? Teve um tem só um teste no meio da execução. Aí o pessoal já provou, mas um teste ali no meio bloqueou, tá dando erro. Acho que é um teste flake que tá. Tô tentando reexecutar aqui para ver se ele destrava ali, mas aí eu já posso mergear, tá? Então, a partir de agora, a gente não precisa, a gente não deve mais usar aquele register lá que a gente tinha, a gente vai usar o nativo do tempo, workflow get version, mas aí os Redmi já estão atualizadinho lá. Você mandar pro cloud, ele já vai entender certinho o que é para fazer. E a gente resolve de uma vez por todas aquele problema que a gente falou, né? Eh, do de leads que já estão na esteira não pegarem. Agora eles vão pegar.

  
  

### **00:09:14**

  

**Marcelo Rodrigues (Marcelinho):** Se você colocar lá no trecho que você lê, eh, tá valendo já pro novo lead, tipo para lead que já estavam na esteira, que não chegaram nessa etapa. Eh, tem uma correção de top aqui que eu tô testando, tá? São vários repositórios aqui impactados, então tô testando direitinho, mas já tá redondo, assim, já coletei as evidências. Eu vou pedir review lá pro time já também, tá? Que isso aqui corrige aquele bug de top, de não reconhecer top. Ele assume que é é tipo repetition, né? E aí topap falso, por isso que ele acaba fluindo, né? Isso inclusive é um bug que tá na esteira antiga lá que pode impactar até mais coisas. Eu vou até alertar o time lá de Catelã. Podem ter tops aí sendo reconhecidos erroneamente por causa da indisponibilidade de top. E é isso aí. Eu tô aponhando também essa parte aí de esses discovers aí só nas conversas que a gente tá tendo aí. Mas aí depois terminando eu vou debruçar melhor nesse ponto aqui para ver o que que a gente o que que falta da edição de dados.

  
  

### **00:10:18**

  

**Marcelo Rodrigues (Marcelinho):** Beleza? Acho que agora a pós dele.

**Renan Santos:** Вот,

**Ronaldo Dias:** Eu acho que ponto que a gente poderia tentar ver como a

**Gustavo Bertolino:** Всё.

**Ronaldo Dias:** gente se organiza é como que a gente inclui no circuito agora o Mateus e o Gustavo e contexto e o que dá para paralelizar,

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Ronaldo Dias:** o que dá para dividir de trabalho com eles ali eh dessa frente edição. Eu não sei se dá.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Ronaldo Dias:** É isso. Posso

**Renan Santos:** ontem eu tava com o Ronaldo até desenhando ali o que que a gente tem de edição, tá? Eh, já tinha um pronto aqui, mas eu fiz um com ele pra gente entender o que que tá com quem. Pelo que eu vi aqui, o que a gente tá tocando agora a parte da tarefa de renda, que é a questão do time de creche, atualizar a renda confirmada e marcar como pendência. É o caminho que o Vini trouxe ali, já tá já tá em desenvolvimento com Vini. Eh, a gente tem depois uma alteração de renda na tela da Lap lá, né, na tarefa pelo time comercial.

  
  

### **00:11:21**

  

**Renan Santos:** comercial poder alterar renda. E aí ele difere um pouquinho da parte de cima aqui, porque a gente tem processos a mais para fazer, né? Eu tenho que rodar o renditas de novo em algum ponto eh antes de fazer essa reanálise de crédito, que aí dependendo do resultado do renditas, eu posso ter ou não eh que rodar já de cara análise de crédito, talvez passar por alguma ação manual. Então tem isso aqui que acho que ainda a gente não tá tocando, tá? da parte de rendere aqui, só que eu queria falar da parte de endereço primeiro. Daí, acho que mais aqui com a Mari V e Marcelinho, o que que a gente já fez aqui? Porque a o que eu peguei aqui é que o a tarefa de formalização lá, que é a questão da web de licenciamento, é a Mariana tá fazendo lá. Ela teve um problema, mas ela tava tocando a tesque, né? Então tá jeito

**Ronaldo Dias:** Eh, na verdade, Renan, aqui, eh, depois era bom a gente ver com a Tati aqui.

  
  

### **00:12:12**

  

**Ronaldo Dias:** Nó vai aproveitar a Tati para First Low. está funcionando. O problema é top. Eh, agora eu não sei,

**Renan Santos:** Да.

**Ronaldo Dias:** a gente precisaria ou de um apoio, mas pelo que eu entendi ali, o Zonato acho que se manifestou na trade. Ou fica algo para para NRV.

**Tatiana Nogueira:** não vai ter que fazer. É, não,

**Ronaldo Dias:** Oi.

**Tatiana Nogueira:** eu tinha entendido que ia ficar para NR. Eh,

**Ronaldo Dias:** É.

**Tatiana Nogueira:** se rolar um apoio a de CJ, sei lá, seria ótimo, né? Porque eh para eles para apoiar mais

**Vinicius Rodrigues:** Qual a diferença de Fel para top nesse fluxo de F divergente?

**Tatiana Nogueira:** também não sei.

**Ronaldo Dias:** Ó, o que eu não sei se é exatamente isso, tá? Eu joguei pro Clou analisar porque a simulação que é feita na escolha de proposta funciona quando a gente tá recalculando a oferta ali nos componentes de formalização e de eh de comercial ali que a gente tá fazendo recálculo da oferta, ele tá, pelo que o Cloud falou, duplicando os débitos e aí estoura os limites.

  
  

### **00:13:18**

  

**Ronaldo Dias:** Ele simula de alguma forma um pouco diferente ali e dá essa diferença. É, só que aí o Zonato falou que o buraco é mais embaixo nessa parte aí. Aí não sei se é exatamente isso. É ou se tem alguma outra coisa. Eu acho que tá com asset na versão antiga também, tá?

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** M.

**Ronaldo Dias:** Pode ter relação com isso.

**Vinicius Rodrigues:** ز

**Ronaldo Dias:** Então meio que ficou deu uma travada ali, aí não tem muito claro como que faz para seguir. E aí talvez ou fica a sugestão é eu daria talvez um done aqui para first loa e aí a gente vê como lida com isso para Topap. CN NR puxa quando puder ou CN NR vai conseguir ter um tempo para explicar pra gente o que precisa ser feito e a gente operacionaliza.

**Renan Santos:** Concordo.

**Ronaldo Dias:** Mas às vezes o tempo de deles explicarem o que tem que fazer é o tempo deles fazerem.

**Renan Santos:** É, concordo. Contexto de top é a mais difícil da gente se deba, principalmente para tubos, tá?

  
  

### **00:14:12**

  

**Renan Santos:** E já não tem o contexto tão amplo aqui da da parte de extração.

**Ronaldo Dias:** coisas. É.

**Renan Santos:** Eu acho que eu concordo, tá? Eu deixaria do aqui para Flow e deixa um ponto lá paraRonaldo resolver a sequência do lado deles. Eh, e aí só deixar claro para o time aqui, né, de formalização que quando for top isso processo funciona. Talvez a gente não permitir quando for top em tela,

**Marcelo Rodrigues (Marcelinho):** É, então isso que eu falar,

**Renan Santos:** alguma coisa assim.

**Marcelo Rodrigues (Marcelinho):** acho que um if na tela, né?

**Renan Santos:** É, daí vale só alinhar isso na trad lá.

**Ronaldo Dias:** N.

**Renan Santos:** Se você puder me marcar, Ronaldo, uma hora eu chego lá ou mandar mandar, se você tiver fácil ou mandar no privado ali, eu eu respondo.

**Vinicius Rodrigues:** Bom, e eh é eu posso dar tentar dar uma olhada com mais tempo ali, mas a gente nós top compartilhamos praticamente tudo, toda a estrutura de débito. Eh, eu não sei se se o fato de usar se tiver zero vai diferenciar como a gente precifica e como os débitos influenciam.

  
  

### **00:15:09**

  

**Vinicius Rodrigues:** Será que esse problema já não acontece para for low?

**Renan Santos:** Ó,

**Vinicius Rodrigues:** A gente só não pegou um caso ainda?

**Renan Santos:** não, não sei se é isso, tá? Eu chutei que é asset aqui porque o nosso processo de alterar o o license

**Vinicius Rodrigues:** Sim, sim,

**Renan Santos:** plate bate no end point específico de asset que não existe na outra versão,

**Vinicius Rodrigues:** é,

**Renan Santos:** na versão que eles têm.

**Vinicius Rodrigues:** mas é muito parecido. É, é só, é só mudança de estrutura, tá?

**Renan Santos:** Boa,

**Vinicius Rodrigues:** Mas na é bem parecido da é a mesma

**Renan Santos:** mas daria na mesma. Eu poderia alterar o F lá, reprficar e ele funcionaria automático.

**Vinicius Rodrigues:** coisa na na é olhando de fora é a mesma coisa. O que muda é o que muda mesmo é só a estrutura de acet, mas como a gente precifica todo o resto deveria ser igual.

**Renan Santos:** É, eu deixaria de lado ainda,

**Vinicius Rodrigues:** Eu tô não.

**Renan Santos:** min, só paraa gente poder focar em Foa,

**Ronaldo Dias:** Eh, Ja.

**Renan Santos:** porque a gente tem um prazo mais curto aqui.

  
  

### **00:15:51**

  

**Vinicius Rodrigues:** Sim. Não, com certeza. É só é só ficar claro que talvez esse problema aconteça para for low. A gente só não pegou, tá? É porque apareceu mais cara de top mesmo.

**Renan Santos:** Beleza.

**Vinicius Rodrigues:** E por que,

**Renan Santos:** Aí só

**Vinicius Rodrigues:** desculpa, eu só ia falar porque por que isso, tá, Renan? Porque eh teoricamente topup já deveria estar com a UF certa, né? O que que tá acontecendo? É porque o endereço tá vindo vazio, porque em nenhum momento a gente tá a gente faz esse preenchimento automático. Eh, first low, o endereço já tá preenchido, então boa. Então, só vai precisar atualizar endereço quando for de fato o f divergente. Top. tá aparecendo alguns casos porque o endereço tá vazio, eles têm que preencher. É quando tenta preencher que dá ruim. Então, eh, é bom a gente ficar ficar de olho aí para não de tá prficando errado ou tá ou a gente só não tá enxergando problemas de ftila, não tá?

**Renan Santos:** Pô, eu até tirar uma dúvida sobre a precificação, né?

  
  

### **00:16:44**

  

**Renan Santos:** Porque beleza, edital já funciona, a gente já roda uma precificação, mas hoje quando dá erro na tarefa de formalização, o time não consegue atuar, né?

**Vinicius Rodrigues:** Não, não à toa.

**Renan Santos:** E e eles, será que eles estão conseguindo ir fazer aquele esquema de voltar pro comercial, pro comercial, falar com o cliente para poder escolher uma oferta, alguma coisa do tipo?

**Vinicius Rodrigues:** Então, pois é. É, lembrando que que formalização não atua em F divergente, tá? Formalização atua em UF errada. O F o F diferente do birô.

**Renan Santos:** Isso, isso,

**Vinicius Rodrigues:** Eh, aí nesse caso geralmente a a chance de dar certo é maior. É por isso que são, talvez são poucos casos que eles estão precisando fazer refluxo para comercial ou estão dando fallback pr pra esteira antiga.

**Renan Santos:** tá? Depois a gente entende, tá, com eles lá se tá funcionando bem esse processo do F errado, querendo mudar os nomes lá mesmo, porque divergente tá estranho falar divergente para as duas coisas. O FIR correto.

**Tatiana Nogueira:** Eu entendi que não tá funcionando, né? Que é o que precisa ajustar.

  
  

### **00:17:47**

  

**Renan Santos:** É, aí tem que ver se é o que a Mariana fez já resolve. Eu acho que não ainda, né? Porque não tem, se não se não colar automático, não tem o que fazer lá na mão. Formalização não não escolhe oferta.

**Vinicius Rodrigues:** É o que eu lembro que a Tatiana tinha comentado era que era fallback, tá?

**Renan Santos:** Tá,

**Vinicius Rodrigues:** Agora que é eles estão podem,

**Renan Santos:** mas eles podem resolver com comercial, tá? Acho que é mais questão de alinhamento deles fechou.

**Vinicius Rodrigues:** podem sim. Uhum.

**Renan Santos:** Então aqui só fica esse ponto aberto. Aí a gente tem a questão deitar o endereço do veículo, que é o que é o o time comercial pode editar na tarefa comercial. Esse eu coloquei aqui porque a gente, eu falei com o Vini, acho que ontem ali, né, no das conversas que a gente fez, a gente comentou que lá precisa reprficar também. a gente não tá fazendo, né, quando faz a alteração do endereço do veículo.

**Vinicius Rodrigues:** Acho que pera aí, o primeiro ali, tá?

  
  

### **00:18:38**

  

**Vinicius Rodrigues:** Pera aí. A tarefa de formalização não não tem ninguém atuando. Tarefa de formalização já já funciona como tá hoje. Se CJ2 tá tocando, tá tocando na tarefa de comercial, só para ficar claro aí.

**Ronaldo Dias:** É a conta comercial.

**Vinicius Rodrigues:** Tá

**Renan Santos:** Ah,

**Ronaldo Dias:** É,

**Renan Santos:** tá.

**Ronaldo Dias:** tá certo.

**Renan Santos:** Então é o contrário ali. Pera aí, deixa eu voltar aqui.

**Vinicius Rodrigues:** isso. Boa. É isso aí. Boa. Agora foi.

**Renan Santos:** Tá isso aqui.

**Vinicius Rodrigues:** Então isso,

**Renan Santos:** Então ninguém tá fazendo.

**Vinicius Rodrigues:** isso, isso aí tá doing. Já tem já tem desde quando a gente mandou, tá? já funciona. Quando dá especificação, eles fazback, eles fazem fallback. Esse esse esse é o esse é o processo.

**Renan Santos:** Esse aqui é Dor.

**Ronaldo Dias:** Ah, não, não, não. Pera aí que acho que a gente a gente misturou no nomes, tá? O que tá ali como tarefa comercial e de edição da UEF de licenciamento eh é a tarefa de contato comercial.

  
  

### **00:19:26**

  

**Ronaldo Dias:** É que o que tá embaixo como tarefa comercial é aquela edição a qualquer momento, no visualizador de proposta. Eu acho que é isso.

**Renan Santos:** Hum.

**Vinicius Rodrigues:** M.

**Renan Santos:** Putz. Deixa, deixa eu pegar exemplos então aqui para ficar mais claro, porque acho que não é,

**Ronaldo Dias:** É porque a gente tem, tá,

**Renan Santos:** né?

**Ronaldo Dias:** tá com três edições volas. Tinha essa de CJ Tools,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** que eu acho que ele não precisa estar no nosso controle aqui, talvez dá pra gente tirar de CJ toos.

**Renan Santos:** Так.

**Ronaldo Dias:** E a gente tem edição de endereço pelo time de formalização e edição de endereço a na no visualizador de propostas que qualquer um pode fazer. Acho que são essas duas edições que existem

**Vinicius Rodrigues:** Edição. Pera aí. Endereço da da garantia ou endereço da pessoa? Eh, eh,

**Ronaldo Dias:** da pessoa.

**Vinicius Rodrigues:** ah, a pessoa edição de dados.

**Ronaldo Dias:** Isso

**Vinicius Rodrigues:** Endereço nem entrou na nem tá entrando aqui na na iniciativa de adição de dados, né?

  
  

### **00:20:12**

  

**Vinicius Rodrigues:** Ah, de garantia, perdão.

**Renan Santos:** Ó,

**Ronaldo Dias:** é de garantia tem esse fluxo via contato comercial e tudo mais lá eles conseguem editar,

**Renan Santos:** tarefa de tarefa

**Vinicius Rodrigues:** Hã.

**Ronaldo Dias:** né?

**Renan Santos:** de formalização. Então, a gente tem aqui o, cadê o É isso aqui,

**Ronaldo Dias:** Eh, edição de dados.

**Renan Santos:** ó. Ah, tá os dois aqui,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** tá? É que eu não lembrava desse endereço necessá.

**Ronaldo Dias:** Não, isso é, isso é novo. Isso foi a Na que colocou, tá? Não é esse é o que a Na tava mexendo, tá? Ela não mexeu, ex, ela só adicionou esse bloco aí, mas a mexida foi na tarefa de contato comercial para recalcular a oferta quando o consultor muda lá. O que a gente tá falando agora do escopo aqui, de edição de dados é o que tá na na aba de edição de dados pessoais. é o que tá aqui e o que é, não necessariamente acho que é nessa tarefa,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Ronaldo Dias:** mas é o que tá aqui e o que tá na no visualizador de proposta.

  
  

### **00:21:03**

  

**Renan Santos:** Tá? Então a gente tem aqui, quando eu troco o f de licenciamento, eu faço um recálculo automático nessa tarefa de formalização.

**Ronaldo Dias:** Isso já faz.

**Renan Santos:** A gente já faça,

**Vinicius Rodrigues:** Já faço isso.

**Renan Santos:** quando ele dá erro,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** ele dá erro, eles não conseguem reprficar aqui.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Aí é um processo deles lá de voltar pro comercial e o o que vai gerar essa atividade de rendimento comercial aqui. Nessa atividade eles conseguem alterar ah na verdade não é aqui, né? É que é que eh de novo problemas que a gente tem em histórico, né?

**Vinicius Rodrigues:** Sim.

**Renan Santos:** com essa atividade aberta, o fato dessa atividade estar aberta permite que eles alterem a oferta, se eu não me engano, lá na tela de resumo.

**Ronaldo Dias:** Dá para alterar. Então eles conseguem alterar o endereço, salvar, ir lá na calculadora e editar a proposta e escolher uma nova.

**Renan Santos:** Isso, só que por algum motivo esse aqui não tem condições disponíveis entre ele. Ah, aqui na tarefa, né?

  
  

### **00:21:53**

  

**Renan Santos:** Acho que ficava sempre aberto. É, boa, lembrei. Só que esse elite com bug aqui, tá? Mas a lógica é essa aqui, ó. Eu consigo vir aqui na eles conseguem vir quando, quando é aquele problema lá de só de recálculo de oferta, eles nessa tarefa de comercial não precisa alterar o endereço em nada, eles só precisam vir na tarefa de escolha da proposta e escolha uma proporcional e salvar.

**Vinicius Rodrigues:** M.

**Renan Santos:** Então, se der erro lá, eles conseguem resolver de forma operacional. É um caminho longo, ruim, meio confuso, mas funciona. Eles não precisam eh descartar o lead para fazer fallback, tá? Eles conseguem fazer o recálculo aqui. E o comercial, caso ele não tenha uma oferta oferta, não ter oferta disponível, é pouco provável, não é impossível, mas é pouco provável que aconteça. Eh, aí ele consegue baixar o valor, ele alinha com o cliente, tá? Se ele tiver que reduzir o valor, alguma coisa do tipo, mas eles conseguem fazer. Aí tem a questão que acho que é o que o Ronaldo falou que a N tá fazendo então que é quando alterar esse endereço aqui, que é o endereço do da da da de asset lá, né, do veículo, que aqui sim é o caso de o f divergente.

  
  

### **00:23:03**

  

**Renan Santos:** É isso, né, esse aqui é o f divergente real, né,

**Ronaldo Dias:** Isso.

**Renan Santos:** que eu preciso que eu quero trocar de endereço, né, tá num tá num endereço, eu quero trocar para outro aqui. Tem que fazer o recalcul. É isso que a tá fazendo lá. É isso.

**Ronaldo Dias:** Isso ela já fez.

**Renan Santos:** Já tá isso.

**Ronaldo Dias:** Então,

**Renan Santos:** Tá.

**Ronaldo Dias:** qual que é o processo, né? Ela vai, o, o consultor vai atualizar o endereço aqui no momento de completar a tarefa de contato

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** comercial, existe um gateway que recalcula sempre a oferta.

**Renan Santos:** Tá,

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** Então é isso,

**Renan Santos:** o problema de top tá aqui então,

**Ronaldo Dias:** tá aí,

**Vinicius Rodrigues:** Tá aí.

**Renan Santos:** cara.

**Ronaldo Dias:** mas acontece também no outro,

**Renan Santos:** Não,

**Ronaldo Dias:** tá? É o mesmo comportamento, porque ela replicou exatamente o mesmo dos dois. Então, nem no outro lá,

**Renan Santos:** mas esses entendi.

**Ronaldo Dias:** nem nesse aqui, ele recalcula, ele dá erro e eles não conseguem mudar.

  
  

### **00:23:43**

  

**Renan Santos:** Mas o o outro é o campo de state lá, né, que existe nas duas nas duas asset, nas duas versões de Isso aqui a gente só adicionou na versão nova de na versão que Topap usa teoricamente nem tem esses campos de endereço aqui, né? M.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Tem já tinha não.

**Renan Santos:** Eu tinha antes.

**Vinicius Rodrigues:** É, não tinha não tinha na versão V1.

**Renan Santos:** Ah, tá.

**Vinicius Rodrigues:** Aí que a gente precisa adicionar isso.

**Renan Santos:** Então, em teoria eles também podem fazer, pode alterar lá,

**Vinicius Rodrigues:** Já faz.

**Renan Santos:** usar isso que

**Vinicius Rodrigues:** Aham. O problema é só na hora de precificar, que é o que o Ronaldo comentou, né? Na hora de que você vai concluir a tarefa de comercial que é que tenta reprficar aí aí quebra e dá ruim.

**Renan Santos:** boa. Fechou. Aí tem um outro item aqui que é a edição de endereço mesmo, que a XD não é do veículo, né?

**Vinicius Rodrigues:** Isso aí dá da pessoa que é isso que eu tô trabalhando agora que a gente já tá final já

  
  

### **00:24:28**

  

**Renan Santos:** Pô, esse aqui tá doido.

**Vinicius Rodrigues:** finalizou isso.

**Renan Santos:** Esse é o que tá para subir já. Desculpa.

**Vinicius Rodrigues:** Isso aí.

**Renan Santos:** Fechou. Então, eh, resumindo aqui, esse tadone para first low, o que a tava fazendo. Isso aqui tá também porque a gente não tem nada para mudar, né? Não tem nada previsto para alterar ali, que é aquele da tarefa de formalização. Eh, esse aqui tá doim, mas tá quase finalizando. E aí, na sequência a gente tá com tarefa de renda. O que que viria depois? E daí o que agora voltando uma pergunta do Ronaldo lá, né, pra gente colocar o Gustavo e o Mateus no jogo. Aí a gente tem a questão da alteração na LAP do time comercial, que eu até tenho uma dúvida aqui, tá, eh, o edição de endereço a gente colocou lá,

**Ronaldo Dias:** M.

**Renan Santos:** deixa eu voltar aqui que acho que aí não sei se o o Gustavo e o e o Mateus pegaram, que é aqui, né, a gente passa a ter um campo de editar.

  
  

### **00:25:25**

  

**Renan Santos:** Ah, esse aqui não tô podendo digitar é um outro lead aqui. Mas enfim, o a gente passa a poder editar os dados aqui de dados pessoais, onde a gente tá colocando

**Vinicius Rodrigues:** Residência isso.

**Renan Santos:** é onde a gente tá considerando ali ali que vai entrar residência, né? Onde a gente tá considerando alterar renda vai ficar aqui também, que é esses dados profissionais.

**Vinicius Rodrigues:** A a gente ainda não chegou lá, né?

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** A gente só é o eh isso,

**Ronaldo Dias:** a gente tá fazendo o que tá no decisões assistidas, que eles já tem um campo de renda lá, que é a renda confirmada na análise de renda.

**Vinicius Rodrigues:** isso. Perfeito.

**Renan Santos:** Aí o próximo passo é permitir editar esses dados profissionais também aqui, né? É, é que putz,

**Vinicius Rodrigues:** Dos.

**Renan Santos:** é que eu peguei um leite,

**Vinicius Rodrigues:** Isso seria é não,

**Renan Santos:** peguei um leite ruim,

**Vinicius Rodrigues:** mas é isso mesmo.

**Renan Santos:** cara.

**Vinicius Rodrigues:** É onde tá a renda informada, né? comercial vai poder alterar a renda informada.

  
  

### **00:26:16**

  

**Ronaldo Dias:** Eh

**Renan Santos:** Deixa eu pegar um lead meu que eu trader ontem. Aí eu consigo editar as coisas aqui para ficar mais claro.

**Mateus Alcova:** E e a ao salvar a renda informada precisa reprocessar algo.

**Vinicius Rodrigues:** Aí vai ter repressar toda a cadeia de análise de crédito.

**Mateus Alcova:** Toda a cadeia.

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** Entendi.

**Vinicius Rodrigues:** mas aí que que eu aí que que minha proposta, Renan, eu acho que não vale não vale a pena paralelizar isso agora até a gente eh finalizar, não não eh até a gente entender, fechar o escopo ali da análise da da edição de análise de renda da da edição de renda na análise de renda. porque a gente ainda tá entendendo como reabrir a análise de crédito, como reprocessar. Eh,

**Renan Santos:** É que eu acho que são

**Vinicius Rodrigues:** depois que a gente fechar iso Pô, aí dá aí dá para partir para esse para esse próximo ponto aí que aí vai ser bem mais

**Renan Santos:** É que eu acho que tem duas coisas aqui do a gente vai ter aqui,

**Vinicius Rodrigues:** simples.

  
  

### **00:27:06**

  

**Vinicius Rodrigues:** Vai ser vai ter

**Renan Santos:** tem duas coisas para fazer nessa. Tem três, na verdade. Deixa eu tirar aqui. A gente tem a edição em si, são dos dados no backs. Isso aqui a gente já pode fazer, certo?

**Vinicius Rodrigues:** Ah, tá. O frontend, sim.

**Renan Santos:** Front é que é front, né? Porque a person já permite editar. Seria só o front que tem no campo ali e permitir a edição.

**Vinicius Rodrigues:** É, é, é, é para emitir edição e emitir o sinalzinho que foi editado pro orquestrador poder

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** consumir steps.

**Marcelo Rodrigues (Marcelinho):** Step e travar na para depois ir no customer,

**Renan Santos:** Boa. Aí

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** A regrinha de quando deve habilitar a predição,

**Renan Santos:** fechou.

**Vinicius Rodrigues:** né?

**Renan Santos:** Edição de dados do MCOF e regra de Cust para resumir. Esse daria para fazer. Aí a gente tem um outro ponto adicional aqui que eu acho que vai ser spike ainda pra gente definir, tá?

  
  

### **00:27:54**

  

**Renan Santos:** Que é qual que é o ponto? Quando eu tô na tarefa de renda e eu altero, é o que o Vini comentou, a gente não tá fazendo uma medição de dados, tô fazendo um refluxo, porque eu tô alterando a a renda do cliente lá. Ali ele falou que tem 10.000, ele, na verdade, tem oito. Confirmado. Tô alterando essa renda e eu vou reprficar por causa disso. A gente tá tratando como refluxo, como pendência, né? Eh, nesse caso aqui de alteração de renda na Lap,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** eu tô falando que é o time comercial conversando com o cliente, o cliente falou: "Ah, eu tenho mais renda ou enfim, por algum outro motivo eles que alterar renda na lap". Quando ele fizer essa alteração, eu tenho um outro ponto aqui que lá na tarefa inicial não precisa, que talvez eu preciso colocar aqui, que é essa validar essa renda que é o renditas. Hoje na este antiga, sempre altero renda, eu rodo renditas e ele me diz se é isento ou não é isento. Aqui talvez a gente tem que ser um pouco mais eh seja um pouco mais complexo.

  
  

### **00:28:47**

  

**Renan Santos:** Eu altero a renda, rodo renditas. Se o cliente for isento no renditas, eu não preciso pedir comprovante para ele,

**Vinicius Rodrigues:** S

**Renan Santos:** só que eu ainda preciso reprficar. Então eu teria um caminho de valida a renda e faz eh se é que aqui vai ser vendido assim no no na na nas sadelas aqui, tá? Mas eu valido a renda, rodo renditas, aí eu vou para um se isento eh faz a análise de crédito. Só que se não exento, eu tenho dois possíveis caminhos aqui. Eu posso fazer a reanálise de crédito e obrigatoriamente pedir esse documento de comprovante depois pro cliente, eh, porque ele ele não é isento. Eu tô alterando a refazendo oferta. Eu já sei que ele não é isento, ele vai ter que me mandar um comprovante. Então obrigatoriamente ele vai cair para uma análise manual de novo. Então eu posso ou fazer, deixa eu colocar aqui, pera aí que a gata tá na minha mão que não possível. A gente tem aqui, ó, se não exento, a opção seria fase análise de crédito e depois pede comprobante ou o contrário.

  
  

### **00:29:57**

  

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Primeiro,

**Vinicius Rodrigues:** M.

**Renan Santos:** eu peço comprovante. Na verdade aqui nem é primeiro peço comprovante, eu peço comprovante. Peço comprovante que é basicamente a análise, a tarefa de rendso.

**Gustavo Bertolino:** É, vai acionar todo o sub o subworkflow de de comprovação de renda, né?

**Renan Santos:** Qual que é o risco que eu tenho nesse aqui, nessa opção dois? Se eu jogo lá paraa tarefa de renda e eu não aqui eu tô considerando, ah, vou colocar uma opção dois e três aqui, tá? Só para ficar mais claro. A opção dois é fazem reanálises obrigatoriamente. Peço o comprovante, depois de aprovado ou qualquer que seja resultado, eu faço rená de crédito de forma forçada. Aí aqui eu tenho dois problemas. Nessa primeira aqui, eu não vou fazer a análise de crédito. Eu já sei que eu preciso fazer, mas eu não vou fazer. Porque a tarefa de renda teoricamente vai penciar e aí já vai ser feito, porque aqui a gente já vai fazer, né, na tarefa de renda a gente vai fazer toda a reanálise.

  
  

### **00:31:00**

  

**Renan Santos:** Só que eu corro o risco deles aprovarem a a tarefa. Se eles aprovarem a tarefa, ela vai ser reanálise. Então tá errado. Nesse de baixo, eu corro o risco de fazer de forma duplicada. Se eu sempre rodar reanálise, eu corro o risco de vai pro pra tarefa de renda, tarefa de renda pencia, roda uma reanálise e meu workflow tá considerando que vai rodar uma reanálise de novo. Aí não sei, talvez dê para fazer um esquema aqui para ele saber, né, se rodou ou não, para não rodar duas vezes, enfim. Mas o o problema tá nesse aqui, tá? Quando é isento é tranquilo, a gente já sabe o que fazer. O essas duas opções aqui de baixo que são mais problemáticas. Então eu colocaria uma tarefa agora para essa parte de edição que já tá mais ou menos certo, é editar aqueles campos ali que a gente tem disponíveis. Só tem que acertar quais campos a gente vai permitir editar, porque aqui a gente tá falando de renda mensal, ocupação, situação profissional e esse detalhe da atividade, tá?

  
  

### **00:31:55**

  

**Renan Santos:** Ocupação a gente já não usa para nada hoje, então não precisaria deixar editável. A gente não consome esse esse W. E detalhes da atividade profissional não tem por editar aqui, tá? É uma coisa que o cliente informa. Até poderia ficar editável, mas ele não faz diferença, tá? Ele só é usado para renda instável. O problema então vai estar no campo de renda, que é o a pessoa pode reduzir ou aumentar aqui, né? Tem que rodar o renditas. E tem um segundo problema aqui, tá?

**Gustavo Bertolino:** Não,

**Renan Santos:** que é situação profissional. Se eu não alterar renda e alterar a situação profissional e essa situação profissional mudar de renda estável para instável, eh,

**Gustavo Bertolino:** reanálise de crédito também.

**Renan Santos:** tem que rodar uma reanálise de crédito de novo,

**Gustavo Bertolino:** Так.

**Renan Santos:** porque muda o perfil do do lead ali. Então, e só que aqui não é aqui não tem reprecificação, mas tem reanálise. Então, o caminho é o mesmo, a alteração é a mesma aqui, né? Mas eh eles são ele tem uma regrinha adicional, né?

  
  

### **00:32:52**

  

**Renan Santos:** Você mudar de CLT para aposentado não faz diferença porque os dois são estáveis. Você mudar de CT para autônomo. ser instável. Mesma coisa o contrário. Se ele tá autônomo e eu coloco CLT, ele ele também pode rodar de novo. Ele tem que rodar de novo a reanálise de crédito porque o pode ser, enfim, pode ser que saia um resultado diferente ali, tá? Então os dois campos que importam aqui é renda mensal, situação profissional e esse detalhe da atividade é OK,

**Vinicius Rodrigues:** Yeah.

**Renan Santos:** porque se eu troco ele de renda estável para instável, esse campo deveria passar a ser obrigatório, tá? Detalhe da atividade profissional, ele é obrigatório quando a profissão aqui é instável. Essa é a regra atual também. Então esse aqui é o escopo da primeira tarefa. Permite quando editar esses esses três campos editáveis, quando a gente tá renda ou situação profissional, dependendo da da mudança de situação profissional, tem que tá ter esse sinal aí de que precisa fazer alteração. Eh, e as permissões, né? Só pode editar quando ainda não passou por norma, alguma coisa assim, que acho que é a regra que já tá no no modalzinho ali, tá?

  
  

### **00:33:56**

  

**Renan Santos:** Essa seria a primeira tarefa e a segunda é meio que um spike para entender isso aqui, tá? Esse fluxo antes da reanálise de crédito, como que ficaria nesse cenário, né? E item aqui. Op, pera que eu tô falando aqui. Esse aqui você teria que entender como ficaria esse cenário aqui, desenhar esse fluxo, tá? Aí aqui, esse aqui eu acho que daí, Vinim e talvez vha a pena a gente fechar primeiro a essa tarefa de renda aqui para

**Gustavo Bertolino:** Aí você precisa de precisa fechar o escopo aí,

**Renan Santos:** daí Sim também.

**Gustavo Bertolino:** né?

**Renan Santos:** Isso,

**Vinicius Rodrigues:** na boa

**Renan Santos:** mas acho que eu eu deixaria a spike para depois que a gente fechar esse essa tesca aqui. Daí a gente já tem certinho tudo funcionando, aí fica mais fácil de fazer spike já com a questão da reanálise que precisa mudar, tá?

**Vinicius Rodrigues:** isso é porque boa parte das perguntas já estarão respondidas. e boa parte da infraestrutura necessária para reanálise também já vai tá pronta, né? O que vai mudar, por exemplo, a cadeia que a gente vai abrir hoje, eh, da edição de renda na análise de renda, eh, ela só é mais inxuta, mas a diferença dessa nova cadeia que a gente vai abrir aqui da edição de comercial é porque ela potencialmente vai ter a coleta, a isenção e a coleta, o que essa agora não tem.

  
  

### **00:35:07**

  

**Gustavo Bertolino:** Eu

**Vinicius Rodrigues:** Então, se a gente terminar essa agora, a próxima cadeia de edição vai ser bem mais bem mais simples.

**Renan Santos:** Você

**Gustavo Bertolino:** só não entendi o problema que você levantou, Renando. Tipo, se não isento, você não consegue diferenciar uma reanálise da primeira vez que rodou de uma subsequente.

**Renan Santos:** você até o acho que você tá falando desse aqui, né?

**Gustavo Bertolino:** Isso porque Да.

**Renan Santos:** Você eh é porque eu vou desenhar o workflow. É, é que aqui eu tô jogando opções, né? Eu tenho uma opção aqui em que eu faço reanálise primeiro e depois peço comprovante, que acho que até é mais fácil, tá? Menos passível de problemas. funciona. Eu posso dar rea de crédito e eu só que no final do do do dos pontos ali, eu preciso de novo jogar esse lead para uma análise de renda que o risco que a gente teria aqui é dessa nova reanálise, né? A pessoa vai pegar esse comprovante, mandar o comprovante, pode ser que a renda confirmada seja menor de novo.

  
  

### **00:36:11**

  

**Renan Santos:** Esse é o risco que a gente tem da fazer uma segunda reanálise, mas daí é operacional, é o cliente que cliente comercial, enfim, eles que comeram bola ali e fizeram um o caminho errado,

**Gustavo Bertolino:** Угуm.

**Renan Santos:** tá? Eh, se a gente for pela segunda opção, que é eu não rodar uma análise nesse caso, e aí voltando aqui, né, eu tô falando que o usuário editou os dados e rodeio renditas e o renditas falou para mim que não é isento. Eh, eu posso não rodar reanálise já de cara, mas jogar pro pro para uma tarefa de renda, porque esse usuário vai precisar me comprovar a renda,

**Gustavo Bertolino:** comprovar.

**Renan Santos:** mandar um comprovante. Aí eu deixo para para essa análise de renda decidir precisa recalcular a oferta ou não precisa recalcular a oferta. O risco aqui é se a pessoa mandar o comprovante com o valor que tá escrito ali e eles se aprovarem. Eles vão aprovar. Eu só alterei o campo de renda dele, mas eu não represifiquei. Eu não fiz a reanálise de crédito que vai fazer a reanálise de crédito.

  
  

### **00:37:11**

  

**Renan Santos:** Ensinem é o principal, tá? principal é a reprficação,

**Gustavo Bertolino:** É precipitação.

**Renan Santos:** gerar uma oferta nova ali. Essa aqui é a dificuldade. Eh, e aí eu poderia ter uma terceira opção que, tipo, ah, eu sempre vou jogar, criar uma tarefa de renda e sempre depois que ela for concluída, eu já rodo uma análise de forma automática. Aí eu tenho problema de poder rodar duas, se eles tendenciarem vai rodar uma e depois tem que concluir talvez rode segunda, né? Então fica um pouquinho mais complexo. Eu iria para opção um por ser mais simples, tá? Mas aí eu acho que vale tudo aqui para entender se ela é se ela faz sentido ou não, tá? E sequência, então esse aqui eu esperaria, ficaria blocked pela do tarefa de renda ali, tá?

**Vinicius Rodrigues:** e vai eh vai exigir a participa vai exigir a participação do time de crédito para tomar essa decisão aí também, tá? Ele sempre, como ele já tem o no ali de como é feito na esteira antiga, acho que é interessante ouvir eles, entender qual das opções é mais viável.

  
  

### **00:38:12**

  

**Renan Santos:** Tá. Eh, e essa tesca aqui não existe ainda, né? a do Opa,

**Vinicius Rodrigues:** Essa não de editar de deixar o campo editável, né?

**Renan Santos:** beleza, eu vou criar essa tesca aqui, então, já na sequência aqui.

**Marcelo Rodrigues (Marcelinho):** Mas aí, Renan,

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** eu tava pensando aqui, cara, essa esse ponto que você falou, imagina o comercial tá lá em contato com o cliente, aí ele faz a edição de renda, ele vai ter que esperar crédito aprovar para depois o cliente enviar o comprovante.

**Gustavo Bertolino:** У

**Renan Santos:** é que, cara, assim, que qual que é a questão da edição de renda do comercial aqui, né, no antigo? O principal que eles falam pra gente é porque o o cliente pode ter uma renda maior do que ele informou no início.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** Aí ele tendo uma renda maior, ele tem um ele pode ter um ganho de crédito, tipo ou parcela menor, pode, enfim, tem alguma vantagem ali para se ele criar renda. Só que para ele ver essa vantagem, precisa passar pela análise de crédito, preciso repecificar para poder mostrar uma oferta nova com o preço correto.

  
  

### **00:39:12**

  

**Renan Santos:** Então, de qualquer forma, pro cliente eu preciso que eu preciso que ele que que seja feita a reanálise primeiro, porque eu posso nem aprovar, né? Os clientes pode ser descartado nessa análise de crédito também, né? Depois que mudar a renda. Aí eu não sei bem como é que funciona ali, mas enfim. Eh, considerando que ele vai ser não isento pelo Renditas, e aqui eu tô falando de rodar o Renditas antes, tá? A gente pode talvez não rodar também, pode fazer análise de crédito, rodar o Renditas depois, tá? Tem nem opções

**Vinicius Rodrigues:** Eita,

**Renan Santos:** para entender

**Vinicius Rodrigues:** Raul.

**Marcelo Rodrigues (Marcelinho):** F.

**Vinicius Rodrigues:** Tu travou.

**Renan Santos:** que eu não tô vendo nada.

**Vinicius Rodrigues:** Tu travou, Renan?

**Renan Santos:** Tão me ouvindo agora?

**Marcelo Rodrigues (Marcelinho):** voltou, acho não, ainda não.

**Mateus Alcova:** Não, a sua câmera tá tá travada. Fala aí, fala algo aí, Renan. Ah, agora sim. Isso. Voltou, voltou,

**Renan Santos:** Cara, que engraçado.

**Mateus Alcova:** voltou.

**Gustavo Bertolino:** Ча.

**Renan Santos:** Não tá absolutamente

**Vinicius Rodrigues:** Ei

  
  

### **00:40:18**

  

**Mateus Alcova:** Travou de novo. Estabilidade aí na fibra.

**Renan Santos:** demorou para chegar aqui a a queda.

**Marcelo Rodrigues (Marcelinho):** que parece que tá dublado. tá falando mexendo na boca e depois fala.

**Mateus Alcova:** É. M.

**Vinicius Rodrigues:** E e aquelas lobbag do Discovery Channel,

**Renan Santos:** Vai.

**Vinicius Rodrigues:** né, que não não tá muito bem casado. V por cima.

**Renan Santos:** É o agora tá normal. Tá me ouvindo?

**Vinicius Rodrigues:** Agora foi uma provocação aqui,

**Marcelo Rodrigues (Marcelinho):** Sim. Uhum.

**Vinicius Rodrigues:** tá, Renan? A, eh, nessa opção, cadê? do cliente fazer a coleta depois, ela não faz muito sentido porque a mesa de a o time da de cré na mesa na análise de crédito, tudo bem, eh tudo bem ter só a nova renda que o comercial definiu. Porém, na hora que ele for para análise de renda, ele já tem que ter feito a coleta, a coleta desse novo documento.

**Marcelo Rodrigues (Marcelinho):** Isto.

**Vinicius Rodrigues:** Análise de renda não consegue avaliar nada se você não você se você não tem um novo comprovante. Então, na prática, o que que precisa acontecer?

  
  

### **00:41:15**

  

**Vinicius Rodrigues:** mudou a renda, você já tem que você já tem que abrir a coleta e ao mesmo tempo já já rodar análise de crédito, considerando essa nova renda informada, para que juntos quando essas duas coisas estiverem prontas, a gente já consegue conseguir paraa atividade de análise de renda e nessa atividade de análise de renda o o time conseguir fazer essa análise.

**Renan Santos:** Boa. Não sei se eu entendi, mas tá falando tipo que disso aqui, né?

**Vinicius Rodrigues:** A reanálise de crédito não depende do comprovante, assim como é hoje, por exemplo, na nossa esteira, a gente roda análise de crédito sem sem o cliente comprovar nada. É baseado no que ele informou.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Só que

**Renan Santos:** eu eu concordo. Oo que ah, não. análise de créche não depende do comprovante.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Eu acho que o comprovante depende da reanálise de crédit nesse caso, por pensando em fluxo, né? Hoje a gente roda análise de crédito e e só depois permite fazer as outras coisas, vamos dizer assim.

**Vinicius Rodrigues:** Perfeito. Exato.

  
  

### **00:42:12**

  

**Renan Santos:** Se eu tô com lead que obrigatoriamente tem que rodar a reanálise, talvez eu não deveria nem deixar ele seguir, né? Não sei, tô pensando aqui. Considera, considera que aqui o usuário tá fazendo, tá em tela lá mexendo com biometria,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** documentoscopia e o comercial vem altera renda.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Esse usuário deveria continuar fazendo as coisas que ele tá fazendo enquanto tô rodando uma reanálise de crédito? Eu tenho dúvidas, não sei.

**Gustavo Bertolino:** Não, mas veja, agora eu peguei, acho que eu peguei um foro porque a reanálise, por ser independente do comprovante, essa opção três, ela nem faria sentido, porque assim, eu tenho a reanálise, eu tenho a comprovação de renda, se ela não isenta, ela vai gerar o sub o subfluxo ali de tarefa de renda. Mas a reanálise de crédito já pode ter sido rodada baseada no que o cliente informou. Tipo, não faz sentido eu ter uma reanálise depois dessa dessa desse subramo de de comprovação de renda manual.

**Renan Santos:** Acho que eu entendi aqui o ponto, ó. Se editar a renda, um, eu vou validar a renda de rendías e dois, eu vou refazer a análise dependente do resultado.

  
  

### **00:43:28**

  

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** Isso porque teve uma medição do dado, né? Então a fonte ali do dado mudou, então tem que gerar reanálise. Outro fluxo é a comprovação de renda.

**Renan Santos:** Aí dentro do meu val da renda aqui que eu vou ter se isento faz nada se

**Gustavo Bertolino:** Isso. Segue.

**Renan Santos:** não exento

**Gustavo Bertolino:** abre o subramo de de tarefa de rendo.

**Renan Santos:** pede comprovante. É, eu tô resumindo aqui pede comprovante, mas sim, tá aqui tá coleta mais análise e análise automática, enfim, todo o processo aí. E o dois é o faz a reanálise que dai é exatamente igual ao que a gente vai fazer aqui em cima. CR em paralelo os dois aí, né?

**Vinicius Rodrigues:** Aí, beleza. Aí potencialmente esse lead vai paraa análise de renda. Já já ele já passou pela análise de crédito, tá? Já tá tudo OK. Mas na análise de renda ainda pode ter uma outra edição que é o da renda confirmada, que é o cliente agora eh ele ele ele comercial aumentou a renda dele, por exemplo, de 7 para 10. Eh, e mas na análise de rendas fal assim, ó, beleza, tu aumentou sua renda, mas não é não é 10, não chega a ser 10, é 900. Aí o o time vai e confirma 9500. Se é 900, a gente tem que reprocessar a análise de crédito de novo,

  
  

### **00:44:49**

  

**Vinicius Rodrigues:** tá? Agora,

**Gustavo Bertolino:** Caraca.

**Vinicius Rodrigues:** considerando R$ 9.500, R. É,

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** então essa essa parte de crédito, cara, é muito tá, a gente patina muito porque é muita regra. Eh,

**Gustavo Bertolino:** Será que não dá para quebrar esse escopo em em assim quebrar isso, Vini? Tipo, por exemplo,

**Vinicius Rodrigues:** Então, a gente já quebrou uma parte do escopo, né? Eu, o que a gente tá fazendo agora é justamente essa edição que acontece na análise de renda.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** O papel da próxima fase é fazer a edição do no comercial que que reabre esse fluxo aí de reanálise mais coleta. Mas é muita regra, cara. É, é difícil

**Gustavo Bertolino:** Mas, por exemplo, o campo de renda confirmado, ele já é aberto paraa edição hoje.

**Vinicius Rodrigues:** isso. É porque hoje hoje hoje eles eh editam essa informação,

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** a gente não usa para nada, tá? Esse ficou no limbo. Que que o Marcelin tá fazendo agora? Na hora que a gente vai chamar pricing, a gente tem que formar a renda.

  
  

### **00:45:47**

  

**Vinicius Rodrigues:** Hoje a gente só informa a renda. Hoje a gente só parametriza com a renda que o cliente formou. O que Marcelin vai fazer é o seguinte, ele vai dar prioridade pra renda confirmada.

**Gustavo Bertolino:** confirmado.

**Vinicius Rodrigues:** Se não houver renda confirmada, é a renda que o cliente informou. Então, hoje, por exemplo, a gente já tá precificando leads eh com com base no que ele informou e eh mesmo que a mesa divergiu dessa informação, sabe? Ele falou que ganha, ele falou que ganha 10, a mesa diz que ganha nove, a gente ainda precifica considerando 10.

**Gustavo Bertolino:** Mm.

**Vinicius Rodrigues:** Então a gente já tá liberando mais do que devia, tá?

**Marcelo Rodrigues (Marcelinho):** É a treta que até na análise de crédito vai ter esse valor lá, né? Se já tiver uma confirmada, já era. Aí na mesa de crédito lá vai ter esse confirmado sempre.

**Renan Santos:** Ô,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** não vai mais pegar o informado.

**Renan Santos:** tenho Tem um outro problema aqui agora que a gente tá falando de rendada, né?

  
  

### **00:46:33**

  

**Renan Santos:** Se vamos dizer que eu já passei por um processo desse aqui, ó. Fui para tarefa de renda, fiz, atualizei a renda confirmada e rodei a análise de crédito.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Quando eu chegar nessa tela, vamos dizer que era 10.000 original, a pessoa marcou a a analista marcou renda confirmada de 8.000, rodou a rara de crédito e voltou. Tá aqui no fluxo de novo. Esse renda mensal vai tá errado, né? Ele vai tá 10.000. Talvez o que a gente tenha que permitir alterar não é esse campo de renda,

**Gustavo Bertolino:** M.

**Renan Santos:** é o campo de renda confirmada. Só

**Vinicius Rodrigues:** Então, mas comercial não confirma renda, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Comercial acata a renda que o cliente diz que ganha,

**Marcelo Rodrigues (Marcelinho):** não pode confirmar renda.

**Vinicius Rodrigues:** mas quem confirma é só é é só é só analista,

**Marcelo Rodrigues (Marcelinho):** É na análise de renda que é a renda confirmada.

**Vinicius Rodrigues:** né?

**Renan Santos:** tá.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Por isso que existe análise de renda. Uma coisa você fala: "Ah, beleza, você pode informar que você ganha 3 milhões." Tá bom,

  
  

### **00:47:23**

  

**Marcelo Rodrigues (Marcelinho):** você falou informada.

**Renan Santos:** Mas a gente vai ter um cenário, tipo, ó, o analista marcou renda confirmada 8.000 e aqui tá 10.

**Gustavo Bertolino:** Ja.

**Renan Santos:** Aí eu venho aqui e marco esse aqui para oito. Não preciso rodar a análise de crédito, tá igual renda confirmada, mas eu vou rodar porque eu não tô fazendo verificação nenhuma, né? Óbvio que é um corner case,

**Marcelo Rodrigues (Marcelinho):** Mas quem analisa a renda é é o time de crédito.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** A análise de renda é feita pelo time de crédito.

**Renan Santos:** Tá? Então qualquer alteração dessa renda informada pelo cliente mesmo, a gente vai, mesmo que a renda confirmada já tenha rodado e tal, a gente permite. Beleza?

**Marcelo Rodrigues (Marcelinho):** É, eu entendi que sim. Assim, a gente é bom a gente validar porque assim, tem muita assunto rodando em paralelo e a gente tá definindo um monte de fluxo aqui sem conversar com a galera depois da zica,

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** e esse ponto que você trouxe é bem interessante mesmo, né?

  
  

### **00:48:07**

  

**Mateus Alcova:** Esse exemplo, né?

**Vinicius Rodrigues:** Угу.

**Gustavo Bertolino:** É, como que vai ficar aquele campo se a gente passar a a catar o campo de renda confirmada? Tipo, por exemplo, assumindo que de fato o campo de renda confirmada só é alterado pelo time de crédito lá na tarefa de renda, mas uma vez que alterou aquilo, não tem que espelhar naquele renda, naquele campo lá de renda profissional.

**Renan Santos:** Não, não espere,

**Marcelo Rodrigues (Marcelinho):** Quando ele aprovar,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** deveria deveria ser confirmado,

**Renan Santos:** Porque é que eu é são campos diferentes lá na

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** person. Onde que você mandou,

**Gustavo Bertolino:** Isso.

**Renan Santos:** Vini? Você mandou numa trad de renda que a gente tem

**Vinicius Rodrigues:** Foi o Marcelin, né?

**Renan Santos:** lá na a Marcelinho.

**Vinicius Rodrigues:** Eh, inclusive o Marcelin ontem a gente provocou isso, né? Você não deveria espelhar, tipo, ah, a sua renda é essa, então eu vou atualizar a sua renda informada também. Só que, cara, não sei, não tem, a gente não tem resposta para isso, né?

  
  

### **00:49:00**

  

**Marcelo Rodrigues (Marcelinho):** É, é. Então assim, já que tem os campos de forma separada,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** a gente usa de forma separada. Se tivesse junto, eu só atualizaria em cima. É rastreável. É porque a gente pode pegar a versão, né? Qual versão da Láp naquele step?

**Gustavo Bertolino:** Mas você fala separado só no front, mas em person é o único campo.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** não,

**Marcelo Rodrigues (Marcelinho):** hoje é separado em person. Em person é uma lista de renda,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** olha,

**Marcelo Rodrigues (Marcelinho):** né? É, é uma lista com type, né?

**Vinicius Rodrigues:** Uma lista com types.

**Gustavo Bertolino:** entendi.

**Vinicius Rodrigues:** É, tem renda.

**Marcelo Rodrigues (Marcelinho):** E aí assim,

**Vinicius Rodrigues:** A gente tem renda informada. presumida, confirmada.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** isso se fosse uma só, beleza, pô. Tem uma só, a gente sobrescreve sempre a mesma. É, é só uma coisa só informado e pronto.

  
  

### **00:49:42**

  

**Gustavo Bertolino:** С.

**Marcelo Rodrigues (Marcelinho):** Só que como tem que separado, já dá a entender que já é de fato. E parando para pensar, realmente faz sentido porque o fluxo tem um delayzinho, né? Em uma etapa você informa, em outra etapa você valida. Então você tem um atraso ali, você não consegue, você teria que ter alguma bed falando: "Ah, pera aí, mas essa renda foi confirmada ainda sim ou não?" Aí dessa forma não. Se eu tenho dois campos separados,

**Renan Santos:** Ка.

**Marcelo Rodrigues (Marcelinho):** eu sempre tenho a renda confirmada e sempre a renda eh informada. A renda informada,

**Gustavo Bertolino:** Mã

**Marcelo Rodrigues (Marcelinho):** ela não é usada para nada, ela só serve para alimentar o renda informada. E quando acontecer a análise, eu entendo que ela replica. Aprovei, eu replico. O sistema já pode replicar, né?

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Ou sei lá, ou na tela mesmo ele já aparece, ó. Você confirma assim, então, ó. Não sei.

**Renan Santos:** M.

  
  

### **00:50:29**

  

**Marcelo Rodrigues (Marcelinho):** Aí já detalhei a tela.

**Mateus Alcova:** Mas será que eh a renda informada, será que ela possa possa ser usada por auditoria? Sabe algum caso assim, Marcelinho de investigação mais a fundo, tipo para nos resguardar? Não,

**Marcelo Rodrigues (Marcelinho):** Mas mas a gente não perde não.

**Mateus Alcova:** né? Não faz sentido, né?

**Marcelo Rodrigues (Marcelinho):** Mas a gente não perde por você quer saber qual que é a renda informada inicialmente pelo cliente. É só pegar a versão um da lava.

**Mateus Alcova:** Entendi. Tipo, a gente pode alterar sim, alinhar com a confirmada,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Mateus Alcova:** né? Yeah. E depois a legal,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** A foto do uniforme tá na versão um da Lap, você tenha chumbado lá qual que é a version, qual que é a versão da lap também.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Então, através do step, eu queria ver nesse momento desse step aqui que tava pen, você consegue pegar a versão, por isso que tem a versão lá em cima.

**Vinicius Rodrigues:** Uhum.

  
  

### **00:51:17**

  

**Marcelo Rodrigues (Marcelinho):** Você consegue tirar a foto exata de todos os dados que estavam nessa etapa.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Bom, a a outra vantagem de ter os campos separados é que se, por exemplo, surgir a necessidade de exibir os dois em tela, a gente tem capacidade de fazer isso hoje.

**Marcelo Rodrigues (Marcelinho):** Isso. Isso.

**Vinicius Rodrigues:** Eh, então acho que é bom, legal, é legal a gente manter separado por enquanto até para até a gente fechar esse escopo e entender se se a mesa se não vai ter outro fluxo que vai depender das outras informações em tela, sabe? Para comparar cliente versus analista.

**Gustavo Bertolino:** Tá,

**Marcelo Rodrigues (Marcelinho):** Só agora a gente tem que ir.

**Gustavo Bertolino:** mas de qualquer forma lá no fronte a gente passaria, uma vez que foi confirmado, a gente passaria a o aquele campo lá de renda profissional passaria a olhar pro renda confirmada. Entendo que nos tipo o person teria os dois, beleza? Os dois gravados, mas ele aquele campo lá a gente alteraria para ele passar a olhar o confirmado ou manteria como tá?

  
  

### **00:52:11**

  

**Marcelo Rodrigues (Marcelinho):** Então aí que tá, né? O confirmada é isso que a gente precisa ver com eles, né? Porque em teoria um campo só editável, ele pode ficar divergente, né?

**Vinicius Rodrigues:** О.

**Marcelo Rodrigues (Marcelinho):** E a gente considera só o confirmada depois.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** A gente falou 30. Ah, ganhou sei lá 30.000.

**Gustavo Bertolino:** Porque se se aquele campo a gente não alterar,

**Marcelo Rodrigues (Marcelinho):** Eu gan 40.

**Gustavo Bertolino:** a gente poderia deixar ele mais claro do tipo, ó, renda profissional informada, sabe? Só para deixar claro que o que o cliente informou.

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Se a gente não for espelhar o dado depois que foi confirmada a renda, sabe?

**Renan Santos:** pelo que eu tô entendendo, não, na verdade, eh, se o o Renditas que vai dizer, né, se aquela renda ali é aceita ou não, mas eu entendi a questão do espelhamento, tá? Eh, não sei como é que a gente, a gente a gente já fez isso, Marcelinho, de usar o renda confirmada ao invés do renda informada na nos cálculos ou ainda não?

  
  

### **00:53:07**

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** assim,

**Renan Santos:** ainda

**Marcelo Rodrigues (Marcelinho):** hoje hoje tá fazendo, na verdade, first lá, tem aquela regra doida lá de first, eu ainda não alterei. Ele pega o primeiro que vier,

**Renan Santos:** que first no que você mandou lá,

**Marcelo Rodrigues (Marcelinho):** você já confirmar qualquer coisa.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Eh, for que tá sulta,

**Renan Santos:** Tá lendo tá que tem que

**Marcelo Rodrigues (Marcelinho):** é um bug que a gente tem hoje. É que agora no início, quando a gente fez não tinha problema porque só tinha um. Agora não. Agora parece que estão começando a gravar esse renda confirmada. Isso aqui tá zoando.

**Renan Santos:** tá porque daí a gente vai ter dois problemas, né? A gente tem que usar o renda confirmada no lugar do renda informada, só que sempre que for isento, eu tenho que replicar os dois valores.

**Vinicius Rodrigues:** É bom ponto, né? Uhum.

**Renan Santos:** Eh, eu até poderia fazer um esquema de tipo a se tiveram confirmada uso informada, se não tiveram confirmada, uso informada, né?

  
  

### **00:53:47**

  

**Renan Santos:** Se não tiver um valor em um, uso no outro. Só que devo ter problemas aqui de sincronização, né? Nesses casos em que eu rodo mais de uma vez aqui,

**Vinicius Rodrigues:** Ah.

**Renan Santos:** pode ter algum problema de C.

**Marcelo Rodrigues (Marcelinho):** É que mais uma vez.

**Renan Santos:** O ideal era incar sempre, sempre que rodar o rendidas e dizer que é isento, eu copio renda informada pro confirmada.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Quer dizer, Renditas confirmou

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Se ele isentar, eu acho que ele mesmo tem que confirmar, né? Ele é uma automatização da análise de renda.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** É, ele é o skip validation,

**Vinicius Rodrigues:** tem que isso.

**Marcelo Rodrigues (Marcelinho):** não é?

**Vinicius Rodrigues:** Esation.

**Marcelo Rodrigues (Marcelinho):** É, ele já é o skip validation. Então, realmente,

**Renan Santos:** isso. Só que daí o campo precisa ser preenchido, né, automaticamente.

**Vinicius Rodrigues:** É bom até coerência, né?

**Marcelo Rodrigues (Marcelinho):** e eu acho que funciona bem essa mecânica, só que aí aqui, tá? Como é que eu vou alterar essa parada agora?

  
  

### **00:54:31**

  

**Marcelo Rodrigues (Marcelinho):** Agora tô pensando aqui, eh,

**Renan Santos:** É na lá na tarefa é o local products na tarefa de skip validation se ele receber a approved

**Gustavo Bertolino:** Prover na isenção, ele vai bater em person para espelhar os dados, né?

**Renan Santos:** vai bater em person para

**Marcelo Rodrigues (Marcelinho):** Mas primeiro eu preciso mexer no skip validation, certo? Então a ordem correta é mexe no skip validation. É que hoje já tá ali, hoje tá fazendo first,

**Renan Santos:** o o que que é o o

**Marcelo Rodrigues (Marcelinho):** né? Não sei qual o comportamento que dá isso em prod.

**Vinicius Rodrigues:** Ah, tá,

**Renan Santos:** que o que que é o me do validation que a

**Vinicius Rodrigues:** entendi.

**Gustavo Bertolino:** É, também não entendi, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** A gente mexe primeiro no esquivalística do renditas. Se ele aprovar, a gente tem que tombar, copiar um dado pro outro. Então,

**Renan Santos:** Certo.

**Gustavo Bertolino:** Lado pro outro.

**Marcelo Rodrigues (Marcelinho):** a gente vai ter que fazer uma alteração.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Acho que é primeiro é essa, né?

  
  

### **00:55:14**

  

**Renan Santos:** Так.

**Marcelo Rodrigues (Marcelinho):** Para depois fazer a regra do de precedência.

**Gustavo Bertolino:** De precificação você fala, né?

**Marcelo Rodrigues (Marcelinho):** É a a ordem de precedência mesmo, de busca. É isso.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** mas mas se for precedência, se não tiver a renda replicada, ainda vai funcionar, né? Porque você vai considerar a renda informada se a renda,

**Renan Santos:** Vai, vai num fluxo só,

**Vinicius Rodrigues:** se a renda confirmada não existir.

**Renan Santos:** né? Se eu rodas isso mais de uma vez,

**Marcelo Rodrigues (Marcelinho):** mas não tem ninguém gravando.

**Renan Santos:** já teria só na

**Vinicius Rodrigues:** Oi,

**Marcelo Rodrigues (Marcelinho):** Não tem ninguém gravando ainda confirmada.

**Vinicius Rodrigues:** hoje grava na análise de renda.

**Renan Santos:** tarefa de nada de é que assim,

**Marcelo Rodrigues (Marcelinho):** Então você já é um problema,

**Vinicius Rodrigues:** É porque é

**Renan Santos:** ó. Ó,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** o lead que passou isento fundo, não teve nenhum problema. Ele vai tá com renda confirmada vazio. Ah, já é feita uma cópia, cara, só que é feita a cópia no front, né, V, se eu não me engano, da tarefa lá, porque aquele campo já vem preenchido com a renda informada por padrão,

  
  

### **00:55:59**

  

**Vinicius Rodrigues:** isso.

**Renan Santos:** só que ele vem preenchido no front,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** ele não vem preenchido,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** não é preenchido no back.

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Essa é a do que eu tinha.

**Renan Santos:** Acho que ele é vazio no no deck.

**Vinicius Rodrigues:** É, mas eles clicam em salvar.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Renan Santos:** Boa. Mas mas só quando passa.

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Então, cliente que é isento já é de início, ele vai ter o campo vazio de renda confirmada. Aí eu posso usar, se não tiver confirmada, uso informado como reg, vamos dizer assim. Aí vai funcionar. Se ele passar pela análise de crédito, funciona também, porque a renda confirmada vai ter precedência, eles vão salvar e e seguir.

**Vinicius Rodrigues:** Угу.

**Renan Santos:** O problema é se ele passa por uma tarefa de renda confirmada e alguém confirma e depois rola alguma alteração de renda. Se se trocar a renda,

**Marcelo Rodrigues (Marcelinho):** É fix.

**Renan Santos:** vou pegar é um exemplo bem drusfilo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** né?

  
  

### **00:56:41**

  

**Renan Santos:** Tipo, ele foi em renda, não, não isento, caiu para análise de renda, alteraram a renda confirmada, botaram no valor, então era 10 original, ficou oito, rodou reanális de crédito.

**Gustavo Bertolino:** M.

**Renan Santos:** Depois o mesmo lí, o comercial rodou de novo. E por algum motivo o comercial trocou essa renda de novo para seis, sei lá, reduziu mais ainda. e passou isento no rendidas. Eu ainda tô com a renda confirmada a de oito, não a de seis, o que até faz sentido porque a ah, não é que da renditas tá confirmando seis para mim, né? Esse é o ponto.

**Vinicius Rodrigues:** Isso.

**Renan Santos:** Então eu posso confiar no seis porque o Renditas aceitou aí por isso que eu acho que a sincronização é melhor,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Sim. O, o bom o bom da gente garantir a sincronização em todos os pontos é que no futuro a gente na hora que for, na hora que for chamar pricing, sempre passar a renda confirmada.

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** É porque é é aquela renda que deve ser usada sempre.

  
  

### **00:57:31**

  

**Vinicius Rodrigues:** Eu não não deveria me basear.

**Marcelo Rodrigues (Marcelinho):** Mais ou menos, né? Sempre, sempre não,

**Vinicius Rodrigues:** Tem Ah,

**Marcelo Rodrigues (Marcelinho):** porque eu tenho um período ainda que eu tenho que mostrar a proposta no início até a subida.

**Renan Santos:** É,

**Vinicius Rodrigues:** pô, verdade.

**Renan Santos:** é as duas, né?

**Vinicius Rodrigues:** Verdade.

**Renan Santos:** O o primeiro o primeiro proposal pleno vai ser sempre correndo informado.

**Marcelo Rodrigues (Marcelinho):** Mas isso,

**Vinicius Rodrigues:** É,

**Renan Santos:** M.

**Vinicius Rodrigues:** caramba.

**Marcelo Rodrigues (Marcelinho):** mas lá paraa frente,

**Vinicius Rodrigues:** Verdade.

**Marcelo Rodrigues (Marcelinho):** realmente as integrações que a gente faz com os outros sistemas, eles sempre deveriam olhar a renda eh aprovada,

**Gustavo Bertolino:** Confirmado.

**Marcelo Rodrigues (Marcelinho):** tipo todas as integrações, BSP,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** todo mundo lá pra frente deveria usar isso aí.

**Vinicius Rodrigues:** não. Com certeza. Tela de oferta,

**Marcelo Rodrigues (Marcelinho):** Que é que eles usam,

**Vinicius Rodrigues:** mesa de crédito,

**Marcelo Rodrigues (Marcelinho):** né? Acho que eles olham isso.

**Vinicius Rodrigues:** tudo é antes de confirmar renda, né?

**Marcelo Rodrigues (Marcelinho):** O duro é que isso muda conforme o fluxo, entendeu?

  
  

### **00:58:06**

  

**Marcelo Rodrigues (Marcelinho):** Como é que a gente coloca isso no long proposal?

**Gustavo Bertolino:** Não, mas e assim, se e se se e se for baseado num único campo, esse campo ele vai ter o espelhamento de confirmado ou não? Mas sempre vai se basear num único campo ali de renda informada, a renda original.

**Marcelo Rodrigues (Marcelinho):** Então não é,

**Renan Santos:** Ele já seria uma cópia por padrão,

**Marcelo Rodrigues (Marcelinho):** eu acho que tem que sempre colocar essa regra mesmo, né? A gente deixa a regra de precedência sempre, né? A invés de bater num campo,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** a gente usa sempre a regra de precedência. Eu acho que esse é o melhor caminho,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** realmente.

**Renan Santos:** tá?

**Vinicius Rodrigues:** É um ponto ponto isso,

**Renan Santos:** Então a gente cinca mais continua usando a precedência, né?

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Isso acho que vai ser mais simples,

**Renan Santos:** Tá?

**Marcelo Rodrigues (Marcelinho):** realmente. É que aí cria esse campo virtual que falou mesmo. A gente virtualiza esse campo, né?

  
  

### **00:58:46**

  

**Marcelo Rodrigues (Marcelinho):** Tipo isso.

**Vinicius Rodrigues:** É um campo inferido de acordo o estado da person ali,

**Gustavo Bertolino:** Isso. Inferência.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Ah, mas eu tô entendendo que não não precisa um campo a mais aí, né?

**Vinicius Rodrigues:** Não, não,

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** Isso. Não.

**Vinicius Rodrigues:** não tem campar mais.

**Renan Santos:** Fechou.

**Gustavo Bertolino:** não é o campo de renda informada num primeiro lá no primeiro step vai ser informado pelo cliente,

**Marcelo Rodrigues (Marcelinho):** Você faz um campo virtual.

**Vinicius Rodrigues:** Угуm.

**Gustavo Bertolino:** mas depois ele vai ser o espelhamento da renda confirmada.

**Marcelo Rodrigues (Marcelinho):** Isso. E o fluxo que garante que ele vai ter sempre a renda confirmada lá no final,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Fluxo ali de skip de renda, né?

**Marcelo Rodrigues (Marcelinho):** Não, mas o desenho, o workflow, que acontece olhando do ponto de vista de, por exemplo, ah, é que não ser BSP para eles, acho que tanto faz, né? O que você aprovou, aprovou. É mais acho que a questão do produto, mas a renda deveria ser confirmada.

  
  

### **00:59:27**

  

**Marcelo Rodrigues (Marcelinho):** Para você fechar o contrato, eu vou assinar o contrato.

**Gustavo Bertolino:** Ah, sim,

**Marcelo Rodrigues (Marcelinho):** Os valores são todos de renda confirmada,

**Gustavo Bertolino:** sim.

**Marcelo Rodrigues (Marcelinho):** não pode ter sem confirmação isso é para um produto de auto equity que tem essa

**Vinicius Rodrigues:** Sì.

**Marcelo Rodrigues (Marcelinho):** ordem aí. O home pode variar, pode ter alguma variação aqui no meio, entendeu? Por isso que eu não sei se essa regra de precedência é global.

**Gustavo Bertolino:** Mas variar em que sentido,

**Marcelo Rodrigues (Marcelinho):** Eu acho que sim, né?

**Gustavo Bertolino:** Marcelinho? Que para home não ser a gente vai ter uma renda confirmada chegando lá na determinada etapa.

**Marcelo Rodrigues (Marcelinho):** É, eu falei home, mas não sei, algum outro produto. Então, por isso que acho que a precedência vai facilitar essa parada. É só não gravar que tudo bem, funciona.

**Gustavo Bertolino:** Ah, sim, sim. É, exato.

**Renan Santos:** Beleza? Eh, então a gente teria aqui, só para confirmar, tá? na tarefa de skip validation de renda, sincronizar a renda informada com renda confirmada quando,

  
  

### **01:00:16**

  

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** for exemplo, e outro item, mudar a regra em proposal e proposal application proposal o sistema é ness

**Gustavo Bertolino:** Угуm. É logo propos a gente já entende

**Renan Santos:** pegar a renda confirmada e caso esteja vazio usar a renda informada. É isso. Aquele precedente, certo? Esse quarto item aqui

**Vinicius Rodrigues:** Sim, é o que Marcelin vai fazer agora, teoricamente,

**Renan Santos:** fechou.

**Vinicius Rodrigues:** né, Marcelin? Você vocês quer puxar essa parte de da precedência?

**Marcelo Rodrigues (Marcelinho):** Fim. Vou puxar essa. Eh, eu tô só finalizando aquele bug do top aqui também.

**Vinicius Rodrigues:** Sim. Não,

**Marcelo Rodrigues (Marcelinho):** Eu vi que acabou de subir aqui,

**Vinicius Rodrigues:** mas tá Lisboa.

**Marcelo Rodrigues (Marcelinho):** desemperrou aqui. Quant tá falando aqui, desemperrou lá o Cai lá e meiou o outro do tempo.

**Vinicius Rodrigues:** Ah, legal.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Agora consigo far.

**Renan Santos:** Aí eu queria queria só bater aqui o garantia, tá? Sei que a gente já passou bastante aqui, mas só para deixar já meio mapeado.

  
  

### **01:01:25**

  

**Renan Santos:** Troca de garantia é o que a Mari tá puxando, né, Mari? A parte do fronte vai permitir editar lá na tela do veículo e tal. Eh, o que que vai faltar? Leidback. Eu lembro, Marcelinha, que o orquestrador já sabia fazer isso lá atrás, né, que a gente tinha feito no Dani lá e tudo mais, né, no no nos testes lá.

**Marcelo Rodrigues (Marcelinho):** de reconhecer o DIF. Você fala

**Renan Santos:** Isso. Só que vocês falaram que isso mudou, né, que agora não é esquema de DIF, então eu não sei o que o que que tem a mais, que a gente tem que fazer de garantia. Ainda é o mesmo processo que do tráf de renda teoricamente, né?

**Marcelo Rodrigues (Marcelinho):** é só explicando o DIF, tá? Qual que é o racional lá? A gente tinha inicialmente visto aquela questão do DIF, né? Lembra? Aí no in person lá atrás eu cheguei a conversar com a Aurélio sobre isso. Falei: "Cara, ó, tô com uma dúvida o que que você acha, tal, o que que aconteceu?" conforme é lindo enquanto tá na lap na lap vai funcionar perfeitamente,

  
  

### **01:02:14**

  

**Marcelo Rodrigues (Marcelinho):** só que a gente tem dados de personador não conhece person asset. A gente vai acabar aumentando o escopo do orquestrador, aumentando a complexidade dele para conhecer outras coisas e aí eh vai misturar um pouco, sabe? Vai sobrecarregar, vai ficar muito complexo lá pro pestrador. E aí o ponto dele é, pô, a gente deveria controlar as coisas com step. Eu vou editar, clico em editar, por exemplo, abro o step pending, faço a edição, salvo completed.

**Renan Santos:** Так.

**Marcelo Rodrigues (Marcelinho):** Então eu só faço uma edição enquanto tiver com step pending, né? E aí a própria tela ali, de repente pode abrir. Esse é um pouco de dúvida que a gente não resolveu muito bem, mas beleza. Por enquanto tá assim, o pending abre ele na tela. Por simplicidade, a gente arrancou esse pending para não ecoar e vai que o dá um delayzinho lá e inverte, aí chega e completed e depois pend, entendeu? Vai ficar zoado lá. Então a gente não precisa tecnicamente do pending, a gente só mandou completed, por isso que a gente mandou esse step completed aí.

  
  

### **01:03:11**

  

**Marcelo Rodrigues (Marcelinho):** Então na prática, como que tá funcionando virtualmente, conceitualmente? A gente tem abre step pending e completa, mas tecnicamente só tem completed para essas edições aí. E através desse completed que o orquestrador sabe que teve essa mudança, que enquanto ele tá no step lá, ele manda o step pending, aí ele começa a monitorar o aquele step, se chega algum valor novo ali, se tem emissão desse step, até o momento que eu vou lá e faço encerro. Então durante esse período teve pelo menos uma emissão de step, teve ele marca lá como, olha, preciso atuar. Então ele marca assim, só marca uma variável lá dentro, olha preciso atuar. não que ele vai fazer imediatamente. E aí espera o momento oportuno do processo para ir lá e fazer essa validação. É por isso que a gente falou aquele conceito de dirt, tipo, a gente sujou, aquela análise que foi feita, ela tá suja, ela não vale mais porque teve uma alteração daquele dado por causa desse step pending. E aí a gente tem as nuances que rodam no meio do caminho.

  
  

### **01:04:12**

  

**Marcelo Rodrigues (Marcelinho):** Por quê? Esse step pending é emitido pela tela sem nenhum processamento. Você salvou, ele emitiu. Só que eu não sei quem salvou. Imagina que eu tenho, por exemplo, eh, o aquela tela lá que tá no principal, a gente pressupõe que é o comercial, né? Então, se o comercial editou lá naquela tela, ele vai ter que fazer uma análise de novo de formalização geralmente, né? Então, a por isso que a gente colocou essa regra do Nor Customer também, porque enquanto ele não chegou em Nor Customer, beleza, não mandou para formalização, não precisa refazer, claro, pra maioria deles, né, tem algumas exceções aí. Eh, então você pode editar à vontade até no customer. Chegou em our customer, você não pode mais mexer, a gente trava lá a tela. E aí,

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** quem que pode mexer depois disso? Só na análise de formalização você pode editar. Então, dentro da análise de formaliz, só que não naquela tela global, hoje tá naquela tela específica de formalização, sabe?

  
  

### **01:05:04**

  

**Marcelo Rodrigues (Marcelinho):** A gente pode unificar depois, tá? E a questão de tela, mas o fato que a gente tem que colocar um IF para só disponibilizar quando tiver naquela tela embarcada, sabe, da análise formalização.

**Gustavo Bertolino:** na tarefa de formalização. M.

**Marcelo Rodrigues (Marcelinho):** Isso na tarefa. Exatamente. Quando tá com quando o componente ele tá embutido ali dentro que ele deveria editar. Essa é a ideia. O mesmo componente a gente usa aqui e usa lá no no editor de lápis, né?

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** Mas a gente diferencia. Pera aí, mas eu tô dentro do F. Se eu tô aqui dentro, eu posso liberar uma atividade controlada de formalização. Por quê? Se eu emito um step aqui, ele vai, a formalização tá editando, certo? Ele vai continuar emitindo step, só que o orquestrador ele tá programado para não para ignorar o step enquanto tiver aberto a formalização, porque ele não vai fazer refluxo para ele mesmo, ele que alterou, entendeu? Senão ele vai fazer um refluxo para ele mesmo aprovar de novo.

  
  

### **01:05:52**

  

**Marcelo Rodrigues (Marcelinho):** Então, só essa nuance aí de processo, explicando porque tem essa complexidade ali, tá? Mas assim, no geral, com controle por step, tal, essa ideia ali, a gente só vai usar essas coisas de dif aí se for necessário mesmo. E aquela situação ali foi necessária porque ele é uma edição dentro do próprio step, sabe? Então ali até aceitável, a gente não não tem nem como remover a

**Renan Santos:** Aí, então para tirar a dúvida aqui, tá? Eh, até que o Mat ali, a gente já tem hoje o personal da produção. Deixa eu só mudar aqui antes que eu esqueço. Isso aqui é isso aqui.

**Marcelo Rodrigues (Marcelinho):** Porque assim, o que que eu penso no DIF, tá? Eu acho que a gente poderia fazer assim, ó, o que que eu imaginei, tá, pro futuro, se a gente tiver problema com essa questão aí de, ah, tá passando coisa que não deveria, a gente coloca um step automátic mais pro final, antes da geração de contrato para fazer uma um dif geral e olhar todos os dados.

  
  

### **01:06:51**

  

**Marcelo Rodrigues (Marcelinho):** Como se fosse o análise de backoffice ali, sabe? a gente como o análise é da política de contrato que faz que analisa tudo e a gente analisa do ponto de vista de DIF, a gente chama o DIF, olha, dado a última análise de Nor Customer, teve alteração desse dado? Não, dada tal análise e aí você passa o definir tudo para ver se não teve nenhuma alteração de dados. Não teve nenhuma, beleza, passa. Ah, não teve, então eu vou marcando aqui tudo que eu tenho que reabrir e aí a gente dispara o refluxo, entendeu? Então essa é uma possibilidade também, a gente fazer um refluxo lá no final para pegar, se a gente tiver problema no futuro, tá? Tô falando. Então existe saída,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** tá, para esse tipo de coisa que pode escapar uma coisa em outra.

**Renan Santos:** Boa. Eh, da dúvida do MAT aqui, então, a gente já tem hoje o Personal Data Collection, que é aquele botão de editar da tela de renda.

  
  

### **01:07:44**

  

**Renan Santos:** Eh, e o Residenciadors também é dele ali, né? Ele tem os dois campos lá,

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Renan Santos:** né?

**Vinicius Rodrigues:** Isso.

**Renan Santos:** É,

**Vinicius Rodrigues:** Emite,

**Renan Santos:** o residência é o que tá boa.

**Vinicius Rodrigues:** emite essas duas steps, né?

**Renan Santos:** Ele ele emite para fazer o compete que é só por isso que tá só completo.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Fechou? paraa alteração de renda que a gente tava discutindo ali da tarefa, seria basicamente criar a mesma coisa aqui, só que para um encamideira, por exemplo, que eu coloquei aqui, eh, quando alterar dados de renda, ele vai criar essa step complet,

**Vinicius Rodrigues:** Seria seria equivalente isso.

**Renan Santos:** seria o equivalente aqui. E no caso da MAR, em teoria, é a mesma coisa, né? O que ela tá fazendo ali, eu precisaria ter uma step que vai ser completada de veículo nesse caso, né?

**Gustavo Bertolino:** Ah.

**Renan Santos:** Não sei se tá aqui já, mas eu eu não não procurei ele aqui.

**Vinicius Rodrigues:** Boa. Ah, já de edição de placa.

  
  

### **01:08:33**

  

**Renan Santos:** Eição de placa.

**Gustavo Bertolino:** É porque vai ser tudo por step,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** Ã,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** não é, é que é que a placa tá tão longe, né? Será que a gente tá?

**Marcelo Rodrigues (Marcelinho):** Não tô t hoje não, cara. Dia 30,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** não. Então é que é que placa a conversa é mais embaixo, né?

**Marcelo Rodrigues (Marcelinho):** Seguim. Mas a conversa tem que fazendo,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** vai conversando, vai fazendo.

**Vinicius Rodrigues:** Hã.

**Renan Santos:** Mas a lógica é a mesma. Mas como que a Mari tá fazendo fronte sem essa? Já não precisa ter uma fronte.

**Vinicius Rodrigues:** Não precisa. A gente vai precisar. Bora bolar um step aqui agora. M. É license plate.

**Mariana Munari:** Eu tô fazendo só o Foi mal,

**Vinicius Rodrigues:** Eh,

**Mariana Munari:** desculpa. Eu tô fazendo só o layout, só para deixar claro.

**Vinicius Rodrigues:** boa.

**Mariana Munari:** Tem a parte do BFF para fazer as coisas aí.

  
  

### **01:09:08**

  

**Mariana Munari:** Isso eu ia pegar depois junto aqui,

**Renan Santos:** Ah, isso isso aqui entraria no BFF daí,

**Vinicius Rodrigues:** É isso.

**Renan Santos:** mas

**Vinicius Rodrigues:** Isso.

**Mariana Munari:** ó.

**Marcelo Rodrigues (Marcelinho):** Isso aí vai deixar como ifen, né?

**Renan Santos:** é, deixa eu trocar isso aqui. Eh, ó, você agora tô na dúvida, tá? Você falou lá em CLIT, a gente tá falando só de alteração de placa, literalmente.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Bom,

**Vinicius Rodrigues:** É,

**Renan Santos:** Outros dados do veículo.

**Vinicius Rodrigues:** você pode botar veículo aí, mas veículo só a gente só a gente só vai reagir à placa por enquanto, né?

**Renan Santos:** É,

**Vinicius Rodrigues:** É porque a reação de edição de uma placa é diferente numa reação de edição de outra informação do veículo. É,

**Renan Santos:** então eu tô tô pensando aqui,

**Vinicius Rodrigues:** são reações completamente diferentes, não?

**Renan Santos:** tô pensando aqui na nesse campo de UEF de registro, que é o que a gente tava discutindo lá da UEF do veículo, sabe?

**Vinicius Rodrigues:** Aham.

**Renan Santos:** que tá lá na tarefa de formalização, mas acho que não faz sentido que a editável aqui, né?

  
  

### **01:09:55**

  

**Renan Santos:** Não deveria poder editar aqui.

**Vinicius Rodrigues:** Hum. Não,

**Renan Santos:** Só deixa uma confirmação.

**Vinicius Rodrigues:** não deveria.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Não deveria.

**Marcelo Rodrigues (Marcelinho):** mas aí é dado só de cadastro, eu acho, né? Não vai influenciar em nada, né?

**Renan Santos:** Eu falei assim, o F de registro é taxa de trân. Se eu trocar o F aqui, eu tô falando que a taxa de tem que ser diferente lá para para preço.

**Marcelo Rodrigues (Marcelinho):** Não, não, mas aí é outra coisa. Aí é o licenciamento, né?

**Renan Santos:** É isso. Mas esse F de registro,

**Marcelo Rodrigues (Marcelinho):** Esse aí é o f da é o atual.

**Renan Santos:** esse de registro é o de licenciamento lá, tá? É o campo de F de asset.

**Marcelo Rodrigues (Marcelinho):** Esse é o atual. A gente meio que ignora, certo?

**Vinicius Rodrigues:** Não, a gente não ignora não.

**Marcelo Rodrigues (Marcelinho):** Esse meio que é o atual, não é?

**Renan Santos:** Não,

**Vinicius Rodrigues:** O de placamento ele é importante ainda.

**Renan Santos:** ela ainda é usado.

  
  

### **01:10:28**

  

**Marcelo Rodrigues (Marcelinho):** Ela é usada lá para Mas para qual o valor?

**Gustavo Bertolino:** F

**Renan Santos:** Ele ele é usado.

**Marcelo Rodrigues (Marcelinho):** Não é para precificação.

**Renan Santos:** Esse campo é usado para prificação. O F de registro, tá? O F de licenciamento que é o campo state lá de acho que é state nome do campo,

**Vinicius Rodrigues:** Não,

**Renan Santos:** né?

**Vinicius Rodrigues:** esse aqui é o F de emplacamento. Esse aqui não é o F de licenciamento.

**Renan Santos:** Ah, tem esses dois separados lá mesmo.

**Vinicius Rodrigues:** Esse Então vamos lá.

**Renan Santos:** M.

**Vinicius Rodrigues:** O o o aquele F original que sempre existiu é o F que a gente preenche baseado no birô. que é onde o veículo está agora. A gente tem um outro bloquinho dentro de asset,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** que é o endereço de licenciamento e dentro dele também tem outro F, certo? a gente precisa das duas informações. A a as a a inicialmente a gente precifica baseado na UF original, mas se comercial preencher aquele endereço de licenciamento, a precificação passa a ser passa a ser baseada nesse nessa nova UEF que que pode ser a mesma F de emplacamento ou pode ser outro F caso o cliente opte por transferir o veículo.

  
  

### **01:11:24**

  

**Vinicius Rodrigues:** Então por isso que a prioridade é para o F de licenciamento se ela tiver preenchida, mas eu preciso das duas, tá? Na hora que eles vão fazer abaixo do do Gravame, eles precisam dar duas informações, que é onde o veículo tá agora e e para onde o veículo vai.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Vinicius Rodrigues:** BSP precisa dessa informação e para fazer a baixa no gravame.

**Renan Santos:** Só para entender lá em Ast Vini, a gente tá falando de state, que é o campo que eu comentei,

**Vinicius Rodrigues:** A de é o original que aquele que a gente eh preenche baseado no birô

**Renan Santos:** é o que tá chamando de licenciamento, né?

**Vinicius Rodrigues:** emplacamento.

**Gustavo Bertolino:** Placamento

**Marcelo Rodrigues (Marcelinho):** Co. M.

**Renan Santos:** ememplacamento.

**Vinicius Rodrigues:** Isso.

**Renan Santos:** Tá.

**Vinicius Rodrigues:** Onde o tá emplacado hoje.

**Renan Santos:** Qual o campo que é o que a gente tá falando de licenciamento aqui?

**Vinicius Rodrigues:** Eh, vê se lá em cima, vê se temwers aí preenchido.

**Renan Santos:** Não tem.

**Vinicius Rodrigues:** É, mas é, mas tem, mas é porque talvez é porque esse aí não tá, não tá preenchido, tá?

  
  

### **01:12:11**

  

**Renan Santos:** Ele não tá preenchido porque ele só preenche depois da análise de formalização lá,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** né?

**Gustavo Bertolino:** S

**Vinicius Rodrigues:** Mas acho que é porque esse aqui só tá só não tá pegando. Enfim, quando tiver preenchido, vai ter um objeto chamado Adwers,

**Renan Santos:** Perfeito.

**Vinicius Rodrigues:** que é endereço licenciamento e dentro dele também temos F.

**Renan Santos:** Mas tá, o que a gente tá chamando de endereço de licenciamento não é usado para precificação. No.

**Vinicius Rodrigues:** Não, então é é usado se ele for preenchido, porque olha só, se você preencher o endereço de licenciamento, você vai definir um f de onde o veículo vai ser licenciado,

**Gustavo Bertolino:** O

**Vinicius Rodrigues:** correto?

**Renan Santos:** Certo?

**Marcelo Rodrigues (Marcelinho):** Ele vai ser licenciado no futuro. Uma promessa.

**Vinicius Rodrigues:** Ele vai ser licenciado e aí a gente já precifica baseado nesse novo endereço do licenciamento, entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso foi combinado com o cliente onde ele vai botar o carro.

**Vinicius Rodrigues:** É por isso que inicialmente isso,

**Renan Santos:** É, então é uma regra de precedência que a gente tem lá.

  
  

### **01:13:00**

  

**Renan Santos:** Se tiver address zero state,

**Vinicius Rodrigues:** isso precedência.

**Marcelo Rodrigues (Marcelinho):** Igualzinho.

**Vinicius Rodrigues:** Exatamente isso.

**Renan Santos:** eu uso address state.

**Vinicius Rodrigues:** Isso.

**Renan Santos:** E senão eu uso esse state aqui.

**Vinicius Rodrigues:** No fim da operação tem que ter as duas informações, tá? Lá no fim, lá no fim da esteira vai ter,

**Renan Santos:** Sim.

**Vinicius Rodrigues:** vai ter porque é,

**Renan Santos:** Os dois tem que tá certo,

**Vinicius Rodrigues:** tem que tá certo.

**Marcelo Rodrigues (Marcelinho):** UF confirmada.

**Vinicius Rodrigues:** É isso aí. É o F.

**Renan Santos:** não é? Tá certo.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** F confirmado.

**Renan Santos:** É isso.

**Vinicius Rodrigues:** você inicia uma confirmação no meio do caminho, troca para outra e aí é difícil de explicar.

**Renan Santos:** Tá, entendi agora. Tá. Então aqui nenhum outro dado é alterável nesse caso aqui, né? Todos eles são automáticos. Só placa aqui. Tá aqui.

**Vinicius Rodrigues:** É, o pessoal tava falando de alterar chassi e coa, mas a gente entendeu que não é agora, tá? É porque teve um cenário que chassi e co veio vazio.

  
  

### **01:13:40**

  

**Marcelo Rodrigues (Marcelinho):** Pirou tava zoando.

**Mateus Alcova:** É isso que eu comentar, cara.

**Marcelo Rodrigues (Marcelinho):** No.

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** Isso que eu comentar.

**Vinicius Rodrigues:** mas era foi uma exceção da exceção,

**Mateus Alcova:** É carro clonado.

**Vinicius Rodrigues:** né? Aquilo ali já é um a gente eh era car clonado porque cara,

**Mateus Alcova:** Os veras.

**Vinicius Rodrigues:** cadê o chassi? Mas a gente a gente sabe, né? Pirou, faz as pares de tela. Pode vir faltando mesmo. Só que a gente deixou, não sei, Marcelinho, deixou isso com prioridade baixa ali no na planilha, né? Da É,

**Renan Santos:** Mas esse Esse não é problemático para nós, cara,

**Vinicius Rodrigues:** não é isso também não.

**Renan Santos:** porque se editar esses dados não precisa rodar nada,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** é só registro,

**Marcelo Rodrigues (Marcelinho):** E

**Vinicius Rodrigues:** Cor e já não influencia em nada.

**Mateus Alcova:** Eh, o que eu tô pensando aqui e o valor do veículo,

**Renan Santos:** só coloca.

**Mateus Alcova:** pessoal. Eh, eu entendo que é naquele momento ali que o o cliente tá vai se cadastrar, ele coloca o veículo, a gente bate no birô, tal.

  
  

### **01:14:17**

  

**Mateus Alcova:** E isso aí é de acordo com a FIP,

**Vinicius Rodrigues:** Mhm.

**Mateus Alcova:** né, com os nossos birôs, né, esse valor,

**Vinicius Rodrigues:** Isso é o valor que é o valor que o birou o birô deu.

**Mateus Alcova:** tá? Então,

**Marcelo Rodrigues (Marcelinho):** Fala M.

**Mateus Alcova:** é sempre e isso aí, por exemplo, eh eu tenho o Cobert e o Marcelinho também tem um cobert. Aí eu pedi agora e o Marcelinho vai pedir no futuro, sei lá, ano que vem. Se ele pedir ano que vem,

**Vinicius Rodrigues:** Ahum.

**Mateus Alcova:** o essa precificação já vai estar atualizada, né? Se isso se o valor mudar,

**Vinicius Rodrigues:** Ah, vai tá,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** vai tá isso.

**Mateus Alcova:** Ya,

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** entendi. Então não é

**Marcelo Rodrigues (Marcelinho):** mas é é um bom ponto. Existe troca de modelo porque impacta na análise de crédito, né? Porque tem LTV e tal.

**Renan Santos:** Hoje não tem, tá?

**Vinicius Rodrigues:** Não tem hoje.

**Renan Santos:** Na nova pelo menos não tem. Na antiga, na antiga, acho que deixou de ter um tempo também, né?

  
  

### **01:14:57**

  

**Renan Santos:** Eles pararam de poder digitar os dados. Да.

**Marcelo Rodrigues (Marcelinho):** É, mas trocou garantia.

**Vinicius Rodrigues:** E e é e é possível ter um você você tá realmente o modelo tá errado,

**Marcelo Rodrigues (Marcelinho):** É, trocou garantia.

**Vinicius Rodrigues:** né? Porque lembra naquele esquema lá do Molicar versus FIP, a gente faz por aproximação. Eh, então pode ser que ness que a gente não alcance o veículo certo,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** mas eh é risco assumido.

**Marcelo Rodrigues (Marcelinho):** mas é risco assumido. Tipo, para um vai errar para cima, outro erro para baixo.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Na média estamos dentro, né? Mas eu acho que beleza,

**Vinicius Rodrigues:** Exatamente.

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** vamos seguir assim sem essa edição. Acho que não surgiu agora a necessidade porque aí eu fico em dúvida realmente se a gente vai um step muito específico, né? Nome de campo no step, cara,

**Vinicius Rodrigues:** É, é porque é

**Marcelo Rodrigues (Marcelinho):** mas é o único campo que vai impactar realmente é a placa, né?

  
  

### **01:15:41**

  

**Marcelo Rodrigues (Marcelinho):** É a única informação que causaria uma mudança da que vai ser interessante por flow.

**Vinicius Rodrigues:** uma baita mudança, né? Uma mudança específica desse campo.

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** Você não, a gente não precisa falar placa, né?

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Será que a gente não pode falar troca de garantia?

**Gustavo Bertolino:** eu acho que pode ser mais genérico. É,

**Mateus Alcova:** Eu volto em

**Gustavo Bertolino:** pode ser mais genérico,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** mas não vai ter como

**Mateus Alcova:** ser genérico.

**Marcelo Rodrigues (Marcelinho):** E vamos acet.

**Vinicius Rodrigues:** a tipo asset replace asset modificado, sei lá. Modificado não, porque você tá modificando o asset, né? Tem que ser troca de troca de garantia mesmo.

**Renan Santos:** Eh Ja.

**Marcelo Rodrigues (Marcelinho):** Então é que a ideia do step eh seria tipo, é bom, pode ser então change, né, para dar mais na cara, porque assim, tipo, ele já preenche, porque por que que a gente tá criando esses steps novos? Porque no leador já entrou tudo pronto, fosse steps prontos, né? E a gente tá reabrindo o step que foi criado no leador, por isso que a gente tá criando aqui, né?

  
  

### **01:16:36**

  

**Marcelo Rodrigues (Marcelinho):** Se a gente pensar do ponto de vista da arquitetura, né? Aqu eles eles não a gente não precisou criar o step porque ele já é criado ali de forme e já vem preenchido. Então o step ele leva mais o nome da informação. Ah,

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** você informou a placa do carro, você informou isso aqui, você informou aquele outro. E aí quando você tem uma mudança lá, você fala: "Compete". Opa, completei lá a informação da placa de carro. Então, por isso que não sei se eu change, sabe?

**Renan Santos:** Concordo.

**Gustavo Bertolino:** mas tá propondo de colocar uma o termo eh referindo placa, se referindo a placa mesmo.

**Marcelo Rodrigues (Marcelinho):** Isso, ó, por exemplo, license plate collecting customer mesmo, ó, esse nome que não sugi

**Renan Santos:** Faz sentido, cara, porque faz sentido por causa dos outros, tá? A gente tá considerando aqui dados que o usuário vai preencher, só que ele não preenche hoje.

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** Personal dele, ele preenche de formas, ele não pode editar, né?

  
  

### **01:17:25**

  

**Renan Santos:** Residenciadas, mesma coisa. É o usuário que tá preenchendo entre aspas aqui. O income dele é a mesma coisa. Alguém tá modificando por ele, mas é o usuário que informa a renda, coleta dele. E em relação ao veículo, o usuário não fala nada do veículo, a não ser a placa. Aí o que o Marcelin comentou,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** é só o campo de placa mesmo que a gente pede pro cliente hoje, pelo menos. É placa e débito, né? Mas aí acho que débito não entra aqui,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** o duro é que assim os steps são cross produto, né? Aí vem essa outra.

**Gustavo Bertolino:** Mas aí vai ter que entrar outros steps, caso outros produtos precisem dessa demanda cross.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Sì.

**Gustavo Bertolino:** Acho que

**Marcelo Rodrigues (Marcelinho):** verdade. Por isso que é melhor acho que botar lá esse cit,

**Renan Santos:** Agora

**Marcelo Rodrigues (Marcelinho):** porque se a gente colocar asset a gente vai lascar todo mundo.

**Mateus Alcova:** É, todo mundo vai querer usar, né, também, né, Marcelinho?

  
  

### **01:18:07**

  

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** E vaientar Uhum.

**Marcelo Rodrigues (Marcelinho):** mas a ideia é todo mundo usar assim, medida possível reaproveitar porque só reusa um nome, workflow é diferente.

**Gustavo Bertolino:** É, o workflow vai ser em outro workflow,

**Marcelo Rodrigues (Marcelinho):** Até pra gente padronizar o nome.

**Gustavo Bertolino:** talvez pode ser o mesmo step, mas vai ser um um outro workflow implementado mesmo.

**Renan Santos:** Ah, eu usaria.

**Mateus Alcova:** G.

**Renan Santos:** Então, cara,

**Mateus Alcova:** Ela

**Renan Santos:** se a gente quer deixar genérico,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** asset faz sentido. Só tem que ficar claro que não, nem preciso ficar claro que a gente tá falando, cara, asset collecting para auto é só o campo de placa,

**Marcelo Rodrigues (Marcelinho):** É, e o BFF que emite esse step,

**Renan Santos:** para home é só o endereço. Não sei.

**Marcelo Rodrigues (Marcelinho):** ele é só de alta ou ele é global?

**Renan Santos:** Pff hoje é específico.

**Gustavo Bertolino:** Ele é global, né? Porque vai ser o BFF do back do do backoffice,

**Renan Santos:** Ah,

**Gustavo Bertolino:** né?

**Renan Santos:** do global.

**Mateus Alcova:** é global.

  
  

### **01:18:48**

  

**Mateus Alcova:** Aí, Marcelinha, é um só para toda a aplicação.

**Marcelo Rodrigues (Marcelinho):** Então aí que o bicho pega, né?

**Mateus Alcova:** Como diferenciar, né? Você vai vai ter que talvez ali entender o product que ele tá trabalhando.

**Marcelo Rodrigues (Marcelinho):** É, é, é, poderia ser uma regra, né, lá dentro,

**Gustavo Bertolino:** Não,

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** porque aí hora meia M.

**Gustavo Bertolino:** mas aí cabe ao backoffice entender eh por tipo de produto, pelo type ali que ele tem,

**Mateus Alcova:** Eu

**Gustavo Bertolino:** dado que ele tem ele tem a a lapãos, ele vai diferenciar ali pro produto e se ele precisa abrir ou não sistem.

**Renan Santos:** Uma dúvida, o BCOF tá salvando direto na lap essa ST

**Vinicius Rodrigues:** Tá. Oi.

**Renan Santos:** BCOF tá criando essa step na LAP sem passar por Long Products?

**Mateus Alcova:** acho que sim.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Ah, não.

**Mateus Alcova:** Direto.

**Vinicius Rodrigues:** Isso.

**Mateus Alcova:** Isso.

**Renan Santos:** Sem passar por Long Products,

**Mateus Alcova:** Isso. Não, acho que é direto mesmo.

**Marcelo Rodrigues (Marcelinho):** isso é um problema.

**Renan Santos:** tá? Aí é o problema,

  
  

### **01:19:38**

  

**Marcelo Rodrigues (Marcelinho):** Hoje a gente não tem,

**Renan Santos:** tá? eh,

**Marcelo Rodrigues (Marcelinho):** hoje a gente não tem,

**Mateus Alcova:** É uma

**Marcelo Rodrigues (Marcelinho):** esse é o ponto que a gente tava conversando, lembra de ter um, ah, sei lá,

**Mateus Alcova:** camada.

**Marcelo Rodrigues (Marcelinho):** um sempre um end point e que aí

**Vinicius Rodrigues:** Uma camada centralizadora das plataformas, né?

**Gustavo Bertolino:** É porque assim é é step de customer,

**Renan Santos:** que é basicamente o local product

**Marcelo Rodrigues (Marcelinho):** distribui lá dentro.

**Gustavo Bertolino:** Ren. Então assim, os widgets já fazem isso hoje. Eles criam step de customer.

**Renan Santos:** não eu nem vejo problema, não vejo o problema do backofice colocar aqui, tá? Para mim a reação que é o problema, eh, eu posso criar uma step asset collection customer, ela vai, deixa eu até antes que eu esqueço aqui.

**Marcelo Rodrigues (Marcelinho):** Então, mas ó, vamos supor, asset, ela é disparada quando? Se você coloca ele genérico, quais dados disparam esse cara? pode variar por produto,

**Renan Santos:** Aí é,

**Marcelo Rodrigues (Marcelinho):** ponto de vista de alteração.

  
  

### **01:20:20**

  

**Renan Santos:** tá, aí o backoffice vai ter que vai ter que lidar com isso,

**Gustavo Bertolino:** saber qual é o produto que ele tá lhe dando Да.

**Renan Santos:** ele vai ter que saber. É, mas o que eu falo é tipo que a reação, a reação quem vai eh fazer é o orquestrador. Eu posso criar um asset de collecting customer hoje com status com status completed e o home vai pegar as diferenças, sabe? Se alguém terá um dado de home e é por acaso colocar asset de collect,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** não tem orquestrador de home ainda reagindo a isso. Então não é problemático, entendeu? Vai só talvez sujar entre aspas a láp deles lá.

**Marcelo Rodrigues (Marcelinho):** E

**Vinicius Rodrigues:** A gente não, a gente tinha alinhado um tempo atrás que a solução ideal não é o fronte emitir esses sinais,

**Marcelo Rodrigues (Marcelinho):** เ

**Vinicius Rodrigues:** né? É,

**Renan Santos:** Oi,

**Vinicius Rodrigues:** a gente é eh capturar que a lápis foi alterada lá no back end e o back e o low pr decidir se emite a step ou não.

  
  

### **01:21:06**

  

**Vinicius Rodrigues:** E aí eh se dessa forma já já resolve o nosso problema,

**Marcelo Rodrigues (Marcelinho):** Isto. M.

**Vinicius Rodrigues:** porque a gente vai ter a gente vai identificar essa edição dentro do contexto de auto, por exemplo,

**Renan Santos:** Так.

**Vinicius Rodrigues:** e ele que vai eh dizer se a permitida de acordo com que ele infere daqueles dados modificados. Não,

**Marcelo Rodrigues (Marcelinho):** Só tem um.

**Vinicius Rodrigues:** do que qual o problema?

**Marcelo Rodrigues (Marcelinho):** Se você faz isso de forma assíncrona, você aumenta a chance de não dar tempo do orquestrador perceber que foi dentro daquela aquele conjuntinho de step. Se eu t um delay no SQS que esse fluxo não chegou,

**Vinicius Rodrigues:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** o orquestrador, ah, não precisa reabrir porque não teve alteração.

**Renan Santos:** Mas aí a lógica C.

**Marcelo Rodrigues (Marcelinho):** É diferente do outro que tá na translação.

**Vinicius Rodrigues:** Mas hoje a gente já lida com esse risco, né?

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Não é porque porque quando você emite a step,

**Marcelo Rodrigues (Marcelinho):** não t

**Vinicius Rodrigues:** quando você salva e emite a step no backofice, você não tá garantindo que aqui que a gente já tá reagindo aquela modificação.

  
  

### **01:22:01**

  

**Vinicius Rodrigues:** Ele foi, aquela step foi enfilerada,

**Marcelo Rodrigues (Marcelinho):** isso. Mas enfelerada no orquestrador. É diferente o orquestrador entre orquestrador.

**Vinicius Rodrigues:** não enfile enfileirada no no na fila de steps. O orquestrador vai ler esse sinal quando essa essa essa step for processada.

**Marcelo Rodrigues (Marcelinho):** Isso, mas é um problema do orquestrador. Se ele der delay em uma coisa, ele vai dar delay em todos os staffs. Você concorda? Se não deu e deu problema,

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** ele vai dar problema em todo mundo. Então é é um atraso, é um delay.

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** Aí quando quando desenganchar lá, ele vai processando tudo e não tá dentro.

**Vinicius Rodrigues:** sim. É.

**Marcelo Rodrigues (Marcelinho):** O problema é você fazer isso de fora, aumentando um delay que esse sinal não chegou. Só precisa tomar cuidado para isso. Por isso que eu acho que esse daí tem que ser mais translacionado. Você precisa tá ali,

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** a não ser que a gente vá pelo caminho do DIF.

  
  

### **01:22:45**

  

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** Aí o DIF é mais seguro. O DIF pega o dado da atualizada, ele não pega assín. toma cuidado esses essas questões assíncronas da plataforma,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** porque esse aqui é crítico.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Você deixar de rodar uma validação que deveria é crítico,

**Vinicius Rodrigues:** é, mas lembrando que

**Gustavo Bertolino:** Mas por mas por que que isso o o processo por ser assim que geraria algum um problema no orquestrador, mas como

**Marcelo Rodrigues (Marcelinho):** porque orquestrador ele tem uma janela de leitura, por exemplo, ó. Lembra aquela atividade de formalização? naquela tempade de formalização,

**Gustavo Bertolino:** Uhum M.

**Marcelo Rodrigues (Marcelinho):** enquanto ele tiver lá dentro, ele tá monitorando, por exemplo, ah, daqui até aqui, ó, quando eu coloco o pending até eu completar, eh, eu te eu tenho alguma algum step emitido de complet de

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** alteração. Ah, não tenho. Ah, se eu não tenho, então beleza, eu posso parar de monitorar aqui porque eu já fui pra frente.

  
  

### **01:23:38**

  

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Ora

**Marcelo Rodrigues (Marcelinho):** precisa precisa vir rápido esse sinal porque senão o orquestrador não vai perceber. Ele tá avançando, o fluxo tá andando, entendeu?

**Gustavo Bertolino:** Mas ele pode avançar em decorrência de outro step que ficou completed.

**Marcelo Rodrigues (Marcelinho):** Se não chega isso de outras coisas,

**Gustavo Bertolino:** É isso.

**Marcelo Rodrigues (Marcelinho):** ó. Ele tá monitorando aqui, ó. Eh, então, por exemplo, eu tô fazendo as coisas, certo? E ele tá monitorando o seu.

**Vinicius Rodrigues:** M.

**Mateus Alcova:** Yeah.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** tive mudança ou não. Aí ele tá evoluindo lá no fluxo, tá no workflow, não chegou. O step chegou, mas teve delay. Ele tá avançando no fluxo, continua fazendo, passou no ponto onde era para fazer e fecha, gera o contrato. Gerou o contrato, não tem mais o que fazer. Se chegar agora, ele vai ignorar, porque eu não consigo nem cancelar contrato hoje.

**Gustavo Bertolino:** Mas então tem um problema aí nesse nesse salto de ir para contrato, né?

  
  

### **01:24:26**

  

**Gustavo Bertolino:** Ele não deve chegar para contrato se esse aqui não for completado, né?

**Marcelo Rodrigues (Marcelinho):** Não. Então, mas como é que ele sabe o esse step pode vir ou não? Esse é o problema. Você pode editar ou não esse essa esse dado?

**Mateus Alcova:** É porque é M.

**Gustavo Bertolino:** Ah, é, é porque entendi. É porque o a edição tá baseado em step, então a o fato de criar o step eh sensibiliza o orquestrador.

**Vinicius Rodrigues:** Eh, edição é síncrono, step é assíncrono, né? Eh,

**Gustavo Bertolino:** Entendi,

**Vinicius Rodrigues:** ele numa janela muito curta, você pode não receber esse sinal de edição.

**Gustavo Bertolino:** entendi. Para ele, o sinal de que algo foi editado é simplesmente a existência do step,

**Marcelo Rodrigues (Marcelinho):** Por isso que eu acho que sim,

**Gustavo Bertolino:** né? Abertura do step. Então, se ele não se ele não abrir para ele,

**Marcelo Rodrigues (Marcelinho):** por isso que assim do ponto de vista isso.

**Gustavo Bertolino:** é como se não tivesse havido uma edição, certo?

**Vinicius Rodrigues:** Na prática sim.

**Gustavo Bertolino:** Ah,

  
  

### **01:25:08**

  

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Por isso que do ponto de vista de eu quero garantir,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** o ideal é você fazer síncrono.

**Gustavo Bertolino:** sírono.

**Marcelo Rodrigues (Marcelinho):** Mas qual que é o o síncrono?

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Não, nem step, é você fazer o dif, porque aí eu paro o processo. Pera aí, ó. Vou dar uma pausa aqui. Vamos, vamos rever essa parada. Aí você compara, teve alteração desde a última análise? Ah, teve. Então tenho que reabrir. Então isso é seguro porque a plataforma já tá toda parada, travada. Você já travou todos os campos, tá tudo bonitinho. Você dá uma pausa geral no workflow,

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** valida e continua.

**Gustavo Bertolino:** Mas então a gente usaria o DIF do orquestrador ou o DIF,

**Marcelo Rodrigues (Marcelinho):** Não, não. Falando de solução ideal assim, mas não vamos por esse caminho, a gente vai por edição,

**Gustavo Bertolino:** tá?

**Marcelo Rodrigues (Marcelinho):** tá?

  
  

### **01:25:47**

  

**Marcelo Rodrigues (Marcelinho):** Que é aquele ponto que eu falei lá, se a gente quiser colocar um goleiro, a gente pode colocar um step adicional e tratar essa parada com DIF, mas talvez em One Products. One products fazer esse DIF.

**Gustavo Bertolino:** Isso é isso que isso que é complementar e me corrigir. O DIF, na verdade, ficaria centralizado em Long Products dentro do fluxo dele.

**Marcelo Rodrigues (Marcelinho):** Isso. Se fosse necessário, eu acho que vamos vamos fazer o simples agora e manda bala. Se a gente tiver algum problema nesse sentido, a gente rego ele.

**Renan Santos:** sobre o simples agora que eu ia falar, tá? E a gente não vai modificar nada disso que a gente tá falando, né? Aqui é uma ideia de que seria o o ideal, mas agora não é foco ainda, tá? Vamos guardar essa discussão para quando a gente tiver com mais,

**Marcelo Rodrigues (Marcelinho):** É. Угу.

**Renan Santos:** é difícil falar isso para tiver com mais tempo, que a gente nunca tem tempo para nada, mas quando a gente tiver olhar, não for olhar para isso de novo.

  
  

### **01:26:32**

  

**Renan Santos:** Mas acho que só para bater aqui, a gente segue então com income da collecting para aquela tarefa nova de income e asset income collecting customer e asset collecting customer pra questão do asset. Acho que faz mais sentido porque pode variar os campos, enfim, não é necessariamente streente. Não fica específico para para alto aqui que é mais um pouquinho mais genético.

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** Eu já editei aqui os dados da lista aqui. Tá, eu só queria confirmar umas coisas,

**Marcelo Rodrigues (Marcelinho):** Boa.

**Renan Santos:** aproveitar que a gente tá aqui, ver se vocês lembram, tá? Isso aqui tudo a gente já não usa mais, né? contraction boarding.

**Marcelo Rodrigues (Marcelinho):** É, então eu fiquei em dúvida nesse. A gente pode já excluir, né? Yeah.

**Gustavo Bertolino:** Ah, eu

**Renan Santos:** É porque teve uma época que a gente tava em transição e ainda tava usando lá em contrat ainda tava emitindo umas coisas assim, mas eu tô

**Gustavo Bertolino:** eu acredito que já esteja totalmente deprecado e sem uso, tá? inclusive lá na parte de de CRM, de gerar as as reglas de comunicação e etc.

  
  

### **01:27:29**

  

**Mateus Alcova:** Ne.

**Renan Santos:** tá

**Mateus Alcova:** É, eu lembro que o Renan até removeu da dashboard de steps lá. Nossa,

**Renan Santos:** a fechou.

**Mateus Alcova:** no data dog também até

**Marcelo Rodrigues (Marcelinho):** Boa.

**Renan Santos:** Então eu vou deletar porque o histórico é até legal ter, mas fica, você tem que ficar filtrando para não aparecer.

**Mateus Alcova:** ficar No.

**Renan Santos:** É ruim, cara. Confindo demais aquilo.

**Marcelo Rodrigues (Marcelinho):** Ah, v sair.

**Renan Santos:** Então tá fora. Aí uma dúvida em desenvolvimento. Vocês sabem o que que é isso aqui? enviar para crear

**Marcelo Rodrigues (Marcelinho):** Sei. Eu fiz um cadastro porque durante a conversa com análise de crédito, o time de análise de crédito, lembra que surgiu aquele negócio New Crédito, o New York Custom New York Customer retornou Grey Zone.

**Vinicius Rodrigues:** Sì.

**Marcelo Rodrigues (Marcelinho):** A gente teve um problema desse em produção. Pela primeira vez na história, ele retornou Greyzone. Aí o não sabia, ele ignorou, ele falou: "Pô, isso aqui não é uma resposta que eu quero".

**Mateus Alcova:** Que da hora,

  
  

### **01:28:15**

  

**Marcelo Rodrigues (Marcelinho):** Ele ficou lá parado,

**Mateus Alcova:** CR.

**Marcelo Rodrigues (Marcelinho):** travado.

**Gustavo Bertolino:** Caramba.

**Marcelo Rodrigues (Marcelinho):** Ele ficou lá parado esperando alguém aprovar ou reprovar e ficou travado o workflow. Aí foi perguntado, alguém perguntou lá, e aí o que que a gente faz desse caso? Aí o que que eles responderam? Tem que mandar para crédito quando for no our customer, entendeu? E aí eu coloquei só esse item pra gente lembrar que teria que ter um step

**Renan Santos:** tem que mandar Так.

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** adicional.

**Mateus Alcova:** tem que mandar para C quando é Gone. É isso.

**Marcelo Rodrigues (Marcelinho):** O time isso quando nor customer análises da Grayzone, a gente precisa eh validar com time de crédito alguma coisa. Hoje vai descartar, né? Hoje entendi que Grzone vai descartar. Eu não sei se nem se a gente mexeu nisso.

**Mateus Alcova:** Então você, eu lembro disso aí, você não tinha recomendado ir para erro pra gente reprocessar? Ah, que não é, daí não era,

  
  

### **01:29:00**

  

**Renan Santos:** vai reprocessar aberto,

**Mateus Alcova:** não faz sentido,

**Marcelo Rodrigues (Marcelinho):** É

**Mateus Alcova:** né?

**Renan Santos:** né?

**Mateus Alcova:** Não é não é erro em si, né? Mas eu lembro que tinha um cenário desse também de erro, né, Marcelinho, que tinha dado. E aí você tinha comentado de ir para error.

**Marcelo Rodrigues (Marcelinho):** customer analis.

**Renan Santos:** Serem isso aqui, né? Agora que eu vi que eu fiz os dois.

**Marcelo Rodrigues (Marcelinho):** Ué.

**Renan Santos:** Pera aí.

**Marcelo Rodrigues (Marcelinho):** X

**Renan Santos:** É que ele chama análises. É que eu tô tentando lembrar o padrão aqui. É porque a gente chama de análises backfice, né? É que ele veio primeiro, pô. Ele deveria ser validation, uma coisa assim,

**Marcelo Rodrigues (Marcelinho):** não tá na do lado,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** tá lado direita aí, ó. Customer análise automática. Esse é o nome que deveria ser.

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** É porque esse step é antigaço,

**Renan Santos:** é que tá.

**Marcelo Rodrigues (Marcelinho):** né? A gente ainda não renumiu

  
  

### **01:29:40**

  

**Renan Santos:** Então vai ser, poderia ser só a back aqui mesmo. Deixa eu botar

**Gustavo Bertolino:** Mas é a MTEP vai abrir uma tarefa de backofice e o time de crédito vai atuar nessa tarefa aí de backofice, é isso.

**Marcelo Rodrigues (Marcelinho):** isso é é só uma ideia assim pra gente discutir depois. Yeah. Isso não tava nem falado.

**Gustavo Bertolino:** É, eu quebraria em duas fases. Primeiro, tipo, faz o descarte e depois a gente trabalha nessa questão de gerar uma tarefa. Não,

**Marcelo Rodrigues (Marcelinho):** Não, isso é não. Isso aí não vai nem fazer agora.

**Vinicius Rodrigues:** É, já hoje,

**Marcelo Rodrigues (Marcelinho):** Isso aí é só uma conversa que a gente chegou lá para falar uma piada hoje.

**Vinicius Rodrigues:** hoje já descarta, né?

**Gustavo Bertolino:** hoje já descarta.

**Vinicius Rodrigues:** Hoje já descarta.

**Marcelo Rodrigues (Marcelinho):** Então eu não lembro se a gente ia dar. Eu não lembro se a gente alterou.

**Gustavo Bertolino:** Pelo que eu entendi que o Marcelinho falou,

**Vinicius Rodrigues:** É porque,

**Gustavo Bertolino:** ele não, o orquestrador nem sequer sabia o que fazer.

  
  

### **01:30:21**

  

**Vinicius Rodrigues:** deixa eu ver aqui. Teoricamente se ele só espera um approv, né? Qualquer coisa diferente disso.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que Gon não tá no qualquer, na verdade, não é qualquer coisa diferente disso, é um conjunto fixo,

**Vinicius Rodrigues:** Hum. Deixa eu dar olhadinha.

**Marcelo Rodrigues (Marcelinho):** senão ele simplesmente ignora.

**Gustavo Bertolino:** É, vou dar uma olhada aqui também.

**Marcelo Rodrigues (Marcelinho):** Eu acho que ele tá travando ainda, ignorando.

**Gustavo Bertolino:** Ele ignora igual error, talvez.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. Igualzinho.

**Vinicius Rodrigues:** Ah, pode crer.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Boa. Valeu,

**Renan Santos:** Deixei aqui então em backlog e analista de

**Marcelo Rodrigues (Marcelinho):** é, remove esse outro então.

**Renan Santos:** crédito. Revisa, não sei o que que eles fazem aqui,

**Marcelo Rodrigues (Marcelinho):** É põe finar,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** né? É o quê?

**Renan Santos:** O que que eles fazem aqui para para analisar? Bom, eles têm acesso aos dados. Eles podem tomar uma decisão,

**Marcelo Rodrigues (Marcelinho):** Isso eles eles fazem eles fazem alguma análise

  
  

### **01:31:26**

  

**Renan Santos:** tá? Só revisa e tá o número decisão.

**Marcelo Rodrigues (Marcelinho):** aí.

**Renan Santos:** Ô, e aí o aqui é o meu customer

**Marcelo Rodrigues (Marcelinho):** Então aí eu não sei o que que eh que seria não é grade não. Aí é approved ou rejected,

**Renan Santos:** dependência, né?

**Marcelo Rodrigues (Marcelinho):** não é?

**Renan Santos:** Não vai para não pro reject aqui, ó, que é o step status dele.

**Marcelo Rodrigues (Marcelinho):** Ah, aí a dependência. Ah,

**Renan Santos:** Aqui é dependência,

**Marcelo Rodrigues (Marcelinho):** desculpa. Ah,

**Renan Santos:** ele só cai aqui quando for no dependência de input

**Marcelo Rodrigues (Marcelinho):** sim, sim, sim. Aí

**Renan Santos:** não responsável. Eh, não sei quem que é os responsáveis lá sola de prof.

**Marcelo Rodrigues (Marcelinho):** é Beovs.

**Renan Santos:** Ah, tá com uma interrogação maioria deles.

**Marcelo Rodrigues (Marcelinho):** É, é o, é Beovofice, né? Eu coloquei, mas acho que os primeiros lá coloquei backofice, você não entendi que o responsável

**Renan Santos:** Ah, deixa esses campos aqui uma hora. A gente não é a

  
  

### **01:32:17**

  

**Marcelo Rodrigues (Marcelinho):** é tipo qual o sistema que lida com isso. Então é,

**Renan Santos:** própria lap.

**Marcelo Rodrigues (Marcelinho):** olha, ó, ali embaixo, ó. Bec platform, tá vendo?

**Renan Santos:** Não, não, mas aqui não é tarefa de backofice. Tarefa de backofice. Ah,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** tem uma aqui,

**Marcelo Rodrigues (Marcelinho):** os de baixo. Isso.

**Renan Santos:** ó.

**Marcelo Rodrigues (Marcelinho):** Esse aí, ó. Backoffice.

**Renan Santos:** Tá,

**Marcelo Rodrigues (Marcelinho):** Masoffice platform não lida com customer.

**Renan Santos:** pode ser.

**Marcelo Rodrigues (Marcelinho):** Ah, lida porque esses daí acho que são os dees com o nome trocado, sei lá. Ah,

**Vinicius Rodrigues:** Qual?

**Marcelo Rodrigues (Marcelinho):** não é income data collecting customer.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Ah, tá certo.

**Renan Santos:** tá bom.

**Marcelo Rodrigues (Marcelinho):** É porque o backoffice é, apesar dele ser customer, é só o comercial que faz. É isso aí.

**Renan Santos:** É que que é que é o responsável, sistema responsável por resolver Cross aqui.

**Marcelo Rodrigues (Marcelinho):** Estão isso? Acho que vai até renomear a coluna sistema responsável.

  
  

### **01:33:05**

  

**Marcelo Rodrigues (Marcelinho):** Aí ficou mais claro. Ah, é, ele ele retorna. Boa. Ah, então já já então acho que já corrigiram, né? Alguém subiu o PR lá.

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** Acho que já então

**Renan Santos:** Fechou. Então esse aqui morre.

**Marcelo Rodrigues (Marcelinho):** corre.

**Renan Santos:** Já tem aqui um em backlog. Eu botei backlog, mas não tá em backlog de verdade, né? Porque a gente não criou o tesque, né? Fica aqui uma hora a gente olha e lembra.

**Marcelo Rodrigues (Marcelinho):** É, fica aí só para, né?

**Renan Santos:** Aí eu queria só ver esses esses aqui, ó, que tá em desenvolvimento, tá mesmo? Biométric validation automatic. Esse aqui é os novos que o time de Trust tava fazendo,

**Vinicius Rodrigues:** Já tá em PR.

**Marcelo Rodrigues (Marcelinho):** Já tá em prod.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que já morreu, né? O document validation aí com o nome antigo.

**Gustavo Bertolino:** M.

**Renan Santos:** Procamente esse aqui, né? Esse vermelho será substituído.

  
  

### **01:33:46**

  

**Marcelo Rodrigues (Marcelinho):** Esse já morreu

**Renan Santos:** Vamos lá para fix. Aí você é produção. Deixa eu fazer um esquema aqui. Você é produção também.

**Marcelo Rodrigues (Marcelinho):** aqui.

**Renan Santos:** Beleza. Esse aqui substituiu aquele anterior. Esse aqui é um novo que não existi.

**Gustavo Bertolino:** É, mas tem que deletar os de cima, né?

**Renan Santos:** Não, esses aqui existem que eles são customer ainda, né?

**Gustavo Bertolino:** Ah,

**Renan Santos:** Eles eles ainda existem.

**Gustavo Bertolino:** verdade.

**Renan Santos:** É que o que que rolou aqui, tá? Vou até dar um conttrl Z para ficar mais claro. A gente tinha o ident docum validation, a gente criou uma step nova, né? para botar automático. A gente aproveitou que ia modificar para colocar automático. Então esse de cima deixou de existir que era o validation. Mas na prática ele mudou pouca coisa, até não foi colocado na descrição aqui. Ele passou a fazer mais coisa, mas era a mesma lógica ainda, era validação de documento.

**Gustavo Bertolino:** Sì.

**Renan Santos:** E o biometrix não existia.

  
  

### **01:34:41**

  

**Renan Santos:** Esse aqui era novo. Biométric validation automática. que mudou

**Marcelo Rodrigues (Marcelinho):** A gente aproveitou para renomear o nome certo.

**Gustavo Bertolino:** О.

**Renan Santos:** aqui. O que que é a dúvida que tá vermelhinha?

**Marcelo Rodrigues (Marcelinho):** Eh, a gente tem que lembrar disso daí, ó. Quando fizer, quando fizer refluxo, a gente precisa lembrar disso, ó, desse step depois do proposal review custom, porque ele vai completar,

**Renan Santos:** Se fiz

**Marcelo Rodrigues (Marcelinho):** ó. É porque esse esse daí tá grande, cara. Analisei antes. Eu tava conversando com o André e eu expliquei para ele como é que funciona o fluxo. Ele falou: "Putz, ó, então o proposal, o proposal review customer, ele pode alterar a quantidade de proposta, entendeu? Então acho que esse cred car análises aí, o ideal ele tá para baixo, ele ser movido para depois do proposal review custom mesmo.

**Gustavo Bertolino:** M.

**Renan Santos:** Ele já não tá assim na prática, apesar da gente não ter operado aquilo.

**Marcelo Rodrigues (Marcelinho):** Eu acho que não, viu?

  
  

### **01:35:39**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que ele tá esperando o outro.

**Renan Santos:** Porque ele era ele já era pós assinatura, né? E a gente criou as steps,

**Marcelo Rodrigues (Marcelinho):** Ele era após a assinatura.

**Renan Santos:** ele já era antes, acho.

**Gustavo Bertolino:** Não, ele é antes. Ele é, ele é antes, ele é depois de formalização. E antes dessas etapas de revisão de proposta e de contrato,

**Renan Santos:** É, eu tô na dúvida se ele tá assim hoje em produção, rodando antes mesmo, mas dá para confirmar num link pago. Eu não vou conseguir achar um aqui, mas a gente pode pegar o histórico.

**Vinicius Rodrigues:** Como é que é? Desculpa. Crat card é depois de formalização, né?

**Gustavo Bertolino:** isso.

**Renan Santos:** Não, beleza.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** A dúvida é,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Mas é da assinatura.

**Renan Santos:** a dúvida é se ele tá rodando antes disso tudo aqui, ó, porque o proposito review customer tá aqui. A gente tem externo skip,

**Vinicius Rodrigues:** É antes,

**Renan Santos:** ele tá rodando antes.

**Vinicius Rodrigues:** porque essas steps aí a gente botou tudo naquele run aí de de contrato.

  
  

### **01:36:36**

  

**Vinicius Rodrigues:** Então, primeiro a gente roda credit card,

**Renan Santos:** Tá,

**Vinicius Rodrigues:** depois tudo relacionado a contrato. Aí vem bank slep e externo e tudo mais.

**Renan Santos:** então, mas é que isso aqui não é relacionado ao contrato ainda, né? Contrato é aqui, ó, no contrato generation. O que o Marcelinho tá falando é que talvez isso aqui deveria estar tipo aqui, ó.

**Marcelo Rodrigues (Marcelinho):** Isso, exato. Depois do proposal review,

**Vinicius Rodrigues:** Isso pode ser.

**Renan Santos:** Mas hoje é um problema por mesmo, Marcelinho só você comentou,

**Marcelo Rodrigues (Marcelinho):** porque ele pode mudar. É, mas aí imediatamente, ó, é depois do formalization análisis,

**Renan Santos:** mas ele pode mudar o que que essa etapa faz necessariamente ele vai ver se lá no começo eu marquei sim,

**Marcelo Rodrigues (Marcelinho):** eu ver se é apto,

**Renan Santos:** mas a o valor o valor da oferta faz diferença para ele.

**Marcelo Rodrigues (Marcelinho):** acho,

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** pelo que eu entendi, sim. Aí precisava só validar com com o PM lá,

**Gustavo Bertolino:** Так.

**Marcelo Rodrigues (Marcelinho):** se porque ele falou que assim tem meio que uma ah é elegível cartão de crédito e aí ele manda esses dados para lá Yeah.

  
  

### **01:37:28**

  

**Vinicius Rodrigues:** É porque primeiro ele é pré-elegível e aí na no na na tela de oferta ele ele ele define o optim se ele quer ou não. Aqui é é análise análise final para entender se ele é legível ao cartão ou não. Inicialmente o cliente optou, mas a análise ainda tem que acontecer.

**Gustavo Bertolino:** Mas se ele alterou a proposta, ele vai ele ele vai reabrir o a step de formalização novamente. Ele poderia reabrir também a de de de análise de crédito.

**Vinicius Rodrigues:** É, acho que não tem problema, né, para repassar passar múltiplas vezes,

**Marcelo Rodrigues (Marcelinho):** Então não sei.

**Vinicius Rodrigues:** né? É, tem que confirmar com eles, né?

**Marcelo Rodrigues (Marcelinho):** Aí eu não sei se eles têm de potência lá.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Acho que o correto mesmo era a gente jogar mais paraa frente que acho que não teria problema.

**Vinicius Rodrigues:** é bom ponto.

**Marcelo Rodrigues (Marcelinho):** Seria mais simples do que reabrir esse step,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Deixar pro Vini.

**Marcelo Rodrigues (Marcelinho):** Porque aqui, ó, é ele ele chama imediatamente antes do antes do contract chain runner.

  
  

### **01:38:26**

  

**Renan Santos:** E o isso tudo tá dentro desse contemp

**Marcelo Rodrigues (Marcelinho):** Então isso que é estranho, ó. Formalization análise. Eu acho que esses daí estão tudo dentro do cha do ou sales contact e o cred car. Eu acho que estão dentro do Ah, não.

**Renan Santos:** Tá vendo?

**Marcelo Rodrigues (Marcelinho):** Formalization backofice loop, né? Tá dentro do formalization backofice loop esse cara.

**Vinicius Rodrigues:** Mas é porque esses Q tá tá depois da assinatura porque é de fato depois da assinatura. Lembra que primeiro o cliente assina o contrato, depois que a gente vai tratar IQ e Q externa.

**Gustavo Bertolino:** É, na verdade são dois momentos, né? A gente tem um momento ali de Eh,

**Marcelo Rodrigues (Marcelinho):** Ah, não. Escape não. Que beleza. Па по F.

**Vinicius Rodrigues:** Fala aí.

**Gustavo Bertolino:** a gente tem dois momentos para validação do do skip de que a gente tem após a etapa de

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** formalização, quando roda a política de contrato e depois a gente tem o pós-assinatura.

  
  

### **01:39:15**

  

**Vinicius Rodrigues:** Boa. Да.

**Marcelo Rodrigues (Marcelinho):** Não, não, tá certo. Eu já fiquei em dúvida naqueles outros de cima ali, ó. O antes do Mas o CR car tá nessa posição que você colocou mesmo. L. Tá certo.

**Renan Santos:** Beleza.

**Gustavo Bertolino:** Isso

**Renan Santos:** Aí só o ideal seria talvez ficar para baixo aqui, né?

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver. Ele tá no Não tá certo

**Gustavo Bertolino:** é que na época que a gente fez essa edição de proposta,

**Marcelo Rodrigues (Marcelinho):** agora.

**Gustavo Bertolino:** é que o é que a edição de proposta fosse logo depois de formalização de da etapa da etapa de formalização, como imediatamente depois tem a análise de crédito. a gente colocou logo depois desse step de análise de crédito, porque não foi colocado na época pra gente nenhum nenhum requisito para que ele seja fosse depois, né?

**Marcelo Rodrigues (Marcelinho):** É que tá no o proposal review customer tá dentro do change cont do contract realmente. É, esse é o ponto mesmo.

**Renan Santos:** Pô, vou pegar essa mensagem do Vini das 11:33, ó.

  
  

### **01:40:20**

  

**Renan Santos:** Vamos esperar o problema enquanto não não parece que não rolou o problema.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Se eles trouxerem com problema,

**Marcelo Rodrigues (Marcelinho):** é s.

**Renan Santos:** a gente atualiza. Então, mas deixa a marcação aqui. Não vou tirar. Eh, boa. Fechamos aqui. Isso. Ah, que que eu i falar? Ah, tá. Ah, daqui a gente então cria as tes que a gente tava conversando, tá? A gente já tem os nomes das steps,

**Marcelo Rodrigues (Marcelinho):** Tá naquela planilha,

**Renan Santos:** nomes novos aqui.

**Marcelo Rodrigues (Marcelinho):** né, de edição, né,

**Renan Santos:** Isso tá na planilha aqui. Ah,

**Marcelo Rodrigues (Marcelinho):** de estimativo.

**Renan Santos:** o isso que eu que eu tava escrevendo antes, tá aqui. Deixa eu mandar o link para vocês queerem ver aí.

**Marcelo Rodrigues (Marcelinho):** A minha mão vem tem uma volta dele aqui.

**Renan Santos:** Eu não vou poder ficar por dele. Acho que não precisa de minha dúvida técnica ali, né?

**Vinicius Rodrigues:** Não, não precisa. Renan. É técnica, é mais coisa técnica.

  
  

### **01:41:05**

  

**Renan Santos:** Fechou. Aí eu só queria trazer a a essa questão da atenção das tesques aqui. Vocês querem já ver o que tá aqui? Vocês mesmos mesmo criam ali as duas com base no que a gente trouxe?

**Gustavo Bertolino:** É,

**Renan Santos:** Gustavo

**Gustavo Bertolino:** podemos podemos criar sim. Só, só indica pra gente o que que cada um vai pegar, ô Renan, pra gente meio que se já se dividir e criar as tesques ali.

**Renan Santos:** podem podem se dividir dois ali. Eu acho que o que tá disponível já para fazer é essa aqui, que são um dos dados de renda do backofice e tal, que daí é backoffice front BFF, que é o que a a permitir editar lá, né, os dados de renda. E esses dois de baixo aqui já estão prontos também, que na tarefa trip validation a gente sincronizar as rendas e a regra inclou um propôo lá para pegar renda confirmado. Enfim, esses esses três itens estão prontos já. Acho que vocês conversaram aí ver que cada um pode puxar, tá? Tirei as três tesques ali.

  
  

### **01:41:55**

  

**Renan Santos:** Essas não têm bloqueio. A princípio, essas dois Aqui ela tem bloqueio do que o V tá fazendo lá, teoricamente, cara.

**Mateus Alcova:** Tak. compartilha na planilha.

**Gustavo Bertolino:** tá compartilhando aí,

**Mateus Alcova:** Tá?

**Renan Santos:** Ah, boa.

**Mateus Alcova:** Eh,

**Renan Santos:** Foi mal.

**Gustavo Bertolino:** cara.

**Renan Santos:** Tá aqui,

**Mateus Alcova:** tranquilo.

**Renan Santos:** ó.

**Mateus Alcova:** Eh,

**Renan Santos:** Então, a um aqui embaixo já tá disponível,

**Mateus Alcova:** então a um Aham.

**Renan Santos:** a TR e a qu também. Eh, aí dá para pegar o resumo do que a gente conversou aqui depois, tá? Que aí ajuda um pouquinho para dar descrição da tes ali.

**Mateus Alcova:** Sim. Uhum.

**Renan Santos:** Só essa dois que eu tenho dúvidas ainda se a gente já poderia puxar, tá? Porque essa parte da reanálise ainda tá um pouco preso ali com o que o vídeo tá fazendo,

**Vinicius Rodrigues:** Não dá.

**Renan Santos:** tá?

**Vinicius Rodrigues:** É a a spike você fala,

**Renan Santos:** Então eu deixaria para depois esta.

**Vinicius Rodrigues:** né?

**Renan Santos:** É,

**Mateus Alcova:** É.

**Vinicius Rodrigues:** É,

**Renan Santos:** eu eu já eu já não vejo mais um spike porque a gente vê que fechou o escopo,

  
  

### **01:42:29**

  

**Vinicius Rodrigues:** cara, eu não, eu não,

**Renan Santos:** que eu fechou.

**Vinicius Rodrigues:** eu não fecharia escopo sem passar pelo time de crédito, cara. sem hã

**Renan Santos:** Então acho que é levar para eles a a essa essa definição aqui que a gente fez, tá? se faz sentido para eles ou não.

**Vinicius Rodrigues:** ele sempre tem algum ponto, algum uma visão, alguns pontos que a gente não enxerga porque a gente não tá no dia a dia da operação ali.

**Renan Santos:** Boa. Eu sugiro que um pegue as três e a quatro, que é tem relação, né, as duas tescas aqui, e outro pegue a um aqui, tá? da parte da edição para criar tesque ali e já puxar o desenvolvimento. Aí a dois a gente segura um pouco até avançar um pouquinho ali no que faz.

**Gustavo Bertolino:** Uhum. Eu posso pegar essa um aí? E aí o Mate ficaria com a três e a qu?

**Mateus Alcova:** Bo pode Ja.

**Gustavo Bertolino:** Pode ser, Mat. Beleza.

**Vinicius Rodrigues:** A quatro, Marcelin tá puxando não ou você ainda não começou, Marcelin?

  
  

### **01:43:26**

  

**Marcelo Rodrigues (Marcelinho):** Não comecei.

**Renan Santos:** Mas pretende puxar você mesmo ou a gente pode dividir?

**Marcelo Rodrigues (Marcelinho):** Ah, não, desculpa. Ah, então eu mais ou menos eu puxei mais ou menos uma,

**Vinicius Rodrigues:** A de precedência

**Marcelo Rodrigues (Marcelinho):** tá um pouco diferente a solução. É tipo, mas eu posso passar o contexto aqui.

**Vinicius Rodrigues:** é simples,

**Marcelo Rodrigues (Marcelinho):** Deixa eu ver.

**Vinicius Rodrigues:** né? da precedência pro renda confirmada invés

**Marcelo Rodrigues (Marcelinho):** Isso eu tenho, é que assim, tá feito o discover, né? Eu não não criei nada ainda. Ainda precisava fazer grillo, essas coisas lá, refinamento, né? Para para que gerar o car não gira.

**Renan Santos:** Pô, passa o contexto pro master al master gera. o a

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Gustavo Bertolino:** Essa um aí, o o campo de detalhamento é obrigatório, mas obrigatório aparecer no backoffice. É isso.

**Renan Santos:** detalhar. Na verdade você, o que vai rolar aqui é aquela edição.

**Gustavo Bertolino:** Isso.

**Renan Santos:** Cadê meu lead para eu prova?

**Gustavo Bertolino:** Se a renda for instável, eu preciso mostrar esse campo de detalhamento eh como obrigatório.

  
  

### **01:44:25**

  

**Gustavo Bertolino:** Eh, eu preciso mostrá-lo em algum lugar.

**Renan Santos:** É, ó,

**Gustavo Bertolino:** Queria entender.

**Renan Santos:** o que você vai fazer é isso aqui, ó. Você vai ter aqueles três campos. Deixa eu dar um, cadê aqui, dados profissionais? Deixa eu abrir aqui. Você vai ter esse nesse mesmo modal e já tem dados pessoais e dados de contato.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** Você vai incluir o dados profissionais aqui embaixo ou no meio. Você tem que ver com a Érica lá no estilo, é a ordem, enfim.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** Mas aí inclui esses três campos, três campos que eu falo é renda mensal, situação profissional e detalhamento da atividade profissional, tá? O detalhamento da atividade profissional, ele Ele é obrigatório condicional ao que for escolhido

**Gustavo Bertolino:** Ah, tá condicionado a ao tipo de de profissão.

**Renan Santos:** ali, ao tipo de situação profissional.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Situação profissional instável, o detalhamento passa a ser obrigatório. Se ele já tiver preenchido, ele vai obrigatório de fronte mesmo aqui, tá? Ele só precisa ter alguma informação.

  
  

### **01:45:15**

  

**Renan Santos:** E aí não precisa ter regra de quantidade nem nada. Acho que a gente nem faz isso lá no front, tá? Basta que ele seja preenchido. Eh, se for CLT ou não, aí não precisa ser required. Ele pode seguir, ele pode ser cadastrado igual. O campo aparece ainda, fica disponível sempre, mas ele não precisa ser obrigatório, ele pode ser salvo como vazio.

**Gustavo Bertolino:** M.

**Renan Santos:** Essa aqui é a regra de detalhamento, tá? E os outros dois campos daí é o padrão ali, um de valor, né? Pode reduzir e aumentar. E CLT é o seletor, o mesmo seletorzinho que tem aqui. Na prática, uma cópia do tá aqui, tá? Isso aqui já, ah, isso aqui não é seletor, né? Mas ele tem que fazer o seletor com todas as opções lá, tá? Não sei se no backof stand, tem que só verificar se ele já tem essa, deve ter um enum que ele traz aqui, né? Então é basicamente fazer um um selectaria

**Vinicius Rodrigues:** Pô, agora, agora nessa tela aí, Renan, o ali tem um campo editar que é editar, é edição de todo esse bloco aí, né, que inclui dados pessoais, dados profissionais e contato.

  
  

### **01:46:03**

  

**Vinicius Rodrigues:** O formulário de edição de dados profissionais vai entrar aqui dentro desse mesmo for.

**Renan Santos:** no mesmo, cara. Pelo que eu entendi, acho que foi o Marcelinho que falou para mim disso, né? Eu até falei para ele que devia estar separado, mas se ficar separado e ficar um clique para cada um e assim dá mais trabalho,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** sabe?

**Vinicius Rodrigues:** então um cuidado que tem que ter é que na hora que for, na hora que for eh, que salvar, como são como a gente emite sinais diferentes, né, dentro desse mesmo formulário, a gente tem que primeiro identificar o que mudou. Se mudou residência,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** emite residência, pô. E não,

**Renan Santos:** É,

**Gustavo Bertolino:** Sinal que você fala é o step,

**Vinicius Rodrigues:** e não a todo momento.

**Marcelo Rodrigues (Marcelinho):** Mas hoje tá conseguindo assim,

**Renan Santos:** já isso já já acontece isso hoje,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Oi.

**Marcelo Rodrigues (Marcelinho):** Isso

**Gustavo Bertolino:** sinal que você fala.

**Renan Santos:** né?

**Vinicius Rodrigues:** Não,

**Renan Santos:** Desculpa.

**Vinicius Rodrigues:** aí não acontece porque aí é só dados pessoais,

  
  

### **01:46:40**

  

**Mateus Alcova:** Что?

**Vinicius Rodrigues:** né? Mas você vai adicionar o os campos de residência agora.

**Renan Santos:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** não,

**Vinicius Rodrigues:** Residência não, de renda,

**Marcelo Rodrigues (Marcelinho):** mas mas funciona assim,

**Vinicius Rodrigues:** perdão.

**Marcelo Rodrigues (Marcelinho):** porque quando você edita, inclusive até naquela outra tela, acho que eu padr em todas as telas isso, na outra tela lá,

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** se você editar o nome, porque tem um nome, sabe aquela outra tela do visualizador de LAP lá,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** eh, tem o, aliás, da de lap não da tesquec do Becof. O datask do backoffice você edita, tem nome, e-mail e telefone. Se você edita só o nome, ele não emite nenhum step. Se você edita só o telefone,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** ele emite o step.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Então é só lembrar desse desse cuidado de agora com com renda também,

**Renan Santos:** sim.

**Vinicius Rodrigues:** né?

**Renan Santos:** Ô,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** tem que replicar para cá também, né? Para essa mesma tela aqui.

  
  

### **01:47:24**

  

**Marcelo Rodrigues (Marcelinho):** Replica aí.

**Renan Santos:** Então, resumindo,

**Mateus Alcova:** Оку.

**Renan Santos:** se alterar dados pessoais aqui, nome completo, dados de contato e tal,

**Marcelo Rodrigues (Marcelinho):** Oh.

**Renan Santos:** a gente roda aquela step personale.

**Gustavo Bertolino:** Eh,

**Renan Santos:** Quando você colocar o de renda, se alterar renda, vai criar step de renda, se alterar dados pessoais, vai criar de dados pessoais. Quando entrar o endereço, que acho que é na mesma tela aqui, deixa eu confirmar. É, ó. dado de endereço que vai, inclusive dado de endereço é o que tá quase pronto. Você falou, né,

**Vinicius Rodrigues:** Isso. Ué.

**Renan Santos:** não tá no mesmo modal,

**Vinicius Rodrigues:** Aí você tá em stagem.

**Renan Santos:** station não tá no mesmo modal.

**Vinicius Rodrigues:** É. É que talvez o PR do Luiz não esteja em stagem.

**Marcelo Rodrigues (Marcelinho):** Alguém hoje?

**Vinicius Rodrigues:** Alguém matou.

**Renan Santos:** Ah, tá beleza. Mas ele já tá no mesmo modal fazer Isso, né?

**Vinicius Rodrigues:** Isso deveria

**Renan Santos:** Pô, então vai vai fazir essa lógica. Ele só vai entrar os campos de renda com a mesma lógica.

  
  

### **01:48:04**

  

**Renan Santos:** Quando alterar um de renda, cria step de renda.

**Marcelo Rodrigues (Marcelinho):** Ah, pronto. Esse aí, esse ah, dados de contato. É, por exemplo, ó, se você alterar o nome, ele não pode emitir step. Se você alterar só o nome aí, ó,

**Renan Santos:** Step de personal,

**Marcelo Rodrigues (Marcelinho):** ele tá funcionando assim.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Não, o nome não altera. O nome você pode alterar, ele não gera step. Nome você pode alterar,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** não precisa processar nada.

**Renan Santos:** Mas aí também eu falho lá o nosso nosso nome de step.

**Gustavo Bertolino:** É, então em qual situação vai vai gerar o step de data eh collecting?

**Marcelo Rodrigues (Marcelinho):** Quando mexer o dado de contato,

**Renan Santos:** Ah, putz, acho que teria que ser contact,

**Marcelo Rodrigues (Marcelinho):** é e-mail,

**Renan Santos:** então,

**Marcelo Rodrigues (Marcelinho):** na verdade é e-mail.

**Renan Santos:** né?

**Gustavo Bertolino:** Ah\!

**Marcelo Rodrigues (Marcelinho):** E-mail ou telefone só que emite

**Mateus Alcova:** Чакай.

**Renan Santos:** Talvez deveria ser step de eh de ser contat aqui.

  
  

### **01:48:51**

  

**Renan Santos:** Então em vez de personal, porque personal para mim era qualquer dado pessoal ali, cara.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** é personal data collect.

**Renan Santos:** Ia gerar esse nome é dado pessoal,

**Marcelo Rodrigues (Marcelinho):** Não deito.

**Renan Santos:** né?

**Gustavo Bertolino:** É, você tá falando que deveria ser contact, né? Renan.

**Renan Santos:** Então é que na minha cabeça se eu deveria se eu editar nome data de nascimento e automático, estado civil, por exemplo, gênero, a gente não usa a maioria desses campos. Qualquer um que fosse ditado era aquela steppa personal dele. Tudo isso aqui é personal dele.

**Marcelo Rodrigues (Marcelinho):** Sim. É porque ficou com o nome,

**Renan Santos:** Homem tá no boleto.

**Marcelo Rodrigues (Marcelinho):** realmente o nome tá muito abrangente, né?

**Renan Santos:** Talvez ali deveria ser para dados profission,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** dados dados de contato, um específico del de contact dele.

**Marcelo Rodrigues (Marcelinho):** Então é que é é enfim, é porque assim varia por produto também,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** É porque inicialmente ia incluir é o nome,

**Gustavo Bertolino:** aí,

**Marcelo Rodrigues (Marcelinho):** Beleza.

  
  

### **01:49:41**

  

**Vinicius Rodrigues:** né? É no meio do caminho que o pessoal falou:

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** "Não, o nome não, não precisa".

**Marcelo Rodrigues (Marcelinho):** não precisa. É exato.

**Vinicius Rodrigues:** Aí já tava feito.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** mas volta,

**Marcelo Rodrigues (Marcelinho):** por causa disso.

**Gustavo Bertolino:** volta lá na tela de edição, Renan. Eh, se se for alterado algum eh o dado de renda ali embaixo na parte de dados profissionais, vai gerar tem que gerar o step lá de de encâmbio.

**Renan Santos:** Vinicius isso.

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Só se só se você identificou um dif ali na informação, né? O dado no tem um dado recém imputado. Да.

**Renan Santos:** Isso. Por exemplo, se eu trocar aqui,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** ó, ele é esperto, cara. Ele sabe quando eu botei o nome que já tinha aqui? Se eu botar um alteração, ele vai salvar dado. Como é seu nome, pelo que eu tô entendendo o que o Marcelinho falou, então não vai gerar step personal dele.

  
  

### **01:50:34**

  

**Marcelo Rodrigues (Marcelinho):** Isso não vai.

**Renan Santos:** Agora se eu terar nome e telefone

**Vinicius Rodrigues:** M.

**Renan Santos:** de 8 9 8, eles ele gera step. Se eu terá e-mail, gera step. Se eu não terá nome, terá um dos dois campos, ele gera step. Se eu não alterar nada disso aqui, vamos dizer que já tem o campo de endereço aqui e alterar só o endereço, vai fazer aquela step que é a residencial collecting customer, ela que vai ser emitida. Yeah. Se eu não terar mais nada,

**Gustavo Bertolino:** Você

**Renan Santos:** é só alterar o dado de renda, que é o meu renda profissional aqui, dados de renda mensal, vai gerar só step de encâmbio. Então o botão salvar é o mesmo para tudo, mas de acordo com os dados que foram alterados, ele vai decidir qual que é a step que é gerada.

**Gustavo Bertolino:** não altera a renda, mas altera a situação profissional. Aí cai naquele naquele condicional.

**Renan Santos:** Aquela aquela regrinha lá, se a se mudar de renda instável para estável, aí tem que rodar stack. Se não mudar, não faz diferença.

  
  

### **01:51:29**

  

**Vinicius Rodrigues:** Muita complexidade no front, hein? É isso. É regra de negócio,

**Mateus Alcova:** É,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** leva lá pro BFF,

**Gustavo Bertolino:** Pois é.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Igor.

**Marcelo Rodrigues (Marcelinho):** então isso tem problema

**Mateus Alcova:** Leva pro BFF.

**Gustavo Bertolino:** Ah, sim.

**Mateus Alcova:** Isso aí é,

**Gustavo Bertolino:** É, vou ter que vou ter que centralizar.

**Vinicius Rodrigues:** Não é é no BFF,

**Mateus Alcova:** é,

**Vinicius Rodrigues:** mas ainda eu falo front,

**Mateus Alcova:** ainda assim,

**Vinicius Rodrigues:** né? É,

**Gustavo Bertolino:** Mas aí acho que o Vini é o Vini tá falando que tá dentro de um BFF,

**Mateus Alcova:** ainda sim,

**Vinicius Rodrigues:** mas ainda assim não

**Mateus Alcova:** né, Vin? Aham.

**Gustavo Bertolino:** não no sistema da que é o Long Products.

**Marcelo Rodrigues (Marcelinho):** não. Então,

**Mateus Alcova:** Sim.

**Marcelo Rodrigues (Marcelinho):** mas mas é que são as duas coisas. Existe rect hooks forms aqui que faz isso que o que o Mat falou. O DIF já é feito aqui. Se você não alterou nada, ele já identifica e não aciona.

  
  

### **01:51:58**

  

**Marcelo Rodrigues (Marcelinho):** Aí quando aciona o BFF, aí sim você vai fazer um segundo filtro que é pera aí, né?

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Esse dado que mudou é foi esse?

**Renan Santos:** Acho que é isso. Quem decide,

**Mateus Alcova:** é isso.

**Renan Santos:** quem decide se a step vai ser criada, pode ser o BFF.

**Gustavo Bertolino:** É, não, isso,

**Mateus Alcova:** É nada de front end ali o app é boa.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** isso eu entendo que é o BFF mesmo.

**Vinicius Rodrigues:** é isso mesmo.

**Renan Santos:** Aí sobre o teu conto,

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** mínimo. Cara, a gente tem regras espalhadas do fronte a vida inteira,

**Vinicius Rodrigues:** Não. Sim, é só uma provocação.

**Renan Santos:** cara.

**Mateus Alcova:** É só provocar.

**Renan Santos:** É muito, é muito difícil,

**Mateus Alcova:** Exatamente.

**Renan Santos:** é muito difícil não ter,

**Vinicius Rodrigues:** É sim.

**Renan Santos:** cara, essa regra do dados de detalhamento da atividade profissional, ela já existe lá na tela pro cliente.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Se o usuário cai na tela de dados adicionais lá, eh, e ele é instável, a gente mostra esse campo.

  
  

### **01:52:35**

  

**Renan Santos:** Se ele não é instável, não mostra o campo. Essa regra tá no front lá, cara. O front do aí que gera o problema aqui,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Inclusive,

**Renan Santos:** que você tem que replicar ela aqui, entendeu?

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Ó,

**Marcelo Rodrigues (Marcelinho):** inclusive esses dados são salvos separadamente,

**Gustavo Bertolino:** outra.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Ele faz um put para um, outro put para outro, para cada conjunto.

**Gustavo Bertolino:** Eh, um outro ponto, uma última dúvida é se eu altero apenas a situação profissional, independente de qual ela seja, eu também vou vou emitir o step, certo? De renda.

**Renan Santos:** Se só alterar a situação profissional e não mudar de renda estável para estável, não precisa dar step, porque eu não tenho reação nenhuma aqui sobre essa alteração. Ele só tem reação se trocar o tipo de renda.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Isso. Regra,

**Gustavo Bertolino:** Tá.

**Renan Santos:** regra de crédito.

**Marcelo Rodrigues (Marcelinho):** Então aí a frita regra de talvez de de aut,

**Renan Santos:** Regra de crédito.

  
  

### **01:53:19**

  

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** então são duas situações.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Gustavo Bertolino:** Se eu alterar a renda,

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** o campo ali, eu já de por por princípio eu já tenho que emitir o step de renda,

**Renan Santos:** Isso. Renda,

**Gustavo Bertolino:** certo?

**Renan Santos:** qualquer alteração emite stre.

**Mateus Alcova:** Yes.

**Gustavo Bertolino:** Ou se tiver uma uma mudança de renda estável para instável.

**Renan Santos:** É, ouve- vero. As duas mudanças ali também.

**Gustavo Bertolino:** Beleza.

**Renan Santos:** Aí, cara, minha ideia, tá? Vamos criar essas histórias e a gente leva isso pro time de crédito, a proposta ali para eles de como que vai ficar, tá? Eh,

**Gustavo Bertolino:** M.

**Renan Santos:** só para eles baterem o martelo.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Mas eu tô replicando regras que a gente já tem, tá? Ach, já tem essa regrinha do situação profissional. Já existe lá no de dados de detalhamento da atividade profissional aqui que a gente precisar do campo já existe no fronte e sobre trocar a situação profissional foi uma coisa que elas já trouxeram para mim em alguma reunião.

  
  

### **01:54:09**

  

**Renan Santos:** Então isso que eu lembro aqui de de ser necessário para mim. Show. Então, estamos encaminhado. Qualquer dúvida a gente segue no Assin ali. Eh, tá bem ruim aqui, tá o que eu fiz, mas eu aproveitei o negócio que já tinha pronto. Então, ignore aqui o o DU,

**Vinicius Rodrigues:** M.

**Renan Santos:** esse Du aqui é Mário, né, que eu tô fazendo aí. Esse back, eu tô um pouco na dúvida ainda, tá, de quando a gente pega e quem pega. Eh, mas interrogação e daí a gente se depois se precisarem de alguma agenda da tarde também para tirar dúvida e tal. E foi mal, quero tomar menos tempo para Vinicius e poder fazer o PT dele dele, né? Eu vou ver se o consigo ir para uma outra genda que eu tenho, senão eu volto aqui para Valeu,

**Vinicius Rodrigues:** Fo dele de almoço agora.

**Renan Santos:** pessoal.

**Mateus Alcova:** Valeu,

**Renan Santos:** M.

**Mateus Alcova:** galera.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** Vocês conseguem ficar 10 minutos ou uma 10 minutos a 1 hora,

**Gustavo Bertolino:** Claro.

  
  

### **01:55:00**

  

**Marcelo Rodrigues (Marcelinho):** eu posso

**Vinicius Rodrigues:** né? que a gente nunca sabe, mas eu não sei se ficou claro para vocês qual o problema que deixa eu tentar ir desenhando para ficar fic.

**Marcelo Rodrigues (Marcelinho):** 10 minutos. Só se a gente for definir a cor da do botão, né?

**Vinicius Rodrigues:** Ah, olha lá, hein.

**Marcelo Rodrigues (Marcelinho):** Tem design.

**Vinicius Rodrigues:** Cadê? Nossa,

**Mateus Alcova:** Cor do cor do veículo.

**Vinicius Rodrigues:** tô só comando.

**Mateus Alcova:** do veículo.

**Vinicius Rodrigues:** Vocês estão vendo a tela, né?

**Mateus Alcova:** Aham.

**Vinicius Rodrigues:** Deixa eu dar o contexto agora, eh eh na iniciativa da da mesa de crédito, a gente adicionou um recurso chama um subrecurso dentro da LAP chamado cred análisis. Esse cratis ele tem um ele tem um status que pode ser grison, approved ou rejected. Então, quando a gente recebe um sinal dizendo que a AC foi concluída, eh, o L o low application proposal vai bater na lap e vai pedir para, opa, pera aí. E vai pedir para para atualizar esse esse subrecurso de crash análisis. Como ele como é como o o a análise CR nunca tinha acontecido, ele vai pedir para criar, então vai dar um post pedindo para um post em cit analisis.

  
  

### **01:56:26**

  

**Vinicius Rodrigues:** Aí o que que acontece nesse post? A gente já manda se ele foi approved, rejected ou grayon. Beleza? Aqui gz. Eh, e aí quando dá approf de reject, OK? Eh, quando quando eu quando você tá com esse status de approve reject, esse esse subrecurso de credit análise, ele não pode mais ser alterado porque tá aprovado. Aquele ali é uma foto da análise de crédito que você realizou. Dentro dele vai ter os limitadores definidos pela mesa. E tem os limitadores definidas pela pelo pelo motor. A gente grava grava essas duas informações. Eh, quando dá GR zone, eh, ele fica em GR zone até a mesa de crédito definir que aquela análise de creche está aprovada ou rejeitada. E isso acontece quando ele aprova lá a decisão assistida de crédito. Pô, se ele aprovar, quando a gente aprova aquela decisão assistida, a gente vem aqui na lap fala, ó, eh, pro subrecurso cr análise, ó, tá aprovado ou rejeitado. Beleza? Por que que a gente faz isso?

  
  

### **01:57:29**

  

**Vinicius Rodrigues:** A gente faz isso porque como esse esse subrecurso grava os limitadores infinitos pela mesa, eh a gente usa esses states para garantir quando que a gente eh para garantir quando que a gente pode sobescrever os limitadores. Então, na prática, a sobreescrita dos limitadores só acontece enquanto tiver grayone. Se assumiu qualquer outro status de appr reject, você não pode mais alterar aqueles limitadores. Então essa é a regra. Beleza? Funciona bem hoje porque a gente só tem um fluxo de análise de crédito, né, que é o fluxo padrão. Agora a gente vai ter uma segunda análise de crédito e potencialmente é é n análise de crédito. Então quando acontecer isso, a gente vai de novo lá no proposo ele vai receber uma C, um sinalzinho de que a análise de crédito foi aprovada, rejeitada ou finaliz ou great zone. E quem lê e quem lê esse sinal é o propôo na hora de tratar esse resultado, ele vai falar: "Opa, agora eu tenho que diferenciar se é uma análise, se é uma análise de crédito, eh eh se é uma nova análise de crédito, se é a primeira análise de crédito ou não.

  
  

### **01:58:43**

  

**Vinicius Rodrigues:** Qual que que a gente pode fazer? Rapidamente eu bato na lap e verifico se essa se se o subrecurso crédit análise já tá aprovado, correto? Porque se já tá aprovado, significa já que eu já processei uma análise de crédito anteriormente, tipo, eu já gravei approvert, já gravei um GRON, então já, então já eu já passei por aqui. Deixa eu criar, deixa eu botar aqui o nome análisis análisis. Então pod, eu poderei fazer isso. Então, pô, identifiquei que identifiquei que já foi processado. O que que eu vou fazer? Eu vou dar um reopen, eu vou criar um novo subrecurso aqui, eu vou criar um novo end point aqui nesse crash analisis que eu vou reabrir a análise de crédito. Então é minha oportunidade para mudar talvez um status de appro para Grayzone e ao mesmo tempo já escrever quais são os novos os novos limitadores que a que o motor definiu e aí assume o status de Grezone significa que a mesa pode atuar. Então a mesa de crédito nesse nesse nesse intervalo que tá Gone, ela pode sobescrever os limitadores, né, que é quando a gente deriva esse esse lead paraa mesa de crédito.

  
  

### **01:59:53**

  

**Vinicius Rodrigues:** Beleza? Então, a regra funciona se fosse eh em síntese era isso. Qual que é o pró que eu tô enfrentando, eh, quando o sinal de AC ele pode ser replicado, então para uma mesma análise de crédito, eu posso receber o sinal múltiplas vezes. Então, o meu problema é como eu sei que é uma análise de crédito, como eu sei que é um sinal replicado versus uma segunda análise de crédito. É isso que eu preciso eh fazer agora. Entenderam? Entendeu o problema?

**Gustavo Bertolino:** Mas como assim? um sinal replicado versus uma segunda análise de crédito. Não seria o mesmo a mesma coisa nessa expressão

**Vinicius Rodrigues:** Então o não, então o sinal replicado é porque eu eu posso receber o evento múltiplas vezes, né? Eh, a gente tem que construir o sist a gente tem que construir esse esse subrecurso aqui para ele ser potente.

**Gustavo Bertolino:** e de potente. Entendi.

**Vinicius Rodrigues:** Então eu eu tenho que saber lidar com múltiplos sinais ou com ou com retry que aconteceu ali de forma indevida.

  
  

### **02:00:57**

  

**Vinicius Rodrigues:** Então,

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** meu problema é esse, é identificar se eu tô no num retry, se eu tô no num potência ou se de fato é uma segunda análise de crédito que aconteceu um tempo depois. Então, o que muda aqui, eu sei, é o intervalo de tempo, né? Mas eu não posso usar isso como critério porque tempo, pô, o tempo é relativo, né? Não sei se é minuto, se é horas que pode acontecer esse essa nova análise. Que que eu tenho que diferencia, tá? Que eu poderia usar a meu favor. Cada análise, cada análise de crédito tem o seu próprio ANID,

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** correto? Qual que é o problema? Eu não gravo o AN ID. Eh, talvez é isso que eu preciso fazer. Eu preciso talvez gravar aqui na Low Application qual que é o identificador da análise que gerou eh esse que que eh o identificador da análise dessa análise de crédito, dessa versão aqui na LAP. Que que E por que isso é importante?

  
  

### **02:01:54**

  

**Vinicius Rodrigues:** Porque eu vou conseguir ver, pô, esses limitadores aqui que tá aqui, ó, que o motor definiu, é respectivo a essa análise de crédito, a esse ano ID. Então, eu tenho uma foto completa daquela análise de crédito, sabe? Eu consigo, eu consigo ir lá no, no, no 10, no crio e confirmar, pô, se bate mesmo, pô. Realmente tá batendo. Ó, os limitadores do motor bate com o output desse ano ID. É uma forma, é uma forma eh através da CNID, é uma forma de eu conseguir fazer essa diferenciação, mas para isso eu teria que criar um novo campinho aqui para registrar isso, né? Eu não vejo problema.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Agora eu queria ver a opinião de vocês.

**Marcelo Rodrigues (Marcelinho):** Mas

**Gustavo Bertolino:** eu eu de partida já eu já elejo o Anaidi como o melhor candidato,

**Mateus Alcova:** Independência que ali, né?

**Gustavo Bertolino:** Porque você quer você tá no final das contas você quer lidar com a colisão entre eu ter uma ID potência para saber se é um retry ou se é um refluxo, né?

**Vinicius Rodrigues:** Isso.

  
  

### **02:02:53**

  

**Gustavo Bertolino:** Então eu preciso de um identificador para garantir essa ID potência, sabe? E essa. E essa? diferenciação, sabe?

**Vinicius Rodrigues:** Perfeito. É isso aí.

**Mateus Alcova:** Mas é é o Ah, falei, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** No.

**Mateus Alcova:** É é o Ana e também o status,

**Gustavo Bertolino:** Não,

**Mateus Alcova:** né? Se ele for reopen, né? Né, Vini? Eh,

**Vinicius Rodrigues:** É porque ele não tem, é porque ele não tem esse status de Ah,

**Mateus Alcova:** ele não, ele não vai ter esse status.

**Vinicius Rodrigues:** não,

**Mateus Alcova:** Você entendeu?

**Vinicius Rodrigues:** não.

**Mateus Alcova:** Porque senão,

**Vinicius Rodrigues:** Mas sim.

**Mateus Alcova:** como tipo, como que você sabe que ele tá na estado de de, pô, ele tá analisando ainda, sendo que você tá recebendo vários sinais de análise de crédito no começo ali, né?

**Vinicius Rodrigues:** Uhum. Não, mas esse reopen ele vai ser importante na hora que eu identificar que é é uma segunda análise de crédito,

**Mateus Alcova:** Beleza, entendi.

**Vinicius Rodrigues:** porque aí de fato em vez de em vez de eu chamar o primeiro subrecurso que existe hoje,

  
  

### **02:03:39**

  

**Mateus Alcova:** Ja.

**Vinicius Rodrigues:** eu vou chamar esse de reopen, que ele tem uma regra mais que é eu já sei que a análise foi concluída, mas eu tô precisando reabrir. Eu tô precisando, eu eu preciso, e eu eh eh eu preciso reabrir essa análise. Então eu vou vou passar por cima daquele daquela regra que é depois de approved você não escreve mais nada aqui nesse subrecurso. Mas isso depois de eu conseguir fazer a identificação, né? Se é refluxo ou se é eh o Google falou uma palavra boa, é se é refluxo ou é retentativa, né? Retro,

**Mateus Alcova:** Pô, aí imagina o retry abriu ali. Eh, aí você falou de um campo status, né?

**Vinicius Rodrigues:** o status já existe.

**Mateus Alcova:** Já já existe ali. Tá,

**Vinicius Rodrigues:** Isso.

**Mateus Alcova:** entendi. É, a dúvida é se após reabrir eh se você começar a receber eh os sinais ali de análise de crédito, como que ficaria também, né? Mas aí com Ana você tem um ele ia funcionar como independência que ali,

**Vinicius Rodrigues:** Isso.

  
  

### **02:04:35**

  

**Vinicius Rodrigues:** Exato.

**Mateus Alcova:** independência aqui.

**Vinicius Rodrigues:** Isso. Inclusive, eh, ah, inclusive esse esse esse se eu, por exemplo, recebi uma terceira um terceiro resultado de análise de crédito enquanto eu tava em GR zone, opa, pera aí, eu vou rejeitar você. Eh, não sei da onde vi essa análise. Eu não não esse subrecurso não tava esperando por essa análise enquanto tava no status de Greyzone. Aí eu rejeito, pô, não, tô recebendo um outro, tô recebendo um sinalzinho aqui de de AC. Pera aí, deixa eu conferir primeiro se o ID é o mesmo que eu já tenho guardado aqui. Ah, é o mesmo. Então é só o sistema eh replicando o mesmo evento aqui por alguma eventualidade, por algum erro sistêmico. Então eu consigo diferenciar os cenários ali, sabe?

**Mateus Alcova:** Perfecto.

**Vinicius Rodrigues:** Se i falar alguma

**Gustavo Bertolino:** E se tiver uma retentativa para esse fluxo de reopen, a gente vai saber diferenciar quando ele chegar ali de volta, emitindo o sinal de AC? Não sei se deu para entender.

**Vinicius Rodrigues:** p\*\*\*\*.

**Gustavo Bertolino:** Так.

  
  

### **02:05:34**

  

**Vinicius Rodrigues:** Ã, mas aí eu é quem é quem tem que tem quem tem que fazer o guard disso é o proposal, né? Eu eu tô ele identificou que é um reopen, mas mas aqui já tá na na aqui na no crit ele já tá

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** aprovado com aquele mesmo ano aí de pô não tenho que fazer nada é só é só um um sinal extra que apareceu. Não, não tá em GR Zone, mas é o mesmo aned também. Tem que fazer nada, é potente. Eu já eu já tô no estado que eu precisava. Acho que o Ana, o Ana ajuda muito nisso, né?

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Eh, a outra outra alternativa, cara, era era eu eu olhar pro histórico de steps para conseguir fazer essa inferência, sabe? se eu tô na primeira ou na segunda. Só que aí eu acho que potencialmente eu vou cair nesse mesmo, nesse mesmo problema que eu comentei no início, né?

**Gustavo Bertolino:** É, você pode ter uma segunda vez que é um refluxo,

**Vinicius Rodrigues:** Que eu eu não é

  
  

### **02:06:32**

  

**Gustavo Bertolino:** mas você pode ter uma segunda vez que é uma retentativa, né?

**Vinicius Rodrigues:** exato,

**Gustavo Bertolino:** Como que você vai saber diferenciar?

**Vinicius Rodrigues:** exato. Dá é no fim é a mesma coisa. Para me tornar interpotente, eu tenho que eu tenho que ter um rastreio do que gerou essa análise, né?

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** Quando a gente tá falando em requisições síncronas, geralmente a gente tem um um transactional ID ou um request ID, que é o que me garante isso. Aqui eu vou aqui eu vou usar o anid como minha forma de garantir e potência.

**Gustavo Bertolino:** É, eu acho que é o melhor caminho mesmo, cara.

**Vinicius Rodrigues:** Boa. Acho que é isso. Acho que isso, então, isso acho que isso isso nos dá aqui a os insumos para começar a tratar eh reanálise de crédito no nosso fluxo, tá? Que vai vai ter tanto pro meu caso que eu tô que eu tô fazendo agora ali de análise de renda, quanto pro pra próxima fase que é a edição de renda feito pelo comercial. Em ambos os cenários vai ter uma reanálise.

  
  

### **02:07:30**

  

**Vinicius Rodrigues:** Então nosso, a gente já tá garantindo aqui que a low application vai tá vai est preparada para isso, né? Low application e o low application proposal. Ambos estão preparados para essa reanálise de crédito

**Gustavo Bertolino:** Ô Vini,

**Vinicius Rodrigues:** aí.

**Gustavo Bertolino:** mas estressando. Ah, pode concluir.

**Vinicius Rodrigues:** Não pode falar, não pode falar.

**Gustavo Bertolino:** Estressando um cenário. Então, pensando por hipótese, né? Tipo, passou uma primeira vez ali, gerou a análise de crédito manual, vai acionar esse post aí de crédito análise, certo?

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Aí, beleza, foi aprovado. Aí lá na frente gerou algum refluxo para crédito.

**Vinicius Rodrigues:** Beleza.

**Gustavo Bertolino:** Aí gerou o refluxo para crédito. Ã, gerou o refluxo para crédito. Vai, vai chegar nessa primeira caixinha aí o análise de crédito automática de novo, né?

**Vinicius Rodrigues:** Isso,

**Gustavo Bertolino:** Ele vai ele vai executar uma nova análise de crédito, certo?

**Vinicius Rodrigues:** isso,

**Gustavo Bertolino:** Aí vai chegar pro L proposalo. Aí ele vai identificar. Ah, pera aí. E então toda vez ele vai olhar pro anid, certo?

  
  

### **02:08:29**

  

**Vinicius Rodrigues:** isso. Eu tenho uma aqui aqui dentro,

**Gustavo Bertolino:** Ah, tá,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** tá, tá. Aí ele ele ele verifica. Ah, pera aí. Essa análise de crédito aqui com AN ID e do refluxo, ele é diferente do AN ID que tava armazenado. Ah, é diferente. Então, abre um aí aciona um reopen, certo?

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Tá bom, entendi.

**Vinicius Rodrigues:** Isso aí. Qual que é o problema que pode acontecer? Tá aqui a gente tá partindo do preço do do da premissa de que eh uma reanálise de crédito sempre passa pela análise de crédito manual. Então, ou seja, a a mesa de crédito sempre e análise de crédito automática.

**Marcelo Rodrigues (Marcelinho):** automática, né?

**Vinicius Rodrigues:** Então, uma mesa de crédito sempre atua depois de uma análise automática. Isso é verdade sempre?

**Gustavo Bertolino:** Угу.

**Vinicius Rodrigues:** Ou eu vou ter um cenário de que a gente manda só pra mesa sem passar pelo motor? Porque se a gente mandar só paraa mesa direto, eu preciso aí não, isso aí não funciona porque eu tô partindo da premissa de que tem um de que tem um uma análise automática aqui que me gera um novo anid e através dele eu consigo fazer a diferenciação.

  
  

### **02:09:34**

  

**Gustavo Bertolino:** É porque se não passar pelo motor, você não vai ter um ANID ali paraa segunda,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** pro segundo fluxo, né?

**Vinicius Rodrigues:** Eu eu não consigo fazer meu reopen.

**Mateus Alcova:** Será que o será que o campo daí ele tem que ser um pouco agnóstico daí? Igual na Láp e que a gente tem o campo steps da Láp, o esqueci agora o campo. Deixa eu pegar aqui.

**Vinicius Rodrigues:** Campo da Lap.

**Mateus Alcova:** Desculpa. Eh, o que a gente até vê quando é refluxo ou não, sabe? Eu esqueci o nome dele lá específico.

**Marcelo Rodrigues (Marcelinho):** lá, né?

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** Qual o nome?

**Marcelo Rodrigues (Marcelinho):** Re lá.

**Vinicius Rodrigues:** o Wilson Wilson é de

**Mateus Alcova:** É, mas ele tinha um nomezinho antes, não era? Eh, eu esqueci agora,

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Alcova:** mas o que eu quero dizer é tipo para não focar em um campo que é tipo análise a ID, entendeu?

**Vinicius Rodrigues:** Ah, tá. Você vai Sim.

**Mateus Alcova:** deixar o nome do campo agnóstico para no futuro você ter um outro identificador para esse cenário que você trouxe, né?

  
  

### **02:10:33**

  

**Vinicius Rodrigues:** Sim, sim. Pô,

**Marcelo Rodrigues (Marcelinho):** acho Mom.

**Vinicius Rodrigues:** mas para isso Ne.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** mas eu acho que o termo é o é o o termo é esse nome. mesmo, né? Análises aí de não tem, acho que não teria outro termo para para esse identificador,

**Mateus Alcova:** boa.

**Gustavo Bertolino:** sabe?

**Marcelo Rodrigues (Marcelinho):** Aí a gente não pode reprocessar nada do lado do criando um novo step. A gente precisa pedir pro time lá de DS reprocessar do lado dele, certo? senão a gente pode fazer um uma primeira execução virar reopen ou não?

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** Deixa eu pensar. Não é, esquece, ele não ia ter concluído, né?

**Vinicius Rodrigues:** Isso eu não teria concluído. O que eu eu só preciso é eu só lido, eu só lido com execuções concluídas, né? Se concluir uma vez para mim já é o necessário. Pô, se ele deu um retry, será será que será que tem a chance dele dar um retry e trazer um um Ana diferente?

  
  

### **02:11:32**

  

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Mas a gente a gente também já não tá esperando por isso,

**Marcelo Rodrigues (Marcelinho):** acho que não.

**Vinicius Rodrigues:** né? Depois que aprovar aqui, eu fui paraa frente. É, eu não,

**Marcelo Rodrigues (Marcelinho):** Frente. Uhum.

**Vinicius Rodrigues:** é,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** tem esse detalhe.

**Marcelo Rodrigues (Marcelinho):** né,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** do reference source.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Ehm

**Mateus Alcova:** É, acho que não cabe, não faz sentido, né?

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** Entendeu a ideia,

**Vinicius Rodrigues:** ins boa.

**Mateus Alcova:** Vini? Tipo, ser um campo tipo referencer, qual a referência dessa análise, né? Mas não sei se cabe

**Vinicius Rodrigues:** Sim, mas é aí e eh só só para recapitular, funciona. E a AC é uma a análise crédito automático é uma premissa para sempre para isso

**Gustavo Bertolino:** para análise manual.

**Vinicius Rodrigues:** paraa análise manual. Isso é isso é verdade sempre ou não?

**Marcelo Rodrigues (Marcelinho):** Então hoje a princípio, parece ser porque se você vai recalcular crédito, você tem que refazer o perfil de risco e a análise automática que faz perfil de risco.

  
  

### **02:12:34**

  

**Marcelo Rodrigues (Marcelinho):** Falando para alto,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** o complicado que esse caso aí eu não sei,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** se ele difere para outros produtos. Isso aí tá dentro no Application proposal.

**Vinicius Rodrigues:** tá dentro da Isso. A gente tá falando de de dois serviços que vão ser reaproveitáveis, né? Tanto o proposal quanto esse subrecurso aqui dentro da L application.

**Marcelo Rodrigues (Marcelinho):** Isso tudo só pra gente reabrir o C análises,

**Gustavo Bertolino:** อ

**Marcelo Rodrigues (Marcelinho):** pra gente conseguir fazer uma gravação.

**Vinicius Rodrigues:** Isso tudo para Isso isso tudo pra gente eh eh diferenciar, saber diferenciar se esse novo sinal que tá aparecendo aqui é um sinal que deve ser tratado como refluxo e aí eu devo reabrir a análise de crédito. Ou é só um sinalzinho replicado que apareceu do nada, sabe, de um retryve.

**Marcelo Rodrigues (Marcelinho):** Cara, eu acho que essa regra aí do crédit análise aí a genteia só remover, né? Um dia vai ser só barra crédit análises e pronto dele permitir escrever.

  
  

### **02:13:37**

  

**Vinicius Rodrigues:** Mas sempre

**Marcelo Rodrigues (Marcelinho):** É que controla se vai rodar ou não a análise de crédito é um application proposo para que precisou ter um reopen ali que efeito vai me causar aí no reopen?

**Vinicius Rodrigues:** o reopen vai mudar o status para vai alterar o status que tava anteriormente. Então, anteriormente podia est provert e aí eu eu mando reopen e mando pra Grayzone, por exemplo, entendeu? Na primeira execução deu approver, na segunda eu tenho que mandar para grezone só para

**Marcelo Rodrigues (Marcelinho):** Então você manda um reopen, mas você manda

**Vinicius Rodrigues:** só para mudar o status.

**Marcelo Rodrigues (Marcelinho):** então só por questão de travamento, né?

**Vinicius Rodrigues:** É, pois é,

**Marcelo Rodrigues (Marcelinho):** Entendeu?

**Vinicius Rodrigues:** entendi seu ponto.

**Marcelo Rodrigues (Marcelinho):** Não faz sentido.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Se fosse uma coisa para falar, não, eu quero mudar para pending para notificar que tá pendo complete. Parece que a gente tá criando um recurso novo vazio assim que é o próprio credit análisis.

**Vinicius Rodrigues:** Оa.

**Marcelo Rodrigues (Marcelinho):** Aí eu acho que dá pra gente até levar confiança. Então se você me pedir para, se for o application proposal que mandou um post nesse credit, eu aceito.

  
  

### **02:14:45**

  

**Marcelo Rodrigues (Marcelinho):** Se não for, eu não aceito. Hoje tem alguém consumindo esse credit análise ou a gente só criou pro propos?

**Vinicius Rodrigues:** A a gente a gente tem a a é pric aqui, né?

**Marcelo Rodrigues (Marcelinho):** Não, mas para gravar esse indepint do post credit análisis.

**Vinicius Rodrigues:** Isso. A gente grava o hoje a gente hoje a gente eh esse post aqui é na hora que a gente recebe o prime o primeiro resultado da AC, a gente tem que criar esse a gente tem que popular esse subcurso aqui, esse credit análisis.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** E a gente

**Marcelo Rodrigues (Marcelinho):** Mas o o credit análisis ele foi ele é só uma application. a gente criou para low application proposal ou já existia?

**Vinicius Rodrigues:** para não paracation proposal.

**Marcelo Rodrigues (Marcelinho):** Eu acho que o Então acho que daria pra gente

**Gustavo Bertolino:** é exclusivamente para esse fluxo da mesa,

**Vinicius Rodrigues:** Isso a gente criou para isso.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** travar, cara, e confiar nele. Tipo, então a gente restringe solo application proposal, pode gravar credit análise.

  
  

### **02:15:41**

  

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Se o meu é e eh principal ID for no application proposer, eu aceito e só dele eu aceito.

**Vinicius Rodrigues:** Sim. Pô. Eh, tá, entendi. Mas aí agora parando para para pensar aqui, meu celinho, faz sentido na prática. a qualquer momento que o application propôs quiser, ele pode mudar o status desse desse credit analisis. Beleza?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Aí, como ficou o design do end point? A gente tem esse post hoje que ele cria o subcurso cred análisis. Ele não existia na LAP.

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** Agora a gente quer reabrir, a gente quer mudar o status. E a gente vai fazer a mesma coisa que a gente fez no post, mas agora com extrato diferente. Não, eu não consigo mais usar o post porque o post é só para primeira vez. Aí a gente vai ter que passar talvez até um pet aqui, né?

**Marcelo Rodrigues (Marcelinho):** por quê?

**Vinicius Rodrigues:** Eu posso reusar o É,

**Gustavo Bertolino:** Sì.

**Vinicius Rodrigues:** a gente não é eu tô pensando na semântica.

  
  

### **02:16:36**

  

**Marcelo Rodrigues (Marcelinho):** anticamente é o

**Gustavo Bertolino:** Um pet com o mesma com o mesmo nome de point.

**Vinicius Rodrigues:** Mesma isso. Mesma assinatura. Só é, só é uma operação de edição e não uma operação de criação.

**Marcelo Rodrigues (Marcelinho):** É, é que assim, o post ele é mais genérico, né? Aí isso que é complicado.

**Vinicius Rodrigues:** Tem.

**Marcelo Rodrigues (Marcelinho):** O post é uma uma coisa semântica. Ele pode ser uma alteração, não tem problema você fazer um post para alterar o dado. É que o put ele te dá uma ideia específica que ele vai substituir tudo,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? Ele vai fazer um replace completo, mas o post é mais genérico. Então do ponto de vista semânico, eu não veio esse problema.

**Vinicius Rodrigues:** Mas é é tô mais pensando no style guide lá do

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** da

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** o Vin tá pensando na semântica porque o pet princípio é ID potente, né? O post em contrapartida não é

**Marcelo Rodrigues (Marcelinho):** mas o post, o que que ele fala no style guide lá?

  
  

### **02:17:27**

  

**Marcelo Rodrigues (Marcelinho):** Ele fala que o post não pode,

**Vinicius Rodrigues:** não, ele fala que posta para criação, né?

**Gustavo Bertolino:** isso?

**Marcelo Rodrigues (Marcelinho):** é só para criação. Угуm.

**Vinicius Rodrigues:** Isso. Quer ver? Ó, deixa eu pegar, deixa eu lembrar aqui. Eu e e outra coisa que eu tava também vendo que é a esse eh isso aqui é

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** um isso aqui é um recurso. A gente opera sobre esse recurso, certo? Eh, quando a gente for fazer alguma alguma ação sobre alguma coisa, a gente tem a gente pode de deixar a ação na própria assinatura do end point para ficar claro o que tá sendo feito, sabe? Por isso que eu sugeri esse reopen.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Ele é um post, mas você tá você tá dando um reopen aí.

**Marcelo Rodrigues (Marcelinho):** Então, mas mas para que que eu quero control um reopen? Eu só quero gravar o application propos.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Não precisa ficar falando para lá porque é uma reabertura e sabe,

**Vinicius Rodrigues:** tá, entendi.

  
  

### **02:18:21**

  

**Marcelo Rodrigues (Marcelinho):** tipo,

**Vinicius Rodrigues:** Eu não entendi seu ponto.

**Marcelo Rodrigues (Marcelinho):** eu quero gravar o dado application, quero gravar o dado. Eu que mando workflow. É tipo isso, né?

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** Workflow me pediu para eu fazer essa parada. Eu tô fazendo agora, tenho que conseguir gravar

**Gustavo Bertolino:** Mas em essência eu não tô criando uma nova análise de crédito, tô só alterando o status daquele superrecurso, né?

**Vinicius Rodrigues:** o status e os limitadores.

**Marcelo Rodrigues (Marcelinho):** isso. Exato. Você não tá criando, você não tá fazendo o reopen. Imagino que fosse assim: "Ah, não, dou reset nele. Ele tá pend aí. Depois eu vou mandar de novo uma análise.

**Vinicius Rodrigues:** Pô, agora não t nem lembrando onde fica o

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Parece que você tá criando uma complexidade de if, get, não sei o quê, para fazer só tipo vazio, sabe?

**Vinicius Rodrigues:** Mas eh não. Sim,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** sim, eu concordo.

**Marcelo Rodrigues (Marcelinho):** mano,

**Vinicius Rodrigues:** Ja.

  
  

### **02:19:06**

  

**Marcelo Rodrigues (Marcelinho):** deve fazer essa volta porque no fundo qual que para que que tem a proteção lá? Então, se eu tenho reopen, qualquer um pode chamar o reopen e beleza, entendeu? Então não tenho proteção. Qualquer um pode chamar o reopen. Para que que eu tenho a trave?

**Gustavo Bertolino:** Qualquer um pode chamar.

**Marcelo Rodrigues (Marcelinho):** Se eu tenho a trava lá que você não pode editar, tá beleza? Post credit análise. Mas se eu chamar o reopen dá o mesmo efeito.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então eu chamo sempre reopen, não tem problema.

**Vinicius Rodrigues:** Ah, não é a ideia era era o reopen com o Ana.

**Gustavo Bertolino:** É o R.

**Vinicius Rodrigues:** A trava seria no ANID.

**Gustavo Bertolino:** Exato. É isso que ia falar. O Ropen não é chamado qualquer qualquer circunstância.

**Marcelo Rodrigues (Marcelinho):** Mas ele vai validar.

**Vinicius Rodrigues:** Ele vai, ele vai ver se é diferente, né? Você você tem um anid guardado, correto? Da primeira execução, você tá querendo reabrir, você tem que fornecer um anid diferente.

  
  

### **02:19:48**

  

**Vinicius Rodrigues:** Então,

**Gustavo Bertolino:** Se for o mesmo ele nem deixa, ele nem deixa chamar o o reopen, não é? Alguma coisa assim.

**Marcelo Rodrigues (Marcelinho):** Então, mas o é é porque assim,

**Vinicius Rodrigues:** sim, sim.

**Marcelo Rodrigues (Marcelinho):** se você fizer um post com esse mesmo anid aí que você tá passando, ele ele consegue ver, não mudou nada no mexo.

**Mateus Alcova:** retornam 2011. Você fala, Marcelinho, não,

**Marcelo Rodrigues (Marcelinho):** É, se você a indepência,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** aquela questão da indepência e tal, se você mandou o mesmo ANID e falou:

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** "Não, já tinha registrado aqui, então nem mexe". E nem evento,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** nada

**Vinicius Rodrigues:** você fala que a regra pode estar no no no proposal,

**Gustavo Bertolino:** No status, né?

**Vinicius Rodrigues:** né? E não e não dentro do cred análise.

**Marcelo Rodrigues (Marcelinho):** no application, né? Isso. No application você

**Vinicius Rodrigues:** Pera, pera aí, pera aí. Acho que deixa eu,

**Marcelo Rodrigues (Marcelinho):** fez

**Vinicius Rodrigues:** deixa eu a Beleza. Tô com, tô com o segundo ano ID aqui.

  
  

### **02:20:38**

  

**Vinicius Rodrigues:** Que que você no propos?

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** O que que ele faz?

**Marcelo Rodrigues (Marcelinho):** Você faz um post credit análise sempre passa o novo na ID. Ah, e o Long Application já sabe, ó. Você tá trocando, você tá me você não precisa avisar para ele que é um reopen. M.

**Vinicius Rodrigues:** Não, mas aí que tá. E esse é o ponto. Esse é o ponto. Vamos supor que você deu um post, eh,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Vinicius Rodrigues:** É, é com Greayzone. Beleza, Greyzone. É o o a a a o low application proposo recebeu esse sinalzinho de Grayzone. Rapidamente a mesa de credito aprovou. Beleza? Passa, passa, passa uns segundos depois, do nada vem o mesmo sinal de gray zone da AC para aquele mesmo, para aquele mesmo ID. Aí se a gente não tiver trava, ele ele só vai escrever esse cara.

**Marcelo Rodrigues (Marcelinho):** Então, mas essa a ideia, tipo, se o ID é o mesmo, eu não posso deixar.

  
  

### **02:21:31**

  

**Marcelo Rodrigues (Marcelinho):** Acho que essa é a única validação que você tem que ter no longe. Ah, o ID que você me passou é o mesmo, já tá fechado, você não edita mais.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Ah, não. Você teve uma outra análise.

**Vinicius Rodrigues:** então então,

**Marcelo Rodrigues (Marcelinho):** Ah, então beleza. Eu edito.

**Vinicius Rodrigues:** basicamente e a você concorda com o reopen, mas você acha que não precisa, desculpa, você concorda com a regra, mas você acha que não precisa ter um end point novo para isso. Dá para fazer aqui.

**Marcelo Rodrigues (Marcelinho):** É, é porque senão você joga no colo do consumidor saber se é se já

**Vinicius Rodrigues:** É, na prática,

**Marcelo Rodrigues (Marcelinho):** rolou uma análise,

**Vinicius Rodrigues:** é, entendi. Duas pessoas precisam saber a mesma regra, né? Quem quer escrever e quem recebe a solicitação. Bom ponto, Marcelinho. Bom ponto.

**Marcelo Rodrigues (Marcelinho):** tipo, é um meio que um Teldon ask, né? Tipo,

**Vinicius Rodrigues:** Como que é?

**Marcelo Rodrigues (Marcelinho):** manda aí,

**Vinicius Rodrigues:** É o don

  
  

### **02:22:15**

  

**Marcelo Rodrigues (Marcelinho):** você manda aí. Aí eu não fico com essa de, ah, pera aí, senão tem que ir lá, consulta e vem.

**Vinicius Rodrigues:** bom ponto. Entendi. Faz sentido. Ah, acho que agora a gente conseguiu convergir aqui para um

**Gustavo Bertolino:** Mas então a regra de verificação do ANID ficaria em low application e não em proposal.

**Vinicius Rodrigues:** Isso. O L application vai rejeitar se você tentar de novo mandar um post com o mesmo ID.

**Gustavo Bertolino:** Ficou mesmo ano em dia,

**Vinicius Rodrigues:** Opa, pera aí. Você já me mandou? Talvez é talvez é só um sinal duplicado que tá aparecendo aqui de novo. Não deveria aceitar.

**Gustavo Bertolino:** tá? Se for uma retentativa.

**Vinicius Rodrigues:** Então na então se é uma retentativa, você tá com o mesmo anidar e não vai e não vai deixar você alterar

**Marcelo Rodrigues (Marcelinho):** Mando aí.

**Vinicius Rodrigues:** o o status.

**Marcelo Rodrigues (Marcelinho):** É porque ele gravou já. Ele só vai fazer isso ele gravou.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Então não faz sentido a retentativa,

  
  

### **02:23:07**

  

**Gustavo Bertolino:** Tá. Ah, é,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** eu tô pensando num cenárioem que ele não gravou e ele faz uma tentativa, uma retentativa para gravar, mas se ele

**Marcelo Rodrigues (Marcelinho):** Mas ele não gravou.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Se ele não gravou, ele vai entrar com primeiro.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Vai funcionar.

**Gustavo Bertolino:** É, tá certo.

**Vinicius Rodrigues:** Então, Ana, então, por exemplo, um Ana 1 2 3 gravou Grayon, a mesa gravou approved, aí do nada o Ana 1 2 3 apareceu de novo, sei lá, sinal duplicado.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Quando tenta gravar, eh, gravação rejeitada, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Então, mas aí você vai retornar um 2011 vazio ou você vai retornar um o quê? que Ah,

**Gustavo Bertolino:** Um status de erro.

**Vinicius Rodrigues:** Aqui eu posso lançar a exceção. Eh,

**Mateus Alcova:** é mesmo.

**Marcelo Rodrigues (Marcelinho):** 409,

**Vinicius Rodrigues:** isso.

**Mateus Alcova:** Você quer realmente se fiel aquele?

**Vinicius Rodrigues:** Exato. E por quê? Porque esse cara, esse, esse sinal aleatório que chegou, ele nem é mais importante pro fluxo, porque o orquestrador já andou com esse lead.

  
  

### **02:24:03**

  

**Vinicius Rodrigues:** Se você tá mudando o sinal eh do nada, eu tenho que eu eu tenho que claramente rejeitar rejeitar sua requisição e dizer que foi erro, que se porque se 409 é o estado,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** o estado não é mais eh é o como é que é um tem um conflito ali,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** process.

**Mateus Alcova:** entro 409.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** conflito,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** cara.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** que da hora. Entro 409 nesse caso.

**Gustavo Bertolino:** tá, mas low application retorna 409, mas proposal não propaga, ele simplesmente pega aquilo ali Egorar

**Vinicius Rodrigues:** isso até por até porque eu apliquei e aqui, ó, ele é um, ele tá ele só recebeu, ele tá processando o a step, né, o sinal, o sinal que chegou, então ele não tem para quem propagar aqui. Ele só pode falar, pô, seus cas aqui, então pelo jeito morreu, não tem o que fazer.

**Marcelo Rodrigues (Marcelinho):** É, pode só virar, né?

**Vinicius Rodrigues:** Então ele vai ignorar.

**Gustavo Bertolino:** isso.

  
  

### **02:24:50**

  

**Vinicius Rodrigues:** Exato. Boa, galera. Então, o que que eu tenho que que eu tenho que fazer? Eu tenho que adicionar esse alguém falar.

**Marcelo Rodrigues (Marcelinho):** Só precisando um detalhe lá do post put lá.

**Vinicius Rodrigues:** Pois é. Vocês vocês lembram como acessa lá?

**Marcelo Rodrigues (Marcelinho):** A a discussão mais antiga e a indox. Aí procura pi aí no indox no filter lá em cima lá na direita. Não era pior.

**Vinicius Rodrigues:** Eh, não, o nome, o nome do serviço é pô, agora esqueci, cara. Tava com ele na cabeça. Deixa eu ver se ele tá aqui. Fácil. Arquitetura. Esse aqui, né? Deixa eu ver se vai aparecer aqui. Não,

**Marcelo Rodrigues (Marcelinho):** É que tinha, é,

**Vinicius Rodrigues:** mas eu style

**Marcelo Rodrigues (Marcelinho):** tinha um eh

**Gustavo Bertolino:** Oké.

**Vinicius Rodrigues:** guide aqui.

**Marcelo Rodrigues (Marcelinho):** acho que é style guide, não é? Isso é boa.

**Vinicius Rodrigues:** Foi. Ei.

**Marcelo Rodrigues (Marcelinho):** Procura Style Guide lá no Docs.

**Vinicius Rodrigues:** Ah,

  
  

### **02:25:44**

  

**Marcelo Rodrigues (Marcelinho):** Vai lá no lá.

**Vinicius Rodrigues:** boa. Saiu, G.

**Marcelo Rodrigues (Marcelinho):** Caramba,

**Vinicius Rodrigues:** Não foi.

**Marcelo Rodrigues (Marcelinho):** não tinha um menu separado não. Aí por fora

**Gustavo Bertolino:** Vai nessa busca mais genérica lá.

**Vinicius Rodrigues:** Deixa eu ver aqui.

**Gustavo Bertolino:** É, pode ser nessa, pode ser nessa. É um rap isso

**Vinicius Rodrigues:** Não é aqui. Parece que tá só pegando pelos documentação aqui, ó. Ah, agora foi serve style guide. Não, esse aqui é do MCP.

**Gustavo Bertolino:** MCP.

**Vinicius Rodrigues:** Eu quero do aqui,

**Marcelo Rodrigues (Marcelinho):** CP design system Não.

**Vinicius Rodrigues:** ó.

**Mateus Alcova:** P. Aí,

**Vinicius Rodrigues:** Ap epi.

**Mateus Alcova:** isso aí.

**Vinicius Rodrigues:** Isso. Boa,

**Marcelo Rodrigues (Marcelinho):** Aí aí você é lá na DR mesmo.

**Vinicius Rodrigues:** gente.

**Gustavo Bertolino:** Caramba, velho.

**Vinicius Rodrigues:** É difícil. O cara já,

**Mateus Alcova:** Poxa vida,

**Vinicius Rodrigues:** o cara já não quer seguir o padrão.

**Mateus Alcova:** cara. É,

**Vinicius Rodrigues:** O padrão tá difícil.

**Mateus Alcova:** aí demora para chegar para ele.

**Vinicius Rodrigues:** Ã ixe,

  
  

### **02:26:34**

  

**Mateus Alcova:** Não é fácil.

**Vinicius Rodrigues:** pera aí. Cadê?

**Marcelo Rodrigues (Marcelinho):** Acho que ninguém nunca abriu,

**Vinicius Rodrigues:** Eu tenho um link.

**Marcelo Rodrigues (Marcelinho):** cara. Aí tá renderizando ainda.

**Mateus Alcova:** É, ele tá processando alguma coisa. Não,

**Marcelo Rodrigues (Marcelinho):** Se eu fori o primeiro a acertar isso aí.

**Mateus Alcova:** ele tá buildando, ele tá buildando a tela, eu acho,

**Marcelo Rodrigues (Marcelinho):** Mas é mesmo,

**Mateus Alcova:** cara. Eu acho que é isso mesmo.

**Marcelo Rodrigues (Marcelinho):** ele builda a primeiro acesso depois de um uma alteração,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** ele rebuilda.

**Mateus Alcova:** Isso é bem legal. Ele deve ser um next da vida lá.

**Vinicius Rodrigues:** Deixa eu ir por enquanto aqui ver se eu acho aqui. Aqui, ó. Foi.

**Gustavo Bertolino:** Mas você quer tirar dúvida quanto ao status 409 ali se é o o ideal?

**Vinicius Rodrigues:** Hum. É o post, né?

**Mateus Alcova:** Poxe. E put, né? Suaide. M.

**Vinicius Rodrigues:** Isso é que a gente ficou na dúvida se o post deve ser usado só na criação ou você

  
  

### **02:27:20**

  

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** pode ser aproveitado. Cadê? Cadê recursos nomenclatura? Pô, será que tem um menuzinho aqui? Não ter que fazer isso aqui. Eh, nomenclatura, car string, formato, end points,

**Mateus Alcova:** Código de status HTTP.

**Vinicius Rodrigues:** protocolas.

**Mateus Alcova:** Ah, protocolos.

**Vinicius Rodrigues:** aqui,

**Mateus Alcova:** Boa.

**Vinicius Rodrigues:** ó,

**Mateus Alcova:** Protocolo HTP.

**Vinicius Rodrigues:** usado idiomaticamente para criar recursos individuais ep de coleção. Nota: Post pode ser usado para cenários não cobertos por outros métodos. Nesses casos, tá? É, não fala muito aqui, né? Não, não. Ele recurso criado, recurso atualizado, que é o 2011 que o falou, né? Aceito para processamento assíncro. usado para adicionar agora o PET, né, logicamente para atualizar partes partes de recursos individuais semântica, altere o recurso identificado pela ORE.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Ah, tá, pode crer. Só que é complicado, né? Porque geralmente o PET, você faz o PET sobre um recurso individual. Então, geralmente no post você vai gerar um identificador daquele daquele item e o pet você atua sobre

  
  

### **02:28:35**

  

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** ele. No nosso caso, o nosso post ele não cria um recurso individual. Eh, você não tem vários, você não tem vários credit análise, você só tem apenas um. E aí, será que entende? Então é diferente do um.

**Marcelo Rodrigues (Marcelinho):** É o create update. É, eles não definiram aí na docreator update.

**Vinicius Rodrigues:** É perfeito.

**Marcelo Rodrigues (Marcelinho):** E aí, como é que a gente faz?

**Vinicius Rodrigues:** É diferente. É.

**Marcelo Rodrigues (Marcelinho):** Será que é o put para raramente criar recursos inteiros?

**Mateus Alcova:** É esse raramente criar aí pegou, né? Eh, o problema é que é recursos inteiros, né? Mas é, é inteiro, não é inteiro, né,

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** V?

**Vinicius Rodrigues:** não é inteiro.

**Mateus Alcova:** Não é inteiro,

**Vinicius Rodrigues:** Eu tenho que eu tenho que manter o algum algumas informações ainda.

**Marcelo Rodrigues (Marcelinho):** Vamos lá.

**Mateus Alcova:** é só o Aham.

**Vinicius Rodrigues:** É, eu tô achando que aqui é é um creative, é um caso parte mesmo, tá? Porque a gente cria um recurso, mas ele

  
  

### **02:29:25**

  

**Gustavo Bertolino:** É, você cria um recurso com ID, você vai criar um recurso com análise, vai passar a criar um recurso com análise de,

**Marcelo Rodrigues (Marcelinho):** É verdade. É,

**Gustavo Bertolino:** só que ele tá dentro de um recurso maior,

**Vinicius Rodrigues:** eh

**Marcelo Rodrigues (Marcelinho):** do ponto de vista ele,

**Gustavo Bertolino:** né? Mas ele em si é um recurso.

**Marcelo Rodrigues (Marcelinho):** ele é um recurso, ele vai atualizar.

**Vinicius Rodrigues:** ele é agora vou ter um identificador, né?

**Gustavo Bertolino:** Eu, se eu, tipo, se eu fosse partir dessa ideia de deixar em dois end points diferentes, um seria post, outro pet, porque o pet ele é para atualizar só o status, pelo que eu entendi, né? o status e os e os limitadores.

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** E os limitadores M.

**Marcelo Rodrigues (Marcelinho):** mas ele é parte, o pet é Yeah. Dep, ele é parte, ó,

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** por exemplo,

**Gustavo Bertolino:** mas quando eu atualizo tudo isso, ô Vini, eu tô atualizando todo esse todo o sub recurso.

**Vinicius Rodrigues:** Apenas o status e os limitadores da do motor.

  
  

### **02:30:09**

  

**Vinicius Rodrigues:** Os limitadores definidos na mesa é parte é parcial.

**Gustavo Bertolino:** Então é parte é parte do subrecurso

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** mas a o que eu entendo de parte é assim, eh, o que eu forneço com payload. Hoje meu payload eu sempre, a única coisa que eu forneço de payload é o analis, certo? E ele vai buscar todas os dados, não é?

**Vinicius Rodrigues:** Hum. Isso, isso, isso, isso.

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** o meu o meu a minha atualização é sempre inteira. que é só analisar o bor inteiro, entendeu? Um pet a gente usa quando vai fazer assim, olha, eu tenho nome, endereço, telefone, não sei o quê,

**Gustavo Bertolino:** Mhm.

**Marcelo Rodrigues (Marcelinho):** só vou alterar nome.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Então você só manda o campo nome e ele é parcial.

**Mateus Alcova:** Só mando o pet, né?

**Marcelo Rodrigues (Marcelinho):** É parcial na edição de um formulário inteiro. Eu só quero o nome. E você manda o PET naquele nome.

  
  

### **02:30:48**

  

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Tanto que o resto ele não vai trocar para nulo. O pet não vai anular os outros cantos, ele vai só emendar mesmo. E tanto que ele vai pegar o recurso,

**Vinicius Rodrigues:** Eat.

**Marcelo Rodrigues (Marcelinho):** somar com aquilo que você mandou e dar o resultado final.

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** E o cult atualiza, né, recurso inteiro, ó.

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** Então o cult é sobrescreve o que tinha antes. Enfim, eh esse esse é complicado que tem muita visão, né? Uma discussão infinita aí.

**Vinicius Rodrigues:** Sim. Quase uma filosofia, né?

**Marcelo Rodrigues (Marcelinho):** Então, mas ó, olha como tá concraditório, ó.

**Gustavo Bertolino:** mas é recurso

**Marcelo Rodrigues (Marcelinho):** Usado geomaticamente para criar recursos. Sucesso retorna 200.

**Gustavo Bertolino:** atualizado não faz sentido,

**Marcelo Rodrigues (Marcelinho):** Recurso totalizado 200 criado.

**Gustavo Bertolino:** cara. Quer dizer,

**Marcelo Rodrigues (Marcelinho):** Ué.

**Gustavo Bertolino:** ele tá assumindo que pode fazer os dois no no na operação post.

**Vinicius Rodrigues:** Mas é porque esse esse 2011 aqui é de potência,

**Marcelo Rodrigues (Marcelinho):** Ex

  
  

### **02:31:43**

  

**Vinicius Rodrigues:** né?

**Mateus Alcova:** É, eu entendo que sim também,

**Vinicius Rodrigues:** Você,

**Mateus Alcova:** né? Tipo, tudo que você mandar ali,

**Vinicius Rodrigues:** ó, você isso,

**Mateus Alcova:** ele criou uma vez e retorna vazio.

**Vinicius Rodrigues:** você mandou criar aqui, ó, mas já tá criado. Toma aí 2011, então, só para você poder saber diferenciar.

**Gustavo Bertolino:** É, deveria colocar recurso já criado e o primeiro recurso criado, tipo do zero, né? Tipo,

**Mateus Alcova:** eh

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** do nada passou a surgir um recurso criado daquele tipo.

**Vinicius Rodrigues:** ah, entendi agora o ponto de vocês. Putz, é que tá atualizado,

**Gustavo Bertolino:** É tipo,

**Vinicius Rodrigues:** ó.

**Gustavo Bertolino:** o termo não tá não é o melhor termo para

**Vinicius Rodrigues:** É 200.

**Mateus Alcova:** É, acho que seria seria da hora de rever isso aí mesmo, hein, cara.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Ah, mas assim,

**Vinicius Rodrigues:** Mas então tod estamos não,

**Gustavo Bertolino:** eh, para simplificar, não se não poderia só seguir pelo post mesmo.

**Vinicius Rodrigues:** pode ser, pode ser. A gente pode ser. Vamos de poste, não tem problema.

  
  

### **02:32:43**

  

**Vinicius Rodrigues:** Eh, não é não é algo que a que a que a que o Style Guide rejeita fialmente aqui, né? Não é não tá quebrando nenhum princípio forte.

**Gustavo Bertolino:** É, acho se tivesse algum constraint forte assim de tá ferindo algum princípio ou diretriz ali do Star Guard, a gente poderia até fazer diferente, sabe?

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Mas acho que não é o caso.

**Marcelo Rodrigues (Marcelinho):** Opa, cliquei errado aqui. Era para tirar.

**Vinicius Rodrigues:** Eu já fiz isso.

**Marcelo Rodrigues (Marcelinho):** Às vezes a pô um negó maior sério, você clica ali, pô,

**Gustavo Bertolino:** Você clica errado no emoji,

**Marcelo Rodrigues (Marcelinho):** dando risada para tá tirando.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Não, o pior que no seu aparece o coraçãozinho do antes do joia.

**Mateus Alcova:** Sim,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** o meu também

**Marcelo Rodrigues (Marcelinho):** aparece para desmutar.

**Vinicius Rodrigues:** já mandei o coração do nada, cara.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** mutar negóci que eu não tenho aqui Que

**Gustavo Bertolino:** Ai caramba.

**Marcelo Rodrigues (Marcelinho):** graci.

**Vinicius Rodrigues:** Ai ai. Eh, então vamos de post, né, pessoal?

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** Pô, é isso aí. Vou vou dar sequência então aqui no no workflow de renda. Boa. Valeu, pessoal. Muito obrigado pela ajuda. Travou aqui.

**Gustavo Bertolino:** Valeu, bom almoço,

**Mateus Alcova:** Show. Valeu.

**Vinicius Rodrigues:** Bora almoçar.

**Gustavo Bertolino:** pessoal.

**Mateus Alcova:** Bom bom moço,

**Vinicius Rodrigues:** Valeu.

**Marcelo Rodrigues (Marcelinho):** Pessoal,

**Mateus Alcova:** pessoal.

**Vinicius Rodrigues:** Tchau tchau.

**Mateus Alcova:** Abraço.

**Vinicius Rodrigues:** Até mais.

**Mateus Alcova:** Valeu.

  
  

### **A transcrição foi encerrada após 02:34:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
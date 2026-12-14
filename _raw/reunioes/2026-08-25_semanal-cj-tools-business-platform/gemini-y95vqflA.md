# **ð Observações**  

 ago. 25, 2026

## **Semanal CJ Tools \<\> Business Platform**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com)

Anexos [Semanal CJ Tools \<\> Business Platform](https://calendar.google.com/calendar/event?eid=MDUzNnRzY2s2Z2k1ZTE1dGtnY25lOWtlMHJfMjAyNjA4MjVUMTQzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião de planejamento definiu o escopo do novo portal de operações com cronograma dividido em 4 fases.  
  
**Estrutura do Portal Operacional**  
Desenvolvimento focado em checklist e edição de dados adaptado do modelo Auto-equity. Interface exibirá propostas e condições, mantendo validações via links externos.  
  
**Regras de Processo e Integração**  
Decidido que arquivos de documentos rejeitados permanecem como histórico e a autenticação via código é mantida. Integração consumirá etapas diretamente da Loan Application para evitar replicação de lógica.  
  
**Roadmap e Gestão Técnica**  
Entregas organizadas em 4 fases, utilizando um épico de tarefas com subtarefas. Implementação de botões de descarte com motivos estruturados garantirá qualidade nas futuras análises estatísticas.

  
  

### **Decisões**

## **Alinhada**

  - **Pix functionality excluded from scope** A funcionalidade de Pix foi removida do escopo inicial para evitar riscos de fraude e reduzir complexidade operacional.
  - **Copy link behavior defined** O fluxo de "copiar link" para etapas como OTP e vistoria não marcará a tarefa como concluída automaticamente, mantendo a atualização dependente da ação externa.
  - **URL routing for tabs implemented** As rotas de URL serão implementadas nas abas da interface para permitir o acesso direto e o compartilhamento de links para seções específicas.
  - **Document history preservation** O histórico de documentos será preservado com registro de data e hora em casos de reenvio (refluxo), em vez de substituir ou deletar os arquivos anteriores.
  - **Discard functionality with structured reasons** A funcionalidade de descarte de propostas utilizará motivos estruturados (códigos) para justificar a ação, permitindo a extração de dados e análise posterior.
  - **Phased project delivery strategy** A estratégia de entrega do projeto foi definida em fases, priorizando a estrutura de checklist e rotas na primeira etapa, seguida pela implementação dos links e, por fim, os detalhes da oferta.
  - **Auto-Equity specific interface development** O desenvolvimento da interface será focado especificamente nas regras de negócio de Auto-Equity, em vez de criar uma solução genérica para todos os tipos de produto neste momento.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=NHhvLvAwd2Fcl7L94MW1DxIXOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=NHhvLvAwd2Fcl7L94MW1DxIXOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Erika Miwa Takahama\] Validar Próximo Contato: Validar com Paula a necessidade da funcionalidade de próximo contato no portal de operações.
  - \[O grupo\] Padronizar Nomenclatura Documentos: Padronizar a nomenclatura dos documentos apresentados na tabela da tarefa para garantir a correta identificação dos arquivos.
  - \[O grupo\] Mapear Rotas Abas: Mapear a estrutura de rotas para cada aba do sistema a fim de permitir acesso direto via link.
  - \[Erika Miwa Takahama\] Adicionar Copiar Link: Incluir a funcionalidade de copiar link nos componentes de documentos para facilitar o envio pelo consultor.
  - \[Renan Santos\] Bloquear Upload Antecipado: Implementar regra de validação na plataforma para impedir o envio de comprovantes de renda antes do preenchimento dos dados adicionais.
  - \[O grupo\] Adicionar Data Hora: Inserir campos de data e hora de criação no layout de exibição de documentos para facilitar o acompanhamento do histórico.
  - \[O grupo\] Refinar Proposta Técnica: Realizar o refinamento técnico da proposta durante o período da tarde.
  - \[O grupo\] Criar rotas: Criar as histórias de usuário para as rotas específicas de cada aba do sistema.
  - \[O grupo\] Definir checklist: Desenvolver a estrutura do checklist na página, incluindo a lista de itens e seus respectivos status.
  - \[O grupo\] Implementar oferta: Criar a história de usuário para a implementação da tela de oferta completa.
  - \[Erika Miwa Takahama\] Solicitar motivos: Solicitar ao Wallas a lista completa dos motivos de descarte utilizados.
  - \[Erika Miwa Takahama\] Agendar reunião: Agendar reunião com Ana e Alice para apresentar os estudos de decisões assistidas.
  - \[Erika Miwa Takahama\] Adicionar modal: Implementar modal de confirmação para as ações de concluir e reabrir tarefas.

  
  

### **Detalhes**

  - **Objetivos do Portal de Operações**: Tatiana Nogueira e Renan Santos estabeleceram que o objetivo é integrar funcionalidades ao portal comercial, dividindo o desenvolvimento em um bloco de documentos e outro de edição de dados, começando pelo checklist para guiar o consultor.
  - **Estrutura de UI e Fluxo de Trabalho**: Erika Miwa Takahama apresentou uma proposta baseada na estrutura de "Auto-fin", adaptada para o "Auto-equity", incluindo filtros de status, colunas de etapas do funil e uma barra lateral para tarefas, com uma possível funcionalidade de "próximo contato" a ser validada com Paula.
  - **Visualização da Proposta**: Foi definido que a interface exibirá as condições escolhidas e a calculadora de detalhes da proposta, permitindo ao consultor realizar a escolha e concluir a tarefa.
  - **Gerenciamento de Links e Validações**: Para etapas como OTP (autenticação), vistoria e Pix, foi decidido que o sistema disponibilizará um link para o cliente realizar a ação, em vez de realizar a validação direta no sistema (Netrin), simplificando a jornada do consultor.
  - **Riscos de Fraude e Pix**: Aurelio Saraiva e Ronaldo Dias alertaram sobre os riscos de fraude e a necessidade de validação para evitar problemas de desembolso no contrato (ECD), concluindo que, embora a validação automática seja complexa, ela é obrigatória para evitar retrabalho manual.
  - **Reabertura de Tarefas**: O grupo discutiu a necessidade de permitir a reabertura de tarefas, concordando que etapas como "Ofertas" e "Documentos" devem ser reabertas caso ocorram erros ou refluxos, enquanto outras podem não exigir essa funcionalidade.
  - **Autenticação (OTP)**: Renan Santos e Aurelio Saraiva debateram a necessidade do OTP (autenticação) se o consultor já estiver em contato com o cliente; foi concluído que manter o OTP é essencial para garantir a validade dos dados de contato (e-mail/telefone) para assinaturas contratuais.
  - **Status de Autenticação**: Erika Miwa Takahama sugeriu e o grupo concordou em considerar melhorias futuras para a autenticação, permitindo a confirmação via clique no link enviado em vez de apenas código, dependendo de alinhamento com a equipe de autenticação.
  - **Gerenciamento de Documentos**: Foi definido que a interface de documentos mostrará os arquivos anexados, filtrados por tipo, permitindo a adição e visualização. O sistema não terá automação em tempo real sem atualização de página.
  - **Refluxo e Histórico de Documentos**: Ronaldo Dias e Renan Santos decidiram que, em casos de refluxo (rejeição de documentos), os arquivos anteriores devem ser mantidos como histórico, com a adição de data e hora para clareza na análise.
  - **Dados Adicionais**: Renan Santos e Erika Miwa Takahama discutiram a inclusão de dados de patrimônio e renda nos campos adicionais, decidindo postergar essa implementação para fases posteriores do projeto.
  - **Consistência de Dados Profissionais**: Ronaldo Dias levantou a preocupação sobre a necessidade de preencher dados profissionais antes do upload de documentos de renda para evitar inconsistências, sugerindo que essa regra seja aplicada na plataforma.
  - **Responsável pela Proposta**: Renan Santos esclareceu que a visualização do consultor responsável ainda não está disponível porque a LAP (Loan Application) não possui campo para essa associação, dependendo de integração futura com o sistema Zorro.
  - **Descarte de Propostas**: O grupo identificou a necessidade de um botão para descartar propostas, com a obrigatoriedade de selecionar um motivo estruturado (evitando texto livre) para permitir análises estatísticas futuras.
  - **Transição de Decisões Assistidas**: Renan Santos reforçou o objetivo de migrar tarefas que hoje estão em "Decisões Assistidas" (como refluxos e ajustes de renda) para o novo portal, visando unificar a experiência do consultor.
  - **Confirmação de Ações**: Kauan Takeda sugeriu a implementação de modais de confirmação para ações de concluir ou reabrir tarefas, visando evitar cliques acidentais e erros no orquestrador.
  - **Roteiro de Entregas (Roadmap)**: Renan Santos estruturou o cronograma: Fase 1 (rotas para abas, checklist e status), Fase 2 (cópia de links), Fase 3 (oferta completa) e Fase 4 (documentos e dados adicionais).
  - **Organização das Tarefas (Épico)**: Foi decidido agrupar as entregas em um único épico de "tarefitas", utilizando subtarefas para organizar as histórias de usuário de forma eficiente.
  - **Integração com LAP**: Renan Santos esclareceu que o front-end consumirá as etapas (steps) diretamente da LAP. Tarefas como "Assinatura de Contrato" só aparecerão quando forem geradas pelo sistema, evitando a necessidade de o front-end possuir uma réplica da lógica do backend.
  - **Escopo de Auto-equity vs. Top-up**: O grupo reconheceu que a solução atual é focada em Auto-equity. Casos de "Top-up" possuem workflows distintos que deverão ser tratados separadamente em futuras interações.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NHhvLvAwd2Fcl7L94MW1DxIXOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
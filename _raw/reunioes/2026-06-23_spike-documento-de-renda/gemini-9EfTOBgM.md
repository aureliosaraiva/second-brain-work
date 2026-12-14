# ð Observações  

 jun. 23, 2026

## Spike documento de Renda

convidado [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Spike documento de Renda](https://calendar.google.com/calendar/event?eid=N2FzODU5N2htY2p0dWUzbWxvNmJjYzM0YXQgZ3VzdGF2by51ZWtpdGFAY3JlZGl0YXMuY29t)

Registros da reunião [Gravação](https://drive.google.com/file/d/1FHFAxJIFQvOKIlvb4lI2NMnBD1ePNGQr/view?usp=drive_web) 

  
  

### Resumo

Reunião de alinhamento técnico definiu configurações de transcrição, requisitos de backend e estratégia de upload.  
  
**Configurações e Requisitos Iniciais**  
Agenda terá transcrição automática em português. Backend requer suporte a documentos de renda e envio de metadados.  
  
**Arquitetura e Integração**  
Profissão será capturada no início do fluxo. A estratégia de upload conjunto foi adotada para garantir estabilidade.  
  
**Frontend e Validações**  
Telas serão adaptadas com validação de renda e formatos PDF. Validações via metadados tratarão erros de requisição.

  
  

### Próximas etapas

  - \[O grupo\] Configurar Transcrição: Ativar transcrição e definir idioma como português nas configurações de todas as novas reuniões.
  - \[Gustavo Akira Uekita\] Criar Tarefas Jira: Criar as tarefas de desenvolvimento no Jira baseadas no escopo dos Spikes definidos.
  - \[Gustavo Akira Uekita\] Documentar Solução: Adicionar tarefas de documentação de solução e guia de integração no Jira.
  - \[Gustavo Akira Uekita\] Consultar Gui: Validar com o Gui o comportamento do sistema caso o campo de status da pessoa venha nulo.
  - \[Gustavo Akira Uekita\] Anexar Spikes: Anexar os documentos de Spike no Jira para facilitar a consulta.

  
  

### Detalhes

  - **Configuração de Transcrição na Agenda**: Henrique Luiz Sousa orienta que as configurações padrão da agenda devem ser alteradas para ativar a transcrição automaticamente, garantindo que o idioma esteja definido como português para todas as futuras agendas marcadas.
  - **Modificações no Backend para Documentos de Renda**: Gustavo Akira Uekita apresenta o \*spike\* de \*backend\*, destacando a necessidade de adicionar suporte a documentos de renda, enviar a profissão do \*lead\* no \*start capture\* e incluir metadados em cada arquivo especificando se a renda é principal ou secundária.
  - **Mapeamento de Informações Profissionais**: O sistema utilizará os campos \*current\* e \*status\* da \*person\* para definir o fluxo do \*frontend\*. O \*status\* inclui categorias como CLT, \*freelancer\*, \*civil servant\*, entre outras. Caso o \*status\* retorne nulo, a equipe avaliará a implementação de um valor padrão ou uma tela de erro específica para o usuário, conforme a orientação de Gui.
  - **Decisão da Estratégia de Integração**: Gustavo Akira Uekita opta por buscar a profissão diretamente no \*start capture\* para manter a consistência com o padrão arquitetural atual. O \*start capture\* deve ser invocado para inicializar a captura e garantir a integridade dos dados necessários para o \*provider\*.
  - **Alterações Técnicas e Validações no Backend**: A implementação incluirá novos \*providers\* para documentos de renda e validações via metadados. O sistema retornará erro 422 para requisições de \*salary slip\* sem a definição de \*income role\*. Adicionalmente, haverá ajustes na lógica de salvamento de arquivos para tratar corretamente documentos de "front and back" e evitar falhas de processamento.
  - **Adaptações nas Telas de Upload do Frontend**: As telas de \*upload\* e sucesso serão adaptadas para receber os novos campos de profissão e metadados. O formato aceito para \*salary slips\* será exclusivamente PDF. A lógica de renda extra será habilitada para perfis específicos, como CLT, \*civil servant\* e \*retired\*, com alterações de \*labels\* e instruções nos componentes de interface já existentes.
  - **Estratégia de Upload e Mitigação de Riscos**: A equipe decide manter o padrão de envio conjunto de arquivos em vez de realizar \*uploads\* paralelos. Esta decisão visa mitigar riscos, facilitar testes de regressão e reduzir o tempo de implementação, priorizando a estabilidade da entrega sobre a otimização de performance neste momento.
  - **Planejamento de Tarefas e Observabilidade**: Gustavo Akira Uekita criará tarefas no Jira para as implementações discutidas. A documentação será integrada ao fluxo de desenvolvimento e revisão. A equipe também se compromete a verificar a observabilidade e realizar testes no ambiente de \*stage\* antes da conclusão das entregas do segundo trimestre.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=IKXhZ45RX7jgXi_hQHIHDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
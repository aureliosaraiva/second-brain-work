# **ð Observações**  

 out. 13, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjEwMTNUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Reunião de alinhamento cobrindo testes de integração e validação de fluxos e melhorias no Datadog  
  
**Testes de Integração e Treinamento**  
Caracterização testada parcialmente em staging. Decisão de criar vídeos explicativos para treinamento comercial.  
  
**Análise de Logs e Datadog**  
Analise de logs e webhooks indicou falha no gatilho de fila. Sugestao de criar dashboard no Datadog para monitoramento.  
  
**Ajustes de Roteamento e Acessos**  
Identificada divergencia de roteamento em esteira antiga. Alinhada criacao de habilidades na Twilio e gestao de acessos.

  
  

### **Decisões**

## **Alinhada**

  - **Utilização de vídeo de apoio para treinamento** Ficou alinhado que a equipe produzirá um vídeo instrucional de apoio para apresentar a nova entrega aos consultores antes de eventuais sessões de tira-dúvidas.

  
  

### **Próximas etapas**

  - \[Erika Miwa Takahama, Naionara Ramos De Maceda\] Criar material apoio: Gravar e enviar vídeos de apoio explicando o funcionamento da integração entre Zorro e backoffice para a equipe comercial.
  - \[Naionara Ramos De Maceda\] Implementar logs: Implementar logs no CRM bridge para monitorar e garantir o registro correto da chamadas.
  - \[Renan Santos, Naionara Ramos De Maceda\] Analisar PR: Analisar o pull request enviado pela Isa para verificar se a criação de habilidades no ambiente de staging é suportada ou se um novo PR é necessário.
  - \[Naionara Ramos De Maceda\] Solicitar acessos: Solicitar acesso aos ambientes de staging e produção da Twilio seguindo o padrão de chamados estabelecido por Kauan.
  - \[Naionara Ramos De Maceda\] Coordenar testes: Coordenar sessões de testes com o Vittor utilizando novos leads para evitar conflitos com as esteiras antigas.

  
  

### **Detalhes**

  - **Início da Reunião e Alinhamento de Prazos**: Erika Miwa Takahama e Naionara Ramos De Maceda discutiram a surpresa em relação à alteração de horário e à duração mais curta da reunião de refinamento. Em seguida, Renan Santos sugeriu descartar um lead para testes manuais posteriores, com a concordância de Naionara Ramos De Maceda.
  - **Status dos Testes da Caracterização e Integração**: Renan Santos relatou que a caracterização está parcialmente testada em staging devido a uma massa de teste muito pequena que exige a criação manual de leads com cenários diferentes. Renan Santos garantiu que os testes manuais nos endpoints específicos estão funcionais para validar a integração, restando apenas identificar eventuais falhas de integração. Tatiana Nogueira levantou a necessidade de treinamento para a equipe comercial, e Renan Santos esclareceu que, além do backoffice, os consultores utilizam a Zorro para modificar leads.
  - **Desenvolvimento de Material de Apoio em Vídeo**: Tatiana Nogueira sugeriu a criação de um vídeo explicativo para orientar a equipe comercial, proposta apoiada por Renan Santos, que recomendou enviar o material com antecedência para coletar dúvidas antes de uma chamada. Tatiana Nogueira solicitou que Erika Miwa Takahama e Naionara Ramos De Maceda criassem os vídeos de apoio. Erika Miwa Takahama questionou se deveriam incluir a funcionalidade da Zorro, e após ponderações, Renan Santos e Naionara Ramos De Maceda confirmaram que o uso da Zorro é aplicável e requer treinamento básico para demonstrar a sincronização entre a Twilio, a Zorro e o backoffice.
  - **Visibilidade do Backoffice e Permissões da Liderança**: Renan Santos avaliou a viabilidade de testar o fluxo com o Lucas em ambiente de staging, debatendo limitações de visualização de listas completas e restrições de e-mail no backoffice. Naionara Ramos De Maceda e Renan Santos discutiram as diferenças de acesso entre a liderança comercial e a equipe de formalização e crédito, concluindo que a liderança comercial visualiza tarefas apenas pela Zorro, enquanto formalização e crédito utilizam o backoffice. Em seguida, Renan Santos realizou um teste prático de transbordo de lead com uma conversa ativa na Twilio.
  - **Análise de Logs e Descarte de Leads**: Renan Santos e Naionara Ramos De Maceda analisaram o acionamento de logs e webhooks da Zorro após a mensagem recebida. Como o lead não mudou de fila nem de consultor, o gatilho não foi acionado, levando Renan Santos a descartar o lead na Twilio e descontinuar a proposta correspondente. Naionara Ramos De Maceda verificou os registros de staging enquanto Tatiana Nogueira questionou sobre as tags no sistema de CRM, esclarecidas por Renan Santos.
  - **Implementação de Dashboards de Monitoramento no Datadog**: Renan Santos sugeriu a criação de um dashboard no Datadog utilizando filtros por LAP para facilitar a leitura de todos os logs de um fluxo específico, auxiliando na resolução de problemas futuros. Naionara Ramos De Maceda constatou a ausência de logs específicos do Origination Border e comprometeu-se a inserir logs no CRM Bridge no dia seguinte para rastrear chamadas e retornos.
  - **Dificuldades em Testes de Produção**: Renan Santos e Naionara Ramos De Maceda discutiram a impossibilidade de criar leads de teste em produção devido aos critérios rigorosos de análise de crédito, mencionando que a maioria reprova, exceto os dados de um colega chamado Ronaldo. Naionara Ramos De Maceda investigou registros de horário e do Origination Border para rastrear falhas de retorno e payloads.
  - **Encerramento de Conversas na Twilio e Configuração de Filas**: Renan Santos concluiu uma conversa na Twilio clicando no botão de concluído para verificar a remoção da carteira, mas o lead permaneceu na carteira, possivelmente devido a um atraso ou à ausência prévia da fila no sistema. Renan Santos verificou a possibilidade de criar habilidades de atendimento e buscou contato com a Isa para verificar a permissão de criação de filas.
  - **Contornos de API e Divergências de Roteamento**: Renan Santos explicou um comportamento de API onde uma requisição POST com dados filtrados atua como GET. Após novos testes de transbordo e reenvio de mensagens, Naionara Ramos De Maceda e Renan Santos identificaram uma divergência onde o sistema considerava incorretamente uma esteira antiga, exigindo verificação adicional sobre a origem dos dados do cliente.
  - **Criação de Habilidades, Pull Requests e Gestão de Acessos**: Renan Santos compartilhou instruções da Isa sobre a criação manual de habilidades no console da Twilio e a necessidade de abrir pull requests para esteira e staging. Devido a restrições de horário, Renan Santos sugeriu que Naionara Ramos De Maceda realize testes futuros com Vittor e a Isa, cujos leads não apresentam o problema de esteira antiga. Por fim, Naionara Ramos De Maceda alinhou a solicitação de acessos à Twilio de staging e produção, pontuando a lentidão no processo de liberação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LTpXb7SSAv2b3YdDWKGYDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
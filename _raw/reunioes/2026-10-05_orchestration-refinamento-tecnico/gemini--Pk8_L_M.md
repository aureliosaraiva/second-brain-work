# **ð Observações**  

 out. 5, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjEwMDVUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PY_vLin94gcr9OulnmsSZyJrbg8zE2qBcXH-Pk8_L_M/edit?usp=drive_web&tab=t.iokz183klh6b) [Gravação](https://drive.google.com/file/d/1SjoU1FV9yBplJQ4plhXNl1Am3xucdCni/view?usp=drive_web) 

  
  

### **Resumo**

Atualizações de inteligência artificial e reestruturação comercial via automação e alinhamento técnico.  
  
**Avanços da inteligência artificial**  
Desenvolvimento do fluxo de quitação com entrega estipulada para o dia 16.  
  
**Reestruturação da tarefa comercial**  
Transformação da coleta em etapa de cliente gerenciada por inteligência artificial.  
  
**Divisão de frentes de trabalho**  
Alinhamento de prazos e distribuição de demandas operacionais paralelas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Atribuição do cadastro de boleto à formalização** O grupo propôs que a equipe de formalização realize o cadastro dos dados do boleto, mas a definição ficou pendente de confirmação com o time.

  

## **Alinhada**

  - **Transformação da tarefa de coleta em etapa customer** O time definiu que a coleta de boleto de IQ passa a ser uma etapa do tipo customer sem tela para o usuário, sendo resolvida pela IA ou pelo backoffice.
  - **Tratamento de refluxo por reabertura de etapa** O time alinhou que o refluxo do processo usará a reabertura da etapa de coleta original em vez de criar uma tarefa comercial dedicada.
  - **Adaptação do backoffice para upload de IQ** A equipe estabeleceu que irá adaptar a interface de tarefas no backoffice para permitir o upload e a conclusão específica do boleto de IQ.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Confirmar formalização: Verificar com o time de formalização se eles podem realizar o cadastro dos boletos de IQ.
  - \[O grupo\] Adaptar tela upload: Criar e adaptar uma nova tarefa de upload específica para os boletos de IQ no backoffice.
  - \[O grupo\] Atualizar orquestrador: Modificar o fluxo do orquestrador para integrar a nova etapa de coleta de documentos como um passo do tipo customer.
  - \[O grupo\] Ajustar tela oferta: Implementar as melhorias da release zero na tela de oferta.
  - \[O grupo\] Agendar reunião extra: Marcar um horário adicional para finalizar o alinhamento das frentes de trabalho.
  - \[O grupo\] Análise de Crédito: Executar a análise manual de crédito para agilizar os processos. Focar nesta demanda até quarta-feira.
  - \[O grupo\] Reunião às 16h: Realizar a reunião agendada para discutir os temas pendentes. Encontrar-se às 16 horas.

  
  

### **Detalhes**

  - **Atualizações no Fluxo de IQ e Prazos da Inteligência Artificial**: Tatiana Nogueira e Renan Santos iniciam a discussão informando que a equipe de inteligência artificial avançou rapidamente no tratamento de IQ (quitação), implementando a identificação de leads através de formulários, confirmação de valores e simulações. Renan Santos estipula o prazo de entrega da inteligência artificial para a próxima sexta-feira, dia 16, contemplando o fluxo completo com upload, análise de formalização e recebimento de boletos.
  - **Reestruturação da Tarefa Comercial para Etapa de Cliente**: Tatiana Nogueira, Renan Santos e Mateus Alcova avaliam as melhorias da release R1, decidindo transformar a tarefa comercial de coleta de boleto de IQ em uma etapa do tipo cliente ("customer"). Renan Santos explica que essa etapa funcionará sem uma tela dedicada para o usuário no front-end, servindo para bloquear a revisão até sua conclusão, enquanto a inteligência artificial conduzirá o processo por trás dos panos.
  - **Dinâmica de Comunicação e Notificações Comerciais**: Renan Santos detalha os cenários de atendimento, explicando que a inteligência artificial disparará mensagens proativas para leads que nunca interagiram com a empresa ou que ainda não passaram por transbordo. Para casos em que o atendimento já foi transferido para o comercial, Renan Santos aponta que as notificações ocorrerão via Slack, mantendo a diretriz de utilizar a inteligência artificial como primeiro ponto de contato em substituição à antiga obrigação de direcionamento imediato a consultores. Vinicius Rodrigues questiona os disparos, ao que Renan Santos esclarece que réguas de comunicação e mensagens baseadas em templates abrirão janelas de conversa via WhatsApp.
  - **Divisão de Responsabilidades no Cadastro de Boletos**: Renan Santos define que a atuação do comercial na coleta de IQ consistirá unicamente no upload do documento, transferindo a responsabilidade de validação e cadastro dos dados para a equipe de formalização. Vinicius Rodrigues e Renan Santos confirmam que, caso a equipe de liberação identifique vencimentos ou inadequações, o fluxo acionará um refluxo para reabrir a etapa de coleta de boleto e retomar o contato com a inteligência artificial.
  - **Correção de Débito Técnico e Desenho Macro do Processo**: Gustavo Bertolino manifesta dúvidas sobre a ausência de uma interface de usuário, levando Marcelo Rodrigues (Marcelinho) a esclarecer que a utilização anterior de ferramentas de decisão assistida para tratar o fluxo comercial representava um débito técnico. Marcelo Rodrigues (Marcelinho) argumenta que o processo macro exige uma tarefa legítima pertencente ao usuário, independentemente do canal, e Renan Santos concorda em ajustar o refluxo para reabrir a tarefa existente do cliente em vez de criar uma atividade comercial paralela.
  - **Tratamento de Transbordos e Conclusão de Tarefas no Backoffice**: Vinicius Rodrigues questiona como o comercial concluirá as etapas caso ocorra um transbordo da inteligência artificial. Renan Santos demonstra que o backoffice dispõe de uma aba de tarefas contendo permissões para o consultor concluir manualmente etapas de documentos e ofertas através do editor de LAP. Marcelo Rodrigues (Marcelinho) ilustra o funcionamento prático ao localizar um lead pendente na interface.
  - **Sincronização entre Orquestrador e Configurações da Inteligência Artificial**: Vinicius Rodrigues e Renan Santos alinham as dependências técnicas, determinando que a equipe de tecnologia deve preparar o orquestrador paralelamente à finalização, por parte da equipe de inteligência artificial, das configurações de atendimento ao IQ. Renan Santos reforça que, caso a inteligência artificial ainda não esteja operacional, o sistema realizará o transbordo para o comercial normalmente, permitindo que a etapa de cliente seja concluída tão logo ocorra o upload.
  - **Adaptação da Interface de Upload para Múltiplos Arquivos de IQ**: Marcelo Rodrigues (Marcelinho) exibe o botão de conclusão de tarefas na interface da LAP, enquanto Renan Santos observa que o layout atual de upload é restrito a documentos de identidade. Mateus Alcova, Renan Santos e Gustavo Bertolino concluem ser imprescindível o desenvolvimento de uma interface específica para IQ que suporte múltiplos arquivos, abrangendo boletos, contratos e extratos bancários.
  - **Divisão de Frentes de Trabalho e Próximos Passos**: Renan Santos propõe a divisão da equipe em frentes paralelas para acelerar as entregas até quarta-feira, abrangendo atualizações na tela de oferta da release R0, replicação de uploads no backoffice e ajustes no orquestrador referentes à release R1. Os participantes agendam uma nova reunião para as 16:00 horas com o objetivo de distribuir as demandas operacionais entre os membros presentes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Lo4VqXd_nxXxnqMbnPqhDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 5, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:01:08**

  

**Marcelo Rodrigues (Marcelinho):** E aí,

**Vinicius Rodrigues:** Tô e bom de cara,

**Marcelo Rodrigues (Marcelinho):** beleza?

**Vinicius Rodrigues:** já voltei. Você acredita? Loucura demais, mano.

**Marcelo Rodrigues (Marcelinho):** Por quê? Como assim voltou?

**Vinicius Rodrigues:** Deixa eu ver se tá tá gravando.

**Marcelo Rodrigues (Marcelinho):** Tá,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** tá gravando.

**Vinicius Rodrigues:** é, acho que só repensaram.

  
  

### **A transcrição foi encerrada após 00:01:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 jul. 23, 2026

## **Time Comercial no Backoffice**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Time Comercial no Backoffice](https://calendar.google.com/calendar/event?eid=MjZyY2NyMXFhYTMxcWxpcG1yN2V1bXJiY2YgcmVuYW4uc2FudG9zMkBjcmVkaXRhcy5jb20)

  
  

### **Resumo**

Reunião definiu fluxos comerciais integrados, estratégias de segurança para dados sensíveis e priorização de funcionalidades futuras.  
  
**Integração do time comercial**  
Adotou-se o fluxo de decisão assistida como solução paliativa para o time comercial. O objetivo futuro é a criação de uma carteira dedicada.  
  
**Segurança e acesso digital**  
Definiu-se o bloqueio imediato da aba de análises para o time comercial visando proteger dados sensíveis. Filtros de acesso individual serão implementados via código.  
  
**Gestão de propostas**  
Decidiu-se aumentar o prazo de expiração das propostas para 15 dias para evitar descartes desnecessários. O foco imediato mantém a manutenção do estado para transferências.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Pesquisar uso do Cloud no celular: Verificar a funcionalidade de compartilhamento de dados entre celular e computador e notificar Tatiana Nogueira sobre as descobertas.
  - \[Tatiana Nogueira\] Comunicar Ana Brun: Informar a coordenadora Ana Brun sobre o assunto delicado referente às restrições de acesso de dados do time comercial.
  - \[O grupo\] Ajustar prazo da proposta: Discutir e validar no GT o aumento do prazo da proposta de 7 para 15 dias.
  - \[O grupo\] Restringir acesso comercial: Implementar filtro por e-mail no código para restringir a visibilidade da aba de análises para usuários comerciais.
  - \[O grupo\] Confirmar requisito endereço: Verificar com Titol a obrigatoriedade do fornecimento de endereço completo para processos de subida de gravame.
  - \[O grupo\] Atualizar módulo ativos: Adicionar campo para armazenamento de endereço informado manualmente no módulo de ativos com status correspondente, caso a necessidade seja validada.

  
  

### **Detalhes**

  - **Dificuldades de Acesso ao Cloud**: Tatiana Nogueira relata dificuldades de login e sincronização entre o celular e o desktop no sistema da Creditas. Renato Filippelli sugere verificar o status do login, confirmando que o recurso permite o compartilhamento entre dispositivos.
  - **Integração do Time Comercial**: O grupo discute a estratégia de integração do time comercial. Tatiana Nogueira, Marcelo Rodrigues (Marcelinho) e os demais concordam em iniciar com um fluxo de decisão assistida como uma solução paliativa, reconhecendo que a criação de uma carteira de atendimento é a solução ideal a longo prazo.
  - **Controle de Acesso e Segurança**: Kauan Takeda esclarece que a implementação atual utiliza componentes de bloqueio. O grupo define que, como medida de segurança imediata, o acesso do time comercial à aba "Análises" deve ser bloqueado para evitar que visualizem dados sensíveis de risco.
  - **Definição do Fluxo de Trabalho**: Tatiana Nogueira detalha o processo, onde o time de formalização encaminha tarefas para o comercial caso surjam pendências, como restrições ou divergência de Unidade Federativa (UF). O consultor comercial entra em contato com o cliente para resolver a questão e, posteriormente, encerra a tarefa, devolvendo-a para a formalização.
  - **Consultoria Comercial**: Os participantes confirmam que a função do consultor comercial é atuar como um consultor, auxiliando o cliente na resolução de problemas, como a transferência de veículos ou regularização de endereços, conforme necessário.
  - **Responsabilidade pelos Dados**: O grupo determina que é responsabilidade do comercial atualizar as informações, como endereços, no sistema de backoffice, mantendo o processo similar ao que já era praticado anteriormente.
  - **Regras de Expiração de Propostas**: Renato Filippelli questiona a regra atual de expiração de propostas em 7 dias, sugerindo que ela é insuficiente. Tatiana Nogueira e o grupo avaliam a necessidade de aumentar esse prazo para pelo menos 15 dias para evitar que propostas sejam descartadas desnecessariamente.
  - **Gestão de Prazos e Expectativas**: Ronaldo Dias e Renan Santos discutem que, independentemente do prazo estipulado (15 ou 30 dias), o comercial deve gerenciar a expectativa do cliente. O grupo conclui que o comercial possui autonomia para conduzir o atendimento de forma humana e criativa para garantir a conversão da venda.
  - **Transferência de Veículos**: Vinicius Rodrigues observa que a maior parte dos clientes prefere manter a Documento Único de Transferência (DUT) no mesmo estado, sendo rara a necessidade de transferência. A decisão é focar no cenário de manutenção do estado, deixando a opção de transferência para desenvolvimentos futuros.
  - **Desenvolvimento da Funcionalidade de Transferência**: Tatiana Nogueira e Renan Santos discutem a importância de não esquecer a implementação da funcionalidade de transferência de UF no futuro, embora o foco imediato seja manter a simplicidade para garantir a entrega.
  - **Restrição de Acesso por Usuário**: Renato Filippelli levanta a preocupação de que usuários comerciais não devem ter visibilidade das tarefas de outros usuários. Renan Santos confirma que é possível implementar filtros no código (BFF) baseados no grupo ou e-mail do usuário para restringir a visão apenas às suas atividades.
  - **Priorização da Carteira de Atendimento**: Aurelio Saraiva e Tatiana Nogueira reiteram que, embora o modelo de decisão assistida seja paliativo, a criação de uma carteira de atendimento é a próxima prioridade do time para permitir a escalabilidade e o comissionamento adequado.
  - **Implementação Técnica dos Filtros**: O grupo debate a complexidade de bloquear tarefas individuais. Concordam que, por ora, a prioridade máxima é bloquear a aba "Análises" e que a implementação de filtros via código, embora exija desenvolvimento, é viável e necessária para o controle adequado.
  - **Monitoramento e Segurança de Dados**: Renan Santos destaca que, como a equipe é pequena e o ambiente é controlado, o risco de vazamento de informações é mitigado, e que registros de log são suficientes para auditar as ações dos consultores enquanto o filtro de acesso total é desenvolvido.
  - **Abordagem Técnica para o Filtro**: Marcelo Rodrigues (Marcelinho) e Renan Santos concordam em utilizar lógica de filtros no backend, verificando o grupo do usuário através do token, para garantir que o comercial visualize apenas o contexto pertinente à sua função.
  - **Necessidade de Endereço Completo**: Tatiana Nogueira menciona que está alinhando com Raquel e Dalton a real necessidade de obter o endereço completo do cliente para o registro de gravame, ou se apenas a Unidade Federativa é suficiente.
  - **Agilidade no Desenvolvimento**: Ronaldo Dias provoca o time sobre a necessidade de maior agilidade na tomada de decisões e na definição de arquitetura, alertando que o tempo gasto em discussões não deve exceder o tempo de implementação.
  - **Armazenamento de Informações Manuais**: O grupo discute a alternativa técnica de salvar endereços informados manualmente pelo consultor no sistema. Aurelio Saraiva sugere que esses dados devem ser marcados com um status claro de que não são informações verificadas, permitindo o avanço do processo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=YzsdTRRS-NKqA-gWBTKADxISOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
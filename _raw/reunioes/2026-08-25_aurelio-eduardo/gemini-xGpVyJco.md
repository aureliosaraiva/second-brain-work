# **ð Observações**  

 ago. 25, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjA4MjVUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião abordou governança de repositórios, estratégia de modernização de sistemas e validação técnica da aplicação Rentals.  
  
**Governança e padrões técnicos**  
A criação de repositórios foi centralizada via Backstage para garantir metadados corretos. A transição para Kotlin foi definida como prioridade na modernização tecnológica das aplicações.  
  
**Estratégia do sistema Rentals**  
A reescrita da aplicação Rentals ocorrerá via prova de conceito paralela para contornar ceticismo da liderança. A integração de um módulo no back-office existente simplificará a gestão.  
  
**Testes e automação futura**  
O uso do agente Zelador auxiliará na identificação de dívidas técnicas e cobertura de testes. Assinaturas in-screen serão expandidas para eliminar atritos na experiência do usuário.

  
  

### **Decisões**

## **Alinhada**

  - **Processo de criação de repositórios** A criação de novos repositórios deve ser realizada exclusivamente via Backstage para garantir a inclusão de metadados obrigatórios.
  - **Arquitetura do módulo Rental** A reescrita da aplicação 'Rentals' será implementada como um módulo dentro do Backoffice, visando a utilização da estrutura de autenticação e deploy existentes.
  - **Suporte a PHP no agente Zelador** O suporte à linguagem PHP será habilitado no agente 'Zelador' para auxiliar na análise e no aumento da cobertura de testes da aplicação legada.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=TaEAgLMpry9KwSXAkdarDxIYOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=TaEAgLMpry9KwSXAkdarDxIYOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Verificar detalhes do offsite: Consultar as informações sobre horários e entrada no canal do Slack mencionado por Aurelio.
  - \[Eduardo Maçan\] Integrar projetos no backoffice: Discutir com André a migração da reescrita da aplicação rentals para um módulo dentro do backoffice.
  - \[Aurelio Saraiva\] Habilitar PHP no agente: Configurar o suporte para a linguagem PHP no agente zelador dentro do repositório da aplicação.
  - \[Eduardo Maçan\] Registrar experiência atual: Gravar a experiência de assinatura de contratos e capturar telas para apresentar ao Sérgio.
  - \[Eduardo Maçan\] Orientar equipe: Instruir o time sobre a estratégia de reescrever a aplicação utilizando o padrão de módulo no backoffice.

  
  

### **Detalhes**

  - **Vida pessoal e preparo para o offsite**: Eduardo Maçan e Aurelio Saraiva iniciaram a conversa compartilhando atualizações sobre seus treinos de corrida, com Eduardo mencionando o preparo para um desafio de 20 quilômetros planejado para outubro. Além disso, eles discutiram a logística para o próximo offsite da empresa, confirmando que os detalhes sobre o horário de check-in estão disponíveis em uma mensagem no canal de engenharia do Slack.
  - **Configurações do Slack**: Eduardo Maçan relatou dificuldades em encontrar canais de comunicação importantes, percebendo que estavam silenciados. Aurelio Saraiva explicou que o Slack possui uma funcionalidade que arquiva ou silencia automaticamente canais com pouca interação ou que não são acessados frequentemente, esclarecendo que essa configuração pode ter causado o inconveniente.
  - **Governança na criação de repositórios**: Eduardo Maçan abordou dificuldades enfrentadas pela equipe de seguros para criar novos repositórios, especialmente devido à ausência pontual de liderança técnica. Aurelio Saraiva esclareceu que a permissão de criação de repositórios diretamente pelo GitHub foi removida para todos os usuários, sendo agora centralizada através do Backstage, o que garante que todos os metadados necessários sejam incluídos no momento da criação.
  - **Estratégia de modernização tecnológica**: Foi discutida a transição de aplicações de .NET Framework para .NET Core e, posteriormente, a adoção de Kotlin para novas aplicações dentro da unidade de seguros. Aurelio Saraiva enfatizou a importância de a equipe começar a se ambientar com Kotlin, embora não haja uma data de corte definitiva para o .NET, ressaltando que o desenvolvimento deve seguir os padrões técnicos estabelecidos e passar pelos processos de revisão necessários.
  - **Reescrita da aplicação "Rentals"**: Eduardo Maçan apresentou a iniciativa da "Rogue Squad" para reescrever a aplicação de "Rentals", utilizando agentes de inteligência artificial. O objetivo é reduzir a dependência técnica de Eron e modernizar o sistema, mantendo inicialmente o banco de dados MySQL enquanto se prioriza a reescrita do front-end e a separação das regras de negócio.
  - **Desafios com a arquitetura do "Rentals"**: Durante o planejamento, descobriu-se que o back-end da aplicação "Rentals" utiliza PHP puro, em vez do framework Laravel como esperado, o que torna o processo de migração e normalização do banco de dados mais complexo. Eduardo Maçan e Aurelio Saraiva concordaram que, apesar do desafio, a reescrita é necessária para evitar a perpetuação de dívida técnica e permitir que o time evolua sem dependências críticas.
  - **Hospedagem do front-end para "Rentals"**: Aurelio Saraiva sugeriu que, em vez de subir uma nova aplicação independente para o front-end de "Rentals", o time deveria criar um módulo dentro da aplicação de back-office existente. Essa abordagem permitiria aproveitar a autenticação e os padrões já estabelecidos, evitando a criação de uma estrutura desestruturada e facilitando a gestão do deploy. Eduardo Maçan planeja discutir essa estratégia com André, que está gerenciando o projeto.
  - **Prova de Conceito (POC) do "Rentals"**: Eduardo Maçan destacou que a liderança de produto está cética quanto à reescrita, por isso a estratégia será realizar uma prova de conceito paralela, utilizando tempo dedicado da equipe para provar a viabilidade da solução antes de apresentá-la publicamente. O foco será manter um eixo de tecnologia fixo enquanto se modernizam as outras partes, garantindo uma evolução segura.
  - **Uso do agente "Zelador" com PHP**: Discutiu-se a possibilidade de usar o agente de IA "Zelador" para ajudar na identificação de dívida técnica, como falta de testes e bibliotecas desatualizadas no projeto PHP. Aurelio Saraiva explicou que será necessário criar uma nova imagem Docker com suporte a PHP para o agente rodar com autonomia. Eduardo Maçan planeja implementar essa integração para auxiliar na cobertura de testes e facilitar a migração.
  - **Estratégia de observabilidade e autonomia da equipe**: Aurelio Saraiva comentou que o time de modernização está operando com boa autonomia, permitindo que ele foque em observabilidade e processos de automação. Ele destacou que intervenções pontuais têm sido suficientes, o que é um sinal positivo de maturidade da equipe.
  - **Experiência de assinatura de documentos**: O debate sobre a experiência de assinatura de documentos, especificamente sobre a necessidade de redirecionamento para o e-mail do usuário, foi esclarecido. Aurelio Saraiva confirmou que a empresa já possui a capacidade técnica de realizar assinaturas diretamente na interface (in-screen) para outros produtos, como o "Consignado", e que esse recurso pode ser expandido para os novos componentes de assinatura, eliminando o atrito de saída da aplicação.
  - **Próximos passos para a integração de testes**: Eduardo Maçan e Aurelio Saraiva reforçaram a importância de construir testes de contrato para as APIs e aumentar a cobertura de testes da aplicação existente, utilizando o suporte do agente "Zelador" para esse fim. A intenção é que, com esses dados automatizados, a reescrita do back-end se torne mais segura e precisa.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=TaEAgLMpry9KwSXAkdarDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
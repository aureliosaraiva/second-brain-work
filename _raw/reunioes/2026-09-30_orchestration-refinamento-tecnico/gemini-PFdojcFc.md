# **ð Observações**  

 set. 30, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA5MzBUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião de alinhamento com foco no fluxo de crédito e ajustes no processo comercial.  
  
**Ajustes no Fluxo de Crédito**  
Antecipação do contato comercial para antes da assinatura e validação do fluxo de IQ.  
  
**Configuração de Débitos e Rollout**  
Padronização da descrição do IQ e aplicação das alterações apenas para novos leads.  
  
**Novo Squad de Home**  
Mobilização de equipe dedicada a Home e envolvimento precoce de desenvolvedores no upstream.

  
  

### **Decisões**

## **Alinhada**

  - **Antecipação e melhoria da jornada de IQ** A equipe decidiu antecipar a jornada de tratamento de IQ externo para a tela de oferta, implementando melhorias de texto e correções para evitar desistências antes do desembolso.
  - **Realocação da tarefa de atendimento comercial** A equipe decidiu mover a tarefa de atendimento comercial do pós-assinatura para antes da revisão de proposta e da assinatura do cliente.
  - **Inclusão de tag para IQ externo** A equipe decidiu incluir a funcionalidade de tag para identificar dados de IQ externos informados pelo cliente no fluxo.
  - **Padronização de texto padrão para IQ** Ficou alinhado definir e padronizar um texto padrão para a opção de IQ na tela de resumo.
  - **Adoção do caminho mais seguro no rollout** O grupo alinhou seguir pelo caminho mais seguro e padrão de rollout para evitar marcas de código permanentes e complexidade de retrocompatibilidade.
  - **Mobilização de novo squad de arquitetura para Home** Foi estabelecida a criação de um novo squad autônomo de componentes centrais dedicado à arquitetura de Home com cerimônias apartadas.
  - **Participação antecipada de desenvolvedores no upstream** O time alinhou iniciar a inclusão dos desenvolvedores mais cedo nas discussões de negócio e upstream para reduzir gargalos de refinamento.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Criar tarefas Jira: Criar as tarefas necessárias no Jira conforme as melhorias discutidas para o processo de IQ.
  - \[Tatiana Nogueira\] Solicitar métricas: Pedir a métrica para o Leo sobre quantos usuários preenchem a informação de empréstimo no Leadform.
  - \[The group\] Ajustar texto oferta: Ajustar o texto da tela de oferta para deixar claro ao cliente que o valor pode ser alterado caso ele tenha um IQ.
  - \[Renan Santos, Gustavo Bertolino\] Antecipar atendimento comercial: Mover a etapa de atendimento comercial para antes da etapa de revisão de proposta, tornando-a obrigatória para clientes com IQ.
  - \[Renan Santos, Gustavo Bertolino\] Ajustar lógica skip: Alterar a lógica do skip de IQ para rodar antes da revisão de proposta.
  - \[Mateus Alcova\] Padronizar texto IQ: Padronizar o texto padrão do campo de descrição do débito de IQ para garantir a visibilidade da informação ao cliente final.
  - \[Renan Santos\] Criar tarefas: Criar as tarefas de desenvolvimento seguindo a ordem e a estrutura definidas na discussão atual.
  - \[Gustavo Bertolino\] Subir disclaimer: Subir o disclaimer sutil da tela de revisão para o ambiente de produção.
  - \[Erika Miwa Takahama\] Definir nomenclatura: Definir o nome ou a descrição padrão para o campo de cadastro de débito de IQ.
  - \[Renan Santos\] Alinhar flag qualidade: Alinhar com o Fernando sobre a possibilidade de desligar a flag de qualidade. Avaliar se este desligamento é necessário para o fluxo de trabalho atual.
  - \[Vini, Renato, Gustavo Akira, Marcelo Rodrigues\] Participar discussões antecipadas: Participar de discussões de negócio e de produto antes do refinamento das demandas. Desenvolver maior autonomia no entendimento e na execução das tarefas técnicas.

  
  

### **Detalhes**

  - **Dificuldades no Discovery e Priorização da Análise de Crédito**: Renan Santos relata que o processo de discovery está travado, exigindo um redirecionamento para a análise de crédito manual e melhorias no fluxo de IQ (Intervenção Quitação), enquanto Tatiana Nogueira detalha os planos iniciais para a jornada de garantidor.
  - **Problemas Identificados com o IQ Externo na Assinatura**: Tatiana Nogueira e Ronaldo Dias apontam que, após a implantação do IQ externo, alguns clientes assinam mas não concluem o desembolso devido a quebras de expectativa com o valor abatido ou quando o valor do IQ supera o empréstimo solicitado.
  - **Proposta de Antecipação da Tarefa Comercial**: Tatiana Nogueira apresenta a proposta de mover a tarefa de contato do comercial de pós-assinatura para antes da assinatura, ocorrendo logo após a conclusão da análise de formalização.
  - **Fluxo de Atendimento Comercial e Edição de Propostas**: Tatiana Nogueira e Renan Santos discutem que, com a antecipação, as pessoas participantes poderão verificar a necessidade de modificar a proposta e solicitar o boleto do IQ antes de o contrato ser assinado.
  - **Ajustes na Ordem das Etapas e Bloqueio de Revisão**: Renan Santos e Raul Sobota debatem a necessidade de impedir que o lead avance sozinho na tela de revisão sem passar pelo contato comercial prévio, estruturando uma sequência de etapas.
  - **Eficiência do Contato Comercial e Gestão de Tarefas Abertas**: Vinicius Rodrigues levanta preocupações sobre a eficiência das tentativas de contato, enquanto Renan Santos e Ronaldo Dias esclarecem que as tarefas permanecerão abertas e os leads não serão descartados de imediato por falta de contato.
  - **Opções de Edição de Proposta e Recálculo de Valores**: Tatiana Nogueira e Vinicius Rodrigues abordam a necessidade de edição da proposta para refletir o abatimento do IQ, com Gustavo Bertolino confirmando que a interface recalcula a política de contratos.
  - **Confiabilidade das Informações de IQ Informadas no Início do Funil**: Mateus Alcova, Ronaldo Dias e Raul Sobota discutem se os dados informados pelos clientes no formulário inicial sobre empréstimos em veículos são totalmente confiáveis, concordando que a verificação exige validação documental.
  - **Debate sobre Autoatendimento versus Fluxo Assistido**: Renan Santos, Erika Miwa Takahama e Vinicius Rodrigues debatem se deveriam investir em um componente de autoatendimento para o IQ, concordando que o suporte do consultor comercial é mais eficiente para guiar o processo.
  - **Análise de Esforço Técnico para Soluções de Curto Prazo (Quick Win)**: Ronaldo Dias, Renan Santos e Gustavo Bertolino avaliam o esforço técnico para implementar a mudança, comparando a criação de um novo passo comercial versus a movimentação da tarefa existente no fluxo.
  - **Atualização Automática dos Valores na Tela de Revisão**: Raul Sobota e Renan Santos confirmam que, ao cadastrar o boleto do IQ no portal de operações, a tela de revisão refletirá automaticamente o valor líquido descontado.
  - **Tratamento de Recusas e Casos de Inviabilidade da Operação**: Gustavo Bertolino e Marcelo Rodrigues explicam que o comercial ou a liberação podem reprovar a operação caso ocorra recusa na quitação do IQ ou se o débito exceder o limite disponível.
  - **Escopo da Entrega R1 e Inclusão de Tags Informativas**: Tatiana Nogueira, Renan Santos e Ronaldo Dias definem que a entrega R1 incluirá o deslocamento da tarefa de coleta do boleto, o uso de disclaimers e a adição de tags para o comercial identificar dados informados.
  - **Tratamento de Valores Negativos em Tela**: Renan Santos, Marcelo Rodrigues e Ronaldo Dias discutem o tratamento de possíveis valores negativos exibidos na interface caso o débito do IQ seja superior ao valor solicitado, apontando que o ajuste ocorrerá na edição da oferta.
  - **Alinhamento Final da Sequência de Etapas e Refluxo de Liberação**: Vinicius Rodrigues, Ronaldo Dias e Renan Santos validam a sequência definitiva do fluxo, que inclui formalização, verificação de IQ, contato comercial para coleta do boleto, revisão, assinatura, liberação e o mecanismo de refluxo para novos boletos em caso de vencimento.
  - **Exibição e Descrição do Valor do IQ na Tela de Resumo**: Erika Miwa Takahama levantou uma dúvida sobre onde o valor do IQ apareceria junto aos outros débitos na tela de resumo. Mateus Alcova explicou que o campo de descrição cadastrado é o renderizado para o cliente, substituindo apenas a palavra "multa" quando aplicável. Renan Santos e Vinicius Rodrigues notaram que os boletos de IQ cadastrados no backoffice apareciam sem descrição, ficando vazios para o cliente. Ficou decidido que Mateus Alcova configurará um texto padrão fixo no cadastramento do débito como IQ para garantir clareza informativa.
  - **Categorização de Débitos na Tela de Revisão**: Vinicius Rodrigues apontou que, após a categorização dos débitos, o sistema não precisa mais tentar identificar o tipo de débito por meio de tentativas na descrição, pois já existe um tipo específico para cada item. Mateus Alcova validou a melhoria, destacando que isso permitiria substituir diretamente o tipo de multa de forma mais limpa. O grupo entrou em consenso sobre aplicar essa visualização direta baseada no tipo específico na tela de dados de revisão.
  - **Alinhamento de Tarefas de Rollout e Desembolso**: Renan Santos alinhou que o desembolso serve para simplificar o fluxo, confirmando que ocorre logo após a liberação. Gustavo Bertolino e Vinicius Rodrigues confirmaram o entendimento do fluxo. Em seguida, Gustavo Bertolino e Ronaldo Dias organizaram as tarefas de rollout, definindo que o R0 consistirá em subir o alerta ou disclaimer sutil pronto na tela de revisão, enquanto o R1 abrangerá a tarefa de coleta do boleto, ajustes no backoffice, e a permissão para a equipe comercial alterar propostas e realizar cálculos diretamente sem depender do cliente na revisão.
  - **Estratégia de Rollout para Leads em Andamento versus Novos Leads**: Marcelo Rodrigues apresentou um dilema sobre o padrão de rollout atual, que aplica novas mudanças no orquestrador apenas para leads que começam do zero, em contraponto à alternativa de abranger também leads que já estão em andamento na esteira. Ronaldo Dias e Renan Santos discutiram o impacto de negócio e a poluição do código com traços permanentes no núcleo do sistema. O grupo concluiu que, para evitar complexidades excessivas de retrocompatibilidade e prazos apertados, o ideal é seguir o padrão atual aplicando a alteração apenas para novos leads ou desligando temporariamente as flags de IQ se necessário, mantendo a solução mais limpa.
  - **Criação do Novo Squad de Arquitetura para Home**: Ronaldo Dias anunciou a mobilização de um novo squad dedicado a atender o tema de Home (homecut), destacando a necessidade de realocar recursos devido à alta demanda por desenvolvedores em diversas áreas da Creditas. O squad contará com Vini, Renato (parcialmente em contracts e home) e Gustavo Akira, com suporte part-time da unidade de negócios de Home. Renan Santos atuará como gestor de produto, enquanto Raul e Erika serão os designers responsáveis. O time operará com alta autonomia em relação ao orquestrador para evitar dependências excessivas, mantendo canais de comunicação compartilhados com a equipe de core components.
  - **Cronograma de Transição de Integrantes e Autonomia Upstream**: Renan Santos detalhou que Vini iniciará as atividades no novo squad de Home na próxima segunda-feira após fechar a semana atual, enquanto Renato manterá uma atuação híbrida com contribuições pontuais. Além disso, Renan Santos propôs uma mudança operacional para envolver os desenvolvedores mais cedo nas discussões upstream de produto e negócio, mitigando gargalos de refinamento de backlog causados pela aceleração de código gerada por inteligência artificial. Ronaldo Dias apoiou a iniciativa, argumentando que essa habilidade de resolução de problemas e interação com stakeholders é valiosa para a carreira e reflete a evolução do papel de engenharia de desenvolvimento.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=hJKrx-hLw4pFXX_drMwtDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
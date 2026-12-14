# **ð Observações**  

 set. 3, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Jovana Caetano~~](mailto:jovana.peres@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=ZHNzNmg1cTdvb2w1Nm51MTVqMGgxN3VqMGNfMjAyNjA5MDNUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

Discussão sobre otimização de fluxos de distrato e gestão de leads via automação e modularização arquitetural.  
  
**Fluxo de Distrato e Leads**  
O fluxo de desistência requer automação para casos pós-assinatura e a regra de descarte de leads foi definida em 30 dias de inatividade.  
  
**Estratégias de Vistoria Automatizada**  
A integração de dados via provedores externos foi priorizada para reduzir análises manuais e ampliar o perfil de isenção de vistoria nos processos.  
  
**Arquitetura e Modularização**  
A nova estrutura permite processamento paralelo de políticas, evitando dependências de fluxos monolíticos e melhorando a eficiência operacional das tarefas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Políticas de vistoria e renda pendentes** A obrigatoriedade e o momento ideal de disparo das consultas a birôs externos para tarefas de vistoria, renda e residência permanecem em debate para definir o modelo de política.

  

## **Alinhada**

  - **Fluxo único para distratos definido** O time definiu a criação de um fluxo único para distrato, que será integrado ao portal de operações.
  - **Prazo de descarte fixado em 30 dias** A regra de descarte automático de leads na nova esteira foi fixada em 30 dias, eliminando o descarte antecipado por falta de engajamento em 7 dias.
  - **Edição de dados exige nova política** A edição de dados sensíveis no portal deve disparar automaticamente a reexecução das políticas de crédito e contrato para garantir a validade dos dados.
  - **Simplificação do fluxo de vistoria** O fluxo de análise de vistoria será simplificado através do reaproveitamento de provedores de dados existentes para comparação de informações, descartando a criação de novas políticas complexas de contrato para este fim.

  
  

### **Próximas etapas**

  - \[The group\] Mapear Fluxo Distrato: Mapear o fluxo de distrato para formalização. Identificar casos de desistência por arrependimento após desembolso.
  - \[Ronaldo Dias\] Ajustar Expiração: Aumentar para 30 dias o prazo de expiração automática da proposta na nova esteira. Eliminar o descarte automático para a esteira antiga por falta de engajamento.
  - \[Eduardo Maçan\] Avaliar Criação Lead: Avaliar a viabilidade de criar uma funcionalidade para criação interna de leads no portal de operações. Discutir com o time de aquisição sobre agentes de criação.
  - \[Renan Santos\] Habilitar Edição Dados: Desenvolver funcionalidade para edição de dados sensíveis no portal. Garantir que as políticas de risco sejam reexecutadas automaticamente após alterações.
  - \[Renan Santos\] Definir Política Vistoria: Definir a necessidade de uma política específica para a tarefa de vistoria. Analisar se a consulta externa obrigatória pode ser otimizada ou separada da política de contrato.
  - \[Flávio Costa Schechter\] Agendar Reunião Fornecedores: Centralizar o debate sobre fornecedores com as equipes de formalização auto e fraude para acelerar o processo. Agendar o horário mais próximo possível com os participantes.
  - \[Renan Santos\] Adicionar Equipe ao Rollout: Incluir os membros da formalização na conversa sobre débitos extras no canal do Rollout. Facilitar o entendimento do problema relatado pelo time.
  - \[Felipe Lopes Cuore\] Analisar Débitos Extras: Ler a mensagem enviada sobre débitos extras com atenção para compreender a questão levantada. Avaliar as ações necessárias junto ao time.
  - \[Dalton Concencio\] Discutir Débitos Extras: Organizar um fórum apartado para debater os detalhes do preenchimento de valores de débitos extras. Identificar quem deve participar da validação desses dados.

  
  

### **Detalhes**

  - **Discussão sobre Fluxo de Distrato**: Tatiana Nogueira iniciou o debate sobre o fluxo de distratos. Renan Santos e Ronaldo Dias ponderaram que, com a nova esteira, casos de desistência pós-assinatura podem surgir precocemente, sendo necessário mapear esse processo. A equipe identificou que, embora o atendimento comercial brife o cliente, a automação e o fechamento via Inteligência Artificial podem trazer comportamentos distintos na formalização de desistências.
  - **Processo Atual de Distrato**: Walace Silva explicou que o processo atual de distrato não passa por crédito e é inteiramente manual, envolvendo o envio de e-mails, salvamento de prints ou PDFs no sistema MDO e validação pela formalização. A equipe discutiu a necessidade de verificar com o time de risco ou a pessoa responsável pela formalização se é possível automatizar essa comprovação visual, atualmente feita por e-mail.
  - **Fluxo de Distrato com Desembolso**: Tatiana Nogueira questionou como o fluxo de distrato opera em casos onde já houve desembolso. A equipe debateu se isso envolveria o time de Customer Experience ou de BSP, mas concluiu-se que, uma vez realizado o pagamento, o fluxo segue regras diferentes das desistências sem desembolso.
  - **Validade da Cédula de Crédito Bancário e do Crédito**: Durante a discussão sobre o abandono de contratos pelo cliente, Felipe Lopes Cuore esclareceu que a aprovação de crédito tem validade de 30 dias. Dalton Concencio adicionou que a Cédula de Crédito Bancário expira após 7 dias se não houver avanço para pagamento, impactando o fluxo de desistência.
  - **Revisão da Regra de Descarte de Leads**: Ronaldo Dias propôs rever a regra atual que descarta automaticamente o lead para a esteira antiga após 7 dias de inatividade na nova esteira. A equipe sugeriu aumentar esse prazo para 30 dias, alinhando-o à validade da proposta, para evitar prejuízos na conversão de leads que seguem para a esteira antiga por falta de engajamento.
  - **Precificação e Data de Referência**: Marcelo Rodrigues (Marcelinho) e Felipe Bergamin debateram se a precificação deve usar a data de criação do lead ou a data de aprovação de crédito. Ficou registrado como um ponto de atenção para ajustes futuros na lógica de precificação.
  - **Capacidade Operacional e Nível de Serviço**: Lilian Celeguim mencionou que o tempo máximo de atendimento na mesa é de 2 dias, mas ressaltou preocupações com falhas de fornecedores (como no birô de CEP) que podem travar o processo além desse período.
  - **Criação de Leads na Nova Estrutura**: Walace Silva indagou sobre a possibilidade de o consultor criar leads na nova arquitetura, visto que hoje o sistema barra a criação manual. Renan Santos e Ronaldo Dias discutiram a necessidade de avaliar uma funcionalidade para criação interna de leads, algo atualmente fora do escopo, mas relevante para evitar quebras de expectativa do cliente.
  - **Automação e Atendimento Humano**: Flávio Costa Schechter e Eduardo Maçan argumentaram a favor de focar em automação e agentes de Inteligência Artificial para criação de leads, reduzindo processos manuais. Contudo, Andre Sanches Baliulevicius ponderou que, para clientes que insistem em atendimento humano, a ferramenta deve estar preparada para que o time de atendimento possa atuar com eficiência.
  - **Edição de Dados do Lead**: Ana Brun e Bruna Iosimura levantaram a necessidade de permitir a edição de informações do lead (como e-mail, telefone e endereço) na esteira nova. Foi discutida a importância de rastrear essas alterações e rodar novamente as políticas de crédito ou contrato para garantir a veracidade dos dados.
  - **Políticas de Vistoria e Residência**: Renan Santos questionou a obrigatoriedade de consultar dados externos para tarefas de vistoria e residência. Bruna Iosimura esclareceu que, para vistoria, a política de formalização antiga ainda é usada, mas deve ser evoluída para uma política de vistoria que traga as informações necessárias de forma mais eficiente.
  - **Análise de Vistoria e Reconhecimento Óptico de Caracteres**: Felipe Lopes Cuore explicou que a vistoria atual exige uma análise manual para conferir dados do veículo (chassi, placa, Renavan) contra documentos e sistemas, devido à falta de uma ferramenta de reconhecimento óptico de caracteres automatizada. A equipe reconheceu a oportunidade de evoluir para uma automação no futuro.
  - **Uso de Car Big Data**: Flávio Costa Schechter mencionou o avanço na contratação de um escopo ampliado com a Car Big Data (base completa), que pode trazer dados estruturados para auxiliar na análise de risco e vistoria, reduzindo a necessidade de depender exclusivamente da análise visual de fotos.
  - **Estratégia de Isenção de Vistoria**: Bruna Iosimura propôs separar a estratégia em duas frentes: usar a Car Big Data para aumentar o perfil de isenção de vistoria e, para os casos não isentos, utilizar um único fornecedor para trazer dados de deparo (como Nortix, Infocar ou B3) em vez de rodar uma política complexa.
  - **Modularização do Fluxo na Nova Arquitetura**: Renato Filippelli e Marcelo Rodrigues (Marcelinho) reforçaram a importância de modularizar as políticas e fluxos na nova arquitetura. Foi destacado que o novo fluxo permite o processamento paralelo de tarefas, evitando que o fechamento da pasta dependa de uma única política monolítica no final.
  - **Tratamento de Débitos e Serviços de BSP**: Renan Santos trouxe uma questão do time de BSP (Business Support Platform) sobre o preenchimento automático de valores de dívidas extras que pode gerar erros ou divergências. A equipe decidiu realizar um fórum separado para alinhar o tratamento desses dados com o time responsável.
  - **Ajustes em Consultas de Unidade Federativa**: Renan Santos comentou brevemente sobre a necessidade de ajustes na política de Unidade Federativa para permitir automatização, observando que, embora não seja urgente, é uma melhoria a ser tratada.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=JoZ57K_zb0knp7YwYhgQDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
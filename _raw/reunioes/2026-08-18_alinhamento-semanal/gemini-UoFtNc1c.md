# **ð Observações**  

 ago. 18, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjA4MThUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

  
  

### **Resumo**

Discussão abordou governança de operações, processos de revisão contratual e centralização da gestão de certificados de infraestrutura.  
  
**Governança e Suporte Operacional**  
Discussões sobre a gestão de times de sustentação destacaram a necessidade de maior envolvimento da liderança na transição de novas aplicações. A sobrecarga operacional limita a absorção de responsabilidades de risco e bancárias.  
  
**Revisão de Contratos Jurídicos**  
Decidiu-se implementar um processo de revisão obrigatório para instrumentos contratuais antes da produção, integrando equipes de produto e jurídico para mitigar falhas críticas. Automatizações futuras complementarão essas medidas de segurança.  
  
**Padronização de Infraestrutura e Segurança**  
A unificação de fluxos de implantação e a migração para arquitetura Zero Trust fortalecerão a segurança e a comunicação interna. A gestão de certificados digitais foi centralizada na equipe de Tecnologia e Operações.

  
  

### **Próximas etapas**

  - \[Rodrigo Silva De Carvalho, Eduardo Costa\] Realizar POC Data Bricks: Participar da prova de conceito sobre Data Bricks Apps que será conduzida por um representante da equipe de dados.
  - \[Leandro Zacarias\] Monitorar Data Prev: Organizar a equipe e estabelecer canais e agendas para acompanhar a migração de competência da Data Prev.
  - \[Ana Lucia, Rodrigo Silva De Carvalho\] Planejar sustentação Banking Risk: Analisar a situação atual do time e definir um plano estruturado para a sustentação e monitoramento de aplicações.
  - \[Ana Lucia\] Documentar processo revisão: Elaborar e compartilhar o texto descrevendo o novo processo de revisão pós-produção para instrumentos e contratos.
  - \[O grupo\] Reforçar cultura validação: Orientar os times sobre a importância de realizar entregas e validar o funcionamento das alterações em ambiente de produção.
  - \[Aurelio Saraiva\] Conscientização sobre Deploy: Realizar ações de treinamento com o time sobre workflow de deploy, dúvidas de preview e alternativas de escrita de ambiente de stage. Agendar estas ações para meados de setembro.
  - \[The group\] Mapear Certificados: Mapear todos os certificados das suas respectivas áreas. Levantar a data de expiração, os acionáveis e o processo de renovação.
  - \[Rodrigo Silva De Carvalho\] Agenda de Certificados: Puxar a agenda de mapeamento de certificados com as áreas de compras e incluir o Toca para gerenciar os responsáveis. Retomar a discussão com as pessoas necessárias para engajar o mapeamento.
  - \[Ana Lucia\] Validar Renovação: Realizar um double check do processo de renovação de certificados documentado. Verificar se o time de ITOPS ainda mantém a posse do processo atual.
  - \[Zanon, Mateus\] Proxy de Saída: Puxar a frente de discussão sobre a centralização de certificados em um proxy de saída. Envolver os demais participantes na demanda de latência e volumetria.
  - \[Ana Lucia\] Formalizar Processo Jurídico: Formalizar o novo processo de revisão e acompanhamento pós-produção para instrumentos jurídicos, contratos e aditivos. Comunicar as lideranças de CCBS sobre as novas diretrizes.
  - \[Ana Lucia\] Validar Contratos: Abrir um canal com o time de formalização e jurídico para os primeiros contratos de top. Notificar a equipe para validação por amostragem.

  
  

### **Detalhes**

  - **Saudação e Troca de Dicas de Saúde**: Rodrigo Silva De Carvalho e Ana Lucia discutiram sobre o mal-estar físico recente de Rodrigo, com Ana Lucia compartilhando uma receita caseira de chá, visando uma melhora do quadro de saúde do colega.
  - **Prova de Conceito (PoC) com Databricks**: Ana Lucia comunicou que o Thiago solicitou uma prova de conceito com Databricks para avaliar alternativas aos dashboards do Datadog, visando atender áreas que não são de tecnologia, com a expectativa de que o time de dados entre em contato com Rodrigo Silva De Carvalho e Eduardo Costa para iniciar o processo.
  - **Integração Databricks e Crivo**: Eduardo Costa mencionou uma reunião agendada para o dia seguinte para tratar da integração do fluxo de crédito entre Databricks e Crivo, sendo esta uma agenda complementar à PoC discutida anteriormente, visando o entendimento da integração técnica.
  - **Virada de Competência Dataprev**: Ana Lucia abordou a virada de competência da Dataprev, destacando que as recentes mudanças na plataforma podem gerar instabilidade, por isso Leandro Zacarias organizará o time e criará a agenda e o canal necessário para o acompanhamento desse processo.
  - **Estrutura das Squads de Risco e Banking**: Rodrigo Silva De Carvalho questionou a governança das aplicações de risco, especificamente se o monitoramento deve ser feito pelo time de programa ou pela equipe de Keep The Lights On (KTLO), dada a falta de processos definidos para a transição de responsabilidades.
  - **Desafios do Modelo KTLO na Prática**: Eduardo Costa e Ana Lucia discutiram que, na teoria, o time de KTLO deveria assumir a operação, mas na prática, essas equipes já estão sobrecarregadas com tickets e incidentes, dificultando a absorção de novas aplicações de risco e banking.
  - **Redução do Time de Benefícios**: Ana Lucia explicou que, após a migração para a plataforma Servicing, o esforço de manutenção em benefícios deve diminuir significativamente, permitindo uma redistribuição de pessoal, embora o cenário para banking ainda seja incerto, exigindo uma análise mais profunda.
  - **Critérios para Sustentação de Projetos**: Ana Lucia ressaltou que não há uma regra única para todas as squads e que a sustentação de novas aplicações deve ser pactuada entre os times de programa e KTLO, evitando o repasse de bugs sem um período de transição adequado, como um mês de suporte pós-entrega.
  - **Envolvimento da Liderança (N1)**: Rodrigo Silva De Carvalho enfatizou a necessidade de envolver os níveis de liderança N1 nas discussões sobre o KTLO e na transição de responsabilidades das novas entregas, visando uma governança mais clara a médio e longo prazo.
  - **PoC de Atendimento aos Finais de Semana**: Ana Lucia propôs uma PoC de um a dois meses para estabelecer um atendimento de suporte aos finais de semana, visando cobrir benefícios e banking, utilizando o Datadog para monitoramento e permitindo que o time de nível 1 (N1) resolva problemas simples, como reinicializações.
  - **Gestão de Talentos e Performance**: Ana Lucia mencionou a importância de gerenciar a performance individual, citando o caso de um colaborador com desempenho abaixo do esperado, e como essas movimentações de pessoal podem ajudar a cobrir lacunas em novos projetos que surgem inesperadamente.
  - **Problema das Cédulas de Crédito Bancário (CCBs) e Contratos**: Ana Lucia abordou a questão crítica das CCBs e falhas em garantias, destacando a necessidade de um processo de revisão mais robusto antes da produção para evitar falhas graves que impactam o cliente.
  - **Processo de Revisão de Documentos**: Para evitar novos incidentes de formalização, Ana Lucia definiu que toda demanda que cria ou edita instrumentos contratuais passará por um processo de revisão obrigatório antes da ida para produção, envolvendo áreas de produto, legal e formalização.
  - **Responsabilidade de Validação pós-deploy**: Leandro Zacarias e Ana Lucia discutiram que, além de processos manuais, é crucial fomentar a cultura onde os desenvolvedores assumam a responsabilidade de validar seus próprios entregáveis em ambiente de produção, verificando logs e contratos, em vez de apenas concluir a tarefa.
  - **Complexidade da Automatização de Contratos**: Eduardo Costa pontuou que o cenário de contratos é complexo, com múltiplos fluxos de preenchimento, e sugeriu que, além de processos manuais, o time deve mapear o backlog técnico para implementar salvaguardas e validações automáticas contra campos em branco.
  - **Processo Manual como Solução Imediata**: Ana Lucia reforçou que, embora a automação seja o objetivo, a adoção de um processo manual e burocrático é necessária agora para garantir a integridade dos contratos, servindo como uma medida de segurança enquanto melhorias automatizadas não são desenvolvidas.
  - **Normalização de Deploy e Workflow**: Aurélio Saraiva informou que as aplicações Kotlin devem estar no novo workflow até 1º de setembro e as demais (Node, .NET, frontend) até 1º de outubro, garantindo a uniformidade nos deploys da Creditas.
  - **Ambiente de Preview e Autenticação**: Aurélio Saraiva destacou que o novo pipeline habilitará o ambiente de preview, e a atualização do plugin Credita JWT para a versão 2, prevista para meados de setembro, permitirá a autenticação interna, eliminando a necessidade de passar pelo Kong.
  - **Redução de Complexidade no Kong**: Eduardo Costa e Aurélio Saraiva discutiram como as mudanças no Nucleon permitirão que aplicações internas se comuniquem diretamente na rede interna, reduzindo a complexidade de rede e latência causadas pela necessidade de expor serviços publicamente apenas para autenticação.
  - **Desafios de Autorização e Governança**: Rodrigo Silva De Carvalho e Aurélio Saraiva debateram os riscos de autorização granular. Atualmente, o Kong permite acesso amplo para usuários do tipo 'internal client', e a equipe precisa restringir essas permissões explicitamente por aplicação.
  - **Melhorias na Autorização (Zero Trust)**: O grupo concordou que o modelo ideal seria baseado em Zero Trust, onde acessos são negados por padrão, exigindo mapeamento e aprovação explícita para cada permissão, um trabalho que os times devem iniciar para fortalecer a segurança.
  - **Gestão de Certificados Digitais**: Rodrigo Silva De Carvalho atualizou o grupo sobre o incidente com certificados expirados e o plano de mapear todos os certificados da empresa para estabelecer um processo claro de renovação e controle, evitando novos problemas.
  - **Governança Centralizada de Certificados**: Ana Lucia e Rodrigo Silva De Carvalho discutiram que a gestão dos certificados será centralizada na equipe de TI/Ops (ITOps), mas que as áreas de negócio continuarão sendo os proprietários (owners) responsáveis pela renovação de seus respectivos certificados.
  - **Centralização de Certificados para Proxy de Saída**: Rodrigo Silva De Carvalho destacou a dificuldade em centralizar os certificados para uso de saída, observando que a equipe já possui um proxy reverso para entrada, mas não um para saída. Para resolver essa demanda, Zanon e Mateus ficarão responsáveis por liderar essa frente de trabalho e envolver os demais participantes, visando melhorar a gestão de certificados e credenciais. Embora a volumetria e a latência não sejam problemas críticos no momento, a implementação desse proxy ajudará na gestão centralizada e preparará a infraestrutura para futuras necessidades.
  - **Novo Fluxo de Trabalho para Instrumentos Jurídicos**: Ana Lucia anunciou que formalizará um novo processo para a criação ou alteração de instrumentos jurídicos, incluindo CCDs, aditivos e seguros. O fluxo estabelecido exigirá primeiro uma etapa de revisão, seguida por um acompanhamento pós-produção em conjunto com as áreas de formalização e jurídico. Ana Lucia informou que enviará o texto consolidado com as instruções para a equipe amanhã, após validar as informações com as lideranças do processo de CCBS.
  - **Inclusão de TOPs e Validação de Contratos**: Rodrigo Silva De Carvalho sugeriu a inclusão dos instrumentos TOP no material de diretrizes para o novo processo jurídico. Ana Lucia concordou e propôs a abertura de um canal de comunicação com as equipes de formalização e jurídico para notificar o lançamento dos primeiros contratos TOP, garantindo que as áreas responsáveis possam validar o conteúdo com a equipe. Rodrigo Silva De Carvalho validou a proposta, ressaltando que, além desse acompanhamento inicial, a realização de processos de amostragem periódicos seria uma prática benéfica.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rlAaNNjSl4RKVfyohsi_DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
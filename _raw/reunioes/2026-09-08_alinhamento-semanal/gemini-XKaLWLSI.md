# **ð Observações**  

 set. 8, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjA5MDhUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

  
  

### **Resumo**

Reunião de alinhamento com foco em padronização técnica, automação de processos e adoção de novas ferramentas.  
  
**Padronização técnica e monitoramento**  
A equipe debateu a necessidade urgente de padronizar critérios de prontidão e conclusão para garantir monitoramento desde o refinamento. O foco principal foi a implementação de observabilidade técnica e resiliência.  
  
**Adoção de ferramentas e produtividade**  
Discutiu-se a baixa adesão à ferramenta Harness e a criação de um guia sobre inteligência artificial. Ficou decidido realizar um projeto piloto para integrar o uso do Harness integralmente.  
  
**Estratégia de suporte e processos**  
A liderança reavaliou a eficácia dos manuais de operação, propondo migrar para automação via agentes de inteligência artificial. O objetivo é reduzir a dependência humana em incidentes recorrentes.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adotar Harness integralmente em times piloto** Ana Lucia sugeriu adotar o Harness integralmente em um time de Zaca e um time de Rodrigo até o final de setembro como um projeto piloto para testar e forçar a adoção.
  - **Estruturar diretrizes de monitoramento e acompanhamento** Ana Lucia vai estruturar e propor orientações de monitoramento e acompanhamento para os times, enquanto articula em paralelo com a E-Factory a automação de validações no Harness.
  - **Alinhar estratégia de suporte para transição ao N1 automatizado** Ana Lucia agendará uma reunião com a liderança para alinhar a estratégia de suporte, visando transitar de runbooks manuais para agentes automatizados de N1.

  
  

### **Próximas etapas**

  - \[Ana Lucia\] Preparar apresentação: Compilar eventos, offsites e pautas relevantes para apresentar aos times em uma agenda fixa.
  - \[Ana Lucia\] Criar guia de monitoramento: Estruturar boas práticas para acompanhamento de entregas e realizar alinhamento transversal com Thiago, Cléo e Ronaldo.
  - \[Leandro Zacarias, Rodrigo Silva De Carvalho\] Pilotar Harness: Adotar integralmente o Harness em um time de cada liderança até o final de setembro para testes.
  - \[Rodrigo Silva De Carvalho\] Finalizar playbook IA: Concluir e distribuir a nova versão do guia de uso de inteligência artificial nos ciclos de desenvolvimento.
  - \[Ana Lucia\] Alinhar Processos N1 e N2: Agendar uma reunião com FA, Leandro, Rodrigo e Zacarias para alinhar processos de N1, N2 e o uso de agentes de Inteligência Artificial para suporte.
  - \[Ana Lucia\] Integrar Harness: Entrar em contato com o time de Factory para integrar observabilidade, métricas de negócio e acompanhamento de demandas dentro da ferramenta Harness.
  - \[Rodrigo Silva De Carvalho, Leandro Zacarias\] Monitorar Performance: Acompanhar de perto o desempenho dos membros e dos times para identificar e resolver gargalos de performance.
  - \[Rodrigo Silva De Carvalho, Leandro Zacarias\] Conversar com Embaixadores: Reunir-se com os embaixadores dos times para reforçar as expectativas do papel e garantir o engajamento necessário.
  - \[Rodrigo Silva De Carvalho\] Compartilhar Playbook: Apresentar uma versão madura do playbook de uso de Inteligência Artificial no ciclo de desenvolvimento e a utilização do Harness.
  - \[Ana Lucia, Aurelio Saraiva\] Definir Times POC: Selecionar times para pilotos de uso total do Harness e discutir o direcionamento estratégico da ferramenta em reunião com Ricardo.

  
  

### **Detalhes**

  - **Contexto Inicial**: A reunião começou com uma conversa informal entre Aurelio Saraiva, Ana Lucia e Leandro Zacarias sobre experiências de viagem, ajustes após retorno de férias e o início da vida escolar de seus filhos.
  - **Agenda de Liderança**: Ana Lucia informou sobre a criação de uma agenda fixa com os STFs e LS, visando aproximar a liderança dos times, realizar um compilado de eventos e oferecer um espaço de perguntas e respostas para garantir alinhamento.
  - **Padronização e Qualidade Técnica**: Ana Lucia destacou a falta de padronização nos critérios de \*Definition of Ready\* (DoR) e \*Definition of Done\* (DoD) em iniciativas como a de Collections, citando o exemplo da troca de conexão de negativação da Serasa, que avançou sem um plano de monitoramento ou observabilidade técnica prévio.
  - **Processo de Desenvolvimento**: Rodrigo Silva De Carvalho mencionou que os times estão revisando o DoR e o DoD, integrando fluxos de observabilidade nas discussões de refinamento para garantir que as necessidades de acompanhamento de negócio e técnico sejam mapeadas desde o \*upstream\*.
  - **Monitoramento de Produção**: Ana Lucia enfatizou a preocupação com a falta de acompanhamento de entregas em produção, onde muitas vezes o código é disponibilizado sem uma análise mínima de logs para identificar anomalias, sugerindo que essa etapa deve ocorrer, no máximo, durante o refinamento da iniciativa.
  - **Desafios da Automação**: Aurelio Saraiva ponderou sobre a viabilidade do acompanhamento manual, dado o aumento exponencial na quantidade de \*Pull Requests\*. Foi discutida a necessidade de focar em alertas automáticos no DataDog e na definição clara do que exige monitoramento humano imediato, evitando gargalos no desenvolvimento.
  - **Resiliência e Rollback**: Leandro Zacarias reforçou a importância de implementar padrões de resiliência, como \*Circuit Breakers\* e \*liveness probes\*, para evitar erros frequentes que hoje passam despercebidos pelos times. Rodrigo Silva De Carvalho complementou que está sendo estudado um fluxo de \*rollback\* (RBAC) mais preciso com apoio de IA para sugerir planos de reversão baseados na \*feature\* implementada.
  - **Playbook de IA e Adoção do Harness**: Foi reportada uma baixa adesão ao Harness (aproximadamente 25%). Está em desenvolvimento um \*playbook\* sobre o uso de IA em todo o ciclo de desenvolvimento, visando equalizar a maturidade técnica dos times e incentivar o uso da ferramenta.
  - **Produtividade e Teste Piloto**: Ana Lucia expressou preocupação com a baixa produtividade de certos times e propôs realizar um projeto piloto em dois times específicos (um sob gestão de Leandro Zacarias e outro de Rodrigo Silva De Carvalho) para adoção integral do Harness até o final de setembro, visando testar o processo antes de escalar.
  - **Cultura e Papel dos Embaixadores**: Foi discutida a necessidade de maior proatividade por parte dos embaixadores de IA nos times, visto que muitos não estão adotando as práticas sugeridas. Ana Lucia ressaltou que a expectativa é que esses profissionais identifiquem problemas, sugiram soluções e ajudem a evoluir a ferramenta, em vez de apenas apontar falhas sem engajamento.
  - **Fluxo de Aprovações (Gemmud)**: Rodrigo Silva De Carvalho informou que foi criado um fluxo no Jira para atribuição de aprovadores em casos de férias, com o projeto Digital Wallet incluído no escopo de piloto para testar essa nova estrutura.
  - **Migração de Contratos**: Sobre a migração de contratos do Admin para Service, foi reportado que restam pouco mais de 500 contratos na SCD e outros pendentes na Canastra. O desafio é o prazo até o dia 9. Ana Lucia destacou que o volume total de contratos é de 110.000, dos quais apenas cerca de 16.000 foram migrados, sendo necessário buscar soluções para os impedimentos técnicos.
  - **Estratégia de Atendimento (N1/N2)**: Rodrigo Silva De Carvalho questionou a eficácia do programa atual de transbordo de atendimento para o nível 1 via \*runbooks\*, sugerindo que os esforços devem ser redirecionados para \*self-healing\* e automação, dada a complexidade dos incidentes que chegam.
  - **Visão de Futuro do Suporte**: Leandro Zacarias e Aurelio Saraiva concordaram que os \*runbooks\* tornam-se obsoletos rapidamente. A discussão caminhou para uma visão de futuro onde o atendimento de nível 1 seja operado por agentes de IA capazes de identificar anomalias e executar instruções, reduzindo a necessidade de análise humana manual para problemas recorrentes, o que será melhor alinhado com as lideranças responsáveis.
  - **Processo de Handoff e Estruturação de Ideias**: Rodrigo Silva De Carvalho destacou a necessidade de definir um processo de handoff claro para assegurar a continuidade do fluxo de trabalho e evitar a perda de informações, comprometendo-se a apresentar uma conversa mais estruturada sobre o tema.
  - **Integração de Observabilidade e Métricas no Harness**: Ana Lucia informou que cuidará do nivelamento de processos e da articulação com o time de Factory para incluir no Harness orientações sobre observabilidade, métricas de negócio e o acompanhamento de demandas.
  - **Definição de Times Piloto para o Harness**: Foi solicitado que Rodrigo Silva De Carvalho e Leandro Zacarias avaliem quais de suas equipes seriam adequadas para servirem como times de prova de conceito (POC) para a utilização integral do Harness.
  - **Alinhamento Estratégico com Ricardo**: Ana Lucia e Aurel realizarão uma agenda com Ricardo para discutir o direcionamento central sobre os temas tratados na reunião.
  - **Monitoramento de Performance das Equipes**: Ana Lucia reforçou a importância de os gestores acompanharem de perto o desempenho de seus times, com o objetivo de identificar e tratar problemas que estejam impactando a performance individual ou coletiva dos colaboradores.
  - **Gestão de Runbooks e Processos de Suporte**: Ana Lucia indicou que fará o alinhamento com a FA sobre a questão dos runbooks e os fluxos de trabalho do N1 e N2, visando estabelecer um alinhamento global sobre o assunto.
  - **Alinhamento com Embaixadores**: Ana Lucia orientou que os participantes conversem com seus embaixadores para assegurar que as expectativas sobre o papel deles na organização estejam claras e para fornecer novos direcionamentos, caso necessário.
  - **Desenvolvimento do Playbook de IA**: Rodrigo Silva De Carvalho comprometeu-se a trazer uma versão mais madura do playbook sugerido para a aplicação de inteligência artificial no ciclo de desenvolvimento, integrando o uso do Harness.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9VoZPd53QKP1Bg_lEu0QDxIWOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
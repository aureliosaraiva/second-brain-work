# **ð Observações**  

 set. 2, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA5MDJUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WrZlSDuXOs3kp1v8EBMIMx4l0bp6QY3_yVvxMG5zOUg/edit?usp=drive_web&tab=t.ofhq02xojsgv) 

  
  

### **Resumo**

Reunião de alinhamento técnico abordou otimizações de sistemas, correções de fluxos de biometria e decisões sobre infraestrutura.  
  
**Ajustes de Infraestrutura e Sistemas**  
A equipe corrigiu erros no provedor CAF e implementou validações de campos obrigatórios para garantir conformidade na biometria. O tamanho do pacote do aplicativo foi estabilizado após problemas de memória.  
  
**Otimização de Processos Técnicos**  
Implementou-se uma lógica para priorizar análises finais de biometria e reduzir requisições desnecessárias ao provedor. Revisões criteriosas de solicitações de bots foram estabelecidas para evitar riscos em contratos.  
  
**Políticas e Refatoração Futura**  
Decidiu-se priorizar a implementação de comprovantes de renda sobre outras demandas do orquestrador. Definiu-se que a padronização de centros de custo exigirá uma abordagem estruturada por unidade de negócio.

  
  

### **Decisões**

## **Alinhada**

  - **Validação de nome completo obrigatório** A criação de novas pessoas na ingestão deve retornar erro 422 caso o nome completo (full name) esteja ausente, para assegurar conformidade com os requisitos de biometria.
  - **Priorização de análises finalizadas** A lógica de atualização de resultados em biometria é definida para priorizar a análise com status finalizado em vez da última captura criada.
  - **Categorização de melhorias de interface** Melhorias de interface não impeditivas e de baixo impacto na conversão são categorizadas como 'quick wins' no backlog, em vez de priorizadas para desenvolvimento imediato.
  - **Integração da política de comprovantes** A política de comprovante de renda e residência será alterada para remover o mock e implementar chamadas reais aos endpoints, com validação prioritária em staging.
  - **Gestão específica de centros de custo** O sistema adotará a especificação de IDs de centro de custo por consumidor ou unidade de negócios, em vez de políticas genéricas, para assegurar o alinhamento de custos no sistema 10.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Alinhar políticas: Conversar com Akira para definir onde encaixar as políticas na etapa de ingestão.
  - \[Gustavo Akira Uekita\] Ajustar Spike: Implementar as alterações solicitadas por Luiz no Spike de políticas conforme o padrão estabelecido.
  - \[Gustavo Akira Uekita\] Monitorar SDK: Acompanhar os limites do SDK e do Xcode e acionar o time de aplicativo se necessário.
  - \[Luiz Morais\] Testar benefícios: Concluir os testes da funcionalidade de benefícios hoje.
  - \[Luiz Morais\] Criar PR de dashboards: Converter a tarefa de dashboards para código em um Pull Request.
  - \[Luiz Morais\] Organizar backlog: Mover as melhorias de interface identificadas para o backlog de Quick Wins.
  - \[Henrique Luiz Sousa\] Ajustar Épico: Corrigir o épico associado ao card de comprovação de renda e residência.
  - \[Henrique Luiz Sousa\] Integrar política: Substituir o mock pela chamada real da política de comprovante e realizar validação em staging.
  - \[Gustavo Akira Uekita\] Criar Spike de custos: Abrir um novo Spike para estruturar a gestão de centros de custo nas políticas.

  
  

### **Detalhes**

  - **Abertura e Alinhamento de Políticas**: Thiago e Gustavo iniciam a reunião alinhando os pontos para uma discussão futura sobre políticas, especificamente biometria e documentoscopia.
  - **Notícias Pessoais e Celebração**: Gustavo compartilha com o grupo a notícia de que será pai em março, recebendo os parabéns da equipe, que também comenta brevemente sobre a vivência da paternidade.
  - **Atualizações no Spike e Lógica de Centros de Custo**: Gustavo menciona que está trabalhando nas alterações solicitadas por Luiz no Spike, destacando que a lógica relacionada aos centros de custo é complexa, não determinística e envolve muitos detalhes, o que exige atenção especial.
  - **Atualização do Organograma Interno**: O time revisa a estrutura hierárquica atual, confirmando a sequência de liderança e responsabilidades entre os membros do time, incluindo Sérgio, Forcano, Maçã, Ronaldo e Henrique.
  - **Organização de Dashboards e Erros no CAF**: Luiz informa que está migrando tarefas de dashboards para "Epics" para melhor organização. Ele também relata ter identificado erros no provedor CAF, incluindo mensagens confusas que confundiam erros do sistema com erros do usuário, e que um PR de correção já foi aplicado em produção.
  - **Progresso do Benefits Lead Forms**: Luiz reporta o andamento da tarefa de "benefits lead forms", mencionando que, apesar de revisões de PRs terem consumido tempo, o objetivo é concluir os testes e a finalização da demanda até o final do dia.
  - **Validação de Dados Pessoais na Criação**: Gustavo implementou uma checagem para garantir que o campo de nome completo ("full name") esteja presente na criação de pessoas, visando evitar erros em integrações com Serasa ou CAF. Agora, o sistema retorna um erro 422 caso os dados mínimos não sejam fornecidos, garantindo conformidade com a biometria.
  - **Lógica de Análise de Biometria e Retentativas**: Gustavo detalha a correção de um erro onde o sistema considerava a última análise realizada em vez da análise com status final. Ele está implementando uma lógica para priorizar análises finalizadas e introduzindo retentativas para "falhas otimistas", evitando o desperdício de requisições ao provedor.
  - **Revisão de PRs de Bots**: O time discute o alto volume de PRs gerados por bots, iniciativa de Aurélio. Gustavo e Luiz concordam em ser criteriosos, cancelando PRs que trazem riscos ou baixo valor, e recomendam melhorias nos system prompts para evitar alterações excessivas em contratos.
  - **Customer Journey Widget e Alinhamento de DS**: Thiago informa que abriu um PR para o status de processamento do Customer Journey Widget e que alinhou a implementação com o time de Ciência de Dados, restando apenas definir a política de risco para finalizar o fluxo.
  - **Performance do CAF e Feedback de UI/UX**: Luiz analisa a implementação do CAF, notando que, embora a performance seja rápida, existem problemas de interface, como enquadramento de fotos e espaços vazios na tela. Estes pontos foram incluídos no backlog como "Quick Wins" para otimização futura, sem bloquear o fluxo atual.
  - **Gerenciamento de Bundle do Aplicativo e Xcode**: Gustavo relata que a integração da Unico aumentou o tamanho do bundle do aplicativo Creditas, causando estouro de limite de memória no APK, problema que foi corrigido pelo time de EP. Eles notam a necessidade de manter o monitoramento de versões do Xcode, atualmente na versão 16, para futuras atualizações.
  - **Política de Comprovante de Renda e Residência**: Henrique abre um card para remover os mocks e implementar chamadas reais para a política de comprovante de renda e residência. Ele enfatiza que esta tarefa deve ser priorizada antes de outras demandas do orquestrador.
  - **Refatoração Futura de Centros de Custo**: O time discute a necessidade de uma refatoração futura para padronizar o gerenciamento de centros de custo entre os sistemas Crivo, Des e o serviço interno. Gustavo e Henrique concordam que, embora a troca imediata dos mocks pelo ID da política seja possível, uma abordagem estruturada por BU e centro de custo é essencial para evitar inconsistências e vazamento de domínio.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=frS_R_MA32zaOK2qtdGvDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 2, 2026

## **\[Trust\] Daily - Transcrição**

### **A transcrição foi encerrada após 00:00:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
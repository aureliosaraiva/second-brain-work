# **ð Observações**  

 ago. 18, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjA4MThUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

O encontro abordou a eficiência da arquitetura da plataforma e o planejamento estratégico de longo prazo.  
  
**Arquitetura e Metas**  
A nova arquitetura busca superar a taxa de conversão atual de 2% para igualar a eficiência da plataforma antiga. Decidiu-se centralizar a gestão de produtos no GitHub Projects.  
  
**Orquestração e Riscos**  
A estratégia de orquestração focará na caracterização de leads sem alterar a lógica central, mantendo o autosserviço agnóstico. Discutiu-se a necessidade crítica de segregar contextos de autenticação para evitar falhas sistêmicas.  
  
**Planejamento e Automação**  
Propostas para estruturação de times dedicados a contas para 2027 visam unificar a experiência do usuário. Sistemas de gestão de conhecimento pessoal foram apresentados como ferramenta para otimização de tarefas.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Notificar Parceiros: Notificar os parceiros via Slack sobre a viabilidade de aplicar regras específicas de orquestração para diferentes públicos, confirmando que o entendimento de que isso ocorre no backoffice está correto.
  - \[Eduardo Maçan\] Propor GitHub Projects: Lançar a ideia de utilizar o GitHub Projects para gestão de tarefas no grupo de tecnologia para verificar a aceitação e reação do PPM.
  - \[Eduardo Maçan\] Propor Time de Contas: Formular uma proposta de estrutura para o time de contas para 2027, focando na experiência cross do usuário e na separação de responsabilidades de usuários internos e externos.
  - \[Aurelio Saraiva\] Apoiar Estrutura de Contas: Auxiliar na formulação da proposta de estrutura do time de contas para 2027, contribuindo com a visão técnica sobre a separação de domínios.
  - \[Aurelio Saraiva\] Compartilhar Material: Enviar o material de referência sobre o time de contas criado anteriormente para auxiliar na nova proposta de estrutura.

  
  

### **Detalhes**

  - **Agendamento e Otimização do Tempo**: Eduardo Maçan e Aurelio Saraiva discutem a organização da agenda de reuniões para evitar fragmentação excessiva, optando por agrupar os blocos de conversa de forma mais contínua para aumentar a eficiência.
  - **Status das APIs da Canasta**: Aurelio Saraiva esclarece que não está mais diretamente envolvido com as APIs da Canasta, explicando que o time de Lu assumiu a liderança e que a responsabilidade atual é acompanhar apenas a solução de arquitetura final.
  - **Metas e Conversão da Nova Arquitetura**: Eduardo Maçan informa que o projeto está atingindo as metas estabelecidas há dois meses. Atualmente, a plataforma antiga apresenta uma taxa de conversão de 6%, enquanto a nova arquitetura está em 2%, com a expectativa de aumentar essa métrica com a nova funcionalidade comercial.
  - **Eficiência do Autosserviço e Falhas no Fluxo**: Eduardo Maçan destaca que a plataforma atual é três vezes mais eficiente em autosserviço do que a versão antiga. Aurelio Saraiva argumenta que a conversão é prejudicada porque o sistema direciona o usuário para o atendimento humano (fallback) diante de qualquer problema menor que poderia ser resolvido, descartando o cliente desnecessariamente.
  - **Implementação de Agentes e Metas de Conversão**: Eduardo Maçan menciona que Decker implementou a primeira versão de um agente para tratar leads no topo do funil. O objetivo é alcançar entre 40% e 50% de eficiência com a funcionalidade comercial, visando reduzir o gap em relação à plataforma antiga.
  - **Gestão de Casos Específicos e Desligamento da Plataforma Antiga**: Aurelio Saraiva sugere que, ao atingir uma conversão de 80% a 90%, o time deve avaliar, com o auxílio de Sparendini, se os casos de uso específicos (edge cases) justificam o investimento ou se podem ser tratados posteriormente. Isso permitiria desligar a plataforma antiga sem a necessidade de migrar todos os clientes de imediato.
  - **Orquestração de Leads e Regras de Negócio**: Eduardo Maçan discute a necessidade de diferenciar leads vindos de canais de parceria, perguntando se o orquestrador deve aplicar regras específicas para direcionar certos perfis para Outbound Sales em vez de autosserviço.
  - **Responsabilidade do Orquestrador vs. Backoffice**: Aurelio Saraiva explica que o orquestrador deve permanecer agnóstico quanto aos papéis de agentes humanos. A estratégia sugerida é apenas "caracterizar" o cliente (tagging) no início da esteira para direcionamento automático ao consultor, permitindo que o cliente mantenha o acesso ao autosserviço caso deseje, sem alterar a lógica central do orquestrador.
  - **Feedback aos Stakeholders**: Eduardo Maçan se compromete a enviar uma mensagem via Slack para Lucas e outros interessados, esclarecendo que as demandas de diferenciação de leads serão tratadas no backoffice e não exigirão mudanças estruturais na orquestração.
  - **Desafios da Migração em Seguros**: Eduardo Maçan relata que, no projeto de Seguros, a equipe está atingindo o nível de autosserviço da plataforma antiga, mas enfrenta dificuldades para migrar o backlog de propostas e documentos para o novo portal de operações.
  - **Restrições de Recursos e IA Factory**: Eduardo Maçan critica a ideia de utilizar "IA para tudo" como solução, especialmente diante da escassez de profissionais e da proposta de manter apenas uma pessoa na arquitetura de seguros. A avaliação é que essa estrutura é insustentável e prejudicaria o foco do time.
  - **Uso de GitHub Projects**: Aurelio Saraiva comenta que Massuk solicitou aprender sobre os agentes autônomos. Eduardo Maçan sugere a adoção do GitHub Projects como ferramenta única de gestão de produto, visando substituir o Jira, caso o feedback do time seja positivo.
  - **Proposta do Time de Accounts para 2027**: Eduardo Maçan propõe reoficializar um time dedicado a "Accounts" para 2027, com o objetivo de unificar a experiência do usuário (cross-experience) e a gestão de dados de contas, indo além da estrutura de orquestração atual.
  - **Segregação de Serviços de Autenticação**: Aurelio Saraiva e Eduardo Maçan discutem o risco do serviço de autenticação (Auth) atual, que centraliza cinco tipos de usuários diferentes. Uma falha nesse sistema impactaria toda a empresa. Eles defendem a separação dos contextos de cliente final e usuário interno para aumentar a resiliência.
  - **Planejamento Estratégico e Documentação**: Eduardo Maçan planeja incluir a proposta de estruturação dos times e a separação dos contextos de usuário em um documento para a reunião da Inversa, contando com o apoio de Aurelio Saraiva e Zanon para formular o material ideal.
  - **Automação Pessoal e Obsidian**: Eduardo Maçan demonstra o uso de um sistema de gestão de conhecimento pessoal baseado no Obsidian, utilizando plugins de MCP (Model Context Protocol). O sistema permite indexar transcrições de reuniões e automatizar tarefas, funcionando localmente.
  - **Integração Técnica e Limitações**: Eduardo Maçan explica o funcionamento da integração entre o LLM e os arquivos locais, observando que, embora seja uma solução eficiente para organizar tarefas e histórico de reuniões, o aplicativo Obsidian precisa estar aberto para que o plugin do MCP funcione corretamente.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=DMaLx4rp8pYQTQvVSl78DxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
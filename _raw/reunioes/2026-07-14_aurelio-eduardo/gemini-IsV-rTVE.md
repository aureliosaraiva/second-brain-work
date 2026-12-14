# **ð Observações**  

 jul. 14, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjA3MTRUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião definiu diretrizes arquiteturais e operacionais para modernização tecnológica e eficiência de processos organizacionais via estruturação.  
  
**Arquitetura e Modernização**  
Implementação da quarta Data Retention visa mapear sistemas e eliminar dispersão técnica. Decisão tomada: nenhuma nova aplicação em PHP será aprovada para produção.  
  
**Processos e Automação**  
Estratégia de suporte focará em automação para níveis 1 e 2. Implementação do modo trator garante deliberações em 48 horas para evitar paralisações operacionais.  
  
**Governança e Estrutura**  
Novas regras de enforcement exigem informações de catálogo e revisões obrigatórias. Reestruturação da liderança visa otimizar a coordenação entre contextos e integrar equipes.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Lincar Analise: Vincular o trabalho de mapeamento de ecossistema do Aurelio ao ambiente cloud do Eduardo para servir como referencia tecnica.
  - \[Aurelio Saraiva\] Revisar Visao: Realizar uma verificacao adicional na redacao e nos topicos do exercicio de visao.
  - \[Eduardo Maçan\] Spike Traducao: Executar um spike para a conversao de aplicacoes em Laravel para Kotlin Spring.
  - \[Eduardo Maçan\] Discutir Processo: Reunir com Andre para alinhar a nova regra de tomada de decisao em 48 horas entre os times.
  - \[Aurelio Saraiva\] Atualizar Catalogo: Definir os dominios e atualizar as informacoes dos projetos dentro do catalogo.
  - \[Aurelio Saraiva\] Liberar MCP: Investigar a liberacao do MCP no ambiente Cloud Cork.

  
  

### **Detalhes**

  - **Organização do Ecossistema e Visibilidade do Catálogo**: Aurelio Saraiva está trabalhando na organização do ecossistema e na criação de uma visão completa do catálogo através da implementação da quarta Data Retention (DR4). O objetivo é mapear todos os domínios, identificar sistemas depreciados e definir onde direcionar os esforços de engenharia, resolvendo o problema de falta de foco e dispersão atual da equipe.
  - **Revisão da Visão e Estrutura Organizacional**: Eduardo Maçan revisou o exercício de visão, incorporando o conceito de "primeiros princípios" (First Principles) para orientar as decisões. Eduardo propôs duas estruturas distintas: uma focada na fase de transição da modernização de arquitetura e outra para o período pós-modernização, justificando a manutenção de engenheiros dedicados à infraestrutura de nova arquitetura, apesar de pressões para redução de pessoal.
  - **Iniciativa de Automação para Suporte**: Foi discutida a implementação de uma estratégia de automação (self-healing) para Nível 1 e Nível 2. A ideia inicial é utilizar automação para serviços básicos e, futuramente, empregar análises de Modelos de Linguagem Ampla (LLMs) sobre eventos do DataDog. O primeiro passo, conforme sugerido por Igor, será utilizar os tickets abertos para identificar ações automáticas simples, como reinicialização de serviços.
  - **Consulta ao Catálogo e Protocolo de Contexto de Modelo (MCP)**: Aurelio Saraiva implementou um plugin do Backstage que permite consultar todo o catálogo de aplicações, incluindo descrições e criticidade. Foi debatida a necessidade de organizar um catálogo de Protocolo de Contexto de Modelo (MCP), distinguindo entre a necessidade organizacional de visibilidade e a necessidade técnica de descoberta de MCPs para uso direto em agentes de inteligência artificial.
  - **Desenvolvimento Autônomo com Inteligência Artificial**: Aurelio Saraiva está conduzindo testes independentes com agentes 100% autônomos via GitHub para acelerar a refatoração de código e a abertura de solicitações de alteração (pull requests) em massa. O foco desta iniciativa é resolver o gargalo de atuação em múltiplos repositórios simultaneamente, trabalhando com autonomia sem coordenação direta com a equipe oficial de inteligência artificial da empresa.
  - **Modernização de "Home Fin" e Legado PHP**: Existe a urgência de reduzir o legado em PHP (Laravel) no contexto de "Home Fin", que atualmente conta com poucos profissionais dedicados. Foi estabelecida a diretriz de que nenhuma nova aplicação em PHP será aprovada para produção. Eduardo Maçan planeja um esforço de tradução da interface e lógica para Kotlin e Spring, visando eliminar a dependência de conhecimento específico em PHP e facilitar a manutenção.
  - **Governança e Compliance de Repositórios**: Aurelio Saraiva migrou os repositórios de "Home Fin" para a organização de Fintech e impôs regras de cumprimento obrigatório (enforcement). Agora, para mesclar um código, os times devem obrigatoriamente incluir informações de catálogo, modelos de pull request e garantir a realização de revisão de código, garantindo visibilidade e qualidade nos processos.
  - **Reestruturação de Liderança e Sincronização de Times**: Eduardo Maçan planeja ajustar a estrutura para melhorar a coordenação entre contextos, colocando André para supervisionar "Altos", "Home" e "México". A estratégia envolve integrar os contextos de "Customer Journey Tools" sob uma liderança compartilhada entre Tati e Renan, além da transição de Thiago para o papel de desenvolvedor no contexto de "Home".
  - **Velocidade de Decisão e "Modo Trator"**: Para evitar lentidão em decisões que envolvem múltiplos times, foi estabelecida a regra de 48 horas para deliberação. Caso não haja um consenso nesse período, a equipe adotará uma solução paliativa imediata para não paralisar o desenvolvimento. Esse "modo trator" visa garantir a continuidade das operações enquanto uma solução definitiva é articulada.
  - **Estratégia de Backoffice e Futuro da Automação**: Os participantes concluíram que o trabalho de backoffice é essencial para viabilizar a nova arquitetura e preparar o terreno para automação futura. Reconheceu-se que, em muitas áreas, a experimentação e a execução manual organizada são etapas necessárias, visto que a empresa ainda não possui automação completa para todas as zonas cinzentas tecnológicas.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=69fWxYNcYH5mLMquJwgkDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
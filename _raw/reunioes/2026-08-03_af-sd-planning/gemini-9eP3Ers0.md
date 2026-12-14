# **ð Observações**  

 ago. 3, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=YzloNjZkcGk2c3FtNGI5bmM1Z2owYjlrNzFpNmFiOXA2MHBtYWI5ZzZoaTNpb3I2Y2dzNjZwMzY3MF8yMDI2MDgwM1QxMzMwMDBaIGRhbmllbC5nb25jYWx2ZXNAY3JlZGl0YXMuY29t) [Anotações do Gemini](https://docs.google.com/document/d/1RSCxGi6DiZS0Ge0k9pFTMzk7RVRaq_ruBDJzdq5zQYk/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?usp=drive_web&tab=t.xp2vo5oc796o) 

  
  

### **Resumo**

Equipe avaliou métricas de adoção de inteligência artificial e refinou ferramentas de automação e governança operacional.  
  
**Métricas de adoção IA**  
Adoção de inteligência artificial atingiu até 90% nos Pull Requests, com foco no terceiro trimestre em eficiência de consumo de tokens. A meta é utilizar métricas DORA para otimizar o tempo de revisão.  
  
**Ferramentas de revisão autônoma**  
A arquitetura do motor de revisão foi desenhada para fluxos autônomos, utilizando memória contextual para aumentar a assertividade das análises. Pull Requests muito extensos foram excluídos do processo automático para preservar a qualidade técnica.  
  
**Governança e Design System**  
Foi decidido tratar a evolução do Design System como um projeto de descoberta para padronizar processos de engenharia. A documentação técnica será mantida em repositórios até a definição de uma ferramenta unificada.

  
  

### **Próximas etapas**

  - \[Evandro Chimatti de Camargo\] Liberar Ferramenta Review: Finalizar e disponibilizar a nova solução de análise e revisão autônoma de código até a próxima quarta-feira.
  - \[O grupo\] Analisar Consumo Tokens: Investigar os motivos pelos quais os desenvolvedores optam por comandos freeform em vez dos comandos nativos do harness e identificar oportunidades de melhoria no starter kit.
  - \[Daniel Gonçalves\] Ajustar Dashboard Métricas: Ajustar o painel de métricas para refletir corretamente a categoria de revert e corrigir as classificações indevidas de bug.
  - \[Daniel Gonçalves\] Gerar Gráfico Adoção: Gerar um gráfico comparativo para identificar a porcentagem de pull requests abertos via Harness versus outros métodos de abertura.
  - \[Manoel Jose De Freitas Neto\] Criar Épico Upstream: Criar um épico e uma spike para investigar a integração do Design System com o fluxo de upstream e estruturar os próximos passos.
  - \[Aleff Alves Porto\] Identificar PRs Harness: Verificar a viabilidade de adicionar uma label específica nos pull requests criados pelo Harness para facilitar o rastreamento e monitoramento.
  - \[O grupo\] Ajustar Instruções PR: Definir instruções no Cloud para priorizar o tipo de issue do Jira durante a abertura de pull requests em vez de realizar a inferência automática.

  
  

### **Detalhes**

  - **Boas-vindas e Introduções**: A reunião iniciou-se com a formalização da entrada de Manoel Jose De Freitas Neto na equipe, juntamente com a apresentação dos participantes Daniel Gonçalves, Evandro Chimatti de Camargo, Aleff Alves Porto e Aurelio Saraiva ([00:00:01](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.ddb35ymx6tq6)) ([00:05:33](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.vkz8dzhjfwe5)).
  - **Projeto Reviewer e Ferramentas**: Foi discutido o desenvolvimento de um projeto de revisão de código, que utiliza um fork do "Open Review" da Alibaba, operando com o "Open Hands" como motor de loop ([00:02:52](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.o5kqvn8l7r4n)) ([00:29:59](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.lc8da2qa2whu)). O objetivo é implementar revisões automáticas em repositórios para otimizar o fluxo de trabalho ([00:04:28](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.dmh3pm866b6e)).
  - **Métricas de Adoção de IA no Primeiro Semestre**: O time analisou a adoção de inteligência artificial no ciclo de desenvolvimento, atingindo um patamar entre 87% e 90% dos Pull Requests (PRs) com label de IA. Foi notado que o registro das labels pode estar subdimensionado, pois PRs criados via terminal, sem o uso do Cloud Code, não recebem a marcação automaticamente ([00:12:23](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.5voi4tigf40)).
  - **Estratégia para o Terceiro Trimestre e Eficiência de Consumo**: Para o terceiro trimestre, o foco será manter a adoção de IA em 90% e melhorar a eficiência do consumo de tokens. A equipe desenvolveu um "Tokener" para identificar o gasto de comandos do Harness, visando mitigar o uso excessivo de tokens e evitar que desenvolvedores busquem caminhos alternativos devido a limites exauridos ([00:13:58](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.c9rpbxhh0x0v)).
  - **Métricas de Velocidade e o Gargalo de Revisão**: Analisou-se o ciclo de vida do PR, observando uma diminuição no tempo entre o commit e a abertura do PR, mas identificando um gargalo significativo na etapa de revisão. O Lead Time dos PRs estava em aproximadamente 49 a 50 horas, com a meta ousada de reduzir esse tempo para menos de 24 horas até o final do ano, seguindo benchmarks da métrica DORA ([00:15:35](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.s8jjq86fbht7)) ([00:20:05](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.xvytu2erz20j)).
  - **Taxa de Retrabalho e Classificação de PRs**: Foi discutida a taxa de retrabalho (rework rate), que atingiu 34% em julho ([00:18:36](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.g16nhp5gobvr)). Adicionalmente, observou-se um aumento no percentual de PRs classificados como "bug", o que a equipe acredita ser um problema de classificação incorreta no Request Analyzer ou no Harness, e não necessariamente falhas geradas pela IA ([00:20:05](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.xvytu2erz20j)).
  - **Escopo de Atuação da Factory**: A equipe reafirmou que o foco da Factory para o terceiro trimestre está no "downstream" (desenvolvimento, revisão, testes e deploy), não priorizando o "upstream" (descoberta de negócio e design), embora colaborem com contratos de escrita de histórias no Jira utilizando o Cloud Code para manter a coerência ([00:21:57](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.vn4i1cpn034a)).
  - **Aposta em Implementação Autônoma**: Uma das grandes apostas da equipe é o fluxo de implementação autônoma no downstream ([00:25:31](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.ra46w0z0u8wc)). A meta estabelecida durante a "Monthly de IA" é realizar 50 atividades implementadas de forma autônoma em agosto ([00:27:07](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.w7n89i3d8ah3)).
  - **Arquitetura e Extensibilidade do Reviewer**: O motor de revisão, apelidado de "Chi", foi desenhado para ser extensível, comparável ao Code Rabbit, mas operando como um workflow que pode ser integrado via configuração no repositório ou rodar em Pull Requests ([00:29:59](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.lc8da2qa2whu)). A intenção é que a solução funcione sem custos de licenciamento externos, utilizando o motor próprio ([00:30:58](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.hzsgvt1cshd7)).
  - **Funcionalidades de Aprovação e Automação**: O reviewer já realiza "request for changes" e aprovações automáticas caso não haja apontamentos ([00:32:51](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.d1tie9gilr23)). Foi debatida a necessidade de utilizar uma conta de usuário real, como o "robô bank fácil" ou um usuário de serviço da Factory, para garantir a capacidade de realizar merges automáticos, uma vez que o sistema atual ainda depende de aprovação humana para seguir o fluxo padrão ([00:34:04](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.h7yvnicmpizf)).
  - **Integração com Agentes Autônomos**: Foi discutida a complementaridade entre a solução de revisão de código e a iniciativa de Aurelio Saraiva com o Open Hands. Enquanto o Open Hands foca em correções preventivas e abertura de PRs, a ferramenta de revisão foca na análise de código, sendo processos que podem ser integrados no futuro ([00:35:54](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.kv0go433l73x)).
  - **Análise de Consumo de Tokens (Harness vs. Freeform)**: Dados de julho e agosto indicaram que 28% do consumo de tokens provém de comandos do Harness, enquanto 50% provém de "Freeform" (uso aberto). O time levantou a hipótese de que o uso de Freeform ocorre quando desenvolvedores tentam corrigir intenções ou realizam atividades fora do escopo da tarefa inicial ([00:38:49](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.tjfurwejp08y)).
  - **Pesquisa de Uso e Coleta de Dados**: Discutiu-se a necessidade de entender o comportamento dos usuários, como o que está instalado em suas máquinas ou o porquê de preferirem o Freeform, sem que isso configure uma vigilância individual. A equipe planeja utilizar feedbacks diretos no terminal para melhorar a experiência ([00:41:29](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.52ljlf2f14cr)) ([00:46:03](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.lqp91n7xscwx)).
  - **Roadmap de Memória Contextual**: O desenvolvimento atual foca em criar um backend de memória para o agente de revisão ([00:48:33](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.wetsbcf1mxpm)). Atualmente, o contexto é perdido após o merge; o objetivo é ensinar o agente com feedbacks de PRs anteriores e instruções de repositório para que as revisões tornem-se mais assertivas e não repitam erros ([00:49:38](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.ti19lg7ngkmn)).
  - **Controle de Custos e Orçamento**: Para evitar consumo excessivo, foram estabelecidos tetos de gastos (budgets) por repositório (ex: $5, $6, $8). O sistema permitirá que o orçamento seja ajustado caso a caso através de um chamado, mas mantém o limite da organização ([00:51:40](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.45yyopojyhi3)).
  - **Limitações para Pull Requests Grandes**: Houve consenso de que PRs muito grandes (ex: que alteram 80 a 100 arquivos) não devem passar por revisão automática, pois o volume de dados compromete a qualidade da análise da IA e exige um olhar humano crítico ([00:52:42](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.1oe6mvprxxts)).
  - **Integração com Contexto do Jira**: Foi identificado que, para evoluir para modelos mais autônomos, o sistema precisa integrar as informações do Jira (ticket/história) no contexto da revisão ([00:54:33](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.6dyx2qpq5fjq)). Isso garantirá que as alterações feitas pelo agente estejam alinhadas com o que foi solicitado inicialmente na tarefa ([00:55:34](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.vr9tfixp1fkn)).
  - **Feedback Interativo**: Manoel Jose De Freitas Neto sugeriu e compartilhou uma experiência positiva onde o agente de revisão questiona o autor do PR sobre as escolhas de código. Essa interação reduz o "drift" (desvio) entre a implementação e o objetivo original, sendo considerada uma estratégia valiosa para os próximos passos ([00:56:35](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.bkqw8dzga9sg)).
  - **Problemas na categorização automática de Pull Requests**: Daniel Gonçalves levantou uma preocupação sobre a categorização incorreta de Pull Requests (PRs) via Harness, onde tarefas e histórias estão sendo rotuladas erroneamente como "bug" dependendo da descrição ou do título ([00:59:43](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.d3nn7j3cgabg)). Aurelio Saraiva explicou que a análise do "Request Analyzer" é determinística e baseada no título, sugerindo que o problema reside na forma como o Harness estrutura essas mensagens ([01:01:07](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.mac1t7mph3p5)). Aleff Alves Porto corroborou que o plugin não é a causa raiz, mas que existe uma tendência de abertura automática como "fix" ([01:02:21](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.6l19rqktu1rt)). Para mitigar isso, Aurelio Saraiva e Manoel Jose De Freitas Neto sugeriram priorizar o tipo de issue do Jira como referência ou implementar instruções para que o agente esclareça a natureza da tarefa quando não houver uma issue associada ([01:03:44](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.7ynfmqs1cj24)).
  - **Estratégias para aumento da adoção do Harness**: Daniel Gonçalves expressou cautela quanto aos dados atuais, que mostram que apenas 16% dos PRs são abertos via agente do plugin. A discussão focou na necessidade de entender por que as equipes estão optando por outros métodos em vez do starter kit da fábrica ([01:02:21](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.6l19rqktu1rt)) ([01:06:11](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.k8zfnkva4748)). Aurelio Saraiva solicitou a criação de um gráfico baseado nos eventos do Request Analyzer para identificar a frequência de uso e o motivo pelo qual as pessoas optam por caminhos alternativos, visando melhorar a adoção ([01:08:51](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.gc7z6p8pgvxy)). Daniel Gonçalves definiu que o objetivo para a semana é investigar esses pontos de melhoria, mantendo uma abordagem propositiva ([01:10:03](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.fvcuolg4qoow)).
  - **Evolução e governança do Design System**: Manoel Jose De Freitas Neto trouxe à tona a necessidade de evolução do Design System, mencionando conversas com Carol sobre a falta de uma estratégia clara de engenharia e de um responsável definido para o tema ([01:11:23](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.bgb2c6ldq0qm)) ([01:14:38](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.w0ruc74jvhog)). Daniel Gonçalves observou que, embora não exista uma definição cravada, a equipe pode aproveitar a oportunidade para atuar no upstream e padronizar o processo, conectando-o às iniciativas da fábrica ([01:13:02](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.nse8zgu8dfy7)). Ficou decidido que Manoel Jose De Freitas Neto criará um épico e uma spike para explorar e desenvolver esse tema, tratando-o como um projeto de "discovery" ([01:15:54](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.jineq2tsppcs)).
  - **Canal de comunicação da equipe**: Com o intuito de manter todos alinhados e centralizar as decisões discutidas, Daniel Gonçalves criou um canal privado chamado "AI Factory SD" e adicionou Aurelio Saraiva, Evandro Chimatti de Camargo e Manoel Jose De Freitas Neto. Foi acordado que as discussões e conteúdos serão movidos para esse espaço, garantindo que todos acompanhem os pontos levantados de forma consistente ([01:17:17](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.dxhdeksoqt2z)).
  - **Gestão e centralização da documentação**: Manoel Jose De Freitas Neto questionou a fragmentação da documentação, observando que o Confluence tem sido menos utilizado em favor das páginas criadas pelo Cloud, o que pode gerar lacunas de conhecimento ([01:19:16](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.vi4j5w3r9294)) ([01:21:14](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.mp0xx9v3lwon)). Aurelio Saraiva explicou que, embora o Cloud Pages seja uma alternativa provisória para o time, a empresa busca uma solução unificada via FDEX no futuro ([01:20:26](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.34fhqneuys12)). A equipe debateu a dificuldade de distinguir entre documentação de negócio e técnica, com Aurelio Saraiva reiterando a existência de uma política (DR) que define o Confluence para negócios e o repositório para documentação técnica ([01:23:29](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.ze4md2suhhvi)). Ficou entendido que, enquanto não houver uma solução definitiva, o foco deve ser manter a documentação conectada aos workspaces para garantir a busca e a organização ([01:21:14](https://docs.google.com/document/d/1quzYAy_R8LbtD1SyCPfuM2_IbaLr2MPsz509eP3Ers0/edit?ouid=108913238464406425154#heading=h.mp0xx9v3lwon)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=E54DV-YFYKkcBedfFa5yDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 3, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:01**

  

**Manoel Jose De Freitas Neto:** Yeah.

**Aleff Alves Porto:** Opa, bom dia.

**Manoel Jose De Freitas Neto:** Oi. E aí, bom dia,

**Aleff Alves Porto:** E aí,

**Manoel Jose De Freitas Neto:** mano.

**Aleff Alves Porto:** Manu? Tranquilo?

**Manoel Jose De Freitas Neto:** Tranquilo. E as coisas aí,

**Aleff Alves Porto:** Você vai chegar mais com nós agora?

**Manoel Jose De Freitas Neto:** vou chegar mais aqui oficialmente eu sou daqui agora.

**Aleff Alves Porto:** Ó, bacana.

**Aurelio Saraiva:** E aí,

**Manoel Jose De Freitas Neto:** Metade de mim, metade de mim.

**Aurelio Saraiva:** pessoal?

**Aleff Alves Porto:** Dia, bom dia,

**Manoel Jose De Freitas Neto:** Yeah.

**Aleff Alves Porto:** né?

**Aurelio Saraiva:** Tia, estão me escutando bem? Então,

**Aleff Alves Porto:** Parece tá com delay na câmera, mas tá dando para te

**Manoel Jose De Freitas Neto:** É

**Aleff Alves Porto:** ouvir.

**Aurelio Saraiva:** ah, tá desligar a câmera, então.

**Aleff Alves Porto:** О.

**Manoel Jose De Freitas Neto:** exato.

**Aurelio Saraiva:** Bom,

**Manoel Jose De Freitas Neto:** Aí

**Aurelio Saraiva:** você me escuta?

**Manoel Jose De Freitas Neto:** só agora não sei se tu falou antes, só não escutei não.

**Aurelio Saraiva:** É, eu tava falando também.

  
  

### **00:02:52**

  

**Manoel Jose De Freitas Neto:** Eita, já tá escutando ele,

**Aurelio Saraiva:** Да.

**Manoel Jose De Freitas Neto:** né?

**Aleff Alves Porto:** Той Yeah. Escutando.

**Aurelio Saraiva:** Ah, tá. Não, beleza. Só para

**Aleff Alves Porto:** Show.

**Aurelio Saraiva:** saber.

**Manoel Jose De Freitas Neto:** Agora a gente tá Yeah.

**Aurelio Saraiva:** Tá, eu já venho para sair daqui, tá? Eu vou entrar num outro rapidinho e já volto aí. Aquela

**Manoel Jose De Freitas Neto:** E, como é que estão as coisas por aqui? Como é que tá, o que é que tá sendo feito? O que é que vai, que que vai, qual é o que tá planejado?

**Aleff Alves Porto:** Ah, boa. É, hoje o Dani ele marcou meio com PL pra gente trocar ideia sobre os próximos passos, mas a última coisa que a gente tá mexendo aqui, que acho que é de grande relevância, é meio que o reviewer. A gente criou um projeto ali, chama aqui.

**Manoel Jose De Freitas Neto:** Ah,

**Aleff Alves Porto:** E aí é,

**Manoel Jose De Freitas Neto:** o é me

**Aleff Alves Porto:** você já conversou com o Evandro?

  
  

### **00:04:28**

  

**Aleff Alves Porto:** falou, não

**Manoel Jose De Freitas Neto:** mostrou,

**Aleff Alves Porto:** sei.

**Manoel Jose De Freitas Neto:** mas não não peguei ele para ver por completo, não, sabe?

**Aleff Alves Porto:** Boa. Então, a ideia ali a gente fez meio que um forque do Open Review

**Manoel Jose De Freitas Neto:** Угу.

**Aleff Alves Porto:** do Alibabá que eles liberaram. Aí a gente tá usando, ele tá usando também o Open Hands como motor ali de loop. E a gente colocou em alguns repositórios já para testar, sabe? Que a nossa ideia é meio que ter esse aprove automático ali em alguns recos. Aí vai ser interessante pra gente ter a cadeia

**Manoel Jose De Freitas Neto:** Pegar a minha ideia,

**Aleff Alves Porto:** toda.

**Manoel Jose De Freitas Neto:** pô. É que eu queria fazer. Foi, eu dei essa ideia uns 4 manhã atrás.

**Aleff Alves Porto:** É mesmo. Olha que bacana. Mas tá no começo, cara. Acho que tem muita coisa pra gente melhorar ali para deixar o fluxo redondinho, sabe?

**Manoel Jose De Freitas Neto:** Uhum.

**Aleff Alves Porto:** Ô,

**Daniel Gonçalves:** E aí,

  
  

### **00:05:33**

  

**Aleff Alves Porto:** minha sobrinha tá aqui. Se tiver uma choradeira aí,

**Daniel Gonçalves:** galerinha?

**Aleff Alves Porto:** vocês não liguem não.

**Manoel Jose De Freitas Neto:** Iso. E aí, Dan?

**Daniel Gonçalves:** Tudo certo?

**Manoel Jose De Freitas Neto:** Tudo tranquilo? A

**Daniel Gonçalves:** Manuar, eu tive um papo com a Nalu, né, นะ quinta ou sexta, foi para falar de outra coisa de um eh porque o pessoal lá de da Factory de Collections tá eh tomando algumas decisões de arquitetura que parece que tá esbarrando no na arquitetura negada lá de collections. Aí é mais pra turma conversar lá e tal. Aí eu falei com com ela assim: "Ah, então uma nuvem é chegar lá e tal". Aí ela na factory de software development, né? Aí você é, mas ele vai ficar 50% mesmo, porque o time que você falou que talvez vai demorar para nascer já vai, parece que essa semana ela já tá querendo começar umas paradas aí.

**Manoel Jose De Freitas Neto:** Ô rapaz para mim, para mim ainda demorar umas duas semanas aí o time

**Daniel Gonçalves:** Acho que você não Opa,

**Evandro Chimatti de Camargo:** E pessoal,

**Daniel Gonçalves:** aí ao que você não

**Evandro Chimatti de Camargo:** hã, só um segundinho,

  
  

### **00:06:58**

  

**Manoel Jose De Freitas Neto:** V

**Evandro Chimatti de Camargo:** pera aí.

**Daniel Gonçalves:** vai ter muito sossego não, viu? de collections.

**Manoel Jose De Freitas Neto:** é verdade.

**Daniel Gonçalves:** Voltou.

**Evandro Chimatti de Camargo:** Cortei. Uhum. E aí, minha

**Daniel Gonçalves:** Bom,

**Evandro Chimatti de Camargo:** galera?

**Daniel Gonçalves:** tudo certo? Foram bem fim de semana aí?

**Evandro Chimatti de Camargo:** B

**Aleff Alves Porto:** Para mim foi bom. Minha mãe tá aqui, ela é do interior,

**Evandro Chimatti de Camargo:** aí, ó. Tá passeando, hein?

**Aleff Alves Porto:** tá? Aí minha sobrinha tá aqui. Qualquer choros estranhos aí é minha sobrinha. Perto. Yeah.

**Daniel Gonçalves:** Vivo.

**Manoel Jose De Freitas Neto:** Fala de semana o meu meu menino começou voltou pra escola,

**Evandro Chimatti de Camargo:** Aí

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** velho. Tá em outra escola, então é adaptação, né, velho? Já fui pegar ele já.

**Evandro Chimatti de Camargo:** não. Nossa, quantos anos?

  
  

### **00:08:49**

  

**Manoel Jose De Freitas Neto:** dois de dois de 4 meses já tá ali gritando.

**Evandro Chimatti de Camargo:** Nossa, entendi. Pô, boa sorte, cara. É que ele era aqui de de São de Osasco,

**Daniel Gonçalves:** Vamos.

**Evandro Chimatti de Camargo:** eu acho. Ele foi voltou pro Nordeste. Hum. Então por isso que o o menino trocou de escola. Tá aqui. Tá falando pra minha esposa, ela falou: "Boa sorte também. Não é fácil". Pois muito que bem. Então,

**Manoel Jose De Freitas Neto:** E aí, vamos fazer o quê? Simora.

**Evandro Chimatti de Camargo:** ah,

**Manoel Jose De Freitas Neto:** M.

**Evandro Chimatti de Camargo:** eu entendi porque está no silêncio. O Dani travou, ficou aquele climão assim, tipo,

**Daniel Gonçalves:** Ja.

**Evandro Chimatti de Camargo:** e agora? E o Alex tá mutado. Se ele tiver falando alguma coisa.

**Aleff Alves Porto:** Tô tentando bloquear o o ruim.

**Evandro Chimatti de Camargo:** Ó, Daniel Caçador.

  
  

### **00:09:56**

  

**Aleff Alves Porto:** O Dani travou mesmo.

**Evandro Chimatti de Camargo:** Putz, eu ia tirar o print. Mexeu a câmera, cara. Caramba.

**Daniel Gonçalves:** Bonitaço aqui agora,

**Evandro Chimatti de Camargo:** Tá.

**Daniel Gonçalves:** né?

**Evandro Chimatti de Camargo:** Você pior que você se travou numa pose bonita, ficou parecendo Daniel pensador assim, ó.

**Daniel Gonçalves:** Eu perdi um pouco do depois que você falou que alguém foi pro Nordeste, aí se foi.

**Evandro Chimatti de Camargo:** Ô Manu, é que tá falando da troca de escola do filho e tal.

**Daniel Gonçalves:** É.

**Evandro Chimatti de Camargo:** E aí eu comentei com a minha esposa porque ela não não conhece Manu, né? Eh, aquele era de Osasco, tava morando, na verdade, é do Nordeste, tava em Osasco, voltou com o Nordeste e aí por isso que o filho teve que trocar escola, tá passando adaptação. Aí ela desejou boa sorte porque sabe que não é

**Daniel Gonçalves:** Ja.

**Evandro Chimatti de Camargo:** fácil. E aí você

**Daniel Gonçalves:** Eu,

**Evandro Chimatti de Camargo:** travou.

**Daniel Gonçalves:** é, é, eu esqueci que essa semana volta às aulas e eu tava em BH, né?

  
  

### **00:10:59**

  

**Evandro Chimatti de Camargo:** Hum.

**Daniel Gonçalves:** Aí a estrada tava assim um absurdo de cheia.

**Evandro Chimatti de Camargo:** Nossa,

**Daniel Gonçalves:** Voltei ontem.

**Evandro Chimatti de Camargo:** coragem, moço.

**Daniel Gonçalves:** Mas eh, tipo, como vocês já trocam ideia sempre, eu não sei se vale uma rodada de apresentação, porque vocês já se conhecem,

**Evandro Chimatti de Camargo:** Prazer,

**Daniel Gonçalves:** né?

**Evandro Chimatti de Camargo:** meu nome Evandro.

**Daniel Gonçalves:** Acho

**Evandro Chimatti de Camargo:** Prazer, Manuel. Prazer, Alice.

**Daniel Gonçalves:** que

**Evandro Chimatti de Camargo:** Prazer, Daniel. Já trabalhamos juntos, continuaremos trabalhando.

**Daniel Gonçalves:** é

**Evandro Chimatti de Camargo:** Vamos embora.

**Manoel Jose De Freitas Neto:** Uma rodada rápida, né? Yeah.

**Daniel Gonçalves:** boa.

**Evandro Chimatti de Camargo:** Tá aí.

**Daniel Gonçalves:** Bem rápido, né?

**Evandro Chimatti de Camargo:** a gente é prático.

**Daniel Gonçalves:** Eh, mas aí só para contextualizar o Manu, eh, a factory aqui, né? a gente eh a Factory Software Development, ela frentes, né, de trabalho. Eh, só que ao longo do o primeiro semestre, a gente focou muito na adoção de IA pelos eh desenvolvedores de software, né, tipo, não tava tanto o foco ali, tipo, de usar perfeitamente para codar e afins, era mais perseguir uma adoção.

  
  

### **00:12:23**

  

**Daniel Gonçalves:** E a gente conseguiu eh ali no em junho mesmo, no fim de julho, a gente tá medindo a adoção de IA com os PRs ali com label de IA, né? Eh, então a gente atingiu um certo platô nas últimas semanas, tipo a gente tá em 87, quase 90%. Eh, tem algumas questões aqui que eu acho que talvez está subdimensionado, porque a gente considera, né, tipo a os PRs ali, tipo, com a label e assisted generated e afins, quando a PR ela é criada pelo cloud code, né? Agora, quando se o dev usou o cloud code para escrever código e afim, só que na hora de abrir o PR, ele foi pelo terminal, por algum outro caminho, a gente acaba não eh gravando essa label atualmente. Então é, pelo menos 89% dos P são com IAR. Tipo,

**Manoel Jose De Freitas Neto:** Amen.

**Daniel Gonçalves:** tem algum residual aí que ou de fato a pessoa não tá usando mesmo ou eh tá usando, mas a gente não tá conseguindo registrar de alguma forma assim.

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** Só que a gente entende que pro primeiro semestre ali a gente atingiu nossa meta. Nossa meta era justamente ter adoção eh a maior número de PRs com IA versus sem IA, né? Então a adoção tá bem alta.

  
  

### **00:13:58**

  

**Daniel Gonçalves:** Eh, uma das alavancas que a gente tem pro segundo semestre, né, olhando ali pro Q3, no caso, a gente manter pelo menos essa doção em 90% de A. Eh, e uma outra, né, são duas alavancas. Eh, eu comentei da segunda que é uma eficiência de consumo, que é tem a ver com eficiência de consumo, né? Porque um outro ponto também é que o dev, às vezes dependendo da nossa eh do Harnes ali e afins, pode ser que ele esteja exaurindo a o limite de tokens dele, seja semanal, diário, afins, e ele tá indo por caminhos alternativos para escrever código, que aí também não é o ideal pra gente. Eh, a gente tem uma solução que eh WF e o Evandro construíram ali ao longo das últimas semanas. que é um tokener. É mais pra gente identificar ali eh quanto que tá gastando, né, os comandos do Harners e afins. A gente tá eh tá muito incipiente, temamos estamos indos pra terceira semana de coleta ali, mas talvez a gente já tenha algumas oportunidades de eh de estudo ali para identificar algumas questões. E uma outra eh alavanca tá mais no uso efetivo mesmo, né? Tipo, beleza, a gente tá usando IA e qual que é o benefício que acredita está tendo com a adoção de IA dentro do ciclo de desenvolvimento de software?

  
  

### **00:15:35**

  

**Daniel Gonçalves:** E aí a gente tá olhando para duas grandezas, duas dimensões, que é de velocidade e qualidade. Se a gente olha nas métricas de engenharia aqui da geral, né, da Creditas, a gente eh ali em maio que teve uma adoção, um crescimento de adoção de A partir de maio, se a gente olha o ciclo de vida do PR, né, eh, do comite para abertura, que é quando o Dev ele escreve código, escreveria código, né, tipo antes da IA, eh, a a gente tá em decrescente aqui, né, tipo na nas horas gastas, né, tipo nesse step aqui do ciclo de vida do PR, que é do comit de até abertura. Eh, e em júrio ele caiu mais um pouco e afins. E a gente identificou um gargalo na etapa de revisão, né, que a gente tá tendo mais PRs para revisar, né, tipo, temos o step humano ali ainda para para fazer revisão de código, independente se foi escrito com IA e afins. Aí a gente nota que aqui, né, tipo, a partir de maio a gente teve uma uma subida aqui, eh, e do review por merge, né, a última último step ali, até em julho ele caiu consideravelmente. Mas o a etapa aqui do review, ela tá sendo um bom eh parâmetro pra gente identificar que o lead time da né, de tesques e afins aqui do PR, ela tá num platô de AT algum tempo, né?

  
  

### **00:17:10**

  

**Daniel Gonçalves:** Tipo, teve uma queda em julho aqui, mas não tão significativo assim. Eh, tem uma meta muito ousada.

**Evandro Chimatti de Camargo:** Так.

**Manoel Jose De Freitas Neto:** Foi 70 horas.

**Daniel Gonçalves:** É esse

**Manoel Jose De Freitas Neto:** Não, não.

**Daniel Gonçalves:** dó.

**Manoel Jose De Freitas Neto:** Tipo, isso tá em 70 horas. O leite.

**Daniel Gonçalves:** Ah, 70 tava lá em junho, né? Agora em junho foi para 48,

**Manoel Jose De Freitas Neto:** Agora tá em 50.

**Evandro Chimatti de Camargo:** อ

**Daniel Gonçalves:** 49 anos.

**Manoel Jose De Freitas Neto:** 來了

**Daniel Gonçalves:** Eh, aí temos algumas iniciativas de andamento para perseguir essa questão da abertura e review, tipo olhando per autônomos, peres não, revisor autônomo e afins. Eh, acho que o Evandro pode até mostrar para você, pra gente aqui também a iniciativa que ele trabalhou semana passada ali, que tá bem legal. M. eh, que é de instrumentar revisão de A, seja de forma autônoma ou seja por humanos. a gente tem uma iniciativa de é uma aposta, na verdade, de pegar repositórios tier 3 para fazer loops de de ponta a ponta ali da implementação de de código, revisão e afins. é aplicações mais críticas de 2, um, zero ali, eh, ainda precisa do revisor humano e acho que vai ficar assim por um bom tempo, mas se a gente conseguir instrumentar a revisão de código de uma forma que agilize pro dev,

  
  

### **00:18:36**

  

**Daniel Gonçalves:** né, eh, pode ser bem interessante pra gente perseguir essa métrica aqui e abaixar ela, que é a etapa de review. Eh, uma outra métrica que a gente tem olhado, eh, só que ela ainda tá muito recente que a gente tá medindo, que é o rework rate, eh, que é a taxa de retrabalho. Eh, isso foi, essa é uma métrica que não foi, eh, criada aqui pela Factory, o time de Foundation, que colocou ela lá no porquest analyzer e afins, mas ela pega o trecho de código se ele foi modificado nos últimos 15 dias. Então, fiz um PR, coloquei código novo ali. Se aquele mesmo código sofreu alteração nos últimos 15 dias, ele entra nessa taxa de retrabalho aqui. Eh, também temos uma meta aqui de reduzir isso, né? Tipo, em julho aqui foi de 34%. A gente não tem um baseline para essa métrica específica, porque eu comentei, né, ela tá muito recente, o mercado cada hora trata disso de uma forma também. Então, ainda não temos um benchmark para isso. Eh, já o Lead Time é bem ousado, sei disso, mas temos uma com objetivo de talvez até o fim do ano a gente ter o lead time de um PR de menos de 24 horas.

  
  

### **00:20:05**

  

**Daniel Gonçalves:** Eh, por que 24 horas, né? que é aí é um benchmark da Dora Mrix mesmo de o eh Team Elite faz entrega código novo

**Manoel Jose De Freitas Neto:** tá daquele elite, né? M.

**Daniel Gonçalves:** a cada 24 horas. Ah, deixa eu ver o que mais. Um outro ponto também que aí é não é muito ponto nosso isso, né? Mas a gente tem notado também que conforme a gente vai adotando mais IA no ciclo de

**Evandro Chimatti de Camargo:** S

**Daniel Gonçalves:** desenvolvimento, tá crescendo também o percentual de PRs do tipo bug. Eh, não é inicialmente a nossa hipótese não é que a IA tá produzindo bug, mas sim que alguns PRs, uma porcentagem de PRs estão sendo classificados Kom. não deveriam. Então a gente talvez tenha alguma oportunidade, seja no nosso harness ou até no request analyzer ali da gente modificar algumas regras para falar melhor a verdade, né? Tipo, a gente não tá produzindo bug, sim, talvez a categoria do PR ali que tá um pouquinho correta. Aí, eh, dentro do ciclo de desenvolvimento software, ele tem, se a gente separa, né, tipo upstream e downstream, eh, o foco atual da factory tá bem no downstream mesmo, que é etapa ali de desenvolvimento de código, né, tipo olhando pro para pro implementação, review, testes, deploy e afins, a etapa de upstream, que é discovery de negócio, eh entender ali o as nuances ali de design, afins, a gente tá contribuindo de alguma forma,

  
  

### **00:21:57**

  

**Daniel Gonçalves:** mas não é o foco da factory no momento. Não que isso nunca vai ser assim, mas é Q3, por exemplo, a gente não tá olhando tanto pro upstream ali do do ciclo de desenvolvimento de software. O que a gente fez foi defini um contrato, eh, só que ele não tá tão uma regra tão hard assim. pra gente eh, o contrato aqui é mais um modelo de escrita de histórias de atividades ali no Gira que esteja coerente pro pro Harners de aqui que a gente implementou. Eh, tem uma skill dentro do cloud code ali, cloud cork, no caso, para escrita de histórias com seguindo o spec driven development e behavior driven and development também. eh para tentar também reduzir aquela questão do retrabalho e afins para não ter o in drift e afins. Então, até agora a história da factory foi essa, sabe? Tipo, primeiro semestre a gente tava perseguindo a adoção e agora a gente tá olhando pra velocidade e qualidade das eh do uso mesmo. Não sei se Evandro Alf querem falar alguma coisa para trazer pro Manu aí.

**Evandro Chimatti de Camargo:** Pode prosseguir.

**Daniel Gonçalves:** Tá boa. Tem algum ponto, Manu?

**Manoel Jose De Freitas Neto:** Pô, não, cara. Eu eu assim tenho visto pessoas que me falaram que já testaram o Super

**Daniel Gonçalves:** Agora

**Manoel Jose De Freitas Neto:** Power e o AK Harners.

  
  

### **00:23:39**

  

**Manoel Jose De Freitas Neto:** E uma uma coisa que eu vi foi que o Harness gasta de fato mais token, mas ele é mais assertivo, então para ela funciona. Aí também a gente tem algumas outras eh algumas outras, digamos, assim, alguns outros projetos, né, que que rodam e tão e estão funcionando e tão meio que tendo sendo mais fora da curva, que é o L Collections, que estão criando um agente de KTLO usando L graph e os caramba e os e eles também que fizeram automações de eles fizeram o próprio plugin de de KTLO também para resolver problemas deles que eles precisam que eles fazem ali também tão e eles também tão fazendo bastante coisa. Eh, ao longo desse primeiro semestre ali no no nos times que eu tava, eu trabalhei muito mais no upstam do que no downstream. Então, tenho muita coisa para fazer para ten muita coisa de de insite ali no upstream bacanudo, sabe? A gente fazia muita coisa de interrogatório de LLM, PRD, FDD também, spikes, muita, muita coisa assim do tipo. Eu acho que eles estão eles continuaram fazendo, sabe?

**Daniel Gonçalves:** Ah, legal. É, no de alguma forma também, tanto o Evand quanto Alef, eles contribuíram ali em algumas questões para designers, para eh tem algumas frentes ali com a Carol, Gansv e outras pessoas ali.

  
  

### **00:25:31**

  

**Manoel Jose De Freitas Neto:** Eu também fiz essa parada aí.

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Eu fiz levo.

**Daniel Gonçalves:** boa. Aí, aí tem sido isso, sabe? Tipo, a gente olhando para velocidade de qualidade, olhando pra eficiência do consumo ali, né? Tipo, olhando persignar permanecer a adoção alta de A. E a gente tem uma aposta. Eh, se a gente considera acreditas ali com objetivos, alavancas e apostas, a gente tentou perseguir a mesma estrutura local aqui para factory. Aí uma delas, a, na verdade, a grande aposta é a gente ter fluxo de implementação autônoma mesmo. Eh, só que assim, não autônoma no ciclo de vida inteiro, mas sim a partir da do downstream ali, né, que a gente comentou. Então, tipo, aí a gente executa a implementação de código, tem um revisor de código autônomo ali, independente, né, tipo diferente do de quem implementou. Aí dá os feedbacks ali para dentro do fluxo mesmo, corrige, corrige, eh, quando tiver OK aí, beleza. Só que vai até o merge, eh, antes do merge, né, na verdade,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** porque a da creditas não deixa eh mergear alguma coisa automaticamente em produção, precisa sempre de um de um humano.

  
  

### **00:27:07**

  

**Daniel Gonçalves:** E nisso a gente também não quer mexer no momento, tipo, beleza, tudo bem, o humano tem que eh em merergear. Eh, e a gente isso acho que eu ainda não falei comandro com Alif, mas na sexta teve a Monfley de IA, não falou só de software development, falou das outras factors também. Eh, e eles gostaram da ideia da gente ter 50 atividades implementadas em agosto de forma autônoma. Então, pode ser tesque, pode ser tesques mínimas e afins. Eh, mas eh pode ser um grande tchan aí paraa gente. Aí neste momento, nessa semana, eh, na semana passada o Evandro, eh, grande iniciativa dele de, eh, olhando para essa questão de revisão autônoma, revisão instrumentada e afins, eh criou uma aplicação com nome belíssimo aí. Aí, se quiser eh trazer um pouco,

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Evandro, mostrar, né, tipo, pro Manu também, porque provavelmente essa semana a gente vai ter um backlog para aprimorar essa solução. Então, eh, mas como você também falou de ter muito input de upstream, Manu, talvez a gente pode aproveitar esse momento também, tipo, do que você conhece para a gente atacar outras frentes também, né? Que eu acho que não precisa talvez todo mundo atacar essa frente do da solução que o Evand tá criando.

  
  

### **00:28:47**

  

**Daniel Gonçalves:** Eh, mas é isso, a gente semanalmente a gente tem pensado em backlog perseguindo essas duas alavancas e a aposta, sabe? Então o norte nosso tá sendo essas três, essas três frentes

**Evandro Chimatti de Camargo:** É isso.

**Daniel Gonçalves:** aí.

**Manoel Jose De Freitas Neto:** Pô, eu falei até para Evandro quando você falou que o pessoal tava querendo fazer loop e agora eu tô entendendo que é o loop, que a gente ia iacer o loop, ia focar em graph engineer agora. Mas beleza, vamos embora.

**Daniel Gonçalves:** Como é que é?

**Manoel Jose De Freitas Neto:** o a evolução do loop que surgiu ali no mês passado do graph engineer que até semana passada eu não sabia, graças a Deus, porque é uma mudança cada dia, né? Vai, pelo amor de Deus. Ah.

**Daniel Gonçalves:** Что?

**Evandro Chimatti de Camargo:** É, eh, bom, já que o o Dani mencionou assim, só para trazer, o China nasceu, na verdade, uma sugestão do Alif de usar um projeto upstam chamado eh como que era o nome,

**Manoel Jose De Freitas Neto:** É o open review,

**Evandro Chimatti de Camargo:** alguma coisa code P.

**Manoel Jose De Freitas Neto:** né? M.

  
  

### **00:29:59**

  

**Evandro Chimatti de Camargo:** Code review da Alibaba.

**Aurelio Saraiva:** E aí,

**Evandro Chimatti de Camargo:** E aí o construiu em cima.

**Aurelio Saraiva:** gente?

**Evandro Chimatti de Camargo:** Ô, e aí galera, tudo bom?

**Aurelio Saraiva:** T tudo bom? sair de uma outra aí. entrando aqui.

**Evandro Chimatti de Camargo:** Rapaz, cheguei lá.

**Aurelio Saraiva:** Eu vou desligar,

**Evandro Chimatti de Camargo:** você.

**Daniel Gonçalves:** Chegou na hora da explicação do

**Aurelio Saraiva:** eu vou

**Evandro Chimatti de Camargo:** Eh, não, eu tava só comentando da história do Chi ali,

**Daniel Gonçalves:** ti.

**Evandro Chimatti de Camargo:** que nasceu de uma sugestão do Alif de trabalhar com open review da que foi publicado pela Alibaba recentemente. Eh, esse foi o motor basicamente principal de revisão de código e o resto a gente montou em cima de workflow eh e acesso e e uma imitação ali de uma maneira como funciona o Code Rabbit. bastante inspiração do modos operand Gramity. Eh, mas a gente agora é dono do motor de revisão. Então, basicamente a ideia é integrar aquele cara ali, comparar com os outputs do JN code assist code raft a hora que vier funcionando a poc com copilot e tunar pro nosso uso.

  
  

### **00:30:58**

  

**Evandro Chimatti de Camargo:** Então, em teoria a gente só vai pagar token,

**Daniel Gonçalves:** อ

**Evandro Chimatti de Camargo:** não vai ter custo de licenciamento. E é isso, bem na mesma pegada que o Aurelo fez ali o Creditaz e

**Aurelio Saraiva:** Tá,

**Evandro Chimatti de Camargo:** Agent

**Aurelio Saraiva:** mas aí ele vai rodar com workfall, não é uma aplicação à parte que tá escutando web hook e interagindo.

**Evandro Chimatti de Camargo:** que você tá escutando a Vulk interagindo,

**Aurelio Saraiva:** Ja.

**Evandro Chimatti de Camargo:** só que cada review roda como um workflow por enquanto. Então assim, uma aplicação, o aplicativo em ser bem leve, dá para usar inclusive como code rabbit roda na máquina do dev comenciais do próprio cloud code. Então daria para usar o mesmo motor de review que a gente usa na workflow no no ambiente de desenvolvimento com uma etapa de Qway e depois sobre para avaliar a PR com o mesmo motor de review e aí dá para misturar diferentes quórums de agente, basse, review de review, adjudication, enfim. A ideia é ser extensível, flexível e deixar a gente configurar o melhor da maneira da melhor maneira possível.

  
  

### **00:32:03**

  

**Aurelio Saraiva:** Ó, interessante. Gostei da ideia. Tô precisando de um COD review aí.

**Evandro Chimatti de Camargo:** Pode pegar o X lá, pô.

**Daniel Gonçalves:** Ja.

**Evandro Chimatti de Camargo:** Porque assim, a princípio, como eu sou simples, emprestando o open code review lá, eh, e ele seria um workflow que você vem e coloca no teu repositório. Mas aí eu falei: "p\*\*\*\*,

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** todo mundo ter que fazer optima, né?

**Aurelio Saraiva:** Ah, eu consigo.

**Evandro Chimatti de Camargo:** Seria uma experiência

**Aurelio Saraiva:** Dá pra gente instalar automaticamente em todo os repositórios.

**Evandro Chimatti de Camargo:** assim". Mas daí eu falei, "Pô, a experiência de usar o Code Rabbit era legal. Se o output do Code Rabit fosse muito bom, eu não mudaria nada. Então daí eu peguei e comecei. Tem os dois modos. Tanto você pode fazer uma optim no workfow, quanto você pode trabalhar quando na PR. Então, de qualquer jeito funciona.

  
  

### **00:32:51**

  

**Aurelio Saraiva:** Legal.

**Manoel Jose De Freitas Neto:** É o, eu testei lá, a gente testou lá o, né, Evandro no PR que eu no Yeah. radioativo que eu tô fazendo ali no server de calculator de portar o ramo para cot e o pau o pau meu ali nos comentários foi da hora para caramba. Tem umas coisas que foi que pegou legal, tem umas coisas que pegou meio meio meio né assim, mas o review foi bem assertivo no geral. M.

**Evandro Chimatti de Camargo:** E essa semana, não é, eu estive trabalhando no fim de semana com isso e tô para liberar até quarta-feira, teremos memória.

**Aurelio Saraiva:** Uma dúvida, ô, eh, o usuário,

**Evandro Chimatti de Camargo:** Oi.

**Aurelio Saraiva:** o usuário que vai ficar, ele vai provar pers também para

**Evandro Chimatti de Camargo:** Uhum.

**Aurelio Saraiva:** rejeitar,

**Evandro Chimatti de Camargo:** Já tá funcionando isso, na verdade. Já faz request for changes e ele já aprova se não tiver nenhuma nenhum find para

**Aurelio Saraiva:** tá?

**Evandro Chimatti de Camargo:** relatar.

**Aurelio Saraiva:** Mas é um usuário de bote ou é um usuário mano? Tá aí a gente não consegue ainda fazer com que aproveça o aprove automático do PR, porque ainda vai precisar do aproveito,

  
  

### **00:34:04**

  

**Evandro Chimatti de Camargo:** Nada que eu não possa arrumar, mas por enquanto ele é só um aprove de

**Aurelio Saraiva:** tá legal? Não,

**Evandro Chimatti de Camargo:** bot

**Aurelio Saraiva:** só só pra gente ficar no radar, né, que é talvez a gente tenha que colocar um usuário, um usuário real aí,

**Evandro Chimatti de Camargo:** isso.

**Aurelio Saraiva:** né? Sabe, talvez o robô o robô banco fácil que ele é um usuário real,

**Evandro Chimatti de Camargo:** É.

**Aurelio Saraiva:** tá? Para fazer aprovação de verdade no fluxo,

**Evandro Chimatti de Camargo:** Uhum.

**Aurelio Saraiva:** sabe? Porque senão a gente não consegue liberar os merg, né?

**Evandro Chimatti de Camargo:** Não,

**Aurelio Saraiva:** Se a gente quiser colocar para tier 3, né? Aplicações tier 3,

**Evandro Chimatti de Camargo:** tranquilo.

**Aurelio Saraiva:** né? Claro, tier tier zer tier1, mas tier 3 daria para não precisar de review humano,

**Evandro Chimatti de Camargo:** Sim.

**Aurelio Saraiva:** né?

**Evandro Chimatti de Camargo:** É, inclusive ele tem algumas opções como autofix, que é achou alguma coisa, ele mesmo já faz a o amend na PR, dá o push.

  
  

### **00:34:46**

  

**Evandro Chimatti de Camargo:** Tem o automá, se tiver aprovado, ele habilita o auto merge e a hora que passar os checks já sobe. Não precisa ninguém clicar lá para habilitar o automitar automância. E no momento ele tá só com approve de bot, só que tanto dá para usar o o robô bank fácil que você eu não sabia que ele era usuário normal, mas dá. ou eu já tinha um usuário da factory criado, adicionado na org do GitHub, que ele tava engatilhado para usar as credenciais desse cara, se fosse necessário para fazer um approve

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** humano,

**Aurelio Saraiva:** Legal.

**Evandro Chimatti de Camargo:** tá?

**Daniel Gonçalves:** Boa. É, tá voltando de férias hoje,

**Evandro Chimatti de Camargo:** Isso.

**Daniel Gonçalves:** né, Auréli? Eí,

**Aurelio Saraiva:** Tá. Tô voltando, me atualizando

**Daniel Gonçalves:** eu acho que é é mais pensando naquela

**Aurelio Saraiva:** aí.

**Daniel Gonçalves:** iniciativa sua, eh, com openhends e afins, se, se ela sobrepõe alguma coisa aqui no que a gente tá discutindo. Acho que no momento não, né? Acho que é acho que é um pouco diferente ali, né?

  
  

### **00:35:54**

  

**Aurelio Saraiva:** Eh, não sobrepõe, mas eu eu eu elimino uma parte do meu processo ali, tá? M. que é, eu tenho um workflow que ele faz o code review assim que o agente abre o pé e ele faz a

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** aprovação também, tá? Eh, e aqui eu posso remover essa parte morfou e trans e e delegar o code review pro para esse processo aqui, tá? O que é muito melhor do que eu manter no mesmo local.

**Evandro Chimatti de Camargo:** Boa. É, eu acho até que assim tinha um certo overlap das coisas, mas você foi muito mais na pegada de fazer um um fix preventivo, né? aquela parada de catar os bugs, autoresolver sobre, autoaprovar e dar merch, enquanto que eu foquei mais em fazer análise de código das PRs mesmo.

**Aurelio Saraiva:** Não é, eu acho que as coisas vão se complementar, tá? Porque ali ele tá gerando backlog e tá abrindo perros, fazendo correções na aplicação e melhorando ela, tá? E eu preciso de algum agente autônomo também que consiga fazer o code review. fix e outras coisas, tá? Para conseguir aprovar e fazer os me automáticos, senão vou eu vou acumular lá 100, 200 pers, eu não vou conseguir dar vazão para para fazer merge, né?

  
  

### **00:37:04**

  

**Aurelio Saraiva:** Então não adianta nada o agente criar um monte backlog, executar tudo e eu não conseguir dar vazão, tá? Eh, e aí meio que as duas iniciativas se combinam aí, tá? Em algum momento a gente consegue usar o open hands para escutar talvez eh eh do próprio gira. já pronta, né? E ele executar e abrir per também, tá? Não, não acho que ele tá no momento ainda,

**Evandro Chimatti de Camargo:** Hum.

**Aurelio Saraiva:** mas eu acho que dá para seguir nesse caminho mais para frente,

**Evandro Chimatti de Camargo:** Sim.

**Aurelio Saraiva:** né?

**Evandro Chimatti de Camargo:** É tanto que a pipeline de fix do do SH, eu usei o openh do mesmo jeito que você fez lá com com o bot. Pode seguir.

**Daniel Gonçalves:** Boa. Aí eu queria trazer uma visão eh do token meter eh mais pra gente entender se a gente olha para isso em algum momento essa semana também. Eh, continua uma situação meio interessante, né? Tipo, a os tokens que a gente pega ali, né? Eh, a maioria deles, eh, pipeline aqui é o são eh os comandos do harness do nosso stat, né? o plan, tesquec, discovery, discover não, o spike, a fins, eh, o consumo de tokens, né, é baseado ali no nos dados de julho e agosto, de três semanas, mais ou menos, eh, cerca de 28% do consumo é causado pelas nossas nossos comandos ali.

  
  

### **00:38:49**

  

**Daniel Gonçalves:** e cerca de 50% é por free form eh coisa aberto ali, né, da do cloud core, né, a sessão e é consideravelmente mais alto, né, o consumo por comando. Aqui nesse a gente olha tudo. Eh, eu fico pensando se a gente conseguiria inferir de alguma forma eh do por que o dev acaba optando por ir pro freeform ao invés de usar a os comandos ali que a gente oferece no starter kit, né? Tipo, eh, se inicialmente ele executou um comando e depois teve um intent drift, alguma coisa do tipo, ele foi pelo freeform para corrigir que que o bot escreveu, alguma coisa do tipo, ou é situação do dev, né? Tipá, eu abri uma sessão aqui, implementei, só que aí depois eu fiquei fazendo um monte de outras coisas que não é da PESC dentro daquela própria sessão ali. Eh, é mais pensando se a gente tem alguma oportunidade de aprimorar a nível do starter kit ali em questão da do consumo de tokens. Eh, ia falar alguma coisa aí?

**Aurelio Saraiva:** Sim, eu ia perguntar, cara, eh, como é que a gente mede, por exemplo, a pessoa executou um comando, tá? OK. Eh, eu tenho um start ali de um número X de token e de um processo, mas o comando ele vai startar vários subagentes, né?

  
  

### **00:40:21**

  

**Aurelio Saraiva:** vai startar vários processos em si e eu tô rastreando todos os token. A partir do momento do comando, eu digo, olha, tudo que eu tudo que eu consumi de toque a partir do do comando, eh, pertence ao comando ou ou como é que ele separa isso,

**Daniel Gonçalves:** É,

**Aurelio Saraiva:** né?

**Daniel Gonçalves:** atualmente a gente tem tá pegando por essa apta base aqui, que é o, na verdade, é o repositório do dos dados, né? Eh, acho que talvez o Evandro e o Alif consigam explicar melhor, mas esse aqui, por exemplo, ele começou a partir de um fuiform, né?

**Evandro Chimatti de Camargo:** Uhum. Provavelmente Oi, Cláudio, tudo bem? Como é que você

**Daniel Gonçalves:** É,

**Evandro Chimatti de Camargo:** tá?

**Daniel Gonçalves:** aí depois a gente vai coletando outras. Na verdade, esse cara aqui só usou

**Aurelio Saraiva:** Mas é o outra dúvida,

**Daniel Gonçalves:** FOR.

**Aurelio Saraiva:** o Free Form é é comando enviado diretamente pelo usuário ou poderia ser um

**Evandro Chimatti de Camargo:** Informe

**Aurelio Saraiva:** plugin que tem algum que starta as coisas automaticamente no no na sessão,

**Evandro Chimatti de Camargo:** a qualquer coisa que não é do

  
  

### **00:41:29**

  

**Aurelio Saraiva:** qualquer coisa que não é do Hness.

**Evandro Chimatti de Camargo:** Harness.

**Aurelio Saraiva:** Então eu poderia ser um plugin aleatório aí que eu esteja configurado no meu ambiente e ele tá carregando coisa na

**Evandro Chimatti de Camargo:** Sim.

**Aurelio Saraiva:** sessão,

**Evandro Chimatti de Camargo:** tipo aquele seu eh agent architect lá, qualquer coisa você rodar com ele vai aparecer freeform paraa

**Aurelio Saraiva:** tá? Não, não,

**Evandro Chimatti de Camargo:** gente.

**Aurelio Saraiva:** não é ele, mas eu tenho o o Oca,

**Evandro Chimatti de Camargo:** Hum.

**Aurelio Saraiva:** né,

**Daniel Gonçalves:** Ne.

**Aurelio Saraiva:** que é o Open Git Control, por exemplo. E tem outro da Gente, que eh só o fato de eu abrir a sessão, ele carrega contexto automaticamente do repositório sem que eu digite uma linha de comando.

**Evandro Chimatti de Camargo:** Tá. Se isso entra como é,

**Aurelio Saraiva:** Free, entra como comando freeform,

**Evandro Chimatti de Camargo:** se ele entra como to usage ou ou uma mensagem enviada direto pro modelo, sim. Se ele roda como Hulk,

**Aurelio Saraiva:** tá? Não, tô tô questionando só para ver,

  
  

### **00:42:22**

  

**Evandro Chimatti de Camargo:** não.

**Aurelio Saraiva:** né? Porque a gente pode ter muita gente com muitos plugins diferente que pode est inchando às vezes o começo aí,

**Evandro Chimatti de Camargo:** Sim.

**Aurelio Saraiva:** né?

**Evandro Chimatti de Camargo:** É,

**Manoel Jose De Freitas Neto:** Mas eu acho

**Evandro Chimatti de Camargo:** mas assim, a ideia mesmo tira, ele tira ali o antes e o depois dos tokens, né? Tipo, antes do comando tava em quanto contexto, depois do comando tava tanto. Não dá para tirar um delta ali, um aproximado mesmo comição,

**Aurelio Saraiva:** Mhm.

**Evandro Chimatti de Camargo:** entendeu?

**Manoel Jose De Freitas Neto:** Mas ô Evandro, e quando, por exemplo, eu faço um barra spike, o do Harness, né, e depois eu mando corretivas pro barro spike, ele atua como freeform ou ele atua

**Evandro Chimatti de Camargo:** Ele pode até entrar como freeform,

**Manoel Jose De Freitas Neto:** Vamos.

**Evandro Chimatti de Camargo:** mas a gente tem uma uma linha de do tempo ali, né? Então eu sei que tu começou com barra spike, teu contexto tava, sei lá, em 100K. Aí daquele ponto até o freeform você rodou,

  
  

### **00:43:15**

  

**Manoel Jose De Freitas Neto:** Так.

**Evandro Chimatti de Camargo:** sei lá, 80.000, 200.000 tokens. Então eu posso tanto desconsiderar aquele Freeform quanto considerar ele. Então, mas no geral ele costuma contar da tarefa de ponta a ponta. Então imagina assim, você rodou um barra spike do barra spike até ele terminar o fluxo do barra spike, independente de você mandar uma mensagem ou duas no meio, eu em teoria estaria considerando tudo aquilo como

**Manoel Jose De Freitas Neto:** que é como é exatamente essa sessão aí que o Dan tá mostrando.

**Evandro Chimatti de Camargo:** spike.

**Manoel Jose De Freitas Neto:** Ele começou com barra command tesque, mas lá no lá embaixo tava um freeform ali.

**Evandro Chimatti de Camargo:** Sim.

**Manoel Jose De Freitas Neto:** Terminou ele e ainda tá ativa essa sessão, né?

**Evandro Chimatti de Camargo:** É porque em teoria enquanto aquela sessão do CL tiver aberta,

**Manoel Jose De Freitas Neto:** Tá.

**Evandro Chimatti de Camargo:** conectada com alguma coisa, ele

**Manoel Jose De Freitas Neto:** Uhum.

**Evandro Chimatti de Camargo:** vai,

**Daniel Gonçalves:** É, esse aqui é um exemplo bom, né? Tipo, o cara executou o tesque, aí parou aqui.

  
  

### **00:44:14**

  

**Daniel Gonçalves:** Aí depois ele executou o tesque de novo, parou aqui. Aí

**Evandro Chimatti de Camargo:** na verdade, ó, é subagent stop. Então assim, o segment, o cara executou o comando, o subagent foi um agente do da sessão que terminou a tarefa.

**Daniel Gonçalves:** executiv

**Evandro Chimatti de Camargo:** Aí o segment foi um segundo comando emitido pelo agente da sessão. Não necessariamente o usuário digitou de novo, tá? Aí ele gerou uma outra um outro subagente. Esse subagente processou lá, deu um outro stop. Então, cada segment é uma mensagem dentro da sessão, não necessariamente uma mensagem do usuário, porque independente se é do usuário ou não, gerou consumo de token, alterou o contexto, ele vai entrar com um segment, que é uma continuação da conversa.

**Manoel Jose De Freitas Neto:** ไป

**Aurelio Saraiva:** Então, dá para saber 39 foi digitado pelo cliente ou se foi o agente que fez um

**Evandro Chimatti de Camargo:** É, ainda não eu não não pensei em diferenciar isso a propó a princípio,

**Aurelio Saraiva:** comando?

**Evandro Chimatti de Camargo:** porque inicialmente a proposta do plugin era, cara, a gente não tem noção de quanto a pessoa tá consumindo token com o plugin e sem, né?

  
  

### **00:45:15**

  

**Evandro Chimatti de Camargo:** Então a ideia era estabas line de quantos tokens mais ou menos consome uma spike,

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** quantos tokens consome um um barratesque na média para daí falar: "Ah, não, mas eu tô fazendo sem o sem o hardness, sem o plugin e tô percebendo que eu tô gastando menos token." Fala: "Beleza, quanto?" "Ah, meu contexto tá em 200.000, tá bom?" Então eu sei que, sei lá, o Tesque roda 150.000 tokens, então tá consumindo mais ou menos do que o seu baseline. É pra gente ter uma noção, porque não tinha um jeito de saber isso no

**Aurelio Saraiva:** Uhum.

**Evandro Chimatti de Camargo:** momento.

**Aurelio Saraiva:** A gente sabe o usuário aí. Não dá para não dá para saber o

**Evandro Chimatti de Camargo:** Ah,

**Aurelio Saraiva:** usuário,

**Evandro Chimatti de Camargo:** até dá, mas a ideia não era puxar o nome de ninguém, era só puxar um baseline número mesmo.

**Aurelio Saraiva:** não? Porque eh eu acho que é interessante a gente saber quem são os usuários, tá?

  
  

### **00:46:03**

  

**Aurelio Saraiva:** Porque se a gente quiser fazer alguma pesquisa, cara, eh por que que você começou com free eh,

**Manoel Jose De Freitas Neto:** uma pesquisa mais direcionada, né? M.

**Aurelio Saraiva:** sabe? Eh, explica o que que o que que você tem instalado na sua máquina aí, sabe? O que que qual que é o teu processo? conta um pouco pra gente, sabe? Eh, não de ficar ali querendo fazer eh verificação na pessoa, né? Mas entender o modelo de uso da pessoa, né?

**Evandro Chimatti de Camargo:** Justo. É que realmente nesse momento eu não pensei em trazer nome de ninguém. até de tem um outro link, o negócio do feedback lá, que era para tentar reduzir a fricção da pessoa ter que responder uma pesquisa, ela responder ali no próprio terminal dentro do cloud code que que ela achou, que como é que foi a experiência dela e coisa e tal,

**Aurelio Saraiva:** Ah, legal. No,

**Evandro Chimatti de Camargo:** que aí vai

**Aurelio Saraiva:** no, no. Legal. Legal,

**Evandro Chimatti de Camargo:** pro

  
  

### **00:46:50**

  

**Aurelio Saraiva:** legal.

**Daniel Gonçalves:** Esse comando aqui, por exemplo, também é nosso, né? Super

**Evandro Chimatti de Camargo:** É essa super provavelmente é

**Daniel Gonçalves:** powers.

**Manoel Jose De Freitas Neto:** É, podia ser eu também, cara. Tu é doido. Eu gosto para caramba. Eu não uso mais ele, eu uso

**Daniel Gonçalves:** Boa. É, eu acho que assim, além dos eh dos insites que a gente pode coletar a partir do dos dados que já tem, eu acho que tem oportunidade pra gente instrumentar melhor os dados do token Meeter. aqui também a gente às vezes tá faltando informação X, Y, Z que a gente poderia começar a capturar e afins. Isso que eu acho que eh tem oportunidades aqui, mas já é um bom proxy também pra gente entender certos comportamentos e a gente aprorado ali. Eh, aí, Evandro, eu tô na dúvida do do Ti,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** eh, que até o Ale comentou algumas oportunidades ali, tipo, na sexta,

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** né? Yeah. eh do experimento ali que rodou a gente tem que eu acho que essa semana a gente poderia trabalhar em evoluções dele, né, tipo das frentes. a tipo, talvez a gente criar algumas atividades aqui para isso, eh, pra gente tentar perseguir de colocar isso rodando de alguma forma ali com já tá rodando, né, na verdade, mas de experimentar ali o fluxo autônomo com alguém e tal.

  
  

### **00:48:33**

  

**Daniel Gonçalves:** Eh, só que eu tô na não tô com tanta visibilidade de quais atividades que a gente deveria fazer, sabe? Que que a gente deveria focar nessa

**Evandro Chimatti de Camargo:** Cara,

**Daniel Gonçalves:** frente?

**Evandro Chimatti de Camargo:** eu tô dentro do contexto do XI agora, eu tô focando em eh um backend de memória pro agente de revisão, pra gente poder sair desse loop de o cara. Primeiro já tem um algo rudimentário a nível de PR que é assim, você vai lá e tá documentado isso, mas a gente precisa ensinar o usuário a usar. Ah, o X foi lá e achou 10, né? 10 problemas na MPR. Aí você vai lá, responde o Xi, marca como resolvido. Em teoria, aquilo que você já tratou dentro da PR, ele vai usar como prompt negativo para não reincidir a mesma o mesmo problema de novo. Lá, olha, eu achei o mesmo problema, ó. Problema 10 problemas de novo, sendo que você falou que oito não vão ser arrumados, então em teoria já vai conseguir refinar dentro da PR. Mas no momento que você sai da PR de um merge, por exemplo, acabou ali o contexto.

  
  

### **00:49:38**

  

**Evandro Chimatti de Camargo:** Você abriu uma outra PR na corn base lá e tava tocando mesmas linhas ou foi corrigir um bug, a chance dele reclamar da mesma coisa é muito alta, porque, né, afinal de contas, ele não tem memória persistente ainda. Então o que eu tava fazendo agora era um um backend de memória pro Chi para ele conseguir fazer a busca contextual de coisas que ele aprendeu na PR, coisas que a gente pode ensinar ele através de uma PR, eh ensinamentos a nível de repo, eh PR que foram mergeadas passam a ser um conhecimento de memória de rep eh de de PR, passam para repo, instruções de organização como um todo e fazer tudo isso aí se amarrar para dar um pouco mais de contexto pra gente, para dar uma uma review mais assertiva. E que nem o Manu falou, tem algumas coisas que ele pega e fala: "p\*\*\*\*, isso aqui foi super f\*\*\*". Ah, isso aqui foi uma bosta. Tipo, inútil, gastou, gastou token à toa e eu perdi meu tempo lendo, revisando e pensando nisso aqui. Então, com uma ideia tornar essa review mais assertiva, não tem como fazer isso sem ter um backend de memória, que hoje não existe.

  
  

### **00:50:38**

  

**Evandro Chimatti de Camargo:** É o que eu tô fazendo agora. Uma vez a review funcionando que já tá os modelos tunado,

**Daniel Gonçalves:** Mm.

**Evandro Chimatti de Camargo:** as instrução bem feita, o o modelo de review que a gente tem dois baselines, uma é uma passagem simples e um é uma passagem com duas verificações que custa aí de 30 a 50% mais tokens, né, em custo geral, Mas algo mais crítico, para algo mais importante, para algo mais complexo, vale a pena.

**Daniel Gonçalves:** M.

**Evandro Chimatti de Camargo:** E aí o backend de memória pra gente conseguir fazer treinamento, treinamento não, né? Refino do resultado das reviews. Aí eu acho que a gente tem um produto minimamente viável para falar: "Olha, melhor que isso só se a gente for lá e ajustar no bit, entendeu?

**Daniel Gonçalves:** Uhum. Na boa. Acho que tem um roadmap aí interessante para essa frente.

**Aleff Alves Porto:** Ô Evandro, eu tenho uma dúvida só do custo, que é as terras todas que eu mandei esbarrou no

**Aurelio Saraiva:** Vir

**Evandro Chimatti de Camargo:** Então, depende do tamanho da coisa,

**Aleff Alves Porto:** custo.

**Evandro Chimatti de Camargo:** né?

  
  

### **00:51:40**

  

**Evandro Chimatti de Camargo:** Porque assim, eh, para dar um exemplo, o bot tinha feito, ele tinha colocado um budget de $20 por execução. O nível,

**Aleff Alves Porto:** Так.

**Evandro Chimatti de Camargo:** o máximo de organização eu deixei em $, só que algumas alguns repos, eu fui lá e coloquei o o limite menor, tipo 6,

**Aleff Alves Porto:** Угуm.

**Evandro Chimatti de Camargo:** 8, 5, porque cada vez que ele executar na PR, ele vai ele vai ter aquele teto para gastar. Então, para não acontecer igual aquela PE que tu tava lá de eh não lembro se foi 20.000, se foi 80.000 alterações lá, que literalmente estourou o gasto porque o bagulho tava fazendo cada arquivo e aí 122 arquivo explodiu. Eh, p\*\*\*\*, eu preciso aumentar o budget. Beleza, você consegue abrir um chip. M lá na base do repositório e colocar o budget mais alto, mas ele não vai conseguir estourar o teto da org. Fala: "Pô, preciso aumentar o teto da org, eu vou lá, ó, coloco $, por exemplo, você faz o review. Só que eu tô colocando um limite justamente para nesse primeiro momento a gente ter uma ideia de quanto tá gastando,

  
  

### **00:52:42**

  

**Evandro Chimatti de Camargo:** de quanto tu vai est consumindo, de onde isso quebra, eh quando uma PR é grande demais,

**Daniel Gonçalves:** Так.

**Evandro Chimatti de Camargo:** se vai valer a pena a gente fazer stack de piars, dividir isso em várias PRs ou se a gente vai querer rodar um up de du horas de review, não sei, não tenho resposta para esse problema ainda,

**Aleff Alves Porto:** Show.

**Evandro Chimatti de Camargo:** mas o o custo em TVDR é ajustável.

**Aurelio Saraiva:** Ó, ô, Evandro, eh, talvez vha a pena, né, é a gente usar a classificação de tamanho do PR do por request analyzer, tá? Eh, e ele tem uma classificação lógica que são perras muito grandes,

**Evandro Chimatti de Camargo:** อื

**Aurelio Saraiva:** tá? Na minha opinião, tá? Per muito grande, a gente não deveria delegar para uma para uma um review automatizado, tá? Tem a gente tem que delegar, cara, a gente tá falando de rescrever 80 arquivos,

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** 100 arquivos, cara, cara, isso é inadmissível assim, sabe? Isso isso é um é um PR de refectory muito grande que eu preciso de de um olhar muito mais crítico.

  
  

### **00:53:42**

  

**Aurelio Saraiva:** Então eu preciso de um ano revisando isso, tá? Eh, então a gente talvez a gente tenha que criar um baseline. Cara, o que que a gente quer quer revisar, cara? Eh, eu quero que d vazão nos PR que são pequenos, são muito caros. muito PR pequeno até X tamanho de de arquivo,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** alterações, cara. Beleza, a gente, né, revisando, cara, PR muito grande que eu tô reescrevendo uma aplicação, reescrevendo um módulo inteiro, eh, talvez eu não deveria mandar para um COD review, porque aí esbarra nesse processo aí, cara. Colocar 80 arquivos no contexto e de fazer review, eh, dependendo do prompt que eu tô usando code review, ele nem ele vai conseguir fazer um code review decente, tá? Então, talvez a gente tem que estruturar.

**Evandro Chimatti de Camargo:** Ou pelo menos não automático, tipo,

**Daniel Gonçalves:** อ

**Aurelio Saraiva:** Oi.

**Evandro Chimatti de Camargo:** ou pelo menos não colocar automático, né? Deixa ali parado.

**Aurelio Saraiva:** É, ou não, ou não ter automático,

**Evandro Chimatti de Camargo:** Se a pessoa quisar é justo.

  
  

### **00:54:33**

  

**Aurelio Saraiva:** sabe? Tá.

**Evandro Chimatti de Camargo:** Boa ideia. Não tinha pensado

**Aurelio Saraiva:** Eh, outra coisa que eu ia comentar,

**Evandro Chimatti de Camargo:** nisso.

**Aurelio Saraiva:** eh, no code review ali que ele faz, ele pega todo o contexto da isa do do gira para fazer o review.

**Evandro Chimatti de Camargo:** Hum. As do Gira. Não, ainda

**Aurelio Saraiva:** Tá, esse é um ponto que é é bem interessante a gente ter isso, tá? Tá, por exemplo,

**Evandro Chimatti de Camargo:** não.

**Aurelio Saraiva:** no no code review que eu tava fazendo um agente autônomo ali, tá? Ele tava, ele recebia no contexto do o PR, toda a alteração do DIF, toda a descrição do P request e toda a e todo o spike

**Daniel Gonçalves:** Да.

**Aurelio Saraiva:** do na da ISO, né, que originou aquela aquela alteração, né,

**Evandro Chimatti de Camargo:** Mhm.

**Aurelio Saraiva:** e além de revisar as alterações, ele garantia que as alterações elas eram compatíveis com o que tinha sido solicitado inicialmente, né? Talvez numo agora que eu tenho um ano fazendo revil, né?

  
  

### **00:55:34**

  

**Aurelio Saraiva:** Talvez só o modelo de revisar código eu resolva, tá? Mas se eu quero ir para modelo de autônomo, tá? Eu preciso garantir que o PR esteja respeitando o que foi pedido inicialmente na ISA, tá? Porque eu num projeto autônomo ali, eu tive vários cenários, tá? Onde o agente modificou coisas aleatórias, tá? que não tinha nada a ver com a com o que eu pedi na ISO,

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** por exemplo, né? Então assim, ele vai aprovar, OK? Né? O código tá bonito, tá mandando. É o que eu pedi na ISO? Não, não é o que tô pedindo

**Evandro Chimatti de Camargo:** Entendi. Uma boa. Duas coisas, o tamanho da PR e o e o contexto da

**Aurelio Saraiva:** a

**Evandro Chimatti de Camargo:** Richa.

**Manoel Jose De Freitas Neto:** Tem uma parada também que eu comecei a fazer quando eu criei um PR de review,

**Daniel Gonçalves:** อ

**Manoel Jose De Freitas Neto:** que é um uma skill de review que era mandar mandar mensagem no SL pra pessoa.

  
  

### **00:56:35**

  

**Manoel Jose De Freitas Neto:** Acho que mandar mensagem leque aqui nesse caso não necessariamente precisa, mas é de fato fazer o fazer o agente e perguntar pro pro para quem fez o PR e porquê daquilo, sabe? Isso eu vi que evitou muita coisa de ele pegou muito ele pegou coisas legais que o a pessoa podia ter feito de um jeito e ele fez de outro. Muita coisa foi de foi feita por Iá, que que disso, né? E aí o os autores do WP que eu revisei desse jeito falavam que tipo, pô, isso aqui faz sentido, isso daqui é por conta de tal coisa e isso daqui é por conta de tal coisa. Então, pegava muitas vezes pegou um drift forte ali de ah, isso daqui eu escolhi desse jeito por conta que o per conta que a cod base tava dessa forma. Aí foi por isso que eu escolhi, sabe? Não necessariamente eu falo pra gente mandar mensagem no Slack. Eu mandei mensagem no SL porque, p\*\*\*\*, gosto, gosto muito de usar o Slik, mas aí e aí eu fazia um loop dele ficar ficar escutando as mensagens a cada tanto tempo e tal,

**Daniel Gonçalves:** Ja.

**Manoel Jose De Freitas Neto:** mas eu acho que seria interessante a gente fazer isso também, não questionar aí fica não sendo uma análise muito estática, sabe?

  
  

### **00:57:59**

  

**Manoel Jose De Freitas Neto:** Fica mesmo, pô, por que que você fez isso, cara?

**Daniel Gonçalves:** Mas aí o comentário do PR já não é para esse

**Manoel Jose De Freitas Neto:** É no no comentário do PR mesmo.

**Daniel Gonçalves:** cara.

**Manoel Jose De Freitas Neto:** Exato.

**Daniel Gonçalves:** É, só que aí eu fico na dúvida, tipo, beleza, por que que você fez dessa forma e a gente vai deixar passar ou não vai deixar?

**Manoel Jose De Freitas Neto:** Não, no caso, no caso seria seria indo na ideia que o Evandro tá fazendo de, tipo, ele continua, ele ter a memória disso, sabe? Porque como ele vai, como ele respondeu aquilo, ele vai ter a memória de que ele ele respondeu aquilo, ele ele aprendeu daquele jeito e aí ele vai ter um entendimento melhor, tira menos isso faz com que o agente alucine menos, sabe?

**Daniel Gonçalves:** Entendi.

**Manoel Jose De Freitas Neto:** que se ele tiver numa se ele tiver em dúvida num em alguma determinada situação,

**Daniel Gonçalves:** Так.

**Manoel Jose De Freitas Neto:** ele ele não precisa escolher o que é que ele quer fazer.

**Daniel Gonçalves:** Eh, Orel, aproveitar que você tá aqui rapidão. Eh, no início da plan aqui, a gente tava trocando uma ideia,

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** acho que eu tinha falado com isso contigo no numa syc.

  
  

### **00:59:43**

  

**Daniel Gonçalves:** Eh, o fluxo de desenvolvimento com Harness hoje,

**Aurelio Saraiva:** Угуm.

**Daniel Gonçalves:** se a gente considera a partir de maio, né, quando a adoção ela tava a maioria já, eh,

**Evandro Chimatti de Camargo:** Yeah.

**Daniel Gonçalves:** os pers do tipo bug, o kind bug, né, eles têm crescido, não é catastroficamente, mas tá um volume considerável. Eh, a gente olhou aqui, tipo, até temos alguns exemplos ali, tipo, da de perras, de outros times, que é a conforme a tipo às vezes o card do giro, ele não é do tipo bug, ele é tipo uma tesque, uma história e afins. Aí conforme a gente vai implementando,

**Aurelio Saraiva:** Угуm.

**Daniel Gonçalves:** eh, usando o harness ali, parece que dependendo de como o PR é escrito, né, tipo a a descrição, o título ali, o por request analyzer às vezes categoriza lá dentro do uma label do tipo bug. Eh, e a e às vezes aquele card não necessariamente era de um bug, sabe? Tipo, às vezes é corrigir alguma coisa, tipo, eh, ajustar não sei o quê, tipo, às vezes pode dar a impressão de que é um bug, mas na verdade foi um card de evolução, por exemplo, sabe? Eh, talvez a gente,

**Aurelio Saraiva:** No.

  
  

### **01:01:07**

  

**Daniel Gonçalves:** não sei se a factory aqui a gente poderia ter algum solicitar algum perd, alguma alteração para pro request analyzer, pra gente corrigir alguns pontos desses, sabe?

**Aurelio Saraiva:** Tá? Eh, eu acho que a o problema tá mais do Harness, tá Daniel, do que no por Request Analy. O P request analyze, ele faz uma análise é determinística, tá? Que é pelo título do PR. Se o PR começar com bug,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** hot fix ou fix, ele é classificado como bug, tá? Então, eh, quem quem cria essa mensagem de do por request? O Harness. Então, eh eh talvez o Harnes deveria,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** eh, ter alguma algumas estruturas ali. Olha, se é ajuste de texto, por exemplo,

**Evandro Chimatti de Camargo:** อ

**Aurelio Saraiva:** cara, isso não é ajuste, não é um fix, isso talvez seja uma tarefa um tchau, sabe? E e classificar corretamente qual que é a semântica do do PR que tá sendo criado, tá? no question ele ele é ele é determinístico, tá?

**Daniel Gonçalves:** Uhum. Você tinha até mandado aqui, né, Ale, no chat aqui o um ponto, né?

  
  

### **01:02:21**

  

**Aleff Alves Porto:** Sim, foi isso mesmo. Eh, que o PRA lá, ele olha o título lá do do PR aberto. Eu fiz meio que uma análise também do Harness do nosso plugin de dos PRs que foram abertos, mas não é ele o causador. Mas o que eu acredito que seja isso mesmo,

**Daniel Gonçalves:** อ

**Aleff Alves Porto:** mesmo o Cloud, tipo, ah, eu tô fazendo uma tarefa aqui e ele vai abrir o PR, ele por si só, ele vai abrir como fix. Mas eu tô falando dizer

**Daniel Gonçalves:** Mas a gente teria alguma ação aqui para coibir isso do Cláudio definir como um un fix.

**Aleff Alves Porto:** Pelo que eu vi hoje, eh, meio que era 16% lá dos ferres abertos era com o agente do do plugin. Então, talvez a gente pudesse pôr alguma instrução a nível de organização, né? criar tipo um template para validar a descrição que tá sendo enviada. H, mas eu não sei se isso é é possível ali dentro do cloud

**Aurelio Saraiva:** Mas, ôi,

**Aleff Alves Porto:** mesmo.

**Aurelio Saraiva:** eh, se o se eu tô trabalhando com uma uma eixa do gira, tá? Aí, a do gira, ela tá classificada corretamente, de certa forma.

  
  

### **01:03:44**

  

**Aurelio Saraiva:** Então,

**Aleff Alves Porto:** Sim.

**Aurelio Saraiva:** eh, talvez a gente tenha que colocar umas instruções na hora do cloud abrir o o PR, tá? que assim, se eu tô trabalhando com uma uma do gira, a preferência é o tipo do gira e não uma inferência pelo pelo que ele acabou de de executar,

**Aleff Alves Porto:** Acho válido meio que fazer um

**Aurelio Saraiva:** sabe? Eu acho que pode tentar fazer um processo com isso aí, sabe? Porque assim, quando eu não tenho is do gira, cara, não tinha o que fazer. O cloud ele vai tentar inferir o que que foi feito ali, tá? Agora, se eu tenho uma do gira, teoricamente eu conseguiria colocar uma instrução de, olha, a preferência é o iso type do do gir.

**Manoel Jose De Freitas Neto:** Mas daria também para fazer o CL perguntar se não tem do giro, perguntar se aquele é um bug ou um bot, por exemplo, porque ele vai ter que perguntar se é emergal ou qualquer coisa do tipo também. M.

**Aurelio Saraiva:** Sim.

**Daniel Gonçalves:** Isso já tem no grill,

**Aleff Alves Porto:** válido.

**Daniel Gonçalves:** Alef, ou é o grill?

  
  

### **01:04:54**

  

**Daniel Gonçalves:** Não, não pergunta essas coisas. O grill já é acho que

**Aleff Alves Porto:** Não, viu?

**Daniel Gonçalves:** não.

**Aleff Alves Porto:** É meio que para refinamento da execução.

**Daniel Gonçalves:** Humum. Acho que é outro contexto mesmo.

**Aleff Alves Porto:** Deixa eu ver se conta. Mariada. Mas assim,

**Manoel Jose De Freitas Neto:** Oh, mas aí é

**Aleff Alves Porto:** o meu o meu o meu ponto seria que não seria o plugin, tá? Então, talvez teria que ter um um nível ali de organização mesmo, que nem a gente coloca as trailers no no nos comites, tem uma instrução ali para quem usa cloud ainda.

**Manoel Jose De Freitas Neto:** Ô, mas já fiquei um negócio, fiquei colocado ali, ó. C de bug inclui bugs em desenvolvimento. Não apenas falha em produção. Mas fala de produção não necessariamente é um bug.

**Aleff Alves Porto:** Ha.

**Daniel Gonçalves:** É, fal em produção aqui, é porque o CFR, né, ele deveria ser só revertins ali que Па.

**Evandro Chimatti de Camargo:** Yeah.

**Daniel Gonçalves:** subiu uma coisa, deu pau, tive que voltar pro para pro antigo ali. Eh, hoje em dia eu acho que o request analy ele já tem essa categoria, né, de revert.

  
  

### **01:06:11**

  

**Daniel Gonçalves:** Na época desse esse dash foi criado, não tinha, inclusive eu tenho que ajustar aqui. Eh, aí, tipo, tem esse erro aí do conceito,

**Aleff Alves Porto:** Deu para chupar.

**Daniel Gonçalves:** sabe?

**Aleff Alves Porto:** Ai meu Deus.

**Manoel Jose De Freitas Neto:** Ah, fechou.

**Daniel Gonçalves:** Aí eu queria ver com vocês, então, porque tipo a gente tem, na verdade, eu fiquei até um pouco não preocupado, mas tipo 16% dos PRs são via o nosso harness, será que a gente teria oportunidade para, tipo, por que que a galera tá optando por por ir pro outro lado e não pelo nosso estrateg kit, sabe? Acho que eu não tenho essa resposta aqui,

**Aleff Alves Porto:** Tá chinha,

**Daniel Gonçalves:** tipo,

**Aleff Alves Porto:** ó.

**Daniel Gonçalves:** é mais eh pensar em como que a gente poderia melhorar essa adoção. Mas acho que no máxia estudo essa semana para entender isso.

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** Mas assim, se 16% dos PR são não, mas assim, a execução da tarefa automaticamente já abre um PR, não é? Então, se eu tenho 16% ali de abertura de BR só com Harne, teoricamente eu só tenho 16 16% das pessoas usando Harnens. É

  
  

### **01:07:41**

  

**Aleff Alves Porto:** É basicamente. E tem um ponto que é que a gente tem um comando lá de de abertura de

**Aurelio Saraiva:** isso.

**Aleff Alves Porto:** PR. Eu posso também usar o cloud e querer só abrir o PR pelo pelo plugin

**Evandro Chimatti de Camargo:** M.

**Aleff Alves Porto:** também.

**Daniel Gonçalves:** É, mas esses 16% você tá falando som os dois os dois

**Aleff Alves Porto:** Os dois caminhos.

**Daniel Gonçalves:** caminhos.

**Aleff Alves Porto:** É porque ele olha a abertura, ele olhou a abertura pelo agente de abertura de PR.

**Daniel Gonçalves:** Entendi.

**Aurelio Saraiva:** Tá. Ô,

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** tal, eh, faz o seguinte, ô falei, eh, vê se a gente consegue colocar talvez uma um label no PR. Toda vez que a gente usa o hardness, não sei se a gente já tá fazendo isso, tá? Eh, toda vez que o o harness abrir um PR e colocar uma liv específica do hardness, tem como fazer isso?

**Aleff Alves Porto:** O que a gente faz hoje é a A gente, quer ver, eu posso compartilhar aqui? A gente plota no PR qual comando abriu o PR e qual versão do comando, mas está na descrição.

**Aurelio Saraiva:** tá na descrição, tá?

  
  

### **01:08:51**

  

**Aleff Alves Porto:** Mas a gente,

**Aurelio Saraiva:** Ô, tá legal.

**Aleff Alves Porto:** desculpa.

**Aurelio Saraiva:** Não, não, tranquilo. Só rapidinho. Ô, Daniel,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** eh,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** a gente tem a descrição no por request analiz nos eventos, tá? Você talvez consiga pegar esse padrão de texto aí, essas informações, tá? e gerar um gráfico de quantos por centos dos pés estão sendo abertos somente com hardness. Então, e quando estão sendo aberto por fora, porque a gente precisa entender porque que a pessoa criou o perra por fora.

**Aleff Alves Porto:** Boa.

**Daniel Gonçalves:** É para melhorar essa doção, né? Porque inicialmente o starter kit ele não era obrigatório, né, da galera usar, mas eu acho que não deve continuar obrigatório. Mas tipo, me parece que a nossa solução é melhor do que usar freestyle ali, igual que a galera tá usando, até em questão de token, em questão de padronização. Então, mas a gente entender porque a galera tá indo por outro caminho se for essa maioria.

**Aurelio Saraiva:** É, talvez entender. Por exemplo, eu eu sou um que eh eu tenho meu comando próprio aqui para abrir PR, tá?

  
  

### **01:10:03**

  

**Aurelio Saraiva:** Mas tá assim, pode ser que outras pessoas também tenham, mas quando eu abro via, né, ele cria o PR via harness, só que quando eu tô trabalhando por fora do do harness, né, eu uso o meu próprio comando de abrir por request, né? Então, eh, eu acho que tem essas estatísticas aí para entender como é que a galera tá usando, né, para ver se elas estão com comando próprios também, né, eh, como é que tá o uso delas, né?

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** formulário. Pedi um pedi pro pessoal fazer escrever no formulário. Não, não, pessoal não escreve, né? Não, não responde, né?

**Daniel Gonçalves:** A doção normalmente não é muito alta. Pode ser menos que 16%,

**Aurelio Saraiva:** No.

**Daniel Gonçalves:** talvez.

**Manoel Jose De Freitas Neto:** Careza

**Daniel Gonçalves:** Mas, ó, então paraa semana acho que tem evolução no que eu toda hora eu tô errando como é que pronuncia, eu acho o produto, mas eh tem esses pontos, eu acho que tem um lado aí que a gente pode olhar, Alef, que é esse ponto das

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** eh que a gente comentou aqui, né?

  
  

### **01:11:23**

  

**Daniel Gonçalves:** tipo, acho que do tipo aqui do da Ixo e afins. Eh, aí, mano, eu tô na dúvida. É, na verdade, eu acho que assim, dado alguns contextos, acho que é o primeiro momento que você tá tendo mais contato aqui, né, com a factory, eu a gente tá bem nesse lado propositivo mesmo, né? Então, tipo, explorar, tentar entender onde que a gente ter oportunidades e aprimorar, sabe? Então, olhando para essas questões de velocidade, qualidade, adoção e a aposta de fluxo autônomo ali, acho que é mais a gente entender onde que a gente pode atacar, sabe?

**Manoel Jose De Freitas Neto:** Ô, tem uma coisa que eu eu fiquei de falar para vocês hoje que é o o design system lá.

**Evandro Chimatti de Camargo:** M.

**Manoel Jose De Freitas Neto:** Eu tive uma conversa na sexta-feira com a Carol e o as duas Carols lá, elas estão querendo fazer a evolução do design system. Eh, tá tudo atrelado ali ao tim design, tem muita e ele é totalmente feito por Iar, né? Tem alguma algum direcionamento de como fica isso daí? Se traz para cá, se tem ou se fica em design, sei lá, velho, porque já tem muita gente utilizando ainda, tem algumas, não tá nem na tá na Vzer o sistema lá, ou o design system.

  
  

### **01:13:02**

  

**Manoel Jose De Freitas Neto:** Tem coisa para evoluir lá também.

**Daniel Gonçalves:** É, tipo, não tem um algo cravado,

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** tipo, ah, vai ser assim e não Y ou alguma coisa do tipo. É, é porque mais como tava apenas a gente aqui, né, tipo alif e eu, a gente não tinha como também focar ali nessa etapa de upstream, mas pode ser uma oportunidade pra gente já tentar pelo menos afunilar, né? Tipo, acho que de repente talvez isso até vira o motivo da galera usar mais o harnet também, né? tipo nascer desde o upstream padronizado ali até a a etapa de desenvolvimento mesmo. Eh, essa agenda que você participou, ela é uma, tipo, é uma recorrência, tipo, como que tá o lado deles ali?

**Manoel Jose De Freitas Neto:** Bom, era era para ser recorrente, mas aí como ainda como tá depois do lançamento meio que ficou vai levando até mais meio que ficou não morto, mas do lado de engenharia ficou meio esquecido O Mateus, Mateus Alcova tá tocando ali, tem um pessoal que tá tocando que com para fazer fazer implantação dele em alguma em alguns projetos. Eh, não tá recorrente, mas nem tanto. Então, tipo, mas já tá já tá tendo conversas ali com o Mazuk, com a Carol para para ter a evolução dele.

  
  

### **01:14:38**

  

**Manoel Jose De Freitas Neto:** Tem coisas de para ver métricas de como é que tá sendo ele, tem evoluções naturais do do design system para fazer. Tem algumas pessoas, tem alguns designers que já estão utilizando todo o processo e e é isso, bicho. Mas assim,

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** de organização ainda. Pode ver que ainda tá desorganizado, tá? Tá tá sem tá tá um dono mais de design ali, mas de do lado de engenharia meio que ainda não tem não, tá? Mas eu e o o Alcova acolhendo

**Daniel Gonçalves:** Entendi. É, eu penso que pode ser uma oportunidade da gente conectar aqui com a factory,

**Manoel Jose De Freitas Neto:** bastante.

**Daniel Gonçalves:** sabe? Tipo, como eh você já tem essa proximidade, né? Eu acho que a gente pode entender ali como que a gente conecta com essa com esses pontos que a gente tem discutido aqui.

**Manoel Jose De Freitas Neto:** É, eu imagino que a parte de upstam, eu poderia poderia atacar ali trazer algumas ideias de trazer algumas coisas pra parte de upstream,

**Daniel Gonçalves:** He.

**Manoel Jose De Freitas Neto:** já tava trabalhando nisso ali. E isso daí e o design system vai muito vai muito em linha disso daí, porque tem aquele comando do barra design, né?

  
  

### **01:15:54**

  

**Manoel Jose De Freitas Neto:** E aí eu não sei se o barra design ele a gente evoluiu ele para para usar o design system, então tem a gente precisa precisa entender ainda muita coisa.

**Daniel Gonçalves:** Uhum. Acho que pode ser isso. Então, eh, eu não sei como é que você tá se dividindo aí com os outros contextos,

**Manoel Jose De Freitas Neto:** Что?

**Daniel Gonçalves:** se você já conseguiu fazer o handover ou se vai nascer esse time já essa semana, mas se você conseguir trazer isso, esse ponto pra gente, tipo, tipo um discover mesmo, né? Um spike aqui pra gente entender, acho que pode ser uma boa paraa Factor começar a olhar pro upstream também.

**Manoel Jose De Freitas Neto:** Trago sim. E aí, como é que tá sendo? Eu coloco, crio um épico ali no no no crio.

**Daniel Gonçalves:** Ah, boa. É, eh, aqui é a gente mesmo que tá criando as tesques.

**Manoel Jose De Freitas Neto:** Угуm.

**Daniel Gonçalves:** Eh, idealmente, né, a gente, aquele contrato de tes que a gente criou, eh, eu não sei se você tem usado a products creator, a skill, eh, aí sim pode criar o épico aí, tipo, talvez é crie o épico e uma spike, né, que eu acho que é o estudo que você vai fazer aí partir do spike, eu acho que aí pode ser que criem as histórias e afins, né?

  
  

### **01:17:17**

  

**Daniel Gonçalves:** Então pode ficar à vontade para criar aí

**Manoel Jose De Freitas Neto:** Fechou,

**Daniel Gonçalves:** também.

**Manoel Jose De Freitas Neto:** fechou. Vou, vou, vou, vou entender como é que eu faço e aí eu vou mandando para vocês. A gente tem algum grupo só nosso?

**Daniel Gonçalves:** Boa.

**Manoel Jose De Freitas Neto:** Só só de todo mundo rir.

**Daniel Gonçalves:** Tem tem um canal aqui, inclusive. Auréli, você quer entrar nele também? Eu não sei se que eu tinha te colocar como

**Aurelio Saraiva:** Ah, pode me colocar aí. Acompanhe,

**Daniel Gonçalves:** você tava também acompanhando a as os outros pontos

**Aurelio Saraiva:** tá legal?

**Daniel Gonçalves:** aí.

**Aurelio Saraiva:** Se quiser, eu acho que a gente pode mover as conversas que a gente tem ali, tá? Eu e o eh, eu, você e o Evandro, tá? sobre a gente, eu posso compartilhar também lá para manter também todo mundo na mesma página. Que que você

**Daniel Gonçalves:** Pode ser.

**Aurelio Saraiva:** acha?

**Daniel Gonçalves:** Ótimo. É um canal EI Factory SD. Adicionei vocês

**Aurelio Saraiva:** Tá. Ele é público ou privado? Privado, né?

  
  

### **01:18:14**

  

**Aurelio Saraiva:** Ah,

**Daniel Gonçalves:** privado.

**Aurelio Saraiva:** tá. Não, que aí é evita

**Daniel Gonçalves:** Ah,

**Aurelio Saraiva:** bus.

**Daniel Gonçalves:** com certeza. Beleza. Acho que temos um início aí de semana, né? Acho que ao longo do da semana a gente vai criando mais coisas

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** também.

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** Ô, eh, aquela atualização ali das métricas, ô Daniel, mandando só ali tonto. Eh, quando foi a última vez que foi atualizada? Ah,

**Daniel Gonçalves:** É,

**Aurelio Saraiva:** dia 30, né?

**Daniel Gonçalves:** é, eu atualizei hoje cedo que, quer dizer, o PR subiu cedo, mas foi de sexta passada, né? O snapshot.

**Aurelio Saraiva:** Ah, tá. Não, legal. Tava olhando aqui, né? Deu uma quantidade de peres mergeado pelo bote.

**Daniel Gonçalves:** Ah, acabou que eu não vi. Tá certo. Você viu se tá contabilizado?

**Aurelio Saraiva:** Ah, você tá contabilizado? Não sei. Não faço ideia.

  
  

### **01:19:16**

  

**Aurelio Saraiva:** Só viu o número aí.

**Daniel Gonçalves:** 56 PRs aí no bote.

**Aurelio Saraiva:** É, então

**Manoel Jose De Freitas Neto:** Ó, tem uma última coisa que eu que eu tava vendo e eu tava vendo junto com o pessoal, me parece que o me parece que a gente esqueceu de usar o conflu, né? A gente não usa mais confluo para nada, né? Então uso agora as páginas que o Cláudio que o Cláudio cria, né? Porque e aí eu tô vendo muita gente criando página página na do cloud e a gente tá meio que nunca não tá centralizando ainda no cloud pay, tá?

**Aurelio Saraiva:** Ah,

**Manoel Jose De Freitas Neto:** Tem alguma tem alguma visão disso

**Aurelio Saraiva:** não é o time de FD estava trabalhando uma outra

**Manoel Jose De Freitas Neto:** aí?

**Aurelio Saraiva:** alternativa usando o Google Script e o Google Page, tá? Para fazer com que enviasse diretamente do cloud,

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** tá? Eh, então assim, eles estavam fazendo os testes lá para paraa empresa inteira, tá? para centralizar no ponto único. Eh, o cloud page aí é uma alternativa nossa aqui pra gente compartilhar os HTML de engenharia enquanto não temos solução ainda,

  
  

### **01:20:26**

  

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** tá? Então, mas assim que FDEX tem uma uma solução lá para todo mundo, né? A gente deve migrar essa solução aqui, tudo que tá aqui para lá, tá?

**Manoel Jose De Freitas Neto:** Tá,

**Aurelio Saraiva:** Então assim,

**Manoel Jose De Freitas Neto:** mas aí

**Aurelio Saraiva:** o cloud page não é não é o oficial, tá? Ele é entre nós aqui.

**Manoel Jose De Freitas Neto:** uma

**Aurelio Saraiva:** A gente tá usando pra gente compartilhar, mas depois a gente deve substituir pela por outra solução, tá?

**Manoel Jose De Freitas Neto:** não fechou. Mas é, eu eu tenho,

**Aurelio Saraiva:** Sei se ficou claro.

**Manoel Jose De Freitas Neto:** eu não não ficou,

**Aurelio Saraiva:** Ja.

**Manoel Jose De Freitas Neto:** ficou. Eu vi a eu o eu já vi. Depois eu te mando até uma a Eliva, ela Ela fez uma, ela fez, ela colocou dentro do script uma página que eu fiz para ela lá de leitad timing, de roadmaps, dentro do script do Google também. Aí depois eu te mostro para você ver como é que ficou. Mas tem uma coisa que tá me que eu não sei, velho.

  
  

### **01:21:14**

  

**Manoel Jose De Freitas Neto:** A gente vai adotar, a gente tem adotado as páginas do cloud, mas a gente nunca mais não veja que a gente tá utilizando mais confluência para colocar essas informações, sabe? Aí eu não sei se tem alguma expectativa da gente parar de usar o confluence ou a gente vai falar pro pessoal usar o continuar usando confluence porque fica senão fica muito de compartilhar o compartilhar e atualizarm

**Aurelio Saraiva:** Uhum. Cara, eu não tenho nenhuma não tenho nenhuma visão sobre isso aí, tá? Eh, manter do jeito que tá aí hoje, tá? Eh, eu não acho que a gente vai sair do Confles, tá? Eh, não no curto médio prazo, eh porque tem muita coisa ali, acho que tem uma dependência grande,

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** tá? Eh, o que eu tenho feito em algumas em alguns projetos do Cork, tá, somente, eh, eu falo para ele me conectar com algum workspace específico e sincronizar toda a memória de de estrutura, de tudo que eu tô trabalhando em página do Confluence para ser utilizados e pesquisado por lá também, tá? Eh,

**Manoel Jose De Freitas Neto:** Sì.

**Aurelio Saraiva:** mas isso é o que eu tenho feito, né?

  
  

### **01:22:28**

  

**Aurelio Saraiva:** Mas eu não sei como é que as outras pessoas estão fazendo aí também, tá? M prova o confluência tá deixando de ser canal de publicar documentação.

**Manoel Jose De Freitas Neto:** É, eu já já tenho percebido isso aí, velho. Só que isso aí cria um problema pra gente da se a gente começa a pra gente que isso cria buracos no conhecimento de quem usa o MCP da Atlas, saca? Eh, é um problema assim que não é nada de urgente agora, nem nada do tipo, mas eu acho que seria bom a gente começar a pensar nisso daí,

**Daniel Gonçalves:** É,

**Aurelio Saraiva:** Não,

**Daniel Gonçalves:** eu

**Aurelio Saraiva:** com certeza.

**Manoel Jose De Freitas Neto:** porque é a base de dado principal,

**Aurelio Saraiva:** Eu acho que é

**Daniel Gonçalves:** acho.

**Manoel Jose De Freitas Neto:** né? Hum,

**Aurelio Saraiva:** válido.

**Manoel Jose De Freitas Neto:** desculpa, nós três falamos juntos. M.

**Daniel Gonçalves:** Pois fala aí, Auréli. Acho que eu

**Aurelio Saraiva:** Não, não, eu só confirmei assim, né? Eu acho que a gente só tem que eh pensar em como resolver, tá?

**Daniel Gonçalves:** cortei.

**Aurelio Saraiva:** Mas eh talvez levar para um fórum e a gente discutir, né?

  
  

### **01:23:29**

  

**Aurelio Saraiva:** Mas eh não tem resposta simples também, Manuel.

**Manoel Jose De Freitas Neto:** Eu sei, eu sei. Yeah.

**Daniel Gonçalves:** É, eu acho que a gente como factory, eh, independente se é se é Confuence, se é outra plataforma ali de que armazena documentação e afins, eu acho que no caso das nossas soluções aqui, a gente deve pensar em ser agnóstico, sabe? Tipo, a documentação tá no Confluence, tá no GitHub, tá em alguma outra coisa. Tipo, a gente confere todos esses pontos se a gente conseguir, sabe? que eu vejo novos usando o confluence ainda, tipo as factories ainda criam documentação lá e afins.

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** Aí eu acho que é mais gente entender se o confluence é documentação de negócio, eh, design document ou é tipo, acho que realmente acho que não tem uma uma definição, né?

**Aurelio Saraiva:** então a gente tem uma DR que a gente fala aqui, o Confuno para documentação de negócio e documentação técnica fica no repositório, tá? Eh, tem essa tem essa DR com essa definição aí, né, que é difícil ainda a gente de separa eh é difícil transitar é uma linha cinzenta, o que que é documentação técnica, que que é negócio ainda, tá?

  
  

### **01:24:58**

  

**Aurelio Saraiva:** Eh, só que aí aí a gente tem uma ainda uma terceira uma terceiro ponto aí, né, que a gente tem issues do GitHub e a gente tem diskus também. Isso é uma outra fonte de documentação também, né? Eh, por quê? Porque tá dentro do GitHub, é muito mais fácil dentro do ecossistema do que eu me conectar um confluence da vida, né, que eu vou perder a documentação. Então, eh, não é um problema só da da de A agora, tá? Já é um problema generalizado já. Aí esqueci, a gente tem o Google Docs ainda, tá? Para ajudar o Google Doc aí para ajudar também uma documentação paralela. Acho e ninguém ninguém centraliza o que tá no Google Docs no Conf também.

**Manoel Jose De Freitas Neto:** Só uma coisa legal. Só problema. Só problema bacana.

**Aurelio Saraiva:** É, Manuel, traz um problema que a gente consegue

**Daniel Gonçalves:** Eh,

**Aurelio Saraiva:** resolver.

**Daniel Gonçalves:** boa. Mas beleza, galera. E temos um início aí. Acho que ao longo da semana a gente vai recalculando também a rota aí,

**Aurelio Saraiva:** Fechou. Eu vou lá, gente, almoçar. Tchau.

**Daniel Gonçalves:** pessoal.

**Aleff Alves Porto:** Gente,

**Aurelio Saraiva:** Tchau para vocês.

  
  

### **A transcrição foi encerrada após 01:26:26**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
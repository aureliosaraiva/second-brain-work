# **ð Observações**  

 jul. 21, 2026

## **Daily CJ Tools - Backoffice Platform Squad**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) <tulio.freitas@creditas.com> [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cmI4NWRqbmdxdjgxOWNzOWtxaGZhaXA0cThfMjAyNjA3MjFUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião abordou otimização de fluxos operacionais e autonomia técnica visando aumentar taxas de aprovação de crédito.  
  
**Autonomia técnica e processos**  
Consolidou-se a decisão de manter as regras de negócio internamente na plataforma para garantir independência de parceiros externos. A equipe priorizou a reutilização de componentes de interface existentes para formalização.  
  
**Estratégia operacional e crédito**  
O foco mudou para a resolução direta de casos incertos para elevar a taxa de aprovação atual. Analistas receberão visibilidade centralizada de dados para facilitar a tomada de decisão.  
  
**Ajustes de fluxo e ambiente**  
A equipe revisou a dinâmica de dailies para otimizar o tempo e identificou bloqueios no ambiente de staging causados por alterações na autenticação.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Discutir ambiente: Organizar conversa para avaliar o adiamento da mudanca de autenticacao que afetou o ambiente de homologacao.
  - \[Kauan Takeda\] Confirmar processos: Verificar na sexta feira com a equipe externa se a inclusao de novas tarefas pode ser feita com autonomia.
  - \[Renan, Tati\] Compartilhar design: Enviar o print da nova tarefa operacional para a Erika analisar e fornecer feedback.
  - \[Ronaldo Dias\] Atualizar convite: Incluir a Gabriela no convite da reuniao diaria.

  
  

### **Detalhes**

  - **Desempenho da nova esteira**: Ronaldo Dias reporta que a nova esteira registrou um volume extremamente baixo de apenas dois clientes, levantando dúvidas sobre o funcionamento do processo. A equipe está investigando se há problemas na distribuição ou na esteira antiga, uma vez que o baixo volume pode estar relacionado a pontos anteriores à nova esteira.
  - **Status das tarefas e orquestração**: Naionara Ramos De Maceda concluiu a tarefa de retrospectiva e está resolvendo conflitos para finalizar um pedido de revisão (pull request). Kauan Takeda menciona que há tarefas relacionadas à orquestração no quadro que exigem modificações, as quais serão tratadas posteriormente.
  - **Dependências e autonomia tecnológica**: A equipe discute a necessidade de evitar dependências externas, especificamente em relação à WebIC, para mudanças na categorização. Kauan Takeda explica que o sistema atual, que utiliza o CRM Bridge, realiza um pré-filtro antes de chamar o Zorro para otimizar custos e filtrar eventos desnecessários. O consenso é que as regras de negócio, incluindo aquelas para formalização e crédito, devem residir na plataforma da Creditas para garantir autonomia.
  - **Independência de desenvolvimento**: Kauan Takeda confirma que não há necessidade de envolver terceiros para adicionar novas tarefas, sendo possível realizar essas alterações diretamente no Zorro. Ronaldo Dias orienta a equipe a questionar parceiros externos caso estes tentem concentrar as mudanças, visando manter a autonomia da Creditas.
  - **Tarefas de formalização e orquestração**: Kauan Takeda detalha que as tarefas de orquestração, focadas em contornar pendências do BACEN e resolver áreas de incerteza (grey zones) na política de contratos, foram divididas entre a equipe. A expectativa é concluir essas atividades hoje para permitir a ativação amanhã.
  - **Interface e componentes de frontend**: Kauan Takeda esclarece que não serão criados novos componentes ou abas para a interface da nova tarefa de formalização, optando-se por reutilizar os botões e abas já existentes. O foco da tela será apresentar o resumo da proposta, histórico e documentação.
  - **Visibilidade de dados para analistas**: Ronaldo Dias e Érika Miwa Takahama discutem a importância de os analistas terem acesso a informações cruciais, como o PDF do Crivo e o visualizador de propostas. Érika Miwa Takahama sugere adicionar uma aba de análises dentro de "Decisões Assistidas" para centralizar essas informações, com a devida configuração de permissões para garantir acesso restrito.
  - **Estratégia de Auto Equity e aprovação**: Ronaldo Dias explica que a estratégia atual visa elevar a taxa de aprovação, que hoje é de 17%, tratando casos de "grey zone" (83%) diretamente com a equipe de formalização ou comercial, em vez de recorrer ao fluxo da esteira antiga. O plano inclui expandir o público para B2B e renda instável, além de habilitar a edição de endereços no back-office.
  - **Fluxo de pendências e metas**: A equipe estabelece que, no caso de divergência de unidade federativa (UF), a equipe de formalização deve marcar a pendência, gerando uma tarefa para o comercial contatar o cliente. Ronaldo Dias destaca que, embora o volume de 8 contratos fechados neste mês seja o dobro do mês anterior, o objetivo é intensificar esforços de "war room" para superar esse número.
  - **Estratégia de autoatendimento para clientes**: Discussão sobre a possibilidade de permitir que o próprio cliente resolva pendências, como divergências de UF ou Gravame. Ronaldo Dias pondera que, devido à dificuldade de explicar conceitos complexos como Gravame para clientes, a abordagem atual prioriza a atuação de consultores enquanto a equipe avalia melhor a experiência do usuário.
  - **Organização das reuniões diárias**: Ronaldo Dias propõe consolidar as reuniões diárias (dailies) no encontro de orquestração para otimizar o tempo da equipe. Gabriela Marques será adicionada aos convites das reuniões para garantir o alinhamento de todas as pessoas envolvidas.
  - **Problemas no ambiente de staging**: Ronaldo Dias informa que uma mudança recente na autenticação das aplicações causou falhas no ambiente de staging. O objetivo é discutir o adiamento dessa mudança para permitir um planejamento mais adequado e evitar o bloqueio das atividades da equipe.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=YonBVzNTj57HIBo28WkmDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
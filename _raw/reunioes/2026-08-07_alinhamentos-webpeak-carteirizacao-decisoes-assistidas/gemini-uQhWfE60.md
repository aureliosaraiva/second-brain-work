# **ð Observações**  

 ago. 7, 2026

## **Alinhamentos WebPeak: Carteirização Decisões Assistidas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Mônica De Paula](mailto:monica.depaula@webpeak.com.br) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <tulio.freitas@creditas.com> [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) <marcos.custodio@webpeak.com.br> <thairinck.silva@webpeak.com.br> <max.barros@webpeak.com.br> [~~Natasha Barros~~](mailto:natasha.barros@creditas.com) [~~Ana Brun~~](mailto:ana.brun@creditas.com.br)

Anexos [Alinhamentos WebPeak: Carteirização Decisões Assistidas](https://calendar.google.com/calendar/event?eid=N2Y4YjdpbGJkbGJrMWxnY2VqbjZuZWhoYjJfMjAyNjA4MDdUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?usp=meet_tnfm_calendar) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Recording](https://drive.google.com/file/d/1nALkCdti1BkJ9CDJEFDUbEhWo_hSLrVL/view?usp=drive_web) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Chat](https://drive.google.com/file/d/1SErCBTEQXk1BYjmjd6S4LtAlHetPPv30/view?usp=drive_web)

  
  

### **Resumo**

Revisão técnica de problemas na Sandbox e na integração CRM com alinhamento sobre reconstrução do ambiente.  
  
**Dificuldades na configuração ambiente**  
Problemas de autenticação e falhas na integração do CRM Grid dificultaram os testes. A equipe realizou novos deploys para diagnosticar erros de conexão intermitentes.  
  
**Investigação de falhas técnicas**  
Identificou-se uma divergência técnica no processamento de parâmetros da API. Decidiu-se reconstruir a instância da Sandbox para garantir um ambiente limpo e atualizado.  
  
**Prioridades e comunicação futura**  
Definiu-se que a caracterização comercial não é o foco atual. A equipe priorizará comunicações rápidas via Slack caso os problemas de integração persistam.

  
  

### **Próximas etapas**

  - \[Naionara Ramos De Maceda\] Criar nova Sandbox: Criar uma nova instância de Sandbox para recriar o ambiente de testes e garantir que todas as alterações de produção sejam refletidas. Caso encontre dificuldades ou erros, solicitar o auxílio da equipe para a criação do ambiente.
  - \[Naionara Ramos De Maceda, Kauan Takeda\] Testar novas funcionalidades: Realizar testes na nova Sandbox com base nos documentos enviados para validar as novas funcionalidades e corrigir os problemas de integração reportados.
  - \[The group\] Agendar reuniões de acompanhamento: Agendar reuniões técnicas de acompanhamento durante a semana caso ocorram bloqueios ou problemas nos testes antes da próxima reunião de sexta-feira.

  
  

### **Detalhes**

  - **Configuração e Autenticação no Ambiente de Staging**: Kauan Takeda e Naionara Ramos De Maceda discutiram as dificuldades na configuração do ambiente de testes e na obtenção de tokens de autenticação. Kauan Takeda relatou problemas ao realizar o login no MDO, optando por utilizar credenciais alternativas, enquanto Naionara Ramos De Maceda mencionou a existência de um arquivo JSON criado por Zanon, que facilita a alternância entre os ambientes de produção e staging para os testes.
  - **Erros na Integração com CRM Grid e Zorro**: Naionara Ramos De Maceda relatou falhas persistentes na integração do CRM Grid, incluindo erros de conexão com a Zorro e a ausência de análises disponíveis para o usuário, mesmo quando este estava alocado na fila correta. Kauan Takeda e Naionara observaram que esses erros eram intermitentes, o que dificultava o diagnóstico, levando a equipe a realizar novos deploys para verificar se o problema decorria de eventos específicos ou de configurações de ambiente.
  - **Instabilidade na Semana de Testes**: Thairinck Silva, Max Barros e os demais participantes discutiram a dificuldade atípica de realizar testes na semana atual, em contraste com a semana anterior, que transcorreu sem falhas. A equipe reconheceu a complexidade dos testes no momento, com Andre Da Silva Cardoso mencionando também desafios logísticos externos que impactaram a disponibilidade de alguns membros da equipe.
  - **Diagnóstico de Falha na Disponibilidade de Análises**: Durante a sessão de teste, Naionara Ramos De Maceda demonstrou que, ao solicitar análises na Sandbox, o sistema indicava que não havia itens disponíveis para o consultor, apesar de a atribuição ter sido feita manualmente. Max Barros iniciou uma revisão das filas na Sandbox para validar se os dados de teste estavam configurados de maneira apropriada para o funcionamento esperado.
  - **Investigação Técnica de Parâmetros de API**: A equipe identificou uma divergência técnica onde o sistema processava o parâmetro como "data e-mail" em vez de "data user," gerando um erro de "missing user" (usuário ausente). Max Barros e Naionara Ramos De Maceda testaram diferentes formatos de argumentos, incluindo a inclusão de barras, para verificar se a inconsistência nos dados enviados estava causando a falha na validação das chamadas.
  - **Sincronização e Reconstrução do Ambiente Sandbox**: Thairinck Silva e Max Barros constataram que o ambiente de Sandbox poderia estar defasado em relação às alterações recentes implementadas em produção. Ficou decidido que Naionara Ramos De Maceda deverá reconstruir a instância da Sandbox a partir do zero, garantindo um ambiente limpo para testes precisos, uma vez que as atualizações de produção não são espelhadas automaticamente no Sandbox.
  - **Prioridades de Escopo e Caracterização Comercial**: Paula Carolina Silva questionou se havia pendências sobre a caracterização comercial, dado que o assunto foi mencionado brevemente. Andre Da Silva Cardoso esclareceu que, devido a uma repriorização temporária da esteira de trabalho, esse tópico não é o foco atual e será tratado em uma fase futura, quando a equipe estiver pronta para contribuir.
  - **Conclusão e Fluxo de Comunicação**: Max Barros explicou que, ao marcar uma análise como "completed", a fila é automaticamente limpa e atualizada na linha do tempo. A equipe concordou que, caso persistam problemas após a reconstrução da Sandbox, a comunicação será realizada prontamente via Slack, sem a necessidade de esperar pela próxima reunião agendada, garantindo assim a agilidade na resolução de bloqueios.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Gi0BnueW_bO0b2rAO7X1DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
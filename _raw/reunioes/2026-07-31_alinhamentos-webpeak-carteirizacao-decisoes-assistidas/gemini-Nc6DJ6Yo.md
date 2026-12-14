# **ð Observações**  

 jul. 31, 2026

## **Alinhamentos WebPeak: Carteirização Decisões Assistidas**

convidado [Mônica De Paula](mailto:monica.depaula@webpeak.com.br) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) <tulio.freitas@creditas.com> <marcos.custodio@webpeak.com.br> <thairinck.silva@webpeak.com.br> <max.barros@webpeak.com.br> [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com)

Anexos [Alinhamentos WebPeak: Carteirização Decisões Assistidas](https://calendar.google.com/calendar/event?eid=N2Y4YjdpbGJkbGJrMWxnY2VqbjZuZWhoYjJfMjAyNjA3MzFUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?usp=meet_tnfm_calendar) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Recording](https://drive.google.com/file/d/1nALkCdti1BkJ9CDJEFDUbEhWo_hSLrVL/view?usp=drive_web) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Chat](https://drive.google.com/file/d/1SErCBTEQXk1BYjmjd6S4LtAlHetPPv30/view?usp=drive_web)

  
  

### **Resumo**

Reunião abordou otimizações técnicas do endpoint de consumo, ajustes na prioridade das filas e gestão operacional.  
  
**Otimização de filas e endpoint**  
A equipe decidiu atualizar a limpeza automática da fila após conclusão e ajustará a lógica do endpoint para filtrar apenas filas acessíveis ao operador.  
  
**Regras de atendimento simultâneo**  
Foi definido que a Creditas centralizará o controle da regra de atendimento simultâneo, mantendo o padrão de uma análise por vez com limite opcional de cinquenta.  
  
**Cronograma e testes finais**  
A equipe da Creditas retomará os testes na próxima terça-feira após a implementação dos ajustes de prioridade e lógica do sistema.

  
  

### **Próximas etapas**

  - \[Thairinck Silva\] Limpar Fila: Limpar o campo da fila quando a tarefa for marcada como concluída.
  - \[Max Barros\] Ajustar Prioridade: Ajustar o script para verificar primeiro as filas que o operador atende antes de aplicar as regras de prioridade.
  - \[Max Barros\] Renomear Análise: Mudar o nome da análise para incluir o identificador de tarefa.
  - \[Max Barros\] Enviar Documentação: Enviar o link da função e o documento de testes atualizado para os interessados.
  - \[The group\] Definir Controle: Discutir internamente e definir se o controle de limite de leads por analista será feito pela equipe da Creditas ou pela Zorro.
  - \[Naionara Ramos De Maceda\] Reservar Licenças: Verificar com a liderança a reserva das licenças do CRM para a equipe.
  - \[The group\] Realizar Testes: Realizar os testes de consumo da fila com base nos ajustes realizados após a terça-feira.

  
  

### **Detalhes**

  - **Limpeza da fila após conclusão**: Naionara Ramos De Maceda relatou que, após a conclusão de uma tarefa de análise, a fila não é limpa automaticamente, o que impede o processamento de novas entradas. Thairinck Silva propôs realizar essa atualização de campo via fluxo de trabalho ou no momento em que a tarefa é marcada como concluída, garantindo que o campo seja zerado sem comprometer o histórico ou os registros. A equipe confirmou que essa alteração é viável e não causará problemas de conformidade.
  - **Apresentação do endpoint de consumo**: Max Barros apresentou o código do novo endpoint para consumo de análises, que valida se o operador informado está no subformulário de usuário e processa o fluxo conforme a prioridade das filas. O código atribui prioridade às filas de análise de acordo com os usuários que as atendem. Foi discutido o cenário de filas em espera caso todos os agentes estejam ocupados, e Dalton Concencio esclareceu que, como todos os usuários estão cadastrados para atender a todas as filas, esse cenário é atípico e não deve ser um problema recorrente sob volumes de trabalho controlados.
  - **Controle de atendimento simultâneo**: Houve uma discussão sobre a definição da regra para limitar o atendimento a uma análise por vez por operador. Embora o consenso seja de que o ideal é um atendimento simultâneo, ficou definido que a equipe da Creditas discutirá internamente se o controle dessa regra será implementado do lado deles ou através do sistema da Zor. Thairinck Silva sugeriu que o controle de regras de negócio desta natureza seja centralizado pela Creditas para facilitar a manutenção.
  - **Parâmetro opcional de limite**: Max Barros demonstrou que o endpoint possui uma variável opcional que permite definir o limite de filas que um atendente pode puxar, com um padrão de um e um máximo de cinquenta. Foi esclarecido que este parâmetro é opcional e serve para situações de alta demanda, permitindo que o operador puxe mais de uma análise se necessário, embora o padrão de uma por vez deva ser mantido na operação diária.
  - **Ajuste na lógica de prioridade**: Durante os testes demonstrados, foi identificado um comportamento onde o sistema travava se o primeiro item da fila fosse de uma área que o usuário não atendia, impedindo o acesso aos itens subsequentes que o usuário poderia atender. Ficou decidido que a lógica do endpoint será ajustada para filtrar primeiro as filas às quais o usuário pertence, garantindo que o sistema ofereça apenas leads que o operador realmente possa atender, antes de aplicar as regras globais de prioridade.
  - **Documentação e cronograma de testes**: Max Barros disponibilizará o link da função e um documento com a bateria de testes realizada, incluindo cenários de erros e uso de parâmetros. Ficou acordado que os testes serão retomados pela equipe da Creditas a partir da próxima terça-feira, permitindo tempo para os ajustes na lógica. Max Barros também confirmou que a lógica de vencimento e re-priorização de SLA já está implementada e testada.
  - **Gestão de licenças de software**: Em resposta a uma dúvida sobre a disponibilidade de licenças para o uso do sistema, Mônica De Paula sugeriu que, como já existe uma quantidade contratada e pode haver ociosidade, a equipe da Creditas deve verificar com a liderança se há assentos disponíveis, visto que outros times também têm demandado o CRM.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zH5Jk1RXtc4l4TXwkCu2DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# **ð Observações**  

 out. 6, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjEwMDZUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Problemas de conexão e novas funcionalidades discutidos via alinhamento técnico.  
  
**Erro de acesso no sistema**  
Falhas de permissão no Zorro impedem testes e exigem abertura de chamado BOP.  
  
**Design da funcionalidade comercial**  
Proposta de agendamento e carterização apresentada com foco no sistema MDO.  
  
**Customização de calendário e regras**  
Componente Material UI selecionado com atalhos de data definidos.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adiamento de ordenações alternativas de leads** A implementação de opções adicionais de ordenação e filtros de leads foi adiada para ser avaliada e desenvolvida em um momento posterior.

  

## **Alinhada**

  - **Padronização do componente de calendário MUI** O componente de calendário do Material UI (MUI) foi adotado como padrão para a funcionalidade de agendamento de contato no portal.

  
  

### **Próximas etapas**

  - \[Naionara Ramos De Maceda\] Abrir Chamado: Abrir um chamado técnico para investigar o erro de conexão retornado pela aplicação no Origination Border. Detalhar que a requisição está resultando em erro de proibição.
  - \[Naionara Ramos De Maceda\] Testar Fila: Buscar e validar o nome da fila correta para o Origination Border. Realizar testes para verificar se a correção do parâmetro resolve a falha de conexão.
  - \[Tatiana Nogueira\] Ajustar Seletor: Avaliar e configurar as opções do seletor de horários no componente de agendamento. Limitar os intervalos exibidos para corresponder ao horário comercial operacional.

  
  

### **Detalhes**

  - **Problema de Conexão com o Origination Board**: Naionara Ramos De Maceda relatou um problema técnico em que o Origination Board não está conectando e retorna um erro de acesso proibido (forbidden), impedindo os testes no fluxo. Tatiana Nogueira explicou que o problema pode estar associado a falhas na tratativa de carterização e no direcionamento de leads para as filas corretas nos sistemas Zorro e Tilo.
  - **Abertura de Chamado BOP para Falhas de Permissão no Zorro**: Na discussão sobre o encaminhamento de leads, Tatiana Nogueira detalhou que o sistema envia a fila informada pela equipe de Isa, mas a aplicação de Zorro está barrando as chamadas. Diante da constatação de que o erro ocorre por questões de permissão ou endpoint, o grupo definiu em consenso que Naionara Ramos De Maceda abrirá um segundo chamado BOP para investigar o incidente com o suporte responsável.
  - **Desenvolvimento da Funcionalidade de Agendamento de Próximo Contato**: Tatiana Nogueira apresentou a proposta de design para a funcionalidade de carterização e agendamento do próximo contato no portal, alinhando o comportamento ao sistema MDO. A interface prevê uma coluna de contato e um botão de agendamento acionando uma gaveta lateral, além de contemplar a funcionalidade comercial de desmarcar o contato para limpar o agendamento e retornar o lead ao topo da lista prioritária.
  - **Escolha e Customização do Componente de Calendário**: Tatiana Nogueira e Kauan Takeda avaliaram a implementação do componente de calendário para a seleção de datas, comparando o uso do Lemon Pai com o Material UI. Foi apontado que o Material UI possui os componentes necessários e aceita customizações de tokens visuais. Em relação aos atalhos de seleção rápida, decidiu-se manter apenas "hoje" e "amanhã" por serem os mais relevantes para o uso diário da equipe comercial.
  - **Configuração do Campo de Horário e Alertas**: Kauan Takeda esclareceu que o campo de data e hora no Zorro funcionará como entrada livre, enquanto Tatiana Nogueira enfatizou a importância de padronizar o formato de 24 horas e os intervalos. Sobre alertas de agendamento, Tatiana Nogueira descartou notificações imediatas via Slack por ora, sugerindo avaliar posteriormente uma aba de notificações dedicada no portal de operações, e validou o fluxo de confirmação para desmarcar o contato.
  - **Regras de Ordenação e Limpeza de Agendamentos no Portal**: Kauan Takeda levantou dúvidas sobre a existência de automações para expirar agendamentos vencidos, ao que Tatiana Nogueira confirmou que todo o processo é estritamente manual. A ordenação da carteira prioriza os leads sem data no topo, seguidos pelos vencidos e pelas datas futuras agendadas. Outras opções de ordenação sugeridas pelo comercial foram pontuadas como melhorias futuras sem obrigatoriedade de entrega imediata.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nvXBUPyYz6o-Zt3-k4IHDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
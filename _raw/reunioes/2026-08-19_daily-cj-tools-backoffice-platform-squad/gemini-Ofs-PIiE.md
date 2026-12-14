# **ð Observações**  

 ago. 19, 2026

## **Daily CJ Tools - Backoffice Platform Squad**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) <tulio.freitas@creditas.com> [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cmI4NWRqbmdxdjgxOWNzOWtxaGZhaXA0cThfMjAyNjA4MTlUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião abordou atualizações técnicas, estratégias de atendimento comercial e o alinhamento da gestão de débitos técnicos.  
  
**Atualizações e melhorias técnicas**  
Melhorias nas etiquetas de Team Lead e na navegação da Lead Analysis Platform foram finalizadas. Desafios operacionais em staging estão sob avaliação para validação de código.  
  
**Estratégias do comercial integrado**  
Fluxos de integração com Zoho foram adaptados para flexibilizar as regras de atendimento. O design da nova tela comercial foi revisado para simplificar a jornada do cliente.  
  
**Gestão e metas técnicas**  
Ficou decidido que novos débitos técnicos devem ser de responsabilidade da Unidade de Negócio correspondente. O objetivo atual é estabilizar a operação para elevar a conversão para até 6%.

  
  

### **Próximas etapas**

  - \[Renan\] Verificar vacinação: Consultar a trad sobre a recomendação da vacina contra sarampo para quem reside fora de São Paulo.
  - \[Tatiana\] Informar vacina: Trazer informações sobre o período necessário para que a vacina contra sarampo faça efeito.
  - \[Naionara\] Testar workflow: Testar as melhorias de workflow em ambiente de staging ou contatar o time de DevOps para obter orientações de teste sem promover para a branch master.
  - \[Renan\] Demonstrar lead: Exibir para a equipe um exemplo de lead na tela da MDO para fins de visualização de fluxo.
  - \[Erika\] Validar visualização: Validar o formato da proposta de visualização de LAP com o time antes da apresentação para Ana Brum.
  - \[Renan\] Reunião Ana Brum: Discutir com Ana Brum na sexta-feira a interface da tela de atendimento comercial e o fluxo de formalização.
  - \[Renan Santos\] Verificar Carterizacao: Verificar se o cliente aparece na lista de carterizacao ao clicar repetidamente e enviar um print da tela para a equipe.
  - \[Erika Miwa Takahama\] Alinhar Fluxo Comercial: Conversar com Ana Bruno e consultores para esclarecer duvidas sobre o funcionamento da tela de atendimento comercial e o fluxo de carterizacao.
  - \[Renan Santos, Erika Miwa Takahama\] Reuniao Integracao Comercial: Realizar uma reuniao com a equipe da web e Ana Bruno para discutir as duvidas pendentes sobre a integracao do comercial no backoffice.
  - \[Renan Santos\] Organizar Backlog: Limpar e organizar o board de epicos escondendo itens desnecessarios e ajustando os status.
  - \[Renan Santos\] Definir Notificacoes: Conversar com a equipe para verificar a possibilidade de enviar notificacoes via Slack caso a alternativa com Deck Tati nao seja viavel.

  
  

### **Detalhes**

  - **Clima e Saúde**: Ronaldo Dias, Naionara Ramos De Maceda, Renan Santos e Tatiana Nogueira iniciam a reunião discutindo o calor em São Paulo, com previsão de 31°C, contrastando com o clima em Curitiba . Naionara relata estar com sintomas leves de resfriado, mas o grupo mantém a reunião focada nos tópicos técnicos previstos.
  - **Surtos de Sarampo e Vacinação**: O grupo discute a preocupação com o surto de sarampo em São Paulo e as recomendações de vacinação. Tatiana Nogueira e Renan Santos debatem a dificuldade de acesso à vacina em postos fora da capital, mas concordam sobre a importância da imunização, com alguns membros confirmando já terem se vacinado.
  - **Identidade Regional do Distrito Federal**: A conversa se estende para as peculiaridades do Distrito Federal, onde Naionara Ramos De Maceda esclarece que, por ser uma região administrativa, o local não possui vereadores nem municípios, sendo governado por uma Câmara Legislativa com deputados distritais, o que gera uma identidade regional única, frequentemente confundida com a de Goiás .
  - **Entregas de Desenvolvimento**: Kauan Takeda reporta a conclusão de melhorias nas tags e na visualização de TL (Team Lead) para as listagens de análises, além da implementação de abertura de novas abas ao clicar nas listas de LAP (Lead Analysis Platform) e análises, atendendo a uma solicitação de Dalton .
  - **Testes em Staging e Dívidas Técnicas**: Naionara Ramos De Maceda relata desafios para testar melhorias em "proposta descartada" no ambiente de staging, avaliando a possibilidade de consultar o time de DevOps ou subir o código diretamente para a master para validar o funcionamento.
  - **Priorização do Atendimento Comercial**: Tatiana Nogueira e Renan Santos discutem a prioridade do atendimento comercial, avaliando a criação de notificações no Slack caso não consigam habilitar as funcionalidades de integração com Zoho a tempo.
  - **Visão de Carteira no Backoffice**: Ronaldo Dias sugere utilizar a tela de visão de carteira existente no backoffice para notificar consultores sobre leads, mas Renan Santos observa que essa ferramenta está profundamente integrada ao modelo do Autofim, complicando o reaproveitamento imediato para o comercial .
  - **Integração CRM Bridge**: Naionara Ramos De Maceda e Renan Santos discutem a necessidade de configurar funções específicas na CRM Bridge para aceitar eventos de Autoext, evitando a necessidade de filtros complexos na integração com Zoho e permitindo que o sistema direcione os leads para a fila correta de forma independente .
  - **Regras de Formalização vs. Comercial**: Renan Santos destaca que o fluxo atual de formalização restringe o usuário a uma tarefa por vez, enquanto o atendimento comercial pode exigir regras diferentes, como múltiplas solicitações, demandando adaptações nas travas configuradas na plataforma Zoho .
  - **Planejamento com BPI e Corporate Tools**: Renan Santos reforça a necessidade de seguir os ritos de abertura de chamados com o time de Corporate Tools para novas demandas, visando alinhar custos contratuais, e agendou reuniões para definir as necessidades com a equipe comercial .
  - **Monitoramento via Datadog**: Ronaldo Dias sugere que o alerta de novos leads pode ser realizado através de logs do Datadog, conforme implementado por Felipell, apesar de haver riscos de perda de dados e dependência de execução local .
  - **Protótipo de Tela Comercial**: Erika Miwa Takahama apresenta um protótipo no Figma para a nova tela comercial, focada em informações simplificadas do cliente, e planeja validar esse formato com Ana Brum para garantir que atenda às necessidades dos consultores .
  - **Análise da Carteira MDO**: Renan Santos revisa a visão de carteira utilizada na MDO (Mesa de Operações) para entender quais filtros de categoria (como "contrato enviado" ou "em aprovação") são essenciais para os consultores, visto que o comercial precisa acompanhar o status da jornada do cliente .
  - **Alocação de Recursos**: Renan Santos propõe alocar alguém com foco em orquestração para suportar a demanda comercial, ou integrar o time atual ao fluxo de orquestração para garantir que o contexto das etapas (documentoscopia, biometria) seja compreendido .
  - **Requisitos do Backoffice**: Renan Santos descreve a necessidade de replicar etapas do front-end no backoffice, incluindo a seleção de propostas, intenções de documentos, biometria, verificação de OTP e validação de Pix, ressaltando a necessidade de entender como essas validações ocorrerão sem o front-end original .
  - **Alinhamento com Ana Brum**: Erika Miwa Takahama e Renan Santos confirmam uma reunião com Ana Brum para a tarde de sexta-feira, visando finalizar a estratégia de atendimento comercial e sanar dúvidas técnicas de implementação .
  - **Fechamento do Épico Green Care**: Renan Santos conclui que o épico "Green Care" está pronto para produção, restando apenas a oficialização, e que futuras demandas de modernização de outros sistemas serão tratadas em épicos subsequentes, sem urgência imediata .
  - **Gestão de Dívidas Técnicas**: Renan Santos estabelece que novos débitos técnicos devem ser de responsabilidade da Unidade de Negócio (BU) correspondente (Autofim), evitando que o time de CJ Tools centralize correções que não lhe competem.
  - **Expansão de Usuários na Zoho**: Renan Santos discute a estratégia de negociar um maior volume de usuários (seats) com a Zoho, priorizando a estabilização do atendimento comercial antes de expandir a base de acessos conforme a demanda crescer .
  - **Métricas de Conversão e Metas**: Ronaldo Dias apresenta dados de 1º a 18 de agosto, com uma conversão de 2%, superando os 0,62% da esteira antiga, mas enfatiza que é necessário alcançar entre 4% e 6% de conversão para atingir a meta mensal de 550 contratos, sendo o atendimento comercial vital para esse objetivo .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=tDlsgjtQN-_95hapqLr1DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
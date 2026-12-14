# ð Observações  

 mai. 20, 2026

## Semanal CJ Tools \<\> Business Platform

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [~~Rafaela Grochewski~~](mailto:rafaela.grochewski@creditas.com)

Anexos [Semanal CJ Tools \<\> Business Platform](https://calendar.google.com/calendar/event?eid=MDUzNnRzY2s2Z2k1ZTE1dGtnY25lOWtlMHJfMjAyNjA1MTlUMTQzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião definiu responsabilidades sobre protocolos MCP e refinou conceitos de observabilidade para agentes autônomos.  
  
**Responsabilidade e protocolos MCP**  
Time de IA Factory assumirá criação dos protocolos MCP. Uso de MCPs restringe-se a fluxos de chat, sem necessidade no portal.  
  
**Definição do controlador voo**  
Controlador de voo consolidado como ferramenta analítica de observabilidade. Termo copiloto foi descartado em favor de agentes autônomos.  
  
**Fluxo e decisões assistidas**  
Decisões assistidas operam como camada de escalonamento para destravar processos. Reunião focou em otimizar discussões técnicas de implementação.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Comunicar no Slack: Enviar as informacoes sobre a conversa com Massano e o direcionamento dos MCPs no canal do Slack.
  - \[Tatiana Nogueira\] Alinhar com Aurelio: Verificar com Aurelio sobre a execucao dos MCPs e as responsabilidades de cada parte.
  - \[Tatiana Nogueira\] Alinhar controlador de voo: Reforcar com a equipe da IA Factory a responsabilidade pelo monitoramento e observabilidade dos agentes.
  - \[Tatiana Nogueira\] Enviar material: Disponibilizar o material sobre a caracterizacao de decisoes assistidas para a reuniao de quarta-feira.

  
  

### Detalhes

  - **Status dos Participantes e Contexto Inicial**: A reunião, conduzida por Tatiana Nogueira e Renan Santos, iniciou com a verificação de presença, notando a ausência de Érica, que estava retida no metrô, e a presença de Léo. O grupo revisitou brevemente a discussão do dia anterior sobre a necessidade de desenvolver Model Context Protocols (MCPs) antes dos agentes, tópico que direcionou o início da conversa técnica.
  - **Responsabilidade pelo Desenvolvimento de MCPs**: Tatiana Nogueira informou que, segundo o Massano, o time da IA Factory assumirá a criação dos MCPs para a conexão com os endpoints, não sendo uma responsabilidade direta do CJ Tools neste momento. Renan Santos adicionou que, em conversas com Aurélio, foi confirmado que Aurélio faria os MCPs para as plataformas de Pessoa, Ativo, Lap e Documento, visando a reutilização para outros cenários, o que reduz a demanda operacional do CJ Tools.
  - **Uso de MCPs no Portal de Operações**: O grupo esclareceu que não há necessidade de usar MCPs dentro da interface gráfica do Portal de Operações, pois este funciona através de APIs como qualquer outro serviço. Tatiana Nogueira explicou que o MCP é necessário apenas em fluxos de chat, como o criado no L Flow, e que a estrutura básica para essa interação já foi desenvolvida por Edu.
  - **Definição e Funcionalidade do Controlador de Voo**: Tatiana Nogueira e Renan Santos debateram o conceito de "controlador de voo", concluindo que ele não se trata de uma ferramenta de monitoramento em tempo real dentro do Portal de Operações, mas sim de um produto analítico. Esse produto deve coletar métricas de otimização, como taxa de sucesso, taxa de erro e assertividade das respostas do agente ao longo de janelas de tempo, permitindo ajustes contínuos, sendo um papel distinto do monitoramento de transbordo humano.
  - **Priorização e Ownership de Tarefas**: Houve um consenso sobre a necessidade de reduzir o tempo gasto em discussões técnicas que fogem ao foco do CJ Tools. Tatiana Nogueira enfatizou que, embora o time precise estar próximo e informado sobre o que a IA Factory está desenvolvendo, não devem desperdiçar tempo debatendo detalhes de implementação que já possuem times especializados para gerir.
  - **Mapeamento do Fluxo de Operações**: O grupo revisou o diagrama do fluxo do cliente, definindo a sequência: contato do cliente, autoatendimento via orquestrador, e, caso o autoatendimento falhe ou seja insuficiente, o encaminhamento para decisões assistidas. Tatiana Nogueira esclareceu que, no futuro, o fluxo envolverá agentes de IA tentando resolver as solicitações antes de qualquer intervenção humana, criando um nível adicional de automação.
  - **Conceito de Decisões Assistidas**: Ficou alinhado que "Decisões Assistidas" não é um módulo de interface específico, mas um conceito de fluxo para delegar etapas onde o autoatendimento não foi suficiente. Isso pode envolver um agente de backoffice analisando imagens ou dados antes de escalar para um humano, funcionando como um nível de escalonamento para destravar processos.
  - **Diferenciação entre Copiloto e Controlador de Voo**: Os participantes decidiram afastar o termo "copiloto" da visão de futuro, pois o objetivo é ter agentes autônomos e de alta qualidade. O conceito de controlador de voo foi refinado para ser uma ferramenta de observabilidade e monitoramento de dados, onde uma pessoa atua como orquestradora de múltiplos agentes, e não como um interventor humano constante na comunicação.
  - **Alinhamento com IA Factory**: Tatiana Nogueira planejou reforçar esses conceitos de controlador de voo e observabilidade com o time da IA Factory em reuniões futuras, incluindo conversas com Deca, para garantir que as responsabilidades estejam claras e integradas ao que está sendo construído.
  - **Próximos Passos e Backlog do CJ Tools**: A reunião foi encerrada com o compromisso de retomar na quarta-feira seguinte a discussão sobre o backlog do CJ Tools, que inclui tópicos como caracterização de decisões assistidas e backoffice agêntico, uma vez que a "torre de controle" foi descartada como necessidade imediata.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=dl-PIQ6LkbPImQL60oTBDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# **ð Observações**  

 ago. 3, 2026

## **\[Orchestration\] Monthly Planning**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestration\] Monthly Planning](https://calendar.google.com/calendar/event?eid=MGFpbzFodnJscmk0cWI0djk1cG4xYnIyczhfMjAyNjA4MDNUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[OLAAH\] Monthly Planning](https://docs.google.com/document/d/1gtYqr3tZ-ird5A60MO0XqdlBw7vIuShwAGs8yBkORzw/edit)

  
  

### **Resumo**

Reunião revisou roadmap de produtos, simplificou processos do garantidor, e alinhou monitoramento proativo com comunicação externa.  
  
**Revisão do roadmap trimestral**  
O roadmap prioriza a conclusão de pendências e o desenvolvimento do garantidor. A complexidade deste processo foi reduzida ao delegar a coleta de dados para a operação comercial via backoffice.  
  
**Desafios técnicos de proposta**  
A implementação da edição de proposta pelo cliente exigirá cautela com regras de negócio para evitar processamento desnecessário. A inteligência dessas regras será concentrada no componente de proposta para garantir eficiência.  
  
**Otimização de monitoramento Nível 1**  
A implementação de monitoramento proativo via N8N permitirá a detecção automática de incidentes. O alinhamento sobre a comunicação com clientes após correções técnicas preserva o timing crucial das vendas.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Criar histórias design: Verificar com a Rafa a criação de histórias para melhorias de experiência baseadas no mapeamento de divergências. Definir o escopo prioritário para as melhorias de design.
  - \[Renan Santos\] Criar visualizador débitos: Implementar funcionalidade de exibição de débitos veiculares no backoffice. Fornecer informações necessárias para que o time comercial realize pagamentos sem acionar novas APIs.
  - \[O grupo\] Simplificar fluxo garantidor: Preparar o backoffice para o comercial atuar no processo de garantidor de forma simplificada. Delegar a operação de captura de documentos e biometria para o time comercial via WhatsApp e backoffice.
  - \[O grupo\] Priorizar edição proposta: Avaliar a necessidade de priorização da funcionalidade de edição de proposta no backoffice. Determinar se a operação será realizada via CJ Tools ou diretamente na plataforma LAP.
  - \[Mateus Alcova\] Corrigir validação de erro: Remover a condicional de verificação de status de erro em etapas de cliente. Impedir o bloqueio do fluxo do usuário devido à leitura incorreta de estados de erro.
  - \[Ronaldo Dias\] Melhorar monitoramento de plataformas: Conversar com Rodrigo sobre a implementação de um fluxo de monitoramento integrado entre plataformas e o primeiro nível. Permitir que alertas automáticos sejam gerados para falhas de serviço identificadas nos dashboards.
  - \[A equipe\] Configurar retentativas de políticas: Implementar retentativas configuráveis para políticas que sofrem oscilações temporárias. Ajustar o orquestrador para permitir um período estendido de retentativas antes de bloquear etapas críticas.

  
  

### **Detalhes**

  - **Visão Geral do Roadmap**: Renan Santos iniciou a reunião revisando o roadmap para o terceiro trimestre e agosto, esclarecendo que as prioridades estão sendo reavaliadas. Foi mencionado que o "Renda Estável" (campo adicional para comprovação de renda) está em andamento, enquanto o "Renda Mínima" (análise do comprovante de renda do usuário) ainda não foi implementado.
  - **Status do Renda Mínima**: Foi discutido o status da demanda de "Renda Mínima". Renan Santos informou que o trabalho do Luiz está concluído e que o time está aguardando a finalização dos ajustes no time de "Motors". O objetivo é padronizar os nomes dos outputs conforme solicitado para que a implementação seja transparente.
  - **Revisão de Entregas e Próximos Passos**: O time revisou as entregas recentes, incluindo a finalização da "Edição de Endereço" e o progresso no "Hub Refluxo". O roadmap para agosto contempla a conclusão desses itens e a preparação para "Garantidor" e "Renda Presumida".
  - **Desafios do Garantidor**: Houve um debate sobre o escopo do "Garantidor". Renan Santos e Renato Filippelli discutiram a complexidade de criar uma experiência de autoatendimento para biometria e documentos. O escopo atual não está definido e há incertezas sobre o quanto o cliente pode informar por conta própria versus a necessidade de validação técnica.
  - **Simplificação do Fluxo de Garantidor**: Aurelio Saraiva sugeriu simplificar a abordagem do "Garantidor", delegando a coleta de documentos e biometria para a operação comercial em vez de desenvolver uma arquitetura complexa de autoatendimento. A estrutura para armazenar os dados já existe, tornando o processamento via backoffice a solução mais viável no momento.
  - **Refluxo Automático para Documentos e Biometria**: O time planeja automatizar o "Refluxo" para documentos e biometria. O objetivo é que, ao obter um resultado negativo em uma política específica, o orquestrador consiga gerar um novo passo de coleta automaticamente, dependendo da criação de novos endpoints pelo time de Trust.
  - **Melhorias de Design e UX**: Foi mencionado o foco em melhorias de design baseadas em um levantamento de dores da experiência do usuário, como excesso de loadings e divergências entre componentes. Renan Santos pretende alinhar essas prioridades com o time de design.
  - **Evolução de Débitos Veiculares**: O time discutiu a evolução da automação de "Débitos Veiculares". O plano envolve permitir que o time de BSP (Backoffice) visualize os débitos diretamente na interface do backoffice, eliminando a necessidade de consultar APIs externas repetidamente, com uma fase futura visando o pagamento automático.
  - **Edição de Proposta**: Houve um debate sobre a viabilidade de permitir a "Edição de Proposta" pelo cliente. Renan Santos explicou que o objetivo é criar uma tela de resumo da proposta antes do contrato, onde o usuário possa ajustar valores, desde que dentro das regras de política de crédito.
  - **Desafios Técnicos da Edição de Proposta**: Marcelo Rodrigues levantou preocupações sobre os custos e a estabilidade do sistema ao permitir edições que acionam refluxos sucessivos. O grupo concordou que é necessário ter cuidado com a granularidade das regras de negócio no orquestrador para evitar ciclos de processamento desnecessários.
  - **Abordagem Arquitetural para Edição**: Aurelio Saraiva propôs que o orquestrador não deveria carregar toda a regra de negócio para cada edição. Sugeriu que o próprio componente de "Proposta" gerencie essa inteligência de forma determinística, notificando o orquestrador apenas quando dados críticos forem alterados.
  - **Contexto de Renda Presumida**: Ronaldo Dias explicou o conceito de "Renda Presumida", onde o sistema calcula uma oferta inicial baseada em uma renda estimada, exigindo comprovação apenas se o cliente desejar um valor maior. Essa mudança visa aumentar a conversão, embora o tema seja complexo e envolva riscos.
  - **Correção de Bug em Status de Erro**: Mateus Alcova identificou e corrigiu um bug onde usuários ficavam presos em uma tela de erro devido a uma validação indevida nos passos de atendimento ("customer steps"). O time decidiu remover a condicional que forçava a leitura de estados de erro para esses passos.
  - **Otimização da Vistoria Veicular**: Devido aos altos índices de abandono na etapa de vistoria veicular, o time discutiu a possibilidade de aumentar o número de tentativas (retry) automáticas da política, similar ao que foi feito na política de contrato, para reduzir o esforço manual do cliente.
  - **Monitoramento e Suporte de Plataformas**: Renato Filippelli e Aurelio Saraiva destacaram a necessidade de melhorias na observabilidade e no suporte de N1 para plataformas. O grupo concordou que os times de plataforma deveriam ser mais proativos na identificação de problemas (como políticas retornando erro) em vez de depender apenas da identificação feita pelas unidades de negócio.
  - **Otimização do monitoramento de falhas e automação com N1**: Marcelo Rodrigues (Marcelinho) propõe a criação de um fluxo de trabalho em conjunto com a equipe N1 para a abertura automática de incidentes (BOP) sempre que o percentual de indisponibilidade de driver ultrapassar os limites estabelecidos. Ronaldo Dias concorda em levar o tema de observabilidade para a equipe, avaliando a implementação de automação por meio da ferramenta N8N, na qual a equipe N1 possui capacidade de integração com endpoints internos.
  - **Estratégia de monitoramento e governança de plataformas**: A discussão evolui para o uso da ferramenta N8N para a verificação automática de status de serviços, com Ronaldo Dias definindo a intenção de dialogar com Rodrigo para implementar melhorias focadas primeiramente na plataforma 10. Ronaldo Dias pontua que a solução não sanará todos os problemas de imediato, mas destaca que a priorização por plataforma é o caminho correto, comparando a necessidade de monitoramento proativo com a prática de fornecedores como a Cloud, que possuem sistemas de status e monitoramento próprios que notificam automaticamente sobre quedas.
  - **Pausa e análise sobre comunicação com clientes**: Após a sugestão de Renan Santos para uma pausa de três minutos, Mateus Alcova questiona sobre a conveniência de realizar uma comunicação aos clientes após a aplicação da correção técnica (fix). Ronaldo Dias desaconselha a comunicação imediata, argumentando que a janela de oportunidade para o fechamento com os clientes está reduzida e que o tempo despendido para notificar poderia resultar na perda do timing, correndo o risco de os clientes avançarem na esteira de vendas ou desistirem do processo antes da conclusão.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=bhabJiVsZRQTeIwI0JacDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
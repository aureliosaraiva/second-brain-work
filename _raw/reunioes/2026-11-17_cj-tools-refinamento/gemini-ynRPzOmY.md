# **ð Observações**  

 nov. 17, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Renan Santos](mailto:renan.santos2@creditas.com) [Victor Hugo Moreira De Souza](mailto:victor.souza@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjExMTdUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Discussão sobre regras de refluxo com foco na atuação da inteligência artificial  
  
**Regras de refluxo e arquitetura**  
Debate sobre alteração da regra de refluxo para 3 tentativas e desempenho da inteligência artificial na nova arquitetura.  
  
**Uso de motivos internos**  
Análise da segurança e necessidade de utilizar motivos internos protegidos por diretrizes de segurança no prompt.  
  
**Prioridades técnicas e prazos**  
Definição de prioridades técnicas e cronograma para tratamento de refluxos até dezembro.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Uso de motivos internos pelo agente de IA** A deliberação sobre a utilização dos campos de motivos internos e observações pela inteligência artificial foi pendenciada para nova conversa com Marcelinho.

  

## **Alinhada**

  - **Alteração da regra de refluxo para três tentativas** Ficou acordada a mudança da regra de transbordo de refluxo de duas para três tentativas antes do direcionamento ao consultor.

  
  

### **Próximas etapas**

  - \[The group\] Agendar reunião com Marcelinho: Discutir o uso do campo de motivo interno nos reembolsos e abordar suas preocupações de segurança.
  - \[Victor Hugo Moreira De Souza\] Ajustar limite refluxo: Alterar a regra de transbordo de 2 para 3 tentativas para permitir que a inteligência artificial resolva os casos.
  - \[Victor Hugo Moreira De Souza\] Estruturar campos de refluxo: Utilizar motivos internos e observações para alimentar a inteligência artificial com os dados necessários para a resolução.
  - \[Victor Hugo Moreira De Souza\] Implementar guard rails: Configurar diretrizes de segurança no prompt da inteligência artificial para evitar vazamento de informações sensíveis.
  - \[Tatiana Nogueira, Naionara Ramos De Maceda\] Realizar Spike: Avaliar o esforço necessário para alterar o limite de refluxos de 2 para 3. Analisar a viabilidade de separar as regras de refluxo entre a inteligência artificial e o cliente final.
  - \[Tatiana Nogueira\] Alinhar Mudanças: Comunicar o backoffice e os clientes sobre a possível alteração no limite de refluxos. Assegurar que as equipes estejam cientes para não descartar o terceiro refluxo caso a mudança seja implementada.

  
  

### **Detalhes**

**Regra de Refluxo e Atuação do Agente de Inteligência Artificial**: Tatiana Nogueira iniciou a discussão sobre a implantação da regra de refluxo, que determina que, após duas ocorrências de erro por parte do cliente, o atendimento é encaminhado ao comercial. Tatiana Nogueira propôs avaliar a alteração dessa regra de duas para três tentativas, permitindo que o agente de inteligência artificial continue tentando solucionar o refluxo devido ao bom desempenho apresentado.

-----

**Desempenho e Arquitetura do Agente na Esteira Legada**: Victor Hugo Moreira De Souza esclareceu que na esteira legado (atual), o tratamento de refluxo não é realizado ativamente porque o planejamento visa migrar tudo para uma nova arquitetura. Victor Hugo Moreira De Souza destacou que o agente de inteligência artificial supera os consultores humanos nas taxas de fechamento e conversão em qualquer público ou período na esteira atual.

-----

**Necessidade de Aprendizado e Tratamento de Refluxo na Nova Arquitetura**: Victor Hugo Moreira De Souza defendeu que a nova arquitetura precisa aprender a gerenciar refluxos permitindo pelo menos dois ciclos de tentativa com o agente via WhatsApp antes de efetuar o transbordo para um consultor. Victor Hugo Moreira De Souza pontuou que transferir o atendimento logo na segunda ocorrência atrasaria a criação de massa de dados e o aprendizado da inteligência artificial, sendo válido assumir riscos atuais visto que o volume aprovado representa cerca de 5%.

-----

**Estrutura de Agentes Separados para Arquivos e Conversação**: Victor Hugo Moreira De Souza explicou a divisão entre o agente de atendimento conversacional (TAP) e o agente de arquivos (Severino), responsável por processar e resumir documentos enviados via WhatsApp antes de repassá-los ao agente principal. Victor Hugo Moreira De Souza apontou como complicação adicional que a área de risco pode solicitar informações complementares fora do perfil do lead, exigindo estruturação por meio de notas ou refluxos.

-----

**Utilização de Motivos Internos e Externos de Refluxo**: Victor Hugo Moreira De Souza abordou os sinais de refluxo disponíveis, que incluem o título, os motivos interno e externo, e as observações. Victor Hugo Moreira De Souza argumentou que apenas o motivo externo é insuficiente para orientar o agente ou o lead de forma assertiva (como detalhar meses específicos em extratos), sendo necessário utilizar o motivo interno protegido por diretrizes de segurança (\*guard rails\*) no prompt.

-----

**Cronograma de Planejamento e Segurança dos Motivos Internos**: Victor Hugo Moreira De Souza detalhou o planejamento para tratar renda, residência, vistoria e boleto de quitação até o final de novembro e início de dezembro, reforçando a urgência de definir o uso dos campos internos. Victor Hugo Moreira De Souza afirmou que consultores humanos já copiam integralmente os motivos internos para o WhatsApp sem filtros adicionais, o que valida a segurança da aplicação de diretrizes de segurança (\*guard rails\*) na inteligência artificial.

-----

**Experiência do Cliente e Eficiência do Backoffice no Fluxo de Refluxo**: Tatiana Nogueira expressou preocupação com a experiência do cliente e a eficiência das equipes de crédito e formalização ao receber casos repetidos, sugerindo bloquear o envio do refluxo ao cliente na segunda tentativa, mas mantendo-o acessível ao agente de inteligência artificial. Victor Hugo Moreira De Souza argumentou contra o desenvolvimento adicional para essa trava, reiterando que o volume de 5% justifica permitir que o agente aprenda rapidamente a tratar os casos.

-----

**Abordagem para Leads com Conversas Abertas ou Fechadas**: Victor Hugo Moreira De Souza descreveu que o plano inicial abrange leads com conversas abertas ou fechadas, enviando mensagens personalizadas ou templates no WhatsApp diante de qualquer refluxo, com cobertura total prevista para a primeira semana de dezembro. Victor Hugo Moreira De Souza confirmou que a entrega da base de refluxo contemplará renda e residência até a semana seguinte, seguida por vistoria e boleto de quitação na subsequente.

-----

**Controle de Memória de Fatos e Transbordo por Motivo**: Kauan Takeda questionou sobre os gatilhos de transbordo, ao que Victor Hugo Moreira De Souza respondeu que o agente utilizará uma memória de fatos interna e o componente MCP para contabilizar deterministicamente o número de ocorrências do mesmo título de refluxo, acionando o transbordo direto na terceira ocorrência idêntica.

-----

**Avaliação do Campo de Observações e Alinhamento com a Área de Risco**: Victor Hugo Moreira De Souza e Erika Miwa Takahama discutiram a insuficiência dos motivos externos genéricos e a utilidade do campo de observações (\*observations\*) para detalhar meses específicos ausentes em documentos. Erika Miwa Takahama ponderou que a definição sobre quais informações expor interna ou externamente deve partir da equipe de risco e de design, destacando dados sensíveis como movimentações financeiras entre familiares.

-----

**Múltiplos Motivos de Refluxo e Confiabilidade dos Guard Rails**: Victor Hugo Moreira De Souza comentou sobre a ocorrência de múltiplos problemas em um único arquivo, enquanto Erika Miwa Takahama esclareceu que o campo opcional/interno original caiu em desuso pelos analistas. Kauan Takeda, Erika Miwa Takahama e Victor Hugo Moreira De Souza debateram a segurança do uso de campos internos com diretrizes de segurança (\*guard rails\*), destacando que o modelo 6.1 opera com alta diretividade, embora Tatiana Nogueira tenha sugerido consultar Marcelinho antes da decisão final.

-----

**Concorrência de Atendimento entre o Agente e o Consultor Humano**: Kauan Takeda e Victor Hugo Moreira De Souza avaliaram possíveis conflitos de concorrência caso o agente e um consultor humano interajam simultaneamente com o cliente na terceira tentativa. Victor Hugo Moreira De Souza alertou sobre os impactos na ferramenta Twilio e no atendimento via MDO, sugerindo utilizar a existência de conversas ativas com o agente como verificação para evitar conflitos e manter o transbordo sob responsabilidade exclusiva do agente.

-----

**Mecanismo Técnico de Transbordo e Orquestração**: Kauan Takeda e Victor Hugo Moreira De Souza discutiram os aspectos técnicos de integração, incluindo o uso de endpoints no Make, planilhas, orquestração de etapas e escuta de eventos na plataforma Zorro. A conversa abordou como assegurar que o fluxo de retransbordo e a contagem de etapas operem sem duplicações indevidas.

-----

**Definição de Prioridades e Próximos Passos**: Tatiana Nogueira liderou o encerramento da reunião priorizando a frente de licenciamento e sugerindo realizar uma \*spike\* para avaliar o esforço técnico associado à alteração da regra de dois para três refluxos e à separação do tratamento entre o cliente e o agente. Victor Hugo Moreira De Souza estruturou as prioridades técnicas, colocando a definição sobre o uso de campos internos e externos em primeiro lugar, seguida pela estruturação dos refluxos, com fechamento acordado para conduzir a \*spike\* e alinhar com as demais equipes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_nq1FImdRR-PMWGpURmfDxIQOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
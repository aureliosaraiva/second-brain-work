# **ð Observações**  

 jul. 29, 2026

## **Novo AE \<\> dados**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Kauann Henrique De Oliveira](mailto:kauann.oliveira@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Weverton De Souza Cruz](mailto:weverton.cruz@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Max Barroso~~](mailto:max.barroso@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Elisama Santana Freitas~~](mailto:elisama.freitas@creditas.com) [~~Ana Peres~~](mailto:ana.peres@creditas.com.br) [~~Damares Gois~~](mailto:damares.gois@creditas.com) [~~Felipe Garcia De Oliveira~~](mailto:felipe.garcia@creditas.com)

Anexos [Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjA3MzBUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit)

  
  

### **Resumo**

Alinhamento de terminologia técnica e decisão estratégica sobre integração de dados via Mixpanel e Segment.  
  
**Terminologia e estruturação técnica**  
Discussões sobre Extract Transform Load e identificadores mitigaram ambiguidades entre sistemas. A simplificação focada em 1 único padrão estrutural facilita o alinhamento das jornadas.  
  
**Integração de dados otimizada**  
Configuração de rastreamento via Mixpanel habilita análises de funis. Decidiu-se priorizar o uso desta ferramenta sobre a ingestão massiva no Redshift para redução de custos.  
  
**Precauções na identificação**  
Riscos de sobreposição de perfis exigem o envio do identificador dentro de eventos específicos. Essa prática garante filtros precisos e mantém a integridade dos dados históricos.

  
  

### **Próximas etapas**

  - \[Daniely Luz Santos\] Agendar capacitação: Solicitar ao time da Mixpanel uma sessão de treinamento sobre o uso da ferramenta para a equipe.
  - \[O grupo\] Realizar war room: Conduzir reunião para validar os dados e realizar mudanças na modelagem. Esta tarefa está agendada para a próxima sexta-feira.
  - \[Daniely Luz Santos\] Apresentar modelagem: Demonstrar as novas mudanças de modelagem para Lucas e Letícia após a conclusão da war room.
  - \[Victor Valar\] Configurar eventos: Habilitar o envio dos eventos de loan application para o Mixpanel através da ferramenta Segment.
  - \[Renan Santos, Victor Valar\] Definir estratégia de ID: Avaliar a viabilidade de enviar o ID da proposta (Lap ID) em todos os eventos de rastreamento ou apenas em eventos específicos para evitar a sobrescrita do histórico do usuário.
  - \[Renan Santos, Victor Valar\] Identificar esteira principal: Identificar qual esteira principal gera o identificador para garantir a correta associação dos eventos.

  
  

### **Detalhes**

  - **Esclarecimento sobre termos técnicos e fluxo de dados**: A conversa iniciou com uma discussão sobre a confusão em torno de siglas técnicas, como Extract, Transform, Load (ETL) e ETL reverso, bem como a terminologia Loan Application ID. Os participantes, incluindo Daniely Luz Santos e Ronaldo Dias, destacaram a dificuldade em compreender esses conceitos no cotidiano operacional, ressaltando a importância de uma comunicação mais clara para alinhar o entendimento entre as equipes técnica e de negócios.
  - **Debate sobre o Loan Application ID e a Data Warehouse**: Houve um debate sobre se o Loan Application ID utilizado na nova esteira seria o mesmo presente na Data Warehouse ou no Customer Relationship Management. Lucas Satiro e Daniely Luz Santos esclareceram que, embora os nomes sejam semelhantes, as estruturas são distintas e destinadas a jornadas diferentes, evidenciando a necessidade de maior criatividade na nomenclatura para evitar ambiguidades futuras.
  - **Histórico da estrutura de identificadores**: Renan Santos explicou a evolução da utilização de identificadores, detalhando que, na esteira antiga, eram utilizados cerca de seis identificadores diferentes, incluindo Acquisition ID, Application ID, Loan Application ID, Person ID e Asset ID. Foi esclarecido que, na nova esteira, a utilização foi simplificada para focar principalmente no Loan Application ID, embora ainda ocorra a necessidade de lidar com dados duplicados entre Person ID e Asset ID.
  - **Estratégia de integração entre Front-end e Back-end**: A equipe discutiu como correlacionar dados do front-end e back-end para viabilizar a análise de jornadas e funis de conversão. Daniely Luz Santos recomendou a utilização do Mixpanel, ferramenta que já está habilitada há dois meses. Victor Valar e a equipe alinharam a configuração de conectores no Segment para enviar eventos essenciais ao Mixpanel, permitindo análises em tempo real.
  - **Status do desenvolvimento do produto de dados**: Leonardo Sciola solicitou atualizações sobre o produto de dados para Customer Relationship Management. Daniely Luz Santos informou que o projeto está em desenvolvimento com a colaboração de EV, Mateus e Vini, com uma previsão de conclusão para a próxima sexta-feira. Ficou decidido que a equipe realizará uma reunião de trabalho (war room) na sexta-feira para revisar a modelagem e validar as necessidades levantadas.
  - **Priorização e otimização de custos de dados**: Sobre a solicitação de envio de eventos brutos adicionais para o Redshift, Daniely Luz Santos esclareceu que a prioridade atual é o desenvolvimento de produtos de dados que integrem informações passadas e presentes, e não a ingestão massiva de eventos. A equipe concordou em priorizar o uso do Mixpanel, evitando custos adicionais e complexidade desnecessária com o Redshift neste momento.
  - **Configuração técnica para o rastreamento de usuários**: Victor Valar confirmou a configuração dos eventos de back-end, como Loan Application Created e Step Created, no Mixpanel. Renan Santos orientou que a utilização do Loan Application ID através do comando de identificação (Identify) no Segment será o caminho para viabilizar o rastreamento, embora tenha ressaltado a necessidade de atenção caso um usuário possua mais de uma proposta associada.
  - **Precauções na associação de IDs de propostas**: Renan Santos e Victor Valar discutiram o risco de sobreposição de dados caso um usuário possua múltiplos Loan Application IDs associados ao mesmo perfil no Mixpanel. Para evitar que o histórico seja substituído, concluiu-se que, além do uso no perfil, enviar o identificador dentro de eventos específicos é uma medida prudente para garantir filtros precisos e manter a integridade dos dados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=FRr07mpE07mm3ikjaGekDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
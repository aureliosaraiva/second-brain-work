# **ð Observações**  

 jun. 26, 2026

## **Novo AE \<\> dados**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Kauann Henrique De Oliveira](mailto:kauann.oliveira@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Ana Peres](mailto:ana.peres@creditas.com.br) [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Damares Gois~~](mailto:damares.gois@creditas.com) [~~Felipe Garcia De Oliveira~~](mailto:felipe.garcia@creditas.com)

Anexos [Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjA2MjVUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit)

  
  

### **Resumo**

Reunião de integração de esteiras e estratégia de dados para o produto TopUp com alinhamento de modelagem.  
  
**Integração e Eventos Técnicos**  
A equipe planeja unificar a análise de crédito em uma estrutura de eventos única. A emissão de eventos reais de rejeição ocorrerá após a integração total no novo orquestrador.  
  
**Estratégia de Dados TopUp**  
A coexistência de origens de dados será mantida durante a migração para a nova arquitetura. A identificação de clientes TopUp ocorrerá através do campo de tipo de operação na estrutura da Low Application.  
  
**Eficiência e Modelagem Analytics**  
O detalhamento de casos de uso é essencial para otimizar a modelagem de dados e custos de processamento. Ficou decidido incluir o valor do crédito aprovado nos eventos de criação de etapas.

  
  

### **Próximas etapas**

  - \[Rodrigo Silva De Carvalho\] Clarificar fluxo TopAP: Definir a arquitetura e o fluxo de migração para o TopAP entre a esteira atual e a nova para alinhar as partes envolvidas.
  - \[Daniely Luz Santos\] Agendar reunião Databix: Reunir-se com o Rodrigo na próxima semana para discutir a viabilidade e os testes da ferramenta Databix.
  - \[Lucas Satiro\] Detalhar casos de uso: Realizar reunião com a Daniely para detalhar os casos de uso específicos da nova estrutura de dados visando otimizar a modelagem.
  - \[Renan Santos\] Implementar valor aprovado: Disponibilizar o valor do crédito aprovado nos eventos da esteira nova conforme solicitado para comunicação com o cliente.
  - \[O grupo\] Finalizar casos de uso: Compilar e entregar os casos de uso da nova estrutura de dados para a Daniely até a próxima quarta-feira.
  - \[Renan Santos\] Incluir valor no step created: Adicionar o valor de crédito aprovado nos eventos de step created permitindo que o dado seja nulo quando aplicavel.
  - \[Vinicius Gomes Felipe\] Validar fluxo transacional: Comunicar ao Felipe o funcionamento dos dois steps do fluxo transacional para validar a necessidade de fluxos de exceção.
  - \[Tatiana Nogueira\] Avaliar viabilidade projeto: Reunião com a Dani para alinhar expectativas do projeto e realizar a avaliação de viabilidade técnica.

  
  

### **Detalhes**

  - **Integração de PQ e AC na Nova Esteira**: Renan Santos esclareceu que, atualmente, o orquestrador não processa a etapa de Pré-Qualificação (PQ), motivo pelo qual não existe uma etapa de rejeição na nova esteira. A equipe planeja, futuramente, unificar a análise de crédito em uma estrutura de eventos única que contemple tanto a PQ quanto a AC (Análise de Crédito).
  - **Tratamento de Eventos de Rejeição**: Marina Prevot e Renan Santos discutiram a emissão de eventos. Ficou esclarecido que, embora a pequena esteira emita atualmente um evento como um procedimento de controle ("fake"), a implementação de eventos de rejeição reais ocorrerá quando o processo for totalmente integrado ao novo orquestrador.
  - **Estratégia de Dados para TopUp**: Tatiana Nogueira introduziu a necessidade de estruturação de dados para o produto "TopUp". Daniely Luz Santos explicou que o cálculo de pré-aprovados é realizado pelo time do "Tega", e que o foco da discussão é o acompanhamento do funil e da experiência do cliente nessa jornada.
  - **Coexistência de Fontes de Dados para TopUp**: Vinicius Gomes Felipe e Daniely Luz Santos confirmaram que, durante a migração para a nova arquitetura, duas origens de dados precisarão coexistir. A tabela "Tempestes", gerida pelo time de Estratégia de Crédito, continuará sendo utilizada para a busca de pré-aprovados enquanto a nova arquitetura é desenvolvida.
  - **Arquitetura e Handoff do Fluxo TopUp**: Tatiana Nogueira e Rodrigo Silva De Carvalho discutiram a necessidade de eliminar processos manuais, como o uso de planilhas, na nova estrutura de TopUp. Rodrigo Silva De Carvalho assumiu a responsabilidade de revisar o fluxo de handoff da esteira antiga para a nova, visto que a arquitetura ideal ainda não foi finalizada.
  - **Rastreamento da Experiência e Funil TopUp**: Daniely Luz Santos, Tatiana Nogueira e Lucas Satiro abordaram como rastrear o funil de TopUp. A equipe definiu que a identificação de clientes TopUp ocorrerá através da estrutura da "Low Application" (LAP), utilizando um campo de "tipo de operação".
  - **Necessidade de Definição de Casos de Uso**: Daniely Luz Santos ressaltou a importância de as equipes detalharem os casos de uso para cada dado solicitado. Ao entender exatamente para quais relatórios ou análises os dados serão utilizados, a equipe de dados pode realizar a modelagem e o cruzamento de tabelas de forma mais eficiente, reduzindo a complexidade de consultas e custos de processamento.
  - **Modelagem de Dados e Eficiência**: Daniely Luz Santos explicou que, ao conhecer os casos de uso, é possível criar tabelas já cruzadas, evitando que cada pessoa precise repetir cruzamentos complexos individualmente. O objetivo é tornar a modelagem agnóstica e eficiente, permitindo que a equipe de análise consuma os dados diretamente através de consultas simplificadas.
  - **Status da Análise de Dados para Analytics Growth**: Vinicius Gomes Felipe e Daniely Luz Santos conversaram sobre o status das tabelas de "Analytics Growth" e "Lead Returning". Ficou estabelecido que o trabalho de modelagem para essas tabelas já está em andamento, visando substituir os processos atuais que utilizavam tabelas temporárias.
  - **Identificação de TopUp na Estrutura de Dados**: Renan Santos e Daniely Luz Santos esclareceram que a marcação de TopUp estará disponível na estrutura da "Low Application" (LAP). A informação não será um parâmetro booleano em todos os eventos, mas sim um campo de "tipo de operação" (utilizando uma enumeração) gravado na "Low Application" a partir da versão 4.
  - **Planejamento para Definição dos Casos de Uso**: Tatiana Nogueira solicitou que as equipes finalizassem o detalhamento dos casos de uso para garantir o planejamento do terceiro trimestre. Daniely Luz Santos e Lucas Satiro planejaram uma reunião de 30 minutos para alinhar esses requisitos técnicos.
  - **Inclusão do Valor de Crédito Aprovado**: Marina Prevot e Tatiana Nogueira destacaram a necessidade de disponibilizar o valor do crédito aprovado em tempo real para comunicação via CRM. Renan Santos concordou em incluir essa informação no evento de criação de etapa ("step created"), observando que o campo poderá ser nulo em cenários onde o valor não se aplica.
  - **Fluxo de Aprovação Automática versus Backoffice**: Vinicius Gomes Felipe questionou a distinção entre eventos de aprovação automática e aprovação via backoffice. Tatiana Nogueira explicou que o valor do crédito pode variar após a análise de backoffice (por exemplo, em casos de home equity), e que a comunicação ao cliente precisará ser ajustada conforme essas atualizações, mantendo o valor na estrutura do evento para garantir consistência.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=C_PtTnS7mxsU2jfWFWMEDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
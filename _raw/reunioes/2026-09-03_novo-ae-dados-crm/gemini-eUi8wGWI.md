# **ð Observações**  

 set. 3, 2026

## **Novo AE \<\> Dados & CRM**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Weverton De Souza Cruz](mailto:weverton.cruz@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br) [~~Ana Peres~~](mailto:ana.peres@creditas.com.br) [~~Matheus Andrade~~](mailto:matheus.andrade@creditas.com) [~~Damares Gois~~](mailto:damares.gois@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Felipe Garcia De Oliveira~~](mailto:felipe.garcia@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Novo AE \<\> Dados & CRM](https://calendar.google.com/calendar/event?eid=cmRrMzkxcGp0bzVpdThuZWY0N3A2ZDhiMnZfMjAyNjA5MDNUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk)

  
  

### **Resumo**

Reunião definiu classificações de dados sensíveis e abordou o progresso das tabelas canônicas e requisitos operacionais.  
  
**Classificação de Dados PII**  
A equipe alinhou os campos conforme a Lei Geral de Proteção de Dados. Decidiu-se classificar os motivos de crédito e descarte, além do valor solicitado, como informações sensíveis.  
  
**Status Tabelas Canônicas**  
O desenvolvimento das tabelas canônicas segue em andamento, apesar da formalização contratual pendente. A estrutura do banco foi otimizada para evitar a criação excessiva de linhas.  
  
**Requisitos da Esteira**  
Discutiu-se a necessidade de maior visibilidade sobre canais de atendimento específicos do produto Auto. O foco recaiu sobre a metrificação precisa do tempo e custo de atendimento.

  
  

### **Decisões**

## **Alinhada**

  - **Definição de classificação de campos (PII)** Os campos 'Purpose' (motivo do crédito) e 'Discard' (motivo da recusa) são classificados como dados sensíveis (PII), com concordância mútua sobre a lista geral de campos apresentada.

  
  

### **Próximas etapas**

  - \[Weverton De Souza Cruz\] Validar PII: Confirmar e formalizar as definições de dados sensíveis na planilha de campos apresentada.
  - \[Weverton De Souza Cruz\] Definir Tabela Automotivo: Esclarecer onde serão armazenadas as informações específicas da esteira de automotivo.
  - \[Weverton De Souza Cruz\] Definir Metrificação Atendimento: Informar sobre a metodologia de rastreamento do canal de atendimento do cliente entre autosserviço, IA ou consultor.

  
  

### **Detalhes**

  - **Início da Reunião e Definição de Pauta**: Weverton De Souza Cruz iniciou a gravação da reunião para garantir que pudessem consultar as informações posteriormente. Lucas Satiro e Weverton De Souza Cruz conversaram, e foi estabelecido que Tatiana Nogueira acompanharia a reunião sem apresentar uma pauta específica.
  - **Definição de Dados Sensíveis (PII)**: Weverton De Souza Cruz apresentou uma tabela para classificar campos como Informações de Identificação Pessoal (PII), buscando alinhar as definições com regulamentações semelhantes à Lei Geral de Proteção de Dados (LGPD).
  - **Classificação de Dados de Oferta e Ativos**: Ao analisar os campos, Weverton De Souza Cruz e Lucas Satiro discutiram o "Asset ID" e o "Select Offer". O "Asset ID" foi identificado como um identificador interno, enquanto o "Select Offer" foi classificado como não sensível, pois representa uma seleção potencial do cliente e não uma escolha confirmada.
  - **Sensibilidade dos Motivos de Crédito e Descarte**: Weverton De Souza Cruz e Lucas Satiro concordaram em classificar os campos "Purpose" (motivo pelo qual o cliente busca crédito) e "Discard Reason" (motivo de descarte da proposta) como dados sensíveis, pois esses campos podem revelar situações pessoais do cliente.
  - **Classificação de Demais Campos**: Outros campos foram revisados: "Request Amount" foi definido como sensível, enquanto os campos "Status", "Current Step", "Prioritized for Fidic" (campo de controle interno) e "Version" foram classificados como não sensíveis. Lucas Satiro concordou com as definições apresentadas para estes itens.
  - **Status das Tabelas Canônicas**: Lucas Satiro questionou o progresso das tabelas canônicas, especificamente sobre as tabelas "Origination Loan Application" e "Application Step". Weverton De Souza Cruz informou que, embora o contrato com o Data Bridge ainda não esteja formalizado, o desenvolvimento está em andamento. Weverton De Souza Cruz esclareceu que a estrutura do banco de dados não criará linhas excessivas caso o cliente não avance de etapa.
  - **Requisitos da Esteira de Auto**: Lucas Satiro expressou preocupação com atributos específicos do produto "Auto" que não estão presentes nas etapas gerais, e a necessidade de visibilidade sobre os canais de atendimento, como autoatendimento, inteligência artificial ou consultores.
  - **Acompanhamento sobre Canais de Atendimento**: Weverton De Souza Cruz reconheceu a importância de rastrear os canais de atendimento para metrificar o tempo de atendimento e o custo. Weverton De Souza Cruz se comprometeu a revisar as anotações sobre esse requisito e enviar uma resposta para Lucas Satiro via Slack até o final do dia seguinte.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=7iBFoP4k0hZ2w4SFz_p9DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
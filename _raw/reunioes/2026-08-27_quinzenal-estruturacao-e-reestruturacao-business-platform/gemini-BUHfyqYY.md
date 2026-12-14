# **ð Observações**  

 ago. 27, 2026

## **Quinzenal Estruturação e Reestruturação \<\> Business Platform**

convidado [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Quinzenal Estruturação e Reestruturação \<\> Business Platform](https://calendar.google.com/calendar/event?eid=OW83a2EzODEycmYxc2oxZGZxaXNvajA2cGlfMjAyNjA4MjdUMTczMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Iniciativas Nova Arquitetura AE + Épico OL-810](https://docs.google.com/spreadsheets/d/1fJvIDdFiVSFbKCQ14vamflpUP8iJBGB-H9FiTGSIyrY/edit?usp=drivesdk)

  
  

### **Resumo**

Reunião de alinhamento sobre reestruturação contratual e integração técnica com definição de responsabilidades entre squads.  
  
**Alinhamento sobre reestruturação**  
Discussão focou na sinergia entre squads sobre a reestruturação e a revisão de dados de débitos. Ficou decidido que a equipe de reestruturação assumirá os ajustes necessários nas quatro minutas contratuais.  
  
**Regras de cálculo e política**  
Debate sobre a localização das regras para cálculo de tag e tarifa de cadastro. Identificou-se divergência sobre se a lógica pertence ao time de pricing ou à política de crédito.  
  
**Configuração de contratos dinâmicos**  
Análise sobre a inclusão de campos dinâmicos e metadados nos templates de contrato. Preocupação manifestada quanto à sobrecarga da engenharia na adaptação descentralizada de minutas para formato HTML.

  
  

### **Decisões**

## **Alinhada**

  - **Responsabilidade da squad NR pelas minutas** A equipe de reestruturação (NR) é definida como responsável por realizar as atualizações nas quatro minutas (CCB, filhote, aditivo e cartões) para incluir as informações de tag.
  - **Responsabilidade pela subida de templates** A squad de contratos assume a responsabilidade pela subida de templates na nova esteira, uma vez que o time de componentes não executará esta tarefa.
  - **Localização da regra de negócio da tag** As regras de negócio referentes à tag, como a lógica de prazo de 90 dias para top-up, devem residir na política de crédito em vez do sistema de Pricing.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=scC8K9MTgiTokGngiCJNDxIROBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=scC8K9MTgiTokGngiCJNDxIROBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[NR\] Atualizar minutas: Incluir a informacao de tag nas 4 minutas de contrato.

  
  

### **Detalhes**

  - **Alinhamento de Demandas e Restruturação**: Tatiana Nogueira iniciou comentando sobre um material em preparação para um checkpoint com Gabi e Nalu, levantando se havia sinergia entre as squads quanto a tópicos de reestruturação. Renan Santos apontou que a equipe está lidando com a tela de revisão de dados de débitos, uma entrega originalmente atribuída ao time de reestruturação que foi agrupada com a squad atual. Além disso, Renan Santos mencionou um aviso enviado por Gu sobre a necessidade de o template de contratos ser subido com a tag ativada.
  - **Responsabilidade sobre Minutas de Contrato e Unidade de Negócio**: Tatiana Nogueira explicou que direcionou para a equipe de reestruturação (NR) os ajustes necessários nas quatro minutas — mãe, filhote, aditivo e cartões — para incluir a informação de tag. Renan Santos e Ronaldo Dias discutiram sobre quem deve subir o template do contrato, pontuando que, na nova esteira, enquanto não há uma Unidade de Negócio (BU) dedicada para esse papel, a responsabilidade recae sobre a equipe de componentes ou sobre a squad interessada, como no caso da reestruturação. Ronaldo Dias esclareceu que a área jurídica ou de negócios especifica o contrato, enquanto a engenharia o transforma em HTML com variáveis para subida no sistema.
  - **Regras para o Cálculo de Tag e Tarifa de Cadastro**: Tatiana Nogueira levantou dúvidas sobre onde devem residir as regras de cálculo da tag e da Tarifa de Cadastro (TC), detalhando cenários onde os valores vêm preenchidos ou zerados, como no caso de um top-up inferior a 90 dias, onde tanto a TC quanto a tag ficam zeradas. Ronaldo Dias sugeriu inicialmente que a lógica deveria ficar em Pricing, pois o serviço calcula os valores e os cenários de zeragem. Renan Santos argumentou que a zeragem condicional por prazo é uma regra de política de crédito que deve ser repassada como parâmetro, e não calculada diretamente por Pricing sem diretrizes, concordando que o ideal é que a política de crédito retorne esses parâmetros para o consumo posterior.
  - **Configuração de Variáveis, Metadados e Erros em Produção de Contratos**: Renan Santos questionou o processo de inclusão de novos campos dinâmicos nas minutas de contrato. Ronaldo Dias explicou que, dependendo da origem do dado, como tags vindas de Pricing, o processo é automatizado por contratos, mas também é possível enviar variáveis por parâmetro na requisição do contrato de forma transparente. Ronaldo Dias detalhou que, ao criar um template, envia-se um arquivo HTML junto com um objeto de metadados contendo as variáveis de entrada, o que dispensa alterações de código. Para ilustrar a importância da configuração correta, Ronaldo Dias relatou um erro anterior da equipe de Benefícios em produção, onde esqueceram de atualizar o mapeamento de metadados, resultando em dados vazios nos contratos. Por fim, Renan Santos expressou preocupação sobre a sobrecarga de a engenharia ter que adaptar minutas para HTML de forma descentralizada.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=scC8K9MTgiTokGngiCJNDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
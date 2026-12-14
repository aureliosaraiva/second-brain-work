# **ð Observações**  

 jul. 8, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA3MDhUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião definiu a lógica técnica para fluxos de refluxo e a distinção entre análises e etapas.  
  
**Definição técnica do refluxo**  
O sistema tratará o refluxo como nova etapa pendente identificada pelo tipo de resolução no backoffice. Três tipos de resolução foram confirmados para distinguir descartes e ações internas.  
  
**Sincronização entre sistemas**  
Decidiu-se identificar o refluxo através da análise do histórico de IDs no sistema. Front-end utilizará essas informações para exibir telas intermediárias adequadas na Hub do usuário.  
  
**Mapeamento de formalização**  
Equipes acordaram investigar se a etapa de formalização exige uma tarefa dedicada. O sistema utilizará mapeamento para exibir nomes amigáveis no backoffice.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Discutir telas intermediárias: Discutir com a equipe de design a implementação das telas intermediárias de refluxo e definir se o componente deve manter o fluxo sequencial ou integrar novas rotas.
  - \[Renan Santos\] Validar status de refluxo: Analisar a viabilidade técnica de utilizar um status de refluxo no fluxo de trabalho, comparando com a opção de criar um novo campo ou flag.
  - \[Kauan Takeda\] Pesquisar formalizacao: Verificar se existe um time ou definicao de tarefa para a etapa de formalizacao, possivelmente consultando o Aurelios.

  
  

### **Detalhes**

  - **Definição de Fluxo de Refluxo**: Renan Santos explica que o refluxo ocorre quando uma etapa anteriormente concluída precisa voltar para o status pendente. É importante notar que, no sistema LAP, o refluxo não é tratado como um status específico, mas sim como a criação de uma nova etapa pendente.
  - **Distinção entre Step e Análise**: Kauan Takeda e Renan Santos esclarecem a terminologia para evitar ambiguidades durante as discussões técnicas: "step" refere-se à etapa do fluxo de trabalho, enquanto "análise" refere-se à decisão assistida.
  - **Responsabilidades no Backoffice e Orquestrador**: Gustavo Bertolino detalha a divisão de tarefas: a equipe está ajustando o backoffice para permitir a listagem de motivos de aprovação ou rejeição, enquanto Vinicius Rodrigues trabalha no orquestrador para que este reconheça os IDs de motivo e identifique se a ação se refere a um refluxo ou um descarte.
  - **Identificação de Rejeição e Refluxo**: Vinicius Rodrigues e Gustavo Bertolino definem que um lead rejeitado no backoffice pode seguir dois caminhos: o descarte ou o refluxo, onde a pessoa usuária é solicitada a coletar documentos novamente. O status da etapa permanece como "rejected", mas o sistema utiliza o campo "resolution type" para distinguir entre os cenários.
  - **Tipos de Resolução**: Gustavo Bertolino confirma que existem três tipos de resolution type operacionais: "customer" (refluxo para o cliente), "internal" (refluxo para ação interna) e "discarded" (descarte do lead).
  - **Propagação da Informação de Refluxo**: Renan Santos sugere a implementação de um campo booleano na etapa para indicar que ela é um refluxo, visando facilitar a identificação pelo front-end. A discussão levanta a necessidade de o front-end distinguir entre um primeiro "pending" e um "pending" gerado por refluxo para ajustar a interface da Hub.
  - **Sincronização entre Back-end e Front-end**: Vinicius Rodrigues e outros participantes discutem a viabilidade de utilizar um status de "reflow" em vez de criar um novo campo, visando simplificar a lógica para o front-end, embora Renan Santos recorde que decisões anteriores preferiram usar a especificação da análise para essa finalidade.
  - **Experiência do Usuário e Telas Intermediárias**: Mateus Alcova expressa preocupações sobre como a pessoa usuária final percebe o refluxo na jornada sequencial. Renan Santos explica que a Hub exibirá telas intermediárias específicas para pendências antes de prosseguir para o componente seguinte.
  - **Priorização de Tarefas de Refluxo**: Kauan Takeda questiona como identificar um refluxo para fins de priorização. Renan Santos e Gustavo Bertolino concluem que a forma mais eficaz é analisar o histórico de análises; se houver uma análise anterior de mesma natureza para a mesma etapa, o sistema identifica que se trata de um refluxo.
  - **Processo de Identificação de Histórico**: Vinicius Rodrigues enfatiza que cada análise possui um ID único. Se existirem múltiplas análises (uma rejeitada e outra pendente) para a mesma etapa, o sistema consegue identificar o refluxo através dessa comparação.
  - **Escopo do Refluxo e Fluxos Futuros**: Renan Santos clarifica que o refluxo ocorre quando a pessoa usuária precisa refazer uma tarefa, voltando no fluxo. Vinicius Rodrigues nota que cenários mais complexos, como renegociações após aprovação, ainda não foram exaustivamente testados, focando-se no momento na rejeição e pendência.
  - **Mapeamento de Nomenclatura para Formalização**: Kauan Takeda solicita esclarecimentos sobre o nome da "análise de formalização". Gustavo Bertolino explica que o sistema realiza um "de-para" onde a tarefa de back-end herda o nome da etapa, mas o backoffice possui uma inteligência de mapeamento para nomes mais amigáveis, como "veículo inspection backoffice" para "vistoria".
  - **Investigação da Etapa de Formalização**: Gustavo Bertolino e Kauan Takeda acordam em investigar se existe uma etapa de formalização específica que necessite de uma tarefa dedicada ou se as equipes devem atuar sobre as tarefas existentes de vistoria, renda e residência, com a intenção de revisitar o tema em reuniões futuras.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=sSA-oyezM_jvsZc5s_uLDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
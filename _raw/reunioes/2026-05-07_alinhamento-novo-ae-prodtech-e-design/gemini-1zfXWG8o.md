# ð Observações  

 mai. 7, 2026

## Alinhamento Novo AE \[prodtech e design\]

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=NnNwNjJwMzQ2Y3NqNGI5aDcxZ2o2YjlrNzBvbTRiYjI2Z3NqOGJiMjZsZ202b2htNzByNjJjYjJjZ18yMDI2MDUwN1QxMzMwMDBaIHJlbmFuLnNhbnRvczJAY3JlZGl0YXMuY29t) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### Resumo

A equipe debateu fluxos manuais de crédito e estratégias de automação para melhorar a conversão do funil.  
  
**Simplificação de fluxo crédito**  
A equipe decidiu manter fluxos manuais simples via Slack em vez de implementar um comitê formal complexo. O comitê será tratado como uma tarefa simples no sistema atual.  
  
**Dados e funil conversão**  
Foi identificado um gargalo nas isenções iniciais que impede a visualização da oferta. Dados sobre ofensores e a cascata de elegibilidade serão apresentados para otimizar o processo.  
  
**Estratégia para originação**  
A proposta é ativar o perfil ouro na esteira para aumentar a originação em 3.5 milhões. A equipe focará em ajustar a régua de relacionamento via CRM.

  
  

### Próximas etapas

  - \[Lucas Satiro\] Preparar Slides: Ajudar Tatiana Nogueira a inserir resultados e ofensores no slide de apresentação do GT.
  - \[Renan Santos\] Preparar Slide: Ajudar Tatiana Nogueira a incluir no slide o caso de cliente que quase finalizou a jornada de contratação.
  - \[Lucas Satiro\] Agendar Reunião: Marcar reunião de 30 minutos com Ronaldo Dias para discutir dados da base LAP. Entender melhor a estrutura para conseguir construir métricas de funil.
  - \[Lucas Satiro, Ronaldo Dias\] Obter Dados: Compilar dados de elegibilidade do novo Auto C para construir cascata de leads perdidos. Entender quantos estão caindo em cada etapa (donos, renda estável).
  - \[Tatiana Nogueira\] Puxar Régua: Puxar desenvolvimento da régua relacional com o time de CRM. Implementar comunicação para reengajar usuários que pararam na esteira.

  
  

### Detalhes

  - **Discussão sobre "Core Components" e o Comitê de Crédito**: A equipe iniciou a reunião discutindo a pauta de "Core Components" e a definição de \*owners\* para o comitê. Eles concordaram que as tarefas específicas já estão alinhadas, como as de vistoria e de renda. A principal questão em aberto é quem seria responsável pelo comitê de crédito, especialmente em casos de \*gray zone\* na análise.
  - **\*\*Simplificação do Fluxo para Casos de \*Gray Zone\*\*\***: Aurelio Saraiva sugeriu que a equipe não deve se preocupar excessivamente com a implementação formal de um comitê neste momento, pois a opção de comitê não será necessária inicialmente. A recomendação é focar em derivar para uma \*gray zone\* e gerar uma tarefa, permitindo que o responsável resolva a questão manualmente (por exemplo, via Slack com um líder) se houver necessidade de exceção. A equipe considerou que criar fluxos complexos no \*backoffice\* para validações manuais pode aumentar o escopo de trabalho desnecessariamente, dado que se busca automatizar a maioria dos processos.
  - **Alternativas para Processos de Exceção e Alçada**: Eles exploraram como lidar com exceções sem um comitê formalizado, sugerindo que o analista, ao identificar uma exceção, "penderia" a tarefa para alguém com alçada, que por sua vez daria a aprovação/rejeição no sistema, sem a necessidade de um comitê. Contudo, Ronaldo Dias expressou preocupação com a complexidade de tornar o processo 100% sistêmico, como no caso de exigir que líderes como Rômulo operem no \*backoffice\* para aprovações. A equipe concordou em manter os fluxos de validação manuais mais simples por enquanto, delegando a comunicação (como em casos de tickets acima de R$ 50.000) para o Slack.
  - **Proposta de Comitê como Nova Tarefa Simples**: Ronaldo Dias sugeriu um meio-termo, onde o comitê seria representado como "apenas mais uma tarefa" no sistema. O \*output\* de uma tarefa inicial poderia ser a opção "enviar para comitê", que o orquestrador transformaria na criação de uma nova tarefa chamada "Comitê", simplificando a implementação sem a necessidade de um desenvolvimento robusto. Aurelio Saraiva concordou que essa abordagem fazia sentido e estava dentro do fluxo de trabalho atual.
  - **Conclusão sobre o Fluxo de Comitê e Esforço de Desenvolvimento**: A conclusão foi de que, por enquanto, a equipe deve seguir com a proposta de menor esforço possível para evitar a criação de um comitê formal, dado que o objetivo é automatizar ao máximo o processo. Eles decidiram simplificar, usando a estrutura existente para que o fluxo manual ocorra externamente, sem grandes alterações no sistema. Este raciocínio levou Tatiana Nogueira a refletir sobre o custo-benefício de desenvolver componentes no portal de operações (como os de vistoria e residência) para um volume de casos que se espera automatizar em grande parte.
  - **\*\*Discussão sobre a Taxa de Isenção e Esforço em Componentes de \*Backoffice\*\*\***: A equipe discutiu as taxas de isenção atuais para processos como o de residência, questionando se o esforço de criar componentes no \*backoffice\* se justifica quando o objetivo é atingir 90% de isenção. Ronaldo Dias informou que a taxa de aprovação atual é de cerca de 50%, desmentindo a taxa de 90% de isenção mencionada anteriormente, reforçando a necessidade do componente de residência. Renan Santos alertou sobre o argumento de que criar um novo \*backoffice\* com os mesmos problemas do anterior deve ser evitado, e que qualquer simplificação manual deve ser bem justificada.
  - **Alinhamento da Pauta para o GT (Grupo de Trabalho)**: Tatiana Nogueira propôs que a equipe leve dados sobre os \*offenders\* (fatores que impedem o avanço na esteira), como a ausência de "perfil ouro" ou a não isenção de vistoria, para o GT de amanhã. Lucas Satiro complementou que o líder do GT, Esperanzino, queria ver dados de elegibilidade, entendendo a cascata de onde os \*leads\* estão caindo (por não serem donos ou por não terem renda estável), e um funil mais granular, focado nas telas e não apenas no macrofunil. Lucas Satiro também pediu ajuda para obter esses dados da base LAP.
  - **Desafios e Métricas de Conversão do Funil**: Ronaldo Dias expressou preocupação de que olhar apenas para as telas pode ofuscar o verdadeiro gargalo, que são as isenções iniciais que não têm tela visível. A equipe discutiu por que, mesmo superando as isenções, os clientes não escolhem a proposta, levantando a dúvida se o cliente viu a oferta ou parou antes do contrato. Renan Santos informou que, dos 33 clientes que tiveram \*status\* para ver a oferta, um volume bem menor a visualizou de fato.
  - **Sugestões para Acelerar a Originação e Engajamento de Clientes**: Tatiana Nogueira sugeriu aumentar a proposta no GT de amanhã para ligar 100% do perfil ouro na esteira, enquanto o componente de cartões não é liberado, pois a expectativa é que isso represente um aumento de 3,5 milhões na originação. Ronaldo Dias concordou com a proposta e mencionou que o ajuste na comunicação (trigger de mensagem) já surtiu algum efeito, com três clientes avançando no dia anterior. Eles planejam criar uma "régua relacional" com o CRM para engajar usuários que pararam na esteira.
  - **Próximos Passos e Agenda para o GT**: A equipe concluiu que a régua de comunicação e o \*timeout\* estavam com problemas e que, após a correção, uma pesquisa de jornada com clientes que abandonaram o processo poderia ser considerada. Eles planejaram se reunir novamente mais tarde, envolvendo Renan Santos, para finalizar os slides do GT, incluindo os ofensores, a cascata de elegibilidade e o caso de um cliente que quase finalizou a jornada. Lucas Satiro agendaria um horário com Ronaldo Dias para alinhar os dados da base LAP .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=b2oBZeYyw0gBYHhJtw2sDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
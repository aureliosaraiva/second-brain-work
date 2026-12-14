# ð Observações  

 jun. 8, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA2MDhUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Gravação](https://drive.google.com/file/d/1kH-oN8vZmHdcP8o7eYZXBEk5BTqgvuuK/view?usp=drive_web) 

  
  

### Resumo

Reunião definiu a integração técnica de componentes de vistoria e alterou a nomenclatura de rotas e fluxos.  
  
**Planejamento e nomenclatura técnica**  
O plano de inclusão de 3 componentes de vistoria foi estruturado em fases. A rota de vistoria foi renomeada para Análise da garantia para melhorar a clareza.  
  
**Lógica técnica de fluxos**  
A validação de isenção foi alterada para assíncrona, eliminando bloqueios desnecessários na proposta. O sistema utilizará o Backend For Frontend para gerenciar estados e ordens de exibição dos componentes.  
  
**Arquitetura de validação futura**  
Discussões focaram na escalabilidade da arquitetura e na flexibilidade entre processos manuais e automáticos. O modelo atual favorece a implementação de lógica condicional para lidar com casos complexos.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Marcelo Rodrigues (Marcelinho)\] Atualizar nome rota: Renomear a rota vistoria para analise de garantia no sistema.
  - \[Marcelo Rodrigues (Marcelinho)\] Configurar componente web: Importar o componente widget de analise de garantia no customer journey web. Cadastrar o step no BFF com ID e rota definidos.
  - \[Marcelo Rodrigues (Marcelinho)\] Definir ordem exibicao: Definir a ordem correta de exibicao do step de analise de garantia no arquivo auto steps.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar comportamento carregamento: Remover ou reordenar a validacao de isencao da lista de atividades automaticas. Ajustar o comportamento do carregamento para evitar esperas infinitas.
  - \[Marcelo Rodrigues (Marcelinho)\] Remover skip: Remover o skip da lista de atividades automáticas que exibe o status de carregamento.
  - \[O grupo\] Revisar experiência: Discutir com o time de design a necessidade de uma interface específica para o final da esteira.
  - \[Marcelo Rodrigues (Marcelinho)\] Atualizar descrição de tarefa: Ajustar o texto da tarefa OL292 para tornar a descrição do fluxo de pendências mais clara.

  
  

### Detalhes

  - **Visão Geral das Entregas de Vistoria**: Marcelo Rodrigues (Marcelinho) apresentou o plano para a inclusão dos três componentes de vistoria (vistoria, documento de residência e renda) na esteira atual, dividindo as entregas em três fases e priorizando inicialmente a tarefa de vistoria.
  - **Integração Técnica dos Componentes**: A implementação técnica exige que os componentes criados pelo time de usuários sejam importados no \`customer journey web\`, envolvendo ajustes nos \`steps schemas\` e cadastro de ID e rotas no \`BFF\`, diferenciando claramente as tarefas de front-end das de back-office.
  - **Definição de Nomenclatura e Rotas**: Após discussão sobre a terminologia "vistoria", o grupo entrou em consenso para renomear a rota para "Análise da garantia", visando uma nomenclatura mais clara para o cliente final.
  - **Lógica de Status e BFF**: O \`BFF\` gerenciará a mudança de estado (de \`Not Started\` para \`Pending\`) e o front-end identificará automaticamente o status \`Pending\` para exibir o componente correspondente, conforme mapeado por Renan Santos e Mateus Alcova.
  - **Acesso aos Componentes e Widgets**: Foi discutido que o acesso aos componentes ocorrerá via redirecionamento de fluxo e não por rota direta. O grupo explorou futuramente a necessidade de links independentes para biometria e outros widgets, alinhando-os ao conceito de \`auto\_equity\`.
  - **Ordem dos Steps no Orquestrador**: Marcelo Rodrigues (Marcelinho) e Mateus Alcova confirmaram que a ordem de exibição é garantida pela ordem dos objetos no código JavaScript, sendo necessário replicar essa ordem corretamente nos arquivos de configuração do orquestrador.
  - **Mudança no Fluxo de Validação de Isenção**: A regra de \`skip validation\` foi alterada de síncrona para assíncrona, eliminando o bloqueio da proposta. Agora, caso o lead seja rejeitado, o sistema criará a tarefa de vistoria em vez de descartar o lead, reduzindo a fricção e melhora a experiência do usuário.
  - **UX e Redução de Fricção**: Com o objetivo de evitar pedidos desnecessários de documentos, o time de design optou por adiar a solicitação do comprovante de renda, caso não seja obrigatório, permitindo que o fluxo prossiga enquanto outras validações ocorrem em paralelo.
  - **Comportamento do Estado no Orquestrador**: O sistema tratará a ausência de um step como inexistente até que a validação termine. Se a validação estiver pendente, o fluxo criará o step, mantendo a experiência fluida mesmo com possíveis inversões de ordem caso o processamento atrase.
  - **Ajustes na Tela de Processamento de Dados**: O grupo discutiu a necessidade de refatorar a lógica da tela "processando dados" (\`processing data\`), evitando que o usuário fique em um loading infinito se não houver uma tarefa pendente do cliente ou se a etapa depender de ação manual.
  - **Experiência de Final de Esteira**: Foi identificado que a tela de carregamento atual pode não ser adequada para o final do fluxo, onde a formalização depende de ação manual. Marcelo Rodrigues (Marcelinho) e Renan Santos concordaram em criar uma tarefa separada para revisar a experiência do usuário nesse cenário específico.
  - **Refatoração da Lista de Atividades Automáticas**: Renan Santos sugeriu remover a lista fixa de steps de processamento, passando a exibir o loading apenas quando não houver uma tarefa de cliente pendente, o que foi considerado um teste válido pelo grupo para simplificar a lógica.
  - **Discussão sobre o Hub**: Mateus Alcova pontuou que o componente de Hub deve ser considerado no mapeamento de status, embora tenha um comportamento distinto de fluxo, servindo como uma tela fora do controle sequencial tradicional.
  - **Planejamento de Tarefas e Mapeamento**: O time acordou em mapear todos os status para exibir os componentes corretamente, mantendo condicionais para evitar exibição de etapas \`Not Started\`. Marcelo Rodrigues (Marcelinho) e a equipe planejaram a criação de novas tarefas para a remoção do \`skip validation\` da lista de atividades automáticas e para a revisão da experiência de usuário.
  - **Implementação de Fluxo Assíncrono no Backend**: A estratégia de backend foca em tornar o \`skip validation\` assíncrono. Em vez de bloquear o fluxo para a proposta, o sistema criará a tarefa \`Vehicle Inspection Collecting Customer\` como \`pending\`, permitindo que o processo continue enquanto a vistoria é realizada.
  - **Lógica de Espera (Wait For) no Orquestrador**: Para evitar erros que interrompem o fluxo (exceptions por rejeição), será implementado um helper \`wait\_for\_skip\_validation\` que tratará resultados rejeitados de forma não bloqueante, permitindo o join do processamento apenas no final da cadeia.
  - **Abordagem Futura para Validações (Manual vs. Automático)**: O grupo debateu que, para o futuro, o sistema deve ser agnóstico quanto ao método de validação (IA, manual ou automático). Marcelo Rodrigues (Marcelinho) esclareceu que o foco atual é a vistoria manual, mas o design das tarefas permitirá a escalação para back-office ou processamento automático em versões subsequentes.
  - **Acoplamento na arquitetura do fluxo**: Vinicius Rodrigues manifestou preocupação sobre a estrutura do sistema estar excessivamente acoplada ao cenário atual de isenção vinculado ao backoffice, questionando a complexidade de futuras alterações caso um sistema automático fosse integrado. Marcelo Rodrigues (Marcelinho) explicou que a arquitetura atual permite adaptação, onde a integração de uma análise automática seria possível inserindo uma etapa antes do backoffice, mantendo o backoffice como um destino opcional caso a análise retorne um status de zona cinzenta ("greyzone").
  - **Abordagem de design de tarefas**: Vinicius Rodrigues defendeu uma abordagem mais desacoplada, onde as etapas seriam independentes do tipo de tarefa, funcionando por parametrização baseada na conclusão ou rejeição de um passo anterior. Marcelo Rodrigues (Marcelinho) argumentou que o modelo atual de "helper" é vantajoso por permitir a implementação de lógica condicional interna (if), o que facilita a modelagem específica de fluxos recorrentes, como o escalonamento de casos "greyzone" para o backoffice, reforçando que essa modelagem está localizada especificamente para atividades de coleta de dados.
  - **Ferramentas de resumo e planejamento**: Renan Santos abordou a necessidade de gerar um resumo da reunião, discutindo a eficácia das ferramentas automáticas disponíveis. Mateus Alcova sugeriu ao grupo a utilização da ferramenta "Skill and Grill" para testes de brainstorming e planejamento, destacando que a plataforma utiliza uma série de perguntas para alinhar o entendimento dos participantes sobre os projetos. A equipe concluiu a reunião após a discussão técnica.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iqMBtbdELm6lmxd_9ODPDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
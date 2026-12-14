# ð Observações  

 jun. 11, 2026

## Novo AE \<\> dados

convidado [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Ana Peres](mailto:ana.peres@creditas.com.br) [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Damares Gois](mailto:damares.gois@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Victor Hugo Moreira De Souza](mailto:victor.souza@creditas.com) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [~~Alexandre Keller Albalustro~~](mailto:alexandre.keller@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Kauann Henrique De Oliveira~~](mailto:kauann.oliveira@creditas.com) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Max Barroso~~](mailto:max.barroso@creditas.com) [~~Felipe Garcia De Oliveira~~](mailto:felipe.garcia@creditas.com)

Anexos [Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjA2MTFUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit)

  
  

### Resumo

Reunião de alinhamento com foco na integração de produtos de dados e estratégias de comunicação relacional.  
  
**Integração de dados CRM**  
A equipe decidiu unificar produtos de CRM e Analytics criando um produto de Auto Equity para otimizar a consistência dos dados de Lead Return.  
  
**Governança e eventos**  
Ficou definida a utilização dos eventos de step created e updated para monitoramento, com prazo para mapeamento finalizado até a próxima sexta-feira.  
  
**Estratégia de funil**  
A equipe optou por manter a estratégia de ETL acordada para o topo do funil, priorizando o uso da base Service para centralização.

  
  

### Próximas etapas

  - \[Dani\] Mapear eventos: Definir quais eventos do frontend sao necessarios para as reguas de comunicacao. Concluir o mapeamento dos campos na planilha ate a proxima sexta-feira.
  - \[O grupo\] Finalizar mapeamento: Mapear os tracos relacionais pendentes na planilha de controle ate a proxima sexta-feira.
  - \[Marina Prevot\] Contatar Valard: Falar com o Valard para verificar o status de desenvolvimento dos itens do CDP.
  - \[Renan Santos\] Analisar eventos: Realizar uma analise detalhada dos 6 eventos marcados como sim na planilha para validar sua viabilidade tecnica.
  - \[Renan Santos\] Enviar planilha de etapas: Disponibilizar o documento com todas as etapas (steps) e seus possíveis status (como pending e completed) para facilitar o mapeamento no sistema.
  - \[Renan Santos\] Definir evento de valor aprovado: Definir e comunicar qual evento conterá o parâmetro de valor aprovado de crédito, visto que essa informação ainda não está integrada na estrutura atual.
  - \[Marina Prevot\] Consultar sobre reestruturação: Discutir com Tati e Dani a viabilidade de manter ou alterar as referências da tabela de pré-aprovados e o campo de reestruturação (top) na nova esteira.

  
  

### Detalhes

  - **Introdução e Participantes da Reunião**: O encontro iniciou com a confirmação dos presentes e ajustes técnicos de conexão na sala de reunião. Participaram da discussão Renan Santos, Victor Hugo Moreira De Souza, Marina Prevot, Vinicius Gomes Felipe, entre outros, para alinhar pautas de CRM, produtos de dados e organização das réguas de comunicação.
  - **Configuração da Pauta e Organização**: Marina Prevot apresentou uma planilha de controle para organizar os itens das frentes de CRM e produtos de dados, solicitando que a equipe revisasse os filtros e itens atribuídos a cada área para garantir que nada fosse esquecido. Foi enfatizada a necessidade de definir quais eventos de frontend são essenciais, visto que Marina Prevot precisa dessas informações para as réguas de comunicação.
  - **Estratégia de Comunicação e Transição de Ferramentas**: Marina Prevot abordou as réguas de comunicação, esclarecendo que as transacionais seguem no "Customer IO", enquanto as relacionais serão construídas na "Braze". Foi discutida a transição para um modelo de autosserviço, com planos de futuramente incluir agentes de inteligência artificial, utilizando a estrutura atual como base de suporte para testes.
  - **Planejamento de Recursos e Equipe**: Marina Prevot compartilhou a necessidade de um ponto focal de dados para o programa de modernização, mencionando que a Gabi foi acionada para auxiliar nessa busca. Foi confirmado que um novo profissional de Produto (PM) interno começará em primeiro de julho, atuando como ponto focal, e que Fernanda participará das reuniões na ausência de Marina na próxima semana.
  - **Desenvolvimento do Produto de Dados "Auto Equity"**: A equipe decidiu unificar os produtos de dados de CRM e Analytics, focando na criação de um produto de "Auto Equity" que reflita o "Lead Return". Essa abordagem visa otimizar a entrega, resolvendo problemas de campos inconsistentes e focando na origem correta do canal do cliente, o que deve suprir cerca de 50% das demandas iniciais.
  - **Integração e Processamento da Base "Lead Return"**: Ficou definido que a nova tabela de "Auto Equity" servirá de base para o "Lead Return", com o Mateus realizando os reapontamentos necessários. A estrutura permitirá que as esteiras atual e nova coexistam durante a transição, evitando a complexidade de cruzar históricos distintos neste momento, e garantindo a flexibilidade técnica.
  - **Estruturação de Eventos de Tela (Frontend) e Analytics**: Foi debatida a qualidade dos dados de frontend, reconhecidos como menos precisos devido a possíveis falhas de conexão ou uso de bloqueadores de anúncios. Marina Prevot sugeriu priorizar a resolução das dores mais críticas e a entrega dos produtos de dados principais, para só depois tratar os dados de eventos de tela de forma higienizada e transformada.
  - **Alinhamento de Eventos da Segment e Próximos Passos**: A equipe discutiu a necessidade de definir exatamente quais análises são prioritárias antes de trazer grandes volumes de dados de frontend. Marina Prevot ofereceu suporte para capacitação no uso das ferramentas de análise (como o "Amplitude") para que a equipe possa ganhar maturidade na extração de dados antes de modelar novos produtos.
  - **Governança de Dados e Prazos para o Próximo Quarter**: Foi estabelecido que o mapeamento necessário pelas equipes deve ser finalizado até a próxima sexta-feira. Esse prazo permitirá que o grupo inicie a definição das modelagens e regras de negócio para o desenvolvimento do próximo produto, com previsão de início para primeiro de julho.
  - **Mapeamento de Traços Relacionais**: O grupo revisou o catálogo de traços relacionais, focando na necessidade de incluir parâmetros específicos nos eventos criados pelo Aurélio. Foi ressaltado que, se certos eventos marcados como necessários não forem tecnicamente viáveis, a equipe precisa ser comunicada para ajustar o planejamento dos produtos de dados.
  - **Análise Técnica dos Eventos de "Top Up" e Dados Legados**: Renan Santos esclareceu que certas informações de "Top Up" são legadas e difíceis de obter na estrutura atual ("Loan Application" - LAP). A decisão foi não tentar importar dados antigos de estruturas de "Top Up" que serão descontinuadas, tratando esses casos como exceções ou buscando novas formas de estruturação.
  - **Implementação de Eventos "Step Updated"**: Marina Prevot confirmou que utilizará o evento "step created" e "step updated" enviado via Segment para monitorar a evolução dos status dos clientes. Renan Santos validou que esses eventos contêm as informações necessárias de "step name" e "status", permitindo o monitoramento das etapas sem necessidade de novas implementações complexas de imediato.
  - **Consolidação de Regras para Status**: A equipe definiu que, para obter visões específicas (como aprovações de crédito), será necessário realizar um agrupamento com base no "step name" e no "status" (ex: "approved"). Renan Santos se comprometeu a fornecer uma planilha com todos os possíveis "steps" e seus status para facilitar essa implementação.
  - **Definição de Campos para Eventos de Descarte e Crédito**: Ficou estabelecido que o evento de descarte do consultor será utilizado para identificar quando um lead é descartado. Quanto aos valores solicitados e aprovados, a equipe identificou que o "intended credit" já faz parte do padrão de leads, mas o valor aprovado precisa ser incluído nos eventos, possivelmente no "updated" de crédito ou via um evento específico.
  - **Armazenamento e Recuperação de Valores de Crédito**: Discussões sobre onde armazenar os dados de crédito aprovado levaram à conclusão de que a LAP possui o campo "Max Condition", que armazena o valor da política de crédito. A equipe deve definir a governança para expor esse campo em um evento genérico, evitando a dependência de sistemas externos de análise de crédito para essa finalidade.
  - **Considerações Finais e Próximos Passos**: Marina Prevot recapitulou que a prioridade imediata é a entrega do produto de dados de "Auto Equity" e a definição das réguas relacionais. Ficou acordado que a equipe discutirá internamente como enviar os parâmetros faltantes de aprovação de crédito nos eventos da LAP, encerrando a reunião com o compromisso de manter o alinhamento sobre as transacionais posteriormente.
  - **Centralização e Gestão de Leads**: Renan Santos expressa uma preocupação quanto à dispersão de dados de leads, sugerindo que informações de leads criados na esteira antiga poderiam estar em bases diferentes daquelas geradas na esteira nova. Marina Prevot sugere a consulta à base Service para solucionar essa questão de visualização . Renan Santos concorda que consultar o Service é a alternativa ideal, pois tanto a esteira nova quanto a antiga direcionam os dados para a mesma base, o que não cria diferenças na análise .
  - **Estratégia de ETL e Definição do Topo do Funil**: Marina Prevot avalia a monitoração do topo do funil, mencionando a possibilidade de o pessoal de reestruturação emitir eventos devido à proximidade delx com esse tipo de informação . Embora tenha sido discutida uma opção de ET reverso, Marina Prevot decide seguir com a estratégia de ETL previamente acordada . É decidido que a pessoa participante Dani deve ser informada especificamente sobre as decisões tomadas em relação ao topo do funil .
  - **Encerramento da Reunião**: Após o alinhamento das estratégias, Marina Prevot e Renan Santos encerram a sessão, informando que ambos possuem outros compromissos imediatos . Os participantes trocam agradecimentos e finalizam a chamada .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=DZCsania59JmMvDUHnIzDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
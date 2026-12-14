# **ð Observações**  

 ago. 25, 2026

## **Daily CJ Tools - Backoffice Platform Squad**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) <tulio.freitas@creditas.com> [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cmI4NWRqbmdxdjgxOWNzOWtxaGZhaXA0cThfMjAyNjA4MjVUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Reunião de alinhamento focada na otimização da Zorro e na migração estratégica da iniciativa Green Care.  
  
**Ajustes na Zorro**  
Decidiu-se ajustar os acordos de nível de serviço na Zorro para priorização em vez de novas implementações técnicas. A equipe validou o uso de identificadores de lead para segmentação eficiente.  
  
**Limpeza e Desenvolvimento**  
A equipe realizou a manutenção do painel de tarefas e avançou na correção de índices de banco de dados. Tickets obsoletos foram encerrados para manter o foco operacional.  
  
**Migração Green Care**  
Adotou-se uma estratégia faseada para a migração do sistema Green Care para novos fluxos. A equipe priorizará a implementação incremental da interface desenhada para melhorar a navegação.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização de filas via Zorro** A priorização de filas será realizada através das configurações nativas do Zorro, descartando a necessidade de desenvolver uma funcionalidade específica de torre de controle ou flag externa.
  - **Estratégia de migração de sistemas definida** A estratégia para descontinuação de sistemas legados foi definida como o envio de mensagens de incentivo para que as equipes adotem o novo backoffice, sem a estipulação de prazos rígidos neste momento.
  - **Abordagem para desenvolvimento de interface definida** O desenvolvimento da nova interface seguirá uma abordagem em fases, priorizando a implementação do menu lateral e a visualização de status antes da inclusão de ações funcionais adicionais.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=aHOu7-YN0hCedXKFqSsEDxIWOBEQAjIGCIoCIAAYBQg&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=aHOu7-YN0hCedXKFqSsEDxIWOBEQAjIGCIoCIAAYBQg&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Kauan Takeda\] Cobrar Grupo: Cobrar retorno da Daniela sobre a criação do grupo no ticket aberto para evitar esquecimento devido à troca de responsável.
  - \[Kauan Takeda\] Rastrear Tickets: Incluir o link do ticket no comentário de tarefas em espera (on hold) para manter o rastreamento das dependências.
  - \[Ronaldo Dias\] Comunicar Migração: Enviar mensagem para as equipes de Service, Auto e Home incentivando o uso do link do Backoffice e informando sobre a futura descontinuação do link antigo.
  - \[Erika Miwa Takahama\] Apresentar Layout: Apresentar a proposta de layout consolidada com o menu lateral e etapas de status durante o refinamento para alinhar o próximo passo do desenvolvimento.

  
  

### **Detalhes**

  - **Gestão de Canais de Atendimento**: Renan Santos revisita conversas anteriores sobre canais de comunicação, mencionando um canal criado por Túlio em junho e o canal de crédito/renda gerido por Kauan Takeda. Decidiu-se focar na conversa atual com o time comercial e tratar as demandas de formalização e renda de forma segmentada, descartando os canais que não tiveram avanço.
  - **Controle de Priorização na Zorro**: Renan Santos e Kauan Takeda discutem a necessidade de flexibilidade na priorização de filas, comparando com o modelo de "torre de controle" utilizado anteriormente via "flag smith". O grupo avalia se é necessário dar controle em tempo real para as áreas de negócio ou se a estrutura atual atende à demanda.
  - **Operação da Zorro e Funcionalidades**: Naionara Ramos De Maceda explica que a priorização atual na Zorro é realizada manualmente pelos líderes e que a web implementou a funcionalidade de trazer múltiplas análises (até cinco) de uma vez. O time discute as limitações de backoffice para configurar esses limites e a viabilidade técnica para futuras implementações.
  - **Estratégia de Filas e Segmentação**: O grupo debate a necessidade de filas na Zorro. Kauan Takeda esclarece que as filas funcionam como priorização, embora visualmente não sejam diferenciadas para o consultor. Renan Santos pontua que, embora seja possível utilizar filas para segmentação, é importante evitar a criação excessiva de filas específicas para analistas, preferindo o uso de IDs de lead para direcionamento específico, conforme sugerido por Naionara Ramos De Maceda.
  - **Configuração de SLAs na Zorro**: Naionara Ramos De Maceda destaca que as filas na ferramenta possuem SLAs configuráveis. O time concorda que, em vez de novas implementações de código, é possível ajustar a priorização alterando esses SLAs na própria Zorro, o que permite que a liderança tenha controle sobre a ordenação das filas.
  - **Manutenção do Kanban**: Naionara Ramos De Maceda reporta a limpeza do board, movendo para "done" ou fechando cards obsoletos, incluindo tickets de chamado e a iniciativa "Green Care", que não apresentava validações ativas.
  - **Desenvolvimento e Índice de Banco de Dados**: Kauan Takeda relata avanços na tarefa de busca por placa de carro. Após investigação, o problema foi identificado como uma falha na criação de índices e um banco de dados insuficiente em "low application". O time está refazendo as migrações com suporte de Edu para garantir que a consulta utilize o índice corretamente.
  - **Gestão de Tickets e Impedimentos**: O time discute um ticket "on hold" referente à visão de TL (Team Leader) para formalização. Kauan Takeda menciona que o ticket está parado aguardando aprovação e o grupo decide cobrar Daniela sobre o status do atendimento, dado que o responsável mudou recentemente.
  - **Higiene do Quadro de Tarefas**: Renan Santos instrui o time a realizar o link de tickets nos comentários das tarefas no board ou utilizar a funcionalidade "blocked by" para manter o rastreamento das dependências. Renan Santos também informa que removeu categorias como "iniciativa" e "design" do filtro do board, deixando apenas as tarefas de desenvolvimento.
  - **Estratégia de Migração da Iniciativa Green Care**: O grupo discute a finalização da iniciativa "Green Care" e a necessidade de descontinuar sistemas antigos. Decidem adotar uma abordagem faseada, incentivando as unidades de negócio a migrarem para o novo sistema sem estabelecer uma data final rígida de imediato, para evitar problemas operacionais e acúmulo de bugs.
  - **Comunicação com as Unidades de Negócio**: Ronaldo Dias se compromete a contatar a gestão de produto (PMG) de "service" para alinhar a migração, utilizando o modelo de sucesso observado anteriormente com o time de "Autofim", que já completou a transição para o novo backoffice.
  - **Proposta de Interface e Refinamento**: Erika Miwa Takahama apresenta uma proposta de layout para a nova interface, sugerindo um menu lateral para o status e etapas. O time concorda em implementar as melhorias de forma incremental, focando primeiro na listagem e na navegação antes da gestão completa de tarefas.
  - **Encerramento e Agenda**: O time decide encerrar a reunião atual para participar de outra agenda com Aurélio, onde pretendem apresentar a proposta de interface desenhada por Erika Miwa Takahama.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=aHOu7-YN0hCedXKFqSsEDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
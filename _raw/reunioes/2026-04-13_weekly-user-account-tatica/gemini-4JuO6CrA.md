# ð Observações  

 abr. 13, 2026

## \[Weekly\] - User Account tática

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://calendar.google.com/calendar/event?eid=NWRxOWF2bjBvNzNpbjY1OHBkb2pyaXFyZjZfMjAyNjA0MTNUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

A reunião cobriu atrasos, ajustes de prioridade e a complexa discussão sobre o versionamento Person V1 e V2 com foco na estratégia de migração.  
  
**Ajuste de Prioridade de Entrega**  
Foi discutida a necessidade de desacelerar as mudanças de prioridade de última hora, permitindo que as entregas fossem realizadas com calma até a segunda-feira. A equipe espera que a velocidade de mudança de prioridades diminua após a primeira entrega.  
  
**Discussão de Versionamento Person V1 e V2**  
O problema de versionamento foi identificado, onde eventos do Authentication criam V2 sem dados, que por sua vez, criam V1 sem dados, impactando os claims de account. A solução proposta foi priorizar a escrita na V2 e garantir a escrita assíncrona na V1, evitando problemas de concorrência na atualização.  
  
**Direcionamento da Migração V2**  
Foi decidido que o time repensará o fluxo com Aurélio, pois a migração para a V2 não parece factível no 1º semestre, questionando se as melhorias da V2 poderiam ser trazidas para a V1. Foi acordado resgatar o monográfico da Person V2 para defender a priorização da V2 contra decisões que aumentem o escopo da V1.

  
  

### Próximas etapas

  - \[Lucas Souza\] Priorizar Migração: Notificar Igor sobre KTLO Person. Solicitar aos PMs priorização para migração do V1 para V2.
  - \[Lucas Souza\] Compartilhar Monográfico: Resgatar material monográfico Person V2. Compartilhar link com Andre Da Silva Cardoso.
  - \[O grupo\] Organizar Defesa: Organizar estratégia para defesa da implementação Person V2. Discutir qualidade e confiança dos dados.
  - \[Lucas Souza\] Incluir Rudolfo: Garantir inclusão de Rudolfo Borges Oliveira na reunião de modernização.
  - \[Lucas Souza\] Validar Tópicos: Verificar com Rudolfo Borges Oliveira tópicos adicionais. Garantir inclusão na discussão.

  
  

### Detalhes

  - **Atrasos Iniciais e Conversas Prévias**: Andre Da Silva Cardoso e Rudolfo Borges Oliveira iniciaram a reunião e notaram a ausência de outros participantes, como Érica, que estava ocupada, e Lucas, que chegou com um pequeno atraso. Lucas explicou que se confundiu com os horários do trem e acabou pegando o trem errado, chegando atrasado. Rudolfo Borges Oliveira mencionou que estava conversando com Renato e Aurélio sobre algumas demandas antes do início da reunião.
  - **Ajuste de Prioridade de Entrega**: Lucas Souza levantou um tema pendente da sexta-feira anterior, onde não foi necessário fazer um "refém 5 com 4". Andre Da Silva Cardoso comentou que foi importante orientar a equipe a não trabalhar a noite inteira em uma sexta-feira por uma demanda decidida em cima da hora, apesar de ter instruído a focar na prioridade e entregar na segunda-feira com calma. A equipe expressou a expectativa de que a velocidade de mudança de prioridades deve diminuir após a primeira entrega.
  - **Discussão sobre Versionamento Person (V1 e V2)**: Rudolfo Borges Oliveira trouxe uma demanda levantada por Renato e Aurélio sobre o uso do \*endpoint\* de \*migration\* do Person, que originalmente foi criado para atender o \*onboarding\* de \*loans\* e tem sido frequentemente considerado como uma solução rápida para outros problemas. O principal problema é que o LFM (que usa V1 do Person) atualiza dados, mas quando o Authentication envia eventos para o Person, a V2 é criada sem dados, o que, por sua vez, cria a V1 sem nada, impactando os \*claims\* de \*account\*.
  - **Estratégia para Atualização Person V1 e V2**: A solução proposta foi fixar o uso da versão na LAP para consultas e, internamente, garantir que a atualização de dados adicionais inclua escrita tanto na V2 quanto na V1, já que a V2 atualmente só é atualizada. Andre Da Silva Cardoso sugeriu que a atualização da V2 seja prioritária, e a V1 seja colocada em uma fila assíncrona para evitar problemas de concorrência ao fazer duas atualizações seguidas no Person. Rudolfo Borges Oliveira concordou que a escrita assíncrona na V1 seria possível se fosse criada uma estrutura no Person, já que a escrita vem do BFF e este não tem mecanismo de consumo de fila.
  - **Direcionamento de Migração para Person V2**: Andre Da Silva Cardoso enfatizou a necessidade de priorizar a saída da V1 para a V2, idealmente no Q2, para evitar constantes adaptações para a V1 e focar na nova arquitetura. Lucas Souza ficou responsável por avisar Igor e pedir que ele informe a todos os PMs que o KTLO (Keep the Lights On) de todos é migrar do Person V1 para o Person V2. Rudolfo Borges Oliveira apontou que a LAP ainda consulta e armazena a versão V1, e que a escrita na V2 requer dois tokens (o \*internal token\* e o \*customer token\*), o que é um desafio no início do fluxo de criação do \*lead\*.
  - **Avaliação da Person V2 e Proposta de Repensar a Estrutura**: Rudolfo Borges Oliveira explicou que a V2 é superior à V1 principalmente devido ao \*tracking\* e auditoria dos dados, permitindo rastrear quem fez a escrita, diferentemente da V1 onde qualquer serviço pode escrever. Andre Da Silva Cardoso questionou se seria menos complexo trazer as melhorias da V2 para a V1 do que forçar a migração de todos para a V2, dada a dificuldade na migração. Lucas Souza e Andre Da Silva Cardoso concordaram que o time deveria se reunir com Aurélio para repensar o fluxo, pois a adoção da V2 não parecia factível no primeiro semestre, e o uso de "gambiarra" constante era indesejável.
  - **Sincronização de Dados e Eventos de Kafka**: Rudolfo Borges Oliveira relembrou a ideia anterior de ter a V2 com dados verificados e a V1 para dados brutos de \*lead\*/\*form\*, e que a V2 seria enriquecida progressivamente na esteira. Lucas Souza propôs que, em vez de fazer todos voltarem a usar a V1, a solução seria resolver o problema da criação de Persons vazias na V2 e V1, possivelmente fazendo uma migração interna no Person quando eventos de Kafka (como \*lead created\* ou \*authentication\*) geram as V2s incompletas.
  - **Preocupações com Priorização de KTLO**: Lucas Souza expressou preocupação com a priorização da migração para V2, argumentando que a implementação da saída da V1 não está alinhada com o objetivo de redução de custo de KTLO do ano. Eles observaram que seria complexo disputar a priorização nas \*squads\* de KTLO para esta implementação. Erika Miwa Takahama confirmou que os dados adicionais são usados na análise de formalização, tornando inevitável a escrita na V1 neste momento.
  - **Plano de Ação e Defesa da V2**: Lucas Souza e Andre Da Silva Cardoso concordaram em resgatar o monográfico do Person V2 que justifica a priorização da V2. Eles planejam usar esse material para defender a V2 contra decisões unilaterais que podem aumentar o escopo da V1, especialmente porque a implementação de V1 já está em andamento para o Q2. Lucas Souza mencionou que buscarão um alinhamento com pessoas de produto para casar o \*roadmap\* e irá incluir Rudolfo Borges Oliveira em uma reunião com o time de modernização para discutir pendências da V1.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=cRbUVKa2LWtTJw9xSJ9TDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
# ð Observações  

 mai. 20, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA1MjBUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião de alinhamento técnico sobre gestão documental e observabilidade de jornadas para otimização de sistemas.  
  
**Gestão e armazenamento documental**  
Decidiu-se migrar o armazenamento de relatórios PDF para o sistema de documentos em vez do Amazon S3. Esta medida visa garantir acesso externo contornando restrições de credenciais da Autovist.  
  
**Desenvolvimento e revisão técnica**  
O progresso técnico aguarda a consolidação dos desenhos no Figma para estruturação das tarefas. Comentários pendentes no pull request via Cláudio foram ajustados e aguardam finalização.  
  
**Observabilidade e ferramentas**  
Debate sobre implementação de monitoramento na jornada do parceiro focou em métricas internas. Avaliação de maturidade do Segment precede possível adoção do Hotjar como solução provisória.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Thiago Kido\] Integrar Documents: Estudar a implementação de Document para entender os relacionamentos necessários e a criação de novos tipos.
  - \[David Alves Pereira\] Mapear Telas: Revisar os prototipos no Figma e definir as tarefas de desenvolvimento front end para todas as telas.
  - \[Lucas Souza\] Validar Segment: Perguntar no canal sobre a disponibilidade do Segment para verificar se a integração esta prevista no curto prazo.
  - \[Erika Miwa Takahama\] Configurar Hotjar: Criar a configuração do Hotjar para o componente de vistoria e validar a disponibilidade no plano atual.

  
  

### Detalhes

  - **Implementação e relacionamentos no sistema de documentos**: Thiago Kido e David Alves Pereira discutem a necessidade de utilizar o sistema de documentos para gerenciar arquivos, exigindo a criação de um novo tipo e o estabelecimento de relacionamentos, conforme orientado por Aurélio. David Alves Pereira menciona que, anteriormente, havia dificuldades com filtros, mas acredita que o sistema atual já permite filtrar por campo, o que facilitaria a busca. Thiago Kido esclarece que o documento ficará vinculado à inspeção no portal, e a aplicação buscará a URL pública de acesso temporário do S3 para exibir ao usuário.
  - **Status do Code Review e pull request**: David Alves Pereira informa que Aurélio realizou diversos comentários no \*pull request\* via Cláudio. David Alves Pereira efetuou os ajustes necessários, obteve a aprovação e aguarda a finalização da subida do código para concluir a revisão e prosseguir com a tarefa.
  - **Estratégia de armazenamento de relatórios**: Thiago Kido e Lucas Souza deliberaram sobre a necessidade de armazenar fisicamente o PDF do laudo em vez de manter apenas a URL. A decisão fundamenta-se na limitação de acesso, já que a URL exigiria credenciais da Autovist, dificultando a consulta para usuários externos. O plano consiste em utilizar o sistema de documentos em vez do armazenamento direto no Amazon S3, sendo que Thiago Kido ficou responsável por investigar a implementação dessa aplicação e confirmar os requisitos de relacionamento.
  - **Planejamento de telas e desenvolvimento**: David Alves Pereira expressa a necessidade de aguardar a finalização dos desenhos no Figma para estruturar as atividades de desenvolvimento, garantindo que nenhum item seja esquecido. Erika Miwa Takahama confirma que finalizou a tela do componente para casos onde o usuário não possui um hub e compartilhará o material. David Alves Pereira planeja realizar um \*spike\* para revisar as telas e criar as tarefas individuais para o front-end assim que o design estiver consolidado.
  - **Observabilidade e métricas**: Lucas Souza aponta a necessidade de implementar observabilidade na jornada do parceiro. Erika Miwa Takahama esclarece que a orquestração ficará sob responsabilidade de outra equipe, enquanto o grupo foca nos cliques internos. David Alves Pereira observa que, embora o Segment seja o padrão, não há desenvolvimento implementado no monorepo atualmente. Diante disso, o grupo debate o uso do Hotjar como ferramenta complementar ou provisória. Lucas Souza sugere verificar com Carol e Rafa a maturidade do Segment antes de decidir sobre a implementação do Hotjar, delegando a Erika Miwa Takahama a tarefa de criar o segmento no Hotjar caso seja necessário.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TF9EEc4VKJCtZbfBlpyqDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-05-29
datetime_madrid: "2026-05-29 21:15"
datetime_brt: "2026-05-29 16:15"
source: gemini-meet-notes
drive_id: 1pRHRCfzXxh2KxexxrJ3Tb-wmPPzaRTDy3BAtM-lJSBY
drive_url: "https://docs.google.com/document/d/1pRHRCfzXxh2KxexxrJ3Tb-wmPPzaRTDy3BAtM-lJSBY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, Andre Da Silva Cardoso, Andre Sanches Baliulevicius, André Paz, Aurelio Saraiva, Daniel Gonçalves, Daniely Luz Santos, Eduardo Maçan, Erika Miwa Takahama, Flávio Costa Schechter, Gabriela Marques, Guilherme Malinski, Henrique Luiz Sousa, Jovana Caetano, Leonardo Sciola, Lucas Satiro, Lucas Souza, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Marina Prevot, Max Barroso, Miriam Komatsu, Paluan Batista Zamproni, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Tulio Coelho Lemos Freitas, Yasmin Alves]
absent: [Chinnon Santos, Eduardo Costa, Gustavo De Paschoa Nolasco De Castro, Leonardo Cruz, Maria Moreira, Rafaela Grochewski, Raul Sobota, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-29_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-tM-lJSBY.md
raw_id: reu-2026-05-29-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

O fórum alinhou a modernização do projeto com estratégias de governança, acessibilidade e arquitetura de políticas.

**Governança e roadmap centralizado**
Foi estabelecido um roadmap unificado via planilha para gestão de iniciativas e marcos. O grupo definiu a descentralização do acesso via Identity and Access Management.

**Arquitetura e políticas flexíveis**
A equipe priorizará a integração de novos componentes com foco em políticas modulares. A estratégia visa substituir o modelo atual por fluxos independentes e paralelos.

**Refluxo e automação processual**
O mapeamento de pendências busca implementar o autoatendimento para tratar refluxos operacionais. Decidiu-se fragmentar políticas centrais para melhorar a flexibilidade e performance do sistema.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Abertura e objetivos do fórum**: Tatiana Nogueira introduziu o objetivo de expandir este fórum para além do time de Core Components, visando um alinhamento abrangente do projeto de modernização com equipes como dados, CRM e motores. A intenção é estabelecer um espaço recorrente para o Project Management Office (PMO) e discussões estratégicas entre squads, substituindo reuniões anteriores de dependências para otimizar a agenda das pessoas envolvidas.
  - **Estrutura do PMO e Roadmap**: O grupo estabeleceu um formato de trabalho centralizado em uma planilha para mapear iniciativas, marcos e responsáveis, com a adição de datas de início e conclusão para gerar um roadmap unificado através do Cloud. Os participantes devem atualizar seus itens até o final da quinta-feira para permitir que o cronograma seja gerado nas sextas-feiras pela manhã, servindo esta planilha como a fonte da verdade para atualizações executivas.
  - **Problemas de acesso ao Portal de Operações**: Tatiana Nogueira relatou que o time de comercial e formalização não possui acesso aos dados do cliente no Portal de Operações, o que impede a visualização necessária para tratar fluxos de fallback e analisar propostas não assinadas. O acesso atual está limitado a perfis específicos e a falta de visibilidade tem gerado gargalos operacionais.
  - **Definição de perfis de acesso e governança**: Andre Da Silva Cardoso e Aurélio Saraiva discutiram a implementação de grupos de acesso (Commercial, Formalization) utilizando o Identity and Access Management (IAM), definindo que, inicialmente, será adotada uma estratégia de liberar acesso amplo, exceto para áreas sensíveis como análise de crédito e políticas, para não atrasar a operação. Andre Da Silva Cardoso propôs que a implementação do permissionamento fique com a equipe de desenvolvimento, seguindo a documentação existente, e que o grupo de trabalho valide as exceções posteriormente.
  - **Processo de criação e gestão de acessos**: Ficou definido que não há necessidade de desenvolvimento complexo de código para o acesso, sendo apenas uma configuração de funções (roles) e grupos no IAM. Andre Da Silva Cardoso confirmou que o processo de inclusão de novos usuários pode ser autogerenciado pelos líderes dos grupos através do sistema IAM existente, sem depender da equipe de desenvolvimento para cada nova solicitação.
  - **Ajustes no orquestrador para novos componentes**: Marcelinho e Tatiana Nogueira abordaram a necessidade de ajustes no orquestrador para integrar novos componentes de Vistoria, Renda, Residência e a nova experiência de Top no segundo e terceiro trimestres. O time priorizará a integração conforme a entrega dos componentes, e a equipe de Amanda Martins Castanheira ficará responsável pela modelagem no backend, com suporte técnico quando necessário.
  - **Evolução da política de isenção**: Tatiana Nogueira explicou que o projeto está revisitando as políticas de isenção, com o objetivo de aproximar o índice de isenção de vistoria para 100%, mantendo os componentes em paralelo. A estratégia envolve ajustar a jornada do cliente para que, se a renda for suficiente com base em dados de bureau, a comprovação não seja necessária, mudando o fluxo apenas quando o cliente solicitar valores maiores.
  - **Flexibilidade na arquitetura de políticas**: Aurélio Saraiva argumentou sobre a necessidade de fragmentar as políticas de "Big Bang" em componentes menores e mais flexíveis, permitindo que processos como biometria e análise de crédito sejam executados de forma independente e paralela. Isso evitará que o fluxo fique altamente acoplado e possibilitará que o sistema lide melhor com retentativas e validações específicas.
  - **Tratamento de resultados de fornecedores em biometria**: O grupo discutiu como lidar com resultados de fornecedores (como Serasa/Único) em processos de biometria, reconhecendo a necessidade de separar a validação técnica da política de crédito. Henrique Luiz Sousa e Andre Sanches Baliulevicius destacaram a importância de considerar o score de greyzone e a possibilidade de novos fluxos caso o fornecedor rejeite, sem bloquear o processo desnecessariamente.
  - **Mapeamento de refluxos e pendências**: Érica Miwa Takahama apresentou o trabalho de mapeamento de refluxos e pendências em conjunto com os times de formalização, visando substituir planilhas complexas por uma estrutura unificada dentro das "Decisões Assistidas" na Nova Esteira. Este mapeamento categoriza os motivos de pendência por tarefa (Residência, Renda, etc.) e inclui comentários explicativos para facilitar a ação do analista.
  - **Implementação de autoatendimento para refluxos**: Tatiana Nogueira reforçou que o objetivo final é habilitar o autoatendimento para o cliente tratar refluxos, reduzindo a dependência de consultores. O material apresentado por Érica servirá de base para que o time de orquestração e implantação defina a arquitetura técnica de como esses refluxos serão exibidos e processados na nova experiência.
  - **Mapeamento de atividades e status dos fluxos**: Erika Miwa Takahama e Guia estão refinando os motivos do mapeamento, focando em itens classificados como vermelho e amarelo para questionar a necessidade de existência destes na nova esteira. O mapeamento da etapa de vistoria ainda está pendente, pois Thaí não concluiu essa parte. Foi identificado um ponto de validação sobre a renda, com questionamentos se a renda fixa e variável deveriam estar juntas, visto que atualmente apenas a fixa está mapeada. Flávio Costa Schechter explica que, na unidade de negócio Auto, a análise de renda está na etapa de formalização devido a problemas históricos na esteira, embora em outras unidades como Home, isso já ocorra na etapa de crédito. Flávio Costa Schechter propõe que a equipe de formalização enriqueça esse conteúdo assim que o arquivo for compartilhado, visando corrigir o refluxo que ocorre quando a decisão de renda volta da formalização para o crédito.
  - **Gestão de ausências e atualização da documentação**: Devido às férias de duas semanas de Flávio Costa Schechter, a equipe discutiu a necessidade de cobertura para as demandas pendentes. Aurelio Saraiva e Tatiana Nogueira avaliam que a situação não é crítica no momento, pois o foco principal é manter a lista de itens atualizada e incluir novos pontos conforme surgirem. Flávio Costa Schechter se compromete a enviar o arquivo para a equipe via Slack.
  - **Delegação de tarefas, automação e leads B2B**: Aurelio Saraiva levanta a questão sobre quais pendências devem ser delegadas a um comercial, quais são tarefas próprias ou se podem ser resolvidas via autoatendimento. Erika Miwa Takahama relata que, embora tarefas como solicitação de novo comprovante nominal sejam feitas atualmente por consultores, a intenção é evoluir para a automação e o autoatendimento. Para leads B2B, onde não há interação direta com o cliente final, a esteira deve garantir que o operador seja notificado para resolver as pendências, já que o cliente não recebe e-mails de notificação e desconhece a experiência Acreditas.
  - **Arquitetura de políticas e performance do sistema**: Andre Sanches Baliulevicius questiona a lógica de centralizar políticas em uma única chamada ("Big Bang") versus a fragmentação em políticas menores, pontuando que a centralização foi adotada devido a problemas de performance, com atrasos de meio segundo por chamada. Aurelio Saraiva concorda que, embora a performance atual exija essa centralização, a execução das políticas em segundo plano (background) enquanto o cliente preenche os dados poderia reduzir o tempo final de espera. Marcelo Rodrigues (Marcelinho) reforça que o ponto mais crítico é o início da esteira, onde uma análise de crédito unificada é essencial para mostrar a oferta rapidamente ao cliente, enquanto o final da jornada permite mais flexibilidade e processamento em partes. Eduardo Maçan sugere uma abordagem de modularização onde políticas específicas são agregadas para casos especiais, mantendo outras separadas. Andre Sanches Baliulevicius conclui que o motor atual já atua como um mini-orquestrador capaz de rodar subpolíticas em paralelo ou em série, mas que a mudança na jornada exige a quebra em políticas distintas para maior flexibilidade.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=uyUO7eY29IF68o2iXBIuDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

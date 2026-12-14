---
title: GT Estratégico Novo AE
date: 2026-06-12
datetime_madrid: "2026-06-12 16:06"
datetime_brt: "2026-06-12 11:06"
source: gemini-meet-notes
drive_id: 1ORatunLdHTIBHl1jMNnZsc_3hDTXaS0K6Cxj6OopvLY
drive_url: "https://docs.google.com/document/d/1ORatunLdHTIBHl1jMNnZsc_3hDTXaS0K6Cxj6OopvLY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Eduardo Maçan, Fabio Zveibil, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Luccas Speranzini, Paula Carolina Silva, Rafaela Grochewski, Renato Gonçalves, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Tulio Coelho Lemos Freitas]
absent: [Carolina Gancev, Eduardo Costa, Igor Oliveira, Lucas Souza, Marcos Masuchi, Renan Santos, Vinicius Goromar]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-12_gt-estrategico-novo-ae/gemini-j6OopvLY.md
raw_id: reu-2026-06-12-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Revisão de métricas e alinhamento da estratégia do portal de operações para modernização e automação de processos.

**Métricas e Operações**
As taxas de conversão na escolha de propostas aumentaram para 24%. A remoção de filtros de elegibilidade deve normalizar o volume de novos clientes.

**Estratégia de Decisões Assistidas**
O conceito de decisões assistidas foi consolidado para integrar automação com intervenção humana apenas em exceções. A arquitetura prioriza componentes flexíveis e modulares sobre sistemas rígidos.

**Roadmap de Expansão**
A estratégia de experiência será multicanal para suportar o atendimento relacional. O volume de fluxos operacionais será reduzido de mais de 500 para menos de 100.

## Detalhes

- **Introdução e Contexto Geral**: A reunião iniciou com uma conversa informal sobre os eventos da Copa e observações sobre preços de ingressos, antes de Tatiana Nogueira iniciar a pauta formal sobre os resultados da primeira entrega do projeto e a estratégia do portal de operações.
  - **Resultados e Novas Assinaturas**: Lucas Satiro reportou que houve duas novas assinaturas pagas na semana, atribuídas às mudanças nos disparos de comunicações realizadas recentemente.
  - **Volume e Filtros**: Foi discutida a preocupação com a baixa volumetria de "novo auto equity". Tatiana Nogueira esclareceu que não há uma grande preocupação imediata, pois os filtros para vistoria, renda e residência serão removidos até o final do mês, o que deve reverter o cenário de baixa elegibilidade.
  - **Métricas de Conversão**: A tela de escolha de proposta apresentou uma melhora significativa, saltando de 6,1% de conversão na semana de 22/05 a 28/05 para 24% na semana seguinte. Mesmo com problemas de carregamento, houve melhora na escolha de propostas e nas métricas de formalização e KYC.
  - **Falha no Fallback**: Lucas Satiro apontou que o gatilho de "fallback" para pessoas paradas na jornada não está funcionando como esperado, impossibilitando a visualização dos casos pelo time. O problema está sendo tratado com o time de tecnologia e Ronaldo.
  - **Roadmap do CJ Tools**: Tatiana Nogueira apresentou uma visão geral do roadmap do portal de operações. O time de CJ Tools entregou o visualizador de propostas e o ambiente de decisões assistidas. Outros times, como Trust e User Assets, estão desenvolvendo componentes específicos de renda, residência e vistoria.
  - **Decisões Assistidas e Automação**: Túlio Coelho Lemos Freitas e Tatiana Nogueira explicaram a estratégia de modernização da arquitetura, focada em automação total onde possível e "decisões assistidas" (ou gerenciador de tarefas) para casos de exceção que exigem intervenção humana. A automação evoluirá ao longo do tempo para reduzir a necessidade de humanos.
  - **Nomenclatura e Propósito**: Houve um alinhamento sobre o termo "decisões assistidas", validando-o como o conceito consolidado, diferenciando-o de um simples gerenciador de tarefas ao enfatizar o propósito de automatização e o transbordo para humanos apenas quando necessário.
  - **Abordagem Consultiva vs. Transacional**: Fabio Zveibil provocou uma reflexão sobre a necessidade de uma abordagem consultiva além da transacional. O portal deve permitir que o consultor tenha contexto histórico do cliente (seguros, histórico de veículos, interações passadas) para realizar um atendimento relacional efetivo, algo que o autosserviço não consegue cobrir exaustivamente.
  - **Futuro com Agentes de IA**: Túlio Coelho Lemos Freitas detalhou a fase futura do roadmap, que envolve a integração de agentes de IA para resolver a maior parte das decisões assistidas. Um novo papel de "controlador de voo" será introduzido para monitorar esses agentes e atuar apenas em casos críticos.
  - **Governança do Portal de Operações**: O time de CJ Tools mantém a governança do portal, mas o desenvolvimento é descentralizado entre diferentes áreas (Home, Seguros, Auto Equity). Ferramentas como a busca de propostas e o gerenciador de tarefas são funcionais e já estão em produção ou em fase de desenvolvimento ativo.
  - **Progresso do Desenvolvimento**: O gerenciador de tarefas está em desenvolvimento (working progress). O time de CJ Tools planeja realizar a categorização das tarefas (carteirização) como o próximo passo prioritário, enquanto o componente de vistoria deve estar pronto para testes até a próxima semana.
  - **Roadmap Comercial e Crédito**: A implementação do portal para os times de crédito e comercial está prevista para o Q3. Tatiana Nogueira ressaltou a necessidade de realizar um "discover" com essas áreas para mapear funcionalidades essenciais, além do que já existe hoje no MDO, incluindo a substituição da "linha do tempo" por um sistema de "histórico e notas".
  - **Contexto e Alinhamento**: Renato Gonçalves observou que já existe documentação prévia sobre necessidades futuras, revisada por Felipe e Miller, reforçando a importância de identificar "o que não sabemos que não sabemos" para garantir que o novo sistema supere as limitações da ferramenta atual.
  - **Refinamento de Fluxos**: O time está revisando ativamente os "refluxos" junto às áreas de crédito e comercial, buscando reduzir a lista de mais de 500 para menos de 100 fluxos, focando no que é realmente necessário.
  - **Desafios do Modelo Relacional**: Foi discutido que a empresa ainda enfrenta dificuldades em aplicar dados relacionais de forma correta, exemplificado pelo uso de dados de leads antigos em novas solicitações. O novo sistema deve garantir que o histórico do cliente seja refletido corretamente para o consultor.
  - **Priorização**: Tatiana Nogueira e Tulio Coelho Lemos Freitas debateram a priorização entre "edição de dados" e "carteirização". Concluiu-se que a edição de dados é crucial e deve estar conectada ao autosserviço, sendo uma prioridade alta que precisa de alinhamento entre os times.
  - **Arquitetura vs. Componentes**: Fabio Zveibil e Eduardo Maçan revisaram a discussão com Sérgio, enfatizando que o foco deve ser na flexibilidade dos componentes (orquestrador, propostas) e não em uma arquitetura monolítica rígida. A arquitetura deve viabilizar a mudança rápida, enquanto o esforço de desenvolvimento deve ser concentrado nos componentes.
  - **Experiência do Cliente e Canais**: Gabriela Marques e Rafaela Grochewski destacaram que a estratégia de experiência será modular e multicanal. O usuário poderá iniciar a jornada na web e finalizá-la via WhatsApp, sendo que os agentes de criação de leads estão sendo pensados para serem agnósticos ao canal.
  - **Estratégia de Funil**: Fabio Zveibil comparou a estratégia de funil com o mercado de seguros, onde é possível oferecer ranges de propostas com pouca informação e refinar conforme o cliente fornece mais dados. O desafio para crédito é maior devido à complexidade exponencial, mas a lógica de funilamento será aplicada para melhorar a captura e precisão das ofertas.
  - **Próximos Passos**: O time planeja apresentar o progresso do componente de "consideração" e propostas ao Ricardo entre segunda e terça-feira, com uma nova reunião de alinhamento agendada para a próxima sexta-feira.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=FhDfCtdqg-zAy-yW72K8DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

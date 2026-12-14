# **ð Observações**  

 jun. 26, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA2MjZUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Discussão sobre acessos, formalização de planos de testes e ajustes estratégicos na arquitetura e roadmap para metas.  
  
**Ampliação de acessos e testes**  
A regularização das permissões de acesso foi autorizada para evitar gargalos operacionais na produção. A formalização de um plano de testes automatizados visa garantir a resiliência do orquestrador durante falhas.  
  
**Evolução arquitetural e design**  
A inclusão de uma fase de consideração foi identificada para suportar interações multi produto. O design da interface e experiência do usuário visa refinar a jornada.  
  
**Alinhamento estratégico e metas**  
O desempenho das metas de conversão permanece abaixo do esperado, exigindo foco na cobertura dos leads atuais. O cronograma será ajustado priorizando objetivos globais sobre a arquitetura legada.

  
  

### **Próximas etapas**

  - \[The group\] Esboçar plano de testes: Esboçar um plano de testes para os fluxos de refluxo da arquitetura, incluindo os cenários mapeados, para apresentação na terça-feira.
  - \[Ronaldo Dias\] Validar rollout seguros: Validar com Lucas e Zé o mapeamento do plano de rollout para seguros.
  - \[Ronaldo Dias\] Obter contexto testes: Conversar com o Marcelinho para obter o contexto e a documentação sobre a ferramenta de testes e o roadmap.
  - \[The group\] Consolidar rascunho plano: Organizar uma reunião na segunda-feira para consolidar o rascunho do plano de testes antes da apresentação.
  - \[The group\] Discutir plano Aurélio: Discutir com Aurélio o rascunho do plano de testes após a sua elaboração para obter feedback.

  
  

### **Detalhes**

  - **Liberação de Acesso em Produção**: Rafael Poltronieri Xavier Borges e Jonattas Pedroso discutiram a necessidade de ampliar as permissões de execução em produção para Kafka e aplicações, que atualmente estão restritas apenas a Jonattas Pedroso, para evitar gargalos caso a pessoa fique indisponível. Eduardo Maçan autorizou a regularização dos chamados necessários e concordou em avaliar a inclusão de outros membros da tribo, como Zanon ou Aurélio, para compartilhar essa responsabilidade.
  - **Preparação do Plano de Testes**: Eduardo Maçan solicitou ajuda da equipe para formalizar um plano de testes para os fluxos de retorno (refluxos), atendendo a uma solicitação de Ricardo para a próxima terça-feira. O objetivo é estruturar uma apresentação que demonstre como a equipe garantirá que o orquestrador tome as ações corretas em todos os cenários de falha ou desvio de resposta dos componentes.
  - **Estratégia de Testes Automatizados**: A abordagem técnica definida envolve a aplicação de princípios de engenharia do caos e desenvolvimento orientado a testes para validar o comportamento do orquestrador em diferentes pontos de divergência na jornada do cliente. A equipe planeja utilizar a documentação de apoio do Marcelinho e alimentar a base de testes com cenários esperados, criando um sistema de testes de regressão que evoluirá conforme as regras se tornarem mais sofisticadas.
  - **Passagem de Bastão e Continuidade**: Com a saída de Marcelinho para férias, a responsabilidade pela execução dos testes será assumida por Vinícius (Vini) e Gustavo, com a possibilidade de contar com o suporte de Renato, se necessário. O foco será garantir a continuidade do roadmap e a execução do plano de testes, mesmo durante a ausência do colaborador original.
  - **Evolução da Arquitetura e Fase de Consideração**: Eduardo Maçan relatou os resultados de uma reunião com Sérgio sobre a nova arquitetura, destacando a necessidade de abordar a fase de "consideração" do cliente que antecede a aplicação formal. Foi identificado que a arquitetura atual, focada em propostas e orquestração de formalização, carece de um componente anterior capaz de lidar com interações e simulações de clientes antes da criação de um pedido oficial.
  - **Análise de Casos de Uso Conversacional**: A equipe analisou cenários conversacionais, como a composição de renda e avaliação de veículos (exemplo do Honda Civic), concluindo que os componentes atuais, como o Decision Engine e o serviço de propostas, precisam evoluir para suportar interações multi-produto e não lineares. A conclusão é que o design da arquitetura deve ser voltado para o futuro, permitindo flexibilidade para lidar com dados cadastrais e de catálogo de forma antecipada na jornada.
  - **Experiência do Usuário (UI/UX)**: Foi apresentada uma visão de design para uma interface de chat que materializa a experiência do cliente, permitindo a interação, o refinamento da proposta e a visualização do plano de empréstimo antes da decisão final de seguir adiante.
  - **Integração do Teste de Pressão ao Roadmap**: Eduardo Maçan enfatizou que o plano de testes automatizados, referido como "pressure test", deve ser apresentado a Ricardo junto com o roadmap. O objetivo é demonstrar que, caso um fluxo de originação falhe por questões como comprovação de renda, o orquestrador será capaz de retornar à fase de design e propor alternativas viáveis de forma estruturada.
  - **Métricas da Nova Arquitetura (Autos)**: Eduardo Maçan abordou o desempenho da Nova Arquitetura, reconhecendo que a meta de 1% do total de leads ainda não foi atingida globalmente. Entretanto, ele destacou que, dentro dos leads processados, observa-se uma taxa de conversão positiva, com 15% dos clientes que recebem a oferta efetuando a assinatura, indicando que a estratégia deve focar em aumentar a cobertura dentro do 1% atual antes da expansão global.
  - **Métricas da Nova Arquitetura (Seguros)**: Em relação aos seguros, os números também estão abaixo do esperado, representando cerca de 0,3% do total de cotações frente à meta de 5%. Ronaldo Dias está explorando planos de rollout e mapeamento de perfis para melhorar esses indicadores e pretende validar essa estratégia com Lucas e Zé na segunda-feira.
  - **Alinhamento do Roadmap e Metas**: Houve um debate sobre a estratégia de atingimento de metas, com Jonattas Pedroso alertando que acelerar para perseguir volumes de cotação exigiria mudanças no roadmap atual. Eduardo Maçan reiterou que não há apego ao roadmap e que, se necessário, a priorização será ajustada para garantir o alcance dos objetivos e a descontinuação da arquitetura legada até o final do ano.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rtgsctvN_dUDghiwUV0JDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
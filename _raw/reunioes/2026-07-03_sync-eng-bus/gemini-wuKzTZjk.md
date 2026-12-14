# **ð Observações**  

 jul. 3, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjA3MDNUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Reunião abordou gargalos operacionais na arquitetura AutoEquity e inovações técnicas com foco na escalabilidade da plataforma.  
  
**Eficiência e Arquitetura AutoEquity**  
Implementação do Microservice ToolKit minimiza dependências externas durante aprovações. Nova arquitetura visa reduzir peso operacional até 2026.  
  
**Iniciativa Pressure Test**  
Utilização do Produto DAM valida o orquestrador via biblioteca Hypothesis. O objetivo é garantir robustez diante de múltiplas bifurcações operacionais.  
  
**Estratégia e Operações**  
Integração futura de IA nas unidades de negócio garante autonomia. Incidentes no backoffice foram resolvidos mediante reinicialização da aplicação.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Agendar apresentação: Incluir a apresentação do pressure test na agenda de terça feira para revisão com a equipe.
  - \[Eduardo Maçan, Rafa\] Realizar teste seguros: Desenhar cenários de conversação e avaliar ajustes necessários na arquitetura para o setor de seguros.
  - \[Renan Santos\] Revisar política: Participar da reunião com a Tati para discutir a política de CRIO e confirmar a necessidade de formalização.
  - \[Ronaldo Dias\] Divulgar projeto: Incentivar Marcelinho a promover a solucao do teste de pressao.
  - \[Ronaldo Dias\] Gerar resultados visuais: Baixar o codigo e gerar o relatorio visual dos testes de fluxo linear para inclusao na apresentacao.
  - \[O grupo\] Implementar decisoes assistidas: Refinar e desenvolver a solucao de decisoes assistidas e os testes necessarios para a sua validacao.
  - \[Ronaldo Dias\] Relatar incidente: Levantar os tempos e detalhes do bop para formalizar o historico do ocorrido.

  
  

### **Detalhes**

  - **Desafios com Aprovações de Princípios e Distintos**: Eduardo Maçan e Ronaldo Dias discutiram os gargalos enfrentados na aprovação de processos devido à ausência de engenheiros de nível "principal" e "distinguished" que estavam de férias. Como solução parcial, Ronaldo Dias mencionou que foi implementada uma alteração no Microservice ToolKit, permitindo que cada pessoa aprove sua própria estrutura, minimizando dependências externas.
  - **Progresso da Nova Arquitetura de AutoEquity**: Eduardo Maçan detalhou os avanços na nova arquitetura de AutoEquity, afirmando que a formalização no portal de operações está próxima de cobrir todas as necessidades até o momento do contrato. Ronaldo Dias pontuou que, apesar do progresso, ainda existem "zonas cinzentas" na política de contratos que exigem atenção, embora o processo de assinatura em si seja automático.
  - **Divergências de UF e Transferência de Garantia**: Foi debatido o impacto operacional de casos como a divergência de Unidade Federativa (UF) no cadastro do cliente e a transferência de garantia. Ronaldo Dias observou que esses casos, embora não sejam raros, exigem ações específicas dos clientes, como a transferência do veículo ou alteração de endereço, para resolução.
  - **Visão Estratégica e Transição de Arquitetura**: Eduardo Maçan explicou que a atual estrutura de nova arquitetura e o modelo de "Cateló" são temporários, com o objetivo de reduzir o peso operacional até 2026. A expectativa é que, em 2027, a organização alcance um modelo de "business as usual", com um planejamento estratégico a ser discutido em um encontro de liderança agendado para o final de agosto.
  - **Modelo Operacional da AI Factory**: Houve uma discussão sobre a escalabilidade da AI Factory. Eduardo Maçan e Ronaldo Dias concordaram que, embora a estrutura atual seja necessária para aprender e construir uma base, o modelo ideal a longo prazo envolve incorporar o conhecimento de IA dentro das próprias Unidades de Negócio (BUs) para garantir autonomia e escalabilidade.
  - **Conceito do Teste de Pressão (Pressure Test)**: Eduardo Maçan e Ronaldo Dias apresentaram a iniciativa de "Pressure Test" para o orquestrador de AutoEquity. O objetivo é utilizar um produto fictício, denominado "Produto DAM", para simular conversas não lineares e validar o comportamento do orquestrador sem gerar efeitos colaterais em outros produtos.
  - **Metodologia Técnica do Teste de Pressão**: Ronaldo Dias detalhou que a implementação utiliza a biblioteca "Hypothesis" em Python, que permite determinar uma variedade de entradas e validar resultados baseados em propriedades. Essa abordagem visa estressar aspectos funcionais e a modelagem do orquestrador, e não a capacidade de infraestrutura.
  - **Roadmap e Próximos Passos do Teste de Pressão**: Ronaldo Dias informou que o fluxo linear já está em fase de revisão de código, com previsão de conclusão. As próximas etapas incluem o desenvolvimento do fluxo de "decisões assistidas" (com meta para 31 de julho) e o fluxo de "alteração de dados", este último ainda sem data definida devido a dependências de outros projetos do trimestre.
  - **Complexidade de Refluxos Operacionais**: Ronaldo Dias apresentou um levantamento que categorizou mais de 80 motivos para refluxos de formalização e crédito. Esta complexidade justifica a implementação do Teste de Pressão para garantir que o orquestrador consiga lidar com todas as bifurcações e cenários adversos de forma automatizada.
  - **Continuidade Técnica e Handovers**: Ronaldo Dias assegurou que, durante suas férias, foi realizado um handover técnico para Vinícius e Gustavo. Há planos para retomar o tema na semana seguinte e, após a conclusão dos testes, apresentar artefatos visuais dos resultados para o restante da equipe.
  - **Resolução de Incidente (BOP) no Backoffice**: Ronaldo Dias reportou sobre um incidente ocorrido no backoffice e nos serviços de autorização, que causou lentidão em algumas requisições. A equipe, após investigar, identificou que a aplicação estava em um estado inconsistente e conseguiu restabelecer o serviço após um reinício.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=upfrUYrIFJT5hYh5UE_TDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
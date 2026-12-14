# ð Observações  

 mai. 28, 2026

## Novo AE \<\> dados

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Kauann Henrique De Oliveira](mailto:kauann.oliveira@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Ana Peres](mailto:ana.peres@creditas.com.br) [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Damares Gois](mailto:damares.gois@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Felipe Garcia De Oliveira](mailto:felipe.garcia@creditas.com) [Tiago Corga](mailto:tiago.corga@creditas.com) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com)

Anexos [Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjA1MjhUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit)

  
  

### Resumo

Reunião abordou otimização de custos, alinhamento da arquitetura de dados e padronização de métricas de negócio.  
  
**Arquitetura e Custos Cloud**  
O time discutiu a nova arquitetura modular focada na experiência do cliente e estratégias para controlar o consumo de dados no Cloud. O objetivo é evitar custos excessivos através de otimizações técnicas e restrições de uso.  
  
**Mapeamento e Metodologia Dados**  
Foi definido que as áreas devem listar os casos de uso para que a modelagem contemple as necessidades reais. A equipe focará em estruturar dados sem herdar legados complexos.  
  
**Padronização e Governança Métricas**  
O grupo decidiu organizar um fórum presencial para estabelecer uma fonte única da verdade e padronizar métricas de negócio. A atualização de dados foi fixada em intervalos de 2 horas.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Matheus Andrade\] Verificar fontes: Confirmar quais dados de CRM foram enviados para o Meridian.
  - \[Lucas Satiro\] Mapear dados: Enviar para Daniely os campos e tabelas necessários para a modelagem analítica.
  - \[Matheus Andrade, Daniely Luz Santos\] Refinar estrutura: Colaborar na definição da nova estrutura de tabelas para o CRM.
  - \[Matheus Andrade\] Mapear tabelas: Fornecer o mapeamento detalhado das tabelas para atualização dos descartes e alimentação do CRM.
  - \[Matheus Andrade\] Adicionar casos: Inserir casos de uso na planilha para detalhar os requisitos de dados.
  - \[Lucas Satiro\] Listar caminhos: Listar os caminhos das páginas para facilitar a análise no Mix Panel.
  - \[The group\] Padronizar definições: Organizar encontro para definir padrões de dados entre as áreas e garantir uma fonte da verdade confiável.
  - \[Matheus Andrade\] Registrar casos de uso: Submeter os casos de uso relacionados a camada de pre-lead e a estratégia de aquisição.
  - \[Matheus Andrade\] Validar dados internos: Confirmar se os dados internos enviados para validação no canal estão corretos.
  - \[O grupo\] Definir requisitos de tabelas: Finalizar a lista de requisitos e casos de uso das tabelas internas até quarta-feira. Este mapeamento é necessário para a modelagem de dados da Daniely.
  - \[Max Barroso\] Discutir jornada com Felipe: Conversar com Felipe sobre a nova jornada mapeada. O objetivo é apresentar o resultado na próxima semana.
  - \[Max Barroso\] Validar regras de CRM: Verificar se as novas regras de negócio para CRM possuem os parâmetros necessários para implementação. Apoiar Marina na validação dessas segmentações.
  - \[Daniely Luz Santos, Marina Prevot, Max Barroso\] Testar criação de eventos: Realizar teste da lógica de criação de eventos de status na segunda-feira as 16:30. Avaliar a viabilidade da demanda técnica.
  - \[Tatiana Nogueira\] Enviar cronograma: Fornecer as datas do cronograma do projeto para Aurelio. Esta informacao e essencial para definir o prazo de conclusão total do marketing.

  
  

### Detalhes

  - **Consumo e Custos de Redshift**: Daniely Luz Santos informou que houve um pico recorde de consumo de dados no Cloud, atingindo 242.000 em 26 de agosto. Matheus Andrade explicou que esse aumento foi decorrente de ajustes de última hora realizados para uma apresentação de resultados (MF), e o time discutiu a importância de entender esses dias de alto consumo para otimizar as análises e evitar custos excessivos. Foi estabelecido que o objetivo atual é controlar o uso, estabelecendo restrições quando necessário, enquanto se busca entender os padrões de consumo por área.
  - **Objetivos da Nova Arquitetura**: Tatiana Nogueira contextualizou a reunião, destacando que o objetivo semanal é o alinhamento de dados para a nova arquitetura (inicialmente focada em Autoecity, mas expansível para outras áreas de negócio). A nova estrutura visa ser modular, independente do core e focada na experiência do cliente, com o intuito de aumentar o nível de autosserviço e permitir conexões futuras com agentes da EI Factor. Tatiana enfatizou a necessidade de uma estrutura de dados robusta que evite "puxadinhos" e aproveite a estrutura analítica já criada pela equipe de Daniely Luz Santos.
  - **Estratégia de Versão de Dados**: Lucas Satiro questionou se as tabelas entregues eram versões finais, ao que Daniely Luz Santos esclareceu que não se trata de uma versão definitiva, mas de dados transferidos da origem para evitar a criação de legado. A orientação é que as áreas definam quais cruzamentos e tabelas de entrega (delivery) são necessários, para que a equipe de dados possa construir as tabelas de forma estruturada conforme a demanda, em vez de tentar adivinhar as necessidades dos usuários.
  - **Metodologia de Mapeamento de Dados**: Lucas Satiro expressou a dificuldade em mapear 259 itens em mais de 100 tabelas, solicitando orientações sobre o formato da entrega. Daniely Luz Santos sugeriu que as áreas informem os campos específicos e as origens dos dados, preferencialmente utilizando as consultas (queries) realizadas no ambiente Cloud, permitindo que a equipe de dados modele os campos necessários e substitua origens legadas por aplicações mais modernas.
  - **Definição de Use Cases e Analytics**: Lucas Satiro apresentou uma tabela inicial contendo áreas, objetivos e origens de dados, e Daniely Luz Santos solicitou que fossem adicionados os "use cases" para cada relatório, visando garantir que a modelagem contemple todas as informações necessárias em uma única tabela, facilitando o uso posterior. Lucas mencionou a necessidade de aprender a utilizar o MixPanel para análise de navegação, com o suporte de Marina Prevot.
  - **Padronização de Métricas e Fonte da Verdade**: Tatiana Nogueira e Marina Prevot pontuaram a falta de conceitos padronizados entre as unidades de negócio, como a definição de leads "returning" ou tipos de "topup". Atualmente, o time depende de tabelas como "temp tests", que não possuem uma governança clara. Foi decidido que a equipe precisa organizar um fórum presencial para definir uma "fonte da verdade" e padronizar essas marcações, evitando que cada área calcule métricas de maneiras divergentes.
  - **Roadmap de Marketing e CRM**: Marina Prevot discutiu o cronograma de Marketing, mencionando que a tabela de "leads returning" precisa ser atualizada para integrar dados da nova arquitetura. Daniely Luz Santos reforçou a necessidade de criar um novo produto de dados para CRM, separando as regras de negócio legadas das novas, e que o time deve trabalhar em conjunto para refinar essa estrutura sem herdar complexidades passadas.
  - **Integração de Dados Transacionais e Navegação**: Matheus Andrade destacou a necessidade de vincular dados transacionais (funil) com dados de navegação web (user ID), para entender melhor o comportamento de leads que já estão no funil versus novos visitantes. Daniely Luz Santos explicou que é possível criar categorias de comportamento baseadas em interações, utilizando o ambiente analítico para enriquecer a experiência do cliente e, potencialmente, devolver essas informações via reverso para os agentes.
  - **Gestão de Custos no Google Cloud (GCP)**: Marina Prevot e Daniely Luz Santos discutiram a importância de manter as análises complexas dentro do ambiente Rift, em vez do BigQuery (GCP), devido aos custos elevados de consultas mal otimizadas. Foi reforçado que, embora existam guardrails (barreiras de segurança) implementados para limitar custos (como o limite de 1000 por consulta), a migração das análises para o ambiente Rift é a estratégia recomendada para garantir sustentabilidade financeira.
  - **Frequência de Atualização e Lead Capture**: Tiago Corga indagou sobre a frequência de atualização das tabelas, com Daniely Luz Santos estabelecendo que o padrão será de 2 horas para o momento, dado que o real-time teria um custo proibitivo. Matheus Andrade enfatizou que a criação de leads é uma informação crítica que precisa de agilidade (preferencialmente atualização a cada 2 horas) para permitir a identificação rápida de problemas no site e otimização da captação, ponto que será considerado no roadmap de evolução dos dados.
  - **Mapeamento da Nova LOA**: Max Barroso relatou que está finalizando o mapeamento dos eventos da nova LOA e tentando realizar o "de-para" dos dados de customer. Houve uma discussão sobre a falta de clareza nos eventos atuais, descritos como "mascarados", e Max buscará Felipe para alinhar a redesenhar as réguas de gatilhos, garantindo que os parâmetros necessários para a segmentação estejam presentes nos eventos.
  - **Próximos Passos e Prazos**: Para encerrar, Tatiana Nogueira e Daniely Luz Santos solicitaram que os participantes entreguem os "use cases" e requisitos de dados até a próxima quarta-feira (considerando o feriado na semana seguinte). Daniely reforçou que, por enquanto, o foco deve ser nos dados internos, excluindo dados de tela que ainda estão em desenvolvimento, e que ela utilizará esse tempo para modelar os dados e tentar otimizar a estrutura para o próximo trimestre. Marina Prevot ficou responsável por alinhar com a equipe técnica o tempo necessário para a implementação das novas réguas, visando concluir o roadmap de marketing.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AJ2T2q44cvQ8YSqN4VcJDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
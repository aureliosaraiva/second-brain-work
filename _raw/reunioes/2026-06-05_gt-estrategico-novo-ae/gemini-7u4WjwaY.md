# ð Observações  

 jun. 5, 2026

## GT Estratégico Novo AE

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Vinicius Goromar~~](mailto:vinicius.goromar@creditas.com.br)

Anexos [GT Estratégico Novo AE](https://calendar.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjA2MDVUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit)

  
  

### Resumo

Análise da esteira de autosserviço priorizou melhorias na conversão e desempenho do sistema via otimização técnica.  
  
**Performance e Conversão**  
A arquitetura atual apresenta queda na conversão de propostas devido a tempos de carregamento excessivos. Priorizou-se a remoção do bloqueio na vistoria para reduzir o tempo de espera.  
  
**Orquestração e Inteligência**  
O sistema opera atualmente como filtro, sendo necessária a validação da lógica de orquestração. Decidiu-se realizar simulações independentes para testar cenários e validar o funcionamento do fluxo.  
  
**Arquitetura e Escopo**  
O foco do fórum permanece na migração da esteira atual, mantendo as discussões de longo prazo em outros grupos. A arquitetura do refinanciamento está consolidada para garantir consistência omnicanal.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Otimizar Loading: Ajustar a experiência de carregamento na tela de proposta para que o processamento continue automaticamente sem que o usuário precise atualizar a página. Incluir uma mensagem informando que o processamento está em curso para que o usuário permaneça na tela.
  - \[Lucas Satiro, Ronaldo Dias\] Validar Gatilho Fallback: Validar se o gatilho de 7 dias para envio de mensagens de fallback está funcionando corretamente conforme planejado.
  - \[Cloud\] Atualizar Roadmap: Atualizar os dados do cronograma e marcos do roadmap na planilha compartilhada para garantir que todas as equipes tenham concluído o preenchimento com datas precisas.
  - \[Tatiana Nogueira\] Apresentar Orquestrador: Organizar uma reunião para apresentar o funcionamento do orquestrador e os fluxos de trabalho para que a equipe possa testar cenários e estressar as possibilidades sem a necessidade de escrita de código imediata.
  - \[Tatiana Nogueira\] Atualizar experiencia: Revisar e atualizar a jornada de Top incorporando os feedbacks e evolucoes discutidos previamente.
  - \[Tatiana Nogueira, Gabriela Marques\] Alinhar arquitetura: Consolidar o fluxograma com a visao geral de todos os componentes da jornada para alinhar o funcionamento entre as diferentes iniciativas.

  
  

### Detalhes

  - **Performance e Conversão de Leads**: Lucas Satiro apresentou uma análise do desempenho da nova arquitetura de autosserviço, que processa cerca de 1.600 a 1.700 leads, destacando um problema crítico de conversão entre a tela de proposta e a escolha da proposta. Observou-se uma taxa de conversão de 9,3% na nova esteira, em comparação aos 30% registrados na arquitetura antiga, indicando um ponto de atenção prioritário.
  - **Otimização do Tempo de Carregamento**: Foi identificado que tempos de carregamento excessivos, que podem chegar a 60 segundos ou mais, têm causado desistência de usuários. A equipe propôs alterar a mensagem de erro para manter as pessoas na página, instruindo-as a aguardar enquanto o processamento continua, evitando que fechem ou reiniciem o fluxo.
  - **Política de Isenção de Vistoria**: Ronaldo Dias e Tatiana Nogueira discutiram como a política de isenção de vistoria atua como um fator bloqueante, gerando um tempo de espera médio de 80 segundos. A estratégia definida é remover esse bloqueio, permitindo que a oferta seja exibida enquanto a política é processada em paralelo, com previsão de implementação para as próximas semanas.
  - **Efetividade do Envio de Mensagens**: Houve um debate sobre a eficácia das comunicações com os usuários. Embora a correção na estrutura de envio de mensagens tenha sido realizada, constatou-se que esta ação não resolveu a queda na conversão da escolha da oferta, confirmando que a prioridade de atuação deve ser a melhoria do carregamento da tela.
  - **Fluxo de Fallback**: Lucas Satiro mencionou a ausência de leads de fallback na tela de proposta, sendo necessária uma verificação para confirmar se o gatilho de sete dias para direcionamento está funcionando conforme o esperado. Tatiana Nogueira esclareceu que o portal de operações para formalização está sendo integrado e que o fallback abrange diversas situações, como análise de crédito ou problemas de perfil, além da formalização.
  - **Roadmap e Marcos do Projeto**: Tatiana Nogueira detalhou o cronograma de entregas (PMO), confirmando que fluxos como assinatura em tela e portal de operações já foram concluídos. Iniciativas como o desenvolvimento da Hub, componentes de residência, vistoria e adaptações para refinanciamento estão em curso, com o objetivo de centralizar a visibilidade das entregas dos diversos times.
  - **Inteligência da Orquestração**: Fabio Zveibil questionou a maturidade da inteligência do orquestrador, argumentando que o sistema atual opera mais como um filtro de aprovação do que como uma orquestração dinâmica. Ficou definido que a equipe realizará uma reunião dedicada para realizar simulações e testar cenários, independentemente da disponibilidade imediata dos componentes, para validar a lógica de orquestração.
  - **Gerenciamento de Escopo e Foco do Fórum**: Surgiu uma discussão sobre a inclusão de temas de longo prazo, como plataformas agênticas, neste fórum. Aurélio Saraiva e Tatiana Nogueira reforçaram que o foco deste grupo deve permanecer estritamente na migração da esteira atual, mantendo as discussões de longo prazo em outros fóruns, embora a conexão com as iniciativas de inteligência artificial seja mantida.
  - **Alinhamento com a Fábrica de Inteligência Artificial (AI Factory)**: Foi discutida a necessidade de evitar duplicidade de esforços entre os agentes de vendas e de backoffice. A equipe planeja utilizar a reunião de planejamento (PI Planning) da próxima segunda-feira para alinhar as responsabilidades dos agentes, garantindo que a orquestração coordene os fluxos de forma eficiente e sem conflitos de atuação.
  - **Omnicanalidade da Nova Arquitetura**: Renato Gonçalves questionou a omnicanalidade no novo modelo. Foi confirmado que a arquitetura foi desenhada para que a base de dados seja integrada, permitindo que um fluxo iniciado em um canal, como o web, possa ser continuado ou consultado por outros meios, incluindo a atuação de consultores internos.
  - **Arquitetura do TopUp (Refinanciamento)**: Tatiana Nogueira e Aurélio Saraiva asseguraram que a arquitetura para o TopUp está consolidada, utilizando o componente central de proposta (proposal), garantindo que a lógica de negócio seja agnóstica ao canal. Esta abordagem evita o desenvolvimento de soluções improvisadas e mantém a consistência com a jornada de primeiro empréstimo.
  - **Experiência do Usuário no TopUp**: Rafaela Grochewski descreveu a jornada de refinanciamento, que permite a escolha de configuração por prazo ou, futuramente, por parcela. A equipe reconheceu a necessidade de revisar a interface após feedbacks de testes de usabilidade, buscando simplificar a experiência para que não seja complexa para o usuário final.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KOWzakM5lSHnx14GIHPuDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
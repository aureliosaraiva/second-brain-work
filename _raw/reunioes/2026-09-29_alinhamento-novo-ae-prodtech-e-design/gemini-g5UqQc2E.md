# **ð Observações**  

 set. 29, 2026

## **Alinhamento Novo AE \[prodtech e design\]**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~rafaela.grochewski@creditas.com~~](mailto:rafaela.grochewski@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjA5MjlUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### **Resumo**

Planejamento estratégico de Home Equity e Auto Equity com alocação de recursos e definição de escopo para Q4.  
  
**Planejamento e Desafios de Q4**  
Equipe debateu o trade-off entre concluir Auto Equity e iniciar Home Equity com recursos reduzidos.  
  
**Estratégia de Arquitetura e Camunda**  
Decidido recortar um perfil inicial para Home Equity usando o orquestrador Camunda com direcionamento híbrido.

  
  

### **Decisões**

## **Alinhada**

  - **Exclusão de contratos de Home no Q4** Ficou acordado que os contratos de Home Equity não serão implementados durante o quarto trimestre.
  - **Estratégia de escopo para Home Equity no Q4** Ficou alinhado que o escopo de Home Equity no Q4 irá até a etapa anterior à vistoria, direcionando os casos para a esteira antiga e priorizando a resolução de exceções do perfil selecionado.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Alinhar Q4 com Gabi: Discutir as limitações de entrega e as prioridades do trimestre com Gabi para ajustar as expectativas do Q4.
  - \[Tatiana Nogueira\] Listar trade-offs: Identificar os riscos operacionais e as funcionalidades que serão sacrificadas caso a equipe seja reduzida durante o Q4.
  - \[Tatiana Nogueira, Renan Santos\] Avaliar capacidade: Realizar um exercício de planejamento para determinar o volume de entregas possível com a nova configuração de equipe planejada.
  - \[Eduardo Maçan\] Enviar calendários de férias: Extrair e enviar calendários de férias. Compilar imagens das ausências da equipe para posterior análise.
  - \[Ronaldo Dias\] Consolidar calendário de férias: Gerar visão consolidada de ausências. Utilizar os registros de férias capturados para criar uma planilha ou visão organizada através de inteligência artificial.
  - \[Gustavo, Mateus\] Corrigir edição de dados: Corrigir problemas na edição de dados. Executar as correções identificadas no sistema para garantir a integridade das informações.
  - \[A equipe\] Monitorar métricas operacionais: Monitorar taxas de desistência pós assinatura e volume de leads. Acompanhar métricas de clientes para avaliar a necessidade de restrição de público ou ajustes na estratégia.

  
  

### **Detalhes**

  - **Guilda de Observabilidade e Estrutura de Equipe para Home Equity**: Ronaldo Dias comentou sobre a apresentação da guilda de observabilidade realizada pelo time de \*core components\* (com Vini e Marcelinho) e um ponto de contato do DataDog. Eduardo Maçan apresentou um artefato em árvore gerado a partir de planilhas e Obsidian para definir a estrutura de time de Home Equity, criado para atender a questionamentos da área de \*People\* e do Ricardo.
  - **Planejamento de Q4 e Alinhamento de Trade-offs entre Auto e Home Equity**: Tatiana Nogueira apontou a dificuldade de entregar todo o escopo de Q4 para \*Auto Equity\* (igualando a esteira atual e a nova) e a necessidade de alinhar os direcionamentos com Gabi. Eduardo destacou que, diante da pressão para ceder pessoas para outras áreas e da expectativa de \*headcount\*, existe um \*trade-off\* crítico entre iniciar \*Home Equity\* ou finalizar o \*Auto Equity\*, exigindo o levantamento prévio de impactos e entregas que seriam deixadas de lado.
  - **Análise de Capacidade de Entrega com Equipe Reduzida**: Tatiana Nogueira e Renan Santos avaliaram a viabilidade de iniciar \*Home Equity\* sem concluir adequadamente o \*Auto Equity\*, considerando um cenário com três desenvolvedores a menos. Renan e Ronaldo Dias alinharam a necessidade de dimensionar o que a equipe reduzida consegue entregar de forma realista.
  - **Foco no Portal de Operações e Funcionalidades para Operadores**: Eduardo Maçan relatou que os resultados da última revisão de métricas (\*MFLE\*) confirmaram a necessidade de priorizar o portal de operações e as funcionalidades para consultores e operadores, atingindo alta eficácia antes de expandir as faixas de atendimento. Tatiana Nogueira ponderou que para \*Home Equity\* apostaria inicialmente em agentes de inteligência artificial combinados com humanos, antecedendo o autoserviço.
  - **Dificuldades de Alocação de Recursos para a AI Factory**: Tatiana Nogueira e Eduardo Maçan discutiram a exigência institucional de ceder pessoas para a \*AI Factory\* para tocar \*Home Equity\*. Eduardo explicou que a liderança solicitou duas pessoas do portal de operações para tocar o projeto agêntico, gerando um conflito de prioridades, já que o time de operações possui apenas dois integrantes alocados em \*Auto Equity\*.
  - **Escassez de Recursos e Justificativa de Pessoal**: Eduardo Maçan e Ronaldo Dias debateram a restrição generalizada de recursos ("cobertor curto") em várias frentes, incluindo \*core components\* e catálogo. Eduardo pontuou que manter e expandir o número atual de profissionais exige justificativas sólidas diante das cobranças de reestruturação interna.
  - **Estratégia de Experiência com Agentes de IA em Home Equity**: Tatiana Nogueira defendeu o uso de agentes de inteligência artificial em \*Home Equity\* para acelerar o desenvolvimento e escalar a conversão de ponta a ponta. Ronaldo Dias e Renan Santos argumentaram que a arquitetura nova precisa existir minimamente para a inteligência artificial operá-la e que \*Home Equity\* demanda um \*backoffice\* complexo e criação de \*workflows\* de \*backend\*.
  - **Complexidade da Jornada de Home Equity Comparada a Auto Equity**: Renan Santos destacou que a jornada de \*Home Equity\* de ponta a ponta é consideravelmente mais complexa que a de \*Auto\*, devido a processos manuais, volume de documentação, ausência de fluxos automatizados pré-existentes (como biometria e documentoscopia) e forte dependência de \*backoffice\*. Ronaldo Dias pontuou que o ganho principal para a unidade de negócios reside em encurtar o tempo entre a criação do \*lead\* e a emissão da oferta para o cliente.
  - **Gargalos Sistêmicos e Otimização do Tempo de Oferta**: Ronaldo Dias explicou que análises internas mostraram processos sistêmicos lentos e pouco otimizados, como a preparação para análise de crédito que leva cerca de três minutos, somada a um motor de crédito totalizando de sete a oito minutos em média. Ronaldo sugeriu que o novo orquestrador (Camunda) pode ignorar validações desnecessárias para o público-alvo padrão, encaminhando \*leads\* elegíveis diretamente para o crédito.
  - **Estratégia de Esteira Híbrida e Orquestrador Camunda para Home Equity**: Ronaldo Dias apresentou um desenho em ferramenta (Miro) propondo que a jornada de \*Home Equity\* inicie no novo orquestrador (Camunda) realizando etapas iniciais (crédito, biometria, documentos básicos, comprovante de renda) e, a partir de determinado ponto, faça um direcionamento (\*handover\*) para a esteira antiga. Eduardo Maçan avaliou que atingir a etapa de oferta com tempo de resposta menor já agregaria valor caso a entrega total em Q4 seja parcial.
  - **Definições de Design e Experiência de Oferta em Home Equity**: Ronaldo Dias e Raul Sobota discutiram que a tela de oferta de \*Home Equity\* deve exibir o valor aprovado sem exigir uma seleção efetiva de proposta fechada, servindo apenas para orientar o usuário para a etapa de vistoria/laudo, diferentemente do modelo adotado em \*Auto Equity\*. Ronaldo detalhou que a oferta final e efetiva só ocorre após o crédito pós-laudo, momento em que o consultor apresenta as condições contratuais finais.
  - **Análise de Dados Iniciais e Perfis de Clientes em Home Equity**: Ronaldo Dias esclareceu que a primeira análise de crédito utiliza os dados informados pelo cliente e informações de birôs, dispensando buscas documentais manuais para uma grande parcela dos casos. Ronaldo pontuou que cerca de 15% dos clientes (como parceiros B2B) caem em zonas cinzentas ou necessitam de análises manuais e dados de cônjuges, perfis que não devem ser priorizados inicialmente no escopo reduzido.
  - **Estratégia de Implementação Gradual e Estangulação do Camunda**: Ronaldo Dias sugeriu criar instâncias no Camunda para todos os \*leads\*, pausando os da nova esteira no início e transferindo-os via API quando necessário. Ronaldo comparou essa estratégia com o processo histórico de substituição (\*estrangulamento\*) do Pipefy pelo Camunda.
  - **Estrutura de Backoffice, Contratos e Operações Cartorárias**: Ronaldo Dias detalhou que o Camunda gerencia atualmente o setor jurídico, formalização, liberação e operações cartorárias (agendamento de minuta, conferência interna, registro em cartório e antecipação de pagamentos). Eduardo Maçan questionou a possibilidade de realocar desenvolvedores de \*Trust and Contracts\* para o projeto de \*Home Equity\*, ao que Ronaldo ponderou os desafios técnicos e as férias agendadas de integrantes como Thiago Lobo no Q4.
  - **Absorção Temporária de Plataforma de Self-Healing**: Eduardo Maçan relatou alinhamento com Igor sobre absorver temporariamente uma plataforma de \*self-healing\* gerida pelo time de \*core components\* para ajustes de transição antes de repassá-la para a tecnologia corporativa. Ronaldo Dias e Eduardo avaliaram as opções de alocação de desenvolvedores do time de \*Trust\* (como Gustavo Akira) para componentes de documentação.
  - **Lições Aprendidas sobre Exceções e Perfis em Auto Equity**: Eduardo Maçan apresentou uma reflexão sobre a distribuição de \*leads\* em \*Auto Equity\*, indicando que a alta fragmentação de casos de exceção exigiu um portal de operações robusto e que a equipe não deve repetir o erro de expandir perfis de clientes antes de garantir que todas as exceções do perfil inicial estejam resolvidas pela nova arquitetura. Tatiana Nogueira e Ronaldo Dias confirmaram que a conversão real do perfil ouro ficou abaixo do esperado devido à falta de \*fit\* para lidar com tais exceções.
  - **Consenso sobre o Escopo de Home Equity para Q4**: Eduardo Maçan, Ronaldo Dias e Tatiana Nogueira consolidaram o entendimento de que a estratégia para \*Home Equity\* em Q4 será recortar um perfil inicial (ex: solteiros, sem participante adicional), focando em sanar todas as exceções daquela fatia até a etapa anterior ao laudo (vistoria), e derivar o restante para a esteira antiga enquanto o \*backoffice\* é reescrito incrementalmente.
  - **Complexidade de Regras e Checklists de Documentos no Backoffice**: Ronaldo Dias explicou que a reescrita do \*backoffice\* envolve dezenas de tarefas complexas, incluindo gestão de checklists de documentos, regras condicionais por perfil e exceções tratadas pelo jurídico, o que demanda esforço significativo de testes e validação.
  - **Propostas de Reestruturação de Equipes e Gestão de Férias**: Ronaldo Dias apresentou opções de realocação de desenvolvedores entre \*Orchestration\* (mantendo Mateus Alcova) e \*Trust\* (considerando Gustavo Akira). Eduardo Maçan e Ronaldo mapearam o impacto das férias agendadas no Q4 para integrantes como Gustavo, Mateus, Renato e Samuel nos meses de outubro e novembro, utilizando o sistema HCM para consulta dos calendários da equipe.
  - **Monitoramento de Métricas Pós-Assinatura em Auto Equity**: Nas considerações finais, Ronaldo Dias recomendou acompanhar de perto o volume de clientes que possam estar desistindo após a assinatura na esteira de \*Auto Equity\*, alinhando insumos trazidos pelo consultor Lucas para verificar se as assinaturas estão se convertendo efetivamente em pagamentos concluídos.
  - **Assinatura de Documentos**: Renan Santos informou que um documento chegou para assinatura, ao que Ronaldo Dias complementou mencionando que já há pessoas realizando as assinaturas.
  - **Correção de Erros na Edição de Dados**: Renan Santos relatou a identificação de um problema durante o acompanhamento da edição de dados e especificou que direcionou a resolução da questão para Gustavo e Mat.
  - **Monitoramento do Volume de Leads e Controle de Esteira**: Ronaldo Dias levantou a necessidade de monitorar o crescimento no volume de leads para manter o controle do limite de 18%, sugerindo uma possível restrição de público para evitar uma abertura excessiva na esteira atual. Ronaldo Dias acrescentou que não foi percebido um aumento abrupto ("boom") de leads, mas reforçou a importância da cautela para não assumir uma proporção maior do que a adequada.
  - **Transição para o Checkpoint de Crédito**: Ronaldo Dias propôs avançar para a pauta de checkpoint de crédito, obtendo a concordância de Tatiana Nogueira, enquanto Eduardo Maçan e Raul Sobota encerraram a participação na chamada.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XEPTuvNpGyor66sjCTH_DxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
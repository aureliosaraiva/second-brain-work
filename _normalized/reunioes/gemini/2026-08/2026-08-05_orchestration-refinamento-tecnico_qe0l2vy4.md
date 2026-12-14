---
title: "[Orchestration] Refinamento Técnico"
date: 2026-08-05
datetime_madrid: "2026-08-05 20:41"
datetime_brt: "2026-08-05 15:41"
source: gemini-meet-notes
drive_id: 19ib1_D0sWKFl3klwlfnAx3IA9kw7fTGDH3Gqe0l2vy4
drive_url: "https://docs.google.com/document/d/19ib1_D0sWKFl3klwlfnAx3IA9kw7fTGDH3Gqe0l2vy4/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Kauan Takeda, Marcelo Rodrigues (Marcelinho), Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Thiago Kido]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-05_orchestration-refinamento-tecnico/gemini-qe0l2vy4.md
raw_id: reu-2026-08-05-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

A reunião abordou a implementação de edição de propostas e fluxos de Garantia de Qualidade comercial.

**Edição de proposta backoffice**
A funcionalidade permite ajustes de crédito, garantindo que alterações desencadeiem uma reanálise necessária. Ficou decidido que a tela de revisão será mantida para validar dados antes da assinatura.

**Fluxo comercial e documentos**
O time comercial realizará o upload e classificação de documentos, enquanto a formalização validará as informações inseridas. Isso centraliza o cadastro e reduz a necessidade de múltiplas iterações.

**Automação e estratégia operacional**
A priorização de regras simples de automação visa reduzir intervenções manuais constantes entre as equipes. A estratégia mantém uma visão macro das tarefas, evitando a fragmentação excessiva do processo.

## Detalhes

- **Contexto e Pauta da Reunião**: A reunião iniciou com o alinhamento de dois temas principais: a implementação de uma nova funcionalidade de edição e revisão de propostas no backoffice, introduzida por Raul Sobota, e a extensão da implementação de Qualidade Assegurada (QA) externa, apresentada por Erika Miwa Takahama. Foi esclarecido que o objetivo da edição de proposta é oferecer uma solução definitiva, evoluindo a experiência do usuário, cujas melhorias serão retroalimentadas no sistema.
  - **Visão Geral da Edição de Proposta**: Raul Sobota apresentou o conceito da nova funcionalidade, que permite ao usuário editar valores de crédito e parcelas em uma tela de resumo antes da assinatura do contrato. O design inclui um aviso claro de que qualquer alteração realizada implicará em uma reanálise da proposta, garantindo que o usuário esteja ciente das consequências antes de salvar.
  - **Fluxo de Reanálise e Processo de Aprovação**: Caso o usuário modifique os valores, o sistema prossegue com uma reanálise. Se a proposta for aprovada ou cair em análise manual, o fluxo direciona o cliente para as próximas etapas de contrato. Para evitar loops de revisão, uma vez que a análise manual do backoffice aprova os ajustes, o cliente é direcionado diretamente para a tela de contrato, sem retornar à tela de resumo.
  - **Regras de Alçada e Análise Manual**: Renan Santos esclareceu que a análise manual é necessária quando o valor solicitado excede limites automáticos, como 50.000 para primeiros empréstimos ou 70.000 em outros casos. A análise, neste contexto, não altera o crédito do cliente, mas valida o ticket solicitado dentro da alçada permitida pela política da instituição.
  - **Decisão sobre a Exibição da Tela de Revisão**: O grupo debateu se a tela de resumo/revisão deveria ser exibida novamente após o processo de reanálise. Renan Santos defendeu que manter a tela de revisão é importante para garantir que o cliente valide as informações finais antes da assinatura, mesmo que isso represente uma etapa intermediária. Ficou acordado que este passo faz parte do processo de formalização do contrato.
  - **Integração Técnica e Fluxo de Contrato**: Foi discutida a necessidade de integrar a nova etapa de revisão dentro do domínio do orquestrador, e não como parte do componente de contrato existente. Renan Santos explicou que o fluxo utilizará uma feature flag para gerenciar a lógica de redirecionamento, permitindo pular etapas quando o cliente já tiver confirmado suas escolhas.
  - **Design System e Implementação da Interface**: Raul Sobota e Mateus Alcova discutiram se a nova interface deve seguir o design system antigo ou adotar um novo. Mateus Alcova sugeriu a utilização do novo design system para evitar retrabalho futuro, embora isso dependa de cronogramas de desenvolvimento e da complexidade de recriar componentes como sliders. Raul Sobota ficou responsável por validar essa estratégia com a equipe de design.
  - **Independência das Etapas de Proposta e Contrato**: Foi reforçado que a tela de revisão de proposta é uma etapa distinta da geração de contrato. A revisão é um pré-requisito criado para permitir a edição de valores, e o sistema deve ser capaz de distinguir entre uma nova revisão e o fluxo padrão de contrato.
  - **Estrutura do BFF e Lógica de Transição**: O Backend-for-Frontend (BFF) será responsável por gerenciar a complexidade de transição, decidindo, com base no status da etapa de "revisão de proposta", se o usuário deve ver a tela de revisão ou ser encaminhado diretamente para a assinatura do contrato. Essa abordagem mantém a complexidade oculta para o usuário, garantindo uma experiência fluida.
  - **Introdução à Implementação de QA Externo**: Erika Miwa Takahama apresentou o estudo sobre decisões assistidas para tarefas de formalização e comercial envolvendo QA externo. O fluxo planejado envolve o time comercial recebendo tarefas para coletar documentos, seguidas por uma tarefa de formalização para análise desses anexos.
  - **Interface e Permissionamento para Comercial**: Para o uso da ferramenta de decisões assistidas, Erika Miwa Takahama propôs a criação de uma aba de tarefas específica para o comercial. Foi discutido que, embora o formalização precise mapear os motivos de reprovação ou pendência, o comercial necessita de permissões adequadas para visualizar as tarefas sem acesso indevido a dados restritos de outras áreas.
  - **Gestão de Documentos em Tarefas**: O grupo abordou a funcionalidade de upload, edição e remoção de documentos durante as tarefas de QA. Houve consenso de que deve ser possível editar ou remover apenas os documentos que foram inseridos pelo próprio colaborador, evitando a alteração de documentos sensíveis que não foram carregados por eles.
  - **Desafios de Usabilidade e Visibilidade de Tarefas**: Erika Miwa Takahama apontou a dificuldade de distinguir visualmente entre diferentes tipos de tarefas (ex: divergência de endereço versus requisitos de QA externo). Embora o uso de notas ajude na comunicação, o sistema atual carece de um mecanismo para ajustar a interface dinamicamente conforme a natureza da tarefa, um ponto que será gerenciado através da estrutura atual de tarefas.
  - **Adaptação do Reason ID e Orquestrador**: Renan Santos sugeriu adaptar o fluxo de dados para que o "reason ID" da tarefa anterior seja registrado na nova tarefa, permitindo que o backoffice comercial saiba exatamente o que gerou a demanda. Embora isso exija um esforço de desenvolvimento adicional, Marcelo Rodrigues (Marcelinho) e Kauan Takeda discutiram a importância dessa estrutura, visto que a equipe comercial precisará de orientações claras sobre como interagir com o cliente, independentemente de futuras automatizações.
  - **Desafios na Experiência Comercial e uso do MDO**: O grupo discutiu as dificuldades atuais em mapear as ações da equipe comercial através de etapas (steps), resultando em uma dependência do sistema de "notas" dentro do MDO. Renan Santos destacou que, como a tela comercial atua como um visualizador de protocolo de análise (lap), falta um mapeamento claro das ações necessárias, tornando o uso de notas essencial até que uma estrutura melhor seja implementada.
  - **Proposta de Abas de Documentos**: Erika Miwa Takahama sugeriu manter a estrutura atual sem criar uma aba de tarefas específica para o comercial, utilizando, em vez disso, uma aba de documentos. Renan Santos concordou que essa funcionalidade de anexar documentos seria útil e reutilizável para outros casos no futuro, permitindo que o comercial edite e anexe arquivos sem a necessidade de fluxos de tarefas complexos.
  - **Responsabilidades no Preenchimento de Informações de IQ**: Erika Miwa Takahama propôs que, após o comercial anexar o documento, uma nova tarefa fosse criada para a equipe de Formalização, que seria responsável por preencher informações como nome da instituição, CNPJ e valor do IQ. Renato Filippelli observou que esses dados não são extraídos automaticamente no momento, reforçando a necessidade de um processo claro para esse preenchimento.
  - **Classificação de Documentos para o BSP**: Ronaldo Dias enfatizou a necessidade de uma classificação ("type") precisa para os documentos enviados, garantindo que o sistema BSP consiga identificar corretamente o boleto bancário. A discussão esclareceu que, embora outros documentos como contratos possam estar presentes para análise de risco, o processo de pagamento depende especificamente da identificação correta do boleto.
  - **Centralização do Cadastro de Dados pelo Comercial**: Renan Santos argumentou que seria mais eficiente permitir que a equipe Comercial insira o nome da instituição, CNPJ e valor do IQ no momento do upload, em vez de delegar isso para a Formalização, evitando a necessidade de múltiplas iterações de tarefas. Renato Filippelli e os demais participantes concordaram que o Comercial deve realizar o cadastro inicial, enquanto a Formalização terá a permissão para editar e validar essas informações.
  - **Gestão de Múltiplos Documentos**: O grupo debateu como lidar com casos em que múltiplos arquivos são carregados. Ronaldo Dias e Renan Santos concluíram que, embora o BSP precise principalmente do boleto, é preferível permitir que o usuário selecione qual arquivo é o correto do que depender de adivinhação automática, especialmente considerando a evolução futura do sistema.
  - **Estratégia de Tarefas Genéricas vs. Específicas**: Renan Santos expressou preocupação em continuar utilizando tarefas genéricas de Formalização. A equipe discutiu a complexidade de direcionar ações da Formalização sem uma segmentação clara. Foi reconhecido que, embora tarefas específicas para cada motivo de pendência possam ser ideais no futuro, o sistema atual demanda uma abordagem mais flexível para gerenciar problemas simultâneos, como IQ e F divergente, de forma consolidada.
  - **Melhoria na Interface e Fluxo de Upload**: Ronaldo Dias sugeriu uma melhoria na interface, onde o upload do documento e o preenchimento dos dados ocorrem no mesmo contexto. Ao combinar a seleção do tipo de documento com o preenchimento dos campos obrigatórios, o fluxo se torna mais simples para o usuário. Erika Miwa Takahama e o grupo alinharam que o Commercial ficará responsável por esse input inicial.
  - **Fluxo de Validação pela Formalização**: A equipe chegou a um consenso de que o comercial fará o upload e a classificação do boleto, preenchendo os dados necessários. A Formalização terá uma tarefa subsequente apenas para validar as informações inseridas. Renan Santos ressaltou que esse modelo evita loops de reanálise desnecessários, a menos que um erro real seja detectado, caso em que o fluxo de pendência pode ser acionado.
  - **Perspectiva de Futuro e Visão Macro**: Renan Santos e Ronaldo Dias discutiram a estratégia de longo prazo para a gestão de tarefas. Eles reconheceram que, embora tarefas granulares possam facilitar a automação, a necessidade atual é manter uma visão macro para análise de risco, o que justifica, por enquanto, a manutenção de tarefas mais abrangentes em vez de fragmentar o processo excessivamente.
  - **Automação de Regras Simples entre Crédito e Formalização**: Erika Miwa Takahama levantou preocupações sobre o fluxo frequente de "vai e volta" entre as equipes de Crédito, Comercial e Formalização. Renan Santos e o grupo concordaram que regras simples, como verificar se o valor do IQ excede o valor total da operação, devem ser automatizadas para eliminar a necessidade de intervenção manual e reduzir o atrito operacional.
  - **Conclusão e Próximos Passos**: A equipe finalizou o plano de implementar o fluxo onde o comercial cuida do upload e dos dados, e a formalização atua na validação. Decidiram também priorizar a automação dos cálculos simples de IQ para otimizar o processo. Renan Santos confirmou que os ajustes serão realizados, encerrando a reunião com o alinhamento de todos os participantes.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=VKqP9u2gourfOgTXwKFODxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

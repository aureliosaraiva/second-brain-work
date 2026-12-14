---
title: "[Orchestration] Refinamento Técnico"
date: 2026-12-02
datetime_madrid: "2026-12-02 20:43"
datetime_brt: "2026-12-02 16:43"
source: gemini-meet-notes
drive_id: 1helNdxpMpOdMUA5i2jtfaXnb0r6Zn-C2HnNk9UUerk4
drive_url: null
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Luiz Morais, Marcelo Rodrigues (Marcelinho), Mariana Munari, Mateus Alcova, Raul Sobota, Renan Santos, Ronaldo Dias, Vinicius Rodrigues]
absent: [Kauan Takeda, Naionara Ramos De Maceda, Renato Filippelli, Tatiana Nogueira, Thiago Kido]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-12-02_orchestration-refinamento-tecnico/gemini-k9UUerk4.md
raw_id: reu-2026-12-02-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

Revisão da cadeia de renda com bloqueios de tela e protótipos visuais.

**Revalidação da Cadeia de Renda**
Gustavo Bertolino propôs revalidar a cadeia de renda antes da validação. Etapas ativas devem ser canceladas.

**Integração da Calculadora**
Vinicius Rodrigues apresentou alternativas para simulação de renda. Erika Miwa Takahama planejou protótipos visuais.

**Modelo Global Comercial**
Marcelo Rodrigues sugeriu um botão global de início de atendimento. A equipe validou a abordagem conceitual.

## Detalhes

**Revalidação do Fluxo da Cadeia de Renda**: Gustavo Bertolino inicia a reunião propondo revalidar os passos da cadeia de renda quando houver alterações profissionais ou de renda, ajustando a implementação técnica para garantir que a reanálise ocorra antes da validação de renda, alinhando-se ao fluxo padrão desejado pelo time de crédito.

-----

**Estruturação Macro das Cadeias de Processo**: Gustavo Bertolino apresenta um desenho macro dividido em duas cadeias principais dentro de um refluxo de renda, sendo a primeira focada em reanálise de crédito com AC automático e subfluxos correspondentes, e a segunda dedicada à validação ou isenção de renda.

-----

**Interrupção e Cancelamento de Etapas Automáticas e de Backoffice**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) debatem o comportamento do sistema quando um sinal de alteração é recebido, definindo que etapas de coleta ativas devem ser canceladas imediatamente, enquanto etapas automáticas de backoffice podem aguardar a conclusão antes de reiniciar a cadeia.

-----

**Complexidade do Cancelamento e Alinhamento com Negócio**: Renan Santos aponta que o cancelamento de tarefas em andamento gera problemas operacionais recorrentes e sugere apresentar a proposta de fluxo ao time de negócio e comercial para uma tomada de decisão conjunta sobre a edição de dados.

-----

**Bloqueio de Edição em Tela no Front-End e Back-End**: Renan Santos, Marcelo Rodrigues (Marcelinho) e Erika Miwa Takahama alinham que a solução para evitar conflitos de dados consiste em implementar um bloqueio parcial dos campos de renda e situação profissional na interface e no BFF enquanto a cadeia estiver em execução.

-----

**Tratamento de Sinais Múltiplos na Cadeia de Reanálise de Crédito**: Gustavo Bertolino discute com Marcelo Rodrigues (Marcelinho) e Renan Santos o cenário de múltiplos sinais de alteração de situação profissional, concluindo que o bloqueio de tela impede comportamentos de vai-e-vem e o descarte indevido de leads.

-----

**Restrições para Edição de Dados pela Inteligência Artificial**: Renan Santos e Marcelo Rodrigues (Marcelinho) determinam que a IA não deve ter permissão para editar dados diretamente até que as regras estejam consolidadas em produção, exigindo transbordo para o comercial em caso de solicitações via IA.

-----

**Atualização de Renda Confirmada e Recálculo de Ofertas**: Vinicius Rodrigues explica que a alteração da renda confirmada no backoffice gera um sinal de pendenciamento interno para recalcular o valor máximo liberado e abrir um refluxo na trilha de oferta.

-----

**Cenários Extremos de Múltiplas Aberturas de Ofertas**: Gustavo Bertolino e Vinicius Rodrigues avaliam que edições repetidas pelo consultor comercial podem, no pior cenário, gerar telas de oferta consecutivas, embora na prática o alinhamento contínuo com o cliente evite alta frequência de ocorrências.

-----

**Posicionamento da Etapa de Escolha de Oferta no Fluxo**: Marcelo Rodrigues (Marcelinho), Renan Santos e Vinicius Rodrigues debatem a posição da etapa de escolha de oferta no fluxo, com Vinicius destacando que o orquestrador utiliza a escolha de oferta como pré-requisito obrigatório para o KYC.

-----

**Atribuição de Tarefas para o Comercial**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutem se as tarefas executadas pelo consultor comercial em substituição ao cliente aparecem como tarefas de cliente ou se há distinção operacional.

-----

**Concorrência entre Tarefas de Escolha de Oferta**: Vinicius Rodrigues, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino analisam a possibilidade de surgirem múltiplas tarefas de escolha de oferta simultâneas devido a edições de renda encadeadas, apontando a necessidade de cancelar todas as tarefas de coleta pendentes relacionadas à renda.

-----

**Distinção entre Reabertura de Coleta e Recálculo de Oferta**: Gustavo Bertolino e Vinicius Rodrigues esclarecem que a confirmação de renda com alteração do valor máximo liberado exige apenas a apresentação de uma nova oferta, sem requerer novos comprovantes do cliente, diferenciando o fluxo da coleta padrão.

-----

**Simulação versus Oferta Oficial**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutem a complexidade de diferenciar simulações de ofertas oficiais e a aplicação de disclaimers na tela para informar o cliente sobre alterações decorrentes de reanálises de renda.

-----

**Simulação de Renda e Escopo da Calculadora**: Vinicius Rodrigues e Marcelo Rodrigues discutiram a complexidade de simular fluxos de renda sem ampliar o escopo do sistema ou gerar etapas desnecessárias que confundiriam a jornada. Gustavo Bertolino corroborou que a criação de uma calculadora puramente simuladora exigiria infraestrutura adicional para rodar validações em paralelo sem emitir sinais válidos imediatamente. Marcelo Rodrigues destacou que o comercial precisa visualizar atualizações diretamente na tela para resolver pendências com o cliente de forma ágil.

-----

**Disparo de Refluxo na Alteração de Renda**: Marcelo Rodrigues explicou que a edição de renda pelo comercial aciona atualizações de ponteiros para o status solicitada. Vinicius Rodrigues apontou que gerenciar esses ponteiros e os disparos subsequentes de refluxo representa um desafio técnico significativo para a equipe. Gustavo Bertolino questionou como o valor da renda se reflete ao retornar para a calculadora durante o fluxo ideal.

-----

**Necessidade de Evitar Descarte Prematuro de Leads**: Marcelo Rodrigues mencionou um apontamento trazido por colaboradores sobre a impossibilidade de aguardar fluxos longos quando o cliente deseja apenas testar se uma renda hipotética gera uma oferta atrativa. Caso contrário, o cliente desiste e o lead é descartado sem necessidade. Gustavo Bertolino avaliou os impactos de cancelar ou manter etapas de oferta pendentes diante de alterações de dados.

-----

**Identificação do Tipo de Renda na Tela**: Mateus Alcova levantou a necessidade crucial de informar claramente na interface se a calculadora está utilizando renda informada ou confirmada. Vinicius Rodrigues ponderou que a simulação solicitada pelo cliente não exige necessariamente salvar a renda na ficha de imediato, funcionando apenas como parâmetro temporário.

-----

**Distinção entre Simulação e Efetivação de Proposta**: Vinicius Rodrigues sugeriu que a existência de uma calculadora parametrizada apenas para simulações facilitaria a operação, mantendo a seleção oficial de ofertas sempre vinculada à renda confirmada. Marcelo Rodrigues enfatizou que o salvamento atual dispara diretamente o refluxo, algo indesejável em momentos de mera simulação.

-----

**Posicionamento da Calculadora no Drawer**: Marcelo Rodrigues propôs integrar a calculadora dentro do drawer de edições com um botão de cálculo para recalcular ofertas com valor solicitado fixo. Erika Miwa Takahama e Vinicius Rodrigues analisaram as implicações de manter a calculadora apenas com modo de leitura dentro da tarefa de escolha de oferta.

-----

**Motivação dos Clientes para Ocultar a Renda Real**: Marcelo Rodrigues explicou que os clientes frequentemente informam valores inferiores aos reais por receio em relação à receita. Quando visualizam ofertas baixas, entram em contato com o comercial para atualizar a renda e avaliar novos valores liberados.

-----

**Integração de Campos de Renda na Tela de Escolha de Proposta**: Erika Miwa Takahama sugeriu incluir o campo de renda diretamente na calculadora como variante direta. Marcelo Rodrigues e Gustavo Bertolino debateram se tal alteração geraria imediatamente toda a cadeia de validação de renda e reabertura de precificação.

-----

**Tratamento de Sinais Simultâneos de Escolha de Oferta e Alteração de Renda**: Marcelo Rodrigues apontou que o envio simultâneo do sinal de proposta escolhida e de alteração de renda permite ao sistema processar ambas as ações. Vinicius Rodrigues e Gustavo Bertolino analisaram como comparar as ofertas e gerenciar eventuais divergências nas cadeias de validação do GZ.

-----

**Impacto da Alteração de Situação Profissional no Perfil de Risco**: Vinicius Rodrigues e Gustavo Bertolino destacaram que modificar a situação profissional altera o perfil de risco, exigindo a reexecução da análise de crédito antes de garantir a mesma oferta.

-----

**Experiência de Uso e Dados Exibidos no Drawer**: Erika Miwa Takahama argumentou que a aba de edição de dados no drawer deve conter informações completas, como situação profissional e ocupação, mesmo que a renda precise ser tratada na calculadora.

-----

**Sinalização de Conclusão do Atendimento Comercial**: Marcelo Rodrigues identificou que a ausência de um sinal claro de conclusão do atendimento comercial gera ambiguidades e múltiplos refluxos. Vinicius Rodrigues argumentou que as interações ocorrem de forma fluida e contínua, dificultando a marcação exata de término.

-----

**Reabertura de Tarefas e Controle de Edição**: Marcelo Rodrigues sugeriu a implementação de um comando explícito de conclusão para consolidar todas as alterações realizadas em uma única janela e compilar os refluxos necessários. Vinicius Rodrigues e Gustavo Bertolino discutiram o modelo atual de reabertura de tarefas de suporte e formalização.

-----

**Abordagem Proposta para Antecipar a Etapa de Proposta**: Gustavo Bertolino propôs uma solução para simplificar o fluxo, abrindo imediatamente a etapa de escolha de proposta com base na renda alterada, rodando a validação em paralelo. Marcelo Rodrigues concordou que a validação confirmará se a proposta original precisa ser mantida ou reaberta.

-----

**Atualização de Ponteiros para Renda Informada e Comprovada**: Vinicius Rodrigues e Gustavo Bertolino confirmaram que a alteração de renda atualizará o ponteiro para a renda informada, mudando posteriormente para a renda comprovada após a validação automatizada.

-----

**Alternativas de Funcionalidade para Simulação no Backoffice**: Vinicius Rodrigues apresentou duas alternativas: alterar ponteiros automaticamente ou criar uma funcionalidade específica no backoffice para simulações livres com qualquer valor de renda.

-----

**Atributos da Calculadora Somente Leitura**: Gustavo Bertolino, Mateus Alcova e Erika Miwa Takahama debateram a criação de um card separado ou aba lateral dedicada à simulação, permitindo manipular valores de renda e solicitado em modo de leitura.

-----

**Restrições de Seleção de Oferta em Modo Simulação**: Vinicius Rodrigues reforçou que a calculadora em modo simulação não permite efetivar a escolha da oferta, servindo apenas para testar condições antes da edição oficial.

-----

**Efetivação dos Valores Combinados com o Cliente**: Gustavo Bertolino detalhou que, após encontrar um valor viável na simulação, o comercial deve acessar o drawer e efetivar a renda combinada com o cliente.

-----

**Desafios de Usabilidade com Copiar e Colar Valores Simulados**: Erika Miwa Takahama e Marcelo Rodrigues apontaram riscos de falha operacional caso o operador precise copiar valores de uma tela de simulação e colá-los manualmente na tela de edição.

-----

**Riscos de Esquecimento no Salvamento de Dados**: Mateus Alcova e Marcelo Rodrigues enfatizaram que, em meio a dezenas de atendimentos simultâneos, o operador pode esquecer de clicar em salvar na tela oficial após simular, comprometendo o avanço do lead.

-----

**Consenso sobre o Fluxo Consolidado de Proposta e Validação**: Erika Miwa Takahama e Gustavo Bertolino retomaram o desenho de antecipar a proposta e rodar validações em paralelo, assegurando que divergências acionem reaberturas automáticas.

-----

**Disclaimers e Exibição de Alertas de Simulação**: Marcelo Rodrigues sugeriu a inclusão de avisos ou disclaimers nas telas indicando quando o cálculo é uma simulação sujeita à aprovação.

-----

**Sequenciamento entre Análise de Crédito e Exibição de Ofertas**: Marcelo Rodrigues concluiu que alterações na situação profissional exigem obrigatoriamente a reexecução prévia da análise de crédito antes de exibir novas ofertas baseadas na renda informada.

-----

**Disponibilidade da Calculadora e Impacto na Análise de Crédito**: Marcelo Rodrigues e Gustavo Bertolino discutiram se a calculadora de ofertas deve ficar disponível independentemente de alterações de renda. Marcelo Rodrigues apontou que, se a calculadora disparar o refluxo de renda sem editar a situação profissional, haverá inconsistências, pois a proposta gerada antes da análise de crédito seria inválida. Vinicius Rodrigues observou que a calculadora habilitada o tempo todo afeta a visualização do cliente, e um erro 500 no sistema foi identificado durante os testes por Mateus Alcova e Marcelo Rodrigues.

-----

**Alinhamento sobre o Fluxo de Oferta e Simulação**: Vinicius Rodrigues destacou que o fluxo previsto abre a tela de oferta para o cliente apenas no final para garantir a renda confirmada, embora o comercial exija uma visão da calculadora baseada na renda informada. Vinicius Rodrigues explicou que a tarefa de escolha de oferta retorna ao estado normal após a coleta ser reaberta, permitindo que o comercial simule sem concluir a tarefa imediatamente. Marcelo Rodrigues e Erika Miwa Takahama debateram as limitações de manter a calculadora solta em relação ao salvamento de dados e etapas.

-----

**Variantes de Telas de Simulação e Prototipagem**: Vinicius Rodrigues resumiu o objetivo de visualizar a oferta com base na renda informada e disparar o refluxo, enquanto Marcelo Rodrigues alertou sobre o risco de simulações desnecessárias caso ocorra desistência. Erika Miwa Takahama propôs criar protótipos no Figma com duas versões para validação com a equipe comercial: uma com a calculadora na tela de detalhes da proposta exigindo salvamento de renda e outra com campos de renda e situação profissional. Marcelo Rodrigues argumentou que a causa raiz do problema é a ausência de um conceito de início e fim para a atuação do comercial, o que evita edições fragmentadas.

-----

**Paradigma de Início e Fim para o Backoffice**: Marcelo Rodrigues sugeriu a criação de um fluxo com início e fim para as tarefas do backoffice, no qual o comercial inicia o atendimento, edita os dados necessários e envia para processamento em lote. Vinicius Rodrigues e Erika Miwa Takahama mapearam as opções de protótipo: uma utilizando a calculadora atual com alteração de ponteiro e outra exigindo uma calculadora extra para simulação sem salvar renda. Erika Miwa Takahama planejou apresentar os protótipos visuais na reunião subsequente com os stakeholders para alinhar as expectativas.

-----

**Ajustes na Calculadora e Integração com o Drawer**: Em discussão posterior, Gustavo Bertolino reforçou que o comercial deseja simulações imediatas, independentemente de a calculadora ser separada ou integrada. Erika Miwa Takahama e Vinicius Rodrigues analisaram a possibilidade de inserir a calculadora dentro do drawer de edição pessoal, permitindo simular e posteriormente salvar a renda e a situação profissional. Marcelo Rodrigues sugeriu um botão na calculadora que copia o valor simulado para a edição de dados e abre o drawer correspondente com o campo preenchido.

-----

**Viabilidade Técnica no Frontend**: Mateus Alcova confirmou a viabilidade técnica no frontend para persistir e transferir os dados da simulação entre telas utilizando React e ferramentas como React Use Context ou armazenamento em memória. Mateus Alcova pontuou que o pressionamento da tecla F5 limparia os dados armazenados na memória, aspecto considerado aceitável pela equipe.

-----

**Modelo Global de Atendimento Comercial e Conclusão**: Marcelo Rodrigues retomou a proposta de um botão global de iniciar atendimento comercial acima das abas, permitindo que o comercial edite livremente múltiplos dados cujas alterações sejam marcadas como variáveis sujas pelo orquestrador até o comando final de conclusão. Vinicius Rodrigues e Gustavo Bertolino validaram que essa abordagem evita disparos concorrentes e simplifica a orquestração do backend. Erika Miwa Takahama avaliou as opções de posicionamento do botão na interface e a equipe decidiu alinhar essa proposta conceitual com os stakeholders na reunião iminente.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=KzmXgB7YPfAG7g-lxSDNDxIVOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

---
title: "[Orchestration] Refinamento Técnico"
date: 2026-11-25
datetime_madrid: "2026-11-25 20:10"
datetime_brt: "2026-11-25 16:10"
source: gemini-meet-notes
drive_id: 1daivgTPBe-uMGxrF-u5fXoUuajE0b0jO0mDFZcV9Ngs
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
raw: _raw/reunioes/2026-11-25_orchestration-refinamento-tecnico/gemini-FZcV9Ngs.md
raw_id: reu-2026-11-25-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

Reunião de alinhamento sobre versionamento de renda e fluxos da Hub.

**Versionamento de renda e Hub**
Correção de bugs no versionamento de renda. Exibição de ofertas na Hub.

**Regras de edição de ofertas**
Definição de status do Offer Card. Tratamento de pendências de crédito.

**Orquestrador e fluxos de dados**
Ajustes no orquestrador e monitoramento de estados para edição de dados.

## Detalhes

**Problema de versionamento de renda e dados de persona**: Mateus Alcova relatou falhas em tarefas decorrentes de dados de renda (\`confirmed\` e \`uninformed\`) que persistem em vez de iniciarem zerados quando um lead possui histórico em outro produto. Vinicius Rodrigues esclareceu que o sistema cria uma versão com dados de aquisição, mas Mateus Alcova testou em ambiente de staging e constatou que o campo \`confirmed\` é mantido indevidamente. Vinicius Rodrigues identificou que ocorre um bug na extração de renda de aquisição, onde o sistema grava o primeiro tipo encontrado (\`monthly\` em vez de \`confirmed\`) no campo incorreto da persona. Marcelo Rodrigues (Marcelinho) classificou o comportamento como um erro sistêmico que afeta o histórico.

-----

**Configuração e uso do Cloud Code**: Marcelo Rodrigues (Marcelinho) informou a criação de uma linha de entrega de garantia focada na identificação de lead \`topup\` para integrar regras em \`LAN Products\`. Renan Santos relatou problemas ao utilizar sessões autônomas no aplicativo \`Cloud Code\`, citando falhas de execução por saldo insuficiente de créditos e problemas de autenticação com instâncias locais da máquina. Gustavo Bertolino sugeriu a utilização do terminal em vez da interface do aplicativo para evitar conflitos de configuração. Renan Santos concordou, mas justificou o uso anterior pela falta de configuração prévia do terminal.

-----

**Exibição da tela de oferta na Hub e falta de etapa mapeada**: Erika Miwa Takahama e Raul Sobota discutiram a necessidade de exibir um fluxo de retorno na \`Hub\` para orientar clientes sobre a escolha de novas propostas após alterações de renda. Raul Sobota lembrou de um protótipo anterior que previa uma seção separada para ofertas na \`Hub\`, visto que o componente atual não possui etapas vinculadas para essa finalidade. Renan Santos propôs uma solução de curto prazo utilizando uma mensagem de alerta e um botão de redirecionamento direto para a tela de oferta, permitindo que o cliente conclua o fluxo e retorne às etapas subsequentes.

-----

**Integração de etapas e status de oferta na timeline**: Erika Miwa Takahama argumentou que, para manter a coerência visual, a informação sobre a oferta deve aparecer na parte inferior da página da \`Hub\` indicando pendências. Raul Sobota explicou que ofertas e OTP não foram estruturados originalmente como etapas sequenciais na visão do usuário devido à natureza flutuante da escolha de ofertas ao longo da jornada. Renan Santos avaliou a possibilidade de incluir a oferta na \`timeline\` com status próprio, enquanto Raul Sobota destacou limitações técnicas atuais no componente para exibir detalhes e opções de edição simultâneas.

-----

**Regras de edição de ofertas e restrições de formalização**: Renan Santos afirmou que usuários já possuem permissão no backoffice para alterar ofertas a qualquer momento antes da etapa de pasta completa e formalização. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram sobre a replicação de regras de negócio entre front-end, back-office e inteligência artificial, apontando a necessidade de centralizar validações para evitar inconsistências no orquestrador. Renan Santos concluiu que, devido a prazos curtos, a edição direta pelo cliente não será liberada nesta entrega, focando apenas na exibição do componente de status da oferta.

-----

**Padronização do componente Offer Card e escopo de entrega**: Raul Sobota apresentou o uso do componente \`Offer Card\` com o status de proposta sujeita à reanálise, ressaltando preocupações de layout caso o elemento seja posicionado no topo da tela. Renan Santos e Mateus Alcova apontaram que cenários de reescolha exigem a remoção temporária da oferta anterior e a exibição de um estado padrão na \`Hub\`. A equipe decidiu manter o padrão atual do componente, exibindo a oferta como validada por padrão e alterando para pendência de refluxo quando houver modificação na proposta, adiando detalhamentos adicionais para versões futuras.

-----

**Definição de textos e mensagens de pendência para o cliente**: Renan Santos explicou que o recálculo do valor máximo disponível ocorre quando a renda confirmada do cliente é inferior à informada inicialmente, invalidando a oferta anterior. Raul Sobota e Renan Santos debateram a redação da mensagem de aviso, concordando em evitar termos excessivamente negativos como \`danger\` e optando por um tom neutro de alerta (\`warning\`) que indique a necessidade de revisão da proposta sem alarmar o usuário indevidamente. Vinicius Rodrigues destacou que a comunicação deve ser clara quanto à obrigatoriedade da ação para prosseguir com a análise.

-----

**Tabulação de renda e tratamento de pendências pelo crédito**: Vinicius Rodrigues esclareceu que analistas de crédito tabularam uma renda efetiva menor após a aprovação de documentos, gerando a necessidade de repricagem. Erika Miwa Takahama questionou sobre o impacto visual na \`Hub\`, levando Vinicius Rodrigues a explicar que o sistema aplicará um motivo de pendenciamento interno específico para disparar a escolha de nova oferta sem alterar o fluxo padrão de outras tarefas. Renan Santos detalhou que a inteligência artificial receberá apenas a mensagem externa informando sobre a atualização da proposta e a necessidade de nova seleção.

-----

**Personalização da tela de oferta e reutilização de componentes**: Vinicius Rodrigues e Raul Sobota discutiram a inadequação de exibir copys iniciais, como mensagens de perfil ótimo e seleção de cartão de crédito, em cenários de retorno para refluxo. Renan Santos ponderou que modificar o componente para casos específicos geraria complexidade técnica desnecessária, optando por manter o comportamento padrão do componente de oferta existente para cumprir prazos. Raul Sobota e Vinicius Rodrigues concordaram que a solução atual resolve a demanda, deixando melhorias visuais para o futuro.

-----

**Cenários de exceção e redundância na revisão de propostas**: Vinicius Rodrigues alertou sobre casos raros em que o refluxo de renda ocorre no final do fluxo, fazendo com que o cliente visualize a tela de oferta e, logo em seguida, a tela de revisão da proposta. Renan Santos e Gustavo Bertolino avaliaram que, embora gere redundância momentânea, o comportamento é aceitável devido às restrições atuais de arquitetura. Renan Santos e Raul Sobota mencionaram ideias de longo prazo para unificar a seleção de ofertas diretamente na tela de revisão, mas decidiram seguir com o fluxo estabelecido.

-----

**Orquestração de fluxos para edição de dados cadastrais no Backoffice**: Gustavo Bertolino apresentou dúvidas sobre a atuação do orquestrador após edições de dados no backoffice referentes à situação profissional e à renda do cliente. Renan Santos e Vinicius Rodrigues discutiram se alterações na situação profissional exigem a execução da validação de isenção (\`income skip validation\`), ponderando que mudanças de categoria podem alterar o status de isenção do lead. Vinicius Rodrigues sugeriu a criação de cadeias modulares separadas no orquestrador, seguindo o padrão implementado no fluxo de residência, para gerenciar de forma independente as reaberturas de análise de crédito, recálculo e coleta de documentos.

-----

**Organização dos Fluxos de Dados e Análises**: Renan Santos orienta a estruturação dos fluxos do \*professional data collective\* e de renda como processos separados e duplicados para maior clareza, pontuando que o fluxo superior executa análises de crédito e validações de renda, enquanto o inferior gerencia a verificação de dados e o plano de proposta. Vinicius Rodrigues destaca que é preciso prever cenários onde múltiplos campos são alterados simultaneamente para evitar execuções duplicadas. Renan Santos propõe o envio de um sinal único e condensado ao orquestrador para evitar esperas desnecessárias.

-----

**Tratamento de Sinais Simultâneos e Concorrência**: Marcelo Rodrigues (Marcelinho) argumenta que o orquestrador deve resolver os eventos na memória com base nas alterações recentes, controlando o paralelismo sem os problemas comuns de concorrência. Vinicius Rodrigues ressalta o risco de condições de corrida quando os sinais chegam em momentos distintos, ponderando sobre a necessidade de um sinal agregado. Marcelo Rodrigues (Marcelinho) sugere o uso de um mecanismo de espera (\*debounce\*) para drenar múltiplos eventos gerados em sequência antes de reagir ao refluxo.

-----

**Dinâmica de Cancelamento e Reinício de Tarefas**: Vinicius Rodrigues explica que, no fluxo de residência já em produção, a edição de dados durante a coleta resulta no cancelamento da tarefa pendente e no reinício da cadeia desde o início. Gustavo Bertolino pondera sobre o impacto dessa abordagem no trabalho das equipes de \*backoffice\*, levando a distinções entre tarefas automáticas e manuais. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues detalham que o monitoramento verifica o estado dos dados em pontos de verificação (\*checkpoints\*) específicos para decidir se a cadeia deve ser interrompida ou reiniciada.

-----

**Inclusão de Novas Etapas de Dívidas e Validações**: Vinicius Rodrigues relata discussões com o time de crédito sobre a introdução de uma etapa obrigatória de coleta de dívidas e a verificação de ofertas válidas antes do encaminhamento à mesa de crédito. Gustavo Bertolino e Vinicius Rodrigues discutem a necessidade de evitar o recadastramento de informações já existentes no sistema para leads que já passaram pelas etapas anteriores. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues apontam que o ritmo acelerado de entregas exige atualizações contínuas no mapeamento dos fluxos.

-----

**Estruturação do Coordenador e Monitoramento de Estados**: Marcelo Rodrigues (Marcelinho) explica o funcionamento de uma classe coordenadora que gerencia o monitoramento de estados e condições de término (\*terminal conditions\*) no orquestrador, evitando a duplicação de regras em cada linha de execução. Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) debatem a forma como o monitor deve escutar os sinais de criação de etapas (\*step created\*) e atualizar a memória local para disparar ou reabrir cadeias de execução conforme necessário.

-----

**Funcionamento das Classes de Monitoramento de Fluxo**: Marcelo Rodrigues (Marcelinho) esclareceu que o monitor atua como uma classe genérica no desenho de fluxo, permitindo a instanciação de múltiplos monitores e a definição do início da monitoração para uma etapa específica. Marcelo Rodrigues (Marcelinho) detalhou que, ao chamar o coordenador de espera do fluxo, é possível condicionar métodos para executar ações específicas quando determinadas condições forem atendidas, evitando execuções redundantes. Vinicius Rodrigues acompanhou a explicação sem objeções.

-----

**Acionamento de Cadeias de Refluxo e Verificação de Dados Alterados**: Gustavo Bertolino questionou se um sinal aciona toda a cadeia subsequente ou se exige verificações internas, obtendo a resposta de que o processo abre uma nova cadeia de refluxo. Marcelo Rodrigues (Marcelinho) explicou que a estrutura mescla cadeias utilizando condicionais para reabrir apenas etapas cujos dados foram alterados, como a análise de crédito no caso da edição de renda, evitando o reprocessamento desnecessário de etapas. A execução ocorre de maneira controlada em sequência ou em paralelo conforme o estado dos dados marcados como modificados.

-----

**Análise do Orquestrador e Travas de Tela**: Gustavo Bertolino expressou receio sobre a replicação do desenho proposto no orquestrador e indicou a intenção de verificar o código atual para avaliar a flexibilidade das verificações de dados. Marcelo Rodrigues (Marcelinho) esclareceu que a trava é aplicada em QIC para impedir que a equipe comercial realize alterações após o envio do lead para a formalização. Gustavo Bertolino confirmou que consultará o orquestrador, e Marcelo Rodrigues (Marcelinho) pontuou que a abordagem orientada a objetos é uma sugestão recente, aberta a debates e ajustes arquiteturais.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1ZSEzRde78ItJKfY_8oODxIVOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

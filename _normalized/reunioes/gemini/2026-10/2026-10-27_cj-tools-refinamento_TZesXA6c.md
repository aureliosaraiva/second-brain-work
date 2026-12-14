---
title: "[CJ Tools] Refinamento"
date: 2026-10-27
datetime_madrid: "2026-10-27 19:09"
datetime_brt: "2026-10-27 15:09"
source: gemini-meet-notes
drive_id: 1WrrfhvWsBrQUBwt4FQtDgFCIryBsmjGViYnTZesXA6c
drive_url: null
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Kauan Takeda, Naionara Ramos De Maceda, Renan Santos, Ronaldo Dias]
absent: [Erika Miwa Takahama, Tatiana Nogueira]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-27_cj-tools-refinamento/gemini-TZesXA6c.md
raw_id: reu-2026-10-27-cj-tools-refinamento
---

# [CJ Tools] Refinamento

## Resumo

Reunião de alinhamento com foco na unificação comercial via inteligência artificial e novas regras de crédito.

**Priorização de Crédito**
Equipe definiu regras para o crédito e fluxos de backoffice. Botão de pedir ficha ficou sem limitação de quantidade.

**Unificação Comercial e IA**
Planejamento da unificação de tarefas comerciais com uso de inteligência artificial. Sistema automatiza o descarte de leads após 3 tentativas.

**Ajustes de Sistema**
Discussão sobre problemas de redirecionamento de tela e permissões de tecnologia. Decidiu-se abrir uma tarefa para reescrever o redirecionamento.

## Detalhes

**Priorização da Carteira de Crédito e Limites de Solicitação**: Renan Santos relatou que a equipe está fechando a parte de crédito e que, ao gerar tarefas de renda ou análise de crédito, estas serão listadas e levadas ao Zorro com uma priorização definida. Kauan Takeda e Renan Santos discutiram a ausência de um comitê, o que levou à definição de que o botão de pedir ficha não terá limitação de quantidade, permitindo que a equipe clique quantas vezes desejar para pedir novas fichas conforme a gestão individual de atendimento. Naionara Ramos De Maceda e Kauan Takeda conversaram sobre os atributos de limite e o funcionamento do backoffice, concluindo que será necessária pelo menos uma tarefa no backoffice e no Zorro para ajustar essa regra.

-----

**Regras de Bloqueio do Backoffice para Puxar Tarefas**: Naionara Ramos De Maceda lembrou que a Tati havia pedido para remover o bloqueio de puxar tarefas em top-up quando houver itens em pendenciamento, permitindo puxar de outras filas, enquanto as demais filas devem manter a restrição de uma por vez. Renan Santos ponderou sobre a estranheza de amarrar regras por tipo de operação em vez de corrigir na origem, mas confirmou que a regra reside no backoffice. Renan Santos concluiu que, por ora, a regra para crédito permanece permitindo pedir uma nova tarefa sem limite de andamentos.

-----

**Unificação de Tarefas Comerciais e Épicos**: Renan Santos mencionou que conversou com a Tati para obter o épico sobre a carterização de crédito e unificação das tarefas do comercial na carteira do portal, definindo este como o próximo tema principal de desenvolvimento. Renan Santos revisou itens pendentes no sistema, como o botão de ligar e tarefas remanescentes.

-----

**Comportamento de Abertura de Abas em Oportunidades em Aberto**: Renan Santos, Kauan Takeda e Naionara Ramos De Maceda analisaram um bug relatado por Lucas sobre o comportamento de abertura de abas em propostas. Após testes realizados por Renan Santos e Kauan Takeda com a tecla control e cliques com o botão direito, concluiu-se que o navegador já executa o comportamento esperado de abrir em nova aba ou janela, decidindo-se pelo cancelamento da tarefa associada a esse relato.

-----

**Nova Fila de Descartados e Esclarecimento de Siglas de Projetos**: Kauan Takeda informou que a nova fila com novo nome para descartados aguarda o ticket para ser puxada, sendo o próximo item comercial. Renan Santos, Naionara Ramos De Maceda e Kauan Takeda debateram a nomenclatura confusa das siglas de projetos como BPCT, esclarecendo que significam Backoffice Platform e Customer Journey.

-----

**Escopo Geral da Unificação de Tarefas Comerciais**: Renan Santos detalhou o escopo para unificar tarefas comerciais na carteira do portal, abrangendo modelos de tarefas empurradas (com e-mail associado via Twilio) e puxadas através de uma nova fila de leads com priorização. Renan Santos explicou que o time comercial poderá puxar leads de forma ilimitada com base em uma ordem de prioridade definida, substituindo as notificações manuais e a planilha utilizada anteriormente.

-----

**Priorização das Tarefas Comerciais e Refluxo de Formalização**: Renan Santos apresentou a ordem de prioridade para o comercial, encabeçada pelo refluxo de formalização. Renan Santos explicou que, quando a formalização gera um refluxo (como endereço divergente ou restrições), abre-se uma tarefa de atendimento comercial para que a pessoa usuária forneça os dados necessários, exigindo que o orquestrador trate a ausência de uma tarefa de retorno direto.

-----

**Integração com Twilio e Sincronização de Consultores**: Naionara Ramos De Maceda questionou como diferenciar leads enviados pela Twilio daqueles gerados por contato de clientes, ao que Renan Santos respondeu que a sincronização ocorre baixando a associação do lead na Twilio com o consultor específico. Renan Santos detalhou que, caso um consultor esteja de folga ou a Twilio reatribua o lead para outra pessoa, o sistema atualizará automaticamente o consultor no Zorro com base no webhook da Twilio.

-----

**Análise entre Modelos Empurrados e Puxados**: Kauan Takeda sugeriu empurrar diretamente os refluxos para os consultores, mas Renan Santos argumentou que o modelo empurrado exige regras complexas de balanceamento de filas e verificação de disponibilidade que a Twilio já resolve nativamente nas mensagens recebidas. Renan Santos destacou que o modelo puxado é mantido para leads frios que ainda não responderam, garantindo que o comercial atue de forma organizada.

-----

**Gatilhos para Refluxos e Tarefas de Coleta**: Renan Santos abordou os gatilhos baseados em eventos de step (como step created) para identificar refluxos de formalização, coleta de boleto de IQ e dados restritivos. Renan Santos apontou que o atendimento comercial pendente serve como gatilho para refluxos, embora o rastreio exato do motivo exija olhar a última análise concluída de formalização.

-----

**Interação com a Inteligência Artificial e Atendimentos Ativos**: Renan Santos e Naionara Ramos De Maceda discutiram sobre a inteligência artificial, que realiza o primeiro atendimento e tentativas de contato proativas. Renan Santos explicou que leads em atendimento ativo pela inteligência artificial não devem entrar na fila de puxada comercial para evitar conflitos, sendo o transbordo direcionado apenas quando a inteligência artificial encerra o atendimento.

-----

**Vantagens da Inteligência Artificial e Substituição da Planilha**: Kauan Takeda e Renan Santos debateram o papel da inteligência artificial no aquecimento de leads, superando problemas de entrega de mensagens e eliminando o trabalho desgastante de cadências manuais executadas por consultores sob pressão de metas. Renan Santos enfatizou que o objetivo principal desta entrega é substituir definitivamente a planilha utilizada pelo time comercial e unificar o foco em uma única tela.

-----

**Regras de Cadência e Descarte Automático de Leads**: Renan Santos explicou que o comercial deve realizar tentativas de ligação e mensagens seguindo regras rígidas de cadência, e que o backend (MDO) descaracteriza automaticamente o lead de volta para a fila após três tentativas sem sucesso, evitando que consultores descartem manualmente leads de baixo ticket. Naionara Ramos De Maceda e Renan Santos concordaram em entregar esta versão inicial para desligar a planilha e avaliar melhorias futuras em uma versão subsequente.

-----

**Cronograma de Implementação e Alinhamento sobre Inteligência Artificial**: Renan Santos esclareceu que a inteligência artificial passará a tratar refluxos em novembro, e que pontos críticos, como impedir que a inteligência artificial responda após a atribuição humana, ainda precisam ser resolvidos tecnicamente. Kauan Takeda apontou a necessidade de verificar endpoints para interromper a inteligência artificial previamente.

-----

**Planejamento de Spikes e Organização do Backlog**: Renan Santos orientou que, assim que a carteira de crédito estiver validada e testada, a equipe dividirá esforços para iniciar uma spike focada na parte comercial. Renan Santos acrescentou que transformará os itens pendentes do refinanciamento em tarefas no backlog para facilitar a repriorização com base no que estiver mais pronto e livre de dúvidas de layout ou validações com Érica e Raul.

-----

**Problema no Redirecionamento de Tela e Criação de Tarefa**: Renan Santos relatou um problema em que o redirecionamento baseado em armazenamento local ("local storage") não funciona mesmo após o login, gerando falhas ao acessar a tela. Renan Santos argumentou que, em vez de tentar consertar o código existente que apresenta barreiras e pode quebrar a interface para usuárias e usuários, seria mais prático deletar a funcionalidade atual e refazê-la do zero para garantir o funcionamento correto. Como decisão, Renan Santos abriu uma tarefa ("spike") para registrar o problema e direcionar a reescrita do redirecionamento.

-----

**Alinhamento de Permissões da Equipe de Tecnologia e Proposta de Seletor de Papéis**: Renan Santos apontou que a equipe de tecnologia frequentemente enfrenta problemas de visibilidade em telas por falta de acesso equivalente aos perfis comerciais ou de outras áreas, sugerindo que a tecnologia sempre receba as mesmas permissões concedidas aos times de negócios. Kauan Takeda explicou que certas permissões entram em conflito e dependem do usuário logado e não do "lead". Para facilitar o trabalho de depuração ("debug"), Renan Santos propôs a criação de um seletor de perfis ("switcher de role") para administradores e equipe de tecnologia, citando experiências anteriores com o sistema MDO onde a sobreposição de carteiras (comercial, crédito, formalização e processamento) dificultava os testes de permissão.

-----

**Layout da Central de Propostas e Encaminhamentos Finais**: Renan Santos discutiu o layout da tela "central de propostas", argumentando que o botão de ação automática deve ficar posicionado à direita e não dentro da tabela, para evitar que mude de posição ou suma com a rolagem da lista de "leads", recebendo concordância de Kauan Takeda que apoiou o mesmo posicionamento. Quanto aos próximos passos, Renan Santos encarregou-se de resumir a conversa focada no comercial, atualizar a descrição na "spike" e solicitar que Tati comente sobre eventuais divergências para manter o registro formal, com a participação de Kauan Takeda e Naionara Ramos De Maceda no encerramento da reunião.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=5uYKhSUQJb8L_SxDI-GxDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

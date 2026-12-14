---
title: "[CJ Tools] Refinamento"
date: 2026-09-22
datetime_madrid: "2026-09-22 20:20"
datetime_brt: "2026-09-22 15:20"
source: gemini-meet-notes
drive_id: 1GP6JH8tvHy20AxmMbXn8NiUnRHylJ7dXnf7btG--Avw
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Renan Santos]
absent: [Ronaldo Dias, Tatiana Nogueira]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-22_cj-tools-refinamento/gemini-btG--Avw.md
raw_id: reu-2026-09-22-cj-tools-refinamento
---

# [CJ Tools] Refinamento

## Resumo

Reunião de alinhamento técnico e definição do escopo inicial para integrações de sistemas.

**Alinhamento inicial de tarefas**
Discussão sobre instabilidades de serviços e criação de tarefas no Jira para endpoints e webhooks.

**Decisão sobre escopo e Zoho**
Adiar funcionalidades avançadas para versão 2 e validar o uso do Zoho para gestão de carteira.

**Configuração de filas e fluxos**
Estruturação de pontos de extremidade agnósticos com regras específicas por produto e integração com Twilio.

## Detalhes

- **Verificação de Ferramentas e Alinhamento de Pauta**: Naionara Ramos De Maceda, Kauan Takeda e Erika Miwa Takahama iniciaram a reunião relatando instabilidades nos serviços do Google, incluindo Gmail, Google Meet e calendário. Na sequência, a pauta abordou o refinamento de tarefas e as demandas criadas por Naionara Ramos De Maceda após a Spike.
  - **Discussão sobre Contas Globais e Bancos Digitais**: Erika Miwa Takahama levantou questionamentos sobre experiências com contas globais como Nomad, Revolut e Wise, apontando que a Wise frequentemente apresenta falhas em maquininhas de cartão. Naionara Ramos De Maceda e Kauan Takeda comentaram sobre o uso dessas plataformas por conhecedores e artigos comparativos. A conversa expandiu para experiências com bancos tradicionais e digitais, com Naionara Ramos De Maceda criticando o Itaú por envio de notificações irrelevantes sobre consórcios e relatando experiências negativas com Santander e Caixa Econômica Federal.
  - **Histórico e Evolução das Contas Digitais**: Renan Santos participou da conversa, que seguiu discutindo a aceitação de real e compras em Ciudad del Este, no Paraguai, além da evolução histórica de contas digitais e bancos que surgiram no mercado, como as opções digitais do Bradesco, Itaú (incluindo a antiga conta \*it\*) e outras instituições menores. Foram citados exemplos como o Next (do Bradesco), Neon (vinculada ao Banco Votorantim) e o Banco Inter.
  - **Parcerias Bancárias e Investidores da Creditas**: Renan Santos, Erika Miwa Takahama e Naionara Ramos De Maceda debateram parcerias estratégicas, citando a sociedade entre o C6 Bank e o JPMorgan Chase, que possui 46% de participação no C6 Bank após elevar sua fatia inicial de 40% em agosto de 2023. Renan Santos detalhou os investidores da Creditas, mencionando fundos como SoftBank, QED Investors, Fidelity e Advent International, além de relembrar a avaliação da Creditas em 4,8 bilhões de dólares em rodada pré-IPO em 2022.
  - **Dimensionamento de Funcionários da Creditas**: Renan Santos e Kauan Takeda discutiram a variação no quadro de pessoal da Creditas, que atingiu um pico de cerca de 5.000 colaboradores em 2022 antes de recuar para os patamares recentes em torno de 1.415 funcionários.
  - **Criação de Tarefas e Validação do Botão de Descarte**: Naionara Ramos De Maceda confirmou a criação de três tarefas no Jira para endpoints, filas no Zoho e webhook. Houve debate sobre o funcionamento do botão de descarte implementado por Kauan Takeda, com esclarecimentos de Renan Santos de que a alteração deve ocorrer no Zoho para disparar o webhook necessário.
  - **Sincronização de Webhooks e Regras de Descarte**: Naionara Ramos De Maceda, Renan Santos e Kauan Takeda discutiram se o webhook de descarte exigiria envio duplo para Zoho e Twilio. Renan Santos esclareceu que enviar apenas para o Zoho é suficiente, visto que a alteração no Zoho aciona a sincronização automática e evita eventos duplicados, cabendo testes para garantir que a desassociação reflita corretamente na Twilio.
  - **Atribuição de Analistas e Consultores**: Naionara Ramos De Maceda e Renan Santos debateram a necessidade de criar funções complexas para associar propostas a analistas, concordando que as propostas já devem chegar com analistas atribuídos, dispensando rotinas complexas de busca na Zorro para essa finalidade, salvo em cenários de erro ou fallback. Renan Santos alertou sobre limitações operacionais de longo prazo e taxas de entrega de mensagens da Twilio.
  - **Cenários de Erro e Taxas de Entrega de Mensagens**: Renan Santos apontou que cerca de 30% das mensagens enviadas do Customer.io para o WhatsApp podem apresentar falhas de entrega, exigindo o uso de ligações ou caracterização manual por parte das equipes. Renan Santos e Naionara Ramos De Maceda analisaram como o CRM Bridge lida com fluxos onde a Twilio envia dados com consultor nulo ou leads que caem em limbo.
  - **Escopo Inicial e Versão 2 do Sistema**: Renan Santos enfatizou que funcionalidades avançadas de redistribuição manual devem ser adiadas para uma versão 2, mantendo o escopo atual restrito ao fluxo padrão de transbordo da inteligência artificial. Renan Santos destacou alinhamento com o time comercial e de planejamento (citando Paula do planejamento comercial) de que o fluxo inicial assume 100% de transbordo pela inteligência artificial.
  - **Dados do Cliente e Identificação por Telefone**: Naionara Ramos De Maceda e Renan Santos discutiram quais dados do cliente devem ser salvos no Zoho, como LAP, CPF e telefone. Renan Santos ressaltou que o número de telefone não constitui uma chave única, gerando riscos caso múltiplos clientes compartilhem o mesmo contato telefônico, o que torna o uso de CPF e LAP preferíveis para evitar falhas de busca.
  - **Análise do Fluxo Antigo da Twilio via Quadro Miro**: Renan Santos compartilhou um quadro Miro do ano anterior para detalhar o fluxo da Twilio, distinguindo entre visitantes (leads sem produtos anteriores) e limbo (leads conhecidos, mas sem aprovação de crédito). O processo verifica aplicações ativas nos últimos 30 dias e avalia se o consultor enviado pela Twilio corresponde ao atual antes de efetuar a caracterização no sistema central.
  - **Uso do Portal de Operações e Zoho pelos Consultores**: Naionara Ramos De Maceda, Erika Miwa Takahama e Renan Santos discutiram a utilidade do Portal de Operações e do Zoho para os consultores. Erika Miwa Takahama destacou que o portal é utilizado principalmente para agendamentos e organização diária de ligações, enquanto o Zoho atende à gestão de carteiras pelas lideranças e à emissão de relatórios.
  - **Justificativa para o Uso do Zoho**: Renan Santos explicou que a escolha pelo uso do Zoho foi validada com Aurélio por prover recursos consolidados de gestão de carteira, histórico e relatórios, evitando o esforço de desenvolvimento e manutenção interna de funcionalidades equivalentes pela engenharia da empresa.
  - **Gestão de Carteira e Uso da Zorro**: O problema central discutido é a complexidade e a necessidade de equipes dedicadas para gerenciar transferências de carteira e filas internamente, o que exigiria desenvolvimento personalizado. Renan Santos aponta que, embora a Zorro elimine a necessidade de desenvolver a gestão de carteiras do zero, demandas por relatórios personalizados ou eventos específicos ainda exigirão esforço de engenharia. Kauan Takeda relembra que sistemas anteriores, como o Strategy Surprise baseado em Camunda, enfrentavam problemas de desempenho devido ao grande volume de bases de leads e carteiras. O consenso alcançado é manter a Zorro como solução de terceiros para unificar a estrutura de carteiras entre os produtos, mantendo a flexibilidade de futuras migrações ou desenvolvimentos próprios, conforme discutido por Renan Santos e Kauan Takeda.
  - **Atualização de Histórias e Documentação de Fluxos**: Discutiu-se a necessidade de atualizar a documentação e as descrições das histórias de usuário para garantir clareza técnica. Naionara Ramos De Maceda relata que concluirá primeiro um erro relatado por Gustavo antes de assumir as tarefas relacionadas ao point. Renan Santos sugere que Mayá redija as descrições das histórias e recomenda a criação de novos diagramas visuais baseados em referências antigas, pontuando que, embora os pontos de chaveamento permaneçam iguais, os payloads (como o número de telefone e as solicitações POST) podem ter sofrido alterações. O consenso é que Naionara Ramos De Maceda atualizará as descrições após resolver o chamado de Gustavo, utilizando documentações legadas como base de apoio e confirmando os payloads necessários com o time técnico.
  - **Gestão de Férias e Disponibilidade de Consultores**: O problema abordado refere-se à forma como o sistema lida com a distribuição de leads e regras de comissão quando consultores estão de férias, folga ou inativos. Erika Miwa Takahama questiona sobre a necessidade de atualizações manuais recorrentes por lideranças em casos de afastamento temporário. Renan Santos esclarece que a gestão de carteira e as reatribuições manuais ocorrem na Zorro, enquanto a disponibilidade operacional diária (como horários de trabalho ou pausas para almoço) é controlada diretamente na Twilio. Adicionalmente, Erika Miwa Takahama e Renan Santos discutem o risco de auditoria nas regras de comissão, baseadas no último atendimento, caso leads fiquem em situação de limbo durante folgas, notando também que a quantidade de consultores diminuiu de cento e cinquenta para uma faixa entre sessenta e oitenta pessoas. O consenso é que Erika Miwa Takahama consultará Ana para entender os processos manuais atuais de contorno para ausências, enquanto a disponibilidade de novos leads continuará vinculada ao status ativo na Twilio.
  - **Configuração de Filas por Produto e Integração com Twilio**: O desafio é conciliar a criação de fluxos agnósticos com as configurações específicas exigidas por cada produto nas plataformas Twilio e Zorro. Kauan Takeda questiona se as filas na Zorro serão segmentadas por produto, ao que Renan Santos responde que, embora o fluxo macro seja agnóstico, existem configurações específicas por produto (como Auto Equity e Home) gerenciadas pela equipe de comunicação através de planilhas de mapeamento de filas do Flex. Renan Santos detalha a lógica de roteamento da Twilio, que valida a unidade de negócios, a existência de leads e a disponibilidade de consultores ativos, direcionando para filas de distribuição como visitantes ou limbo quando necessário. O consenso é estruturar pontos de extremidade agnósticos com regras específicas por produto quando necessário, recomendando que a equipe agende reuniões recorrentes de alinhamento com partes interessadas como Paula do planejamento de vendas, Ana e Lucas.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=y5lTqypXCiZSUZbIuMqGDxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

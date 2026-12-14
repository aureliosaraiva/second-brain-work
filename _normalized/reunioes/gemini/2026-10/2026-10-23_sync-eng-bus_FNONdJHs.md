---
title: Sync Eng BUs
date: 2026-10-23
datetime_madrid: "2026-10-23 21:57"
datetime_brt: "2026-10-23 16:57"
source: gemini-meet-notes
drive_id: 1gZSKb6BG1mGP9l0sf_jvcUq0TAGxjqmWcX0FNONdJHs
drive_url: null
owner: eduardo.macan@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Maçan, Henrique Luiz Sousa, Jonattas Pedroso, Leandro Varella Tocachelis, Rafael Poltronieri Xavier Borges, Renan Santos, Ronaldo Dias]
absent: [Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-23_sync-eng-bus/gemini-FNONdJHs.md
raw_id: reu-2026-10-23-sync-eng-bus
---

# Sync Eng BUs

## Resumo

Reunião abordou infraestrutura e processos e prioridades.

**Aumento de limite cloud**
Solicitação de formulário para aumento de tickets no cloud foi resolvida com aprovação de plano premium para Edu.

**Arquitetura e CRM**
Falha na arquitetura de envio de eventos para CRM resultou no reprocessamento de dados para garantir contato com clientes.

**Modernização e projetos**
Atualizações de Auto Equity e estratégia de migração para Home Equity foram discutidas para otimização de resultados.

## Detalhes

**Solicitação de Formulário para Aumento de Limite no Cloud**: Andre Da Silva Cardoso indagou sobre o formulário para solicitar alteração de perfil no Cloud para obter mais tickets, relatando urgência para uma pessoa desenvolvedora. Rafael Poltronieri Xavier Borges localizou e enviou o link do formulário, explicando que existem opções para solicitação única adicional e para upgrade definitivo de liderança.

-----

**Aprovação de Plano Premium no Cloud para Equipe**: Eduardo Maçan discutiu questões de segurança no México e a necessidade de upgrade de licença para Edu. Andre Da Silva Cardoso pontuou que as necessidades variam por pessoa, citando o exemplo de Wendel que esporadicamente estoura o limite em Home Equity, exigindo moderação para evitar pedidos generalizados. Eduardo Maçan confirmou a aprovação do plano premium para Edu.

-----

**Impacto de Tempestade na Infraestrutura Residencial**: Eduardo Maçan e Rafael Poltronieri Xavier Borges relataram problemas de falta de energia e ventania severa no Paraná, resultando em danos a equipamentos como geladeiras devido a oscilações de carga. Rafael Poltronieri Xavier Borges compartilhou a orientação de contratar uma empresa com CNPJ para emitir laudo e solicitar o ressarcimento junto à companhia elétrica Copel. Leandro Varella Tocachelis e Eduardo Maçan debateram a dificuldade e a precariedade das proteções de rede locais.

-----

**Comunicado sobre Pontos de Contato em Inteligência Artificial e Segurança**: Eduardo Maçan informou que, na ausência de Fadória, os pontos de contato para assuntos de inteligência artificial, segurança da informação e operações de TI continuam sendo as mesmas pessoas, e Sérgio Forcano anunciará a movimentação oficial na segunda-feira.

-----

**Problema na Arquitetura de Envio de Eventos para CRM**: Rafael Poltronieri Xavier Borges relatou uma falha na nova arquitetura de envio de eventos que impede a chegada de dados ao time de CRM para o disparo de modelos de mensagens aos clientes. O problema reduziu o volume de atendimentos e começou pela manhã, havendo o consenso de que os dados serão reprocessados para garantir que nenhuma pessoa cliente deixe de ser contatada.

-----

**Tratativa de Tickets Cancelados e Urgência no Projeto Compasso**: Leandro Varella Tocachelis e Jonattas Pedroso discutiram o cancelamento de tickets abertos para o projeto com o fornecedor Compasso devido a burocracias e informações incorretas. Eduardo Maçan classificou o assunto como prioritário, indicando que Sérgio Forcano e Thiago estão escalados para apoiar, e orientou Leandro Varella Tocachelis a notificar a equipe envolvida para continuar o trabalho e alinhar a urgência com Dani Lúcio ou Thiago.

-----

**Transparência em Métricas de Acordo de Nível de Serviço (SLA)**: Rafael Poltronieri Xavier Borges argumentou contra a prática de fechar e reabrir tickets apenas para mascarar o descumprimento da meta de 90% do Acordo de Nível de Serviço (SLA), citando um chamado retido por mais de 30 dias por falta de capacidade. Eduardo Maçan concordou que a transparência e a honestidade com os dados prevalecem sobre artifícios para cumprir métricas artificialmente, sugerindo levar o feedback a Igor.

-----

**Críticas ao Processo Burocrático e Limitações de Acesso ao Kafka**: Jonattas Pedroso expressou indignação com o excesso de burocracia para abertura de chamados em uma empresa de tecnologia com menos de 150 pessoas e criticou a restrição de acesso direto ao Kafka, ferramenta exclusiva de engenharia de dados. Ronaldo Dias e Jonattas Pedroso discutiram o uso adequado do status de espera por cliente (\*wait for customer\*) para registrar pausas em vez de cancelar chamados.

-----

**Análise de Cancelamento de Chamados e Auditoria de Acessos**: Eduardo Maçan ponderou que a documentação é importante para justificar capacidade, mas reforçou que os processos não devem ser soberanos às prioridades da empresa. Leandro Varella Tocachelis analisou a linha do tempo do ticket aberto em 13, colocado em espera em 15 e cancelado pela analista. Henrique Luiz Sousa adicionou contexto sobre a instrução de encerrar chamados antigos que não façam sentido.

-----

**Panorama de Modernização de Arquitetura em Auto Equity**: Ronaldo Dias apresentou atualizações de Auto Equity, destacando volatilidade na conversão do topo do funil no início da semana devido a verificações de renda e residência rejeitadas, corrigidas pelo time de Trust em cerca de 30 minutos. A conversão acumulada até o dia 15 ficou em 5.44% na esteira nova versus 6.09% na esteira antiga. Ronaldo Dias propôs um mutirão para antecipar funcionalidades visando o lançamento em novembro, recebendo o apoio de Eduardo Maçan e Henrique Luiz Sousa.

-----

**Estratégia de Migração para Home Equity**: Ronaldo Dias detalhou o início do projeto de Home Equity e a escolha de uma solução intermediária de migração: migrar até a etapa de crédito na esteira nova e derivar para a antiga, evitando o esforço complexo de sincronização de dados de ponta a ponta e trazendo resultados de curto prazo. Eduardo Maçan ponderou sobre os riscos de processos automatizados desconhecidos por Business Process (BP), mas apoiou a decisão para tranquilizar a liderança da Unidade de Negócio (Rebeca).

-----

**Liberação da Primeira Funcionalidade de Edição de Perfil em Seguros**: Rafael Poltronieri Xavier Borges anunciou a liberação da primeira funcionalidade de edição de perfil de leads, permitindo alterar dados exceto CPF, dados do veículo e casos com venda atrelada, com expansão de permissões prevista para as próximas semanas. Jonattas Pedroso confirmou que o processo de renovação em Seguros segue em andamento.

-----

**\*\*Discussão sobre Encontros Presenciais (\*In-Person\*) para Marcos de Migração\*\***: Jonattas Pedroso sugeriu realizar um evento presencial (\*in-person\*) entre 23 e 27 de novembro para a entrega da migração da Compasso e renovação, relembrando o sucesso do formato em abril. Rafael Poltronieri Xavier Borges e Eduardo Maçan ponderaram que a equipe já possui um evento presencial aprovado por Michele para os dias 7 a 10 de dezembro, tornando duas datas muito próximas inviáveis, mantendo-se dezembro. Ronaldo Dias e outros participantes rememoraram experiências de trabalho presencial do passado.

-----

**Proposta de Hackathon de Observabilidade e Demanda por Tokens**: Andre Da Silva Cardoso propôs a realização de um micro-hackathon voltado para a melhoria da observabilidade e redução de alarmes acumulados. Adicionalmente, Andre Da Silva Cardoso relatou escassez de tokens entre desenvolvedores, citando casos como o de Edu e Wendel, e solicitando melhorias no processo de liberação. Eduardo Maçan confirmou que aprovará a solicitação de Cloud para Edu.

-----

**Alinhamento de Métricas e Projeções para Apresentação de Seguros**: Ronaldo Dias solicitou auxílio com dados e projeções de apólices emitidas na esteira antiga até o final do mês para compor o material da modernização de Seguros a ser apresentado para Monfle. Rafael Poltronieri Xavier Borges indicou que Artur costuma realizar esse tipo de projeção e sugeriu contatar Artur para confirmar os dados.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=kt2kQfAU98wTPtzJcVgCDxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

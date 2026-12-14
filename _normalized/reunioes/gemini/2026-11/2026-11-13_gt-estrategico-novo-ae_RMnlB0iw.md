---
title: GT Estratégico Novo AE
date: 2026-11-13
datetime_madrid: "2026-11-13 14:53"
datetime_brt: "2026-11-13 10:53"
source: gemini-meet-notes
drive_id: 1lnze6BQjPzCi1qXxLpfDSxN8d1Gf-aZ0xI7RMnlB0iw
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Lucia, Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Carolina Gancev, Eduardo Maçan, Fabio Zveibil, Felipe Bergamin, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Henrique Luiz Sousa, Igor Oliveira, Karina Lima Guimarães Firmino, Lucas Satiro, Lucas Souza, Luccas Speranzini, Marcos Masuchi, Maria Moreira, Paula Carolina Silva, Raquel Freitas, Renan Santos, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Vinicius Goromar]
absent: [Eduardo Costa, Leonardo Cruz, Tiago Corga]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-13_gt-estrategico-novo-ae/gemini-RMnlB0iw.md
raw_id: reu-2026-11-13-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Acompanhamento de marcos de conversão e estratégias de Topup com canais B2B e ajustes operacionais.

**Resultados de Marcos e Topup**
Apresentação dos resultados de marcos e conversão de Topup com foco na segmentação e canais. Decisão de priorizar a remoção da exigência indevida do documento de transferência para mitigar a fricção na conversão.

**Atualizações de Entregas e Testes**
Detalhamento das entregas recentes, incluindo o tratamento para refluxo e testes parametrizados nativos do motor de regras. Identificação e correção de erro de parâmetro na publicação de perfis de inspeção.

**Monitoramento e Cronograma B2B**
Discussão sobre o acompanhamento de métricas de isenção e cronograma de expansão para o canal B2B. Acordo para iniciar testes progressivos com percentuais reduzidos em parceiros específicos.

## Detalhes

**Visão Geral dos Marcos e Conversão**: Lucas Satiro apresentou os resultados gerais dos marcos (\*milestones\*), indicando que o grupo de ouro e não isentos está em 5,34%, aproximando-se do baseline de 6%. A expectativa é alcançar a meta nas próximas semanas com a introdução de ferramentas de refluxo e edição para formalização. Ronaldo Dias confirmou essa visão geral. O indicador externo de IQ permanece baixo em 0,51 devido à baixa volumetria diária, com expectativa de melhora simultânea ao fluxo de formalização.

-----

**Segmentação e Conversão de Topup**: Lucas Satiro detalhou a divisão do Topup em três grupos: sem garantidor (inserido na esteira de Auto Equity), com garantidor e via B2B. O grupo sem garantidor apresenta conversão de 32,3%, abaixo do baseline geral de 12% devido ao travamento em safra D+7 que engloba semanas anteriores de baixa conversão. Renato Gonçalves e Tatiana Nogueira participaram da validação dos conceitos da esteira.

-----

**Canais de Aquisição de Leads e Comportamento de Clientes**: Lucas Satiro, Renato Gonçalves, Fabio Zveibil e Luccas Speranzini discutiram a origem dos clientes Topup através de parceiros externos como PicPay e Serasa, onde solicitam crédito sem saber inicialmente da elegibilidade para Topup. Luccas Speranzini argumentou que estar presente onde a clientela navega é uma estratégia válida, enquanto Fabio Zveibil apontou que a visualização de limites brutos em parceiros pode gerar confusão em relação à simulação assertiva. Renato Gonçalves comprometeu-se a verificar os detalhes junto a Vítor.

-----

**Análise Semanal de Topup e Problemas com o DUT**: Lucas Satiro apresentou a visão semanal de Topup sem a trava de D+7 para a semana de 06/11, registrando conversão de 29%. Tatiana Nogueira e Lucas Satiro identificaram um problema operacional recorrente onde o processo exigia indevidamente a atualização do documento de transferência de veículo (DUT) para clientes com CCB mãe. Tatiana Nogueira informou que a equipe já priorizou a remoção dessa exigência para mitigar a fricção na conversão. Luccas Speranzini destacou que a nova arquitetura apresenta alta conversão mesmo com o pedido de DUT ainda ativo para CCB mãe.

-----

**Auditoria de Volume de CCB Mãe e Contratos de Topup**: Fabio Zveibil questionou a volumetria de contratos de Topup com CCB mãe, estimando cerca de 7.500 emissões desde o início do rollout em abril/maio. Gabriela Marques, Ana Lucia e Luccas Speranzini debateram os critérios de elegibilidade e a taxa mensal de conversão, levantando a hipótese de que o volume atual de 1.200 Topups pareça elevado. Ana Lucia sugeriu auditar uma amostra de casos para garantir que nenhum critério esteja falhando, e Lucas Satiro comprometeu-se a realizar a conferência detalhada dos dados.

-----

**Atualizações de Entregas e Jornada B2B Embedada**: Ronaldo Dias detalhou as entregas recentes, incluindo o tratamento para refluxo implementado no primeiro horário de ontem, direcionando casos sem sucesso em documentos de renda e residência para atendimento forçado via consultor. A funcionalidade de edição de UEF exigirá ajustes e tem resolução prevista para segunda-feira, enquanto a edição de dados pessoais seria liberada no dia atual. Tatiana Nogueira complementou que a edição de renda facilitará a renegociação e a troca de garantias. Ronaldo Dias também apresentou os avanços na jornada embedada B2B com o PicPay, que utilizará uma página de redirecionamento para direcionar leads à nova experiência Creditas mantendo a identidade visual do parceiro.

-----

**Flexibilidade de Testes A/B para Isenções de Vistoria e Residência**: Luccas Speranzini questionou sobre a viabilidade de configurar testes A/B para isenções de vistoria e flexibilização de residência na nova arquitetura. Ronaldo Dias, Raquel Freitas e Flávio Costa Schechter confirmaram que a criação de perfis e testes parametrizados é nativa do motor de regras (Crivo) e dispensa desenvolvimento de produto dedicado, permitindo segmentações flexíveis. Luccas Speranzini enfatizou a necessidade de centralizar a gestão e o monitoramento diário dessas isenções em painéis apropriados.

-----

**Correção de Critérios de Score para Isenção de Vistoria**: Raquel Freitas reportou um erro de parâmetro na publicação de perfis de inspeção turbo, onde cortes de score incorretos (246 e 331 em vez de 531, padrão para rating C) foram aplicados devido à ausência de informações fotográficas de veículos. Isso resultou em 81 contratos pagos até domingo e 116 casos sem marcação de score. Raquel Freitas informou que a equipe abriu chamado para correção no motor com rollout planejado para segunda-feira, mantendo o monitoramento em modo sombra (\*shadow mode\*).

-----

**Integração de Dados de Car Big Data e Restrições de Infraestrutura**: Fabio Zveibil e Luccas Speranzini discutiram a viabilidade de utilizar bases completas de Car Big Data antecipadamente no fluxo para isenções. Flávio Costa Schechter ressaltou que a base de dados recém-contratada ainda depende de ingestão pela equipe de engenharia de dados, atualmente focada na migração para o Databricks. Flávio Costa Schechter concordou em buscar prazos e restrições com a equipe técnica para auxiliar na priorização.

-----

**Monitoramento de Isenções e Preparação para Rollout com Consultores**: Raquel Freitas e Luccas Speranzini discutiram o acompanhamento de métricas de isenção por meio de painéis dedicados. Tatiana Nogueira e Renato Gonçalves alinharam os preparativos para o rollout no final de novembro, que incluirá treinamento para que todo o time de consultoria atenda o modelo com inteligência artificial. Guilherme Dekker detalhou que a fase um unificará o atendimento do legado para consultas auxiliadas por IA, enquanto a fase dois em dezembro integrará os consultores do legado à nova esteira.

-----

**Cronograma de Implementação e Expansão de Topup e B2B**: Luccas Speranzini, Tatiana Nogueira e Ronaldo Dias discutiram o roadmap e os critérios de liberação para Topup, dependendo da estabilização da zona cinzenta (\*grayzone\*) de crédito e da liberação de leads via formulário na próxima semana. Para o canal B2B, a equipe acordou iniciar testes progressivos com percentuais reduzidos (5% a 10%) em parceiros específicos para validar aprendizados antes de expandir em dezembro. Lucas Satiro confirmou que os ajustes de métricas brutas e líquidas nos relatórios unificados de KPIs estão em andamento com a colaboração de Luccas Speranzini. O estudo de caso agendado foi dispensado pela equipe devido ao adiantado da hora e à familiaridade com os tópicos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=y2AsfW-RkKmEMkSJyR4uDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

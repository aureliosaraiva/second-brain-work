---
title: GT Estratégico Novo AE
date: 2026-10-23
datetime_madrid: "2026-10-23 16:03"
datetime_brt: "2026-10-23 11:03"
source: gemini-meet-notes
drive_id: 1UXeY3JevkeRgPZefaMxM3pnvDDD64_XXnz1_sLYDNrA
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Lucia, Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Henrique Luiz Sousa, Karina Lima Guimarães Firmino, Lucas Satiro, Lucas Souza, Luccas Speranzini, Marcos Masuchi, Maria Moreira, Raquel Freitas, Renan Santos, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Tiago Corga, Vinicius Goromar]
absent: [Carolina Gancev, Felipe Bergamin, Igor Oliveira, Leonardo Cruz, Paula Carolina Silva]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-23_gt-estrategico-novo-ae/gemini-_sLYDNrA.md
raw_id: reu-2026-10-23-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Análise de conversão da nova esteira com foco em gargalos e melhorias de autoserviço.

**Análise da Nova Esteira**
Comparação de conversão revelou quedas pós mesa de formalização e entrega de documentos. Decisão de suspender o descarte automático de leads.

**Desafios de Refluxo**
Altas taxas de refluxo em renda e residência geraram descartes operacionais. Debateu-se aprimorar o autoserviço e priorizar atendimento comercial.

**Alternativas e Metas**
Proposta de integração com Open Finance para destravar comprovação documental. Discussão sobre criar time dedicado para a nova esteira.

## Detalhes

**Apresentação e Contexto da Conversão na Esteira Antiga e Nova**: Tatiana Nogueira relata que a conversão inicial da semana estava baixa, levantando alertas, mas começou a retornar aos patamares normais. Lucas Satiro apresenta uma análise comparativa baseada em um público idêntico nas duas esteiras (clientes diretos, sem topo de perfil ou reempréstimo, que declaram ser donos e possuem autorização), medindo a maturação em sete dias. Lucas Satiro aponta que a nova esteira entrega mais documentos, mas sofre quedas na mesa de formalização e após ela. Lucas Satiro detalha os números históricos da esteira antiga: 6,06 em setembro, 2,81 em outro período, e 5,44 em outubro na esteira nova. Marcos Masuchi valida que o funil é 100% comparável com o aval de Fabio Zveibil.

-----

**Fatores de Melhoria na Entrega de Documentos**: Marcos Masuchi questiona os motivos do ganho em entrega de documentos, e Tatiana Nogueira aponta a evolução da inteligência artificial na carteira de consultoria e melhorias no autoserviço. Ronaldo Dias reforça as melhorias implementadas no Pix para reduzir atritos e bugs. Eduardo Maçan indaga sobre a separação dos resultados por componentes, e Marcos Masuchi lembra que isso consta no roadmap de entregas mencionado por Tatiana Nogueira. Ronaldo Dias e Tatiana Nogueira destacam o impacto positivo da adoção de assinaturas manuscritas e da assinatura 100% em tela sem token, implementada pelo time de Guilherme Dekker para uma faixa significativa de clientes, reduzindo desistências pós-aceite de oferta.

-----

**Verificação de Duplicidade entre Legado e Nova Arquitetura**: Renato Gonçalves levanta preocupações trazidas por Felipe sobre possíveis duplicações de leads entre o legado e a nova arquitetura que poderiam influenciar as métricas. Tatiana Nogueira e Renan Santos esclarecem que casos de duplicidade com retomada na esteira antiga foram isolados e já tratados para evitar que um lead ativo na nova esteira seja puxado manualmente na antiga. Renan Santos e Lucas Satiro confirmam que o descarte de um lado é devidamente tratado e contabilizado separadamente, eliminando riscos de poluição métrica ou contagem duplicada nas mesmas categorias.

-----

**Análise da Etapa de Fechamento de Pasta e Refluxo**: Renato Gonçalves questiona se a comparação na etapa de entrega de documentos compara elementos equivalentes, como agentes versus consultores. Ronaldo Dias propõe cruzar dados de autoserviço, inteligência artificial e consultores para validar o paralelo com a esteira antiga. Sobre a quebra em formalização e entrega completa, Ronaldo Dias explica que o refluxo é acionado no autoserviço, mas muitas pessoas reenviam os documentos incorretamente de forma repetida. Tatiana Nogueira destaca que o time tenta atuar no refluxo, mas quando não obtém sucesso, transborda para o consultor, que muitas vezes também não consegue reverter. Gabriela Marques e Ronaldo Dias apontam que o recorte de dados até o dia 15 considera o tempo de maturação de sete dias das safras, excluindo perfis com atritos pontuais.

-----

**Detalhamento dos Pontos de Queda e Isenções**: Lucas Satiro detalha os principais pontos de descarte após a entrega de documentos: mesa de renda, residência e vistoria respondem por 24% das quedas, enquanto a mesa de formalização representa 23%. Luccas Speranzini levanta a hipótese de que a nova arquitetura possui um percentual maior de isenções (como o perfil triplo isento), o que explicaria a maior completude de pastas sem necessidade de comprovações. Ronaldo Dias e Raquel Freitas explicam que unificaram as regras de inspeção com motores de risco e fraude equivalentes à esteira turbo antiga, elevando a isenção de vistoria para 93%. Raquel Freitas manifesta cautela e pede para investigar se essa concentração de perfil e isenção reflete a realidade ou se há distorções a serem apuradas.

-----

**Taxas de Refluxo e Motivos de Negativa**: Lucas Satiro apresenta dados comparativos de refluxo com mais de uma devolução, apontando que na renda a taxa foi de 42% na esteira antiga para 54% em outubro na nova, e na residência foi de 25% para 49%. Marcos Masuchi aponta que isso é contraintuitivo em relação aos testes de pressão da nova arquitetura. Ronaldo Dias e Luccas Speranzini esclarecem que o refluxo apresentado é o fluxo mapeado esperado, onde a documentação é devolvida para correção pelo cliente, e não falhas estruturais de arquitetura. Ana Lucia e Marcos Masuchi sugerem separar o refluxo manual do automático para evitar a percepção equivocada de que o problema de refluxo não foi resolvido. Lucas Satiro acrescenta que o motivo de negativa categorizado como "outros" frequentemente ocorre quando o lead sofre refluxo mais de três vezes consecutivas e a mesa aplica a negativa direta.

-----

**Tratativa de Leads Descartados após Múltiplas Tentativas de Refluxo**: Tatiana Nogueira explica que, ao notar reenvios incorretos múltiplos, notifica-se a equipe comercial, mas os times de crédito e formalização acabam descartando os casos antes do atendimento comercial por não pertencerem à fila principal, gerando fallbacks. Luccas Speranzini, Raquel Freitas e Gabriela Marques contestam o descarte de pessoas que necessitam de auxílio, argumentando que a arquitetura deveria viabilizar comunicação paralela ou redirecionamento para o atendimento humano ou agêntico. Flávio Costa Schechter pondera que evitar o descarte acumularia casos na operação, e Tatiana Nogueira relata que o alinhamento prévio estabeleceu o descarte automático após o terceiro refluxo para evitar sobrecarga nas filas, embora reconheça a necessidade de buscar novas soluções.

-----

**Planos de Ação para Experiência de Autoserviço e Comercial**: Raquel Freitas e Ronaldo Dias debatem a dificuldade de comunicação e clareza nas instruções de reenvio para evitar que pessoas enviem arquivos incorretos repetidamente. Renan Santos propõe criar atividades comerciais obrigatórias após três tentativas em vez de permitir que a mesa descarte o caso, ou forçar a passagem pelo comercial. Guilherme Dekker e Renan Santos discutem as limitações do contato quando a pessoa não responde via WhatsApp. Luccas Speranzini reforça a necessidade de debater soluções profundas de produto para tratar o refluxo em vez de aceitar o descarte por gargalos operacionais. Tatiana Nogueira lista os planos de ação imediatos: suspender o descarte de leads de forma paliativa, aprimorar o autoserviço em renda e residência para reduzir erros de primeira viagem, e priorizar o atendimento comercial nos casos de refluxo.

-----

**Comparativo de Uso de Inteligência Artificial entre Esteiras**: Luccas Speranzini questiona Guilherme Dekker sobre diferenças no volume de atendimento por inteligência artificial entre a nova arquitetura e a antiga. Guilherme Dekker responde que no legado a inteligência artificial atinge cerca de 90% para o público específico em outubro, enquanto na nova esteira atende integralmente no início. Guilherme Dekker aponta que a variação mensal e o forte impacto da isenção de vistoria no autoserviço também influenciam os resultados positivos. Luccas Speranzini e Guilherme Dekker concordam que as hipóteses de maior isenção e maior atuação da inteligência artificial precisam ser validadas para confirmar a consistência dos dados de conversão.

-----

**Novas Abordagens de Contato Proativo com Clientes**: Ronaldo Dias e Raquel Freitas discute o acompanhamento das regras de vistoria com a equipe de motores. Em seguida, Guilherme Dekker relata um teste em andamento há quatro dias onde a inteligência artificial realiza chamadas telefônicas para o celular e envia mensagens de acompanhamento subsequentes caso a ligação não seja atendida, simulando uma abordagem humana. Guilherme Dekker afirma que essa ferramenta aumentou o contato de topo de funil em cerca de 40%, ajudando a engajar quem fica estagnado no site.

-----

**Análise de Caso Prático de Envio de Renda e Validação por IA**: Tatiana Nogueira apresenta um estudo de caso prático envolvendo uma cliente chamada Luana, que travou na etapa de envio de comprovantes de renda. Beatriz Sanches Da Silva explica o funcionamento do agente auxiliar de processamento de documentos ("document process"), que valida PDFs, imagens e áudios com regras de documentoscopia antes de encaminhar para análise humana ou de crédito. Durante a interação, o sistema apontou erro por recebimento de print em vez de PDF, gerando confusão sobre o formato exportado pelo aplicativo da Caixa Econômica. Flávio Costa Schechter e Ronaldo Dias discute a clareza das mensagens de erro. Guilherme Dekker reconhece que a leitura documental atual executada dentro do fluxo de vendas é uma solução provisória, com expectativa de migração futura para agentes de backoffice.

-----

**Proposta de Integração com Open Finance como Alternativa**: Fabio Zveibil sugere a inclusão do Open Finance como uma alternativa acessível no meio do fluxo para pessoas que encontram dificuldades técnicas no download de extratos bancários em PDF, transformando-o em uma conveniência para destravar a jornada. Renato Gonçalves apoia a ideia e propõe ir além, tornando a autorização de Open Finance obrigatória no contrato de pagamento para todos os clientes, visando facilitar a comprovação e eventuais cobranças futuras. Fabio Zveibil e Renato Gonçalves debatem a distinção entre contas inativas e contas efetivamente movimentadas para fins de validação financeira.

-----

**Conclusão do Caso Prático e Gargalos na Formalização**: Tatiana Nogueira retoma o caso de Luana, detalhando que após orientações corretas de envio de extratos, a proposta sofreu pendência na análise de crédito e gerou refluxo. Como o agente não sabia tratar o refluxo automaticamente, o atendimento foi transferido para um consultor especialista que orientou sobre o prazo de análise. Posteriormente, a proposta apresentou divergência de unidade federativa (UF) na formalização, resultando no descarte final da cliente. Tatiana Nogueira reitera que o caso exemplifica o gargalo operacional entre o autoserviço de documentos e a tratativa de refluxos.

-----

**Alinhamentos Finais sobre Metas e Modelos de Atendimento**: Flávio Costa Schechter menciona o desenvolvimento exploratório de um agente de renda que elimina a exigência de envio de documentos. Andre Sanches e Luccas Speranzini reforçam a importância de validar as hipóteses de Open Finance, isenções e taxas de inteligência artificial. Tatiana Nogueira aponta uma diferença estrutural crítica entre as esteiras: a nova arquitetura não possui metas para os times de formalização e comercial, e os consultores atendem ambas as esteiras, priorizando o legado por causa das metas. Renato Gonçalves sugere separar um time dedicado para a nova esteira e comissioná-los exclusivamente com base nos resultados obtidos nela, alinhando conversações posteriores com a liderança.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=x3AXOhbAPfmJGQAAk5epDxIYOBEQAjIGCIoCIAAYAQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

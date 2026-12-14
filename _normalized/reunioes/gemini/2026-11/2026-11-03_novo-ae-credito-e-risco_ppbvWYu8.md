---
title: Novo AE - crédito e risco
date: 2026-11-03
datetime_madrid: "2026-11-03 20:06"
datetime_brt: "2026-11-03 16:06"
source: gemini-meet-notes
drive_id: 1zIp_CrI_x9dFyiDume5qnaz-zH-NDB2M9BXppbvWYu8
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Adrielly Pacheco, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Carolina Panissa, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Henrique Carreira, Julia Santos, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thais Matos, Vinny Albuquerque]
absent: [Erika Miwa Takahama, Gabriela Marques, Gustavo Bertolino, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Natasha Barros, Renato Filippelli, Silvio Luiz Gualberto Junior, Vilka Beckler, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-03_novo-ae-credito-e-risco/gemini-ppbvWYu8.md
raw_id: reu-2026-11-03-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Reunião abordou testes de Gray Zone com liberação de crédito e integração de pricing.

**Testes e Escopo Inicial**
Testes de Gray Zone avaliaram pricing com foco em First Low. Acesso à carteira aguardava resposta.

**Validação e Política Cross-sell**
Documentoscopia reutilizou base anterior e versão inicial de cross-sell focou em reprovações e derivações.

**Campanhas e Configuração de Boletos**
Problemas na campanha de Top-up foram corrigidos e prazo de vencimento dos boletos foi avaliado.

## Detalhes

**Iniciativa de Gray Zone em Crédito e Status dos Testes**: Tatiana Nogueira abriu a discussão para revisar o andamento da iniciativa de Gray Zone em crédito. Ronaldo Dias informou que os testes estavam sob a responsabilidade de Vinny Albuquerque, aplicando um novo modelo de cálculo apenas para os leads que passaram pela mesa de crédito para garantir controle. Ronaldo Dias mencionou que os testes avaliavam comportamentos de pricing e que, caso os resultados estivessem corretos, a liberação para produção poderia ocorrer no dia seguinte.

-----

**Acesso à Carteira de Crédito para Gray Zone**: Julia Santos relatou que o time de crédito solicitou os acessos à carteira, mas o chamado na Zorro ainda aguardava resposta, embora Manuel tivesse entrado em contato para confirmar a solicitação de Renan. Tatiana Nogueira orientou a equipe a sinalizar caso houvesse impedimentos, reforçando a previsão de entrega da carteira para a mesma semana. Lilian Celeguim comentou sobre a intenção de realizar testes prévios na mesa, e Tatiana Nogueira confirmou que avisaria assim que a subida estivesse pronta.

-----

**Escopo Inicial dos Testes de Gray Zone para First Low e Top-up**: Julia Santos questionou se o teste de Gray Zone abrangeria qualquer cliente ou focaria inicialmente em top, ao que Tatiana Nogueira e Ronaldo Dias esclareceram que o foco principal era o First Low, ficando o Top-up para a sequência. Tatiana Nogueira e Fernando Guimaraes De Andrade Ferreira Dos Santos discutiram a priorização da segmentação e tags, alinhando que o fluxo inicial subiria utilizando o driver e a segmentação seria complementada posteriormente. Ronaldo Dias pontuou que a carteira funcionava como um facilitador de escala, sem alterar o volume atual.

-----

**Consulta de Limites de Valor Máximo na Calculadora via Pricing**: Julia Santos apontou um problema estrutural em que a política da Gray Zone depende de regras de valor máximo na calculadora, dado que estava ausente no motor de crédito. Gustavo De Paschoa Nolasco De Castro explicou que seria necessária uma integração direta com o serviço de pricing para consultar os limites sem criar fluxos complexos, dependendo do retorno da equipe liderada por Miriam. Lilian Celeguim lembrou da existência de um chamado anterior com o time de Miriam para priorizar essa interdependência. Ronaldo Dias e Marcelo Rodrigues (Marcelinho) detalharam que a nova esteira executa a análise de crédito antes da precificação, exigindo que os limitadores estejam presentes na calculadora para permitir os ajustes e \*overrides\* pela mesa.

-----

**Tratamento de LTV Reduzido para Motoristas de Aplicativo**: Dalton Concencio relatou que a equipe de formalização encontrava leads de motoristas de aplicativo (Uber, táxi) com LTV reduzido e sem possibilidade de alteração direta, recorrendo temporariamente a \*fallbacks\*. Ronaldo Dias questionou como a identificação ocorria, ao que Dalton Concencio explicou que era verificada pela categoria de aluguel na consulta de veículos ou por extratos de renda. Julia Santos e Ronaldo Dias discutiram a necessidade de automação dessa regra na declaração de motoristas autônomos e a criação de uma tarefa específica para a mesa de crédito ajustar os limites. Lilian Celeguim sugeriu revisar essa regra antiga em conjunto com Tega.

-----

**Alinhamento Geral e Próximos Passos da Gray Zone**: Tatiana Nogueira recapitulou as frentes para a liberação da Gray Zone na semana, englobando a conclusão dos testes por Vinny Albuquerque, a liberação de licenças da carteira e o alinhamento com Gustavo De Paschoa Nolasco De Castro e Fernando Guimaraes De Andrade Ferreira Dos Santos sobre a consulta de pricing. Em seguida, Tatiana Nogueira introduziu a pauta da política de cross-sell.

-----

**Validação de Documentoscopia para Top-up**: Felipe Lopes Cuore questionou sobre a identificação de documentos para Top-up. Fernando Guimaraes De Andrade Ferreira Dos Santos e Bruna Iosimura explicaram que a correção implementada reutiliza o registro de contrato anterior na base de documentoscopia, abrangendo cerca de 80% dos clientes de First Low aprovados automaticamente. Thais Matos e Bruna Iosimura debateram o tratamento dos 20% restantes ou casos com fonte indisponível, onde a formalização precisaria consultar o lead anterior. Guilherme Mello Santos e Bruna Iosimura questionaram a necessidade dessa verificação manual, acordando buscar uma alternativa automatizada ou mantê-la temporariamente por precaução.

-----

**Implementação do Garantidor e Validação de Propriedade de Veículo**: Felipe Lopes Cuore perguntou sobre o andamento do garantidor. Thais Matos apontou casos recentes em que o garantidor passou na nova arquitetura mesmo com o veículo em nome de terceiros. Fernando Guimaraes De Andrade Ferreira Dos Santos, Ronaldo Dias e Marcelo Rodrigues (Marcelinho) analisaram que a validação de propriedade do veículo (\*vehicle ownership validation\*) precisava ser acionada corretamente no fluxo de Top-up. Henrique Carreira detalhou que estava adequando documentoscopia, biometria e critérios para o garantidor de forma automatizada, com previsão de entrega até quinta-feira. Gustavo De Paschoa Nolasco De Castro e Bruna Iosimura ressaltaram a necessidade de homologação e de atualização do cálculo de aprovação automática para o garantidor.

-----

**Política de Cross-sell**: Tatiana Nogueira e Fernando Guimaraes De Andrade Ferreira Dos Santos discutiram a política exclusiva de cross-sell criada para reduzir o volume de Gray Zones. Fernando Guimaraes De Andrade Ferreira Dos Santos explicou que a versão inicial (V1) trará apenas reprovações e derivações na semana, sem aprovações automáticas, pois estas exigiriam o desenvolvimento da soma das parcelas e do comprometimento de renda (CRO), programado para a próxima sprint. Lilian Celeguim complementou que a equipe vinha avaliando os casos em \*shadow mode\* e realizando ajustes com Fernando Guimaraes De Andrade Ferreira Dos Santos.

-----

**Campanhas e Conversão em Top-up**: Tatiana Nogueira relatou que os problemas na campanha de Top-up identificados na sexta-feira foram corrigidos, resultando em um aumento no volume de leads processados. Tatiana Nogueira enfatizou que não existe \*fallback\* automatizado caso qualquer área descarte o lead, destacando a necessidade de monitorar exceções como a ausência de CCB mãe. Dalton Concencio perguntou sobre a notificação para a BSP localizar a CCB, ao que Tatiana Nogueira respondeu estar validando as marcações necessárias com Na. Vinny Albuquerque confirmou que leads com garantidor não passam corretamente pela esteira atual, gerando apuração de casos específicos reportados por Thais Matos.

-----

**Emissão e Vencimento de Boletos em Operações de Top-up**: Felipe Lopes Cuore questionou sobre a configuração do prazo de vencimento dos boletos. Tatiana Nogueira explicou que o fluxo gera o código e quita o boleto de forma automática após a validação da renda e do produto, mantendo o desembolso manual por segurança. Tatiana Nogueira apontou que o vencimento rápido dos boletos gerava problemas e estava avaliando com Lucas Jean Pietre e Érica a possibilidade de estender o prazo para D+1 ou D+2, considerando riscos de sessão, ou implementar uma retenção dos leads fora do horário comercial para processamento no dia seguinte, visando mitigar impactos no fechamento mensal.

-----

**Priorização de Casos e Verificação de Pendências com a BSP**: Tatiana Nogueira afirmou que está buscando priorizar o assunto. Felipe Lopes Cuore se comprometeu a verificar com a BSP se há muitos casos represados devido ao sábado e ao feriado do dia anterior, mencionando que alguns casos poderiam ser apagados ou resolvidos no dia e que daria uma olhada na situação.

-----

**Envio de Análises de Leads**: Vinny Albuquerque perguntou a Tatiana Nogueira se deveria enviar as análises de três casos para Thais Matos além de enviar para a própria Tatiana. Tatiana Nogueira orientou que Vinny Albuquerque pode enviar o material diretamente apenas para a própria Tatiana, justificando que é necessário para compreenderem a questão.

-----

**Tratamento de Lead Stop com Garantidor**: Tatiana Nogueira e Vinny Albuquerque discutiram sobre os lead stops que contam com garantidor. Vinny Albuquerque comentou sobre a entrada desses casos na esteira, ao que Tatiana Nogueira esclareceu firmemente que tais ocorrências não deveriam sequer entrar para a esteira.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=WmgqNe_ggt98NIajKJA1DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

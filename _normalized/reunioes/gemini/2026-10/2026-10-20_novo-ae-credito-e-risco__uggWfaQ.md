---
title: Novo AE - crédito e risco
date: 2026-10-20
datetime_madrid: "2026-10-20 21:03"
datetime_brt: "2026-10-20 16:03"
source: gemini-meet-notes
drive_id: 16U9YPB8Z8CDT_sVA6ZJ2oWGtjTjO8DP-NRy_uggWfaQ
drive_url: null
owner: null
language: null
guests: [Adrielly Pacheco, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Henrique Carreira, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Natasha Barros, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vilka Beckler, Vinny Albuquerque, Vitor Ribeiro]
absent: [Carolina Panissa, Erika Miwa Takahama, Felipe Lopes Cuore, Gabriela Marques, Guilherme Malinski, Gustavo Bertolino, Julia Santos, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Renato Filippelli, Silvio Luiz Gualberto Junior, Vinicius Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-20_novo-ae-credito-e-risco/gemini-_uggWfaQ.md
raw_id: reu-2026-10-20-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Reunião discutiu políticas de garantidor com prazos e regras de crédito.

**Política e Prazos do Garantidor**
Politica do garantidor mantida similar ao manual com automacao. Entrega repriorizada para o inicio de novembro.

**Regras de Credito e Cross Sell**
Cross-sell sera desenvolvido em paralelo focando em quitados. Equipe de credito tera flexibilidade para propostas simultaneas.

**Prazos de Expiracao e Propostas**
Prazo de expiracao de propostas sera estendido para 15 dias. Links de biometria mantidos em 7 dias.

## Detalhes

**Abertura da Pauta e Transição na Equipe de Motores**: Tatiana Nogueira iniciou a reunião detalhando a pauta focada na jornada do garantidor, estrutura de políticas e regras de priorização. Durante a discussão, Fernando Guimaraes De Andrade Ferreira Dos Santos comunicou a transição de suas responsabilidades no motor, com a entrada de Henrique Carreira para prestar suporte à equipe, recebendo validação de Adrielly Pacheco sobre a capacitação técnica de Henrique Carreira.

-----

**Estruturação da Política do Garantidor e Automação**: Adrielly Pacheco informou que a política do garantidor será mantida de forma similar à existente de forma manual, mas validando campos para acionamento via API e executando biometria e documentoscopia de documentos de identificação e comprovante de residência de forma automática. Ficou alinhado que a política do garantidor entrará como um objeto separado no arquivo PDF da política de contrato, conforme sugestão de Dalton endossada por Fernando Guimaraes De Andrade Ferreira Dos Santos, mantendo a meta de entrega para o final de outubro.

-----

**Definição do Momento de Execução do Know Your Customer do Garantidor**: Ronaldo Dias, Guilherme Mello Santos, Renan Santos e Adrielly Pacheco debateram o momento ideal para executar a verificação de "know your customer" do garantidor, visto que os dados serão coletados via backoffice. O grupo entrou em consenso de que os dados de cliente e garantidor serão reunidos, executando-se as análises antes da formalização e desembolso.

-----

**Uso de Drivers e Identificação de Participantes na API**: Renan Santos, Marcelo Rodrigues (Marcelinho) e Fernando Guimaraes De Andrade Ferreira Dos Santos discutiram o envio de dados via drivers da LAP, esclarecendo que a LAP do cliente principal é enviada e que a diferenciação por papéis ("roles") permite identificar o garantidor nas estruturas de dados.

-----

**Análise de Tradeoff entre Garantidor e Cross-sell**: Gustavo De Paschoa Nolasco De Castro questionou se a iniciativa de cross-sell deveria ser pausada para priorizar o garantidor até o final do mês. Luccas Speranzini, Tatiana Nogueira e Renan Santos ponderaram que o cross-sell reduz o volume de pop-ups e que ambas as frentes devem caminhar em paralelo, resultando na repriorização da entrega do garantidor para o início de novembro devido a atrasos.

-----

**Levantamento de Requisitos e Dependências para o Cross-sell**: Gustavo De Paschoa Nolasco De Castro apresentou as necessidades para construir a política de cross-sell, destacando a falta de informações de saldo atual do contrato ativo nos drivers (exigindo desenvolvimento com a TransUnion) e dados de retomada de garantia obtidos com o time de gestão de garantias. Francisco Tega (Tega) confirmou que repassará os novos ratings de clientes.

-----

**Estratégia Inicial para Contratos Quitados e Zona Cinzenta (Gray Zone)**: Vilka Beckler sugeriu iniciar a política de cross-sell focando em contratos quitados e direcionando novos ativos ("new assets") para a zona cinzenta de forma temporária, enquanto o Fin Risk ajusta os campos de saldo e valor de parcela na API da TransUnion. Gustavo De Paschoa Nolasco De Castro concordou em priorizar os quitados e mapear as tags necessárias para o motor de decisão.

-----

**Regras de Atendimento Simultâneo para Análise de Crédito e Renda**: Renan Santos consultou sobre o limite de tarefas simultâneas para analistas de crédito e renda, comparando com o modelo de formalização. Vilka Beckler e Lilian Celeguim argumentaram que a equipe de crédito precisa de flexibilidade para atender múltiplas propostas simultaneamente (sugerindo de duas a três ou sem limite estrito, "N"), devido à espera por comitês, o que recebeu apoio de Flávio Costa Schechter para garantir a integridade das métricas.

-----

**Alçadas de Crédito e Regras de Priorização na Fila do Zorro**: Renan Santos levantou impasses técnicos sobre a aplicação de faixas de horário versus o valor do ticket na priorização e alçadas de crédito dentro da ferramenta Zorro. Lilian Celeguim e Renan Santos acordaram agendar um checkpoint específico entre as equipes técnicas e de crédito para refinar essas regras de roteamento e alçadas.

-----

**Tratamento de Identificação de Pessoas para o Garantidor nas APIs**: Fernando Guimaraes De Andrade Ferreira Dos Santos, Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram a viabilidade de passar o identificador de pessoa ("person ID") diretamente para os produtos de biometria e documentoscopia. Marcelo Rodrigues (Marcelinho) e Renan Santos confirmaram que o envio direto do identificador de pessoa é o caminho correto e adequado para futuras evoluções com múltiplos papéis.

-----

**Alteração do Prazo de Expiração de Propostas na Nova Esteira**: Renan Santos anunciou que o prazo de expiração automática de propostas na nova esteira será estendido de 7 para 15 dias (com meta de atingir 30 dias padrão até dezembro), visando evitar o descarte prematuro de casos avançados em etapa de contrato. Fernando Guimaraes De Andrade Ferreira Dos Santos avaliou o ajuste como simples.

-----

**Avaliação do Prazo de Expiração para Biometria e Documentoscopia**: Ronaldo Dias e Adrielly Pacheco discutiram se a validade das intenções de biometria e documentoscopia — recentemente aumentada de 36 horas para 7 dias — deveria acompanhar o novo prazo de 15 dias das propostas. Adrielly Pacheco determinou que o prazo será mantido em 7 dias temporariamente, com base em dados de que cerca de 90% dos clientes concluem nesse período, e um novo estudo será feito antes de expandir o prazo.

-----

**Validade de propostas e comportamento de clientes retornos**: Ronaldo Dias apontou que a nova esteira possui um prazo de 7 dias e ponderou sobre o comportamento de clientes retornos que abandonam o processo e desejam continuar de onde pararam, levantando a hipótese de que a esteira antiga mantinha as propostas ativas por mais tempo. Adrielly Pacheco afirmou que a questão dos clientes retornos não estava em seu radar, mas comprometeu-se a verificar se os dados e a atividade das propostas se mantêm ativos para repassar a informação posteriormente.

-----

**Rejeição de leads expirados e risco de reabertura**: Marcelo Rodrigues (Marcelinho) questionou se a diretriz para leads com data expirada continua sendo o descarte e a reprovação na etapa. Marcelo Rodrigues (Marcelinho) e Ronaldo Dias concordaram que permitir a reabertura de prazos representa um risco sistêmico, traçando um paralelo com a prática atual de impedir novas intenções quando o cliente estoura o limite de tentativas. A conclusão foi de que tais propostas devem ser reprovadas.

-----

**Ajuste de prazos de propostas e links**: Renan Santos conduziu o alinhamento final sobre os prazos, definindo que a equipe revisará a viabilidade de estender o prazo das propostas para 15 dias já na semana corrente, enquanto os links permanecerão com validade de 7 dias. Ficou estabelecido que, caso o aumento para 15 dias não seja viável, a equipe detalhará a regra específica sobre o destino dos leads expirados, avaliando se devem ser descartados ou se há possibilidade de criar novas intenções.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ajQdrISvQjMEvNMmyMpMDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

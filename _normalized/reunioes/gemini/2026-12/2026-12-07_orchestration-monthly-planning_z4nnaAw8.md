---
title: "[Orchestration] Monthly Planning"
date: 2026-12-07
datetime_madrid: "2026-12-07 18:36"
datetime_brt: "2026-12-07 14:36"
source: gemini-meet-notes
drive_id: 1ssqUe4KnvVtskSL9EerDMUiHbHWgZ5O3YVFz4nnaAw8
drive_url: null
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Leonardo Willers Alves Pinto, Marcelo Rodrigues (Marcelinho), Mariana Munari, Mateus Alcova, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-12-07_orchestration-monthly-planning/gemini-z4nnaAw8.md
raw_id: reu-2026-12-07-orchestration-monthly-planning
---

# [Orchestration] Monthly Planning

## Resumo

Revisão da arquitetura cobriu conversão de propostas com migração planejada para dezembro e janeiro.

**Experiência de Proposta**
Usuários permanecem estáticos na tela de escolha após interação com a inteligência artificial. A equipe avaliou fluxos para evitar sobreposições indesejadas no processo.

**Migração e Conversão**
A conversão atingiu 5,26 por cento para o perfil ouro, equiparando-se à arquitetura atual. O rollout seguirá em dezembro caso o indicador externo alcance patamares próximos de 2 por cento.

**Ajustes Técnicos e Encerramento**
Limite de envios diários de código por atualização de página exigiu persistência em formato JSON web token. Bugs críticos que impeçam a expansão receberão prioridade máxima.

## Detalhes

**Experiência do Usuário na Tela de Proposta**: Ronaldo Dias apresentou um cenário em que o usuário permanece estático na tela de escolha de proposta após concluir a seleção por outro canal ou após a interação com a IA. Tatiana Nogueira e Ronaldo Dias discutiram que a experiência atual exigiria uma nova escolha que sobrescreveria o processo anterior ou avançaria caso já estivesse concluído, embora esse caso específico não estivesse mapeado.

-----

**Contexto e Planejamento da Migração para a Nova Arquitetura**: Tatiana Nogueira apresentou o contexto da migração de todo o fluxo de autoec para a nova arquitetura ao longo do ano, destacando que o foco mudou para equalizar a conversão antes do rollout em massa. Embora dezembro permita uma margem para testar e lidar com eventual perda de originação, janeiro exige total preservação da taxa de originação sem margem para quedas.

-----

**Análise de Conversão por Perfil e Desempenho do IQ Externo**: Tatiana Nogueira detalhou que a safra de D7 para o perfil ouro e não isentos atingiu conversão de 5,26%, equiparando-se à arquitetura atual de 5,7%, enquanto o IQ externo permaneceu em 0,42%, distante da meta de 2%, apesar de ajustes no prazo de expiração da proposta de 15 para 30 dias e entregas do CJ Tools para mitigar conflitos com o atendimento da IA. Gustavo Bertolino e Ronaldo Dias debateram os gargalos do IQ externo, com Ronaldo Dias apontando que a queda expressiva ocorre antes da assinatura do cliente, descartando vencimentos de boletos pós-assinatura como causa principal.

-----

**Estratégia de Fallback Inteligente e Cronograma de Rollout**: Tatiana Nogueira explicou que, caso o IQ externo alcance patamares próximos de 2%, o rollout seguirá em dezembro, avaliando eventuais impactos financeiros com o auxílio da equipe de analytics. Após desligar o fallback na semana anterior, a equipe planeja religá-lo em 10 de dezembro sob uma estratégia inteligente que exclui casos de desistência, fraude e crédito negado, elevando a elegibilidade de 10% inicialmente até atingir 100% no final de dezembro ou início de janeiro, com o desligamento definitivo da arquitetura antiga previsto para fevereiro.

-----

**Capacidade Técnica para Segmentação e Filtros de Motores**: Renato Filippelli questionou sobre a capacidade de segregar o tráfego por perfil, enquanto Tatiana Nogueira esclareceu que seria necessário implementar marcações específicas na PQ e múltiplos flags de controle. Gustavo Bertolino e Tatiana Nogueira debateram a viabilidade de filtrar perfis específicos como garantidores diretamente nos motores no início da originação, concordando que a infraestrutura atual já permite regras de política e filtragem de informações declaradas.

-----

**Ajustes no Envio de Código OTP e Limite de Tentativas**: Mateus Alcova relatou um problema em que usuários esgotam o limite de cinco envios diários de código OTP por e-mail e SMS ao atualizar a página com F5, gerando novos tokens a cada atualização. Mateus Alcova propôs persistir o ticket de verificação em formato JWT no storage do cliente para reutilizar o token existente dentro da janela de validade, solução que Tatiana Nogueira avaliou para inclusão nas demandas prioritárias de expansão.

-----

**Planejamento de Vistorias e Encerramento da Reunião**: Tatiana Nogueira informou que o sniper será direcionado aos alertas durante a semana, priorizando bugs críticos apenas se impedirem o processo de expansão, como o caso do OTP relatado por Mateus Alcova. A reunião foi encerrada com agradecimentos gerais aos participantes após a revisão dos pontos de atenção para o rollout.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=a4FFUhkglbTyMBfATcjWDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

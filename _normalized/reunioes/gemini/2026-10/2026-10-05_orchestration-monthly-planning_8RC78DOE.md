---
title: "[Orchestration] Monthly Planning"
date: 2026-10-05
datetime_madrid: "2026-10-05 21:05"
datetime_brt: "2026-10-05 16:05"
source: gemini-meet-notes
drive_id: 13KXBXCgHWYqGvQ_RyvEqkxl0VVcVkaOuZH38RC78DOE
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Marcelo Rodrigues (Marcelinho), Mariana Munari, Mateus Alcova, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Renato Filippelli, Thiago Kido]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-05_orchestration-monthly-planning/gemini-8RC78DOE.md
raw_id: reu-2026-10-05-orchestration-monthly-planning
---

# [Orchestration] Monthly Planning

## Resumo

Planejamento estratégico trimestral apresentado com equalização de esteiras e debates sobre crédito

**Metas para o Trimestre**
Planejamento estratégico estabeleceu objetivo para atingir leads na nova arquitetura.

**Análise de Crédito**
Impasses surgiram na zona cinza devido a conflitos conceituais de originação.

**Lacunas na Arquitetura**
Discussão abordou fluxos legados e reativação para gerenciar descartes.

## Detalhes

- **Visão Geral do Fluxo e Metas para o Quarto Trimestre**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino discutem a importância de olhar o fluxo como algo agnóstico à experiência e focado na tarefa do cliente. Tatiana Nogueira apresenta o planejamento estratégico para o quarto trimestre, estabelecendo o objetivo de atingir 90% dos leads de auto equity na nova arquitetura até dezembro, com uma meta de crédito win/d na casa dos 6%, ressalvando que o escopo e o cronograma podem sofrer alterações conforme novas demandas surgirem.
  - **Iniciativas e Épicos para Equalização das Esteiras**: Tatiana Nogueira lista os épicos essenciais para igualar a esteira atual de auto equity com a nova arquitetura, englobando melhorias de conversão, adaptação de OTP e IQ externo, jornada do garantidor, leads de repetição, migração de PQ, edição de dados e gestão de esteira. A migração de PQ prevê a criação da LAP por meio de um ponto de extremidade de aquisição (\*by-acquisition endpoint\*) sem depender de um sistema externo à plataforma.
  - **Impasse na Análise de Crédito e Zona Cinza**: Tatiana Nogueira aponta a urgência na zona cinza de análise de crédito (\*GR Zone\*) devido às originações de top-up, explicando o conflito conceitual em que a nova arquitetura considera a política soberana, enquanto a esteira antiga utilizava uma calculadora no \*core\* para simulações e preços manuais. O time de \*pricing\* discorda de abordagens que permitem sobrepor dados à política, gerando impasses sobre simulações, aprovações de pessoas politicamente expostas (\*PEP\*) e limites de alçada hierárquica por valor.
  - **Jornada do Garantidor e Integrações de Serviços**: Tatiana Nogueira e Marcelo Rodrigues (Marcelinho) debatem a jornada do garantidor, que representa cerca de 20% dos leads e exige ajustes em serviços como contratos, documentoscopia e biometria. Mateus Alcova relata que Luis, do time de \*Trust\*, já criou um link específico para biometria no novo widget, enquanto a equipe discute o vínculo por persona e o envio de contatos.
  - **Jornada de Leads de Repetição, Upsell e Cross-sell**: Tatiana Nogueira aborda a marcação de leads de repetição com tags de \*upsell\* e \*cross-sell\* para envio à política, diferenciando veículos quitados, segunda garantia e clientes retornantes. Renan Santos e Marcelo Rodrigues (Marcelinho) discutem se a identificação deve residir na LAP ou nos motoristas de dados, observando que o processo de \*cross-sell\* na esteira antiga passava por análise manual para validação de clientes com histórico de atraso.
  - **Consequências e Desafios da Edição de Dados e Troca de Garantia**: Marcelo Rodrigues (Marcelinho), Renan Santos e Tatiana Nogueira analisam as complexidades da edição de dados cadastrais—como e-mails, telefones e placas de veículos (troca de garantia)—que podem alterar o tipo de operação, convertendo-se em \*top-up\*, segunda garantia ou primeiro empréstimo. A discussão também pondera riscos de segurança e fraude na exposição acidental de informações sobre empréstimos existentes ao consultar placas em cadastros não logados.
  - **Avaliação de Lacunas e Próximos Passos na Nova Arquitetura**: Vinicius Rodrigues questiona sobre possíveis lacunas na nova arquitetura, levantando o fluxo legado de autorização telefônica (\*bacin fonada\*), o qual Marcelo Rodrigues (Marcelinho) aponta ter sido mantido anteriormente para proteger o NPS apesar do baixo volume e das limitações operacionais. Tatiana Nogueira e Marcelo Rodrigues (Marcelinho) concluem discutindo fluxos de reativação, listas de embargo e pontos de extremidade ativos (\*activ\*) para gerenciar descartes e listas de bloqueio sem o uso do \*fallback\* do \*core\*.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=PEN--U7g85aR4dbO2_pODxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

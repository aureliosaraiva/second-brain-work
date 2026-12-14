---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-07-07
datetime_madrid: "2026-07-07 16:31"
datetime_brt: "2026-07-07 11:31"
source: gemini-meet-notes
drive_id: 1U29ZtyjK_ryhHkAsmFLz5y_4ae_5w28L9rekJOCbHnk
drive_url: "https://docs.google.com/document/d/1U29ZtyjK_ryhHkAsmFLz5y_4ae_5w28L9rekJOCbHnk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Rafaela Grochewski, Raul Sobota]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-07_alinhamento-novo-ae-prodtech-e-design/gemini-kJOCbHnk.md
raw_id: reu-2026-07-07-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Discussão de metas operacionais com alinhamento técnico visando otimização de leads e expansão de conversão trimestral.

**Definição da meta operacional**
A meta para contratos fechados foi oficialmente fixada em 1%. O alinhamento técnico permitirá maior flexibilidade no fluxo de leads.

**Desafios técnicos e governança**
Falhas de documentação e gargalos na equipe de motores impactam a agilidade operacional. A ausência de responsabilidade centralizada dificulta o alinhamento estratégico da modernização.

**Otimização de leads**
Prioriza-se a redução de descartes no portal de operações para elevar a conversão. Ajustes nas regras de renda permitirão ampliar o volume de negócios no 3º trimestre.

## Detalhes

- **Atualizações de Sistema e Impedimentos**: Tatiana iniciou a reunião informando sobre o status de atualizações pendentes, mencionando dois impedimentos técnicos: a política de isenção, que já está em "shadow mode" (modo de teste em paralelo), e a questão do Autovish, que foi corrigida e testada para subida.
  - **Meta de Contratos Fechados**: Houve uma discussão para alinhar a meta de porcentagem de contratos fechados com a operação de "auto equity" rodando. Tatiana e Lucas esclareceram que a meta definida é de 1%, corrigindo uma confusão anterior sobre a possibilidade de ser 30%.
  - **Modelo de Fluxo de Leads**: Lucas apresentou um modelo de projeção que considera a remoção das regras de "nova conta" (new account) e "profissão estável". O modelo mantém a regra de 35% para isenções e 20% para os perfis de renda, vistoria e residência. Lucas explicou que a estimativa foi calculada pelo número de isenções, já que indivíduos podem possuir status mistos de isenção, exigindo essa abordagem para cobrir a elegibilidade.
  - **Implementação Técnica de Filtragem**: Tatiana e Lucas esclareceram que não existe uma marcação técnica específica para filtrar por tipo de isenção (vistoria, renda, residência). Renan complementou que, na pré-qualificação, o único ajuste necessário para aumentar o volume é a remoção da flag de "renda estável", já que os demais perfis seguem os mesmos fluxos atuais.
  - **Estratégia para o Terceiro Trimestre**: A equipe discutiu o objetivo de alcançar 30% de capacidade até o fim do terceiro trimestre. Renan detalhou que o plano envolve a remoção da flag de renda estável, a retirada da regra de "nova conta" e a inclusão de volume de negócios B2B, com previsão de prontidão para meados de julho.
  - **Impacto das Entregas Recentes**: Ronaldo apresentou um recorte de dados de 1º a 25 de junho, indicando que, se as mudanças na nova esteira tivessem sido aplicadas anteriormente, 184 leads teriam avançado em vez de ficarem para trás. Foi identificado que haverá a necessidade de incluir novos campos na tela de dados adicionais referentes à renda instável.
  - **Gargalos na Equipe de Motores**: Eduardo expressou preocupação de que a equipe de motores esteja atuando como um gargalo, sugerindo a possibilidade de "inner sourcing" (alocação interna) ou reforço de pessoal. Renan ponderou que, embora a curva de aprendizado possa ser gerenciável, o tipo de trabalho e as demandas da equipe são distintos.
  - **Processos e Documentação**: Tatiana e Ronaldo destacaram que, embora a equipe de motores seja rápida, falta uma definição de escopo clara e documentação, resultando na descoberta de problemas apenas durante a produção. Renan explicou que a equipe é pequena, atende múltiplas frentes (como Auto-equity e TET) e enfrenta limitações devido ao processo manual de implementação na plataforma Crio.
  - **Governança e Responsabilidade pela Modernização**: Tatiana pontuou a ausência de um responsável (owner) para o programa de modernização fora da equipe de "core components", o que dificulta o alinhamento estratégico. Eduardo reconheceu a validade do ponto e se comprometeu a levar essa discussão para lideranças da companhia.
  - **Limitações de Processo e Prazos**: Eduardo reforçou a necessidade de expor as limitações processuais aos stakeholders para buscar melhorias. Tatiana confirmou que problemas com fornecedores externos foram resolvidos e reforçou a importância de definir cronogramas para projetos do terceiro trimestre, como os de garantidores e dívidas veiculares.
  - **Foco na Redução de Descartes de Leads**: Eduardo e Ronaldo destacaram como prioridade absoluta a redução do descarte de leads através do portal de operações. Eles identificaram que a política de contratos atual atua como um filtro severo e que, ao evitar descartes, a conversão pode ser aumentada com segurança.
  - **Modelagem Financeira e Conversão**: Lucas detalhou a modelagem baseada em quatro grupos de perfis. Ele reafirmou que a remoção das regras de "nova conta" e "profissão estável" deve aumentar o volume significativamente, permitindo que a meta de 1% seja atingida mesmo com ajustes no filtro (35% ou 30%).
  - **Análise de Conversão e Fallback**: Ronaldo e Lucas observaram que os perfis sem isenção possuem altas taxas de "fallback" (fluxo de recuperação), resultando em poucas conversões diretas. Foi discutido que, embora haja uma estimativa de perda de 5 milhões em originação, o ganho de volume compensa a estratégia a longo prazo.
  - **Requisitos Técnicos para Renda Instável**: Renan levantou a necessidade de confirmar com as áreas comercial e de formalização se a coleta de dados sobre atividade profissional é mandatória para perfis com renda instável. Ele explicou que isso exigiria uma atualização no front-end com uma lista estática de profissões.
  - **Potencial de Perfis "Top" e B2B**: O grupo discutiu o impacto dos perfis "Top" (clientes existentes). Apesar do volume ser baixo (cerca de 7 pessoas por mês), eles possuem uma taxa de conversão expressiva, o que ajudaria a impulsionar a meta geral de contratos.
  - **Próximos Passos**: Renan confirmou que a equipe seguirá com a remoção da regra de bloqueio. Ronaldo e Lucas acordaram em apresentar a visão do modelo ao Grupo de Trabalho (GT) para comparar a performance da nova esteira em relação à antiga, utilizando dados reais para validar as premissas.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=LBWeY49ewTgulmaLIT96DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

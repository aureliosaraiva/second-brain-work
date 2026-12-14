---
title: Novo AE <> dados
date: 2026-05-21
datetime_madrid: "2026-05-21 20:46"
datetime_brt: "2026-05-21 15:46"
source: gemini-meet-notes
drive_id: 1zMPgh6WgcyB-94uaav8MBgb1_eX2IAqAwPdQ2EUBRtY
drive_url: "https://docs.google.com/document/d/1zMPgh6WgcyB-94uaav8MBgb1_eX2IAqAwPdQ2EUBRtY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Alexandre Keller Albalustro, Aurelio Saraiva, Damares Gois, Daniely Luz Santos, Elisama Santana Freitas, Felipe Garcia De Oliveira, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Marina Prevot, Matheus Andrade, Max Barroso, Ronaldo Dias, Tatiana Nogueira, Yasmin Alves]
absent: [Ana Peres, Fabricio D'Morison Da Silva Marinho, Kauann Henrique De Oliveira, Renan Santos, Victor Valar, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-21_novo-ae-dados/gemini-Q2EUBRtY.md
raw_id: reu-2026-05-21-novo-ae-dados
---

# Novo AE <> dados

## Resumo

Reunião abordou desafios na plataforma Customer e definiu roadmap para modernização da arquitetura com foco operacional.

**Desafios de dados transacionais**
O time concluiu o mapeamento de dados, apesar das complexidades legadas. Identificaram falhas na plataforma Iris afetando a conversão de mensagens.

**Modernização e cronograma**
Planejaram a modernização da arquitetura de eventos e configuração do Segment e Braze. Estabeleceram um cronograma de 1 mês para ferramentas e transição de eventos.

**Sincronização de roadmaps**
Decidiram padronizar o alinhamento de roadmaps entre times. Foi priorizada a confirmação de fluxos de contingência para evitar impactos na originação de leads.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Alinhamento do CRM e Disponibilidade da Equipe**: Felipe Garcia De Oliveira informou que não conseguiu alinhar pontos pendentes com Ana devido às suas férias, mas observou que Max Barroso está auxiliando com as questões de CRM. Marina Prevot mencionou dificuldades em obter o Acordo de Nível de Serviço (SLA) de Dani, que está ausente, sendo necessário avançar sem essa informação por enquanto.
  - **Atualização de Dados Transacionais e Desafios da Plataforma**: Max Barroso confirmou a conclusão do mapeamento de dados transacionais, destacando que o processo envolveu desafios significativos na plataforma "Customer", descrita como uma "caixa preta" com estruturas legadas complexas. Max documentou as mudanças tanto no Miro quanto no Confluence para evitar perdas de conhecimento.
  - **Investigação de Baixo Engajamento e Cadência**: Yasmin Alves e Leonardo Sciola discutiram a baixa conversão de propostas notada na cadência atual. Yasmin analisou o período dos últimos 30 dias e constatou que, de 148 mensagens enviadas pela plataforma "Customer", apenas 23 chegaram à plataforma Meta, indicando uma falha ou retenção no sistema "Iris".
  - **Tratativa do Fluxo de Comunicação**: O time discutiu que tentativas anteriores de corrigir disparos via identificação de cliente falharam, levando à adoção temporária de envio por número de telefone, que, embora funcione, apresenta um volume reduzido. Yasmin abriu um chamado com o time de comunicação para investigar o represamento na Iris, e Leonardo sugeriu monitorar os percentuais de entrega até a próxima semana.
  - **Monitoramento e Melhoria da Arquitetura**: Leonardo questionou se concatenações incorretas (como a inclusão do "55") poderiam estar causando falhas nos disparos, sugerindo a necessidade de auditoria por amostragem. Ficou evidente a necessidade de estabelecer alertas de falha na plataforma para evitar a dependência de análises manuais, tratando a ferramenta como uma abstração confiável.
  - **Apresentação de Roadmap para Reunião Executiva**: Marina Prevot apresentou um esboço de roadmap para a reunião executiva do dia seguinte, focando em prazos e dependências, incluindo a necessidade urgente do SLA de Dani para os produtos de dados. O cronograma contempla o mapeamento de réguas transacionais que Max está finalizando.
  - **Modernização da Arquitetura de Eventos**: Foi discutida a modernização da arquitetura, que envolve adicionar metadados como parâmetros aos eventos existentes, baseando-se no trabalho de Aurélio. O objetivo é garantir que a nova estrutura da LON (plataforma de dados) seja construída corretamente, evitando a replicação de ambiguidades dos sistemas antigos.
  - **Status da Mídia Paga e Etapa de PQ**: Marina questionou o status da etapa de "PQ" (Product Quality) para mídia paga, essencial para a transição dos eventos. Leonardo comprometeu-se a validar com Aurélio se esta etapa já está concluída ou se requer atenção imediata.
  - **Cronograma de Implementação e Configuração de Ferramentas**: A equipe definiu um fluxo que segue: mapeamento, implementação e configuração de ferramentas. Marina estimou um prazo de um mês para configurar o Segment e o Braze, destacando que essa fase é complexa e requer dedicação contínua.
  - **Planejamento de Longo Prazo e Q3/Q4**: O grupo projetou que, no segundo trimestre (Q2), a capacidade de operação será limitada (estimada em 15%), com uma expansão prevista para o terceiro trimestre (Q3) visando atingir cerca de 50%, dependendo da prontidão da estrutura de dados.
  - **Migração de Dashboards do Mixpanel**: Marina estimou que a migração dos dashboards do Mixpanel levará cerca de três semanas, prevendo uma possível paralelização com a construção dos produtos de dados, desde que haja disponibilidade da equipe da Plataforma de Dados do Cliente (CDP).
  - **Desativação de Legado e Testes A/B**: Foi discutida a evolução da esteira para desativar nomenclaturas de eventos antigos, um processo previsto para levar três meses de transição cuidadosa, utilizando testes A/B para garantir que não haja impactos negativos na originação.
  - **Alinhamento de Roadmaps entre Times**: Leonardo enfatizou a necessidade de garantir que outras áreas, como Analytics e CRM, também apresentem seus roadmaps para cobrir a migração de relatórios, não se limitando apenas à equipe de marketing.
  - **Atualização de Tabelas de Originação**: Marina destacou a importância de verificar com Mateus Andrade se a tabela de "leads returning" (principais relatórios de originação) foi ajustada para as novas origens, garantindo a integridade dos dados de reporte.
  - **Plano de Sincronização e Stakeholders**: Leonardo planeja enviar um comunicado para alinhar os times envolvidos (incluindo Zé, Mateus Andrade, Anastasia, Flávio e André) e utilizar a planilha de Yasmin como modelo para o mapeamento das necessidades de cada área até a próxima quinta-feira.
  - **Impacto na Originação e Fluxo de Fallback**: O grupo discutiu o risco de impactar a comunicação com leads "M0" (retorno nos primeiros 30 dias), que são representativos para o CRM. Leonardo reforçou que existem fluxos de "fallback" (contingência) que garantem a replicação dos dados na esteira antiga, minimizando o risco de perda de leads, ponto que Marina insistiu em confirmar com Dani.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=stSGkVpiSXSHuPsGCgeoDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

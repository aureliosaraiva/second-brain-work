---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-08-25
datetime_madrid: "2026-08-25 16:07"
datetime_brt: "2026-08-25 11:07"
source: gemini-meet-notes
drive_id: 1PZNAIKmfR1jKr6KQVtE0WexTeIGIKCGoSgA_b2jqigg
drive_url: "https://docs.google.com/document/d/1PZNAIKmfR1jKr6KQVtE0WexTeIGIKCGoSgA_b2jqigg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Carolina Gancev, rafaela.grochewski@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-25_alinhamento-novo-ae-prodtech-e-design/gemini-_b2jqigg.md
raw_id: reu-2026-08-25-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Reunião abordou estratégias comerciais e operações técnicas visando melhoria de conversão e escalabilidade da jornada operacional.

**Estratégia comercial e operacoes**
Implementação de novas notificações visa reduzir o abandono de clientes e engajar perfis. Decisão aprovada para adotar o modelo de carteirização no time comercial visando escalabilidade.

**Otimizacao de produtos digitais**
Transição para nova arquitetura de refinanciamento avança com automação do motor de decisão. Análise de incidentes sistêmicos na inteligência artificial será centralizada para identificar falhas no design.

**Melhoria da jornada autenticacao**
Processo de senha única foi simplificado para clientes já autenticados anteriormente via login sem senha. Medida visa reduzir retenção durante a jornada de atendimento sem comprometer a segurança.

## Detalhes

- **Tendências de nomes populares**: O grupo iniciou a conversa discutindo tendências de nomes com base em dados do censo de 2022 do IBGE, observando como nomes como Helena são muito comuns atualmente, enquanto outros, como Neusa ou Ronaldo, tiveram picos de popularidade em diferentes décadas, caindo em desuso posteriormente.
  - **Atualização da área comercial e operações**: Tatiana Nogueira informou que o foco atual é o atendimento comercial e a captação de novos perfis para atingir as metas, com a implementação de notificações no Slack desde a quinta-feira anterior para engajar clientes que abandonam a jornada. A equipe identificou a necessidade de mapear casos de uso específicos que levam ao descarte de clientes, estabelecendo reuniões recorrentes com o time de formalização para tratar gargalos, e planeja desenvolver funcionalidades no portal de operações para permitir que os consultores executem tarefas diretamente pelo cliente.
  - **Estratégia de carterização para o time comercial**: Houve uma discussão sobre a "carterização" (distribuição de carteiras) para o time comercial, seguindo o modelo já aplicado na formalização, visando a escalabilidade da operação. Tatiana Nogueira afirmou que pretende discutir o desenho dessa estratégia com a liderança (Renato, Isabel, Lucas e Gabi) durante a semana para garantir que a equipe esteja preparada, dado que o volume atual de leads já ultrapassa a capacidade de atendimento individual do modelo antigo.
  - **Gargalos no funil e atuação de consultores**: Ronaldo Dias e Tatiana Nogueira analisaram os gargalos na esteira, especificamente na etapa de escolha da oferta, onde o volume de leads é superior ao que um consultor atenderia no modelo antigo. A equipe utiliza inteligência artificial para apoiar nessa etapa em vez de alocação direta de consultores, e implementou uma regra provisória de 8 horas de inatividade antes do acionamento de um consultor, embora Ronaldo Dias tenha sugerido evitar criar soluções complexas temporárias antes da definição final da carterização.
  - **Evolução do produto de refinanciamento (Topup)**: Tatiana Nogueira e Aurelio Saraiva discutiram a transição dos fluxos de refinanciamento para a nova arquitetura, integrando a Cédula de Crédito Bancário (CCB) mãe. A equipe está trabalhando nos ajustes necessários para a cobrança da taxa de emissão de crédito (TAG) em vez da taxa de cadastro (TC) para fins de auditoria, e Tatiana Nogueira confirmou que o motor de decisão automática para esses casos já está pronto, faltando apenas finalizar o fluxo para clientes que não possuem a CCB mãe.
  - **Investigação de possíveis erros sistêmicos**: Lucas Satiro trouxe relatos da "AI Factory" sobre potenciais erros na exibição de taxas e na seleção de propostas, onde clientes parecem não conseguir registrar a escolha. A equipe, incluindo Ronaldo Dias, ponderou se são erros do agente de inteligência artificial ou de design, e decidiu que Lucas Satiro consolidará essas informações para análise conjunta, sendo necessário garantir acesso às ferramentas de gravação das conversas para validar os incidentes.
  - **Otimização da autenticação via senha única (OTP)**: A equipe discutiu os desafios com o processo de senha única (OTP), que tem causado retenção de clientes na jornada. Aurelio Saraiva esclareceu que, se o cliente já realizou uma autenticação prévia via login sem senha (passwordless), o sistema pode isentá-lo da necessidade de um novo OTP, visto que a identidade já foi validada, o que simplificaria a jornada sem comprometer a segurança, uma medida apoiada pelos demais participantes para melhorar a conversão.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=L7v3FVy2ld8vm5SBvrYODxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

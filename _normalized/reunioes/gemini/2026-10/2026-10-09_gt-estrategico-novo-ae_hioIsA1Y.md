---
title: GT Estratégico Novo AE
date: 2026-10-09
datetime_madrid: "2026-10-09 15:50"
datetime_brt: "2026-10-09 10:50"
source: gemini-meet-notes
drive_id: 1_xfhqNirDFe7e8FaV3aAbhrnH56yqnHakTKhioIsA1Y
drive_url: null
owner: null
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Eduardo Maçan, Guilherme Malinski, Henrique Luiz Sousa, Karina Lima Guimarães Firmino, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Maria Moreira, Paula Carolina Silva, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Tiago Corga, Vinicius Goromar]
absent: [Ana Lucia, Carolina Gancev, Eduardo Costa, Fabio Zveibil, Felipe Bergamin, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Igor Oliveira, Leonardo Cruz, Marcos Masuchi, Renato Gonçalves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-09_gt-estrategico-novo-ae/gemini-hioIsA1Y.md
raw_id: reu-2026-10-09-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Recordes contratuais e ajustes em inteligência artificial via otimizações de documentoscopia.

**Recordes de Contratos e Desempenho**
Nova arquitetura registrou 16 contratos pagos. Conversão de aprovados atingiu 4,2 porcento.

**Ajustes na Inteligência Artificial**
Validação de documentoscopia reduziu transbordo para 8 porcento. Ordem flexível de dados foi implementada.

**Rollout do TopUp**
Rollout do TopUp será elevado para 5 a 7 porcento após o feriado.

## Detalhes

- **Recordes de Contratos Impulsionados por Inteligência Artificial**: Ronaldo Dias e Tatiana Nogueira relataram que o dia anterior bateu recorde de contratos pagos na nova arquitetura, totalizando 16 contratos efetivados (onboards em service), superando o recorde anterior de 11 ou 12 contratos, com dados verificados por Ronaldo Dias no Datadog.
  - **Preparação de Material para a Monfley Review**: Tatiana Nogueira e Ronaldo Dias discutiram a necessidade de alinhar a agenda para finalizar um material detalhado solicitado em um slide da Monfley Review respondido por Sérgio, com prazo para entrega na terça-feira devido ao feriado de segunda-feira.
  - **Fundação e Alinhamento dos Agentes de Backoffice**: Maria Moreira explicou que a fundação dos agentes de backoffice começou no mês atual, havendo divergências de fronteiras de escopo entre drush, motores, crio e backoffice que serão alinhadas em reuniões agendadas para terça e quarta-feira.
  - **Desempenho de Originação e Conversões em Outubro**: Tiago Corga apresentou os números de outubro, destacando 762 mil em originação na primeira semana (metade do mês anterior) com o mesmo volume de aprovados, alcançando uma conversão de 4,2% dos aprovados totais e um pico de conversão de escolha de proposta de 47%.
  - **Ajustes nas Regras de Documentoscopia do Agente**: Beatriz Sanches Da Silva explicou que os ganhos de conversão decorrem de ajustes realizados nas últimas semanas no agente de validação de documentação com base em regras de documentoscopia, permitindo que a inteligência artificial solicite novas imagens ao cliente quando houver cortes, em vez de gerar refluxos imediatos para a mesa.
  - **Participação de Leads e Interação com a Inteligência Artificial**: Luccas Speranzini levantou dúvidas sobre o percentual de clientes que interagem de fato com a inteligência artificial, ao que Matheus Costa Dos Santos esclareceu que cerca de 30% e poucos dos aprovados em crédito tiveram algum contato com a tecnologia.
  - **Atualizações na Jornada de IQ e Taxas de Transbordo**: Beatriz Sanches Da Silva relatou que a entrega recente incluiu a vistoria via WhatsApp e a mudança no tratamento do IQ, onde a inteligência artificial conduz a jornada completa antes de transbordar para o consultor, resultando em uma queda na taxa de transbordo de 30% para 8%.
  - **Discussão sobre Metas e Baselines de Conversão**: Luccas Speranzini propôs o estabelecimento de um baseline ou target claro de conversão geral comparável à arquitetura legada (mencionando uma ambição de 7%), enquanto Ronaldo Dias e Matheus Costa Dos Santos ponderaram sobre a volatilidade da participação da inteligência artificial e a necessidade de definir marcos intermediários.
  - **Análise de Caso da Atuação da Inteligência Artificial em Tempo Real**: Tatiana Nogueira apresentou um estudo de caso ilustrando o atendimento de uma cliente onde a inteligência artificial validou chaves Pix, verificou quitação de veículos e tratou erros de comprovantes de residência diretamente na conversa antes de encaminhar para a formalização.
  - **Orquestração Não Sequencial e Ordem de Solicitação de Dados**: Beatriz Sanches Da Silva explicou que a inteligência artificial segue uma ordem padrão definida (dados complementares, biometria, documentação e vistoria) apenas quando as etapas estão pendentes, permitindo flexibilidade quando o cliente adianta etapas.
  - **Discussão sobre Fricção em Chaves Pix e Uso de Memória**: Luccas Speranzini sugeriu testar a ordem de coleta de dados para mitigar a fricção em informações sensíveis como chaves Pix e incorporar lógica de memória no agente para avançar em etapas alternativas quando houver bloqueios, paralelamente às discussões na factory de collections.
  - **Separação Conceitual entre Interface de Engajamento e Políticas de Contrato**: Maria Moreira e Luccas Speranzini debateram a necessidade de separar a tomada de decisão para engajamento instantâneo do cliente (como validações parciais) das regras complexas e lineares exigidas pelas políticas de formalização de contratos.
  - **Estratégias de Latência e Feedback Visual para Clientes**: Luccas Speranzini relatou o uso de reações com emojis e mensagens de acompanhamento para mitigar a percepção de latência, ao que Beatriz Sanches Da Silva confirmou que a implementação de recursos para manter o engajamento do cliente durante análises prolongadas está no radar da equipe.
  - **Ferramenta Severino para Validação de Imagens**: Renan Santos e Beatriz Sanches Da Silva discutiram a atuação do agente Severino (responsável por checar qualidade de imagens e regras de documentoscopia acionado pela agente Ana), avaliando também a viabilidade de disponibilizar verificações em tempo real na tela antes de acionar fornecedores externos.
  - **Monitoramento do Botão do WhatsApp e Rollout do TopUp**: Tatiana Nogueira informou que o painel de monitoramento de cliques nos botões do WhatsApp será avaliado na próxima semana, e apresentou o status do rollout do TopUp, que inclui comprovação de renda e atualização de DUT, operando atualmente em 1% para quem não possui CCB mãe.
  - **Decisão sobre o Aumento do Percentual do Rollout do TopUp**: Luccas Speranzini sugeriu aumentar ligeiramente o percentual do rollout do TopUp para acelerar o aprendizado, e Tatiana Nogueira combinou elevar para 5% a 7% após o feriado de terça-feira, a fim de evitar incidentes durante o fim de semana.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NH9LqY1gZsxqdwElE3mGDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

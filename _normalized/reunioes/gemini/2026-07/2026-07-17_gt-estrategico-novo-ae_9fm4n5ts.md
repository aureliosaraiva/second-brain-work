---
title: GT Estratégico Novo AE
date: 2026-07-17
datetime_madrid: "2026-07-17 15:52"
datetime_brt: "2026-07-17 10:52"
source: gemini-meet-notes
drive_id: 11ihET8BpLjO31_5a_i_7qCHIovq0g4uhV7h9fm4n5ts
drive_url: "https://docs.google.com/document/d/11ihET8BpLjO31_5a_i_7qCHIovq0g4uhV7h9fm4n5ts/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Eduardo Costa, Eduardo Maçan, Gabriela Marques, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Paula Carolina Silva, Rafaela Grochewski, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Vinicius Goromar]
absent: [Carolina Gancev, Fabio Zveibil, Guilherme Dekker, Igor Oliveira, Marcos Masuchi, Renato Gonçalves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-17_gt-estrategico-novo-ae/gemini-9fm4n5ts.md
raw_id: reu-2026-07-17-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

O encontro detalhou a migração para a arquitetura de autosserviço e estratégias de escalabilidade com metas agressivas.

**Análise do funil atual**
A arquitetura de autosserviço supera a antiga, embora apresente gargalos na vistoria e documentação. A equipe identificou que a fricção exige intervenção humana para manter a conversão.

**Mudança estratégica e escalabilidade**
A estratégia foca em escalar a conversão para 30% no terceiro trimestre utilizando intervenção humana como fallback. Foi decidido automatizar a resolução de pendências de débitos e gravames.

**Otimização de políticas**
A equipe priorizou a resolução de consultas de inteligência externa para reduzir filtros no início do funil. O objetivo é categorizar zonas cinzentas entre tratamentos automáticos e validações humanas.

## Detalhes

- **Status do Slide de Apresentação**: Leonardo Sciola pediu desculpas pela impossibilidade de concluir a tarefa do slide devido a questões de agenda, mas confirmou que a reunião foi remarcada para a segunda-feira seguinte, com foco total na finalização desta demanda.
  - **Status da Subida do B2B**: Tatiana Nogueira e Leonardo Cruz confirmaram que a implementação do B2B aguarda apenas a definição da política, com os testes já validados pela equipe técnica, prevendo que a subida ocorra na semana seguinte.
  - **Ajustes na Apresentação de Resultados**: Ronaldo Dias sugeriu ocultar o slide contendo o ranking de motivos, mas Tatiana Nogueira decidiu mantê-lo na apresentação para justificar as priorizações discutidas durante a reunião.
  - **Análise de Volumetria e Funil**: Lucas Satiro apresentou uma visão semanal demonstrando que o volume de leads triplicou após a abertura de novas contas, mas identificou uma queda relevante entre a etapa de escolha da proposta e o "Know Your Customer" (KYC), totalizando cinco contratos assinados até o momento.
  - **Comparação entre Arquiteturas**: Lucas Satiro explicou que a nova arquitetura (100% autosserviço) apresenta desempenho superior à antiga, embora ainda enfrente fricções na etapa de documentação e KYC, observando que clientes sem isenções apresentam uma taxa de conversão particularmente baixa.
  - **Gargalos no Backoffice**: Lucas Satiro e Ronaldo Dias identificaram altas taxas de rejeição no backoffice para os perfis de renda e residência, além de uma baixa taxa de envio de fotos para vistoria, que se configura como uma etapa final de alta fricção.
  - **Hipótese sobre Fricção na Vistoria**: Ronaldo Dias sugeriu que a baixa conversão na vistoria ocorre porque a etapa exige organização do cliente, como encontrar local iluminado para fotos, enquanto Luccas Speranzini reforçou que, embora a fricção seja um problema recorrente, a intervenção de agentes comerciais é mais eficaz do que fluxos automáticos de comunicação.
  - **Mudança de Estratégia e Escala**: Tatiana Nogueira anunciou a mudança do foco inicial de teste de arquitetura para a escalabilidade, com o objetivo de atingir 30% de conversão no terceiro trimestre, o que exigirá a utilização do humano como "fallback" na nova esteira para garantir a continuidade da conversão.
  - **Transbordo na Nova Esteira**: Gabriela Marques destacou a importância de implementar um transbordo dentro da nova esteira para clientes que não conseguem concluir o autosserviço, evitando o descarte para a esteira antiga, com o objetivo de evoluir para agentes de inteligência artificial futuramente.
  - **Estratégia de Fallback**: Luccas Speranzini defendeu que o processo de fallback deve ser o "mínimo necessário" para viabilizar a operação, visando economizar recursos para focar na automatização definitiva posteriormente.
  - **Fatores de Rejeição na Política de Contrato**: Ronaldo Dias identificou que 36% dos leads analisados possuíam restrições a enfocar, sendo este o principal motivo de queda na política, seguido por débitos veiculares, situação de gravame, UF divergente e alertas do BACEN.
  - **Roadmap de Conversão (Júlio a Setembro)**: Tatiana Nogueira detalhou as metas: 5% de leads na nova arquitetura em julho, focando em Gray Zones; 15% em agosto, com a inclusão de novos perfis (IQ externo); e 30% em setembro, com a atuação do time de crédito via portal de operações.
  - **Otimização de IQ Externo**: Luccas Speranzini contestou o adiamento da solução de IQ externo e situação de gravame para agosto, argumentando que resolver esses itens prontamente eliminaria filtros restritivos no início do funil e aumentaria a aprovação, o que Ronaldo Dias concordou em priorizar.
  - **Soluções para Gray Zones da Política de Contrato**: Tatiana Nogueira e Ronaldo Dias discutiram o tratamento das restrições, propondo uma solução paliativa com suporte do time de formalização para regularização via comercial, enquanto buscam formas de evitar dependências manuais desnecessárias.
  - **Automatização de Débitos e Gravame**: A equipe definiu que, para débitos e gravame, a solução será automatizada, orientando o cliente via autosserviço para regularização, o que permitirá rodar a política novamente sem intervenção humana.
  - **Tratamento de Divergência de UF**: Bruna Iosimura e Andre Sanches Baliulevicius discutiram a divergência de UF, concordando que a coleta do endereço é necessária para registro, mas que a validação automática deve ser simplificada, evitando rodar políticas de isenção de residência desnecessárias.
  - **Eliminação de Gargalos na Formalização**: Luccas Speranzini e Bruna Iosimura concordaram que, na solução paliativa, não deve haver necessidade de enviar para validação da formalização se a política for executada novamente após a resolução do cliente, agilizando o fluxo.
  - **Análise de Conversão pós-Refluxo**: Luccas Speranzini recomendou que o time analise a taxa de conversão pós-refluxo de cada tipo de Gray Zone, alertando que, caso a conversão seja muito baixa para determinados motivos, como troca de veículo, a estratégia correta deve ser o descarte imediato.
  - **Categorização de Gray Zones**: Bruna Iosimura sugeriu dividir as Gray Zones entre aquelas tratáveis automaticamente (cliente/comercial) e as que exigem formalização humana, incluindo os alertas do BACEN, que podem ser revertidos via validação telefônica.
  - **Estratégia de Parceiros (B2B)**: Ronaldo Dias e Leonardo Cruz explicaram que o próximo perfil será o Serasa, escolhido por apresentar menor atrito recente em comparação ao PicPay, e confirmaram que haverá controle fino de volumetria para não impactar a originação.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gmxEDeJerwvMoG3e_hN_DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

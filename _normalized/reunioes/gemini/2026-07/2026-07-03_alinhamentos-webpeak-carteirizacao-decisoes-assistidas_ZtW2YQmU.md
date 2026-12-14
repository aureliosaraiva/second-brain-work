---
title: "Alinhamentos WebPeak: Carteirização Decisões Assistidas"
date: 2026-07-03
datetime_madrid: "2026-07-03 15:36"
datetime_brt: "2026-07-03 10:36"
source: gemini-meet-notes
drive_id: 1k89Lahuxx_Iy2jhCK6M7nJLYrSYk5oAqYD2ZtW2YQmU
drive_url: "https://docs.google.com/document/d/1k89Lahuxx_Iy2jhCK6M7nJLYrSYk5oAqYD2ZtW2YQmU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Ana Brun, Andre Da Silva Cardoso, Dalton Concencio, Kauan Takeda, Mônica De Paula, Naionara Ramos De Maceda, Paula Carolina Silva]
absent: [Aurelio Saraiva, Natasha Barros]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-03_alinhamentos-webpeak-carteirizacao-decisoes-assistidas/gemini-ZtW2YQmU.md
raw_id: reu-2026-07-03-alinhamentos-webpeak-carteirizacao-decisoes-assistidas
---

# Alinhamentos WebPeak: Carteirização Decisões Assistidas

## Resumo

Reestruturação da cadência de reuniões e definição da estratégia de priorização de filas com SLA para leads.

**Reestruturação da cadência operacional**
Reuniões passarão a ser quinzenais com uso de canais assíncronos para otimizar o tempo da equipe. A estratégia de filas utilizará critérios de SLA, prioridades e data de criação.

**Definição de critérios técnicos**
O SLA para empréstimos foi fixado em 24 horas, iniciando no momento da entrada do lead na fila. O sistema calculará o atraso com base na diferença de tempo entre a criação e o SLA.

**Priorização e exceções P5**
Leads classificados como P5 terão o SLA reduzido para 2 horas, garantindo prioridade sobre os fluxos padrão.

## Detalhes

- **Reestruturação das reuniões**: Andre Da Silva Cardoso propõe que as futuras reuniões sejam realizadas a cada duas semanas, utilizando o canal de comunicação assíncrona para dúvidas e atualizações, visando otimizar o tempo de todos os participantes.
  - **Visão geral da estratégia de filas**: Kauan Takeda apresenta o documento de alto nível que define a lógica de ordenação das filas, baseada em três critérios principais: faixas de atraso (SLA), prioridades e o tempo de criação (data de criação) do registro.
  - **Definições de SLA**: Dalton Concencio e Thairinck Silva discutem o conceito de SLA, explicando que, ao contrário de outros produtos, os empréstimos (Refim) possuem um limite de 24 horas, embora situações específicas possam exigir prazos diferenciados. O grupo concorda que o início do SLA é definido pelo momento da entrada do lead na fila.
  - **Implementação técnica do SLA**: Thairinck Silva questiona sobre o armazenamento dos valores de SLA para que o sistema possa consumi-los corretamente. Kauan Takeda sugere a possibilidade de definir esses valores diretamente no Zoho, e o time concorda em avaliar a viabilidade dessa configuração em relação à disponibilidade dos dados.
  - **Cálculo das faixas de atraso**: Kauan Takeda e Naionara Ramos De Maceda esclarecem a lógica das faixas de atraso, confirmando que, se um lead foi criado há 25 horas e possui um SLA de 24 horas, ele é classificado na faixa de 1 hora de atraso.
  - **Priorização manual e nível P5**: Kauan Takeda e Dalton Concencio explicam a necessidade da prioridade P5, que permite intervenção manual da liderança em casos específicos, como questões de saúde ou valores de ticket elevados, garantindo um atendimento mais rápido. Thairinck Silva destaca que essa funcionalidade pode ser implementada no Zoho através de um campo de lista de seleção (picklist) ou alteração de estágio.
  - **Critério de desempate por data de criação**: Kauan Takeda esclarece que, caso registros estejam na mesma faixa de atraso e possuam a mesma prioridade, o terceiro critério de desempate será a data de criação, priorizando o registro mais antigo.
  - **Refinamento do SLA para P5**: Dalton Concencio sugere que os leads classificados manualmente como P5 devem ter um SLA reduzido, sugerindo 2 horas para garantir que passem à frente de outros fluxos. A equipe decide que o P5 ficará à frente das prioridades padrão, e Kauan Takeda se compromete a atualizar a documentação com esse novo direcionamento.
  - **Documentação e próximos passos administrativos**: Dalton Concencio se compromete a enviar um link do Confluence para auxiliar Kauan Takeda nas definições técnicas. Sobre a definição dos analistas, o grupo decide que a documentação necessária deve ser enviada via e-mail para o endereço de "chamados webp", garantindo que a informação fique registrada.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xCxS4-SOkd7G5DKD2NAnDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

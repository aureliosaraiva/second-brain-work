---
title: "Alinhamentos WebPeak: Carteirização Decisões Assistidas"
date: 2026-07-10
datetime_madrid: "2026-07-10 15:45"
datetime_brt: "2026-07-10 10:45"
source: gemini-meet-notes
drive_id: 1lVPoPVqp-7T1roMx9ztJ5THjV8w2CgrK9nC17cXT1mM
drive_url: "https://docs.google.com/document/d/1lVPoPVqp-7T1roMx9ztJ5THjV8w2CgrK9nC17cXT1mM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Ana Brun, Aurelio Saraiva, Kauan Takeda, Mônica De Paula, Naionara Ramos De Maceda, Paula Carolina Silva]
absent: [Andre Da Silva Cardoso, Dalton Concencio, Natasha Barros]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-10_alinhamentos-webpeak-carteirizacao-decisoes-assistidas/gemini-17cXT1mM.md
raw_id: reu-2026-07-10-alinhamentos-webpeak-carteirizacao-decisoes-assistidas
---

# Alinhamentos WebPeak: Carteirização Decisões Assistidas

## Resumo

Reunião de alinhamento com foco na simplificação de prioridades e estruturação técnica da plataforma Zorro.

**Prioridades e fluxo operacional**
As prioridades do projeto foram reduzidas para 4 categorias visando otimizar a esteira de desenvolvimento. Definiu-se que registros serão tratados e encerrados dentro da mesma fila de origem.

**Arquitetura e dados técnicos**
Decidiu-se centralizar a lógica de decisão no CRM Bridge utilizando strings para maior flexibilidade. Implementará um novo módulo customizado para evitar impactos em sistemas existentes como AutoFim.

**Definição de identificadores**
O payload focará exclusivamente no Application ID e identificadores de análise. Esta estrutura simplificada facilitará a gestão de atribuição e SLAs pela plataforma Zorro.

## Detalhes

- **Simplificação das prioridades do projeto**: Kauan Takeda iniciou a reunião apresentando a simplificação das prioridades, que foram reduzidas de sete para quatro categorias principais. As categorias definidas incluem P1 (priorização manual via team leader), refluxo (reflow), top-up e P6 (o restante dos casos não categorizados), visando otimizar a nova esteira de desenvolvimento.
  - **Estratégia para dados de top-up**: Kauan Takeda discutiu o formato dos dados enviados para identificar top-ups, sugerindo inicialmente objetos contendo tipos de operação e ajustes. Após debate sobre enviar dados brutos ou tratados, Aurelio Saraiva recomendou o uso de "strings" em vez de valores booleanos para permitir maior flexibilidade na distribuição de filas. A decisão foi consolidada para tratar esses dados no lado do CRM Bridge.
  - **Definição de refluxos**: O grupo debateu o critério para identificar refluxos, definidos como ocorrências em que uma liderança retorna o lead para preenchimento de dados faltantes, resultando em uma segunda análise de formalização. Aurelio Saraiva esclareceu que a detecção deve ser baseada em eventos de "step" (etapas) e não nos resultados das análises, devido à natureza confidencial dos motivos de reprovação ou pendência.
  - **Exemplo de fluxo no sistema Zorro**: Thairinck Silva demonstrou a estrutura do projeto AutoFim dentro da plataforma Zorro, destacando o uso de módulos para filas, oportunidades e garantias vinculadas. A apresentação esclareceu o uso de pipelines visuais e regras de fluxo de trabalho (workflows) para gerenciar estágios, datas de criação e SLAs de cada fila.
  - **Gestão de filas e critérios de atribuição**: Naionara Ramos De Maceda explicou que, no modelo atual, a atribuição para filas é realizada com base em "steps" e sinalizadores específicos. Ficou definido que os registros não devem ser movimentados entre filas após a criação; eles devem ser tratados e encerrados dentro da mesma fila em que são gerados, simplificando o ciclo de vida de cada item.
  - **Arquitetura técnica e novos módulos**: Thairinck Silva recomendou a criação de um novo módulo de filas customizado e um novo módulo de tarefas para o projeto, evitando impactos nos sistemas existentes como o AutoFim. O grupo concordou que a implementação não exigirá a criação de registros complexos de contatos ou garantias, mantendo a estrutura simplificada.
  - **Design e layout de campos**: Kauan Takeda defendeu uma interface simplificada para o novo módulo, contendo essencialmente identificadores (como Application ID), status de top-up, status de refluxo e data de criação. Thairinck Silva demonstrou como organizar essas informações visualmente no layout da Zorro, agrupando categorias em seções específicas para facilitar a visualização do operador.
  - **Centralização do processamento de dados**: Kauan Takeda propôs centralizar a lógica de decisão no CRM Bridge. Naionara Ramos De Maceda esclareceu que o envio de uma "categoria" (top-up ou refluxo) seria suficiente para permitir que a Zorro gerenciasse a atribuição e o SLA, evitando a complexidade de enviar múltiplos campos booleanos distintos.
  - **Definição final de identificadores**: O grupo discutiu os identificadores necessários para o payload. Decidiu-se descartar o envio de "step ID" e focar no Application ID e possíveis identificadores de análise. Naionara Ramos De Maceda enfatizou que os detalhes adicionais seriam definidos internamente, garantindo que o payload contenha apenas o necessário para a criação da oportunidade.
  - **Próximos passos e encerramento**: Kauan Takeda confirmou que a equipe interna finalizaria a estrutura do payload e enviaria a proposta para o ticket de e-mail existente no início da próxima semana, dando continuidade ao desenvolvimento do projeto conforme as diretrizes discutidas durante a reunião.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Kk7Tw4dilTDR3vMF7bdIDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

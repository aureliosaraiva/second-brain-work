---
title: "[Orchestration] Refinamento Técnico"
date: 2026-07-22
datetime_madrid: "2026-07-22 19:59"
datetime_brt: "2026-07-22 14:59"
source: gemini-meet-notes
drive_id: 1rTQk7iBbiPp3kuGJ_-f9GEVQQ4cjJzYR7jToK8MB1AM
drive_url: "https://docs.google.com/document/d/1rTQk7iBbiPp3kuGJ_-f9GEVQQ4cjJzYR7jToK8MB1AM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Kauan Takeda, Marcelo Rodrigues (Marcelinho), Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira, Thiago Kido, Vinicius Rodrigues]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-22_orchestration-refinamento-tecnico/gemini-oK8MB1AM.md
raw_id: reu-2026-07-22-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

Reunião abordou correções técnicas, decisões sobre armazenamento de dados, ajustes de estratégia comercial e orquestração de sistemas.

**Correções técnicas e dados**
Falhas no Crio e Credit Experience exigem melhor rastreabilidade e implementação de guardrails. A decisão sobre armazenamento de endereço de veículos foi pausada para validar necessidade operacional.

**Ajustes estratégicos e operacionais**
Equipe priorizou estabilidade da esteira de Aquisição com redução de aprovações. Decidiu-se utilizar tipos de resolução internos no orquestrador para gerenciar falhas em fluxos de formalização.

**Estrutura comercial e arquitetura**
Discussão definiu que a entidade comercial deve operar como uma aplicação completa. O time diferenciou o papel comercial de operações padrão para melhorar o mapeamento de responsabilidades.

## Detalhes

- **Bug de Correlação no Crio**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli discutiram uma falha onde um PR de política foi incorretamente correlacionado a outro evento. Eles identificaram a necessidade de capturar eventos de horário de alteração no Crio para melhorar a rastreabilidade e evitar problemas de associação indevida.
  - **Correção de Erro no Credit Experience**: Marcelo Rodrigues (Marcelinho) pontuou um problema de NullPointerException no código do Credit Experience, causado pela ausência de variáveis de saída obrigatórias. O grupo concordou que é necessário implementar guardrails para alertar sobre a falta desses dados essenciais nas políticas.
  - **Necessidade de Armazenamento do Endereço do Veículo**: Vinicius Rodrigues destacou uma exigência jurídica para armazenar o endereço completo do veículo, visando casos de risco e retomada. Houve um debate sobre onde armazenar essa informação, com sugestões de utilizar a plataforma Asset ou o registro de Pessoa (Person), avaliando as implicações semânticas de cada escolha.
  - **Dúvidas sobre a Validação do Endereço**: Renan Santos e Ronaldo Dias questionaram a necessidade e a veracidade da coleta desse endereço, argumentando que ele pode não ser validado ou confiável. O grupo discutiu se esse dado é realmente utilizado operacionalmente ou se está sendo solicitado sem uma utilidade prática clara.
  - **Definição de Estratégia para Endereço**: Tatiana Nogueira, Ronaldo Dias e o grupo debateram se o armazenamento em notas (observações) seria suficiente ou se exigiria uma estrutura em Asset. Decidiu-se pausar o refinamento técnico para validar a real necessidade do dado com os responsáveis da área, como Raquel Freitas, antes de prosseguir com mudanças arquiteturais.
  - **Discussão sobre Fontes Confiáveis de Dados**: Vinicius Rodrigues, Renan Santos e Renato Filippelli discutiram a premissa de armazenar apenas dados confiáveis em Asset. Avaliou-se se a inputação por um analista seria considerada uma fonte segura ou se seria necessário o uso de verificações externas, como birôs, para garantir a veracidade da informação.
  - **Perspectivas para Home Equity**: Ronaldo Dias alertou que a estratégia de dados verificados será mais desafiadora na frente de Home Equity, onde não há disponibilidade de birôs da mesma forma que no setor de Auto. O time optou por focar nas prioridades atuais de curto prazo, postergando essa discussão estrutural.
  - **Problemas de Recálculo em Transferência de Contrato**: Vinicius Rodrigues e Tatiana Nogueira relataram inconsistências nas taxas ao realizar transferências de contrato, onde o fluxo legado (BSP) pode gerar contratos incorretos. A equipe decidiu que Tatiana Nogueira investigará uma solução que será tratada em uma história separada.
  - **Ajustes na Renda Instável e BOP**: Ronaldo Dias e Tatiana Nogueira discutiram os impactos da funcionalidade de renda instável no BOP da esteira de Aquisição. Devido ao aumento no volume de novos leads, foi sugerida a necessidade de reduzir o percentual de aprovação atual de 35% para um valor menor, visando manter a estabilidade.
  - **Flexibilização da Plataforma Contrax**: Renato Filippelli informou que a plataforma Contrax está evoluindo para permitir que a Unidade de Negócios (BU) gerencie cancelamentos e regenerações de contratos. Foi pontuado que isso exigirá que o Pricing recalcule dados sempre que houver alterações nas solicitações dos clientes.
  - **Lógica de Orquestração de Tarefas**: Vinicius Rodrigues, Renan Santos e o grupo discutiram como acionar tarefas comerciais quando um fluxo de formalização falha. Eles decidiram utilizar tipos de resolução internos no orquestrador para determinar se uma tarefa comercial deve ser gerada, mantendo flexibilidade para futuros cenários como crédito.
  - **Mapeamento de Responsabilidades por Categoria**: Gustavo Bertolino e Renan Santos analisaram o vínculo entre motivos, categorias e etapas. O grupo identificou a necessidade de melhorar o mapeamento para que a responsabilidade pela resolução da tarefa seja clara, evitando depender apenas de campos ambíguos de motivo.
  - **Nomenclatura do Time Comercial**: Vinicius Rodrigues, Renan Santos e Marcelo Rodrigues (Marcelinho) debateram o nome da entidade comercial, considerando se "Sales" seria mais apropriado do que "Commercial". O foco foi evitar confusão com papéis de análise, já que o time comercial realiza um trabalho de fechamento e não de análise técnica.
  - **Diferenciação entre Comercial e Operações Assistidas**: Renato Filippelli e Marcelo Rodrigues (Marcelinho) questionaram a distinção entre a estrutura de atendimento comercial e a operação assistida (Backoffice). Foi esclarecido que o time Comercial possui treinamento específico em negociação, pitch e convencimento, o que o diferencia de um analista de operações padrão.
  - **Arquitetura da Entidade Comercial**: Kauan Takeda, Renato Filippelli e Marcelo Rodrigues (Marcelinho) discutiram como estruturar a entidade comercial, sugerindo que ela deveria funcionar como uma "application" de ponta a ponta, enquanto as análises seriam tarefas específicas dentro da esteira. O grupo concordou que este ponto arquitetural exige maior alinhamento futuro.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HPIUn01HzySFCg_vDPa4DxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

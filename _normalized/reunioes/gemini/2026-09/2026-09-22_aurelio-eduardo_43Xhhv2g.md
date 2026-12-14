---
title: Aurelio / Eduardo
date: 2026-09-22
datetime_madrid: "2026-09-22 14:35"
datetime_brt: "2026-09-22 09:35"
source: gemini-meet-notes
drive_id: 1-tOq2He8gfqImN57BZksbXL0fzzOtv9ZPpC43Xhhv2g
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Eduardo Maçan]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-22_aurelio-eduardo/gemini-43Xhhv2g.md
raw_id: reu-2026-09-22-aurelio-eduardo
---

# Aurelio / Eduardo

## Resumo

Reunião abordou arquitetura de Home Equity e reutilização de serviços e planejamento.

**Arquitetura Home Equity**
Discussão sobre o início da arquitetura e reutilização do serviço de Autos.

**Equipes e Legados**
Definição do modelo das unidades de negócio e descontinuação de componentes legados.

**Planejamento e Contratos**
Mapeamento da jornada básica de Home Equity e gestão de templates de contratos.

## Detalhes

- **Apresentação e Preparação de Materiais para a Reunião de Sexta-feira**: Eduardo Maçan propõe utilizar a transcrição da conversa anterior para solicitar a Cláudio a criação de slides básicos que respondam aos pontos levantados na reunião de sexta-feira. Aurelio Saraiva concorda com a estratégia e sugere apresentar uma página de resumo para servir de guia na discussão das perguntas.
  - **Discussão sobre o Início da Arquitetura de Home Equity e Desafios de Transbordo**: O público-alvo de Home Equity será definido por Rebeca. Eduardo Maçan relata que Ronaldo avalia a viabilidade de transbordo e reaproveitamento entre a esteira antiga e a nova, mas Aurelio Saraiva manifesta ceticismo quanto à movimentação devido à complexidade da máquina de estado do Journey, Camunda e Pipefy, ressaltando que as etapas anteriores seriam perdidas e exigiriam a reexecução de políticas e validações de documentos.
  - **Reaproveitamento da Arquitetura de Autos em Home Equity**: Aurelio Saraiva explica que a arquitetura de Autos utilizou o serviço centralizado \`AutoCT LAS\` conectado à plataforma para evitar a criação de regras isoladas. Existe a possibilidade de reutilizar o mesmo serviço em Home Equity após a renomeação, mantendo a diretriz de evitar a criação de novos serviços específicos para o produto.
  - **Estrutura Futura das Unidades de Negócio e Equipes de Desenvolvimento**: Eduardo Maçan questiona o modelo das unidades de negócio após a entrega da nova arquitetura. Aurelio Saraiva aponta que cada unidade manterá uma equipe pequena dedicada a testes de fluxo de trabalho no orquestrador e interfaces específicas de suporte operacional, sem atuar diretamente em componentes centrais da plataforma e dispensando a dependência de fábricas de software externas que carecem de contexto profundo sobre os produtos.
  - **Descontinuação de Componentes Legados e Alocação de Vistorias e Laudos**: Componentes legados como minutadores, contratitas, simuladores e carteiras serão reescritos no portal de operações e orquestrador (\`journey\`). Aurelio Saraiva propõe dividir as responsabilidades futuras entre as equipes, atribuindo a vistoria de veículos ao time de Autos e o laudo imobiliário ao time de Home, mantendo estruturas enxutas de três a quatro pessoas por unidade e núcleo técnico.
  - **Planejamento e Cronograma da Jornada Básica de Home Equity**: Renato Felipe realizou o mapeamento da estrutura do formulário de lead (\`lead form\`) de Home e identificou o ponto de transbordo para a nova esteira. A meta estipulada é dispor de uma jornada básica de Home Equity de ponta a ponta (abrangendo simulação, ATP, documentoscopia, biometria, Pix e dados de contrato) em duas semanas, funcionando como um rascunho inicial sem regras de negócio complexas para permitir avanço progressivo.
  - **Gestão de Templates de Contratos e Requisitos de Assinatura Digital**: Eduardo Maçan aponta a complexidade do minutador na personalização de contratos conforme exigências específicas de cartórios. Aurelio Saraiva esclarece que o roteamento utilizará dados como localização (por exemplo, São Paulo) e perfil de propriedade aplicados no \`BSP contract\`. Adicionalmente, Henrique analisa os fluxos de assinatura com certificados digitais em Home (que exigem emissão assistida e nível elevado de segurança), avaliando-se a reutilização da estrutura atual de contratos em virtude do esforço de refatoração e amarrações com a SCD (\`oxial\`).

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=M2QFxO4NMr8kLxR4s_KsDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

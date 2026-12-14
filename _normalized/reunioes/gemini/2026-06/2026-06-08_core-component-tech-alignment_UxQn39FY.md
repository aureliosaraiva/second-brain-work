---
title: core-component- tech alignment
date: 2026-06-08
datetime_madrid: "2026-06-08 14:41"
datetime_brt: "2026-06-08 09:41"
source: gemini-meet-notes
drive_id: 16EIujBfqpyTbzaT0p6_LOjgut43JRRhSKcrUxQn39FY
drive_url: "https://docs.google.com/document/d/16EIujBfqpyTbzaT0p6_LOjgut43JRRhSKcrUxQn39FY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renato.filippelli@creditas.com
language: null
guests: [Aurelio Saraiva, Marcelo Rodrigues (Marcelinho), Mateus Alcova, Renan Santos]
absent: [Renato Filippelli]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-08_core-component-tech-alignment/gemini-UxQn39FY.md
raw_id: reu-2026-06-08-core-component-tech-alignment
---

# core-component- tech alignment

## Resumo

Reunião de alinhamento técnico focada na reestruturação do frontend e priorização de melhorias de desempenho.

**Reestruturação frontend e documentação**
Iniciou-se a migração para fluxos dinâmicos no frontend visando testes AB facilitados. Ficou decidido centralizar a documentação dos fluxos entre BFF e frontend dentro do Figma para aumentar a clareza.

**Qualidade técnica e processos**
Implementou-se o uso de Husky para automatizar a padronização de commits e mitigar inconsistências. A cobertura de testes atingiu a marca de 80 por cento de conformidade.

**Priorização do projeto Hub**
Definiu-se priorizar o processamento do refluxo antes de novas funcionalidades. O foco imediato será a implementação da vistoria para gerar valor direto ao usuário final.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Reestruturação do Frontend e Fluxos Dinâmicos**: Mateus Alcova discute o início da reestruturação do fluxo no frontend, visando uma abordagem mais dinâmica que possa evoluir para o uso de ferramentas como FlagSmith. O planejamento foca na orientação de workflows baseada no campo "operation" da LAP. Marcelo Rodrigues (Marcelinho) concorda com a direção e destaca que essa estrutura facilitará a implementação de testes AB e a melhoria da experiência do usuário.
  - **Documentação de Fluxos entre BFF e Frontend**: Mateus Alcova aponta a falta de documentação para fluxos que ocorrem exclusivamente entre o BFF (Backend for Frontend) e o aplicativo, como os processos de tratamento de dados. Marcelo Rodrigues (Marcelinho) e Mateus Alcova alinham que essa documentação, incluindo diagramas de sequência, deve ser integrada ao Figma para garantir clareza sobre a navegação e a execução de tarefas, mesmo que o backend já seja explicativo por si só.
  - **Melhorias na Engenharia e Qualidade de Código**: Mateus Alcova relata que o crescimento do projeto e da equipe trouxe desafios na padronização do código, exemplificando que uma alteração recente afetou mais de 200 arquivos. Para mitigar problemas de formatação entre diferentes máquinas, Mateus Alcova propõe a implementação do Husky para automação de commits, eliminando a dependência de plugins locais. Mateus Alcova informa que cadastrou cinco tarefas para melhoria do projeto e que já alcançou a meta de 80% de cobertura de testes, que anteriormente estava desativada.
  - **Organização de Épicos e Refinamento de Projetos**: Mateus Alcova menciona ter associado as novas tarefas de melhoria técnica ao épico de evolução e reestruturação existente. Marcelo Rodrigues (Marcelinho) sugere uma segmentação mais precisa dos épicos, pois a mistura de tarefas técnicas com demandas de negócio tem dificultado a visibilidade sobre o progresso da evolução tecnológica. A equipe planeja revisar essa estruturação no refinamento com Renan.
  - **Atualização do Status do Projeto Hub**: Mateus Alcova fornece um panorama sobre o projeto "Hub", informando que o desenvolvimento está avançando conforme planejado e que algumas partes já foram integradas. Mateus Alcova indica que está aguardando colaboração de Vini e Mari Cabal para concluir tarefas pendentes e que atualizará Marcelo Rodrigues (Marcelinho) assim que houver novos avanços.
  - **Priorização do "Refluxo" e Evolução do Hub**: Marcelo Rodrigues (Marcelinho) propõe priorizar a melhoria do "refluxo" e a redução do tempo de processamento antes de implementar novas funcionalidades complexas no "Hub". Mateus Alcova concorda, destacando que o foco deve ser na funcionalidade de vistoria, que será a primeira a ser liberada, pois isso trará valor imediato ao reduzir os tempos de espera dos usuários.
  - **Protocolos de Teste e Documentação de Mock**: Mateus Alcova levanta a questão sobre a responsabilidade de documentar os procedimentos de teste para novos widgets e componentes. Marcelo Rodrigues (Marcelinho) concorda que deve haver um padrão, sugerindo que o responsável pelo desenvolvimento forneça um link do Figma e instruções de como utilizar mocks no ambiente de staging, como validar fotos 360 ou realizar processos de documentoscopia. Marcelo Rodrigues (Marcelinho) compromete-se a solicitar que Cláudio associe uma tarefa para formalizar esse processo de documentação de testes, a ser discutida no próximo refinamento.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=r5KSru6zyuQ-qTARWOckDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

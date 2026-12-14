---
title: Perfis de cliente Auto Equity - Definição de Engenharia
date: 2026-08-17
datetime_madrid: "2026-08-17 21:09"
datetime_brt: "2026-08-17 16:09"
source: gemini-meet-notes
drive_id: 1uBMOU60pjIsfYpo8xVhaoSzEOSOU6u6mu_BdnstNmbU
drive_url: "https://docs.google.com/document/d/1uBMOU60pjIsfYpo8xVhaoSzEOSOU6u6mu_BdnstNmbU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Marcelo Rodrigues (Marcelinho), Renan Santos, Renato Filippelli, Ronaldo Dias]
absent: [Tatiana Nogueira]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-17_perfis-de-cliente-auto-equity-definicao-de-engenharia/gemini-dnstNmbU.md
raw_id: reu-2026-08-17-perfis-de-cliente-auto-equity-definicao-de-engenharia
---

# Perfis de cliente Auto Equity - Definição de Engenharia

## Resumo

Discussão técnica sobre alinhamento operacional, fluxo de Integração Contínua e arquitetura de dados na plataforma.

**Otimização do fluxo CI**
Ajustes implementados na versão 1 garantem a integridade do código. Comandos específicos permitem correções automáticas via interface do GitHub.

**Estrutura da plataforma LAP**
Debates técnicos levaram à decisão de descartar tipos de operação rígidos na arquitetura. A equipe priorizará modelos flexíveis de armazenamento para evitar dependência excessiva de classificações.

## Detalhes

- **Verificação de agenda e fusos horários**: Renato Filippelli e Aurelio Saraiva alinham seus horários de trabalho entre o Brasil e a Espanha, discutindo a necessidade de adaptação até a reunião presencial agendada para o dia 5 de setembro.
  - **Dificuldades em revisão de código**: Renato Filippelli relata problemas na revisão de pull requests (PR) que exigem validação em ambiente de staging, observando que os testes integrados não estão sendo executados conforme o esperado.
  - **Ajustes no fluxo de Integração Contínua (CI)**: Aurelio Saraiva explica que foram adicionadas novas regras ao workflow de CI na versão 1 para todos os repositórios, garantindo que as correções automáticas do robô não invalidem regras de linting ou quebrem o código. O time é instruído a utilizar o comando "@i agent fix CI" nos comentários do GitHub para reexecutar as correções quando necessário.
  - **Definição de perfis de cliente**: Renan Santos apresenta uma proposta para definir perfis de cliente na plataforma da Creditas (LAP), visando categorizar as operações entre primeiro empréstimo, reestruturação e repetição, com o objetivo de atender a uma necessidade de negócio identificada na operação.
  - **Contexto das estruturas da LAP**: Renan Santos descreve a estrutura atual da LAP, que difere do sistema antigo, e sugere a criação de campos específicos para "tipo de operação" e "tipo de reestruturação" para suportar as necessidades de negócio.
  - **Crítica à estrutura de operações**: Aurelio Saraiva questiona a proposta, argumentando que o campo de tipo de operação deveria estar ligado a questões técnicas de orquestração e não necessariamente a perfis de negócio, que podem mudar conforme a política da empresa.
  - **Discussão sobre reaproveitamento de dados**: Renan Santos e Aurelio Saraiva concordam que funcionalidades como o reaproveitamento de documentos ou dados de clientes não devem depender de uma classificação de perfil, mas sim serem desenhadas como recursos padrão da esteira de operação.
  - **Nova proposta de classificação**: Renan Santos propõe descartar as opções anteriores e utilizar uma estrutura de etiquetas (tags) na LAP para classificar os tipos de repetição, evitando alterar o orquestrador e as políticas a cada nova mudança de perfil de negócio.
  - **Necessidades do time de crédito e comercial**: Renan Santos esclarece que, do ponto de vista de crédito e comercial, a diferenciação entre perfis (como cliente antigo ou novo) é necessária para decidir comunicações e fluxos de aprovação, embora a política de crédito devesse idealmente buscar essas informações na fonte.
  - **Decisões baseadas em políticas**: Aurelio Saraiva reforça que as políticas de crédito devem utilizar seus próprios condutores (drivers) para obter dados sobre o cliente, em vez de depender de marcadores na LAP, que podem se tornar obsoletos ou confusos.
  - **Riscos operacionais do uso de tags**: Marcelo Rodrigues (Marcelinho), Renan Santos e Aurelio Saraiva discutem o risco de criar uma "nuvem de palavras" ou um excesso de tags não gerenciadas, o que poderia prejudicar a legibilidade da interface para a equipe de operação.
  - **Encerramento da discussão**: O grupo descarta a inclusão dessas informações como tipos de operação rígidos e concorda em explorar a utilização de tags ou outra estrutura flexível de armazenamento, com o compromisso de revisar o tema em uma conversa futura.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Ymm-UMv8NChYIBOhjI8XDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

---
title: "[Contracts] - Refinamento (Discovery, Pre-refin, PRD, refin)"
date: 2026-08-27
datetime_madrid: "2026-08-27 20:06"
datetime_brt: "2026-08-27 15:06"
source: gemini-meet-notes
drive_id: 1XUYynmrJYaRqwk9wmNnpbXgeyy0AhGnmVnDHPBDfrSg
drive_url: null
owner: guilherme.malinski@creditas.com
language: null
guests: [Core Components Contracts, Guilherme Malinski]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-27_contracts-refinamento-discovery-pre-refin-prd-refin/gemini-HPBDfrSg.md
raw_id: reu-2026-08-27-contracts-refinamento-discovery-pre-refin-prd-refin
---

# [Contracts] - Refinamento (Discovery, Pre-refin, PRD, refin)

## Resumo

Reunião de alinhamento técnico cobriu migração de sistemas, gestão de contratos e estratégias de infraestrutura em nuvem.

**Migração para Kafka**
Decidiu-se pela migração de filas SQS e SNS para Kafka com uso de flags para controle de consumo. A retenção de 4 dias permite reversão segura das operações.

**Gestão de Contratos**
Equipe manteve o nome BSP Contracts para evitar conflitos legados após análise. Nova estrutura de tópicos e repositórios será implementada conforme planejamento estratégico.

**Assinatura e Performance**
Investigação sobre falhas de performance identificou exaustão de conexões no sistema. Implementou-se redirecionamento robusto de usuários via endpoints GET para garantir fluxo correto.

## Detalhes

- **Problemas na Criação de Contratos em Auto Equity**: Natan Rodrigues De Oliveira relatou a Maicon Barbosa Fiuza e Renata Dias Batista que a criação de contratos na jornada de auto equity no ambiente de stage travava na tela de carregamento do front-end, exigindo a criação manual via Postman. Renata Dias Batista explicou sobre as versões dos steps de assinatura (como a versão 15) e a ordenação de documentos, e Natan Rodrigues De Oliveira decidiu cancelar o teste atual para gerar um novo contrato adequado para validação.
  - **Plano de Migração e Estratégia de Filas para Kafka**: Maicon Barbosa Fiuza apresentou o plano de migração sob a opção B, discutindo com Henrique Luiz Sousa e Renato Filippelli a migração das filas de SQS e SNS para o Kafka com listeners ativos. Henrique Luiz Sousa levantou dúvidas sobre idempotência e retenção, ao que Natan Rodrigues De Oliveira esclareceu que o padrão de retenção de quatro dias permite reverter a operação com segurança se necessário.
  - **Estratégia de Feature Flags com Flagsmith**: Henrique Luiz Sousa sugeriu o uso de feature flags via Flagsmith para controlar a virada de consumo para o Kafka, detalhando que a ferramenta já possui ambiente configurado em stage. Maicon Barbosa Fiuza e Henrique Luiz Sousa alinharam que a virada em produção ocorrerá ativando a flag, com possibilidade de rollback imediato em caso de problemas.
  - **Provisionamento de Infraestrutura via Cliditas e Terraform**: Maicon Barbosa Fiuza solicitou esclarecimentos sobre a infraestrutura AWS, ao que Renato Filippelli explicou que o processo utiliza o comando \`cliditas init\` com Terraform documentado no repositório. Renato Filippelli ficou pendente de confirmar com Zanon ou Aurélio se novas aplicações em produção exigem aprovação adicional.
  - **Migração de Repositórios no GitHub e Preservação de Histórico**: Henrique Luiz Sousa, Renato Filippelli e Natan Rodrigues De Oliveira discutiram a migração de repositórios para a organização fintec preservando o histórico de commits. Embora Henrique Luiz Sousa tenha identificado a função de transferência de propriedade no GitHub, constatou-se que os membros não possuem permissão de administrador na SCD, ficando acordado que consultariam o time de Foundation para definir a melhor abordagem sem perder dados ou prejudicar deploys emergenciais.
  - **Manutenção do Nome BSP Contracts e Alinhamento com Aurélio**: Maicon Barbosa Fiuza e Henrique Luiz Sousa debateram se deveriam remover o prefixo BSP dos repositórios e eventos do Kafka para evitar dívida técnica. Após investigarem serviços legados na organização fintec, decidiram manter o nome BSP Contracts para evitar conflitos imprevistos, planejando validar o tema e a necessidade de alteração diretamente com Aurélio.
  - **Proposta de Experiência de Assinatura sem Token via ClickSign**: Renata Dias Batista e Guilherme Malinski apresentaram opções alternativas de assinatura na ClickSign para remover a obrigatoriedade de tokens via SMS e permitir assinaturas diretas em tela (estilo DocuSign) para melhorar a experiência do usuário. Guilherme Malinski assumiu a responsabilidade de contatar Iana para verificar eventuais bugs da ClickSign no envio de SMS em lote e confirmar se há custos adicionais associados à mudança.
  - **Análise de Segurança e Mitigação de Riscos na Assinatura Digital**: Henrique Luiz Sousa e Guilherme Malinski discutiram os riscos de fraude associados à remoção do token SMS, especialmente para garantidores que recebem links e tokens por e-mail. Guilherme Malinski comprometeu-se a validar com Vitinho se a alteração afeta a segurança ou a aprovação de conformidade antes de liberar a nova experiência na jornada.
  - **Investigação de Falhas de Performance e Exaustão de Conexões no SGM**: Natan Rodrigues De Oliveira explicou a Henrique Luiz Sousa e Erika Miwa Takahama que a queda recente de performance foi causada pela exaustão de pools de conexões no SGM combinada com a falta de tratamento para erros 500 e 503, o que comprometia a experiência do usuário.
  - **Melhorias no Controle de Redirecionamento de Usuários em Benefícios**: Natan Rodrigues De Oliveira detalhou que implementou um mecanismo de redirecionamento mais robusto utilizando endpoints GET para verificar o estado da proposta do usuário (resumo, assinatura ou acompanhamento de benefícios). O teste realizado por Natan Rodrigues De Oliveira em stage e produção confirmou que o fluxo direciona corretamente os participantes sem depender exclusivamente do componente de front-end.
  - **Diretrizes Finais sobre Renomeação de Repositórios e Eventos Kafka**: Renato Filippelli encerrou a reunião informando que, após alinhar com Aurélio, concluiu que é viável e recomendável proceder com a renomeação tanto dos repositórios quanto dos eventos do Kafka conforme o planejamento estratégico estabelecido pelo time.
  - **Estratégia de Migração de Consumidores de Eventos e Novas Aplicações**: A discussão aborda a necessidade de garantir os consumidores de eventos, com Renato Filippelli sugerindo a publicação de dois eventos por hora até transitar todos os consumers, definindo o modelo anterior como sunset e movendo-o do código como uma estratégia de médio e longo prazo. Em relação a novas aplicações, Renato Filippelli explica que existe um processo obrigatório que requer a abertura de um ticket explicando a motivação, seguindo a solicitação de A Oreg para não burlar o rito. Renato Filippelli menciona que a ferramenta Cloud executa noventa por cento do processo, restando à equipe revisar o resultado, o que demanda mais esforço de Maicon Barbosa Fiuza, mas atende à sugestão proposta por Henrique Luiz Sousa.
  - **Definição de Nome, Arquitetura e Estrutura de Tópicos para a Plataforma de Contratos**: Os participantes debatem a nomenclatura da nova aplicação, com Renato Filippelli sugerindo "Contracts Platform" e Henrique Luiz Sousa propondo "Contracts management" ou a sigla "CGM", concordando que dar nomes às coisas é a tarefa mais difícil. Renato Filippelli aponta que Aurélio disponibilizou no Developer Hub a visão arquitetural versus domínio Creditas, onde Maicon Barbosa Fiuza observa que a equipe ficou com o domínio de suporte, enquanto Renato Filippelli indica a existência de três camadas para extrair insights de nomenclatura. O escopo do trabalho é ampliado para além de renomear filas e mensagens, passando a incluir a renomeação de tópicos e a criação de uma nova árvore estrutural. Para isso, Maicon Barbosa Fiuza encarrega-se de criar uma história dedicada à parte do Kafka e realizar um levantamento completo de tudo o que precisa ser estruturado.
  - **Atualizações sobre Assinaturas e Encerramentos**: Guilherme Malinski comunica que está verificando o andamento relativo à assinatura e que enviará as atualizações no canal correspondente. Renata Dias Batista confirma o entendimento com uma resposta afirmativa, seguida pelas despedidas de Maicon Barbosa Fiuza.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=OvHeb4Ckbzni4HdfrC-FDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

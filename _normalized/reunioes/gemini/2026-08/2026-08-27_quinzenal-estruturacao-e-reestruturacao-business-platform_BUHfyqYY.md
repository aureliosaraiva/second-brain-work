---
title: Quinzenal Estruturação e Reestruturação <> Business Platform
date: 2026-08-27
datetime_madrid: "2026-08-27 21:00"
datetime_brt: "2026-08-27 16:00"
source: gemini-meet-notes
drive_id: 1Rp00jpryWPCx-3e7PII2QzN-bcV5QA1D7yUBUHfyqYY
drive_url: "https://docs.google.com/document/d/1Rp00jpryWPCx-3e7PII2QzN-bcV5QA1D7yUBUHfyqYY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Eduardo Costa, Jovana Caetano, Marcelo Lucio Onofre Nogueira, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira]
absent: [Aurelio Saraiva, Leonardo Sciola]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-27_quinzenal-estruturacao-e-reestruturacao-business-platform/gemini-BUHfyqYY.md
raw_id: reu-2026-08-27-quinzenal-estruturacao-e-reestruturacao-business-platform
---

# Quinzenal Estruturação e Reestruturação <> Business Platform

## Resumo

Reunião de alinhamento sobre reestruturação contratual e integração técnica com definição de responsabilidades entre squads.

**Alinhamento sobre reestruturação**
Discussão focou na sinergia entre squads sobre a reestruturação e a revisão de dados de débitos. Ficou decidido que a equipe de reestruturação assumirá os ajustes necessários nas quatro minutas contratuais.

**Regras de cálculo e política**
Debate sobre a localização das regras para cálculo de tag e tarifa de cadastro. Identificou-se divergência sobre se a lógica pertence ao time de pricing ou à política de crédito.

**Configuração de contratos dinâmicos**
Análise sobre a inclusão de campos dinâmicos e metadados nos templates de contrato. Preocupação manifestada quanto à sobrecarga da engenharia na adaptação descentralizada de minutas para formato HTML.

## Detalhes

- **Alinhamento de Demandas e Restruturação**: Tatiana Nogueira iniciou comentando sobre um material em preparação para um checkpoint com Gabi e Nalu, levantando se havia sinergia entre as squads quanto a tópicos de reestruturação. Renan Santos apontou que a equipe está lidando com a tela de revisão de dados de débitos, uma entrega originalmente atribuída ao time de reestruturação que foi agrupada com a squad atual. Além disso, Renan Santos mencionou um aviso enviado por Gu sobre a necessidade de o template de contratos ser subido com a tag ativada.
  - **Responsabilidade sobre Minutas de Contrato e Unidade de Negócio**: Tatiana Nogueira explicou que direcionou para a equipe de reestruturação (NR) os ajustes necessários nas quatro minutas — mãe, filhote, aditivo e cartões — para incluir a informação de tag. Renan Santos e Ronaldo Dias discutiram sobre quem deve subir o template do contrato, pontuando que, na nova esteira, enquanto não há uma Unidade de Negócio (BU) dedicada para esse papel, a responsabilidade recae sobre a equipe de componentes ou sobre a squad interessada, como no caso da reestruturação. Ronaldo Dias esclareceu que a área jurídica ou de negócios especifica o contrato, enquanto a engenharia o transforma em HTML com variáveis para subida no sistema.
  - **Regras para o Cálculo de Tag e Tarifa de Cadastro**: Tatiana Nogueira levantou dúvidas sobre onde devem residir as regras de cálculo da tag e da Tarifa de Cadastro (TC), detalhando cenários onde os valores vêm preenchidos ou zerados, como no caso de um top-up inferior a 90 dias, onde tanto a TC quanto a tag ficam zeradas. Ronaldo Dias sugeriu inicialmente que a lógica deveria ficar em Pricing, pois o serviço calcula os valores e os cenários de zeragem. Renan Santos argumentou que a zeragem condicional por prazo é uma regra de política de crédito que deve ser repassada como parâmetro, e não calculada diretamente por Pricing sem diretrizes, concordando que o ideal é que a política de crédito retorne esses parâmetros para o consumo posterior.
  - **Configuração de Variáveis, Metadados e Erros em Produção de Contratos**: Renan Santos questionou o processo de inclusão de novos campos dinâmicos nas minutas de contrato. Ronaldo Dias explicou que, dependendo da origem do dado, como tags vindas de Pricing, o processo é automatizado por contratos, mas também é possível enviar variáveis por parâmetro na requisição do contrato de forma transparente. Ronaldo Dias detalhou que, ao criar um template, envia-se um arquivo HTML junto com um objeto de metadados contendo as variáveis de entrada, o que dispensa alterações de código. Para ilustrar a importância da configuração correta, Ronaldo Dias relatou um erro anterior da equipe de Benefícios em produção, onde esqueceram de atualizar o mapeamento de metadados, resultando em dados vazios nos contratos. Por fim, Renan Santos expressou preocupação sobre a sobrecarga de a engenharia ter que adaptar minutas para HTML de forma descentralizada.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=scC8K9MTgiTokGngiCJNDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

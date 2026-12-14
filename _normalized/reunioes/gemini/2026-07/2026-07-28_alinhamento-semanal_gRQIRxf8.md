---
title: Alinhamento Semanal
date: 2026-07-28
datetime_madrid: "2026-07-28 16:07"
datetime_brt: "2026-07-28 11:07"
source: gemini-meet-notes
drive_id: 1P3mGKU6JundGgpYjV9GMJUYvmZzsXajTLXigRQIRxf8
drive_url: "https://docs.google.com/document/d/1P3mGKU6JundGgpYjV9GMJUYvmZzsXajTLXigRQIRxf8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: ana.lucia@creditas.com
language: null
guests: [Ana Lucia, Eduardo Costa, Rodrigo Silva De Carvalho]
absent: [Aurelio Saraiva, Leandro Zacarias]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-28_alinhamento-semanal/gemini-gRQIRxf8.md
raw_id: reu-2026-07-28-alinhamento-semanal
---

# Alinhamento Semanal

## Resumo

A reunião abordou a gestão de contratos e ciclos de mérito, definindo padrões técnicos para estabilidade operacional.

**Negociações e ciclo salarial**
As negociações contratuais enfrentam resistência quanto aos Acordos de Nível de Serviço, enquanto o ciclo de mérito prioriza o desempenho consolidado. Processos de renovação contratual carecem de melhor alinhamento entre as áreas.

**Padronização de processos técnicos**
A adoção do padrão de esteira de integração e entrega contínuas foi definida para estabilizar o ambiente de testes. As estruturas atuais das equipes permanecem inalteradas visando reduzir a sobrecarga operacional.

**Governança e maturidade organizacional**
Reformulações na gestão de incidentes e maior rigor na governança são essenciais para mitigar riscos operacionais. Existe a necessidade de clareza nas responsabilidades técnicas e na maturidade estratégica da gestão de produtos.

## Detalhes

- **Renegociação de Contrato (TransUnion)**: Ana Lucia informou que a negociação com a TransUnion estende-se por 435 dias, com uma pressão para assinatura até a próxima sexta-feira. O ponto crítico reside na resistência da TransUnion em aceitar responsabilidades sobre o SLA de disponibilidade, o que representa um risco elevado para a empresa. Ana Lucia planeja uma última tentativa de negociação envolvendo o time jurídico.
  - **Fluxo de Compras e Aprovações**: Rodrigo Silva De Carvalho manifestou confusão sobre o fluxo de renovação de contratos, acreditando que o processo atual servia apenas para apontamento de dados mínimos, enquanto Ana Lucia esclareceu que é necessário alinhamento direto com o time de compras para aprovação. Foi pontuado que historicamente o time de compras enfrenta desafios de inexperiência, o que impacta a gestão de contratos na Creditas.
  - **Comitê de Mérito e Promoções**: Ana Lucia comunicou que, devido ao ciclo de mérito de agosto, as lideranças devem preparar uma lista de prioridades e defesas estruturadas até a próxima sexta-feira. A estratégia envolve avaliar a posição dos colaboradores nas faixas salariais atuais, priorizando ajustes para quem apresenta entregas sólidas, independentemente de estarem ou não categorizados como destaque.
  - **Acesso a Ranges Salariais**: Rodrigo Silva De Carvalho discutiu a necessidade de acesso aos \*ranges\* salariais das estruturas hierárquicas abaixo deles para realizar a calibração correta. Ana Lucia confirmou que esses dados são agnósticos à tribo ou time e instruiu a pessoa a solicitar essas informações diretamente para Priscila.
  - **Processo de Desligamentos**: Eduardo Costa questionou se os desligamentos seriam tratados na mesma agenda de méritos e promoções, ao que Ana Lucia esclareceu que não há correlação, pois os desligamentos ocorrem ao longo do ano baseados em conversas contínuas de performance com a área de People.
  - **Status da Migração Pro Admin**: Rodrigo Silva De Carvalho detalhou que, após a migração de quatro contratos iniciais, o próximo passo é migrar clusters mais complexos, como contratos reestruturados ou com PMT variável. O objetivo é realizar o acompanhamento dos repasses e verificar o comportamento em ambiente de produção.
  - **Padronização de Ambiente de Testes**: Ana Lucia e Eduardo Costa abordaram a dificuldade de manter ambientes de teste estáveis, com constantes sobreposições entre os times. Foi decidido adotar o padrão de esteira CI/CD definido por Aurélio, com prazo de migração até 1º de setembro, visando utilizar o ambiente de \*preview\* para minimizar impactos em \*staging\*.
  - **Agentes de IA na Qualidade**: Eduardo Costa destacou o teste de agentes de IA que realizam varreduras nos projetos, identificando melhorias e abrindo \*pull requests\* automaticamente. Ana Lucia enfatizou que essa iniciativa precisa de coordenação para alinhar o trabalho de suporte, sustentação e ferramentas de engenharia, evitando soluções isoladas.
  - **Visibilidade das Frentes de Engenharia**: Rodrigo Silva De Carvalho expressou a necessidade de maior visibilidade institucional sobre o que cada frente de engenharia está construindo para evitar redundâncias e alinhar esforços. Ana Lucia reconheceu a falta de um processo formal e informou que está em conversas com Igor e Fabrícia para criar uma governança mais clara.
  - **Estrutura de Equipes e Sustentação**: Ana Lucia afirmou que a estrutura atual dos times será mantida até o final do ano devido à alta carga de chamados (KLO) em áreas como Collections, o que torna arriscado aglutinar equipes no momento. A meta é baixar a carga operacional antes de reconsiderar novos formatos de estruturação.
  - **Cultura de Experimentação e Estabilidade**: O grupo debateu o equilíbrio necessário entre a agilidade de startup e a maturidade operacional. Rodrigo Silva De Carvalho argumentou que a premissa de "experimentar e errar rápido" tem sido utilizada como justificativa para desorganização, resultando em incidentes como a indisponibilidade do Consignado. Ana Lucia concordou que é preciso estabelecer processos de governança mínimos para evitar riscos evitáveis.
  - **Gestão de Incidentes e Post-Mortem**: O time identificou falhas no processo de \*post-mortem\*, que atualmente funciona como um relato superficial sem definição clara de causas raízes ou ações corretivas. Ana Lucia, Fabrícia, Leandro e Rodrigo Silva De Carvalho planejam colaborar para reformular a gestão de incidentes, escalonamento de fornecedores e o acompanhamento real das ações definidas.
  - **Protagonismo de Engenharia e Produto**: Foi discutida a natureza da atuação da engenharia na Creditas, que historicamente assume papéis de definição de produto que superam a atuação formal da área de produto. Embora reconheçam que esse modelo de engenharia participativa seja uma característica da empresa, Eduardo Costa e Rodrigo Silva De Carvalho apontaram que, em áreas mais críticas, a ausência de uma área de produto com maturidade estratégica prejudica o negócio.
  - **Gestão e suporte ao desenvolvimento de Malu**: Ana Lucia comenta que Malu por vezes assume responsabilidades que extrapolam o escopo de engenharia, como a resolução de demandas paralelas, sendo necessário realizar uma filtragem de tais solicitações. Ana Lucia destaca que, embora Malu seja organizada e resolutiva, há preocupação com a possível sobrecarga de trabalho e com a eficácia do suporte ao desenvolvimento profissional de Malu, visto que a estrutura atual exige que Malu reporte a Carol (responsável por produto e design), Massuk e Ana Lucia simultaneamente.
  - **Senioridade de Malu**: Eduardo Costa confirma que Malu ocupa um cargo de nível "plena", reconhecendo que essa posição envolve um volume significativo de responsabilidades.
  - **Compartilhamento de dados com Eduardo Costa**: Ana Lucia instrui Rodrigo Silva De Carvalho a compartilhar uma planilha com Eduardo Costa, com o objetivo de que Eduardo Costa possa contribuir com uma análise ou viés adicional sobre as informações contidas no documento.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Sg5iRL9Nv2JKo_yQLBc4DxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

---
title: Alinhamento Core Components l Novo Auto Equity
date: 2026-05-22
datetime_madrid: "2026-05-22 20:46"
datetime_brt: "2026-05-22 15:46"
source: gemini-meet-notes
drive_id: 1fiFOlFHAdRt_fxcm5IzeFDNhIonNbchpuLUMFv9SZB0
drive_url: "https://docs.google.com/document/d/1fiFOlFHAdRt_fxcm5IzeFDNhIonNbchpuLUMFv9SZB0/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, André Paz, Aurelio Saraiva, Daniel Gonçalves, Eduardo Maçan, Erika Miwa Takahama, Flávio Costa Schechter, Gabriela Marques, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Leonardo Sciola, Lucas Souza, Maria Moreira, Miriam Komatsu, Rafaela Grochewski, Raul Sobota, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Tulio Coelho Lemos Freitas, Vitor Ribeiro]
absent: [Andre Da Silva Cardoso, Eduardo Costa, Marcelo Rodrigues (Marcelinho), Renan Santos]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-22_alinhamento-core-components-l-novo-auto-equity/gemini-MFv9SZB0.md
raw_id: reu-2026-05-22-alinhamento-core-components-l-novo-auto-equity
---

# Alinhamento Core Components l Novo Auto Equity

## Resumo

Reunião de planejamento alinhou estratégias para Q2 e Q3 com foco em arquitetura e autoatendimento.

**Metas Q2 e Q3**
A equipe definiu a expansão para novos perfis e a necessidade de melhorias na arquitetura. Foi estabelecida a divisão de escopo para a implementação de débitos e garantidores.

**Hub e Automação**
O grupo priorizou o autoatendimento na Hub para tratar o refluxo de clientes. Foi decidido utilizar fluxos antigos como contingência caso a nova esteira não processe a demanda.

**Edição de Dados**
A estratégia de edição de dados no portal foca na componentização para evitar duplicação de esforço. Decidiu-se priorizar o desenvolvimento de funcionalidades de autoatendimento para reduzir custos operacionais.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Estudo sobre performance do Flex**: Vitor Ribeiro planeja uma reunião com Tatiana Nogueira para apresentar um estudo realizado por Bruna sobre o "Flex" (residência). O objetivo é fornecer contexto sobre o desempenho atual, os fatores que impedem a performance e os próximos passos para a expansão do produto.
  - **Adiamento da pauta de Backoffice**: A discussão sobre a utilização de agentes no backoffice foi adiada para a próxima semana, pois Miriam Komatsu está em deslocamento e não pode apresentar os pontos de frente que estão sendo tratados pela equipe no momento.
  - **Objetivos de Q2 e Mapeamento de Dependências**: Tatiana Nogueira reforçou o objetivo de Q2 para a entrada de novos perfis (clientes que precisam de vistoria, comprovação de renda e residência) e líderes de "Top". A discussão focou em mapear as dependências internas e externas necessárias para Q3, enfatizando a necessidade de melhorias na arquitetura atual.
  - **Meta de CCB Mãe**: Até o final de Q2, todos os líderes de "Top" devem nascer com "CCB Mãe", uma meta que abrange também o time de cartões. Tatiana Nogueira esclareceu que o time de contratos (GUI) precisará realizar ajustes em BSP Contracts para absorver esses novos perfis.
  - **Divisão de responsabilidades para Q3**: Tatiana Nogueira definiu a divisão de escopo para os novos perfis de Q3: o time de Lucas Souza ficará responsável pela parte de "débitos" utilizando a nova arquitetura, enquanto a equipe de Tatiana Nogueira cuidará da parte de "garantidor".
  - **Entrega e refinamento da Hub**: O time está discutindo a entrega da Hub, que tem como objetivo tratar o "refluxo" via autoatendimento. Lucas Souza e Tatiana Nogueira alinharam que, se o refluxo não puder ser tratado na nova esteira, o sistema direcionará o cliente para o fluxo antigo. Lucas Souza informou que será necessário alinhar com o time de orquestração os status de retorno para permitir esse direcionamento.
  - **Cronograma de entrega da Hub**: Não há uma data definida para a entrega da Hub, pois o time está na fase de refinamento técnico após a proposta de Raul Sobota. Tatiana Nogueira espera ter uma estimativa de prazo para a próxima semana.
  - **Política e desenvolvimento para perfis "Top"**: A equipe discutiu a necessidade de alinhar a política para perfis "Top" e o desenvolvimento de drivers junto à Transunion. Gustavo De Paschoa Nolasco De Castro informou que a fila de drivers na Transunion está extensa, mas a entrega é esperada para o final da próxima semana.
  - **Reaproveitamento de dados para "Top"**: Tatiana Nogueira e Ronaldo Dias confirmaram que, para os perfis "Top", a maioria dos documentos e dados de crédito já existentes pode ser reaproveitada, não sendo necessário refazer vistorias ou comprovações de renda, com exceção da biometria. Ronaldo Dias destacou que o orquestrador possui um workflow específico para "Top" com menos caminhos.
  - **Discrepâncias no motor de AC**: Ronaldo Dias e Gustavo De Paschoa Nolasco De Castro analisaram casos em que leads foram aprovados na esteira nova, mas reprovados na antiga. O problema parece estar relacionado à gravação de dados na LAP (diferenças entre V0 e V1) e possíveis valores "hardcoded", que necessitam de investigação técnica.
  - **Requisitos para CCB Mãe e pendências técnicas**: Henrique Luiz Sousa deve fornecer a lista de campos necessários para o CCB Mãe para que o time possa implementar as mudanças. Existe uma pendência aberta no GitHub referente a um tópico sobre "debitor" envolvendo Edu e Aurélio, que Ronaldo Dias se comprometeu a resolver na segunda-feira.
  - **Proposta para edição de dados no Portal de Operações**: Erika Miwa Takahama apresentou uma proposta para permitir a edição de dados pelo Portal de Operações utilizando uma interface tipo "drawer", acessível a partir do resumo da proposta ou de outras abas. O objetivo é padronizar a experiência de edição.
  - **Necessidade de histórico e auditoria**: Flávio Costa Schechter e Tatiana Nogueira discutiram a importância de manter um registro de alterações (auditoria) quando dados são editados. Ronaldo Dias explicou que, embora a LAP tenha versionamento, não há um histórico granulado de alterações, sendo necessária uma evolução na forma como o sistema registra essas mudanças.
  - **Implementação da funcionalidade de edição**: Ronaldo Dias sugeriu componentizar o editor de dados para que a mesma solução possa ser utilizada tanto no visualizador de LAP quanto no resumo da proposta, evitando trabalho duplicado. O grupo discutiu priorizar a funcionalidade no visualizador de LAP inicialmente, dada a complexidade de implementação.
  - **Autoatendimento como alternativa**: Lucas Souza sugeriu que, em vez de focar apenas na edição pelo backoffice, a equipe deveria viabilizar uma alternativa de autoatendimento na Hub para que o próprio cliente possa editar seus dados. Tatiana Nogueira concordou com a estratégia de priorizar essa facilidade para o cliente, reduzindo o esforço operacional.
  - **Próximos passos e fechamento**: Tatiana Nogueira, Érika Miwa Takahama e o restante do grupo manterão a discussão sobre a evolução do histórico, notas e edição de dados para uma próxima reunião. Miriam Komatsu permanece com o tema da transição das telas de oferta e resumo sob estruturação.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TbbG8Cui8sWHy_y37vxPDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

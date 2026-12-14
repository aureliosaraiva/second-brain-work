---
title: Refinamento do SDK da CERTA
date: 2026-03-18
datetime_madrid: "2026-03-18 18:39"
datetime_brt: "2026-03-18 14:39"
source: gemini-meet-notes
drive_id: 1gqqj-L4MYqMJfxJRGfhJ3tx8qERrobb3L7H3_Gee9NI
drive_url: null
owner: guilherme.malinski@creditas.com
language: null
guests: [Financial Risk - Trust Squad, Guilherme Malinski]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-18_refinamento-do-sdk-da-certa/gemini-3_Gee9NI.md
raw_id: reu-2026-03-18-refinamento-do-sdk-da-certa
---

# Refinamento do SDK da CERTA

## Resumo

A iniciativa Verify para o Q2 focou na nova arquitetura autoecity para validação de comprovantes via Serasa, priorizando a definição de épicos e customização de telas.

**Arquitetura e Escopo Verify Q2**
A iniciativa Verify para o Q2 prioriza a nova arquitetura autoecity focada na validação de comprovantes de renda e residência via Serasa. Foi definida a necessidade de entender os limites de customização do SDK da Serasa para iniciar o trabalho de design.

**Customização e Fluxo Serasa**
Foi confirmado que o SDK da Serasa é flexível, permitindo a equipe desenvolver todas as telas do fluxo de captura, exceto a fase de captura em si. A equipe discutiu um fluxo unificado para captura de documentos de renda e residência, com telas separadas no backend, mas uma jornada flexível de upload/captura para o cliente.

**Componentização e Próximos Passos de Design**
O sistema de ingestão foi arquitetado para suportar múltiplas capturas, sugerindo encapsular as diferenças entre os SDKs em um único componente. Foi acordado que o documento de customização da Serasa será compartilhado para que o design das telas possa ser iniciado, preparando o time para definir os spikes.

## Detalhes

- **Iniciativa Verify para Q2 e Nova Arquitetura de Autoecity**: Guilherme Malinski iniciou a reunião destacando a iniciativa "Verify" como uma prioridade para o Q2, especificamente focada na segunda versão da nova arquitetura de autoecity. Esta arquitetura lidará com a validação de comprovantes de renda e residência, utilizando a Serasa para esses documentos, embora a Serasa também valide outros documentos, como certidão de nascimento. O objetivo principal é definir os épicos necessários, e é fundamental entender os limites de customização de tela da Serasa, o que será crucial para o trabalho de design da Érica.
  - **Experiência do SDK da Serasa e Customização da Serasa**: A equipe está aprofundando o conhecimento na experiência do SDK (Software Development Kit) da Serasa para entender as limitações de customização, que inicialmente eram muito restritas (botões, cores, fontes). Luiz Morais mencionou que a Serasa permite a criação de telas e a manipulação de mais elementos, mas a fase de captura permanece restrita. A pesquisa sobre até onde a customização é possível será passada para a Érica para que ela possa desenhar as telas, preparando o time para definir as \*spikes\* nas próximas semanas.
  - **Diferença de Fluxo entre Serasa e Serasa**: Gustavo Akira Uekita explicou a diferença na abordagem dos fornecedores, observando que o fluxo atual usa a Serasa e seus SDKs para gerenciar o processo, como a escolha de documentos. Por outro lado, a Serasa fornece apenas a captura, forçando a equipe a desenvolver todas as telas do fluxo, como a seleção do documento e a gestão dos lados (frente e verso). No fluxo da Serasa, os clientes só conseguem enviar documentos abertos se forem documentos digitais, como a CNH digital.
  - **Captura de Documentos de Renda/Residência e Frente/Verso**: Erika Miwa Takahama questionou se a Serasa aceita o envio de documentos abertos ou apenas frente e verso. Embora documentos de identidade aceitem frente e verso, Guilherme Malinski esclareceu que, para documentos de renda e residência, a Serasa é mais flexível e a equipe pode escolher se o cliente faz o \*upload\* de um arquivo ou uma captura na hora. Essa flexibilidade permite perguntar ao cliente qual opção eles preferem para enviar o comprovante.
  - **Fluxo Linear e Unificado para Captura de Renda e Residência**: Gustavo Akira Uekita confirmou que a Serasa permite compartilhar \*prints\* das telas e opções de mudança (textos e fontes), facilitando a identificação do que pode ser modificado. Para o envio de renda e residência, Guilherme Malinski sugeriu que seria necessário ter duas telas separadas, uma para renda e outra para residência, a fim de tabular corretamente no \*backend\*. A equipe discutiu a possibilidade de usar uma única tela de introdução e instruções para ambos os documentos, já que o processo de tirar foto ou fazer \*upload\* é semelhante, buscando uma jornada unificada e flexível.
  - **Implementação de Múltiplas Capturas e Customização de Experiência**: Rudolfo Borges Oliveira afirmou que é possível customizar a experiência e passar propriedades entre componentes, mas cada componente é independente na esteira linear atual. Gustavo Akira Uekita e Luiz Morais confirmaram que o sistema de ingestão foi arquitetado para múltiplas capturas, facilitando a inclusão das etapas de residência e renda. Eles sugeriram encapsular a diferença entre os SDKs da Serasa e da Serasa em um componente, mantendo a estrutura existente e permitindo que o \*front\* trabalhe com várias capturas.
  - **Processo de Retentativa e Configuração por BU**: Guilherme Malinski perguntou sobre a tela de retentativa, especificamente como o número de tentativas é definido. Gustavo Akira Uekita e Luiz Morais explicaram que cada BU (Unidade de Negócio) escolhe seu próprio número de tentativas, com base na consulta com a área de Fraude. O gatilho para a retentativa pode ser um erro do SDK ou uma recusa do próprio SDK em relação à qualidade da foto, como no caso da biometria, que tem uma prova de vida inicial.
  - **Experiência do Usuário e Finalização do SDK**: Erika Miwa Takahama buscou entender onde termina o controle do SDK da Serasa e onde começa a responsabilidade da equipe. Gustavo Akira Uekita esclareceu que, após a captura bem-sucedida, o controle é da equipe; o SDK da Serasa só fornece um \*feedback\* positivo. Isso significa que o \*loading\* (carregamento) e todas as etapas subsequentes, como o processo entre a captura de um lado e outro do documento, são de responsabilidade da equipe.
  - **Unificação da Experiência e Componentização do Fluxo**: A equipe discutiu a importância de unificar a experiência do usuário, seguindo a lógica de duas capturas sequenciais (renda e residência). Henrique Luiz Sousa sugeriu pensar em um componente único para a ingestão e validação, já que a captura é a mesma, o \*SDK\* é o mesmo e o \*backend\* é o mesmo. Luiz Morais mencionou que, no fluxo atual, o sistema aguarda a análise para ir para a próxima captura.
  - **Permissão de Upload e Futura Integração com IA**: Guilherme Malinski confirmou que a Serasa permite o \*upload\* de fotos antigas da galeria (frente e verso) para documentos como RG, desde que não seja RG digital, o que não é permitido pela Serasa. Essa capacidade de anexar documentos será importante para o futuro, já que a equipe de AI Factor planeja solicitar a foto do documento do cliente para que uma IA possa fazer a validação. Essa funcionalidade posiciona a Serasa como uma provável opção no futuro para lidar com a ingestão de documentos via \*upload\*.
  - **OCR e Documentos Não Estruturados**: Erika Miwa Takahama perguntou se o SDK da Serasa realiza a leitura de campos (\*OCR\*), e Gustavo Akira Uekita respondeu que a ideia inicial não é usar a Serasa como fornecedor de \*OCR\*. A Serasa continuaria sendo usada para documentos estruturados. Guilherme Malinski e Erika Miwa Takahama confirmaram que em auto \*equity\* não há necessidade de usar \*OCR\* para vincular documentos, pois não são necessários dados como nome da mãe ou órgão emissor para o processo. A reunião foi concluída com Guilherme Malinski solicitando a Gustavo Akira Uekita o compartilhamento do documento de customização da Serasa com a Érica, para que ela possa iniciar o desenho das telas.

## Próximos passos

- Gustavo Akira Uekita enviará o documento sobre as opções de mudança (telas, textos, fontes, etc.) para Erika Miwa Takahama e Guilherme Malinski.
  - Erika Miwa Takahama usará o documento compartilhado por Gustavo Akira Uekita para iniciar o desenho das telas da documentoscopia.
  - Guilherme Malinski definirá o spike e o épico para descer nas spikes para o time e passar uma previsão para o time de Alta.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ESGJ91AW3EeyoAbhTEuQDxIVOAIIigIgABgFCA&detailid=standa

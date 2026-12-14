---
title: "[Orchestrator] Refinamento Técnico"
date: 2026-03-02
datetime_madrid: "2026-03-02 19:14"
datetime_brt: "2026-03-02 15:14"
source: gemini-meet-notes
drive_id: 13WvmXKcEetdmHn0wJKnBUXHBqTXCQvKEnCNg7W2zuHE
drive_url: "https://docs.google.com/document/d/13WvmXKcEetdmHn0wJKnBUXHBqTXCQvKEnCNg7W2zuHE/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Core Components - Orchestrator & LAP - Devs, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-02_orchestrator-refinamento-tecnico/gemini-g7W2zuHE.md
raw_id: reu-2026-03-02-orchestrator-refinamento-tecnico
---

# [Orchestrator] Refinamento Técnico

## Resumo

Gustavo Bertolino, Marcelo Rodrigues (Marcelinho) e Debora Araujo Pereira discutiram a arquitetura do *workflow*, confirmando a necessidade de acoplamento com o Temporal, e debateram a alocação de *activities*, com Debora Araujo Pereira defendendo a camada de *infra* por ver o Temporal como executor, enquanto Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) consideravam a *activity* parte da *application*. Eles concordaram em estruturar o *domínio* com *steps* e a *application* com o *workflow*, utilizando uma interface de acionamento (\`start main workflow\`) na *infra* do produto para isolar o *core* do Temporal, focando em dois eventos de entrada distintos (\`lap created\` para iniciar o *workflow* e \`step created\` para sinalizar a continuação), com o filtro e a lógica por produto. Marcelo Rodrigues (Marcelinho) se comprometeu a enviar o diagrama de fluxo em formato SVG e a equipe identificou como próximos passos a criação de *listeners* de Kafka para os eventos \`Step created\` e \`Lap created\`, o que já permite testes locais com o *pull request* de Marcelo Rodrigues (Marcelinho).

## Detalhes

- **Estrutura do Workflow e Acoplamento Temporal**: Gustavo Bertolino levantou uma dúvida sobre se seria possível desacoplar o workflow completamente do Temporal, mas Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino confirmaram que algum nível de acoplamento com o Temporal será necessário, o que já estava sendo discutido. A estrutura principal incluirá \*steps\*, \*workflow\* e \*activities\*, sendo as \*activities\* guiadas pelos \*steps\* que funcionarão como \*triggers\*.
  - **Alocação de Activities na Arquitetura**: Gustavo Bertolino questionou o desenho de Debora Araujo Pereira, que colocava \*activity\* no nível de \*infra\*, argumentando que \*activity\* deveria estar no nível de \*application\*. Para eles, a \*activity\* é parte do que a aplicação fará e não um detalhe de infraestrutura.
  - **Domínio, Aplicação e Infraestrutura**: Gustavo Bertolino sugeriu que o \*domínio\* conteria \*steps\*, tipos de \*steps\* e \*status\*; a camada de \*application\* conteria \*workflow\* e \*activity\*; e a \*infrastructure\* conteria detalhes de implementação, como configurações do Temporal ou do \*adapter\* para integração com a LAAP. Marcelo Rodrigues (Marcelinho) concordou que apenas a implementação da \*activity\* ficaria na \*infra\*.
  - **Justificativa para Activities na Camada de Infra**: Debora Araujo Pereira explicou que no desenho o \*activity\* foi colocado na camada de \*infra\* porque o Temporal é visto como uma estrutura de saída e um executor, não um organizador de tarefas ou caso de uso. O \*workflow\* seria o caso de uso na camada de \*application\* que orquestra as chamadas para as \*activities\*.
  - **Activity como Estrutura de Saída (Executor)**: Debora Araujo Pereira reiterou que o principal motivador para colocar \*activity\* na \*infra\* é que o Temporal o enxerga como uma estrutura de saída e, portanto, como o executor final. No contexto atual, a \*activity\* chamaria a biblioteca (\*lib\*) do kit para completar a tarefa e disparar a documentoscopia, evitando a necessidade inicial de criar a camada de \*adapter\*.
  - **Workflow e Activity na Infraestrutura por Desacoplamento**: Marcelo Rodrigues (Marcelinho) argumentou que tanto o \*workflow\* quanto a \*activity\* poderiam ser considerados \*infra\*, pois o orquestrador deve ser apenas uma "casquinha" para chamar códigos e distribuir a lógica de produto para algo externo. A regra de negócio é do produto, não do orquestrador.
  - **Workflow Baseado em Produto e Monolito**: Confirmou-se que o \*workflow\* é baseado em produto e não é genérico do orquestrador. Marcelo Rodrigues (Marcelinho) levantou que se o sistema não fosse um monolito, o \*workflow\* seria um serviço autônomo de \*infra\*.
  - **Abstração do Workflow do Temporal**: O grupo discutiu a angústia de como separar o \*application\* para que não conhecesse o \*workflow\* do Temporal, focando apenas no negócio. Marcelo Rodrigues (Marcelinho) sugeriu que deve-se combinar uma interface de chamada (configuração) que defina o \*workflow\* de entrada (raiz) que dará o \*start\*.
  - **Configuração e Interface de Acionamento**: Marcelo Rodrigues (Marcelinho) explicou que a responsabilidade do orquestrador é receber o evento (ex: LAP criada) e dar o \*start\* em um \*workflow\*. Para isso, o orquestrador consultaria uma configuração (uma classe \`product configuration\`) para determinar qual \*workflow\* específico de produto acionar, utilizando um mapa em memória para correlação.
  - **Mecanismo de Desacoplamento do Temporal**: Marcelo Rodrigues (Marcelinho) esclareceu que o desacoplamento do conhecimento do Temporal ocorre na interface de acionamento, que pode ser um método como \`start main workflow\`. A camada de \*application\* do orquestrador chamaria essa interface, cuja implementação estaria na \*infra\* do produto.
  - **Função do Product Configuration e Core Agnosticismo**: A camada de \*application\* é agnóstica ao produto, e a implementação de chamadas deve ser feita através de interfaces que delegam para a \*infra\* específica do produto. A ideia é que o \*use case\* do orquestrador genérico faça a correlação (\*correlate\*), e quem executa de fato é o produto, mantendo o código do produto isolado.
  - **Diferenciação dos Eventos de Entrada**: O grupo concordou que existem dois eventos de entrada principais: \`lap created\` (criação de LAP) e \`step created\` (criação de \*step\*). Marcelo Rodrigues (Marcelinho) afirmou que é inviável unificá-los, pois o primeiro deve iniciar um novo \*workflow\* raiz, e o segundo deve sinalizar uma alteração em uma instância de \*workflow\* já existente.
  - **Fluxo de Eventos e Correlação com o Workflow**: Para o evento \`lap created\`, o \`product configuration\` aciona o método de criação de \*workflow\*, dando o \*start\* no \*workflow\* específico do produto. Para o evento \`step created\`, o \`product configuration\` aciona o método que faz um \`get\` no \*workflow\* usando o \`lap id\` como identificador da instância e envia um sinal para dentro do \*workflow\* para que ele prossiga.
  - **Filtro de Distribuição por Produto**: O filtro de eventos deve ser feito apenas por produto no \*use case\* do orquestrador, que faz o \*proxy\* para a configuração de produto específica, sem entender o significado do \*step\*. O produto é quem determina a lógica e quem filtra ou ignora \*steps\* irrelevantes, por exemplo, tratando no sinal.
  - **Modelagem do Workflow com Wait/Signal**: Marcelo Rodrigues (Marcelinho) esboçou como o Temporal aguarda uma condição (ex: \`workflow await\`) e como um sinal recebido (\`step created\`) atualiza uma variável dentro do \*workflow\* para satisfazer essa condição e permitir que o \*workflow\* continue. Isso permite que \*steps\* não configurados sejam ignorados, pois a condição de espera não será satisfeita.
  - **Próximos Passos e Testes**: Debora Araujo Pereira e Gustavo Bertolino expressaram que precisam amadurecer o raciocínio da estrutura, mas apreciaram a abordagem por permitir focar no produto sem se preocupar excessivamente com o Temporal inicialmente. Foi confirmado que o \*pull request\* de Marcelo Rodrigues (Marcelinho) já permite testes locais do Temporal usando SQLite.
  - **Tarefas Pendentes de Consumo de Kafka**: A equipe precisa criar os \*listeners\* de Kafka para o evento \`Step created\` e também solicitar o nome do tópico para consumir o evento \`Lap created\`. Foi verificado que o evento de criação de LAP pode estar no tópico de \*update\*, exigindo uma checagem de versão (V1) para identificar a criação.
  - **Objetivo Final da Estrutura**: Gustavo Bertolino sintetizou que o avanço principal é entender o \*input\* e \*output\* da camada de \*use case\* e o que fará parte da \*infra\*, incluindo a segmentação por produto nos \*workflows\*. O conceito final é que uma ação é criar o \*workflow\* como \*start\* inicial do processo e a outra é continuar o processamento de algo já criado.
  - **Definição de Componentes e Fluxo de Trabalho**: Gustavo Bertolino compreendeu que a criação da LAP (Laboratório Aberto de Programação, inferido pelo contexto, mas mantendo a abreviatura) é o ponto de partida para estabelecer o fluxo de trabalho, enquanto o processamento dos passos subsequentes utilizará uma lógica diferente, como "podar a partir do step tal". A principal necessidade agora é finalizar o que constituirá o componente do caso ('case') e os componentes da camada de infraestrutura.
  - **Compartilhamento e Documentação de Diagramas**: Marcelo Rodrigues (Marcelinho) se comprometeu a enviar a figura (diagrama) que Debora Araujo Pereira já havia solicitado. Marcelo Rodrigues (Marcelinho) planeja enviar o diagrama no formato SVG, por ser considerado mais adequado para discussão, e mencionou que eles adicionarão gradualmente essa figura à estrutura de diretório, dentro da documentação ('doc') do arquivo 'reading' ou no 'rappel' do projeto ('code base'). Debora Araujo Pereira confirmou que conversará com uma pessoa chamada "Iá" (Ia) sobre o diagrama para obter a perspectiva deless.

## Próximos passos

- Marcelo Rodrigues (Marcelinho) pegará o nome do tópico para consumo do evento de 'loan application created' e anotará o questionamento sobre a emissão deste evento para verificação futura.
  - Marcelo Rodrigues (Marcelinho) ordenará e quebrará as tarefas em itens menores para a próxima reunião.
  - Debora Araujo Pereira solicitará o consumo do evento para o tópico de 'loan application created' (que é o mesmo de update).
  - Marcelo Rodrigues (Marcelinho) enviará o diagrama da arquitetura em formato SVG para Debora Araujo Pereira.
  - Debora Araujo Pereira conversará com a Iá sobre o desenho enviado por Marcelo Rodrigues (Marcelinho).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0HA7m0Io4okEij6Kv-qmDxIYOAIIigIgABgFCA&detailid=standa

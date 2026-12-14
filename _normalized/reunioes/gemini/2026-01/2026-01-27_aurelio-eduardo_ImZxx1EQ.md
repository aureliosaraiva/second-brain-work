---
title: Aurelio / Eduardo
date: 2026-01-27
datetime_madrid: "2026-01-27 16:37"
datetime_brt: "2026-01-27 12:37"
source: gemini-meet-notes
drive_id: 1wTvXm2MXgowYH4Z4dczdRGftB0aB_AqI5deImZxx1EQ
drive_url: "https://docs.google.com/document/d/1wTvXm2MXgowYH4Z4dczdRGftB0aB_AqI5deImZxx1EQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-01-27_aurelio-eduardo/gemini-ImZxx1EQ.md
raw_id: reu-2026-01-27-aurelio-eduardo
---

# Aurelio / Eduardo

## Resumo

Eduardo Maçan e Aurelio Saraiva organizaram a agenda da próxima reunião, definindo que a informação sobre o programa de *Home Equity*, seguros e *Auto Equity* será centralizada no *space* de Prod. Technology, e planejam estruturar a visão de programa com grandes marcos e épicos menores. Aurelio Saraiva apresentou a arquitetura As-Is de *Auto Equity*, detalhando os sistemas a serem descontinuados e os serviços que serão refatorados e reutilizados, notavelmente os componentes de Inspeção e o serviço central *Auto Fim*/*Auto Refim* *Pai*, que atuará como orquestrador. Eles discutiram a estratégia de desenvolvimento *frontend* com *monorepo* para o *lead form web* de *Auto Equity*, e Aurelio Saraiva informou que levará apenas o As-Is de *Home Equity* para a reunião, enquanto Eduardo Maçan se comprometeu a envolver Gabi Marques no projeto de arquitetura de *Home Equity* e a levantar custos de tecnologia de *Auto Equity* com Renan ou Marcelinho para a apresentação.

## Detalhes

- **Organização da Reunião e Material de Apresentação** Eduardo Maçan e Aurelio Saraiva discutiram a organização da agenda para a reunião depois de amanhã, que incluirá seguros às 9h e *auto equity* às 10h15. Eduardo Maçan propôs a criação de um *space* no Confluence para organizar a visão de programa de *Home Equity*, seguros e *Auto Equity*, mas Aurelio Saraiva sugeriu usar o *space* existente de Prod. Technology para evitar fragmentação e facilitar a localização futura. Eles concordaram em centralizar a informação no *space* de Prod. Technology.
  - **Debate sobre o Produto e a Visão de Programa** Eduardo Maçan e Aurelio Saraiva discutiram o debate durante o almoço (sobre o produto To Be/De Tudo), que Aurelio Saraiva afirmou ser um debate, não para sair com uma definição, conforme conversado com Ricardo. Eduardo Maçan sugeriu levar algumas definições, como a necessidade de um espaço para acompanhar o progresso e a visão futura do programa dentro do *space* de Prodtec. Eles planejam organizar a visão de programa com grandes marcos (*milestones*), quebrando-os em épicos menores, e refinando-os ao longo do projeto, começando pela identificação de componentes e parametrização.
  - **Interação com Agentes e Proposta para AI Factory** Eduardo Maçan sugeriu que a interação com agentes seja proposta como um projeto dentro da AI Factory, pleiteando esforço para a construção do projeto em cima da estrutura básica que a equipe está montando. Ele comparou o trabalho atual a "arrumar o terreno" e a necessidade de outra equipe para "construir o prédio" com o AI Factory. Aurelio Saraiva concordou com a abordagem de discussão.
  - **Arquitetura As-Is de Auto Equity e Descontinuação de Sistemas** Aurelio Saraiva apresentou a arquitetura As-Is de *Auto Equity*, simplificando o diagrama C4 para facilitar a discussão. Ele sinalizou que os monolitos MDO e o *core* em si, e contextos como Orquestração, Backoffice e Vistoria, são os sistemas existentes. As caixas azuis tracejadas indicam sistemas do ecossistema *Auto Equity* que seriam descontinuados na arquitetura nova, enquanto os serviços em outra cor serão refatorados e reutilizados por terem pouca ou nenhuma dependência do *core*.
  - **Componentes Reutilizáveis e Componentes Core** Aurelio Saraiva detalhou que alguns serviços de validação de renda, endereço e acesso a dados centrais do Banco Central (como Trust e Risco) serão transferidos para o time da NAAL. O componente de Inspeção, usado para *Auto Fim* e *Auto Refim*, será refatorado para melhorar a vistoria de veículo e será transformado em um componente visual. O serviço central (*Auto Fim*, *Auto Refim* *Pai*) será mantido como o orquestrador para conectar todos os serviços e armazenar dados exclusivos de auto.
  - **Orquestração e Componentes de Frontend** Aurelio Saraiva explicou que o orquestrador do serviço central escutará eventos da *Low Application* (LA) e executará ações, como chamar o *decision engine* para políticas de crédito, e devolverá o resultado para o LA para a próxima etapa do fluxo. Eduardo Maçan destacou que essas são interações de *backend*, e que o serviço *router* (que exibe telas e pega *feedback* do cliente) ainda não está representado no diagrama As-Is. O orquestrador da LA apenas dita quais etapas precisam ser concluídas, como coleta de biometria e endereço, e a aplicação *frontend* (o *lead form web* da BU) orquestra a exibição dessas telas para o usuário.
  - **Estratégia de Desenvolvimento de Frontend e Monorepo** Aurelio Saraiva indicou que o *lead form web* (aplicação *frontend* / *router* que é específico para a BU) será um projeto em separado para cada produto (*Auto* e *Home*), devido à falta de maturidade para criar um único *router* para todos os produtos e pela necessidade de customizações na jornada do cliente. Eles concordaram que a visão é unificar no futuro, mas a primeira entrega focará em *Auto Equity*. A estratégia é trabalhar com uma estrutura de *monorepo* para reduzir a fricção e compartilhar a mesma estrutura de código, teste e bibliotecas entre *Auto*, *Home* e Consignado.
  - **Componentes e Versionamento** Aurelio Saraiva esclareceu que os componentes (os *widgets*, como biometria ou documentoscopia) são *microfrontends*, outros projetos em repositórios separados, que são injetados no *lead form web*. Eles são genéricos e já se sabe como fazê-los assim, ao contrário do *lead form web*. Ele explicou que o *deploy* dos componentes é independente e atualiza automaticamente, minimizando problemas de versionamento; contudo, uma disciplina forte de testes automatizados é necessária, pois já houve casos de quebra da jornada de Consignado após um *deploy* de Biometria.
  - **Desenvolvimento de Novos Componentes e Interação com Agentes de IA** Aurelio Saraiva apresentou os novos componentes a serem criados, destacados em verde, incluindo componentes específicos para *AI Agents* (especializados em dados bancários ou documentos), separando-os do *backoffice* em *Customer Journey Tools*. Eduardo Maçan notou a diferença de canal e características, por exemplo, um agente de IA no WhatsApp teria uma interação diferente, mas consumiria serviços de *backend* parecidos.
  - **Jornada do Cliente de Auto Equity e Componentes Necessários** Aurelio Saraiva listou os passos da jornada do perfil ouro de *Auto Equity* que incluem Oferta, Documentoscopia, Biometria, Dados Bancários, Resumo, Assinatura e *Feedback* de sucesso. Ele indicou que Biometria, Documentoscopia e Contrato já estão prontos, reutilizando a experiência de Consignado, mas algumas partes, como Dados Bancários e Resumo de Contratação em Consignado, precisarão ser componentizadas para serem usadas em *Auto Equity*. Oferta será um componente novo a ser criado.
  - **Planejamento para Home Equity e Envolvimento de Gabi Marques** Aurelio Saraiva informou que levará apenas o As-Is de *Home Equity* para a reunião, pois não conseguiu avançar no To Be devido à falta de estudo e definição de estratégia de *rollout* e mapeamento de componentes. Eduardo Maçan ressaltou a necessidade de antecipar esse estudo envolvendo Produto e Design, e ele planeja conversar com Gabi Marques para envolvê-la no *onboarding* e na condução do projeto de arquitetura.
  - **Discussão sobre Arquitetura 2027 e Sistemas Legados** Aurelio Saraiva mencionou que levará a Arquitetura Enterprise de 2023, comparando-a com a atual e a visão para 2027, conforme pedido por Ricardo. Eduardo Maçan sugeriu retomar o levantamento de consumo de plataforma, mostrando que a nova arquitetura de *Auto Equity* implicaria 100% de uso de tudo que está na plataforma, o que seria uma mensagem positiva. Aurelio Saraiva expressou preocupação com o desligamento de aplicações legadas, citando o consignado e a falta de métricas para produtos como Antecipação de Salário, que ainda rodam no ecossistema legado.
  - **Próximos Passos e Custos de Tecnologia** Aurelio Saraiva informou que delegou a Júlia a responsabilidade de levantar os números de produtos legados para um monográfico. Eduardo Maçan mencionou a necessidade de obter os custos de tecnologia da arquitetura e dados de *Auto Equity* com Renan ou Marcelinho para a apresentação. Eduardo Maçan também confirmou sua participação no GT de *Auto Equity* no final do dia, com Marcelinho e Renan, visando obter contexto sem permitir que o Negócio direcione o trabalho.

## Próximos passos

- Eduardo Maçan irá bloquear sua agenda para as duas extrações de siso na sexta-feira.
  - Eduardo Maçan deverá agendar uma conversa com Gabi Marques para fazer o onboarding dela sobre o projeto de arquitetura e considerar se ela deve participar do monográfico da próxima semana.
  - Eduardo Maçan pedirá a Renan ou Marcelinho os números de custo de tecnologia da arquitetura e dados de auto equity.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=GkF8b_Ndcv3BbBA0dkv9DxIXOAIIigIgABgDCA&detailid=standa

---
title: Sync Eng BUs
date: 2026-02-27
datetime_madrid: "2026-02-27 20:56"
datetime_brt: "2026-02-27 16:56"
source: gemini-meet-notes
drive_id: 1k-jIpzxbxdpLkRS2IXuq73jQjNITvMyxjjdKh46SZYU
drive_url: "https://docs.google.com/document/d/1k-jIpzxbxdpLkRS2IXuq73jQjNITvMyxjjdKh46SZYU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Bel Reis, Eduardo Maçan, Henrique Luiz Sousa, Jonattas Pedroso, Rafael Poltronieri Xavier Borges, Renan Santos, Ronaldo Dias, Thyago Ranzula Nemeth]
absent: [Aurelio Saraiva, Gabriel Mocelin, Renato Zannon, Victor Benjamin]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-02-27_sync-eng-bus/gemini-Kh46SZYU.md
raw_id: reu-2026-02-27-sync-eng-bus
---

# Sync Eng BUs

## Resumo

Andre Da Silva Cardoso, Ronaldo Dias, Aurélio, Eduardo Maçan, Túlio, Renan Santos, Ricardo, Rafael Poltronieri Xavier Borges, e Henrique Luiz Sousa discutiram diversos desafios operacionais e técnicos, destacando a complexidade na equipe CJ Tools devido à sobrecarga e ao pedido de saída de Túlio, com Ronaldo Dias se comprometendo a discutir a substituição. Eles abordaram dificuldades técnicas na implementação do menu e definiram uma estratégia de desenvolvimento para CJ Tools focada em entregas imediatas, incluindo a alteração do *header* e a PoC da IA, suspendendo a implementação do menu até que uma solução técnica clara fosse definida. Preocupações de segurança no visualizador de LAPs foram levantadas por Ronaldo Dias, e Henrique Luiz Sousa forneceu uma atualização sobre a melhoria da conversão do SDK do Serasa para biometria, além de priorizar a inclusão de um segundo fornecedor para documentoscopia devido à indisponibilidade do Serasa.

## Detalhes

- **Visão Geral das Equipes e Desafios (México, User Assets e CJ)**: Andre Da Silva Cardoso compartilhou uma avaliação das equipes, indicando que México e User Assets estão "OK" e apresentando evolução, mas a equipe CJ está "complexa". O principal desafio com CJ Tools é a sobrecarga e o pedido de saída de Túlio, que está muito preso a "communications" e não consegue dar atenção suficiente a CJ Tools, solicitando desesperadamente para deixar a equipe. Ronaldo Dias se comprometeu a discutir a situação do Túlio com Gabi para entender melhor o cenário e se há alguém para substituí-los.
  - **Dificuldade Técnica na Implementação do Menu**: Aurélio levantou uma dificuldade técnica em relação à implementação do menu, sugerindo que ele deveria ficar no backoffice plataformas, o que complicaria a referência. O uso de um iframe foi descartado por Aurélio e Ronaldo Dias, pois não ficaria bom e seria considerado uma solução "dos anos 2000". Para contornar isso, a sugestão foi usar a URL para manter a segmentação e passar informações.
  - **Estratégia Prioritária de Desenvolvimento para CJ Tools**: Para avançar, Andre Da Silva Cardoso propôs focar em algumas entregas imediatas, incluindo a alteração do \*header\* (que é obrigatória), a prova de conceito (PoC) da IA, e priorizar o visualizador de LAPs em modo \*read only\*, conforme sugerido por Eduardo Maçan. O menu seria suspenso até que uma solução técnica melhor e mais clara fosse definida.
  - **Preocupação com Stakeholders do Visualizador de LAPs**: Túlio expressou preocupação sobre a falta de um \*stakeholder\* claro para o visualizador de LAPs, questionando quem faria o teste e a avaliação. Andre Da Silva Cardoso argumentou que LAPs são usadas por toda a Creditas, e uma visualização \*read only\* seria útil para as operações e formalização. Eduardo Maçan e Andre Da Silva Cardoso definiram que, no momento, a validação seria interna, com Eduardo Maçan e Aurélio atuando como \*stakeholders\* primários, já que o projeto é \*tech driven\*.
  - **Recomendações de Produto e Design em Projetos Complexos**: Ronaldo Dias enfatizou a importância de um trabalho de \*product design\* bem construído na frente do projeto Auto, pois ele é complexo e deve evoluir para outros produtos. Andre Da Silva Cardoso concordou, ressaltando que a equipe, que é \*plena\*, precisa de um bom trabalho de produto para atuar sem dúvidas.
  - **Considerações de Risco e Segurança na Exibição de Dados (LAPs)**: Ronaldo Dias levantou uma preocupação de segurança e risco, sugerindo que deve-se validar com o Auto quais informações não podem ser exibidas no visualizador de LAPs para todas as pessoas no ecossistema, pois áreas de risco geralmente não gostam que todas as informações de cadastro do cliente sejam transparentes, especialmente para o time comercial. Renan Santos concordou que CX e Comercial precisariam de acesso, mas com cautela para gerenciar expectativas e evitar que o time Comercial solicitasse \*features\* adicionais.
  - **Visão de Arquitetura e Portal de Operações Tech Driven**: Eduardo Maçan reforçou a importância de um portal de operações mínimo para reduzir o custo operacional e o KTLO (Keep the Lights On), garantindo que as pessoas possam resolver tarefas e acompanhar o fluxo de desenvolvimento. Eles concordaram que, por enquanto, o projeto é \*tech driven\* e fundamental para a nova arquitetura, mesmo que o foco do Sérgio seja o autoatendimento.
  - **Feedback do Monthly Review e Desafios de Comunicação**: Eduardo Maçan relatou que a reunião de \*Monthly Review\* de arquitetura e InfoSec foi boa, mas gerou uma cobrança implícita por mais detalhamento no cronograma e acompanhamento de métricas. Ele destacou que a comunicação foi dificultada pela confusão semântica em torno de termos como "jornada," "componentes," e "canal," sugerindo a criação de um glossário comum para as diferentes frentes.
  - **Discussão sobre o Uso de Orquestrador em Seguros**: O Ricardo solicitou uma reunião para discutir o uso do mesmo modelo de orquestração em \*Insurance\* (Seguros), que ele considerou fundamental. Rafael Poltronieri Xavier Borges e Ronaldo Dias indicaram que Jonathan e Aurélio são contra o uso do orquestrador no momento, o que sugere que a equipe precisará convencer o Ricardo sobre o melhor caminho.
  - **Estratégia de Entregas e Ganhando Confiança da Liderança**: Eduardo Maçan enfatizou a necessidade de entregar algo concreto o mais rápido possível para ganhar a confiança do Sérgio, cuja percepção de "plataforma" e "arquitetura" está comprometida devido a experiências passadas. Ele apresentou as datas de 31 de março para a entrega parcial do \*Leadform\* e 15 de maio para a entrega completa, o que foi aceito sem grandes questionamentos.
  - **Alocação de Pessoal e Suporte para CJ Tools**: Eduardo Maçan informou que Renato Gonçalves está disponível para ajudar e pediu que Andre Da Silva Cardoso agendasse uma conversa com eles para alinhar as preocupações e expectativas para CJ Tools. Além disso, Ronaldo Dias mencionou que um desenvolvedor \*front-end\* está sendo alocado para CJ Tools para atender à demanda de trabalho de interface e equilibrar o \*mix\* de habilidades, já que o time é majoritariamente \*back-end\*.
  - **Diferenças e Estratégia do Auto Equity no México**: Ronaldo Dias perguntou sobre as diferenças na esteira de \*Auto Equity\* entre Brasil e México, e Andre Da Silva Cardoso confirmou que a esteira mexicana é "completamente diferente" em termos de dados, documentos, e forma de busca de informações sobre veículos. Eduardo Maçan e Ronaldo Dias concluíram que o faturamento atual do México não justifica o esforço de adaptar a plataforma brasileira para atender a todas as necessidades mexicanas.
  - **Atualização sobre o SDK do Serasa para Biometria**: Henrique Luiz Sousa compartilhou que a atualização do SDK do Serasa para biometria foi validada e demonstrou uma conversão melhor, indicando que a solução é promissora. Contudo, foram observados erros de inicialização, que geraram \*retentativas\* para os clientes, e a equipe está trabalhando na análise e na próxima versão para resolver esses problemas antes de um \*release\* de produção.
  - **Situação da Documentoscopia e Fornecedores Terceirizados**: Andre Da Silva Cardoso levantou a questão da constante indisponibilidade do Serasa para testes de documentoscopia. Henrique Luiz Sousa confirmou que a inclusão de um segundo fornecedor está sendo priorizada, devido aos grandes impactos de falhas do Serasa, especialmente em Benefícios. A equipe de \*Trust\* está avaliando dois fornecedores para documentoscopia, e o desenvolvimento para o fornecedor de contingência em biometria (Único) já está concluído, restando apenas a finalização do contrato.

## Próximos passos

- Ronaldo Dias vai conversar com a Gabi para entender o cenário do Túlio e se há alguém para substituí-lo em CJ Tools.
  - Andre Da Silva Cardoso vai conversar com Aurélio para confirmar que ele e Eduardo Maçan serão os stakeholders responsáveis por validar o visualizador de LAPS.
  - Andre Da Silva Cardoso vai se inserir na conversa sobre o monorrepo com Mateus Alcova para propor a criação de monorepo com estrutura de menu acoplada, usando o conceito de Agente KI.
  - Eduardo Maçan vai conferir e adicionar os participantes no LinkedIn.
  - Andre Da Silva Cardoso vai conversar com uma pessoa de AI na próxima semana sobre como inserir as landing pages e as informações da empresa nas soluções.
  - Andre Da Silva Cardoso deve pedir ao Renato para marcar um one-on-one com Eduardo Maçan para que ele possa discutir as expectativas e preocupações sobre CJ Tools.
  - Eduardo Maçan vai editar a duração desta e das demais reuniões para reduzir 10 minutos, a fim de manter o intervalo entre reuniões.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0cxucK1-6C5FvEDIlJYsDxISOAIIigIgABgFCA&detailid=standa

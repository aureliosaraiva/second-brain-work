---
title: Alinhamento Core Components l Novo Auto Equity
date: 2026-05-15
datetime_madrid: "2026-05-15 21:08"
datetime_brt: "2026-05-15 16:08"
source: gemini-meet-notes
drive_id: 1zTlxuAOAIL93IP3WYutiRPsidp9Uu6md_yEdeyOkBp4
drive_url: "https://docs.google.com/document/d/1zTlxuAOAIL93IP3WYutiRPsidp9Uu6md_yEdeyOkBp4/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, Andre Da Silva Cardoso, André Paz, Aurelio Saraiva, Daniel Gonçalves, Flávio Costa Schechter, Gabriela Marques, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Leonardo Sciola, Lucas Souza, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Tulio Coelho Lemos Freitas]
absent: [Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Jovana Caetano, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-15_alinhamento-core-components-l-novo-auto-equity/gemini-deyOkBp4.md
raw_id: reu-2026-05-15-alinhamento-core-components-l-novo-auto-equity
---

# Alinhamento Core Components l Novo Auto Equity

## Resumo

Reunião de planejamento definiu cronograma de entregas, fluxos operacionais e estratégias para centralização de dados técnicos.

**Roadmap e cronograma Q2**
Equipes alinharam o roadmap para os próximos trimestres, priorizando orquestração e automação com inteligência artificial para validar renda. O foco principal permanece na entrega segura de componentes e fluxos contratuais.

**Decisões assistidas e workflow**
O fluxo de trabalho foi definido como aprovar, reprovar ou pendenciar, eliminando etapas redundantes. Ficou decidido que não haverá um comitê formal, resolvendo dúvidas através de comunicação interna direta.

**Padronização e rastreabilidade técnica**
Dados de análise serão centralizados no sub-recurso de análises para garantir rastreabilidade. Motivos de pendência serão padronizados inicialmente em planilha para posterior integração sistêmica e clareza na comunicação com clientes.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Abertura da Reunião**: O encontro iniciou com uma conversa informal entre os participantes sobre café e configuração de equipamentos de trabalho, incluindo o uso de dispositivos de compartilhamento de teclado e mouse, conhecidos como KVM, para alternar entre computadores pessoais e de trabalho.
  - **Roadmap de Prioridades Q2 e Q3**: Tatiana Nogueira apresentou o roadmap focado no segundo trimestre, com algumas extensões para o terceiro, destacando as squads de orquestração e implantação, incluindo a implementação de cartões de crédito em conjunto com o time de Contracts.
  - **Avaliação de Apoio entre Squads**: Tatiana Nogueira questionou se seria necessário que o time de orquestração apoiasse outras frentes, dada a capacidade disponível, enfatizando a prioridade de aumentar o número de casos de uso na nova arquitetura.
  - **Segurança na Data de Entrega**: Houve uma discussão sobre a confiança dos times nas datas de entrega para o segundo trimestre, abrangendo tópicos como portal de operações, decisões assistidas e componentes, com uma avaliação geral de segurança por parte de Lucas Souza e Guilherme Malinski.
  - **Mecanismos de Fallback**: Discutiu-se que, no processo atual, qualquer fluxo de fallback faz com que o cliente retorne ao início da jornada, sem aproveitamento da etapa anterior, o que foi confirmado como uma medida temporária.
  - **Updates de Contracts**: Guilherme Malinski informou que o time de Contracts está avançando bem com a assinatura em tela e a migração de API, estando em fase de discovery para a assinatura automática de cartões de crédito.
  - **Uso de Inteligência Artificial em Renda**: Flávio Costa Schechter destacou que a validação de renda é um dos tópicos mais críticos e que o time está avançando na criação de agentes de IA para automatizar o trabalho operacional que hoje é manual.
  - **Necessidade de Recuperação de Contas**: Aurelio Saraiva pontuou que a ausência de um sistema de recuperação de contas na nova arquitetura impede a aceitação de leads de retorno, classificando este item como um bloqueador importante.
  - **Dependência da Hub**: Lucas Souza reiterou que o planejamento de refluxo das squads depende diretamente da conclusão das entregas da Hub, o que influencia a estratégia de priorização de outras tarefas.
  - **Alinhamento de Decisões Assistidas**: Andre Da Silva Cardoso e Tatiana Nogueira propuseram uma reunião de alinhamento com CJ Tools para a próxima semana, visando definir claramente o escopo e evitar esperas desnecessárias entre os times.
  - **Definição do Workflow de Decisões Assistidas**: Aurelio Saraiva esclareceu que o fluxo de trabalho será composto pelas ações de aprovar, reprovar ou pendenciar, eliminando a necessidade de uma etapa redundante de "gerar refluxo".
  - **Gestão de Comitês e Exceções**: Ficou decidido que, por enquanto, não haverá um comitê formal para decisões assistidas; caso surjam dúvidas, a liderança deve ser consultada via comunicação interna, mantendo o processo simples.
  - **Armazenamento de Dados de Análise**: Aurelio Saraiva determinou que os resultados das análises, incluindo aprovações e rejeições, serão centralizados dentro do sub-recurso "Análises" na aplicação Long Application para garantir rastreabilidade.
  - **Desenvolvimento e Responsabilidades**: Foi estabelecido que o trabalho de decisões assistidas será majoritariamente de front-end no portal de operações, com necessidade mínima de desenvolvimento de novas APIs de back-end por parte de times como Trust ou Contracts.
  - **Centralização de Motivos de Pendência**: Guilherme Malinski e Aurelio Saraiva concordaram em centralizar e padronizar a lista de motivos para o status de pendência, evitando ambiguidades e facilitando a comunicação com o cliente.
  - **Arquitetura e Documentação Técnica**: Renan Santos sugeriu o retorno à prática de criar desenhos técnicos de arquitetura para materializar as responsabilidades de cada squad, facilitando o entendimento da orquestração.
  - **Tradução de Motivos para Clientes**: Ronaldo Dias e Aurelio Saraiva enfatizaram a necessidade de separar a linguagem técnica interna (como fraude) da linguagem voltada para o comercial ou cliente, para evitar exposição inadequada de informações.
  - **Segurança de API**: Marcelo Rodrigues (Marcelinho) propôs restringir o acesso a endpoints sensíveis de aplicação via Kong, garantindo que apenas grupos autorizados tenham acesso aos dados.
  - **Centralização da Estrutura de Motivos**: Ronaldo Dias discute a necessidade de evoluir a estrutura que armazena os motivos de recusa, questionando se o sistema Trust é o candidato ideal para cobrir todas as situações, como motivos relacionados a documentos, biometria e renda. Aurelio Saraiva propõe centralizar esses dados inicialmente em uma planilha, separando-os por componentes para permitir uma futura agregação e estruturação. Ronaldo Dias concorda que a planilha é um ponto de partida adequado, mas enfatiza que essa solução deve evoluir para um sistema, sendo necessário definir posteriormente quem ficará responsável pelo desenvolvimento dessa estrutura.
  - **Encerramento da Reunião**: Ronaldo Dias questiona se algum tema da pauta ainda precisava ser abordado, ao que o grupo confirma que não restaram pendências. Guilherme Malinski, Tatiana Nogueira e os demais participantes agradecem pelo tempo dedicado e finalizam a reunião.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2tqm2AIC70jfwJFHs66lDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

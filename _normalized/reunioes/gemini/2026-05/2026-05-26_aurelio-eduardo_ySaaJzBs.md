---
title: Aurelio / Eduardo
date: 2026-05-26
datetime_madrid: "2026-05-26 16:07"
datetime_brt: "2026-05-26 11:07"
source: gemini-meet-notes
drive_id: 1xudraMW1HDSvqoWwyCAct-s-KpOft6ffpS0ySaaJzBs
drive_url: "https://docs.google.com/document/d/1xudraMW1HDSvqoWwyCAct-s-KpOft6ffpS0ySaaJzBs/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-26_aurelio-eduardo/gemini-ySaaJzBs.md
raw_id: reu-2026-05-26-aurelio-eduardo
---

# Aurelio / Eduardo

## Resumo

Revisão de padrões tecnológicos e alinhamento estratégico via reestruturação de equipes e definição de metas metas.

**Restrições de conformidade tecnológica**
Discussões sobre violações de padrões de desenvolvimento culminaram na migração mandatória para PostgreSQL. Decidiu-se que esta será a última exceção ao uso de tecnologias não suportadas.

**Modernização e reestruturação organizacional**
Modernização de projetos com foco em Kotlin e .NET foi priorizada junto à integração de domínios. Equipes de operação foram realocadas para otimizar a entrega de funcionalidades.

**Definição de metas Home**
A meta de participação do projeto Home foi definida em 5% para o período. A alocação de pessoal priorizou reforços em orquestração e domínios específicos de negócio.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Aplicação "Home Fi" e restrições de tecnologia**: Eduardo Maçan e Aurelio Saraiva discutiram a criação de uma nova aplicação para o projeto "Home Fi" desenvolvida em PHP e MySQL com autenticação própria, o que viola os padrões atuais da Creditas. Aurelio Saraiva enfatizou que a empresa não suporta novas aplicações PHP, citando riscos de segurança e a falta de suporte para bancos de dados MySQL, além de apontar que a aplicação foi hospedada incorretamente em uma organização do GitHub chamada "Gorillas Ventures". Eduardo Maçan concordou em investigar a situação com Thiago, visto que a decisão não havia sido comunicada a eles.
  - **Padronização para PostgreSQL**: Em relação às decisões técnicas da aplicação "Home Fi", Eduardo Maçan recomendou a migração da base de dados para PostgreSQL, argumentando que a mudança seria trivial devido à camada de ORM (Object-Relational Mapping) existente no Laravel. Embora tenham concordado em tolerar o uso de PHP excepcionalmente devido à especialidade da equipe, foi estabelecido que esta deve ser a última ocorrência desse tipo de desvio e que novas aplicações devem aderir estritamente às tecnologias suportadas.
  - **Modernização do projeto Seguros**: Aurelio Saraiva levantou a necessidade de avançar com a modernização do projeto Seguros, migrando além do .NET Core para convergir com a padronização em Kotlin. Eduardo Maçan concordou, sugerindo que a transformação da arquitetura em .NET deve ser priorizada primeiro, seguida por iniciativas em paralelo para reescrever serviços usando .NET para Java, visando um caminho de modernização mais curto.
  - **Alinhamento e cadência de reuniões**: Eduardo Maçan propôs a implementação de uma cadência de alinhamento com a equipe para garantir status reportes e bases de conhecimento consistentes. Ficou acordado que eles tentariam realizar uma reunião às 16:00 para definir os próximos passos e o planejamento do projeto, utilizando esse encontro para estabelecer essa rotina de acompanhamento.
  - **Comunicado sobre tecnologias suportadas**: Com o objetivo de evitar novos problemas de conformidade técnica, Aurelio Saraiva planejou enviar uma mensagem formal para a equipe de tecnologia reforçando quais são as stacks e tecnologias suportadas pela Creditas. Esta medida visa garantir que membros novos ou menos experientes tenham clareza sobre as restrições arquiteturais da empresa.
  - **Preocupações com IA Factory e Portal de Operações**: Durante a discussão sobre a IA Factory, Aurelio Saraiva reafirmou que a manutenção do Portal de Operações para o backoffice é inegociável para processos de migração. Ambos concordaram que não se pode depender de experimentações de IA para substituir funções core do negócio sem uma base sólida de sustentação.
  - **Reestruturação das equipes**: Eduardo Maçan detalhou mudanças organizacionais, incluindo a integração do domínio de User Assets ao time de Orquestração, já que manter um time de apenas um desenvolvedor não era sustentável. Eduardo Maçan também sugeriu que, para o Q3, o time dedicado ao Portal de Operações deixe de ser isolado e seja incorporado às frentes de implantação, facilitando a entrega de funcionalidades tanto para Auto quanto para Home.
  - **Planejamento e metas do projeto Home**: A discussão sobre as metas do projeto Home para o ano resultou em uma definição de 5% de participação, após Eduardo Maçan sugerir inicialmente 1% e Ricardo solicitar um número mais inspirador. Aurelio Saraiva expressou cautela, alertando que o foco deve ser o discovery e que a meta não deve comprometer a entrega do projeto Auto, mas concordou em iniciar o planejamento para o Q4.
  - **Alocação de recursos e necessidades do projeto Home**: Eduardo Maçan e Aurelio Saraiva discutiram a alocação de pessoal, mencionando que Tati se concentrará nas frentes de Orquestração e Implantação, enquanto Lucas será movido para focar em Cartão de Crédito. Foi enfatizada a necessidade crítica de trazer um gerente de produto (PM) e desenvolvedores com contexto específico no domínio de Home para garantir a execução do projeto sem sobrecarregar as equipes existentes.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=WvaLC41yLHJhH7BfiiOnDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/415ed3be185b81209210cc292aecdac2 as of 2026-11-11T14:04:30.028Z:
<page url="https://app.notion.com/p/415ed3be185b81209210cc292aecdac2" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Bechmark Zelador-Creditas  <b><date start=\"2026-11-11\" start-time=\"10:05\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-11T13:55:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-11T13:05:00.000Z","url":"https://app.notion.com/p/415ed3be185b81209210cc292aecdac2"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/415ed3be185b81209210cc292aecdac2">
Bechmark Zelador-Creditas  <b><date start="2026-11-11" start-time="10:05" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Publicar novo post no LinkedIn sobre o Zelador com atualizações de progresso, custos e próximas etapas [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b809f807ed176e5da3e5b][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80659410f628c9d8e5a8]
- [ ] Expandir o Zelador para cobrir pelo menos 90% dos projetos Kotlin até a virada do ano [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b809f96b7c8b8f31fe752]
- [ ] Continuar negociação com a xAI (ZEI) para uso direto do modelo GLM 3.5 com cache mais barato [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b801c85e7f887a0f8cc72]

### Progresso

<b>O que é o Zelador</b>

- Agente autônomo de manutenção de software criado por Mauricio Felicio Pereira como iniciativa individual (começou como projeto de fim de semana usando o Claude/Fable como base) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80888cd7c2d0fab54576][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8022b09de93fee3eb657]
- Roda desde julho/2026, atualmente em <b>70 repositórios</b> da Creditas [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8005acfde803be81b60b]
- Apenas nesta semana, abriu <b>300 PRs</b> de correção [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8064bcdae21d3961179a]

<b>O que o Zelador faz</b>

- Aumenta cobertura de testes, atualiza dependências desatualizadas, corrige falhas de segurança (via Dependabot/SAST), detecta vazamento de PII em logs e remove código morto [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80e8ae74c57184ec7cb4][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8045b2afdcfbaf83e95d][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8062ac8ed8dd1da3427f]
- Roda 100% autônomo: todo domingo gera seu próprio backlog com até 10 issues simultâneas no GitHub, consultando Dependabot, Datadog e análise estática [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8003b7aad86ba93a5e84]
- \~30% dos PRs abertos são relacionados a atualização de bibliotecas e correção de vulnerabilidades de segurança [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b806a96d4f596d76fd9e9]

<b>Arquitetura e fluxo</b>

- Fluxo: <b>Discovery → Refinamento → Desenvolvimento → Code Review (loop de feedback)</b> [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b802ea2ddfb62083402d0]
- Orquestrador roda a cada 3h, gerencia cadência sequential (1 PR por vez) para evitar conflitos e respeitar rate limits do AWS Bedrock [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80ff8f46e487faccc159][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8027a29beb79e52eac6c][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8036a34fc06044a6b869]
- Roda via GitHub Actions dentro de cada repositório (contexto por repositório — limitação atual: não atua em correções que impactam múltiplos repos simultaneamente) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80b0828be7557852aa80]
- Code Review feito por ferramenta interna separada (open source, similar ao CodeRabbit), que conversa com o Zelador em loop até o PR estar aprovado [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80069595e7340daa3de0][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b805592ecc4dd48edd39e]

<b>Taxa de merge e deploy</b>

- Taxa de merge automático: <b>70%</b> dos PRs vão direto para produção via pipeline de CD (merge na branch default já dispara deploy automático) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b800b832ae19df0deccd8][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80efbdcaf208b4029a07]
- Os outros 30% são delegados para revisão humana; quando inviável, o PR é fechado e reexecutado [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b809390d2c0c1c0f5f283]
- Nunca causou incidente em produção — escopo bem delimitado (não altera contratos de API, eventos Kafka, etc.) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b802980c1e271805ffed3][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80bf9706fd5f4e3799ad]

<b>Modelos de IA utilizados</b>

- Começou com GLM 3 via Bedrock (custo \~\$10/PR); cache não suportado pela Bedrock para GLM elevava custos [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8028ab93c0322b4a99d4]
- Migrou para <b>GPT-4o ("Sol")</b> via Bedrock com suporte a cache: custo caiu para <b>menos de \$1/PR</b> (15-20x mais barato) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b803784c2cacf48f48d35][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80458717c3eefefb9ef2]
- Estratégia atual: modelo mais sofisticado no refinamento, modelo mais barato no desenvolvimento [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80458717c3eefefb9ef2]
- <b>GLM 3.5</b> foi o melhor modelo testado para detecção de vulnerabilidades, mas não tem guardrails de segurança — requer termo de compromisso com a AWS; usado pelo time de security para pen-test interno [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b805d9085fd18deb26570][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8048ae25f971a0120498][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80ab8110ecbc15042d0d][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8006ba7dc5d741581f31]

<b>Stack e escopo</b>

- Padrão da Creditas: <b>Kotlin</b> (principal) + TypeScript; legados isolados em PHP, Ruby, Elixir, Go [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8043b177ffce5070cd96][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8007b1c4fa6892ca8b9d]
- Zelador <b>não atua em monólitos</b> (previstos para serem descomissionados no início de 2027) nem em aplicações .NET Framework legadas (Windows-only) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8081b0f0f77c56207bfc][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b802ab9adcba3cacb62fb]
- Infraestrutura: 100% AWS com Kubernetes + Docker (BottleRocket); deploy contínuo sem janelas de release [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80108e8bdd247710f847][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80efbdcaf208b4029a07]

<b>Adoção pelos times</b>

- Cada semana, um membro do time atua como porta-voz do Zelador nas dailies [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8029adc5ef7d15097798]
- Tech manager trata o Zelador como membro do time com backlog próprio [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8033a4efed9c22ecc6b1]

<b>Próximas iniciativas</b>

- Zelador criando features: times delegam tarefas do board para o agente executar [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80bd8507fbc4588121ec]
- Time de produto testando o Zelador consumindo dados do Datadog/Hotjar para propor melhorias de usabilidade [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8019b22dc2e51cfb639b]
- Visão de longo prazo: evoluir o Zelador para ser um <b>desenvolvedor de software completo</b> [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80ffa01de04d8d37db52]

### Bloqueios

- <b>Gargalo de aprovação humana</b>: para aplicações de tier mais alto, ainda é necessária revisão humana; equipe trabalha para definir critérios automáticos de confiança por PR [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b800bb966ffde60264c75]
- <b>Escopo limitado a um repositório por vez</b>: correções que impactam múltiplos repositórios simultaneamente ainda não são suportadas [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80b0828be7557852aa80]
- <b>Remoção de código prematura</b>: já houve caso em que o Zelador deletou código válido que estava em processo de integração incremental (ainda não conectado a nenhuma API) [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b8043b74ae410dccee45f][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80e69f51f275c993a207]
- <b>Testes de integração ponta-a-ponta</b>: não delegados ao agente — rodar uma bateria completa para cada um dos 15x mais PRs que o agente abre bloquearia o ambiente [^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b80b99545c25c16a15c59][^https://app.notion.com/p/415ed3be185b81209210cc292aecdac2#415ed3be185b807f8ed3ca31047f4ad5]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
Oi. Opa, tudo bom? Opa, tudo bom, me escuta? Escuto. Você tava congelado, piscou agora. Voltou. Ah, fechou então. E aí, cara. Tudo bom? Joia. E você? Tudo ótimo, e aí? Bacana. Cara, a ideia... Prazer e obrigado aí por estar disponibilizando o teu tempo pra gente bater um papo. Muito dessa agenda aqui, elas...

motivou em função de uma postagem que eu vi no LinkedIn lá de um conteúdo que você tinha feito de um produto que chamava zelador. Isso eu entendi bem? ele tem o propósito de fazer correções no ambiente voltados para a infraestrutura. O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né?  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né. sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório. Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog.  O agente, hoje, por conta própria, ele aumenta a cobertura de testes da aplicação, resolve problemas de bibliotecas desatualizadas, dependências desatualizadas da aplicação, com referência no DB da bot, a gente tem nossas ferramentas de SAST aqui, né.

sobre falha de segurança no código, então ele vai lá e resolve, né? A gente tem uma outra camada de input aqui, que é o próprio Datadog, né? Problemas que ocorrem em produção, né? ou, às vezes, vazamento de dados PIA em logs, coisas assim, o agente identifica isso e já aplica a correção no repositório.

Então, ou seja, não se limita só à infraestrutura, mas sim a vários problemas de manutenção do dia a dia, que acaba sendo, de certa forma, negligenciado pela concorrência de backlog. de priorização, roadmap, de coisas que são mais críticas para o negócio, às vezes. Tá bom. Então...

O objetivo dele é corrigir problemas de toda a ordem, seja eles de infraestrutura, seja problema de débito técnico que exista na aplicação. É isso aí. Por quê? Por quê? O que que motivou vocês a terem que fazer isso no lugar do engenheiro? Cara, a gente tem muitas aplicações aqui, claro, não deve ter tanto como talvez Itaú ali, mas a gente tem um volume alto de aplicações, legadas de certa forma, ou seja, muito antigas, que a cobertura de teste está baixa. Quem não tem?

Hã? Quem não tem, né? Quem não tem, né? Muitas dependências das aplicações desatualizadas, né? Porque, assim, às vezes a gente cria uma aplicação, ela tá lá rodando, fica lá rodando dois anos sem receber manutenção, e... no dia-a-dia, ela está atualizando o diversionamento. Aí, quando eu preciso fazer uma manutenção de alguma coisa que é crítica para o negócio, eu não consigo fazer porque eu preciso fazer upgrade, às vezes, do Spring Boot, porque aquela versão já não suporta mais, ou algum problema de segurança, ou até incompatível com alguma outra coisa.

e precisa fazer manutenção diariamente, né? E colocar isso no backlog dos teams, né, recorrentemente para poder manter isso atualizado, isso acaba concorrendo com o backlog de negócio. Ou seja, sempre vai ter muito mais priorização para colocar um botão que aumenta a conversão em 10% do que fazer o upgrade do...

da versão do Java dele lá. Isso, então assim, cara, gera bastante problema, né? Então é fricção, né, com o negócio para conseguir priorizar, né, com o produto em si. E isso você tem rodando? Oi? Isso já tá rodando ou não? Isso, o zelador? Isso. Sim, sim, tá rodando já hoje, tá em 70 projetos nossos aqui, né?

Só pra ter uma ideia, só essa semana ele abriu 300 PRs de correção de coisas.

E os chineses precisam recepcionar a PR para fazer a implantação, ou ele faz a implantação em nome dele? Sim, dependendo da aplicação, dependendo do tier da aplicação, o agente consegue abrir o PR e aí eu tenho outros agentes de revisores e eles conseguem...

conversar entre si e fazer o merge automaticamente da solução, tá? Em algumas aplicações que são tiers mais altos, eu preciso de uma aprovação humana para poder seguir com o fluxo, né? Então, assim, é... A gente ainda tem um gargalo na parte do cordilhevio, mas a gente está tentando resolver como algum tipo de controle de qual que é o nível de quicidade daquele pé, se eu consigo delegar ele para...

é um merge automático versus uma revisão humana aí no processo, tá? Então assim, a gente tá rodando bastante, em bastante projetos aí já, né?

O que você tem de back level que ele já tratou?

Se ele migra do quê para o quê? Cara, eu não diria que ele migrou de alguma coisa, eu diria que os principais hoje é fazer upgrade e resolver falha de segurança, ou seja, a gente usa GitHub aqui, né? Então, a nossa própria organização libera ali o DP da bot.

O que? Da bot? Dependabot. Ah, dependabot. Sim, dependabot, que é um produto do GitHub que, por exemplo, lista todas as bibliotecas que estão desatualizadas no projeto e todas as falhas de segurança conhecidas na comunidade sobre... o que você está utilizando em cima daquelas bibliotecas, tá? Então, assim, tem uma lista ali, assim, cada repositório tem uma lista gigantesca de files de segurança e o próprio agente está reduzindo essa lista, né? Ou seja, ele está atualizando a biblioteca e resolvendo as files de segurança.

Atualizando a biblioteca e resolvendo files de segurança, né? Ou seja, de certa forma, ele está gradativamente reduzindo a superfície de ataque que a gente poderia sofrer por causa de biblioteca desatualizada. Hoje eu diria que uns 30% dos PERC ele está abrindo é relacionado a isso.

E o desenvolvedor na ponta, dono do sistema, responsável por ele, ele tem recepcionado essas PRs? Tem recepcionado, mas a gente tem um desafio aí com os times ainda, tá? Então, é... Como que a gente tá tratando aqui, né, cara, pelo menos uma... algo que pelo menos tá dando certo por enquanto, tá? Cara, a gente não consegue entrar numa daily do time da Squad e falar o que que ele fez, né?

Então, a gente tá num processo aqui que, cada semana, alguma pessoa do time é responsável de ser o porta-voz do agente, né, pra diariamente reportar, olha só, a gente abriu tantos PRs, eu abri essa correção, eu pesquisei esse review, né, então alguém do time tá servindo de porta-voz semanalmente, né, pra poder, é...

funcionar no dia-a-dia, de tratar. E aí o tech lead, a liderança do time, no caso o tech manager, ele trata o zelador como se fosse um membro do time. Ou seja, o que que essa pessoa está fazendo no meu time? A única diferença é que ele tem um backlog próprio, diferente dos engenheiros humanos, que eles têm um backlog priorizado para o produto.

Então é isso que a gente tá fazendo dia a dia pra tentar funcionar até que a gente resolva o problema de não precisar dos engenheiros pra recepcionar, né? A gente quer tentar dar o máximo de vazão automática para o agente. Perfeito. Você tem uma ideia de mais ou menos o quanto o pessoal tem recepcionado? Tipo, metade das PRs? A maioria das PRs? Há poucas PRs? Olha, a minha taxa de emerging aqui do agente está em 70%.

Tá? Tá bem, mano. Tá. E 70%. Os outros 30% são... É... O agente delegou pro humano, né, e aí o humano acabou tendo que... É... Ou ele resolve o problema, né, ou ele fecha aquela lixo. Às vezes é mais barato fechar ela e muda a reexecutar. do que o engenheiro ter que tentar entender o que a gente tá fazendo pra resolver, sabe? É melhor fechar ela e mandar reexecutar na próxima, ou a gente acerta a solução.

Bom, esse 70% que você falou que ele vai lá e faz o merge, ele faz o merge, manda pro RAP e manda pro ambiente. Manda pra produção. É que dentro do nosso modelo aqui, né, a gente não tem modelo de release, né? Ou seja, tudo o que eu faço o merge na master, na default branch, automaticamente já vai para a produção, já roda o pipeline e deploy. Então, assim, a gente tem deploy contínuo 24 horas por dia, não acredita?

Nunca deu problema. Com a gente, não. Com o engenheiro, várias vezes. Porque o escopo tá delimitado, né? Então, assim, a gente tá trabalhando em esquema de escopo bem limitados aí de trabalho, né? Ele não tá, por exemplo, alterando o contrato de IPI, alterando o contrato de esquema de evento, né?

ele não tá nesse nível de atuação, então a probabilidade dele quebrar alguma coisa na produção é muito mais baixa do que o engenheiro que tá alterando esquema do Kafka e o outro tá alterando o contrato da API que tem dezenas de consumidores, então é mais difícil quebrar alguma coisa.

A minha pergunta aqui é mais na preocupação de eventualmente acabar mudando algum comportamento esperado da aplicação, ou ele ser tão intrusivo que ele mudou tanto o código. Que o cara lá que dava manutenção, ele já nem sabe mais como ele funciona. Ah, mas, cara, eu diria que isso já não tá sendo um problema de acreditas, tá? Cara, é...

99% do código aqui já está sendo escrito por IA, 100%, dentro da Creditas. Claro, com o engenheiro fazendo o processo, mas assim, cara, é o agente que está escrevendo o código já em todos os projetos. Seja ele autônomo, seja ele via Cloud Code, Codex da vida, está trabalhando. Então assim, eu diria que nenhum engenheiro hoje mais sabe exatamente o que o agente está codando.

Eles estão analisando muito mais o comportamento da aplicação do que o código em si, tá? E aí, basicamente, os agentes seguem nossas diretrizes aqui, né? A gente tem um conjunto de ADRs, né? Que é de padronização, de como deveria ser escrita cada coisa.

Então, os agentes mesmo que seguem algumas diretrizes aqui de estrutura de código, organização, né? Para não pirar na... não viajar aqui, né? Ou criar um padrão novo aqui de código, né? Você garante o harness dele ali e fala, ó, aqui é o seu limite de atração, trabalha nisso, seguindo esses patterns e vai ser feliz.

É isso aí. É... E eu achei curioso que você comentou que a própria IA tá implantando em produção. Até nessas implantações... Você tem o Yoma de Loupe, ou nem esses casos você tem? É... assim, dependendo do tier da aplicação, tá? Isso não é para todas as aplicações, depende do tier dela, a gente tem a IA fazendo plantação de ponta a ponta, tá?

É que aí está, no final do dia, para a gente, não se trata da IA fazendo processo de implantação, né? O nosso processo de implantação, ele é automático a partir do MERG. Então, o que a IA fez, né? Foi apenas fazer o MERG do PR. A partir de um Merge do PRG, a gente tem todo um workflow automatizado que manda para a produção sozinho, com zero intervenção humana já no processo. Então isso já acontece hoje no dia a dia dos engenheiros da Creditas, ou seja, eles não precisam ter uma intervenção manual uma vez que fazem o Merge.

Claro, dependendo do feature um pouco mais crítica, né, aí ele teria que acompanhar datadog, acompanhar métricas, né, pra saber se não quebrou alguma coisa crítica. Pô, é, tem muito monolito aí, não? Ah, monolito, cara...

A gente tem, cara, tem uns 3, 4 monolítrios ainda, mas eles são legados, tá? Então, não é o nosso corno, é da Creditas. Mas ele entra nesse mesmo processo, aí. É, os monolítrios não estão dentro do zelador, a gente não tem esse processo automático. Mas é assim, o monolítrio também entra no mesmo processo de fluxo automatizado, de deploy, tá?

Assim, isso funciona para 100% das nossas aplicações, não tem distinção, se é um microserviço ou um monolito, o processo de deploy e de plantação é exatamente o mesmo. Uma vez que eu faço o merge... o processo segue automático, mas eu não tenho, por exemplo, eu não tenho zelador atuando em monolítios, porque os nossos monolítios estão com data para morrer agora no início do próximo ano, então não vale a pena colocar a gente ali para ficar corrigindo coisas que não faz muito sentido, que vai morrer em seguida.

Então, eles estão basicamente nas aplicações que hoje a gente sabe que vai continuar, não aplicações depreciadas. Faz muito sentido você não gastar energia com aquilo que está respirando por aparelhos. Sim, você vê isso? Bacana. Agora, eu tô entendendo aqui que muito desses deploys é olhando para micro-serviços, então, por mais que ele faz essa intervenção automática...

É buscando uma intervenção mínima possível dentro do código que está sendo implantado. Mesmo que eu tenha um produto maior e que chame, que tenha, sei lá, 100 microservícios distribuídos, você está fazendo as mudanças por microservícios. Isso. O zelador, ele roda hoje por repositório, tá?

Então, cada repositório é um microserviço em si. Então, ele está dentro do contexto dele. Uma limitação hoje do agente, ele não consegue ainda atuar numa ficha ou uma correção que impacte dois ou três repositórios simultaneamente. Ele é muito delimitado. É esse repositório aqui, é essa biblioteca, é esse bug aqui, é essa aplicação. A gente tem essa... ainda não conseguimos gerenciar como que funcionaria. Até porque a gente roda no GitHub Action, né?

ou seja, no próprio repositório o processo, não existe uma aplicação central que faz clone de vários repositórios e tenta resolver a solução. Você tá usando a IA do Github, ou não? Não, eu uso o Bedrock. Bedrock? Sim, Bedrock, com open hinges aqui, como harness, né?

Open o que? Open renders. Ah, open renders. Agora. Perfeito. Só para eu ter uma ideia de grandeza... Qual que é o maior repositório que você tem? Em tamanho, eu me refiro. Em termos de quê? Em termos de quantidade de arquivos, tudo mais assim? Isso, quantidade de arquivo, tamanho em megabytes, por exemplo.

Cara, nem sei o que falar em tamanho de megabyte, nunca parei para olhar, eu diria que o maior repositório que o nosso agente está trabalhando hoje... seria os monohapps de front-end, de back-office, né? Aí a gente tem uma única aplicação, internamente eu acredito, que é um grande monohapp em TypeScript, né?

E aí eu tenho vários pacotes lá dentro ali que são módulos dentro do BackOffice, tipo o módulo para editar dados de cliente, o módulo para editar dados de garantia, o módulo para, sei lá, cobrança, né? Eu diria que esse é o maior que a gente tem aí pela natureza do processo, né? Em quantidade de arquivos, né?

quantidade de megabytes, não sei cara, não sei o que te falar, nunca olhei pra essa merda aí. Não, tá bom, tá tudo certo, porque... Eu tô entendendo que se você tiver que fazer uma mudança em um desses módulos dentro dele, você tem que deployar ele todo. Você não deploya só o módulo? Não, ele compila pontualmente o que foi editado e faz o deploy somente daquela parte que foi alterada.

Sai um hot deploy ali. Sim, ele tem um processo inteligente ali de hoteamento.

Eu perguntei porque a gente criou um produto aqui pra fazer descoberta de credencial exposta dentro dos repositórios e, se eu não me engano, eu não lembro se são 100 megas. que é o limite que o contêiner consegue suportar aqui pra fazer a varredura e aí se ele ultrapassa 100 megas ele não... ele estoura né

Deixa eu dizer que tá, deixa eu falar, 100 megas é coisa pra caramba pra um rap. Sim, bastante. E eu tenho uma quantidade de 3%. de... de aplicações no banco aqui que passa isso caramba aí tem que redimensionar aqui assim, você tem saldo que binário aí dentro?

Ah, e é todo código, bicho, todo código. Agora, se tá tudo em uso, é outros 500, porque a gente tá falando de aplicações que ele já tem alguns anos rodando. É, a gente teve que fazer esses ajustes no container E aí, quando colocam a gente pra moer ele Putz, naturalmente é grande, fica mais caro A brincadeira

É, cara, você tem um desafio aí diferente aí, com essa quantidade de projetos aí. Mas, assim, sobre esse ponto de código funcionando ou não, o código morto, né, o zelador também ele deleta código que não é usado, tá? E como que ele sabe? Por exemplo, código, eu posso ter uma classe de serviço dentro da aplicação.

que ela não está conectado nem na camada de eventos, nem na camada de API. Ou seja, ela está lá dentro e ele não está linkado com nada. Agora, se eu... Ah, beleza. ...conectar diretamente a camada de API, por exemplo, um endpoint, eu não consigo inferir diretamente, aí eu teria que olhar o datadog para saber se aquele endpoint está sendo utilizado e aí saber se eu poderia deletar.

Mas, de certa forma, eu consigo ainda fazer algum nível de limpeza de código. Nesse ponto, como a gente usa aqui a Kotlin, a nossa linguagem principal, tudo é tipado, tudo é referenciado, o Kotlin valida tudo, então a gente consegue tranquilamente remover aquele código sem impacto.

Boa, beleza, aí faz muito sentido mesmo. É, inclusive ele já removeu... Inclusive, já teve situação que ele removeu o código, né, que era... Que não deveria remover, né, que é... O time tava, por exemplo, a gente acaba fatiando uma entrega em vários pedaços, né? E aí a gente vai mandando um código pra produção, né?

e não necessariamente que ele pode ficar plugado em uma API, ou seja, eu só fatiei em várias empregas, né? E aí o agente foi lá e eu disse, nossa, tem uma classe de serviço aqui sem uso, vou deletar. Aí o time foi lá e mandou o próximo PR que era conectar aquela classe de serviço com o endpoint.

Cara, cadê? Não tem mais. Já tem uma situação similar aí, eu rolando nesses pontos aí. Ah, bem legal. Eu, quando me referi de ele não estar em uso, mas no sentido de uma funcionalidade que um dia foi construída por um propósito e com o passar do tempo deixado de usar.

por qualquer motivo, sei lá, aquela jornada foi por uma outra aplicação e aí o produto existe, a capacidade tá lá, mas o pessoal não usa mais, estão usando em outra plataforma. E aí acabou ficando, mas legal cara, e tem alguém que fica acionando a gente ou a gente entra em ciclos lá varrendo o repositório buscando confusão pra vida dele?

Não, é 100% autônomo, né? Então, assim, todo domingo ele roda um processo no próprio repositório e ele gera o seu próprio backlog, né? Então, assim, ele tem uns critérios ali de acessar, né? Ele acessa a dpdabot, acessa o datadog, acessa... análise estática do código e gera o próprio backlog, ou seja, a gente abre issues para cada problema no GitHub e a gente tem um limite de backlog. No nosso caso aqui, eu delimitei 10 issues abertas no backlog.

Simultaneamente, até para não inundar, porque se eu deixar ele sem o limite, cara, ele abre 300, 400 ish numa vez só, né? Então, se deixar... Ele vai curar o câncer no mundo aí, mas não vai dar no pé. Se deixar, ele viaja na ideia, né? Então tem um backlog ali que eu delimito, né?

Aí ao longo da semana, outro agente coordenador, né? Ele pega essas tarefas, envia para refinamento, e depois pega a tarefa refinada e envia para desenvolvimento, então ele fica meio que controlando com base no backlog, né? E aí, a cada semana, a gente vai reabastecendo o backlog novamente aí do processo, né?

A gente tá discutindo aqui justamente pra criar algo semelhante do que você tá comentando. E foi até uma grata surpresa quando eu vi a postagem. Falava, eu não sou o único doido aqui, tem um doido que veio antes, e deu bom, nesse orquestrador supondo. Ontem foi dia de Patches, certo? Então a Microsoft lançou lá uma pancada de atualização. Então tem atualização de STO, de SQL, de Outlook, e ao mesmo tempo eu tenho correções aqui de aplicação também.

Você tem Tradops aí, não? Ou é tudo Devops? Tradops. Tradops e Devops. Você tem ambientes rodando... usando máquinas virtuais dentro do seu ambiente ou é tudo esteiras de lâmpedas? Aqui, nosso arquissistema é 100% AWS, com cluster Kubernetes. né, e rodando docker, né, baseado em links, né. Containerizado em... Sim, dockerizado. Em RedHat, não? Ou nas BottleRocket? É...

Mas tá no céu também, hein? Porra! É diferente, né? Por exemplo... Cara, o Itaú tem muitos anos, tem muitos processos, demorou muito tempo pra começar a fazer alguma coisa com a AWS, cluster, nuvem, sempre foi muito desenvolvimento interno, né, também, então, é...

É um pouco diferente, né? É, aqui a gente tem um pouco de tudo. Então, a gente tem Bottle Rocket, eu tenho Container, eu tenho Kubernetes, eu tenho esse mundo aqui rodando, como eu também tenho máquinas que a gente chama de Tradops. onde sobe um servidor em Linux ou um servidor em Windows que tem uma série de aplicações, por que a aplicação foi construída assim, é os legados.

E eu tenho o legado também, que eu rolo no meu ambiente on-premises. Ah, é? Eu também tenho uma conta do AWS que tem umas máquinas virtuais em Windows, tá? Rodando várias aplicações internas lá em .NET Framework, mas assim, ele é um passivo que a gente adquiriu uma aquisição de empresa.

E o zelador mexe aí também, não? Não, não mexe, primeiro porque esse código só funciona em Windows, ele não funciona em Linux, o zelador depende de um ambiente Unix pra rodar. Fora o todo o licenciamento pra rodar essa máquina lá, que ela só funciona no Visual Studio lá. Visual Studio? É, eu acho que é isso.

E o outro ponto é que, assim, essas aplicações vão ser desligadas também no início do ano. A gente está no processo de derrubar elas porque não é a stack da acredita que a gente trabalha. Fora que a própria Microsoft já descontinuou essa tecnologia faz 10 anos. Ah, então, sou só eu que tenho que pegar a peça, né? É assim, o nosso desenvolvedor não trabalha com Windows aqui. A gente não tem máquina Windows, né?

E aí, essas aplicações, obrigatoriamente, eu preciso de Winters para desenvolver. Então, assim, a gente quer eliminar isso do nosso parque quanto é. E deixar tudo rodando lá no Kotlin. Tudo rodando no Kotlin. É, assim, a gente tem algumas coisas ainda que a gente criou novas aqui com .NET Core, né? Mas, assim, são coisas pontuais, né? Mas eles funcionam em Dockerizado também, né? Então, tá tudo bem, né?

Roda na máquina Linux, Mac tranquilamente. Você comentou um negócio aí que me gerou uma curiosidade, por que o ecossistema Windows não fazer parte da arquitetura Algo, ainda acreditas? Mas por que que, supondo que fosse, eu entendi aqui na tua fala que o zelador roda necessariamente no ambiente Linux.

Ele não é um ecossistema de agentes que você fica abatendo o repositório e fazendo essa barridura e gerando PR? Por que você precisa de um ambiente Linux para isso? É... porque, assim, ele precisa... ele precisa compilar a aplicação Compilar o quê? Ele precisa compilar a aplicação e rodar toda a bateria de teste Então, se ele faz uma edição, ele precisa rodar todas as fichas de teste

E isso está rodando num container Linux e as nossas aplicações conseguem rodar tranquilamente. Já as aplicações do .NET, eu preciso de uma máquina exclusivamente Windows com os pacotes específicos da Microsoft para funcionar. Entendi. Então, você não está só fazendo a correção, você está fazendo um teste funcional também na aplicação. Sim, sim, sim. Em cima da correção que ele fez. Sim, toda a correção, tá? Toda a correção que a gente faz, existe teste que ele faz para saber se a aplicação compila corretamente, se todo o link da aplicação está ok, se todos os testes, testes de integração, testes de contrato, testes de componente, né?

Tudo que estiver de teste dentro da aplicação, ele garante que está rodando para garantir que a hora que ele abre o PR para... para ser revisado o sistema de diálogo, cara, já passou todos os critérios aqui, né? Tipo, a gente não faz uma correção deliberada lá e espera que nada queirou. Que funcione. É.

Por isso que a gente desconfia bastante no processo de enviar isso pra produção, né? Sem grande controle de acompanhamento. Boa. Então, toda aplicação tem um teste de integração, por exemplo? Não toda aplicação, as aplicações mais críticas tem teste de integração, as aplicações menos críticas acaba ficando opcional para o time de criar, mas teste unitário 100% tem.

Beleza. Então, o teste unitário que não tiver também, cê delega lá pra gente fazer e chupeta. Agora, o teste de integração, cê não confia na gente pra ele fazer esses testes. Depende, a gente tem dois níveis aqui de teste de integração, tá? Eu tenho um teste de integração dentro da própria aplicação, que eu tô, certa forma...

Fazer um processo mais complexo de caixa preta, mas eu não estou batendo em serviços em si, ou seja, a própria aplicação está mocando todo... Mocando não, mas eu tenho uma camada delimitada ali de testes, e esse aí a gente consegue executar. Agora, eu tenho uma outra categoria de teste de integração que é um pouco mais complexa, ou seja, eu estou testando 10, 20 aplicações para saber se a jornada inteira de contratação de um produto quebrou ou não quebrou por causa daquela alteração. Esse tipo de teste de integração, a gente, gente do end, a gente não delega para o agente, a gente não consegue delegar esse comportamento.

E eu delegar isso para a gente, eu tornaria o processo muito caro. Imagina só, o agente ele abre 15 vezes mais PRs do que um engenheiro. Se para cada pé eu tiver que rodar uma bateria de ponta a ponta, eu bloqueio o nosso ambiente.

Bacana. E aí eu tô entendendo que como você tem um padrão de stack, você, no teu ecossistema do gelador, você tem alguns agentes especializados, algumas skills, mas não tem muita variedade de sabores porque... você tem uma arquitetura Alvo definida com plataformas de desenvolvimento pré-definidas também. Sim, e isso acaba reduzindo bastante a nossa complexidade aqui, tá? Então, o nosso Opaque, nossas aplicações são bem delimitadas no formato que elas trabalham, né?

e a quantidade de stack é bem reduzida, né? Tipo, hoje, o padrão nosso é Kotlin, né? E aí a gente tem algumas aplicações em TypeScript. dentro do nosso processo e aí a gente tem algumas aplicações perdidas, acredita legados que estão algumas em PHP, outras em Ruby, outras em Elixir, Go, mas elas estão muito em alguns pontos isolados porque elas foram, sei lá, decisões ruins do passado que ficou até hoje e tá difícil de matar.

Entendi, bacana. É legal, cara. Você tem um desenho de workflow das etapas do que vocês fazem, ou não? do agente? do zelador sim, está no artigo, na verdade eu tenho as etapas ali que eu tenho a etapa de discovery Eu tenho a etapa de descobrir, depois uma etapa de refinamento, a etapa de desenvolvimento e depois eu tenho um loop de feedback, de revisão de código, para um outro agente fazer a revisão de código para garantir que...

O código que está aqui.

E tudo usando o BottleRocket com o teu Harness, né? É isso aí. Isso. Aí, o que tá fora do zelador, tá? CodeReview. O zelador não faz CodeReview do próprio código. Então a gente usa uma outra aplicação, tá? desenvolvido internamente, que é concorrente de um Code Rabbit da vida. Não sei se você conhece o Code Rabbit. É um SaaS no mercado com solução de Code Review automatizado por IA.

A gente pegou uma solução Open Source, colocou ela internamente e a gente tem o nosso próprio modelo de Code Review automatizado. Então, a gente tá calibrando, tá funcionando muito bem inteiramente aqui, né? Mas a ideia é tirar o gargalo do Code Review humano aqui e delegar pra uma IA também e fazer o processo, né? E aí, tanto o zelador quanto esse outro agente de Code Review, eles estão o tempo inteiro se conversando, né?

Mas eles vão se retroalimentando para poder fazer os ajustes do que ele entender se é necessário. Do que tem necessário até o PR ficar 100% aprovado, né, para poder ser emergiado. Tá. Você tem ideia do quanto custa cada ciclo desse, Sérgio? Cara, eu tenho os custos por fase aqui, tá? Mas eu acabo não olhando muito custo por fase, eu olho custo por PR mergulhado.

independente da complexidade. No começo, lá para agosto, agosto, setembro, o custo estava mais ou menos 10 dólares. para cada correção que o agente fazia, tá? Para uma correção? Uma correção, 10 dólares, ou seja, ele rodou... ou seja, eu pego o custo total que eu tive de modelo, né? Tanto descobre, refinamento e tudo mais ali assim, pego aquilo ali e divido pela quantidade de PRs que eu mandei para a produção, tá?

E isso tava dando 10 dólares aí, tá? Isso no primeiro modelo ali, a gente não tava muito preocupado com custo e tudo mais, e mesmo se eu escalasse pra toda empresa, ainda assim eu estaria dizendo que, por exemplo, só em agosto eu gastei 10 mil dólares, por exemplo, com o congelador, tá?

Eu gastei R\$10.000 e aí, cara, o preço do engenheiro, o custo do headcount. De um, claro. Não, perfeito. É que aí eu tô entendendo que o teu mato não é alto. Porque você tem uma stack, por mais que você tenha algo que você trata como um legado, você tem uma stack definida ali e você procura trazer todo mundo pra última versão possível.

E quanto menos distante ele está na versão mais up-to-date, menos intervenção você vai precisar fazer nos códigos. Então a mudança é menor. Sim, sim. Ou seja, eu tenho as plataformas e a gente o tempo inteiro garantindo que a aplicação está up-to-date.

Mas, assim, isso era o custo agora, tá? O custo, por exemplo, na semana passada eu fiz alguns outros benchmarks ali com outros modelos, com agentes, agora que eu tenho o fluxo rodando já bem azeitado, né, eu comecei a testar outros modelos, né, da Bedrock, né.

E assim, hoje o custo para abrir um PR tá a menos de um dólar.

Hoje eu custo menos de um dólar para abrir um pé, para você ver. Até porque você tem menos problema para ele corrigir, né? Não, assim, eu tenho mais problema para ele corrigir, né? A questão é que, no começo, eu optei por usar modelos mais sofisticados.

para gerar aprendizado mais rápido. Ou seja, eu não queria ficar ali pulindo pulindo o prompt e pulindo o workflow do agente. Uma vez que eu tenho agora isso aqui tudo funcionando, orquestrando, ok, agora eu consigo pegá-lo só. Para essa mesma tarefa aqui, eu quero que você execute ela para dez modelos diferentes para saber qual que é o resultado.

E aí com isso eu consigo, ok, eu consigo usar esse modelo aqui que é 10 vezes mais barato e esse modelo aqui que é 20 mil vezes mais barato e eu tenho a mesma qualidade do que o modelo, ou uma qualidade muito similar, né ao que o modelo mais caro estava fazendo.

Então hoje eu consigo fazer isso aí, então a gente fez a troca do modelo, né. E aí agora eu consigo reduzir o custo drasticamente. E isso permite que agora eu consiga escalar para a empresa inteira sem aparecer uma surpresa aí na fatura.

A gente fez um exercício desse, só que a gente percebeu aqui que os modelos mais baratos ele reduzia bastante a margem de acerto. Então, a própria AWS lá, ela tem um security swarm.

Olha, tem uma taxa de assertividade ali, principalmente quando ele procura vulnerabilidade, é muito bom. Melhor do que tudo que a gente já viu. Só que... Bicheca de salgado. É um pouco daquelas conversas de fable versus non-fable, né? É, é que assim, é que a gente não tá usando nenhum modulo de antrópica aqui no zelador, tá?

Tipo, a gente começou com GLM, GLM3, tá? O GLM é chinês, né? É chinês, né? Começamos com o GLM3. O custo alto, ainda assim, o custo foi alto muito pela pela limitação da bedrock com a GLM, que a bedrock não consegue usar a camada de cash do GLM. Aí meio que os custos chegaram, por exemplo, a 10 dólares por...

processo aqui, tá? E agora a gente tá usando o chat GPT-SOL, tá? A última versão que é um dos modelos de fronteira também da...

E essa camada, sim, ela tá usando a camada de cache, ela consegue usar o cache no VIPEDROCK também, e os custos estão drasticamente baratos. Então assim, hoje eu tô usando o... O modelo Sol, com um custo de quase 15, 20 vezes mais barato do que o GLM. O que a gente faz aqui é o seguinte, às vezes eu coloco um modelo mais sofisticado para fazer o...

refinamento e o modelo é um pouco mais barato, mas com uma qualidade muito boa para fazer o desenvolvimento do código. Nesse caso a gente está usando o sol e a gente fez alguns testes aqui com o GLM 3.5 também O VLM 3.5, cara, ele foi o melhor modelo que a gente encontrou aqui, de teste, ele encontrou realmente falhas de segurança no código que os outros modelos não encontraram.

Ele é um pouco mais caro em si, via Benchmark, só que a gente tá conversando agora com a ZEI, pra usar o modelo diretamente a gente tem a camada de cache mais barata.

Tanto que o GLM 3.5, ele tem um problema, um problema não né, ele tem um ponto crítico aí que ele não tem controle de, ele não tem guarda-reios de segurança né. Ele não tem base de rede de segurança, então, teoricamente, ele é um Fable sem controle do que ele pode fazer.

É um favor sem portão. É um favor sem portão, bem isso, cara. Tanto que a gente teve que... Cara, isso é muito louco isso aí, cara. Não sei se você já tentou aí, mas... A gente teve que assinar um termo de compromisso com a AWS que a gente não usaria esse modelo pra...

pra, sei lá, outras coisas aleatórias aí, que não seja pra alguns fins específicos aqui. Aquela coisa que o povo tem cachorro bravo. que vive sem corrente pode passar a mão, por sua conta é isso mas minha recomendação é que não é bem isso, né é, o nosso time tem usado esse modelo aí pra fazer...

pen-teste internamente na credita, buscando falha de segurança, né? Nosso time de security. De tão bom que esse modelo é.

Bacana, eu tô vendo o desenho aqui, você tem a etapa do discover e eu tô entendendo que o discover varreu seus repos em busca de vulnerabilidade. utilizando os modelos que você comentou, o arrefinamento, ele...

vai estar necessariamente identificando o que na prática existe ou não, certo? Isso. Por exemplo, no Descobre, a gente identificou que... tal biblioteca tinha uma falha de segurança, ou existe uma falha de segurança no código por alguma razão específica, a gente abre uma isho com as informações do que a gente encontrou.

O processo de refinamento, a gente abre uma sessão exclusivamente com a gente, com base naquela issue, ele vai procurar evidência dentro do código. se realmente isso ali é uma falha de segurança, é um problema e não só isso, ele vai traçar uma estratégia de plano de como é que ele resolve aquele problema.

Ou seja, essa aqui é a estratégia para resolver esse problema, ou seja, é a estratégia para resolver essa issue aqui. Então ele vai criar um plano de execução, com tarefa A, B, C, D, o checklist, critérios de aceites, de validação, ou seja, com base nisso aqui, aí depois eu mando para o agente de execução, tudo de certa forma mastigado do que ele precisa trabalhar.

Então é isso que o refinamento faz, ele traz uma estratégia de execução para aquela tarefa. Boa. A Inés vai estruturar e vai gerar uma PR. É por PR que você faz uma implantação? Por PR, assim, cada refinamento é uma isho, e aí cada isho é um PR separado também. Ah, você gera uma PR por isho?

Eu gero uma PR por isso. Eu crio uma ish pra cada item que eu encontrei no meu backlog. Tá, cê não gera uma bundle de, ah, eu tenho três, dez ixos. Corrige os dez e gera uma PR. Cê gera uma ou uma? Uma ou uma? Por isso que os dos corpos são bem delimitados, né? Tá bom. E o orquestrador, ele faz o quê, então? Se você faz uma a uma sempre? É... O...

O orquestrador está controlando o whip e os workflows, ou seja, ele roda, por exemplo, a cada três horas. E ele verifica, olha, tem tarefa que precisa ser feita, descobre, né, então ele, descobre não, tem tarefa que precisa fazer refinamento, então ele pega uma tarefa de refinamento e inicia um workflow de refinamento.

Ou seja, terminou o refinamento, ele deixa o backlog lá guardado. O orquestrador também pode verificar, olha só. Tem alguma tarefa em execução? Eu posso trabalhar com algum pé nesse momento? Posso. Se eu posso, eu vou pegar uma tarefa que já foi refinada e ele vai promover ela para a execução. Então, no final, o orquestrador está garantindo que eu tenho os whips garantidos aqui.

Até para não ter, por exemplo, múltiplas execuções, ou seja, eu não faço 10 refinamentos simultaneamente, eu faço refinamento em série, e o orquestrador que está gerenciando essa cadência. A mesma coisa é o desenvolvimento, eu não faço vários PR simultaneamente, eu faço um PR, eu trabalho um PR por feixe.

Por que? Porque senão eu estouro o limite de rate limit da bedrock. Ah, é pra gerir o rate limit. Pra gerir o rate limit do computador. E acaba entrando em conflito, imagina só. Eu abro 10 PRs que alteram o mesmo arquivo. Vamos supor, tá? A gente vai começar a se perder, então é melhor que ele trabalhe um a um, de forma sequencial, do que de forma paralela ali, para evitar esse problema, né?

Então o orquestrador meio que tá acompanhando esse processo, né. E aí que tá, ele tem outras tarefas do tipo aqui. Olha, tem... o agente ele revisou, né, fez alguns comentários no PR de correção, eu preciso estartar agora a correção, ou o build quebrou, alguma coisa assim, eu preciso estartar uma...

agente para resolver o problema do build, então ele faz uma série de controles aqui para garantir que a workflow está funcionando. Ele funciona como se fosse uma liderança de time. Entendi. Então, na verdade, a ordem das setas não é bem assim. O orquestrador aqui, ele interage com o refinamento. É, o orquestrador ele tá em tudo, né? Ele tá em cima, né?

Ele tá aqui, trata discovery, trata refinamento, trata desenvolvimento. Trata desenvolvimento, sabe? É que o processo aqui acaba funcionando mais no dia-a-dia, é simples, porque uma vez que eu abro o discovery aqui, ele já abre refinamento, né, e aí o orquestrador me gerencia.

Mas na prática hoje eu tenho o orquestrador olhando pra tudo, né.

Carna, bem legal, né? Tá rodando há quanto tempo, já? Desde... desde junho. Junho? Julho, julho. Desde julho. Tem uns quatro meses aí. Tem uns quatro meses aí, né? É... Ele ficou um mês parado, mais ou menos, por causa que... Eu estava tocando essa iniciativa, a cabeça estava muito ocupada com outras coisas, não consegui. Mas, cara, no geral ele está rodando muito bem. Agora a gente expandiu ele, está com 70 repositórios. E aí só em uma semana ele abriu dezenas de soluções aqui já.

A ideia é que até o final do ano a gente faça mais alguns testes com ele e na virada do ano ele deveria estar em pelo menos 90% dos nossos projetos rodando. Mas tudo focando o Kotlin ainda. O legado você não vai conectar nele. Não, o legado não. Só a parte de Kotlin.

E aí assim, em paralelo, a gente tem outras iniciativas aqui adicionando novas features ao zelador, tá? Então assim, a gente tá fazendo testes aqui que... do zelador criando features dentro dos projetos mesmo. Criando o isho? Hã? O zelador criando o isho? Não, não o zelador criando o isho.

feature, mas o time, por exemplo, pegar alguma coisa no board deles e delegar isso à execução para o zelador e não ele executar. Ah, entendi. Criando feature. Isso, isso. Criando feature. Ah, eu escutei criando issue. Tá acabando esse problema? Tá arrumando mais problema pra você, pô? Não, não. Criando feature, né? Por exemplo, cara, o time vai lá, faz o refinamento de uma tarefa, né?

Tem que criar um endpoint XPTO aqui pra, sei lá, tal coisa. Alguns times estão fazendo alguns testes de pegar essa especificação, criar e delegar isso para o zelador executar e está fazendo alguns testes funcionais disso aí. A gente também tem outras iniciativas aqui, usando o Zellator também, pelo time de produto. Eles estão monitorando métricas de negócio, o Datadog, usabilidade na aplicação, né? Tipo, a gente tem...

Algumas soluções aqui de Datadog e de Hotjar que gravam telas de comportamento do usuário, sobre rate limit, rate click e o que o usuário está fazendo na tela. E eles estão fazendo alguns testes para o agente do zelador consumir essas informações de melhorias e propor alguma melhoria de usabilidade na tela e acompanhar as métricas para saber se melhorou ou não.

A gente tem outras formas de trabalhar aqui que estão surgindo, né? A gente começou com o zelador, o zelador é um codinome, só que a gente deu porque ele começou fazendo só tarefa de manutenção, né? Mas a ideia dele, cara, é evoluir para ser um desenvolvedor de software completo.

Né? E aí você inspetou... Falando com tudo... O fichário complexo é o mesmo, tá? Trazer a ideia de B-Med e botar ele pra moer. Sim. Legal, cara. Parabéns, ficou bem bacana e eu acho que resultados bem interessantes. Independente da proporção da empresa, eu acho que

com o objetivo de, partindo de um discover, fazer as correções de ambiente e ele estar hoje em 70% do parque. E tendo uma boa adoção dos engenheiros em aceitar as PRs, cara, isso aí... Mitiga a vulnerabilidade, reduz o custo da empresa. Um negócio sensacional.

Foi você que construiu o zelador? É, sim. Tarefa de final de semana. Tarefa de final de semana aí o pessoal não dá o devido valor, pô. Oi? Se você chega lá pros caras e fala, não, foi uma tarefa de fim de semana, que o pessoal não dá valor. Não, mas foi... Não, entendeu? É... Muita massa cefálica, aí... Não, assim, mas foi muita coisa pensando ali, assim, né? E aí... E aí eu fiz ele com agentes ainda, né?

Eu tava com um período aqui, né... na época, fazendo vários experimentos assim, e eu tava com o Fable quase que limitado. Então eu comecei a fazer várias experimentações, então basicamente ele surgiu com o Fable. Como ideia, como estrutura inicial, né? E aí dali ele foi ganhando mais corpo, né? No processo.

Você faz o que na Acreditas? Eu nem perguntei. Cara, atualmente eu sou de Chinga e Xundini aqui. Eu olho para... Normalmente eu olho para a empresa inteira, né, em si aqui. Legal. O distinguisher, ele é similar ao que a gente tem aqui, que a gente chama de especialista 3.

Assim como tem o Staff Principal de Stimulation, aqui é Spec 1, 2 e 3. Spec 1, 2 e 3? É, pode ser, hoje eu não fico alocado basicamente em nada, eu sou livre dentro da empresa, eu acabo, estou na mesma posição do diretor aqui dentro.

É, não, o SPEC 3 aqui ele é equiparado a superintendente. Coordenador, gerente, superintendente, SPEC 1, SPEC 2, SPEC 3. Aí, diretor, ele já passa... é esqueci como é que chama quando ele passa a responder em nome da empresa inclusive é com responsabilidade civil. VB? Hã? É VB? Não. Não, VB ainda tá pra cima. Ah, porque Correio... É legal isso. ...porque Correio Civil, pelo menos o que eu conheço, é só quem tá no... não é nem mais CLT, né? Ele já é... Isso. ...sotário, né?

Perfeito. Estatutário. É isso que eu tava tentando lembrar o nome. O diretor já passa a ser estatutário. Ah, tá. Aqui o diretor aqui não é estatutário, né? Aqui só o VP acaba sendo estatutário.

Você é celetista aí, então? Sim, sou celetista, isso, mas na...

E nessa estrutura que vocês têm aí, tem alguém acima de vocês, seletista ainda, ou já é o VP? Não, acima de mim só tem o... Só tem o sitiow da empresa, na verdade.

Aí é só o CTO. A gente tem VP também, só que dentro da minha estrutura eu não tenho VP entre a camada que eu tô e o CTO.

O VP estaria debaixo do CTO? Estaria debaixo do CTO ainda. Ah, é diferente daqui. Porque o CTO se leve.

A nossa estrutura aqui é ao contrário, porque vem... Aqui, em nossa casa aqui, só o C-Level é assina, é... Assina com a... em nome da credita. Coisas complexas perante ao Banco, perante o Banco Central, uma série de coisas assim. O VP, ele responde civilmente também, porque ele é estatutário.

representa em algumas coisas assim, mas a atuação dele é limitada ainda, né? Ele responde pro CTO ou responde pro CEO, né? Legal. Bacana, Aurélio. Cara, quero agradecer aí teu tempo e coloco à disposição se quiser tratar algum tema específico aí. Não quero roubar mais do teu tempo.

É dado que a gente deu o horário aqui. Não, tranquilo. E, cara, obrigado aí por chamar aí. É legal trocar ideia com alguém. Cara, se avançar alguma coisa aí, me avisa. Eu queria saber se foram desafios aí, né? E eu devo colocar mais algum outpost do zelador, né?

De próximas semanas aí. Porque a gente avançou bastante em termos de curso, em termos de processo, e eu acho que é legal também divulgar as próximas etapas aqui de como a gente avançou, né? Eu acho que tem muita coisa que eu conversei com você aqui, né? Cara, aqui está um pouco diferente de quando a gente lançou o ProVet, né?

Não, perfeito. E tem muita oportunidade. E o que eu acho que mais chama atenção é que pelo que você trouxe foi uma iniciativa individual, nem teve um time para construir isso, foi só você, certo? É bem isso aí, não teve uma iniciativa individual não.

Achei bem bacana. Beleza Aurélio Obrigadão Até mais Tchau, Muito obrigado. Bom dia para você.
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>
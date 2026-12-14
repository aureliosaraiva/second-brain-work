---
title: "[IMPORTANTE] - Falha PHP (Dexter e ecossistema)"
date: 2026-10-22
datetime_madrid: "2026-10-22 15:21"
datetime_brt: "2026-10-22 10:21"
source: notion-meeting-notes
notion_page_id: 401ed3be185b819f888fe390185e3282
notion_url: "https://app.notion.com/p/401ed3be185b819f888fe390185e3282"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: false
transcript_words: 0
raw: _raw/reunioes/2026-10-22_importante-falha-php-dexter-e-ecossistema/notion-185e3282.md
raw_id: reu-2026-10-22-importante-falha-php-dexter-e-ecossistem
---

# [IMPORTANTE] - Falha PHP (Dexter e ecossistema)

## Resumo

<p>
### Tarefas

- [ ] Analisar se há casos de multipart nas APIs para identificar pontos críticos
- [ ] Implementar filtros nas camadas de proxy (Buzz e OpenBenefits) para bloquear requisições maliciosas antes de chegarem ao PHP
- [ ] Normalizar e bloquear qualquer tentativa de multipart fora do esperado (apenas CSV deve ser aceito)
- [ ] Acompanhar e resolver pontualmente bloqueios que possam ocorrer no consignado

### Bloqueios

- <b>Migração do Dexter extremamente difícil</b>
  - Dexter usa versão antiga do PHP que não existe mais na comunidade
  - Tentativas de atualização (mesmo pequenas) causam falhas de compilação
  - Dependências do PHP não compilam
  - Estrutura do código Laravel desatualizada
  - Tentativas de migração para PHP 7.4 falharam após meses de esforço
  - Se a imagem base Docker for perdida, a aplicação não funcionará mais
- <b>Falta de clareza sobre a vulnerabilidade</b>
  - Não está claro o que está sendo explorado (PATH, READ específico, etc.)
  - Necessário entender melhor para definir estratégias de mitigação
- <b>Reescrita da aplicação é complexa</b>
  - Alternativa de reescrever parece complicada

### Progresso

- <b>Isolamento do Dexter na infraestrutura</b>
  - Dexter foi isolado o máximo possível, trazido para a infraestrutura do núcleo
- <b>Mapeamento do ecossistema</b>
  - Identificadas aplicações proxy: Buzz e OpenBenefits
  - OpenBenefits fornece APIs para empresas DH e Totos (camada de autenticação)
  - Aplicações da ponta estão em Kotlin (exceto Buzz, possivelmente Groove)
- <b>Estratégia de mitigação definida</b>
  - Filtrar requisições nas camadas proxy para impedir exploração
  - Bloquear uploads que não sejam CSV (sem imagens ou outros formatos)
  - APIs são REST com uso pontual de multipart (upload de CSV, payloads admin)
  - Impacto de bloqueio temporário do consignado é baixo (não gera muito lucro)
  - Bloqueio não afeta cartão de benefícios
</p>

<p>
<p />

<p />
</p>

<p>
<p />

A gente, desculpa, cheguei e tava com outro colo externo.

Então, que madra vira, né?

Não, se eu tivesse escrito novo consanguinado ali já era, eu já teria sido o alvo de...

E... Acredito que esse bicho é uma coisa que... Sabe, não sei.

Não! Nem menino!

O Dex é quase, é bem difícil fazer a migração, tá? Ele tá usando uma versão do Docker, que roda aquela versão do PHP, que ela nem existe mais na comunidade. E toda vez que a gente tenta subir, nem que seja uma versão pequenininha pra cima, ele já não compila, já não funciona. Ou seja, tanto é que se a gente perder a imagem base que foi utilizada, por isso que ele tem um Lister ali, de outra própria base de compilação, a aplicação já não funciona.

Porque assim, aí eu tenho umas dependências aleatórias lá do PHP, que elas também não compilam. Fora toda a estrutura de código do Láfaro... que está desatualizada também há algum tempo, então eu fiquei alguns meses tentando fazer o update dessa daí, tentando subir para o 7.4 e eu não consegui.

Eu falhi miseravelmente nesse processo, tá? Então, é bem complexo. E aí, o que a gente fez foi tentar isolar o Dexter o máximo possível dentro da infraestrutura, trazendo para a infraestrutura do núcleo, né? Em si. Só que aí a gente tem algumas aplicações que elas servem de proxy aí, como a gente comentou, né?

Tem o Buzz aí. E não só o Buzz, eu lembrei que tem uma outra aplicação chamada OpenBenefits, que também serve de proxy para o... para o Dexter, tá? Essa parte de OpenBNC são as IPAs que estão fornecidas para as empresas DH e Totos, né? Elas que usam essa camada de autenticação. Essas aplicações da ponta, elas estão em Kotlin já, né?

Exceto o buzz ali, que se não me engano eu acho que é o groove, acho que é isso, não lembro agora exatamente, né? Eu não sei, assim, reescrever me parece complicado, mas eu queria saber o que a gente poderia fazer, por exemplo, nessas camadas que são prox, se a gente consegue filtrar alguma coisa ali que impeça chegar até o PHP com a vulnerabilidade.

Tipo, eu não cheguei a entender na vulnerabilidade o que que tá sendo explorado, sabe? Se é algum PATH, algum READ específico, né? Saber o que que a gente pode mitigar, né? Chegar a essa informação até a aplicação.

Então, seria mais ou menos duas partes.

Eu teria que dar uma analisada aí, se a gente... se tiver multiparty deve ser pouquíssimos casos, né? Você tá falando de APIs, basicamente REST, né? Então, a inscrição em um DPI, elas geralmente estão muito pontuais, tipo do português H, alguma coisa que vem do admin, o payload de CSV, coisas assim, nessas estruturas. Tirado isso, é tudo IP address padrão. Então daria pra gente filtrar e normalizar algumas coisas aí, e aí rebloquear qualquer outra coisa aqui.

Qualquer outra tentativa de multiparte em alguma coisa fora do esperado, né?

Ah, me parece ok o side effect, mesmo que ocorra um problema no antecipa, acho que o impacto aí ainda é baixo. Tipo, nessa... nessa conversa.

É, e a gente não recebe imagem, não deveria receber .x também, então qualquer coisa diferente de um CSV deveria ser bloqueado praticamente.

É, mas é que pode ser que isso seja rolando do consignado, tá? Assim, na minha opinião, acho que dá para manter o bloqueio agora, a gente acompanhar e resolver pontualmente onde que foi, sabe? Porque assim, diferente do modelo anterior que tinha o consignado, o consignado causava impacto financeiro para a gente ainda, né?

Eu bloquear o consignado temporariamente por duas horas porque alguém tentou ali, isso não vai causar um impacto financeiro pra gente, porque assim, é um produto que nem gera tanto lucro assim, tem uma taxa ali que a gente ganha por um ou dois dias, mas assim.

a RGVALI identifica e resolve e a pessoa tenta novamente. Não me parece um problema tão grande. E isso não impacta cartão de benefícios.

Um, dois, três, quatro...

Você vai ficar sozinha então? Vou. Vai. Vou sim.

Ah, peraí. Quer? Não, não consigo. Ah, tá bom. Estou achando que era duas da tarde ainda.
</p>

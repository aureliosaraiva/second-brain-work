# ð Observações  

 abr. 30, 2026

## Rentals x Backoffice

convidado [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Wendel Tarlley](mailto:wendel.silva@creditas.com) [Mathias Dantas](mailto:mathias.dantas@creditas.com)

Anexos [Rentals x Backoffice](https://calendar.google.com/calendar/event?eid=NG80MjJxZzZsNDA4ZjczaGV0dW42ZXQ1N2YgdGh5YWdvLm5lbWV0aEBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?usp=drive_web&tab=t.v4xpbk3z8mfw) [Gravação](https://drive.google.com/file/d/1CHUbMQqDZBQD5qVlD5bdsEz4YQenNs1F/view?usp=drive_web) 

  
  

### Resumo

O alinhamento sobre a estrutura do monorepo Backoffice Platinform consolidou padrões para módulos, permissões e autonomia operacional.  
  
**Estrutura do Monorepo**  
O desenvolvimento do novo módulo deve integrar a estrutura monorepo existente para aproveitar componentes compartilhados e infraestrutura padronizada. O reaproveitamento de clientes e schemas garante eficiência técnica e integração automática.  
  
**Gestão de Permissões**  
A autorização utiliza roles e permissões gerenciadas centralmente, com integração para APIs externas. A equipe deve solicitar a criação de grupos específicos para habilitar acessos via service desk.  
  
**Processo de Implantação**  
A equipe possui autonomia para o desenvolvimento inicial via estrutura automatizada de pastas. A habilitação de menus e botões de acesso requer alinhamento com a equipe responsável pelo proxy.

  
  

### Próximas etapas

  - \[O grupo\] Criar Grupo AMP: Solicitar ao time AMP criação de grupo específico Rentors. Abrir ticket M para formalizar o pedido.
  - \[O grupo\] Criar Módulo: Criar a estrutura básica do módulo Rentors rodando o comando apropriado. Abrir PR e enviar a estrutura para produção sem código adicional.
  - \[O grupo\] Habilitar Menu: Falar com o time CJ Tools para habilitar o botão/entrada de menu do módulo Rentors no backoffice. Definir os grupos de permissão para visualização.

  
  

### Detalhes

  - **Estrutura do Projeto Backoffice Platinform**: O projeto Backoffice Platinform é um monorepo que contém todos os módulos de backoffice de diversas áreas da empresa. O desenvolvimento de novos módulos, como o "rental", deve ser realizado dentro da estrutura já existente, aproveitando toda a infraestrutura padronizada, o que elimina a necessidade de subir novas aplicações ou criar infraestrutura separada. Os módulos são organizados em várias separações, incluindo "share" (para itens compartilhados entre a aplicação e o BFF), "BFF", e camadas para serviços e APIs ([00:00:56](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.xognj9ud0et8)).
  - **Reaproveitamento de Módulos e Componentes Compartilhados**: Os pacotes no monorepo podem ter cruzamento entre eles, permitindo o reaproveitamento de componentes ([00:03:10](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.lxzonkhv0rw)). É possível importar clientes de outros módulos, como o módulo de "person", para aproveitar \*endpoints\* já prontos, o que garante que atualizações de \*schema\* e novos dados estejam disponíveis automaticamente ([00:02:06](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.2tlxlwj73wku)). É mais interessante usar os \*clients\* prontos, pois eles já incluem os \*schemas\* definidos ([00:03:10](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.lxzonkhv0rw)).
  - **Utilização de Schemas e Componentes de Interface**: O módulo de "person share", por exemplo, expõe todos os \*schemas\* de person para uso ([00:03:39](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.uxlwz3u26jng)). Além disso, o pacote de "person" também expõe painéis React prontos na interface, que podem ser instanciados passando o \`Person ID\` e a \`Version\`, renderizando um formulário completo com os dados da pessoa, o que permite o reuso de componentes ([00:04:45](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.vcbqunugpso6)).
  - **Implementação de Autorização e Permissões**: A estrutura de autorização está basicamente pronta, e os grupos de permissões podem ser mapeados e criados no módulo de configuração, relacionados ao produto da equipe ([00:05:48](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.o4ov4qgcskso)). As permissões são definidas durante o desenvolvimento, especificando na API qual permissão é necessária para acessar uma determinada rota ou \*endpoint\* ([00:07:40](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.cr98h28fqooi)). Existe um \`permission guard\` para o front-end, que controla a exibição de componentes na tela com base nas permissões do usuário logado ([00:10:31](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.ssebvxyth4s8)).
  - **Gerenciamento de Permissões e Roles**: As permissões são gerenciadas em uma aplicação chamada \`autorization\`, e vêm via token do usuário logado. A nomenclatura das permissões é a mesma usada no backoffice, e são criadas \*roles\* que agrupam conjuntos de permissões, podendo ser específicas para cada conjunto ([00:11:21](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.idkbd18kohzz)). Em caso de o usuário pertencer a mais de uma \*role\*, o sistema realiza automaticamente a fusão de todas as permissões concedidas ([00:12:14](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.pmpc95bb86vv)).
  - **Integração do Módulo de Autorização com APIs Externas**: O módulo de autorização permite que outras APIs, fora do backoffice, também consultem e verifiquem se um usuário possui as permissões necessárias para acessar uma funcionalidade, como \`personal data view\` ([00:12:14](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.pmpc95bb86vv)). Isso permite gerenciar permissões de forma mais eficiente em outras aplicações que não se enquadram como backoffice ([00:13:10](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.cmdb74b7ompp)).
  - **Processo de Criação de Grupo e Roles para o Backoffice**: Para o backoffice, o processo é simples: a equipe deve criar as \*roles\* específicas, mas é crucial solicitar ao time de AMP que crie um grupo específico para "rentors". Este grupo será usado pelo Service Desk ou Jira Service na atribuição de acesso ao módulo ([00:14:43](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.s6ndinajhznk)). Ao logar, o sistema pega todas as \*roles\* associadas ao grupo do usuário, as unifica e as devolve ao backoffice ([00:15:31](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.3u8mwow39uhd)).
  - **Início do Desenvolvimento do Módulo e Autonomia**: Para começar, existe uma documentação e um comando para rodar no projeto que cria toda a estrutura de pastas e organização inicial do módulo ([00:16:17](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.lpjirdq9shba)). A recomendação é criar o módulo, abrir um \*Pull Request\* apenas com a estrutura inicial sem código para homologação, e depois adicionar as funcionalidades ([00:18:48](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.9aebbns6ovx5)). O módulo de "rental" estará sob a responsabilidade da equipe, e elas terão autonomia para aprovar e enviar alterações para produção dentro do seu pacote ([00:17:11](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.er7ev7f5rzh)).
  - **Habilitação do Módulo na Interface e Estrutura de Menu**: O módulo não aparecerá imediatamente no backoffice, e para criar o botão de acesso, a equipe deve falar com o time do CJ Tools. O botão faz parte de uma aplicação \*proxy\* que gerencia as aplicações, e a criação do módulo no monorepo corresponde à criação de um bloco no menu, onde é possível definir os grupos com permissão para visualização ([00:19:34](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.hw925ya6cwqr)).
  - **Tecnologias e Próximos Passos na Modernização**: A arquitetura utiliza o Material UI como padrão, e as bibliotecas já estão integradas ao Design System da Creditas, o que impede o uso de outras bibliotecas. Ao rodar o projeto, é possível executar o Storybook para visualizar os componentes de interface disponíveis ([00:22:00](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.krloxtkyudp)). Existe um plano de modernização para migrar funcionalidades do MDO (Home Equity) para a nova arquitetura de componentes de plataforma, com o time de modernização priorizando o "auto act" e, posteriormente, o "homect" ([00:22:52](https://docs.google.com/document/d/1NMcbb4LtlWmRQbxljTpqgThg6VwzdY22JlsPdZhiYxI/edit?ouid=108913238464406425154#heading=h.3m1mvnjqwm5c)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=tfPOG1rg1JZ1CdGg46HNDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 30 de abr. de 2026

## Rentals x Backoffice - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** compartilhar minha tela aqui se eu vou explicar algumas coisas para vocês,  
**Thyago Ranzula Nemeth:** Eu vou também vou gravar.  
**Aurelio Saraiva:** tá? Pode,  
**Thyago Ranzula Nemeth:** Pode aí.  
**Aurelio Saraiva:** pode,  
**Thyago Ranzula Nemeth:** Oi,  
**Aurelio Saraiva:** tá? Eh, bom, a gente a gente tem esse projeto aqui, tá, que é o backoffice Platinform. Ele é um monorap onde a gente tem todos os módulos de backoffice, de várias áreas da empresa, tá? Então, assim, tecnicamente vocês não precisam subir uma aplicação nova. subir um frontend, um BFF, né? Eh, você não tem que criar infraestrutura nenhuma, tá? Eh, tá tudo pronto aqui dentro. Vocês vão criar basicamente o módulo dentro do aqui rental, né? E vocês trabalham dentro do do rent de vocês ali, né? E criando as telas e tudo mais, tá? Então, toda a infraestrutura já tá já tá padronizada, tá? Então, deixa eu só explicar um pouquinho da criação de módulo, né? Ó, os módulos estão aqui, tá vendo, ó?  
   
 

### 00:00:56

   
**Aurelio Saraiva:** Eu tenho módulo de application. artificial, eh, intelligent, asset, eh, autoindicação, autorização, autofim, biometria, ou seja, tem uma série de módulos aqui dentro, tá? Então, rentor seria mais uma caixinha dessa aqui, tá? Eh, dentro da estrutura de vocês, tá? Eh, dentro dessas caixinhas aqui, a gente tem várias eh tem algumas separações, tá? Eh, share,  
**Wendel Tarlley:** Sì.  
**Aurelio Saraiva:** que são coisas que são compartilhadas tanto na app quanto no BFF, né? Eh, normalmente aqui dentro a gente tem todo o fluxo de esquima, né? Geralmente o esquima, todo o fluxo aqui é usado esquimas para fazer a a o contrato em tanto no frontend quanto no backend, tá? No BFF. Eh, e aí tem a separação aqui, né? Tem BFF, eh, camada de gator, ou seja, conexão com serviços e externos ou componentes de plataforma. No caso aplicações de rentaria aqui service que teria a regra de negócio de alguma coisa do BFF e PI que vai expor os Z end point pro eh pro front,  
**Thyago Ranzula Nemeth:** pra nossa é para não é só nossa P,  
   
 

### 00:02:06

   
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** se a gente precisar de outra também vai tá aí, né?  
**Aurelio Saraiva:** Tipo,  
**Thyago Ranzula Nemeth:** Persons, documents,  
**Aurelio Saraiva:** isso,  
**Thyago Ranzula Nemeth:** se precisar.  
**Aurelio Saraiva:** isso, isso. Tudo isso inclusive já tem, tá? Inclusive, eh, vocês podem conectar, por exemplo, em end point que já estão em outros pacotes, né? Por exemplo, se você precisa consultar person, né? Eh, você já tem aqui, né, no módulo de person, cara, incl, tá? Eh, deixa eu ver, pegar esse aqui só. Ó, já tem um client aqui, tá? Eh, cadê get by version tudo mais, sabe? E ele vai retornar person para vocês, tá? Vocês podem bater diretamente, importam esse módulo, esse client aqui no no frontend de vocês, né, na parte ali, e você já consegue aproveitar. Então, toda vez que a gente atualiza esquema, novos dados, tudo isso vai est disponível já automaticamente, né?  
**Thyago Ranzula Nemeth:** Ah, então é realmente não são só módulos eh são módulos que Não  
   
 

### 00:03:10

   
**Aurelio Saraiva:** Eles podem eles podem eles podem cruzar eh ter cruzamento de de pacotes,  
**Thyago Ranzula Nemeth:** sei.  
**Aurelio Saraiva:** tá?  
**Thyago Ranzula Nemeth:** Entendi. Entendi. Era,  
**Wendel Tarlley:** Não preciso chamar API diretamente,  
**Aurelio Saraiva:** Tá  
**Thyago Ranzula Nemeth:** era uma dúvida.  
**Wendel Tarlley:** eu chamo o módulo e o módulo faz a tratativa com API,  
**Aurelio Saraiva:** isso.  
**Wendel Tarlley:** certo?  
**Thyago Ranzula Nemeth:** Boa.  
**Aurelio Saraiva:** Isso você pode chamar IPI diretamente, né? Ou seja, porque na verdade ele tá expondo IPI aqui,  
**Wendel Tarlley:** Uhum.  
**Aurelio Saraiva:** certo?  
**Wendel Tarlley:** Uhum.  
**Aurelio Saraiva:** Eh, e tal do seu,  
**Wendel Tarlley:** Sim.  
**Aurelio Saraiva:** você poderia criar um client que chamasse o BFF, só que é é mais interessante você chamar diretamente o client porque ele já tá pronto,  
**Wendel Tarlley:** Uhum.  
**Aurelio Saraiva:** né? Já tem os esquema, tudo mais ali,  
**Wendel Tarlley:** Sim.  
**Thyago Ranzula Nemeth:** Já tá mais já já sabem os problemas que podem acontecer também.  
   
 

### 00:03:39

   
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** Então está aquela parte especializada nisso, né?  
**Aurelio Saraiva:** Sim. E e até mesmo esquema, né? Por exemplo, se você tá trabalhando com o esquema de person, né, do serviço de persal, cara, você não vai recriar o esquema de persé. Você você tem aqui o módulo de, deixa eu ver, person share.  
**Wendel Tarlley:** Ja.  
**Aurelio Saraiva:** Ah, não, isso aqui é outra coisa. Eh, aqui, ó, então você, por exemplo, pode aí a gente já expõe aqui, né, todos os esquemas, né, de parça. Então, por exemplo, você simplesmente vai utilizar os esquemas.  
**Thyago Ranzula Nemeth:** Legal.  
**Aurelio Saraiva:** Mesma coisa para asset, mesma coisa para document, né? Serviços básicos de acredita, para todos eles, tá?  
**Thyago Ranzula Nemeth:** Legal. Legal.  
**Wendel Tarlley:** Muito bom.  
**Thyago Ranzula Nemeth:** Aquela  
**Aurelio Saraiva:** E até, cara, indo um pouquinho mais além, tá? Isso eu tô falando um pouco mais baixo nisso, dependendo da do que vocês tiverem, tá? Mas se o que vocês tiverem às vezes é muito básico em termos de mostrar a informação do cliente, né?  
   
 

### 00:04:45

   
**Aurelio Saraiva:** Eh, por exemplo, o pacote de person aqui, ele expõe na parte DIY, né? Eh, painéis pronto já até até acho que esse pern aqui que não tá aqui nesse aqui. Eh, tá aqui. É boa. É, você pode distanciar, por exemplo, esse esse componente React lá no, por exemplo, diretamente na Ei de vocês, vocês vão passar o Person ID e o e a Version, né? E ele vai renderizar automaticamente um painel com o formulário inteiro, já com os dados da pessoa já. Então você consegue reaproveitar,  
**Thyago Ranzula Nemeth:** Olha,  
**Aurelio Saraiva:** eh, tem estrutura de componentes reaproveitadas também, tá?  
**Thyago Ranzula Nemeth:** legal, legal.  
**Aurelio Saraiva:** Eh, esses módulos de tem documentado? Não, não tem documentado, tá? Então,  
**Thyago Ranzula Nemeth:** Ah,  
**Aurelio Saraiva:** a gente pode É,  
**Thyago Ranzula Nemeth:** mas fica cegando, Arelo, que hoje com  
**Aurelio Saraiva:** mas assim, mas assim, tá dentro de tá dentro do dos pacotes, né? Então,  
**Thyago Ranzula Nemeth:** Oh.  
   
 

### 00:05:48

   
**Aurelio Saraiva:** p\*\*\*, eu preciso criar uma e listagem, listagem não, preciso mostrar os dados de perso. Já tem o pacote de person, né? Os esquimas estão ali, né? Você entra e você importa, né? Eh, na parte de você pode pegar e reaproveitar um painel ali. Pronto, já, né? Eh, que não é uma rota, é só um componente react e ele se vai para renderizar. Mesma coisa para document, tá? Serve para document, para prometria, tem biometria também, tem políticas de decision também. Então, retorna retorno todas as informações, tá?  
**Thyago Ranzula Nemeth:** Legal posso aproveitar tá perguntar outra coisa. Eh,  
**Aurelio Saraiva:** Diz aí.  
**Thyago Ranzula Nemeth:** autorizações, eh, a gente a gente pode mesmo criar a nossa estrutura de eh de autorizações. A gente só pega, só reaproveita o o authentication para pegar essas autorizações, certo ou  
**Aurelio Saraiva:** Isso. Eh,  
**Thyago Ranzula Nemeth:** não?  
**Aurelio Saraiva:** a autorização ela ela basicamente ela tá pronta, tá?  
   
 

### 00:06:47

   
**Aurelio Saraiva:** Deixa eu ver aqui. Eh, config. Eh, aqui tem todo o mapeamento de algumas permissões aqui, tá? Então vocês podem criar vários grupos de permissões que são relacionados a ao produto de  
**Thyago Ranzula Nemeth:** É, Rentless.  
**Aurelio Saraiva:** vocês, tá?  
**Thyago Ranzula Nemeth:** Entendi. Mas, mas, mas como que, mas como que funciona? É que assim, a gente que acontece,  
**Aurelio Saraiva:** Eh,  
**Thyago Ranzula Nemeth:** o Rentos nunca teve uma solução definida entre a gente, a na verdade essa essa vai ser a primeira vez que a gente vai ter que pensar nisso, tá, Aurélio? E aí eh como que a gente implementaria isso daí aí dentro, entendeu? É isso que eu tô um pouquinho querendo entender como que vai funcionar, sabe? Por exemplo,  
**Aurelio Saraiva:** Pou  
**Thyago Ranzula Nemeth:** a vamos supor que eu e o Wendel somos usuários diferentes.  
**Aurelio Saraiva:** que  
**Thyago Ranzula Nemeth:** Por exemplo, o Wendel é um cara de crédito e eu sou um cara de é é de formalização.  
   
 

### 00:07:40

   
**Thyago Ranzula Nemeth:** A gente não pode ver as mesmas coisas dentro do backofice.  
**Aurelio Saraiva:** Aham.  
**Thyago Ranzula Nemeth:** Eh,  
**Aurelio Saraiva:** Aham.  
**Thyago Ranzula Nemeth:** é aí que a gente iria adicionar essa separação ou  
**Aurelio Saraiva:** Isso aqui você vai colocar as permissões,  
**Thyago Ranzula Nemeth:** não?  
**Aurelio Saraiva:** tá?  
**Thyago Ranzula Nemeth:** Tá.  
**Aurelio Saraiva:** Não necessariamente não não necessariamente o que que cada um ou outro pode pode ver, tá? Aqui eu só lixo as permissões que são talvez exclusiv exclusiva de de rentor, né? Eh, aí na interface, no processo,  
**Thyago Ranzula Nemeth:** Так.  
**Aurelio Saraiva:** tá? Eh, deixa eu pegar  
**Wendel Tarlley:** Tem só uma dúvida, tem algum guard que faz essa validação de de como é que  
**Aurelio Saraiva:** e  
**Wendel Tarlley:** fala? Um guard geral que valida as permissões ou cada módulo tem que implementar seu guard para validar suas próprias rotas?  
**Aurelio Saraiva:** não tem algumas coisas já estruturadas, mas eh você tem que definir as permissões durante o desenvolvimento, tá? Vou pegar aqui a IPI de Person,  
   
 

### 00:08:28

   
**Thyago Ranzula Nemeth:** É.  
**Aurelio Saraiva:** tá?  
**Wendel Tarlley:** Entendi.  
**Aurelio Saraiva:** Deixa eu ver se Ah, tá aqui, ó. Eh, quando você define uma IPI, tá, que o seu serviço vai expor, tá? Por exemplo, tô definindo definition aqui, né? Tem o PF aqui, né? E eu tenho aqui a permissão,  
**Wendel Tarlley:** Uhm.  
**Aurelio Saraiva:** ou seja, né, pro usuário acessar a permissão, eu preciso eu,  
**Thyago Ranzula Nemeth:** Hum,  
**Aurelio Saraiva:** o usuário eh para funcionar,  
**Wendel Tarlley:** Угуm.  
**Aurelio Saraiva:** o usuário que tá logado precisa dessa permissão aqui,  
**Thyago Ranzula Nemeth:** entendi.  
**Aurelio Saraiva:** tá? Então aqui aqui você só tá fazendo mapamento, tá? Aqui eu não tô dizendo ainda que o Thiago pode fazer alguma coisa e o end pode fazer alguma coisa. Tô dizendo eh olha esse módulo aqui para acessar eu preciso dessa permissão,  
**Thyago Ranzula Nemeth:** Não entendi. É,  
**Aurelio Saraiva:** tá?  
**Thyago Ranzula Nemeth:** você tá falando tipo de permissão pro pro para para essa rota, né?  
   
 

### 00:09:17

   
**Thyago Ranzula Nemeth:** E aí depois você define qual em outro lugar você define pro usuário qual permissão ele tem.  
**Aurelio Saraiva:** Isso, isso, isso aí,  
**Thyago Ranzula Nemeth:** Então meio que tá  
**Aurelio Saraiva:** aí eu já eu já vou entrar nesse onde como é que você define pro usuário também, tá?  
**Thyago Ranzula Nemeth:** bom.  
**Wendel Tarlley:** Isso é interessante.  
**Aurelio Saraiva:** Beleza? aqui define as permissões, né? Ah, você também tem outras opções que é ã deixa eu ver se acho que consignado deve tá usando. Deixa eu ver.  
**Thyago Ranzula Nemeth:** Ó, tem até collections aí. Legal.  
**Aurelio Saraiva:** Eh, módulos point. Ah, não, não lembro agora algum lugar que tá usando, tá? Mas eu vou mostrar o componente direto aqui.  
**Thyago Ranzula Nemeth:** Beleza.  
**Aurelio Saraiva:** Aqui em autorization, tá? Tem também paraai, tá? Se você quiser exibir alguma coisa ou não na tela, cara, tem esse permission guard aqui. Eh, basicamente você coloca ao redor do do componente que você não quer exibir, né?  
   
 

### 00:10:31

   
**Aurelio Saraiva:** Você fala que esse componente aqui ele só vai exibir com se o usuário tiver essas permissões aqui, tá? Então você consegue controlar tanto na barra do BFF quanto na parte de fronte. Olha, eu não quero mostrar esse painel aqui pro pro usuário, tá? Então, já tem essa estrutura pronta aqui. Eh,  
**Wendel Tarlley:** Legal.  
**Aurelio Saraiva:** e aí,  
**Thyago Ranzula Nemeth:** Boa.  
**Aurelio Saraiva:** né,  
**Thyago Ranzula Nemeth:** No.  
**Aurelio Saraiva:** eh, você vai cadastrar aqui, né, eh, a basicamente as permissões e tudo mais, tá? Aqui ele não ele não sabe exatamente quem quem é quem aqui, tá? Aqui, aí depois aqui o sistema se resolve sozinho, tá? Tem toda uma mecânica aqui para base nos adogados saber que que o que que ele pode fazer, tá?  
**Wendel Tarlley:** E essas permissões,  
**Aurelio Saraiva:** Eh,  
**Wendel Tarlley:** elas vem de onde, Aurélio? do da da autenticação do token.  
**Thyago Ranzula Nemeth:** Acho  
**Wendel Tarlley:** Quando eu gero o token já vem ou a  
**Aurelio Saraiva:** eh, vem de uma outra aplicação,  
   
 

### 00:11:21

   
**Wendel Tarlley:** gente  
**Aurelio Saraiva:** isso vem via token do próprio usuário já logado do ISSO.  
**Wendel Tarlley:** Uhum.  
**Aurelio Saraiva:** E isso tá definido nessa aplicação chamada autorization, tá? Eh, aí aqui dentro,  
**Wendel Tarlley:** Tá.  
**Aurelio Saraiva:** cara, a gente tem dois emos aqui para para trabalhar, tá? Um é as permissões,  
**Wendel Tarlley:** Mhm.  
**Aurelio Saraiva:** tá? que são aquelas mesmas permissões que estão lá mapeada no backoffice. Então a nomenclatura daqui aqui é a mesma que tá lá definida, né? Certo? Eh, e aí depois eu tenho a parte de holes aqui, tá? Aí aqui na parte de holes, né? Eu faço o seguinte, ó. Eu crio uma roll, pode criar holes específica, tá?  
**Wendel Tarlley:** para cada conjunto de permissões.  
**Aurelio Saraiva:** Eh, e só todo mundo que tiver nesses grupos aqui de acreditas tem acesso a esse conjunto de permissão, tá? Aí assim a gente a gente vai fazendo todo o processo em si, tá vendo, ó?  
   
 

### 00:12:14

   
**Aurelio Saraiva:** Auto fim, quem acessa esse grupo aqui, né? Eh, autofim, operações, somente esse essas informações aqui. E se tiver colisão, por exemplo, a pessoa tá em mais de uma holes aqui, né? ele faz o merge automaticamente e junta todas as permissões que a pessoa deveria ter,  
**Wendel Tarlley:** Так.  
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** Pergunta, Aurélio, a gente pode reaproveitar isso em outras apis também,  
**Aurelio Saraiva:** E como  
**Thyago Ranzula Nemeth:** não?  
**Aurelio Saraiva:** assim?  
**Thyago Ranzula Nemeth:** Porque eh eu sei que isso daí vem funciona muito bem com backofice, vamos supor que a gente também tem que eh verificar que a gente tenha uma funcionalidade X e essa funcionalidade X só deve ser acessada pelo pelas pessoas que tem personal data view de de é de permissão isso possível.  
**Aurelio Saraiva:** Sim, sim, sim.  
**Thyago Ranzula Nemeth:** Coisa boa,  
**Aurelio Saraiva:** Você pode consultar,  
**Thyago Ranzula Nemeth:** hein?  
**Aurelio Saraiva:** você pode consultar,  
**Wendel Tarlley:** É bom  
**Aurelio Saraiva:** tá? Ó, por exemplo,  
**Wendel Tarlley:** demais.  
   
 

### 00:13:10

   
**Aurelio Saraiva:** aqui a gente tem é que aí não é aqui dentro do do backoffice, tá?  
**Thyago Ranzula Nemeth:** Não, não, sem sem  
**Aurelio Saraiva:** Aí tem outras aqui, ó. por exemplo, Dexter, tá?  
**Thyago Ranzula Nemeth:** problema.  
**Aurelio Saraiva:** Eh, aqui eu tenho permissões específicas, sabe?  
**Wendel Tarlley:** Угуm.  
**Aurelio Saraiva:** Mas essas permissões é é dentro da própria aplicação,  
**Thyago Ranzula Nemeth:** Sim, sim,  
**Aurelio Saraiva:** sabe? É dentro da própria aplicação,  
**Thyago Ranzula Nemeth:** sim.  
**Aurelio Saraiva:** não é no backoffice, né? Ou seja, eu tô gerenciando as IP, as regras que estão retornando as IPIs em si,  
**Thyago Ranzula Nemeth:** Não, não, mas é isso mesmo. A minha ideia assim,  
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** não que eu vou complementar isso, mas isso abre margens para possíveis soluções futuras, sabe?  
**Aurelio Saraiva:** Uhum.  
**Thyago Ranzula Nemeth:** Porque aí se eu tiver uma p que eu tenho que se pay se eu tenho uma um uns um um não um backofice, mas alguma outra coisa que não entra como como um tipo de de bicofice e a gente consegue gerar gerenciar permissão melhor.  
   
 

### 00:13:57

   
**Aurelio Saraiva:** Sim, sim. Você pode colocar aqui.  
**Thyago Ranzula Nemeth:** Perfeita.  
**Aurelio Saraiva:** Aí tem inclusive até o caso também de de OpenBS, que é integração externa com parceiros, né? Aí tem outro modelo de permissão aqui, né? do tipo, aí o pessoal criou, é que aqui você pode criar a estrutura de dados que você quiser, né? Então, olha, eh,  
**Thyago Ranzula Nemeth:** Entendi.  
**Aurelio Saraiva:** eh, que aqui eles organizaram, por exemplo, aqui, ó, esse usuário aqui, né, ambiente, né, ele tem essas grupo de permissões aqui, tá, ó,  
**Thyago Ranzula Nemeth:** Sim,  
**Aurelio Saraiva:** cada um deles são grupos específicos aqui, né,  
**Thyago Ranzula Nemeth:** sim, sim, sim.  
**Aurelio Saraiva:** mas aí vocês podem criar do modelo que vocês quiser, tá? Mas aí quando vocês tiverem a gente pode a a gente pode falar um pouquinho mais, né, quando vocês quiserem criar um grupo novo aqui,  
**Thyago Ranzula Nemeth:** Sim, sim.  
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** Aí,  
**Aurelio Saraiva:** Mas pro pro backofice acaba sendo isso aqui, tá?  
   
 

### 00:14:43

   
**Thyago Ranzula Nemeth:** oi,  
**Aurelio Saraiva:** Eh, então tá bem simples aqui, tá? É só criar roles aqui específica. O importante é pedir pro time de AMP criar um grupo específico para rentors,  
**Thyago Ranzula Nemeth:** boa.  
**Aurelio Saraiva:** tá?  
**Thyago Ranzula Nemeth:** Ah, e aí precisa ser feito isso com com a gente precisa abrir um com  
**Wendel Tarlley:** Kom.  
**Aurelio Saraiva:** Isso aí,  
**Thyago Ranzula Nemeth:** eles,  
**Aurelio Saraiva:** abre o ticket de M, né? Eh, com o grupo, quem vai criar roles aqui é vocês, tá? Mas o,  
**Thyago Ranzula Nemeth:** tá?  
**Aurelio Saraiva:** é importante ter o e-mail aqui, né? Eh, criado por eles lá para esse conjunto aqui, porque isso vai aparecer lá no no service desk, o giro serv na hora de pedir acesso. Olha, pessoal, quer acesso ao módulo de visualização de rends,  
**Thyago Ranzula Nemeth:** Entendi.  
**Aurelio Saraiva:** sabe?  
**Wendel Tarlley:** Aí eles atribuem a as roles a esse grupo por lá, né?  
**Thyago Ranzula Nemeth:** Entendi.  
**Aurelio Saraiva:** Isso aí eles colocam,  
   
 

### 00:15:31

   
**Wendel Tarlley:** A gente só cria aí.  
**Aurelio Saraiva:** olha, o endelh tá dentro desse grupo, então quando a o logar,  
**Wendel Tarlley:** Entendi.  
**Aurelio Saraiva:** né, eh eu vou pegar todas as roles que você tiver associado ao grupo,  
**Wendel Tarlley:** Uhum.  
**Aurelio Saraiva:** né, eh juntar tudo e devolver pro backse.  
**Wendel Tarlley:** Inserir nele.  
**Thyago Ranzula Nemeth:** É, é que nem tá ali, ó. Time de desenvolvimento, time de formalização. Então são grupos aí para cada tipo de acesso.  
**Wendel Tarlley:** Uhum.  
**Thyago Ranzula Nemeth:** Legal. Legal. Eh, o último eu acho que é o último ponto, não sei, mas beleza. A gente adicionou o módulo. Eh, teoricamente o módulo já vai aparecer lá no backoffice ou tem alguma configuração  
**Aurelio Saraiva:** Tá, vamos lá.  
**Thyago Ranzula Nemeth:** mais?  
**Aurelio Saraiva:** Deixa eu explicar aqui para para vocês começarem alguma coisa, tá?  
**Thyago Ranzula Nemeth:** Tá bom.  
**Aurelio Saraiva:** Eh, tem uma doc aqui, tá?  
   
 

### 00:16:17

   
**Aurelio Saraiva:** Que é tem um módulos, tá?  
**Thyago Ranzula Nemeth:** Sim.  
**Aurelio Saraiva:** Então, tem um comando aqui que vocês rodam no projeto que aí vocês vão criar um módulo aqui, tá? Ele vai criar toda estrutura de pasta e e organização do projeto já, tá? Ou seja, ele vai pegar uma parte como se fosse uma pastinha aqui enter, né? E vai criar toda a estrutura interna dela já tá com com exemplos e tudo mais,  
**Thyago Ranzula Nemeth:** Sim.  
**Aurelio Saraiva:** tá? E aí ele tem um passo a passo aqui só para terminar de configurar algumas coisas que não são geradas automaticamente, né? Eh, e quando vocês executarem, por exemplo, em arn dev ali no projeto, teoricamente isso já vai estar funcionando para vocês,  
**Thyago Ranzula Nemeth:** Sim.  
**Aurelio Saraiva:** tá?  
**Wendel Tarlley:** Угуm.  
**Aurelio Saraiva:** já vai estar funcionando.  
**Thyago Ranzula Nemeth:** Legal.  
**Aurelio Saraiva:** Então vai ter uma página lá Hello World e vai ter um módulozinho rento ali, né, na página, né,  
**Thyago Ranzula Nemeth:** Sim.  
**Aurelio Saraiva:** e vai ter ali a opção Hello World ali. Aí dentro do projeto vocês codam o que vocês quiserem, né?  
   
 

### 00:17:11

   
**Thyago Ranzula Nemeth:** fica bem no nosso no na nossa responsabilidade ali,  
**Aurelio Saraiva:** Fica dentro da responsabilidade de vocês. E aí esse módulo rento, tá? Eh,  
**Thyago Ranzula Nemeth:** né?  
**Aurelio Saraiva:** tem o codeer também, tá? Então, dentro do code al por exemplo eh dentro de packag aqui, ó, né? Tem esses cod aqui, tá? Que vai ser o code, no caso de vocês, tá?  
**Thyago Ranzula Nemeth:** Tá.  
**Aurelio Saraiva:** Isso significa que eh tudo que vocês editarem aqui dentro,  
**Wendel Tarlley:** M.  
**Aurelio Saraiva:** vocês não precisam de permissão do time de do time que cuida dessa aplicação. Então, vocês têm autonomia,  
**Thyago Ranzula Nemeth:** Tá  
**Aurelio Saraiva:** vocês aprovam, vocês mandam paraa profissão, tá? Quando que vocês vão precisar de de uma permissão adicionais aqui,  
**Thyago Ranzula Nemeth:** legal.  
**Wendel Tarlley:** Угу.  
**Aurelio Saraiva:** tá? Eh, do time, criação de módulo, eh, precisa porque eh foge do topo,  
**Thyago Ranzula Nemeth:** C novo, né?  
   
 

### 00:18:00

   
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** É.  
**Aurelio Saraiva:** Se vocês editarem eh se vocês precisarem eh corrigir ou implementar novas features em outros módulos, tá?  
**Thyago Ranzula Nemeth:** É, mas aí,  
**Aurelio Saraiva:** Eh,  
**Thyago Ranzula Nemeth:** mas aí funcionaria a gente pedir a aprovação do pessoal dos owners desse,  
**Aurelio Saraiva:** não,  
**Wendel Tarlley:** M.  
**Aurelio Saraiva:** isso não.  
**Thyago Ranzula Nemeth:** desse módulo?  
**Aurelio Saraiva:** Na verdade, é você faz a alteração, né? E aí ele você vai abrir o PR, tá?  
**Thyago Ranzula Nemeth:** Sim, sim.  
**Aurelio Saraiva:** Aí o PR já vai saber quem que é o Z e já vai pedir automaticamente de cada um deles,  
**Thyago Ranzula Nemeth:** Caraca, legal.  
**Aurelio Saraiva:** tá? Eh, então assim, se você editar qualquer coisa fora do seu pacotinho, precisa de de permissão de alguém específico de algum pacote, tá? Tá?  
**Thyago Ranzula Nemeth:** Legal.  
**Aurelio Saraiva:** Mas assim, enquanto eh se você estiver trabalhando só dentro do pacote de vocês, vocês têm autonomia, tá?  
**Thyago Ranzula Nemeth:** Tá, tá.  
**Aurelio Saraiva:** Tá?  
   
 

### 00:18:48

   
**Aurelio Saraiva:** Então assim, minha recomendação seguir isso aqui, tá? Criar um módulozinho. Minha minha recomendação aqui é eh abre um cria esse  
**Thyago Ranzula Nemeth:** Beleza.  
**Aurelio Saraiva:** módulo, abre um PR somente criando a estrutura, sabe? Sem colocar código nenhum e manda a estrutura inteira já pra produção, tá?  
**Thyago Ranzula Nemeth:** Tá bom.  
**Aurelio Saraiva:** De rentas. E aí depois vocês vem com as fit,  
**Thyago Ranzula Nemeth:** Sim,  
**Aurelio Saraiva:** né? uma a uma aplicando o que vocês querem fazer, tá?  
**Thyago Ranzula Nemeth:** sim. Eh,  
**Aurelio Saraiva:** Porque aqui ele vai criar porque aqui ele vai criar um um quase 100 arquivos,  
**Thyago Ranzula Nemeth:** então, entendi. Aí, então,  
**Aurelio Saraiva:** tá?  
**Thyago Ranzula Nemeth:** deixa eu pensar num negócio aqui. Então, vamos supor, a gente vai criar lá, vai e o o módulo de evento já apareceria lá no é no backfice, certo? Ou seja, teria já o botão para pessoal que abre o backfice tentar acessar rental,  
   
 

### 00:19:34

   
**Aurelio Saraiva:** Eh, não, de imediato não, tá?  
**Thyago Ranzula Nemeth:** tá?  
**Aurelio Saraiva:** Tá de imediato não. Aí para criar um botão lá, aí é só falar com o time do CJ Tools, né?  
**Thyago Ranzula Nemeth:** Tá,  
**Aurelio Saraiva:** E eles habilitam esse botão para para vocês aí, tá?  
**Thyago Ranzula Nemeth:** mas mas eles mesmos  
**Aurelio Saraiva:** Olha, é,  
**Thyago Ranzula Nemeth:** fazem,  
**Aurelio Saraiva:** vocês mesmo podem fazer ou eles fazem, sabe? Porque ele é porque o processo é simples, tá?  
**Thyago Ranzula Nemeth:** tá?  
**Aurelio Saraiva:** Eh, porque o aquele botão, cara, na verdade é em outra aplicação até.  
**Thyago Ranzula Nemeth:** Caraca, é um microfront com um monorpo gigante e  
**Aurelio Saraiva:** Eh, é que tem uma aplicação prox no meio aqui que ela gerencia todo o as aplicações,  
**Thyago Ranzula Nemeth:** um  
**Aurelio Saraiva:** né? Quer ver o menu prod? Ó, então aqui eu tenho os menu, tá vendo?  
**Thyago Ranzula Nemeth:** entendi.  
**Wendel Tarlley:** อือ  
**Aurelio Saraiva:** Então você eh vocês criando o módulo de rentos ali, vocês criaram um bloco desse aqui com o chamado rental, né?  
   
 

### 00:20:30

   
**Thyago Ranzula Nemeth:** Sim. E aí com os grupos que podem acessar,  
**Aurelio Saraiva:** E isso você pode definir os grupos  
**Thyago Ranzula Nemeth:** né? Aí também já tô vendo aí que tem grupos,  
**Aurelio Saraiva:** aqui que vai aparecer com permissão ali, tá?  
**Thyago Ranzula Nemeth:** tá?  
**Aurelio Saraiva:** Aí isso é aí isso aqui,  
**Thyago Ranzula Nemeth:** Daí essa minha dúvida.  
**Aurelio Saraiva:** cara. Backofice, tá? Aí vai aparecer aqui, tá?  
**Thyago Ranzula Nemeth:** Isso daí mesmo.  
**Aurelio Saraiva:** Tipo,  
**Thyago Ranzula Nemeth:** Boa.  
**Aurelio Saraiva:** vai aparecer aqui um módulo chamado rentors, né? Se a pessoa não tiver permissão,  
**Thyago Ranzula Nemeth:** Sim.  
**Aurelio Saraiva:** ele vai aparecer aqui embaixo só dizendo que a pessoa não tem permissão, né?  
**Thyago Ranzula Nemeth:** Ótimo.  
**Wendel Tarlley:** Incompleto.  
**Aurelio Saraiva:** Isso. Tem vári tem tem que tá tem várias etapazinhas aqui,  
**Thyago Ranzula Nemeth:** Oi.  
**Aurelio Saraiva:** tá? Então, eh eh vamos indo uma a uma aqui, né?  
   
 

### 00:21:14

   
**Aurelio Saraiva:** Tipo,  
**Thyago Ranzula Nemeth:** Sim. Sim.  
**Aurelio Saraiva:** cri a estrutura básica lá. Com a estrutura básica vocês deveriam pelo menos já conseguir acessar, por exemplo, via URL. o end point de vocês,  
**Thyago Ranzula Nemeth:** Tá.  
**Wendel Tarlley:** Uhum.  
**Aurelio Saraiva:** sabe?  
**Thyago Ranzula Nemeth:** Não, mas ó, Aurélio, valeu mesmo, cara, que a gente tava preocupado com isso, se realmente dava assim de uma maneira bem simples integrar e pelo que eu vi dar, tá,  
**Wendel Tarlley:** É bem simples.  
**Thyago Ranzula Nemeth:** né?  
**Wendel Tarlley:** Eles já estão preparados para isso  
**Thyago Ranzula Nemeth:** Isso, isso.  
**Wendel Tarlley:** já.  
**Thyago Ranzula Nemeth:** E aí também se explicou uma parte muito importante da autorização que era uma preocupação nossa e a gente pode reaproveitar isso internamente dentro do que a gente vai fazer também porque eh hoje para ter uma ideia o nosso apoio, né, que é o nosso PC, se todo mundo tem acessar tudo, mas a sorte não é essa que não tem nenhuma funcionalidade muito importante lá,  
**Wendel Tarlley:** Угуm.  
**Thyago Ranzula Nemeth:** é só zone,  
**Aurelio Saraiva:** Mhm.  
   
 

### 00:22:00

   
**Thyago Ranzula Nemeth:** entendeu?  
**Aurelio Saraiva:** Sì.  
**Thyago Ranzula Nemeth:** Mas fechou, muito obrigado, hein?  
**Aurelio Saraiva:** Não, legal. É, cara, aí, cara, vão dando uma explorada aí, tá? Eh, dentro do projeto ali tem um monte de definições ali, tá? Então, ali ele usa a matri e o como padrão, tá? Então, a usa matri como padrão,  
**Thyago Ranzula Nemeth:** Tá,  
**Aurelio Saraiva:** eh, não dá para usar outra biblioteca, tem uma versão específica e ela já tá no design system de acreditas, tá?  
**Thyago Ranzula Nemeth:** tá. O  
**Aurelio Saraiva:** Eh, então vocês conseguem usar o material diretamente. Aí tem uma pasta ali de um módulo share também e tem componentes de reaproveitados também,  
**Thyago Ranzula Nemeth:** eh  
**Aurelio Saraiva:** tá? Quando você roda o projeto, você pode rodar o storebook também, tá? Então você dá um yar no storyebook ali, então você vê os componentes de interface que estão disponível para vocês, tá?  
**Thyago Ranzula Nemeth:** beleza.  
**Wendel Tarlley:** Perfeito.  
   
 

### 00:22:52

   
**Thyago Ranzula Nemeth:** Tem mais alguma dúvida ainda?  
**Wendel Tarlley:** Não, não tá muito bem explicado. É tudo bem definido.  
**Thyago Ranzula Nemeth:** Boa, boa. Ô, Orel, eu só tô com uma tuga tras que surgi aqui do nada que hoje eu sou líder também de homect. Homect trabalha lá lá no MDO. Esse MDO vai morrer.  
**Aurelio Saraiva:** Uhum.  
**Thyago Ranzula Nemeth:** A gente vai ter que migrar aidade do MDO de Homect também para  
**Aurelio Saraiva:** Eh,  
**Thyago Ranzula Nemeth:** off.  
**Aurelio Saraiva:** então é que vai funcionar um pouquinho diferente, tá? Autoeet, por exemplo, tem um MD de Autoet, tá?  
**Thyago Ranzula Nemeth:** Sim.  
**Aurelio Saraiva:** Eh, a gente tá criando nesse momento um novo produto de autoect totalmente apartado da da do core da do MDO e tudo mais, sabe? Então, assim, a gente tá replicando toda a estrutura numa nos componentes de plataformas.  
**Thyago Ranzula Nemeth:** Tá.  
**Aurelio Saraiva:** Então, o o que tá lá de Autoe simplesmente vai ser desligado final do ano,  
   
 

### 00:23:43

   
**Thyago Ranzula Nemeth:** Hum.  
**Aurelio Saraiva:** tá?  
**Thyago Ranzula Nemeth:** Meio que você tá fazendo uma V2 gigantesca dela, seguindo a arquitetura aqui da da Credita, certo?  
**Aurelio Saraiva:** Isso, isso mesmo, tá? A mesma coisa a gente vai fazer com home, tá? Então não é que a gente vai fazer uma migração do MDO de home pro backoffice, a gente vai fazer migração da esteira inteira de de homem pros componentes.  
**Thyago Ranzula Nemeth:** Home.  
**Aurelio Saraiva:** Aí claro, aí vem junto o backoffice que a gente vai acabar tendo que criar,  
**Thyago Ranzula Nemeth:** Entendi. Mas aí quando isso acontecer eh vai todo mundo,  
**Aurelio Saraiva:** né?  
**Thyago Ranzula Nemeth:** todo mundo de Rect vai ser chamado para ver como vai fazer isso, certo?  
**Aurelio Saraiva:** Sim, sim.  
**Thyago Ranzula Nemeth:** Tá, tá bom. Não, importante é saber para eu entender como que vai funcionar, porque hoje como a gente tá em cataló, eh, a gente tá com bem pouca pessoa,  
**Aurelio Saraiva:** Uhum.  
**Thyago Ranzula Nemeth:** então fica eu posso ficar um pouco preocupado, mas como a gente não vai fazer isso agora, então deve ser futuro aí deve ter mais gente no  
   
 

### 00:24:31

   
**Aurelio Saraiva:** Isso. Mas é que provavelmente tem o time de o time de modernização,  
**Thyago Ranzula Nemeth:** futuro.  
**Aurelio Saraiva:** tá? Então o time de modernização tá atacando, por exemplo, autoe act nesse momento, tá?  
**Thyago Ranzula Nemeth:** Tá bom.  
**Aurelio Saraiva:** Eh, quando a gente terminar auto act,  
**Wendel Tarlley:** О.  
**Aurelio Saraiva:** a gente vai para homect.  
**Thyago Ranzula Nemeth:** Não entendi.  
**Aurelio Saraiva:** Então, todo time que tem de modernização vai atacar homect.  
**Thyago Ranzula Nemeth:** Beleza. Beleza. Eh,  
**Aurelio Saraiva:** Aí, mas aí,  
**Thyago Ranzula Nemeth:** e aí?  
**Aurelio Saraiva:** mas aí a gente vai, a gente vai, vai falando isso antes, tá?  
**Thyago Ranzula Nemeth:** Não,  
**Aurelio Saraiva:** Não tá, tá, ainda falta,  
**Thyago Ranzula Nemeth:** não sossegado.  
**Aurelio Saraiva:** ainda falta um um pouco aí pra gente terminar  
**Thyago Ranzula Nemeth:** Eu imagino, eu imagino, imagino, imagino. E não, perfeito, perfeito, ótimo. Ó, muito obrigado, velho.  
**Aurelio Saraiva:** Так.  
**Thyago Ranzula Nemeth:** Se o Wend não tiver mais nenhuma dúvida, posso finalizar aqui.  
**Wendel Tarlley:** Não tem não. Eh, vai ser como assim? Eu, como eu não sou experto em em Flon Ind, as dúvidas vão ficar provavelmente para quando a gente começar a a entender como é que tá a arquitetura deles mesmo, sabe? Para fazer funcionar.  
**Aurelio Saraiva:** É legal.  
**Wendel Tarlley:** Mas a a base para iniciar já tá bem clara do que precisa ser feito.  
**Aurelio Saraiva:** Não, legal.  
   
 

### A transcrição foi encerrada após 00:25:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
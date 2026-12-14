# ð Observações  

 3 de mar. de 2026

## Alinhamento Semanal

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://www.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjAzMDNUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit) 

Registros da reunião [Transcrição](?tab=t.r0k5lbkby1a) 

  

### Resumo

O grupo discutiu o desafio de segregar os ambientes de teste e produção para o lançamento da funcionalidade do cartão, com Alexandre Santos alertando sobre o problema dos *tokens* de autenticação e Eduardo Costa sugerindo o uso do projeto *Arimok* para manipular dados em *staging*, enquanto Ana Lucia destacou a necessidade imediata de criar usuários de teste específicos com escopo mínimo (auto *equity* e adimplência) e sugeriu a criação de um ambiente de *sandbox* a longo prazo, apesar dos riscos de usar *staging* levantados por Rodrigo Silva De Carvalho. Em um ponto de alta prioridade, Ana Lucia cobrou a análise de impacto da adaptação ao CNPJ alfanumérico com Sérgio Orugian Scudelari Telles e o time sênior, enquanto Rodrigo Silva De Carvalho propôs o amadurecimento da Gestão de Mudança (*GeMud*), começando pela área de *banking* até o meio do ano, em conformidade com as regras mais rígidas do BAC. Além disso, Ana Lucia e Alexandre Santos reforçaram a necessidade de formalizar chamados através do *Me Ajuda Tec* no Jira e melhorar a experiência de abertura, com Ana Lucia propondo uma revisão do formato das agendas mensais para incluir métricas de Operação, conforme solicitado por Eduardo Costa.

### Detalhes

  - **Discussão sobre Ambiente de Teste e Redirecionamento de Requisições**: O grupo discutiu a necessidade de segregar ambientes de teste e produção, focando no redirecionamento de requisições para o ambiente de \*staging\*. A ideia inicial é que a Cloudflare lide com a inteligência de identificar o usuário de teste na requisição e redirecioná-la para o \*Backend for Frontend\* (BFF) de \*staging\*, evitando alterações no aplicativo ([00:00:00](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.np2vvig94q5m)). Contudo, Alexandre Santos levantou que o \*token\* de autenticação pode ser um problema, pois os \*tokens\* são diferentes entre os ambientes ([00:01:48](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.tip5y5yghgyj)).
  - **Criação de Usuários de Teste e Escopo Mínimo**: Ana Lucia destacou a necessidade de criar usuários de teste específicos para diversos cenários, como gestão de empréstimo e a nova funcionalidade de cartão, preferindo um número maior de usuários (quatro) para cobrir lojas diferentes ([00:01:48](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.tip5y5yghgyj)). O escopo mínimo exigido para esses usuários de teste inclui auto \*equity\*, adimplência, e o fluxo básico de gestão do cartão, sendo este último essencial para que os usuários de teste possam validar as funcionalidades ([00:03:15](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.up4ea45wi52p)) ([00:08:00](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.upfc7imjx2fp)). O trabalho para manter os contratos adimplentes ao longo do tempo exigirá a modificação ou \*mock\* de dados, pois a adimplência é uma característica temporária ([00:04:58](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.27ub0wkc09rp)).
  - **\*\*Abordagens Técnicas para Dados de Teste em \*Staging\*\*\***: Douglas Oliveira Apolinario questionou a possibilidade de manipular o banco de dados diretamente em \*staging\* para marcar contratos como adimplentes, mas André Paz indicou que atualmente essa abordagem envolveria \*scripts\* de cadastro e poderia levar a cenários indesejados. Eduardo Costa mencionou o projeto \*Arimok\* em \*staging\*, que permite configurar rotas para retornar dados específicos, o que pode ser uma abordagem melhor do que incluir coisas no código, e será avaliado na implementação ([00:06:41](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.ylvow3hf1mlf)).
  - **\*\*Plano de Longo Prazo e Risco de Uso do Ambiente de \*Staging\*\*\***: Ana Lucia sugeriu que, a longo prazo, a empresa deveria ter um ambiente de \*sandbox\* pós-produtivo para testes completos, com as camadas inferiores \*mockadas\* para reduzir custos ([00:03:15](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.up4ea45wi52p)). Rodrigo Silva De Carvalho alertou que usar o ambiente de \*staging\* para revisões pode gerar bloqueios ou negações (denai) de submissões de novas versões nas lojas se houver qualquer indisponibilidade no primeiro \*login\*, o que aumentaria o rigor da avaliação. Ana Lucia reconheceu o risco, mas afirmou que o tempo disponível inviabiliza a criação imediata de um \*sandbox\* mais robusto para o lançamento do produto do cartão, devendo este ser um plano de trabalho posterior ([00:10:46](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.1xmmr2f81knt)).
  - **Compromissos para o Lançamento do Cartão**: Ana Lucia confirmou que documentará o escopo (clientes com auto \*equity\*, adimplentes, gestão de empréstimo e cartão) e as preocupações levantadas, solicitando a contribuição da equipe ([00:08:00](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.upfc7imjx2fp)). Ela agendou um acompanhamento (FUP) para a próxima semana com Rafa Léel e Zanon para discutir especificamente a questão do redirecionamento ([00:09:30](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.2gjb0f8pcg5j)).
  - **Priorização da Adaptação ao CNPJ Alfanumérico**: Ana Lucia enfatizou a criticidade de priorizar a análise de impacto da mudança para o CNPJ alfanumérico, que entrará em vigor a partir do meio do ano para novos registros ([00:13:17](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.329a9rxhu5x2)) ([00:16:05](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.sqbj717s41og)). Ela observou que a DataPrev parece estar minimizando o impacto, o que preocupa a equipe, e solicitou que o time sênior se adiante na análise para evitar atrasos, pois o prazo é agressivo ([00:14:41](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.batzx9kurh1u)) ([00:16:59](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.euqlg967ix4t)). A mudança implicará a convivência de dois formatos (numérico e alfanumérico) por um longo período ([00:16:05](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.sqbj717s41og)).
  - **Análise de Impacto e Próximos Passos para o CNPJ Alfanumérico**: Sérgio Orugian Scudelari Telles apontou que a equipe precisará analisar como lidar com o preenchimento de zeros e as máscaras de formatação devido à introdução de letras ([00:18:15](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.f1ium67mg0j5)). Ana Lucia cobrou um avanço no tema para a próxima reunião presencial, pedindo que o \*Confluence\* reflita o início da análise ([00:16:59](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.euqlg967ix4t)). Apesar da desconfiança de que o prazo de julho para a DataPrev seja prorrogado devido à complexidade, o grupo deve se preparar para o pior cenário, considerando julho como o prazo limite para estar pronto ([00:21:44](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.y9nm5hmmsa7v)).
  - **Formalização de Chamados de Operação e Melhoria da Experiência**: Foi reforçada a necessidade de usar o ponto único de entrada de chamados através do \*Me Ajuda Tec\* no Jira para garantir a mensuração do trabalho ([00:25:45](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.ar37bw5a0jgm)). Ana Lucia ressaltou que a experiência de abertura de chamados é caótica e que, em paralelo à formalização, o time de \*design\* deve revisar a experiência para torná-la mais intuitiva ([00:27:05](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.x3papicfn4vr)). Alexandre Santos mencionou que a equipe dele está reforçando que quem atende o \*ticket\* deve adicionar uma descrição objetiva da causa raiz no Jira, facilitando a posterior classificação e identificação de problemas por ferramentas de IA ([00:29:49](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.xbtj5fjxbeaf)).
  - **Direcionamento Estratégico e Métricas para Times de Operação**: Eduardo Costa questionou se as evoluções da plataforma que não geram \*tickets\* ou retrabalho se encaixam nas prioridades do time de operação ([00:31:00](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.7b8nz7r77sh4)). Ana Lucia respondeu que a priorização depende da capacidade da equipe de justificar o impacto das melhorias, destacando que as demandas genéricas sem justificativa de impacto relevante terão dificuldades em serem priorizadas ([00:32:33](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.kyey96vnq3dg)). Ana Lucia planeja revisar o formato das agendas mensais, criando duas agendas distintas: uma para entregas relevantes e outra para métricas (\*Dora Metrics\*, \*NPS\*, \*FinOps\* e qualidade/custo das aplicações) ([00:36:09](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.39n1jaox3rm2)).
  - **\*\*Gestão de Mudança (\*GeMud\*) e Conformidade com o BAC\*\***: Rodrigo Silva De Carvalho destacou a fragilidade interna na gestão de mudança e propôs amadurecer a ideia, começando o trabalho na área de \*banking\*, que é mais fiscalizada pelo BAC (em referência ao Ofício BAC 40). Embora a rastreabilidade via \*Pull Requests\* (PRs) e CI/CD exista, não há um registro formal da solicitação que resulta na entrega em produção, e isso precisa ser melhorado com o uso do Jira ([00:39:11](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.ilznqja6gerb)). Com a aquisição do \*Endbank\* e a mudança na classificação da Creditas como conglomerado financeiro, as regras e a fiscalização do Bacen ficaram mais rígidas, exigindo maior rigor na gestão de mudança ([00:41:40](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.beh6lyqjgofg)). O plano é implementar um controle mais rígido na parte de \*banking\* até o meio do ano para cumprir o compromisso assumido com o Bacen ([00:42:43](https://docs.google.com/document/d/1WWYz9Dznwvj5rjAXctK6bKyHRDDll1IH3H8qUtXUYoU/edit?ouid=108913238464406425154#heading=h.lwju8a2maq3s)).

### Próximas etapas sugeridas

  - Ana Lucia fará o rascunho do documento que detalha a meta, escopo e pontos de atenção para os clientes de teste que tenham auto equity, estejam adimplentes, e consigam usar a gestão de empréstimo e a área de gestão de cartão.
  - Ana Lucia agendará um follow-up na próxima semana com Rafa Léel e Cuzan, e compartilhará o documento rascunhado sobre os usuários de teste de cartão com o grupo.
  - Sergio Orugian Scudelari Telles conversará com o time para entender como é feito o teste, se é automatizado ou feito por um testador.
  - Ana Lucia pegará novamente o link do Banco Central ou Receita sobre o formato do CNPJ alfanumérico e o compartilhará com o grupo.
  - Ana Lucia e o grupo sênior se adiantarão na análise do CNPJ alfanumérico e apresentarão atualizações na agenda presencial da próxima semana.
  - Ana Lucia revisará e definirá o formato das agendas mensais de métricas para os agrupamentos atuais, mantendo as agendas suspensas até que o formato seja fechado.
  - Rodrigo Silva De Carvalho amadurecerá a ideia de gestão de mudança, alinhando com Eduardo Costa e Aurélio, e compartilhará o assunto na próxima semana.
  - Ana Lucia fará as anotações da reunião.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=YpTKMF3ed4e7EssWWkqwDxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 3 de mar. de 2026

## Alinhamento Semanal - Transcrição

### 00:00:00

   
**André Paz:** A gente realmente precisa ter isso segregado.  
**Alexandre Santos:** Boa. Só ia tirar uma dúvida aqui quando a gente fala redirecionar pro ambiente teste, tipo, seria ali no no BFF ter essa inteligência, tipo, se o CNP, se o CPF do cliente for X, a gente redireciona os end points ali para bater em staging. É isso que a gente tá falando.  
**Sergio Orugian Scudelari Telles:** Eh, eh, em suma, isso, mas não seria no BFF, entendi que seria em outra, numa camada mais acima. Mas é isso, tipo até na, acho que usando chegou a falar da Cloud Flyer,  
**Eduardo Costa:** Yeah.  
**Sergio Orugian Scudelari Telles:** algo assim.  
**Eduardo Costa:** É, não sei se vai ser possível, mas imagina que o app ele ele faz a chamada pro BFF, né, que é um acesso público. E esse acesso hoje ele passa pela Cloudfir, né, como outros acessos públicos. Eh, a ideia era que a Cloud Fer ela teria a capacidade de identificar na requisição qual é o usuário, se ele tá no escopo de teste, se ele tem alguma característica. E aí o a o próprio Cloud Fair iria direcionar essa requisição para o ambiente de teste. Então, eh não seria preciso alterar isso no LAP da Acreditas nem nada nesse sentido. E aí essa requisição cairia no BFF de staging, né?  
   
 

### 00:01:48

   
**Eduardo Costa:** E aí sim lá teria também que ter algum tratamento, né? Acho que esse nível de detalhe a gente ainda não conversou,  
**Alexandre Santos:** É,  
**Eduardo Costa:** mas  
**Alexandre Santos:** o que vai quebrar aqui é o token de autenticação, né? em PR de são diferentes.  
**Eduardo Costa:** exatamente.  
**Ana Lucia:** Parece que o Zanon já fez um teste disso no passado, não tão distante e tinha funcionado apontando pro ambiente de stage, né? Eu acho que assim, tem tem um ponto que a gente precisa seguir com o Zan e com o Rafa Léel, que é como isso vai ficar configurado ali na Cloud Flir e etc, mas também tem uma questão nossa aqui, né, de de como a gente se organiza para que a gente minimamente consiga ter esses usuários criados dentro dessas condições. Então, a gestão de empréstimo, a gente criar uns três, quatro, o pessoal falou dois, um para cada loja e eu prefiro, né, ter o doburo. Então assim, eh quatro usuários, dois para cada loja ali, pelo menos, eh, com esse cenário de adimplente para visualização da gestão do empréstimo. Acho que é importante. E aí a gente precisa ali com Sérgio entender que esse mesmo usuário que a gente tá criando aqui para gestão do empréstimo, a gente vai ter que ter ele criado, ele vai ter que ter ser criado pra gestão de empréstimo no produto de autoequit, certo?  
   
 

### 00:03:15

   
**Ana Lucia:** que é o produto que a gente vai lançar com o cartão. E lá em cartão, esse usuário vai precisar existir com o fluxo básico de gestão do cartão também. M.  
**Eduardo Costa:** Você sabe dizer, nun fala desse ambiente, usário de teste e mapear os casos de uso, eh, para alguns desses cenários seria um um caso de uso mais de só leitura, sabe? Eh, eh, sei lá, vai ter parcelas disponíveis, tal. Aí hoje a pessoa pode fazer mudanças lá e talvez eh algumas mudanças não não tragam muito valor, né, pro cenário de cartão de crédito em relação ao contrato. Eh, então algumas dessas ações elas podem meio que ser falsas no sentido os dados são exibidos, mas não necessariamente esse usuário vai ser capaz de executar todas as ações ou teria que tudo  
**Ana Lucia:** Mas acho que isso que a gente tá prevendo,  
**Eduardo Costa:** é.  
**Ana Lucia:** não vai ter mesmo todas as ações para executar,  
**Eduardo Costa:** Ah.  
**Ana Lucia:** até com o tempo que a gente tem é inviável. Eh, e aí eu acho que por isso que eu separaria no curtíssimo, médio e longo prazo, né? Acho que pensando em longo prazo, minha visão, a gente deveria ter um ambiente de sandbox pós-produtivo, pelo menos das principais pontos de entrada de aplicação. Embaixo poderia est mocado pra gente reduzir custo e não ter que subir toda a nossa infra outro ambiente, mas eu acredito que no longo prazo a gente deveria conseguir testar por completo o app num ambiente de sandbox, né?  
   
 

### 00:04:58

   
**Ana Lucia:** Mas eu acho que isso é um segundo passo, é um passo grande que não vai dar tempo agora pro lançamento do produto do cartão, mas que a gente deveria seguir trabalhando porque com a questão do lançamento oficial do produto depois em produção, a gente pode cada vez ser mais analisado pela pelas lojas e também hoje já é uma dor essa questão de não ser possível fazer nenhum tipo de teste no aplicativo em produção. paraas áreas operacionais e e o time de design. Então, tem uma outra dor aí vinculada a esse problema, né?  
**André Paz:** refletindo enquanto a gente tá tá conversando, eh quando a gente fala que a gente queria uns usuários de testes ali com os contratos adimplentes, a de implência é uma característica temporária. Eh, se eu gerar um empréstimo que tem parcelas que vencem no mês que vem até o mês que vem, se eu não registrar um pagamento disso, de alguma forma não fizer alguma alteração, esse contrato vai se tornar inadimplente, pensando ali no funcionamento do sistema e dessa coisa toda. Eh, acho que para resolver o curto prazo ali, eventualmente a gente consegue simplesmente fazer o cadastro dos dados, mas de fato para ser uma solução que perdure ao longo do tempo ali, a gente vai ter que desenvolver, vai ter que mocar algumas coisas ali, desenvolver uma lógica do que que é que a gente quer que apareça no app, porque os contratos, por exemplo, para eles permanecerem adentes no formato que a gente quer, a gente vai precisar modificar eles.  
   
 

### 00:06:41

   
**Douglas Oliveira Apolinario:** Mas ô paz, por se tratar do ambiente staging, será que não tem um end point, alguma coisa que a gente dá uma marretada no banco só para  
**André Paz:** Cara, hoje não. Hoje a gente tem scripts, por exemplo,  
**Douglas Oliveira Apolinario:** marcar?  
**André Paz:** que cadastram dados de teste em stage. Então, quando a gente precisa de uma massa nova de testes, a gente vai lá e insere novos dados e usa os novos dados. Como a gente tá falando que eh vão ser dados específicos atrelados a um um usuário ali, uma noção de um cliente, por exemplo, eu entendo que a gente precisa de uma coisa diferente, senão a gente vai ter um cliente com 100 empréstimos,9 deles inadimplentes e mais um, entendeu? usando a massa de dados de stage. Então não não acho que vai ser por aí o caminho. M.  
**Ana Lucia:** Quem que é  
**Eduardo Costa:** É, lembrando que, oi, pode falar. Eh, não sei se a gente de fato usaria isso, mas lembrando que em stage a gente tem uma um projeto de de pack, é o Arimok, né,  
**Ana Lucia:** Tô  
**Eduardo Costa:** que lá você a gente consegue configurar dado uma rota que tenha um comportamento específico, retorna esse dado. Dá para deixar o retorno até de forma dinâmica e tudo mais.  
   
 

### 00:08:00

   
**Eduardo Costa:** pode ser uma abordagem melhor do que obviamente colocar coisas em código e tudo mais, mas a gente quando a gente avançar mais pensando na implementação, aí a gente verifica se dá para usar ele.  
**Ana Lucia:** fazendo enquanto falamos, tá? Tô escrevendo um pouco isso que a gente tá falando. Qual que é a nossa meta data, qual que é o o escopo que a gente vai trabalhar? Então, clientes que tenham auto equity, estejam a de implantes, área da gestão do empréstimo e que tenha cartão e consiga mexer na área de lá. E aí eu vou pedir para que vocês contribuam nesse material, não se importem nesse primeiro momento com o formato, mas com todos esses pontos de atenção que vocês vê, tá? Então para a gente manter o cliente adimplente, vamos ter que ver tal coisa e etc e tal. Aí o Sérgio vai ter um ponto ali que é um pontinho de exclamação que de interroga de interrogação, de exclamação, não, acho que pode ser um asterisco. Tentando descobrir aqui um asterisco que é, cara, pra gente mandar esses usuários de teste para pras lojas, a gente precisa ter um fluxo básico no cartão de gestão de cartão, senão não adianta, né? Eles vão entrar lá e não vão ter nada para testar, não vão vão morrer na praia.  
   
 

### 00:09:30

   
**Ana Lucia:** Eh, então eu vou vou fazer isso hoje, tá bom? E aí eu vou compartilhar com vocês e vou marcar uma agenda de FUP desse tema na semana que vem também com Rafa Léel e Cuzan. Eh, porque tem uma parte importante que tá ali com eles, que é esse redirecionamento, né? M.  
**Sergio Orugian Scudelari Telles:** Não, uma coisa que eu vou até falar com o aqui é entender como é feito esse teste, né? se é um teste automatizado ou se é um teste feito por um algum teste, eu não sei como é feito. Вот.  
**Rodrigo Silva De Carvalho:** Eh, só para dar a minha contribuição aqui, essas revisões elas normalmente são full bot,  
**Sergio Orugian Scudelari Telles:** Угу.  
**Rodrigo Silva De Carvalho:** depende do tamanho do comit, da versão que você tá subindo, aí cai para um revisor. Aí por isso que eu falei que normalmente é uma navegação simples que eles fazem, não precisa necessariamente ser transacional. Na casa passada a gente tinha os usuários para cada loja e apesar da gente conseguir chegar no nível de liberar o transacional, eles nunca chegaram a fazer com 10 anos de hospedagem na loja,  
**Sergio Orugian Scudelari Telles:** Так.  
**Rodrigo Silva De Carvalho:** tá?  
   
 

### 00:10:46

   
**Rodrigo Silva De Carvalho:** Eles nunca fizeram. Então, acho que o escopo não precisa ser tão grande de liberação para para esses usuários, mas os principais fluxos da aplicação, muito provavelmente eles vão validar, principalmente o visual, assim, extrato, eh, a gestão de cartão, muito provavelmente, se tiver o wallet, eles ficam em cima disso, porque é transacional. Eh, e aí um ponto sobre o stage em um ambiente é que se essa revisão, quando acontecer essa revisão, seja bote ou cair para um revisor, se no primeiro login da aplicação falhar, eles começam a colocar isso num block listam a negar as submissões das versões. Então, começa a ficar cada vez mais criterioso, colocam uma lupa ali em cima da loja. Então é importante colocar isso na avaliação. Se for direcionar para stage, qualquer disponibilidade, eles começam a dar denai na versão.  
**Ana Lucia:** A gente tá sente do risco,  
**Rodrigo Silva De Carvalho:** No.  
**Ana Lucia:** a gente não queria ir por esse caminho. Eu sou a pessoa que mais tá defendendo a gente criar um ambiente apartado de sandbox, minimamente com as principais aplicações ali dessa parte de visualização do app nesse ambiente pós-produtivo. E aí poderia mocar o que tá por dentro, né? Tudo bem.  
   
 

### 00:12:07

   
**Ana Lucia:** tipo lowan persons e afins, poderia tá mocado, mas eu acho que o problema agora é tempo. A gente não tem tempo hábil, talvez para trabalhar num numa coisa um pouco mais parruda, mas que deveríamos seguir por este caminho, sabe?  
**Rodrigo Silva De Carvalho:** Uhum.  
**Ana Lucia:** Depois do curtíssimo prazo,  
**Rodrigo Silva De Carvalho:** Entendi.  
**Ana Lucia:** a gente tem que seguir trabalhando num plano melhor.  
**Rodrigo Silva De Carvalho:** É, esses são os principais pontos lá que eles avaliam assim. E aí hora ou outra, quando cai na revisão de um revisor de fato e não bote, aí eles começam a pegar no pé e o denai vem rápido assim, submeteu em 10 minutos os caras negam a versão.  
**Sergio Orugian Scudelari Telles:** Mhm.  
**Rodrigo Silva De Carvalho:** O que que eles ficam muito de olho? Se a gente tiver SDK de inspeção, eh, SDK fica coletando localização, se a gente não fizer o preenchimento dos formulários declarando que tá coletando esse tipo de informação e eles pegarem isso na revisão, é capaz de rolar até um bloque do app na loja. Então, eu não sei se tem, mas se tiver, é importante que esses formulários de coleta de dados estejam todos preenchidos lá na loja.  
**Ana Lucia:** A gente não tem ainda,  
   
 

### 00:13:17

   
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Ana Lucia:** mas a gente gostaria de ter essas SDK.  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Rodrigo Silva De Carvalho:** Boa.  
**Ana Lucia:** Tá bom? Beleza. Então eu vou só rascunhar melhor esse documento compartilho com vocês e marco semana que vem um checkpoint aí mais com quem tá envolvido no tema, tá? Vou marcar o FP e a gente fala aqui no alinhamento semanal de forma mais ampla, só para atualizar o grupo dessa frente e por conta disso, que nem o Rodrigo tem uma experiência, compartilha com a gente, né, e tudo mais. Então, legal. Beleza, Doug. Vai, vai quebrando cabeça lá, vendo o que que você descobre que dá para para nós fazer, tá bom? Que nosso tempo aqui, nosso prazo vai ser um pouquinho agressivo nesse tema. Tudo relacionado a cartão de crédito, a gente tem que ter só em mente que o nosso prazo tanto quanto agressivo. Tá bom? Valeu, gente. Obrigada. Valeu, Douglas. Sempre com emoção. Eh, deixa eu pegar aqui os outros temas que eu tenho. Eu podia estar matando, eu podia estar roubando, mas peço encarecidamente que vocês priorizem no topo das coisas. Eu sei que aí você fala assim: "Nalu, é que tem um monte de coisa, tá bom? Porém,  
   
 

### 00:14:41

   
**Ana Lucia:** quando tua vem entretanto, CNPJ al fá numérico, gente, a única pessoa que preencheu alguma coisa lá foi o Alê com as coisas de collections. Vi que a gente já eh pediu pro time do Recupera Sis Open analisar o impacto do lado deles. Do meu lado, o que que eu estou fazendo? de assim também cobrando arduamente o time de produto para organizar esse tema, para levar pros times, paraa gente fazer isso de forma organizada, né, pros times de de operação, tá? O Massuk já startou o tema com a data préve também, que eu chamei ele para conversar sobre isso. E através da ABCD a gente tá cobrando a data prév e também tá falando paraas outras instituições financeiras que fazem parte da ABCD para se atentarem com a com a questão desse calendário, tá? O que eu imagino é que entre essa semana e a semana que vem, o Igor, o Igor Head de produto que tá na frente, nas frentes de operação, eh, vai trazer alguma primeira versão aí mais estruturada desse tema, tá? Só que qual que é a minha preocupação? Quanto mais a gente demora para levantar os impactos, mais o prazo aperta o nosso cangote.  
**Sergio Orugian Scudelari Telles:** Угу.  
**Ana Lucia:** Então, eu não gostaria de esperar com que os astros se alinhassem para as coisas chegarem super redondas pra gente começar a trabalhar nisso, gente, de fato.  
   
 

### 00:16:05

   
**Ana Lucia:** E aí tá falando de data prév, tá, Sérgio? E Ica,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** a troca de mensagem que o Massuk compartilhou comigo, que ele fez lá com o pessoal da Data Préve,  
**Leandro Zacarias:** Hum.  
**Ana Lucia:** a Data Prév tá menosprezando.  
**Leandro Zacarias:** Hoje, hoje eles são numéricos, né?  
**Ana Lucia:** É,  
**Leandro Zacarias:** O parâmetro dele  
**Ana Lucia:** eles não mandam nem usar a esquerda.  
**Leandro Zacarias:** é um long.  
**Ana Lucia:** Deve ser um int, sei lá o que que é do lado deles lá.  
**Leandro Zacarias:** É. Uhum.  
**Ana Lucia:** E aí?  
**Sergio Orugian Scudelari Telles:** Ah.  
**Ana Lucia:** E aí o cara com quem o Massuk falou da data préve falou assim: "Ah, não tem pacto direto no consignado." São outros sistemas que a gente altera e  
**Leandro Zacarias:** Угуm.  
**Ana Lucia:** que lá no consignado acaba sendo um efeito colateral. Eu falei, é que nem a gente aqui, o é como se a gente tivesse alterando persons, do lado deles é uma alteração como se fosse o nosso persons, só que afeta tudo.  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** Todo mundo que lê Persons é afetado. E aí eu falei para ele,  
**Leandro Zacarias:** Угу.  
   
 

### 00:16:59

   
**Ana Lucia:** é crítico, como é que estão as outras IF se preparando para isso etc e tal. Então ele começou a dar uma uma olhada nisso.  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** Parece que em termos de data prév eles vão terminar de analisar, sabe se Deus o quê? para chamar as instituições para ter aquela conversa lá que eles chamam todo mundo e etc. Faz um ponto de controle sobre isso, tá? Mas a gente sabe que tem vários outros fornecedores. Tem aquela questão agora também aí, Rodrigo Paz, da IDT, né, que vale a gente entender com a IDT o quanto eles já estão preparados para trabalhar com o CNPJ alfanumérico, qual que é o roadmap deles sobre isso. E nessa migração que a gente fizer, a gente já faz para um formato que depois abarca o CNPJ alfa numérico. O ponto é, o CNPJ fanumérico, ele não vai substituir os CNPJ que existem hoje.  
**Leandro Zacarias:** São os novos,  
**Ana Lucia:** A partir do meio do ano,  
**Leandro Zacarias:** né?  
**Ana Lucia:** os novos vão ser emitidos nesse formato, ou seja, vamos ter um período grande de muitos e muitos e muitos anos, provavelmente eternamente, de convivência desses dois formatos, tá? Então não é que uma coisa vai substituir outra.  
**Leandro Zacarias:** Não é igual a placa, né, de trânsito que eles substituíram.  
   
 

### 00:18:15

   
**Ana Lucia:** O impacto ali consignado me preocupa bastante do lado da data prév.  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** Eu acho que eles não caiu a ficha deles ainda do impacto, sabe?  
**Leandro Zacarias:** É, a gente tem uma iniciativa mapeada ali em Cató.  
**Ana Lucia:** Eh,  
**Leandro Zacarias:** Para isso nós precisamos de pensar  
**Ana Lucia:** é, mas assim, mapeado,  
**Leandro Zacarias:** logo.  
**Ana Lucia:** se não tá priorizado o discovery pra gente trabalhar no levantamento,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** tá lá,  
**Leandro Zacarias:** Não quer dizer nada.  
**Ana Lucia:** não quer dizer nada. E eu gostaria que a gente não esperasse,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** pelo menos vocês aqui, o time senior, se adiantasse nessa análise,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** tá?  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** Porque quando isso bater no time pro time analisar, o tempo vai ser curto,  
**Leandro Zacarias:** Sim.  
**Ana Lucia:** tá? Que que eu vou pedir para vocês? A agenda da semana que vem, que a gente vai fazer no presencial, vou pegar uma sala, eu vou começar por esse tema e eu quero ver atualizações, tá? Pode não estar completo, tudo bem, mas eu quero abrir lá aquele conflence e ver que a gente começou a andar com alguma coisa.  
**Leandro Zacarias:** Uhum.  
   
 

### 00:19:12

   
**Leandro Zacarias:** Se todo mundo tivesse prestado na atenção na aula lá de engenharia de de dados lá de de que um CPF, CNPJ é um documento, é um string, né? um número, né? Seria mais simples. Não faz sentido, né? Tratar como número CNPJ.  
**Ana Lucia:** É, mas a base do da do sistemas tá prévano cobó ainda, né?  
**Leandro Zacarias:** Humum.  
**Ana Lucia:** M.  
**Leandro Zacarias:** É, ainda assim, né?  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Leandro Zacarias:** Quando você vai para uma PI, você deveria minimamente traduzir, né?  
**Sergio Orugian Scudelari Telles:** E aqui dentro a gente vai ter que olhar os complementos que a gente faz de zero, essas coisas.  
**Leandro Zacarias:** né?  
**Sergio Orugian Scudelari Telles:** Eu nem sei como eu,  
**Leandro Zacarias:** Se trarse,  
**Sergio Orugian Scudelari Telles:** eu mesmo não parei para ler, mas esse alfa numérico eu sei que vai ter letra no meio, mas como vai ser a formatação,  
**Leandro Zacarias:** né?  
**Sergio Orugian Scudelari Telles:** essas coisas, todas as máscaras de formatação também, se se mudar a gente vai ter que  
**Ana Lucia:** Sim,  
**Sergio Orugian Scudelari Telles:** mexer.  
   
 

### 00:20:09

   
**Ana Lucia:** eu tinha compartilhado com vocês,  
**Alexandre Santos:** É, vamos  
**Ana Lucia:** eu acho que um link do Banco Central falando sobre era do Banco Central,  
**Alexandre Santos:** aqui.  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Ana Lucia:** alguma coisa central do governo. Depois eu pego de novo e compartilho,  
**Leandro Zacarias:** Alguma coisa.  
**Ana Lucia:** tá?  
**Sergio Orugian Scudelari Telles:** Não, perfeito. Eu só olhei a data de lançamento.  
**Alexandre Santos:** Acho que era da receita.  
**Sergio Orugian Scudelari Telles:** Ja.  
**Alexandre Santos:** E acho que formato ali tá tá bem tranquilo. O que eu não consegui achar é a validação disso. Como é que vai funcionar, né? Tipo, dos lugares que acha, fala que vai continuar na mesma fórmula, mas como é que você vai multiplicar letras uma multiplicação?  
**Leandro Zacarias:** É o que acho que  
**Ana Lucia:** Ah, do dígito, né?  
**Alexandre Santos:** Ador.  
**Ana Lucia:** É só Deus sabe.  
**Leandro Zacarias:** assim muda só naquele meu ao contrário aí, não é?  
**Sergio Orugian Scudelari Telles:** É beleza.  
**Leandro Zacarias:** Que é aquela variação que tem de filial,  
**Ana Lucia:** Mas a gente fica com esse combinado mais forte,  
**Leandro Zacarias:** né? Uhum.  
**Ana Lucia:** tá?  
**Leandro Zacarias:** Eh, a única  
   
 

### 00:20:56

   
**Ana Lucia:** Eu eu quero semana que vem ver que a gente avançou com o tema.  
**Leandro Zacarias:** coisa  
**Ana Lucia:** Pode não estar completo. Eu sei que uma semana é pouco para tudo que tem que se levantar, mas eu quero ver esse tema começando a petração pro nosso próprio  
**Leandro Zacarias:** foi os dias que a gente teve esses casamentos que chegaram e também essa questão do que o  
**Ana Lucia:** bem. Beleza? Se precisarem de ajuda,  
**Leandro Zacarias:** Gabriel Ja.  
**Ana Lucia:** alguma questão, vocês vão me avisando, mas eu acredito que a maior parte das coisas tem vocês têm mais sobre controle.  
**Leandro Zacarias:** Ok.  
**Ana Lucia:** Acho que o mais difícil é data prévia porque é governo, né? Aí a gente fica meio que na dependência, não tem muito como cobrar.  
**Leandro Zacarias:** A  
**Ana Lucia:** Te cobra, mas não dá efeito, né? cobranç.  
**Leandro Zacarias:** gente vai ter que correr quando eles definirem, né, que eles vão dar uma data e a gente vai ter que se adequar.  
**Ana Lucia:** Exato. Aquelas coisas da data prévia. Semana que vem eu vou fazer uma atualização,  
**Leandro Zacarias:** É. Uhum. No sábado, né, geralmente,  
**Ana Lucia:** uma coisa pequena aí para vocês se adaptarem no fim de semana.  
   
 

### 00:21:44

   
**Leandro Zacarias:** né? Geralmente nos fim de semana,  
**Ana Lucia:** Exato.  
**Leandro Zacarias:** né?  
**Ana Lucia:** Pro time amar a gente cada dia mais. M.  
**Sergio Orugian Scudelari Telles:** Mas tranquilo, vai mudar a data umas três vezes antes.  
**Leandro Zacarias:** É, é. Eles vão dar uma data e depois vão postergar, postergar.  
**Ana Lucia:** aqui entre nós, tá? E que os times não me ouçam. Eu acho que essa data de julho até sobre isso deve ser prorrogada até por uns  
**Leandro Zacarias:** Não,  
**Ana Lucia:** e-mails aí que eu fui copiada e tal e várias IFs falando: "Não vai dar tempo,  
**Leandro Zacarias:** o impacto é muito  
**Ana Lucia:** não sei". Tarará,  
**Leandro Zacarias:** grande.  
**Ana Lucia:** né? Porque o governo trouxe o tema como se fosse algo super simples e tem várias instituições financeiras se manifestando sobre  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** o impacto disso.  
**Leandro Zacarias:** RPS, né?  
**Ana Lucia:** Mas eu não gosto de contar com a sorte.  
**Leandro Zacarias:** Imagina isso.  
**Ana Lucia:** Eu gosto de ter o plano A, o plano B, o plano C, o plano D. O plano A é julho,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** temos que estar preparados. Se a gente tiver o nosso levantamento pronto, as questões mapeadas, o esforço estimado e isso depois mudar, a gente tá no lucro.  
   
 

### 00:22:46

   
**Ana Lucia:** Agora, se ninguém consegue convencer o governo de mudar isso e chega julho e a gente não tá preparado, aí a gente tá na roça. Então vamos nos preparar pro pior cenário, tá? que é considerar que realmente em julho a gente vai ter que fazer isso acontecer.  
**Leandro Zacarias:** Deixa eu me lembra o bug do Milênio  
**Ana Lucia:** Você sabe que eu também fiz essa analogia na minha cabeça.  
**Leandro Zacarias:** é,  
**Ana Lucia:** É.  
**Leandro Zacarias:** eu acho que quem quem quem dava com Detran passou pela mesma coisa. Quando inventar de colocar letra nas placas, número nas placas aqui, né?  
**Ana Lucia:** É,  
**Leandro Zacarias:** É letra no meio dos números que eles converteram um pras placas que existiam eles converteram um número em  
**Ana Lucia:** é sim. O Mercosul,  
**Leandro Zacarias:** letra,  
**Ana Lucia:** né?  
**Leandro Zacarias:** né? É,  
**Ana Lucia:** O padrão do Mercosul e tal. Mas é isso,  
**Leandro Zacarias:** eu uma curiosidade,  
**Ana Lucia:** tá?  
**Leandro Zacarias:** o carro que bateu no carro da minha esposa era a placa cinza ainda. Então,  
**Ana Lucia:** Ah, o meu é ainda não zoou não.  
**Leandro Zacarias:** é, aí, então, aí quando eu vi, eu falei, mano, será que esse cara tem seguro?  
   
 

### 00:23:39

   
**Sergio Orugian Scudelari Telles:** Será que na luta  
**Leandro Zacarias:** É preocupação pós depois.  
**Eduardo Costa:** Ah, mas não necessariamente algo ruim.  
**Sergio Orugian Scudelari Telles:** segura?  
**Leandro Zacarias:** É,  
**Eduardo Costa:** Acho que tá com placa cinza é porque tá com a pessoa há muito tempo,  
**Leandro Zacarias:** é,  
**Eduardo Costa:** por exemplo.  
**Leandro Zacarias:** pode ser também,  
**Eduardo Costa:** É.  
**Leandro Zacarias:** mas é um carro mais antigo,  
**Ana Lucia:** Meu carro é de 2016.  
**Leandro Zacarias:** geralmente.  
**Sergio Orugian Scudelari Telles:** É, o seguro vai ficando caro,  
**Leandro Zacarias:** É,  
**Sergio Orugian Scudelari Telles:** cada vez mais também com o carro antigo.  
**Leandro Zacarias:** é, é.  
**Ana Lucia:** Mas é que assim que nem meu caso, meu carro é 2016,  
**Sergio Orugian Scudelari Telles:** Ah.  
**Ana Lucia:** eu comprei ele em 2019. Carro para mim é para mim elevado do ponto A para o ponto B.  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** Eu não entendo nada de carro. Meu carro nunca deu problema. Enquanto ele não der problema, eu vou ficar com ele. E é isso,  
**Leandro Zacarias:** É isso aí.  
**Ana Lucia:** entendeu?  
**Leandro Zacarias:** A, eu vi que tem um um uma tendência agora do pessoal trocar por carro de 20 anos para não pagar IPVA,  
   
 

### 00:24:17

   
**Ana Lucia:** É,  
**Sergio Orugian Scudelari Telles:** É uma boa,  
**Leandro Zacarias:** né?  
**Ana Lucia:** tem esse também.  
**Sergio Orugian Scudelari Telles:** hein? O Zaka já é playboy. O Zaka gosta de carro,  
**Leandro Zacarias:** Eu gosto.  
**Ana Lucia:** O Zaca é quando precisar de uma consultoria,  
**Sergio Orugian Scudelari Telles:** tal.  
**Leandro Zacarias:** Eu não vou negar gostar.  
**Ana Lucia:** então eu pergunto pro Zaco, porque o meu carro eu tive que contratar um caçador de carros,  
**Leandro Zacarias:** Hum.  
**Ana Lucia:** porque eu falei: "Eu quero um carro seminovo, eu não entendo de carro". Quais as chances de alguém abrir o capô, falar que o carro tá ótimo, eu não entendo de nada, comprar o carro e ele dá problema. Aí eu contratei na época um cara caçador de carro e que na verdade não me custou nada porque eu eu comprei o  
**Leandro Zacarias:** Bom. Uhum.  
**Ana Lucia:** carro abaixo da FIP e aí o carro mais o valor dele deu a FIP do carro que eu comprei. Foi um bom investimento. Carro até hoje não deu problema. Só faço  
**Leandro Zacarias:** Era bom. Acredita as altas.  
   
 

### 00:25:01

   
**Ana Lucia:** revisão.  
**Leandro Zacarias:** Era legal. A, o a garantia vitalícia funcionava, eu usei e funcionou.  
**Ana Lucia:** Ah,  
**Leandro Zacarias:** Eu comprei um carro aqui. Não acredito.  
**Ana Lucia:** o Zak é muito menos para conseguir nada Z. Ô, você é usário.  
**Leandro Zacarias:** Não, eu tive, eu tive também aqui.  
**Ana Lucia:** Teve.  
**Leandro Zacarias:** É,  
**Ana Lucia:** Olha só.  
**Leandro Zacarias:** tive, mas era no privado. Pode ver no histórico aí. Tem meu CPF aí.  
**Ana Lucia:** Ô  
**Leandro Zacarias:** E não fui eu que quitei não,  
**Ana Lucia:** louco,  
**Leandro Zacarias:** né? Porque teve uma discussão esses dias, teve uma pessoa que quitou o contrato aí e deu migué, sabe? Eh,  
**Sergio Orugian Scudelari Telles:** Sério?  
**Ana Lucia:** entendi.  
**Leandro Zacarias:** mas eu o meu quitei de  
**Sergio Orugian Scudelari Telles:** Boa.  
**Leandro Zacarias:** verdade.  
**Ana Lucia:** Outro  
**Sergio Orugian Scudelari Telles:** Bom, pelo menos você fez do jeito certo, né? Tem comprovante, tem tudo,  
**Leandro Zacarias:** Tenho,  
**Sergio Orugian Scudelari Telles:** né?  
   
 

### 00:25:45

   
**Leandro Zacarias:** tenho tenho transferência.  
**Sergio Orugian Scudelari Telles:** Tem que você conhece o processo.  
**Leandro Zacarias:** Foi, foi certinho.  
**Ana Lucia:** ponto que eu queria passar, gente, sobre os times de operação, tá? A gente tá bastante focado, eu tô, tenho cobrado bastante vocês das agendas pra gente falar dos programas, entender as evoluções, mas a gente não pode esquecer dos times de operação. O trabalho deles é tão importante quanto dos times que estão com os programas. Eh, e aí tem só alguns recados gerais aqui para eu repassar com vocês, só para garantir que estamos na mesma página, né? Eu sei que o Igor fez um comunicado pros L e pros PMs, não sei se esse grupo se atualizou do tema, né? Mas é importante primeiro trabalho ali pra gente garantir que a gente  
**Leandro Zacarias:** Ah.  
**Ana Lucia:** mensura direito as coisas é o ponto único de entrada de todos os chamados pelo meio dac, né? Então, a gente já tentou fazer isso várias vezes e a gente tenta reforçar, mas agora de fato com uma frente que atua só nisso, a gente tá formalizando. Então, conversem com os Ls, conversem com os times, que tudo precisa ser registrado dentro do Gira. Nesse momento não é ainda o melhor formato. A gente gostaria que em algum momento o Gira do Minudatec fosse um só.  
   
 

### 00:27:05

   
**Ana Lucia:** dali a gente fosse distribuindo as coisas e etc. Tá?  
**Sergio Orugian Scudelari Telles:** Угуm.  
**Ana Lucia:** E também tem um trabalho que a gente tem se provocado e provavelmente o time de design em algum momento vai entrar para ajudar, que é rever a experiência ali. É caótico, né? Eu mesmo quando vou abrir um chamado, eu me perco. Eu não acho as coisas, eu não sei qual que é o link, eu não acho sozinha. A experiência é bem ruim. A gente cria os me ajuda tec orientado à visão do desenvolvedor que vai atender e não de quem tá abrindo o chamado. Então, para quem abre o chamado, muitas vezes não é fácil, não é intuitivo achar, nem colocar ali o que quer. E aí isso também faz com que role esses pedidos por fora, né? querendo ou não, por mais que a gente formalize ali, que tenha um ponto único de entrada, se no paralelo a gente não melhorar a experiência dos clientes internos na abertura desses chamados, a gente vai continuar lidando com esse caminho alternativo, porque a pessoa se sente perdida, não sabe o que faz, né? Então, no paralelo vai ter isso. Também tem uma frente que deita, eh, tava já está fazendo em deita, que parece que tem evoluído bem, que a gente também vai tentar instituir para os times de operação como um todo, que é o uso de IA para dentro do Slack para abrir chamada, tá, pros times os tickets.  
   
 

### 00:28:25

   
**Leandro Zacarias:** Não.  
**Ana Lucia:** E aí parece que ficou bem legal lá o que Data fez e tudo mais, tem rodado bem. Eh, acho que é dentro da frente de DBRE, eles têm trabalhado dessa forma, então eles estão avançando numa poque aí disso, né, para eles ali.  
**Leandro Zacarias:** M.  
**Ana Lucia:** E a gente depois deve trazer esse formato também paraas outras áreas, tá? Então, o primeiro ponto, não esqueçam, formalizar tudo. A gente sabe que os times fazem muitas coisas na surdina e não é na maldade. Na verdade, é na maior boa vontade do mundo. Eles recebem um chamado, sai fazendo um chamado, não, um uma mensagem na slendo. A gente precisa que as coisas estejam registradas e que eles entendam o porquê. Senão parece que a gente só tá fazendo por burocracia. Então, levar a mensagem adequada para eles de que a gente precisa mensurar o tempo que a gente leva com essas coisas pra gente ter força para criar uma demanda de causa raiz, criar uma função que não existe pro time da operação, tudo isso, né? Então, não descer também com time só façam porque estamos mandando, mas explicar para eles o impacto deles trabalharem nessas coisas sem registro, tá? Outra coisa importante, pode falar,  
   
 

### 00:29:49

   
**Alexandre Santos:** Não, continuando no tema de de tickets aqui, acho que só para trazer uma coisa que a gente tá fazendo e aí se servir para alguém também. Eh, tá bom. Eh, outra coisa que com o time a gente tá evoluindo é quem atendeu o ticket ir lá no no Gira e deixar uma descrição de qual era o problema, porque muitas vezes as pessoas fecham e às vezes o o título,  
**Sergio Orugian Scudelari Telles:** M.  
**Alexandre Santos:** a descrição que o usuário abriu não exemplifica pra gente o que que era o problema. E aí, por que que a gente tá reforçando pra galera que tá atendendo colocar no giro qual é o problema? Porque depois a gente consegue passar uma IA e meio que classificar quais são os problemas. A gente fez isso, eh, passando na informação que a gente tem no ticket hoje, só que aí ele vai pelo que o usuário tá falando e não pela causa, então dificulta um pouco da gente evoluir nessa tração. Então, combinado com o time aqui é quem atendeu dá uma breve descrição ali eh mais objetiva no ticket, não pro usuário, né, mas na descrição interna ali de qual era a raiz do problema e depois a gente vai fazer uma classificação para tentar pegar mais rápido  
**Sergio Orugian Scudelari Telles:** M.  
**Alexandre Santos:** causas as raízes. Acho que é um um modelo que dá para replicar pros.  
   
 

### 00:31:00

   
**Ana Lucia:** Fala aí,  
**Eduardo Costa:** uma dúvida sobre atividades eh que são priorizadas importantes para esses times de operação, né? A eu entendi que a principal métrica que vai ser acompanhada nesse time de operação é melhorar eficiência, né? reduzir trabalho, isso tá muito ligado aos tickets.  
**Leandro Zacarias:** M.  
**Eduardo Costa:** Então, acho que por isso que vai ser uma métrica de acompanhamento de redução e até mesmo para acompanhar o que tá sendo feito. Eh, mas considerando que o esse time de operações ele é o responsável por manter os sistemas e plataformas, eh, é comum aparecer a necessidade de fazer evoluções assim nos componentes, não evolução só de atualizar a versão A para B, mas às vezes de melhorar um processo ali que não necessariamente tá gerando retrabalho ticket, mas é uma melhoria para um plano de evolução da plataforma. Eh, isso faz parte do contexto como prioridade para esse time? Pode ter alguma eh algum problema de priorização, dado que isso não seramente tá atrelado a um objetivo maior de redução de de tickets, de de retrabalho e coisas nesse sentido?  
**Ana Lucia:** O que eu diria que depende. Por isso que todos os times de operação também tem PMS para ajudar a gente com as priorizações. Lembrem aquele ponto que eu já vinha trabalhando com vocês e da gente não ter mais demandas genéricas de engenharia, acho que de alguma forma era também já preparando a gente para amadurecer nesse quesito.  
   
 

### 00:32:33

   
**Ana Lucia:** A gente tem que ser capaz de explicar o impacto do que a gente vai fazer. Se a gente não consegue explicar o impacto que vai gerar, melhorar por melhorar, tem várias coisas que dá sempre pra gente ir melhorando, né? Agora assim, a gente tem que conseguir justificar. Se eu não fizer isso, o que que acontece, né? E a gente direcionar nossos esforços pro que faz sentido, pro que vai trazer impacto relevante. Atualização de lib, por exemplo, tem uma questão de segurança que a gente precisa atuar e etc. Eh, agora tem algumas coisas que eu já vi que os times muitas vezes não têm maturidade. Ah, eu quero fazer tal coisa, mas você quer fazer por quê? Não consegue explicar. Esse tipo de coisa vai ser difícil priorizar, gente, porque tem que ter justificativo, né? Por isso que eu acho que depende, sabe, D? Eu acho que aquilo que a gente consegue justificar o impacto vai entrar na priorização normalmente. Aquilo que ah, a gente quer fazer porque a gente quer fazer um teste, ah, a gente quer fazer porque vai ser melhor e a gente não conseguir argumentar, justificar, vai ser mais difícil, tá? Eh, mais algum ponto, gente, aqui sobre isso? Yeah. Beleza. Ainda falando.  
   
 

### 00:34:03

   
**Leandro Zacarias:** Acho que só só sobre esse tema eh benefícios, por exemplo, ele usa um projeto separado, né, que eu me ajuda a benefit a gente vai, pelo que eu entendi, vai unificar tudo num único projeto, né?  
**Ana Lucia:** Em algum momento, sim. Acho que no deserto não, eu acho,  
**Sergio Orugian Scudelari Telles:** อ  
**Leandro Zacarias:** Tá sim.  
**Ana Lucia:** mas em algum momento sim.  
**Leandro Zacarias:** É porque iss isso isso dificulta um pouco a movimentação, porque às vezes a gente recebe um ticket que não é do nosso time, às vezes é de um tema, então o pessoal não tem não tem acesso a ao outro projeto,  
**Ana Lucia:** É,  
**Leandro Zacarias:** não consegue fazer essa movimentação. Acho que tá num único local,  
**Ana Lucia:** a gente não sabe,  
**Leandro Zacarias:** ficaria melhor.  
**Ana Lucia:** a verdade é que a gente não sabe, não acredita trabalhar com incidente.  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** Definitivamente trabalhar com incidente não é o formato ideal, não é o que a gente faz hoje, né? Eh, a própria nomenclatura do de BOP, eu acho que gera várias discussões do tipo, ah, mas todo incidente é BOP, não é? e etc. Eh, o formato de trabalho não é padronizado,  
**Leandro Zacarias:** Угуm.  
   
 

### 00:35:05

   
**Ana Lucia:** a gente não consegue ficar mudando um chamado de fila. E também eu vejo muitos problemas de comunicação entre os times nessa mudança de chamado de fila. A gente deveria ter um processo com os times onde a gente fala: "Galera, você pega um chamado e você vê que não é seu." Não é só pegar e movimentar, porque tem uns chamados que chega a ficar ridícula a cena.  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** fica um ping-pong para lá, para cá,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** para lá, para cá, porque as pessoas não se conversam.  
**Leandro Zacarias:** Sim.  
**Ana Lucia:** É uma boa prática antes de você movimentar um chamado para outra área,  
**Leandro Zacarias:** Avisando pelo  
**Ana Lucia:** você conversar com a outra área, garantir que vocês estão alinhados, que é com a outra área e você movimenta.  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** Eu já vi chamada aí em trad, né, do Slack e voltar quase um mês, né? E aí isso fica bem chato, bem ruim. Mas eu vejo com bons olhos essa frente de operação que eu acho que agora a gente vai dar foco nisso, vai evoluir como empresa nesse nesse quesito.  
**Leandro Zacarias:** Угуm.  
**Ana Lucia:** A gente vai começar a falar mais de ITIL. É, é um processo importante o ITIL e e adequar as coisas, né?  
   
 

### 00:36:09

   
**Ana Lucia:** Então, o que a gente chama de me ajuda tec do ponto de vista de erros, bopes e etc, existe um nome de mercado que é incidente e o que a gente atua fazendo  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** configurações ou coisas que não tem funcionalidade, o nome é requisição de serviço, né? E é isso, mas a gente ainda tá um pouco distante de chegar nessa maturidade. Quem sabe até o final do ano a gente vai avançando nesses pontos, tá? Yeah. E aí, o último ponto que eu ia reforçar é com base nisso tudo que a gente falou de operações, métricas, métricas são importantes. Eles e managers, principalmente aí vocês precisam garantir que a gente tenha a visão exata do que está acontecendo no time para que a gente tome melhores decisões, né? As agendas mensais de métricas,  
**Sergio Orugian Scudelari Telles:** Yeah.  
**Ana Lucia:** eu vou mudar um pouco. Eu eu tava derrubando, não sei se eu já derrubei todos, tá? Até porque agora mudou o formato, né? Os times mudaram o formato, etc. Vou dar uma pensada aqui nos agrupamentos que a gente vai fazer. E a mensal eu vou mudar um pouquinho o formato da agenda mensal. Eh, o que eu pensei em fazer é mensalmente ter uma agenda com a dupla de manager e principal das estruturas pra gente passar por entregas relevantes que passaram no mês e o que tá por vir aí mais relacionado a entregas em si.  
   
 

### 00:37:51

   
**Ana Lucia:** E com 15 dias de diferença dessa agenda para outra, a gente tem uma agenda de métricas pra gente entender como uma é o que estamos entregando com 15 dias é como estamos entregando. Então em cima das métricas e aí em cima das métricas que a gente já vinha falando. Então métricas de time no sentido de satisfação, como é que tá o NPS e as outras métricas, né? Dora Mtrix, como é que tá a nossa cadência de entrega e etc. se a gente tá com alguma dificuldade ali e também a o Finops, né? Então, quanto que a gente tá gastando, como é que tá o code das aplicações, então qualidade e custo daquilo que a gente tá entregando, tá? Mas eu tô revisando aqui, pensando no formato, como é que a gente vai agrupar aqui essas frentes agora e aí eu vou compartilhando com vocês. Enquanto eu não fechar isso, a gente fica com essas agendas suspensas, tá?  
**Leandro Zacarias:** Так.  
**Ana Lucia:** um formato que faça mais sentido. Temos 5 minutos. Rodrigo, você quer trazer o tema ali do do Bassin  
**Rodrigo Silva De Carvalho:** Eu  
**Ana Lucia:** ou você prefere na semana que vem você trazer alguma coisa nesse sentido? Yeah.  
**Rodrigo Silva De Carvalho:** acho que vale a pena eh amadurecer um pouco mais a ideia.  
   
 

### 00:39:11

   
**Rodrigo Silva De Carvalho:** Eu vou falar com, já falei com o Eduardo essa semana, fiz um ventil com ele, mas preciso alinhar também com o Aurélio para ver o que que já foi feito no passado disso. Enfim, vou só amadurecer um pouco mais o assunto, aí eu compartilho com todos vocês na próxima semana, mas em resumo é gestão de mudança. Assim, a gente foi, tem um ofício ali do Bac 40. E aí quando a gente entrou no detalhe para compor o documento de resposta, a gente viu a fragilidade com relação a esse assunto aqui dentro, com relação à gestão de mudança. Então, boa parte já existe, a rastreabilidade ali de aplicação dos PR, entre outras coisas. Sim, é auditável, mas quando a gente fala de gestão de mudança mesmo, de o que foi solicitado para ser entregue em PRD e aquela solicitação ela ser mutável, não tem nenhum lugar de estrada. Então a gente tem o GIR aqui, que é uma ótima ferramenta e eventualmente ela tá sendo subutilizada nesse aspecto. Acho que dá para evoluir tentando tomar o cuidado de não tornar o processo burocrático demais, né? Levando em consideração a nossa estrutura, o nosso tamanho, a velocidade das coisas. Mas o fato é que precisa dar um um passinho aí de maturidade nesse assunto.  
   
 

### 00:40:29

   
**Rodrigo Silva De Carvalho:** Acho que tá bem tem funcionado até aqui, mas tem muita oportunidade de evolução. Então vou costurar um pouquinho aqui com algumas pessoas e aí trago algo mais maduro na próxima  
**Ana Lucia:** Boa. Então,  
**Rodrigo Silva De Carvalho:** semana.  
**Ana Lucia:** porque, né, eh, a parte de banking da nossa SCD, ela é mais fiscalizada pelo BAC. Então o que a gente conversou rapidamente, né, Rodrigo,  
**Rodrigo Silva De Carvalho:** Uhum.  
**Ana Lucia:** é que a gente vai inicialmente fazer esse trabalho dentro da parte de bank e a gente vai compartilhando com as demais estruturas benefícios, as dificuldades, como é que isso tá tá evoluindo, eh, com o cuidado de não burocratizar, mas também não deixar tão fácil subir um problema grave, como errar um campo que vai no 3040. né? Então,  
**Leandro Zacarias:** Isso é uma é uma regulação nova ou a gente não não se  
**Ana Lucia:** não é que assim,  
**Leandro Zacarias:** adequava?  
**Ana Lucia:** eh eh o Bassen, assim como auditorias no geral,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** um belo dia fala: "Deixa eu olhar aquele negócio que eu não colhei".  
**Leandro Zacarias:** Tá.  
**Ana Lucia:** Entendeu?  
**Leandro Zacarias:** Porque tá surtindo bastante coisa assim que a gente não era enquadrado, né?  
   
 

### 00:41:40

   
**Leandro Zacarias:** Que agora a gente passa a ser enquadrado depois daquele lance lá do PCC na Pia Lima, que relatórios,  
**Ana Lucia:** O bassin tá pegando mais no pé depois do lance da Faria Lima,  
**Leandro Zacarias:** né? Uhum. Угу.  
**Ana Lucia:** lá dos fundos e etc.  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** E também tem um fator que nesse momento acredita de bem que são um conglomerado eh financeiro.  
**Leandro Zacarias:** Угу.  
**Ana Lucia:** Então até os nossos reports não, a gente não manda mais nós diretamente para o Bassen, pelo que eu entendi. Qual coisa você me corrige aí, Rodrigo? Nós estamos mandando para o Endbank,  
**Rodrigo Silva De Carvalho:** Vende vem.  
**Ana Lucia:** o Endbank Reporta, Bank Creditas,  
**Leandro Zacarias:** Entendi. ele representa a parte bancária.  
**Ana Lucia:** né? E aí o nosso tipo de classificação tem o lance do S1, S2, S3. que é o tipo de classificação da instituição financeira com a aquisição do endank também mudou, então as regras são um pouco mais rígidas a partir de agora,  
**Leandro Zacarias:** อ  
**Ana Lucia:** né? Então acho que é um conjunto de coisas e a experiência que eu tenho com Bassen e com a auditoria externa como um todo, assim, tem um belo dia que você pega um auditor, alguém que fala: "Deixa eu olhar tal coisa".  
   
 

### 00:42:43

   
**Ana Lucia:** Aí ninguém nunca viu essa questão que a gente pegou do 30 40. A nossa suspeita é que sempre esteve errado. Não é nem que a gente inseriu um bug recentemente,  
**Leandro Zacarias:** Угуm.  
**Ana Lucia:** sabe? É que sempre teve assim, mas acho que de novo passa por uma questão da gente eh se estruturar  
**Leandro Zacarias:** Ja.  
**Ana Lucia:** melhor enquanto empresa mais madura hoje do que a gente era na parte de banking. Eh, talvez a gente tenha que colocar controles adicionais porque ali o que acontece é bastante crítico e aí a gente vai entendendo a partir dali o que vale a gente disseminar pros times que trabalham mais relacionados à FTEC, né? Tá bom. Aí o Rodrigo tá com várias ideias, tá procurando pessoas, dei alguns nomes para ele também, ele vai atualizando a gente, mas a gente teve que dar um retorno pro Bassem de um controle bastante mais rígido do que o que a gente aplica hoje.  
**Leandro Zacarias:** M.  
**Ana Lucia:** Então ali na parte de banking até o meio do ano, muita coisa vai ter que mudar em termos de processo pra gente tá compliance com aquilo mesmo que a gente se comprometeu na resposta que subiu ontem pro Bassen, tá? M.  
**Leandro Zacarias:** Vai ter que exer algum fluxo de aprovação formal, né, nesse processo.  
   
 

### 00:44:01

   
**Ana Lucia:** Sim,  
**Rodrigo Silva De Carvalho:** Sim,  
**Leandro Zacarias:** Famosa Gemud ali, né?  
**Ana Lucia:** nós já temos,  
**Rodrigo Silva De Carvalho:** é o o Gud assusta,  
**Ana Lucia:** tá gente? Gemud,  
**Rodrigo Silva De Carvalho:** né?  
**Leandro Zacarias:** É,  
**Rodrigo Silva De Carvalho:** Mas  
**Ana Lucia:** é, nós já temos, tá?  
**Rodrigo Silva De Carvalho:** sim.  
**Leandro Zacarias:** algumas empresas chamam de Germude também.  
**Ana Lucia:** Quando um PR é quando um PR vai paraa produção,  
**Leandro Zacarias:** Jov.  
**Ana Lucia:** a nossa esteira de CSD já tá registrando uma mudança,  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** é que foi feita da forma mais transparente possível para reduzir o atrito e etc e tal.  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** Tá?  
**Leandro Zacarias:** Uhum.  
**Ana Lucia:** Mas essa questão da da Gimud é uma conversa antiga. Eu trabalhei numa outra empresa que há muitos anos a gente também já tinha feito esse processo. Então a gente enquadrava alguns sistemas naquela GMU de pré-aprovada que tem um fluxo menor, que não tem que passar pelo comitê, pelo CAB, etc., né? E também a gente implantava isso na esteira de CD. Então, quando o dev mandava o negócio pra produção, já abria a Gemud, registrava.  
**Leandro Zacarias:** Угуm.  
**Ana Lucia:** na hora que fazia rollback, eraback da GMO, a gente registrava. Então tem formas, né? Mas talvez nem todo o sistema e nem todo contexto a gente vá conseguir da mesma fazer da mesma forma pela criticidade de cada um, né? Tá bom? Eh, outra coisa que eu tô fazendo agora para eu não esquecer, eh, eu vou criar as anotações da reunião e fiquem também sempre à vontade antes da agenda, colocar pautas que vocês querem trazer aqui para compartilhar com o grupo, tá bom?  
**Rodrigo Silva De Carvalho:** M.  
   
 

### A transcrição foi encerrada após 00:46:04

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
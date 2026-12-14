Here is the result of "fetch" for the Page with URL https://app.notion.com/p/383ed3be185b81d8ba6efdcad0b00487 as of 2026-06-18T13:58:45.825Z:
<page url="https://app.notion.com/p/383ed3be185b81d8ba6efdcad0b00487">
<ancestor-path>
<parent-page url="https://app.notion.com/p/383ed3be185b81bb9ba9ffd0f654a77f" title="[Orchestrator/Arq. AE/HE] Daily ‣"/>
</ancestor-path>
<properties>
{"title":"\\[Orchestrator/Arq. AE/HE\\] Daily"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Mari pode liberar a release após testes [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b800592a5c10e2fa71bca]
	- [ ] Falar com pessoal da régua de comunicação sobre a Hub [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b800592a5c10e2fa71bca]
	- [ ] Levar entrega da Hub na reunião do GT [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8093af74f1724a22bd98]
	- [ ] Renato revisar plano de refluxo e interface de comunicação com decisões assistidas [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80fb8dfcfb6b83452648]
	- [ ] Validar com Érica os ajustes de status e textos no componente de decisão assistida [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b806e8f5fc341c14f1ad9][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80c7a5f4d4b92c6c7f50]
	- [ ] Gustavo criar listinha de ajustes até segunda-feira para alinhar com Studio Tools [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b807fb3e1c436452335bd]
	- [ ] Entender como AutoFin está usando a estrutura de análise da LAP [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80aa8e7de7cf02b64f86]
	- [ ] Criar tarefa separada para ajustar estrutura de salvamento de motivos na LAPI [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80329d88fd1738a52615][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8098a904efdbe2b47f36]
	- [ ] Lucas verificar se AutoVist tem endpoint que retorna PDF direto [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80a59717e329d69abb54]
	- [ ] Conversa à tarde sobre fluxo HTML do laudo e escopo [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80908e54f8c77d9f10d4][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8006a91edee236f940f4]
	- [ ] Raul trazer proposta de texto diferente da Hub para cenário direto de contrato [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80718181ca40e72fe4c4]
	### Progresso
	**Hub v0 e Comunicação** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b800592a5c10e2fa71bca][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80168e40da14df3fd05e][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80b6ba03e7a4263dfef0]
	- Hub v0 em code review, finalização concluída
	- Definido que via comunicação o usuário cairá na Hub, podendo ver histórico e clicar para próximas etapas
	- Hub aparece no final do fluxo quando há vistoria, renda ou residência (ações humanas)
	- Tarefa de segurança em refinamento: validação da LAP pelo usuário logado
	- Guards de BFF podem ser criados para barrar acessos indevidos
	**Design System e Widgets** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80f0bf87f53949ba78be][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80029009d0572f82a71d]
	- Estudo concluído sobre como trazer design system para widgets
	- DNS novo gera arquivos CSS que precisam estar indexados no HTML
	- Manu fez PR com alterações e visual do design system novo
	**Autenticação e Claims** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80838d4af979d001433b][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80f5ba81ee0562460e7c][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80799c5dceb07ac99f3b]
	- Discussão sobre acquisition não criar cliente por telefone, apenas por Gmail
	- Decisão atual é baseada em ALF (email)
	- Clientes cadastrados no ALF são replicados automaticamente para Person
	**Biblioteca de Autenticação 3.1** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80d482a1d531747dc438][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b804a8594dad1fa2b40ed]
	- PRs abertos atualizando para versão 3.1
	- Traz informações de security context e correções
	- Audit injetado automaticamente via Datadog
	**Vistoria e Laudo** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80f2b986fcbd71b7ba0f][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80d1a480c13896e0dd31][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80a59717e329d69abb54]
	- Upload do PDF do laudo para doc em code review
	- Iframe subiu pela manhã, ajustes sendo criados após feedback de Érica
	- HTML do laudo tem imagens renderizadas por JavaScript, conversão complexa
	- Alternativa com Playwright seria pesada e com vulnerabilidades
	**Decisão Assistida e LAPI** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80fb8dfcfb6b83452648][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8093a9e3f2394dbf6e88][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8095b484f966e08e1f1f][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8053b46be0e68e95cc9e]
	- Plano de refluxo montado para integração com decisões assistidas
	- Lista de motivos vai morar na LAPI
	- Estrutura de análise herdada do AutoFin, precisa cuidado para não quebrar contrato
	- Motivo ficará em branco (sem pré-preenchimento) e será salvo como ID de motivo
	**Outras Tarefas em Andamento** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80e2b54ae8f42d9a68b6][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80169d3ccad9b5ad29ed]
	- Tela de User Asset: esqueleto pronto, fazendo ajustes conforme Figma
	- Tarefa sobre reload na tela de oferta: análise em andamento, modificações em texto, polling e tempo
	**PI Planning Q3** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b807eaadbc25f310988e8][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80088b44e7d66570ad8e]
	- Três iniciativas criadas usando Product Issue Creator
	- Edição de telefone e email será discutida para definir se fica com CJ Tools ou cada squad
	### Bloqueios
	**Estrutura de Análise na LAPI** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b8053b46be0e68e95cc9e][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80bea1f4f52d9054c018][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80aa8e7de7cf02b64f86]
	- Estrutura compartilhada com AutoFin impede alterações diretas
	- Necessário entender como AutoFin usa a estrutura antes de fazer mudanças
	- Complexidade em adaptar campos para salvar motivos separadamente de observações
	**Conversão de HTML do Laudo** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80d1a480c13896e0dd31][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80a59717e329d69abb54]
	- Formato HTML com JavaScript dificulta conversão para PDF
	- Solução com Playwright é pesada e abre vulnerabilidades
	- Dependência de verificar se AutoVist tem endpoint alternativo
	**Status e Textos em Decisão Assistida** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80499d89cd6d0104ccc0][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80738224eff6feb28ca8][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80c7a5f4d4b92c6c7f50]
	- Dúvida sobre status "rejected" quando pendenciar vistoria
	- Risco de confundir analistas com nomenclatura
	- Componente genérico dificulta ajustes pontuais de texto
	**Versionamento da Hub** [^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80eab5e4f7363512a939][^https://www.notion.so/383ed3be185b81bb9ba9ffd0f654a77f#383ed3be185b80e0b48cc3b29d39082b]
	- Confusão sobre versões v0, v1, v2
	- Hub v2 será modificação de UI e alteração de pré-requisito
	- Cenário direto para contrato ainda não mapeado tecnicamente
<empty-block/>
	<empty-block/>
<empty-block/>
	Então ontem era dez da noite e eu tava jantando. Hoje vamos jantar antes. Depois com a menina pra dormir.
	Bom dia, pessoal.
	Gente, a release tá saindo! A gente vai fazer uns testes agora? Vocês querem subir hoje? Boa, acho que a Mari pode mandar, hein? Eu vou falar com o pessoal da régua de comunicação. Uma dúvida: se eu entrar, por exemplo, duas semanas depois? Ele vai para a Hub ou ele vai para a última etapa?
	Ele só chega na hub se chega na comunicação, né? Eu acho que é interessante a pessoa logar, ver o que foi concluído, ver o que falta. Faz sentido.
	Bom dia, pessoal.
	Mandando aqui pra ajustar a comunicação. Esqueci, foi mal, gente.
	Deixa eu pegar, foi no canal de arquitetura? Achei já.
	Gente, é muito emocionante trabalhar com vocês.
	Inclusive, posso já dar um spoiler de PI Planning, das iniciativas de Q3. Para criação de iniciativa, é Product Issue Creator. E aí eu usei ela para criar as iniciativas de Q3. É estava funcionando. Legal. É, vamos ver. E e aí eu criei três iniciativas.
	e o outro, eu nem sei quanto vai ser pra gente, edição de telefone e-mail. Esse daqui eu puxei uma discussão ali para amanhã. E aí eu não sei o quanto isso ficaria com o CJ Tools ou ficaria com cada squad. Amanhã eu vou discutir melhor e depois eu trago para vocês, tá bom?
	Amanhã então na reunião lá do GT que sempre tem, que daí eu vou trazendo as atualizações para vocês, eu vou levar a entrega dessa hub. Boa tarde, beleza? Deve estar faltando pouco aqui pra gente. A acquisition não tá criando o cliente de telefone. Cria a conta, só cria o Gmail.
	Se existir o telefone eu uso o telefone, se não existir eu estou criando novo. É que hoje ele tá baseado no claim, né? Isso é importante porque quando a gente olha para consignado, não tem claim. Consignado não faz o processo. Eu insiro ele no momento que eu estou validando outra coisa.
	Acho que teve uma conversa desse ponto né, Aurélio? Aí o componente JTP fica responsável em disponibilizar essa informação. Alex, isso é uma limitação para a gente... Mas parece que isso tá no código. Foi uma decisão nossa de só ir por e-mail, né? Na verdade, hoje ele nasceu com base em ALF,
	Pedir outras claims ali, não com base em alfa. Então para eu ter configuração via back-end através do Autact Loan. Na hora de embedar, o que a jornada do cliente vai solicitar para o cliente? Se a gente quer forçar a validação, é ruim... Para eu cadastrar um token, eu vou ter que ter passado por uma etapa anterior de autenticação.
	Na verdade é fluxo do Alf. Uma vez cadastrados os clientes lá no Alf, isso já é replicado para a Persson também. Então tem todo o processo aí automático, então não precisa dependência do back.
	Em questão de segurança não teria problema realmente. O front-end ele tá orchestrando IPEDWALF que é pública.
	Aí eu propal o critério de mecanismo de segurança dele de autenticação.
	É que o problema é que depois a gente só precisa lembrar como é que fica esse mecanismo de OTP lá para outros canais. A gente perde só essa questão, né?
	Outro componente.
	Mas por isso que eu falo que quando a intenção, ela já fica meio cadastrada e reaproveitável.
	Puxa pra gente o board.
	Eu puxo aqui.
	Vou começar pelo board de User Asset aqui. Estou focado nessa tarefa da tela ali de... Eu não peguei outras tarefas para realmente focar nela. Já tenho aqui boa parte do esqueleto. Mas ainda estou fazendo ajustes para contemplar o que tem no Figma ali.
	Eu vi que tem uma pasta de inspection lá dentro. Dentro de inspection, só para separar os componentes que eu criei. Subir de novo pro testing stage, porque os testes que eu estou fazendo no ambiente local por enquanto.
	E a outra tarefa de refinamento lá que eu fiz o mapeamento. Ontem a gente discutiu o refim e aí já fiz uma primeira quebra de tarefas. Eu só trouxe dois pontos ali que eu coloquei no comentário pra gente acertar aqui, principalmente a Tati, pra ficarmos na mesma página, engenharia e...
	и продукт.
	Bom, essa que está em code review é aquela para a gente fazer o upload do PDF do laudo para a doc. Aquela do Iframe subiu agora de manhã, e aí ontem eu estava falando com a Erica, mostrando pra ela como tinham ficado as telas, aí tem alguns ajustes pra fazer, acabei criando essa tarefa.
	Como a gente recebeu o acesso para consultar o laudo semana passada. Eu comecei a revisar algumas coisas que a gente tinha planejado, e acho que o formato como o HTML chega pra gente... Então as imagens são renderizadas por um script JavaScript. Converter isso de uma forma tranquila, né?
	Seria usar uma lib do Playwright que também acaba usando uma imagem do Chromium. Isso é bem pesado e também abre algumas vulnerabilidades para o backend. Eu pedi pro Lucas dar uma olhada pra ver se a AutoVist tem algum endpoint que retorne esse PDF direto pra gente.
	Vai saber. Mas é só um aviso. Essa parte do laudo que tem até o desenho aqui, eu também estou... A partir dele criando uma spec, uma doc para colocar no Confluence, para ter mais bem documentada a parte dessa criação do laudo. Qual foi a solução escolhida?
	Bom, ontem eu mandei já aquela... Então a gente já mandou lá para a Lua Application. O kit, orquestrador, pra gente já fazer essa estrutura, tá? E aí em paralelo já também montei aquele plano de como é que fica o refluxo em si. Aí até te mandei, Renato, um tempinho para olhar para a gente fechar.
	Essa interface de comunicação entre o que a gente tem aqui e as decisões assistidas, para a gente fazer as coisas casarem. E a questão de nomenclatura também, né? Acho que só ajeitando esses detalhes aí, eu só vou incorporar um outro brainstorm que eu fiz separado para a implementação em si do orquestrador. Mas depois que incorporar nesse documento e tiver essa validação aí, a gente já compartilha, tá?
	Isso tudo tá dentro do balde de lista de motivos ali, que vai morar na LAPI, né? Eu não estou ainda mexendo dentro da lápide. Beleza. Mas a gente pode se dividir também pra fazer essa parte. São várias coisas, né? A gente tem a questão lá dos motivos. E a gente tem o segundo pedacinho que é o motivo já pronto.
	Olha, eu já tenho essa razão aqui, que ela vai ser emitida junto com esse teste. Eu não coloquei ainda crude dessas informações e tal. Eu não olhei para esse aspecto, tá? Pelo motivo, o que vai disparar, né? Ele recebe já um enunzinho falando interno?
	Mas realmente tem essa outra ponta aí que fiquei na dúvida mesmo. Eu estou com um refim de lista de pendência. Ou já sensibilizar o orquestrador através de eventos ali.
	Bom dia, TankTankutivew, o Marcelinho deixou um comentário ali. Aproveitar uma parte do código para o package compartilhado. E é isso, sigam sem impedimentos.
	Mari?
	Puxei essa tarefa agora há pouco, que é aquele problema que o usuário fica dando um reload na tela de oferta. Eu tô analisando ela ainda, tem algumas coisas para serem modificadas como texto, polling e tempo, e aí eu vou começar ela ainda agora de manhã.
	Só estou finalizando a análise, mas não tem muitas atualizações ainda. Hoje a gente usa essa tela no início. O texto é bem genérico, sabe? Acho que achei o texto bem legal. A gente até tinha combinado com o design para não ter essa tela no final. Acho que a gente não implementou ainda, né?
	Он еще и скрипок кидает.
	Vale tanto para o início, antes da oferta, como também para a etapa de contrato.
	Essa que está em code review é basicamente a finalização da hub v0. e já está em code review, tá? Não atualizou. Você consegue atualizar, Igor? O que tá ali é o login que eu preciso também merjar. Não foi para code review ainda a doc da Hub. Eu puxei para refinamento uma tarefa importante de segurança que é a validação da LAP pelo usuário logado.
	Eu passei o link para a Mária e ela conseguiu entrar na Hub. Nós já temos endpoints para isso. e a gente consegue criar um guard de BFF para barrar esse cara. É v2 ou v1? Tô confuso agora. Eu já fiz um estudo de como trazer o design system para os widgets ali.
	E aí o DNS novo gera arquivos CSS que precisam estar indexados no HTML e tal, mas existem formas de contornar isso? E aí o Manu já fez uma PR fazendo tudo que eu tinha falado para fazer de alteração. Já com o visual do design system novo, tá?
	Boa, terminamos a daily?
	Tem dois pontos aí de pós dele.
	Pode mandar aí, eu falo depois.
	Bom, o primeiro ponto é sobre a decisão que a gente tomou de pendenciar lá na decisão assistida também ser ali um... Uma ação de rejeitar a vistoria, só que aí o problema é justamente sobre o status que vai aparecer aqui, né? Quando eu faço o períciar, escolho o motivo e aí eu confirmo esse periciamento, eu vou ter o mesmo tipo de rejected aqui para essa tarefa?
	Talvez não faz mais sentido ter só o botão de aprovar e reprovar? Eu fico na dúvida, Gustavo. A gente pode validar com a Érica? Eu fico na dúvida de confundir os analistas, sabe? internamente a gente transforma esse pendenciar em rejeitar. Porque daí futuramente, quando existir de fato pendenciar, ele já sabe ali
	Não vai ter que mudar a atuação dele, entendeu? Isso vai ser salvo lá na LAPI, então a LAPI vai ter um campo ali específico para diferenciar o que é o motivo de recusa, mas que pode... prossseguir, só que o problema é o que vai aparecer depois na tela.
	Então, pra eu mudar isso aqui, eu teria que intervir nesse componente aqui. Mas, Gustavo, eu acho que eu daria essa tarefa como concluída nessa etapa aqui. A gente fala com o sujeito para ajustar ali. um refactor ainda de ajuste para fazer nesse header.
	Mas você tá dizendo concluída e rejeitada? A gente pode fazer todos os pequenos ajustes de uma vez só. Não necessariamente como rejeitado, a gente olha o tipo do status para mostrar a informação correta e não gerar rejeição. Mas se eu usar o rejected nesse modal de perenciar, ele vai mostrar desse jeito aqui.
	Isso não, mas como ele é um componente genérico. O que eu estou dizendo é que talvez não valha a pena você focar nisso aqui. E faziam vários ajustezinhos de uma vez só, né? Cara, para mim é um problema de design. o texto tem que ser um só para os dois cenários.
	Não é só o ajuste, pode ser que eu tenha isso aí lá na listagem. De fato, concordo que não precisaria se preocupar. Só avisa ela ali.
	Beleza, o segundo ponto aqui é sobre essa listagem. Então ele tá aparecendo assim atualmente.
	Então, o ponto é anotar várias coisas que a gente tem que fazer e passar para o Studio Tools. Vale a pena abrir o PR colocando todos os tipos já e com a tradução correta. Na?
	Eu me preocuparia mais com o funcional. Não só para fila, mas aí, Gustavo, tem reuniões semanais. Então, se você puder fazer uma listinha até segunda-feira ali pra mim, você me manda e aí eu alinho com eles. Se não der pra segunda, você me fala que eu acho que o papo é só terça ou quarta, se não me engano.
	Já vai ter botão separado? Só interferência, Marcelinho. Eu fiquei preocupado com a fala da Tati, para a galera se acostumar. Isso vai gerar uma quebra de expectativa. Não, tranquilo. A minha dúvida era mais se o botão estava assim. Tem que sair sozinho e ir embora.
	a gente está no monorepo, então daria para gente criar algum objeto ali global. Se for aquele step, é esse nome aqui, sabe? Isso vai ser usado em praticamente todo lugar, né? É amigável, como tá no monorepo, é possível ser compartilhável em um só local, entendeu?
	Mm-hmm.
	Eu abri uns PRs aí, atualizando... Atualização para 3.1, tá? Essa versão traz todas as informações de security context e mais algumas correções ali. Diretamente para o Datadog. Então não sei se vocês lembram que lá em Pearson e em alguns outros serviços, tem uma função lá no Datadog que permite o audit, né?
	Então a gente colocou isso na lib de autenticação e isso é injetado automaticamente nas aplicações agora. Então eu abri alguns packs para dizer.
	No BFF seria alguma diferença? A gente tem que comentar ali manualmente, né? Mas eu acho que dá para a gente automatizar esse processo com a biblioteca que a gente tem compartilhada lá do HTTPClient. Era para pensar em alguma forma de fazer com que ele injete automaticamente também.
	Boa, eu queria falar de Hub na verdade. A gente liberou, mas qual era a nossa premissa, né? Eu acho que talvez vale só um recap da gente. Não sei se faz sentido para vocês. Eu tinha entendido que a gente tinha quebrado uma v1. Fiquei confuso agora de V0, V1, V2.
	Porque eu lembro que no refinamento a gente de fato fechou a hub como sendo a entrada principal da proposta quando volta do login. Aí eu fiquei na dúvida se isso vai ser feito, já foi feito ou não. Mas é mais tipo a gente fechar... Só trazendo mais pontos também, entrou o refresh token, como que a gente sabe que é um login?
	A gente perde uma referência. Se bem que dá para a gente saber quando foi feito o refresh token. Acho que os fluxos, por padrão, quando logam, jogam o usuário no dashboard, certo? Se o refresh token não funcionar, talvez ele vá para lá sim. O usuário, quando ele vier pra aplicação, ele tiver autenticado, ele se mantém na aplicação onde ele caiu.
	Então o fluxo, ele continua na rota que ele está. Mas ele já selecionou oferta, ele vai para a próxima etapa. O logon não está autenticado, não tem nada. Ele não vai pelo dashboard lá. A ideia agora para a primeira versão é que via comunicação o usuário caia na Hub.
	Em vez de eu comunicar para ele a tela redirecionando, ela consegue ver o histórico. Ela clicar, ela vai para a documentoscopia. Isso é a entrada, a entrada da HUB de comunicação. e sem vistoria não faz sentido, é a hub no final do fluxo. Aqui entra aquela pergunta do climática.
	Esse é um cenário em que o usuário pode chegar no final. Ele tá ou rodando no recover, ou rodando política de contrato lá. Um cenário com vistoria ou com renda ou com residência não é tão automático, não é tão rápido, porque eu dependo de uma ação humana. Então é por isso que a gente vai ter a HUB no final.
	Sei que não tenha tão urbana, vou mostrar uma informação na hub. Eu sei que ele tem uma ação humana dependente ainda, talvez vamos mudar o texto da Hub para um texto diferente. Essa proposta o Raul ficou de desenhar, eu acho que ele ainda não trouxe, não lembro de ter visto na thread.
	É uma proposta que ele vai trazer ali, tá? quando é só direto contrato. Isso a gente não tem mapeado em técnico. Provavelmente entraria ali com a hub. agora a gente pode priorizar isso. A Hub V2 a princípio... Ela é só uma modificação de UI, uma alteração de pré-requisito.
	Os corpos da V2 da RAM é isso. Aí a gente teria uma V3 da RAM. Quando a gente estiver destruturado, a gente consegue liberar ali também. Só dando um geral.
	Bom, eu tenho só um último ponto sobre a decisão assistida.
	Beleza, sobre aquela questão do motivo, beleza, vai ficar em branco aqui, não vai ter nada pré-preenchido pelo que a gente alinhou ontem e não vai também preencher nada aqui na parte de notas. quando ele coloca uma descrição aqui no subrecurso da Lape, vai ficar salvo o motivo.
	Vocês enxergam algum problema ficar dessa forma? Acho que são duas coisas separadas. O motivo vai virar um ID de motivo, aí o de baixo é a observação da análise que ele tá fazendo. Eu vou ver uma forma do front separar isso. Não, nesse momento ele tá salvando tudo em observations, porém o analysis ele tem outros campos aqui que a gente pode explorar aqui para salvar nesses outros campos.
	Eles salvam algumas coisas aqui sim. Mas tá falando que aqui poderia ser um lugar? A ideia é isso aí, virar o ID. O motivo que a gente está criando. Seria o ID do motivo do recurso que a gente está criando a parte.
	Olhando aqui está um pouco confuso mesmo. O motivo é um só, por tarefa, em princípio. Só um ponto aqui, essa estrutura é usada por alto fim também. Isso já tem um outro nível de complexidade, então não dá para a gente alterar essa estrutura. Então a gente herdou algumas coisas da estrutura de alto fim.
	Então por isso que tem essas informações e aí a gente vai ajustar para não gerar uma quebra de contrato tão grande aqui no processo.
	AltuFin tá usando essa análise da LAP?
	Não, a gente que usa. Eles usam essa análise assim para fazer o resultado. Isso foi feito durante o processo de migração do Salesforce para o portal de operações. Sim, mas o recurso é o mesmo para V0 e para V1. Quem criou o Notes foi ele também, tá? Tem mais alguma coisa ali que a gente colocou como compartilhada? Ah, débitos, débitos agora também compartilhado.
	é importante para a gente ter o cuidado aí. O reason deles ali, document is invalid. é só que ao invés de colocar um enum eles colocaram O item type ali, na verdade, pode ser document, pode ser uma política que foi rejeitada. São aqueles itens lá que aparecem.
	Hoje a gente só tem um, então a gente pode ignorar análise e simplesmente vir vazio. só essa estrutura aqui de context result, context observations assignee, mas ele não salva nada aqui nesse analysis groups. Eu forcei aqui o endpoint de criar tarefa e esse analysis group foi junto.
	ali embaixo esse History. Isso aí ele está salvando. Isso aí é automático, Renan. Isso aí não tem opção. Ele gera automaticamente toda vez que altera um status ali. Ele é um histórico de step. Mas o único que deveria estar resultado é análise grupo. está discordando do Renan. Vai aproveitar o que está aqui.
	Mas a análise global é o resultado da tarefa como um todo. Aí a gente tem o outro nível que é escopo principal. Várias estruturas. Porque lá em Autofill a gente mostra um formulário gigante. Com vários campos dispersos, por exemplo, e a pessoa vai validando nome, CPF, endereço, ele vai validando um a um.
	Não significa que a gente não possa incrementar alguma coisa aqui, tá? Mas eu não fugiria muito da estrutura, tá?
	Boa, só desculpa pular o Marcelinho, mas aí a resum é de fato o texto puro. A gente poderia ter um ID nesse caso. Seria o motivo que foi selecionado no caso.
	Fiquei em dúvida só essa questão do motivo. É um motivo só ou uma lista? Eu tinha entendido que por necessidade lá eu posso ter mais de um motivo. Apesar de eu estar analisando isso daí, eu posso ter mais de um motivo para esse item aí de análise. <br>O motivo é um só, pelo que eu entendi.
	É uma lista e você escolhe um motivo. <br>É, eu deixaria uma lista, tá gente? Deixaria uma lista, não fixaria ali. Eu trabalhei com alguma coisa, uma lista. Essa estrutura foi feita pelo time de formalização.
	Eu ia sugerir, Gustavo, não sei se é você que está com essa TFS, mas primeira coisa, entender como é que a Autocin tá usando, A gente vai deixar mais claro para vocês. A gente precisa de um grupo de string e de objetos. É legal entender como é que eles estão usando.
	Eu vou separar essa atuação que eu estou fazendo atualmente. Eu falei que eu não sei se é você ou o Renato, cara. Aí a LAP tem que ser adaptada e tudo mais. É uma outra mesmo, porque assim, eu vou fazer minha tarefa e ela vai salvar em observations por enquanto.
	Beleza, a gente ajusta uma outra tarefa.
	Mas não dá para lançar depois? Para mim é blocker, para a gente lançar. O ideal é já ter certinho o pontinho ali.
	É um bom ponto, para teste aqui nosso não impacta, mas acho que na hora de rolar o cloud deve ficar difícil. Isso bloqueia só o PR? Não é evolução, não bloqueei não. O merge pode subir, Aurélio. Eles segurando lá, não vai chegar nenhuma tarefa aqui pro backoffice.
	A gente vai fazer o merge em prod, mas isso aqui não vai ser ativado ainda para os analistas.
	Mas a gente consegue testar criando um step manualmente.
	Eu tô parado na frente da farmácia. Eu quero entender melhor o fluxo lá que você comentou desse HTML e tudo mais. Agora não vou conseguir falar com você de manhã, mas se conseguir puxar uma hora à tarde... Só pra gente entender o escopo, tá? O Lucas tá apoiando aqui ainda, mas ele tá com um monte de contexto adicional lá.
	Aí eu quero ver com ele pra gente assumir essa comunicação. Tentar pedir para o AutoViz já gerar no formato dependente do que a gente ficar tentando transformar HTML em informação útil aqui para artigos. Qualquer horário que tiver livre na minha agenda.
	Beleza, combinado.
	Valeu, galera. Bom trabalho.
</content>
</page>
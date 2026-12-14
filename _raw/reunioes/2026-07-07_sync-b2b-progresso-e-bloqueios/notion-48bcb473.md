Here is the result of "fetch" for the Page with URL https://app.notion.com/p/396ed3be185b80bf8d6dd87848bcb473 as of 2026-07-07T12:18:04.039Z:
<page url="https://app.notion.com/p/396ed3be185b80bf8d6dd87848bcb473">
<ancestor-path>
<parent-page url="https://app.notion.com/p/396ed3be185b80399b17c3327a57ee87" title="Sync B2B - Progresso e Bloqueios — 07/07/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Sync B2B - Progresso e Bloqueios** <mention-date start=\"2026-07-07\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Concluir testes em stage e confirmar consumo dos eventos [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b808381ced1464104015b][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8033acd1f520240c4a4d]
	- [ ] Subir código para produção após validação em stage [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8033acd1f520240c4a4d]
	- [ ] Iniciar testes com parceiros específicos após deploy [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8033acd1f520240c4a4d]
	- [ ] Manter a equipe atualizada sobre os testes através do canal (sem esperar o sync) [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8019a9f8c58a17d2711c]
	- [ ] Trazer discussão sobre modelo comercial vs autosserviço para Tati [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80f7b2e3c95517dda3b2][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b801c85c5dbe6a7bea46d]
	- [ ] Explorar com Tati, Raul e Érica a estratégia de produto para diferentes perfis de parceiro [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b803ca7d2fdf8edb46026][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80fda436f861db010b75]
	- [ ] Discutir com Renato e Jô sobre decisões de negócio relacionadas ao impacto na dinâmica do time de parcerias [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8008b04beeae61160d00]
	- [ ] Evoluir a questão dos status para melhorar o autosserviço e reduzir demanda nos analistas [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8039b356f68c2ffa0136][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b805fa569ee1655eae129]
	### Progresso
	- **Implementação de eventos B2B**: A implementação estava teoricamente completa, faltavam apenas os testes [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b808381ced1464104015b]
	- **Correção de erros**: Foram identificados e corrigidos problemas nos eventos implementados por outro desenvolvedor (atributos faltando, tipagem errada, falhas de serialização) [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b808381ced1464104015b]
	- **ACLs aplicadas em stage**: As ACLs foram aplicadas e as correções já foram subidas [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b808381ced1464104015b][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80f8abf2d6fcdc073439]
	- **Testes retomados**: Os testes estão voltando em stage após as correções [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8071b4f3c69db748a97b]
	- **Novos perfis**: Liberação prevista de perfis de vistoria, renda e residência na esteira nova (provavelmente hoje ou amanhã) [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80789a72cc19f268ee6e]
	- **Remoção de filtro**: Será removido o filtro que impedia clientes com contato anterior com a Acreditas de entrarem na nova esteira [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80e4a724f485c35e0234]
	- **Aumento de volume**: Com as mudanças, o volume esperado deve triplicar [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8026afddfbe1c331372e]
	- **Meta de contratos**: Objetivo de sair de 6 contratos para pelo menos 50 contratos no mês [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b806096cad8266052903e]
	### Bloqueios
	- **Incidentes em B2B**: Múltiplos incidentes em B2B atrasaram a aplicação das ACLs e os testes [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b808381ced1464104015b][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80f8abf2d6fcdc073439]
	- **Eventos implementados incorretamente**: Descoberta de erros na implementação dos eventos durante os testes, causando falhas no Datadog de stage [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b808381ced1464104015b][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8071b4f3c69db748a97b]
	- **Perfil de parceiro comercial não contemplado**: Existem parceiros que não utilizam a jornada de autosserviço e dependem de contato comercial direto, modelo que ainda não está estruturado [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8038b3d5d6f50bc8870e][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b805a848ac38768b1e538]
	- **Impacto na dinâmica do time de parcerias**: O time de parcerias pode não ter compreendido a mudança no fluxo de trabalho - hoje os parceiros enviam documentos por e-mail e o time da Acreditas faz o upload [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b805a848ac38768b1e538][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8008b04beeae61160d00]
	- **Escala de parcerias**: O modelo atual dificulta a escalabilidade do time de parcerias [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8008b04beeae61160d00]
	- **Status e acompanhamento pós-cadastro**: Parceiros usam o autosserviço para cadastro, mas recorrem aos analistas para acompanhamento, gerando gargalo [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b8039b356f68c2ffa0136][^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b805fa569ee1655eae129]
	- **Impacto em Home**: Para o produto Home, o modelo comercial representa 40% da geração B2B e 100% utiliza o modelo não-autosserviço [^https://www.notion.so/396ed3be185b80399b17c3327a57ee87#396ed3be185b80fe8c70fca33e960045]
<empty-block/>
	<empty-block/>
<empty-block/>
	Ah, vou ser demorado, hein?
	Feliz Ano Novo!
	Você acompanha a Copa do Mundo? Mais ou menos.
	espanha passou hein o pessoal faz bagunça aí
	Bom dia, pessoal. Bom dia.
	Bom dia, pessoal.
	Bom dia. Bom dia. Bom dia. Bom dia.
	Aqui do nosso lado tem só o Carlos e o Léo, mas eu acho que eles não vão, e o Renan que já desconfirmou. Já podemos começar aqui.
	Boa, é da parte de acquisition aqui pessoal, a gente atrasou um pouco, é esses testes em stage, rolou uns incidentes aqui, um atrás do outro em B2B. A gente ficou envolvido aqui e faltou aplicar as ACLs em stage, quando a gente aplicou descobrimos que os eventos que já haviam sido implementados por outro desenvolvedor estavam todos errados, faltando atributos, tipagem errada, aí começou a dar falha na serialização.
	até flopou lá o Datadog de Stage. A gente corrigiu já, subiu a correção e agora tá voltando os testes novamente em Stage. para poder iniciar em produção, mas basicamente a implementação teoricamente estava completa, só faltavam os testes, a gente começou a gerar os leads para gerar os eventos, percebeu que não estava chegando
	consumir nos eventos, mas estava gerando certinho, correto, era só do nosso lado aqui que não, só que durante esse tempo de aplicar a CL, até aplicar, rolou vários incidentes em B2B aqui que trazeram todo... desenvolvimento do time aqui, mas estamos seguindo agora sem impedimentos depois desse probleminha aí, dessa realização errada.
	Boa, mas vocês tem uma nova previsão quando vocês finalizam? A gente aplicou ontem, vai voltar os testes agora pela manhã, vamos criar mais lindes agora de manhã e confirmar o consumo dos eventos certinho, confirmando... Aí a gente já sobe para a produção e já pode iniciar aquele teste com os parceiros específicos. Boa. É... Acho que tem um ponto que é até legal que o Léo entrou.
	Depois acho que a gente tem que explorar um pouco com a Tati, Raul, Érica, tem que explorar um pouco o nível de produto. A gente vai estar com um perfil de...
	de parceiro que o cliente utiliza a jornada de autosserviço, né, mas tem um perfil de parceiro que não interage com acreditas dessa forma. que geralmente é um contato mais via comercial, esse perfil de parceiro a gente ainda não estaria contemplando. que a gente não tem time comercial ainda. Não sei se há uma estratégia nossa, talvez, pensando em futuro, se a gente ainda quer esse modelo.
	que passa pelo parceiro, de forma mais direta, ou se a gente não deveria evoluir para algo diferente, talvez mais autosserviço. Se a gente quiser esse modelo, acho que a gente precisa estruturar um pouco como a gente faria isso. E o que talvez tem de diferente em relação ao online, porque quando a gente começar a implementar algo de comercial ali para o cliente de online, a gente já previu que seria necessário para o...
	no B2B. Você pode falar, Léo. Eu até cheguei a levantar essa bola, Ronaldo, porque me preocupou bastante, porque tem realmente esse perfil de pessoas que elas não vão entrar no autosserviço, quer dizer, elas obviamente podem entrar, mas em nenhum momento, eu acho que o time de parcerias entendeu
	que essa é uma mudança na dinâmica de trabalho deles. E isso é uma das coisas que mais me preocupa, assim, porque hoje a dinâmica é os clientes, os parceiros abrem o lead. mandam os documentos por e-mail para o time de parcerias aqui da Acreditas e o time de parcerias da Acreditas sobe os documentos para eles. É tipo um fluxo que não é o que a gente está imaginando, né?
	E é o que traba também em parcerias de escalar, então aqui é uma decisão bem de negócio mesmo assim, que a gente tem que envolver não só a gente, mas sentar com o Renato, com o Jô, com a galera. A gente está pensando em um caminho diferente, o que vocês estão pensando, porque isso realmente me preocupa, Ronaldo. Eu acho que eles não entenderam o tamanho do impacto que o novo AutoEco pode ter no dia-a-dia deles.
	Eu acho que esse é um ponto importante porque a gente vem sendo muito provocado em criar uma esteira que dependa menos de pessoas, né? Acho que pessoas deveriam ser operação, né? deveria ser o último nível de atendimento. Assim, a gente deveria ter soluções para a pessoa se autosservir, eu acho que isso vale...
	para qualquer perfil de cliente, depois ele deveria ir para um agente tentar resolver algo para em última instância a gente ter um cenário da operação, do ser humano na operação, atendendo. Eu acho que isso muda um pouco a dinâmica como é hoje, em B2B, e acho que por isso que é um ponto importante que passa produto e negócios, tá? Por isso que eu citei vocês aí.
	Em AutoEquity são os leads que entram pelo portal, basicamente, que deve dar um pouco menos de 3% do total de leads da BU. Mas pra parcerias, em auto equity não é tão impactante, é mais em home, não é um problema aqui. Mas já tá começando a discutir, né, ter a nova esteira de home, então já é uma coisa que é bom a gente levar agora.
	Porque eles pensam também com calma, não vai impedir os nossos 90%, mas é uma discussão que a gente tem que fazer agora antes que vire um problema.
	e eu não me preocuparia nesse momento e a gente chegar numa solução para esses outros percentuais, sabe? Eu acho que não é um objetivo crítico, porque isso aí a gente vai deixar, vai cair lá na esteira antiga ainda, talvez, tá? E a gente vai tomar uma decisão no final do ano de o que a gente vai fazer com os ad cases aí, certo? Porque, muito provavelmente, pode chegar num...
	no ponto ali, que é uma grande aposta também, que a nova esteira vai aumentar a originação, de simplificação, processos e tudo mais. E por si só, esse aumento deveria, de certa forma, canibalizar esses outros percentuais que estão por fora. Ou seja, ao ponto de que, ok, é mais fácil eu não investir neles agora e simplesmente desligar inteiro, do jeito que tá, do que me esforçar a fazer o processo, tá?
	É uma aposta, tá? Mas eu acho que não vale a pena a gente pensar em grandes soluções aí, tá? Não significa que a gente não precisa conversar, mas só pra gente dividir os focos, né? É, acho que é mais talvez quando a gente chegar pra home, porque em home acho que deve representar uns...
	40% de geração B2B, e em home é 100% esse modelo, tá?
	vai demorar um pouco mais, né? Um pouco mais, tá? Então, assim, mesmo que a gente comece alguma coisa agora em T4, de roaming, a gente tá falando que, é, pra gente... Se a gente atender a esteira inteira, levaria pelo menos mais um ano, ou seis meses aí, no mínimo. É. Bom, eu concordo com vocês. Eu acho que tem que ser uma discussão muito mais eu e a Tati com eles do que envolver vocês.
	Eu acho que é uma decisão ainda estar em produto, negócio, entender essa parte. Acho que não tem que ser mais uma preocupação de vocês, mas é bom vocês levantarem essa bola para a gente já começar a fazer essa discussão. Porque é o tipo de coisa que vai demorar alguns meses, se a gente deixar pra fazer na hora de começar a construir a esteira, aí pode atrapalhar um pouco, então eu vou, eu tenho uma reunião com a Tati hoje.
	Eu já vou trazer esse ponto pra ela, que daí a gente decide se já é hora, se a gente já começa. Mas eu concordo com vocês, não é uma preocupação pra esse grupo aqui mesmo. Agora, Claudio.
	É, um ponto também para melhorar esse autosserviço é a gente evoluir na questão dos status. Hoje o pessoal, eles até usam tudo que tem lá. Só que na hora que chega o acompanhamento, aí eles vão em cima dos analistas, acredita-se, pra qualquer coisa que seja. Então, muitas vezes, às vezes tem um gargalo aí de o pessoal usar mais o autosserviço e demandar menos dos analistas.
	nessa parte, o pós-cadastro. Cadastro ali tá vendo na tela, mas dali pra frente, o acompanhamento, eles, vai em cima dos analistas.
	É isso, nossa parte aqui de aquisition, é isso.
	Boa, pessoal, acho que só para também dar visibilidade para vocês, tá? A gente deve liberar provavelmente entre hoje, imagino que vai ser hoje, tá? Mais Tardar Amanhã, perfis novos ali, né, de vistoria, renda e residência na Estrela Nova. Isso já deve trazer um rumo maior, tá?
	E deve liberar na sequência também, a gente vai remover um filtro. Hoje a gente tem um tratamento que a gente não coloca pra esteira nova. clientes que já tiveram algum tipo de contato com o Acreditas, eles já tiveram um account criado em algum momento. A gente está removendo esse filtro também.
	que aí deve aumentar umas três vezes ali o volume que a gente tem hoje tá já um pouco na estratégia de rampar e gerar alguns contratos a mais aqui né a gente sai do em torno de seis contratos que a gente está aqui para alguma coisa já mais expressiva, tá? Então, obviamente, quando entra a B2B a gente restringe ali o...
	um percentual de B2B que entraria, tá? Mas só para vocês terem visibilidade que a gente já tá pisando no acelerador e acho que aí B2B com certeza se a gente conseguir colocar no ar. Nesse mês, validar e rolautar pode ajudar a gente a chegar nesse número aí que a gente tá perseguindo, tá?
	Boa. Finito.
	Quero sair aí de uma ordem grandeira, mais ou menos, o nosso recorde foi quatro contratos do mês. Eu queria saltar para pelo mínimo, no mínimo, 50 esse mês.
	Então, o Itch.org ajuda a gente nesse processo aí, tá? Itch.org
	Eu acho que é isso, pessoal.
	Vocês conseguem manter a gente atualizado e dos testes? Acho que a gente não precisa esperar o SYNC aqui pra ter o update, acho que a gente tem o canal ali, qualquer coisa vocês vão avisando a gente porque a gente pode antecipar também se vocês derem um ok pra gente antes do próximo SYNC.
	a gente já pode organizar uma subida ali assim que mesmo. Pode ser? Perfeito, perfeito. Confirmando aqui em stage o consumo dos eventos, eu já mando lá em sync no canal. E que o código também está em produção para a gente começar a mandar gente das parcerias já. Quem sabe, nossa semana que vem, nesse mesmo papo, que a gente já está discutindo...
	o primeiro que fechou, isso aí, e dá uma implementação. Então, boa turma. Acho que é isso aí, liberamos uns minutinhos.
	Valeu, galera.
</content>
</page>
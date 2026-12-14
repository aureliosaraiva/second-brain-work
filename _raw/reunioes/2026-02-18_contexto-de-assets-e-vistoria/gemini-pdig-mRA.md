# ð Observações  

 18 de fev. de 2026

## Contexto de Assets e Vistoria

Convidados [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [User Account Squad](mailto:user-account-squad@creditas.com)

Anexos [Contexto de Assets e Vistoria](https://www.google.com/calendar/event?eid=NTR0dG5yYnIzcDA5c2d0MW8ybWN0ZDdhY2cgaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.5zgey3479sg6) [Gravação](https://drive.google.com/file/d/1LBzV0NHeEcmEHOScTajSwjm5VPmLnZrt/view?usp=drive_web) 

  

### Resumo

Eduardo Costa iniciou uma discussão sobre a documentação de Assets (garantias) da Creditas, um componente pilar para produtos financeiros como Auto Equity, Home Equity e Autofin, apresentando as versões V0 e V1 e o contexto de veículos. A versão V0, a mais utilizada e com problemas estruturais como inconsistência de dados e ausência de chave primária forte, é uma API CRUD simples, enquanto a V1, mais recente e focada em veículos, força a consistência de dados ao exigir consulta a fornecedores externos para o cadastro e possui eventos Kafka distintos. O Cartão de Crédito é atrelado a operações de empréstimo (Auto Equity ou Home Equity) que já utilizam um Asset como garantia, e a evolução futura do Asset V1 exige a inclusão de imóveis, revisão do contrato da API e formalização da titularidade, além de estudar a relação com o componente "Colateral".

### Detalhes

  - **Contexto de Assets (Garantias)**: Eduardo Costa iniciou a discussão apresentando a documentação sobre Assets (garantias) gerada no Confluence, que está na seção da equipe de Conta de Usuário, e propôs abordar a visão geral do Asset, as suas duas versões atuais (V0 e V1), e o contexto de veículos, incluindo vistorias e APIs relacionadas ([00:00:00](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.x0zrrfjt4k7j)). O Asset é um componente pilar, junto com "Person" e "Loan Application", criado pela Creditas em 2019 para padronizar e acelerar a construção de produtos financeiros, armazenando os dados da garantia ([00:03:40](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.bp9f199qzkom)).
  - **Produtos Financeiros e Uso de Assets**: Os principais produtos financeiros da Creditas que utilizam o conceito de Asset são Auto Equity, Home Equity e Autofin, todos eles produtos de empréstimo que envolvem alguma garantia ou veículo na operação ([00:02:10](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.hso1t8mfz9wi)). O Seguro também envolve um veículo no processo de contratação, justificando o uso do Asset ([00:03:40](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.bp9f199qzkom)). Embora o Auto Fin envolva a aquisição de um bem, em vez de uma garantia para empréstimo, ele ainda usa a estrutura de serviço do Asset para armazenar os dados do veículo ([00:07:46](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.3og21g5j4xdl)).
  - **Integração de Assets em Produtos Antigos e Novos**: Produtos antigos como Auto Equity (nascido por volta de 2016) e Home Equity (também de 2016) têm seus dados de veículos ou imóveis replicados em vários sistemas (como o "core" ou "Homecore") e no Asset, o que gera inconsistência de dados ([00:09:01](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.uhp0ngifpvdw)). Produtos mais recentes, como o Auto Fin (nascido por volta de 2020/21), usam o Asset como a fonte primária e única dos dados do veículo, o que centraliza a informação ([00:10:28](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.ajv5gsmuzsvf)). Seguros planeja começar a usar Asset como parte de uma reescrita de seus sistemas, já que atualmente não o utilizam ([00:11:40](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.m5itow5w48g)).
  - **Estrutura de Versionamento e Inconsistências na V0**: Os componentes de plataforma (Asset, Person e Loan Application) usam uma estrutura de versionamento onde todas as mudanças são operações imutáveis, gerando uma nova versão do registro, o que permite um histórico completo de alterações ([00:11:40](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.m5itow5w48g)). A versão V0 do Asset apresenta sérios problemas estruturais, como a ausência de uma chave primária forte, o que permite que o mesmo veículo tenha múltiplos IDs de Asset e que os dados sejam inconsistentes ([00:13:02](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.i0wxny5mn3qu)). Além disso, a V0 carece de validação de dados, permitindo a inserção de qualquer informação, o que dificulta a construção de uma visão unificada e consistente do histórico de um cliente ([00:14:25](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.70ab7nu1zbnb)).
  - **Visão Geral da V0 do Asset e seus Detalhes**: A V0 é a versão atual mais utilizada do Asset, considerada por Eduardo como uma "versão alfa" que precisa evoluir. A API da V0 é básica, operando como um CRUD (Criar, Ler, Atualizar, Excluir) simples, e gera um único evento Kafka para cada criação ou atualização, na versão 3 ([00:21:47](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.e899wfxyllrv)). As informações do Asset V0 contêm dados do veículo/imóvel, valor, e um campo para referenciar o titular do bem, embora não haja validação desses dados ([00:23:01](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.gixrkeoj1d2x)).
  - **Contexto de Criação e Uso Limitado da V1 do Asset**: A versão V1 do Asset nasceu no final de 2024 para suportar a funcionalidade de "consulta e pagamento de débitos no aplicativo", que não tem relação com os produtos de empréstimo existentes ([00:28:28](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.o4akx9ihmpqg)). Atualmente, a V1 é usada exclusivamente por esta funcionalidade e é considerada embrionária, o que permite tempo para mudanças estruturais antes de ser adotada por produtos maiores como Auto Equity ([00:29:50](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.je0lsnufgynt)).
  - **Funcionalidade e Estrutura da V1 do Asset (Foco em Veículos)**: A V1 do Asset representa apenas veículos, não incluindo imóveis, e foi desenvolvida para ser mínima e focada no caso de uso do aplicativo ([00:32:42](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.7q9hgphok9f)) ([00:36:48](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.282fl8oindv9)). Diferentemente da V0, a V1 não permite a gravação de dados abertos; o cadastro de um veículo é feito obrigatoriamente através da placa, forçando o Asset a consultar um fornecedor externo confiável para obter e inserir os dados, visando a consistência ([00:34:08](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.axhyc8usy94e)). A V1 tem dois eventos Kafka e uma estrutura de "relations" (versão 4) que busca vincular o Asset a diferentes contextos da Creditas (simulação, empréstimo, seguros), embora a maioria desses vínculos ainda não esteja implementada ([00:31:19](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.fehpktk42ky7)).
  - **Esclarecimento sobre Cartão de Crédito e Assets**: O novo produto de Cartão de Crédito não é um produto isolado e será inicialmente ofertado a clientes de Auto Equity, o que significa que ele está atrelado a uma operação de empréstimo (Auto Equity ou Home Equity) que já possui um bem como garantia (Asset) ([00:18:30](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.ohym16k7gnyh)). O cartão funciona como um limite para liquidar o empréstimo, permitindo o uso livre e parcelado, com o veículo ou imóvel servindo como garantia da operação subjacente ([00:19:40](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.id97govqyq09)).
  - **Necessidades Futuras de Evolução da V1 do Asset**: Para a evolução do Asset V1, existem pontos críticos de análise, incluindo a necessidade de revisar o contrato da API e formalizar a identificação da titularidade do veículo para operações como Auto Equity ([00:42:39](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.cde32toy0qgg)). É essencial expandir o V1 para incluir outros tipos de garantia, como imóveis, embora a consulta de dados confiáveis de imóveis seja complexa devido à natureza dos cartórios ([00:38:06](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.q5apcmmez1tt)) ([00:44:02](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.4noakmlkfuft)). Existe também a necessidade de estudar o componente "Colateral", usado no pós-originação, para entender sua relação com Asset e se deveria haver uma integração ou se o Colateral se tornaria uma extensão do Asset ([00:44:02](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.4noakmlkfuft)) ([00:48:59](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.rnvct1xcrexk)).
  - **Próximos Passos e Domínio de Veículos**: Eduardo sugeriu uma segunda conversa para discutir o domínio de veículos mais detalhadamente, que inclui três componentes potenciais para análise da equipe: a API de veículos, a API de vistoria e o coletor de dados da Infocar. Foi deixado material de consulta sobre termos comuns de veículos (placa, Renavan, chassi/VIN) para que a equipe comece a entender o domínio ([00:50:07](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?ouid=108913238464406425154#heading=h.9q04y14udlb2)).

### Próximas etapas sugeridas

  - Eduardo Costa vai estudar o componente 'colateral' para entender sua ligação com 'asset', considerando os problemas estruturais de consistência e versionamento de 'asset' que levaram à sua criação separada.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=32VFHIhE_KUpZXzrVMYTDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 18 de fev. de 2026

## Contexto de Assets e Vistoria - Transcrição

### 00:00:00

   
**Eduardo Costa:** Boa. Vocês estão vendo minha tela, hein?  
**Samuel Cezar Da Silva Chagas:** Estamos vendo.  
**Lucas Souza:** Yeah.  
**Eduardo Costa:** Legal. Da semana passada para essa, quando a gente comentou sobre esse contexto de eu gerei algumas documentações do Conflence. E aí eu vou fazer passar aqui os tópicos baseados nesse material, né? Então lá no confluence na parte do time de user account, tem que tem algumas coisas de persons e tudo mais, eu criei aqui uma uma estrutura de asset. Eh, aí aqui eu vou primeiro falar sobre asset de forma geral, porque eu sei que várias, algumas pessoas eh não têm o contexto de plataforma desses componentes asset personal application, outras nunca tiveram contato direto com asset, então acho que é legal dar uma visão geral. Depois tem duas páginas aqui, uma sobre cada versão de asset, né, que hoje a gente tem a V0, que basicamente é usada por todo mundo e tem uma versão bem inicial que é a versão um. Aí depois eu criei um grupo aqui que é todo um contexto de veículos, tá? Quando a gente fala de asset, acho que um dos tipos de asset é veículo, então tem várias coisas aqui dentro. Eh, a parte de vistoria, eu diria que é só um deles, né? no sentido de é um é um processo que hoje é usado só para veículos e tem uma API só para isso, mas tem outras APIs envolvidas nesse contexto de veículos que se esse time de fato vai começar a olhar para toda essa parte de CIT, eu acho que faz sentido trazer para cá também.  
   
 

### 00:02:10

   
**Eduardo Costa:** Tem uma PI de veículos que acho que é legal dar contexto sobre ela. Tem uma outra de coleta de dados de veículo com parceiro externo. Então tem bastante coisa assim para falar, mas eu vou começar por que eu acho que acaba sendo mais importante. Tá bom? Eh, bom, aí de forma geral hoje na acreditos financeiros, né? Eu acho que os principais são os produtos de alto, home de de seguros. Tenho de consignado também, mas hoje consignado eh não tá usando esse conceito de asset, né, que acabava sendo a o caso de consignado é o é o salário como garantia. Então, já para esses produtos, uma um ponto é que todos eles, os três primeiros aqui, que são produtos de empréstimo, né, eles usam um algum asset ou algum alguma garantia, algum veículo envolvido na operação, né? Então, no caso de auto equity, é um processo que a pessoa já é dona do carro e aí ela precisa de um valor financeiro, né? E aí ela usa o carro como garantia desse processo. O mesmo vale paraa home equity. A diferença é que é um imóvel, tá? Então a pessoa é dona de imóvel, ela precisa de um empréstimo e aí ela usa o esse veículo como garantia. Já no caso de Altofim é um produto tradicional de mercado de financiamento de um veículo.  
   
 

### 00:03:40

   
**Eduardo Costa:** Então a pessoa quer comprar um veículo, tá? E aí no caso, quando a gente fala do asset do veículo, não é nem muito no conceito de garantia, mas sim o veículo que tá envolvido na operação. E aí na parte de seguros é parecido, né? Hoje quando a gente fala de seguros na Creditas, Acreditas ela não é uma seguradora, ela é ela é ela ela atua só como na parte de corretagem. Então, como um corretor de seguros, a gente faz as cotações das seguradoras e a gente, uma vez que o cliente escolhe uma seguradora, a gente só faz o processo de intermediação. Então, assim como no caso de alto fim, a gente não tá eh usando nenhum veículo como garantia, mas o processo em si de contratação do produto, ele tem um veículo envolvido ali. Então, por isso que a gente pode usar asset nesse contexto. Eh, quando a gente volta alguns bons anos atrás, lá para 2019, Acreditas, ela construiu alguns componentes de plataforma com o objetivo de acelerar a construção de novos produtos e também de ter padronização, tá? Na época, eh, vários componentes foram criados, mas três deles eram considerados pilares para esses produtos financeiros, que no caso foi a Low Application, que o objetivo dela é armazenar os dados e todo o processo da solicitação do empréstimo.  
   
 

### 00:05:01

   
**Eduardo Costa:** Então, durante o processo que eu tô fazendo a simulação, que eu tô olhando se eu sou aprovado ou não, qual que é a taxa de juros, mandando documento, a L application é a entidade principal que vai agrupar tudo isso. E aí dentro dela tem algumas entidades que são bastante importantes também. Então a gente tem o componente de person que ele vai armazenar os dados das pessoas envolvidas nessa operação. Eh, hoje esse é um contexto que aqui em Zeracout tá sendo bastante trabalhado, né, nos últimos quarters. E lembrando que dentro de uma solicitação de empréstimo, eu posso ter uma ou mais figuras eh envolvidas, né? Então, por exemplo, em AutoET, eu posso ter até duas pessoas envolvidas na no empréstimo, que é o solicitante o garantidor. O garantidor é quando, por exemplo, o veículo tá em nome de um parente de primeiro grau como cônjuge, pai ou mãe, e aí a gente aceita. E tem outros produtos como homequit, que dentro de uma solicitação de empréstimo, eu posso ter até seis pessoas na operação, então eh para fazer composição de renda, né, e tudo mais. Então, eh, e aí a gente tem esse componente de personar os dados das pessoas. E aí, Aet, ele entra eh ele foi criado, né, com esse objetivo de armazenar os dados da garantia, né, eh, lá nos primórdios, acreditas, os primeiros produtos eram auto equity e home equity, que tinham como base ter uma garantia ali, né, relacionada.  
   
 

### 00:06:26

   
**Eduardo Costa:** E aí, por mais que é possível criar uma low application sem ainda ter um personal asset num estágio muito inicial, eh ela não vai evoluir sem ter essas eh esse essas entidades. Então, dá para dizer que uma low application é uma solitação de empréstimo que ela vai andando ao longo do processo, ela ela vai ter pelo menos um personizar ali uma solicitação de empréstimo. Eh, aí quando a gente fala de asset, hoje a gente hoje o componente asset ele tá sendo usado em vários produtos da Creditas, eh, principalmente esses três, né, que é autofim, autoe equity e home equity. Mas existem uma série de problemas da forma como asset funciona hoje, que aqui tem alguns dos principais desafios, né, que eu vou passar por eles rapidinho, mas até agora só sobre esse contexto aqui dos produtos Credita, os componentes principais de plataforma Asset, tem tem alguma dúvida ou eu posso seguir aqui?  
**Rudolfo Borges Oliveira:** Acho que pode ser.  
**Eduardo Costa:** Beleza.  
**Lucas Souza:** Tranquilo.  
**Samuel Cezar Da Silva Chagas:** Ô Edu,  
**Eduardo Costa:** Что?  
**Samuel Cezar Da Silva Chagas:** você citou ali o Autofim como um tipo de produto em que nós não temos como garantia um CIT. Você ou eu entendi errado. É isso mesmo. Pro autofim, o veículo que tá financiado, ele não é considerado um asset aqui para Creditas.  
   
 

### 00:07:46

   
**Eduardo Costa:** assim, em estruturas de serviço, ele é sim, é que eh acho que eh inicialmente o termo asset era pode ser usado, inicialmente foi usado muito no sentido de é um bem da pessoa e esse bem vai ser usado como uma garantia para para eu conseguir fazer um empréstimo financeiro. Mas aí no caso de alto fim é diferente, né? Porque a pessoa ela está adquirindo esse bem, né? Então tem só um pouco de mudança em termos conceituais, mas em termos de sistema nada muda, tá?  
**Samuel Cezar Da Silva Chagas:** Ah, ok.  
**Eduardo Costa:** AFIN tem uma low application, tem lá um person relacionado e obrigatoriamente tem um asset que é para ter os dados do veículo.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Eduardo Costa:** Então, então tem sim.  
**Samuel Cezar Da Silva Chagas:** M.  
**Eduardo Costa:** Eh, ah, inclusive antes de falar dos problemas de asset, acho que dá para falar rapidinho aqui sobre como cada um desses produtos tá usando hoje, tá? Eh, hoje em autoe equity vai se iniciar agora em, sei lá, nesse mês aqui, 2026, o projeto de reescrita da esteira de auto. Então, a ideia é reescrever o a a esteira, os componentes. Então, isso daqui vai mudar. Mas do que existe hoje, basicamente Autoequity tem lá um um monolito, né, que é o core.  
   
 

### 00:09:01

   
**Eduardo Costa:** E aí hoje os dados de do veículo do asset, eles estão em dois lugares. Eles estão no monolito no core e eles estão em asset, que tem um componente aqui intermediador, que é esse platform, que ele meio que faz essa sincronia dos dados. Então, hoje Autoequity usa asset, mas ele não usa como a única fonte eh dos dados de veículo. E então o dado fica em dois lugares, né? Então ao longo da esteira, conforme vai andando a solicitação de empréstim auto equity, os dados que estão no core, eles vão sendo movido para asset, então para tentar manter esses dados sincronizados. Isso porque quando o Autoequit nasceu nem existia eh Asset como de plataforma, né? Autoequit nasceu muito antes de 2019. Dá para dizer que foi lá em 2016. Então tudo começou na construção dentro de um monolito, as coisas evoluíram, mas até hoje da forma como tá autoequity, eles não conseguiram ainda remover os dados de veículo e só usar asset. Então, tá em dois lugares. Agora que o projeto vai ser reescrito, né, desse produto, a ideia é já usar asset como o único lugar para armazenar os dados do veículo ao longo dessa operação. Eh, antes de falar de alto fim, Romequit é muito parecido, tá? Romequit é um produto muito antigo da Acreditas também próximo ali a 2016. E ao longo do tempo foram criados vários serviços dentro de home, né?  
   
 

### 00:10:28

   
**Eduardo Costa:** também tem um monolito aqui que chama Homecore. E hoje também eh os dados do asset do e do imóvel no caso, né, que é a que a garantia nessa operação, eles não tão só em asset de plataforma, eles ficam duplicados em em mais de um sistema até. Então, eh, principalmente, tá, no homece, mas tem outros dados em outros sistemas. E aí tem alguns processos de sincronização de dados. Então, isso é bem ruim, né? Porque quando você fala, ah, deixa eu pegar o dado do imóvel que tá valendo nessa operação, né? Não necessariamente se você olhar pra asset, você vai ter o dado mais atualizado. Então isso aqui é um problema de como tá sendo usado hoje em homec. Já em Altofim, quando o AutoFim nasceu, se eu não me engano foi lá para 2020, 21 alguma coisa assim, ele nasceu depois dos componentes de plataforma já terem sido criados. E aí ele foi meio que projeto beta assim, piloto para como seria um um produto creditas que já nascesse olhando pros componente de plataforma. E é assim que ele tá até hoje, tá? Hoje ao fim ele usa esses três componentes de plataforma como a fonte primária desses dados. Então hoje se em Alto fim eu quiser saber os dados do veículo, eles vão estar em asset, tá?  
   
 

### 00:11:40

   
**Eduardo Costa:** Então isso é isso é bom porque tá centralizado, diferente dos outros produtos que nasceram antes e até hoje não conseguiram centralizar os dados. E aí, o último produto aqui que eu tô trazendo que é Seguros. Seguros também nesse ao longo desse ano tem um projeto de reescrita dos seus sistemas e a ideia é começar a usar asset, mas da forma como o sistema está hoje eles também não usam. Então processo do seguro que você faz uma cotação, você consulta dados de veículo, você armazena isso, tudo mais, mas tudo isso fica em componentes do contexto de seguros. Então eles eles não replicam esse dado paraete. Eh, bom, ah, eu não sei se todo mundo tem contexto quando a gente fala de componentes de plataforma, né, que são esses três, mas hoje todos esses componentes de plataforma, eles têm uma característica de de estrutura de versionamento de dados, que todas as mudanças elas são operações imutáveis, então a gente nunca altera um dado, tá? O que a gente faz é sempre gerar uma nova versão. Então, pro mesmo ID de um registro em asset, eh, eu tenho um grupo de informações, que é como se fosse uma foto, né, da daquele registro. E se eu alterar qualquer uma dessas informações, eu vou gerar uma nova versão, né, que aí vai ter a nova foto, nova representação.  
   
 

### 00:13:02

   
**Eduardo Costa:** E aí ao longo do tempo eu vou ter várias versões, né, que representam todas as mudanças. Isso funciona nesses três componentes, tá? pelo application Asset. Então, não sei se todo mundo já teve contato, mas eles usam essa estrutura de versionamento. Beleza? A aí a última coisa aqui eh sobre os principais problemas que a gente tem em Asset hoje. Eh, hoje a versão que a gente usa, ela não tem uma chave primária. Isso aqui é bem grave, né? Quando a gente usa o componente de person, eh, a chave primária é o documento da pessoa que a gente usa o CPF. E hoje a gente consegue garantir que para o mesmo CPF ele vai ele vai ter um único ID in person. Não vai existir dois registros em person com o mesmo CPF. Isso não é uma verdade em asset. A estrutura de IDs e chave primárias é praticamente inexistente ou muito frágil. Então você pode ter o mesmo veículo, né, que ele pode ter ser identificado de várias formas, placa, chassi, renavan. Eu vou falar sobre isso também. Eh, e ele pode estar associado a diferentes IDs. Eu posso ter 100 IDs de assets referenciando o mesmo veículo, né? Então, é literalmente só um dado transitório, ele não tem nenhuma consistência.  
   
 

### 00:14:25

   
**Eduardo Costa:** E dentro do mesmo registro de asset, né, nessa estrutura de versionamento, nada impede que a cada nova versão eu troque o veículo ou eu troque o imóvel. Então, no veículo um eu tenho um PO, no veículo dois eu tenho um Gol, no veículo 3 eu tenho um HB20, no veículo 4 eu tenho, sei lá, outro veículo. Então, quando o componente foi criado lá atrás, não foi criado nenhuma estrutura assim sobre eh validação dos dados, eh ter os IDs bem definidos. Então, eh, foi basicamente um contrato definido, uma estrutura de um crude ali para armazenar os dados e só até hoje a gente não evoluiu. Então, eh, tem bastante desses problemas, porque é até um ponto que eu falei aqui, né, falta de a validade dos dados, né? Hoje as as BUUS elas podem inserir qualquer dado em asset, não tem qualquer validação, muitas vezes não tem validação nem estática do tipo eu posso inserir ali um dado de talvez até, talvez até a placa inválida, não sei, mas tem dados muito básicos assim que o dado não é validado de forma nenhuma assim. Eh, e mesmo as poucas validações que tem, a gente não sabe a origem dela, né? se foi uma validação estática ou se a gente hoje não tem nenhuma consulta a um a um birô externo, algum fornecedor para validar essas informações.  
   
 

### 00:15:50

   
**Eduardo Costa:** Então, enfim, ele é basicamente um um projeto ali que você vai adicionando dados, né, sem qualquer controle. Então, isso é bem ruim quando a gente quer construir uma visão meio que unificada na acreditas, né? por exemplo, seria muito bom eu falar assim, eh, dado essa pessoa, né, esse person, quais foram todos os ácidos que ela já manipulou na Creditas ao longo do tempo? Ou seja, ah, ela já vem autoequity, ela fez uma simulação, aí ela fechou um contrato para esse para esse asset, esse mesmo veículo já foi usado para um seguro, né? Enfim, e para fazer toda uma uma visão assim geral de linha do tempo unificada, hoje é bem complicado porque os dados são muito pouco consistentes, né? Então, eh, tem vários pontos a melhorar e também a integração completa, né? Não, não são todos os hoje seguros não tá usando a parte de acid e alguns produtos usam parcialmente, né? eles replicam dados, então nem sempre vai ter a atualização, o dado mais atualizado. E o objetivo é que esse componente tivesse a visão, fosse o único lugar onde os produtos gravassem os dados da garantia e sempre tivesse atualizado. Então, acho que a gente tem esses principais problemas, dados inconsistentes, falta de validação, a gente não consegue construir uma visão unificada da Creditas e também os produtos estão usando de formas diferentes e usando parcialmente.  
   
 

### 00:17:17

   
**Eduardo Costa:** Então, eh, lá atrás foi criado a ideia, acho que deu o primeiro pontapé, mas desde então não teve muita evolução. E aí, acho que agora que eh sei, por mais que tenha um time dedicado, acho que a gente precisa conseguir priorizar algumas iniciativas, mas a ideia é evoluir esse componente. Eh, bom, aí depois se vocês quiserem é só dar uma lida em mais detalhes aqui, mas essa era uma visão mais geral sobre o que é asset. Aí tem alguns materiais que falam sobre as versões, acho que a gente pode passar por eles. Eh, alguém tem alguma dúvida até agora?  
**Samuel Cezar Da Silva Chagas:** Só uma dúvida que me surgiu aqui, mas que é mais genérica. O novo produto que tá nascendo agora ali do cartão de crédito, ele vai ter alguma integração com asset de alguma forma? Sabe me dizer ou não vai ter nenhuma relação ali?  
**Eduardo Costa:** Não, não, não tem relação.  
**Samuel Cezar Da Silva Chagas:** Eu lembro de uma cal que a gente tava que uma  
**Eduardo Costa:** No.  
**Samuel Cezar Da Silva Chagas:** pessoa lá disse que o produto seria com a cara creditas, talvez tendo alguma algum bem como garantia pra pessoa ter um crédito maior. Então por isso que me veio essa dúvida na cabeça,  
**Eduardo Costa:** É,  
   
 

### 00:18:30

   
**Samuel Cezar Da Silva Chagas:** sabe?  
**Eduardo Costa:** o cartão de crédito, inicialmente ele vai ser ofertado pros clientes de autoequity. Então, para um grupo de clientes de autoecity que eles têm um carro e precisam de um dinheiro, tal, eles eles eles vão ter opção de pegar um cartão. Então é uma operação de empréstimo que vai ter as pessoas, vai ter um asset, que é o veículo que já tá na operação, só que vai ter um um dado adicional agora, que é o vínculo para um cartão de crédito atelado dessa operação. M.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Aurelio Saraiva:** Eh, eh, acho que vale citar também parte de cartão, tá? Eh, o cartão de crédito não é um produto isolado, tá? Eh, dentro da créditos, ou seja, eu não posso ir ali pegar um cartão de crédito na Creditas, né, porque eu quero, né, a R não é esse tipo de empresa que oferece cartão de crédito no mercado, tá? Eh, quando se ouve, por exemplo, citado que o cartão ele vai ter um bem como garantia, né? Eh, nada mais é que uma operação de alto, como o Edu comentou aí, tá? Ou uma operação de homect, pode ser pode ser igual qualquer um dos dois, tá?  
   
 

### 00:19:40

   
**Aurelio Saraiva:** Eh, a diferença é que em vez de eu receber o dinheiro na minha conta, por exemplo, tenho lá para receber R$ 100.000 na minha conta, em vez de receber isso aí, eu vou receber um cartão com um limite de 100.000, sabe? Eh, é só a forma que eu tô fazendo eh que eu tô liquidando esse dinheiro, disponibilizando esse dinheiro pro cliente ou numa conta bancária ou no cartão de crédito que ele pode usar livremente, né? Ou seja, mas aqui no final eu tenho uma operação de empréstimo por trás que é de de refinanciamento, né, de autoet, que consequentemente tem o auto ou a casa como garantia, tá? Se ele não pagar o cartão, né, eh, claro, o veículo tá com garantia.  
**Samuel Cezar Da Silva Chagas:** Entendi. Sì.  
**Rudolfo Borges Oliveira:** Nesse caso, ele pode usar o cartão, ele pode parcelar ou é tipo aqueles cartões que recebe ali como um um vinculado a um crédito, você não pode passar lá,  
**Aurelio Saraiva:** Não,  
**Rudolfo Borges Oliveira:** tem que usar o limite de vez.  
**Aurelio Saraiva:** eh, livre. Sim, ele pode usar livremente,  
   
 

### 00:20:37

   
**Rudolfo Borges Oliveira:** Ah,  
**Aurelio Saraiva:** pode fazer compras livremente na internet, parcelamento, né?  
**Rudolfo Borges Oliveira:** legal.  
**Aurelio Saraiva:** Não é um cartão pré-pago, tá? Tá. Não é um cartão pré-pago,  
**Rudolfo Borges Oliveira:** Ah.  
**Aurelio Saraiva:** né? É assim, se a pessoa pegou R$ 100.000, ela pode usar R$ 100.000 no primeiro mês se ela quiser, sabe? Se ela conseguir pagar, ela no mês seguinte ela tem mais R$ 100.000 R novamente no cartão,  
**Rudolfo Borges Oliveira:** Legal. interessante.  
**Aurelio Saraiva:** tá? Tudo depende de como que ela vai pagar essa em si, tá?  
**Eduardo Costa:** Bom, vamos lá. Eh, então vocês viram que já tem alguns produtos que fazem uso de acet, né? Hoje esses produtos eles usam asset para todo mundo que usa é como se não tivesse uma versão, né? Hoje quando a gente olha a configuração lá no Cong, você consegue acessar o asset dessa forma. você não precisa passar um versionamento via URL ou header. Eh, mas inclusive no próprio Cong tem uma configuração que eh barra V0/AS vai pro mesmo caminho e internamente na aplicação já existiam algumas referências a essa denominação V0.  
   
 

### 00:21:47

   
**Eduardo Costa:** Então, quando foi criada a V1, que ainda ela tá bem embrionária, foi mantido essa questão de V0. Então, dá para dizer que a V0 é a versão que todo mundo faz uso hoje. E aí eu acho que quando o pessoal pôs V0 dá até para eh desculpar sobre alguns problemas estruturais que tem essa API, né, de não ter validação, porque é como de fato fosse uma versão alfa, a versão beta que precisava evoluir. Mas enfim, eh, então sempre que a gente falar de a de A7V0, eu acho que é a versão atual que todo mundo tá fazendo uso, tá? sobre a estrutura da API, os end points, eu deixei o link aqui, mas eh basicamente são esses end points que existem nessa PI. É pouca coisa, tá? Dá para considerar que é basicamente um crude. Você consegue dar um get por AD, dar um get para alguns parâmetros, você consegue inserir dados, ter operações de pet e é só não tem nada além disso. Eh, quando a gente fala de eventos do Cafa, ele basicamente emite um único evento. Então, toda vez que um registro de asset é criado ou atualizado, sempre que tem uma nova versão lá daquele registro de asset, é gerado um evento no CAFCA. Eu não sei dizer se todos os dados do contrato eles estão espelhados nesse evento.  
   
 

### 00:23:01

   
**Eduardo Costa:** Acho que vale verificar. Hoje essa é a versão 3, que tem uma versão e versão pet aqui de 3.1. E aí, ao invés de deixar aqui uma documentação sobre o contrato, eu achei que seria mais prático pegar um exemplo de um asset no ambiente de produção para esses três produtos, se a gente consegue ver fato como que tá sendo preenchido, quais são os campos. Esses três casos que eu peguei são casos eh ou já no final do processo, ou seja, depois que o a operação foi concretizada, o cliente foi pago, já tá bem no final para meio que tentar ver um caso onde a gente tenha mais dados preenchidos em asset, né? Então, no caso de Autoquit, aqui tem um exemplo. Eh, eu eu ocultei aqui os dados sensíveis, né, que apresentaria de fato qual que é o veículo. Tá dando para ver bem aí o o Jason? Eh, sei lá, tem o ID, a versão. A gente tem o tipo que hoje, se eu não me engano, dá para dizer que um asset é um veículo, um imóvel. tem a estrutura de chave, né, que seria chave primária, mas como eu disse hoje ela é bem frágil. Então aqui tem o dado do que é o Renavan, do veículo, tem os dados do valor, né?  
   
 

### 00:24:19

   
**Eduardo Costa:** Então qual que é o valor desse veículo? 59.000, tal, tem alguns atributos que não estão sendo usados aqui de licenciamento, alienação. Hoje tem uma forma nessa estrutura de você dizer quem é o titular do do asset. Então tem uma lista de aqui, você consegue colocar um uma referência personal. Lembrando que não tem nenhuma validação aqui, qualquer pessoa pode colocar um person que quiser e basicamente asset confia nesse dado. E aí hoje tem um objeto que é o asset dett onde tem a maioria dos dados, tá? Então aqui no caso de um carro, ele vai ter vários dados do carro, chassi, placa, marca, modelo, ano, etc. tem uma estrutura do do endereço que é onde esse veículo tá vinculado. Então, no caso de autoequity, o pessoal preenche várias coisas aqui. Então, eh, pessoal coloca acho que os dados do proprietário aqui, né? Porque não faz sentido um veículo estar vinculado a uma rua. Talvez até é, não sei, não sei como é a definição de um veículo é de um proprietário, o proprietário tem esse endereço, mas um veículo  
**Aurelio Saraiva:** É, o veículo tem uma o veículo sempre tem uma,  
**Eduardo Costa:** ele  
**Aurelio Saraiva:** um endereço associado no Detran, né? Então, talvez seja por isso que ele colocar essa informação, porque é para onde vai o documentação, notificação de multa, né,  
   
 

### 00:25:34

   
**Eduardo Costa:** auma,  
**Aurelio Saraiva:** judicial, qualquer coisa do gênero, né? Eh, não sei se é é relacionado para pra gente, mas o veículo sempre tem o endereço também, né?  
**Eduardo Costa:** tá? É, e ou pelo menos o estado aí é bem importante no caso de veículo, né, porque eh tem tratativas diferentes entre os detrãs, né, dentro do acho que pelo menos o estado deveria ser preenchido. Aí tem algumas informações adicionais de cor, tal. Aqui tem o estado de novo, tem vários campos que eles estão não preenchidos, que eh ou eles não são mais usados ou parecem que são campos que foram colocados para ser usados por no contexto de imóvel. tá aqui. Então, eh, mas é isso, é basicamente os dados do imóvel, do veículo, algumas características, valores, então não tem muito segredo. No caso de outfim, é bem parecido, né? Você tem o ID versão, se tem o renovan, o valor, eles também colocam qual que é o proprietário, referenciando a person. tem os dados aqui do veículo. Eh, nessa parte de endereço, licenciamento, ele só preenche um estado. Aí tem algumas características, tem código aqui da da FIP relacionado ao veículo, tem aqueles vários campos também que não são usados, então é bem parecido, eh, não muda muita coisa.  
   
 

### 00:26:54

   
**Eduardo Costa:** E aí, no caso de home é um pouco diferente porque o tipo do asset tá como real estate. Eu acho que é a forma como o pessoal deixou para identificar um imóvel. Eh, existe também aqui um código de identificação. Não sei se isso aqui é a matrícula, esse Bib number, não sei dizer, mas talvez seja matrícula do imóvel. Ah, a mesma coisa. Tem o valor dele aqui. Parece que o pessoal chega a preencher alguns dados de alienação. Eles também preenchem quem que é o proprietário. Eh, aí eles colocam o tipo do imóvel aqui, tá? como apartamento. Aí tem os dados do endereço e aí tem vários campos que são específicos de de imóvel. Aqui, ó, tem tipo a área, tem tem uns dados de registro aqui adicionais, tem dados de v de inspeção, de vistoria de móvel, enfim, tem dados específicos aqui que são preenchidos. Então, é basicamente isso, né? Como vocês podem ver, a ideia é é colocar os dados ali do do imóvel do veículo, então sem tanta coisa adicional. Eh, bom, isso é o que a gente tem de V0 sobre V1, né? Então, dado os problemas que a gente tem hoje lá em ACT, né? Então, não tem validação de dados, não tem chave primária, é difícil ter uma visão completa e tudo mais.  
   
 

### 00:28:28

   
**Eduardo Costa:** Eh, há um tempo atrás, já faz mais de um ano, eh, tem um projeto que a Acreditas fez que eh normalmente é o pessoal chama dessa forma, que é consulta e pagamento de débitos no app, tá? Então, basicamente, uma pessoa chega no app da Creditas, ela pode cadastrar uma placa de um veículo e aí ela consegue consultar o os o que tá pendente nesse veículo, seja multa, licenciamento e PVA, e fazer o pagamento. Essa experiência eh foi feita junto com parceiros APEM, tá? E nada disso tem relação com os produtos que a gente falou até agora. Então, para uma pessoa fazer isso, entrar no app, cadastrar um veículo e consar pagar débitos, ela não precisa ter passado por auto equity, ela não precisa ter feito autofim, home equity, então não tem nada a ver. Isso aqui é algo que a Creditas fez para capital leades, né, que tenham veículo. E aí a partir disso depois a gente pode oferecer outros produtos, né, seja principalmente autoequity ou até mesmo seguro. Mas o que que isso tem em relação com asset, né? Quando esse projeto foi feito, eh, na época a gente teve uma ideia de por que que a gente não começa a fazer uma nova versão de asset para esse caso de uso mais específico, que eu vou precisar cadastrar aqui o asset do lado da Creditas.  
   
 

### 00:29:50

   
**Eduardo Costa:** É um caso bem bem mais simples, né? Então, na época teve ah, esses essas páginas aqui, ele fala mais sobre essa demanda de constar e pagar débitos nos AP, se quiser entender melhor. E aí teve algumas discussões no Tub, né, na época sobre ah, quais são os problemas de A, se a nova versão, qual que era uma proposta, tal. Então, acho que isso aqui é bem legal para se vocês pararem para ver alguma coisa que tá nessa nova versão de e tentarem entender por que foi tomada essa essa decisão, tal, por o que que faz sentido ou não. Eh, não teve tanta interação aqui na discussão, mas acho que tem um histórico, tanto a nova versão quanto uma ideia de ter uma gestão centralizadas por cliente, que é uma coisa que falta hoje, tá? Então, deixei o link aí, depois vocês podem ler, tá? Então, tem bastante coisa. Beleza? Então, a essa versão de Assist nasceu eh no fim de 2024 dessa feature e até hoje o único caso de uso que tá usando a versão um de asset é essa, tá? Nenhum produto de alta auto a autoecity autofinh está inserindo dados nessa versão um. Então, acho que por um lado é positivo, porque se a gente vê que tem mudanças eh estruturais e maiores para fazer em ATV1, dá tempo, né?  
   
 

### 00:31:19

   
**Eduardo Costa:** Dá tempo porque hoje ele tá sendo muito pouco usado, um contexto bem isolado. Então, antes de colocar aí um produto maior, como eu chutaria que Autoe vai ser o primeiro a usar, porque lembrando que Auto equity a gente vai refazer a esteira, né, agora nesse primeiro semestre. Então eu já imagino que a gente deveria nascer usando essa nova versão de asset. Então, eh, dá tempo aí de fazer mudanças mais estruturais. Assim como na V0, eu deixei o link aqui da do Open API, né, que tem a parte dos end points, tem um pouco mais de ind points, tem um uma operação aqui, o post, na verdade, ele ele é feito a partir de um buy operation, vou explicar o que é isso. E existe também um subcurso que chama relations, que a ideia é tentar relacionar asset a a algum contexto e criar alguma visão centralizada. Eh, mas tá aqui o link. Eventos do CAFCA, a gente tem dois. Eh, a gente tem um assim como Vzer que a cada mudança em asset a gente gera lá um evento. A diferença que ele é a versão 4, enquanto que na V0 é a versão 3. Então tem essa diferença aí, versão de API, versão do evento do CAF e tem um evento adicional que é da estrutura de relation. Então, toda vez que eu gerar um novo relation para um asset, eu gero um evento.  
   
 

### 00:32:42

   
**Eduardo Costa:** Eh, um relation é basicamente um uma forma de você atrelar o asset a algum contexto na acredita, seja a uma simulação que tá em andamento, a um empréstimo ativo, eh você pode falar: "Ah, esse asset tá atrelado a uma pollice ativa de seguros ou ele tá atrelado a um empréstimo finalizado." Então, seria uma forma de dado um persona, ela tem esses assets ou esses assets eles estão atrelados a essas operações. Você é tentar fazer esses vínculos. Apesar de ter todos esses tipos de vínculo, isso não tá implementado. O único que tá implementado é o último ali de constar e pagar débitos. Ah, beleza. Aí aqui tem o que que a gente tem de funcionalidade na versão um, né? E é o que tem hoje e a gente pode aproveitar ou evoluir, tá? Hoje a 91 só tem a representação de um veículo, não tem a representação de um imóvel, porque o que precisava ser feito lá na funcionalidade do app era veículo e, pô, vamos começar pequeno, vamos fazer o contrato mais reduzido possível. Então, hoje só tem a parte de veículo, né? E aí hoje quando você cadastra um A79 V1 do tipo veículo, que é o único disponível, eh você não tem mais opção igual era na V0.  
   
 

### 00:34:08

   
**Eduardo Costa:** Por exemplo, na V0 você, essa aqui é o contrário da V0. Quando você fazia um post, você podia passar qualquer coisa aqui, ó. Você podia passar o nome da marca aberto, você podia passar qualquer dado aberto do carro e aí você te aceitava e gravava, né? Na versão um não existe isso. Você não consegue gravar um veículo enviando os dados, né? Você basicamente tem esse essa parte aqui. Ah, eu quero criar um asset a partir de uma operação e hoje a única operação que tem disponível é criar o veículo. E aí você é obrigado a passar a placa e só, né? A ideia é que asset ele deveria saber uma forma de consultar os dados desse dessa placa, dados que são confiáveis, dados a partir de um um fornecedor externo. E aí é AS que decide quais dados vão ser inseridos e quais formatos. É uma primeira ideia de já ter um dado consistente, porque não é a BU que tá colocando o nome da marca. Asset tá constando um fornecedor externo que retorna o nome da marca confiável e aí ele ele insere já um dado mais confiável. Então hoje é dessa forma que um veículo é cadastrado a partir daquele fluxo do app, tá? O app manda uma placa, asset pega essa placa, consulta e um fornecedor externo e grava o dado.  
   
 

### 00:35:28

   
**Eduardo Costa:** E e não tem outra forma de você criar um registro. Aqui tem um diagrama de sequência que mostra como é que funciona essa operação. Eh, ele passa pela a P de veículos, que a gente tem que falar depois sobre ela, mas eu eu não vou passar aqui devido ao tempo, mas dá para ver certinho como é que funciona o fluxo, tá? Então, essa forma como faz o cadastro de asset na V1 é assim, eh, antes de falar do relations, alguma dúvida aqui sobre a V1, a gente pode seguir? M.  
**Rudolfo Borges Oliveira:** Tenho duas. Hã, se se eu tenho um endereço, pessoal, eu mudei de endereço e no Detram meu endereço continua antigo. Existe uma forma de alterar depois, entendendo ali que ele vai puxar esse esse endereço a partir do Detran e ficaria  
**Eduardo Costa:** Deixa eu ver se eu tenho um Jason aqui de um caso de AT V1.  
**Rudolfo Borges Oliveira:** inválido.  
**Eduardo Costa:** Hoje o que foi feito em V1 é super reduzido e ele nem tem esses dados de endereço,  
**Rudolfo Borges Oliveira:** Ah, tá beleza.  
**Eduardo Costa:** tá desenvolvido. Então ele basicamente só tem aqui uma estrutura dos identificadores que é meio que uma chave composta, mas ela garante que não vai se replicar entre diferentes. Então pro mesmo asset aqui, eu tenho a referência de qual que é a placa, qual que é o chassi.  
   
 

### 00:36:48

   
**Eduardo Costa:** Eh, aí tem o valor e tem alguns detalhes aqui que é marca, ano, modelo e acabou. Não tem mais nada.  
**Rudolfo Borges Oliveira:** Beleza.  
**Eduardo Costa:** era o mínimo necessário para funcionar o caso de uso do app. E aí na época a gente pensou, vamos fazer o mínimo, porque asset é algo bem complexo e estrutural e a gente precisa depois ir colocando as coisas aos pontos. Então não tem hoje em ATV1 essa parte de dados de endereço. M.  
**Rudolfo Borges Oliveira:** E a outra é pensando em home, né, inclusão de home nesse ah nessa V1, a gente tem uma forma de consultar esses dados também confiável de  
**Eduardo Costa:** เ Não,  
**Rudolfo Borges Oliveira:** imóvel,  
**Eduardo Costa:** eu não sei.  
**Rudolfo Borges Oliveira:** que acho que cartório é um caos, né, espalhado por todos os  
**Eduardo Costa:** É,  
**Rudolfo Borges Oliveira:** estados.  
**Eduardo Costa:** é, hoje quando a gente fala de veículo, a gente tem essa vantagem, né? Porque eu consigo constar dados em fornecedor externo, até o dado do endereço, débito, quem é o titular. Claro que essas consultas são pagas e aí tem que saber o momento certo de consultar, mas é fácil de consultar esses dados. Eh, eh, já imóvel eu não tenho contexto. Eh, eu nunca trabalhei lá no contexto de imóvel, mas eu diria que não, não deve ser fácil assim, não.  
   
 

### 00:38:06

   
**Eduardo Costa:** Se tiver consultas vão ser caras, vão ser meio complexas, mas eh por isso que eu acho que e a minha sugestão é que essa versão um, ela tem que evoluir para atender veículo inicialmente, até olhando pra auto equity, né, que vai refazer a esteira, pra gente meio que ganhar experiência para depois considerar envolver outros outros tipos de asset ali que vão ser mais complicados.  
**Rudolfo Borges Oliveira:** Beleza.  
**Aurelio Saraiva:** É, de qualquer forma, Rodolfo, eh, a estrutura de de veículo e de home, né, elas são separadas, tá? Então, por mais que seja mesmo serviço MPI ali, né, a estrutura de dados é diferente, né, porque, se eu não me engano, a Job B, né, ô Ed? E aí a gente tem um type segregado pelo type do do asset, né?  
**Rudolfo Borges Oliveira:** Beleza.  
**Eduardo Costa:** É, eu acho que o que mudaria é principalmente esse objeto aqui, ó, que é o asset detail. E uma vez que você tem um tipo diferente, os campos que vão estar nesses detalhes vão ser diferentes até pelo tipo tal. Então aqui eu posso ter dados totalmente diferentes aqui para home. O que ele compartilha é uma estrutura mais genérica de identificadores, os valores, que acho que o sempre vai ter um valor atrelante. Bom, eh, aí o que eu tinha falado sobre o relations, ele é a ideia de você ter um vínculo de um asset para um cliente.  
   
 

### 00:39:41

   
**Eduardo Costa:** Então eu acho que sobre essa ideia depois dá para ler mais essa discussão aqui no GitHub, né, essa ideia de ter uma gestão centralizada de assets pro cliente, mas a ideia era que você pudesse cadastrar vínculos, né? E aí quando eu falo cadastrar, talvez é o próprio Asset que deveria fazer isso sozinho. Será que AST deveria ouvir um evento quando o empréstimo foi concretizado? E aí ele internamente colocava ali uma marcação dizendo: "Ah, esse asset ele tá atrelado a um a um contrato aqui, um um empréstimo ativo aqui, a um contrato que tá ativo lá em low. Ou ele também poderia fazer o mesmo quando o contrato foi quitado ou quando uma poli emitida, ele vai lá e relaciona para ele meio que atualizando dados internamente para que depois você consiga construir essa visão. Você faz um get ali perguntando dado esse person eh quais são os assets que eles têm e quais assets eles estão sendo usados em quais critérios. Então foi criada essa estrutura inicial de desses relations, esses vínculos, tá? Mas como eu falei, só foi implementado essa parte de consulta e pagamento de débito, tá? Então tem aqui um exemplo de um Jason que você consegue consultar, né, todos os os assets que estão atrelados a uma pessoa, né? E quando eu falo atrelado, não é que ela é dona, né?  
   
 

### 00:41:08

   
**Eduardo Costa:** Uma pessoa, ela pode ter usado um asset para consultar e pagar débito e ela não precisa ser a dona ou a pessoa pode ter usada para algum outro contexto e não necessariamente ela é a dona do veículo ou do imóvel, né? Quando é empréstimo, ela tende a ter alguma participação direta, mas o vínculo é só uma operação que ela fez. Aí dentro do asset, a gente deveria também ter uma forma de identificar os titulares, alguma coisa assim. Então aqui ele poderia retornar todos os ácidos que essa pessoa tá trelada e aí qual que é o tipo de relacionamento. Então nesse caso, o que tem? A gente consegue saber quais foram os cetos que a pessoa usou para consultar e pagar débitos, pelo menos, né? Hoje ela consegue cadastrar um veículo, depois ela consegue trocar por outro e se ela for fazendo isso ao longo do tempo, a gente consegue ver a parte de asset que essa pessoa ela já consultou eh dados de débitos eh de desses veículos. Mas é isso, a também é uma ideia bem inicial, tá, desse desse recurso de relations também é algo que eh se a gente parar e ver que não faz sentido, dá para refazer, dá para mudar muita coisa, porque não tem nenhuma estrutura assim maior nos produtos que dependem disso, mas a ideia era ter, por exemplo, esses tipos de vínculos, né? você conforme a simulação tá em andamento, empréstimo tá ativo, a police tá ativa inspirada, você iria fazendo essa esses vínculos dentro de um asset.  
   
 

### 00:42:39

   
**Eduardo Costa:** Eh, aí a última coisa,  
**Aurelio Saraiva:** Ah.  
**Eduardo Costa:** eu deixei aqui uma sessão sobre essa feature do app, que é a única que tá sendo usada em A7V1, que é aqui ele tem um diagrama de sequência de tudo que acontece, tá? Desde quando o app ele ele ele passa para um BFF, aí ele vai em asset pedindo para eh cadastrar um veículo. Aí o asset ele consulta os dados em outra PI. Aí tem o fluxo do para registrar o vínculo. Então deixa aí de como documentação para depois vocês quiserem entender todo esse fluxo. Eh, e aí eu coloquei alguns itens que eu lembrei que a gente precisa parar para  
**Aurelio Saraiva:** Eh,  
**Eduardo Costa:** analisar quando a gente for evoluir a versão de AST. Mas eu acho que tem mais além disso. Acho que como eu disse a gente tá muito no começo, como ele tá sendo usado só nesse contexto do app. a gente tem tempo de mudar estruturas de contrato, então acho que vale revisar como tá hoje o contrato, né? Eh,  
**Aurelio Saraiva:** Eh,  
**Eduardo Costa:** hoje algo que tá faltando é essa parte de como é que eu identifico formalmente a titularidade de um veículo para usar na operação de autoequity. a gente vai precisar disso. Eh,  
   
 

### 00:44:02

   
**Aurelio Saraiva:** Eh,  
**Eduardo Costa:** acho que tem que continuar evoluindo essa parte de validação de dados sensíveis, né?  
**Aurelio Saraiva:** oi,  
**Eduardo Costa:** Hoje não tem que fazer muito isso, porque como o cadastro de um asset a partir de uma placa e a gente consulta numa fonte externa que é enfocar, a gente só traz o dado da fonte externa e grava. né? Então a gente meio que tá confiando num fornecedor externo, mas eh é muito importante que a gente consiga garantir que os dados que estão extraindo em ACV1 eles sejam corretos e seja um dado que eu consiga usar ele, né, em outros contextos. Aí tem a questão de tem que expandir V1 para outros tipos, né? Então acho que o primeiro que vem à mente é o da questão de imóvel, né? E aí, uma última coisa, eh, isso aqui é até um contexto novo que eu tô inserido, eu também preciso me contextualizar. Hoje existe um, depois que um contrato é gerado e etc, né, que ele vai lá pra parte de pós-originação, a gente tem um componente que chama colateral, que o colateral ele é a garantia, né, o bem que tá atrelado a um contrato ativo. É muito parecido com o contexto de asset, mas aqui ele tá sendo usado só em pós-originação.  
   
 

### 00:45:21

   
**Eduardo Costa:** Eh, o pessoal cria um registro em coláteras, ele ele é criado a partir de um asset e eles têm vários fluxos internos ali. Eles fazem consulta de débitos, eh, porque eles têm o processo de retomada de veículo, né, quando não compra, quando a pessoa não paga o veíc, o empréstimo. Então eu também preciso estudar isso aqui porque faz parte do contexto onde eu vou estar inserido, mas eu não sei o quanto disso aqui teria alguma ligação em asset, deveria estar aqui ou deveria ter alguma integração maior. Acho que é um ponto de atenção pra gente entender. O pessoal de pós-ordinação criou esse componente porque não dava para confiar em asset e usar algo de asset, né, dado todos os problemas ali de consistência e versionamento, etc. Então,  
**Aurelio Saraiva:** vez  
**Eduardo Costa:** toda vez que chegava lá um um novo contrato no pós-originação, eles meio que criavam uma cópia desse dado em colateral. E aí todo o fluxo de pós-originação eles fazem nesse componente. Então depois é algo pra gente entender se faz sentido isso tá separado ou não. Mas é isso. Dúvidas?  
**Rudolfo Borges Oliveira:** Acho que Collaterus envolve até o recupera, né?  
**Eduardo Costa:** Sim.  
**Rudolfo Borges Oliveira:** E Collaterus deve ser ali o Collect, né?  
   
 

### 00:46:33

   
**Rudolfo Borges Oliveira:** Que é acho que chama no quando a gente consulta ali, quando é faz a consulta em personagg é colateral, mas na verdade a aplicação é collect platform. É, talvez até entender ali como esses dados e alimentam ali o recupera e e como recupera também retroalimenta a gente, né? Com os dados que lá.  
**Aurelio Saraiva:** É,  
**Eduardo Costa:** É,  
**Aurelio Saraiva:** no geral  
**Eduardo Costa:** eu não sei se é o collections platform,  
**Aurelio Saraiva:** Oh.  
**Eduardo Costa:** que é o que você comentou, que é um outro componente.  
**Rudolfo Borges Oliveira:** É porque quando eh collection platform consulta ali no personag dog e aparece coletors. Não aparece não aparece collection plataforma.  
**Eduardo Costa:** Ah, tá.  
**Aurelio Saraiva:** Tá?  
**Rudolfo Borges Oliveira:** que eu imaginei que fosse mesmo.  
**Aurelio Saraiva:** É que é o ponto é que quando entra não recupera, tá? Significa porque assim eh qual qual que é a principal diferença entre e coléo, né? Eps é um bem que é seu e você tá colocando como garantia, tá? Eh, só que depois que você assina o contrato, ele deixa de ser um ele passa a ser um colátero, um colátero daquele contrato. Ou seja, significa que eh em caso de inadiplência, né, eh aquele bem ali, ele vai ser executado, né, para quitar a dívida, tá?  
   
 

### 00:47:47

   
**Aurelio Saraiva:** Ou seja, ele pertence a Creditas. Enquanto enquanto ele é um asset, não é de acreditas, tá? Só para simplificar, enquanto colátero, ele é de acreditas, tá? tá alienado, seja imóvel, seja veículo. Eh, e aí quando entra num contexto, recupera, eh, existe um processo ali de cobrança, né? Ou seja, eu tenho que cobrar essa pessoa por causa da para que tá esse empréstimo porque eu tenho um bem como garantia dela, né? Em alguns casos avançados do recupera, entra em cobrança eh judicial, eu tenho que fazer a pressão do veículo, sei lá, eu tenho que mandar o veículo para leilão. Eu tenho outros processos, né, depois do da inadiplência, né, que envolve ali o bem, tá? Então, por isso que talvez tenha muita relacionado ali com recupera, tá? Eh, principalmente veículo, tá?  
**Eduardo Costa:** Legal. É, eu não sei se eh beleza,  
**Aurelio Saraiva:** dis  
**Eduardo Costa:** entendi que realmente são contextos separados. Acho que vale só revisar e ver se algo dá para ser reaproveitado, etc. Eles fazem várias consultas a fornecedores externos a partir desse veículo.  
   
 

### 00:48:59

   
**Eduardo Costa:** Mas enfim, mais um ponto aí de atenção.  
**Rudolfo Borges Oliveira:** Mas eu imagino que seja o mesmo estratégia de person, né? Os dados do recupera não alimenta person, né? Provavelmente é isso.  
**Aurelio Saraiva:** Tá recuperando também não alimenta perto, senão  
**Rudolfo Borges Oliveira:** Acho que imagino que assets tem a mesma estratégia, né? Não vai, não deve alimentar também. Por exemplo, se a gente tem um endereço ali inválido ou endereço que não condiz com a realidade e o recupera, obt endereço correto, a gente não alimenta as com esse endereço.  
**Aurelio Saraiva:** Com toda certeza não. Com toda certeza não. Tá. Eh, eu acho que assim eh, em algum momento tem que fazer esse estudo que o Edu comentou, sabe? Também de entender onde que coláter se juntam, né? E deveria ser uma coisa só, em que momento que eles deveriam ser separados, né? Eh, eu acho que ele eh foi mais fácil criar separado dado os problemas de que o Edu citou, sabe? eh, naquele momento, mas dado que a gente tá refazendo ácido, talvez vale refletir se realmente colátero deveria existir, né, ou se ele deveria ser somente uma extensão daquilo que tá faltando em cets.  
   
 

### 00:50:07

   
**Rudolfo Borges Oliveira:** Beleza.  
**Eduardo Costa:** Bom, acho que a gente já passou do nosso tempo. Eh, acho que vale a gente ter um, talvez uma segunda conversa, porque quando a gente fala de asset, dá para dizer que talvez sob domínios aqui, um deles é o veículo, né? E aí tem pelo menos três componentes de veículo que acho que tem potencial para esse time olhar mais de perto para eles, que é essa P de veículo, a P de vistoria e esse coletor da Infocar. a gente pode falar talvez no segundo papo. E eu coloquei também essa parte aqui de facículo, porque eu acho que é legal a gente começar a ter isso, porque para conhecer mais sobre esse contexto, esse domínio, né? Então, quando a gente fala de veículo, eh, acho que dúvidas podem surgir, né? Hoje quando a gente fala de veículos, tem três formas de identificar ele, né? Você pode identificar pela placa, pelo Renavan e pelo código do chassi, que também é chamado de VIN. Aí aqui tem meio que um fac que ele diz o que que é cada um desses identificadores. E até uma dúvida que acho que é comum,  
**Aurelio Saraiva:** เ  
**Eduardo Costa:** né, se o número, código da placa A ele pode mudar, eh, se o Renavan pode mudar ou se o chassi pode mudar. Então eu trouxe essas perguntas e respostas aqui. Ele até fala o que é o o chassi e tal, o que que é o a placa Mercosul, que é outra coisa que tem que ter esse contexto também, né? Que o mesmo veículo ele muta o código porque ele tem um novo padrão no Brasil, Mercosul, mas vou deixar depois só para depois vocês consultarem e olharem também. Eu imagino que no futuro talvez tenha que ter também alguma coisa de imóvel, sabe? do tipo, não que o time vai ser especialista em imóvel, mas pelo menos para saber algumas coisas básicas para conseguir fazer a gestão dele dentro de beleza. Mas a minha sugestão é marcar uma outra conversa. Aí a gente fala de vistoria, que tem uma documentação à parte e a gente fala dessas outras APIs aqui também.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
   
 

### A transcrição foi encerrada após 00:52:28

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
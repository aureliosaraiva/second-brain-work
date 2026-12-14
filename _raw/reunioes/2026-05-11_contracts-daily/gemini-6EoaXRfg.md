# ð Observações  

 mai. 11, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MTFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?usp=drive_web&tab=t.wkm220jaao5i) 

  
  

### Resumo

A reunião abordou atualizações técnicas de Person, fluxos de contratos e novos requisitos para propostas gerais.  
  
**Atualizações técnicas Person**  
A equipe revisou comportamentos de back end para coleta de dados de contato e implementou validações de tipos. O sistema priorizará dados pessoais em vez de contas para comunicações.  
  
**Status de Contratos**  
Implementações de signer management foram finalizadas e o foco atual reside em ajustes nos componentes de contracts. Projetos de deploy aguardam apenas a integração final de end points.  
  
**Expansão de funcionalidades backoffice**  
Discussões sobre a criação de um gateway para download de comprovantes visam enriquecer o backoffice de propostas. A equipe mapeará novos perfis contratuais e requisitos de cartões.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Revisar Dashboard: Verificar a invalidação replicada no dashboard de produção.
  - \[Maicon Barbosa Fiuza\] Adicionar Validação: Analisar e adicionar validação para priorizar tipos de contato não-conta.
  - \[Renata Dias Batista\] Finalizar Contracts: Concluir a implementação do gerenciamento de assinaturas no componente Contracts.
  - \[Natan Rodrigues De Oliveira\] Migrar Textos: Realizar a migração dos textos adaptados no frontend do componente Contracts.
  - \[Natan Rodrigues De Oliveira\] Teste Geral: Executar teste geral de ponta a ponta para validar o correto funcionamento dos endpoints.
  - \[Guilherme Malinski\] Agendar Reunião: Marcar reunião amanhã com Erika para revisar o trabalho e planejar as spikes do back office de contracts.
  - \[Natan Rodrigues De Oliveira\] Integrar Banquinho: Implementar integração com Banquinho para buscar o retorno da resposta de pagamento. Confirmar o valor cobrado do cliente.
  - \[Natan Rodrigues De Oliveira\] Criar Endpoint: Criar um endpoint de backend para download de comprovantes de pagamento da SCD.
  - \[Renato Filippelli\] Discutir SCD: Trocar ideia sobre a estratégia de expor o recurso SCD. Estressar a abordagem de Contracts como gateway.
  - \[O grupo\] Acompanhar Finops: Participar, auxiliar nas definições, monitorar e revisar o novo desenvolvimento de comunicação. Fazer trabalho semelhante ao de cartões para Finops.
  - \[Guilherme Malinski\] Criar Documentação: Elaborar documentação detalhada sobre parâmetros e processos necessários. Mapear o que outras BUs precisam enviar para emitir novos contratos.

  
  

### Detalhes

  - **Atualizações sobre o clima e interações iniciais**: O início da reunião foi marcado por comentários sobre o clima frio, com Renato Filippelli mencionando que fez 10°C em Guarulhos e Guilherme Malinski indicando uma temperatura de 10°C em sua localização ([00:00:00](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.p9asmptztoyq)). Erika Miwa Takahama mencionou que prefere temperaturas em torno de 20°C, enquanto Renata Dias Batista comentou que 20°C já é considerado frio em Minas Gerais ([00:01:14](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.86bn20k802f9)). Houve uma breve discussão sobre a percepção de frio em diferentes estados, com Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira também comentando sobre as baixas temperaturas em Jundiaí ([00:00:00](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.p9asmptztoyq)) ([00:02:07](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.wflsmx6bpmpe)).
  - **Evoluções e revisão de código em Person**: Maicon Barbosa Fiuza mencionou que tem uma invalidação para ser revisada no \*dash\* e que deixou o caso replicado em produção. Maicon Barbosa Fiuza também discutiu uma mudança de comportamento no \*back end\* para a obtenção de dados de contato (e-mail e telefone) para assinatura, que agora busca o dado mais atualizado do \*person\* usando o campo \*created at\* ([00:03:30](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.x6px4uvl0hv2)). Renato Filippelli questionou sobre qual produto estava em discussão, e Maicon Barbosa Fiuza confirmou que o caso envolvia um cliente que não estava recebendo SMS na esteira antiga de consignado, sendo necessário buscar o canal de comunicação mais recente ([00:04:53](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.rg6fijoc2g9w)).
  - **Validação e filtragem de dados de contato**: Maicon Barbosa Fiuza e Renato Filippelli discutiram a existência de múltiplos canais de comunicação com o mesmo tipo, e Henrique Luiz Sousa sugeriu que o sistema deve considerar o dado \*personal\* para comunicação, e não o \*account\*, que é usado apenas para login ([00:05:53](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.pu8675ukd7yc)). Henrique Luiz Sousa também observou que a base de dados legada (V1 de Person) pode ter inconsistências, embora a V2 da Person tenha validações para evitar múltiplos contatos com o mesmo tipo e canal. Maicon Barbosa Fiuza planeja adicionar a validação de \*type\* que não é \*account\* para garantir a segurança da comunicação ([00:07:00](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.4e02o1qtwt9h)).
  - **Finalização de tarefas de Signer Management e Contracts**: Renata Dias Batista informou que a implementação do \*signer management\* foi finalizada e que eles estão revisando as falhas do DTK e abrindo mensagens no BR, faltando apenas o \*contracts\* para concluir a tarefa. Natan Rodrigues De Oliveira afirmou que o projeto que está \*to deploy\* está quase pronto, faltando apenas um PR para \*merge\* de um \*end point\*, e que a próxima etapa é a migração no \*front end\* dos textos adaptados no componente \*contracts\* e testes de ponta a ponta ([00:08:02](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.bkhnjfwoqvyr)).
  - **Refinamento do Backoffice de Contracts e planos futuros**: Guilherme Malinski está refinando o \*backoffice\* de \*contracts\* com Erika Miwa Takahama e agendou uma reunião para o dia seguinte para repassar os requisitos e iniciar as \*spikes\*. Guilherme Malinski também mencionou que a equipe precisará desenvolver a assinatura automática de contrato para o produto de cartões ([00:09:26](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.v5v0gv61957)).
  - **Inconsistências em End Points e download de comprovante**: Natan Rodrigues De Oliveira relatou que o Aurélio identificou inconsistências no retorno do \*end point\* \`GET contracts\`, que está depreciado, e que a equipe está criando um novo onde as adaptações necessárias, como a inclusão do retorno de pagamento para confirmar o valor, serão feitas ([00:09:26](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.v5v0gv61957)). Aurélio também solicitou que o \*end point\* para download de comprovante de pagamento, que se comunica com a SCD, fosse disponibilizado ([00:10:40](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.70u2ng3f8ge)). Erika Miwa Takahama sugeriu que a solicitação de Aurélio pode ser para adiantar funcionalidades no portal ([00:11:48](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.xqt1nduzidds)).
  - **Discussão sobre a responsabilidade do End Point de download**: Renato Filippelli esclareceu que a necessidade é enriquecer o \*backoffice\* de propostas geral, e não apenas o de contratos, para atender a formalização e crédito na nova esteira. Natan Rodrigues De Oliveira confirmou que o novo \*end point\* de download funcionará como um \*gateway\*. Renato Filippelli expressou preocupação com o \*end point\* sendo exposto como um \*gateway\*, sugerindo que o componente responsável deveria ser o responsável, mas Natan Rodrigues De Oliveira defendeu que a centralização em \*Contracts\* faria sentido para a futura evolução para \*multic\* ([00:12:52](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.m2f9i4nh4i9a)).
  - **Nova comunicação para portabilidade compulsória e mapeamento de perfis**: Natan Rodrigues De Oliveira avisou que o time de Finops entrou em contato sobre o desenvolvimento de uma nova comunicação para portabilidade compulsória de consignado devido a conflitos no \*end point\* atual, mas que isso seria \*inner source\* e não afetaria a equipe ([00:13:41](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.o68qpvdbdzzf)). Guilherme Malinski agendou um encontro para a tarde para mapear os novos perfis que serão passados pelo \*Auto\* (garantidor, débito, aditivo e reestruturação) e definir os desenvolvimentos necessários e os parâmetros que a outra BU deve enviar para emitir contratos, visando a criação de documentação ([00:14:44](https://docs.google.com/document/d/15hilZ2YupJFMfhh-gShSDCORvdpMfGO_ON16EoaXRfg/edit?ouid=108913238464406425154#heading=h.h8v6jq4k0qt9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2n1qUwVmnuYCn7kbfNUGDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 11 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, mano?  
**Renato Filippelli:** Hello.  
**Maicon Barbosa Fiuza:** Hallo  
**Natan Rodrigues De Oliveira:** Alô.  
**Renato Filippelli:** Tá frio aí, mano?  
**Maicon Barbosa Fiuza:** Oh.  
**Natan Rodrigues De Oliveira:** Pouquinho, mano. Pouquinho em  
**Renato Filippelli:** Onde onde você mora? Quer dizer, onde você tá,  
**Natan Rodrigues De Oliveira:** Jundiaí.  
**Renato Filippelli:** né? Não sei se você tá onde você mora, se eu mora onde você tá.  
**Natan Rodrigues De Oliveira:** Jundiaí. Jundiaí.  
**Renato Filippelli:** Guarulhos aqui que eu tô no meus pais. fez 10º hoje.  
**Natan Rodrigues De Oliveira:** Nossa, ave Maria. Então aqui aqui tem uma uma serra aqui perto, né? E aí quando faz frio, o frio desce bem pela cidade. É triste.  
**Erika Miwa Takahama:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Renata Dias Batista:** Bom dia, gente.  
**Natan Rodrigues De Oliveira:** Bom  
**Renata Dias Batista:** Eu tomei solzinho e aí agora deu calor,  
**Natan Rodrigues De Oliveira:** dia.  
**Renata Dias Batista:** mas não achei que eu ia pegar o povo tão friorento assim, não. Achei que era só eu mesmo, mas esquentou a conta,  
   
 

### 00:01:14

   
**Guilherme Malinski:** E aí, galera?  
**Renata Dias Batista:** né? E aí,  
**Guilherme Malinski:** Bom  
**Maicon Barbosa Fiuza:** Eh Yeah.  
**Erika Miwa Takahama:** Oh. M.  
**Natan Rodrigues De Oliveira:** Aí,  
**Guilherme Malinski:** dia,  
**Natan Rodrigues De Oliveira:** então tem eh tem essa também. Rei, eu sou friorento, mano.  
**Renato Filippelli:** De boa. Rei eu, né?  
**Natan Rodrigues De Oliveira:** Renata,  
**Renato Filippelli:** Ah, não, não fui  
**Natan Rodrigues De Oliveira:** perdão.  
**Renato Filippelli:** eu.  
**Guilherme Malinski:** tá frio aí? Onde vocês estão? Você é louco. Aqui tava muito gelado, mano. Eu tô com a com a manta aqui também.  
**Natan Rodrigues De Oliveira:** pouquinho.  
**Guilherme Malinski:** Não tá fácil, tá? Você é louco. Tá 10 gra aqui em cima agora. E o vento é  
**Erika Miwa Takahama:** Eu tava na dele,  
**Natan Rodrigues De Oliveira:** Nossa\!  
**Erika Miwa Takahama:** eu tava na Del CJUS,  
**Guilherme Malinski:** gelado.  
**Erika Miwa Takahama:** o Túlio e o André tava falando que tava a 20 25º, aí eu só morrendo de inveja deles.  
   
 

### 00:02:07

   
**Erika Miwa Takahama:** Ai gente,  
**Natan Rodrigues De Oliveira:** Nossa\!  
**Guilherme Malinski:** Mas você não gosta do frio? Se  
**Erika Miwa Takahama:** prefiro, mas eu queria tipo uns 20º assim,  
**Guilherme Malinski:** falou  
**Erika Miwa Takahama:** uns 20 tava bom. Mor que 20 para mim já é calor, né? Mas tudo bem. M.  
**Renata Dias Batista:** Tem uma medida de moletom, eu acho, que é quando cada estado sente frio. E aí, no caso veste, né? E aí aqui em Minas acho que era mais ou menos isso, uns 20 assim pra gente já tá fazendo frio já. Então é isso.  
**Erika Miwa Takahama:** É calor, Renata.  
**Renata Dias Batista:** Não,  
**Erika Miwa Takahama:** Não pode,  
**Renata Dias Batista:** frio já. Nossa.  
**Erika Miwa Takahama:** né? Eu gosto da temperatura que tá hoje, só que meu pé ele fica um bloco de gelo. Nossa, essa é a pior parte. Yeah.  
**Guilherme Malinski:** E aí, bom? Não sei se o Henrique vem. Acho que não. Tá se atualizando das coisas aí.  
   
 

### 00:03:30

   
**Maicon Barbosa Fiuza:** Bora. Deixa eu mandar aqui. Deixa eu ver. Começar aqui no pequenas evoluções. Eu tenho um invalidation aqui, mano. Depois tu puder dar uma olhadita no dash lá. Eu deixei o replicado em pródio lá.  
**Guilherme Malinski:** Ah, demorou. Eu vou dar uma olhada aqui também, mano. M.  
**Maicon Barbosa Fiuza:** Tem esse cara aqui que tá em COD viw. Eu peguei ele ali na sexta, que é um comportamento que a gente antes, né, mandava todos os dados no BA. Então a gente tinha especificamente qual e-mail, o telefone que a pessoa queria receber, o e-mail ou SMS, né, na assinatura. Aí hoje em dia a gente busca de person, mas a gente sempre tava dando um first ali nos dados, né? Aí eu tava olhando aqui, eu tinha dado um l primeiro, aí o Nat até comentou da gente ter uma forma mais segura de ver isso, né? Aí eu tava dando uma olhada ali nos dados que vem de Persam, a gente tem um created ali agora.  
   
 

### 00:04:53

   
**Maicon Barbosa Fiuza:** Aí eu tô fazendo essa ordenação agora para esse creator de então a gente sempre vai mandar o channel que a pessoa quer para assinatura buscando esse dado mais atualizado. Aí tá em review. Esse da documentação, eu tô com ele testando em stag aqui. Tô tentando fazer a parte da pipeline. Tô apanhando um pouquinho aqui, mas o nosso amigo Craudio Opus tá dando um help. Alguém comentou alguma coisa? Pode ficar na gente. Eu tô sem ver  
**Renato Filippelli:** Cara, eh,  
**Maicon Barbosa Fiuza:** vocês.  
**Renato Filippelli:** você comentou de buscar, desculpa, eu dei uma pescada, saí, voltei, buscar o e-mail e telefone de  
**Maicon Barbosa Fiuza:** Isso é que esse caso aqui, por exemplo, né?  
**Renato Filippelli:** mais  
**Maicon Barbosa Fiuza:** Teve esse cara aqui que ele abriu um chamado porque ele não estava recebendo o SMS, né? Só que a gente tava mandando nesse cara aqui que tava no fone, né? que a gente dava um first aqui por fone, que é o mais antigo dele.  
**Renato Filippelli:** qual que é o produto?  
   
 

### 00:05:53

   
**Renato Filippelli:** Desculpa.  
**Maicon Barbosa Fiuza:** Eh, já foi no foi o consignado, não foi o autoecit, mas foi o não foi na na no novo, né, na esteira nova, foi na esteira antiga. Aí ele tava pegando este daqui, só que a gente, o mais atual dele era esse daqui, ó. Esse telefone, cadê? tinha publicado por esse aí eu mudei pra gente começar a filtrar agora por interjetar o co mais o o mais novo, né?  
**Renato Filippelli:** A versão a gente tá respeitando o que eles mandam ou que tá na lap.  
**Maicon Barbosa Fiuza:** Se Aham. Mesmo buscando p versão,  
**Renato Filippelli:** Boa.  
**Maicon Barbosa Fiuza:** ó, em personrada de dados de contato, né?  
**Renato Filippelli:** Mas o tipo pro channel e pro tipo é o mesmo, né? Não é, não pode ter mais de um,  
**Maicon Barbosa Fiuza:** E é,  
**Renato Filippelli:** na verdade,  
**Maicon Barbosa Fiuza:** tem mais de um anel aquele fone.  
**Renato Filippelli:** mas o que muda é o é o type.  
**Maicon Barbosa Fiuza:** Hum.  
**Renato Filippelli:** É isso ou tô falando?  
**Henrique Luiz Sousa:** Nesse caso tá o mesmo type channel,  
   
 

### 00:07:00

   
**Maicon Barbosa Fiuza:** É,  
**Henrique Luiz Sousa:** não tá?  
**Maicon Barbosa Fiuza:** é, tem mais de uma  
**Henrique Luiz Sousa:** Mas o eh o nós não deveríamos consider o  
**Maicon Barbosa Fiuza:** Ja.  
**Henrique Luiz Sousa:** account não é do que que o que o cliente utiliza para fazer autenticação.  
**Renato Filippelli:** Isso é o de  
**Henrique Luiz Sousa:** É, então nós não deveríamos usar ele para comunicação,  
**Renato Filippelli:** Alf.  
**Henrique Luiz Sousa:** né? deveria ser o personal que tá cadastrado. O account é só é só dado de login. E aí, inclusive ele pode cadastrar um dado diferente para para receber contato,  
**Maicon Barbosa Fiuza:** Acho que eu vou dar até uma olhada nisso para colocar essa outra validação também, que eu acho que a gente não tem de o type.  
**Henrique Luiz Sousa:** tá? na person, na V2 da Person, eh, não, não pode ter dois contatos com o mesmo tipo e channel, né? Aí tem validações lá, mas a base legada ainda pode acontecer. Então, eh, esse caso é na a gente tá buscando com a versão, então ele ele deve ser da V1, né, ainda de perso, né? Aí nela eu não sei se tem essa regra também,  
   
 

### 00:08:02

   
**Maicon Barbosa Fiuza:** Yes.  
**Henrique Luiz Sousa:** mas teoricamente a gente deveria olhar o o que não é account, né? Acho que é o personal. Não sei se tem algum outro tipo também.  
**Renato Filippelli:** Acho que depende muito como esteira o o a tá fazendo, né? Eh, Auto hoje eu não sei como funciona, mas de fato o ideal seria a gente olhar o personal e se não tiver buscar o account.  
**Maicon Barbosa Fiuza:** Boa. Tem aente do, né? Seguir aqui. Hum. Frame tem Renato Ah,  
**Renata Dias Batista:** Bom dia.  
**Maicon Barbosa Fiuza:** tá.  
**Renata Dias Batista:** Eh, a implementação lá do do signer management eu já finalizei. Tô só passando aqui para poder ver falha de de do DTK, fazendo aqui as mensagens do do BR que eu vou abrir e aí vai faltar agora só o contracts para poder finalizar essa essa tarefa toda. Ja.  
**Maicon Barbosa Fiuza:** aqui depois deste, né? Vamos redesenho do fluxo.  
**Natan Rodrigues De Oliveira:** Boa. Esse que tá to deploy. Só falta um um end point, só falta um PR para mergiar, tá?  
   
 

### 00:09:26

   
**Natan Rodrigues De Oliveira:** Tô vendo aqui como é que ele tá na esteira. E aí, ele vou pro front ali para fazer a migração do que precisa da das dos textos que a gente adaptou lá no lá no component de contracts. E também já vou fazer um teste geral, né, para garantir que os end points estão corretinhos também, pegando um caso de de fim a fim ali, tá? Eh, e é isso.  
**Maicon Barbosa Fiuza:** de quadro. É isso.  
**Guilherme Malinski:** Boa. Eh, eu tô refinando com a Érica aqui, tá? O backfice lá de contracts. Eu devo marcar uma agendinha amanhã só para poder repassar aqui o que que a gente vai precisar fazer, tá? Pra gente poder ir puxando as spikes ali depois, tá bom? E vou trazer mais uma também que é da assinatura automática de contrato que a gente vai precisar fazer pro culto de cartões, tá? É só para deixar a galera vocês alinhados aí.  
**Natan Rodrigues De Oliveira:** Fechou. Eh, só um ponto que eu queria trazer, dois, na verdade, eh, o Aurélio comentou ali, né, que ele tava fazendo alguns testes, ele viu que as os nossos end points têm algumas inconsistências no retorno do GET contracts, né, para pegar o contrato.  
   
 

### 00:10:40

   
**Natan Rodrigues De Oliveira:** Eh, tem algumas coisas que estão retornando, que não precisavam. Eh, e aí eu falei para ele que aquele point, inclusive, ele tá depreciado, a gente tá criando um novo aqui, que a gente pode adaptar esses retornos lá, né? Um, uma das adaptações que a gente precisa fazer é pegar o retorno do response eh do pagamento, só pra gente poder confirmar o valor que de fato foi pro cliente. Aí eu coloquei ali pra gente fazer um uma integração com banquinho eh para isso, né? E ele também pediu pra gente disponibilizar o end point. E por isso que eu até comentei com vocês ali no grupo, eh, ele pediu para disponibilizar o end point para fazer download de comprovante de pagamento. Eh, isso a gente tem lá na SCD, né? A perna que conversa com SCD é a gente, é Contrax. Eu também abri o eh nesse mesmo card que eu abri, a gente também tem que criar esse end point para fazer o download. Mas eh eu só queria entender com vocês e a Érica me respondeu ali se a gente vai ficar com essa responsabilidade no front. Eu vou, eu vou criar sim de point no back, mas se essa responsabilidade também é nossa no front comprovante de  
   
 

### 00:11:48

   
**Guilherme Malinski:** Download do quê?  
**Natan Rodrigues De Oliveira:** pagamento.  
**Erika Miwa Takahama:** Eh,  
**Maicon Barbosa Fiuza:** na plataforma.  
**Erika Miwa Takahama:** o Aurélio falou,  
**Maicon Barbosa Fiuza:** Perdão.  
**Erika Miwa Takahama:** ó, o Aurélio falou porque que ele tava precisando agora desses end points,  
**Natan Rodrigues De Oliveira:** É desse específico? Não, ele só falou que a gente precisa do comprovante, de acesso ao comprovante.  
**Erika Miwa Takahama:** é porque ele tem colocado algumas funcionalidades lá no portal adiantando. Então, eu acho que ele já tá pedindo para já adiantar algum algum esse contexto,  
**Natan Rodrigues De Oliveira:** Hum.  
**Erika Miwa Takahama:** sabe? Eh, talvez a gente tenha que adaptar o fronte no futuro.  
**Natan Rodrigues De Oliveira:** Uhum. Tá.  
**Renato Filippelli:** O que a gente tá eh o que o AG tá comentando lá é muito em cima das propostas na nova esteira, né? Então a gente teve um contrato ali assinado, né, dizer, acho que foi até o fim, né, no Autoe na Nova Esteira. E as áreas que, se eu não me engano, formalização e o time de crédito, eles sentiram falta de algumas informações no backoffice atual da nova esteira.  
   
 

### 00:12:52

   
**Renato Filippelli:** Então eu, pelo que eu tô entendendo, é para não é pro backoffice de de contratos, sim pra gente enriquecer hoje o backoffice que a gente tem de propostas geral, tá? Então pode ser utilizado para outros produtos também.  
**Natan Rodrigues De Oliveira:** Tá beleza.  
**Renato Filippelli:** Aí não sei se eu se respondi ou se eu confundi mais ou se ainda.  
**Natan Rodrigues De Oliveira:** Não, não respondeu sim.  
**Renato Filippelli:** A  
**Natan Rodrigues De Oliveira:** Eh, não, eu acho que faz sentido assim depo ficar aqui porque a gente se comunica com SCD, né? Aí eu vou eu vou criar ali o end point pra gente  
**Renato Filippelli:** eh é eu não sei.  
**Natan Rodrigues De Oliveira:** baixar.  
**Renato Filippelli:** A gente vai ser um gateway ou de fato a gente tem normalizado essas informações em BSP contract?  
**Natan Rodrigues De Oliveira:** Vai ser um gato aí.  
**Renato Filippelli:** Não faz muito sentido para mim, tá? Mas a gente pode discutir no após dele. Para mim,  
**Natan Rodrigues De Oliveira:** Não,  
**Renato Filippelli:** eu entendo que se for um gate a gente não deveria estar expondo esse esse recurso não.  
**Natan Rodrigues De Oliveira:** beleza,  
**Renato Filippelli:** E sim o componente responsável,  
**Natan Rodrigues De Oliveira:** não. Beleza.  
   
 

### 00:13:41

   
**Renato Filippelli:** sabe?  
**Natan Rodrigues De Oliveira:** É que é que pensando também quando a gente se a gente evoluir para um para multic, né, caso home passa por aqui, a gente tem que apontar para outro scd. Aí eu achei que faria sentido eh deixar aqui dentro de casa, já que a gente que organiza essa questão dos pagamentos junto a SCD,  
**Renato Filippelli:** Mas o pagamento de home aconteceu onde?  
**Natan Rodrigues De Oliveira:** mas a gente é é em outra scd e aí  
**Renato Filippelli:** Só em contract.  
**Natan Rodrigues De Oliveira:** hoje, por exemplo, nem passa por aqui. Aí pelo que eu entendi, existe um um desejo, né, de começar a passar por aqui pra gente fazer o o gerenciamento desses contratos e também a assinatura, né? Mas a gente teria que direcionar para outro SCD porque a gente não tem caixa para pagar esses  
**Renato Filippelli:** Vamos trocar uma ideia. Eu vou ser o horse ponto.  
**Natan Rodrigues De Oliveira:** contrários. Não,  
**Renato Filippelli:** Para mim não s não faz sentido,  
**Natan Rodrigues De Oliveira:** fechou.  
**Renato Filippelli:** tá? Mas vamos estressar um pouco.  
**Natan Rodrigues De Oliveira:** Beleza. E fechou. Aí, só um outro aviso também, o pessoal de Finops entrou em contato comigo para desenvolver um uma nova comunicação paraa portabilidade compulsória do consignado.  
   
 

### 00:14:44

   
**Natan Rodrigues De Oliveira:** Hoje parece que no end point atual que a gente tá usando tá dando muitos conflitos. Eh, aí eu tava conversando ali com Bajo, mas eles comentaram que seria inner source, então não iria afetar a gente, né? Mas caso seja implementado por nós, eu acho que seria pelo time de Catelió, né? Catelió que tá levando aí um pouco mais essa questão de consignato, esteira legada. Mas beleza, só para avisar para vocês aí, se for inner source nem afeta a  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** gente.  
**Henrique Luiz Sousa:** Acho que vale a gente eh fazer um trabalho semelhante ao de cartões ali, ajudar participar com eles nas definições, né? acompanhar e fazer as revisões, mas beleza.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Ah, e hoje eu marquei um papo, tá, na tarde ali, que veio mais ou menos por conta de cartões ali, mas eh é é por conta que auto vai ter os novos perfis lá passando, né? garantidor, débito, vai ter o top aditivo, vai ter um top reestruturação também chegando. E pra gente entender juntos aqui se tem algum desenvolvimento que a gente precisa fazer e também deixar bem mapeada e claro o que que a outra BU tem que fazer para poder passar com esse perfil pra gente, né?  
   
 

### 00:15:58

   
**Guilherme Malinski:** Então, por exemplo, o garantidor tem que ter um novo template de contrato, ele tem que passar qual parâmetro na LAP pra gente poder, enfim, é para deixar isso bem detalhado aí até a gente criar uma documentação depois desse papo aqui para que outros produtos também no futuro eles já tenham noção mais ou menos de qual que é o modelo que contra que segue para poder passar um novo produto, né? Então eu lembro que a gente tinha comentado lá que a gente tem um limite hoje de parâmetro, se eu não me engano, lá que hoje é do lado de contracts, né, que a gente pode passar para poder gerar um template de contrato. E aí é legal isso tudo tá em algum lugar para quando, enfim, a gente for para outra arquitetura já tá bem mapeado, mas vai ajudar muito para esse momento de agora, tá, que a galera tá vendo lá sobre cartões principalmente, que agora eles querem que todos os leads eles entrem numa estrutura de CCB mãe, já inclusive o perfil de top que ele tava numa estrutura antiga, ele vai ter uma reestruturação, vai virar uma CCB mãe com um aditivo, sabe? Então, enfim, eu explico um pouco mais os perfis lá que eu mapei e aí a gente só vai segmentando o que que cada perfil tem que ser enviado da BU para poder chegar um novo perfil e emitir um contrato, tá? Mas aí nós troc de tarde ali. Belê? É isso.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Faz algum ponto alguém aí? Fechou então galera, valeu aí.  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** Bom dia, bom aí para vocês.  
**Natan Rodrigues De Oliveira:** Cadê gente?  
**Erika Miwa Takahama:** Valeu, pessoal. Ciao.  
**Natan Rodrigues De Oliveira:** Vamos.  
**Erika Miwa Takahama:** Co.  
**Henrique Luiz Sousa:** pessoal.  
**Renata Dias Batista:** Mais  
**Henrique Luiz Sousa:** Yeah.  
   
 

### A transcrição foi encerrada após 00:17:43

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
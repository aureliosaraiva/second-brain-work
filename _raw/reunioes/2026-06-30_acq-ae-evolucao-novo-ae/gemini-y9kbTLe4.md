# **ð Observações**  

 jun. 30, 2026

## **\[Acq + AE\] Evolução Novo AE**

convidado [Reginaldo Luis De Luna Junior](mailto:reginaldo.junior@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [\[Acq + AE\] Evolução Novo AE](https://calendar.google.com/calendar/event?eid=NTllNXFhcWg1cHIzdW52NHB0OGt2Z2VuNHRfMjAyNjA2MzBUMTIwMDAwWiBsZW9uYXJkby5jcnV6QGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?usp=drive_web&tab=t.ybuh6vb91nd4) 

  
  

### **Resumo**

Reunião abordou a implementação da nova arquitetura de orquestração e ajustes necessários no portal do parceiro.  
  
**Status da arquitetura técnica**  
A implementação da nova plataforma de orquestração foi concluída no ambiente de staging com observabilidade. O sistema central substitui orquestradores legados para gerenciar fluxos de trabalho e atualizações de etapas.  
  
**Ajustes no portal parceiro**  
Decidiu-se manter o fluxo atual do portal de parceiros sem redirecionamento para a nova esteira devido ao baixo volume de leads. Melhorias de usabilidade incluirão o redirecionamento direto para telas de validação.  
  
**Desafios de usabilidade**  
Etapas obrigatórias como biometria e código de autenticação exigem adaptações na interface para o acesso do cliente final. A funcionalidade de upload de documentos via API substituirá envios manuais por e-mail.

  
  

### **Próximas etapas**

  - \[Chinnon Santos\] Investigar recepção de eventos: Investigar a falha na recepção de eventos de proposta no Acquisition. Analisar os logs fornecidos pelo Renan para identificar por que o sistema não está consumindo os eventos corretamente.
  - \[Chinnon Santos\] Ajustar redirecionamento de login: Ajustar o parâmetro de redirecionamento refer no login. Incluir a lógica de direcionamento direto para a tela de autovalidação em vez do dashboard para melhorar a experiência do usuário.
  - \[Chinnon Santos\] Corrigir migração no stag: Revisar a implementação da migração no ambiente de stag. Corrigir a tratativa de migration que pode ter causado quebras no sistema após a reversão das mudanças.

  
  

### **Detalhes**

  - **Status da Implementação de Aquisição**: Chinnon Santos informou que as mudanças na área de Aquisição estão 100% implementadas no ambiente de staging, incluindo a observabilidade, enquanto em produção falta apenas a parte de observabilidade, que está sendo enviada em um novo pull request. O grupo identificou uma dificuldade em consumir eventos para propostas com o perfil de "Auto Equity" (idade acima de 50 anos), e Renan Santos forneceu links específicos de logs do "Long Application Step creator" para auxiliar na investigação desse problema ([00:05:10](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.5yislxrf746u)).
  - **Arquitetura de Orquestração**: Renan Santos esclareceu a transição da arquitetura de orquestração, explicando que a nova plataforma, chamada "Long Application", substitui orquestradores legados como o "Low Simulation" e o "Low Formalization". O orquestrador atual reage às atualizações de etapas na proposta ("LAP") para gerar novos passos, sendo o sistema central responsável por todo o fluxo de trabalho e status da proposta ([00:06:20](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.gmajrm5whsw0)).
  - **Processos do Portal do Parceiro**: Chinnon Santos detalhou que o portal do parceiro funciona como uma réplica de leads, onde propostas são criadas e avançam na esteira. O sistema atual mapeia as mudanças de status da esteira antiga para a nova e utiliza webhooks para notificar parceiros sobre atualizações. A equipe está investigando por que os eventos do tipo "auto equity" não estão sendo consumidos corretamente neste fluxo ([00:09:37](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.d605mr1bg2tw)).
  - **Terminologia de Status e Steps**: Renato Filippelli esclareceu que a nomenclatura técnica correta utilizada na plataforma é "step" (etapa) em vez de "status". Embora a equipe utilize estados como "em andamento", "descartada" ou "encerrada", existe uma previsão futura para a criação de status mais significativos atrelados às etapas, visando melhorar o entendimento para usuários internos e externos, embora nenhum processo de discovery tenha sido iniciado para isso ([00:11:04](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.qme21m4qup0n)).
  - **Escopo do Pipeline de Auto Equity**: Considerando o baixo volume de leads (cerca de 0,4%) para o "auto equity", Leonardo Cruz e o restante do grupo confirmaram que os leads do portal do parceiro não serão direcionados para a nova esteira neste momento, mantendo o foco em outras prioridades ([00:13:30](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.gqvpd0623osc)).
  - **Desafios de Experiência no Portal do Parceiro**: Renan Santos alertou que etapas obrigatórias da nova esteira, como biometria e o código de autenticação (OTP), exigem que o cliente esteja na tela acessando o sistema, o que o portal do parceiro não suporta atualmente. Como não existem opções de envio de links para essas etapas na experiência atual, o portal pode exigir adaptações futuras para contornar essa limitação ([00:15:16](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.xcaf5nchvl0c)).
  - **Funcionalidade de Upload de Documentos**: Leonardo Cruz e Chinnon Santos discutiram a implementação de uma funcionalidade de upload de documentos no portal do parceiro. O objetivo é eliminar o processo manual de envio de arquivos zipados via e-mail para o backoffice da Creditas, permitindo que o parceiro utilize a API de upload que já está integrada com a proposta ("LAP") ([00:17:10](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.12dinc44q8b2)).
  - **Validação de Etapas e Trust**: Renan Santos sugeriu envolver o time de Trust nas discussões sobre a documentoscopia e o envio de documentos para garantidores. O grupo discutiu que, para cenários como o OTP (ATP), será necessário planejar formas de viabilizar essa validação de dados de contato mesmo quando o parceiro é o responsável por cadastrar o lead, dado que o cliente final precisa confirmar essas informações ([00:19:31](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.k3tt34a7wmb5)).
  - **Modelo de Atendimento Comercial**: Ronaldo Dias e Renan Santos concluíram que, como não haverá uma equipe comercial dedicada para a nova esteira neste trimestre, a estratégia será permitir que o cliente avance por conta própria (self-service) na experiência da Creditas após o cadastro inicial feito pelo parceiro. A expectativa é desenvolver funcionalidades de atendimento humano apenas no final do trimestre ([00:24:34](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.p1s9krqm2lii)).
  - **Ajustes de Dashboard e Redirecionamento**: Renan Santos observou que o dashboard web atual não identifica leads da nova esteira, falhando em exibir o progresso da oferta. Para resolver isso, o grupo concordou em ajustar o login para que, ao utilizar o parâmetro "refer", o sistema redirecione o usuário diretamente para a tela de auto-validação em vez de enviá-lo para o dashboard genérico, otimizando a experiência do usuário ([00:26:52](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.5agbd3xfw0x3)).
  - **Investigação Técnica Pendente**: Chinnon Santos comprometeu-se a investigar a falha no consumo de eventos e a verificar possíveis problemas causados por tratativas de migração no ambiente de staging, finalizando os testes para garantir a funcionalidade correta do sistema ([00:29:53](https://docs.google.com/document/d/10wlJNWs2Gf1rvuDcT-Jl0QoGUaq7CfWokmUy9kbTLe4/edit?ouid=108913238464406425154#heading=h.on2y84lkayqi)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rdHjvjIDTqaTFo1FE9AGDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 30, 2026

## **\[Acq + AE\] Evolução Novo AE - Transcrição**

### **00:02:41**

  

**Reginaldo Luis De Luna Junior:** Bom dia,

**Renan Santos:** Bom dia. Ch.

**Chinnon Santos:** Bom

**Renan Santos:** Não.

**Chinnon Santos:** dia.

**Leonardo Cruz:** Bom dia, gente.

**Chinnon Santos:** Bom dia, Léo.

**Leonardo Cruz:** Так.

**Chinnon Santos:** Você acha que vai entrar mais alguém, R, nãoé? Bom dia. Bom dia, Carlos.

**Ronaldo Dias:** Opa, bom dia,

**Chinnon Santos:** Eu

**Renan Santos:** Eu não sei se eu tava mudo desde que eu comecei a falar ou vocês me ouviram

**Leonardo Cruz:** Eu não tava escutando.

**Renan Santos:** falando.

**Chinnon Santos:** não, eu também

**Leonardo Cruz:** No.

**Renan Santos:** Ah, então eu tô falando só assim faz tempo aqui, tá? Eu comentei que o Ronaldo tinha confirmado,

**Chinnon Santos:** não.

**Renan Santos:** então logo ele entraria aí, mas o Aurélio tá fora ontem e hoje ele tá com a agenda fora aqui, fora do escritório, então não vier mesmo e o Renato não confirmou lá, mas não sei se ele vai aparecer aí, mas podemos seguir,

**Chinnon Santos:** Boa.

**Renan Santos:** tá? Não sei bem qual que é o o Desculpa ali,

**Chinnon Santos:** Beleza.

**Ronaldo Dias:** É, eu acho que provavelmente vocês começaram os testes ali, acho que vale um update, né? ou não conseguiram iniciar os testes, não sei.

  
  

### **00:05:10**

  

**Chinnon Santos:** É, as mudanças aqui em Aquisition já estão 100% em stag, é, incluindo a parte de observabilidade. E em produção tá faltando só a parte de observabilidade que a gente tá subindo num próximo PR agora, mas a gente criou leads do lado de cá seguindo as regras ali para ele tentar ser ser direcionado pra nova esteira, né, com a idade maior de 50 e a gente não tá conseguindo receber os eventos. Aí a última, até o último update que eu alinhei com o Renan ali, foi ele me passar uns logs desses desses desses eventos sendo gerado com essas lápis desses eh dessas propostas acquisition ID ali pra gente investigar porque a gente não tá conseguindo consumir esses eventos, sabe?

**Renan Santos:** Boa. Eu acabei de te mandar uma cara, só tava olhando isso agora mesmo ali. O é que é que eu tava com dificuldade para achar o log que associasse a criação da step com a lá. Eu achei aqui qual que é o que a gente precisa. É Long Application Step creator lá, que é o nome do eventor ali e ele tem a associação lá. Então, eu te mandei o link de um bem específico ali, tá, do minuto em que a LAP foi criada, mas você pode usar ele como referência para olhar os próximos.

  
  

### **00:06:20**

  

**Renan Santos:** A gente tem os logs ali. Eh, aí eu até comentei, cara, o o evento com certeza tá acontece porque o orquestrador escuta esse evento para gerar a próxima step. Então, quando a gente gera o quando a gente cria a primeira o primeiro step lá da LAP, que é o é o Bassin Autorization, é a primeira step que a gente tem no workflow. Quando ele é concluído, o orquestrador escuta para criar a próxima. Então, pra gente chegar no estado em que tá a LAP já, em que ela já passou de todas as etapas ali de exenção, de de que a gente tem eh pós crédito ali, antes de exibir a tela de oferta, ele já ouviu todos esses eventos e criou steps novos. O status atual da proposta que ele tá em oferta, seria pro cliente. O cliente tá com a oferta, seria a tela de oferta pro cliente escolher a oferta. Seria essa etapa atual lá para esse para essa lá.

**Chinnon Santos:** Boa. Perfeito. E quem e quem gera esse evento é o low application auto, né? Auto refim.

**Renan Santos:** É long só long.

**Chinnon Santos:** Só low application. Não, beleza.

**Renan Santos:** Low application auto refin nem existe,

**Chinnon Santos:** Boa.

  
  

### **00:07:22**

  

**Renan Santos:** cara. É o Ah,

**Chinnon Santos:** Eu vi um assim com esse nome era low application

**Renan Santos:** não. L tem l simulation refim,

**Chinnon Santos:** alguma.

**Renan Santos:** low formalization auto refinim.

**Chinnon Santos:** Ah, então deve ser simulation. Aí não mais confundi aqui não.

**Renan Santos:** Mais uma.

**Chinnon Santos:** Boa. Eu vou, eu,

**Renan Santos:** Mas uma coisa que muda,

**Chinnon Santos:** eu vou

**Renan Santos:** acho que para até para deixar para todo mundo aqui que muda,

**Chinnon Santos:** Да.

**Renan Santos:** o a esteira atual, ela passa por uma orquestração de abu de alto que era o low low simulation, o orquestrador, aí ele interagir ele com core, com né o long formalization, dependendo da etapa low formalization que começa a interagir pós pasta tá completa, alguma coisa assim. Eu não lembro bem agora onde a cliente, acho acho que é depois da oferta eh low simulation. Então o de alta ele tinha dois orquestradores que era low simulation, long formalization. E e agora tudo passa a ser plataforma, Long application. É ela que os as steps são todas delas ali e o status atual, tudo a gente usa por ela. Quando eu falo orquestrador, o orquestrador é um sistema à parte, não é long simulation, é long.

  
  

### **00:08:24**

  

**Renan Santos:** Eh, mas oador reage, ele só reage a atualizações de steps ali na lap e gera novas steps. Então, workfow, ele que cuida desse workflow, tipo, qual que é a próxima step quando uma concluída? Então, basicamente, o que você vai ter de evento é long para quase tudo

**Chinnon Santos:** Boa. Não, beleza. É isso. Então,

**Renan Santos:** ali.

**Chinnon Santos:** só eu investigar aqui do meu lado aqui esses porque não tá consumindo esses eventos, mas teoricamente as as todas as mudanças necessárias aqui já foram implementadas já.

**Renan Santos:** Bom, esse consumo, esse consumo de evento é aquele esquema de comunicação pro parceiro, né? Mas eu eu fico um pouco na dúvida do que que tá acontecendo com o usuário nesses nesse cenário, que que o usuário tá fazendo lá. Tipo, por exemplo, a gente tem a questão lá do do portal que vocês comentaram lá, que é o portal do parceiro, que eu entendi que o parceiro consegue criar o lead lá, né? Mas o usuário vê o quê?

**Chinnon Santos:** Sim.

**Renan Santos:** Ele vê a experiência do parceiro ou ele vê a experiência da Creditas desse portal ou a experiência Creditas oficial lá que é o pósting.

**Chinnon Santos:** É, não, nesse portal é toda uma área só pro parceiro.

  
  

### **00:09:37**

  

**Chinnon Santos:** Esse portal do parceiro, ele é ele tem uma é um uma versão do lead form lá que cria o lead também, igual é criado no lead formal para B2C, só que lá é listada as se cria uma réplica do lead chamada proposta. Pensa que cria primeiro um um lead em B2B, que não é um lead, é só um ali uma réplica do lead. Aí vai em acquisition e de fato cria o lead. Aí é quando o lead vai paraa BU e aí começa a a ter essas atualizações, né, ali da dos eventos, né, troca de status, tudo avançando na esteira. E a gente consome eventos dessas mudanças de status da esteira antiga e agora mapeou da esteira nova. Porque toda vez que muda um status ali, parceiros que têm o webhook cadastrado, ele recebe também a notificação. F proposta X YZ. Ali teve uma atualização de status. Aí ele vem e consulta os detalhes. Aí esse vim em consultar detalhes eh chama API de status também que busca esses status e aí chama a PI de vocês e tudo. Isso não muda. Mas o que muda mesmo é só essa parte de quando é na nova esteira tem um evento do tipo autoequity, né? a gente tá, passou a ler ele agora, inclusive com um problema aqui que a gente vai investigar e conecta nesse web hook, faz um depar ali de status antigos para status novos.

  
  

### **00:11:04**

  

**Chinnon Santos:** São cinco status só que atualiza, então é bem simples, né? não não dá todo toda a gama de atualizações. E a gente mapei esses cinco status ali, inclusive foi até uma discussão anterior de disso, não existia um depara eh de ter ali o os status de fato vir marcado se ele pode ser exposto ou não e qual o conteúdo desse status para ser exposto e ele receber tudo. Aí quem decidiria, por exemplo, o que o parceiro viria ou não seria a própria BU,

**Renan Santos:** Boa.

**Chinnon Santos:** mas é uma discussão futura.

**Renato Filippelli:** Só complementando,

**Renan Santos:** Ando pode

**Renato Filippelli:** desculpa, Renan, eh, status a gente não tem, tá? O que a gente tem é step. Aí,

**Renan Santos:** segundo.

**Renato Filippelli:** só para ficar normalizado o domínio, a gente de fato não tem status da proposta. Ou ela tá em andamento, ou ela tá descartada, ou ela tá aprovada. Desculpa, encerrado. Eh, a evolução do que a gente tem ali, até pensando, não só que mas também na hubo as BUUS, é a gente ter de fato um status mais significativo. Isso linkado com step, né? Aí trazendo um pouco mais de contexto e ficando dentro da low application para B2B consumir isso, a hub consumir isso, eh o cliente final ou algum usuário interno.

  
  

### **00:12:20**

  

**Renato Filippelli:** Então isso é uma evolução que a gente tá prevendo. A gente precisa ter essa evolução falando de plataforma, mas a gente nem começou o discovery em nada disso, tá?

**Leonardo Cruz:** Só uma dúvida, como que isso impacta aquela questão da nova timeline que a gente vai fazer no portal do

**Chinnon Santos:** Ла.

**Leonardo Cruz:** parceiro? Porque daí para auto equity é se que é pequeno, acho que é 0,4% dos leads, mas para autoe equity só vai ter por enquanto esses três status,

**Chinnon Santos:** Não,

**Leonardo Cruz:** né?

**Chinnon Santos:** mas então, mas mesmo que não tem os estados, hoje o parceiro recebe esses steps, essas mudanças de step,

**Leonardo Cruz:** SK

**Chinnon Santos:** né? Aí hoje acaba que o parceiro recebe,

**Leonardo Cruz:** M.

**Chinnon Santos:** ah, tá, o documento foi recusado, eh, né, ele ele recebe, eh, caiu na na etapa de validação da da garantia. né? Então ele acaba que mesmo que não tenha esse esse esses múltiplos estatus e tudo e esse é o problema. O parceiro tá recebendo os steps que muda o tempo inteiro.

**Leonardo Cruz:** Um status que não Не.

**Chinnon Santos:** Au pode, né, alterar isso e tal. E ele tá recebendo, né, os detalhes desses step.

**Renan Santos:** Boa.

  
  

### **00:13:30**

  

**Renan Santos:** É, esse esse que o Renato comentou, a gente já gerou uma tese pro nosso lado,

**Chinnon Santos:** M.

**Renan Santos:** mas eh não não puxamos ainda, tá? E não tá não tá na fila ainda também, tá? A gente tem outras prioridades ali, a gente não vai conseguir puxar tão

**Leonardo Cruz:** Não, total. Até porque é um volume muito baixo, Renan.

**Renan Santos:** boa.

**Leonardo Cruz:** Mas acho que aqui só pra gente garantir então que os os de parceria do portal do parceiro não vão paraa nova esteira mesmo agora, né? Que a gente tinha até conversado, como é só 0,4, só para confirmar isso.

**Renan Santos:** Ah, boa.

**Chinnon Santos:** Não,

**Renan Santos:** É,

**Chinnon Santos:** não vai não.

**Leonardo Cruz:** Tá bom. Não,

**Renan Santos:** eu eu ia eu é,

**Chinnon Santos:** Vai.

**Leonardo Cruz:** só para confirmar.

**Renan Santos:** eu queria até voltar no na no entendimento ali. Então, na verdade, o portal do parceiro é o parceiro que cadastra a pessoa,

**Leonardo Cruz:** É

**Renan Santos:** não é a pessoa acessando. Aí o parceiro escolhe oferta para ela,

**Leonardo Cruz:** isso.

**Renan Santos:** ele que faz todo o trâmite ali.

**Leonardo Cruz:** Ele fala pro parceiro, ele fala pro cliente todas essas informações.

  
  

### **00:14:20**

  

**Chinnon Santos:** Pensa assim, ó. Você tem um BTG e eh claro que o BTG faz por API, né? Mas imagina, você tem um BTG e você tem um funcionário do BTG que ele tem os clientes do BTG e ele quer trazer algum desses clientes aqui que tem potencial de converter nesse produto. O BTG não oferece ali é um parceiro nosso. Aí ele entra no portal de parceiro dele, né, do BTG com acreditas e lá dentro ele cadastra os dados desse cliente deles. Aí aparece a simulação e tudo.

**Renan Santos:** Cliente tá sentado na mesa dele ali na frente dele e faz na hora

**Chinnon Santos:** Ou ele só mandou e falou:

**Renan Santos:** ali.

**Leonardo Cruz:** Vou em

**Chinnon Santos:** "Não, vou tentar converter esse cliente aqui,

**Leonardo Cruz:** casa.

**Chinnon Santos:** né? ou da frente dele, mas é,

**Renan Santos:** Tá

**Chinnon Santos:** pensa que é um é um é um parceiro de colocando cliente deles aqui para dentro para ganhar uma comissão.

**Renan Santos:** boa. É, eu pergunto do,

**Chinnon Santos:** Dá para mim te te mostrar como é que é esse portal

**Renan Santos:** é, apesar de eu entendi que o percentual bem baixo,

**Chinnon Santos:** aqui?

**Renan Santos:** então a preocupação é menor, mas eu pergunto muito para entender porque a gente tem steps novas, por exemplo, que a auto não tinha antes.

  
  

### **00:15:16**

  

**Renan Santos:** A BU tem o ATP, por exemplo, ATP é uma step obrigatória, essa pessoa não vai conseguir fazer o ATP ali, porque o ATP é mandar no e-mail do cliente. A não ser que a gente esteja com ele no momento, né? Eh, eu queria ter como que o portal vai reagir a isso, tipo, porque o portal não tem uma opção de ATP, né?

**Chinnon Santos:** É,

**Renan Santos:** Como é

**Chinnon Santos:** e essa parte aí geralmente igual tem, por exemplo, envio de documentos,

**Renan Santos:** que

**Chinnon Santos:** muitas vezes a gente usa aquele link que é o mesmo que é o lá da área logada do cliente B2C aí mesmo, que é o parceiro que cadastra os dados dele, é o cliente final que recebe esses dados para poder enviar, sabe? Igual esse OTP aí, por exemplo, chegaria pro cliente, né, pro contato do cliente,

**Renan Santos:** é que é que é diferente,

**Chinnon Santos:** né?

**Renan Santos:** né? O que você tá dizendo é o link de biometria, por exemplo, lá, né,

**Chinnon Santos:** Iso.

**Renan Santos:** que a gente tem o e o o link de biometria vai pro cliente, né? No caso da esteira nova, a gente não tem links hoje, é tudo na experiência. Então, para fazer uma biometria na esteira nova, a pessoa não consegue fazer se ela não tiver na tela acessando.

  
  

### **00:16:14**

  

**Renan Santos:** Hoje, tá, a gente vai prever pro futuro ter a questão do link, mas hoje não tem opção, ela tem que tá na tela. E o ATP é a mesma coisa. O ATP ele tem que acessar a tela porque a gente tem um esquema de intenção, tá? Eh, o que o que o link o link também teria, né, a pessoa é hoje é a tela que indica que aquela est gerada do lado de trush lá para gerar uma biometria e tal. Então, tudo depende da tela. Pro portal não funcionaria. Boa parte da experiência ali, tá? De documentoscopia, tá assim que é de documento de entidade. Mas esse eu acho que vocês devem ter uma forma ali já de burlar. Só tem que ver se funciona para estrela nova burlar de contornar, né, a questão do não ter o link. Geometria não não tem opção de link também. E o A OTP hoje não tem opção de link. O ATP quando acessa a tela, a pessoa recebe o código na coisa, mas a gente não tem opção de enviar para ele validar, sabe? Na experiência atual. Então talvez tem que ter mais adaptações no portal aí, tá?

**Leonardo Cruz:** Einol,

**Renan Santos:** no futuro.

  
  

### **00:17:10**

  

**Leonardo Cruz:** depois só pra gente ficar no no radar para que tá gravando, a gente vai começar uma iniciativa para o pilod de documento. A gente tá imaginando que quem vai fazer o pilot de documento seria o cliente na API. Será que no portal também não teria que ser o cliente? Porque daí se a gente fizer o pilot de documento e daí as novas esteiras de home equity que vão que vão começar a desenvolver também foi assim. Daí não sei se faz sentido a gente fazer o pil de documento, porque em breve talvez não seja mais, não faça mais tanto sentido

**Ronaldo Dias:** Mas vocês podem fazer o upload documento pensando para esteira

**Leonardo Cruz:** usar,

**Ronaldo Dias:** nova,

**Leonardo Cruz:** mas daí

**Ronaldo Dias:** gera uma intenção,

**Chinnon Santos:** Mas tá, não, já tá.

**Leonardo Cruz:** da

**Ronaldo Dias:** faz é aí.

**Chinnon Santos:** É para paraa esteira nova. O o Aurélio disse que só precisa atrelar a lap.

**Leonardo Cruz:** Ah, beleza.

**Chinnon Santos:** Aí a gente tá atrelando.

**Leonardo Cruz:** Então já tá mapeado. Beleza. Desculpa, tô atravessando aqui. É só porque me surgiu a dúvida.

**Chinnon Santos:** É porque é é porque esse upload de documento hoje é para resolver o seguinte problema.

**Leonardo Cruz:** M. M.

**Chinnon Santos:** Os parceiros, o analista lá do do banco parceiro, ele para enviar o documento hoje, ele pega um zip, ele pega lá a CNH do cliente, os dados, coloca num zip e manda pro e-mail pro analista da Creditas.

  
  

### **00:18:18**

  

**Chinnon Santos:** Então assim, tá muito muito manual. Aí o que que a gente vai fazer? a gente já tem a PI de upload de documento que é feita por parceiros que fazem integrações, mas tem parceiros pequenos que eles não têm capacidade financeira e técnica para fazer integração. de API sistêmica e eles precisam de um de um de uma área nossa que por isso que existe esse portal do parceiro. Aí no portal do parceiro vai ter a área onde ele seleciona os arquivos, envia e a gente manda isso para dentro para eliminar esse negócio de fazer zip, mandar por e-mail, analista crditas analisar, subir dentro do backoffice manual. Aí é esse vai a gente vai usar essa API de upload que já existe, já atualizou ela para ela usar a LAAP, né? Se o a proposta tiver lápig quando é na nova esteira, ele recebe a láp, a gente persiste e aí usa a lap. Quando não é é sem lap mesmo, normal e aí segue o fluxo que é hoje atual normal. É mais é upload de documento é só para resolver esse problema do zip.

**Renan Santos:** É, eu ia comentar que a parte do documento até menos problemático, porque quando a gente tiver, a gente não tem atuação comercial ainda eh humana na estera nova, mas a ideia é que tenha.

  
  

### **00:19:31**

  

**Renan Santos:** Quando for um cenário em que a pessoa do comercial recebe um documento pro WhatsApp, ela tem que ter a opção de incluir esse documento em algum lugar, fazer upload. Então esse a questão de documento acho que ainda é tranquilo da gente eh ter essa opção sem documentoscopia, né? a documentoscopia como pré-requisito para subir um documento não é obrigatório, até onde eu entendo ali, a gente deve ter uma forma de primeiro sobe o documento, depois com o documento eu envio para algum lugar, tipo, deve ter uma forma de fazer. Aí eu acho que vale incluir eh eh incluir bastante na conversa o Guiminski lá, né, do do time de Trust ali com a visão de Trust sobre essa questão de docentescopia, porque a gente tá falando muito sobre garantidor também, como é que a gente vai fazer pro garantidor subir o próprio documento. Então talvez eles gerem link de documentos tem o link de biometrista. Mas acho que é um é legal para vocês terem e eu ia comentar que os problemas que eu vejo é geometria, esse tem que ser link para esse cenário, né? Porque tem que ser a pessoa fazendo, a pessoa recebendo, então não tem muito como fugir. E esse link a gente não tem ainda para cena nova, tem que ver lá como é que a gente tá com com a ideia de fazer isso, tá?

  
  

### **00:20:32**

  

**Renan Santos:** No roadmap ali, com um guia também lá. E a e o ATP, tá? O ATP tá com a gente aqui agora orquestration mesmo. E não sei o que que a gente faria aí, tá? Nesse caso que que não é o cliente acessando, porque o ATP é para validar se a pessoa tem acesso ao e-mail e ao telefone que ela tá passando pra gente, para garantir que quando ela for receber uma comunicação depois lá essa comunicação vai chegar. O ATP é uma fase obrigatória mais para isso, mas para ter essa validação dos dados até dos contatos que a pessoa passou. Então, poderia ser um link também no futuro. Enfim, acho que vale a gente discutir como resolver isso nesse cenário. E aí eu entendo que é mais pro portal, né, pro pra PI. É que eu tô pensando na PI também eu teria que ter uma eu teria que concluir essa etapa de ATP quando for ver API. Aí o API, eu queria entender, mas Char Ronaldo fala primeiro, mas eu queria entender também como é que a experiência API é sempre parceiro ou experiência do cliente, professando como que o cliente vai fazer essa geometria, fazer esse PP. Yeah.

**Ronaldo Dias:** É só para pensar aqui possibilidades, né? Chino comentou que tem casos que o parceiro ele conecta no ele conecta não, ele entra na área logada do cliente no site mesmo, imagino eu.

  
  

### **00:21:44**

  

**Ronaldo Dias:** Certo.

**Chinnon Santos:** É nessa área aqui, ó.

**Ronaldo Dias:** Ah,

**Chinnon Santos:** Não é aquela do cliente,

**Ronaldo Dias:** nesta daqui. Ah,

**Chinnon Santos:** é essa aqui é a dos parceiros.

**Ronaldo Dias:** tá.

**Chinnon Santos:** Por exemplo, eu tenho essa empresa teste minha aqui fake. Aí essa aqui, ó. Inclusive esses dois últimos aqui, aqueles dois últimos lá que eu mandei no chat, tá? Em ainda na esteira, ó. Aí, por exemplo, ele tem um cliente na frente ali da mesa dele ou, por exemplo, ele só sabe que aquele cliente tem interesse, ele quer ver se se vai rolar para ele. Vem nova proposta aqui, ó. Aí ele escolhe garantia de veículo e preenche como se fosse o leitador mesmo, ó. Tá vendo? Vai preenchendo tudo.

**Ronaldo Dias:** Tá.

**Chinnon Santos:** Chegou no final, ele vira uma proposta aqui nessa lista e aí vai anda na esteira normal. Aí aqui, por exemplo, se ele vir em detalhes, né? Ah, foi isso. Aqui é os os lead antigo para esse aí. Tem detalhes

**Ronaldo Dias:** Como que o como que o lead antigo fazia,

**Chinnon Santos:** da

**Ronaldo Dias:** por exemplo, biometria nesse caso aparecia aqui o um link para ali fazer

  
  

### **00:22:43**

  

**Chinnon Santos:** essa parte eu não eu não sei.

**Ronaldo Dias:** biometria que tem na biometria na esteira atual,

**Leonardo Cruz:** pelo eh,

**Ronaldo Dias:** né?

**Leonardo Cruz:** mas pelo que eu entendi, tem coisas que os consultores dos parceiros falavam pro cliente: "Ó, você foi aprovado com R$ 1 milhão deais, entra lá e faz o fluxo." Assim, é o que eu tinha entendido é que quando nesses momentos onde travava eles davam esse direcional,

**Ronaldo Dias:** Tá,

**Leonardo Cruz:** não era 100% eh do nosso lado,

**Ronaldo Dias:** tá.

**Leonardo Cruz:** né?

**Renan Santos:** vai ser

**Leonardo Cruz:** Daí até eu tinha imaginado que a gente podia incentivar mais isso,

**Renan Santos:** o

**Leonardo Cruz:** tipo, ó, cadastrear a proposta, o restante é com você. Tipo, em vez de ficar recebendo,

**Renan Santos:** mas ponto um ponto de dúvida aqui.

**Leonardo Cruz:** desculpa.

**Ronaldo Dias:** Eh Ja.

**Renan Santos:** Esse é que a gente tá a gente tá muito cabeça de outro serviço por causa da cena nova, mas esse cliente aqui cai para uma pessoa do comercial normalmente lá do de alto da não é 100% de serviço aqui, né?

**Chinnon Santos:** É, ele cai, ele cai na esteira como se fosse do leitor normal.

**Renan Santos:** Acho que tal, talvez Ronaldo caia pro comercial e o link seja enviado pro WhatsApp no atendimento comercial mesmo,

  
  

### **00:23:34**

  

**Chinnon Santos:** Eh,

**Renan Santos:** sabe? Eu só fico um pouco na dúvida dessa relação,

**Ronaldo Dias:** Pode ser.

**Renan Santos:** né? parceiro tá cadastrando cliente, mas o comercial fala com o cliente nesse caso, não com o parceiro,

**Chinnon Santos:** isso é isso mesmo.

**Renan Santos:** fala direto com o cliente.

**Chinnon Santos:** É sempre é com cliente. O parceiro é só um intermediário para para colocar o o o cliente aqui dentro e ganhar uma

**Renan Santos:** Boa.

**Chinnon Santos:** comissão só. Tanto é que

**Renan Santos:** É porque eu ia comentar que a biometria é relativamente recente,

**Chinnon Santos:** o

**Renan Santos:** né? a gente biometria para BU a gente fez no final do ano passado, acho, eh, que

**Chinnon Santos:** tanto é que o o PICP, por exemplo, ele cadastra o ele nem acessa essa área, ele cadastra o cliente, chegou no final ali da proposta que virou o lead, gerou alguma oferta, ele direciona o cliente pra nossa área logada, como se ele tivesse preenchido um lead form. Aí ele vê lá as etapas, ele segue com os upload por ali. Isso seria o PicPay, por exemplo. Outros não. Outros já espera, né, o análise da Creditos entrar em contato e tudo.

  
  

### **00:24:34**

  

**Chinnon Santos:** Ou eles envia manualmente, aí fala com o backoffice nosso aqui. O backoffice entra lá no portal no no MDO, né, e vai evoluindo a pessoa por ali. Então,

**Renan Santos:** Вот.

**Chinnon Santos:** tem várias várias formas dos parceiros eh se relacionar aqui com acreditos, mas no final eh Acredita sempre tá atendendo o cliente, né? Sempre é o cliente. Por isso aqui tem um uma nomenclatura meio incorreta que o pessoal fala é B2B, não é B to B toc. Acredita sempre atende o cliente final.

**Ronaldo Dias:** É porque pelo que a gente tem hoje de solução, o não vai ter comercial nesse primeiro momento. A gente deve devoluir para isso, mas agora agora agora não vai ter comercial. Então esse fluxo passando pelo comercial não daria pro curto prazo.

**Renan Santos:** Ja.

**Ronaldo Dias:** Eh, o cenário possível pra gente validar agora um lead de B2B seria esse que o próprio cliente, talvez o algo parecido com o PICP ali, né? Eles fazem o cadastro inicial, mas o cliente avança por conta própria na nossa esteira até a gente ter comercial aqui. Aí pode talvez voltar no modelo como ele ele acontecia em alguns casos. Então acho que isso é algo válido pra gente pensar aí na hora de soltar a feature, tá?

  
  

### **00:25:52**

  

**Ronaldo Dias:** Porque senão não não não vai funcionar,

**Renan Santos:** Boa. É, eu concordo.

**Ronaldo Dias:** porque não tem como fazer no backoffice.

**Renan Santos:** tem que ser o cliente que vem paraa experiência pra gente poder validar agora e por um bom tempo ali, tá? Bom tempo que eu falo durante o Q a gente ainda não vai ter atendimento comercial. A ideia é que nesse Q a gente entregue ali as features necessárias para ter o atendimento comercial, comunicação, tudo mais com o cliente, né? Eh, humana no caso, né? Eh, mas aí sendo desenvolvido nesse Q, vou chutar que o prazo seria final do Q, tá? Então, pelo menos a gente tem três meses aí que a gente não vai ter essa atuação comercial. O o os o parceiro que a gente tava pegando já era um desses exemplo, né, de experiência que a gente queria usar de exemplo lá no É porque ele indo para experiência resolve todos os problemas,

**Chinnon Santos:** Isso. O Pic Pay mesmo.

**Renan Santos:** tá? Porque se ele cai na área logada, eh, aliás, tem um problema de área logada daí, Léo, que acho que não vai dar tempo de falar agora aqui. Eh, mas ele caindo na área logada, chegando onde ele tem que chegar ali, uma experiência de alto, ele vai seguir para oferta.

  
  

### **00:26:52**

  

**Renan Santos:** ele vai conseguir fazer tudo que ele tem que fazer. Então resolve pra gente o o problema de legado que eu falo é que se for simplesmente jogar ele pro login e o login faz o usuário pro dashboard, o hoje o dashboard lá que a gente tem em web, ele não identifica o lead da esteira nova.

**Leonardo Cruz:** Mhm.

**Renan Santos:** Quando o usuário cair lá vai aparecer, não aparece aquele cardzinho de tipo, ah, continue sua oferta de alta aqui. Ele só pega quando seguiu na estter antiga,

**Leonardo Cruz:** Aha.

**Renan Santos:** então ele não vai ter o link direto. Então só um problema de experiência, tá? Se ele conseguir chegar na tela de validação, ele vai pra experiência nova. Só que ele não tem um link no dashboard que vá para essa experiência, tá? Eu ia sugerir, eu não sei como é que vocês fazem para jogar ele pro login, mas eu ia sugerir usar o refer que tem lá no login já para já direcionar direto, ao invés de pro dashboard, já direciona direto pra experiência de alto, que aquela tela autovalidação mesmo, a pode ser da externa que daí ela vai saber lidar se o lead vai pra nova ou não. É uma forma de melhorar um pouquinho experiência. Você já é assim, às vezes já é assim, já identifica o ABU, né?

  
  

### **00:27:50**

  

**Renan Santos:** Mas se ele for pro dashboard, tem esse probleminha de experiência só, tá?

**Chinnon Santos:** É, dá daria para saber, Léo, eh, sempre que for lead de auto equity, eh, auto refim, né, que lá que chama o producte,

**Leonardo Cruz:** Ja.

**Chinnon Santos:** mandar ele em vez de ir para dashp pra área da de autocot. daria para verificar, né, isso se todos os leads form hoje tá assim. Então acho que são três, né? É um mais antigo, um novo e o cross,

**Leonardo Cruz:** Ne.

**Chinnon Santos:** né?

**Renan Santos:** Ah, isso é uma boa, cara. Eh, por exemplo, se você mandar direto para essa aqui, ó,

**Leonardo Cruz:** Ja.

**Renan Santos:** que é a de autovalidação lá, ela vai sailizar, porque ele vai cair ali. Se ele não, ele provavelmente não tá autenticado porque ele tá vindo de fora, né? Ela já vai jogar pro login e com o link de volta para essa tela. Então, já é uma experiência melhor do que ele cair no login de forma crua ali que vai pro

**Leonardo Cruz:** Tá,

**Renan Santos:** dash.

**Leonardo Cruz:** isso é uma coisinha que a gente tem que então dar uma olhada com a com a agilidade,

**Renan Santos:** Mas é,

  
  

### **00:28:47**

  

**Leonardo Cruz:** né?

**Renan Santos:** é sugestão, tá? Tipo,

**Leonardo Cruz:** Não,

**Renan Santos:** a pessoa consegue chegar ali no na experiência de alta, mas é pior se ela for para o dashboard

**Leonardo Cruz:** boa.

**Renan Santos:** hoje.

**Leonardo Cruz:** É, e aí a dashboard é muito acessada, é uma das top cinco páginas assim mais acessada, aquela barra dashboard. Então, muita gente vai para lá possivelmente porque é o único lugar que ela consegue voltar sem preencher o leitad form, né, para para um lead que ela já criou, né?

**Renan Santos:** é que o LFM quando joga ela pro login, o Lform não sabe para onde direcionar de volta, não usa o record e o login sempre que não tem esse record comum algum outro caminho para seguir, ele vai jogar pro dashman. Então você é o mais é o mais comum ali.

**Leonardo Cruz:** Entendi. Boa. Eu ainda bem que gravou aqui. Eu já vou puxar essa

**Chinnon Santos:** É, mas é tranquilo de colocar.

**Leonardo Cruz:** conversa

**Chinnon Santos:** A gente tem lá verificação se ele é force for first account ou não para passar ele direto, né,

**Leonardo Cruz:** assim.

**Chinnon Santos:** sem login. É, e aí se ele não for,

**Leonardo Cruz:** Você

**Chinnon Santos:** que é onde a gente tá direcionando ele pro login, é só adicionar o referá.

  
  

### **00:29:53**

  

**Leonardo Cruz:** acha que a gente já mantém isso aí na nessa mesma iniciativa?

**Chinnon Santos:** Qu?

**Leonardo Cruz:** Acho que não, esse ajuste.

**Chinnon Santos:** Acho que sim.

**Leonardo Cruz:** Tá bom. Bele.

**Renan Santos:** É, tem a opção de ajustar dashboard também,

**Chinnon Santos:** Sim.

**Renan Santos:** tá? Mas eh como é um sisteminha que a gente não mexe com tanta frequência,

**Leonardo Cruz:** É,

**Renan Santos:** nem nem nem

**Leonardo Cruz:** é o o pai, a criança em pai, né? Ali ninguém tá mais

**Renan Santos:** sugo,

**Chinnon Santos:** E e para quem tá na esteira antiga, é um problema mandar para essa autovalidação ou não?

**Leonardo Cruz:** olhando.

**Chinnon Santos:** Porque teorica,

**Renan Santos:** não é a mesma.

**Chinnon Santos:** teoricamente a gente não diferenciaria quem tá na nova, né? Até então a gente não sabe, a gente mandaria todo.

**Renan Santos:** Hoje hoje não precisa é qualquer auto pode ir para essa tela.

**Chinnon Santos:** É, né? Beleza.

**Renan Santos:** Nessa tela que a gente verifica se ele é estea nova ou não e joga e daí se ele for nova já direciona para

**Chinnon Santos:** Ah,

**Renan Santos:** vota

**Chinnon Santos:** boa.

**Renan Santos:** certa.

**Chinnon Santos:** É isso, fechou. Aí eu vou, eu vou ser, vou pegar lá, eu vi lá teu link lá dos logs, vou eu não, né? Botar o cloud para trabalhar aqui agora. Fala, meu filho, descobre aí porque que não tá consumindo esses eventos. Eu criei dois lead aqui e nada. Já provavelmente é problema de consumer. Deu, rolou um um BO também aqui no Migration. A gente rodou em stage, depois desfez ela e aí uns reverteu as mudanças. Eu tentei colocar uma tratativa para migration aqui e pode ter quebrado lá o o pode lá e não atualizou. Mas é é tranquilo de

**Renan Santos:** Вот.

**Chinnon Santos:** resolver. Não sou não.

**Ronaldo Dias:** Ai,

**Chinnon Santos:** Então é isso aí.

**Ronaldo Dias:** então deve ser o acesso no bote. Você tem que trocar a figurinha com o

**Chinnon Santos:** É isso aí.

**Ronaldo Dias:** bote.

**Chinnon Santos:** Foi passado aí. R fechou. Valeu, pessoal.

**Leonardo Cruz:** Valeu, gente.

**Ronaldo Dias:** Valeu,

**Renan Santos:** Valeu,

**Ronaldo Dias:** galera.

**Chinnon Santos:** Ja.

**Ronaldo Dias:** Falou. M.

  
  

### **A transcrição foi encerrada após 00:31:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
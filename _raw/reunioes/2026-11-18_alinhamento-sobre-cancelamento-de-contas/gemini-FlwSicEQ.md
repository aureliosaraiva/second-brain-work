# **ð Observações**  

 nov. 18, 2026

## **Alinhamento sobre cancelamento de contas**

convidado [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Charley Oliveira](mailto:charley.oliveira@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Rafael Miranda De Lima](mailto:rafael.lima1@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Alinhamento sobre cancelamento de contas](https://calendar.google.com/calendar/event?eid=NzRocm1uMzQ0OGltYjNzZjl0dHNzcHYxMmMgY2hhcmxleS5vbGl2ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?usp=drive_web&tab=t.qtzr11gz6gt0) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1b8LCSL6aIYzCVWAPEbI-Bw0ykNMgwKLiVf4hLPHFMeg/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Revisão de cancelamento de contas debateu arquitetura de eventos e suspensão de acesso com exclusão de dados mantida.  
  
**Problema histórico de cancelamento**  
Cancelamento de contas persiste sem solução definitiva na infraestrutura atual. Grupo propõe verificar produtos ativos antes de desativar o acesso.  
  
**Arquitetura orientada a eventos**  
Uso de regras no BFF foi rejeitado para evitar riscos de bugs. Solução adotará serviço para disparar eventos via Kafka.  
  
**Reativação e requisitos web**  
Fluxo de reativação adaptará processo existente de recuperação de conta. Regras de negócio serão documentadas para validação futura.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação de fluxo na web** O grupo debateu a obrigatoriedade de ter o fluxo de exclusão/suspensão na web devido a exigências da Google, sem fechamento definitivo sobre a necessidade imediata.

  

## **Alinhada**

  - **Adoção de fluxo de suspensão de acesso** O grupo alinhou que a funcionalidade para cancelar conta no aplicativo seguirá o modelo de suspensão de acesso em vez de exclusão de dados.
  - **Uso de arquitetura orientada a eventos** O grupo decidiu que a verificação de produtos ativos e a invalidação de acesso serão orquestradas de forma orientada a eventos por meio do personal data privacy, evitando regras de negócio no BFF.
  - **Validação de regras de negócio** Ficou acordado que o Charley documentará as regras de negócio no Confluence para validação com os PMs das business units.

  
  

### **Próximas etapas**

  - \[Charley Oliveira\] Desenvolver suspensão de conta: Desenvolver funcionalidade de suspensão de conta no Personal Data Privacy e Authentication, implementando a lógica de negócio para verificar se o usuário possui produtos antes de disparar o evento de suspensão via Kafka.
  - \[Charley Oliveira\] Documentar regras de negócio: Criar uma página no Confluence documentando as regras de negócio para suspensão de conta e submeter para validação dos PMs ou especialistas das unidades de negócio.
  - \[Rafael Miranda De Lima\] Verificar exigências Google: Confirmar se a Google exige obrigatoriamente um fluxo de exclusão de conta na interface web caso exista fluxo de cadastro na mesma plataforma.
  - \[Renato Zannon, Charley Oliveira\] Revisão pareada: Realizar uma reunião de revisão pareada para validar a implementação da suspensão de conta assim que o desenvolvimento estiver sólido.

  
  

### **Detalhes**

**Problema histórico de cancelamento de contas no aplicativo Creditas**: Marcela Mele Lucato Siffert aponta que o cancelamento de contas é um problema persistente na Creditas, tratado por meio de um formulário do DPO e da equipe de Lig sem uma solução definitiva de infraestrutura. Charley Oliveira menciona que existe uma API de suspensão de conta (\`alf\`), mas Aurélio alertou sobre a ausência de uma camada de segurança para proteger usuários que possuem produtos ativos. Charley Oliveira propõe criar uma lógica inicial no BFF para verificar a existência de produtos antes de desativar o acesso ([00:02:00](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.8v0y1lg4j1q6)).

-----

**Crítica ao uso do BFF e adoção de arquitetura orientada a eventos**: Renato Zannon concorda com o uso do serviço Personal Data Privacy (PDP), mas discorda do uso da API de autenticação (\`alf\`) por ser destinada ao acesso administrativo e rejeita inserir regras de negócio no BFF para evitar riscos de bugs ([00:04:04](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.nhuvu9ke935r)) ([00:09:24](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.31dvnaa1k1t7)). Renato Zannon sugere adotar o modelo do Personal Data Privacy utilizado na remoção de dados, no qual o serviço executa regras e dispara um evento via Kafka que é escutado por aplicações como autenticação e comunicação ([00:05:04](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.6hy69h9zhjr9)) ([00:10:19](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.hbudtel58ast)).

-----

**Escopo de restrição de acesso e exclusão de dados**: O grupo define que o fluxo consiste estritamente na suspensão do acesso do usuário (bloqueando o login) e não na exclusão real dos dados, atendendo às solicitações do time de DPO ([00:06:16](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.d43fgd2bcmom)) ([00:19:01](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.jnr2dbvs9tvx)). Rafael Miranda De Lima e Charley Oliveira confirmam que a exclusão real dos dados continuará seguindo o fluxo padrão estabelecido pela LGPD ([00:20:55](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.ftlm6y9vx63d)).

-----

**Gerenciamento de preferências de comunicação e opt-out**: Charley Oliveira e Renato Zannon discutem que, paralelamente à suspensão de conta, as comunicações de marketing devem ser desabilitadas por meio da aplicação de consentimentos (\`consents\`), enquanto as notificações transacionais permanecem ativas para usuários que possuem produtos ([00:07:27](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.b768r4tesxnj)) ([00:15:12](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.9grvcbw8xfrl)). Marcela Mele Lucato Siffert ressalta que as solicitações de opt-out e de cancelamento de acesso devem funcionar de forma separada para maior flexibilidade na experiência ([00:08:24](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.swwcvcr6bhxx)).

-----

**Fluxo de reativação de contas e requisitos da plataforma web**: Rafael Miranda De Lima questiona sobre o fluxo de reativação para contas suspensas, ao que Renato Zannon sugere adaptar o processo existente de recuperação de conta, mantendo os dados anteriores vinculados ([00:20:01](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.20oyux1l2xo5)). Rafael Miranda De Lima também aponta que a Google exige fluxos de exclusão e gerenciamento na web, motivando uma verificação sobre a aplicabilidade desse requisito na plataforma web da empresa ([00:20:55](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.ftlm6y9vx63d)).

-----

**Alinhamento de implementação e validação de regras de negócio**: Devido à ausência de um membro da equipe em licença paternidade, Renato Zannon propõe realizar revisões pareadas com Charley Oliveira para concluir a implementação ([00:23:11](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.ys9jt2944gz8)). Charley Oliveira planeja documentar as regras de negócio no Confluence e solicitar a validação dos gerentes de produto das unidades de negócio para assegurar a precisão das verificações de produtos ([00:24:10](https://docs.google.com/document/d/1VYgmLEGRntxC922SKjCtu2nkPujcAN51zTYFlwSicEQ/edit?ouid=108913238464406425154#heading=h.d2krvi4dvg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=YdO3dkJc4LelZIOEjZruDxIOOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 18, 2026

## **Alinhamento sobre cancelamento de contas - Transcrição**

### **00:00:00**

  

**Marcela Mele Lucato Siffert:** queria dar dois passos atrás só pra gente estar totalmente na mesma página. Eu até chamei o Aurélio, mas ele tá de férias, né? Eu não lembrava disso. Eh, então, Zanon, esse papo a gente já tá tendo há muito tempo, tá? Nem sei, assim, eu cheguei no app faz pouco tempo, né? Mas eu entendi que esse assunto já tá rondando a milênios e nenhuma área da Creditas tá conseguindo agarrar para resolver. O problema é cancelar conta, tá? que hoje fica lá no formulário do DPO, o pessoal de Lig não tem que lidar com isso e tudo mais. E aí a gente tá começando a entender o por que ninguém tá conseguindo resolver, porque tá faltando um pouco de infra ou não, talvez tenha infra, só que não está tão óbvia como usá-la, tá? Aí eu encontrei, né, encontramos o Aurélio lá no Imperson e aí eu trouxe a situação para ele e eu falei: "Aurélio, eu sabemos que tem uma API que é a final, né, que é aquela que de fato tira o login da pessoa. Eh, não me lembro os nomes, tá?

  
  

### **00:01:04**

  

**Marcela Mele Lucato Siffert:** Desculpem se vocês souberem. Sério Charley, você lembra o nome dessa que é manual?

**Charley Oliveira:** É o alf de suspender a conta do usuário para não, ele não cancela, ele desativa ali, né? Tipo, marca para não logar.

**Marcela Mele Lucato Siffert:** Isso. Esse daí foi o meu ponto, Aurélio, vamos usar esse. Aí ele explicou, olha só, eh, vocês não podem usar isso porque não existe nenhuma camada de segurança que proteja eh o usuário que tem um produto, né? Ele não faz nenhuma verificação, ele simplesmente vai lá e desloga, sendo que a gente não pode fazer isso para usuários que t produto, porque senão a gente vai estar dando um tiro no nosso próprio pé. Falei: "Calma, amigo, a gente vai fazer essa camada de segurança, que era uma proposta que o Charley tinha internamente. Só que a Aurélio falou: "Não, a gente tem que fazer isso de forma sistêmica, não, né? de forma que todo o resto da empresa faz, que daí é usar, aí me lembra o nome também da API,

  
  

### **00:02:00**

  

**Charley Oliveira:** PDP PDP é o personal data PR privacy, um negócio assim.

**Renato Zannon:** Sì.

**Marcela Mele Lucato Siffert:** só que aí entra o ponto do Charley nesse nesse nesse nessa vou chamar de API, não sei se é API exatamente,

**Charley Oliveira:** Uhum.

**Marcela Mele Lucato Siffert:** uma API mesmo, né? Uma API interna. Acho que só duas pessoas aprovam, você e e o Aurélio. E aí assim, aí você pode explicar agora, Charley,

**Renato Zannon:** อ

**Marcela Mele Lucato Siffert:** como é que você fez toda a arquitetura, porque foi a forma que encontramos depois de muito pesquisar e foi o próprio Aurélio que indicou, tá? A, então a ideia é fazer essa essa chamada para entender se a pessoa tem ou não tem um produto e depois usar aquele aquele off, né, para de fato deslogar a pessoa.

**Charley Oliveira:** Isso aí. O que que eu fiz lá, tá? Eu tentei seguir a mesma abordagem que que o pessoal de p\*\*\*, eu esqueci o a área da do pessoal ali que faz essa análise quando recebe o pedido.

  
  

### **00:03:02**

  

**Charley Oliveira:** Eh, LGPD, se eu não me engano, algo do tipo,

**Renato Zannon:** Perdid

**Charley Oliveira:** privacidade. É. Aí o que que eles fazem hoje, tá? Eles pegam a a o chamado, pega o usuário, vai lá no backoffice, verifica se tem algum produto naquela área ali do backoffice e fazem alguma coisa ou não, tipo, colocam numa planilha que eles têm lá em Excel ou não para Brace parar de mandar comunicado, mas eles de fato não cancelam a conta, né? Eles não fazem nada, tipo, de cancelar conta. Eh, e aí o que eu pensei foi o seguinte: vou tentar entender a lógica lá do backoffice para ver como eles sabem se tem produto ou não. E e vou trazer pro BFF e vou montar uma quer ali para pro app consultar aí nessa que que o Aura ali falou, não tem que desenvolver lá no PDP. Aí eu tentei pegar essa loja e que jogar para lá. Foi meio que essa a pegada que eu pensei, tipo, fazer um end point para saber se a pessoa tem produto ou não para depois tomar de fato uma decisão.

  
  

### **00:04:04**

  

**Charley Oliveira:** Só acha esquisito utilizar o a page alf porque ele tá no barra trouble shooting, né, que é para consultor, mas eu não sei como é que seguir depois disso.

**Renato Zannon:** Boa. Eh, eu eu concordo com a com o direcional de usar o person para isso, tá? Para mim faz sentido. Eh,

**Charley Oliveira:** M.

**Renato Zannon:** o que eu não usaria sapoo autentication, porque de fato ela é pensada para um acesso administrativo ali, assim, a aplicação, o person você não vai conseguir nem chamar essa pay, tá? eh, não vai dar. E então assim, o que eu acho que a gente pode seguir aqui é usar o exemplo que a gente já tem para remoção de dados, que também está no personal da privacy, tá? Então, explicando, a gente tem dois fluxos, quer dizer, tem um fluxo hoje, né, que é o fluxo de remoção de dados do titular. Quando a pessoa vem solicita que eu quero que acreditas delete meus dados e e o time de privacidade faz análise, etc.,

**Charley Oliveira:** Угу.

**Renato Zannon:** eles usam uma interfaceinha lá no retol.

  
  

### **00:05:04**

  

**Renato Zannon:** para chamar o personal privacy. Personal privacy roda a as regras que ele tem. Se a pessoa tá no cenário que ela pode ser removida, ele lança um evento no CAFCA e várias aplicações escutam esse evento e fazem a remoção local, tá? Eh, para esse cenário, eu imaginaria algo muito parecido,

**Charley Oliveira:** Угу.

**Renato Zannon:** tá? eh ao invés de ter o person orquestrando várias aplicações e aí você vai ter eventualmente problemas de performance com isso, eh vai ter erro de timeouts, enfim, eh você vai precisar ter algum tipo de retryve, fica complexo fazer dessa forma. Eh, me parece que essa abordagem de eventos ela atende melhor, tá?

**Charley Oliveira:** Eu

**Renato Zannon:** Porque aí você vai ter várias aplicações que vão ter que reagir a isso. Tem um authentication que tem que fazer essa desabilitação da conta do lado de communication. Communication/quisition, né? a gente tem todo o processo lá de eh consentimento que a gente vai ter que marcar aquela aqueles contatos como não podemos nos comunicar mais com eles e e você ter que orquestrar isso a partir do persono.

  
  

### **00:06:16**

  

**Renato Zannon:** Угу.

**Charley Oliveira:** tava, eu tava pensando Tipo, no simples aqui, tá? Tipo, não de fato eh deletar a conta do usuário, cancelar e sim travar ele de logar na aplicação, que aí já meio que resolveri suspender a conta dele, entendeu?

**Marcela Mele Lucato Siffert:** Eh, aí assim, ponto bem importante, o pessoal ali do do DPO me procurou mais de uma vez muito preocupado da gente não invadir justamente essa tarefa. Então assim, só para entender, a gente usaria essa aplicação, mas a gente não iria excluir os dados. A gente iria de alguma forma aproveitar essa aplicação, mas só suspender o acesso, certo? teria que talvez criar alguma coisa nova ali.

**Charley Oliveira:** Isso.

**Renato Zannon:** Perfeito. É,

**Charley Oliveira:** O P.

**Renato Zannon:** eu eu mencionei esse fluxo porque eu acho que tecnicamente falando,

**Charley Oliveira:** Uhum.

**Renato Zannon:** em analogia e essa esse mesmo fluxo faz sentido, porque agora a gente tá falando de suspender a conta do lado do authentication. Daqui a 30 segundos a gente vai falar que a gente não quer mais enviar e-mail para essa pessoa,

  
  

### **00:07:27**

  

**Marcela Mele Lucato Siffert:** A gente já passou por isso também, tá?

**Renato Zannon:** tá?

**Marcela Mele Lucato Siffert:** É bom não,

**Renato Zannon:** E e tá decido que a gente não vai fazer isso, a gente não vai deixar de enviar.

**Marcela Mele Lucato Siffert:** a gente vai fazer ambos, só que não tá nesse aí, tá em outra aplicação,

**Charley Oliveira:** Perí.

**Marcela Mele Lucato Siffert:** pelo que eu entendi, né, Charle?

**Charley Oliveira:** Sim, o PDP ele só iria servir pra gente para saber se tem produto ou não. Aí a o Opt, eu tava pensando em fazer tipo lá no no nosso BFF mesmo, que lá a gente tem o controle de falar com a conscients e aí as pessoas que vão vão bater na conscience para consultar se pode ou não eh como ter eh ter contato com aquela pessoa.

**Renato Zannon:** Ah.

**Charley Oliveira:** E e aí a conscience ela só vai desabilitar eh opties de não não é de

**Marcela Mele Lucato Siffert:** transacional, desculpa. relacional.

**Charley Oliveira:** marketing.

**Marcela Mele Lucato Siffert:** É,

**Charley Oliveira:** Isso a gente não vai desabilitar transacional, então a gente vai continuar mandando eh notificação pra pessoa se ele tiver se tiver algum produto.

  
  

### **00:08:24**

  

**Charley Oliveira:** Mas tipo, no suspender ele não deveria cair nesse caso, porque o PDP iria falar: "Olha só, ele não tem, então eu iria desabilitar as comunicações de marketing para ele."

**Marcela Mele Lucato Siffert:** e mais do que isso também, Zanon, daí também daqui a pouco o Rafa pode até te mostrar a experiência que ele criou. Eh, a ideia é fazer isso apartado mesmo, porque é, tipo, a pessoa pode dar o optout ponto, não seguir para deslogar a conta. A pessoa pode pedir o optut e depois pedir para deslogar a conta ou ela pode só pedir para deslogar a conta. Então, deixar isso separado mesmo, entendeu?

**Renato Zannon:** Entendi.

**Marcela Mele Lucato Siffert:** E aí do jeito que o Charley construiu, construindo, construiu em cima da Conents, ainda vai de linha com que o pessoal de acquisition tá construindo, que é fazer o customer e a meu Deus, me fugiu o nome da nova.

**Charley Oliveira:** Braz.

**Marcela Mele Lucato Siffert:** Obrigada. E a BraZ escutando a Conens, então aí fecha esse escopo bonitinho, sem deixar por ponta solta.

  
  

### **00:09:24**

  

**Renato Zannon:** Boa. Eu eu tem uma coisa que eu sou estranho, mas não necessariamente é blocker, tá? eh,

**Charley Oliveira:** M.

**Renato Zannon:** que é a gente ter o BFF orquestrando isso. Eh, então, porque pelo que você pela forma que você descreveu, Charley, por exemplo, se eu tiro um IF lá no BFF, de repente eu posso desabilitar uma conta que tem produto.

**Charley Oliveira:** É, exato. Tem esse esse porém. É porque o app ele não deveria falar com com nenhuma API, ele deveria falar com um gatorway, né, vamos dizer assim, que a gente chama de BPF.

**Renato Zannon:** Sim, sim, sim, sim. Não,

**Charley Oliveira:** Mas aí de fato,

**Renato Zannon:** mas mesmo assim é o BFF não é o lugar que a gente coloca esse tipo de regra de negócio, sabe?

**Charley Oliveira:** Aham.

**Renato Zannon:** Não posso desabilitar uma pessoa que tem produto ativo.

**Charley Oliveira:** Faz sentido.

**Renato Zannon:** Isso não é um algo que se coloca num BFF. BFF é mais para facilitar integrações, etc. É uma camada mais técnica, né?

**Charley Oliveira:** Uhum.

**Renato Zannon:** Eh, então aí isso meou estranho, tá?

  
  

### **00:10:19**

  

**Renato Zannon:** Eh, porque aí a gente tem margem para acabar introduzindo o bug ali depois.

**Charley Oliveira:** É, faz sentido. M.

**Renato Zannon:** E aí, por isso que eu pensaria em centralizar a regra no personal data privacy, que é assim, a regra já tá lá. E aí, por isso que eu mencionei a analogia com o caso da remoção,

**Charley Oliveira:** Угуm.

**Renato Zannon:** que é quando essa checagem passa, no caso da remoção, o person dispara um evento que aí as aplicações reagem, entende? E aí não tem como eu disparar esse evento sem a regra, o negócio fica, fica junto e fica numa camada de domínio, né? Então acho que é mais um detalhe da implementação daí, porque aí a gente pode, se a gente tiver esse mesmo modelo de evento, aí você faz a conex escutar esse evento e reagir autentication. E se amanhã tiver um terceiro quarto domínio que precisa fazer algo quando isso acontece, é só escutar esse evento e reagir também.

**Marcela Mele Lucato Siffert:** Esse, desculpa, gente, só do BFF é a construção que você fez pro paraa comunicação, né?

**Charley Oliveira:** É o BFF.

  
  

### **00:11:27**

  

**Renato Zannon:** อ

**Charley Oliveira:** F é o é o ponto central que o fala com todas as nossas apas que ele

**Marcela Mele Lucato Siffert:** Hum.

**Charley Oliveira:** acreditas.

**Marcela Mele Lucato Siffert:** É, na verdade, app normalmente é assim mesmo, né?

**Charley Oliveira:** Sim, sim. Mas o que o Zanon levantou é que não deveria ter regra de negócio lá. Tipo qualquer outra pessoa que quisesse desabilitar em algum outro ponto da aplicação,

**Marcela Mele Lucato Siffert:** Uhum.

**Charley Oliveira:** tipo, não deveria bater no nosso BFF para tomar essa decisão e sim no serviço

**Renato Zannon:** É,

**Marcela Mele Lucato Siffert:** vai sentir no próprio.

**Renato Zannon:** é,

**Charley Oliveira:** central.

**Renato Zannon:** se se amanhã a gente quer colocar um, um uma funcionalidade de desabilitar na web,

**Marcela Mele Lucato Siffert:** Uhum.

**Renato Zannon:** eu não vou depender do DFF do apps

**Charley Oliveira:** Isso.

**Marcela Mele Lucato Siffert:** Tá. Ô, ô, Zanon, e aí a ideia que você tá falando da outra parte, né, do de fato cancelar conta é isso. Não iria sair o BFF só chamaria, não sei se é serviço,

  
  

### **00:12:15**

  

**Charley Oliveira:** Mas o

**Marcela Mele Lucato Siffert:** enfim, mas é o mesmo que já existe hoje pro excluir.

**Renato Zannon:** É, é o mesmo serviço, só que é uma funcionalidade,

**Marcela Mele Lucato Siffert:** Só que aí o Charlei teria que construir isso,

**Renato Zannon:** é uma funcionalidade diferente dentro do mesmo serviço, só deixando claro.

**Marcela Mele Lucato Siffert:** mas vai ter que construir esse serviço, essa funcionalidade diferente dentro desse serviço. Não tá pronto ali, tá?

**Renato Zannon:** É, tá parcialmente por conta o que o Charley já comentou dessa parte da checagem das regras.

**Marcela Mele Lucato Siffert:** Uhum.

**Charley Oliveira:** só para eu entender aqui, Zanão. Então eu teria que construir lá no em Alf um uma parte para eu conseguir chegar no no suspender e do personal data privacy eu iria bater em Alf.

**Renato Zannon:** É do personal de Pri. Você você dispara um evento que o Alfa escuta.

**Charley Oliveira:** Tá. Eu disse para um evento que Alfa escuta, tá?

**Marcela Mele Lucato Siffert:** É porque esse serviço não tá em alf, né? ou tá,

**Renato Zannon:** São coisas diferentes.

  
  

### **00:13:12**

  

**Renato Zannon:** É para ser um serviço.

**Marcela Mele Lucato Siffert:** são coisas diferentes. Isso que eu tinha entendido.

**Renato Zannon:** Autation é outro.

**Marcela Mele Lucato Siffert:** É isso que eu tinha entendido. É que você vai fazer o alfa escutar esse microsserviço a partir da chamada da DPP da PP.

**Charley Oliveira:** PDP. PDP. Tá. Deixa eu,

**Marcela Mele Lucato Siffert:** Para mim faz sentido.

**Renato Zannon:** É,

**Charley Oliveira:** deixa eu pensar.

**Renato Zannon:** é isso que já acontece no caso do do exclusão de dados, tá? É, é exatamente desse jeito. O authentication e vários outros serviços escutam um evento que o person publica.

**Marcela Mele Lucato Siffert:** É, você já vai olhar isso, né, Charley? Porque aí você vai colocar dentro dos mesmos moldes,

**Charley Oliveira:** É,

**Marcela Mele Lucato Siffert:** né?

**Charley Oliveira:** eh, eu tô pensando se se não sou estranho o personal data privacy controlar o cancelamento de conta, por exemplo. É porque é lá em account que eu vou suspender, mas eu tenho que falar tipo, não vai ser mais um contracts bar traço status, vai ser um suspender conta lá dentro do PDP,

  
  

### **00:14:08**

  

**Renato Zannon:** Isso.

**Charley Oliveira:** porque lá que teria regra,

**Renato Zannon:** Exato.

**Charley Oliveira:** tá?

**Renato Zannon:** Eh, a lógica, no caso do remoção de dados, como é que funciona, né? Eu tenho um end point lá de eh acho que é da exclusions,

**Charley Oliveira:** Угуm.

**Renato Zannon:** personal da exclusions, alguma coisa. alguma coisa nessa linha, eh, que você envia, ele roda as regras. Se as regras são aprovadas, aí ele publica o evento. Esse evento é um evento do tipo, cara, person delion request, sabe? E aí todos os serviços têm a responsabilidade de escutar esse pedido de remoção de dados que foi aprovado e aí eles têm que reagir. Modo de, enfim, orientado a eventos,

**Charley Oliveira:** Sim,

**Renato Zannon:** né?

**Charley Oliveira:** sim. Tá. E depois eu tenho que ir lá em em Alf para implementar alguma coisa, escutando esse evento para suspender a conta.

**Renato Zannon:** Isso aí é só se basear no que já tem pro pro assim, é cara, é uma classe nova lá que vai escutar o evento,

**Charley Oliveira:** Uhum.

**Renato Zannon:** dá para se basear no que tem.

  
  

### **00:15:12**

  

**Renato Zannon:** Eh, e aí por baixo dos planos, na execução, dá para se basear no que já tem pro turbooing, porque a mecânica é a mesma.

**Charley Oliveira:** Uhum. Sim.

**Renato Zannon:** Eh, aí é só, enfim, dá para reusar os serviços e tal. Isso dá para eh eh juntar as duas coisas ali, entendeu?

**Charley Oliveira:** Tá. Eu beleza, eu consigo fazer.

**Renato Zannon:** Pô, qualquer dúvida mais mais de de baixo nível ali você me pinga que a gente vê junto.

**Charley Oliveira:** Não, tranquilo, eu consigo. Eh, mas o ponto aqui é tipo, a gente vai ter abrir um end point, então, para ele suspender o acesso, onde ele vai emitir um evento e e a gente vai lá em Alf, constrói esse e essa escuta desse evento e faz a suspensão. Ele não vai fazer nada além disso, né? Tipo anonimizar dado nem nada disso, né?

**Renato Zannon:** Não,

**Charley Oliveira:** É só uma suspensão,

**Renato Zannon:** não.

**Charley Oliveira:** tá? Beleza?

**Renato Zannon:** Exato. É só uma suspensão. E aí do lado de consenso eu faria o mesmo.

  
  

### **00:16:08**

  

**Renato Zannon:** ele escutar esse evento também.

**Charley Oliveira:** para fazer o opt.

**Renato Zannon:** Exato.

**Charley Oliveira:** Tá, tá,

**Marcela Mele Lucato Siffert:** Oh.

**Charley Oliveira:** eu tenho que pensar porque que eu não sei o que que ele precisa para fazer um opt out lá,

**Renato Zannon:** Pô,

**Charley Oliveira:** mas se precisar mandar no evento.

**Renato Zannon:** é, e assim, esse evento ele pode levar o payload que for necessário.

**Charley Oliveira:** Isso. Uhum.

**Renato Zannon:** Então, eh, é até importante assim como a gente constrói esse evento,

**Charley Oliveira:** Угу.

**Renato Zannon:** quais atributos ele tem, eh, porque aí você pode colocar ali, por exemplo, você mencionou, ah, esse a gente tá falando aqui de um pedido de suspensão de compra, certo? Como modelar desse jeito. Eh, esse pedido de suspensão de conta tá dizendo que a pessoa quer fazer offtut de comunicação, sim ou não? Eh, isso quer dizer que ele tá pedindo um logout de conta, sim ou não? Sabe aí?

**Charley Oliveira:** Угу.

**Renato Zannon:** Eh, eu pensaria desse jeito, a não ser que no caso do consentimento a gente esteja pensando isso desacoplado, totalmente da questão do da pessoa ter um produto ou não.

  
  

### **00:17:08**

  

**Charley Oliveira:** É, então, eh, é desacoplado porque ele só vai funcionar para quem não tem produto, então é desacoplado, de fato.

**Renato Zannon:** Fis dizendo o seguinte sentido: se eu tenho um produto, eu não posso suspender minha conta, mas eu posso fazer um optout de comunicação.

**Charley Oliveira:** Se você não tem um produto, você pode suspender a sua conta,

**Renato Zannon:** Não, imagina que eu não quero suspender minha conta, eu só quero fazer oput de comunicação.

**Charley Oliveira:** você consegue fazer pelo app, mas aí, tipo, eu acho que não era o PDP que vai controlar isso.

**Renato Zannon:** Perfeito.

**Charley Oliveira:** É outra funcionalidade.

**Renato Zannon:** É, é aí que, é aí que eu queria entender,

**Charley Oliveira:** Aham.

**Renato Zannon:** porque talvez essa última sugestão que eu dei, então esteja errada, não é verdade?

**Charley Oliveira:** Entendi.

**Renato Zannon:** Porque aí não contraria isso e o PDP, a gente pode fazer isso pelo BFF, por exemplo, tá?

**Charley Oliveira:** Uhum. É, aí a gente tem que ver a experiência, Rafa, tipo, se vai ter uma opção,

**Renato Zannon:** Tá

**Charley Oliveira:** né? Quero também fazer o optout, né, além da suspensão.

  
  

### **00:18:02**

  

**Charley Oliveira:** Aí sim, tipo, faria sentido mandar essa informação no payload do evento.

**Renato Zannon:** isso se é algo que tá junto ou não.

**Charley Oliveira:** Uhum.

**Rafael Miranda De Lima:** Boa. Eu ia perguntar se a gente vai suspender. Existe alguma função para reativar essa conta depois? Porque eu imagino que se a pessoa quer excluir é mais fácil, porque depois ela vai ali na tela de login, vai criar uma conta nova e boa. Agora, se o acesso tá suspenso, eu imagino que precisa ter um fluxo de reativação lá no login, né? Vocês têm algo para isso?

**Marcela Mele Lucato Siffert:** Não é só criar um login novo como se ele fosse uma pessoa nova. Não,

**Charley Oliveira:** Não, porque ele vai, ele a gente não deleta o registro, né? Quando ele for bater lá no em alfa, ele vai falar que já existe a conta.

**Marcela Mele Lucato Siffert:** esquerdo

**Renato Zannon:** É, isso foi uma discussão que a gente teve algumas vezes também, que é eu não poderia só remover o dado da conta, né?

  
  

### **00:19:01**

  

**Renato Zannon:** Por exemplo,

**Charley Oliveira:** Mhm.

**Renato Zannon:** tecnicamente seria possível ir lá, p\*\*\*, deleto, né?

**Charley Oliveira:** M.

**Renato Zannon:** ou revogo essa conta aqui de acesso e aí deixo todo o resto igual, personal igual, etc. Só que aí no momento que eu vii criar uma nova account, essa count vai ter acesso nos dados que estavam imputados antes. E aí é esquisito,

**Charley Oliveira:** A dois CPF,

**Renato Zannon:** né?

**Charley Oliveira:** né? Sim.

**Renato Zannon:** É muito esquisito. Fora que tecnicamente você vai ter duas accounts, pelo menos você per, enfim.

**Charley Oliveira:** Uhum.

**Renato Zannon:** Eh, então assim, a premissa do que a gente tava conversando e era até assim uma meio que uma bola quadrada que até onde eu acompanhei a gente não conseguiu arredondar, que é a gente chama de eh de suspensão, mas não tem um de suspender. Tecnicamente até seria possível, só que aí a gente deixaria claro que a gente não removeu os dados do do usuário.

**Marcela Mele Lucato Siffert:** É isso. Pessoal de DPO também pediu para eu deixar claro, mas aí como é que entra no fluxo de reativar?

  
  

### **00:20:01**

  

**Marcela Mele Lucato Siffert:** Vai ter que ter uma identificação do SCF,

**Charley Oliveira:** Угуm.

**Marcela Mele Lucato Siffert:** sei lá. Vai ter que bater em alguma PI para entender se já tinha e se tiver reativar.

**Renato Zannon:** É, aí a gente entra e assim do jeito que tá desenhado, para mim faria sentido a gente jogar a pessoa para fluxo de recuperação de conta.

**Marcela Mele Lucato Siffert:** Ah, isso já existe.

**Charley Oliveira:** M.

**Renato Zannon:** Isso, exato. Teria que talvez ajustar ele pro caso dessa conta que tá suspensa, a gente desuspender ela eh no caso de uma recuperação de

**Charley Oliveira:** Uhum.

**Renato Zannon:** conta. Só que aí de novo a pessoa vai acessar e vão ter os dados que ela tinha imputado antes. Eu não sei quanto que isso viola ali a a questão da lógica.

**Charley Oliveira:** Boa. Mas eu acho que tudo bem que a gente tá vendendo como suspender mesmo e não cancelar. É tipo um pausar,

**Rafael Miranda De Lima:** Sim.

**Charley Oliveira:** né?

**Rafael Miranda De Lima:** Eh, o o suspender a gente não tem nenhum problema.

  
  

### **00:20:55**

  

**Rafael Miranda De Lima:** Inclusive a loja nem obriga isso. Eh, o que el o que ela obriga é o excluir de fato, né? E esse vai continuar sendo o fluxo ali do LGPD, pelo que eu tô entendendo, né?

**Charley Oliveira:** Sim.

**Rafael Miranda De Lima:** Tá beleza. Mais um ponto. Eh, a Google, eh,

**Marcela Mele Lucato Siffert:** Mais uma coisa.

**Rafael Miranda De Lima:** ela obriga a ter esse fluxo na web também e a gente só tá pensando na experiência nativa, né? Eh, a gente tem uma possibilidade de fazer isso na web também, porque hoje o fluxo ali do app é uma experiência web, né? Então ele funciona tanto no computador quanto no celular. E a Google especificamente, eu acho que ela obriga a ter o fluxo na web. Yeah.

**Charley Oliveira:** Ixe, não tava no meu plano isso.

**Renato Zannon:** Curioso. né? Achei eh achei curioso também esse ponto da Google,

**Rafael Miranda De Lima:** Eu

**Renato Zannon:** porque sei lá qual que é a relação do nosso app,

  
  

### **00:22:03**

  

**Rafael Miranda De Lima:** acho que ela diz, se existe um fluxo de cadastro na web, é obrigatório ter um fluxo de exclusão também. E no nosso caso, a gente tem um leador, né? Eu não sei se se enquadro como um cadastro. Eh,

**Renato Zannon:** acho que é difícil não se enquadrar. a pessoa cria uma conta que ela pode usar no app depois, inclusive, né?

**Charley Oliveira:** É, eles nunca reclamaram sobre isso, tá?

**Rafael Miranda De Lima:** Eu

**Charley Oliveira:** Nunca fomos negado por esse motivo.

**Renato Zannon:** Eh, para mim parece esquisito a gente ter ou não ter algo na web e influenciar a análise do app?

**Charley Oliveira:** Uhum.

**Rafael Miranda De Lima:** vou confirmar essa essa informação porque faz tempo que eu já postei ela ali no canal, mas eu tinha quase certeza que era isso. Mas se não tiver também um problema pra gente.

**Renato Zannon:** É, não é porque é estranho que não é verdade, né?

**Charley Oliveira:** Sì.

**Marcela Mele Lucato Siffert:** Na verdade, é exatamente aí que é verdade. Eh, Zanon, e essas aplicações aí que o Charley vai mexer, são essas que só vocês aprovam?

  
  

### **00:23:11**

  

**Renato Zannon:** Atualmente temos um time de uma pessoa responsável pelas aplicações e essa pessoa está de licença paternidade. Então sim.

**Charley Oliveira:** Kip.

**Marcela Mele Lucato Siffert:** Aí e aí

**Charley Oliveira:** Ok.

**Renato Zannon:** Oi, Eh,

**Charley Oliveira:** Ja.

**Renato Zannon:** vai ser com a gente mesmo.

**Marcela Mele Lucato Siffert:** tá

**Renato Zannon:** Eh, infelizmente acaba estendendo o tempo de Cor mesmo, não tem muita alternativa.

**Charley Oliveira:** Угуm.

**Marcela Mele Lucato Siffert:** eh, bom, mas aí fica da gente te chamar mesmo,

**Renato Zannon:** Sim,

**Marcela Mele Lucato Siffert:** tipo dar um toque e tal.

**Renato Zannon:** sim. É, se for o caso, a gente pode assim fazer um eh mais para frente. Essa semana tá impossível, tá? Mas a partir do momento que a gente tiver mais eh mais sólido ali com a implementação e tal, cara, às vezes eu Charleyi, a gente marca, sei lá, uma hora e a gente faz um review pareado e e fecha tudo de uma vez, sabe?

**Marcela Mele Lucato Siffert:** Ótimo.

**Charley Oliveira:** Угу.

**Renato Zannon:** Acho que é mais fácil do que no assíncro, até porque se tiver algum ajuste a gente já discute na hora.

  
  

### **00:24:10**

  

**Charley Oliveira:** Tá.

**Marcela Mele Lucato Siffert:** Isso é bom.

**Charley Oliveira:** Acho que foi

**Marcela Mele Lucato Siffert:** que a galera tá com expectativa que ficasse pronto logo. Daí como a gente refez algumas uns caminhos aqui, mas eu alinho com eles, não tem problema nenhum.

**Charley Oliveira:** tá. Eh, eu eu só não sei se são as regras corretas, tá, do dos produtos ali, se porque eu não eu não nunca trabalhei assim dentro das bu benefício e tal, sempre trabalhei mais como plataforma. Então, eu não sei o que que eles consideram, o que é um cliente dentro da plataforma.

**Renato Zannon:** Eu

**Charley Oliveira:** Eu até marquei os times lá, mas ninguém respondeu nada. Aí eu não sei se a gente marca um canal e pede pro pessoal revisar, né? Cada um revisa sua regra no seu contexto, só para dar um OK.

**Renato Zannon:** acho que esse é o tipo de coisa que não consco. eh pensar eh eu acho que não não precisa necessariamente ser uma um review de código. Isso aqui eu acho que você tá em dúvida em regra de negócio.

  
  

### **00:25:18**

  

**Charley Oliveira:** Isso de negócio.

**Renato Zannon:** Eh, e aí a implementação, enfim, tem mais detalhe, pode ser o campo X ou o end point Y, mas no fim é sobre regra de negócio.

**Charley Oliveira:** Uhum. Угуm.

**Renato Zannon:** Talvez sugestão aqui, pega o que tá implementado, fala: "Claudinho, gera uma página do Confluência aí para mim". com base nisso. Eh, e vamos pedir o OK do das pessoas, eh, enfim, specs das BIUS ou ou PMs mesmo das Bius para validar se a gente tá checando da forma correta, se é isso se faz sentido.

**Charley Oliveira:** Show. Perfeito. Era mais esse meu receio, mas de de resto lá já tem implementação de evento, né? Disparar. Então é bem tranquilo. É só só utilizar, né?

**Renato Zannon:** Isso, isso é a única coisa é para usar os eventos você vai ter que já teve contato com o evento cáfica.

**Charley Oliveira:** Já já.

**Renato Zannon:** Ah, então você manja lá o arquivo,

**Charley Oliveira:** Sim,

**Renato Zannon:** o repositório de events, aquela parada toda.

**Charley Oliveira:** sim.

**Renato Zannon:** Ah, então beleza. É a mesma mecânica, a implementação já tá lá. É só reusar para um evento novo.

**Charley Oliveira:** Uhum. Boa. Acho que fechamos. Então, eu acho,

**Marcela Mele Lucato Siffert:** Ótimo. Zannon. Super obrigada, tá? Desculpa a gentear,

**Charley Oliveira:** temos um plano aqui.

**Marcela Mele Lucato Siffert:** mas ótimo. E não mudou tanto. A gente deu uma recalculada, mas foi só um pouquinho.

**Charley Oliveira:** Sim,

**Marcela Mele Lucato Siffert:** Não,

**Renato Zannon:** É, eu pedi,

**Charley Oliveira:** sim,

**Renato Zannon:** eu pedi pro Charley, porque às vezes no assíncrono é difícil chegar essas conclusões, né?

**Marcela Mele Lucato Siffert:** claro.

**Renato Zannon:** A gente vai ficar uma semana discutindo.

**Marcela Mele Lucato Siffert:** Concordo.

**Charley Oliveira:** sim, sim.

**Marcela Mele Lucato Siffert:** Show. Obrigada.

**Charley Oliveira:** Fechou. Então, obrigadão,

**Renato Zannon:** Cadê gente?

**Charley Oliveira:** gente, pelo papo.

**Rafael Miranda De Lima:** Valeu, pessoal.

**Charley Oliveira:** Falou. Até mais.

  
  

### **A transcrição foi encerrada após 00:26:59**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
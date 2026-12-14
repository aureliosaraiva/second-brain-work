# ð Observações  

 10 de mar. de 2026

## \[Contracts\] Daily

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=Y29lb2Jic29yN2xmYmdwMGdtdm40YXQ4N2dfMjAyNjAzMTBUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.r0yow51vtv7) 

  

### Resumo

Atualizações de itens e fluxo de contrato foram discutidas com decisão de descontinuação da API de Contracts existente, priorizando o desenvolvimento de um novo end point para garantir a comunicação da esteira.  
  
**Status dos Itens e Fluxo**  
Ajustes na documentação do fluxo de contrato foram enviados para revisão de Natan Rodrigues De Oliveira. Natan Rodrigues De Oliveira priorizou o planejamento de tarefas de front-end para o curso Auto Equity, enquanto Renata Dias Batista depende dele para finalizar um item.  
  
**Decisão: Descontinuação da API**  
Decidiu-se manter a criação de uma segunda API para consumir dados corretos do Loan Application (LAP), e a API de Contracts atual será descontinuada no final de março. Isso garantirá que todos os usuários de contracts populem as informações necessárias no LAP.  
  
**Priorização e Refatoração de End Point**  
O desenvolvimento de um novo end point foi priorizado para desbloquear a nova esteira de Auto que inicia no final do mês. A refatoração para suportar múltiplos produtos será planejada e estudada para ser paralela à implementação do componente de assinatura em tela.

### Detalhes

  - **Status de Itens e Fluxo de Contrato:**:  Maicon Barbosa Fiuza atualizou a documentação relativa ao fluxo de contrato para torná-lo mais agnóstico ao produtor Auto Equity, já tendo subido os ajustes e aguardando uma nova revisão de Natan Rodrigues De Oliveira. Natan Rodrigues De Oliveira está finalizando o planejamento de tarefas de front-end, priorizando aquelas necessárias para o curso Auto Equity, e moveu uma reunião para a tarde para garantir tempo para testes ([00:03:49](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.blom2xa1dvvu)). Renata Dias Batista corrigiu um item que passou na pipe, mas está enfrentando problemas de atualização de branch, e está dependente de Natan Rodrigues De Oliveira para fechar o item enquanto avalia a documentação do Clicksign ([00:05:17](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.gcyfz6sxqy0w)).
  - **Alinhamento e Descontinuação da API de Contracts:**:  Foi realizada uma reunião com a equipe de alto e Aurélio sobre a adaptação de contratos para o perfil ouro da esteira Autocit, onde Aurélio levantou que consultas utilizando o Acquisition ID e outros dados deveriam ser populadas no Loan Application (LAP) ([00:05:17](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.gcyfz6sxqy0w)). A equipe decidiu manter a proposta de criar uma segunda API, que consumirá dados do local correto (LAP), e estabelecer uma data de descontinuação para a API atual até o final de março. Essa decisão visa garantir que todos os usuários de contracts populem as informações necessárias no Loan Application, eliminando a necessidade de buscar dados em outros lugares ([00:06:36](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.2oh5c04x9nuw)).
  - **Priorização do Novo End Point e Refatoração:**:  A equipe precisará priorizar o desenvolvimento de um novo end point para permitir que as esteiras nova e antiga se comuniquem e consumam dados do local correto (LAP). Natan Rodrigues De Oliveira expressou preocupação com a refatoração necessária para suportar múltiplos produtos (como cartão de crédito e outros perfis Auto Equity), mas Henrique Luiz Sousa sugeriu que a abordagem mais segura é focar primeiro na entrega do end point para não bloquear a nova esteira de Auto, que deve começar a operar no final do mês ([00:08:08](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.x5o36tje977k)). A refatoração para múltiplos produtos (não apenas cartões) será estudada para ser paralelizada ou encaixada após a implementação do componente de assinatura em tela, que também é crucial para a nova esteira ([00:10:43](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.sl3i0w7bpuc3)).
  - **Planejamento da Atividade de Refatoração:**:  Maicon Barbosa Fiuza finalizou a documentação inicial para a refatoração multiproduto, mas como a implementação não começará imediatamente, Maicon Barbosa Fiuza deverá assumir a tarefa de escrever e apresentar esse planejamento mais tarde. Henrique Luiz Sousa concordou com essa alocação de tempo, pedindo a Maicon Barbosa Fiuza que abra um card para essa atividade e que a discussão sobre o refinamento ocorra posteriormente ([00:12:02](https://docs.google.com/document/d/1XDmWeoggP6WeDMbIiZiQpwcrbFI5Ia5cRZRjEQf5684/edit?ouid=108913238464406425154#heading=h.wuk65a2043lp)).

### Próximas etapas sugeridas

  - Maicon Barbosa Fiuza criará um card e iniciará a atividade de refatoração para outros produtos após o refinamento.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=l_Y9FSSqBhHq6wkqVkCKDxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 10 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Henrique Luiz Sousa:** Bom dia.  
**Maicon Barbosa Fiuza:** Henrique,  
**Henrique Luiz Sousa:** Tudo bem, Mar?  
**Maicon Barbosa Fiuza:** tudo certo? Você sobrevivendo a mais um dia  
**Henrique Luiz Sousa:** Tudo bem também.  
**Maicon Barbosa Fiuza:** de  
**Henrique Luiz Sousa:** Mais um dia de São Paulo.  
**Maicon Barbosa Fiuza:** escritório.  
**Henrique Luiz Sousa:** Já tomei chuva hoje chegando aqui. Começou bem.  
**Maicon Barbosa Fiuza:** Que tristeza. Fica São Paulo fica aquela delícia quando chove, né? Tudo parado, tudo  
**Henrique Luiz Sousa:** Fica não é que eu é que eu falei tudo parado.  
**Maicon Barbosa Fiuza:** lento.  
**Henrique Luiz Sousa:** Pegou a Aí eu peguei e falei assim: "Ah, vou, acho que eu vou andando, né? Tô, peguei o um apartamento aqui perto, vou andando." Aí saí da 17, 18 minutos, né? De caminhada.  
**Maicon Barbosa Fiuza:** Mm.  
**Henrique Luiz Sousa:** Aí aquela chuvinha, falei: "Putz, cadê meu guarda-chuva?" Eu não trouxe. Foi aventura aqui. Vou usar a blusa da Creditas que é impermeável aqui.  
   
 

### 00:01:58

   
**Maicon Barbosa Fiuza:** Nossa,  
**Henrique Luiz Sousa:** Vai ser mestre no guarda-chuva. Se fosse se eu fosse pegar um Uber ia ao invés de eu chegar em 18 minutos ia chegar em  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** 40.  
**Maicon Barbosa Fiuza:** assim nesse trânsito de manhã a tá todo mundo vende carro para esse lado.  
**Henrique Luiz Sousa:** Meu sonho agora vai ser ver um único, tá gente? Essa separação de bem. Bom dia. Bom dia, Natã. Trabalhar.  
**Natan Rodrigues De Oliveira:** pessoal.  
**Henrique Luiz Sousa:** Pega o B. fazer uma só vai ser mais coisa específ A gente fez  
**Natan Rodrigues De Oliveira:** Podemos começar, gente?  
**Henrique Luiz Sousa:** a puxar. Podemos sim.  
**Maicon Barbosa Fiuza:** Temos  
**Henrique Luiz Sousa:** Eu é eu puxo hoje. Deixar problema do banco central link lá. grupo link fazer, mas você pode você pode. Vamos lá. Vocês estão vendo minha tela?  
**Maicon Barbosa Fiuza:** Tudo certo,  
**Henrique Luiz Sousa:** Tudo certo aí?  
**Natan Rodrigues De Oliveira:** Tô vendo.  
**Henrique Luiz Sousa:** Beleza. Então vamos lá, Michel.  
**Maicon Barbosa Fiuza:** Boa.  
   
 

### 00:03:49

   
**Maicon Barbosa Fiuza:** Esse aí o que a gente tinha conversado ontem da da a gente tinha feito um refinamento para as alterações que a gente ia fazer pro fluxo de contrato ele ser mais agnóstico ali, não tá tão preso ao produtor ali, né, do auto equit. Aí eu abri essa dox agora de manhã, Natan já deixou alguns comentários ali das alterações que a gente vai fazer.  
**Henrique Luiz Sousa:** Ah.  
**Maicon Barbosa Fiuza:** Aí eu já subi agora de novo. Depois se puder dar uma outra olhadinha. planta já tá com os ajustes e eu acho que esse cara aí a gente vai ter que já fazer algumas coisinhas ali, né, de adequação aí desse fluxo. Então, sem sem spoilers daqui a pouco fala.  
**Henrique Luiz Sousa:** Beleza. Pera aí que o meu me abre uma janelinha aqui na frente. Não trocar as telas. Vamos lá, Natã.  
**Natan Rodrigues De Oliveira:** Oi, pessoal. Eh, eu tô eu tô finalizando a escrita do planejamento aqui das tarefas do fronte, né? Eu tinha feito essa parte da observabilidade, mas a gente decidiu esperar ali o input do Aurélio, mas agora eu tô só escrevendo ali as tarefas que vão precisar de fato ser feitas para poder passar ali pelo curso de autect.  
   
 

### 00:05:17

   
**Natan Rodrigues De Oliveira:** E aí eu movi a nossa reunião que era para acontecer antes da dele, movi para tarde para dar um tempinho a mais para mim. Aí a gente conversa todo mundo junto, tá? sobre testars. E é isso da minha parte.  
**Henrique Luiz Sousa:** Renata.  
**Renata Dias Batista:** Eh, isso aí eu corrigi ontem, passou direitinho lá na pipe. Eh, tô tentando atualizar ali, né, Mar? Mas tá igual o banquinho ali que você atualiza. Quando você volta, tem que atualizar de novo a brand.  
**Maicon Barbosa Fiuza:** Tristeza.  
**Renata Dias Batista:** Eh, e aí tá só faltando Natã também dar uma última olhadinha ali para eu poder fechar isso aí. E aí, enquanto isso, eu tô dando uma olhadinha ali no click sign na na documentação.  
**Henrique Luiz Sousa:** Beleza. É, já tem o card de spike dele,  
**Renata Dias Batista:** Não vi. Eu acho que não.  
**Henrique Luiz Sousa:** não? Tá bom. Eu vou ver com o Gui depois aqui te passo. Beleza. Eh, hoje de manhã a gente teve uma agenda com o pessoal de alto, com o Aurélio também, referente a à nossa entrega ali da adaptação de de contracts para pro perfil ouro da esteira de Autocit, né?  
   
 

### 00:06:36

   
**Henrique Luiz Sousa:** Eh, o Aurélio tinha levantado um ponto de que nós não poderíamos seguir com com consultas ali, por exemplo, utilizando o Acquisition ID, entre outros entre outros dados ali, né, pegando score. E ele trouxe que isso deveria eh ser populado na LAP, né, no Lowan Application. Eh, esse alinhamento que nós puxamos foi para que a gente tentasse desbloquear essa entrega e combinar a melhor maneira de fazer esses ajustes do lado de alto, né? tentando priorizar também do lado do time de de Cató lá deles. Ah, e aí no final, no final a gente chegou ali, a gente conseguiu manter a proposta que que a gente tinha feito ali, né, de seguir com com uma criar uma segunda API, né, a API, vamos chamar de de definitivo aí, né, que é a API que consome os dados do local, correto, né, da LOA, da application. E a API atual que a gente eh liberou para alto, a gente eh já mantém aqui uma data de descontinuação. Então, a ideia é que a gente até o final de março a gente descontinue essa API e todo mundo que for utilizar contracts popule as informações necessárias na Luan Application e não a gente ter que buscar informações em outros lugares.  
   
 

### 00:08:08

   
**Henrique Luiz Sousa:** E aí com isso nós vamos precisar priorizar do nosso lado a esse end point que permite que tanto a nova esteira quanto a esteira velha aí possa possa se comunicar, né? e que a gente já consuma os dados da do local eh que que é o correto. Aí, Natã, se você quiser fazer algum comentário também, fica à vontade.  
**Natan Rodrigues De Oliveira:** Tá, eu posso comentar algumas coisas? Eh, não, então veio como surpresa. Eu eu eu tava esperando que a gente teria que readequar, mas que não que fosse duas semanas. Mas assim, como a gente já sabe, esse processo pra gente é muito tranquilo, porque a gente já tem a Láp, a gente já bate na Láp, então pra gente não vai ser tanto problema assim. O único ponto que eu tô mais preocupado, eh, o Henrique, eu até queria compartilhar contigo, eu já tava compartilhando com o pessoal aqui, né, no durante os refinamentos, que é a questão de cartão de crédito. Eh, a gente precisa fazer uma refaturação aqui dentro de casa, né, para poder deixar multiprodutos e poder adequar com cartão de crédito, não só cartão de crédito, mas também outros outros perfis de clientes de próprio auto, né, e futuramente benefícios, enfim.  
   
 

### 00:09:29

   
**Natan Rodrigues De Oliveira:** E aí eu só queria entender contigo eh se vale a pena a gente já fazer essa refaturação. Não acho que vai levar mais que duas semanas, né? Mas aí a gente já pode, por exemplo, criar o end point novo e fazer autoe equity passar por esse fluxo novo de refaturação e quando vier cartão de crédito, a gente já fica um pouco mais livre. Ou você acha que é mais seguro a gente ir pelo caminho de só criar o end point, deixar as coisas como tão e a gente depois faz essa readequação antes de cartão de crédito.  
**Henrique Luiz Sousa:** Eh, o mais seguro seria a gente fazer essa abordagem, essa segunda abordagem. Sim. Eh,  
**Natan Rodrigues De Oliveira:** Primeiro a gente põe Так.  
**Henrique Luiz Sousa:** vamos eh vamos focar primeiro em não bloquear a esteira nova de auto, tá? Então, a gente entrega tudo que é necessário para que eles possam iniciar a operação. Eles estão pretendendo já no fim do mês iniciar. Então, eh, esse end point entraria como, talvez até como como prioritário, né, pra gente permitir que tanto o a as duas esteiras, né,  
**Natan Rodrigues De Oliveira:** Eh,  
**Henrique Luiz Sousa:** já se adaptem a ele e logo em seguida os ajustes ali de  
**Natan Rodrigues De Oliveira:** no.  
   
 

### 00:10:43

   
**Henrique Luiz Sousa:** componente de tela. Aí, como eles já estão já estavam até meio que em andamento, a gente paraleliza eles, mas a gente precisa tentar fechar esses dois itens dentro desse mês. Ã, após isso,  
**Natan Rodrigues De Oliveira:** Ка.  
**Henrique Luiz Sousa:** a gente ainda tem aquela questão da assinatura em tela, que também é um é uma é um recurso importante que a esteira nova precisa. Aí a gente pode estudar, paralelizar esse esse refector junto com com a implementação desse componente de assinatura. E aí a gente entende ali se dá para paralelizar, se a gente encaixa ele depois. Mas assim, o o ponto importante agora é a gente não bloquear o essa essa nova esteira.  
**Natan Rodrigues De Oliveira:** Não, perfeito. Eh, tem tem muitos olhares, né, ali para ela e olhares importantes. Então, a gente realmente tem que ter cuidado ali.  
**Henrique Luiz Sousa:** Exatamente. E cartões ainda tá numa fase de planejamento,  
**Natan Rodrigues De Oliveira:** Fechou?  
**Henrique Luiz Sousa:** de desenho, né? apresentação. A gente tá na naquelas discussões ainda tem bastante definição, então vai dar um tempinho aí, um fôlego pra gente conseguir entregar o que já tem a data setada e e começando a olhar um pouquinho mais para para essa outra necessidade.  
   
 

### 00:12:02

   
**Henrique Luiz Sousa:** E aí esse refector ele seria pra gente habilitar eh qualquer outro produto, né? Não, não só específico para cartões.  
**Natan Rodrigues De Oliveira:** Sim, para outros produtos,  
**Henrique Luiz Sousa:** Boa,  
**Natan Rodrigues De Oliveira:** é para para todo mundo aí.  
**Henrique Luiz Sousa:** boa. Hoje  
**Natan Rodrigues De Oliveira:** Só um ponto, então, eh o Maon,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** ele finalizou ali a documentação eh para essa para essa nova para essa nova refaturação que a gente vai precisar fazer. Só que como a gente não vai começar a atuar, eh, talvez ele possa pegar então esse inpar, sentar, escrever pra gente e apresentar depois,  
**Henrique Luiz Sousa:** Só que nos problemas.  
**Natan Rodrigues De Oliveira:** porque aí eu tô com fronte, a Renata vai fazer o iframe, aí o Maon ficaria livre, né,  
**Henrique Luiz Sousa:** Beleza.  
**Natan Rodrigues De Oliveira:** pensando que a gente não vai.  
**Henrique Luiz Sousa:** Uhum. Concordo. Beleza. Ô, ô, ô, Maicon, abre, por favor, um card para essa atividade e aí já inicia.  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** Deixa eu vou mandar aqui. Ла.  
**Natan Rodrigues De Oliveira:** Fechou.  
   
 

### A transcrição foi encerrada após 00:13:24

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
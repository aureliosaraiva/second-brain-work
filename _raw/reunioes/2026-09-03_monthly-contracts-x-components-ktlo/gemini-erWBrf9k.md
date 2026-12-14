# **ð Observações**  

 set. 3, 2026

## **\[Monthly\] Contracts x Components KTLO**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Monthly\] Contracts x Components KTLO](https://calendar.google.com/calendar/event?eid=M2JxMTZibzRkaGVhc2JvZzM0bWJraXM5b2pfMjAyNjA5MDNUMTIzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?usp=drive_web&tab=t.f0dofu2ritzt) 

  
  

### **Resumo**

Reunião de alinhamento com foco em automação, ajustes contratuais e fluxos de assinaturas digitais.  
  
**Automação e Dados Contratuais**  
Processos de atendimento foram otimizados com categorização estruturada, resolvendo cerca de 40 chamadas diárias. Ajustes no endereço do veículo garantem persistência no contrato e envio correto ao sistema, mantendo comportamento legado como segurança.  
  
**Gerenciamento CCB Mãe**  
A máquina de estados da Cédula de Crédito Bancário mãe foi estruturada com 4 estados definidos para separar responsabilidades. A lógica de cancelamento prioriza o contrato primeiro filho para evitar dívidas inválidas.  
  
**Fluxo de Assinatura**  
A nova tela de assinatura utiliza integração com ClickSign e polling de banco de dados para disparar o processo. Falhas de acesso em links de assinatura estão sob monitoramento para verificar expiração de tokens.

  
  

### **Decisões**

## **Alinhada**

  - **Lógica de endereço do ativo definida** O comportamento de fallback utilizando o endereço do garantidor nos casos em que o endereço do ativo não está disponível foi definido como a estratégia oficial para o processo de gravame.
  - **Máquina de estados da CCB mãe definida** A estrutura da máquina de estados para a CCB mãe foi definida, estabelecendo a utilização do conceito de "primeiro filho" para transições de estado, exceto para o estado "finalizado", que aguardará novos eventos de integração.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Atualizar referência de plataforma: Ajustar o caminho do arquivo para a plataforma de contratos conforme solicitado no comentário do Renato.
  - \[Gabriel Da Costa Alves Junior\] Apresentar automação: Realizar a apresentação sobre a nova esteira e a estruturação das skills de automação para a tribo e o Ronaldo na próxima agenda.
  - \[Samuel Cezar Da Silva Chagas\] Registrar e Compartilhar: Gravar o próximo incidente ocorrido e disponibilizar o registro para a equipe analisar.
  - \[Gabriel Da Costa Alves Junior\] Monitorar Token: Observar se o problema de acesso ocorre por questões relacionadas ao token na próxima ocorrência.
  - \[Renata Dias Batista\] Enviar Imagem: Localizar e encaminhar a imagem do exemplo do erro de assinatura para a equipe.

  
  

### **Detalhes**

  - **Atualização sobre Progresso e Automação**: A equipe relatou que o trabalho recente permitiu o nivelamento e a automação de muitos processos, ampliando o alcance de chamadas atendidas ([00:01:00](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.vgd2xb8rcjy1)). Gabriel destacou que, ao criar habilidades (skills) estruturadas para categorizar chamadas e identificar especialistas, foi possível otimizar significativamente o volume de trabalho, resolvendo cerca de 30 a 40 chamadas por dia ([00:02:32](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.o0miig9vso4e)). O grupo planeja apresentar esses resultados em uma próxima agenda com a tribo completa ([00:03:35](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.vgd3hf2takzk)).
  - **Ajuste de Endereço de Asset**: Maicon explicou um ajuste realizado no endereço do veículo (asset) para casos em que a Unidade Federativa (UF) é divergente. Anteriormente, a falta dessa informação causava problemas recorrentes no processo de gravação, exigindo intervenções manuais da equipe de operações (BSP). Na nova esteira, o endereço registrado do veículo agora é populado em V1, persistido no contrato e enviado para o BSP ([00:08:16](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.iu5w7v3pwmlp)). Caso o endereço não exista no BSP, o sistema mantém o comportamento legado de utilizar o endereço do garantidor ([00:09:34](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.7zzxy3om0d1l)).
  - **Persistência de Dados de Endereço**: Maicon confirmou que o endereço do veículo está sendo salvo dentro do objeto de garantia no Contracts. Gabriel questionou sobre a disponibilidade constante desses dados em V1, e Maicon esclareceu que, para alguns tipos de produtos, a informação pode não ser populada inicialmente, o que justifica a manutenção do comportamento legado como um recurso de segurança (fallback) ([00:10:53](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.7dwjtlybc6f9)).
  - **Máquina de Estados da CCB Mãe**: Natan detalhou a adaptação da máquina de estados para a Cédula de Crédito Bancário (CCB) mãe, visando separar as responsabilidades entre pós-originação e o domínio de contratos. Embora a lógica resida atualmente no Contracts, ela pode ser movida para o domínio de empréstimos (LAN) no futuro. O ciclo de vida da CCB mãe compreende quatro estados: "on-going" (em andamento), "ativa", "finished" (finalizada) e "canceled" (cancelada) ([00:14:57](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.bi8z9y2f3bc)).
  - **Lógica do Primeiro Filho**: Natan explicou que as mudanças de estado da CCB mãe, como rejeições ou cancelamentos, são acionadas verificando se o contrato é o "primeiro filho". Isso garante que a inativação da CCB mãe ocorra apenas quando apropriado, evitando que o sistema origine dívidas sob linhas de crédito inválidas. Essa verificação é central para o gerenciamento correto do ciclo de vida ([00:16:06](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.pnag8ohw20qa)).
  - **Finalização da CCB Mãe**: Foi discutido que o estado "finished" ainda é tratado manualmente por meio de um endpoint, uma vez que o evento automatizado de baixa de gravame ainda não está concluído. A equipe de engenharia planeja que essa automatização ocorra quando o domínio de CCB mãe for migrado para a estrutura de LAN ([00:18:28](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.wuapy0dtm2yo)) ([00:23:35](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.kcryz45vzz1h)).
  - **Regras de Cancelamento**: Natan esclareceu que o cancelamento de um contrato "primeiro filho" resulta no cancelamento automático da CCB mãe. No entanto, se o contrato já estiver ativo e possuir outros filhos (implícito como um contrato consolidado), o cancelamento não deve ser aplicado da mesma forma; nesses casos, o processo correto é a finalização (finish) ([00:24:58](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.yrfrlmq27pok)).
  - **Fluxo de Assinatura na Nova Esteira**: Renata apresentou a nova tela de assinatura, descrevendo o fluxo que envolve o orquestrador, a geração do contrato e a integração com o ClickSign. O processo inclui etapas paralelas onde o CJ Web aguarda a confirmação do cliente e a verificação do sistema SGM antes de marcar o contrato como assinado ([00:28:10](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.ht0gd5e5imag)).
  - **Integração com CJ Web**: Gabriel questionou sobre o mecanismo de detecção do status de assinatura pelo CJ Web. Renata explicou que o sistema realiza uma verificação (polling) no banco de dados em busca da chave do provedor (provider key), que, uma vez encontrada, dispara a exibição do iframe de assinatura na tela ([00:34:41](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.98gkzmx3yfh4)).
  - **Canais de Envio de Token**: A discussão abordou os canais para envio de tokens de assinatura (SMS ou e-mail). Renata afirmou que as Unidades de Negócio (BUs) definem o canal e que, atualmente, a esteira de Auto Equity utiliza SMS. Gabriel mencionou que, em casos onde o cliente não recebe o token via SMS, é necessária uma intervenção manual para trocar o canal para e-mail, visto que não há uma funcionalidade automática para o cliente realizar essa alteração ([00:37:23](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.24c7vi6v30g)).
  - **Problemas com Expiracão de Links**: O grupo discutiu relatos de clientes que recebem links de assinatura, mas encontram erros 404 ao tentar acessar novamente após algumas horas. Natan e Renata levantaram a hipótese de que o token associado ao link possa expirar (possivelmente após 4 horas), invalidando o acesso. A equipe planeja monitorar esses casos para entender se a expiração está ligada a parâmetros do token ou a comportamento do ClickSign e considerar futuras melhorias no backoffice para facilitar o suporte ([00:44:38](https://docs.google.com/document/d/1NA2vlewRZKt2afbWwBWMtKgZfAepMkMFBjXerWBrf9k/edit?ouid=108913238464406425154#heading=h.37z70a5hcnmn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SvDXmKec8Ki5gh6JUaJEDxIXOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 3, 2026

## **\[Monthly\] Contracts x Components KTLO - Transcrição**

### **00:00:13**

  

**Maicon Barbosa Fiuza:** Hello.

**Natan Rodrigues De Oliveira:** Alô,

**Maicon Barbosa Fiuza:** E ainda tá certinho,

**Natan Rodrigues De Oliveira:** tudo certinho?

**Maicon Barbosa Fiuza:** feriadinho chegando, né? Aí a alegria volta pro

**Natan Rodrigues De Oliveira:** É, pode crer, cara.

**Maicon Barbosa Fiuza:** corpo

**Natan Rodrigues De Oliveira:** Nossa, p\*\*\*\*. Tava apreciendo bastante. Ô,

**Maicon Barbosa Fiuza:** assim.

**Natan Rodrigues De Oliveira:** você você tinha mandado PR ontem,

**Maicon Barbosa Fiuza:** Hum.

**Natan Rodrigues De Oliveira:** mano? Eu não vi.

**Maicon Barbosa Fiuza:** Ah, não.

**Natan Rodrigues De Oliveira:** Tá.

**Maicon Barbosa Fiuza:** Boa, bicho. Tava tava nas correrias ontem, né? Tinha um monte de coisinha. Mas aí o Renato até deixou um comentariozinho já que ele pediu para usar a plataforma lá no no caminho do arquiva. Eu vou trocar lá já.

**Natan Rodrigues De Oliveira:** O nosso serviço vai ser contract platform. É isso.

**Maicon Barbosa Fiuza:** É.

**Natan Rodrigues De Oliveira:** Beleza.

**Gabriel Da Costa Alves Junior:** plataforma.

  
  

### **00:01:00**

  

**Gabriel Da Costa Alves Junior:** Bom dia,

**Maicon Barbosa Fiuza:** E aí, Gabriel?

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** Bom

**Gabriel Da Costa Alves Junior:** pessoal.

**Natan Rodrigues De Oliveira:** E aí, Gabriel?

**Maicon Barbosa Fiuza:** dia.

**Gabriel Da Costa Alves Junior:** Vocês me ouvem bem?

**Maicon Barbosa Fiuza:** Tudo certinho,

**Gabriel Da Costa Alves Junior:** Tá bom.

**Natan Rodrigues De Oliveira:** Suave.

**Maicon Barbosa Fiuza:** mano.

**Natan Rodrigues De Oliveira:** Ah, para carregar. Como tão as coisas aí, mano?

**Gabriel Da Costa Alves Junior:** Cara, é, estavam tranquilas. A gente conseguiu eh nivelar muita coisa aqui, já automatizar bastante coisa. Agora já conforme a gente vai resolvendo, automatizando, já vai puxando mais, vai ampliando aí o o alcance de chamadas.

**Natan Rodrigues De Oliveira:** C

**Gabriel Da Costa Alves Junior:** Agora começou os da nova esteira aparecer.

**Natan Rodrigues De Oliveira:** no

**Gabriel Da Costa Alves Junior:** É.

**Natan Rodrigues De Oliveira:** Sério?

**Gabriel Da Costa Alves Junior:** Ah, mas é isso aí. É isso mesmo, né? A ideia é essa

**Natan Rodrigues De Oliveira:** Hum. Pode crer. Mas eu eu vi que eu vi que vocês estão criando skill, né, mano?

  
  

### **00:02:32**

  

**Natan Rodrigues De Oliveira:** Deixando o o todo estruturado,

**Gabriel Da Costa Alves Junior:** para caramba.

**Maicon Barbosa Fiuza:** Da hora, mano.

**Natan Rodrigues De Oliveira:** né? Isso é bom

**Gabriel Da Costa Alves Junior:** Ah, não é só assim para dar conta.

**Natan Rodrigues De Oliveira:** demais.

**Gabriel Da Costa Alves Junior:** E esse era um dos objetivos maiores aqui, né?

**Natan Rodrigues De Oliveira:** Uhum.

**Gabriel Da Costa Alves Junior:** a gente eh, uma vez que a gente já tem praticamente o passo a passo de certas investigações e como corrigir cada coisa, a gente conseguiu fazer É isso. skills para poder tanto categorizar de do que se trata cada chamada, identificar o o que é necessário e atender com que especialistas ali.

**Natan Rodrigues De Oliveira:** Oi,

**Gabriel Da Costa Alves Junior:** Então tem coisa que entra no board só e já resolve tudo sozinho. Maioria das coisas é assim

**Maicon Barbosa Fiuza:** Top demais,

**Gabriel Da Costa Alves Junior:** hoje,

**Maicon Barbosa Fiuza:** mano. Caraca.

**Natan Rodrigues De Oliveira:** Legal.

**Gabriel Da Costa Alves Junior:** né?

**Samuel Cezar Da Silva Chagas:** Bom dia,

**Gabriel Da Costa Alves Junior:** Esses dias a gente tá fazendo apuração ali, sei lá,

**Samuel Cezar Da Silva Chagas:** pessoal.

**Gabriel Da Costa Alves Junior:** como é que se resolve 30 ou 40 chamadas num dia?

  
  

### **00:03:35**

  

**Natan Rodrigues De Oliveira:** Nossa, doideira, mano. Mas que bom, né? Que bom.

**Gabriel Da Costa Alves Junior:** É, mas tá tá dando certo. Deu, deu, deu bastante trabalho.

**Natan Rodrigues De Oliveira:** Ô, não vale, não vale uma apresentaçãozinha não, mano,

**Maicon Barbosa Fiuza:** Não, que f\*\*\*, velho.

**Natan Rodrigues De Oliveira:** de como ficou esse

**Gabriel Da Costa Alves Junior:** A gente quer nessa,

**Natan Rodrigues De Oliveira:** É.

**Gabriel Da Costa Alves Junior:** talvez nessa próxima agenda com a tribo toda

**Natan Rodrigues De Oliveira:** Hum.

**Gabriel Da Costa Alves Junior:** lá com Ronaldo, toda a gente presente.

**Natan Rodrigues De Oliveira:** Legal. E aí, Samuel?

**Samuel Cezar Da Silva Chagas:** E aí, pessoal,

**Natan Rodrigues De Oliveira:** Bom demais.

**Samuel Cezar Da Silva Chagas:** bom dia. Tudo bem? Graças a Deus. E aí, tudo

**Natan Rodrigues De Oliveira:** Bom dia.

**Samuel Cezar Da Silva Chagas:** certo?

**Maicon Barbosa Fiuza:** Certo.

**Natan Rodrigues De Oliveira:** Tudo certo? Tudo certo. Esperar só a Renata aparecer aí.

**Maicon Barbosa Fiuza:** Invocamos el

**Renata Dias Batista:** Bom dia, gente.

  
  

### **00:04:32**

  

**Renata Dias Batista:** Desculpa

**Natan Rodrigues De Oliveira:** Bom

**Samuel Cezar Da Silva Chagas:** Bom dia,

**Gabriel Da Costa Alves Junior:** Bom dia,

**Natan Rodrigues De Oliveira:** dia.

**Renata Dias Batista:** atraso.

**Natan Rodrigues De Oliveira:** E tudo certo?

**Gabriel Da Costa Alves Junior:** Yeah.

**Renata Dias Batista:** Tudo tranquilo.

**Natan Rodrigues De Oliveira:** Que bom. Bom demais. Acho que dá para começar então, hein? Eh, tava tentando achar aqui, ó, gente, eh a gente conversou ontem eh ali no nosso grupinho de dev aqui de contracts, aí a gente chegou num em três pontos para repassar para vocês, que é máquina de estados da CCB. Mãe, vocês participaram desse debate, né? Mas acho que só para repassar ali é importante atualização do endereço de asset quando a UF é divergente, aí o Maon vai puxar e a assinatura em tela da nova esteira que a Renata vai puxar também. Beleza? Eh, posso começar aqui com a máquina de status status status CCB mãe. Pera aí. Deixar vocês para cá. tela Bora aqui. Eh, beleza. Não é exatamente isso que eu queria não.

  
  

### **00:06:09**

  

**Natan Rodrigues De Oliveira:** Tava tentando, tava tentando buscar rapidinho, gente. Esse aqui é o controller, né? Tá, vou deixar isso aqui de lado por enquanto. Eu vou no cancel state. Beleza. Eu acho que era antes. Não, só entender aqui, gente, rapidinho. Perdoa, viu? Eh, era o consumer, por exemplo, chega e a gente tem um consumer do status document aqui. Então, ele vem para cá, tá? Eu vou eu vou sugerir um ponto. Então, eh, eu não consegui me encontrar aqui ainda. Eu eu tava tentando me encontrar enquanto a gente se conversava. Eh, a gente pode inverter a apresentação. Ô, Maon, você pode começar agora porque aí eu me encontro aqui no código.

**Maicon Barbosa Fiuza:** Tranquilo, mano. Uhum.

**Natan Rodrigues De Oliveira:** Beleza,

**Maicon Barbosa Fiuza:** Posso puxar aqui?

**Natan Rodrigues De Oliveira:** fechou?

**Maicon Barbosa Fiuza:** Boa. Só vou puxar a gente aqui pro lado.

  
  

### **00:08:16**

  

**Maicon Barbosa Fiuza:** Aí eu vou compartilhar o monitor

**Natan Rodrigues De Oliveira:** Beleza.

**Maicon Barbosa Fiuza:** aqui. Boa. Aparecendo o slack, né?

**Natan Rodrigues De Oliveira:** V

**Maicon Barbosa Fiuza:** Boa, boa, gente. Esse foi esse ajuste, né, do endereço no.

**Natan Rodrigues De Oliveira:** SL

**Maicon Barbosa Fiuza:** Ele veio muito em referência ali à nova esteira, né, que eu acho que na esteira antiga ali e até antes da esteira antiga, a gente tem um problema ali recorrente na parte do de BSP, que o Gravâia, У. Ele precisa de um endereço do carro, né? Mas a gente não tem essa informação, não tinha antes, né? Ela lá em BSP e nem Contracts, né? Então a gente sempre utilizava o endereço do dono do carro. Aí não necessariamente é o endereço que o carro estava registrado. Aí tinha este erro de o F divergente que ele sempre rolava de vez em quando, né? E aí sempre precisava de uma atuação ali mais manual do time do de BSP ali de operação, né? Tem um end point lá que eles conseguem atualizar esse endereço, né?

  
  

### **00:09:34**

  

**Maicon Barbosa Fiuza:** Aí nesse ajuste que a gente fez é que na nova esteira todos os o os assetes V1 eles começaram a ter populado o endereço que o carro foi registrado. Aí a gente começou a persistir esse endereço aqui em contrats e enviar paraa BSP também. Então, a gente começou a enviar paraa BSP e a gente tem um fall que quando esse endereço existe em BSP, a gente utiliza ele pro processo de gravando. Quando não existe, a gente continua com um comportamento antigo, que é a utilização do endereço ali do garantidor, né? Aí o que mudou visualmente que quando o endereço não existe, as informações de garantia lá na plataforma BSP continua sem a informação de endereço. E quando existe, a gente começou a retornar ele aqui também. Então o a pessoa que vai avaliar, ela tem essa informação de que tá sendo retornado aqui, mas o processo é muito interno, né? Então, na hora que ele clica ali para gravar, o que acontece é que há uma verificação se esse endereço existe. Esse endereço existindo, a gente utiliza ele. Ele não existindo continua o comportamento antigo, que é utilizar o endereço da garantidor lá.

  
  

### **00:10:53**

  

**Maicon Barbosa Fiuza:** Aí no antigo pode ocorrer esse caso de f divergente ainda, aí ter atuação manual, né? Mas a ideia ali na esteira nova é que não corra mais, que vai ser sempre utilizando o endereço passado ali por asset. Mas é basicamente isso, gente.

**Gabriel Da Costa Alves Junior:** Esse endereço do asset, ele vem de algum

**Maicon Barbosa Fiuza:** Ah,

**Gabriel Da Costa Alves Junior:** birô.

**Maicon Barbosa Fiuza:** eu não sei. Sei que a gente acaba, eu acho que posso pegar um acet aqui pra gente dar uma bizoiadinha, ganhar um tempinho ali pro Nat, mas eu acho que ele, eu sei que a gente só recebe ele no na PI, já tá persistido lá, mas eu não sei da onde da jornada onde persiste ele lá, sabe?

**Gabriel Da Costa Alves Junior:** E e tá e isso ficou salvo então dentro de contracts na garantia.

**Maicon Barbosa Fiuza:** Isso,

**Gabriel Da Costa Alves Junior:** C.

**Maicon Barbosa Fiuza:** isso. Ш. Eu, deixa eu ver se eu acho. Pego um uma no banco aqui no metabase. Aí dá para mostrar. Aí a gente começou a salvar dentro de veículo, né?

  
  

### **00:12:08**

  

**Maicon Barbosa Fiuza:** Aí quando tem a objeto de coláterol veículo, aí vai ter o addresses casos que passou V1, né? Deixa eu pegar esse daqui que esse esse daqui não tem. Esse daqui tem. Ai, aqui dentro de coláteral, aí tem o warranty, aí tem esse address que é o que eu comentei lá.

**Gabriel Da Costa Alves Junior:** M.

**Maicon Barbosa Fiuza:** É até um jeito que a gente tem também de bater rápido aqui se esse cara passou por V1 ou AC V0, porque o V0 não tem esse objeto de edas, então nunca vai ter. Aí o V1 tá sendo persistido, esse objeto aqui. Aí a gente tem esse cara aqui em contar o contrato, a gente tem um campo novo que é o dentro de da garantia, eu esqueci o nome aí é o campo que a gente manda esse cara, esse endereço

**Gabriel Da Costa Alves Junior:** Ah, na pergunta de de onde vem esse endereço, era mais para entender se agora sempre vem na V1, sempre vai ter esse endereço eh recebido na PI eh ou ainda tem a chance de não vir inicialmente como como tem lá hoje o FBEC.

**Maicon Barbosa Fiuza:** Ah.

**Gabriel Da Costa Alves Junior:** que é possível. Eu entendi que sim.

  
  

### **00:13:53**

  

**Gabriel Da Costa Alves Junior:** E se não vir o V? E se não vir na API,

**Maicon Barbosa Fiuza:** Sim.

**Gabriel Da Costa Alves Junior:** então o V1 e o V0 vão ser iguais, porque não vão ter endereço aí ou não.

**Maicon Barbosa Fiuza:** Isso aí vai ser igual V10. Eu lembro que tem um caso que o Renato até comentou que não ia ser populado ainda na V1, mas eu não lembro de cabeça qual é o o tipo de produto, mas eu lembro que tem um caso ali que realmente na na V1 ainda não vai ser populado o, né? Aí, por isso que a gente manteve o fall também, porque lá na plataforma BSP também tem a possibilidade de vir um contrato que não seja por agente, né, de contrats.

**Gabriel Da Costa Alves Junior:** Ah, verdade, verdade.

**Maicon Barbosa Fiuza:** Aí a gente tem que manter esse comportamento legado lá ainda.

**Gabriel Da Costa Alves Junior:** Muito bom.

**Maicon Barbosa Fiuza:** Valeu, gente. Consegue agora.

**Natan Rodrigues De Oliveira:** Alô. Posso seguir aqui?

**Maicon Barbosa Fiuza:** Boa, mano.

**Natan Rodrigues De Oliveira:** Valeu,

**Maicon Barbosa Fiuza:** Tamamos junto.

  
  

### **00:14:57**

  

**Natan Rodrigues De Oliveira:** Eh, beleza, gente. Para falar de, eu achei, eu me achei aqui, tá? Me achei aqui para falar de status da CCB mãe. Eh, acho que vocês participaram, né, do da conversa fim a fim. Ali a gente tava com uma confusão entre o que que é responsabilidade de pós-ordiginação e o que que é responsabilidade de cont que tá em originação, né? Aí o pessoal tava se confundindo porque eles tinham que dar baixa aqui em Contracts para depois para depois dar baixa lá no no Gravam, encerrar CCB mã aqui em Contracts no Gravam, sendo que isso na verdade, né?

**Gabriel Da Costa Alves Junior:** อ

**Natan Rodrigues De Oliveira:** A gente tem que dar baixa lá em pós-originação, que é onde o empréstimo de fato vive. Aqui são só eh contratos pro cliente assinar, né? a gente não, a gente não precisa se preocupar tanto com ciclo de vida aqui dentro de casa, mas por enquanto que a lógica de CCB mãe tá aqui encontra, se isso futuramente vai mudar, tá? Essa lógica vai sair daqui e vai para LAN, eh, a gente teve que adaptar a máquina de estados aqui para casa, tudo bem?

  
  

### **00:16:06**

  

**Natan Rodrigues De Oliveira:** Então, a gente criou tanto um dois cases, um de negócio mesmo, quando a gente faz um quando acontece um cancelamento, uma rejeição de contrato e até mesmo a inspiração de uma assinatura, a gente também tem que dar b, entre aspas, da baixa ou finalizar o ciclo de vida dessa CCB mãe para que ela não fique ativa. Aqui em contract isso é importante porque numa próxima originação para aquela garantia, a gente vai ter que usar a CCB mãe que tá ativa. Então, se tem uma CCB mãe ativa que eh na verdade não tá ativa de verdade, né, mas tá ativa aqui dentro de casa, a gente pode originar abaixo de uma linha de crédito que não é válida, tá? Essa era a preocupação. Então, eh, aqui vocês podem ler pelo pelo próprio domain aqui, né, que eu acrescentei. Então, aqui a gente tá explicando basicamente como é que a gente faz essa transição. A gente tem apenas quatro status, tá? que é um onong que aquele lá enquanto não for ativa, a ativa de fato e a finished e esse é o ciclo de vida mais canônico ali, né? E a gente tem um cancel daqui também, né? Quando ou o primeiro filho é cancelado ou a gente precisa fazer uma baixa meio que forçada, né?

  
  

### **00:17:23**

  

**Natan Rodrigues De Oliveira:** Eu eu eu acho que a baixa forçada é ela entra em cancel ainda, tá? Eu acho que não não, perdão, entra em fin, tá? A baixa forçada entra em finish. Aí o o cancel ele só fica reservado mesmo para caso de algum erro e esse contrato não foi ativado.

**Gabriel Da Costa Alves Junior:** อ

**Natan Rodrigues De Oliveira:** Bem, então os status terminais aqui são o Kens e o finished. Aqui tem um ponto sobre regra do primeiro filho, né? Porque a gente só vai olhar pro cancel do quando é primeiro filho. Se for um segundo filho, se for uma um topup que não deu certo e precisou ser cancelado, se for alguma CCB receber de cartão ali que precisou ser refeito, então cancela aqui para fazer outra. A gente não pode dar baixa ou cancelar a CCB mãe, né? A gente só faz isso para o primeiro filho. Isso é um ponto importante. Então aqui tá o us case principal. Eh, a gente faz o from child aqui para justamente analisar se é o primeiro filho ou não,

**Gabriel Da Costa Alves Junior:** อ

**Natan Rodrigues De Oliveira:** tá? Então, se eu entrar, por exemplo, nesse método aqui, sim.

  
  

### **00:18:28**

  

**Natan Rodrigues De Oliveira:** Se eu entrar nesse método, tem uma uma verificação de first child, tá? Que é um dos pontos um dos pontos principais aqui para fazer a alteração do estado da CCB mãe. Beleza? Aí esse cara ele tá sendo chamado, foi isso que eu não consegui ver, mas ele tá sendo chamado nos principais estados ali que a gente tem, tanto rejected, esse decline eu nem sei se o pessoal tá usando direito, tá? Mas esse rejected e o decline é tipo um cancelamento do bancarizador. O canceld é um cancelamento interno aqui de contracts, tá? E aí vai pro mesmo estado de de canceled. Tem o expired que eu acho que também vai para cancel que aí é uma coisa mais nossa, né, de inspiração de assinatura. E tem o activate que vai pra ativa, tá, Nathan? E o finish, o finish a gente ainda tá fazendo na mão, porque a regra ainda não tá consolidada de quando que a gente tem que de fato dar um finish em uma CCB mãe. Eh, em teoria seria pelo evento de baixo de Gravame, que eu acho que ainda não tá pronto, tá? Mas talvez isso só vai ficar pronto quando realmente for instalado lá em Lance, todo o domínio de CCB mãe.

  
  

### **00:19:45**

  

**Natan Rodrigues De Oliveira:** Beleza? Então aqui dentro dos states que a gente tem, provavelmente vamos ter aqui o activate from child. É isso aqui que eu tava procurando, que eu não tava conseguindo ver. Então no post process, né, da do processamento, a gente faz um contract chamando aí ah a máquina de status da CCB mãe, tá? No cancel também deve ser algo parecido, por exemplo, aqui. É, beleza, gente. Então, tá, eu acho, eu passei pela regra de negócio, reforcei a questão do do único filho, que é um dos pontos importantes, e falei sobre o finish. Aí o finish, a gente tem um end point, eh, esse é o us que é chamado pelo end point, tá? Eh, tá, tá dentro do management. Aí a gente tem um cara aqui só para focar nessa questão de fazer o cancel ou o finish de CCB mãe. Beleza? Alguma pergunta, algum questionamento?

**Gabriel Da Costa Alves Junior:** Então, o a mudança de status do primeiro filho já vão já impacta automaticamente no status da mãe. com exceção do

**Natan Rodrigues De Oliveira:** Com exceção do finish,

  
  

### **00:21:00**

  

**Gabriel Da Costa Alves Junior:** finish.

**Natan Rodrigues De Oliveira:** a gente ainda precisa deixar a a casa preparada para que a gente possa processar o finish, que é o evento que o pessoal ainda vai construir debaixo de gravame.

**Gabriel Da Costa Alves Junior:** Tá? Eh, sobre ser primeiro filho, eu uma uma até uma confusão que eu tenho ainda.

**Natan Rodrigues De Oliveira:** Tá.

**Gabriel Da Costa Alves Junior:** Então, quando eu tenho a CC, um CCB filho com uma mãe, quando fala eu posso ter vários filhos tá?

**Natan Rodrigues De Oliveira:** Sim,

**Gabriel Da Costa Alves Junior:** Então, quando fala, se for o primeiro filho,

**Natan Rodrigues De Oliveira:** pode.

**Gabriel Da Costa Alves Junior:** você aplica uma alteração no estado da mãe é se ele for o primeiro ou se ele for o único.

**Natan Rodrigues De Oliveira:** Se ele for o primeiro,

**Gabriel Da Costa Alves Junior:** Mesmo que hajam outros ou tem a possibilidade de ter outros CCBs filhos em status igual paraa mesma mãe,

**Natan Rodrigues De Oliveira:** outras CCBs filhos de estado qual para CCB mãe. Eu acho, eu entendo que não, tá?

**Gabriel Da Costa Alves Junior:** tá?

**Natan Rodrigues De Oliveira:** Porque, por exemplo, um um próximo filho de CCB mãe, ele vai ser uma operação consequente de uma linha de crédito já consolidada, já aberta. Então você primeiro precisa passar um filho,

  
  

### **00:22:14**

  

**Gabriel Da Costa Alves Junior:** Tá,

**Natan Rodrigues De Oliveira:** ativar o filho para aí você ir para uma reestruturação, aditivo, eh, CCB de fatura não paga e por aí

**Gabriel Da Costa Alves Junior:** tá perfeito.

**Natan Rodrigues De Oliveira:** vai.

**Gabriel Da Costa Alves Junior:** Então, por exemplo, a gente tem ali ao um financiamento de auto e cartão. O auto vai ser o primeiro. O cartão vai ser vai ser adicionado aí, digamos assim,

**Natan Rodrigues De Oliveira:** Isso necessariamente após a ativação do primeiro,

**Gabriel Da Costa Alves Junior:** tá?

**Natan Rodrigues De Oliveira:** porque a gente porque a gente não liberaria o cartão sem ativar auto

**Gabriel Da Costa Alves Junior:** Perfeito. Ah, tá.

**Natan Rodrigues De Oliveira:** equity.

**Gabriel Da Costa Alves Junior:** Não, essa era a dúvida, porque primeiras vezes mais c se tem se poderia ter mais de um ao mesmo tempo não ativo, por exemplo. Não, né? Então, o primeiro,

**Natan Rodrigues De Oliveira:** Entendi.

**Gabriel Da Costa Alves Junior:** e o que define ser o primeiro? É uma data.

**Natan Rodrigues De Oliveira:** Vir aqui eh first low. A gente pega o first la com eh olhando pra data, né? Aí no caso, se tivesse mais de um ftilan, que não não é o caso, a gente ainda pregaria o mais antigo.

  
  

### **00:23:35**

  

**Gabriel Da Costa Alves Junior:** Ah, legal. E a se acontecer algum, se ainda assim houver necessidade de atualizar o estatus da CCB mãe de algo que deveria ter sido feito automaticamente, não foi. Então lá é cancelada ou alguma coisa assim.

**Natan Rodrigues De Oliveira:** M.

**Gabriel Da Costa Alves Junior:** Tem um end pointo. pra gente reprocessar isso. E ele já perguntava pro Samuel também que você atendeu alguns chamados essa semana para cancelamento do CCB Manha, né, Samuel? Você tem alguma coisa relacionada com isso? Se você viu o que é isso aí?

**Natan Rodrigues De Oliveira:** Acho que ele caiu, mas eu eu posso posso responder.

**Gabriel Da Costa Alves Junior:** Oh.

**Natan Rodrigues De Oliveira:** Aí, claro, ele ele complementa ali, né? Porque ele fez o atendimento de fato, mas a gente tem sim, tá? A gente tem point tanto para cancelar quanto para finalizar. Esse finalizar ele era importante. Eu o cancelar eu não sei se ele é tão importante assim, porque se a gente cancela um contrato também já cancela a mãe dele, né? Então acho que esse até foi mais um uma coisa mais que eu coloquei ali por precaução, mas esse que é o principal que é o finish, que a gente não tem fluxo de negócio hoje para fazer isso acontecer de maneira automática.

  
  

### **00:24:58**

  

**Natan Rodrigues De Oliveira:** Aí tem um end point aqui para fazer o finish. Ah, e uma uma coisa importante, eh, por exemplo, não sei se a gente já precisou fazer isso,

**Gabriel Da Costa Alves Junior:** Oh.

**Natan Rodrigues De Oliveira:** mas se a gente precisar cancelar a filha, se for uma filha first loan, ela também cancela a mãe, porque todo o cancelamento cai naquele cancel state. Aí o cancel state vai cancelar a mãe porque ela é primeira filha.

**Gabriel Da Costa Alves Junior:** O cancelamento de uma filativa, tá? Eh, cancela a mãe. Eh, ah, independente de se ativa não, né? Se o cancelamento de não tem que ser ativa para ter outros outros CCBs lírios. Ele cancela automaticamente os outros CCBs irmãos, digamos assim também.

**Natan Rodrigues De Oliveira:** Não, esse case a gente não tem, mano. Porque assim, quando quando uma quando uma um cartão, não, perdão, um contrato tá ativo, ele não pode ser cancelado, pelo menos aqui em contracts, né? Aí eu acho que o cancelamento é mais a finalização. Aí seria o finish mesmo.

**Gabriel Da Costa Alves Junior:** Tá bom. É, é, é.

  
  

### **00:26:15**

  

**Gabriel Da Costa Alves Junior:** Tá. Você você tem que estar ativo para ter irmãos e você não cancela se estiver ativo. É, não vai ter esse cenário. Então

**Natan Rodrigues De Oliveira:** Ja. assim, tem o é se tiver irmão,

**Gabriel Da Costa Alves Junior:** mesmo,

**Natan Rodrigues De Oliveira:** é porque já passou um tempo ali, né? Então já é um contrato consolidado. Mas se for um contrato único, que, por exemplo, o cliente desistiu, que já aconteceu, inclusive, acho que a Samuel já atendeu um caso desse, aí teria teria que ser o finish

**Gabriel Da Costa Alves Junior:** é porque o que eu tenho,

**Natan Rodrigues De Oliveira:** aqui.

**Gabriel Da Costa Alves Junior:** que a gente tem mais contato agora é a da nova esteira, que você na hora lá você fala se você quer incluir cartão ou não. Então não,

**Natan Rodrigues De Oliveira:** Sim.

**Gabriel Da Costa Alves Junior:** então é é é paralela.

**Natan Rodrigues De Oliveira:** Amen.

**Gabriel Da Costa Alves Junior:** ali, né? Instantâneo também. Então a gente pode,

**Natan Rodrigues De Oliveira:** Sì.

**Gabriel Da Costa Alves Junior:** então a gente presume que o CCB do cartão só vai primeiro resolve tudo do dia de alto.

  
  

### **00:27:12**

  

**Gabriel Da Costa Alves Junior:** fica ativo primeiro o contrato para depois resolver do

**Natan Rodrigues De Oliveira:** É, então um ponto importante, ô, ô, Gabriel,

**Gabriel Da Costa Alves Junior:** cartão.

**Natan Rodrigues De Oliveira:** é que o cartão ele é um contrato, tá? Ele não é uma CCB em si. O que vira CCB é se o cliente não paga uma fatura. Por isso que eu tô falando que isso acontece depois, porque ainda tem que ter um tempo pro pro próprio cliente receber o cartão

**Gabriel Da Costa Alves Junior:** Hum.

**Natan Rodrigues De Oliveira:** dele, né? Ativar o cartão dele, usar a fatura, gerar uma fatura e ele não pagar a fatura.

**Gabriel Da Costa Alves Junior:** Aí vira uma dívida,

**Natan Rodrigues De Oliveira:** Então tem um tempo,

**Gabriel Da Costa Alves Junior:** tá certo?

**Natan Rodrigues De Oliveira:** né?

**Gabriel Da Costa Alves Junior:** Faz sentido. Faz sentido. Tá bom.

**Natan Rodrigues De Oliveira:** Beleza, fechou. Rei, você quer mandar aí sobre a assinatura?

**Gabriel Da Costa Alves Junior:** Beleza.

**Renata Dias Batista:** Claro. Eu mais tô querendo hoje é apresentar alguma coisa.

**Natan Rodrigues De Oliveira:** acordou pensando nisso, né? Nossa, que vontade de apresentar uma coisa.

  
  

### **00:28:10**

  

**Natan Rodrigues De Oliveira:** Yeah.

**Renata Dias Batista:** Exatamente. Eh, aqui a gente tem, deixa eu mostrar aqui primeiro o que que mudou.

**Gabriel Da Costa Alves Junior:** ansiosa.

**Renata Dias Batista:** a gente tem eh agora eh essa tela aqui que Autoecity fez, que aqui ele é possível você alterar os valores. Eh, não sei, não mexi, mas eh você pode mexer aqui, né, na sua proposta e tudo mais antes de de confirmar e seguir aqui. É, então aqui só só para vocês darem uma olhadinha mesmo que é uma tela boa de se ver. Então aqui quando a gente começa a já gerou o contrato. Eh, e aí nessa parte aqui ele tá fazendo, é, né, é por trás aqui o o chamando o o barra barra e signatures, que é para poder chamar lá na no SGM, para poder eh criar tudo ali na ClickSign. Eh, aqui a gente tem, né, os três aqui a gente pode assinar. Eh, aqui a gente por enquanto a gente eh recebeu o o meu celular nem tá aqui. Eh, recebeu o o link de assinatura enquanto a gente tava ali naquela carregando a primeira tela ali, onde a gente faz cria contrato, né? Então, para chegar mesmo o SMS, a gente tem que fazer aqui o reenviar.

  
  

### **00:29:57**

  

**Renata Dias Batista:** Então isso é uma coisinha que a gente ele já ainda tá conversando ali para poder eh melhorar essa parte aqui. Eh, no e-mail também acaba chegando dois, então chega ali o o link de assinatura, que é o que a gente envia primeiro, e depois que chega em token. Então, eh, é bom saber aqui, a gente ainda não resolveu e, e provavelmente depois quando, eh, começar a usar mesmo já vai, deve est resolvido, mas por enquanto tá essa um pouco essa divergência aqui. E aí, então eu vou mostrar aqui. A gente começa com o o step do orquestrador, ele eh tem esse esseador tem esse step que é o proposo review, que é aquele lá que libera a primeira tela que que eu mostrei para vocês. sobre os steps, quando a gente tem aqui o customer, eles são de front end, então eles têm realmente interação ali com o customer e os outros eles são que acontecem ali no backend de alguma forma ali para, né, automaticamente eh, e com algumas intervenções ali, mas ele é de back end. Então aqui a gente mostra pro CJ web que a gente, né, já pode mostrar essa tela. Então ele libera, eh, e vai indo aqui. A gente vai invocar a tela, aquela que eu mostrei, e ele faz um complite para poder continuar o resto.

  
  

### **00:31:28**

  

**Renata Dias Batista:** Quando ele dá o propos review, eh, customer complete, a LAP vai a lá, a o orquestrador vai ver lá e vai colocar mesmo o seguinte step, que aqui realmente a gente começa com o contracts. É, então a gente vai fazer aqui o contract generation automatic, ele vai fazer aquele barrac e então ele vai criar aqui o contrato como draft e

**Gabriel Da Costa Alves Junior:** Ja.

**Renata Dias Batista:** vai saldar lá no o plataforma ID dele na na. Eh, e aí enquanto isso, né, o contracts vai mudar aqui de draft para proposit. Eh, e depois disso a gente vai chamar aqui o o SGM. E aí já vai criar aquela a segunda tela lá. Com isso a gente tem o contract eh generator automatic e completed. Então a gente pode vir pro próximo. Eh, enquanto aí tem outra questão, enquanto esse aqui ele já o já foi, a gente tem o contract signatory confirmation e automatic e o eh contract signatory customer e em paralelo os dois. Por quê? A Click Sign, a gente vai ter o contature customer, OK? o cliente assinou, mas ah, a gente tem que esperar a Click dar o OK dela para poder a a gente conferir que

**Gabriel Da Costa Alves Junior:** M.

**Renata Dias Batista:** eles processaram tudo certinho e a gente não tem uma assinatura que lá não existe.

  
  

### **00:32:58**

  

**Gabriel Da Costa Alves Junior:** Угу.

**Renata Dias Batista:** Eh, então o CJ web vai ouvir aqui o contignature customer como pendar aqui aquela eh tela que eu mostrei para vocês do bar/ barra assinatura contrato lá. Eh, o CJ, ele vai colocar aquele iframe ali e da Click Sign na tela. Quando assinar, a gente vai dar o o complete. E aí a gente vai ter a primeira parte que é o contraxinatory customer eh completed. Enquanto isso a gente vai eh aguardar o SGM lá, enviar o eh ouvir o web hook e enviar aqui pro para pro contracts que que foi assinado. E aí o cont você vai marcar lá como como assinado. E aí o o Autoequity vai est ouvindo ali e vai completar o signature eh confirmation automático como completed. Então a gente tem essa parte aqui em paralelo como andando dois steps eh juntos. Eh, aí aqui é a emissão. Então a gente quando ele der lá que o contract eh eh signatura e os dois foram foram completed eh o orquestrador vai dar esse esse step aqui que é o contracts automatic. Eh, e aí ele vai fazer lá a toda a cadeia que a gente já faz. Então, a gente vai chamar aqui eh o barra e vai mudar aqui o contrato de signet para iset.

  
  

### **00:34:41**

  

**Renata Dias Batista:** Eh, e aí ele vai ser processado ali eh, assim, eh, de forma assíncrona eh com o banquinho. A gente vai, né, fazer todo aquele passo lá de, eh, que a gente faz para poder ativar o contrato.

**Gabriel Da Costa Alves Junior:** M.

**Renata Dias Batista:** Eh, então a gente espera ali as confirmações e tudo mais e depois a gente eh ele vai marcar aqui o contrato comative e aí o o Autoequ vai fechar esse step aqui e aí a gente vai eh conseguir ir aqui pra próxima fase, que aí já é a parte lá de de onboarding eh do contrato, né, que vai pra frente lá para desembolso e tudo mais. Hã, aqui alguma questão ficou? Eu passei aqui os passos mais, mas para ficar visualmente mais tranquilo de ver do que os outros desenhos. Então, acho que eh assim dá para entender um pouquinho melhor. Hum. Mas se tiver alguma dúvida, tranquilo.

**Gabriel Da Costa Alves Junior:** Ficou lindo. Dá para entender tudo. no na fase TR ali, no segundo passo ali, o CJ web detecta o signature customer pending. Eh, isso é o gatilho que informa que os o documento está pronto para ser assinado na Click Sign. Logo a gente pode integrar, mostrar ali o iframe, imagino eu,

  
  

### **00:36:16**

  

**Renata Dias Batista:** Isso.

**Gabriel Da Costa Alves Junior:** que é o que acontece durante aquele loading lá.

**Renata Dias Batista:** Uhum.

**Gabriel Da Costa Alves Junior:** Eh, como é que você sabe como é que o CJ web detecta é um polling, ele recebe um evento de alguma forma?

**Renata Dias Batista:** Ele vai fazendo um pull mesmo lá no banco para poder ver se a gente já tem a a o provider ke provider ke é que aí a gente então a gente vai buscando então eh eh enquanto,

**Gabriel Da Costa Alves Junior:** Так.

**Renata Dias Batista:** né, nos passos ali do SGM eh quando o contrato tá ativo e tudo mais, ele vai popular esse dado e aí ele vai procurando a tela já se já tem já tem até ele ter essa informação e aí conseguir montar a tela.

**Gabriel Da Costa Alves Junior:** Tá. Hum.

**Samuel Cezar Da Silva Chagas:** Ô, Renato,

**Gabriel Da Costa Alves Junior:** E e mas pode falar

**Samuel Cezar Da Silva Chagas:** ali, opa, foi mal. Vai lá, Gabriel, depois eu eh ali naquela fase quatro de emissão que de fato a application é gerada no banquinho e ocorre toda aquela questão de solicitar o pagamento. É, é na fase final ali, né?

**Renata Dias Batista:** Isso. Eh, no nosso barra do do cont.

**Samuel Cezar Da Silva Chagas:** Esse aqui vai ser o gatilho para criação do application.

  
  

### **00:37:23**

  

**Samuel Cezar Da Silva Chagas:** Então, beleza.

**Gabriel Da Costa Alves Junior:** na tela de assinatura do contrato, a gente viu ali, né? Eh, nesse caso, nesse seu teste foi o envio pro SMS do token. Existe alguma, alguma previsão, não sei, que já existiu também do cliente ele selecionar um um outro canal, o próprio cliente selecionar um outro canal para poder receber o token?

**Renata Dias Batista:** Hum. Não, acho que hoje as as BUUS é que decidem. Então, consignado, por exemplo, manda por e-mail e Autoecut manda pro pro SMS. Eh, existe na Clix algumas outras opções, por exemplo, eh, WhatsApp, mas não é um canal que a Acreditas eh assume como, né, viável agora. Então, eh, tem só essas duas possibilidades, que é o SMS e o

**Gabriel Da Costa Alves Junior:** Tá.

**Renata Dias Batista:** e-mail.

**Gabriel Da Costa Alves Junior:** Por que que eu pergunto? Eh, a gente já atendeu alguns vários chamados de pessoas que então é a BU que determina, né? Vamos saber disso, que qual é o canal que a pessoa vai receber o Não sei se ela escolhe também se vai receber o token e o antigo link, que agora não vai precisar mais.

  
  

### **00:38:46**

  

**Gabriel Da Costa Alves Junior:** Eh, mas eh os assinantes eles têm telefone e e-mail cadastrado. Às vezes o link vem no e-mail e o token vem no SMS. Eh, só que a gente atendeu alguns casos que a pessoa não recebia de jeito nenhum, diz ela, por SMS a gente teve que trocar para ser enviado por e-mail token, por exemplo. Isso direto na Click, né? Entrar lá e fazer a operação.

**Renata Dias Batista:** Mhm.

**Gabriel Da Costa Alves Junior:** Aí por isso eu perguntei se existe um se tem uma se já tocaram no assunto, por exemplo, de poder do cliente poder fazer essa troca de alguma forma. Isso se o backend do SGM puder também mandar esse comando pro click que eu não sei se tem essa integração. A gente só faz direto no Click quando

**Renata Dias Batista:** Eh,

**Gabriel Da Costa Alves Junior:** precisa.

**Renata Dias Batista:** eu uso a tela aqui da API. E aí aqui, ó, os signatários na hora de criar. Bom, aqui, ó, campos regras, a gente já tem aqui essa parte fixa. Então, eh, a regra é essa aqui, ó. Então, a o primeiro aviso, então, quando a gente cria o contrato, a gente tem essas possíveis aqui.

  
  

### **00:40:00**

  

**Renata Dias Batista:** Então, ele sempre vai ir. Eh, hoje a gente na na no Encontrax a gente trata tudo como uma só até então. Então, se a BU manda que quer eh pelo SMS, então a gente tudo que é possível de SMS a gente vai fazer. Então, o primeiro aqui vai ser definido ali, mas os outros eles tá vendo que ele já tem o padrão aqui de e-mail, então a o lembrete já vai por e-mail sempre. E quando ele assinar e e fechar ali o documento também vai vir o comprovante ali pelo e-mail. Então aqui a gente tem essa possibilidade eh de fazer de fazer essa troca, né? Mas eh e aí também é possível lá, pelo que você falou, né, na plataforma, mas é só nessa parte aqui que é o primeiro link que a gente tem essas essas opções. No resto é tudo pelo pelo e-mail mesmo. E aí tem essa questão do de às vezes chegar, não chegar que sai é pelo menos do que eu li ali da documentação e tudo mais, é olhar spam,

**Gabriel Da Costa Alves Junior:** Так.

**Renata Dias Batista:** eh, olhar algumas outras coisas ali, é quase como que se eles sempre mantam e o cliente aqui não não achou de alguma forma ou bloqueou o recebimento.

  
  

### **00:41:10**

  

**Gabriel Da Costa Alves Junior:** Ja.

**Renata Dias Batista:** Então, por exemplo, e-mail, já trabalhei com e-mail e tem alguns IPs que são bloqueados, então pode ser que a Clixime esteja mandando e tudo mais, mas é uma coisa bem mais técnica do que só não recebendo, sabe?

**Gabriel Da Costa Alves Junior:** Entendi. E depois que cria esse signatário, não se edita por

**Renata Dias Batista:** Dá, dá,

**Gabriel Da Costa Alves Junior:** API.

**Renata Dias Batista:** dá para editar, criar. Deixa eu ver detalhes. Eh, não tem, né? Editar. A gente não precisou fazer não, né? São só esses, esses aqui mesmo. Então a gente consegue só criar e excluir. Parece que não tem jeito de pela via

**Gabriel Da Costa Alves Junior:** Tá bom.

**Renata Dias Batista:** não.

**Gabriel Da Costa Alves Junior:** Eh, né? É porque no, em alguns casos a gente precisou entrar na click sign e mudar lá, ó. Vai tá como SMS geralmente mesmo. Muda para e-mail.

**Renata Dias Batista:** Uhum.

**Gabriel Da Costa Alves Junior:** Aí a pessoa consegue receber o o token, por exemplo,

  
  

### **00:42:15**

  

**Renata Dias Batista:** Uhum. Mas o o token vai, se ela recebeu, por exemplo,

**Gabriel Da Costa Alves Junior:** aí

**Renata Dias Batista:** o o link, muito provavelmente ela também vai conseguir receber o token porque já vai ali para aquele mesmo canal. Não vai ter

**Gabriel Da Costa Alves Junior:** é, mas já atendemos alguns casos que pessoa fala:

**Renata Dias Batista:** diferença.

**Gabriel Da Costa Alves Junior:** "Não, é, também não entendo, mas você não recebeu o link?" e recebi, mas o token não tá. Olha no spam, não acha, a gente fala:"Tá, a gente muda e tenta de novo." Aí ela consegue.

**Renata Dias Batista:** É, a própria Clix não tem um um posicionamento,

**Gabriel Da Costa Alves Junior:** Eh,

**Renata Dias Batista:** né, uma uma resposta para isso, alguma alguma coisa. fora o o notificar de novo,

**Gabriel Da Costa Alves Junior:** Uhum.

**Renata Dias Batista:** né?

**Gabriel Da Costa Alves Junior:** Maravilha. Eh, porque até teve uma uma conversa da possibilidade da gente incluir no backoffice algumas funções em relação à assinatura para facilitar atendimento de problemas quando a pessoa diz que não recebe. Era mais em relação ao quando ela ainda recebe o link, que com assinatura em tela isso não vai ser mais necessário.

  
  

### **00:43:28**

  

**Gabriel Da Costa Alves Junior:** Glória. Mas eu não sei quando é que a assinatura em tela ainda vai ser um padrão para todas as para todos os produtos, né, que ainda vão ter que migrar pra nova esteira. Então é bem possível que a gente ainda precisa implementar no backofice, nem que seja o só o a exibição do link pra pessoa pra gente poder enviar por WhatsApp da Creditas, não o WhatsApp do da Click que tem um plano diferente e é

**Renata Dias Batista:** Uhum. É, já que a gente tem as informação no banco, né, fica mais tranquilo ali de liberar essas informações e facilitar. Uma coisa que ajudaria mesmo trocar,

**Gabriel Da Costa Alves Junior:** А

**Renata Dias Batista:** né, conseguir mexer e

**Natan Rodrigues De Oliveira:** Não,

**Renata Dias Batista:** tal.

**Natan Rodrigues De Oliveira:** mas acho hoje a gente já faz isso lá em Auto Equit, se eu não tô enganado, só que é para Auto Equit esteira antiga, né? A gente já libera ali os links de assinatura, tal, e eles fazem a integração com WhatsApp, mas eu acho que no backoffice a gente ainda não tem, né? Teria que talvez implementar no backoffice da nova esteira. É isso que você tá comentando, né?

**Gabriel Da Costa Alves Junior:** É no backoffice para ser mais atendido por qualquer pessoa.

  
  

### **00:44:38**

  

**Natan Rodrigues De Oliveira:** Sim.

**Gabriel Da Costa Alves Junior:** Não tão não precisa ser técnico,

**Natan Rodrigues De Oliveira:** E aí não ficar engenharia,

**Gabriel Da Costa Alves Junior:** não pode ser um consente.

**Natan Rodrigues De Oliveira:** né? É, eu também acho que não é um ponto da engenharia não.

**Gabriel Da Costa Alves Junior:** Exatamente. Eh, esse link, o link que era enviado pra pessoa, o link de assinatura. Vocês conhecem as regras desse link? eh se ele tem um tempo de inspiração, se algum tipo de acesso possa pode invalidar esse link,

**Renata Dias Batista:** M.

**Gabriel Da Costa Alves Junior:** porque não sei se talvez você tenha você me me complemente aí, Samuel, mas a gente já viu vários momentos assim que a gente pega o link, o link tá funcionando, depois a gente já entra de novo, depois de um tempo ele dá not found.

**Samuel Cezar Da Silva Chagas:** Isso, exatamente. Teve alguns casos desses mesmo. E aí a gente tem que entrar na click, eh, reenviar ali um lembrete pro cliente e aí nesse lembrete parece que o link volta a ficar válido de novo ou um novo link é gerado e o cliente consegue assinar. Mas de fato tem alguns casos que o cliente entra no primeiro momento, consegue ver a tela para assinar, desiste e ele vai entrar daí algumas horas depois.

  
  

### **00:45:50**

  

**Samuel Cezar Da Silva Chagas:** e já já é retornado para ele um 404 ali, sabe? Estranho, né? Por isso que a gente ficou nessa desconfiança. Talvez o link eh fique visível durante algumas horas. Se o cliente não faz nada, ele meio que é invalidado e só quando é enviado um lembrete que ele é disponibilizado de novo. Por isso que surgiu essa dúvida, sabe? Nossa, agora eu não lembro se era autoe ou se era benefícios.

**Gabriel Da Costa Alves Junior:** Não vou lembrar.

**Samuel Cezar Da Silva Chagas:** Não lembro, cara. muito, muito atendimento e já tem alguns dias que aconteceu o último, né? O próximo que acontecer vamos gravar ele e compartilhar com vocês para vocês verem. Mas isso acontece vez ou outra, né?

**Renata Dias Batista:** Eh, é, não deveria acontecer de de asirar antes, porque existe ali um lugar onde a gente coloca ali a data, o tempo, né, para de assinatura. Então, acho que ali a gente tá usando ali os s dias, se eu não me engano. Eh, e depois disso a gente inspira.

  
  

### **00:46:51**

  

**Renata Dias Batista:** Eh, mas antes disso, né, tipo, eh, assinar, abrir e depois abrir de novo, já não é um um comportamento padrão assim. Então, a gente tem a data de validade dele, mas eh se abriu antes, deveria abrir quantas vezes necessário, né? Não sei dizer.

**Samuel Cezar Da Silva Chagas:** Uhum.

**Renata Dias Batista:** M.

**Samuel Cezar Da Silva Chagas:** É, é o que eu achava também,

**Gabriel Da Costa Alves Junior:** Так.

**Samuel Cezar Da Silva Chagas:** mas às vezes tem alguns que que dão uma bugada.

**Natan Rodrigues De Oliveira:** Eh,

**Samuel Cezar Da Silva Chagas:** Pode ser até lá do click sign

**Natan Rodrigues De Oliveira:** provável, inclusive.

**Samuel Cezar Da Silva Chagas:** também.

**Natan Rodrigues De Oliveira:** Então, eu tinha perguntado se era cliente autoecity, porque o o e-mail de benefícios ele vem com um link meio que padrão para poder acessar esses documentos para assinatura. O link de autoecity, ele vem com quer parâmetro token. Aí eu não sei se pode ser isso, né? Se, por exemplo, quando aquele token ele é invalidado e aí o cliente tenta acessar de novo, tal, se tem algum problema com isso, né?

**Samuel Cezar Da Silva Chagas:** M.

  
  

### **00:47:46**

  

**Natan Rodrigues De Oliveira:** Aí eu pensei que talvez podia ser isso.

**Renata Dias Batista:** né? É,

**Natan Rodrigues De Oliveira:** Так.

**Renata Dias Batista:** então aí a gente já sabe que é o prazo de 4 horas, então depois de 4 horas se ele tentar eh ir de novo aí só com outro link. Então, realmente, eu não tinha pensado no token que vem junto.

**Samuel Cezar Da Silva Chagas:** Pode ser então,

**Natan Rodrigues De Oliveira:** Boa.

**Samuel Cezar Da Silva Chagas:** hein?

**Gabriel Da Costa Alves Junior:** Vou prestar atenção nisso na próxima, mas faz sentido.

**Natan Rodrigues De Oliveira:** Porque boa faz sentido porque aí porque

**Samuel Cezar Da Silva Chagas:** É, é verdade. Uma boa pista.

**Natan Rodrigues De Oliveira:** aí o o link que a gente libera pelo end point ele é sem token, até porque a gente não tem acesso ao token, claro, mas o link que a gente libera ali pelo end point, ele é sem token. Aí, eh, o link da Click Sign, Renata, pode até me corrigir, ele é meio que assim, é, é um link padrão e aí a gente só insere o provider key. Então, em teoria, se aquele provider que ele ainda não foi inspirado, ele poderia assinar a qualquer momento. Aí eu fiquei pensando nisso porque se for auto equity, pode ser a questão do token mesmo. Mas fechou. Só para acrescentar aqui.

**Samuel Cezar Da Silva Chagas:** Próxima a gente vai olhar com mais detalhe aqui.

**Renata Dias Batista:** É, tem uma trad ali que a gente colocou que tem um exemplo. Deixa eu ver se tem aqui ainda na minha mão. Acho que não tem, mas depois eu eu acho a imagem do e mando ali para vocês. Mas é realmente é igual o Natã falou ali, tem o E aí é uma questão ali de canal mesmo, né? Então SMS funciona diferente.

**Samuel Cezar Da Silva Chagas:** Beleza.

**Gabriel Da Costa Alves Junior:** Maravilha.

**Renata Dias Batista:** Então isso tudo sem mais

**Samuel Cezar Da Silva Chagas:** Ach,

**Renata Dias Batista:** dúvidas.

**Gabriel Da Costa Alves Junior:** Cara, obrigado, pessoal. Muito muito esclarecedor.

**Natan Rodrigues De Oliveira:** Valeu,

**Renata Dias Batista:** Nada para nós, gente. Qualquer coisa só chamar.

**Samuel Cezar Da Silva Chagas:** valeu, pessoal.

**Gabriel Da Costa Alves Junior:** Bom trabalho.

**Samuel Cezar Da Silva Chagas:** Obrigado aí pelo trabalho,

**Maicon Barbosa Fiuza:** Gente,

  
  

### **A transcrição foi encerrada após 00:49:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
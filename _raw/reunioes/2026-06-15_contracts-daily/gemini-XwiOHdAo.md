# ð Observações  

 jun. 15, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MTVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?usp=drive_web&tab=t.tz64p2olbpxm) 

  
  

### Resumo

Reunião abordou atualizações operacionais, ajustes técnicos em fluxos de assinaturas e o planejamento de entregas críticas.  
  
**Ajustes técnicos e operacionais**  
A equipe discutiu atualizações no Google Meet e resolveu dificuldades de atalhos no Mac. Foi decidido habilitar o cancelamento de débitos apenas para contratos em estado de rascunho.  
  
**Progresso de integrações e ferramentas**  
O fluxo de assinatura e os webhooks aguardam liberações. A equipe documentou processos da ClickSign e iniciará adaptações na interface da Lápita para testes futuros.  
  
**Otimizações e cronograma**  
A equipe planeja liberar o componente de vistoria não bloqueante para aumentar conversões. As entregas de assinaturas e ajustes estão estimadas para conclusão entre os dias 24 e 25.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Ajustar PR de Cancelamento: Realizar ajuste no pull request para permitir o cancelamento de contratos no estado de rascunho.
  - \[O grupo\] Responder Formulário AI Factory: Preencher formulário sobre o uso de ferramentas solicitado pelo time de AI Factory.
  - \[Natan Rodrigues De Oliveira\] Atualizar Interface Lápita: Realizar alterações na interface conforme a implementação atualizada para garantir alinhamento.
  - \[Maicon Barbosa Fiuza\] Compartilhar Documentação: Enviar documentação sobre o processo de cadastro de signatário no canal para revisão da equipe.
  - \[O grupo\] Realizar Treinamento Obrigatório: Concluir o novo treinamento obrigatório disponibilizado pela empresa.
  - \[Guilherme Malinski\] Alinhar Entregas com Tati: Realizar reunião de alinhamento com Tati sobre prazos de entregas de contratos e assinatura automática.
  - \[Ronaldo Dias\] Testar Atalho de Bloqueio: Verificar funcionamento do comando para bloqueio de tela no Mac durante o horário de almoço.
  - \[Renata Dias Batista\] Corrigir URL de Assinatura: Verificar método para implementação e correção da URL de assinatura em tela.

  
  

### Detalhes

  - **Alterações no Google Meet e Navegadores**: Renato Filippelli, Erika Miwa Takahama e Ronaldo Dias discutem mudanças nos sons de notificação do Google Meet, notando que o padrão de áudio mudou recentemente para alguns participantes ([00:00:00](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.3do3xn5xfvub)). Henrique Luiz Sousa menciona que utiliza o navegador Arc, que é baseado no Chrome, e que essas atualizações eventualmente chegarão ao seu navegador ([00:02:18](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.fv0buuez5cf8)). Erika Miwa Takahama e Ronaldo Dias também comentam sobre atualizações de software e expressam insatisfação com mudanças visuais recentes no iOS ([00:03:11](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.fghy2m7fc0yc)).
  - **Dificuldades com Atalhos no Mac**: Ronaldo Dias relata dificuldades em adaptar-se aos atalhos de teclado do Mac, especificamente para bloquear a máquina, comparando-o com a sua experiência anterior no Linux ([00:04:01](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.airo1gggzbbo)). Após uma discussão sobre os comandos corretos, Henrique Luiz Sousa sugere o atalho "Command + Control + Q", enquanto Erika Miwa Takahama sugere configurar cantos ativos na tela para realizar o bloqueio ([00:04:51](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.jtzo3bqxhpti)).
  - **Atualização no Código para Cancelamento de Débitos**: Maicon Barbosa Fiuza apresenta um "code review" para permitir cancelamentos em situações de débitos, corrigindo um bug anterior. O grupo discute a distinção entre o estado de "rascunho" (draft) e "assinado" (signed) ([00:06:45](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.v86xgp42hnon)). Natan Rodrigues De Oliveira e Guilherme Malinski concordam em habilitar o cancelamento para o estado de rascunho, mantendo a restrição para contratos já assinados por questões de segurança e operacionalidade, deixando a possibilidade de revisão futura para o estado assinado ([00:08:42](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.rkoi6ly040h2)).
  - **Progresso do Fluxo de Assinatura e Webhooks**: Renata Dias Batista atualiza o grupo sobre os testes do fluxo de assinatura, informando que os contratos estão passando, mas que ainda há pendências com a URL de assinatura e a configuração de webhooks em produção, aguardando liberação de chamados ([00:10:35](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.fbkjna85t4zk)).
  - **Interface e Integração Lápita**: Natan Rodrigues De Oliveira informa que criará um cartão para representar as adaptações necessárias na interface da Lápita, baseadas em discussões recentes. Após essas adaptações, a equipe de "AI Factory" iniciará testes de integração para validação ([00:11:38](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.l22oj9gqtnf7)).
  - **Documentação e Acesso de Administrador no ClickSign**: Maicon Barbosa Fiuza documentou o processo de registro de signatários e abriu um chamado para obter acesso de administrador na conta da ClickSign, necessário para as configurações. A equipe, incluindo Ronaldo Dias e Henrique Luiz Sousa, esclarece que a solicitação de permissão de administrador está sendo tratada via IAM ([00:12:45](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.1lfc9fc6dz70)).
  - **Feedback para a AI Factory**: Natan Rodrigues De Oliveira solicita que os participantes respondam ao formulário enviado na semana anterior, que busca coletar feedbacks sobre o uso das ferramentas fornecidas pelo time da AI Factory ([00:14:58](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.v8e1l25loz08)).
  - **Instabilidade na Plataforma ClickSign**: Henrique Luiz Sousa reporta instabilidades recentes na plataforma ClickSign e informa que a equipe está em contato com o suporte para solucionar o problema. Ronaldo Dias faz uma observação sobre o CTO da ClickSign, mencionado como Mameli, um ex-colega de trabalho ([00:14:58](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.v8e1l25loz08)).
  - **Novo Treinamento Obrigatório**: Ronaldo Dias comunica aos demais participantes que um novo treinamento obrigatório foi disponibilizado e recomenda que todos realizem a atividade para evitar pendências ([00:16:55](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.1to6747nmjeh)).
  - **Desempenho e Vendas do Autocit**: Ronaldo Dias comenta sobre o progresso das vendas do novo Autocit, observando que a remoção de uma trava de segurança contribuiu para o fluxo. A equipe discute a percepção de que há maior volume de conversões nos finais de semana, embora sem confirmação causal definitiva ([00:17:57](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.mh5bghjhp8ww)).
  - **Otimização do Componente de Vistoria**: Ronaldo Dias explica que o componente de vistoria causa uma fricção na jornada do cliente, com um tempo de espera médio de 120 segundos. A equipe planeja liberar uma versão não bloqueante deste componente até o final do mês, com a expectativa de aumentar a conversão de clientes ([00:19:40](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.hq673hiti0o5)).
  - **Manutenção de Flags de Código**: Renato Filippelli levanta a questão sobre a remoção da "feature flag" usada para a trava de segurança no contrato. Henrique Luiz Sousa sugere manter o código por um período adicional como medida de segurança, aguardando a passagem de cerca de dez contratos antes da remoção definitiva ([00:20:59](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.zeib9lpu911)).
  - **Planejamento de Entregas e Cronograma**: Guilherme Malinski coordena com a equipe as estimativas para a conclusão das tarefas de assinatura em tela e ajustes para perfis de CCB mãe, visando alinhar as expectativas com Tati e Gabi. A equipe estima concluir as entregas entre os dias 24 e 25 do mês, garantindo que a funcionalidade esteja pronta para a implementação nos novos fluxos ([00:22:11](https://docs.google.com/document/d/1XEHmTo5FTmoh5SCOXT4fjPWixlndRg0-I9uXwiOHdAo/edit?ouid=108913238464406425154#heading=h.ikacirmzhowa)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=GNwPIQvp4whg7cU7-dUnDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 15, 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

  

**Erika Miwa Takahama:** Yeah.

**Renato Filippelli:** Oi.

**Erika Miwa Takahama:** Oi, bom dia. Ja.

**Renato Filippelli:** Mudou o som do do Google Meet para mim. Faz um tempo que uma semana que não entra. Agora tá um barulhinho diferente quando entra tá entra na agenda, sabe?

**Erika Miwa Takahama:** Para mim ainda tá aquele sininho lá. Tr.

**Renato Filippelli:** É, então mudou essa semana para mim só.

**Erika Miwa Takahama:** Sério? Não, o meu tinha isso faz tempo, eu acho.

**Renato Filippelli:** Ah, é.

**Erika Miwa Takahama:** Acho que sim.

**Renato Filippelli:** Deixa eu ver se alguma configuração.

**Renata Dias Batista:** Bom dia, gente.

**Maicon Barbosa Fiuza:** Bom dia,

**Renato Filippelli:** Bom

**Natan Rodrigues De Oliveira:** Bom

**Erika Miwa Takahama:** Bom dia.

**Renato Filippelli:** dia.

**Natan Rodrigues De Oliveira:** dia.

**Erika Miwa Takahama:** Quando vocês entram no meet de vocês,

**Maicon Barbosa Fiuza:** gente.

**Erika Miwa Takahama:** gente, faz um barulhinho de

**Natan Rodrigues De Oliveira:** Sempre fez,

**Erika Miwa Takahama:** sininho.

**Renato Filippelli:** Agora tá,

**Natan Rodrigues De Oliveira:** não? M.

**Renato Filippelli:** para mim tá fazendo o tum tum.

  
  

### 00:01:31

  

**Renato Filippelli:** Para mim tá fazendo uma nota. Eu não lembro como que era antes, mas é tum tum.

**Maicon Barbosa Fiuza:** Ali.

**Erika Miwa Takahama:** Para mim sempre foi a mesma coisa.

**Ronaldo Dias:** Vocês estão falando do som.

**Renato Filippelli:** Não,

**Ronaldo Dias:** Bom dia, gente.

**Maicon Barbosa Fiuza:** Угу.

**Ronaldo Dias:** Vocês estão falando do somit?

**Renato Filippelli:** é,

**Ronaldo Dias:** Gente,

**Renato Filippelli:** mudou aí.

**Ronaldo Dias:** eu mudou aqui também, mas eu achei, eu achei até que eu mudei de máquina,

**Renato Filippelli:** É,

**Ronaldo Dias:** aí mudou o som. Aí eu achei que era até do da máquina nova aqui que do Mac.

**Renato Filippelli:** não,

**Ronaldo Dias:** Deram o Mac. Eu sou do Linux,

**Renato Filippelli:** mas só o meu mudou.

**Ronaldo Dias:** gente. Fizeram um trem desse, eu? Não sei usar esse trem aqui,

**Erika Miwa Takahama:** Acho que o meu não mudou,

**Ronaldo Dias:** mas você tem que atualizar o Chrome, então.

**Erika Miwa Takahama:** então

**Ronaldo Dias:** Ou não faço melhor,

**Renato Filippelli:** Pode ser.

**Ronaldo Dias:** não atualize porque o som anterior é melhor.

**Maicon Barbosa Fiuza:** M.

**Renato Filippelli:** Como eu

**Erika Miwa Takahama:** pior que tá pendente mesmo de terminar a minha atualização no Chrome.

  
  

### 00:02:18

  

**Erika Miwa Takahama:** Pode ser isso.

**Renato Filippelli:** f

**Ronaldo Dias:** Mas sou só eu que tô incom Não, acho que não sou só eu. Já vi mais gente que preferiu o som antigo. Acho que o Svabel falou que preferiu o som antigo também, né?

**Renato Filippelli:** Ah, preferir é muito forte, mas assim, tô acostumando com o

**Ronaldo Dias:** Ah, pode ser. É, pode ser que seja costume.

**Renato Filippelli:** barulho.

**Ronaldo Dias:** Eu eu já estava acostumado com sonzinhos

**Renato Filippelli:** Como eu fiquei uma semana sem entrar em agenda,

**Ronaldo Dias:** anteriores.

**Renato Filippelli:** para mim, eu, caramba, já tô perdido entrando em agenda. Agora com barulhinho diferente, eu fico caçando o que que tá acontecendo aqui.

**Ronaldo Dias:** Ai,

**Henrique Luiz Sousa:** Que que mudou no Chrome?

**Ronaldo Dias:** os sons do MIT. Quer ver? Ó, vê se o seu tá

**Henrique Luiz Sousa:** Ah, não, o meu tá igual.

**Ronaldo Dias:** diferente.

**Henrique Luiz Sousa:** É que eu não uso Chrome, eu uso um outro navegador, chama Arc, mas ele é baseado no Chrome,

**Erika Miwa Takahama:** Mas

**Henrique Luiz Sousa:** então uma hora ele vai atualizar aqui também com isso.

**Ronaldo Dias:** Uma hora chega junto, né?

**Erika Miwa Takahama:** mudou,

  
  

### 00:03:11

  

**Henrique Luiz Sousa:** É,

**Ronaldo Dias:** Atualiza o motor.

**Erika Miwa Takahama:** mudou o barulhinho da de levantar a mão.

**Henrique Luiz Sousa:** é.

**Ronaldo Dias:** Sim. e chat mudou

**Erika Miwa Takahama:** Caramba,

**Ronaldo Dias:** tudo.

**Erika Miwa Takahama:** vou atualizar agora. Tô curiosa.

**Ronaldo Dias:** Aí aquela hora me atualizei e me arrependi.

**Erika Miwa Takahama:** A mesma coisa com glass do do iOS. Terrível esse glass. Me arrependi de ter atualizado.

**Guilherme Malinski:** Qu o qu? Aquele efeito transparente lá.

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** Não gostou?

**Erika Miwa Takahama:** eu não gostei não. A sensibilidade chora,

**Guilherme Malinski:** Achei da hora.

**Erika Miwa Takahama:** né? Porque o negócio como que lê o texto no naquele fundo

**Guilherme Malinski:** Eu adorei,

**Erika Miwa Takahama:** transparente?

**Guilherme Malinski:** achei bonitão.

**Erika Miwa Takahama:** Não, não é feio, mas assim não é funcional.

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** Só sei que travou muito o dia que eu atualizei. Meu meu iPhone não funcionava direito, tava esquentando. Nossa senhora.

  
  

### 00:04:01

  

**Ronaldo Dias:** Pô, gente,

**Guilherme Malinski:** Horrível.

**Ronaldo Dias:** tá, vocês estão Tô reclamando de barriga cheia e eu que tô tô dando contrtrol c conttrl V no Mac aqui e não tem é command porque eu tô usando eu tô usando meu teclado normal,

**Henrique Luiz Sousa:** Ah, você pegou o Mac agora,

**Maicon Barbosa Fiuza:** Nossa.

**Henrique Luiz Sousa:** Ronaldo?

**Ronaldo Dias:** né? Tipo,

**Henrique Luiz Sousa:** Aham.

**Ronaldo Dias:** e mano, não, eu toda hora eu tô apertando aqui,

**Guilherme Malinski:** Ora

**Ronaldo Dias:** não sai as coisas que eu quero, mano. Sofrimento, cara. Eu não,

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** Demorei 6 meses para costume.

**Ronaldo Dias:** eu não aprendi o atalho de teclado. Eu não aprendi o atalho de teclado para bloquear a máquina.

**Renato Filippelli:** Ah.

**Henrique Luiz Sousa:** Yeah.

**Ronaldo Dias:** no Linux, o Windows L bloqueia, não funcionou. Aí eu perguntei pro pro Cloud, o Cloud me falou que era comand Q, comand fechou minhas janelas, eu fui enganado pelo cloud. Aí agora eu fico apertando o botão de off, né, de power off da máquina, ele bloqueia a máquina. Eu ainda não descobri o atalho. Se alguém souber, aceito dicas de teclado para como é que eu bloqueio minha

  
  

### 00:04:51

  

**Erika Miwa Takahama:** Atalho de quê?

**Ronaldo Dias:** máquina.

**Erika Miwa Takahama:** Ah, eu tenho uma configuração que você coloca o mouse nos cantos da tela e aí ele já fecha, ele bloqueia sua tela.

**Ronaldo Dias:** Ah, eu preciso achar esse

**Henrique Luiz Sousa:** Ô, ô,

**Ronaldo Dias:** config.

**Henrique Luiz Sousa:** Ronaldo,

**Erika Miwa Takahama:** Eh,

**Henrique Luiz Sousa:** parece que é command, control e Q.

**Ronaldo Dias:** Ah,

**Renato Filippelli:** E que interno ou

**Erika Miwa Takahama:** aí vai lá.

**Ronaldo Dias:** então,

**Erika Miwa Takahama:** M.

**Ronaldo Dias:** ó, é que é interno.

**Renato Filippelli:** externo?

**Ronaldo Dias:** Que é interno.

**Henrique Luiz Sousa:** É,

**Ronaldo Dias:** Oi,

**Henrique Luiz Sousa:** é isso mesmo.

**Ronaldo Dias:** que que bugou na piada?

**Henrique Luiz Sousa:** Que é verdade?

**Ronaldo Dias:** Não vou testar agora porque Ah,

**Henrique Luiz Sousa:** Eu testei agora, acabou de de dar certo, viu?

**Ronaldo Dias:** mas aí eu vou ter que desbloquear de novo. Eu testo na hora do almoço. Vou fazer o teste.

**Henrique Luiz Sousa:** É, pô,

**Ronaldo Dias:** Se fechar meu Chrome,

**Henrique Luiz Sousa:** cadastra digital também aí.

**Ronaldo Dias:** eu te xingo, hein. Se fechar meu Chrome, eu te

**Henrique Luiz Sousa:** É,

**Ronaldo Dias:** xingo.

**Henrique Luiz Sousa:** cadastra o a sua digital também para fazer login mais rápido,

  
  

### 00:05:41

  

**Ronaldo Dias:** Ah, não, tá cadastrado isso.

**Henrique Luiz Sousa:** tá?

**Ronaldo Dias:** Eu, isso eu já fiz. Você já fiz,

**Henrique Luiz Sousa:** É boa.

**Ronaldo Dias:** mas estamos tô na luta aqui, gente,

**Henrique Luiz Sousa:** Não vai apertar control shift

**Ronaldo Dias:** tentando aprender.

**Henrique Luiz Sousa:** Q.

**Ronaldo Dias:** Aí eu vou lá, desliga o modo gráfico do do Mac. Eu nem sei se tem esse comando para desligar aqui,

**Henrique Luiz Sousa:** Não

**Ronaldo Dias:** mas deve ter.

**Henrique Luiz Sousa:** sei.

**Ronaldo Dias:** Ai, é comandol Q, certo?

**Henrique Luiz Sousa:** Isso. Agradecimentos ao Cloud por mais

**Ronaldo Dias:** Obrigado, hein? Para você ele explicou certo. Para mim ele não mandou o control, não. Ele mandou comand de Q só. E e eu saí fechando minhas janelas

**Henrique Luiz Sousa:** essa.

**Ronaldo Dias:** aqui. Fui trollado. Trollado pela Ya. Bullying artificial. Mas boa,

**Henrique Luiz Sousa:** Gente, bora para da quem puxa

**Ronaldo Dias:** turma.

**Guilherme Malinski:** Bora.

**Maicon Barbosa Fiuza:** Agora posso mandar pra gente aqui hoje

**Henrique Luiz Sousa:** hoje?

**Maicon Barbosa Fiuza:** compartilho. Tá aparecendo, gente?

**Guilherme Malinski:** Так.

  
  

### 00:06:45

  

**Guilherme Malinski:** Yeah.

**Maicon Barbosa Fiuza:** Boa.

**Henrique Luiz Sousa:** Sim.

**Maicon Barbosa Fiuza:** Deixa eu começar aqui no pequenas evoluções. Tem um code review que é permitir cancelamento no débits. A gente tava com um bugzinho nessa parte que antes, como tava no crente ouro, né, nunca tinha débitos. Então a gente acabou não pegando esse cenário de poder pedir para cancelar, né, como tivesse no rate débits. Aí a gente fez esse ajuste. Aí a gente agora tá mandando o reject nesse caso, subiu. Natão, deixou um comentário, Gui, e pra gente talvez começar a permitir cancelar também no draft state para ver se faria sentido, tipo, o cliente acabou de aceitar lá, mas ele mudar de ideia acontece isso do antes dele assinar, ele já mudar de ideia e querer refazer o contrato, né?

**Guilherme Malinski:** acontece,

**Maicon Barbosa Fiuza:** Tess,

**Guilherme Malinski:** acontece.

**Maicon Barbosa Fiuza:** tá?

**Guilherme Malinski:** Hoje a gente não permite cancelar nesse

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** estado,

**Maicon Barbosa Fiuza:** Não. Aí vou fazer esse ajuste aqui então nesse PR também que é coisa bem simples aí dá para colocar

  
  

### 00:07:45

  

**Guilherme Malinski:** tá?

**Maicon Barbosa Fiuza:** já.

**Guilherme Malinski:** Mas só uma dúvida, eh, é estranho, cara, não dá,

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** porque Autocot tava usando o cancelamento lá na época justamente por isso, cara, nesse nesse estado, antes do cliente

**Maicon Barbosa Fiuza:** Ah, então é que seria no primeiro status aqui do da nossa máquina,

**Guilherme Malinski:** assinar.

**Maicon Barbosa Fiuza:** né, que é o draft state, né? Real. Como é muito rápido ler as as transições na máquina de estado, aí o o posterior é esse cara dá, né? O D pode falar,

**Natan Rodrigues De Oliveira:** Não, boa. Não,

**Maicon Barbosa Fiuza:** gente.

**Natan Rodrigues De Oliveira:** eu acho que o o draft a gente pode cancelar porque o o contrato ainda tá em rascunho, né? Então acho que tanto faz, tanto fez. O ponto é o signed. Então, eh seria importante a gente saber se dá pra gente cancelar.

**Maicon Barbosa Fiuza:** M.

**Natan Rodrigues De Oliveira:** Hoje a gente não permite, tá? Quando, eh, depois que o cliente assinou, porque, enfim, quando eh quando o cliente assinou, a gente já direciona paraa solicitação de pagamento, já vai para scd e tudo mais, né?

  
  

### 00:08:42

  

**Natan Rodrigues De Oliveira:** Mas aí a gente queria saber se eh para esse estado a gente tem que permitir o cancelamento para que seja gerado outro contrato.

**Guilherme Malinski:** Cara, é que esse processo que depois que ele assina, ele entra num, como que é o nome do? Não é, não sei se é distrato, tem um um processo lá que eles fazem.

**Ronaldo Dias:** desembolso, não é? ter o risco do desembolso. Nesse caso, não com débito, né?

**Guilherme Malinski:** É

**Ronaldo Dias:** Porque o débito primeiro a gente quita o débito, depois realiza o desembolso, certo? O problema é quando não tem desembolso,

**Guilherme Malinski:** certo.

**Ronaldo Dias:** a gente não pode cancelar porque ele pode já ter sido desembolsado. Aí você não pode desistir mais da operação desse jeito,

**Guilherme Malinski:** Isso é é que hoje

**Ronaldo Dias:** né?

**Guilherme Malinski:** era um problema, né, na esteira de auto lá, porque era tudo manual, né? Então, dava para cancelar um contrato assinado que ainda não foi desembolsado, mas como aqui já tem a ligação com o banquinho, cara, eu não sei, viu, mano, se vai acontecer caso assim, se vai dar tempo do cliente de solicitar um cancelamento depois que ele assinar, que na maioria dos casos vai ser pago muito rápido, né?

  
  

### 00:09:44

  

**Guilherme Malinski:** Até uma hora ali estourando.

**Maicon Barbosa Fiuza:** e

**Guilherme Malinski:** O cara que tem débito, ele vai ser pago se for dentro do horário, né, cara? Eu não, eu não sei. Acho que,

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** acho que o assinado a gente pode manter sem por enquanto, sabe?

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Até por segurança ali para se a se a galera identificar uma oportunidade ali para isso aí,

**Natan Rodrigues De Oliveira:** Mantém.

**Guilherme Malinski:** daí a gente pode implementar, né? Mas eu eu vou deixar anotado aqui para não esquecer que tem essa essa possibilidade aí também, tá?

**Maicon Barbosa Fiuza:** Perfeito.

**Guilherme Malinski:** Mas aí é sobre o assinado e não sobre o do draft, é isso?

**Maicon Barbosa Fiuza:** O do draft pode. Então, mas eu assinado mesmo que acho que

**Guilherme Malinski:** Tá bom.

**Maicon Barbosa Fiuza:** pegava. E o do Frame tem um código review com a Renata,

**Guilherme Malinski:** Beleza.

**Maicon Barbosa Fiuza:** infraestrutura e fluxo principal de assinatura.

**Renata Dias Batista:** Eh, isso aí a gente testou na sexta, passou um contrato certinho.

  
  

### 00:10:35

  

**Renata Dias Batista:** Eh, na hora de enviar notificação, a gente tava eh fazendo uma atualização, não enviou, mas tá OK. Eu eu testei outras vezes e funcionou. Eh, reenviei também, funcionou. Eh, e aí agora tá só a questão da URL de assinatura, eh, que não funcionou lá. E aí eu tô verificando aqui como que a gente vai fazer para aproveitar essa parte. E aí também tô esperando o chamado para poder fazer o web hook lá em Prod. Eles falaram que hoje já já devem ficar liberado. Então só essas duas dois pontos aí para

**Maicon Barbosa Fiuza:** Boa,

**Renata Dias Batista:** essa.

**Maicon Barbosa Fiuza:** mano. Telas de assinatura. Tem alguns com a R

**Renata Dias Batista:** Isso.

**Maicon Barbosa Fiuza:** também.

**Renata Dias Batista:** Eh, esse primeiro eu fiquei de testar. Os testes não estão passando, então eu tô eh corrigindo aqui ainda. E esse segundo eh acaba que passa ali perto da implementação de cima. Então já aproveitei para poder puxar e fazer essa F1 as duas coisas de uma

**Henrique Luiz Sousa:** So

**Renata Dias Batista:** vez.

**Maicon Barbosa Fiuza:** Boa.

  
  

### 00:11:38

  

**Renata Dias Batista:** Что?

**Maicon Barbosa Fiuza:** minutos tem validation contratar

**Natan Rodrigues De Oliveira:** Boa. Eh, eu vou criar um card só para refletir um trabalhinho que a gente tem para fazer algumas alterações

**Maicon Barbosa Fiuza:** No.

**Natan Rodrigues De Oliveira:** lá na interface da Lápita. Eh, eu eu fiz a implementação aqui do meu lado baseada em discussions, mas entre a discussion e a implementação, algumas coisas mudaram ali que eu vou adaptar aqui do nosso lado. Eh, beleza? Aí depois dessas adaptações, aparentemente o time de Eir, né, eles vão começar a fazer alguns testes ali, tá? Pra gente também poder validar. Aí eu arrasto esse card para representar aí que a gente tá em integração. Beleza? Ah, o Ô, Mael, se eu puder arrastar o o 146 para Dani,

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** ele já subiu sexta-feira.

**Maicon Barbosa Fiuza:** tá bugou. Deixa eu mais uma. Esse daqui táado, né, gente? Tá com assinatura automática. Agora abrir aqui o de assinatura automática.

  
  

### 00:12:45

  

**Maicon Barbosa Fiuza:** Spike tá dan esse da documentação ali do processo da gente cadastrar um signatário. Eu documentei, eu vou mandar ali no canal pra gente dar uns reviews ali na dox. E eu abri o chamado ali da configuração da nossa conta ali da CCKSign para ser com uma conta de admin. Aí eu tô esperando ler a resposta do chamado. Entrei em contato também com a Júlia Grimalde para ver se ela pode ajudar a gente nessa de

**Renato Filippelli:** tá de férias.

**Maicon Barbosa Fiuza:** férias.

**Renato Filippelli:** É, eu tava no evento com ela, ela saiu do evento e já foi para férias.

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** Procura o Joseph.

**Maicon Barbosa Fiuza:** Joseph, boa. Aí, por enquanto eu tô implementando, mas para testar precisa dessa config aqui de precisa de uma conta ali de tem acesso de admin para configurar a nossa conta da da Credit. Mas é isso, acho que de

**Ronaldo Dias:** Não, não fica com IAM,

**Maicon Barbosa Fiuza:** quadro

**Ronaldo Dias:** Renato. Essa essa parte tá com foundation.

**Maicon Barbosa Fiuza:** a gente abriu um chamado para ir aí, né?

**Henrique Luiz Sousa:** A gente abriu para IAM solicitando a permissão, né?

  
  

### 00:13:56

  

**Henrique Luiz Sousa:** A gente abriu para IAM solicitando a permissão, né?

**Maicon Barbosa Fiuza:** Eh

**Ronaldo Dias:** Aham.

**Henrique Luiz Sousa:** Acho. É, mas ele eh eu tava olhando no formulário, eles não têm a opção já de admin lá na na hora de solicitar. Então você tem que descrever ali. Aí a gente tá tentando entender o caminho para para conseguir,

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** né?

**Renata Dias Batista:** Quando eu conversei com a Dani,

**Henrique Luiz Sousa:** S.

**Ronaldo Dias:** Tá.

**Renata Dias Batista:** a Dani pediu para eh abrir mesmo o chamado para ela fazer lá que eh, né, não costumavam dar essa menção de de admin.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Foi mal, o meu minha resposta foi muito em cima do do nome da pessoa ali.

**Ronaldo Dias:** Bê.

**Maicon Barbosa Fiuza:** E eu acho que eu confundi o nome que eu tava com cadanha na cabeça. Fí,

**Ronaldo Dias:** Aí eu falei: "Ué, tu falei que Foundation, Foundation gerencia isso aí também. Eles contem muita coisa,

**Maicon Barbosa Fiuza:** Júnior.

**Ronaldo Dias:** né? Mas então solucionado o mistério aí. Boa

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** turma.

**Guilherme Malinski:** Fala aí, Nat.

  
  

### 00:14:58

  

**Natan Rodrigues De Oliveira:** Ô, beleza. Ô, gente, eu vi que vocês já subiram os cards ali pelo Prujira, né? Provavelmente vocês também usaram ali os comandos do Fred, né, do Spike, do Store e tal. Se vocês puderem, então, só responder ali o formulário que eu mandei para vocês na semana passada, porque o o time de AI Factory tá precisando, né, desse feedback aí sobre o uso das ferramentas. E aí, se vocês puderem deixar ali o que que o que que vocês ganharam, o que que foi bom, o que que eles podem melhorar, acho que vai ser importante para eles, tá? Valeu,

**Renata Dias Batista:** Beleza. Yeah.

**Henrique Luiz Sousa:** Boa. Só aproveitar para compartilhar com todo mundo rapidinho aqui. Eh, desculpa por a fila, gente. Eh, eh, Click Sign tá dando problema de novo e a gente tá com instabilidades na plataforma. Teve durante a os últimos dias, né? E lá em Componentes a gente tá em contato com o pessoal de sustentação para tentar resolver, né? Mas para deixar todo mundo na mesma página aí,

**Guilherme Malinski:** Hoje aconteceu

  
  

### 00:16:01

  

**Henrique Luiz Sousa:** todo mundo ficar sabendo.

**Guilherme Malinski:** ainda.

**Henrique Luiz Sousa:** De Parece que de ontem para hoje teve instabilidade de novo,

**Guilherme Malinski:** Nossa, é que sexta subiu um ajuste,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** né? Eles falaram lá.

**Henrique Luiz Sousa:** Estubiram.

**Guilherme Malinski:** Caraca,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** que m\*\*\*\*. Tá bom.

**Henrique Luiz Sousa:** o Lucas pegou o contato até do City deles e ele

**Ronaldo Dias:** Eh,

**Henrique Luiz Sousa:** aí.

**Ronaldo Dias:** só fato curioso aqui, acho que ninguém aqui é dessa geração, né? Vocês chegaram a trabalhar com Mamell? Mamell, vamos lá, né? Antes do a gente teve o agora atualmente Forcano, antes do Forcano, Aen. Enen, antes da teve o Igor. Antes do Igor era o Mameli. É o nosso CTO. O Mamell atualmente é City da Quick.

**Henrique Luiz Sousa:** Ah, é ele.

**Ronaldo Dias:** É ele. Italianíssimo. Italianíssimo. Me foi ele que me contratou. Eu posso na entrevista com ele.

**Renata Dias Batista:** Menos mal que tá em casa,

**Ronaldo Dias:** Ai ai.

**Renata Dias Batista:** então, né?

  
  

### 00:16:55

  

**Henrique Luiz Sousa:** Legal.

**Renata Dias Batista:** Aí ele resolve.

**Ronaldo Dias:** É, mas ele era, ela era mais casca grossa, hein? Agora nós é cliente, né? Mais casca grossa.

**Henrique Luiz Sousa:** Ah.

**Ronaldo Dias:** M.

**Guilherme Malinski:** Se se sendo amigo já tá assim caindo, imagina se não fosse, né? Aí aí que não ia funcionar mesmo, né?

**Henrique Luiz Sousa:** Será que rola um

**Guilherme Malinski:** Ô, deve ter sido,

**Henrique Luiz Sousa:** ressentimento?

**Ronaldo Dias:** É, não sei,

**Guilherme Malinski:** hein?

**Ronaldo Dias:** né? Não sei se a saída, acho que a saída não foi tão voluntária, né? Então,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** boa.

**Guilherme Malinski:** Fala aí, Ronaldo.

**Ronaldo Dias:** Eh, galerinha, o meu é mais recadinho aqui rápido. Talvez vocês nem tenham visto o e-mail ainda, mas eh temos um novo treinamento obrigatório para fazer. Sim, eu vou vou ser o chato dos treinamentos. Acabaram de liberar, então eh não deixa ir paraa última hora, senão o pessoal fica cutucando a gente, tá? Eh, e pô, imagino que vocês estão acompanhando um pouco ali, mas tivemos mais um caso de uma venda, né?

  
  

### 00:17:57

  

**Ronaldo Dias:** Eh, do novo Autocit, então aos pouquinhos a gente tá deslanchando aí. Acho que agora esse já passou livre, né? Já sem a trava. A gente removeu a trava da última vez, né? Ou vocês interagiram e eu não vi porque eu cheguei aqui segunda de manhã e já tava lá no finalzão e foi no sábado. Acho que não deu tempo. Alguém madrugou muito aqui para fazer isso. Já tá postando direto,

**Henrique Luiz Sousa:** A gente desativou, é,

**Ronaldo Dias:** né?

**Henrique Luiz Sousa:** desativou a trava na na semana passada,

**Natan Rodrigues De Oliveira:** Sim.

**Ronaldo Dias:** Boa, boa.

**Natan Rodrigues De Oliveira:** Bu,

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** Show de bola. Então acho que esse já é a nossa quarta ou quinta venda, galera. Uma coisa assim. Eu tô ruim de conta aqui, mas eu acho que é a quarta venda, talvez. Eh, bem legal. A segunda que rola de sábado, que é bem bacana também. Acho que a gente teve uma outra sábado passado.

**Henrique Luiz Sousa:** Yeah.

**Renato Filippelli:** Acho que só final de semana aqui tá rolando, né? Essa que eu tô com a

**Ronaldo Dias:** Ó, tô com, eu tô com uma suspeita de que final de semana cai a demanda pelo crio,

  
  

### 00:18:43

  

**Renato Filippelli:** lembrança.

**Ronaldo Dias:** as coisas começam a rodar mais rápido e o cliente converte mais.

**Renato Filippelli:** Caraca, você pegou bem na curva agora,

**Ronaldo Dias:** Eu tô com essa,

**Renato Filippelli:** hein?

**Ronaldo Dias:** pô, é muita coincidência fechar mais de sábado do que do que de semana. Então, tenho tenho essa minha suspeita aí. Ou o marketing tá mais assertivo aí no final de semana, né? Não sei, o cliente tá mais disponível, não sei, né? Mas legal que a gente tá

**Henrique Luiz Sousa:** Mas é ele ele deixa para concluir no final de semana,

**Ronaldo Dias:** vando.

**Henrique Luiz Sousa:** de repente ele inicia ali uma conversa na durante a semana e é no final que ele

**Ronaldo Dias:** A pode ser,

**Henrique Luiz Sousa:** vai Ah,

**Ronaldo Dias:** mas eu acho que não, viu? Acho que esse aí começou e terminou numa atacada só.

**Henrique Luiz Sousa:** é. Olha,

**Ronaldo Dias:** É.

**Henrique Luiz Sousa:** legal. É.

**Ronaldo Dias:** Mas terminou numa atacada só. Então, aos pouquinhos a gente tá chegando. Nossa meta é grande ainda, 90% dos clientes de de alto passando pela estera nova. A gente tem uma aposta bem grande ali com a adição do componente de vistoria na experiência.

  
  

### 00:19:40

  

**Ronaldo Dias:** Então, ele hoje atrasa bastante a exibição da proposta pro cliente. Na verdade, ele tira o cliente da jornada, né? Ela a gente tem um loading de 60 segundos e ela demora em média 120 segundos para rodar essa política de isenção. Então na prática, o cliente cai numa telinha de espera, ah, precisamos de mais tempo. E ele é reengajado pro WhatsApp. Só que aí já tem uma fricção, né? O cliente já tá fazendo outra coisa da vida. Eh, então a gente tem uma hipótese boa aí de que agora a gente liberando aí no até o fim do mês a o componente de vistoria, dá para deixar essa política não blocante pro usuário, né? ela vai rodando enquanto ele vai fazendo outras coisas e deve mudar bem, tá? Então temos expectativa aí de que até o fim do mês a gente, sem grandes mudanças de perfil já tenha trazer esteja trazendo um volume maior de clientes aqui chegando no final, tá? Mas bem legal aí que a remoção da trava funciona direitinho, tá? Aparentemente tivemos um que foi ponto a ponto aí sem ninguém precisar atuar. E é isso, turma.

**Renato Filippelli:** Boa. Só puxando o gancho, desculpa te passar, Gui, mas pegando um gancho do Ronaldo, a gente tinha isso, eh, era uma feature flag e uma API do nosso lado, né, para segurar o contrato nessa etapa.

  
  

### 00:20:59

  

**Renato Filippelli:** Vocês acham que vale a pena a gente já remover esse código ou ainda tem possibilidade de a gente voltar

**Ronaldo Dias:** É,

**Renato Filippelli:** isso para outro perfil de outro produto,

**Ronaldo Dias:** eu eu esperaria um pouco para quando a gente tiver débito,

**Renato Filippelli:** talvez?

**Ronaldo Dias:** alguma coisa. Então, se a gente quiser travar alguma coisa mais ali para dar aquele cara crachar, eu acho que pode ser importante, né? Não sei a opção de vocês aí,

**Renato Filippelli:** Вот

**Ronaldo Dias:** gente.

**Henrique Luiz Sousa:** Mas acho que vai ter que ajustar, né, para travar por para conseguir travar por perfil, né?

**Ronaldo Dias:** É.

**Henrique Luiz Sousa:** Mas eu eu ainda manteria um pouquinho aí por segurança. Deixa passar uns 10 contratos e depois a gente remove.

**Guilherme Malinski:** Boa. Eh, o meu é só para hoje vai ter uma agenda mais tarde com a Tati lá para alinhar sobre as nossas entregas aqui de contrax e ela vai pedir provavelmente uma data pra gente terminar tanto a assinatura em tela quanto o todos os ajustes ali que a gente tem para fazer de outros perfis ali para CCB mãe. E aí até para mim alinhar lá com a Gabi, que daí é outros outro contexto da assinatura automática do contrato. Vocês sabem uma macro estimativa agora que a gente tem ali as tarefas criadas no Word de quanto tempo que a gente demoraria?

  
  

### 00:22:11

  

**Guilherme Malinski:** Aí Maon, Renata, o o Natã também que tá com a tarefa da CCB mã ali tem, eu acho que só tem mais uma ali que é a dos testes que você vai fazer, né? Mas só para pedir ajuda aqui, tá? para poder arrumar aqui.

**Maicon Barbosa Fiuza:** Cara, eu acho que é assinatura automática, pessoal liberando lá já pra gente conseguir testar. Máximo, eu acho que até quinta da semana que vem dá para terminar um dando uma folguinha, né, para testar. Não.

**Guilherme Malinski:** Não, demorou. Eu estiquei ela aqui então até a W4 aqui no fim e aí eu vou avisando a Gabi lá também porque conforme a vai fazendo o rollout para CCB mã em cartões da nova arquitetura e também na antiga para todos os perfis caso tenha optin lá vai começar a entrar bastante cliente de cartão e a gente vai entrar bem no no bem na data certinha para caso dê alguma fatura não paga, essa feiture já tá pronta para utilizar assinatura automática e aí a Júlia não precisa assinar manual lá no e-mail dela esses contratos de fat fatura, né? Gerando CCB filhote e vinculado à mãe nessa fatura não paga. Boa aí o aí Renato, não sei se Renato tá aí também ou Natem quer falar primeiro aí para passar um pdete aí

  
  

### 00:23:22

  

**Natan Rodrigues De Oliveira:** Não, fechou.

**Guilherme Malinski:** também,

**Natan Rodrigues De Oliveira:** Sobre outros contratos, eh, a gente só tem ali um ajuste, né, como eu comentei para Mas aí a gente sobe hoje, né?

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Aí o ponto é que aquele card de validação em teste é mais para refletir o trabalho que a gente vai ter de acompanhar os testes ali, porque muita coisa foi implementada eh eh através de discussions, tudo mais. Aí provavelmente pode surgir um bug ali ali, né? Aí a gente vai ajustando, tá? Mas a ideia é que a nossa entrega foi feita, a gente tá esperando os clientes testarem e a gente ajudar os clientes com com os testes, né, e validações. Yes.

**Guilherme Malinski:** Não demorou, então beleza.

**Renata Dias Batista:** Eh, as minhas elas já foram abertas ali. A gente colocou um jeito de paralisar pros meninos, né, me ajudarem para poder andar ali mais rápido. Eh, e aí eu acho que essa semana a gente deve conseguir fazer aqui, né, testar e fazer funcionar e semana que vem fazer os polimentos ali nos últimos ajustes que precisar.

**Guilherme Malinski:** Tá bom. Eh, no mais tardar aqui, então eu vou, pô, vou concluir aqui que fica pronta ali no dia 25, 24 ali, tá? Só para poder passar uma data da semana que vem, tá? Aí a gente vai ajustando qualquer coisa que precisar, beleza? Então, boa, fechou.

**Henrique Luiz Sousa:** Beleza, valeu pessoal, boa semana para todos e bom almoço.

**Natan Rodrigues De Oliveira:** Valeu, pessoal.

**Guilherme Malinski:** Valeu,

**Renato Filippelli:** Valeu,

**Guilherme Malinski:** galera.

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** Falou.

**Renata Dias Batista:** A gente tem Yes.

**Erika Miwa Takahama:** Gente,

**Maicon Barbosa Fiuza:** Gente,

**Erika Miwa Takahama:** tchau.

**Henrique Luiz Sousa:** Valeu,

  
  

### A transcrição foi encerrada após 00:25:00

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
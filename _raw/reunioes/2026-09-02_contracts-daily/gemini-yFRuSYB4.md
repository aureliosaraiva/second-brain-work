# **ð Observações**  

 set. 2, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA5MDJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1G3FOGpbqEX0A667MTVk5234z7X9I8J0jEAYyFRuSYB4/edit?usp=drive_web&tab=t.ms4b3hjs47io) 

  
  

### **Resumo**

Reunião focada na resolução de inconsistências contratuais e na otimização da experiência de assinatura dos clientes.  
  
**Correção de Fluxos Contratuais**  
O fluxo de Auto Equity apresentou falhas por falta de endpoints e orquestração incorreta. Ajustes na flag de configuração permitirão que produtos de reestruturação avancem sem bloqueios indevidos.  
  
**Otimização da Assinatura ClickSign**  
Identificou-se que o envio automático de links externos confundia os usuários. Decidiu-se desativar o link automático da ClickSign, priorizando apenas o envio do token para assinatura em tela.  
  
**Estratégias de Notificação**  
A equipe planeja utilizar a ferramenta Íris para disparar lembretes personalizados em tempo real. Esta abordagem substitui os e-mails padrões da ClickSign que possuíam atrasos ineficientes.

  
  

### **Decisões**

## **Alinhada**

  - **Regra de validação para Auto Equity** A validação de contratos do tipo Auto Equity foi definida para consultar a base da LAP para determinar o fluxo correto, enquanto o produto Auto Refin mantém a permissão total de fluxo.
  - **Fluxo de integração Click Sign alterado** O fluxo de notificação da Click Sign foi definido para desativar o envio do link de assinatura, realizando apenas o envio do token e delegando lembretes para outros canais configurados.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Submeter PR: Implementar a validação extra para contratos de reestruturação no código e encaminhar para revisão.
  - \[Natan Rodrigues De Oliveira\] Atualizar Flag: Configurar o valor da flag auto equity no ambiente de produção.
  - \[Renata Dias Batista\] Investigar Divergência: Analisar logs e banco de dados para verificar discrepâncias nos status de contratos.
  - \[Henrique Luiz Sousa\] Criar Vídeo: Demonstrar o componente e a experiência do usuário para facilitar a comunicação com o provedor.
  - \[Henrique Luiz Sousa\] Alinhar Legal: Discutir com o time jurídico a possibilidade de realizar assinaturas manuscritas sem tokens.
  - \[O grupo\] Validar Staging: Testar as alterações de fluxo e parametrização de notificações no ambiente de testes.

  
  

### **Detalhes**

  - **Problemas com Fluxo Antigo e Novo no Auto Equity**: Maicon Barbosa Fiuza e Renato Filippelli discutiram a dificuldade em processar contratos de \`auto equity\` no fluxo antigo, pois o contrato travava no \*status\* \`signed\`. Maicon Barbosa Fiuza explicou que o fluxo antigo não possuía os \*endpoints\* necessários para o pagamento, enquanto o novo fluxo, embora possuísse, exigia uma orquestração correta que não estava ocorrendo para esses casos.
  - **Configuração de Flags no Flagsmith**: Renato Filippelli e Maicon Barbosa Fiuza revisaram o acesso ao \*Flagsmith\* para verificar a configuração da \*flag\* de \`auto equity\`. Maicon Barbosa Fiuza confirmou que, em \*staging\*, a \*flag\* estava travando contratos devido ao tipo \`auto equity\`, enquanto em produção, a expectativa era que o comportamento fosse diferente.
  - **Análise de Conversão em Assinatura de Consignado**: Natan Rodrigues De Oliveira compartilhou uma análise de dados indicando uma queda na conversão de clientes que carregam o \*widget\* de assinatura mas não concluem o processo pela tela. Natan Rodrigues De Oliveira sugeriu habilitar o RAM (\*Real User Monitoring\*) para investigar se o problema está relacionado a uma possível confusão do usuário entre o \*token\* e o \*link\* de assinatura enviado por e-mail.
  - **Proposta de Ajuste de Validação na Flag**: Maicon Barbosa Fiuza planejou um ajuste na \*flag\* para incluir uma validação específica: se o produto for de reestruturação, o sistema deve permitir o prosseguimento, evitando o bloqueio indevido; se for o \`auto equity\` padrão, deve travar conforme o esperado. Maicon Barbosa Fiuza enviará esta alteração para revisão.
  - **Identificação de Fluxos com Dados da LAP**: Renato Filippelli e Natan Rodrigues De Oliveira discutiram a necessidade de identificar corretamente se um \*lead\* segue o fluxo antigo ou o novo. Renato Filippelli esclareceu que a LAP armazena o \`CTS\` no novo fluxo, mas não no antigo, e esta informação deve ser usada como identificador para aplicar as regras de negócio corretamente.
  - **Status de Migração e Revisões Pendentes**: Maicon Barbosa Fiuza atualizou a equipe sobre o \*status\* de suas tarefas, incluindo \*Pull Requests\* (PRs) que aguardam revisão da equipe contábil/financeira devido ao período de fechamento contábil. Maicon Barbosa Fiuza iniciará testes após a conclusão das migrações de eventos e esquemas.
  - **Divergência em Contratos da ClickSign**: Renata Dias Batista reportou que contratos estão ficando com \*status\* \`pending\` e não avançando para \`issuance automatic\` na ClickSign. Renata Dias Batista observou uma divergência onde o sistema de \*front-end\* entende que o contrato está assinado, mas o banco de dados indica o contrário, impactando a originação dos \*leads\*.
  - **Experiência de Usuário e Integração com ClickSign**: Henrique Luiz Sousa sugeriu criar um material visual (vídeo) para evidenciar à ClickSign como o componente de assinatura da empresa funciona e como o \*token\* é recebido, visando uma resposta mais rápida do fornecedor. Henrique Luiz Sousa pontuou que a experiência atual confunde o usuário, que recebe um \*link\* externo sem o \*token\* necessário para a assinatura em tela.
  - **Decisão sobre o Envio de Links de Assinatura**: A equipe, incluindo Renata Dias Batista, Henrique Luiz Sousa e Natan Rodrigues De Oliveira, decidiu desativar o envio automático do \*link\* de assinatura da ClickSign para quem utiliza a assinatura em tela. A estratégia será enviar apenas o \*token\*, evitando a confusão entre o \*link\* de assinatura padrão enviado por e-mail e o componente da tela.
  - **Estratégias de Comunicação e Lembretes**: O grupo discutiu como notificar clientes que não concluíram a assinatura. Natan Rodrigues De Oliveira sugeriu utilizar a ferramenta Íris para enviar lembretes personalizados baseados em eventos (por exemplo, se o cliente não assinar em 5 minutos), em vez de depender apenas dos e-mails de lembrete padrão da ClickSign, que possuem um atraso de um dia e podem não ser ideais para produtos dinâmicos como consignado.
  - **Validação e Próximos Passos**: Henrique Luiz Sousa orientou a abertura de \*cards\* para testar essas alterações em \*staging\*. Renato Filippelli, Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza confirmaram que a mudança na \*flag\* de \`auto equity\` não impactará a reestruturação, pois esta ainda não está em produção. A equipe também prosseguirá com a investigação dos contratos travados em \`debit payment\`.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=krlAhUoE14gRcQFuvn7jDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 2, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:00**

  

**Maicon Barbosa Fiuza:** Что? E aí, Renat?

**Renato Filippelli:** E aí,

**Maicon Barbosa Fiuza:** Beleza?

**Renato Filippelli:** beleza?

**Maicon Barbosa Fiuza:** Deu certo, mano. Se eu te disser que agora eu entendi lá que tu tinha comentado depois que eu falei com e ela tá até dando uma olhada lá para ver o que volou, porque realmente já que tá dentro do nosso fronte, né, era pra gente tá chamando as coisas lá.

**Renato Filippelli:** Hum. Na verdade não subiu reestruturação pro novo fluxo. Era para chamar o antigo

**Maicon Barbosa Fiuza:** É. Uhum.

**Renato Filippelli:** mesmo.

**Maicon Barbosa Fiuza:** Ah, então se tá no antigo, é que no antigo a gente não chamava o não tinha os end points para chamar pagamento ali,

**Renato Filippelli:** É, mas assim, mano,

**Maicon Barbosa Fiuza:** né?

**Renato Filippelli:** eu não entendi a dúvida ou problema ainda na real. Eu não sei que que que foi perguntado ali que que

**Maicon Barbosa Fiuza:** Uhum. Uhum.

**Renato Filippelli:** entendeu?

**Maicon Barbosa Fiuza:** É porque no, eu acho que com o antigo

  
  

### **00:01:40**

  

**Renato Filippelli:** Não, mas calma,

**Maicon Barbosa Fiuza:** ali,

**Renato Filippelli:** dá uma vamos voltar mais um pouco. Por que que a gente tá fazendo essa

**Maicon Barbosa Fiuza:** cara,

**Renato Filippelli:** análise?

**Maicon Barbosa Fiuza:** o Felipe tava testando o antigo, aí ele falou que o contrato travou em signed, né, que tem uma flag realmente ali que contratos do tipo, puxa lá pelo pro typo, equity, não deixa seguir aí tá certo.

**Renato Filippelli:** Tá boa. Agora tô

**Maicon Barbosa Fiuza:** Aí novo existe isso e a gente chama aí tem os as APIs lá,

**Renato Filippelli:** entendendo.

**Maicon Barbosa Fiuza:** né? E como tá orquestrado aí, beleza, essas APS vão ser chamadas a eu clicar o botão lá, né?

**Renato Filippelli:** Perfeito.

**Maicon Barbosa Fiuza:** Só que no antigo eu acho que não tem esse botão aí vai clicar, né? Aí fica travado. Aí o que eu fiz ali um períito que era só colocando uma outra validação ali que é

**Renato Filippelli:** Não.

**Maicon Barbosa Fiuza:** pelo super produto. Aí se for reestruturação, não foi reestruturação, beleza, pode travar aí, mas se for, deixa seguir

  
  

### **00:02:38**

  

**Renato Filippelli:** É, acho que o, na verdade, o problema é que mano, difícil.

**Maicon Barbosa Fiuza:** Sì.

**Renato Filippelli:** Não tem motivo de não estar utilizando เอ Tá, são alguns pontos. Como que tá isso em produção?

**Maicon Barbosa Fiuza:** Cara,

**Renato Filippelli:** Você tem não tem acesso na flag,

**Maicon Barbosa Fiuza:** não, eu tenho, tô sem o Flagsmit,

**Renato Filippelli:** né?

**Maicon Barbosa Fiuza:** mas eu acredito que tá com a mesma configuração lá de auto equity, como o produto lá. Você tem o fragmos te mandar a flag aqui. Intentional pagamento aqui.

**Renato Filippelli:** Что?

**Maicon Barbosa Fiuza:** Всё.

**Renato Filippelli:** Tá. Isso aqui isso é bom ou

**Maicon Barbosa Fiuza:** Deixa eu ver.

**Renato Filippelli:** ruim?

**Maicon Barbosa Fiuza:** Hum. Eu acho que é bom porque essa de stage aqui, ó. Deixa eu compartilhar a tela um segundito. Compartilhar monitor. Esse daqui é do Felipe que tinha dado chabu lá. Tinha ficado travado, né? O type aqui, este auto é o que a gente pega para travar, né?

  
  

### **00:05:20**

  

**Maicon Barbosa Fiuza:** Aí em stagem, provavelmente tá com este cara lá.

**Renato Filippelli:** Tá se tá

**Maicon Barbosa Fiuza:** E teoricamente produção não trava ali.

**Renato Filippelli:** Então não tá, eu preciso alterar isso em produção, não é isso?

**Maicon Barbosa Fiuza:** Sim, mas aí também acho que sim, porque senão vai passar direto do step ali, vai pro próximo já pro Isso. Чи

**Natan Rodrigues De Oliveira:** Bom dia, gente.

**Maicon Barbosa Fiuza:** Bom dia.

**Renato Filippelli:** Bom dia.

**Renata Dias Batista:** Bom dia,

**Renato Filippelli:** M.

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** Hum. Bora começar.

**Maicon Barbosa Fiuza:** S

**Natan Rodrigues De Oliveira:** Não sei se o Henrique vai vir compartilhar o que hoje

**Renato Filippelli:** Alguém sabe do Gui?

**Natan Rodrigues De Oliveira:** sem atualização. อ, gente. Eh, eu eu tô É isso. Eu vou puxar isso cada tarde, tá? Não consegui puxar ontem, tive que me ausentar por um período e hoje de manhã eu tô focado no consignado ali que eu vou explicar para vocês. Então esse aqui eu puxo a tarde, tá? Spike pra gente ver a questão de modularização e agnosticidade do do provider.

  
  

### **00:09:08**

  

**Natan Rodrigues De Oliveira:** Eh,

**Renato Filippelli:** Agnosticidade.

**Natan Rodrigues De Oliveira:** esse

**Renato Filippelli:** Já vou no vou anotar no meu vocabulário que eu aprenda com vocês.

**Natan Rodrigues De Oliveira:** agnost anote, anote. E e é uma palavra que eu aprendi ontem também, tá? Eh, aqui esse cara do consignado, cara. Eu acho que vale a pena ligar o RAM ali, tá? Pra gente entender o que que tá acontecendo. Eu compartilhei, eu fiz todo um estudo hoje de manhã, eh, levando em consideração várias bases, tanto log quanto banco de dados. Eh, eu não sei ali se pela ClickSign, eu entrei uns dias atrás, né, e eu não consegui confirmar qual foi o canal por onde o cliente assinou, se é via ou se é via Widget. Não sei se eles vão ter essa informação, até porque é o mesmo componente ali, né? Eh, mas assim, peguei todas as informações e eu montei um artifact ali, compartilhei com vocês lá pelo canal.

**Henrique Luiz Sousa:** Что?

**Natan Rodrigues De Oliveira:** E pelo primeiro ponto aqui que eu tô vendo é que realmente tem uma queda, tá? Uma queda na conversão quando a gente vai pela assinatura em tela.

  
  

### **00:10:11**

  

**Natan Rodrigues De Oliveira:** Eh, eu acho essa queda, a grande parte, eu tô vendo ali que os clientes estão chegando a carregar o widget, mas eles não concluem pela tela, né? Eu não sei se é por conta do token que eles têm que ir pro e-mail e aí no e-mail já tem o link de assinatura, eles se confundem. Não sei o que tá acontecendo, tá? Mas eu acho que vale a pena a gente ligar o RAM para realmente entender esse ponto. Beleza? Os mais detalhes ali de porcentagem, números, eu deixei lá no artifact para vocês darem uma olhada. A gente pode ir discutindo assim que eh migrar esse CD. Eu não tô mais participando por enquanto. Indo aqui pro Maicon. Manda aí,

**Maicon Barbosa Fiuza:** Boa, boa. Ase de pequenas evoluções. Tava até conversando um pouco com Renato e com a Renata que surgiu esse

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** ponto que o pessoal de reestruturação tava testando ali e o contrato acabou ficando travado na esteira antiga ali no status de signed, né? não fui pra frente.

  
  

### **00:11:16**

  

**Maicon Barbosa Fiuza:** Aí eu dei uma olhada aí que a gente tem uma flagzinha que a gente realmente trava os contratos do tipo auto equity, né? Aí como o contrato de reestruturação também o tipo dele ainda é autoe equity, ele acabava ficando nessa trava, né? Aí eu tinha fiz essa esse ajuste aí que é ter mais uma validação, né, nessa flag aí, além da flag, né, para ver também se não é do tipo reestruturação. Aí se não é do tipo reestruturação, deixa passar. Se for realmente ao contrário, perdão, se não for, deixa passar, se for, trava, né? Aí vou mandar esse carinha ali para review. Yeah.

**Natan Rodrigues De Oliveira:** Tá,

**Maicon Barbosa Fiuza:** Vem criar mais uma flag,

**Natan Rodrigues De Oliveira:** só uma só uma pergunta ali.

**Maicon Barbosa Fiuza:** talvez.

**Natan Rodrigues De Oliveira:** Ma, é isso tá acontecendo em

**Maicon Barbosa Fiuza:** Uhum. Cai, eles estão testando em stag esse fluxo ainda.

**Natan Rodrigues De Oliveira:** produção?

**Maicon Barbosa Fiuza:** Parece que com as coisas que subiram eles não vão conseguir seguir lá na esteira nova, né?

  
  

### **00:12:19**

  

**Maicon Barbosa Fiuza:** Mas vão ficar na antiga. Aí tava dando uma travada nos testes desde stagem.

**Natan Rodrigues De Oliveira:** Tá, deixa eu ver como é que tá. produções, cara.

**Renato Filippelli:** É, não tem auto em produção,

**Maicon Barbosa Fiuza:** A

**Natan Rodrigues De Oliveira:** Não, né? Eles ainda

**Renato Filippelli:** mas eu acho que deveria ter porque a gente subiu oit para

**Natan Rodrigues De Oliveira:** tão

**Maicon Barbosa Fiuza:** esse não vai transicionar ali,

**Renato Filippelli:** Ч.

**Maicon Barbosa Fiuza:** né, do assinado para o eixo de sozinho, né?

**Natan Rodrigues De Oliveira:** produção. Produção só tem autorfim mesmo,

**Maicon Barbosa Fiuza:** Sem

**Natan Rodrigues De Oliveira:** tá? Aí esse ajuste que você vai fazer é para abrir uma exceção para para top, né? Resturação,

**Maicon Barbosa Fiuza:** isso. Uhum.

**Natan Rodrigues De Oliveira:** tá? Beleza.

**Renato Filippelli:** Hum.

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** Mas acho que a gente tem um gap,

**Maicon Barbosa Fiuza:** Boa.

**Renato Filippelli:** mano. Não dá para ser por produto porque

  
  

### **00:13:06**

  

**Natan Rodrigues De Oliveira:** Hum.

**Maicon Barbosa Fiuza:** É isso. Uhum. Aí a saída é pegar por subproduto,

**Renato Filippelli:** eh também não dá para ser por

**Maicon Barbosa Fiuza:** né? Porque pro produto ele também seria também

**Renato Filippelli:** subproduto,

**Natan Rodrigues De Oliveira:** Eh,

**Maicon Barbosa Fiuza:** não.

**Natan Rodrigues De Oliveira:** não dá porque senão auto refim passa eh seria bloqueado também,

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** Hum.

**Renato Filippelli:** Tem que ser se foi criado no novo fluxo ou não. Deveria ser assim porque ou como tá o orquestrador hoje? Em teoria, leads que entraram a partir de ontem, criado a partir de ontem, eles estão seguindo o novo fluxo, mas leads que estão de antes, eles vão seguir o fluxo antigo.

**Natan Rodrigues De Oliveira:** independente de esteira e subproduto. Nossa, mas como que a gente pode identificar aqui do nosso

**Maicon Barbosa Fiuza:** Um campo nosso que é que é de furuxo ali que no banco não tem.

**Natan Rodrigues De Oliveira:** lado?

**Maicon Barbosa Fiuza:** Eu tô viajando.

**Renato Filippelli:** Na prática, a LAP tem essa informação,

  
  

### **00:14:04**

  

**Maicon Barbosa Fiuza:** Ah, se tiver

**Natan Rodrigues De Oliveira:** Podem pela

**Renato Filippelli:** porque a LAP tem o contracts e novo fluxo a gente tá salvando o CTS,

**Natan Rodrigues De Oliveira:** lar.

**Maicon Barbosa Fiuza:** salvou.

**Renato Filippelli:** CTC e no fluxo antigo a gente não tá salvando o

**Natan Rodrigues De Oliveira:** Aham. Tá.

**Renato Filippelli:** CTC,

**Natan Rodrigues De Oliveira:** Eu acho que a gente pode ir por aí então, porque não, pera aí.

**Renato Filippelli:** mas falando de autoe

**Natan Rodrigues De Oliveira:** Isso, exatamente, porque auto refinim tem que passar tudo, tá? Nossa, que complicado. Então, tá,

**Renato Filippelli:** No.

**Natan Rodrigues De Oliveira:** a gente tem agora as regras, né? Autorfin passa tudo, assim como já tá em produção. E para autoe equity, a gente considera a informação da LAP, certo? Nossa, que zoado. Mas tudo bem, já isso vai se arrumar. Boa, Maelon, você quer continuar? Perdão, cara.

**Maicon Barbosa Fiuza:** E vou. Só tava anotando aqui a regra para mim alterar ali no PR.

  
  

### **00:14:56**

  

**Renato Filippelli:** Ja.

**Maicon Barbosa Fiuza:** Boa. Aí tem aquele que tá o ready to deproy em em cont aqui já tá validado.

**Natan Rodrigues De Oliveira:** Gente,

**Maicon Barbosa Fiuza:** No banquinho falta um um review ainda. Eu dei uma olhada agora. Eu mandei ontem novamente pro pessoal revisar lá de novo. Vou pedir de novo lá para conseguir fechar. Sei que eles estão no acho que fechamentos contábeis ali. Aí tá mais corrido lá do lado deles, mas eu pedi o review novamente. Aí tem dois induem ali. Um é a história, né? que entre esses outros dois e o último ali é o último a última perninha ali da migração, né? Aí eu mandei novamente, acho que agora já atualizado a parte dos eventos da criação dos esquimas, né? E averigando esses casos e criando os tópicos lá, eu vou começar o teste.

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** E do meu lado é isto. Что?

**Natan Rodrigues De Oliveira:** Boa.

  
  

### **00:15:56**

  

**Natan Rodrigues De Oliveira:** Pensei num ponto, eu levanto pos dele aí.

**Maicon Barbosa Fiuza:** Ла.

**Natan Rodrigues De Oliveira:** E aí, R? Bom dia. Manda

**Renata Dias Batista:** Bom dia.

**Natan Rodrigues De Oliveira:** aí.

**Renata Dias Batista:** Eh, esse aí eu mandei um um uma mensagem lá na Clexign para poder responder a gente, se a gente consegue eh receber ali direto o token eh, né, para evitar eh do usuário ficar ali esperando e tudo mais. eh elascaram de responder e aí passou um lead novo aqui na na nova esteira, só que ele não passou ali no contractance automátic também. E aí eu tô aqui investigando o que que é, que que pode ser. Eh, como eu tava forçando o o passo, quando eu forçava ele, ele acabava indo. Então, tem que dar uma olhadinha aqui porque agora não chegou aí.

**Natan Rodrigues De Oliveira:** Eu

**Renata Dias Batista:** Mas eu desconfio alguma coisa na Click Sign que não tá eh salvando os documentos, alguma coisa assim, sabe? Porque ele tá como lá, ele não tá como se fosse se tivesse sido assinado. Então, eh tô olhando aqui que pode ser.

**Natan Rodrigues De Oliveira:** só não entendi o ponto.

  
  

### **00:17:09**

  

**Natan Rodrigues De Oliveira:** Você falou que ele ele ele não foi de sign de parau para iso. É

**Renata Dias Batista:** Ah, o issance automátic não rodou.

**Natan Rodrigues De Oliveira:** isso,

**Renata Dias Batista:** Então o chamal barra barra issance ele não não chegou aí. Então eles colocaram pending e não foi paraa

**Natan Rodrigues De Oliveira:** tá?

**Renata Dias Batista:** frente.

**Natan Rodrigues De Oliveira:** E aqui do nosso lado, como é que ficou? A gente a gente eh direcionou de forma automática,

**Renata Dias Batista:** É isso que eu tô investigando aqui, dando uma olhadinha que ainda não sei responder exatamente.

**Natan Rodrigues De Oliveira:** tá? Porque o que a gente tava comentando da flag, eh, em produção a gente,

**Renata Dias Batista:** Sim.

**Natan Rodrigues De Oliveira:** a gente só colocou autoreim, então acho que auto equity vai ser direcionado automático para isso, antes e aí talvez seja o erro,

**Renata Dias Batista:** Uhum. Sim.

**Natan Rodrigues De Oliveira:** né? Porque se, tipo, se se colocou pending lá pelo orquestrador e o autoe equity não completou. Talvez ele tenha tomado erro para pedir. Não sei, não sei. Só chutando aqui.

  
  

### **00:18:04**

  

**Renata Dias Batista:** Sim.

**Natan Rodrigues De Oliveira:** Mas beleza.

**Renata Dias Batista:** Aí sim.

**Natan Rodrigues De Oliveira:** Você vai investigar,

**Renata Dias Batista:** Eh,

**Natan Rodrigues De Oliveira:** né?

**Renata Dias Batista:** aí eu tô olhando os locks também para poder ver se teve o o erro na chamada mesmo ou não e se ele tá mesmo no banco como assinado,

**Natan Rodrigues De Oliveira:** Puts.

**Renata Dias Batista:** porque eu acho que com no banco, se eu não me engano, ele tá como se não tivesse sido assinado.

**Natan Rodrigues De Oliveira:** Ah, nó.

**Renata Dias Batista:** Então,

**Natan Rodrigues De Oliveira:** Tá.

**Renata Dias Batista:** talvez seja alguma coisa um pouco pouco mais a fundo ali que a gente tem que

**Natan Rodrigues De Oliveira:** Pode criar. Fechou. Fechou.

**Renato Filippelli:** É,

**Renata Dias Batista:** conferir.

**Renato Filippelli:** mas dos steps A gente recebeu o evento de assinatura de contrato para essa Lap.

**Renata Dias Batista:** Pois é. É,

**Natan Rodrigues De Oliveira:** É,

**Renata Dias Batista:** dando uma olhadinha aqui.

**Natan Rodrigues De Oliveira:** se para para isso, né?

**Renata Dias Batista:** Sim,

**Natan Rodrigues De Oliveira:** Beleza.

**Renata Dias Batista:** mas aí tá dando,

**Natan Rodrigues De Oliveira:** Qualquer coisa abre uma trad.

**Renata Dias Batista:** tá dando essa essa essa diferença, né?

  
  

### **00:18:45**

  

**Renata Dias Batista:** Então, o os contratos eh no step ele tá como se tivesse assinado e etc.

**Natan Rodrigues De Oliveira:** Aham.

**Renata Dias Batista:** E no banco ele não tá como assinado, então tá dando essa divergência entre os

**Natan Rodrigues De Oliveira:** Ai,

**Renata Dias Batista:** dois.

**Natan Rodrigues De Oliveira:** ai, ai, ai, ai, ai. Beleza. Eh, qualquer coisa manda numa

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** tradute.

**Renato Filippelli:** eh, só trazendo,

**Renata Dias Batista:** Uhum.

**Renato Filippelli:** pessoal, isso impacta a originação, né? Então, acho que vale dar um foco maior aí.

**Natan Rodrigues De Oliveira:** Sim.

**Renato Filippelli:** Então, se puder juntar meus

**Natan Rodrigues De Oliveira:** Beleza,

**Renata Dias Batista:** Beleza.

**Natan Rodrigues De Oliveira:** beleza.

**Renato Filippelli:** ursos,

**Natan Rodrigues De Oliveira:** Fechou. Renato, tem alguma coisa contigo aqui, mano, em andamento.

**Renato Filippelli:** não.

**Natan Rodrigues De Oliveira:** Beleza, gente, de board. É isso. Alguém quer trazer tópico dele?

**Henrique Luiz Sousa:** Eu tenho eh rei sobre a mensagem que você mandou lá no canal da Click Sign. Eh, acho que vale fazer um videozinho mostrando o que o a o nosso componente, a experiência e exib e mostrar o que a gente recebe e como a gente tem que fazer para receber o token, né?

  
  

### **00:19:46**

  

**Henrique Luiz Sousa:** Então, a gente recebe aquele link e eh mandar um pouco mais de evidências para eles para facilitar e tentar eh conseguir uma resposta mais rápida deles, tá?

**Renata Dias Batista:** Beleza.

**Henrique Luiz Sousa:** Eh,

**Renata Dias Batista:** Iso.

**Henrique Luiz Sousa:** e aí sobre o ponto que o Natã comentou na experiência de benefícios, eu acho que isso pode estar interferindo, tá? Então, eh, dificulta a usabilidade da pessoa. Ela recebe um link estranho que ela não tem o token, aí ela não sabe o que fazer. Quem tenta clicar em reenviar recebe, quem não tenta nem sei o que faz, né? Então, eh, eu acho que vale a gente deixar isso desligado até resolver a questão pelo menos do token, né? Tá no mudo?

**Natan Rodrigues De Oliveira:** Não, fechou. E a Flag já tá em 0% desde ontem, 7 da noite, tá? Eu vou manter assim mesmo.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Boa. E aí eu puxei um papo com o Vitinho sobre a questão também de de não usar o token para assinatura, de fazer a assinatura manuscrita lá como com as credenciais. Eh, ele falou que do ponto de vista de fraude para essa experiência ência em tela, tudo bem, né, na opinião deles, mas que eles não que essa decisão não pode ser tomada só com eles, que a gente precisa envolver o time de legal também.

  
  

### **00:21:09**

  

**Henrique Luiz Sousa:** Então, eu tô, vou abrir uma trad para puxar um primeiro alinhamento e talvez isso vire uma agenda sobre o, o assunto também. Boa. A parte era

**Natan Rodrigues De Oliveira:** Beleza. Só para só para entender, então a gente a gente tem a mudança do Michael,

**Henrique Luiz Sousa:** isso.

**Natan Rodrigues De Oliveira:** né, que impacta ali produção, porque se eu entendi bem, Autoecut já tá passando pelo novo fluxo em produção, certo?

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** Isso, né? Beleza. E aí tem a mudança do Michael e a investigação da Renata. Vocês precisam de de ajuda em algum ponto? Eu entendo que o eh eh que o da Renata é um pouco mais urgente, né?

**Renata Dias Batista:** Eu acho que a gente podia olhar junto para dar uma olhadinha.

**Natan Rodrigues De Oliveira:** Tá beleza.

**Renata Dias Batista:** Yeah.

**Natan Rodrigues De Oliveira:** Olha, fechou.

**Maicon Barbosa Fiuza:** Boa.

**Henrique Luiz Sousa:** M.

**Maicon Barbosa Fiuza:** Eu acho que o outro só vai precisar colocar o valor na flag lá também. É importante. Aí eu tô sem acesso ao flag smit de lá.

  
  

### **00:22:07**

  

**Maicon Barbosa Fiuza:** Mas alguém puder colocar já aí.

**Natan Rodrigues De Oliveira:** Manda pelo privado ali que eu boto, tá? Fechou. Ah, ô, Érica, você chegou um pouquinho depois. Eu abri um artifact ali do cloud com os números,

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** com a análise que eu fiz ali sobre a questão da assinatura em tela. Eh, se tu puder dar uma olhada depois, mas eu acho que realmente a gente tem uma queda ali na experiência, tá? Eu sugeri da gente ligar o RAM até pra gente entender ali o que que pode ser, mas talvez isso que o Henrique trouxe seja um dos pontos também, porque o que eu vi é que uns 15, 16% dos clientes, eles chegam a carregar o widget, mas eles assinam pelo e-mail. Então, deve ter alguma coisa com relação ao token, sabe? Deve ter alguma coisa aí que eu acho que essa essa pesquisa, essa busca vai ajudar a gente a

**Erika Miwa Takahama:** Aí,

**Natan Rodrigues De Oliveira:** sanar.

**Erika Miwa Takahama:** por isso que aquele mesmo erro que tá acontecendo no SMS pode também tá acontecendo por e-mail. É

  
  

### **00:23:07**

  

**Natan Rodrigues De Oliveira:** Então eu não eu não sei.

**Erika Miwa Takahama:** isso.

**Natan Rodrigues De Oliveira:** Pode ser que sim,

**Renata Dias Batista:** Ja.

**Natan Rodrigues De Oliveira:** mas eu acho que não,

**Renata Dias Batista:** M.

**Natan Rodrigues De Oliveira:** porque eh pelos testes em stages a gente recebi o token de boa e muitos clientes estão assinando, né? O ponto é que eu acho é que como ele tem que ir pro e-mail e ele já recebeu o link de assinatura, talvez tenha uma confusão entre qual é qual e-mail é com relação ao token. Aí ele pode clicar naquele e-mail que já é o link para assinatura e ele assina pelo e-mail, sabe?

**Renata Dias Batista:** que é o que chegou primeiro, né? Então ele já vai pro caminho antigo ali. M.

**Henrique Luiz Sousa:** É,

**Erika Miwa Takahama:** Entendi.

**Natan Rodrigues De Oliveira:** É no SMS e já mostra a

**Henrique Luiz Sousa:** ele recebe o link,

**Erika Miwa Takahama:** Ne.

**Henrique Luiz Sousa:** ele abre o link e já mostra a assinatura, né?

**Natan Rodrigues De Oliveira:** assinatura pelo eh pelo SMS.

**Henrique Luiz Sousa:** Então,

**Natan Rodrigues De Oliveira:** Eu acho que você tinha que clicar em reenviar porque você nem recebeu o token, né? Então acho que são problemas diferentes, mais análogos.

  
  

### **00:23:57**

  

**Erika Miwa Takahama:** Entendi. Tá.

**Henrique Luiz Sousa:** Mhm.

**Erika Miwa Takahama:** Eh, É, eu acho que o run vai ser bom também pra gente observar isso, mas tava pensando aqui, não tem como a gente dar uma cobrada da Clix sign para tentar abrir pra gente algum tipo de métrica, alguma coisa para dentro do componente deles. Não sei se seria efetivo também, né?

**Natan Rodrigues De Oliveira:** Posso,

**Erika Miwa Takahama:** Fornecedor é f\*\*\*,

**Natan Rodrigues De Oliveira:** eu posso ver, posso ver.

**Henrique Luiz Sousa:** Acho que vale uma consulta,

**Natan Rodrigues De Oliveira:** Tá.

**Henrique Luiz Sousa:** né? Mas eu não sei se eles vão ter alguma coisa disso,

**Natan Rodrigues De Oliveira:** É,

**Erika Miwa Takahama:** né?

**Renata Dias Batista:** Mas aí a gente precisa mesmo enviar esse primeiro link de de assinatura,

**Natan Rodrigues De Oliveira:** é.

**Henrique Luiz Sousa:** não.

**Renata Dias Batista:** porque se o cliente já vai receber depois eh comunicados, né, ah,

**Natan Rodrigues De Oliveira:** Consegue,

**Renata Dias Batista:** lembretes e tudo mais. Então, talvez a gente tirar esse primeiro, deixar só o token, eu acho que já resolveria para mim.

**Henrique Luiz Sousa:** A gente consegue eh tirar,

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** fazer essa alteração.

  
  

### **00:24:42**

  

**Natan Rodrigues De Oliveira:** ó.

**Henrique Luiz Sousa:** Eu acho que vale vale a gente seguir esse caminho.

**Renata Dias Batista:** Sim.

**Henrique Luiz Sousa:** Sim. tira o tira o envio do link,

**Natan Rodrigues De Oliveira:** Mas exato.

**Henrique Luiz Sousa:** faz o envio só do token e

**Natan Rodrigues De Oliveira:** Então isso isso que o Renato comentou é importante.

**Renata Dias Batista:** É, tem que ver como que vai separar os dois, quem é assinatura automática. O And,

**Renato Filippelli:** É, acho que o ponto eh a Clixai não sabe se qual o fluxo que a gente tá seguindo.

**Henrique Luiz Sousa:** É.

**Renato Filippelli:** A gente não pode fazer isso par 5%. A gente só poderia fazer um envio do link para quem ainda faz da forma

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** antiga, para quem tá assinatura em tela, tudo bem.

**Henrique Luiz Sousa:** Uhum.

**Renata Dias Batista:** Então, é, eu do tratamento que eu tinha feito ali, eh, tem um campo novo, novo não, a gente já trata esse campo tudo como SMS ou tudo como e-mail. E aí autoequit passaria a passar esse campo específico. Então a gente ou passa SMS ou passa e-mail ou passa, né? Se a gente receber um valor diferente, a gente passaria ele.

  
  

### **00:25:40**

  

**Renata Dias Batista:** Então eu acho que aí já dá para cobrir os três os três caminhos, né? O normal ali de de consignado, que já é e-mail, os normais de SMS e o novo agora.

**Renato Filippelli:** Mas como que a Click vai saber diferenciar se a gente quer que manda link o sol

**Renata Dias Batista:** Sim,

**Renato Filippelli:** token?

**Renata Dias Batista:** são são é porque a gente tá usando hoje dois caminhos eh com o mesmo valor. Então a gente tem o caminho de avisar assim eh avisar que você tem uma assinatura. Essa é um caminho e o tipo de assinatura é outro caminho. Só que hoje a gente acabou optando por usar tudo mesmo porque era um caminho só, não não tinha essa necessidade ainda de dividir. Então lá eles têm se a gente quer receber a a requisição de assinatura ou não. Então a gente pode passar na na hora da chamada, né, na no endá quer receber ou não. Então, Autoequity não quer receber, não quer enviar a requisição de de assinatura, não quer enviar a notificação de assinatura especificamente. Ficou claro ou não?

**Henrique Luiz Sousa:** na chamada para a hora que a gente vai criar ali a a solicitação de assinatura, a gente consegue falar se a gente quer que recebe notificação ou não.

  
  

### **00:27:00**

  

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** Aí para a gente pode então para quem tá utilizando a assinatura em tela,

**Renato Filippelli:** M.

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** não mandar essa solicitação e deixar só o token, tá?

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** E aí pensando num cenário onde a pessoa demorou para assinar, como nós eh aí tem alguma forma dela ser

**Renata Dias Batista:** Eh, OK.

**Henrique Luiz Sousa:** notificada?

**Renata Dias Batista:** Sim. a a os campos de notificação e tudo mais continuam. Então, se você não assinou, acho que não sei dois dias, aí vai chegar o lembrete de assinatura, vai continuar chegando.

**Henrique Luiz Sousa:** Uhum.

**Renata Dias Batista:** É outro campo

**Henrique Luiz Sousa:** Tá. Eu acho que pode ser um caminho.

**Renata Dias Batista:** diferente.

**Henrique Luiz Sousa:** Que que vocês acham?

**Renato Filippelli:** Concordo.

**Henrique Luiz Sousa:** E é um caminho que a gente consegue validar rápido em benefícios também, né? É.

**Renato Filippelli:** M.

**Erika Miwa Takahama:** Só uma dúvida rápida. Esse lembrete R, ele direciona pra assinatura pela eh pela click, não é nosso componente, né? É o lembrete da doc, ó,

**Renata Dias Batista:** Isso.

  
  

### **00:27:57**

  

**Erika Miwa Takahama:** da Click Sign.

**Renata Dias Batista:** Vem por e-mail. É, não é um lembrante mesmo. Ah, você tá, tá faltando um documento aqui para você assinar. Aí vem o link, tudo.

**Erika Miwa Takahama:** Eh, isso é bom pra gente. Eu tô questionando aqui porque quem tá fazendo assinatura em tela, o blame brate, na verdade deveria ser nosso, mandando ali fazer o componente, né? Não, né? Pela click sign.

**Henrique Luiz Sousa:** Acho que é importante que ele assine. É o primeiro ponto, né?

**Erika Miwa Takahama:** É.

**Henrique Luiz Sousa:** Mas e mas tipo, se ele se ele não entrou mais na jornada, sei lá, ele ele avançou e saiu, se ele recebeu um aviso daqui a dois dias via SMS ou via e-mail, eu acho que não pode. Na minha opinião também, né? Não é ruim, né?

**Erika Miwa Takahama:** É,

**Henrique Luiz Sousa:** ele receber um um uma um alerta,

**Erika Miwa Takahama:** é,

**Henrique Luiz Sousa:** mesmo que ele assine por outro canal, né? Mas ele foi notificado de novo. Agora eu concordo com você que seria o ideal seria ele ser notificado dentro da nossa jornada para ele

  
  

### **00:28:53**

  

**Erika Miwa Takahama:** é exato.

**Henrique Luiz Sousa:** voltar,

**Erika Miwa Takahama:** Acho que é isso.

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** Eu realmente não acho que é ruim, né? Mas não acho que deveria ser dessa forma também.

**Henrique Luiz Sousa:** É. Uhum.

**Renata Dias Batista:** Hum.

**Henrique Luiz Sousa:** É. ou pelo menos ou teus

**Renata Dias Batista:** Mas se eu tô eh mas se eu tô na tela e sei lá,

**Natan Rodrigues De Oliveira:** Gente,

**Henrique Luiz Sousa:** dois.

**Renata Dias Batista:** fecha aba alguma coisa, como que chama de volta, sabe? Tipo, não tem muito

**Natan Rodrigues De Oliveira:** gente, só um um comentário sobre isso. Eh, tem um ponto que esses e-mails de lembrete a gente só recebe um dia depois. Eu entendo que para auto equity tudo bem, pode não impactar tanto, mas consignado fica um pouco de receio porque consignado é muito dinâmico. Eh, 70% dos nossos clientes vem pela CTPS e lá eles têm proposta de várias outras IFS, né? Então, se a gente não estimular esse cliente para assinar o quanto antes, pode ser que a gente perca em originação por conta disso, né?

  
  

### **00:29:43**

  

**Natan Rodrigues De Oliveira:** Aí o que eu até tinha comentado que eu acho que vale a gente pensar numa evolução usando íris, porque aí a gente pode entrar eh nessas nessas comunicações com o cliente, talvez não contrix em si, tá? Mas a gente pode entrar nessas comunicações. eh com os clientes por meio de eventos, né? Os eventos ali o cliente viu a assinatura em tela e em 5 minutos ele ainda não assinou. A gente manda alguma alguma algum lembrete aí sim por por dentro da Creditas, né? Inclusive colocando o nosso próprio link ali de assinatura e

**Renata Dias Batista:** Mas mas aí completando,

**Natan Rodrigues De Oliveira:** tal.

**Renata Dias Batista:** existe um campo que a gente também não usa porque até então não foi importante, que dá pra gente fazer essa configuração do tempo de lembrete. Eu não sei padrões,

**Henrique Luiz Sousa:** H

**Renata Dias Batista:** eu não não li ali,

**Natan Rodrigues De Oliveira:** Ah,

**Renata Dias Batista:** mas existe essa possibilidade também da gente começar a passar isso aí na hora de fazer a assinatura.

**Natan Rodrigues De Oliveira:** legal,

**Henrique Luiz Sousa:** É,

**Renata Dias Batista:** Então tem que pegar isso aí também para poder informar se se é dias alguma coisa.

**Natan Rodrigues De Oliveira:** legal.

**Henrique Luiz Sousa:** é uma, é uma boa, é uma boa a gente testar e padronizar isso para benefícios,

  
  

### **00:30:41**

  

**Natan Rodrigues De Oliveira:** E é mais rápido.

**Henrique Luiz Sousa:** né? De repente, para benefícios a gente manda um lembrete daqui a 2 horas, né? Aí vale a gente a gente precisa alinhar também com eles lá,

**Natan Rodrigues De Oliveira:** Pode ser converso com eles,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** tá?

**Henrique Luiz Sousa:** Mas eh mas acho que ficaria legal. a gente desativa de de imediato o link para ele receber o token e logo em em em um determinado período de tempo a gente manda essa notificação. Eh, e aí vale até e essa parte de comunicação via íris. Aí é a responsabilidade seria do produto, né? Então, o produto obter o link de assinatura de alguma maneira e mandar lá no canal deles de já com o estabelecido com o cliente para comunicação aí no não seria

**Natan Rodrigues De Oliveira:** É boa.

**Henrique Luiz Sousa:** implementado do lado do componente,

**Renata Dias Batista:** Tá, eu vou olhar ali o padrão, olhar a documentação direitinho e eu mando para pra gente dar uma olhadinha ali junto.

**Henrique Luiz Sousa:** tá? Eh, o rei eu acho que já vale puxar já um um teste para para staging disso, tá? Eh, abre um card já dessas alterações.

  
  

### **00:31:47**

  

**Henrique Luiz Sousa:** Vamos seguir essa linha. A gente desativa o link agora para para validar que o token chega e aí é bom a gente garantir que que isso acontece lá já esteja. E a gente parametrizando também a notificação, tá? Aí com essas com essas alterações e validação, a gente já avalia subir isso para para benefícios e para alto também. H, com a com a com a entrega da assinatura em tela, o quem tá no fluxo de alto pode começar a sofrer com o mesmo problema de experiência. Então, acho que que é bom dar uma prioridade para

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** isso. Boa.

**Renata Dias Batista:** Então é isso.

**Henrique Luiz Sousa:** Só tudo

**Renata Dias Batista:** É, então quando você voltar,

**Natan Rodrigues De Oliveira:** Michel,

**Henrique Luiz Sousa:** isso.

**Renata Dias Batista:** você me chama aqui,

**Natan Rodrigues De Oliveira:** você pode sim,

**Renata Dias Batista:** por favor.

**Natan Rodrigues De Oliveira:** pode ser. Michael, você pode ficar aqui.

**Renata Dias Batista:** Beleza.

**Maicon Barbosa Fiuza:** Siga sem mim.

**Natan Rodrigues De Oliveira:** Beleza, rápido. Valeu.

**Henrique Luiz Sousa:** Vou vou vou indo nessa,

**Erika Miwa Takahama:** Valeu,

**Renata Dias Batista:** Valeu, gente.

  
  

### **00:32:51**

  

**Erika Miwa Takahama:** pessoal.

**Henrique Luiz Sousa:** então. Valeu, gente.

**Erika Miwa Takahama:** Tchau.

**Renata Dias Batista:** Até mais.

**Henrique Luiz Sousa:** Bom almoço.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Renata Dias Batista:** M.

**Henrique Luiz Sousa:** Tchau.

**Natan Rodrigues De Oliveira:** Falou.

**Henrique Luiz Sousa:** No.

**Natan Rodrigues De Oliveira:** Mano, você pediu aqui para colocar auto equity na Pode,

**Maicon Barbosa Fiuza:** Valeu,

**Renato Filippelli:** Posso secar aqui também?

**Natan Rodrigues De Oliveira:** pode. Você pediu para colocar auto equity,

**Renato Filippelli:** Desculpa.

**Natan Rodrigues De Oliveira:** mas eu acho que isso impacta restruturação, porque resturação tem que ser a o passo automático ali,

**Maicon Barbosa Fiuza:** então talvez só botar depois que eu subir o

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** Pera aí. Eh,

**Maicon Barbosa Fiuza:** ajuste.

**Renato Filippelli:** auto reestruturação ainda não tá ativo, tá? a nível de produto.

**Natan Rodrigues De Oliveira:** Introdução.

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** Então a gente tem oportunidade ainda

**Natan Rodrigues De Oliveira:** Ah, legal.

**Renato Filippelli:** se

**Natan Rodrigues De Oliveira:** Então beleza, se eu colocar auto equity no intentional payment,

  
  

### **00:33:19**

  

**Maicon Barbosa Fiuza:** Eu

**Natan Rodrigues De Oliveira:** isso não impacta restruturação porque não tá em produção

**Renato Filippelli:** isso eles não tão eh liberados para cliente,

**Natan Rodrigues De Oliveira:** ainda.

**Renato Filippelli:** acho que nem uso interno, tá? Então acho acho que a gente tem oportunidade até a PR subir, né, com

**Natan Rodrigues De Oliveira:** Ah, legal, ó. Então isso já resolve mesmo,

**Renato Filippelli:** ajuste.

**Natan Rodrigues De Oliveira:** tá? Inclusive o problema da Renata ali.

**Maicon Barbosa Fiuza:** vou preparar o PR aqui Já eu já mando

**Renato Filippelli:** Mas o da Mas você já viu que o da R foi isso aí também ou

**Natan Rodrigues De Oliveira:** Não,

**Maicon Barbosa Fiuza:** lá.

**Natan Rodrigues De Oliveira:** não é, é,

**Renato Filippelli:** não?

**Natan Rodrigues De Oliveira:** tem que tem que olhar com mais calma ali. Mas assim, se se por exemplo como como a Auto equity tá passando pelo novo fluxo hoje, a gente teria impacto, porque aí a gente não, cara, tem

**Maicon Barbosa Fiuza:** Ela falou que acho que nem chegou o assinado lá, né?

**Natan Rodrigues De Oliveira:** impacto,

**Maicon Barbosa Fiuza:** Aí esse cara teoricamente aí só transicionaria depois de tá assinado já pro Ah,

**Renato Filippelli:** Ele tá em débit payment aí pendente aí.

  
  

### **00:34:20**

  

**Maicon Barbosa Fiuza:** então já passou,

**Natan Rodrigues De Oliveira:** não. Então já passou bastante.

**Maicon Barbosa Fiuza:** passou lá no

**Natan Rodrigues De Oliveira:** Já passou bastante.

**Renato Filippelli:** Eu não sei se desse débit alguém tem que fazer alguma coisa.

**Natan Rodrigues De Oliveira:** Ah,

**Maicon Barbosa Fiuza:** banquinho.

**Natan Rodrigues De Oliveira:** não,

**Maicon Barbosa Fiuza:** Se tiver,

**Natan Rodrigues De Oliveira:** mas é isso é lá.

**Maicon Barbosa Fiuza:** tem que pagar lá se tiver alguma

**Natan Rodrigues De Oliveira:** Isso é lá.

**Maicon Barbosa Fiuza:** coisa.

**Natan Rodrigues De Oliveira:** Não é aqui não. Ah, beleza.

**Renato Filippelli:** Mas tem.

**Natan Rodrigues De Oliveira:** Eu vou eu vou atualizar auto equity aqui.

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** OK.

**Renato Filippelli:** mas esse debit payment ele não era síncrono.

**Natan Rodrigues De Oliveira:** Beleza,

**Renato Filippelli:** Tipo, como não tem débito, ele passaria ou ainda tem ação no banquinho?

**Natan Rodrigues De Oliveira:** não, ainda tem porque assim, ô Renato, eh, esse esse débit na verdade é o passo de formalização, então mesmo que tenha ou não débitos, a gente vai receber ele, sabe?

**Renato Filippelli:** Tá. Eh, eles têm que confirmar independente se tem, né, ou não, doitos.

  
  

### **00:35:09**

  

**Renato Filippelli:** É uma ação de lá. Talvez vale ver se tá chegando tudo certinho lá, que eu tô achando que tá demorando pouquinho de a gente avançar com esse esse lead aí,

**Maicon Barbosa Fiuza:** Vai

**Natan Rodrigues De Oliveira:** Eh,

**Renato Filippelli:** sabe? Talvez não esteja na fila deles. Não sei. A não sei com quem a gente pode pedir ajuda para ver se tá tudo certo com esse cara lá no

**Natan Rodrigues De Oliveira:** manda lap para mim, mano,

**Renato Filippelli:** banquinho.

**Natan Rodrigues De Oliveira:** por favor.

**Maicon Barbosa Fiuza:** bizar na plataforma BSP lá.

**Natan Rodrigues De Oliveira:** É,

**Renato Filippelli:** Mandei.

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** aí eu aí eu eu mando mando para

**Renato Filippelli:** Pera aí que vou pegar.

**Natan Rodrigues De Oliveira:** alguém lá ver como é que tá essas coisas, como é alto, eu consigo falar com a feira ali, ela consegue analisar para mim o que passo tá, o que que falta para eles analisarem certinho. Aí o ô Maicon, só para entender, mano. Então a gente com isso aqui a gente já resolveu, quer dizer, né, se passar um auto equity novo fluxo, ele entraria pelo fluxo padrão ali, né?

**Maicon Barbosa Fiuza:** Sim.

**Natan Rodrigues De Oliveira:** E aí você vai subir a questão só para lidar com restruturação, que eu entendo que não é tão urgente assim, mas vale vale fazer hoje, né? Mas não é tão urgente porque não tá em produção.

**Maicon Barbosa Fiuza:** Não vou fazer

**Natan Rodrigues De Oliveira:** Beleza? Eu vou ver com a Renata então o qual que é o caso dela.

**Maicon Barbosa Fiuza:** isso.

**Natan Rodrigues De Oliveira:** Esse mesmo caso que tu me passou, Renato. Mas se tá em débits payment,

**Renato Filippelli:** Ja.

**Natan Rodrigues De Oliveira:** foi assinado, cara.

**Maicon Barbosa Fiuza:** É,

**Natan Rodrigues De Oliveira:** Não, eu vou ver com ela.

**Renato Filippelli:** Pois é.

**Natan Rodrigues De Oliveira:** Vou entender com ela. Beleza.

**Renato Filippelli:** Boa.

**Natan Rodrigues De Oliveira:** Valeu, gente. Falou.

**Maicon Barbosa Fiuza:** valeu, gente.

  
  

### **A transcrição foi encerrada após 00:36:44**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
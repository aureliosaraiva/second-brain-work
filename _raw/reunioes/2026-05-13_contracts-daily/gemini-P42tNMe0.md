# ð Observações  

 mai. 13, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MTNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?usp=drive_web&tab=t.365eha859hc9) 

  
  

### Resumo

Reunião de alinhamento técnico abordou status de iniciativas, validação de fluxos e otimização de testes integrados.  
  
**Status das iniciativas atuais**  
Cards em amarelo sinalizam pendências de criação enquanto acessos à base de dados seguem aguardando liberação. Tarefas de spike foram adicionadas ao planejamento semanal.  
  
**Validação de fluxos técnicos**  
Redesenho do fluxo foi implementado com sucesso e o uso de widget foi condicionado à necessidade de assinatura em tela. Correções locais avançaram para revisão de código.  
  
**Otimização de testes integrados**  
Decidiu-se reduzir a sobreposição dos 145 testes existentes para otimizar a pipeline e aumentar a precisão. O foco será concentrar cenários críticos nos pontos de entrada.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Preparar Planning: Trazer 2 novas tarefas e spikes para planning. Garantir parâmetros de integração das BU para geração de contrato.
  - \[Renata Dias Batista\] Teste Local: Testar correções localmente.
  - \[Renata Dias Batista\] Deploy Staging: Subir código para staging à tarde. Validar funcionalidades após deploy.

  
  

### Detalhes

  - **Status dos Cards Amarelos na Planning**: Guilherme Malinski esclareceu que os cards em amarelo no slide da \*planning\* representam iniciativas pendentes de criação por eles ([00:00:00](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.xc50nsj7cdh3)). Eles mencionaram que já criaram a iniciativa do redesenho e precisam apenas atualizar, mas geralmente esses cards indicam a necessidade de criação de algo. Guilherme Malinski também informou que trarão mais duas tarefas para \*spike\* na \*planning\* de hoje, com o objetivo de serem executadas na próxima semana ([00:09:19](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.xxqppcwb3s64)).
  - **Acesso Pendente para Base de Dados**: Guilherme Malinski informou que estão aguardando o acesso à base de dados da SCD há cerca de dois ou três dias. O acesso é necessário para liberar os cards relacionados a essa área ([00:09:19](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.xxqppcwb3s64)).
  - **Atualizações nas Pequenas Evoluções**: Maicon Barbosa Fiuza iniciou a discussão sobre as pequenas evoluções, mencionando que há um esforço de ajuda na validação do \*dashboard\*, que já está em progresso. Natan Rodrigues De Oliveira deixou um comentário no card da Docs, que será revisado para aplicação da mudança. Também foi discutida a persistência do dado de \*Jet\* em função da necessidade de adequação ao formato esperado para o registro do momento de criação do contrato, diferente do \*step\* atual, que é antes da assinatura ([00:11:18](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.pxmla617aabl)).
  - **Status das Correções e Testes Locais**: Renata Dias Batista comunicou que todos os cards mencionados foram movidos para \*Code Review\* no dia anterior, após uma \*call\* com Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza para análise e correções ([00:11:18](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.pxmla617aabl)). Ela planeja testar as correções localmente e, em seguida, subir para testes em \*stage\* à tarde para validações adicionais ([00:12:32](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.wupdin6ha3n0)).
  - **Validação do Redesenho do Fluxo**: Natan Rodrigues De Oliveira confirmou que o redesenho do fluxo foi implementado e foram feitos testes com \*front-end\*, validando que as alterações estavam ocorrendo. Os campos foram configurados para que o BU possa alterar, utilizando o de \*auto-execute\* como padrão por ser mais genérico ([00:12:32](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.wupdin6ha3n0)). Embora os testes tenham sido feitos com MOC, o comportamento da tela parece correto, mas há um risco ajustável de pequenos erros na passagem de \*props\* durante a integração com o BU ([00:13:51](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.r5h2xzc693tt)).
  - **Requisito para o Uso do Widget**: Renato Filippelli questionou se o novo fluxo de \*auto-execute\* para cartão de crédito exige o uso do \*widget\*. Natan Rodrigues De Oliveira esclareceu que o único motivador para migrar para o \*widget\* é a funcionalidade de assinatura em tela ([00:13:51](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.r5h2xzc693tt)).
  - **Análise dos Testes Integrados**: Natan Rodrigues De Oliveira mencionou que aguardará a \*planning\* para discutir novas tarefas, mas que estão avaliando a questão dos testes integrados ([00:13:51](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.r5h2xzc693tt)). Uma alteração recente no fluxo de \*template\* para facilitar a identificação do \*template\* de cada BU causou um problema para a equipe de cartões, que foi ajustado e subiu para produção. Natan Rodrigues De Oliveira notou que os 145 testes integrados existentes apresentam sobreposição (\*overlap\*), o que sugere a possibilidade de reduzir o número de testes, otimizar o tempo da \*pipeline\* e obter testes mais apurados, concentrando cenários de sucesso, erro e integração nos \*entry points\* (endpoints REST, KAFKA SQS, etc.) ([00:15:13](https://docs.google.com/document/d/1uiwitT85vUHMXpOGFw8wXbt59t3I2OzSurMP42tNMe0/edit?ouid=108913238464406425154#heading=h.n2ymhjjgkc96)).
  - **Próximos Passos na Planning**: Guilherme Malinski confirmou que apresentará as próximas tarefas na \*planning\*, incluindo \*spikes\* para garantir que todos os cenários para a integração das BUs no curso de CCB e a passagem de parâmetros para a geração de contrato sejam cobertos .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=nRTWHBq3PgJmjFd3q4_WDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 13 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renato Filippelli:** Ah.  
**Natan Rodrigues De Oliveira:** E Renato? Bom,  
**Renato Filippelli:** E aí, beleza?  
**Natan Rodrigues De Oliveira:** tranquilo, mano.  
**Renata Dias Batista:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom  
**Renato Filippelli:** Bom dia, M.  
**Natan Rodrigues De Oliveira:** dia,  
**Maicon Barbosa Fiuza:** E aí, gente? Bom  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renata Dias Batista:** Bom dia, Ja.  
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** Ja.  
**Maicon Barbosa Fiuza:** dia, Onde  
**Erika Miwa Takahama:** Bom dia,  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Maicon Barbosa Fiuza:** é?  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** E aí,  
**Natan Rodrigues De Oliveira:** E aí, Gui?  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Guilherme Malinski:** galera?  
**Natan Rodrigues De Oliveira:** Ô, ô, Gui,  
**Maicon Barbosa Fiuza:** Вот.  
**Natan Rodrigues De Oliveira:** pergunta, cara.  
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** Eh,  
**Renata Dias Batista:** ดี  
**Natan Rodrigues De Oliveira:** lá naquele slide que a gente, eh, que a gente geralmente vê na planning, o que que são os cards em amarelo?  
**Guilherme Malinski:** Ah, é os que faltava eu criar a iniciativa ainda.  
   
 

### 00:09:19

   
**Guilherme Malinski:** Lá eu já criei do do redesenho,  
**Natan Rodrigues De Oliveira:** Tá  
**Guilherme Malinski:** eu tenho que atualizar só, mas é as que normalmente eu preciso criar alguma coisa,  
**Natan Rodrigues De Oliveira:** fech.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Uhum. M.  
**Guilherme Malinski:** Inclusive hoje na plenia eu vou trazer, tá, mais duas tarefas aqui pra gente fazer a spike para fazer na semana que vem, ó. Aí a gente vai vendo agora. E aí, só para adiantar, ô Michael, eu tô só esperando o acesso, tá, mano? No, eu pedi faz uns dois, três dias e ninguém me deu acesso ainda lá na base do da SCD lá. Tô esperando,  
**Maicon Barbosa Fiuza:** Tranquilo, mano.  
**Guilherme Malinski:** tá? Daí eu já libero aqui card de lá, mano.  
**Natan Rodrigues De Oliveira:** Eh, dá pra gente começar? Acho que dá, né? Alguém manda a tela aí hoje? Eu mandei ontem.  
**Maicon Barbosa Fiuza:** Такки. Começar aqui pelo pequenas evoluções. Tem que o que tá dando um help aqui na validação dashboard.  
   
 

### 00:11:18

   
**Maicon Barbosa Fiuza:** Ele já tá em prog. Ah, tem o da Docs aqui que o Natal acho que deixou um comentário. Vou ver o comentário certinho dele lá. Ele aplica a mudança. Tem esse daqui que é na persistência do Jet. Nates dias aí viu que a forma que a gente tá mandando lá para logo, esse dado de Jet tá um pouco diferente do que eles esperam lá. Láes consideram esse dado como se fosse acho que o momento de criação do contrato. A gente aqui é um step um pouco depois ali, é step antes da assinatura. Acaba que acaba sempre ficando ali no mesmo dia na maioria dos casos, mas não tá seguindo ali o mais correto ali que é o esperado por o aí. Acredito que já abre esse cara. Tem o frame. Tem um card aqui em cria, Renata.  
**Renata Dias Batista:** Esses aí todos eu passei eh ontem para Cult Review. A gente fez eh uma uma call para poder conversar e fazer umas análises com o Nathan e o Michael. E aí eu já finalizei aqui essas correções que a gente conversou ontem.  
   
 

### 00:12:32

   
**Renata Dias Batista:** Vou testar aqui local e já subo para testar à tarde eh em stage para poder validar mais alguma coisa ali que precisar.  
**Maicon Barbosa Fiuza:** Boa. Ah, subiu o resto ontem, né, Nat? Desenho do fluxo.  
**Natan Rodrigues De Oliveira:** É, subiu, eu tava com front end ali fazendo teste, né? E aí eu consegui validar que as coisas estavam sendo alteradas. A gente deixou os campos eh para pra BU poder alterar. Eu deixei como padrão o de autoecut, que ele me parece um pouco mais eh um pouco mais genérico, né? Então, quando o pessoal de benefícios for fazer essa migração e usar o o nosso widget, eles vão ter que passar os textos lá de desconto em folha, coisa desse tipo, tá? Então, parece que tá certo. E é isso. E aí, só um ponto, os testes que eu fiz foram com MOC ali, tá?  
**Maicon Barbosa Fiuza:** Угу.  
**Natan Rodrigues De Oliveira:** Então, o comportamento da tela tá correto. Eu passei ali os textos via main ali e tal e aparentemente está correto. Então, é possível que quando a BU forse integrar aqui ocorra alguns errinhos ali, mas não vai ser no comportamento, vai ser mais na passagem de de props ali, tá?  
   
 

### 00:13:51

   
**Natan Rodrigues De Oliveira:** Mas é é para tá correto, tá? Então, só esse risco que a gente tem, mas são coisas ajustáveis, né? Rapidamente ajustáveis. Yeah.  
**Renato Filippelli:** Tem alguma no o novo fluxo de autoecit para possibilitar Tá. Cartão de crédito, a gente precisa estar no widget necessariamente.  
**Natan Rodrigues De Oliveira:** Não precisa  
**Renato Filippelli:** Ã,  
**Natan Rodrigues De Oliveira:** não.  
**Renato Filippelli:** tem algum motivador pra gente já começar a pensar a migrar pro ID?  
**Natan Rodrigues De Oliveira:** O motivador é assinatura em tela. Para fazer assinatura em tela, precisa do edit.  
**Renato Filippelli:** Tá, esse é o único requisito,  
**Natan Rodrigues De Oliveira:** Isso.  
**Renato Filippelli:** tá?  
**Maicon Barbosa Fiuza:** É isso.  
**Renato Filippelli:** Beleza.  
**Natan Rodrigues De Oliveira:** Beleza. E só para comentar, ô pessoal, eh, a gente vai ter a plane hoje, né? Então, para pegar as novas tarefas ali que a gente tem, eu vou esperar a plane até pra gente poder conversar. E aí, enquanto isso, eu tô só vendo ali a questão dos testes integrados. Eh, eu subi recentemente aí por conta do do redzen, eu subi um ajuste ali no fluxo de template pra gente ter muito mais fácil qual é o template de cada BU ali, né, certinho?  
   
 

### 00:15:13

   
**Natan Rodrigues De Oliveira:** E aí eu causei um probleminha pro pessoal de cartões. Eh, a gente ajustou, beleza, né? Já subiu pra produção, mas aí eu notei, acho que os nossos testes integrados não tão não não tão legais assim. a gente tem 145 testes integrados e eu notei que muita coisa tá meio que o overlap ali, eh, sobreposta, né? Então, por exemplo, tem um teste integrado que a gente chama o end point, que necessariamente passa pelo service e tem o o e tem o teste integrado do service. Então, acho que dá pra gente, por exemplo, reduzir talvez fluxos ali, né? a gente tem um ind point tal, então por aquele indepal a gente vai ter o cenário feliz, o cenário com erro, o cenário de erro de integração, erro de banco, por aí vai, porque eu acho que reduz a quantidade de teste, reduz o tempo da pipe também e é uma forma da gente ter testes um pouco mais apurados assim, né, para para todo o nosso fluxo ali. Então, testa o o os as entradas, né, pelos end points rest, pelos pelos CAF KSQS, por aí vai. Aí em cima desses desses entry points, a gente pode colocar os diferentes cenários, entendeu? Eu eu acho que pode facilitar. Eu tô só fazendo um discovery, dando uma estudada para ver como é que isso pode ser implementado. Se for rápido de fazer, beleza, a gente faz. Senão, a gente pode pelo menos colocar um card ali, né, para fazer uma implementação depois. Só para vocês não acharem que eu tô assistindo anime enquanto vocês trabalham. M.  
**Maicon Barbosa Fiuza:** Sì.  
**Guilherme Malinski:** Beleza? Aí na pleninha eu trago lá os as próximas tarefas pra gente fazer e as spikes que eu vou passar também só para garantir que todos aqueles uscendo de nada, tá? para para as beos se integrarem lá no curso de CCB mãe, enfim, tudo que eles vão precisar passar aqui de parâmetro paraa gente gerar um contrato. Belê?  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Fechou, galera. Valeu,  
**Natan Rodrigues De Oliveira:** Olha,  
**Guilherme Malinski:** então, bom,  
**Renata Dias Batista:** Olha,  
**Natan Rodrigues De Oliveira:** gente.  
**Renata Dias Batista:** gente.  
**Maicon Barbosa Fiuza:** Valeu, gente. S.  
   
 

### A transcrição foi encerrada após 00:17:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
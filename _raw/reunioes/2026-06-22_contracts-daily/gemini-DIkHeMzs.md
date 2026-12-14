# ð Observações  

 jun. 22, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MjJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1oEBbq6G74-I8XdRkurUg9mhzt0snCd7OpDqDIkHeMzs/edit?usp=drive_web&tab=t.embtz2occadd) 

  
  

### Resumo

Reunião de status abordou o desenvolvimento de funcionalidades, correções técnicas críticas e priorização estratégica das entregas.  
  
**Status de desenvolvimento atual**  
Funcionalidades de backend foram finalizadas e mocks de telas seguem em desenvolvimento com ajustes de layout pendentes. Acesso de administrador à produção foi liberado para iniciar testes.  
  
**Correções técnicas e integrações**  
Falhas no processamento de pagamentos após o fechamento de envelopes estão sendo tratadas como débito técnico. Ajustes necessários em filtros de documentos seguem conforme priorização trimestral.  
  
**Estratégia de entrega definida**  
Decidiu-se priorizar a migração de três esteiras para o contrato de CCB mãe até o fim do trimestre. Foco imediato permanece na resolução do problema de assinatura do garantidor.

  
  

### Próximas etapas

  - \[Renata Dias Batista\] Liberar PR e telas: Liberar o pull request 161 e realizar a configuração das telas de assinatura.
  - \[Renata Dias Batista\] Ajustar layout: Conversar com a Erika para resolver ajustes de layout e numeração das etapas nas telas.
  - \[Renata Dias Batista\] Liberar versão para testes: Liberar uma versão das telas de assinatura para a equipe de orquestração testar.
  - \[The group\] Reunião de planejamento: Realizar uma reunião de planejamento para discutir o esforço de implementação do inerce e a integração dos componentes na esteira nova.
  - \[Natan Rodrigues De Oliveira\] Configurar web hook: Finalizar as configurações de produção relacionadas ao web hook e validar o comportamento dos contratos na versão 3.
  - \[Natan Rodrigues De Oliveira\] Reportar status: Informar ao Guilherme até o final do dia sobre o status do garantidor e se haverá novas demandas de desenvolvimento para o contrato.

  
  

### Detalhes

  - **Criação das telas de assinatura**: Renata Dias Batista reporta que duas funcionalidades de backend foram concluídas e que o trabalho atual foca em mocks para a tela de assinatura. A tarefa 162 está pronta, a 161 aguarda liberação de PR, e a 163 encontra-se em desenvolvimento. Algumas dificuldades de layout, especificamente a numeração de etapas, foram identificadas e será agendada uma conversa com Erika Miwa Takahama para resolução.
  - **Status de testes e acesso de administrador**: Guilherme Malinski menciona que Natan Rodrigues De Oliveira está acompanhando os testes dos componentes da nova esteira e da esteira antiga. Maicon Barbosa Fiuza confirma a liberação do acesso de administrador ao ambiente de produção, o que permitirá concluir a configuração e iniciar os testes em staging.
  - **Cronograma para equipe de orquestração**: Henrique Luiz Sousa consulta a disponibilidade de uma versão das telas para a equipe de orquestração. Renata Dias Batista projeta que uma versão estará disponível para visualização amanhã, com Henrique Luiz Sousa estabelecendo a quarta-feira como meta para uma versão mais refinada visando o início das validações.
  - **Alinhamento sobre Inerce e integração de API**: Guilherme Malinski aponta a necessidade de adaptação da API e dos novos componentes. Debate-se se a responsabilidade de implementação cabe ao time atual ou à orquestração. Guilherme Malinski organizará uma reunião de planejamento para amanhã, incluindo a participação de Renato Filippelli, para alinhar os contextos dessa entrega.
  - **Correção no processamento de assinaturas**: Natan Rodrigues De Oliveira descreve uma falha no processamento de pagamentos após o fechamento do envelope. O sistema, que operava com filtro de CCB, passou a gerar solicitações de pagamento indevidas por outros documentos. Natan Rodrigues De Oliveira trata essa questão como débito técnico e finaliza configurações de produção relativas a webhooks.
  - **Ajustes em débitos de LAP e QI**: Natan Rodrigues De Oliveira indica a necessidade de ajustes para filtrar documentos de QI externo e registrar valores para débitos veiculares na nova esteira, conforme documentado no card 147. Natan Rodrigues De Oliveira priorizará essas atividades conforme a demanda, focando inicialmente no tema do garantidor conforme mapeado para o trimestre.
  - **Gestão de prioridades e estratégias de entrega**: Renato Filippelli questiona a diluição de esforços entre temas paralelos como Auto Equity, estruturação e reestruturação. Guilherme Malinski esclarece a estratégia da "CCB mãe" e a necessidade de migração de três esteiras para este contrato até o final do trimestre, reforçando que as prioridades serão geridas para manter o foco nas entregas críticas.
  - **Plano de ação e prioridades imediatas**: Natan Rodrigues De Oliveira confirma que a prioridade atual é a resolução do problema de assinatura do garantidor, tema que está sendo discutido com Neri. Guilherme Malinski concorda em ajustar a pauta da reunião de planejamento de amanhã (agendada das 14h às 15h) de acordo com o surgimento de novas tarefas, garantindo que o time foque no que é urgente e apoiando as atividades de teste.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lmn1K-25rpfdTL-Ao26LDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 22, 2026

## \[Contracts\] Daily - Transcrição

### 00:00:19

  

**Maicon Barbosa Fiuza:** E aí? Bom dia.

**Renata Dias Batista:** Ei gente, bom

**Maicon Barbosa Fiuza:** Bom

**Henrique Luiz Sousa:** Bom dia. Bom dia,

**Renata Dias Batista:** dia.

**Henrique Luiz Sousa:** Marco. Bom dia, Re.

**Maicon Barbosa Fiuza:** dia,

**Henrique Luiz Sousa:** Mais uma semaninha começando.

**Renata Dias Batista:** Tem muito frio. Tá bom. Eu tô com a animação do Michael, você viu, né?

**Maicon Barbosa Fiuza:** congelante, mas estão

**Henrique Luiz Sousa:** Meu Deus do céu, não me fala isso. Eu eu vou precisar fazer um um sistema de aquecimento na minha casa. Não vai ter jeito. Eu tava tava olhando agora aqui, né? Lá fora tá 22º. Deixa eu ver quanto tá. 23. E a minha casa parece que tá sei lá, menos C.

**Maicon Barbosa Fiuza:** Caracas.

**Renata Dias Batista:** É, é tenso.

**Henrique Luiz Sousa:** Gente, eu tô de blusa, tô de calça, tô de meia e eu tô me sentindo congelando. Eu não não consigo

**Maicon Barbosa Fiuza:** Aqui em casa demora para esquentar também um pouco.

  
  

### 00:01:15

  

**Renata Dias Batista:** É.

**Henrique Luiz Sousa:** entender.

**Maicon Barbosa Fiuza:** Assim, eu sinto que lá no final da tarde que a casa parece que pegou o sol, deu uma aquecida, segurou mais assim a temperatura, porque de manhã também é muito frio.

**Henrique Luiz Sousa:** É uma hora dessa da saudade de Fortaleza, né? né, Michael? Ai,

**Maicon Barbosa Fiuza:** Ai, e o inverno começou agora,

**Henrique Luiz Sousa:** ai.

**Maicon Barbosa Fiuza:** né, de verdade. Acho que começou domingo. Aí a tendência é

**Henrique Luiz Sousa:** É verdade, verdade.

**Maicon Barbosa Fiuza:** piorar.

**Henrique Luiz Sousa:** Eu tava na lá em Components, na o Gabriel tava comentando que vai chegar uma frente fria ainda para lá, né? Ele mora, ele mora no Paraná.

**Maicon Barbosa Fiuza:** Hum. Put.

**Henrique Luiz Sousa:** Aí ele falou que tá previsto para essa semana uma frente fria lá, que eh a expectativa é que chegue a 4 5º.

**Maicon Barbosa Fiuza:** Nossa.

**Henrique Luiz Sousa:** Daqui a pouco sobe, vem para cá também, né? Daqui a pouco sobe.

**Maicon Barbosa Fiuza:** Uhum.

**Henrique Luiz Sousa:** Campinas, São Paulo,

  
  

### 00:02:23

  

**Maicon Barbosa Fiuza:** É bo que tá em Minas aí.

**Henrique Luiz Sousa:** eh, BH.

**Maicon Barbosa Fiuza:** Cuidado.

**Renata Dias Batista:** Mandar passar direto, subir direto São Paulo. Aqui não, São Paulo tá para baixo. É, não pode parar por aí.

**Henrique Luiz Sousa:** É,

**Renata Dias Batista:** Segura ela aí.

**Maicon Barbosa Fiuza:** A gente segura para você,

**Henrique Luiz Sousa:** é.

**Maicon Barbosa Fiuza:** mas depois a gente manda,

**Henrique Luiz Sousa:** Em vez de ir para Minas, vai pro litoral,

**Maicon Barbosa Fiuza:** tá?

**Henrique Luiz Sousa:** né? manda pro litoral

**Renata Dias Batista:** É,

**Henrique Luiz Sousa:** ali.

**Renata Dias Batista:** dá uma repassada ali porque tá difícil.

**Erika Miwa Takahama:** Bom dia,

**Henrique Luiz Sousa:** Bom

**Renata Dias Batista:** Bom dia,

**Henrique Luiz Sousa:** dia,

**Maicon Barbosa Fiuza:** B

**Henrique Luiz Sousa:** vamos começar dele.

**Maicon Barbosa Fiuza:** mandar aqui pra gente hoje. Boa. Aqui nas revoluções tem um comatã, né? Mas acho que ele acho que ele não entrou ainda.

**Henrique Luiz Sousa:** Uhum.

**Maicon Barbosa Fiuza:** Pois ele entrando. Depois eu volto aqui.

  
  

### 00:03:35

  

**Henrique Luiz Sousa:** Boa.

**Maicon Barbosa Fiuza:** Ai do eu vi que ele subiu esse cara já, mas ele entrando a gente confirma aqui. Manda para don aí. Criação das telas de assinatura.

**Renata Dias Batista:** Eh, eu tenho duas do back end ali para eu poder liberar hoje que já tão tão prontas. E aí, enquanto isso, eu tô trabalhando com MOC na tela. Eh, deixa eu ver. Essa 162 também já tá pronta aqui. Eu preciso liberar o PR do 161 para ir pro 62. Aí, enquanto isso, eu tô trabalhando já na 163. Então, a questão das telas já estão funcionando. Eh, e aí, eh, tá faltando mesmo questões de layout ainda para eu mexer, mas tem bastante coisinha ali já funcionando. E aí depois eu vou conversar ali bastante com a Érica, que tem alguns pontinhos ali que eu que eu vi que eu não consegui fazer,

**Maicon Barbosa Fiuza:** Так.

**Renata Dias Batista:** por exemplo, a questão de eh numerar, sabe, a tela, etapa um, etapa dois, essa parte ali eu não conseguia. E aí eu eh a gente conversa sobre o layout depois mais tarde.

  
  

### 00:04:44

  

**Maicon Barbosa Fiuza:** Tem cont outros segmentos. Acho que o Nat já subiu tudo. Eu acho que esse aqui é mais o teste. Opa, alguém pode

**Guilherme Malinski:** É, é isso que eu ia comentar. O, eu falei com o Natã ali,

**Maicon Barbosa Fiuza:** falar.

**Guilherme Malinski:** ele tá acompanhando os testes do superfício que a galera tá liberando do Autoc antiga esteira ali e o da nova que eles estão terminando de implementar ali também para PCCB mãe, ele tá acompanhando ali, tá?

**Henrique Luiz Sousa:** Вот.

**Guilherme Malinski:** Aí a galera sempre manda ali nas trads também do do core components, ele tá respondendo ali para apoiar, tá?

**Maicon Barbosa Fiuza:** Boa. Ã, esse daqui ficou para Q3, né? E aqui, finalmente deu bom lá. O Henrique conseguiu ali a liberação do acesso de prod ali, né, de admin. Então, agora estou desbloqueado, finalmente. Então, a ideia hoje é terminar essa configuração e partir pros testes em staging já da implementação. E de quadro é isso, né?

  
  

### 00:05:48

  

**Maicon Barbosa Fiuza:** Acho que Natan acabouando.

**Henrique Luiz Sousa:** Boa. Eh, eu tenho um ponto rapidinho sobre sobre as telas que a Rita tá fazendo. Eh, R, você acha que mais ou menos, né, eh, quando quando que a gente consegue já ter uma uma versão pro pessoal da lá de orquestração começar a utilizar,

**Renata Dias Batista:** Hum. Eu acho que não sei. Eh, acho que já deve dar para subir. Eh,

**Henrique Luiz Sousa:** tá?

**Renata Dias Batista:** eu tô conseguindo rodar aqui na minha máquina. Eh,

**Henrique Luiz Sousa:** Uhum.

**Renata Dias Batista:** não sei exatamente como funciona a stage, mas eu posso procurar ali ver. Eh, né?

**Henrique Luiz Sousa:** Uhum.

**Renata Dias Batista:** Qualquer coisa perguntar no Natão, mas alguém que tenha mais eh conhecimento ali. E eu acho que amanhã já deve dar paraa gente liberar uma versão ali para eles dar uma olhada

**Henrique Luiz Sousa:** Ah, legal, legal.

**Renata Dias Batista:** assim.

**Henrique Luiz Sousa:** Eh, eles estão com a expectativa de da gente liberar para eles até o fim da semana e aí na semana que vem eles já começarem a a aos os testes, né, lá do lado deles. Mas acho que vale a gente trabalhar com com o foco aí em tentar mais ou menos em quarta-feira já ter uma versão mais fechadinha para para já ir começando umas primeiras validações.

  
  

### 00:07:06

  

**Henrique Luiz Sousa:** Olí,

**Guilherme Malinski:** Aí tem um ponto,

**Renata Dias Batista:** S

**Guilherme Malinski:** acho que eles teriam que aí teria aquele papo que a gente fala do inerce,

**Henrique Luiz Sousa:** Gu.

**Guilherme Malinski:** né? Porque eles teriam que adaptar aquela API lá para chamar a nova e depois mirar para chamar esses componentes novos, que é o que a R tá criando, né? Eh, você acha que não vale essa semana amanhã?

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** Acha puxar uma planin para ver se a gente consegue ver com o Natal se ele consegue puxando uma spike para fazer esse ner

**Henrique Luiz Sousa:** Hum. Então,

**Guilherme Malinski:** lá.

**Henrique Luiz Sousa:** eu tinha entendido no último papo que que eles iam puxar do lado deles. Ô, ô, Gui, não sei se eu se eu viajei, mas naquela na agenda de sexta a Tati tinha falado que que que eles iam fazer de

**Guilherme Malinski:** Eu

**Renato Filippelli:** Eu tô com do do

**Henrique Luiz Sousa:** lá, né?

**Renato Filippelli:** Gui e seria iners

**Henrique Luiz Sousa:** Hã, era inercércio mesmo.

**Guilherme Malinski:** acho.

**Henrique Luiz Sousa:** Ah, não.

**Renato Filippelli:** mesmo.

**Henrique Luiz Sousa:** Então eu devo ter me confundido com com as coisas.

  
  

### 00:07:56

  

**Henrique Luiz Sousa:** Então

**Guilherme Malinski:** Eh,

**Renato Filippelli:** E o Renan comentou,

**Guilherme Malinski:** eu lembro que oh,

**Renato Filippelli:** né? É o Renan que comentou.

**Henrique Luiz Sousa:** beleza.

**Renato Filippelli:** essa

**Guilherme Malinski:** isso eh, ele comentou, acho,

**Renato Filippelli:** parte.

**Guilherme Malinski:** de eh de implementando lá. Acho que ele embolou, né, que a gente tava falando de trch contract junto lá. Acho que ficou com curso mesmo. Mas foi isso, porque eles têm umas tarefas lá naquele PMO deles implementarem os nossos componentes também, né? Daí acho que ele passou pelo de contract lá que ele tinha previsto para ele. Só que se eu não sei o esforço para eles lá,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** mas eu acho que não sei se vai dar tempo, sabe? Considerando o tempo que eles têm lá para fazer isso. E daí acho que seria legal a gente fazer, né? Já que a gente tem o domínio aqui dessa esteira e aí seria até um ganho aqui pro nosso time, né? para dar essa visibilidade da entrega para lá, né? Aí, que que você acha?

  
  

### 00:08:40

  

**Guilherme Malinski:** Porque eu posso puxar amanhã daí, sabe, um uma planinha ali só para explicar o contexto. Aí o Renato entra junto lá, a gente conversa para poder dar contexto pros meninos e aí a gente já vai trabalhando nisso, sabe? Concordo que talvez em uma semana e dois dias não dê pra gente fazer tudo, mas acho que da mesma forma que eles teriam que ter o esforço para lá, a gente pode puxar para cá e já integrar eles na esteira nova de compra com isso

**Henrique Luiz Sousa:** Boa,

**Guilherme Malinski:** aqui,

**Henrique Luiz Sousa:** boa. Não, beleza. Acho que faz sentido. Sim, Gu. Puxa, puxa um papo amanhã, então a gente já conversa com todo

**Guilherme Malinski:** ó. Fechou.

**Henrique Luiz Sousa:** mundo.

**Guilherme Malinski:** No meu lado. É isso, galera. Vocês tm mais algum ponto, alguma

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** coisa?

**Henrique Luiz Sousa:** Maon, se você puder voltar a tela aí, só pra gente passar os pontos do do Natã também, aproveitando que ele chegou

**Maicon Barbosa Fiuza:** Boa. Deixa eu mandar

**Henrique Luiz Sousa:** aí.

  
  

### 00:09:34

  

**Maicon Barbosa Fiuza:** aqui. Boa. Tem uma de pequenas evoluções aqui, Anatã. Acho que é processamento de assinatura de contrato após fechamento do envelope.

**Natan Rodrigues De Oliveira:** Opa, alô. Eh, bom dia, pessoal. Eu tava focado ali e acabei esquecendo da, tá? Perdoa aí.

**Henrique Luiz Sousa:** Tranquilo.

**Natan Rodrigues De Oliveira:** Eh, esse cara, eu tô tô tentando ver ali uma questão que cartões inseriu aqui em cont, eh, que a gente tá processando pagamento para cada documento assinado, né? E aí antes a gente só processava para CCB, então a gente filtrava pelo tipo de documento de CCB e aí processava o pagamento, mas agora não. Então, por exemplo, se der um erro ali nas assinaturas e um cliente consignado assinar o contrato de débito em conta, mas não a CCB, a gente solicita pagamento sem a CCB assinada, né? Isso é um furo. Aí ah, isso condiz ali com a questão do Garante Tour que a gente tá testando aqui, eu e o André. Então eu tô tentando fazer esse fix aí, tá?

  
  

### 00:10:43

  

**Natan Rodrigues De Oliveira:** Esse é não é um fix, é um é um débito técnico que talvez cartões deixou aqui pra gente, não sei. Eh, mas aí eu tô tô ajudando nisso por conta de garantidor e tô finalizando ali umas configurações principalmente de produção com relação ao web hook, tá? Eh, fazendo isso, eu já consigo subir e aí a gente pode ver de ligar, né, ligar a flag ali para ver como é que se comporta os contratos passando pela V3. Beleza. Deixa eu ver se tem alguma coisa mais.

**Maicon Barbosa Fiuza:** que foi, né? Esse

**Natan Rodrigues De Oliveira:** É, essa daí tá em produção.

**Maicon Barbosa Fiuza:** daqui,

**Natan Rodrigues De Oliveira:** Pode arrastar.

**Maicon Barbosa Fiuza:** acho que o outro que tinha dos testes aqui,

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** Так.

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** boa. Essa questão dos testes para outros segmentos, tem um ponto ali que o o Felipe levantou para mim semana passada, eu vou ter que retomar, eh, que é a questão ali dos débitos lá da Lap. Parece que houve também algumas alterações de de contrato. Aí a gente vai ter que se adaptar aqui para passar principalmente IAPI, né?

  
  

### 00:11:46

  

**Natan Rodrigues De Oliveira:** Então, vamos ter que filtrar o que que não é IQ interno, eh, mas IQ externo. A gente tem que pegar o document ID para passar pro banquinho e débitos do débitos veiculares, a gente vai ter só que registrar ali qual que é o montante eh para passar pro banquinho, uma vez que ainda não tem documento a ser pago, né? Não tem uma chave Pix, não tem um boleto, coisa desse tipo. Então tem que só fazer esse ajuste também. E aí, ô Maicon, pode abrir essa esse card aí, por favor? 147. Eu acho que eu deixei isso registrado, tá? É que não tá aparecendo aí.

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** Arrasta aí para baixo, please. Quando quando carregar.

**Maicon Barbosa Fiuza:** deixa eu ver esse aqui,

**Natan Rodrigues De Oliveira:** É, é isso aí. Isso aí eu deixei registrado aí.

**Maicon Barbosa Fiuza:** né? E

**Natan Rodrigues De Oliveira:** Pode colocar para o Du, talvez ele apareça.

**Maicon Barbosa Fiuza:** tá

**Natan Rodrigues De Oliveira:** Beleza. São esses pontos que eu tô atuando aí na correria, porque temos que entregar essa semana,

  
  

### 00:12:37

  

**Henrique Luiz Sousa:** Так.

**Natan Rodrigues De Oliveira:** né? É isso aí. M.

**Maicon Barbosa Fiuza:** boa, mano.

**Guilherme Malinski:** Uma dúvida só do débitos ali. Eh, deixa eu lembrar aqui. Ah, ele ele é para essa semana por conta da antiga esteira, né, que tá passando débitos. É isso, né? Porque a nova ainda não tá passando, certo?

**Natan Rodrigues De Oliveira:** Eh, a nova ainda não tá passando não. Isso aí é para estruturação e reestruturação.

**Guilherme Malinski:** Ah, é, tem esse fluxo também. Tá bom.

**Natan Rodrigues De Oliveira:** É. E aí eu acho que é em cima da nova esteira,

**Guilherme Malinski:** Tá.

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** É, tá nova esteira de top lá.

**Henrique Luiz Sousa:** Ja.

**Guilherme Malinski:** É isso mesmo,

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** cara. Até esse fluxo passando aqui. É mesmo,

**Natan Rodrigues De Oliveira:** É. E aí? E aí assim,

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** ô Gui, eu não, eu eu só fiquei sabendo semana passada que eles iam entregar eh débitos de Zap e

  
  

### 00:13:29

  

**Guilherme Malinski:** Eu também não

**Natan Rodrigues De Oliveira:** esse Q, né, esse esse

**Guilherme Malinski:** sabia, cara. Eu achei que era a Q3,

**Natan Rodrigues De Oliveira:** trimestre.

**Guilherme Malinski:** tá? Também o de reestruturação. Estruturação. Eu imaginei que eles iam passar lá primeiro perfil ouro na esteira antiga e renda e residência. Eles iam esperar o nosso componente ficar pronto para ver se ia dar tempo de passar esse perfil também, né? Mas tá bom. Acho que tudo bem também.

**Natan Rodrigues De Oliveira:** Não, fechou. Aí eu eu tô priorizando o garantidor, tá? que é o que já tava mapeado, né, lá no começo do do trimestre. Aí quando sobrar tempo, eu vou eu vou atacar esse ponto, porque é um ponto também de alteração de de interface, porque senão vai começar a dar erro quando começar a passar débito. Aqui não,

**Guilherme Malinski:** o garantidor, débito com garantidor.

**Natan Rodrigues De Oliveira:** o o débito débito Zapay ali, tá?

**Guilherme Malinski:** E o garantidor você vai focar no quê?

**Natan Rodrigues De Oliveira:** Garantidor.

  
  

### 00:14:25

  

**Natan Rodrigues De Oliveira:** Eu tô focando na assinatura. Aparentemente só o proposer que recebeu que recebeu o link de assinatura. E aí eu tô conversando ali com o Neri, né? Em teoria não é problema do nosso lado pedir pro Ner revisar como é que ele enviou a essa request pra gente, se tinha lá dentro a a pessoa garantidora.

**Guilherme Malinski:** Demorou.

**Natan Rodrigues De Oliveira:** Tá,

**Guilherme Malinski:** Você vai me avisando daí desse do garantidor ali que daí eu vejo com o André coisa também,

**Natan Rodrigues De Oliveira:** tá, tá.

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Fechou.

**Renato Filippelli:** Eh, eu tô achando que a gente tem vários temas em paralelo. Só não sei se a gente tá com esforço 100% no tema que a gente precisa entregar esse quarter aí que eu ia ver com Ronaldo e de conversar com o pessoal do auto equity também e estruturação e reestruturação é outro time pra gente fazer um catadão do que de fato a gente precisa atacar. Gui, não sei se tem essa visão a nível de da parte de produto ali, mas para mim tá um pouco confuso,

**Guilherme Malinski:** Cara,

**Renato Filippelli:** tá?

**Guilherme Malinski:** boa é que que aconteceu, né?

  
  

### 00:15:25

  

**Guilherme Malinski:** Eh, com aquela definição de CCB mãe que a gente teve lá no Imperson, que teve várias agendas, acabou que as três esteiras precisariam migrar para passar por contrax o quanto

**Renato Filippelli:** M.

**Guilherme Malinski:** antes com todos os perfis que começassem eh começaria a ter originação de Lídia ali, né? Então, a nova esteira, que é a que você tá atacando com orquestrador, que é a esteira de first, a gente teve que adaptar para chamar CCB mãe pro perfil ouro. Isso é simples, né? E aí a gente tá liberando para outros perfis. Ele quer renda, residência vistoria, mas em contra isso não impacta essa tropinha aí não. Beleza? Aí tem a antiga esteira de alta que eles teriam que emigrar todos os perfis, que daí tem débito garantidor, tem IQ externo, IQ interno, tem IQ interno, não, só IQ externo. Eles precisariam passar por contraxo até o fim de Q2 também para todo mundo entrar na estrutura de CCB mãe. E tem a esteira de reestruturação e estruturação que é top.

**Maicon Barbosa Fiuza:** Yeah.

**Guilherme Malinski:** E aí paraa estruturação e estruturação, a gente, eu também não sabia desse esforço pro débito nesse momento agora para lá.

  
  

### 00:16:40

  

**Guilherme Malinski:** Eu imaginei pro garantidor, por isso que até a gente mapeou ali na tarefa que o Nat tinha puxado para olhar pro garantidor e IQ externo, que é o que a gente previu, mas o débitos a gente não tinha considerado. Eu acho que é o único esforço que fugiu um pouco do planejado ali, sabe? Porque nem a nova arquitetura tá pegando débitos, né? Então a gente

**Renato Filippelli:** Eh, na verdade o pessoal de estruturação e reestruturação tão desenvolvendo em cima da nova arquitetura já. Aí acho que eles já tão avançado nesse ponto,

**Guilherme Malinski:** o é,

**Renato Filippelli:** talvez, pelo

**Guilherme Malinski:** eu acho que foi, é porque a gente falava com a Tati lá,

**Renato Filippelli:** que

**Guilherme Malinski:** até garantidor era Q3, né? Só que antecipou por conta da antiga esteira de alta, né? E foi mais por isso,

**Renato Filippelli:** é o que eu tô achando que talvez o que vai cair é o nosso innerce ali na parte de de widget de priorização,

**Guilherme Malinski:** né? Para aqui.

**Renato Filippelli:** mas aí eu acho que precisa ter esse alinhamento de priorizações,

**Guilherme Malinski:** É,

  
  

### 00:17:37

  

**Renato Filippelli:** sabe?

**Guilherme Malinski:** tá bom.

**Renato Filippelli:** Eu acho que tá com a Tati tudo agora,

**Guilherme Malinski:** Tá. Eh,

**Renato Filippelli:** né? Pelo que eu

**Guilherme Malinski:** eh, a nova esteira. Reestruturação. Estruturação. Isso. Tá tudo com ela agora.

**Renato Filippelli:** entendi.

**Guilherme Malinski:** Eh, ô, Natã, vamos fazer assim, esse do garantidor, você me dá um toque hoje ali, se der, se o André responder você para ver se vai ter esforço de alguma coisa. Esse do débitos, eh, você vai ter que implementar ainda, pelo que eu entendi, né, a instrução pra gente pegar o montante que vai ser passado na lap para passar adiante, certo? O valor total de débito,

**Natan Rodrigues De Oliveira:** Eh, sim, sim. Eu tenho que implementar, mas é uma coisa pequena,

**Guilherme Malinski:** tá pequeno, tá?

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** se consegue até hoje o fim da tarde ali, a gente vê se vai prever mais algum novo, algum novo esforço para essa tarefa de cont outros segmentos ali, porque o que que a gente tava alinhando antes, enquanto você não tava aqui, eh, a nova arquitetura de auto para eles utilizarem a nossa assinatura em tela que a Renata tá

  
  

### 00:18:31

  

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** fazendo, eles vão ter que entrar no contract novo que a gente criou lá, a nova API, a nova estrutura de template que a BU que tem que passar pra gente e depois chamar a nossa tela.

**Natan Rodrigues De Oliveira:** Так.

**Guilherme Malinski:** A gente estava pensando em trazer esse inercer para cá para apoiá-los a migrar pr provox aqui. Se tiver muita tarefa nova desse contract, outros segmentos pra gente poder fechar, aí a gente entende que vai cair esse iners que eu puxei uma playing para amanhã pra gente só conversar, ver como que a gente estrutura isso.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Se não tiver mais nenhuma tarefa aí a gente só apoia ali nos testes, tipo que é o que você tem feito ali. Eu imagino que toma bastante tempo também.

**Natan Rodrigues De Oliveira:** Что?

**Guilherme Malinski:** Mas daí em paralelo a gente tenta ir fazer iniciers com a galera, sabe? Para poder apoiar, que vai ser uma das principais prioridades ali depois, tá? Só pra gente dosar ali o as tarefas que a galera tá pedindo. Eu tenho visão também do que eles estão pedindo para você. E aí eu entendo a esse a necessidade do momento, né? Se vai ser para reestruturação, estruturação, se a gente prioriza a nova arquitetura lá de auto perché para passar aqui por controx,

  
  

### 00:19:47

  

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** beleza? até o fim do dia ali, até umas 4:30, 4 horas, sem problema. Você puder me

**Natan Rodrigues De Oliveira:** Ô Gui, mas só um ponto assim,

**Guilherme Malinski:** avisar,

**Natan Rodrigues De Oliveira:** a a gente não tem mais tarefas, não, tá? O que eu tô fazendo com relação a outros segmentos é justamente fazendo ajustes. Então são são bugs, coisas desse tipo.

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** O que eu falei sobre os débitos lá é específico de estruturação e reestruturação que eu tô deixando para depois porque eles nem começaram a implementar ainda, pelo que eu entendi do Felipe, tá?

**Guilherme Malinski:** Tá boa. É isso mesmo,

**Natan Rodrigues De Oliveira:** Então assim,

**Guilherme Malinski:** sabe? Ah,

**Natan Rodrigues De Oliveira:** ah,

**Guilherme Malinski:** não é exatamente isso,

**Natan Rodrigues De Oliveira:** beleza.

**Guilherme Malinski:** sabe? Se surgir novas,

**Natan Rodrigues De Oliveira:** Tá, tá,

**Guilherme Malinski:** conforme você tá falando com a galera,

**Natan Rodrigues De Oliveira:** eu vou

**Guilherme Malinski:** isso aí você me avisa, tipo,

**Natan Rodrigues De Oliveira:** avisando.

**Guilherme Malinski:** se der para passar um macroexforço ali, que nem você falou, ah, débitos é pint no ajuste.

  
  

### 00:20:27

  

**Guilherme Malinski:** Já me dá uma uma visão aqui dessa semana do que que dá pra gente organizando,

**Natan Rodrigues De Oliveira:** Não, fechou.

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Aí, eh, eu, eu e Neri, a gente tá correndo para testar o garantidor porque ele falou que Gabi quer ligar

**Guilherme Malinski:** Tá bom.

**Natan Rodrigues De Oliveira:** amanhã esse cara.

**Guilherme Malinski:** Tá, tá bom.

**Natan Rodrigues De Oliveira:** Então, isso aí é a minha prioridade de hoje, tá?

**Guilherme Malinski:** Não, tranquilo. Beleza.

**Natan Rodrigues De Oliveira:** Mas qualquer coisa a gente vai conversando,

**Guilherme Malinski:** Não, fechado isso daí. Tranquilo também. Beleza. Daí você me dá um toque até o fim do dia ali,

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** só para ver se vai ter mais alguma coisa e aí eu já consigo passar essa, ver se dá para trazer essa plan para cá ou se a gente apoia nesses ajustes que vão aparecendo ali,

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** entendeu?

**Natan Rodrigues De Oliveira:** fechou. Yeah.

**Guilherme Malinski:** Demorou. Acho que assim funciona, né, Renato? Daí a gente vê hoje ali o que que vai surgir de novo para contracts, pensando em outros perfis e todas essas três esteiras entrando aqui. Se não for, nem o Natá comentou, se não for outra coisa muito fora do radar ali, que é os testes que ele tá apoiando já, a gente acho que dá para pensar ali no iners. Sim, amanhã tá todo mundo junto ali. Eu marquei ele das duas às três, tá? Você tem um horário ali,

**Renato Filippelli:** Beleza.

**Guilherme Malinski:** eu acho. Mas fechou então,

**Renato Filippelli:** Não, tá tranquilo.

**Guilherme Malinski:** galera.

**Renato Filippelli:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Valeu,

**Renato Filippelli:** Oh.

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** Boa semana.

**Natan Rodrigues De Oliveira:** Valeu, gente. Fô,

**Guilherme Malinski:** Falou.

**Renata Dias Batista:** Ai,

**Guilherme Malinski:** M.

**Renata Dias Batista:** gente.

**Erika Miwa Takahama:** Ol.

  
  

### A transcrição foi encerrada após 00:21:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
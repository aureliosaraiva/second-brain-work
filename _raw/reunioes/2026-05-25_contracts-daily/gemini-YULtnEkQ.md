# ð Observações  

 mai. 25, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MjVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?usp=drive_web&tab=t.88vxluoeez52) 

  
  

### Resumo

Reunião abordou correções de idempotência, definições de responsabilidades operacionais e priorização do desenvolvimento de assinatura automática.  
  
**Correções e responsabilidades sistêmicas**  
Implementação de chaves de idempotência para contratos de auto equity evita chamadas duplicadas. Equipe esclareceu que demandas de sistemas legados devem seguir fluxos formais via KLO.  
  
**Atualizações técnicas e parametrização**  
Atualizações de Iframe e logs foram submetidas para revisão. Definiu-se que a Unidade de Negócio é responsável pelo envio do parâmetro de e-mail do garantidor.  
  
**Priorização de desenvolvimento futuro**  
Decisão de priorizar a funcionalidade de assinatura automática de cartão. Migração da API Click para a versão 3.0 viabiliza a futura implementação de widgets.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira, Guilherme Malinski\] Avaliar Alteracoes: Avaliar as ultimas alteracoes na API 1.9 para 3.0. Realizar uma dupla verificacao nas modificacoes enviadas na sexta-feira.
  - \[Renata Dias Batista\] Criar Fila: Criar a fila de processamento. Utilizar a fila existente temporariamente ate a conclusao da nova.
  - \[Natan Rodrigues De Oliveira\] Revisar Spike: Revisar as atualizacoes da spike de auditoria. Verificar se o conteudo esta de acordo com o que foi definido na ultima sexta-feira.
  - \[Guilherme Malinski\] Escrever Historia: Escrever a historia para a assinatura automatica de cartao. Mapear as dependencias alinhadas com o time de cartoes.
  - \[Guilherme Malinski\] Criar Telas: Desenvolver as telas de assinatura e sucesso. Migrar os elementos para widgets apos a aprovacao da API.
  - \[O grupo\] Distribuir Atividades: Mapear as atividades da CCB mae para os times. Assegurar que todos os dados na LAPE estejam alinhados com as equipes de cartoes e produtos.

  
  

### Detalhes

  - **Problemas de ID de Idempotência no Auto Equity**: Natan Rodrigues De Oliveira relata que a ausência de uma chave de idempotência nas solicitações de assinatura de auto equity tem gerado múltiplas chamadas para o mesmo contrato. Enquanto clientes consignados não são afetados por já possuírem essa chave, a falta dela causou o cancelamento de um contrato recente, e Natan está implementando uma correção para solucionar o problema ([00:00:00](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.c3uw9qfh6hga)).
  - **Responsabilidades no Fluxo de Trabalho de Sistemas Legados**: Há uma discussão para esclarecer as responsabilidades entre o time e o KLO quanto às esteiras de auto equity legado e auto fim. Natan Rodrigues De Oliveira pontua que a equipe é responsável pela nova esteira, mas não pelo auto fim, e orienta que os interessados criem cards formais para o KLO tratar as demandas de sistemas legados, evitando a dependência exclusiva de mensagens via Slack ([00:02:05](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.q3vxyvnvhsk4)).
  - **Atualizações no Iframe e Testes de Funcionalidades**: Renata Dias Batista informa que realizou o upload das alterações pendentes, incluindo uma correção de logs, e solicita uma revisão do código por parte de Natan Rodrigues De Oliveira ou Guilherme Malinski. A equipe confirma o recebimento das comunicações da V3 (e-mail e SMS), e Natan indica que, para outros segmentos, existe um Pull Request aprovado e pronto para produção, embora a prioridade atual seja a correção de bugs ([00:03:29](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.c6kuvj7mz95d)).
  - **Responsabilidade pelo Parâmetro de E-mail do Garantidor**: Guilherme Malinski levanta uma dúvida sobre qual área deve enviar o parâmetro que define o endereço de e-mail onde o garantidor deve receber a solicitação de assinatura. Natan Rodrigues De Oliveira esclarece que a responsabilidade pelo envio desse parâmetro é da Unidade de Negócio (BU) ([00:05:33](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.mmocq72prg36)).
  - **Status da Spike de Auditoria e Planejamento**: Natan Rodrigues De Oliveira e Renata Dias Batista discutem o estado da Spike de Auditoria detalhada por Maon. O grupo considera que o item já está pronto para desenvolvimento, porém, avalia priorizar a funcionalidade de assinatura automática de cartão em detrimento de outras tarefas atuais ([00:05:33](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.mmocq72prg36)).
  - **Desenvolvimento da Assinatura Automática de Cartão**: Guilherme Malinski realizou o alinhamento com Mateus, do time de cartões, para definir os requisitos da funcionalidade. A equipe planeja redigir a história para este item e, após a conclusão das tarefas de Renata Dias Batista, proceder com a criação das telas de assinatura e de sucesso ([00:06:27](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.fwedzjydm49c)).
  - **Utilização de Widgets e Migração da API Click**: Renato Filippelli questiona sobre o status da utilização de widgets pelas Unidades de Negócio. Guilherme Malinski explica que a equipe concluiu a migração da API da Click da versão 1.9 para a 3.0 e que, para viabilizar os widgets, é necessário finalizar a criação das telas de assinatura e de sucesso, conforme estipulado no planejamento do segundo trimestre ([00:08:31](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.6822j8ybykrm)).
  - **Coordenação do Projeto CCB Mãe**: Renato Filippelli consulta o time sobre a distribuição de atividades para o projeto "CCB mãe". Guilherme Malinski informa que Natan Rodrigues De Oliveira já está liderando o desenvolvimento e que a equipe está coordenando com Tati, Renan, Ronaldo e Anderson (do time de cartões) o mapeamento necessário de dados e parâmetros dentro do LAP ([00:09:38](https://docs.google.com/document/d/1GE5kDQf9FpkiMKpOW9GxDguRni9SiLN80m4YULtnEkQ/edit?ouid=108913238464406425154#heading=h.h4s8xjlpwckn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Jgqcy4JWi6W2yA2jcRsSDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 25 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** E aí, Renato? Bom,  
**Renato Filippelli:** Beleza. E você?  
**Natan Rodrigues De Oliveira:** é, tirando os bugs aqui, certinho.  
**Henrique Luiz Sousa:** E aí, pessoal? Bom  
**Natan Rodrigues De Oliveira:** Bom  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** dia,  
**Henrique Luiz Sousa:** dia,  
**Renato Filippelli:** bugs. Por que bugs?  
**Natan Rodrigues De Oliveira:** tem essa questão que eu acabei de subir ali, né, para para mim. Eh, a gente não tava com ID potência pro paraa solicitação de assinatura de autoecut. Eh, e aí eu vi pelo front end que a gente tá tendo várias chamadas pro mesmo contrato. Eu ainda não entendi o porquê. Faz tempo que a gente não sobe nada lá, né? E aí os clientes consignado não estão sentindo esse impacto porque eles têm eh e de potência ali, né? Aí eles estão conseguindo passar de boa. Aí o nosso caso de hoje, por exemplo, um dos contratos não conseguiu passar,  
**Renato Filippelli:** Eu  
**Natan Rodrigues De Oliveira:** foi cancelado inclusive muito por conta disso. Eh, aí eu tô subindo esse cara aqui agora.  
   
 

### 00:02:05

   
**Natan Rodrigues De Oliveira:** Aí chegou um outro, uma outra trado, de autoecit esteira legada. Chegou o Gabriel de Banking falando sobre autofim. Então, tá acontecendo muita coisa aí.  
**Renato Filippelli:** tenho dúvida aí, me ajuda aqui a entender. Eu ainda não não entendi muito na prática a responsabilidade de Cateló e a  
**Natan Rodrigues De Oliveira:** Hum.  
**Renato Filippelli:** gente não deveria ser Cateló.  
**Natan Rodrigues De Oliveira:** Sim. Eh, aí o que eu tô, o que eu tô tentando fazer é pedir pro pessoal criar cards, principalmente pro pessoal ali de autoe equity legado, né? Eles têm usado muitas trades do dos do slack que a gente tem ali. Aí eu tô pedindo para eles criarem o os cards, os chamados, né?  
**Renata Dias Batista:** Ка.  
**Natan Rodrigues De Oliveira:** Aí eu entendo que o pessoal de KLO vai conseguir ver e tratar.  
**Renato Filippelli:** Boa.  
**Natan Rodrigues De Oliveira:** Mas aí paraa nova esteira ainda ainda é a gente, porque a gente que tá  
**Renato Filippelli:** Sim.  
**Natan Rodrigues De Oliveira:** implementando. E Autofim não é com a gente. E falei pro Gabriel ali que não não é conosco. Bora começar, né, gente?  
   
 

### 00:03:29

   
**Natan Rodrigues De Oliveira:** Eu vou compartilhar a tela aqui, só um momento.  
**Guilherme Malinski:** Bora, bora. Bom  
**Natan Rodrigues De Oliveira:** Bom  
**Henrique Luiz Sousa:** Bom dia,  
**Natan Rodrigues De Oliveira:** dia.  
**Guilherme Malinski:** dia,  
**Renata Dias Batista:** Bom dia, gente.  
**Henrique Luiz Sousa:** Yeah.  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Renato Filippelli:** Че?  
**Natan Rodrigues De Oliveira:** Beleza. Pequenas evoluções. A gente não tem nada por enquanto. É iframe o rei quer comentar não.  
**Renata Dias Batista:** Eh, você testou hoje ou não? Eh, eu, cadê? Eu subi as últimas alterações que tava precisando lá na sexta,  
**Natan Rodrigues De Oliveira:** No.  
**Renata Dias Batista:** que não tava enviando, eu tinha apagado um log, aí apaguei um pedacinho lá do código junto. E aí, eh, tá só mesmo para você dar uma uma avaliada, porque eu já tô meio eh viciada já no nos testes e tudo mais. Então, só para, para dar uma conferida, uma dupla conferida, né? Mas aí essa aí já tá liberada.  
**Henrique Luiz Sousa:** Да.  
**Natan Rodrigues De Oliveira:** É, falta a gente fazer um teste,  
**Renata Dias Batista:** E é assim, ou você, o Guia,  
   
 

### 00:04:36

   
**Natan Rodrigues De Oliveira:** então.  
**Renata Dias Batista:** a Érica, só vocês mesmo para poder ver alguma coisa que eu não tenha visto. E faltou a gente criar a fila também,  
**Henrique Luiz Sousa:** Eh  
**Renata Dias Batista:** só que eu tô usando a a a que já tem hoje,  
**Natan Rodrigues De Oliveira:** Ah,  
**Renata Dias Batista:** né?  
**Natan Rodrigues De Oliveira:** beleza. Aí, só uma pergunta. A gente, a gente chegou a receber mensagem da V3, e-mail, SMS.  
**Renata Dias Batista:** Sim.  
**Natan Rodrigues De Oliveira:** Chegou. Beleza, fechou. Eh, criação das telas ainda não. E outros segmentos. Esse eu aqui eu tô implementando, tá? Tem um PR aberto, já tá aprovado. Posso colocar em produção. Tô dando prioridade pro bug, né? Como eu tinha comentado, esse cara aqui, eu tô fazendo uma revisão local. Já já eu abro code review também. Esse cara aqui já implementou,  
**Henrique Luiz Sousa:** Так.  
**Natan Rodrigues De Oliveira:** só preciso revisar e testar. Eh, mas por enquanto tá em andamento aqui, tá pessoal?  
   
 

### 00:05:33

   
**Natan Rodrigues De Oliveira:** Sem bloqueios, só dividindo, eh, esforço ali com bugs da nova esteira, como eu comentei para vocês. Alguém levantou a  
**Guilherme Malinski:** Ô, Natã, esse do garantidor aí,  
**Natan Rodrigues De Oliveira:** mão?  
**Guilherme Malinski:** só uma dúvida. Quem que vai enviar o parâmetro de onde o garantidor deve receber o e-mail para assinar?  
**Henrique Luiz Sousa:** Ja.  
**Guilherme Malinski:** É, é o, é quem vai usar o componente ali, né? É isso.  
**Natan Rodrigues De Oliveira:** Isso é a BU.  
**Guilherme Malinski:** Tá,  
**Natan Rodrigues De Oliveira:** A B que tem que enviar.  
**Guilherme Malinski:** tá bom.  
**Natan Rodrigues De Oliveira:** Beleza. Eh, fechou. Tem esse card aqui. Ah, esse daqui é o a Spike, né? Ah, eu eu não sei se Ô, ô, Renata, o Maon comentou contigo se ele finalizou, se ele colocou as coisas aqui ou em algum documento.  
**Renata Dias Batista:** Não, não comentou nada específico não. A gente tinha, ele tinha repassado, né? falou que ia colocar,  
**Natan Rodrigues De Oliveira:** Aham.  
**Renata Dias Batista:** mas não não falou mais nada  
   
 

### 00:06:27

   
**Natan Rodrigues De Oliveira:** Ó, esses pontos aqui, eh, esse aqui foi a a ética que  
**Renata Dias Batista:** não.  
**Henrique Luiz Sousa:** Что?  
**Natan Rodrigues De Oliveira:** comentou. Beleza, eu posso dar uma olhada para ver se ele atualizou conforme as coisas que a gente discutiu na sexta-feira? Eh, eu acho que sim, tá? Eu acho que sim. Auditoria. Beleza? Então eu entendo que esse cara aqui já estaria pronto para desenvolvimento. Só falta a gente dar uma revisão, né, do que o Michael escreveu aqui e aí a gente poderia pegar na próxima  
**Renata Dias Batista:** Uhum.  
**Natan Rodrigues De Oliveira:** aí.  
**Renata Dias Batista:** Tá.  
**Natan Rodrigues De Oliveira:** Manda aí,  
**Guilherme Malinski:** Aí, eh, eu não sei se esse daí a gente só consegue mapear as tarefas ali conforme o Maon detalhou,  
**Natan Rodrigues De Oliveira:** Gu.  
**Guilherme Malinski:** porque daí a gente vai puxar outro, tá? Acho que tem mais prioridade, principalmente aquele da assinatura automática do cartão. Esse daí eu tenho que escrever a história ainda,  
**Natan Rodrigues De Oliveira:** Tak.  
**Guilherme Malinski:** tá? Eu eu falei com esqueci o nome do menino lá de cartões, acho que é Mateus, não sei.  
   
 

### 00:07:30

   
**Guilherme Malinski:** Eu falei com o Mateus, ele me ajudou aqui a mapear um pouquinho lá das coisas que eles iam usar aqui do nosso lado. Então acho que agora do meu lado eu consigo escrever aqui pra gente não ter dúvida na hora de eu apresentar o refinamento, tá? Então essa daí já vai liberar e aí na sequência depois do da Renata,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** a gente pode puxar a criação das telas,  
**Henrique Luiz Sousa:** Meu pai Aí  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** tá  
**Guilherme Malinski:** de assinatura e sucesso ali que tá ali em spike e  
**Natan Rodrigues De Oliveira:** Beleza,  
**Guilherme Malinski:** aí você segue na sua também.  
**Natan Rodrigues De Oliveira:** beleza.  
**Guilherme Malinski:** Ô  
**Henrique Luiz Sousa:** aí  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** na,  
**Natan Rodrigues De Oliveira:** Beleza, gente de board. É isso. Algum comentário?  
**Henrique Luiz Sousa:** A ver,  
**Guilherme Malinski:** acho que além de todas esses que eu já fiz, não, já foi.  
**Natan Rodrigues De Oliveira:** Manda aí o Renato.  
**Renato Filippelli:** Boa. Obrigado. Eh, utilização de widget pelas BUUS. A gente tem, eu lembro que a gente conversou, acho que duas, três semanas atrás, tava pendente alguma, alguma coisa no iframe, se eu não me engano.  
   
 

### 00:08:31

   
**Renato Filippelli:** Não, eu não anotei aqui. Tô tentando resgatar de cabeça para  
**Guilherme Malinski:** E a criação das telas tem que a a Renata, ela implementou a migração da API 1.9 para 3.0 da Click,  
**Renato Filippelli:** no  
**Guilherme Malinski:** tá? Pra gente poder utilizar. E aí agora a gente precisa criar as telinhas lá de assinatura e a tela de sucesso também. Feito isso, a gente consegue migrar essas telas para widits lá, tá? É isso que falta.  
**Renato Filippelli:** boa. Aí tá no nosso planejamento de Q2, né?  
**Guilherme Malinski:** Isso aí, assim que a Renata liberar essa dela com os testes do Nat da API,  
**Renato Filippelli:** Boa.  
**Guilherme Malinski:** já dá para puxar a criação das telas.  
**Renato Filippelli:** Beleza. Valeu.  
**Guilherme Malinski:** Será?  
**Renato Filippelli:** Outro ponto que eu ia comentar, eh, aí é mais pedir ajuda para você, Gui, eh, do papo de CCB mãe lá, a gente chegou a bater o martelo no a nível, a gente teve as conversas no imperson, né? Mas sinceramente,  
**Guilherme Malinski:** Sim,  
**Renato Filippelli:** eu não sei se já já dissolvemos as os as atividades pros times.  
   
 

### 00:09:38

   
**Guilherme Malinski:** boa. Do nosso lado, o Natã já tá puxando, tá? O que dá pra gente ir mexendo sem algum dado na Lap enquanto? Eu não sei se a galera já mapeou todos os dados na Lap lá com a Tati, o Renan e o Ronaldo. Eu já passei para eles lá que teoricamente precisaria ficar do lado de Lá ortor lá para fazer isso também. Já foi alinhado lá com o Anderson do time de cartões, tá? Caso na antiga esteira de alta eles precisem passar algum parâmetro, tem que alinhar lá com o time de Lap, que é o seu time lá também. Mas aqui do nosso lado a gente já tá em andamento,  
**Renato Filippelli:** Угуm.  
**Guilherme Malinski:** tá? Tudo que a gente pode adiantando para fazer, já tá no nosso radar, a gente tá fazendo. Mas é mais, eu entendo que é o que a gente mais conversou, tá? É mais o esforço da antiga esteira de auto nova de mandar os parâmetros na lap. Isso tá mapeado já.  
**Renato Filippelli:** Beleza.  
**Guilherme Malinski:** Belê, acho que é só tudo isso. Belê, fechou. Então,  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** galera,  
**Natan Rodrigues De Oliveira:** Olha,  
**Henrique Luiz Sousa:** Valeu,  
**Guilherme Malinski:** quant vocês like estamos juntos.  
**Henrique Luiz Sousa:** gente.  
**Renato Filippelli:** Valeu,  
**Henrique Luiz Sousa:** Boa semana para todos.  
**Natan Rodrigues De Oliveira:** gente.  
**Erika Miwa Takahama:** Valeu,  
**Renata Dias Batista:** Mais  
**Erika Miwa Takahama:** pessoal.  
**Henrique Luiz Sousa:** Não.  
**Guilherme Malinski:** เอ  
   
 

### A transcrição foi encerrada após 00:10:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
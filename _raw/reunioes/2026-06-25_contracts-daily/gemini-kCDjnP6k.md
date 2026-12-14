# **ð Observações**  

 jun. 25, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MjVUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?usp=drive_web&tab=t.ywq4et79s7xj) 

  
  

### **Resumo**

Discussões técnicas sobre automação e estratégia de implantação definiram prioridades de desenvolvimento para o 3 trimestre.  
  
**Atualizações técnicas e componentes**  
Melhorias seguem em testes enquanto falhas técnicas de autenticação são investigadas. O uso de widgets aguarda integração com a Interface de Programação de Aplicações 3.0.  
  
**Prioridades do 3 trimestre**  
Decidiu-se priorizar o desenvolvimento do garantidor antes de avançar na quitação externa. A equipe construirá internamente métricas para Cédulas de Crédito Bancário sem depender de times externos.  
  
**Estratégia de implementação**  
O lançamento integrará perfis de refinanciamento automático à estrutura principal de contratos. Ajustes de interface foram definidos para padronizar o design do componente de interação.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Configurar Flag: Configurar uma flag para a evolução das tarefas no ambiente de stage.
  - \[Renata Dias Batista\] Investigar Widget: Investigar a integração de contratos com a estrutura de widget em staging.
  - \[Renata Dias Batista\] Solicitar Ajuda: Solicitar ajuda técnica a Mateus Alcova sobre a implementação do fluxo de chamadas do widget.
  - \[Guilherme Malinski\] Alinhar Prioridades: Conversar com a Tati sobre o alinhamento das prioridades entre garantidor e IQ externo.
  - \[Maicon Barbosa Fiuza\] Finalizar Assinatura: Abrir PR para review das alterações no contrato e concluir o ajuste da assinatura automática.
  - \[Guilherme Malinski\] Documentar CCBs: Mapear e documentar o estado atual das CCBs mãe e os perfis ligados em uma trilha de acompanhamento.
  - \[Renata Dias Batista\] Centralizar carregamento: Centralizar o componente de carregamento horizontalmente no meio da página.
  - \[Renata Dias Batista\] Verificar carregador: Validar se o indicador de progresso verde esta carregando corretamente.
  - \[Renata Dias Batista\] Remover stepper: Remover ou comentar o componente de etapas para uso futuro.
  - \[Erika Miwa Takahama\] Enviar correções: Enviar a lista consolidada de ajustes de design e interface para a equipe técnica.
  - \[Renata Dias Batista\] Alterar fonte: Reduzir a espessura da fonte em todos os elementos da tela conforme as atualizações do Figma.
  - \[Renata Dias Batista\] Ajustar botão: Modificar a cor ou a borda do botao de opções para melhorar o contraste.
  - \[Renata Dias Batista\] Implementar cabeçalho: Adicionar o cabeçalho contendo o logotipo da Creditas alinhado à esquerda.
  - \[Erika Miwa Takahama\] Enviar ilustração: Fornecer o arquivo da ilustração correta para substituir o print na tela de sucesso.
  - \[Erika Miwa Takahama\] Revisar texto: Enviar a mensagem definitiva sobre o prazo de recebimento do crédito.
  - \[Renata Dias Batista\] Ajustar mobile: Centralizar textos e reduzir margens e preenchimentos nas telas de visualização móvel.
  - \[Renata Dias Batista\] Fixar botão mobile: Configurar o botao para permanecer fixo na parte inferior da tela em dispositivos móveis.
  - \[O grupo\] Testar tempo: Avaliar o tempo de carregamento do componente em ambiente de staging.

  
  

### **Detalhes**

  - **Atualizações de Pequenas Evoluções**: Maicon Barbosa Fiuza menciona que pequenas evoluções estão em processo de validação, com Natan Rodrigues De Oliveira codificando e aguardando testes em ambiente de \*stage\* ([00:00:13](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.c1hdwhffzqoe)).
  - **Resolução de Problemas Técnicos**: Maicon Barbosa Fiuza e Renata Dias Batista discutem uma falha que retorna erro 401 relacionada a um \*frame\*, com Renata Dias Batista iniciando uma investigação sobre o caso e notando lentidão na máquina local ([00:04:54](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.2bej84qpa8s9)).
  - **Uso de Widgets no Fluxo**: Renato Filippelli esclarece que, atualmente, nenhum produto utiliza o \*widget\* e a implementação pode exigir processos manuais ou auxílio de Mateus Alcova, pois a estrutura virá da API 3.0 ([00:06:05](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.ef60oxfdpoen)).
  - **Status do Garantidor e Débitos**: Natan Rodrigues De Oliveira reporta que o garantidor foi aprovado na V1, mas a V3 ainda apresenta problemas com notificações duplas. Testes de débitos fim a fim estão previstos para terça ou quarta-feira ([00:08:17](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.a1zuwdj6hh7i)).
  - **Planejamento para o Q3 e QI Externo**: Guilherme Malinski e Renato Filippelli discutem o planejamento para o Q3, focando na automação do fluxo de QI (Quitação) externo. Erika Miwa Takahama orienta alinhar com Tati, indicando que a prioridade é o garantidor primeiro e o QI externo posteriormente ([00:09:19](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.hsad55ozdf1s)).
  - **Progresso na Assinatura Automática**: Maicon Barbosa Fiuza realizou testes de assinatura automática em \*stage\* com sucesso para usuários cadastrados. A pessoa participante está finalizando ajustes em um \*pull request\* no \*contracts\* para padronizar a comunicação entre os módulos ([00:11:56](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.bycley21gpdg)).
  - **Estrutura de Base Analítica**: Guilherme Malinski questiona a necessidade de uma base analítica para CCBs (Cédulas de Crédito Bancário) mães e filhas. Renato Filippelli e a equipe concluem que se trata de uma estrutura de métricas de negócio que deve ser construída internamente, sem depender exclusivamente da equipe de \*data\* ([00:11:56](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.bycley21gpdg)).
  - **Visibilidade de Tarefas e Marcos**: Renato Filippelli solicita maior clareza sobre o status das tarefas e o progresso em relação aos marcos previstos para o trimestre, buscando uma visão mais transparente para todo o time ([00:18:31](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.od4te68nrmga)).
  - **Estrutura de CCB Mãe**: Guilherme Malinski, Natan Rodrigues De Oliveira e Renato Filippelli discutem a natureza das CCBs. Esclarece-se que perfis como garantidor e QI (interno/externo) funcionam independentemente da estrutura de CCB mãe, mas o \*rollout\* visa integrar esses perfis à estrutura de CCB mãe para padronização ([00:20:25](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.s8wzq8ckn591)).
  - **Processo de QI Externo**: Guilherme Malinski explica que, para o QI externo, a equipe referenciará o contrato no sistema sem a necessidade de ações complexas, permitindo que os analistas do banco sigam o processo manual de quitação ([00:26:52](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.um9p68r8j6od)).
  - **Estratégia de Rollout em Produção**: Natan Rodrigues De Oliveira, Guilherme Malinski e Renato Filippelli definem a estratégia de \*rollout\*. A equipe habilitará a estrutura de CCB mãe para os perfis de \*auto refim\* e outros, visando consolidar a origem de contratos dentro desta estrutura ([00:28:03](https://docs.google.com/document/d/1AkFsuZpyU7_sh5g3cKUf3u80Ktx3SD-3d_okCDjnP6k/edit?ouid=108913238464406425154#heading=h.r3cz1kb6jwzz)).
  - **Revisão de Interface do Widget**: Renata Dias Batista compartilha a tela com Erika Miwa Takahama para revisar a implementação do \*widget\*. Discutem-se ajustes de \*design\*, incluindo posicionamento de \*loading\* centralizado, remoção do \*stepper\* temporariamente, alinhamento de fontes e o texto de sucesso sobre o recebimento do dinheiro, com a pessoa participante responsável pelas alterações anotando os pontos de melhoria .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3e2VHn0SY7MrPdwj8NX_DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 25, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:13**

  

**Maicon Barbosa Fiuza:** Ai, e ainda beleza.

**Natan Rodrigues De Oliveira:** E aí, meu mano, beleza?

**Maicon Barbosa Fiuza:** Beleza. Minha câmera morreu aqui. Cetou. E aí, Renato?

**Erika Miwa Takahama:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Ja.

**Renato Filippelli:** Ja.

**Maicon Barbosa Fiuza:** M.

**Renata Dias Batista:** No.

**Natan Rodrigues De Oliveira:** Já é 35. Bora, bora começar aqui. Alguém compartilha a tela?

**Maicon Barbosa Fiuza:** aqui pra Boa começar aqui no pequenas evoluções. Tem um em validação aqui com Natal.

**Natan Rodrigues De Oliveira:** Pô, verdade. Eh, esse cara tá codificado. Falta eu testar em stage, tá? Mas eu tô olhando ali mais pro pro IQ no banquinho e montando as tarefas. Beleza? Então eu vou paralelizar, mas talvez amanhã, tá? Ma, se você puder colocar uma flag aí, por favor, só para Valeu, mano.

**Maicon Barbosa Fiuza:** Seg, esse aqui é o do frame, né?

  
  

### **00:04:54**

  

**Maicon Barbosa Fiuza:** Tava retornando 401.

**Renata Dias Batista:** Essa aí eu peguei ela, eh, comecei a dar uma olhadinha aqui. Depois eu vou mandar umas perguntinhas ali pro pro Natão, mas eu comecei a olhar tem um pouquinho,

**Maicon Barbosa Fiuza:** Beleza. Pega troque aqui para ti.

**Renata Dias Batista:** por

**Maicon Barbosa Fiuza:** Ó,

**Renata Dias Batista:** favor.

**Maicon Barbosa Fiuza:** cadê vendo que minha máquina tá travando, depois já troco.

**Renata Dias Batista:** Depois eu troco aqui, tá? Нутра.

**Natan Rodrigues De Oliveira:** Nossa, mas tá muito travado, mano.

**Maicon Barbosa Fiuza:** Tá.

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** É o frio, é o frio,

**Maicon Barbosa Fiuza:** É que o não tancou o cloud aberto.

**Guilherme Malinski:** é o frio. Tá esquentando aí.

**Maicon Barbosa Fiuza:** Tem uma stage aqui com a rede criação

**Renata Dias Batista:** Essa eu não consegui ver ela stage, mas a minha máquina tá tá funcionando aqui. E aí eu tentei gravar ontem para poder mandar pra Érica, não consegui. Eu acho que eu tô travada. Vocês estão me ouvindo direitinho?

  
  

### **00:06:05**

  

**Guilherme Malinski:** Eu tô te ouvindo.

**Renata Dias Batista:** Tá?

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** Tô ouvindo.

**Renata Dias Batista:** Eh,

**Natan Rodrigues De Oliveira:** Ne.

**Renata Dias Batista:** beleza. Eh, eu vou pedir pra Éca ficar aqui um tiquinho, só pra gente ver aqui a tela. Eh, e aí essa aí já tá finalizando já. Ah, e aí, só uma pergunta com relação a essa. Essa era para eu conseguir ver no fluxo de de assinatura em stage, né? É que lá, pelo menos para mim aqui, não tá quase nunca carrega direitinho, mas era só isso mesmo, né?

**Renato Filippelli:** Eu

**Renata Dias Batista:** Depois que eu carregasse era para eu conseguir ver lá quando eu chegasse no espaço. Se eu chegasse no espaço,

**Renato Filippelli:** não entendi a

**Renata Dias Batista:** tá?

**Renato Filippelli:** pergunta.

**Renata Dias Batista:** Em staging, a gente consegue fazer o o e contratar um um fazer criar um novo contrato em stage. E aí a gente, como eu subi essa pr stage, quando eu chegar no nosso passo, já mostra essas telas, não precisa fazer mais nada para mostrar.

**Renato Filippelli:** Alguém tá usando widget?

**Renata Dias Batista:** Seria isso?

  
  

### **00:07:09**

  

**Renato Filippelli:** É no widget que você tá

**Maicon Barbosa Fiuza:** M.

**Renata Dias Batista:** Isso. Só que é o nosso.

**Renato Filippelli:** fazendo?

**Renata Dias Batista:** A gente ainda não sei. Usa

**Renato Filippelli:** É, eu acho que não tem nenhum produto usando o edit.

**Renata Dias Batista:** usa.

**Guilherme Malinski:** É o eh o novo é essa nova estrutura eu acho que não, porque ela vai vir da PI3.0, né?

**Renata Dias Batista:** Uhum.

**Guilherme Malinski:** É, eu acho que não.

**Renata Dias Batista:** Tá beleza. Então,

**Renato Filippelli:** De alguma forma,

**Renata Dias Batista:** olha só.

**Renato Filippelli:** quando chegar nessa etapa, eu acho que vai ter que fazer algum processo manual para chamar o edit. Na prática, eu não sei como a gente pode fazer isso, mas a gente pode pedir ajuda ali pro Mateus Alcova ou não sei se vocês já fizeram

**Renata Dias Batista:** Tá beleza.

**Renato Filippelli:** algum teste parecido disso.

**Renata Dias Batista:** É, não tô, eu dei uma conferida ali com os meninos, achei que era mais ou menos isso, mas acho que eu não entendi bem, não. Vou voltar lá e conversar com eles direitinho. Mas é isso.

**Guilherme Malinski:** Tá mutado.

  
  

### **00:08:17**

  

**Guilherme Malinski:** Michael.

**Natan Rodrigues De Oliveira:** Mas posso posso comentar sobre eh valeu.

**Maicon Barbosa Fiuza:** Valeu,

**Natan Rodrigues De Oliveira:** Eh, esse card aí a gente tá aguardando mais testes ali, tá? O garantidor ele passou ontem na V1, então eu falei pro Ner ali que a gente poderia habilitar em produção,

**Maicon Barbosa Fiuza:** M.

**Natan Rodrigues De Oliveira:** mas na V3 a gente ainda tá com probleminha para fazer os dois, as duas pessoas serem notificadas, né? Esse é um ponto também que a que a Renata vai ver ali depois, mas aí assim que a gente conseguir a gente pode liberar para V3, né? Eh, deixar a V3 um pouco mais estável. Para os débitos, eu já conversei ali com o Neri, aparentemente a gente consegue testar a partir de terça ali, né? terça, quarta a gente já consegue testar os débitos fim a fim. Eh, mas eu vou deixar esse card aí para ir representando todo esse todo esse épico, né, e a e a finalização dele. Beleza? Ah,

**Maicon Barbosa Fiuza:** Beleza.

**Natan Rodrigues De Oliveira:** só um ponto, só um ponto. A as novas tarefas ali do banquinho, ô, ô, Gui, eu posso colocar dentro desse épico também, né?

  
  

### **00:09:19**

  

**Guilherme Malinski:** Pode, ô Natã, do IQ interno, né?

**Natan Rodrigues De Oliveira:** Isso.

**Guilherme Malinski:** Isso, a do I interno e a do débito que a gente vai ter que de alguma forma fazer uma ligação lá para eles entenderem que tem débito também, certo?

**Natan Rodrigues De Oliveira:** débitos API, né?

**Guilherme Malinski:** Isso. Exato.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Boa.

**Natan Rodrigues De Oliveira:** É isso

**Guilherme Malinski:** E aí esse épico, uma vez que terminar essa do IQ interno,

**Natan Rodrigues De Oliveira:** aí.

**Guilherme Malinski:** você deixa ele aberto, porque eu tô prevendo ele para Q3, para quando chegar o IQ externo que a gente vai ter que fazer o fluxo automático, tá? De alguma forma lá. Daí eu vou começar um discovery já para poder implementar isso em algum momento aqui no Q3, tá? Porque aí quando chegar a nova arquitetura em IK externo,

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** definitivamente vai ter que ter um fluxo, um fluxo automatizado já, sabe? Então só para poder alinhar aqui contigo, tá? Se o cliente enviar lá vio aí,

**Natan Rodrigues De Oliveira:** fechou.

**Guilherme Malinski:** até pro Renato conseguir imaginar o cenário, a gente vai ter uma tela lá que vai pedir o bolheto para quitar o IK externo no alto serviço.

  
  

### **00:10:14**

  

**Guilherme Malinski:** Isso daí tá sendo feito descover agora pelo time da TAT, que assumiu os enenacets ali também. E uma vez que coletou o IK externo, vai ter que ser referenciado o docedi na Lap e tem que ter essa comunicação direto com o banquinho, sem ter essas planilhas que aqui existe hoje sobre externo, né? E da mesma forma, caso o consultor pegue no WhatsApp com o cliente CQ externo e anexe lá no backoffice, vai ter que acontecer a mesma comunicação, né? Então, foi mal, mano. Eu acho que eu sempre vou muito rápido. Você nunca entende nada o que eu tô falando, mano.

**Renato Filippelli:** Não, eu tô encaixando,

**Guilherme Malinski:** Mas é que Ah,

**Renato Filippelli:** né? Eu demoro um pouco mesmo que eu fico pensando algumas coisas.

**Guilherme Malinski:** tá.

**Renato Filippelli:** Eh, não. Beleza. Acho que não sei se é user e acets, mas

**Guilherme Malinski:** É que era deles, não era?

**Erika Miwa Takahama:** Era,

**Guilherme Malinski:** É o Zeren isso que agora os o time

**Renato Filippelli:** eh

**Erika Miwa Takahama:** mas agora tá com orquestração. É,

  
  

### **00:11:06**

  

**Guilherme Malinski:** virou virou um só com orquestração,

**Erika Miwa Takahama:** mas

**Guilherme Malinski:** né? que tinha um dev, se eu não me engano.

**Renato Filippelli:** é, eu tô lá,

**Guilherme Malinski:** Aí é não.

**Renato Filippelli:** mas na verdade esse tema ainda não surgiu pra gente.

**Erika Miwa Takahama:** é isso que eu ia falar,

**Guilherme Malinski:** Sim,

**Erika Miwa Takahama:** Gui, fala com a Tati,

**Guilherme Malinski:** sim.

**Renato Filippelli:** Да.

**Erika Miwa Takahama:** porque eu falei com ela essa semana e ela tava pensando em deixar garantidor primeiro e Q externo depois.

**Guilherme Malinski:** Mas Q3 ainda ou Q4 daí?

**Erika Miwa Takahama:** Acho que que três, mas vai ser depois.

**Guilherme Malinski:** Tá bom. Não, perfeito. Maravilha.

**Maicon Barbosa Fiuza:** Так.

**Guilherme Malinski:** Acho que não impacta também. Tranquilão. Bom que já dá para antecipar aqui alguma coisa, tá? Porque de qualquer forma vai ter que ter essa estrutura de que externo do lado de contracts com banquinhos.

**Maicon Barbosa Fiuza:** Boa. Deixa eu ir aqui pro último que é o de assinatura automática. Eu abri o PR hoje de manhã pra parte do SGM.

  
  

### **00:11:56**

  

**Maicon Barbosa Fiuza:** Consegui testar em stage ali ontem já com batendo na nossa API ali, né? Então, já teve assinatura automática pro usuário que eu tinha cadastrado. E eu testei também com dois usuários, né? Um que precisava assinar e um que é de assentura automática. Aí os dois cenários funcionaram. Ah, e eu tô fazendo um ajuste aqui no PR que eu tinha preparado no contracts porque eu alterei um pouquinho a forma de comunicação esse entre esses dois aqui. E esse daqui já tá codado. Eu vou abrir ele também para review. Aí eu mando esses dois juntos. E de quadro, eu acho que é isto.

**Guilherme Malinski:** Eu tô com outra dúvida, rapidinho. Vai ter a PI Planning hoje à tarde. E aí tem um tema que a gente tinha colocado aqui para começar a mapear que é a da base analítica de CCBs, mães e filhas e todo esse esse relacionamento que vai ter dessa estrutura, tá? Eu coloquei como dependência o time de data lá, mas como que eu consigo explicar qual que é a dependência que eles têm que ter lá?

  
  

### **00:13:07**

  

**Guilherme Malinski:** Eu eu fico pensando se essa essa base não deveria ser daqui, não de lá. Eu não sei, sabe qual que é a relação. Vocês sabem me dizer assim de de antemão assim o que que seria? Na hora que eu for explicar lá, eles vão pedir um pouco de contexto para isso, sabe? Mas na minha cabeça é pra gente ter é literalmente um monitoramento ali, né? Não acho que não é monitoramento porque daí monitoramento é de aplicação, mas é mais um uma estrutura que entende, pô, essa CCB mãe, quantas filhas ela tem? Quais são os produtos filhas relacionados a isso, se tem contrato de cartão ou não nessa CCB mãe vinculado, sabe? Esse tipo de estrutura. Isso é com data mesmo?

**Renato Filippelli:** Cara, depende quem para quem que vai usar isso. Essa é uma visão para quem?

**Guilherme Malinski:** Cara, e é isso mesmo. Eu acho que é mais pra gente, sabe? É uma vez que algum produto queira ter a visibilidade,

**Maicon Barbosa Fiuza:** Não

**Guilherme Malinski:** sei lá, né? Eu não imagino o cenário ainda, mas em algum momento alguém vai perguntar alguma coisa, eu tenho certeza, tipo, ah, essa CCB filha aqui tá vinculado a qual mão, a qual mãe de qual operação, sabe?

  
  

### **00:14:19**

  

**Guilherme Malinski:** E aí a gente tem que ter essa visão, só que eu não sei se é com data pensando aqui

**Maicon Barbosa Fiuza:** sei se eu tô viajando,

**Guilherme Malinski:** agora.

**Maicon Barbosa Fiuza:** mas eu acho que a gente tinha comentado da gente começar a replicar os nossos dados lá. essa parte, eu acho que era um chamado que a gente tinha que abrir lá paraita, né, para replicar os eventos lá, que hoje em dia a gente tem algumas coisas que a gente vê pelo metabase, né, aí que eu lembro até que o Henrique comentou que talvez não seria o local mais adequado para ter essas visualizações.

**Renato Filippelli:** É um ponto importante. Tech Metabase não

**Guilherme Malinski:** É, tem uma, eu tenho uma iniciativa aqui em contract que é pra gente poder migrar de SCD

**Renato Filippelli:** existe.

**Guilherme Malinski:** para Creditas Fintec. E aí eu eu entendo que isso entra nessa estrutura também, correto? De base analítica, não no metabase, mas numa estrutura aqui da Creditas. É isso,

**Renato Filippelli:** É, tem que contemplar porque não vai ter eh metabase.

**Guilherme Malinski:** né?

**Renato Filippelli:** Na verdade vai mudar o metabas, né? E na fintec não se tem o metabas.

  
  

### **00:15:20**

  

**Guilherme Malinski:** Tá,

**Maicon Barbosa Fiuza:** He.

**Renato Filippelli:** Tem,

**Guilherme Malinski:** tá,

**Renato Filippelli:** mas não tem.

**Guilherme Malinski:** tá.

**Renato Filippelli:** Mas eh, mas o Gui, eu não entendi.

**Guilherme Malinski:** Eu também não tô entendendo,

**Renato Filippelli:** Eh,

**Guilherme Malinski:** tá? Eu tô tentando abrir o contexto aqui para ver se eu consigo pedir uma ajuda, sabe?

**Renato Filippelli:** mas da onde que veio esse tema?

**Guilherme Malinski:** Porque a Tati comentou comigo que era legal a gente conseguir ter visão sobre o relacionamento que está acontecendo entre essas CCBs que

**Renato Filippelli:** Tipo

**Guilherme Malinski:** a gente tá criando hoje. É sempre um número de contrato para cada operação, correto? Não tem vínculo entre eles. E o por que é importante a gente entender esse vínculo? Porque o Gravame, que é quando a gente vincula a garantia a uma instituição financeira, ela vai est sempre na mãe. Perfeito. E aí as filhas dessa CCV mãe vão se beneficiar desse mesmo gravame de garantia para várias operações dentro da Creditas, beleza? E aí esse é o cenário, sabe? Se der a qualquer problema, qualquer tipo de busca de informação que precise fazer sobre uma filha para ver se tá vinculando com o fundo ou não, a gente tem que ver esse relacionamento de filha com mãe, esse vínculo entre CCBs que vai estar acontecendo.

  
  

### **00:16:36**

  

**Guilherme Malinski:** Eu não sei se a gente tem isso hoje, tá? E aí por isso que eu coloquei ela aqui dessa forma, né? Base analítica de CCBS mães, mas eu não sei se tem envolvimento com data, sabe? Eu não sei se a gente pode construir isso aqui dentro de casa e ter esse esse controle, sabe, dessas bases de CCBs que a gente vai tá construindo agora, tá? Eu sei que hoje para cada contrato a gente tem para cada contrato a gente consegue consultar o número de contrato, tem esse essa visão, mas e p\*\*\*, eu quero puxar daquele daquela CCB mãe, quais são as filhas? A gente tem algo parecido para isso? É isso, sabe? Eu acho que não. Aí é só

**Renato Filippelli:** Eh, eu vejo mais analytics,

**Guilherme Malinski:** para

**Renato Filippelli:** né? Não sei se data que você quis dizer é analytics, o que tá de dependência

**Guilherme Malinski:** É.

**Renato Filippelli:** aí,

**Guilherme Malinski:** H, eu acho que é

**Renato Filippelli:** porque aí faz sentido. Aí, que que eu tô pensando? eh ter uma base analítica do das métricas de negócio.

**Guilherme Malinski:** mesmo.

  
  

### **00:17:35**

  

**Renato Filippelli:** E aí eles eles a gente com eles iriam iríamos construir isso para ter uma visão para ter essa visão concretizada aí a linha analítica,

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** sabe?

**Guilherme Malinski:** E mas mesmo assim o técnico também deveria existir. Você não concorda de de relacionamento da filha com a mãe? Ela sempre tem que estar vinculada uma com a outra para aproveitar mesmo o mesmo gravame da mãe.

**Renato Filippelli:** É isso. É regra de negócio,

**Guilherme Malinski:** É, é a estrutura de negócio que tem o isso da aplicação,

**Renato Filippelli:** não é regra de negócio dentro do BSP Contracts.

**Guilherme Malinski:** isso tem que ser

**Renato Filippelli:** Mas aí pra visibilidade acho que por isso que é Analytics que tá no meio,

**Guilherme Malinski:** analític. Tá bom,

**Renato Filippelli:** sabe?

**Guilherme Malinski:** entendi. Eh, eu não vejo data mesmo ali nesse nessa iniciativa. É só para mim poder realocar aqui a iniciativa, tá? Mas daí na PIP Plan eu te discuto lá, acho que não dá tempo de mudar mais, mas daí lá eu pego esse esse alinhamento, eu consigo explicar um pouco melhor lá e aí eles vão me ajudando também. Mas valeu, Renato.

  
  

### **00:18:31**

  

**Guilherme Malinski:** É isso mesmo. Acho que dá para fazer com analytics. A partir das bases que a gente vai tá salvando esses vínculos entre CCBs aqui dentro. Boa. Bom, é isso, galera. Vocês tem mais algum tema? Alguma coisa?

**Renato Filippelli:** Eh, eu ainda não tenho muito muito detalhe, eh, fica um pouco difícil para mim assim, dos que a gente tá planejado de ser mãe. Ã, qual que é a quebra das tarefas?

**Guilherme Malinski:** Tá.

**Renato Filippelli:** O que que a gente tá tá verdinho? Tá tá amarelo, talvez precisa dar uma atenção a mais que a gente precisa focar. É, mas essa visão que que eu ainda não tô tendo.

**Guilherme Malinski:** Boa,

**Renato Filippelli:** Não sei se você tem alguma coisa.

**Guilherme Malinski:** boa. Você quer um material ou falar que

**Renato Filippelli:** Não, acho que não.

**Guilherme Malinski:** ajuda?

**Renato Filippelli:** Não, não para mim, mas isso tá claro para todo mundo do time, sabe?

**Guilherme Malinski:** Sim.

**Renato Filippelli:** A gente tá correndo atrás ali com essas atividades se referem a esses marcos que a gente tá previndo para esse quarter ou paraa semana que

  
  

### **00:19:32**

  

**Guilherme Malinski:** Boa.

**Renato Filippelli:** vem?

**Guilherme Malinski:** Eh, o Natan que tá puxando essas tarefas ali no Word, tá? Ele que tá bem próximo aqui.

**Renato Filippelli:** Não, mas assim,

**Guilherme Malinski:** E

**Renato Filippelli:** a gente tem os temas e quais são as dependências? Tipo uma visão fácil.

**Guilherme Malinski:** sim, é, é mais de de bord ali, né? Das tarefas que a gente mapeou, tá construindo, tá testando e tá identificando ajuste para fazer, né?

**Renato Filippelli:** Boa. CCB mãha a gente tem claro quais são os giros.

**Guilherme Malinski:** A CCB mãe, ela já eh,

**Renato Filippelli:** Então,

**Guilherme Malinski:** como que eu posso explicar? Ela não muda nada. A estrutura tá pronta da CCB Mãe, certo? Eh, ela já foi feita pelo time de cartões e ela tá

**Renato Filippelli:** não,

**Guilherme Malinski:** pronta.

**Renato Filippelli:** o Natã tá fazendo a parte de qu ali, né, no banquinho.

**Guilherme Malinski:** Então, isso daí é para outros perfis. Isso não necessariamente tem a ver com CCB mãe, não tem a ver, sabe? Resumindo muito assim, ela ela reaproveita a estrutura da CCB mãe que já é pronta.

  
  

### **00:20:25**

  

**Guilherme Malinski:** Mas o o principal ajuste que precisa ser feito em contante, que é o garantidor. Isso não tem a ver com CCB mãe, é mais produto, negócio assim, sabe? Ele tá ajustando o garantidor que vai ter mais de uma pessoa para assinar um contrato. Ele tá ajustando para IQ externo que vai eh o IQ externo não, mas pro IQ interno de alto acontecer o mesmo fluxo que acontece com consignado. Mas isso independente se viesse a CCB mãe ou não, isso teria que ser feito, entendeu? Esses temas de outros perfis em contracts,

**Renato Filippelli:** Hum.

**Guilherme Malinski:** eles já eram previstos e já foi tudo uma piada no mesmo eco que ele tá tocando, tá?

**Renato Filippelli:** Hum. Tá.

**Guilherme Malinski:** Você

**Renato Filippelli:** Para mim é ser mãe o motivo, mas eu posso estar com uma visão errada.

**Guilherme Malinski:** quer comentar, Natã, um pouco aqui da sua visão? Você tem algum outro ponto de vista aqui pro Renato? Mas é isso mesmo, eu acho,

**Natan Rodrigues De Oliveira:** Não. Sim.

**Guilherme Malinski:** né?

**Natan Rodrigues De Oliveira:** Eu eh eu vou muito no que você comentou, Gui. Eh acho que assim o o o que a gente tá construindo aqui é muito para contrato, independente se tem ou não CCB mãe.

  
  

### **00:21:31**

  

**Natan Rodrigues De Oliveira:** CCB mãe tá indo mais como um um uma feature pra gente habilitar o cartão de crédito, né? Aí futuramente outros outros contratos já vão entrar com com essa estrutura muito para para lidar com top. Mas esses outros perfis, eh,

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** principalmente garantidor IQ, não, perdão, principalmente garantidor, né, ele tá atrelado a contrato no geral, sem ter muita, muita associação com CCB mãe.

**Renato Filippelli:** acho que o foco é CCB mãe para tudo, tá gente? E a gente tá habilitando esses perfis aí justamente paraa esteira antiga conseguir originar em CCB mãe e todo mundo virar CCB mãe.

**Natan Rodrigues De Oliveira:** Mas assim, um garantidor ele não precisa de CCB mãe, né, para ele poder

**Guilherme Malinski:** Não, ele vai não, ele vai tá vinculado.

**Natan Rodrigues De Oliveira:** acontecer.

**Guilherme Malinski:** Ele pode ele pode tá ou não na CCB mãe, entendeu?

**Renata Dias Batista:** Eu tendo a CCB ban como se fosse um contrato, um contratão e os outros contratinhos.

**Guilherme Malinski:** Isso,

**Renata Dias Batista:** Então esse formato de o contratão existir e a gente conseguir manipular os contratinhos já tá OK.

**Renato Filippelli:** Так.

  
  

### **00:22:42**

  

**Renata Dias Batista:** Pelo menos é o que eu entendo.

**Guilherme Malinski:** isso, isso que eu entendo também, porque é assim, Natã, o que o Renato tá falando é assim. Eh, não, o a CCB mãe, ela não é uma feature exclusiva do cartão, tá? Ela é uma feature que foi construída,

**Natan Rodrigues De Oliveira:** Perfeito.

**Guilherme Malinski:** CCB mãe e hoje o perfil cartão utilizo, mas pros outros perfis, ou seja, First Loan, garantidor, Topap Quitativo, Topap externo, eles vão todos entrar na estrutura do CCB Mã nesse rollout de Q2 agora a partir de uma chamada que os produtos vão fazer,

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** tá? Então que o que eu entendo, tá? Eu eu não sei se tem ajuste realmente do nosso lado, porque a estrutura que o que o time de cartões fez tá pronta. O que a gente vai fazer,

**Natan Rodrigues De Oliveira:** Não, não

**Guilherme Malinski:** o que a gente o que eles vão fazer, né? Eles vão fazer uma chamada para contract, utilizando lá o caminho para entrar na estrutura de CCB mãe. E aí ele vai se, se tiver ou não um cartão vinculado, vai ser mais um contrato de cartão vinculado a essa CCB mãe.

  
  

### **00:23:46**

  

**Guilherme Malinski:** Se não tiver cartão, entra como um produto normal, normal que tem uma CCB mãe. E aí a filha que na estrutura é assim, né? que nem a Renata comentou, vai ter um um contratão lá que tem todas as regras de operação e vai ter uma filha first, vai ter uma filha do PAP, vai ter tudo esse vínculo ali,

**Renato Filippelli:** Mas Gui eh hoje a autant antiga não passava por BSP contracts.

**Guilherme Malinski:** certo?

**Renato Filippelli:** começou a passar por BSP contracts

**Guilherme Malinski:** Isso já passava o perfil ouro,

**Renato Filippelli:** para isso aí por conta de da

**Guilherme Malinski:** mas os outros não.

**Renato Filippelli:** do contratos serem originados com CCB mãe, precisou colocar em BCP contracts os us cases que eram feitos por fora.

**Guilherme Malinski:** Isso também. Isso sim.

**Renato Filippelli:** Então,

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** eh, todos os, eh, esse, esses usas da esteira antiga a gente tem que tá planejado pra gente entregar agora no nesse quarter.

**Guilherme Malinski:** Certo, já estão planejados

**Renato Filippelli:** E aí, eh, você comentou,

**Guilherme Malinski:** isso.

**Renato Filippelli:** tá tudo OK, mas ele é um pouco maior, né? os us cases da esteira que não estavam em BSP contracts já estão em BP Contracts?

  
  

### **00:25:01**

  

**Renato Filippelli:** A gente tem alguma coisa para fazer, por exemplo, externa que a gente tava conversando ontem?

**Guilherme Malinski:** Boa.

**Renato Filippelli:** Acho que é uma dependência mais ou menos desse nível,

**Guilherme Malinski:** É o que eu tá

**Renato Filippelli:** sabe? Talvez o meu o foco que eu dei de CCB mãe não se não seja o tópico principal

**Guilherme Malinski:** o Mas os perfis Sim.

**Renato Filippelli:** lá em cima.

**Guilherme Malinski:** Certo. E precisam a gente precisa adaptar isso.

**Renato Filippelli:** Sim.

**Guilherme Malinski:** O garantidor, o Nathan já tá testando com o André Neri da antiga esteira de auto, tá? Para poder passar. Ele fez alguns ajustes já já sobre o garantidor.

**Natan Rodrigues De Oliveira:** sem receber mãe,

**Guilherme Malinski:** Eles estão testando.

**Natan Rodrigues De Oliveira:** tá? por exemplo,

**Guilherme Malinski:** Mas é estranho isso.

**Natan Rodrigues De Oliveira:** com e sem com e sem CCB mãe,

**Guilherme Malinski:** Hã.

**Natan Rodrigues De Oliveira:** por exemplo. Então, por exemplo, eh, a gente poderia ter um contrato fora da estrutura CCB mãe com garantidor numa boa.

**Renata Dias Batista:** Eh, eu entendo que isso é uma regra do contratinho específico, que é o que você tá falando, que é o o perfil, né?

  
  

### **00:25:57**

  

**Renata Dias Batista:** Então, o ouro não precisava de IQ, então a gente não tinha IQ, não tinha tratado IQ ainda. Aí agora esse outro vai precisar do IQ, então esse contratinho específico precisa. Mas aí igual o Natan tá falando, independente se tem essa bebê mãe ou não.

**Guilherme Malinski:** É isso. Isso. Exato. Porque a estrutura de CCB nada mais é do que o vínculo de um contratão com os contrativos. É isso, isso, isso, isso. Mas aí, ô Renato, para te responder assim, o garantidor, ó, a gente tem os três perfis previstos que não passavam por aqui, tá? É o garantidor e que é interno e que é externo, beleza? E débitos, desculpa, são quatro. O garantidor já tá em fase de teste, o Natan já tinha implementado aqui do nosso lado das atividades, tá? E aí o o André Neri conseguiu só começar a implementar do lado de alto essa migração desse novo perfil agora nesses testes que ele tá fazendo em stage, tá? já estão acompanhando.

**Renato Filippelli:** M.

**Guilherme Malinski:** O próximo perfil que o André Neri vai testar é do IQ externo.

  
  

### **00:26:52**

  

**Guilherme Malinski:** O do IQ externo nada mais vai acontecer, tipo, do nosso lado, porque a gente não tem ação para tomar por enquanto por IQ externo, tá? Ele vai seguir o André, né? Ele vai pegar o IK externo, salvar o Docked na LAP, referenciar que tem um um IQ externo e somente o que a gente vai falar para o banquinho é: "Cara, essa esse contrato ele tem ou não um equipe?" E aí os analistas do banquinho buscam na planilha lá,

**Renato Filippelli:** Так.

**Guilherme Malinski:** como eles fazem hoje de forma manual do IQ interno de alto, que daí serve para reestruturação e estruturação, que eu falei com o Marcelo Nooffre ontem, eles vão salvar Da mesma forma se tem IQ ou não e o valor total para quitar na lap desse IQ não é débitos veiculares daí. Aí esse esse sinal que eles estão dando na lapar lá para o o banquinho, esse que é interno. E aí a gente tá vendo uma estrutura no qual a gente tenta referenciar o contrato anterior lá pro banquinho conseguir gerar esse essa linha digitável do boleto para quitar, que aí é o mesmo formato que consignado tem hoje para essa estrutura. Fala aí,

**Natan Rodrigues De Oliveira:** Boa. Não,

  
  

### **00:28:03**

  

**Guilherme Malinski:** Nat.

**Natan Rodrigues De Oliveira:** só para só para ver se eu tô se eu tô 100% por dentro aqui do vocês estão falando. Eh, porque assim, hoje em produção a gente tá liberando CCB mãe apenas para contratos que t cartão. Então, todo autoe equity, cliente ouro, first ler que tá passando por aqui, tá passando por fora da estrutura CCB mãe, tá? Isso é importante de frisar. Então, por exemplo, se a gente habilita hoje garantidor em produção, ele vai por fora de receber mãe. E aí,

**Renato Filippelli:** Esse é um ponto importante que

**Natan Rodrigues De Oliveira:** eh, e exato, exato. E, e isso eu quero frisar porque realmente a gente não a gente não fez rollout ainda de CCB mãe para toda a estrutura de de auto,

**Guilherme Malinski:** Certo? porque eles estão adaptando os perfis ainda.

**Natan Rodrigues De Oliveira:** tá? Tudo bem. Mas assim, eh, ninguém falou que a gente precisa,

**Guilherme Malinski:** Perfeito.

**Natan Rodrigues De Oliveira:** a gente tem que subir esses outros perfis. Perdão, não é que ninguém falou, mas eh na minha cabeça isso não tá como como dependência.

  
  

### **00:29:04**

  

**Natan Rodrigues De Oliveira:** Eh, que a gente precisa subir esses outros perfis em CCB mãe. Aí o que que eu tô fazendo é fazendo os testes pros dois casos, CCB mãe ou contrato Stendalon.

**Renato Filippelli:** Ah, eu encortaria. O foco é CCD mãe, mano.

**Natan Rodrigues De Oliveira:** Beleza.

**Renato Filippelli:** Na minha visão,

**Natan Rodrigues De Oliveira:** Beleza.

**Renato Filippelli:** G me complementa.

**Natan Rodrigues De Oliveira:** Então,

**Renato Filippelli:** O nosso foco é CCD mãe, eles terem antigo. Essa é por isso que a gente tá fazendo todas essas aberturas de perfis.

**Natan Rodrigues De Oliveira:** beleza? Então, em produção, a gente a gente tem que habilitar autorefim, tá? para que todo o contato de alto refim já saia com CCB mãe para que garante dor e outros perfis entrem nessa estrutura.

**Renato Filippelli:** Aí tem que ser bem casado com a esteira antiga, né? tipo eles estarem de utilizando as APIs certinhas paraa gente ligar isso. É

**Guilherme Malinski:** Isso.

**Natan Rodrigues De Oliveira:** CB

**Renato Filippelli:** isso.

**Natan Rodrigues De Oliveira:** mãe. Pode, pode exemplificar,

**Renato Filippelli:** Eh,

  
  

### **00:30:08**

  

**Natan Rodrigues De Oliveira:** Renato.

**Renato Filippelli:** hoje eles no fluxo antigo, né, eles chamam perfil ouro cartão a novas APIs de BSP. E isso já é 100% CCB mãe ou não?

**Natan Rodrigues De Oliveira:** Não, então, eh, independe, tá? A gente consegue criar CCB mãe pelos end points antigos ou pelos

**Renato Filippelli:** Tá. Ã,

**Natan Rodrigues De Oliveira:** novos.

**Renato Filippelli:** na esteira antiga e estava somente cartão de crédito, né? Só nesse momento que eles integravam com BSP contracts,

**Natan Rodrigues De Oliveira:** Somente cartão de crédito.

**Renato Filippelli:** perfil ouro.

**Natan Rodrigues De Oliveira:** Sem cartão de crédito também. Não sei se eu entendi.

**Renato Filippelli:** Então já estava sendo gerado CCB mãe para sem cartão também. Perfil

**Natan Rodrigues De Oliveira:** Não, não,

**Renato Filippelli:** ouro,

**Natan Rodrigues De Oliveira:** porque a gente só gera CCB mãe se for com cartão neste

**Renato Filippelli:** tá? É, acho que esse é o ponto. Eh,

**Natan Rodrigues De Oliveira:** momento.

**Renato Filippelli:** independente se é cartão ou não, a gente precisa creditas autoecut começar a originar todos os a maioria dos perfis eh, na no fluxo de CCB mãe.

  
  

### **00:31:31**

  

**Renato Filippelli:** Por por quê?

**Natan Rodrigues De Oliveira:** Perfeito.

**Renato Filippelli:** Na semana que vem o cliente a gente pode ofertar cartão de crédito para ele independente da jornada. Acho que esse é o ponto de negócio principal.

**Natan Rodrigues De Oliveira:** Até para este antiga, né?

**Renato Filippelli:** Perfeito. Eh, e aí é isso que não tá claro para mim,

**Natan Rodrigues De Oliveira:** Perfeito.

**Renato Filippelli:** as dependências aqui do time da esteira antiga, sabe? Eh, essa visão que eu tô sentindo falta aqui.

**Guilherme Malinski:** Eu vou pegar aqui, ó. Mas eu mapei sim. Deixa eu só pegar aqui para você,

**Renato Filippelli:** E, e não é só aqui, tá? né? Tô falando até da esteira antiga,

**Guilherme Malinski:** ó.

**Renato Filippelli:** talvez outras squads, acho que é uma visão mais eh alto nível de de quais as dependências que a Gabi falou. Se você mãe a partir de julho. Eu tô resumindo tudo isso nesse comentário que a gente fez no Imperson dois, três meses atrás, não lembro. Tô traduzindo isso, tentando traduzir isso, sabe, das nossas entregas e não só dessa squad, das outras também.

  
  

### **00:32:40**

  

**Renato Filippelli:** Vale a preocupação? Não sei. Qualquer coisa a gente pode conversar por fora, que acho que eu já tomei tempo bastante aqui. Nossa. Ah, meio-dia

**Guilherme Malinski:** Ó, mas eu tenho aqui,

**Renato Filippelli:** agora.

**Guilherme Malinski:** eu vou te mandar aqui, ó, quando a gente foi abrir a spike do desse desse mapeamento, tudo aqui, tá? A tabelinha lá dos novos perfis com envolvendo a CCB mãe ou não, sem cartão ou com cartão, tá? Tá detalhado aqui também até pro fluxo de top. Então eu fiz uma tabelinha ali de todos os perfis e os que a gente tem ali de todas as esteiras, tá? O detalhamento ali de cada uma, inclusive pro cara que tem cartão, não tem cartão, que daí tem aqui reestruturação para CCB mãe. Aí aqui mudou algumas coisas, né? Mas CCB mãe, CCB filhote vinculada no topup, no first, tá tudo aqui. Mas eu entendo que nosso lado é a gente de cont o o aptin ali, né, resumindo para habilitar a galera para entrar na estrutura de CCB mãe, né? Uma vez que a gente tem as condições da operação, a gente faz isso aqui do nosso lado.

  
  

### **00:33:47**

  

**Guilherme Malinski:** É isso, né? Ô, Natã.

**Natan Rodrigues De Oliveira:** Isso, isso

**Guilherme Malinski:** Então, resumindo, ô Renato, pelo que o Natan comentou,

**Natan Rodrigues De Oliveira:** mesmo.

**Guilherme Malinski:** eh, uma vez que a galera migra os perfis em stage e tá funcionando perfeitamente, é só a gente definir uma data de rollout para habilitar para todos os perfis de PROD que estão passando por conta, que sai a estrutura de CCB mãe e aí eles entrariam todos já nesse funil, tá? Isso é do nosso lado. Isso já foi feito. Essa estrutura de mãe com filha tá pronta.

**Natan Rodrigues De Oliveira:** Perfeito.

**Guilherme Malinski:** O que a gente tá ajustando são os perfis. Dado que os perfis estão prontos, que é o que o Natan tá testando com o Neri e a gente tem um ajuste para fazer de quês ali no banquinho. Eles conseguem usar esses perfis na antiga esteira e na nova. E aí a gente que habilita aqui, galera. Agora esses perfis novos que a gente vai ligar, eles vão passar numa estrutura de CCB mãe, mas é foi importante ser tocado no ponto e tem existe essa essa definição pro Rollout também pra gente ligar aqui do nosso lado CBM.

  
  

### **00:34:45**

  

**Renato Filippelli:** Boa. Eu acho que talvez seduzir do o contexto um pouco. É, o foco deveria ser os testes em CCD mães somente.

**Guilherme Malinski:** É sim. Eu acho que você pode focar só nisso, Anatã, porque o que não for passar por por contracts vai ser lá daquela forma manual de auto, que é o que eles vão continuar fazendo para top, se eu não me engano. E aí nem passa por aqui, não vai ser CCB mãe, mas todo mundo que entrar por contb,

**Natan Rodrigues De Oliveira:** Pô,

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** pro pros próximos superfis. Eu eu vou focar então em CCB mãe,

**Guilherme Malinski:** Tá.

**Natan Rodrigues De Oliveira:** mas só tem um ponto que é eles estavam querendo ligar, por exemplo, essa semana, né? Acho que o o Neri tinha comentado segunda-feira que queria ligar terça,

**Guilherme Malinski:** Certo,

**Natan Rodrigues De Oliveira:** quarta, uma coisa assim. E aí eh a gente fez os testes sem CCB mãe,

**Guilherme Malinski:** certo,

**Natan Rodrigues De Oliveira:** porque em produção a gente não tem habilitado CCB mãe para autorrefim.

**Guilherme Malinski:** certo, perfeito. É o que é hoje.

  
  

### **00:35:31**

  

**Natan Rodrigues De Oliveira:** E aí posso isso posso posso ligar em produção?

**Guilherme Malinski:** Perfeito. para para perfil ouro sem

**Natan Rodrigues De Oliveira:** É perfil sem cerdão.

**Guilherme Malinski:** cartão, tá?

**Natan Rodrigues De Oliveira:** Exato.

**Guilherme Malinski:** Eu eu vou mandar uma a gente tem uma trado, tá? Ver qual que ela é aqui. Eu vou mandar uma pergunta ali e aí a gente já vai definindo ali uma um os

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** toos ali para ir ligando, tá? o o a CCB mãe pros perfis que a gente tem mapeado. Eu vou colocar o perfil ouro, o não,

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** o perfil ouro, débitos, garantidor e que interno e que externo, as estruturas de CCBM aí, como que elas estão hoje, tá? E cartão. Vou deixar detalhado o que que tá ligado, o que que não tá lá na tradí pra gente ir organizando nessa trad?

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Demorou. Eu marco vocês daí todos lá.

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Eu acho que eu eu tenho esse canal aqui em algum lugar.

  
  

### **00:36:30**

  

**Guilherme Malinski:** Depois eu eu marco vocês aqui.

**Natan Rodrigues De Oliveira:** Fechou.

**Renato Filippelli:** Boa.

**Guilherme Malinski:** Beleza?

**Renato Filippelli:** Valeu, pessoal.

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** Valeu,

**Natan Rodrigues De Oliveira:** valeu gente.

**Guilherme Malinski:** galera.

**Maicon Barbosa Fiuza:** Valeu, gente.

**Erika Miwa Takahama:** Olha, pessoal. Eh, Renato, então você quer ficar para para falar?

**Renata Dias Batista:** Sim, podemos rapidinho.

**Erika Miwa Takahama:** Podemos?

**Guilherme Malinski:** falaram comigo?

**Erika Miwa Takahama:** Não era

**Guilherme Malinski:** Não acho que é comigo aqui.

**Erika Miwa Takahama:** correr.

**Renata Dias Batista:** Eu vou mostrar para a tela para É,

**Guilherme Malinski:** Quero ver também.

**Renata Dias Batista:** é isso que eu vou falar.

**Guilherme Malinski:** Posso?

**Renata Dias Batista:** Se você quiser,

**Erika Miwa Takahama:** Quem aqui?

**Renata Dias Batista:** se você quiser, como diz o

**Guilherme Malinski:** Não.

**Renata Dias Batista:** meme,

**Guilherme Malinski:** Essa aqui é a loja do meu pai. Se quiser vir.

**Renata Dias Batista:** deixa eu compartilhar aqui. Cadê aqui? Bom, então eu tenho aqui, volta. Eh, a gente tem essa parte.

  
  

### **00:37:34**

  

**Renata Dias Batista:** E aí, aqui a primeira pergunta que eu tenho, esse botão, ele fica fixo ou ele mexe assim todo?

**Erika Miwa Takahama:** Pode deixar assim

**Renata Dias Batista:** Tá,

**Erika Miwa Takahama:** mesmo.

**Renata Dias Batista:** porque aí dá para colocar o scroll aqui dentro, né? Então não precisa,

**Erika Miwa Takahama:** Ah, tá tudo bem. Pode deixar assim mesmo.

**Renata Dias Batista:** tá? Eh, então ficou tava tava

**Erika Miwa Takahama:** Ela já não tava feita antes no desktop. Ah,

**Renata Dias Batista:** sim.

**Erika Miwa Takahama:** tá. Pode manter assim

**Renata Dias Batista:** OK. Aí,

**Erika Miwa Takahama:** mesmo.

**Renata Dias Batista:** então aqui a gente vai para preparar a assinatura. Aqui eu deixei carregar um pouquinho mais só pra gente ver mesmo. E aí ficou assim para ler o contrato.

**Erika Miwa Takahama:** Uhum.

**Renata Dias Batista:** Essa parte aqui que tá demorando um pouquinho mais para carregar. Não sei se a gente deveria colocar um load aqui também.

**Erika Miwa Takahama:** Mas o por que que o voltar ele acaba aparecendo antes?

**Renata Dias Batista:** É ele ele porque eh aqui é a tela inteira e aí o que tá demorando é só o centro da tela que é a widget.

  
  

### **00:38:26**

  

**Renata Dias Batista:** Ela deveria aparecer dentro da

**Erika Miwa Takahama:** Mas esse voltar é nosso?

**Renata Dias Batista:** widgit porque tem esse voltar aqui também,

**Erika Miwa Takahama:** Não.

**Renata Dias Batista:** eh, que volta no é um voltar é

**Erika Miwa Takahama:** A

**Guilherme Malinski:** Eu acho que ele,

**Renata Dias Batista:** nosso.

**Erika Miwa Takahama:** gente tinha que voltar. Deixa eu ver o figão lembro.

**Guilherme Malinski:** eu acho que ele é do próprioit, não é? Esse voltar aí.

**Renata Dias Batista:** Eu não sei se ele sai da da cadê, Figma? Eu

**Erika Miwa Takahama:** Porque não é do click ou é?

**Renata Dias Batista:** acho que não,

**Erika Miwa Takahama:** Então aqui dá para

**Renata Dias Batista:** porque esse aqui seria seria para sair e voltar do Aí eu tenho que conferir aqui como que a gente

**Erika Miwa Takahama:** tirar.

**Renata Dias Batista:** vai. pouco. Opa, não sei. Hum. Aqui realmente não tem, né? Voltar. É, eu confundi com de cá,

**Guilherme Malinski:** Ah, ele tem um ali, ó.

**Renata Dias Batista:** tá?

**Guilherme Malinski:** Mas entendi agora.

**Erika Miwa Takahama:** Mas é que é do próprio click sai, né?

  
  

### **00:39:33**

  

**Guilherme Malinski:** Você quer seguir ali pra gente ver o como que

**Erika Miwa Takahama:** Tem, é, eu tenho os comentários também,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** mas eu eu vou

**Guilherme Malinski:** fica?

**Renata Dias Batista:** Tá.

**Erika Miwa Takahama:** fal.

**Renata Dias Batista:** Deixa eu ver aqui. Cadê? Sumiu. Ah, de cá.

**Guilherme Malinski:** Esse stepper, uma dúvida, ele foi a gente que implementou ou ele tá naquela estrutura de dentro do widget? Ele já entendeu o momento.

**Renata Dias Batista:** Widict.

**Guilherme Malinski:** Ah,

**Renata Dias Batista:** Então, a gente tem aqui,

**Guilherme Malinski:** tá.

**Renata Dias Batista:** passa para cá. demora um pouquinho, um pouquinho. Verso ouessa? Se parou de carregar aqui. Não carregou. E aí, como tá demorando para carregar o kit, talvez, né, colocar aqui um um umorizador, alguma coisa aqui também. E aí, meu contrato não.

**Erika Miwa Takahama:** pensando nisso também.

**Renata Dias Batista:** Oi,

**Erika Miwa Takahama:** Tava pensando nisso também.

**Renata Dias Batista:** isso. E aí, eh, aqui o contrato meu, eu não consegui achar.

  
  

### **00:40:51**

  

**Renata Dias Batista:** Não é toda hora que eu consigo fazer um testezinho que mostra, mas tá OK. tá mostrando o PDF quando consigo. Eh, e aí aqui tem as opções eh de ajuda, de fechar, tudo eh bonitinho.

**Erika Miwa Takahama:** Pode só o que que abre nesse quando você clica em ajuda.

**Renata Dias Batista:** Quando eh vai lá

**Erika Miwa Takahama:** Ah,

**Renata Dias Batista:** para para isso.

**Erika Miwa Takahama:** nova página.

**Renata Dias Batista:** E aí se a gente, né, precisar de usar ou se não precisar, eh, e aí fecha. E aí aqui, ó, quando tem mais de um documento, a gente vai andando aqui dentro, que aí aí tem esse voltar aqui mesmo, tá vendo? Entre os documentos. Esse exemplo aqui não ficou bom não, mas é difícil de pegar o outro lá com com mais de um documento. Eh, e aí eu vou aqui em assinar, ele vai aqui, OK. É o token, ele manda certinho aqui pro meu e-mail. Deixa eu pegar aqui. Ver se agora vai chegar. também não é toda hora que chega. Chegou então aqui finalizar. carregou e apareceu a tela de sucesso.

  
  

### **00:42:15**

  

**Renata Dias Batista:** E aqui eh o Gui tinha ficado para de pegar o link, né, pra gente, mas aí por enquanto eu deixei aqui abrindo na no site mesmo da da Credita, só para ver se tava redirecionando ou não. E aí é e aí recarregou de novo.

**Erika Miwa Takahama:** Beleza.

**Renata Dias Batista:** Não sei se era esse o comportamento se ele era para ficar na última página. Então é isso,

**Erika Miwa Takahama:** Era para ficar na última página.

**Renata Dias Batista:** né? Eh,

**Erika Miwa Takahama:** Deveria tá recilando.

**Renata Dias Batista:** faz mais

**Erika Miwa Takahama:** Tá, vamos por partes. Eh, a da de revisão,

**Renata Dias Batista:** sentido

**Erika Miwa Takahama:** eu acho que tá tudo certinho. Você vai, essa é a primeira, né? Ah, na verdade tem a do loading. Antes de chegar nessa, consegue forçar esse para aparecer? Eh,

**Renata Dias Batista:** esse.

**Erika Miwa Takahama:** você consegue centralizar esse load no meio da página?

**Renata Dias Batista:** Sério que ele não tá vendo a página?

**Erika Miwa Takahama:** É que ele tá no topo, né?

**Renata Dias Batista:** Ah, tá.

  
  

### **00:43:03**

  

**Renata Dias Batista:** Você falando descer mais.

**Erika Miwa Takahama:** Isso, isso.

**Renata Dias Batista:** Tá.

**Erika Miwa Takahama:** No meio eh,

**Renata Dias Batista:** Aham.

**Erika Miwa Takahama:** horizontalmente.

**Renata Dias Batista:** Tá, consigo descer mais, tá? Para mostrar mais aqui.

**Erika Miwa Takahama:** Isso. Eh, aí só tá aparecendo um botão de ler e assinatura

**Renata Dias Batista:** Beleza.

**Erika Miwa Takahama:** nesse loading. Ler e assinar o contato.

**Renata Dias Batista:** Ah, tá.

**Erika Miwa Takahama:** Eu acho.

**Renata Dias Batista:** Verdade. É que ele não tá ficando habilitado, né?

**Erika Miwa Takahama:** É,

**Renata Dias Batista:** Tire ele também.

**Erika Miwa Takahama:** aí pode tirar,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** tá? Eh, o loading ele tá estático,

**Renata Dias Batista:** Eu

**Erika Miwa Takahama:** ele deveria tá carregando,

**Renata Dias Batista:** acho que é porque eu deixei os 5 segundos só pra gente ver mesmo. Acho que ele tava carregando

**Erika Miwa Takahama:** tá? Você verifica para mim se o verdinho tá carregando?

**Renata Dias Batista:** certinho,

**Erika Miwa Takahama:** Porque teve um outro componente também em Pix que a gente tá com o mesmo problema, só que a gente só pegou agora em produção.

  
  

### **00:43:53**

  

**Erika Miwa Takahama:** Boa. Tá,

**Renata Dias Batista:** tá?

**Erika Miwa Takahama:** tá carregando lento, mas tá boa. Eh, o stepper por enquanto pode tirar ele porque eh a gente vai ligar tudo de uma vez só

**Renata Dias Batista:** É isso aqui,

**Erika Miwa Takahama:** quando todos os componentes tiverem no widgets para eh ter todos os stappers certinho. Então, por enquanto pode tirar ele.

**Renata Dias Batista:** tá? E aí eu posso deixar, sei lá, comentado que é só pra gente reusar depois,

**Erika Miwa Takahama:** Isso. Exato.

**Renata Dias Batista:** né?

**Erika Miwa Takahama:** Não sei se tem tipo um tugle assim, tipo um desliga e desliga dele.

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** Aí outro ponto é não sei se você tá anotando,

**Guilherme Malinski:** Oh.

**Erika Miwa Takahama:** quer que eu posso te mandar depois também os pontos,

**Renata Dias Batista:** É, eu tô anotando, mas se você quiser,

**Erika Miwa Takahama:** tá?

**Renata Dias Batista:** quem que for mais rápido, acho que você quiser mandar depois

**Erika Miwa Takahama:** Beleza. Eh, aí tirando esse,

**Renata Dias Batista:** também.

**Erika Miwa Takahama:** ele não vai ter mais o esse stepper, né, por enquanto.

  
  

### **00:44:39**

  

**Erika Miwa Takahama:** Mas mesmo com stepper assim, só de alinhar esse conteúdo, eh, mais pro topo da página. Eh, na mesma altura que esse esse isso, exato. E aí eu acho que tem até um padrão na tela de resumo, tá nesse padrão de espaçamento entre o header e o conteúdo. Se você conseguir já seguir o mesmo padrão, aí a gente já deixa a mesma coisa para todos os eh todas as

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** telas.

**Renata Dias Batista:** Eh, o meu o meu Cloud não tá conseguindo acessar o Figma, sabe?

**Erika Miwa Takahama:** É que

**Renata Dias Batista:** E aí eu eu não consegui pegar essas essas essas continhas e tal,

**Erika Miwa Takahama:** eu

**Renata Dias Batista:** mas eu tento copiar lá e e mandando

**Erika Miwa Takahama:** tá. Eh, mas eu acho que o próprio no CJ Widgets aqui,

**Renata Dias Batista:** aqui.

**Erika Miwa Takahama:** ele já tá com um espaçamento certinho nos outras nas outras telas. A tela de revisar o contrato,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** revisar as condições, não sei como que tá aquela tela, o nome,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** mas ela já tá com espaçamento certinho.

  
  

### **00:45:33**

  

**Erika Miwa Takahama:** Só dar um copia e cola que acho que já vai.

**Renata Dias Batista:** Tá.

**Erika Miwa Takahama:** Eh, um, uma coisa que foi erro meu, eu esqueci de te avisar, eh, a o peso da fonte, na verdade,

**Guilherme Malinski:** Так.

**Erika Miwa Takahama:** ela não tá assim mais, tá? Ela tá mais fina. Eh, isso foi uma atualização que eu fiz depois, eh, e eu fiz no Figma, eu esqueci de te avisar mesmo. Aí você pode mudar só o peso dela também.

**Renata Dias Batista:** อื

**Erika Miwa Takahama:** Eh, tá.

**Renata Dias Batista:** M.

**Erika Miwa Takahama:** Depois eu queria ver também como que tá no mobile, tá? Mas eu acho que nessa tela é isso. É, acho que essa tela é isso aí. Aqui acho que é só voltar de tirar isso daí.

**Renata Dias Batista:** E aí eu já acendei, ele não vai mais paraa

**Erika Miwa Takahama:** Ah, tá. Uma dúvida sobre do click sign.

**Renata Dias Batista:** frente.

**Erika Miwa Takahama:** Eh, o botão tava verde, o assinar tava verde e o opções ele tava com uma borda verde, né? Ele tem como customizar esse

  
  

### **00:46:32**

  

**Renata Dias Batista:** Tem,

**Erika Miwa Takahama:** botão,

**Renata Dias Batista:** mas eu acho que a questão é só da cor mesmo, sabe? do jeito que tava ali. Eu acho que mais customizado que isso acho que não

**Erika Miwa Takahama:** tá? É porque eu só queria tirar eh mudar a cor do opções,

**Renata Dias Batista:** fica.

**Erika Miwa Takahama:** porque aquele verde só a borda tá terrível de de contraste.

**Renata Dias Batista:** Ficou claro, né? Tudo

**Erika Miwa Takahama:** É a é um pouco ruim de ler assim,

**Renata Dias Batista:** junto.

**Erika Miwa Takahama:** se a gente conseguisse mudar só os opções opções e dentro daquele modal, né? Mas aí é só se a gente conseguir mesmo. Aí você me dá um toque, qualquer coisa.

**Renata Dias Batista:** Tá beleza. Vou dar uma olhadinha.

**Erika Miwa Takahama:** Eh, aqui a gente não consegue colocar header

**Renata Dias Batista:** Hum.

**Erika Miwa Takahama:** nosso.

**Renata Dias Batista:** Eu acho que esse aqui já é um header

**Erika Miwa Takahama:** Ah, tá.

**Renata Dias Batista:** só.

**Erika Miwa Takahama:** A gente não consegue deixar aquele header que tem o eh o logo da Creditas na lateral esquerda ao invés desse

**Renata Dias Batista:** Eh, dá.

  
  

### **00:47:17**

  

**Erika Miwa Takahama:** daí.

**Renata Dias Batista:** Eu acho que tava e acabou tirando. Ontem as imagens começaram a quebrar, mas tinha a não tinha era a parte aqui de baixo. Ela tinha, vamos dizer assim, sum o o fúer, mas o de cima tinha continuado.

**Erika Miwa Takahama:** Tá tranquilo. O futer tá tudo bem. Não ter. Eh,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** mas o header eu acho interessante ter sim.

**Renata Dias Batista:** Tá.

**Erika Miwa Takahama:** Eh,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** aí aqui acho que é isso. Você vai na tela de sucesso.

**Renata Dias Batista:** Carregou. Não carregou. Isso foi.

**Erika Miwa Takahama:** Essa ilustração você colocou como você colocou como

**Renata Dias Batista:** Ah, tá.

**Erika Miwa Takahama:** imagem.

**Renata Dias Batista:** É, não, não consegui achar ela no Figma. E aí eu tenho que te pedir ela para eu colocar certinho.

**Erika Miwa Takahama:** Ah, tá.

**Renata Dias Batista:** Tá vendo que tá tá até um

**Erika Miwa Takahama:** É isso que eu ia falar. Tem uma seta e uma linha

  
  

### **00:48:21**

  

**Renata Dias Batista:** print?

**Erika Miwa Takahama:** embaixo.

**Renata Dias Batista:** É um print que eh acho que você tinha falado que ia mandar depois. Eu tentei pegar lá no Figma, não consegui.

**Erika Miwa Takahama:** Tranquilo.

**Renata Dias Batista:** E aí vocêar ela para eu colocar a imagem

**Erika Miwa Takahama:** Eu tá, eu eu te mando. Deixa eu anotar para eu fazer isso.

**Renata Dias Batista:** certa.

**Erika Miwa Takahama:** Ah, rei, errei aqui, tá? Eh, o texto desse crédito contratado com sucesso, ele também tá tem um emodezinho só na no final da frase, mas isso aí tá tranquilo.

**Renata Dias Batista:** Aqui né? Uhum.

**Erika Miwa Takahama:** É.

**Renata Dias Batista:** Tá.

**Erika Miwa Takahama:** E aí o o peso da fonte de se o dinheiro cairá na sua conta bancária. Eh, só vou ter que eh revisar esse texto, tá? Isso erro meu também, porque eu esqueci de ajustar isso depois, porque o pessoal na hubem, uma alteração na nessa mensagem e aí a gente vai ter que também eh só dar uma alterada. Só que vai ficar mais ou menos assim. O dinheiro cairá na sua conta bancária.

  
  

### **00:49:19**

  

**Erika Miwa Takahama:** Ah, nas próximas horas não tá aparecendo aí.

**Renata Dias Batista:** Eh, Eu acho que cortou foi o o restinho que eu tinha,

**Erika Miwa Takahama:** É

**Renata Dias Batista:** ele tinha colocado eh negrito em tudo,

**Erika Miwa Takahama:** verdade.

**Renata Dias Batista:** eu pedi para tirar, aí ele tirou a o texto.

**Erika Miwa Takahama:** Ah,

**Renata Dias Batista:** Não sou o negrito,

**Erika Miwa Takahama:** entendi.

**Renata Dias Batista:** mas é essa aqui também tava certinha. Só não ficou de acordo com Figma

**Erika Miwa Takahama:** Tá. Eh,

**Renata Dias Batista:** lá.

**Erika Miwa Takahama:** boa. É, eu comentar isso do peso também de se o dinheiro cair na sua conta bancária, fica com peso menor e aí o nas próximas horas eu vou mudar para ser alguma coisa de em breve assim, ao invés de próximas horas. Mas isso aí eu te aviso. Deixa eu até marcar para te avisar também.

**Guilherme Malinski:** Não dá para pôr em até dois dias aí.

**Erika Miwa Takahama:** Então, mas aqui dois dias é muito tempo, né?

**Guilherme Malinski:** É que se ele cai na sexta e depois do horário ele só vai ser pago na segunda, eu acho,

**Erika Miwa Takahama:** Mas aqui esses são os mais carne,

  
  

### **00:50:07**

  

**Guilherme Malinski:** né?

**Erika Miwa Takahama:** não é? O volume. Eh, a galera geralmente pega nesse período.

**Guilherme Malinski:** Não, mas se ele entra sábado, né? Aí só vai ser pago segunda,

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** pelo que eu vi lá nos horários.

**Erika Miwa Takahama:** lembra aquela trad que tá eu, você, o Renan e o Raul.

**Guilherme Malinski:** Não lembro, mano.

**Erika Miwa Takahama:** Cadê a grupo também?

**Guilherme Malinski:** Eu tô agora nesse momento com 70 mensagens no Slack, mano. Não lembro de nada.

**Erika Miwa Takahama:** Meu Deus. Eh, tinha uma tradul

**Guilherme Malinski:** Mas eu acho que nas próximas horas funciona. Não, você não gosta, você acha muito ambíguo?

**Erika Miwa Takahama:** e do Renan de tirar próximas horas e aí deixar tipo em breve de alguma coisa assim. Eu só tô preciso resgatar esse esse grupo que eu não lembro onde que tá agora,

**Guilherme Malinski:** Tá bom.

**Erika Miwa Takahama:** mas aí eu mando para você também, Gui, a mensagem como que vai ficar depois de revisar com qual é a trad aqui agend da

**Guilherme Malinski:** Não. Beleza,

  
  

### **00:51:10**

  

**Erika Miwa Takahama:** tela.

**Guilherme Malinski:** tranquilo.

**Erika Miwa Takahama:** Acho que é isso. E aí, eh, você consegue fazer a visão dele mobile, mobile, mobile, sei lá.

**Renata Dias Batista:** Acho que eu não consegui colocar aqui. Só que essa aqui ficou só ela, né? Deixa eu carregar ela desde o começo.

**Erika Miwa Takahama:** Boa. Mas esse daí já tá ótimo também.

**Renata Dias Batista:** Que era que eu tinha te falado que tava torta.

**Erika Miwa Takahama:** Ah, era da introdução,

**Renata Dias Batista:** Era aí,

**Erika Miwa Takahama:** não era? Ah, tá.

**Renata Dias Batista:** tá vendo assim? Eu, Renata, gosto de justificar. Aí aqui eu achei que ficou muito, sei lá, mas não sei se era assim mesmo, se não

**Erika Miwa Takahama:** Só um tá um pouco estranho,

**Renata Dias Batista:** é.

**Erika Miwa Takahama:** rapidinho. Eh, acho que só no loading também a o texto ele tá alinhado à esquerda,

**Renata Dias Batista:** Угуm.

**Erika Miwa Takahama:** ele deveria ser centralizado. E aí também é a mesma coisa da fonte, tá? Deixar ela mais fina.

  
  

### **00:52:14**

  

**Erika Miwa Takahama:** Eh,

**Renata Dias Batista:** Угуm.

**Erika Miwa Takahama:** nessa tela acho que tem um pading muito ou margem, não sei, muito grande nas laterais e nesse meiozinho. Eh, não sei se foi colocado ou se é porque você só ajustou aqui no spect e aí ele criou essa margem.

**Renata Dias Batista:** É porque acho que quando você vai indo, é, ela vai diminuindo, vai aumentando.

**Erika Miwa Takahama:** Eh, parece que tem tipo um padin, não sei.

**Renata Dias Batista:** É uma bordinha, né? Aqui no

**Erika Miwa Takahama:** Eh,

**Renata Dias Batista:** espaço.

**Erika Miwa Takahama:** e aí pode diminuir ele no nesse tamanho de mob, é, nesse nesse workpí deixar ele menor.

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** E aí,

**Renata Dias Batista:** Tá.

**Erika Miwa Takahama:** o texto também desse coisa, é,

**Guilherme Malinski:** M.

**Erika Miwa Takahama:** é que eu acho que dá para você também dar uma olhada como que tá no componente ã no componente de Nossa, qual que é o componente? Caramba, o componente, talvez o dados, o componente de Pixalvez dê para pegar,

**Renata Dias Batista:** Так.

**Erika Miwa Takahama:** por o botão no mobile, ele fica fixo

**Renata Dias Batista:** É, é isso que eu tinha ficado na dúvida.

  
  

### **00:53:21**

  

**Erika Miwa Takahama:** embaixo.

**Renata Dias Batista:** Então, era aqui que ele fica fixo, não lá na

**Erika Miwa Takahama:** Exato. Exato. Isso aqui que ele fica fixo.

**Renata Dias Batista:** outra.

**Erika Miwa Takahama:** Aí o o por isso que o o footer ele solta, ele não fica mais fixo como footer, né? Ele fica no scroll agora e aí no desktop que ele fica fixo e aqui ele fica solto.

**Renata Dias Batista:** Угуm.

**Erika Miwa Takahama:** E aí o botão fica fixo aqui. Acho que só ver isso também.

**Renata Dias Batista:** Угуm.

**Erika Miwa Takahama:** Hum. E é acho que é o a margem e o pading. Aí aqui é a mesma coisa. Boa. Eh, esse loading, você sabe me falar quanto tempo em média tá demorando para carregar o o

**Renata Dias Batista:** Hum.

**Erika Miwa Takahama:** fix?

**Renata Dias Batista:** Não

**Erika Miwa Takahama:** f\*\*\*.

**Renata Dias Batista:** sei.

**Erika Miwa Takahama:** Como que a gente vai fazer isso? Porque se for rápido, a gente não tem essa métrica no alguma coisa assim, algum teste que a gente consegue

  
  

### **00:54:24**

  

**Renata Dias Batista:** Eu acho, eu acho que deve dar para pegar aqui no front,

**Erika Miwa Takahama:** pegar.

**Renata Dias Batista:** mas aí eu também não, não sei aonde

**Erika Miwa Takahama:** f\*\*\*. f\*\*\*. Porque se for rápido,

**Renata Dias Batista:** exatamente.

**Erika Miwa Takahama:** eu ia sugerir da gente só usar tipo um skeleton, né? Que é aquele de carregamento que fica motionzinho. É. E aí, mas se fosse demorar, a gente seria uma boa colocar um loadingzinho mesmo, algum carregamento ali de

**Renata Dias Batista:** Uhum. Tá. Eh,

**Erika Miwa Takahama:** progresso.

**Renata Dias Batista:** primeiro eu vou tentar colocar então a bolinha e aí a gente vai medindo para ver se aumenta e até em em stage mesmo para poder ver se lá vai aumentar ou diminuir também, porque aqui como é local, sabe? Não sei se

**Erika Miwa Takahama:** Hum. Tá,

**Renata Dias Batista:** influencia.

**Erika Miwa Takahama:** é verdade, tem isso. Beleza aí, então staging é staging a gente testa de novo e vê esse negócio tempo. Então, boa,

**Renata Dias Batista:** Uhum.

**Erika Miwa Takahama:** fechou. Acho que é isso. Mas parabéns,

**Renata Dias Batista:** Valeu.

**Erika Miwa Takahama:** ficou ótimo.

**Renata Dias Batista:** Sofr de quin fronte não é vida. já fala isso,

**Erika Miwa Takahama:** Não é,

**Renata Dias Batista:** mas mas é bom ver funciona bonitinho.

**Erika Miwa Takahama:** eu imagino.

**Renata Dias Batista:** É legal.

**Erika Miwa Takahama:** É isso.

**Renata Dias Batista:** Beleza, então você me manda lá para mim o que que a gente vai precisar alterar só para para eu ter aqui também registrar.

**Erika Miwa Takahama:** Boa. Tá bom, fechou. Valeu. Tchau.

  
  

### **A transcrição foi encerrada após 00:55:42**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
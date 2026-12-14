# ð Observações  

 abr. 10, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MTBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?usp=drive_web&tab=t.kj0qgwj59bmi) 

  
  

### Resumo

Ajuste na funcionalidade MFN foi concluído e submetido para produção, e a equipe está focada na validação do Iframe da Click Sign e na migração dos componentes IDET.  
  
**Disponibilizar Fluxograma Contratos Técnicos**  
Foi confirmado que os desenhos do fluxograma técnico de contratos seriam enviados, provavelmente o arquivo Draw.io compartilhado anteriormente. Renato Filippelli questionou se o fluxo era o atual ou o proposto, pois isso afetava a documentação de referência.  
  
**Ajuste MFN para Tipo Pix**  
O ajuste necessário no MFN devido ao mapeamento incorreto de um campo tipo Pix foi concluído e subido para produção. A equipe decidiu que forçar testes com os passos do cliente ajudaria a antecipar ajustes antes do teste agendado para terça-feira.  
  
**Validação Iframe e Migração IDET**  
A validação do Iframe Click Sign está em andamento, com expectativa de conclusão no dia da reunião para liberar outras tarefas. A migração dos componentes IDET atingiu o passo 7, com foco em testes usando contratos de estágio para verificar o comportamento em diferentes cenários.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Enviar Fluxograma: Enviar desenhos de fluxograma técnico para Guilherme. Ajudar a pessoa solicitante a acompanhar o fluxo e tirar dúvidas.
  - \[Maicon Barbosa Fiuza\] Analisar Contrato: Verificar contrato testado em seu PR. Procurar integrações adicionais falhas e enviar resultados ao canal.
  - \[Natan Rodrigues De Oliveira\] Testar Componentes: Fazer teste de telas usando contratos de stage. Verificar comportamento esperado dos widgets com consignado, malvar e alto e utilidade.
  - \[Maicon Barbosa Fiuza\] Validar Cancelamento: Testar caso de sucesso da funcionalidade de cancelamento. Validar contratos no status wait signature no BSP Conts.
  - \[Renato Filippelli\] Revisar Draw.io: Analisar documento Draw.io de contracts compartilhado por Natan. Avaliar a discussão de assinatura.

  
  

### Detalhes

  - **Conversa Inicial e Férias**: Henrique Luiz Sousa anunciou que estará de férias na semana seguinte, com retorno previsto para o dia 22. Durante suas férias, eles planejam viajar para Foz do Iguaçu para conhecer as Cataratas e fazer uma visita a Ciudad del Este. Eles mencionaram que o descanso é necessário, embora prevejam que precisarão de "férias das férias" depois ([00:00:00](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.nigqlteoxzfw)).
  - **Novo Cenário de Trabalho de Maicon Barbosa Fiuza**: Maicon Barbosa Fiuza comentou sobre seu novo cenário de trabalho, que ainda está em montagem e atualmente sem uma mesa. Eles explicaram que, devido à mudança, era mais econômico comprar uma nova mesa, que deve chegar no fim de semana. Enquanto isso, eles estão trabalhando em diferentes cômodos da casa, como no sofá e na cama ([00:08:42](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.v4jq02wv81jt)).
  - **Fluxograma Técnico de Contratos**: Guilherme Malinski perguntou se já existia um fluxograma técnico de contratos para que eles pudessem acompanhar o fluxo e tirar dúvidas. Maicon Barbosa Fiuza confirmou que tem os desenhos e deve enviar, e Henrique Luiz Sousa sugeriu que poderia ser o arquivo Draw.io que Natan Rodrigues De Oliveira havia compartilhado no canal ([00:10:14](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.28hb5bhh0xz7)). Renato Filippelli questionou se o fluxograma é o atual ou o proposto, mencionando que Natan Rodrigues De Oliveira provavelmente havia compartilhado o proposto ([00:11:14](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.tgu1uvyhfp22)).
  - **Adequação do MFN**: A equipe discutiu um ajuste no MFN (Micro-Frontend) que precisou ser implementado devido a um mapeamento incorreto de um campo do tipo Pix. Maicon Barbosa Fiuza confirmou que o ajuste foi subido e estava terminando de ir para produção ([00:12:14](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.reu7vsjtvxwm)). Renato Filippelli sugeriu que a equipe force um teste com os passos do cliente para antecipar a descoberta de qualquer ajuste antes de um teste com stakeholders marcado para terça-feira ([00:13:39](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.5s4t42neho5d)).
  - **Próximos Passos e Testes**: Maicon Barbosa Fiuza mencionou que o próximo passo seria a parte da assinatura, que tende a ser mais automática ([00:13:39](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.5s4t42neho5d)). Natan Rodrigues De Oliveira pediu que Maicon Barbosa Fiuza verificasse um contrato que eles haviam testado em um \*Pull Request\* (PR) para identificar possíveis falhas em integrações adicionais. Maicon Barbosa Fiuza se comprometeu a verificar isso e enviar as informações no canal ([00:14:36](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.pvnc1suduhsu)).
  - **Implementação do Iframe Click Sign**: A validação do Iframe da Click Sign está em andamento, com Renata Dias Batista confirmando que eles seguem validando o componente. Renata Dias Batista espera finalizar a validação hoje para poder iniciar outras tarefas ([00:15:16](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.otj949gao9ng)).
  - **Migração de Componentes do IDET**: Maicon Barbosa Fiuza informou que a migração dos componentes do IDET está no passo sete, com Natan Rodrigues De Oliveira em fase de \*code review\*. Natan Rodrigues De Oliveira planeja realizar testes usando contratos de estágio para verificar o comportamento das telas em diferentes cenários (consignado, automóvel, utilidade), mas ressaltou que as adaptações de independência, assinatura e iframe propostas ainda não foram implementadas ([00:15:16](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.otj949gao9ng)).
  - **Feature de Cancelamento**: Maicon Barbosa Fiuza está na fase de validação da feature de cancelamento, focando no caso de sucesso de contratos no status \*wait signature\*. Eles informaram que a parte do SGM já está implementada e só falta testar a integração no BSP Conts ([00:16:21](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.2oh4fljatabl)).
  - **Discussão Adicional sobre Fluxograma de Contratos**: Natan Rodrigues De Oliveira compartilhou o arquivo Draw.io de contratos diretamente com o e-mail de Renato Filippelli, solicitando que eles revisem isso na discussão de assinatura. Renato Filippelli perguntou se a discussão era um bloqueio, e Natan Rodrigues De Oliveira confirmou que não impede as atividades ([00:16:21](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.2oh4fljatabl)).
  - **Organização Durante as Férias de Henrique Luiz Sousa**: Henrique Luiz Sousa reafirmou que estará de férias na semana seguinte e tranquilizou a equipe, dizendo que as coisas estão bem encaminhadas. Eles pediram que, em caso de bloqueios ou pontos a serem tratados, a equipe acione Guilherme Malinski ou Renato Filippelli, pois o contexto será passado para Ronaldo para dar suporte ([00:17:34](https://docs.google.com/document/d/1EZUoQbyQNpby_xeda2W6PWGdOwiPOZjtwmEVv4dhj1g/edit?ouid=108913238464406425154#heading=h.ravg0t3oyyza)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7lGQcGNMWzQp3GfUQ96uDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 10 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renato Filippelli:** Так. Да. О.  
**Henrique Luiz Sousa:** Fala Renato. Bom dia.  
**Renato Filippelli:** Beleza.  
**Henrique Luiz Sousa:** Beleza. E para aí?  
**Renato Filippelli:** Beleza.  
**Henrique Luiz Sousa:** Bom demais. Semana que vem tô de férias, hein.  
**Renato Filippelli:** Bom, aí é bom.  
**Henrique Luiz Sousa:** Cansar um pouquinho, cara.  
**Renato Filippelli:** Vai tirar  
**Henrique Luiz Sousa:** É,  
**Renato Filippelli:** quanto?  
**Henrique Luiz Sousa:** vai ser só semana que vem mesmo. Volto no dia 22 depois do feri  
**Renato Filippelli:** Boa,  
**Henrique Luiz Sousa:** boa.  
**Renato Filippelli:** caras  
**Henrique Luiz Sousa:** Eh, pô,  
**Renato Filippelli:** bom.  
**Henrique Luiz Sousa:** tô precisando, cara. Tô ficando doido já. Depois eu vou só precisar de umas férias das férias. Mas tá tá tranquilo.  
**Renato Filippelli:** Vai beijar.  
**Henrique Luiz Sousa:** Eu vou vou vou para Foz do Iguaçu conhecer lá.  
**Renato Filippelli:** Boa. Aí sim.  
**Henrique Luiz Sousa:** Eh, aproveitar conhecer um pouquinho ali da conhecer as cataratas, já dar uma passadinha na cidade de leste.  
**Maicon Barbosa Fiuza:** E aí, gente, bom  
   
 

### 00:08:42

   
**Henrique Luiz Sousa:** Aí, Michel, bom  
**Renato Filippelli:** Bom dia,  
**Maicon Barbosa Fiuza:** dia.  
**Henrique Luiz Sousa:** dia.  
**Renato Filippelli:** Eh,  
**Henrique Luiz Sousa:** Cenário novo aí, Michael.  
**Maicon Barbosa Fiuza:** Sim, eu tô ainda, eu tô sem mesa, né? Tá chegando aqui, mas eu já botei a bandeira do garantido aqui já atrás.  
**Henrique Luiz Sousa:** Ah,  
**Maicon Barbosa Fiuza:** Aí já tá já tá se montando o cenário aqui.  
**Henrique Luiz Sousa:** é isso aí, cara. Você você você você vai você tá comprando mesa nova ou você não as suas mudanças ainda não chegaram aí?  
**Maicon Barbosa Fiuza:** Cara, então eu vim com uma P menor. zinho, né? Aí eu tinha uma bancada lá no outro, só que não cabe aqui nesse quão. Aí eu falei, pô, entre eu cerrar essa bancada aqui e comprar uma nova,  
**Henrique Luiz Sousa:** อ  
**Maicon Barbosa Fiuza:** tava mais barato comprar uma nova.  
**Renata Dias Batista:** Ча.  
**Maicon Barbosa Fiuza:** Aí eu comprei uma até para chegar esse fim de semana agora. Aí por enquanto eu tô revesando aqui nos cômodos da casa. Aí eu trabalhei um dia no sofá, aí agora tô no quarto aqui na cama.  
   
 

### 00:10:14

   
**Henrique Luiz Sousa:** Aí é bom, hein? Quando eu quando eu morei em Maceió, o apartamento que que eu alugava lá tinha eh os pontos de rede dentro da sala, cara. Vários dias eu trabalhava na rede, cara. Deitava ali na rede, note aqui no colo trabalhando.  
**Maicon Barbosa Fiuza:** Bom demais,  
**Henrique Luiz Sousa:** Bom demais, cara.  
**Maicon Barbosa Fiuza:** cara.  
**Henrique Luiz Sousa:** É que eu mais sinto falta de de lá é a rede, que na minha casa não tem espaço para colocar.  
**Guilherme Malinski:** E aí, galera, bom  
**Maicon Barbosa Fiuza:** E aí, gente?  
**Henrique Luiz Sousa:** Bom dia.  
**Guilherme Malinski:** dia,  
**Maicon Barbosa Fiuza:** Bom dia.  
**Renata Dias Batista:** Bom dia, Entra.  
**Maicon Barbosa Fiuza:** Bom  
**Henrique Luiz Sousa:** Bom  
**Maicon Barbosa Fiuza:** dia,  
**Guilherme Malinski:** Maon? E Renata,  
**Henrique Luiz Sousa:** dia,  
**Guilherme Malinski:** vocês sabem se a gente já tem algum desenho de fluxograma técnico de cont?  
**Maicon Barbosa Fiuza:** cara. Tem. Eu só tenho que pegar aqui para te mandar, mas tem uns desenhos. Sim.  
**Guilherme Malinski:** Tá? Se puder me mandar, por favor, a pessoa tá me pedindo aqui só para acompanhar o fluxo,  
   
 

### 00:11:14

   
**Maicon Barbosa Fiuza:** Uhum.  
**Guilherme Malinski:** ele tirar umas dúvidas também.  
**Henrique Luiz Sousa:** Mas você não seria o draw IO que o Nat compartilhou ali na  
**Maicon Barbosa Fiuza:** Ch.  
**Henrique Luiz Sousa:** no canal?  
**Maicon Barbosa Fiuza:** Esse cara talvez não foi pro Gui, hein.  
**Guilherme Malinski:** Deixa  
**Henrique Luiz Sousa:** Hã.  
**Maicon Barbosa Fiuza:** Talvez não tenha chegado no Gui esse cara aí. Mas esse eu acho que esse cabra mesmo.  
**Henrique Luiz Sousa:** Ué, tá na tá no no prod aqui,  
**Guilherme Malinski:** eu ver.  
**Henrique Luiz Sousa:** ó.  
**Maicon Barbosa Fiuza:** Água  
**Henrique Luiz Sousa:** Vou p vou marcar você aqui, ó. Acho que esse aqui é  
**Guilherme Malinski:** Ah, boa.  
**Maicon Barbosa Fiuza:** tem várias abinhas nesse. Aí eu acho  
**Henrique Luiz Sousa:** isso. Tem várias abinhas lá que é uma visão um pouquinho mais mais técnica, né? Mas pode ajudar.  
**Maicon Barbosa Fiuza:** que  
**Renato Filippelli:** Mas você quer o atual ou proposto, Gui? É, acho que o que o Natan colocou aqui é o proposto, né? Pelo que eu entendi. Eu não sei se tem, eu nem consegui abrir para ver se tem o atual.  
   
 

### 00:12:14

   
**Henrique Luiz Sousa:** É, cara, eu acho que ele junta tudo,  
**Maicon Barbosa Fiuza:** Invocamos o homem aí, falando o nome dele,  
**Henrique Luiz Sousa:** ó. Você viu?  
**Maicon Barbosa Fiuza:** sumonado.  
**Henrique Luiz Sousa:** Всё.  
**Guilherme Malinski:** Nossa, esse eu tenho muita dificuldade de abrir isso aqui. Meu Deus do céu, abriu. Só foi reclamar. Toda vez que reclama o bagulho funciona, tá? Não, acho que esse ajuda, tá? Eu vou ver aqui. Beleza, valeu, galera. Eu vou dar uma olhada  
**Maicon Barbosa Fiuza:** Vamos começar, gente. Vou mandar aqui pra gente  
**Guilherme Malinski:** aqui.  
**Maicon Barbosa Fiuza:** hoje. Aparecendo já, né? Opa. Começar aqui com a adequação do MFN. Teve um ajuste que a gente teve que subir hoje, que a gente não tinha mapeado ali corretamente um campo da Láp ali que era aqui do tipo do Pix. Aí tava gerando alguns erros ali. Aí o Renato mandou hoje cedo ali no canal.  
   
 

### 00:13:39

   
**Maicon Barbosa Fiuza:** A gente já subiu esse cara. Acho que tá terminando de subir agora na real para prod. A gente testou também, então esse cara já tá  
**Renato Filippelli:** Boa.  
**Maicon Barbosa Fiuza:** resolvido.  
**Renato Filippelli:** A gente consegue fazer um teste forçando os passos ali de cliente para ver se tem mais algum comportamento paraa frente que a gente não previu. Qual que eu quero antecipar aqui? Na terça acho que vai ter um teste com os stakeholders. E quanto antes a gente descobrir que tem algum ajuste é melhor.  
**Maicon Barbosa Fiuza:** que eu acho que o próximo já seria a parte da assinatura ali,  
**Renato Filippelli:** Ah.  
**Maicon Barbosa Fiuza:** né? Aí depois eu acho que já é um pouco mais automático ali. Ele já vai pulando os outros passos ali. Acho que só o da assinatura para solicitar ali e partir pros outros. Pode. Opa, alguém levantou a mão.  
**Natan Rodrigues De Oliveira:** aqui.  
**Maicon Barbosa Fiuza:** Desculpa.  
**Natan Rodrigues De Oliveira:** Ô, Maon, aquele teste que você fez, que tá lá no seu PR, ele não foi paraa frente,  
   
 

### 00:14:36

   
**Maicon Barbosa Fiuza:** Aham. Eu não olhei,  
**Natan Rodrigues De Oliveira:** não?  
**Maicon Barbosa Fiuza:** mas capaz de ter ido. Mas tem a parte da assinatura. Não sei  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** Ne.  
**Maicon Barbosa Fiuza:** se  
**Natan Rodrigues De Oliveira:** mas só eh a parte de assinatura ela é um pouco mais direta, porque em teoria a gente já tem que ter tudo aí, a gente só faz a comunicação com o provider. Eh,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** se você dar uma olhada nesse contrato que você testou, só para ver se tem alguma integração ali a mais que falhou,  
**Maicon Barbosa Fiuza:** Ah, boa.  
**Natan Rodrigues De Oliveira:** alguma coisa desse tipo,  
**Maicon Barbosa Fiuza:** Eu vou dar uma olhada já.  
**Natan Rodrigues De Oliveira:** acho que já mata bastante coisa ali.  
**Maicon Barbosa Fiuza:** Aí com a banda dele eu já olho aqui e mando lá no canal já.  
**Natan Rodrigues De Oliveira:** Fechou. Yeah.  
**Maicon Barbosa Fiuza:** Vou pular pro próximo aqui que é o implementar wifame da Click Sign. Tem um stage validation com a Renata. Bom  
**Renata Dias Batista:** Bom dia.  
   
 

### 00:15:16

   
**Maicon Barbosa Fiuza:** dia.  
**Renata Dias Batista:** É isso aí. Eu sigo validando ele. Devo terminar hoje para poder começar as outras já.  
**Maicon Barbosa Fiuza:** Bueníssimo. Ai, esse cara aqui eu acho que a gente não puxou ainda. Boa. Tem o migrar os componentes do Idet. Tá no passo sete aqui com Nathan. Tem code review, né,  
**Natan Rodrigues De Oliveira:** Opa, sim, code review.  
**Maicon Barbosa Fiuza:** Natã?  
**Natan Rodrigues De Oliveira:** Eh, e aí no próximo card ali eu já vou fazer um teste, tentar fazer um teste ali usando contratos de stage mesmo para ver se as telas estão se comportando como esperado. Vou fazer com consignado, vou tentar ver com malvar ali, com o pessoal de alto eco utilidade se eles conseguem gerar um contrato para mim e passar ali pelos widgets, tá? Mas por enquanto, só para avisar para vocês, eu tô fazendo assim como nosso MFE é atualmente, tá? não tô fazendo nenhuma adaptação eh de acordo com o que tá sendo proposto, o que tá sendo discutido ainda, tá? da questão de independência, assinaturas e iframe.  
   
 

### 00:16:21

   
**Maicon Barbosa Fiuza:** Boa. E acho que tem o último aqui que é o a feature de cancelamento. Esse cara eu tô validando o caso de de terminal ali, né, que é o querendo pode deixar passar paraa frente. Esse já deu. Bom, e agora eu vou validar só o caso de sucesso ali, que é algum contrato que esteja no status de weight signature e a gente solicite o cancelamento, né? A parte do SGM já tá implementada aí. Só falta testar essa parte no BSP Conts para bater aqui, né? Aí é isso de quadro.  
**Guilherme Malinski:** tentando lembrar se eu tinha alguma coisa, mano. Mas eu acho que não, mano. Sempre eu lembro depois que acaba a agenda. É inacreditável, mas acho que não. Galera, vocês têm algum ponto aí?  
**Natan Rodrigues De Oliveira:** Renato, eu tenho um eh compartilhei diretamente com o teu e-mail, tá? Aquele draw draw de contracts. Aí se tu puder dar uma olhada lá na discussão de assinatura, por favor.  
**Renato Filippelli:** Isso impede alguma coisa?  
**Natan Rodrigues De Oliveira:** Não é não não impede,  
   
 

### 00:17:34

   
**Renato Filippelli:** Só para mim planejar atividades aqui.  
**Natan Rodrigues De Oliveira:** não impede, não.  
**Renato Filippelli:** Coloquei um reloginho pensando ali travado porque eu não tô não tô vendo ainda,  
**Natan Rodrigues De Oliveira:** Eu faço isso também.  
**Henrique Luiz Sousa:** Так.  
**Renato Filippelli:** mas se isso é um bloque porque aí eu priorizo aqui as atividades.  
**Natan Rodrigues De Oliveira:** Não, fica em paz.  
**Guilherme Malinski:** Yeah.  
**Henrique Luiz Sousa:** Aí eu tenho um ponto também. Eh, semana que vem eu tô estarei de férias, mas eh acho que aqui as coisas estão bem encaminhadas, né? Se vocês tiverem algum alguma se vocês  
**Renato Filippelli:** Brincadeira.  
**Henrique Luiz Sousa:** tiverem tiverem algum ponto para tratar eh de bloqueio, alguma coisa do time, vamos puxar o Gui, o Renato também tá aí para dar um apoio, né? E também vou deixar o Ronaldo com todo o contexto, tá? Então, eh, não sofram sozinhos, levantem a mão se for necessário.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Fechado. Então, galera,  
**Natan Rodrigues De Oliveira:** Boas férias, o  
**Henrique Luiz Sousa:** obrigado.  
**Renata Dias Batista:** Isso aí.  
**Henrique Luiz Sousa:** Valeu, gente. Obrigado.  
**Natan Rodrigues De Oliveira:** Henrique.  
**Henrique Luiz Sousa:** Tá no mudo,  
**Guilherme Malinski:** Ô, tô,  
**Renata Dias Batista:** Descanso.  
**Henrique Luiz Sousa:** Gui,  
**Guilherme Malinski:** aproveita bastante lá, viu, Henrique? E aí, você volta quando?  
**Henrique Luiz Sousa:** eu volto no dia 22.  
**Guilherme Malinski:** Né cara c\*\*\*\*, né? O cara nem tá saindo, já tá perguntando quando eu não volto, mas só para me organizar aqui.  
**Henrique Luiz Sousa:** Não, dia 22 tô tô de volta.  
**Guilherme Malinski:** Não, então, maravilha.  
**Henrique Luiz Sousa:** Fechou. Então, gente,  
**Guilherme Malinski:** Valeu,  
**Henrique Luiz Sousa:** valeu.  
**Guilherme Malinski:** galera.  
**Renata Dias Batista:** Pera aí,  
**Henrique Luiz Sousa:** Valeu.  
**Maicon Barbosa Fiuza:** Valeu,  
**Henrique Luiz Sousa:** Tchau.  
**Maicon Barbosa Fiuza:** gente.  
**Renata Dias Batista:** gente.  
**Natan Rodrigues De Oliveira:** A c  
   
 

### A transcrição foi encerrada após 00:19:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
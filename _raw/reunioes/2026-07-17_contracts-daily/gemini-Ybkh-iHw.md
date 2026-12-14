# **ð Observações**  

 jul. 17, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MTdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?usp=drive_web&tab=t.dzx26uwfj5so) 

  
  

### **Resumo**

Discussão abordou correções na API, manutenção de repositórios e alinhamento de fluxos para o projeto atual.  
  
**Correções de sistema**  
A falha na API de assinaturas foi corrigida com mapeamento adequado. Problemas de webhook derivaram da ausência de configuração, sem relação com alterações de contratos.  
  
**Manutenção de repositórios**  
Ajustes nos repositórios que utilizam Cotra estão em andamento devido à expiração iminente em 1 de setembro. A atualização é vital para evitar travamentos no sistema de integração.  
  
**Planejamento de fluxos**  
Houve incerteza sobre a distinção entre estados e etapas no modelo de fluxo. O grupo decidiu priorizar o alinhamento técnico antes de qualquer alteração na estrutura existente.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista, Maicon Barbosa Fiuza\] Analisar fluxograma: Analisar o fluxograma e a estrutura de status do projeto para resolver inconsistências e dúvidas.
  - \[Maicon Barbosa Fiuza\] Agendar reunião: Agendar um horário na agenda comum para realizar a análise do fluxograma com a equipe.
  - \[Renata Dias Batista, Maicon Barbosa Fiuza\] Consultar especialista: Consultar Mateus Alcova para obter contexto sobre jornadas e componentes do widget.

  
  

### **Detalhes**

  - **Equipamentos de Trabalho e Preferências Pessoais**: Guilherme Malinski compartilhou a aquisição de uma nova webcam (adquirida por 250 reais) e um monitor novo (comprado por 1000 reais na Amazon), destacando a melhoria na qualidade do equipamento ([00:00:48](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.phwgslgos1dv)). Guilherme Malinski mencionou experiência com jogos, incluindo competições profissionais de CS2 e o jogo Deadlock ([00:01:48](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.2f0qogh38mha)). Maicon Barbosa Fiuza expressou preferência por jogos focados em histórias e dificuldade em jogar no computador. O grupo discutiu o desconforto causado pelo clima frio, com Guilherme Malinski e Maicon Barbosa Fiuza indicando preferência por clima quente, apesar das variações de temperatura que afetam seus locais de trabalho ([00:02:38](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.s7bekgyrqcuc)).
  - **Ajuste na API de GET Signatures**: Maicon Barbosa Fiuza identificou um problema na API de "get signatures", onde o sistema retornava incorretamente a Cédula de Crédito Bancário (CCB) para todos os documentos, em vez de retornar o documento específico solicitado ([00:04:15](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.50izbyjeqb54)). O erro ocorria devido ao uso de uma função "first" que referenciava apenas o primeiro documento da lista. Maicon Barbosa Fiuza realizou o mapeamento correto para buscar os documentos específicos e já testou a correção no ambiente de \*stage\* ([00:05:09](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.l8m2yu5wwp4w)).
  - **Atualização de Repositórios e Prazo (Cotra)**: Maicon Barbosa Fiuza iniciou ajustes em repositórios que utilizam "cotra" devido a um aviso de expiração recebido. É necessário concluir essas adequações até o dia 1 de setembro para evitar o travamento do \*pipeline\* de integração contínua ([00:05:09](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.l8m2yu5wwp4w)).
  - **Investigação de Webhook de Documento Assinado**: Maicon Barbosa Fiuza investigou problemas relatados após a ativação de uma \*branch\* específica, anteriormente atribuídos a uma falha nesta \*branch\*. Verificou-se que a causa raiz foi a ausência de um \*webhook\* de documento assinado, o que não estava relacionado às alterações de contratos que estavam sendo analisadas ([00:07:16](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.7v3x1gdw4uap)).
  - **Planejamento de Fluxo (LAP)**: Renata Dias Batista apresentou um plano de trabalho envolvendo quatro sub-elementos e expressou dúvidas sobre a distinção entre estados (status) e etapas (steps) na LAP ([00:07:16](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.7v3x1gdw4uap)). Há uma incerteza sobre a necessidade de criar novos passos, e a documentação exige consulta à equipe do projeto "CJ web" antes de qualquer alteração. O grupo decidiu realizar uma reunião dedicada para alinhar esse fluxo, com a recomendação de Renato Filippelli para contatar Mateus Alcova, que detém mais contexto sobre os fluxos e componentes \*widget\*. Foi sugerida a criação de um diagrama de sequência para detalhar os passos atuais e mapear o estado futuro pretendido ([00:08:32](https://docs.google.com/document/d/18tfjENN3Kmd8xe4QGiJta_1V1cSNJ4LJrHNYbkh-iHw/edit?ouid=108913238464406425154#heading=h.41shsci07q0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=SzGE7bPxid3gmIpmjKx1DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 17, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:48**

  

**Renato Filippelli:** Alô,

**Maicon Barbosa Fiuza:** Beleza,

**Renato Filippelli:** beleza?

**Maicon Barbosa Fiuza:** belezinha também.

**Guilherme Malinski:** E aí, galera, bom dia.

**Maicon Barbosa Fiuza:** E aí, Gui?

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia. Beleza,

**Guilherme Malinski:** Belha.

**Maicon Barbosa Fiuza:** cara. Eu acho que eu nunca comentei, mas essa tua web canal ficou muito top, Gu.

**Guilherme Malinski:** Ficou boa, né, mano? p\*\*\*\*, minha outra era muito ruim,

**Maicon Barbosa Fiuza:** Ficou top demais.

**Guilherme Malinski:** cara. Muito ruim minha outra. Nossa senhora.

**Maicon Barbosa Fiuza:** O HD 4K, meu amigo.

**Guilherme Malinski:** É, eu paguei baratinho, mano. Paguei 250 conos nessa webcam aqui.

**Maicon Barbosa Fiuza:** Caraca, tá boa, pô.

**Guilherme Malinski:** Deixa eu pegar qual que foi o modelo aqui. Paguei baratinho. Não, esse aqui, ó. Ó, comprar essa daí. Nem sei quanto que tá agora, mas eu peguei uma promoção do Agora tá 485, ó, já subiu.

  
  

### **00:01:48**

  

**Guilherme Malinski:** Mas eu paguei 200 conto nela. Esperei abaixar, peguei ali. Inclusive, mano, peguei um monitor novo ontem também. 1000 conto monitor 310 cert paguei. Você é louco, mano.

**Maicon Barbosa Fiuza:** Caraca,

**Guilherme Malinski:** Do nada a promoção chegou lá no na Amazon de ficar 1000 conto, peguei na hora, tava dois contos. Falei: "Não, você é louco, vou pegar

**Maicon Barbosa Fiuza:** ó, metade do preço tá top demais, bicho.

**Guilherme Malinski:** agora". Aí eu tenho um 44 aqui. Eu queria melhorar. Eu tenho tive um 300 certo, se aí quis pegar um para ver.

**Maicon Barbosa Fiuza:** É que tu tu é tu é dos joguinhos, né?

**Guilherme Malinski:** Ah, eu jogo.

**Maicon Barbosa Fiuza:** Tu joga joga o quê?

**Guilherme Malinski:** Ah, já joguei CS profissional, né? CS2 profissional.

**Maicon Barbosa Fiuza:** Caraca.

**Guilherme Malinski:** Aí eu tô jogando um outro jogo agora que é o Deadlock que não lançou ainda, mas tô jogando esse daí agora.

  
  

### **00:02:38**

  

**Guilherme Malinski:** Aí tô investindo nesse 300 CS aí para ver qual é que é. Você não joga nada.

**Renata Dias Batista:** Так.

**Maicon Barbosa Fiuza:** Cara,

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** eu não não consigo jogar no computador não, bicho.

**Guilherme Malinski:** É.

**Maicon Barbosa Fiuza:** Eu me dá uma preguiça.

**Guilherme Malinski:** Ah.

**Maicon Barbosa Fiuza:** Mas eu jogo no game assim, mas eu sou mais de é sou mais de historinha.

**Guilherme Malinski:** Jogo de história.

**Maicon Barbosa Fiuza:** Eu eu gosto de de

**Guilherme Malinski:** Bota fé.

**Maicon Barbosa Fiuza:** historinha. E aí

**Guilherme Malinski:** E aí, Renato,

**Maicon Barbosa Fiuza:** reido,

**Renata Dias Batista:** Mas você pode fazer isso.

**Guilherme Malinski:** bom dia.

**Renata Dias Batista:** Bom dia. Bom dia, gente. Se por um acaso,

**Guilherme Malinski:** Que friaca, mano. Eu não gosto de frio não, mano. Tá muito ruim aqui, mano.

**Maicon Barbosa Fiuza:** ruim demais, mano.

**Guilherme Malinski:** Tá muito Você é louco,

**Maicon Barbosa Fiuza:** Essa semaninha foi sofrida.

**Guilherme Malinski:** mano.

  
  

### **00:03:27**

  

**Guilherme Malinski:** E eu já falei, acho que várias vezes, o meu quarto não bate sol o dia inteiro, mano. Então, o meu quarto fica muito gelado, mano. O tempo inteiro. É inacreditável.

**Renata Dias Batista:** Eu tô com frio, mas eu tô com receio de reclamar e vier que calorão e que tá prometendo esse ano e eu acho que o calor a gente vai derreter. Então meus dedinhos melhor deixar congelar, eu acho. se a gente tem se você passa esse

**Guilherme Malinski:** Mano, eu acho que eu gosto mais do calor mesmo, cara. Independente se eu tô suando, você liga um ventiladorzinho ali na sua cara assim, fica bem gostoso. Agora o frio não há coberta que te te deixe mais confortável ainda, mano. Tipo, não, você não acha aquele ponto da hora de ficar

**Maicon Barbosa Fiuza:** O Renato meteu tá com sono.

**Guilherme Malinski:** quentinho.

**Maicon Barbosa Fiuza:** Para mim também, cara. O frio parece que passa o dia, tu passa numa preguiça perrada assim,

**Guilherme Malinski:** Eu também fico morrendo de sono.

**Maicon Barbosa Fiuza:** mano. Não há café que melhore, tá

  
  

### **00:04:15**

  

**Guilherme Malinski:** E é

**Maicon Barbosa Fiuza:** ligado?

**Renata Dias Batista:** E aí eu já ia falar que a Guilherme falou ali que não tem eh coberta.

**Guilherme Malinski:** mesmo?

**Renata Dias Batista:** Cobertou que vai pra cama para você ver ela. Ah, você fica confortável para caramba. Problema é esse. É só lá.

**Guilherme Malinski:** Problema é sentar na cadeira aqui, né? Sem coberta,

**Renata Dias Batista:** É.

**Guilherme Malinski:** só na blusa.

**Maicon Barbosa Fiuza:** Aham.

**Guilherme Malinski:** Pô,

**Renata Dias Batista:** Pois é.

**Guilherme Malinski:** meu pé é gelado o tempo

**Renata Dias Batista:** Aí é mais difícil. Sim.

**Guilherme Malinski:** inteiro. Boa. Querem ir começando, pessoal? Acho que o que depois pega a anotação aí da agenda.

**Maicon Barbosa Fiuza:** Boa. Eu vou compartilhar aqui, gente.

**Guilherme Malinski:** О.

**Maicon Barbosa Fiuza:** Começar aqui no pequenas evoluções. Eu mandei para review agora de manhã um que o acho que foi o Neri que mandou ontem na parte cartões. Eles estão utilizando a nossa PI ali de get signatures, só que a gente tava retornando o documento assinado ali incorreto, né?

  
  

### **00:05:09**

  

**Maicon Barbosa Fiuza:** Tava retornando sempre a CCB em todos os os documentos ali. Aí eu toquei esse ajuste, já testei em stagem ali e mandei para review. Aí já tá ajustado ali para pegar os documentos corretamente ali,

**Guilherme Malinski:** Beleza.

**Maicon Barbosa Fiuza:** ao invés de dar o o firstzinho da vida. Aí eu comecei a fazer esse cara ontem. Eu vou até dar uma olhada ali, acho que já o PR já abriu, que apareceu um aviso ali no nossos repos que usam cotra que a partir do dia primeiro do 9 a gente tem que se adequar ali, senão ia travar a pipe, né? Aí eu já coloquei para aplicar esses ajustes ali já. Eh, eh, OK.

**Renato Filippelli:** Uma dúvida na API ali de GET.

**Maicon Barbosa Fiuza:** Boa.

**Renato Filippelli:** Cara, desculpa, eu não ouvi a trad. Mas qual que é o contexto?

**Maicon Barbosa Fiuza:** Esse daqui dos documentos. Boa. A gente tava dando um first ali.

**Renato Filippelli:** Ah,

**Maicon Barbosa Fiuza:** Aí a gente sempre tava retornando o mesmo documento acenado no arreizinho de documentos, né?

  
  

### **00:06:15**

  

**Renato Filippelli:** ah, entendi.

**Maicon Barbosa Fiuza:** Aí a gente só só fez um mapeamento ali para buscar os documentos corretos,

**Renato Filippelli:** Tá,

**Maicon Barbosa Fiuza:** mas já tinha persistido corretamente, só esse depar ali que tava

**Renato Filippelli:** tá. Então, na prática,

**Maicon Barbosa Fiuza:** zoado.

**Renato Filippelli:** tem um ID que tinha cinco documentos. Ele mostrava item, uma lista com cinco, só que sempre referenciava o primeiro.

**Maicon Barbosa Fiuza:** Sim, é exatamente.

**Renato Filippelli:** Tá

**Maicon Barbosa Fiuza:** Aí como a gente não clicava nos documentos assinado ali,

**Renato Filippelli:** bom.

**Maicon Barbosa Fiuza:** tipo, a gente nem estocava, né? Aí o Neri vai começar a usar ali para retornar com os documentos. Ele pegou esse cara.

**Renato Filippelli:** Boa. Só aí a a a parte ali do Cai,

**Maicon Barbosa Fiuza:** Pô,

**Renato Filippelli:** né, cara? Eu acho legal a gente deixar mapeada, mas talvez ã eu deixaria isso. A gente conversa no final da dele,

**Maicon Barbosa Fiuza:** tá.

**Renato Filippelli:** mas vamos tentar pegar o as questões que a gente tem aberto aí para talvez juntar forças e focar num tema

  
  

### **00:07:16**

  

**Maicon Barbosa Fiuza:** Boa,

**Renato Filippelli:** só.

**Maicon Barbosa Fiuza:** boa. Esse aqui eu vou subir. Ontem eu vi com o Felipe lá, ele tinha falado que tava quando a brin tava ativado, tava dando alguns problemas. Aí eu fui dar uma olhada, era o web hook de documento assinado que não tinha chegado, só que tinha nada a ver com essa branch em si aqui, porque ela só alterava o contrats ali e era muito específico do fluxo de cartão ali para colocar o representante legal. Aí vou mandar esse cara pra frente. E o que o documento eu não olhei hoje, mas como ela tá de férias, eu acredito que ela não tenha assinado ainda. Eu que desbloqueia a assinatura automática. Hã, tá boa. Tem dois com ar aqui.

**Renata Dias Batista:** Basicamente é isso. Esse aí são eh é um pai com os quatro filhos ali. Eh, eu coloquei para poder fazer o plano dos quatro pra gente poder avaliar se tá certo. Ali eu fiz o o fluxograma que a gente tinha comentado ontem e aí eu queria chamar o Michael para poder eh analisar ele comigo, porque para mim ainda tá estranha essa questão de step da lap com status.

  
  

### **00:08:32**

  

**Renata Dias Batista:** Eu ainda tô me confundindo bem. Uhum. Então, só paraa gente poder repassar ali direitinho por esse por essa essa essa parte ali que tá meio embolada, mas no quando ele ele fez o plano da próxima tarefa 29, ele ele mostrou lá um status de reviewed e aí ele mostrou como se fosse eh que esse curso a gente fosse usar, mas teria que criar ele. Aí eu não entendi bem direito se é status ou se é step, enfim. E aí, pra gente poder reavaliar essa parte ali direitinho, beleza?

**Maicon Barbosa Fiuza:** Então, fechou. Vamos, vamos, vamos ver, mano. Já moca um pedaço na agenda. Já pode me puxar já.

**Renato Filippelli:** Aí, pessoal, se vocês precisarem entender um pouco mais da jornada ou até dos componentes o widget ali, eh, vocês podem pingar o Mateus Alcova. que ele tá, ele tem um pouco mais de contexto dos fluxos, pode ajudar um pouco na no descovery de vocês, tá?

**Renata Dias Batista:** Eh, no na documentação aqui fala que a gente não pode criar um step novo sem falar com o povo do projeto do web, do CJ web. E aí eu falei assim, mas esse não tinha que tá atrelada lap, não tem. Então, acho que vai ser bom mesmo para poder ver esse tanto de de status separado, o que que é eh unificado, né?

**Renato Filippelli:** Boa. Aí, como eu tinha comentado, talvez vale um diagrama de sequência ali, mas para entender os passos de como tá hoje, pra gente esboçar como que ficaria, sabe?

**Renata Dias Batista:** Isso é esse aqui já tá já tá pronto, já tá mostrando. E aí é só mesmo a gente avaliar aqui se ficou bom ou precisa de mais detalhamento e tal.

**Renato Filippelli:** Что?

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** Boa de quadro é esto.

**Guilherme Malinski:** Boa. Fechou então galera,

**Renata Dias Batista:** OK, belezinha. Então,

**Guilherme Malinski:** valeu aí. Bom moço.

**Renata Dias Batista:** um P.

**Guilherme Malinski:** Bom fim de semana.

**Renato Filippelli:** Stou.

**Guilherme Malinski:** Valeu,

**Renato Filippelli:** Alo.

**Guilherme Malinski:** valeu.

**Maicon Barbosa Fiuza:** Alo.

  
  

### **A transcrição foi encerrada após 00:10:46**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 set. 8, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA5MDhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?usp=drive_web&tab=t.774cvpbqmusk) 

  
  

### **Resumo**

Revisão de atualizações técnicas sobre integrações e fluxos de trabalho com definição de novas taxas financeiras.  
  
**Status de Projetos Técnicos**  
Desenvolvedores atualizaram pendências sobre RBAC, migrações de banco de dados e correção de bugs na interface. O controle de acesso baseado em função está em fase de novos testes.  
  
**Integração Clicksign e Fluxos**  
A equipe debateu problemas com tokens de assinatura digital e links de acesso. Uma reunião de alinhamento com a Clicksign foi agendada para resolver o bloqueio pendente.  
  
**Nova Taxa Pricing**  
Foi introduzida a necessidade de encaminhar uma nova tag do setor de Pricing para sistemas contábeis e bancários. Uma coordenação técnica será iniciada hoje para definir os próximos passos.

  
  

### **Decisões**

## **Alinhada**

  - **Manutenção do envio de token** A estratégia de envio de tokens da ClickSign permanece inalterada, continuando o fluxo de envio do token como procedimento padrão para as assinaturas.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Verificar Propriedade: Consultar Guilherme sobre a propriedade de terras em Sao Roque.
  - \[Natan Rodrigues De Oliveira\] Subir Invalidation: Realizar o upload da validacao de pequenas evolucoes.
  - \[Guilherme Malinski\] Resolver Problema Token: Retomar a discussao com Iana sobre o bug do token na assinatura digital.
  - \[Guilherme Malinski\] Consultar Contabilidade: Alinhar com Miriam e E os ajustes no sistema contabil devido ao novo campo de tag.
  - \[Guilherme Malinski\] Abrir Thread: Criar uma thread hoje para tratar as alteracoes do novo campo de tag.
  - \[Guilherme Malinski\] Retomar Home: Verificar o progresso do projeto Home para retomar as atividades pendentes.

  
  

### **Detalhes**

  - **Conversa Inicial e Condições Climáticas**: Natan Rodrigues De Oliveira, Maicon Barbosa Fiuza, Renata Dias Batista e Guilherme Malinski conversaram brevemente sobre o clima frio na região de São Roque ([00:00:19](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.xpne48l5vgq0)). Maicon Barbosa Fiuza relatou uma viagem recente ao local, e os participantes confirmaram a queda acentuada nas temperaturas durante o fim de semana, o que impactou o bem-estar de quem estava na área ([00:07:06](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.1pu4cy4c303i)).
  - **Retorno de Guilherme Malinski e Saúde**: Guilherme Malinski retornou ao trabalho após um período de três dias de internação hospitalar decorrente de uma inflamação infecciosa na garganta que dificultava a respiração e a alimentação ([00:04:16](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.mgg12wqj2cr0)). Guilherme Malinski identificou como causa provável a ingestão de uma peça de sushi que caiu no chão durante uma refeição, resultando em uma infecção bacteriana ([00:05:04](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.5p5njxv0u3yi)). Guilherme Malinski confirmou estar plenamente recuperado e apto a retomar as atividades ([00:06:29](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.d9wavurbzobi)).
  - **Relatos de Viagens a São Roque**: Além de Maicon Barbosa Fiuza, Erika Miwa Takahama também visitou São Roque no fim de semana, mencionando a "Estrada do Vinho" e uma vinícola nova que visitou ([00:08:21](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.9mjnhj231qcz)). Os participantes trocaram impressões sobre a região, observando que, embora seja um local agradável para passeios, não frequentam a área com alta regularidade ([00:09:01](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.wklohljrijaw)).
  - **Atualização de Natan Rodrigues De Oliveira - Cards e RBAC**: Natan Rodrigues De Oliveira informou que não revisou seus cards programados devido a um impedimento relacionado a uma alteração feita pela equipe de Thiago Kido no "Benefit Street Form". Devido ao uso de uma nova \*flag\* que aponta para o projeto Flag Smith, Natan Rodrigues De Oliveira precisou refazer a implementação do controle de acesso baseado em função (RBAC) ([00:09:39](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.qat75uvn1p9t)). Natan Rodrigues De Oliveira está realizando novos testes e planeja abrir o \*pull request\* (PR) para produção ainda hoje, adiando a discussão detalhada dos cards para quinta-feira ([00:10:34](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.kbaa19owxxsl)).
  - **Atualização de Maicon Barbosa Fiuza - Invalidation e Migração**: Maicon Barbosa Fiuza solicitou a subida da validação de "Pequenas Evoluções" para o ambiente de \*staging\*. Quanto à migração de "R to Proy", o pessoal do banco aprovou a mudança na sexta-feira, mas o processo está pausado aguardando que eles se adequem ao \*workflow\* no repositório deles ([00:10:34](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.kbaa19owxxsl)). Maicon Barbosa Fiuza está finalizando uma nova versão do evento com os campos necessários e planeja testar a integração hoje para concluir a migração de SQS/SNS ([00:11:32](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.u6h5yoy209y4)).
  - **Atualização de Renata Dias Batista - Bugs e Clicksign**: Renata Dias Batista corrigiu erros identificados por Erika Miwa Takahama na interface demonstrada por Renato Filippelli, estando em processo de subida para \*staging\* para \*code review\*. Está agendada uma reunião para amanhã com a Clicksign para discutir a funcionalidade de assinatura com \*token\*, o que deve desbloquear o card pendente ([00:12:41](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.lfbr6z9bslio)).
  - **Discussão Técnica sobre Clicksign**: Guilherme Malinski questionou o status da integração com a Clicksign, especificamente sobre a assinatura digital manual versus o recebimento de \*token\*. Henrique Luiz Sousa explicou que a equipe jurídica não é favorável à remoção do envio de \*token\*. A equipe discutiu o problema recorrente em que o link de assinatura é enviado com o \*token\* no SMS, forçando o cliente a solicitar um reenvio para receber o \*token\* isolado ([00:13:58](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.mll4ozob9bni)). Renata Dias Batista esclareceu que, para a esteira nova, removeram o link de assinatura para evitar o problema, mas a equipe discutiu a necessidade de disponibilizar o link via API para ser enviado por outros canais, como o WhatsApp ([00:15:08](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.2yl35intwzae)). Uma reunião de alinhamento sobre este bug específico com a Clicksign está confirmada para as 10:30 de amanhã ([00:18:14](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.ouy4juhdpc8w)).
  - **Implementação de Nova Tag de Pricing**: Guilherme Malinski introduziu um novo requisito onde o setor de Pricing começará a enviar um campo de \*tag\* (uma nova taxa) que precisa ser encaminhado para o sistema contábil e para o banco ([00:18:14](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.ouy4juhdpc8w)). Renato Filippelli confirmou que, embora o contrato já esteja alterado, pode ser necessário enriquecer as informações para o sistema contábil, o que exigirá alterações do lado do banco ([00:20:18](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.px85exjnvodh)). Guilherme Malinski abrirá uma \*thread\* sobre o assunto hoje para coordenar com as pessoas necessárias e definir os próximos passos ([00:21:17](https://docs.google.com/document/d/1dNR7E1BG08hw8EgLAxwvzfE0chqq5j4p41OPt-8ck4k/edit?ouid=108913238464406425154#heading=h.w97q2rspzln)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=mpo_ROUsqnMSa90eZxAPDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 8, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:19**

  

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** Hello.

**Natan Rodrigues De Oliveira:** E aí?

**Maicon Barbosa Fiuza:** E aí,

**Natan Rodrigues De Oliveira:** Tá bem certinho.

**Maicon Barbosa Fiuza:** tô bem?

**Natan Rodrigues De Oliveira:** Tava tentando me aquecer aqui, né?

**Maicon Barbosa Fiuza:** Nossa, tá muito frio. Muito frio.

**Natan Rodrigues De Oliveira:** Então quer dizer que tu é um s roquense agora.

**Maicon Barbosa Fiuza:** Ah, sou sou São Rquense. Foi engraçado que eu fiquei num a gente foi na sexta,

**Natan Rodrigues De Oliveira:** Ah.

**Maicon Barbosa Fiuza:** né? Aí a gente alugou um um Airbin B, a gente ficou até a segunda bugou ontem, né? Aí o Airbnb não era bem assim na no centro de São Roque, era um distrito um pouquinho afastado. Aí o nome do distrito parece um pouco o sobrenome do Gui, que é Malinski, o nome do distrito eu falei:"O Gui é Malinski", né? Eu falei:"Caraca,

**Natan Rodrigues De Oliveira:** Caramba, Veli.

**Maicon Barbosa Fiuza:** caraca as posses".

**Natan Rodrigues De Oliveira:** Ô, será?

  
  

### **00:01:19**

  

**Natan Rodrigues De Oliveira:** É isso que eu tô pensando. Será que a família dele é é proprietária lá da de São Roque?

**Maicon Barbosa Fiuza:** Aham.

**Natan Rodrigues De Oliveira:** Olha aí.

**Maicon Barbosa Fiuza:** E ver com o homem.

**Natan Rodrigues De Oliveira:** Caramba.

**Maicon Barbosa Fiuza:** Vou ver com ele.

**Natan Rodrigues De Oliveira:** Veja com ele. Eu quero saber disso também. Inclusive, falando nele, será que ele voltou já?

**Maicon Barbosa Fiuza:** Ai, eu não. Deixa eu ver se tá verdinha aqui.

**Natan Rodrigues De Oliveira:** Tinham comentado que ele voltaria hoje, né? Eu acho.

**Renata Dias Batista:** Bom dia.

**Natan Rodrigues De Oliveira:** Ei, bom dia.

**Renata Dias Batista:** É feriado. Muito bom.

**Natan Rodrigues De Oliveira:** Foi, mano. Para mim foi, foi tranquilinho, na verdade.

**Renata Dias Batista:** Frio que tava chovendo.

**Natan Rodrigues De Oliveira:** Mais em casa porque tá frio aí.

**Renata Dias Batista:** É chuveninho gostoso.

**Natan Rodrigues De Oliveira:** Aí foi frio e chuva também.

**Renata Dias Batista:** Sim, foi.

**Natan Rodrigues De Oliveira:** Olha.

**Renato Filippelli:** Hallo. M.

  
  

### **00:02:20**

  

**Maicon Barbosa Fiuza:** E aí, Renato?

**Natan Rodrigues De Oliveira:** É aqui ele tá verdinho. voltado.

**Maicon Barbosa Fiuza:** Lançou o gorro do Assassin's Creed aí, né?

**Natan Rodrigues De Oliveira:** Ah, mano, tá muito frio. Ainda mais que eu que eu cortei o cabelo e tá carequinha do lado, sabe?

**Maicon Barbosa Fiuza:** Na nuca.

**Natan Rodrigues De Oliveira:** Nó.

**Erika Miwa Takahama:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia, Ja.

**Natan Rodrigues De Oliveira:** Bom dia.

**Renata Dias Batista:** Bom dia,

**Guilherme Malinski:** E aí?

**Natan Rodrigues De Oliveira:** E aí,

**Guilherme Malinski:** Belê?

**Maicon Barbosa Fiuza:** O homem aí,

**Natan Rodrigues De Oliveira:** tá bem,

**Renato Filippelli:** E aí?

**Guilherme Malinski:** Voltei.

**Natan Rodrigues De Oliveira:** mano?

**Maicon Barbosa Fiuza:** muito bem-vindo,

**Guilherme Malinski:** Você é louco,

**Maicon Barbosa Fiuza:** meu querido.

**Guilherme Malinski:** mano.

**Maicon Barbosa Fiuza:** Yeah.

**Guilherme Malinski:** Graças a Deus tá tudo certo, galera. Mas, p\*\*\*\*,

**Natan Rodrigues De Oliveira:** Pô,

**Guilherme Malinski:** foi f\*\*\*,

**Natan Rodrigues De Oliveira:** que bom,

**Guilherme Malinski:** hein, mano?

  
  

### **00:04:16**

  

**Natan Rodrigues De Oliveira:** que bom.

**Guilherme Malinski:** Você é louco.

**Natan Rodrigues De Oliveira:** Ups.

**Guilherme Malinski:** Foi na hora certa pro hospital, mano. Senão ter que me entubar lá porque eu tava, já tava sem ar, já não tá conseguindo comer e falar. Aí só com o efeito do remédio dos antibióticos na veia, já começou a melhorar bastante a minha garganta. Aí consegui voltar. comer, falar legal. Aí fiquei três dias internado lá para tomar as medicação.

**Natan Rodrigues De Oliveira:** No.

**Guilherme Malinski:** E aí no segundo dia no na de noite eu já tava bem melhor assim, já tava jantando legal lá no hospital. Aí na quarta-feira que eu tive alta já tava 100%. Aí voltei para casa, aí continuei tomando remédio em casa, mas graças a Deus deu tudo certo. Me deu uma inflamação no músculo da minha garganta. Aí infeccionou, inflamou, aí fechou tudo a minha garganta. Ficou um buraquinho só para respirar.

**Natan Rodrigues De Oliveira:** Não, que doideira,

**Guilherme Malinski:** Tava f\*\*\*.

**Natan Rodrigues De Oliveira:** mano.

**Guilherme Malinski:** Você é louco,

  
  

### **00:05:04**

  

**Natan Rodrigues De Oliveira:** Que doideira.

**Guilherme Malinski:** mano. E tudo por, mano, eu tenho certeza, eu eu sei o que que aconteceu, mano. Eu comprei um sushi no sábado, mano. E aí, tipo, eu comprei um combinado para mim almoçar, né? E aí,

**Renato Filippelli:** Não foi o sorvete.

**Guilherme Malinski:** mano,

**Renato Filippelli:** Foi o sorvete.

**Guilherme Malinski:** é, eu tomei um sorvete num domingo retrasado e aí ficou com a garganta inflamada.

**Renato Filippelli:** Ah.

**Renata Dias Batista:** Eu achei que você falar que era sorvete. É.

**Guilherme Malinski:** Eu fiquei com a garganta inflamada,

**Renata Dias Batista:** M.

**Guilherme Malinski:** só que só inflamou. Tomei um cataflã ali, já de oito em oito ali, já tava 10 já no cataflã, já tinha parado a inflamação, tava de boa. Só que daí, mano, no sábado, antes de eu ficar doente, eu tinha comido um sushi no almoço e eu, mano, eu derrubei uma pecinha no chão, mano. Eu falei:"Mano, 3 segundos no mato, não engorda." Aí comi,

  
  

### **00:05:42**

  

**Guilherme Malinski:** mano. Aí acho que pegou alguma bactéria ali, mano, no sushi que eu comi, que eu derrubei no chão. E tipo, foi no chão lá da cozinha. Aí falei:"p\*\*\*, mano, certeza que foi ali". Aí, mano, eu falei:"Mano, não mata, não engo". Eu falei a palavra mágica, mas mesmo assim comi lá. Aí, aí que pegou uma bactéria na minha garganta, inflamou, infeccionou tudo,

**Renato Filippelli:** الله

**Guilherme Malinski:** aí que já, já zaralhou tudo já. Mas foi horrível assim, mano. Você é louco.

**Renata Dias Batista:** Sim.

**Guilherme Malinski:** Graças a Deus que eu fui no hospital na sexta lá. Sexta, fui na sexta, não adiantou que eu tomei a medicação lá, o tomei um bezetacio, não melhorou nada. Aí voltei no domingo, não, na segunda eu voltei, acho, na segunda, aí já internou direto, que daí já não tinha tinha como ficar voltando para casa. Mas deu bom, mano. Agora só retomar as coisas aí.

  
  

### **00:06:29**

  

**Guilherme Malinski:** Tudo certo.

**Natan Rodrigues De Oliveira:** Mas agora você já tá 100%,

**Guilherme Malinski:** Tô,

**Natan Rodrigues De Oliveira:** Gu.

**Guilherme Malinski:** tô top. É louco. Na, na quarta eu já tava legal já. Aí quinta-feira deu uma piorada na garganta, mas eu tava tomando remédio. Já melhorou logo em seguida ali. Fiquei 10. Que susto, hein, mano? Nunca mais vou comer um sushi que derrubei, mano. Sério mesmo. Deixa para lá, mano. Que o bagulho é muito cara, dá muita dó, mano. Você tá doido.

**Renata Dias Batista:** Não,

**Natan Rodrigues De Oliveira:** Que doideira.

**Renata Dias Batista:** a culpa é das bactérias que tô cada vez mais forte mesmo,

**Guilherme Malinski:** Nossa, meu,

**Renata Dias Batista:** penso.

**Guilherme Malinski:** que besteirinha,

**Renata Dias Batista:** Co?

**Guilherme Malinski:** sabe? Tipo, desde pequeno se eu derrubava assim, mano, rapidinho pegava. Não, não grudou. É óbvio que você que é mentira, né?

  
  

### **00:07:06**

  

**Guilherme Malinski:** Derrubou, já grudou a bactéria. Ali não tem, não tem 3 segundos, né? Mas, mano, fiquei com a dó, peguei e comi. Para que que eu fui comer aquilo, mano? É louco. Agora mais nada assim, derruba no chão, já joga fora. Já tem como comer.

**Natan Rodrigues De Oliveira:** Tá certo. Tá certo.

**Guilherme Malinski:** Bora então.

**Natan Rodrigues De Oliveira:** Bora.

**Guilherme Malinski:** A dele.

**Natan Rodrigues De Oliveira:** Vou compartilhar aqui.

**Guilherme Malinski:** E que frio,

**Natan Rodrigues De Oliveira:** Olha que f tá,

**Guilherme Malinski:** hein, pô? Tá gelado, hein, mano?

**Natan Rodrigues De Oliveira:** mano.

**Guilherme Malinski:** Você tá doido.

**Natan Rodrigues De Oliveira:** Gelado, gelado.

**Guilherme Malinski:** Aqui em São Roque tá aventando um frio de mano, não dá nem para deixar a janela aberta, senão você pega uma friagem do caramba aqui. Tá muito frio.

**Natan Rodrigues De Oliveira:** Inclusive, a gente teve duas pessoas aqui que foram para São Roque, né,

**Guilherme Malinski:** Ah, é? Vocês foram para cá?

**Natan Rodrigues De Oliveira:** esse fim de semana.

  
  

### **00:07:46**

  

**Guilherme Malinski:** Quem foi?

**Maicon Barbosa Fiuza:** Vai ir na tua terra até ontem, mano.

**Guilherme Malinski:** Ô, da hora, mano. Você passeou ali na estrada do vinho ali.

**Maicon Barbosa Fiuza:** Sim, sim. Inclusive, eu fiquei num lugar, mano, que parece com o seu sobrenome, que é Malinski.

**Guilherme Malinski:** Ah, não é assim.

**Natan Rodrigues De Oliveira:** Ô,

**Maicon Barbosa Fiuza:** Aham.

**Natan Rodrigues De Oliveira:** ô, Gui, ô, Gui,

**Maicon Barbosa Fiuza:** Eu falei:

**Natan Rodrigues De Oliveira:** fala a verdade,

**Maicon Barbosa Fiuza:** "O Gui tá com posses\!

**Natan Rodrigues De Oliveira:** fala a verdade. Fala aí.

**Guilherme Malinski:** É a cidade ali do lado. Malinski que é mesmo. Pior que é mesmo.

**Natan Rodrigues De Oliveira:** Tu trabalha por hobby,

**Guilherme Malinski:** Tem uma cidadezinha ali.

**Natan Rodrigues De Oliveira:** né, ô Gui?

**Guilherme Malinski:** Não, você é louca. Mas tem uma cidadezinha ali. Tem mais que tem Mairin também que é um pouco parecido, né? As duas pertas aqui na hora.

**Renata Dias Batista:** É parte de pai e parte de mãe.

  
  

### **00:08:21**

  

**Renata Dias Batista:** Tô sabendo. Isso mesmo.

**Guilherme Malinski:** Aí misturou os dois, virou meu sobrenome, né? Quem mais que veio? Foi o Mike. Quem mais?

**Erika Miwa Takahama:** Eu, eu,

**Guilherme Malinski:** Ah, você veio para Sun Rock também,

**Erika Miwa Takahama:** mas eu fiz eu fiz bateolta, eu fiz ontem no,

**Guilherme Malinski:** mas você foi aonde? Ali.

**Erika Miwa Takahama:** eu fui na estrada do vinho também. Eu fui numa venícola a uma galiza, uma coisa assim, o nome. Muito bom.

**Guilherme Malinski:** Da hora.

**Erika Miwa Takahama:** Tava vazio,

**Guilherme Malinski:** Nunca ouvi essa.

**Erika Miwa Takahama:** um frio.

**Guilherme Malinski:** Essa aí eu nunca vi não.

**Erika Miwa Takahama:** É, eu também a primeira vez que eu fui lá e aí a gente queria conhecer um lugar novo que a gente não tinha ido, a gente foi lá. Mas é,

**Guilherme Malinski:** Gostou?

**Erika Miwa Takahama:** é mais novo. A vinícula é bom. Yeah. Tava frio do caramba.

**Guilherme Malinski:** Tava muito frio.

  
  

### **00:09:01**

  

**Guilherme Malinski:** Você foi esse final de semana agora?

**Erika Miwa Takahama:** Eu fui ontem.

**Guilherme Malinski:** Ah, ontem. Você é louco.

**Erika Miwa Takahama:** O Michael Michael foi sábado,

**Guilherme Malinski:** Ontem tava muito frio.

**Erika Miwa Takahama:** né? M.

**Maicon Barbosa Fiuza:** Isso.

**Guilherme Malinski:** Nossa,

**Maicon Barbosa Fiuza:** Eu fiquei de eu fui sexta e fiquei até sábado lá,

**Guilherme Malinski:** ontem não dá.

**Maicon Barbosa Fiuza:** até ontem, né? Mas eu fui na vinícula mesmo no sábado.

**Guilherme Malinski:** Sábado não tava tão frio, né? Acho que ontem tava muito frio. Ontem domingo,

**Maicon Barbosa Fiuza:** Ontem tava pior,

**Guilherme Malinski:** cara.

**Maicon Barbosa Fiuza:** mas tava frio sim.

**Guilherme Malinski:** Domingo e tava. Eu tava dentro de casa, então não senti muito não. É da hora, mano. Aqui é muito gostoso para passear assim. Eu não, mano, se eu fui ali três, acho que eu não fui nem cinco vezes, eu acho, ali na estrada do Vinho. Eu moro aqui muito pouco.

**Natan Rodrigues De Oliveira:** Ô, tem que ir tá doido,

  
  

### **00:09:39**

  

**Guilherme Malinski:** Ah, eu já fui ali umas três vezes já, já passei ali, mas é muito pouco,

**Natan Rodrigues De Oliveira:** tô ligado.

**Renato Filippelli:** Mas não vai agora não.

**Guilherme Malinski:** né? Esperar esse frio passar, né?

**Natan Rodrigues De Oliveira:** Ah,

**Guilherme Malinski:** Você é louco.

**Natan Rodrigues De Oliveira:** pelo amor de Jesus.

**Guilherme Malinski:** Não, não tô comendo nem sushi, galera. Tô com medo mesmo. Peguei trauma, cara. Você é louco. Vai que vem no sushi lá a bactéria, p\*\*\*\*.

**Natan Rodrigues De Oliveira:** Boa. Eh, indo aqui para Daily. Então, gente, eh, os meus cards, pô, esses daqui eu falei que eu ia apresentar hoje, né? Eu não consegui revisar eh por conta que consegui nada. E já falando deles, eh, dele, perdão, eh algum time do Thiago Kido, não eu não sei exatamente qual time ele pertence, né? eh, fez uma alteração lá no Benefit Street Form que tá usando uma flag, né? Eles criaram uma nova flag ali apontando pro projeto do Flag Smith. Então, tive que dar Hback no que eu fiz e aí eu tô usando eh via end point mesmo, né?

  
  

### **00:10:34**

  

**Natan Rodrigues De Oliveira:** Então eu precisei da RBAC, implementei de novo rapidinho, tô fazendo os testes novamente, tá? Eh, eu ainda acho que abre o BR no dia de hoje pra produção, beleza? E aí, por conta disso, eu dei uma pausa aqui. Aí eu acho que eu não consigo trazer coisas para pra discussão de hoje. Então, quinta-feira a gente discute esses cards aqui. Beleza? É isso do meu lado, gente. Ma, manda aí, mano.

**Maicon Barbosa Fiuza:** Boa, boa, mano. Aquele invalidation ali, tu pode subir, por favor? Aquele do Pequenas Evoluções. Acabei de mandar pra Donia, mas já tá desde a semana passada.

**Natan Rodrigues De Oliveira:** Fechou.

**Maicon Barbosa Fiuza:** Aí depois de desc da migração, aquele de R to de Proy, o pessoal do banquinho aprovou ali na sexta. Fui subir agora de manhã, eu vi que o rep deles ainda não alterou lá a questão do workfrow, aí tá travado, aí eles estão abrindo o PR lá para se adequar o workfow, né?

  
  

### **00:11:32**

  

**Maicon Barbosa Fiuza:** Aí se mergeando SPR eu já consigo mergear o nosso aqui do nosso lado. Aí dá para mandar pra don aí aquele station validation lá. Eu segui uma recomendação do Nat que eu curti bastante ali. No começo tava meio recioso porque a gente tem um esse evento novo, né, que ele é bem parecido com com o que a gente já atende e informa os status ali, né? Só que esse tem alguns campos que a gente precisaria. neste novo, né? Aí eu tô criando uma versão dele nova com esses campos e a ideia é manter os dois ali, mas esse novo já na nova estrutura ali, né? Pra gente quando for migrar já aproveitar esse cara ali. Aí tô terminando de, acho que o cloud tá terminando já de fazer esse cara. Eu vou mandar paraa review ali novamente. Aí eu já consigo testar esse cara hoje e a gente vai ter terminado aí essa última perninha ali da dessa migração do SNS, do SQS. meu lado é isto.

**Natan Rodrigues De Oliveira:** Beleza, fechou. R, manda aí.

  
  

### **00:12:41**

  

**Renata Dias Batista:** H, no dia que o que o Renato mostrou ali a tela pra gente, a Érica notou ali que tinha umas coisinhas ali quebradas, então eu fui avaliar de novo. Eh, já implementei, tô subindo em stage para poder testar de novo e liberar para para COD review esse aí. E o outro a gente vai ter uma reunião eh amanhã, se não me engano, com a Click para poder ver o que que eles podem fazer, pra gente poder ter a questão da da do link, né, de de assinatura, mas recebendo token. Então, eh, a gente vai desbloquear esse outro card de baixo amanhã, provavelmente.

**Natan Rodrigues De Oliveira:** Fechou, Renato, tem alguma coisa para compartilhar, mano?

**Renato Filippelli:** Pelo que eu lembrei, não.

**Natan Rodrigues De Oliveira:** Beleza, gente, deb. Isso.

**Guilherme Malinski:** Eh,

**Natan Rodrigues De Oliveira:** Mandaí.

**Guilherme Malinski:** eu tô com duas dúvidas. Eh, uma eh, sobre o link lá da Clicks, eu tinha mandado uma mensagem pro Vitinho um tempão atrás, ele não me respondeu. Mandei no dia 28 sobre a gente usar aquela assinatura digital lá manual ao invés de receber o token para enviar. A gente avançou em alguma coisa disso do token.

  
  

### **00:13:58**

  

**Guilherme Malinski:** Como que tá ali? Eu não, não, não peguei.

**Henrique Luiz Sousa:** Boa. Eh, na semana passada eu falei com Vitinho sobre esse tema também e ele pediu para abrir uma tradal junto e é aquela trad que tá rolando ali que eu abri e o pessoal de Ligal não tá tão favorável, pelo que eu tô entendendo, a permitir que a gente deixe de mandar o token para fazer aquela assinatura manuscrita, né? Então, eh, tá. tá meio travado. Eu tô falando com o Maicon aqui também sobre esse tema, ver se ele quer eh se ele vê algum outro caminho ou como que a gente faz para seguir, né? Mas a princípio a gente vai continuar mandando token, sim. E aí só se tiver um revira volta assim, né? Ao meu ver.

**Guilherme Malinski:** E ainda tem aquele problema lá, né, do token, né, dele eh quando é

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** o SMS, ele tá enviando o link do pra assinatura junto com o token ali na frente. Aí quando o cliente chega na experiência lá para poder assinar, ele tem que pedir o reenvio do token para ele conseguir receber o token,

**Henrique Luiz Sousa:** Так.

  
  

### **00:15:08**

  

**Guilherme Malinski:** só o token mesmo na SMS dele, né? É isso.

**Renata Dias Batista:** Era isso. Esse a gente resolveu. Eh, só que aí agora o que fica pendente é o que vocês tinham levantado, né? Se não tivesse o link e tudo mais, como que a pessoa vai vai voltar para para essa experiência? Então, a gente tirou o primeiro link, a gente não tá enviando mais o link, a gente eh envia o token normal, mas e aí se a pessoa não sinal ali naquele momento, a gente continua eh fazendo a o envio, né, de de lembrete só no dia seguinte.

**Guilherme Malinski:** Tá? Eh, outra dúvida, se eu só envio, vamos pensar num cenário que o cliente tá tratando com o consultor direto lá pelo WhatsApp, tá? E aí, provavelmente autoecut lá, o orquestrador, eles vão pedir o link e eles vão fazer a comunicação com o cliente pelo WhatsApp para enviar o link pra assinatura. Teria esse problema ainda do token, tá duplicado lá, tá zoado, né? A gente resolveu tirando o link de assinatura, né? Mas se a gente habilitar vai ter o mesmo problema ainda, né?

**Renata Dias Batista:** Depende de qual esteira que é esse aí que a gente tá fazendo

  
  

### **00:16:19**

  

**Guilherme Malinski:** Autoicot.

**Renata Dias Batista:** isso, só para quem tá na esteira nova.

**Guilherme Malinski:** Isso de auto certo ainda tem um problema do

**Renata Dias Batista:** Isso. Uhum. Então isso,

**Guilherme Malinski:** SMS,

**Renata Dias Batista:** então vai ter nesse caso porque a pessoa não vai ter esse esse SMS para poder enviar.

**Henrique Luiz Sousa:** Tá, mas não,

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** pera aí, pera aí. Eh, a gente consegue gerar esse link pro para retornar de alguma maneira?

**Renata Dias Batista:** Eu acho que tem o link gravado, a gente só não envia, sabe? Tipo direto dá click sign,

**Henrique Luiz Sousa:** Tá. Não,

**Renata Dias Batista:** mas no banco tem.

**Henrique Luiz Sousa:** mas eh a gente consegue disponibilizar de alguma forma via API, via alguma coisa para pro pro para, por exemplo, o hubar via WhatsApp no canal de comunicação. Eu acho que é é nessa linha que o Gui tá perguntando,

**Renata Dias Batista:** Isso tem

**Guilherme Malinski:** tem

**Henrique Luiz Sousa:** né? É, então se a gente se a gente retorna isso aí, quem tá utilizando o componente pode mandar na comunicação, né? Isso é, isso é possível.

**Guilherme Malinski:** Isso é porque ô acho que na esteira antiga lá,

  
  

### **00:17:15**

  

**Renata Dias Batista:** isso sim. M.

**Guilherme Malinski:** aquele pequeno perfil que a gente passou por conta que já faz a mesma coisa, se eu não me engano, ele pega aqui o link pra assinatura e dispara pro cliente lá via WhatsApp, né? E também por outros por outros canais, eu não lembro se era a gente que fazia gestão, mas eu sei que pro WhatsApp a gente fez a gestão lá do lado de alta, então tá beleza. Mas em paralelo eu vou acompanhar, vou retomar a tradana que a gente tinha aberto um e-mail lá com a Kckstein para resolver esse problema, tá? Porque eu não sei se desativar talvez seja a melhor opção também, tá? Porque é o que vocês comentaram, uma vez que o cliente tá na experiência lá eh do site, né, que ele chegou para poder assinar o contrato. ele sai e sei lá, eles não volta para lá, pelo menos tem um lembrete já com mini lembrete,

**Natan Rodrigues De Oliveira:** Yeah.

**Guilherme Malinski:** né, que seria a primeira assinatura mesmo, mas já tá no SMS dele lá, né, para ele clicar, poder entrar, visualizar, a hora que ele chegar na etapa do token, um token chega certinho no SMS para ele sem precisar apertar em reenviar, né?

  
  

### **00:18:14**

  

**Guilherme Malinski:** Mas beleza, eu vou retomar esse tema ali com a Iana.

**Renato Filippelli:** Mas isso acho que é a agenda de amanhã aqui,

**Guilherme Malinski:** Tem uma agenda da manhã já. Deixa eu ver aqui.

**Renato Filippelli:** não é?

**Guilherme Malinski:** Eu não. Ah, essa aqui das 10:30. Beleza, tá bom.

**Renato Filippelli:** Acho que ele já tá

**Guilherme Malinski:** A gente vai falar exclusivamente desse problema com eles ali, né? Ou tem alguma outra coisa?

**Renato Filippelli:** aí.

**Renata Dias Batista:** Não,

**Renato Filippelli:** Não tou no invite.

**Renata Dias Batista:** também é esse mesmo.

**Guilherme Malinski:** É o bug que tá dando no link paraa assinatura VSMS.

**Renata Dias Batista:** É isso. É isso que a gente vai resolver.

**Guilherme Malinski:** Tá beleza? Tem um outro tema rapidão que é o da tag. Eh, eu não sei como que tá. Vou retomar esse tema aí também. Mas que que vai acontecer, né? Autoequity vai, na verdade, Pricing vai começar a mandar um novo campo lá, que é esse campo de tag, que é uma nova taxa que a gente vai cobrar cobrar quando for top.

  
  

### **00:19:16**

  

**Guilherme Malinski:** E a gente precisa passar esse valor adiante,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** né, para pro sistema contábil e lá pro banquinho também. Eu tenho uma hoje, ô Natã, só para eu entender como que funciona ali a esteira de auto, no momento que eles acionam contrax, é a gente que busca o último pricing ID gerado para poder gerar o contrato com aquelas informações de de crédito ali

**Natan Rodrigues De Oliveira:** A gente que usa o último para acendir, não é? Eh, a gente usa o préendir da LAP para buscar o plano de parcelas.

**Guilherme Malinski:** é o próprio orquestrador que salva o esse parcend na lap.

**Natan Rodrigues De Oliveira:** Não sei.

**Renato Filippelli:** é o fluxo da Steer e ele selecionou uma proposta, ela tem uma edi que é pring ed. Então, se o cliente selecionou uma oferta,

**Guilherme Malinski:** Ah,

**Renato Filippelli:** uma parcela tal, vai ter um ID específico.

**Guilherme Malinski:** aí a gente só consulta esse ID aqui em Contrax para poder preencher o

**Renato Filippelli:** É,

**Guilherme Malinski:** contrato.

**Renato Filippelli:** explicar na LAP. E aí a gente pega esse ID e consulta Price para montar toda a estrutura da do contrato.

  
  

### **00:20:18**

  

**Guilherme Malinski:** Tá top. Beleza. Tá.

**Renato Filippelli:** Eu lembro de ter falado desse tema,

**Guilherme Malinski:** Tá bom.

**Renato Filippelli:** mas eu não lembro que fim deu aí. Mas enfim, é um novo campo, possivelmente falando, não a gente, mas vai ter que alterar o contrato, alterar o template para mostrar essa informação.

**Guilherme Malinski:** Boa. O template.

**Renato Filippelli:** E aí da casa do banquinho, desculpa aí eu não de fato não não tenho certeza se é um campo novo lá do lado deles também.

**Guilherme Malinski:** Boa. Eh, esse daí, pelo que o Felipe Zonato comentou, vai ter que ter alguma alteração no sistema contábel. Eu nem sei o que é isso. Então eu vou precisar chamar a Miriam e a E lá que ficou aqui para mim chamá-los para ver que que

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** vai precisar fazer. Mas é isso aí que você comentou, vai ter que mexer nesse negócio aí lá no banquinho. Mas o template já tá alterado. A regra de negócio se vai ser tag ou TC, pelo que eu vi, tá do lado de pricing, mandar a informação correta já para alto, né, dependendo do produto.

  
  

### **00:21:17**

  

**Guilherme Malinski:** E aí a nossa função é só passar informação pra frente mesmo. Então não vai ter nenhuma regra de negócio também em relação a esses dois aí na hora da gente preencher a variável no contrato, né? Ou é um ou é outro que já vai tá vindo preenchido em pricing lá, né? Certinho? não vai ter impacto pra gente, vai ser só esse sistema contábil aí mesmo. Mas beleza, só para tirar essa dúvida aí,

**Renato Filippelli:** É assim, dependendo do que o sistema contável precise, talvez a gente precise enriquecer as informações para chegar lá. Aí pode ter alteração no banquinho, por exemplo.

**Guilherme Malinski:** tá? Beleza. Eu vou abrir essa trad hoje aqui, daí eu vou vou compartilhando com vocês daí se precisar de alguma ajuda. Fechou? É isso. Só tudo isso. E home eu vou retomar também, tá? Eu preciso ver ali até onde a gente foi ali para começar a retomar também. Belê, fechou. Então galera,

**Natan Rodrigues De Oliveira:** Valeu,

**Guilherme Malinski:** bom almoço aí.

**Natan Rodrigues De Oliveira:** gente.

**Guilherme Malinski:** Estamos junto.

**Natan Rodrigues De Oliveira:** Vamos.

**Guilherme Malinski:** Boa semanal.

**Natan Rodrigues De Oliveira:** Falou.

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** Yeah.

**Erika Miwa Takahama:** Valeu,

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** What?

**Erika Miwa Takahama:** pessoal.

**Maicon Barbosa Fiuza:** Leo.

**Renata Dias Batista:** mais

  
  

### **A transcrição foi encerrada após 00:22:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
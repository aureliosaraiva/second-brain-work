# **ð Observações**  

 jul. 29, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MjlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?usp=drive_web&tab=t.rp7di8z7u9fa) 

  
  

### **Resumo**

Avanços na integração do projeto, alinhamento técnico para a versão 3 e resolução de pendências de desenvolvimento.  
  
**Integração Contínua e Versionamento**  
A Integração Contínua está concluída para o prazo de 1 de setembro. Decidiu-se suspender o reprocessamento da Fila de Mensagens Mortas durante a ativação da versão 3.  
  
**Desbloqueio de Acesso Desenvolvimento**  
O acesso ao FlagSmith segue pendente, porém, novas opções de cadastro permitem testes paralelos. O fluxo de desenvolvimento continua com suporte das equipes envolvidas.  
  
**Suporte e Migração Consignado**  
Análises sobre a migração da Sociedade de Crédito Direto foram iniciadas com suporte técnico especializado. As equipes garantem a continuidade do fluxo de assinatura em ambiente de homologação.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Enviar detalhes de acesso: Fornecer as informacoes do chamado para o Renato viabilizar a criacao do ticket de acesso ao Flagsmith.
  - \[Renato Filippelli\] Cadastrar tarefa: Cadastrar o ticket de acesso ao Flagsmith para o Natan.
  - \[Guilherme Malinski\] Compartilhar epico: Enviar o documento de produto atualizado para o Maicon.

  
  

### **Detalhes**

  - **Atualização sobre o álbum da Copa do Mundo**: Henrique Luiz Sousa informou que a Panini liberou o lote de atualização e o de figurinhas faltantes, e confirmou que já realizou a compra para completar o álbum do seu filho, que precisava de 25 figurinhas ([00:01:21](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.d5262uec9b4t)). Guilherme Malinski comentou sobre a experiência da Copa de 2022, destacando que, diferentemente de anos anteriores, acompanhou todas as partidas e observou uma mudança no estilo de jogo das seleções, que passaram a adotar uma postura de maior pressão defensiva logo no início dos jogos ([00:03:36](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.6qf3n8zc4tnl)).
  - **Integração Contínua e status de Renata**: Maicon Barbosa Fiuza relatou que a Integração Contínua (CI) do projeto Conts já foi mesclada e está adequada para atender ao prazo de 1º de setembro ([00:04:25](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.465hlf91mzt1)). Natan Rodrigues De Oliveira informou que Renata não pôde participar da reunião devido a problemas de energia em sua residência, mas ressaltou que ela continua realizando as validações em ambiente de \*stage\* utilizando o fluxo B do Autocut e \*lead form\* ([00:06:03](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.pxl8039sloof)).
  - **Ajustes no Consignado e investigação da versão 3**: Natan Rodrigues De Oliveira está trabalhando em ajustes para garantir que o Consignado seja incluído na ativação da versão 3 (V3) ([00:06:03](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.pxl8039sloof)). Maicon Barbosa Fiuza reportou que, ao ativar a V3, foram encontradas mensagens acumuladas na Fila de Mensagens Mortas (DLQ), embora um contrato tenha sido processado com sucesso ([00:07:04](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.k8ows3x6tsm2)). Natan Rodrigues De Oliveira recomendou não realizar um \*redrive\* imediato na DLQ, pois o circuito está aberto, e sugeriu que os erros podem estar relacionados a problemas anteriores no \*front\* ou de componentes, e não necessariamente à V3 ou à mensagem de notificação da CCKSign ([00:08:15](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.nl2vmgpwir71)).
  - **Bloqueios de acesso e desenvolvimento**: Natan Rodrigues De Oliveira indicou que precisa de acesso ao FlagSmith para habilitar \*flags\* e prosseguir com o desenvolvimento, mas o chamado aberto não possui prazo definido ([00:09:18](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.r0i64rsixwwn)). Renato Filippelli ofereceu-se para cadastrar o card necessário para evitar bloqueios no desenvolvimento, permitindo que os testes ocorram em paralelo ([00:10:21](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.bqennng24fe1)).
  - **Migração e suporte da equipe para o Consignado**: Maicon Barbosa Fiuza iniciou a análise da migração da Sociedade de Crédito Direto (SCD), com o apoio de Guilherme Malinski na geração de \*tokens\*. Natan Rodrigues De Oliveira confirmou que está em contato com o desenvolvedor Rodrigo para obter apoio no Consignado ([00:11:09](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.pjx5928ay4gs)). Guilherme Malinski reforçou que a equipe de Malu está alinhada e dará suporte ao fluxo de assinatura em tela para o Consignado, garantindo o acompanhamento em \*stage\* e em produção ([00:12:00](https://docs.google.com/document/d/1sr4_apPfLUhvj07F6WAn3K1mPV2hi0WzPEaZIQnux28/edit?ouid=108913238464406425154#heading=h.rznj193axtr4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=CEsz7PTBWbzi-AeDV25HDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 29, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:22**

  

**Natan Rodrigues De Oliveira:** E aí?

**Maicon Barbosa Fiuza:** E aí estamos

**Natan Rodrigues De Oliveira:** Tá bem? Tudo

**Maicon Barbosa Fiuza:** tudo certinho,

**Natan Rodrigues De Oliveira:** certinho?

**Maicon Barbosa Fiuza:** viu?

**Guilherme Malinski:** E aí, galera?

**Maicon Barbosa Fiuza:** E

**Natan Rodrigues De Oliveira:** E aí, Gui?

**Guilherme Malinski:** Tá de boa ou

**Maicon Barbosa Fiuza:** aí?

**Natan Rodrigues De Oliveira:** De boa,

**Guilherme Malinski:** não?

**Natan Rodrigues De Oliveira:** mano.

**Maicon Barbosa Fiuza:** Hum. Não, Renato, não tiver falando,

**Renato Filippelli:** Não tô

**Maicon Barbosa Fiuza:** não.

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** não.

**Natan Rodrigues De Oliveira:** filho da

**Maicon Barbosa Fiuza:** p\*\*\*\*,

**Natan Rodrigues De Oliveira:** mãe.

**Maicon Barbosa Fiuza:** cai.

**Renato Filippelli:** Bom dia.

**Natan Rodrigues De Oliveira:** Bom

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** dia.

**Renato Filippelli:** Desculpa a piada logo cedo.

**Natan Rodrigues De Oliveira:** Lembrei do Defante na Casa TV na última

**Renato Filippelli:** Nossa, engraçado.

**Natan Rodrigues De Oliveira:** Copa.

**Renato Filippelli:** Não ouço, Defante. Não ouço. Eu não vou repetir o que ele falou, né?

  
  

### **00:01:21**

  

**Renato Filippelli:** tá gravando

**Natan Rodrigues De Oliveira:** É, vou ficar de

**Renato Filippelli:** aqui.

**Natan Rodrigues De Oliveira:** boa.

**Guilherme Malinski:** Pior que ele é uma p\*\*\* contratação, né, dos cara lá, né? O cara é da hora, mano. É engraçado de assistir.

**Renato Filippelli:** É espontâneo,

**Natan Rodrigues De Oliveira:** É

**Guilherme Malinski:** Ah, muito

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** demais.

**Guilherme Malinski:** louco.

**Erika Miwa Takahama:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom dia,

**Guilherme Malinski:** Bom

**Maicon Barbosa Fiuza:** Bom dia,

**Henrique Luiz Sousa:** Hum. Bom dia,

**Natan Rodrigues De Oliveira:** Ja.

**Maicon Barbosa Fiuza:** Ja.

**Guilherme Malinski:** dia,

**Henrique Luiz Sousa:** Yeah. Alguém aqui?

**Guilherme Malinski:** Você

**Henrique Luiz Sousa:** colecionou figurinhas da Copa. Não, então tá bom.

**Guilherme Malinski:** quer trocar? Tem para

**Henrique Luiz Sousa:** Não, não. Ia só avisar que a Panini liberou a o lote lá de atualização

**Guilherme Malinski:** trocar.

**Henrique Luiz Sousa:** e de figurinhas faltantes também. Então, eu já fiz a minha compra, faltava 25 para eu para eu para fechar o meu álbum.

  
  

### **00:02:53**

  

**Henrique Luiz Sousa:** O meu não,

**Guilherme Malinski:** Eu

**Henrique Luiz Sousa:** do meu filho, né?

**Natan Rodrigues De Oliveira:** Aham. Você fala que é do seu filho, mas a gente sabe. Henrique, a gente sabe a verdade.

**Henrique Luiz Sousa:** do meu filho.

**Natan Rodrigues De Oliveira:** Ne.

**Guilherme Malinski:** acho que eu não fechei uma alma da Copa, cara. Eu acho, eu comprei uma vez, minha mãe comprou para mim uma vez só, foi em 2014,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** acho, faz muito tempo. Nem lembro quando que saiu os álbums lá. E aí ela comprou,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** mas não não montei nada não. Eu lembro, comprei uma outra figurinha e já sumiu isso aí também.

**Henrique Luiz Sousa:** é, cara,

**Guilherme Malinski:** Você monta toda vez que tem Ah,

**Henrique Luiz Sousa:** esse é o primeiro,

**Guilherme Malinski:** é o primeiro. Ah,

**Henrique Luiz Sousa:** não é? primeiro que a gente vai completar na na de 2022,

**Guilherme Malinski:** legal.

**Henrique Luiz Sousa:** quando o Brasil foi eliminado, meu filho desanimou, aí eu falei: "Ah, beleza, não vou gastar mais com isso não".

  
  

### **00:03:36**

  

**Henrique Luiz Sousa:** E aí esse álbum agora que que a gente tá tava focado em completar, né? Então, como faltava poucas, eu já fiz o pedido da das que faltam.

**Guilherme Malinski:** Mas essa copa foi muito louca, né, mano? Tipo, eu achei muito legal assim, todos os jogos foram muito bons, assim, foi muito, muito legal. Foi bem diferente dos outros anos. Outros anos eu só assisti o do Brasil.

**Henrique Luiz Sousa:** Oi.

**Guilherme Malinski:** Esse aqui assisti todos os jogos da hora que teve lá, meu. Nossa,

**Henrique Luiz Sousa:** Ah, legal,

**Guilherme Malinski:** foi muito Ah,

**Henrique Luiz Sousa:** cara. Mas o futebol mudou bastante, né? Essa eu não estava acostumado.

**Guilherme Malinski:** mudou.

**Henrique Luiz Sousa:** Eu não não acompanho muito não, né? Eu acompanho mais em copas, mas eu não tava acostumado com esse sistema que eles faz que eles fazem, que começa o jogo já vai fazendo pressão no campo de defesa do outro time e tal. Achei bem diferente

**Guilherme Malinski:** Tanto que no jogo do Brasil saiu um gol em sei lá 5 minutos que foi anulado lá,

**Henrique Luiz Sousa:** aí.

**Guilherme Malinski:** né?

  
  

### **00:04:25**

  

**Guilherme Malinski:** Os caras já começou arregaçando já o jogo, né? na contra no da hora,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** meu.

**Henrique Luiz Sousa:** pois é,

**Guilherme Malinski:** Mudou muito,

**Henrique Luiz Sousa:** da hora. E vocês viram que tem uma baixa assinada da Argentina querendo anular a,

**Guilherme Malinski:** meu.

**Henrique Luiz Sousa:** não sei se é a final, se é a Copa,

**Renato Filippelli:** Нет.

**Henrique Luiz Sousa:** reclamando que foi roubada.

**Guilherme Malinski:** Roubaram o jogo todos os jogos pros caras. Os cara tá reclamando do da final, pô. Os caras estão de brincadeira, né? Pior que eu não vi isso aí não,

**Henrique Luiz Sousa:** Pois é,

**Guilherme Malinski:** mano.

**Henrique Luiz Sousa:** da última vez que eu vi tinha 67.000 1 assinaturas

**Guilherme Malinski:** Ô louco,

**Henrique Luiz Sousa:** reclamando.

**Guilherme Malinski:** tá louco, mano.

**Henrique Luiz Sousa:** Vamos começar dele, galera.

**Maicon Barbosa Fiuza:** Boa. Deixa eu avançar aqui pra gente hoje. Começar aqui no pequenas evoluções. Ontem à tarde subiu ali a parte da CI do Conts já tá mergeada e já tá com adequação ali, né?

  
  

### **00:06:03**

  

**Maicon Barbosa Fiuza:** Que eu acho que é até dia primeiro tem que se adequar. Aí já tá adequado.

**Renato Filippelli:** primeiro de setembro,

**Maicon Barbosa Fiuza:** Aí tem é de setembro.

**Renato Filippelli:** né?

**Maicon Barbosa Fiuza:** Put, se eu vi que já era próximo mês já, mas é bom que tá pronto. Então tá aí já.

**Renato Filippelli:** M.

**Maicon Barbosa Fiuza:** Aí tem uma carreira acho que tá tá em review.

**Natan Rodrigues De Oliveira:** Ah, gente, só um ponto aqui. A Renata pediu para avisar que ela tá com problema de energia lá na casa dela. Parece que tá tendo uma obra, tal, o pessoal teve que desligar e aí ela não vai conseguir participar aqui, tá? Aí ela comentou que tá fazendo as validações em stages via fluxo B ali do Autocut, que é usando o lead form, tá?

**Maicon Barbosa Fiuza:** Boa. Filma contigo aqui em duim,

**Natan Rodrigues De Oliveira:** Tá, isso daí é um ajuste que eu vou subir para consignado pra gente poder,

**Maicon Barbosa Fiuza:** mano.

**Natan Rodrigues De Oliveira:** quando a gente for ligar a V3, eh, todos os contratos passam por ele, né?

  
  

### **00:07:04**

  

**Natan Rodrigues De Oliveira:** Consignado tava fora. Aí eu tô só fazendo esse ajuste para considerar isso. R já tá aberto ali, eu só vou dar uma revisada e eu mando para vocês, tá?

**Maicon Barbosa Fiuza:** Boa, boa. Cancel. E a gente foi ligar esse cara da cin automática agora de manhã. Aí para esse cara funcionar tem que estar na V3, né? Só que a gente ligou a V3 ali, aí tava com algumas mensagens da DLQ, tava acumulando. Eu tô dando uma investigada aqui, mas eu vi que dos contratos, né? Só um passou pela V3 nesse tempo que a gente ligou e ele tá até ativo já. Ele passou normal e a Del que já tinha algumas mensagens, né? Aí eu tô dando um head drive dela aqui e era sempre a mensagem Notify. Aí eu tava bizoiando aqui no Slack, eu vi que tinha alguns chamados pessoais tinha tinha aberto ali nos últimos dias falando de alguns algumas pessoas que não tinham recebido, né, o contrato para assinatura, né, que é bem nesse notify da CCKSign ali. Aí eu acho que pode ser também por causa da DLQ estava com essas mensagens ali.

  
  

### **00:08:15**

  

**Natan Rodrigues De Oliveira:** Ô, beleza. Ô mano, não faz o redrive não de uma vez, porque a gente tá com circuito aberto ali, tá? E aí tá dando esses erros por conta disso também.

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** É, eu também tô analisando aqui do meu lado e não sei se tem a ver com a V3, tá? Eu ainda não entendi. Eu consegui pegar um erro um pouco mais específico, eu vou analisar com mais calma, eh, e aí talvez subi um fix para isso, tal, mas eu vi que realmente tava concentrado em consignado. Eu vi que, na verdade, mais de um contrato de alto passou. Eu contei uns quatro ao todo ali e os quatro que passaram pela V3 tão assinados,

**Maicon Barbosa Fiuza:** О.

**Natan Rodrigues De Oliveira:** tudo certinho, estão ativos. Os consignados que passaram nesse tempo também ou estão a signature ou já estão ativos também. Então, eu tô só tentando entend entender para ver se não foi alguma coisa que ficou na DLQ, mas que deu certo lá na CXIn, tá? Esses chamados que você comentou, realmente a gente tem um histórico, né? Um problema aí desde a semana passada que o pessoal de componentes avisou, mas isso tinha a ver não com eh o notify em si, mas com o front.

  
  

### **00:09:18**

  

**Natan Rodrigues De Oliveira:** Parece que os clientes não estavam conseguindo solicitar assinatura direito, tá? Daí a gente pode também ver por esse lado também se não é se não é isso, né? não é resquício desse problema da semana passada de eh de qualquer forma. Eu peguei ali um erro específico, eu vou analisar aqui com mais calma também,

**Maicon Barbosa Fiuza:** Não, boa, mano.

**Natan Rodrigues De Oliveira:** beleza?

**Maicon Barbosa Fiuza:** Ah, deixa eu ver. Esse aqui é o da reda.

**Natan Rodrigues De Oliveira:** Ela falou que tá testando, né? Validando em

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** stage,

**Maicon Barbosa Fiuza:** Tem esse contigo aqui, mano. Tem bastante coisa

**Natan Rodrigues De Oliveira:** tá? Eh, eu coloquei, eu coloquei esses cards para desenvolver. Eh, mas para continuar eu preciso do meu acesso ali no flag smit e para eu poder habilitar flag e ver se tá tudo certinho, né? Acho que não dá pra gente subir sem isso. E aí, enquanto isso, como eu tô dependendo da V3, aí eu tô olhando com mais calma aqui pra V3, pra gente habilitar tanto a V3 em produção para todos os contratos, mas também para conseguir nado, tá?

  
  

### **00:10:21**

  

**Natan Rodrigues De Oliveira:** senão eu não consigo subir esse cara para conseguir nada.

**Maicon Barbosa Fiuza:** Oh.

**Natan Rodrigues De Oliveira:** Aí eh, o o meu chamado que eu abri ontem caiu ali pro pessoal, mas tá sem do date, tá sem prazo de entrega. Aí eu já pressionei aqui no privado para ver se eles têm alguma estimativa. Se eles me derem uma estimativa longa assim, eu peço para pro Renato ele criar, tal, só pra gente ir adiantando. Mas enquanto isso, eu tô focando mesmo ali na V3, tá? Para habilitar.

**Renato Filippelli:** É, não deveria ser bloco não, tá Natã? Então se você quiser me mandar para eu criar já, mas você me manda, tá?

**Natan Rodrigues De Oliveira:** Não,

**Renato Filippelli:** Acho que não não é por conta de que você não tem acesso,

**Natan Rodrigues De Oliveira:** beleza.

**Renato Filippelli:** que a gente não consegue

**Natan Rodrigues De Oliveira:** Ah, não.

**Renato Filippelli:** cadastrar.

**Natan Rodrigues De Oliveira:** Eh, e eu eh comentei de bloque por conta da V3. Aí como, né, como a gente tá com bastante card destacado aqui,

**Renato Filippelli:** Угуm.

**Natan Rodrigues De Oliveira:** eu tô olhando para eles.

  
  

### **00:11:09**

  

**Natan Rodrigues De Oliveira:** Mas beleza, eu posso passar para você, você cria e aí eu consigo fazer os testes ali, consigo fazer as coisas em paralelo. Fechou?

**Maicon Barbosa Fiuza:** Boa.

**Renato Filippelli:** Вот

**Maicon Barbosa Fiuza:** Acho que ainda não tem a iniciativa aqui, mas eu comecei agora de manhã a dar uma olhada na parte da migração, né, da a gente para, acredita, sair da scd, né?

**Guilherme Malinski:** Ah, ô Maon,

**Maicon Barbosa Fiuza:** Aí suave,

**Guilherme Malinski:** acabou meu token ontem. Tô girando ela agora aqui para você, tá? de novo.

**Maicon Barbosa Fiuza:** mano.

**Guilherme Malinski:** Eu tenho que tirar na skill de produto aqui. Aí eu já te mando aí já o epico

**Maicon Barbosa Fiuza:** Boa aí de quadro.

**Guilherme Malinski:** dela.

**Maicon Barbosa Fiuza:** É isto. Alguém tem algum ponto recado?

**Guilherme Malinski:** Acho que nenhum aí. Ô, Natã,

**Henrique Luiz Sousa:** não.

**Guilherme Malinski:** acho que E se você tiver precisando de alguém para te apoiar e conseguir nada, você me dá um toque, tá? Que a Malu ficou de me passar que ela não me respondeu ainda.

  
  

### **00:12:00**

  

**Natan Rodrigues De Oliveira:** Não,

**Guilherme Malinski:** Quem que vai poder apoiar a gente ali em alguma coisa para poder mexer em assinatura, tá? De assinatura em tela em conseguir nada lá. Se tiver precisando de algum apoio de alguém lá, você dá um toque.

**Natan Rodrigues De Oliveira:** de boa. Eu já falei com a Malu ali também. Eu tô pegando,

**Guilherme Malinski:** Ah, boa.

**Natan Rodrigues De Oliveira:** eu tô pegando o Dev do o Dev Rodrigo, tá oão de férias ali,

**Guilherme Malinski:** Ah, então fechou.

**Natan Rodrigues De Oliveira:** mas tô conversando com ele sem blocos.

**Guilherme Malinski:** Tá beleza. Top.

**Henrique Luiz Sousa:** Ô, Gui, eh, acho que isso já tá alinhado, né? Mas vale só a gente manter a atenção. Vai ser importante a gente ter o apoio deles, principalmente para validar em stage tudo que a gente tá entregando e no acompanhamento em produção também. Na hora que a gente for fazer o rollout,

**Guilherme Malinski:** Não, perfeito. Até falei com ela ontem, ela falou que para eles lá, eles estão estão super de acordo, tá, para apoiar a gente em todo o fluxo lá, porque vai trazer um baita de um ganho lá essa assinatura em tela, né? Então a Malu tem esperado por um bom tempo já e eles vão apoiar a gente em tudo, tá? Então vai ser, acho que vai ser bem tranquilo lá deles apoiarem a gente, tá bom? Tava conversado já. Top.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Fechou então galera.

**Natan Rodrigues De Oliveira:** Fechou. Bom almoço para vocês,

**Renato Filippelli:** Valeu,

**Natan Rodrigues De Oliveira:** gente.

**Erika Miwa Takahama:** Valeu,

**Natan Rodrigues De Oliveira:** Falou.

**Maicon Barbosa Fiuza:** Valeu,

**Henrique Luiz Sousa:** Olha gente,

**Erika Miwa Takahama:** pessoal.

**Maicon Barbosa Fiuza:** gente.

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** Что?

**Henrique Luiz Sousa:** bom almoço.

  
  

### **A transcrição foi encerrada após 00:13:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
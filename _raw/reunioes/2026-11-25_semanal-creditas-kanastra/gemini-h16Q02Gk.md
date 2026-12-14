# **ð Observações**  

 nov. 25, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <joana.dias@kanastra.com.br> <adriano.birnfeld@kanastra.com.br> <pedro.nogueira@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjExMjVUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?usp=drive_web&tab=t.osltnvuzdy7u) 

  
  

### **Resumo**

Revisão de falhas em webhooks e sessões pendentes e títulos banguelas via CERC.  
  
**Falhas em webhooks operacionais**  
Webhooks de operações apresentam falhas e travamentos em status intermediários, afetando movimentações diárias. Problemas decorrem de erros internos no limitador e questões de negócio bancárias.  
  
**Sessões e limites de comunicação**  
O limitador de requisições gerou falhas de reprocessamento normalizadas em novembro. Várias sessões de venda aguardam baixa, impactando a mudança de credor e repasses de boletos.  
  
**Autonomia em títulos banguelas**  
Melhorias criaram coluna no estoque para filtragem e autonomia para marcação via planilha. A desmarcação falhou pelo identificador externo, exigindo solução de curto prazo e correções manuais.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Diretriz para ajuste de desmarcação de banguelas** O grupo deliberou sobre a alteração sistêmica para a desmarcação de títulos sem perda de histórico, com alinhamento final pendente de validação com a equipe técnica no mesmo dia.

  

## **Alinhada**

  - **Adoção de fluxo autônomo para marcação de banguelas** A equipe alinhou a adoção de um novo fluxo no hub para que a Creditas realize a marcação de títulos banguela de forma autônoma via upload de planilha após a realização de testes.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Resolver Web Hooks: Investigar falhas nos web hooks e assegurar a remoção de limitações técnicas para processamento automático. Documentar cenários técnicos específicos de falhas para o time de TI avaliar.
  - \[Guilherme Moreira, Elisa Basbaum De Souza Vieira\] Reportar Sessões: Enviar exemplos de sessões com falhas de conclusão via thread no canal. Concentrar dúvidas técnicas sobre web hooks nesta mesma thread de comunicação.
  - \[Rafael Macedo\] Testar Marcação Banguelas: Testar o novo fluxo de marcação de banguelas através do carregamento de planilha no hub. Analisar se a funcionalidade permite autonomia operacional e relatar resultados.
  - \[Thiago Caetano\] Ajustar Desmarcação: Discutir com a equipe de desenvolvimento a solução para desmarcação de títulos sem perda de histórico. Definir o plano de ação para viabilizar a desmarcação imediata.
  - \[Thiago Caetano\] Fornecer Backup: Verificar os dados de backup pendentes e concluir a entrega para a equipe.

  
  

### **Detalhes**

**Falhas e Atrasos em Webhooks de Operações**: Ingrid Rodrigues apontou que webhooks de operações estão falhando e travando em status intermediários, como processando ou processando estoque, sem receber notificações de definição ou sucesso, totalizando cerca de 19 movimentações diárias afetadas ([00:00:04](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.gc0matwx7ey7)). Thiago Caetano verificou com a equipe técnica e respondeu que parte dos problemas decorre de erros internos no limitador, além de ressaltar que a aquisição de estoque pode ocorrer no dia seguinte dependendo de questões de negócio e finalizações bancárias na CERC ([00:03:12](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.1rfrckszdjwg)). Ingrid Rodrigues questionou a necessidade de ações manuais para o reenvio e a recomendação de usar a data de atualização para ordenar os eventos, visto que a ordem de chegada não é garantida pelo sistema parceiro ([00:04:40](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.lu7eojr0s6lu)) ([00:07:12](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.yp5t72uch88n)).

-----

**Limites de Comunicação e Análise de Sessões Pendentes**: A discussão abordou o limitador de requisições por destino, onde todos os webhooks compartilham a mesma cota, gerando falhas de reprocessamento no final de outubro que foram normalizadas após a virada para novembro ([00:07:12](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.yp5t72uch88n)). Guilherme Moreira levantou que há 14 sessões de venda feitas entre os dias 18 e o dia anterior que ainda aguardam baixa, e pedro nogueira explicou que uma das sessões (67460) envolve uma questão com a bbank na qual o termo não subiu na IDT, exigindo cancelamento e discussões sobre o valor ([00:08:16](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.fqky0jifjrsb)). Elisa Basbaum De Souza Vieira destacou que a ausência desses retornos impacta a mudança de credor e pode gerar repasses incorretos de boletos para fundos errados ([00:14:44](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.a3lwtj4ans86)).

-----

**Autonomia na Marcação e Desmarcação de Títulos Banguelas**: Thiago Caetano apresentou melhorias no processo de títulos banguelas, destacando a criação de uma coluna binária no estoque para filtragem e a autonomia concedida para realizar a marcação por meio do upload de uma planilha no formato W no hub ([00:15:56](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.a0slk83vw7mp)). Em contrapartida, a desmarcação por um fluxo específico de substituição falhou porque o identificador externo do título permanece o mesmo, o que gerou um impasse no histórico do fundo ([00:17:14](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.41p5eemnu0gk)). Rafael Macedo e Thiago Caetano alinharam que a prioridade é encontrar uma solução de curto prazo para desmarcar o que for necessário, mesmo que seja por meio de correções manuais no sistema, com testes de marcação previstos para sexta-feira para evitar virar o mês sem a resolução ([00:18:34](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.m2m0bxs436cm)).

-----

**Atualizações no Cockpit e Pendência de Backup**: Rafael Macedo agradeceu a inclusão da auto 10 e auto 11 no cockpit na CERC, o que permitiu o consumo de dados. Por fim, Rafael Macedo cobrou o andamento da verificação dos dados de backup, e Thiago Caetano comprometeu-se a avançar com essa checagem no mesmo dia para evitar questionamentos na reunião de sexta-feira com Net e Érica ([00:20:40](https://docs.google.com/document/d/13gLUAR2UA0arWMme3BboBOVfAldM_UDwtHYh16Q02Gk/edit?ouid=108913238464406425154#heading=h.fzo4d8xw51v2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=BIlx5iEZNIi-pxbtRXndDxISOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 25, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:04**

  

**Rafael Macedo:** Acho que não vou entrar não, viu? Já é.

**Ingrid Rodrigues:** Será?

**Rafael Macedo:** Vamos ver. E aí, já tá se acostumando mais com Creditas?

**Ingrid Rodrigues:** Ah, eu acho que um pouco mais assim, pelo menos com os principais termos.

**Guilherme Moreira:** Aí pessoal, vocês de novo. Ah, pera, deixa eu ligar luz.

**Rafael Macedo:** Ah, é da outra.

**Guilherme Moreira:** Calor aqui.

**Rafael Macedo:** Alô, Gu.

**Guilherme Moreira:** M.

**Thiago Caetano:** Bom dia. Beleza,

**Ingrid Rodrigues:** Beleza. Vai entrar mais alguém aí?

**Thiago Caetano:** Pedro vai entrar.

**pedro nogueira:** E pessoal,

**Rafael Macedo:** E aí, Pedrão? Boa em paz também.

**pedro nogueira:** de boa vocês. Caraca, Rafa, você de regata. Eu aqui com frio, hein? Que loucura.

**Rafael Macedo:** Com frio, cara, não é possível. Ah, tá no escritório,

**pedro nogueira:** Te juro.

**Rafael Macedo:** né?

**pedro nogueira:** É,

**Rafael Macedo:** Ah, cara. Mas aqui em São Paulo o negócio tá triste, viu? O negócio tá triste.

**Thiago Caetano:** est

**Ingrid Rodrigues:** Podemos começar, pessoal?

**Rafael Macedo:** Temos

**Ingrid Rodrigues:** Boa. Ah, acho que do lado aqui de credito a gente tem um ponto principal que é aquela questão dos web hooks.

  
  

### **00:02:06**

  

**Ingrid Rodrigues:** Então, a Elisa fez um post ali no canal mapeando certinho, mas trazendo por cima aqui. A gente tem a questão de web hooks que não chegam, então operações que elas travam em status intermediários como processando, processando estoque. e a gente nunca recebe o de set ou de successo. E também temos alguns problemas relacionados ali. Basicamente por dia, a gente tava mapeando, tem mais ou menos 19 eh movimentações que não estão chegando pra gente. Então, basicamente é isso.

**Rafael Macedo:** Так.

**Ingrid Rodrigues:** E aí eu precisava ouvir de vocês qual que é o plano de ação, como é que a gente resolve isso,

**Thiago Caetano:** O,

**Ingrid Rodrigues:** qual que é o prazo pra gente ter isso funcionando.

**Thiago Caetano:** Ingrid. Eh, eu vi com os meninos Ô, Ingrid.

**Ingrid Rodrigues:** Hum.

**Thiago Caetano:** Eh, eu vi que os meninos não tinham respondido lá ontem ainda. E ontem à noite eu liguei para eles, expliquei os pontos de vocês e eles responderam. Eu esqueci de mandar lá na tia. Eu acabei de enviar a resposta deles.

  
  

### **00:03:12**

  

**Thiago Caetano:** Eh, dá dá uma olhadinha, vê se comporta as perguntas de vocês,

**Ingrid Rodrigues:** Да,

**Thiago Caetano:** porque eu confesso que eu tô um pouco por fora aqui também.

**Ingrid Rodrigues:** ми да.

**Thiago Caetano:** Então vou ler junto aqui. Vamos gastar um minutinho aqui rapidinho.

**Ingrid Rodrigues:** Ele foi enviado. Point respondeu 200. Tá, liberação terminou, etapa de estoque concluiu e aí teve uma ação manual de vocês. OK. Parcelas estavam em set. Nósemos uma delão de ponta a ponta. Essa parte que você comentou aqui do limitador Barrom do Abru às 4:45. Isso foi uma coisa que foi resolvida ou foi feita uma ação manual para funcionar só para aquele caso?

**Thiago Caetano:** No ponto um ainda, o último parágrafo. Ponto um.

**Ingrid Rodrigues:** Hum. É no último parágrafo do ponto um.

**Thiago Caetano:** Não, não fui eu que não tem mensagem, tá? Eu tô lendo junto aqui com você, mas pelo que eu entendi,

**Ingrid Rodrigues:** Tá bom.

**Thiago Caetano:** foi erro mesmo nosso. E aí você vê aí que ele fala, ó, após reenvio manual, a gente recebeu resposta do fato aqui foi erro nosso.

  
  

### **00:04:40**

  

**Ingrid Rodrigues:** É, eu acho que a grande questão aqui é, a gente precisava receber esses web hooks sem essa ação manual de vocês, porque querendo ou não, isso gera um trabalho de operação do nosso lado. Então, a gente precisaria da garantia de que vocês pararam de limitar esse web hook, não sei bem qual que é o processo aí do do lado de vocês, pra gente conseguir receber os status todos certos. Não sei se você quer chamar o seu time de tec aí para garantir isso, alguma coisa assim.

**Thiago Caetano:** Não, eu tô anotando aqui. falou aqui.

**Guilherme Moreira:** Uhum. Quero acrescentar também é até pergunta aí sobre eles retornarem no dia seguinte, né? E não no mesmo dia que teve operação.

**Thiago Caetano:** Ô,

**Guilherme Moreira:** Isso é o normal.

**Thiago Caetano:** ô, Gu, aqui, aqui, pode, cara, é, é business do negócio aqui, tá? Eh, pode ter que tenham sessões que a gente adquire no estoque hoje, paga amanhã. Eh, pode ser que o Bank não finalizou a sessão na CERC e ela fica pendurada aqui e eles só eh acatam.

  
  

### **00:05:54**

  

**Thiago Caetano:** Tem vários cenários que fazem uma sessão não entrar pro estoque no mesmo dia, mas é a tipo, tá? Não é para ser todo dia, é uma sessão geralmente ali a cada dois tr dias. De sessões de venda, é a mesma coisa, tá? Eh, às vezes a gente fez a oferta, a sessão não foi pra frente, a gente demora um pouco para cancelar ou às vezes o reimento paga no dia seguinte, a gente acata no dia seguinte. Tem vários cenáriiozinhos ali que podem acontecer fora do fluxo padrão. Esses casos em específico que eu tô vendo aqui de sessão, aparentemente foi por esses motivos, tá? Mas de baixa realmente parece um erro interno nosso aqui de embro, mutador, etc. Eh, eu acho que sessão de venda é um pouco mais rara esses cenários que eu comentei. Então, pelo que eu tô lendo aqui dos erros, realmente é erro de limitador, mas seão de compra, se vocês receberem o retorno do dia seguinte, provavelmente é porque aconteceu algum que ela não foi finalizada em deero, tá? E não uma falta de envio do web Hook.

  
  

### **00:07:12**

  

**Thiago Caetano:** Beleza. Vou dar uma olhada aqui, mas e se não tá encerrado

**Ingrid Rodrigues:** Tem um lado aqui da sua resposta que eu acho que a gente vai ter que ver internamente, que vocês falam que vocês não garantem a ordem de chegada e que a gente precisa usar o update diet para ordenar esses eventos. Aí eu acredito que isso aqui a gente vai ter que entender um pouco mais internamente. Pensando do lado de canastro, eu acho que é mais esse ponto do limitador. A gente precisava receber todos esses estatus, sabe?

**Thiago Caetano:** no ponto três ali eles explica um pouquinho de do limitador. Tô lendo aqui a mensagem ainda.

**Ingrid Rodrigues:** Uhum. Ponto 3 limitador.

**Thiago Caetano:** Así

**Ingrid Rodrigues:** Todos os weh hooks dividem o mesmo limite. No final de outubro, o reprocessamento que ficava retido falhava em boa parte dos itens. Daí os atrasos. Em novembro ele roda sem falhas. Tá, pera aí, deixa eu ver se eu entendi. Vocês têm um limite para comunicação com a gente e a gente no final de outubro tava perto desse limite.

  
  

### **00:08:16**

  

**Ingrid Rodrigues:** É isso? E aí em novembro funcionou porque virou o mês.

**Thiago Caetano:** Não. Não, não entendi isso não. Eh,

**Ingrid Rodrigues:** Ó, limitador é pro destino.

**Thiago Caetano:** entendi que eles não teve uma época que eles aumentaram o rate limit? Eu acho que é isso. Em outubro vocês tinam um rate limit em novembro eles aumentaram esse rate limit. Eu acho que é isso que ele tá falando.

**Ingrid Rodrigues:** Final de outubro.

**Thiago Caetano:** Так.

**Ingrid Rodrigues:** Alguém me corrige se eu tiver errado aqui, mas eu acho que em novembro a gente ainda teve episódio de falha aqui de não receber evento, então não seria questão do rate limite. Угуm.

**Guilherme Moreira:** Hum. Eu queria que olhar cada caso para dizer se é falha, mas a gente tá, por exemplo, com 14 sessões de venda que elas foram feitas ontem e elas ainda estão com aguardando baixo. Ontem ou até o dia 18, né? Tô olhando as datas aqui 2018 até ontem que ainda não receberam a conclusão ali.

**Thiago Caetano:** Me manda qualquer exemplo aí que eu já soube aqui pro pessoal já.

  
  

### **00:09:44**

  

**Guilherme Moreira:** Beleza, vou mandar alguns já aqui.

**Thiago Caetano:** Acho que eu você conseguir mandar nessa mesma trada,

**Guilherme Moreira:** Tá bom. É que eu vou ter que olhar dentro do hub, né? Vocês não t não tem uma busca pelo número do termo lá. Tá, mas

**Thiago Caetano:** né, que a gente gera aqui o da remessa. Não sei se vocês consolem isso.

**Guilherme Moreira:** tá, eu mando sim. Eu só vou ter que olhar aqui a

**Thiago Caetano:** O número da sessão é de redência funciona para aqui.

**Guilherme Moreira:** número da sessão funciona. Que isso? Eu já tenho em mouse aqui.

**Thiago Caetano:** Tem. Você pega aí, Pedro. A gente tá com o áudio em merergeado. É, não sei desligar isso. Eu não te ouço, se não me ouve, porque nós estamos lá

**Guilherme Moreira:** Mandar dois exemplos aí. E sobre o limitador, pelo que eles falaram ali, o limitador é por destino. Então, todos os web hooks para vocês dividem o mesmo limite. Eh, então, entre todos os fundos, né?

  
  

### **00:11:12**

  

**Guilherme Moreira:** Tempos 2, 4, auto 10, auto 11, eles estão dividindo a mesma cota de envio de retorno para Creditas. É isso.

**Thiago Caetano:** Não sei, Gu, eu acho que vocês podem fechar essas coisas mais técnicas ali direto lá ou então posso falar com eles diretamente aqui retors.

**Guilherme Moreira:** Ok.

**Ingrid Rodrigues:** A gente vai mandar ali na trad, mas se puder chamar ali depois o Adriano para dar um uma olhada, por favor.

**Thiago Caetano:** Ele ele e o quando eu cobro eles aqui, geralmente respondem

**pedro nogueira:** ilidade. Esse primeiro sessão que você mandou, essa 67 460 é uma sessão junto com a bbank que a Bank não conseguiu subir o termo na IDT, então eles pediram pra gente cancelar essa sessão, só que foi uma sessão que já foi lançada na SER, que tinha sido toda planejada já, eles acataram. Então, tipo assim, eu tô em discussões com Culi sobre ela, do que que vai fazer, se a gente vai, se eles vão conseguir devolver o valor ou se a gente vai conseguir, sei lá, eh, registrar esse valor. Não sei como vai ser.

  
  

### **00:12:32**

  

**pedro nogueira:** Então, tô tô em trade com eles para tratar desse assunto. Eu, eu vou ver essa segunda aqui que você encaminhou para ver se também é uma exceção ou é algum problema. C.

**Thiago Caetano:** não é finalizada do nosso lado porque não teve a transferência financeira, não conseguir o valor e aí se ela não finaliza, você não recebe o web. Você falou que você tá sem 14. Manda tudo aí então, porque vai que esses dois aqui é exceção, aí não a gente não consegue ver do motivo que você não recebeu, entendeu? Bom dia, Lisa. Não vi que você tinha entrado.

**Elisa Basbaum De Souza Vieira:** Bom dia. De quietinha. Eu não falei nada que eu vou atrapalhar vocês conversando aí.

**Thiago Caetano:** De boa. Eu tava falando para eu mandei consolidado lá a resposta que o Adrian e o Ítalo montou em cima dos seus questionamentos. Em cima disso, obviamente, vai surgir algumas dúvidas do lado de vocês. Se vocês conseguirem concentrar essas dúvidas lá na tradu pessoal que responder ainda hoje, tá?

  
  

### **00:14:44**

  

**Thiago Caetano:** E aí, óbvio,

**Elisa Basbaum De Souza Vieira:** Tá vou Oh.

**Thiago Caetano:** qualquer ponto ali, ah, por que que a gente não tá recebendo a no? Tem as exceções, igual a gente tava explicando aqui. E aparentemente tem um rate limite aqui do nosso lado, um irritador, não sei se é pro mundo ou se é para acreditos em geral. Fala, cara, não tá funcionando esse limitador, preciso que vocês aumentem isso. Eu não tenho capacidade técnica aqui para saber o que é o suficiente ou não. Eh, então se vocês conseguirem também falar dessa maneira assim não tá funcionando pra gente diariamente a gente tá com X problemas,

**Elisa Basbaum De Souza Vieira:** Fechado.

**Thiago Caetano:** tem como ter algumas soluções do lado de vocês e aí eu já cobro o pessoal aqui também.

**Elisa Basbaum De Souza Vieira:** Esses daqui que o Moreira mandou são os que estão agora, né, com problema.

**Thiago Caetano:** Isso aí eu vou pedir pro pessoal

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Thiago Caetano:** O Tá.

**Elisa Basbaum De Souza Vieira:** É porque esse caso da as baixas eu acho que acontece menos, mas os das sessões a gente tá sendo bem cobrado aqui porque impacta outras coisas também, né?

  
  

### **00:15:56**

  

**Elisa Basbaum De Souza Vieira:** Então se a operação não ficar olhando e não tiver o retorno e aí a gente não ver, por exemplo, para um acaso, a gente não vai mudar o credor aqui. A gente vai ficar girando boleto para vocês ao invés de girar pro fundo novo, vai acontecer um monte de coisa, tá? Então é bem importante o da sessão, principalmente garantir que chega os retornos e a gente tem essa mudança de credor aqui do nosso lado, tá?

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** Vão ficar ganhando um monte de dinheiro errado, vai ter que fazer repasse time da Perla ali vai ficar doidinho.

**Thiago Caetano:** faz sentido. Pô, eu tenho um ponto de outro assunto aqui. Não sei se o Rafa saiu se que é sobre as banguelas. Eh, a gente ainda não conseguiu fazer a desmarcação. Hoje eh, eles criaram um processo pra gente ter autonomia para fazer a marcação. Teve duas melhorias, tá? Uma das melhorias que eu não vi se vocês já viram no estoque, agora tem a coluna banguela.

  
  

### **00:17:14**

  

**Thiago Caetano:** Sim, não. Binário ali, consegue filtrar quais estão marcadas e quais não. Eh, e a gente vai ter autonomia para fazer essa marcação. Eles criaram um fluxo ali no hub que você sobra uma planilha no mesmo formato W, você identifica que é banguela e consegue marcar. Então, vocês vão ter essa autonomia sem depender da gente.

**Rafael Macedo:** Boa.

**Thiago Caetano:** A gente ainda vai testar, se eu não me engano, hoje, né, Pedro? alguns casos pra gente testar hoje. Eh, funcionando, a gente libera para vocês, para vocês ter essa autonomia e aí não depender mais da gente, nem do time de tecnologia. Para desmarcação, a ideia era a mesma. Eles criaram um fluxo de de substituição específico para desmarcação de Banguela, só que não tá funcionando. Eh, um dos um dos desafios é que o título não vai mudar o ID, né? Você vai baixar um título e vai adquirir o mesmo título com o mesmo ID ali, só para desmarcar a banguela. Eh, eles falaram que acham, tá, isso foi ontem conversa, que é mais fácil eles ajustarem os motivos do porque que a gente tem que fazer uma superficição do que ajustar esse caso de aceitar o mesmo external diso.

  
  

### **00:18:34**

  

**Thiago Caetano:** Eh, então assim, hoje eu vou hoje eu vou ter comodano e com vou ver que que é a ideia

**Rafael Macedo:** Eu

**Thiago Caetano:** deles com os de para ajustar isso pra gente, porque do jeito que tá a gente não consegue fazer. Eles até conseguem forçar, ver esse sistema, mas demora. Eh, eu não acho que vai ser mais substituição. Eu acho que eles vão ajustar o sistema para conseguir fazer a demarcação sem impactar o histórico do título. Não sei se você lembra, Rafa, aqui do por que a gente não desmarca,

**Rafael Macedo:** lembro Acho que não fica no histórico,

**Thiago Caetano:** mas é

**Rafael Macedo:** né? A gente se tivesse que retrogir o fundo de alguma forma, a gente não teria mais o histórico das marcações, né?

**Thiago Caetano:** isso aí. E aí eles me disseram que parece que é mais fácil consertar isso, começar a ter um histórico, ter data definida para W banguela do que ajustar a substituição,

**Rafael Macedo:** Uhum.

**Thiago Caetano:** aceitar o mesmo external edit.

**Rafael Macedo:** Tá bom. Bom, beleza. Acho que só de já ter autonomia pra gente mandar.

  
  

### **00:19:29**

  

**Rafael Macedo:** resolve as nossas cobranças que ficam ali de sexta-feira, mas acho que é importante, tem alguns casos que já não são mais banguelas e estão com PDD menor do que deveria, tá bom?

**Thiago Caetano:** Sim, tô ciente disso. Eu eu falei com eles, eu acho assim, Rafa, eh eu quero resolver a curto prazo desmarcar o que tem que desmarcar.

**Rafael Macedo:** Uhum.

**Thiago Caetano:** E aí eles se viram lá para fazer o que tem que fazer no sistema, para bypassar o que tiver que bypassar. Foi, foi essa a ideia que eu dei para ele. Ele falou: "Cara, a gente vai pensar aqui, mas provavelmente a gente consegue fazer de alguma maneira aqui, eh, seja no data fix para apagar o título e adquirir, não sei, realmente não sei o que eles vão fazer, mas eu não quero esperar eles ter que desenvolver isso pra gente começar a desmarcar, sabe?

**Rafael Macedo:** Uhum. Tá bom. Beleza. Você acha que testando esse marcação para sexta-feira já estaria liberado pra gente ou não?

**Thiago Caetano:** Mas sim, ele é bem parecido com que a gente usa com os clientes, que é as marcações eu acho que não vai dar

  
  

### **00:20:40**

  

**Rafael Macedo:** Beleza, eu já ali com o time da Jéssica e já a gente tentar fazer o primeiro teste aqui do nosso lado.

**Thiago Caetano:** boa.

**Rafael Macedo:** Então, só sua expectativa é que a gente ainda vire mais um mês sem as desmarcações, né? Considerando que segunda dia 30.

**Thiago Caetano:** Cara, eu espero que não. Rafa, a gente vai tem essa conversa com o pessoal hoje para ver o que que a gente faz aqui. Mas eu não queria virar o micro.

**Rafael Macedo:** Só pra gente deixar já aqui no radar se vai est regular o fundo ou não, que o volume tá grande, mas beleza. Bom,

**Thiago Caetano:** algum ponto aí vai

**Rafael Macedo:** não, eu vi que vocês adicionaram ali no cockpit o auto 10. Auto 11, na Cerca agora tá liberada aqui pra gente, já tá consumindo os dados. Obrigado aí pela ajuda. E do backup, eu não sei se você conseguiu avançar ou não, eh, se você conseguiu ver os dados, se falta algum, mas aqui a gente tá ainda aguardando o retorno de vocês, tá bom?

**Thiago Caetano:** pedir Meu Deus do céu. Tô bem que você existe

**Rafael Macedo:** Esqueceu, né? É só para meu único rece é chegar na reunião de sexta. Aí do nada entra o Net e a Érica e pergunta do tema. Tá bom.

**Thiago Caetano:** não.

**Rafael Macedo:** Conhece,

**Thiago Caetano:** Vamos avançar com isso aqui hoje com esse.

**Rafael Macedo:** né?

**Thiago Caetano:** Fechou. Obrigadão aí pelo top.

**Rafael Macedo:** É isso, gente.

**Thiago Caetano:** Valeu, então, turma,

**Rafael Macedo:** Obrigado, viu, gente?

**Thiago Caetano:** mandem as dúvidas lá e vamos resolvendo.

**Rafael Macedo:** Всё.

**Elisa Basbaum De Souza Vieira:** É, gente.

**Thiago Caetano:** Abraço.

  
  

### **A transcrição foi encerrada após 00:22:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
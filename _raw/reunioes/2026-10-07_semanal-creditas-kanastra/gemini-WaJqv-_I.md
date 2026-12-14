# **ð Observações**  

 out. 7, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <joana.dias@kanastra.com.br> <daniel.bastos@kanastra.com.br> <adriano.birnfeld@kanastra.com.br> <pedro.nogueira@kanastra.com.br> [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjEwMDdUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?usp=drive_web&tab=t.gmrc6rjjhv1l) 

  
  

### **Resumo**

Reunião de alinhamento com definição de testes e esclarecimento de mapeamentos e regras contratuais.  
  
**Testes em stage**  
Definição de sessão de testes com a Kanastra para a sexta-feira.  
  
**Regras de contratos reestruturados**  
Esclarecimento sobre a marcação de parcelas banguelas e impacto na provisão.  
  
**Envio de arquivos**  
Debate sobre a necessidade de envio de arquivos de contratos na API.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Manutenção temporária do envio de arquivos home** A equipe decidiu manter provisoriamente o envio de arquivos na API para contratos home até que o fluxo seja totalmente validado.

  

## **Alinhada**

  - **Testes gerais do fluxo na sexta-feira** A equipe definiu realizar uma reunião de teste geral do fluxo em ambiente de stage com a Kanastra na sexta-feira.
  - **Dispensa de dados PF ou PJ para banguelas** Ficou acordado que a visão do fundo não necessita do envio de informações sobre cobranças PF ou PJ para parcelas banguelas.

  
  

### **Próximas etapas**

  - \[Ingrid Rodrigues, Guilherme Moreira, Elisa Basbaum De Souza Vieira, Thiago Caetano\] Marcar testes de fluxo: Realizar o teste de fluxo end-to-end em ambiente de homologação com a equipe da Canastra na sexta-feira.
  - \[Thiago Caetano\] Definir migração de fundos: Entrar em contato com a equipe do Hangar para definir o prazo da migração dos fundos.
  - \[Guilherme Moreira, Elisa Basbaum De Souza Vieira\] Validar arquivos Home: Validar internamente se o envio do campo de arquivos para contratos de home na API de aquisições é necessário ou se pode ser removido.
  - \[Thiago Caetano\] Priorizar suporte: Priorizar o suporte e as respostas da equipe da Canastra em relação às dúvidas pendentes nos próximos dias.

  
  

### **Detalhes**

  - **Agendamento de testes em ambiente de stage**: Ingrid Rodrigues e Guilherme Moreira discutiram a necessidade de realizar testes de ponta a ponta (end-to-end) antes da virada do fundo prevista para a semana seguinte. Ficou acordado agendar uma sessão de duas horas no período da tarde da sexta-feira com a participação da equipe da Kanastra. Thiago Caetano confirmou que anotou a solicitação para direcionar um recurso para acompanhar os testes ([00:00:01](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.y43urzgl8g2u)) ([00:08:30](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.x1viwppusshh)).
  - **Mapeamento de códigos de provisão, baixa e reabertura**: Ingrid Rodrigues levantou a dúvida sobre a criação de novos códigos ou o uso dos existentes para o envio de provisionamento, baixa e reabertura ([00:04:07](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.47yzaabw97m3)). Guilherme Moreira informou que Didico enviou uma resposta via Slack esclarecendo que o mapeamento é realizado por meio de categorias em chamadas de API em formato JSON, e não mais pelo envio do número bruto do código. O consenso foi utilizar o mapeamento de categorias fornecido por Didico ([00:05:16](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.23l73g4cl0fs)).
  - **Regras e impacto de parcelas banguelas em contratos reestruturados**: Ingrid Rodrigues e Elisa Basbaum De Souza Vieira apresentaram o problema de reestruturação de contratos, onde parcelas são adicionadas ao final para quitar valores em atraso, gerando dúvidas sobre como informar ao fundo se houve averbação da garantia e se a cobrança será de pessoa física ou jurídica ([00:10:03](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.uub17zmea3fg)) ([00:15:50](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.8vv17zr5o1hp)). Thiago Caetano explicou que o valor da baixa do contrato antigo deve ser exatamente igual ao valor de aquisição do novo contrato, e que as marcações de parcelas banguelas são realizadas posteriormente no processo ([00:13:43](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.o77e41405ov5)). Thiago detalhou que a marcação de uma parcela como banguela remove a inadimplência na visão do fundo, cessa a provisão de PDD e interrompe o efeito vagão, funcionando como uma marcação de estoque e não como um ativo diferenciado ([00:14:50](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.mfy10vkq9keu)). Ficou acordado que o fundo não necessita da especificação de cobrança por pessoa física ou jurídica para essas parcelas ([00:13:43](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.o77e41405ov5)) ([00:15:50](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.8vv17zr5o1hp)).
  - **Prazos de migração do Hangar e ausência de Thiago Caetano**: Thiago Caetano relatou que ainda não conseguiu falar com a equipe do Hangar devido a uma agenda sobrecarregada, mas garantiu que fará contato em breve. Adicionalmente, Thiago avisou que entrará de férias por duas semanas a partir de sexta-feira, coincidindo com a virada, e apresentou a equipe de suporte composta por Pedro, Maira, Joana, Adriano e Daniel ([00:17:52](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.3ryaznopady9)) ([00:28:52](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.8sw7qyv5k0zo)). Elisa Basbaum De Souza Vieira solicitou os contatos da equipe via Slack ([00:19:04](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.td7i0s818xl6)) e alinhou a inclusão de Pedro nas reuniões semanais e na agenda de testes de sexta-feira ([00:19:54](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.3jlmonyphrzs)).
  - **Envio de arquivos de contratos de Home Equity na API de aquisições**: Guilherme Moreira levantou uma dúvida técnica sobre o campo de arquivos na API de aquisições para contratos de Home Equity, que utilizam CCI via cartório em vez do fluxo tradicional de CCB endossada ([00:22:17](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.2l3un1sf9ecl)). Guilherme questionou se o campo deveria ficar em branco, enquanto Thiago Caetano e Elisa Basbaum De Souza Vieira debateram sobre os processos de custódia e liquidação via B3 ([00:23:12](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.h44oceb84xf7)). Thiago afirmou que o envio de arquivos de CCBs e CCIs pela API não é necessário, pois a troca de custódia e liquidação ocorrem de forma independente nos sistemas da B3. Embora Guilherme tenha apontado que a equipe atualmente envia esses arquivos, Elisa sugeriu manter o envio temporariamente em homologação até que o destino exato do arquivo seja identificado, enquanto Thiago reforçou que a transmissão é desnecessária ([00:24:14](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.kbajfzs8lrak)) ([00:27:47](https://docs.google.com/document/d/1l49sOybmQr2muphn2mgIL8kPEX7yU7scxj8WaJqv-_I/edit?ouid=108913238464406425154#heading=h.ng9kpaypyf10)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SW_-KujZukH4hw_FfH4BDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 7, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:01**

  

**Ingrid Rodrigues:** Aí eu fazer eu nem aí ontem tava aqui não, tava entrou em lá notificação do check amanhã aí eu fui ver um aí não tem mais vag nada no no i já tipo 800 concor aí eu falei pro meu irmão vai Corre aí dormir aí ter que ficar com as malas, né? É chegar lá. resolveu. Não, já foi, já foi. Oi. Vai lá hoje poder fazer a dele lá. Gostando super, né? Aí, mas ficou bem legal. Se você viu lá o depois de mandar o coisado receberos alguém cuidando da já olho. Tô esperando a galera entrar. Não, já já vejo lá. chegar chegou. Chegou. E aí,

**Guilherme Moreira:** Bom dia.

**Ingrid Rodrigues:** bom dia,

**Guilherme Moreira:** E aí? Bom, será que

**Ingrid Rodrigues:** Já já vou aproveitar e a Elisa me, a Elisa tá atrasada, eu que vou tocar essa. Deixa eu já revisar a pauta contigo. Vamos lá marcar os testes paraa sexta.

**Guilherme Moreira:** a perguntar Deixa eu

**Ingrid Rodrigues:** Beleza.

  
  

### **00:03:00**

  

**Guilherme Moreira:** ver com eles. Mas eles já vão migrar o fundo sexta-feira.

**Ingrid Rodrigues:** Ainda não. Acho que seria só um teste geral do fluxo.

**Guilherme Moreira:** Entendi, entendi. Mas aí seria stage ainda.

**Ingrid Rodrigues:** Isso.

**Guilherme Moreira:** Ah, tá, tá.

**Ingrid Rodrigues:** Tá bom. Marcar o testing stage com eles na sexta.

**Guilherme Moreira:** Угуm.

**Ingrid Rodrigues:** Aí sobre banguela antes de eu chegar nas banguelas. Não vou vou de banguela mesmo, tá? sobre as banguelas, a questão ali se eles precisam receber se foi averbado ou não por parcela, ahã, se, por exemplo, se foi averbado ou não, se a cobrança vai ser PF ou PJ, se eles precisam dessa informação. Basicamente é isso. E aí, qual seria a melhor forma de mandar essa informação?

**Guilherme Moreira:** Uhum. Eu lembro disso de um papo que eu acho que foi umas duas ou três semanas que ainda estavam falando disso ser via planilha, né? Mas a solução mesmo não vi, não sei se esse assunto avançou.

**Ingrid Rodrigues:** Tá? Então esse é um dos assuntos da pauta.

  
  

### **00:04:07**

  

**Ingrid Rodrigues:** Segundo assunto da pauta,

**Guilherme Moreira:** Угу.

**Ingrid Rodrigues:** a migração dos fundos. Aí validar com eles ali o angar, se deu prazo, se não deu prazo. Beleza. E cara, depois eu vou precisar de uma ajuda para entender uma coisa. Não sei se sou da Elisa. Eles não entraram ainda. Eu tô revisando com o Guita. Não.

**Guilherme Moreira:** M.

**Ingrid Rodrigues:** Eh, cara, o Alcela parte do evento. Ah, tá. E tudo bem. Aí, o que que ele me mandou aqui, ó? Eu mandei os códigos de ai de reabertura. E aí, vamos lá.

**Guilherme Moreira:** Uhum.

**Ingrid Rodrigues:** que ele falou são esses são os códigos que já existe. Como a gente vai mandar provisionamento baixa e reabertura no caso, a gente vai criar eles? Na minha visão não. A gente vai usar os que já existe, correto?

**Guilherme Moreira:** Você está falando de bank ou de Kanastra?Tá, da Canastra teve essa resposta aqui do Didico, tava caçando esse assunto porque eu não sabia se ia ter pauta hoje.

  
  

### **00:05:16**

  

**Guilherme Moreira:** Aí eu ia sugerir ele, mas parece que o pessoal já respondeu. Eu vou te mandar via slack aqui.

**Ingrid Rodrigues:** Tá bom.

**Guilherme Moreira:** E aí essa foi a resposta do Didico. A gente passou uns códigos ali, se olhar na trad, tipo,

**Ingrid Rodrigues:** Uhum.

**Guilherme Moreira:** a gente passou a relação de códigos de consolidação, entrega amigável que táativa, baixa por venda e tal. E na resposta dele ele mapeava para esses category ali. E aí são esses campos que vão. É, é um campo numa chamada de AP Jason, não é mais o número do código que a gente tem que passar, que nem o Aley pode estar pensando aí.

**Ingrid Rodrigues:** seria um acidente Oi, Elisa. A galera não entrou ainda, tá?

**Elisa Basbaum De Souza Vieira:** Mais ou menos.

**Guilherme Moreira:** Лиза.

**Elisa Basbaum De Souza Vieira:** Bom dia. Que ele queria atrasar mesmo.

**Ingrid Rodrigues:** Mas aí se você quiser eu toco que eu tô com a pauta feita aqui e aí se eu fizer qualquer besteira você corrige.

**Elisa Basbaum De Souza Vieira:** P uma água, um café.

  
  

### **00:06:27**

  

**Elisa Basbaum De Souza Vieira:** Moreira,

**Guilherme Moreira:** Vamos.

**Elisa Basbaum De Souza Vieira:** eu acabei de sentar na minha cadeira. Yeah.

**Guilherme Moreira:** Comecei mais cedo hoje, mano. Já tô sentindo a gripe chegar.

**Ingrid Rodrigues:** Cara, eu levei 40 minutos para chegar aqui hoje.

**Guilherme Moreira:** M.

**Ingrid Rodrigues:** É, o tempo aumentava, tipo assim, sai de casa tava 20, aí foi para 30. Foi para 40, gente. São Paulo Vibes. É, eu tô passando processo que a gente consiga tirar sucesso, né? Depois isso seja institucionalizado as áreas que precisam. por exemplo, tem assunto.

**Thiago Caetano:** Tem certeza que todo mundo. Bom dia, pessoal. Sim, eu tenho certeza. Eu desculpou,

**Ingrid Rodrigues:** Bom dia.

**Thiago Caetano:** desculpa, tava no falou.

**Ingrid Rodrigues:** Tranquilo.

**Thiago Caetano:** Beleza.

**Ingrid Rodrigues:** Eh, a gente tá esperando mais pessoas do lado de Canastro.

**Thiago Caetano:** Hoje o Adriano não consegue entrar, mandou mensagem aqui,

**Ingrid Rodrigues:** Beleza.

**Thiago Caetano:** mas ele pediu para eu anotar os pontos e direcionar para ele a sequência.

**Ingrid Rodrigues:** Beleza, a gente tem basicamente três pontos aqui.

  
  

### **00:08:30**

  

**Ingrid Rodrigues:** Acho que o primeiro é o mais fácil deles, que é a gente tava pensando de uma reunião para testar todo o fluxo na sexta-feira, considerando que a virada do próximo primeiro fundo vai ser na semana que vem. A ideia é na sexta a gente fazer uma reunião junto com Kanastrapara fazer todos os testes ali. Não sei se ele trava.

**Thiago Caetano:** Voltei. Eu eu travei, mas deu para escutar. Vocês vão fazer Como é que chama? End inteira.

**Ingrid Rodrigues:** Isso, isso. Esse é o plano na sexta-feira. Aí a gente pensou de ter alguém de canastro alocado junto ali. Eu pensei, não sei, umas 2 horas durante a tarde pra gente fazer esse teste.

**Thiago Caetano:** Tô anotando aqui.

**Ingrid Rodrigues:** Tá bom.

**Thiago Caetano:** Vou pedir para 2 horas.

**Ingrid Rodrigues:** Uhum.

**Thiago Caetano:** Tá beleza. Próximo.

**Ingrid Rodrigues:** Beleza. Aí o segundo assunto que a gente tem mapeado aqui é a parte das banguelas.

**Thiago Caetano:** OK.

**Ingrid Rodrigues:** Vamos lá. Eh, a gente tem ali aquele fluxo que a gente vai reestruturar o contrato aqui dentro e a verbação vai ser feita após a reestruturação.

  
  

### **00:10:03**

  

**Ingrid Rodrigues:** A questão é, vocês precisam saber se a parcela foi averbada ou não, se a cobrança vai ser PF ou PJ a nível de parcela.

**Thiago Caetano:** aqui.

**Elisa Basbaum De Souza Vieira:** Thiagoaquele nas outras reuniões e tal,

**Ingrid Rodrigues:** Não tô trazido

**Elisa Basbaum De Souza Vieira:** que era meu novo performance, lembro?

**Thiago Caetano:** Nossa, eu fiquei, eu fiquei devendo, né?

**Elisa Basbaum De Souza Vieira:** อือือ

**Thiago Caetano:** Deixa eu dar uma, me dá um minuto aqui, deixa eu reler a mensagem, mas eu discutir internamente, tá? Só preciso rever aqui. Que que você quer dizer com sem depender de conseguir abervar previamente todas as parcelas de plano?

**Ingrid Rodrigues:** É porque assim, a gente vai eh reestruturar o contrato, vai mandar algumas parcelas ali pro final e esse é o plano de reestruturação. Beleza? enviar para data prévia e fazer a verbação, a gente vai fazer num segundo momento. E aí pode ser que a gente consiga, pode ser que não. A questão é o contrato reestruturado, a gente precisa falar para vocês que aquelas três últimas parcelas, por exemplo, elas foram averbadas, sim ou não.

  
  

### **00:11:29**

  

**Ingrid Rodrigues:** A cobrança vai ser PF ou PJ, se a gente precisa, em qual campo a gente vai informar isso? Como a gente vai informar isso para vocês?

**Thiago Caetano:** Tá. Você consegue me dar um exemplo mais prático? Tipo, contrato tem 10 parcelas, aí três eh vão ser averbados aí na Na.

**Ingrid Rodrigues:** É, é. Vamos. Ó, o contrato tem 10 parcelas, tá tudo verbado, tá tudo certinho.

**Thiago Caetano:** Угуm.

**Ingrid Rodrigues:** O cara não pagou a do mês passado com juros. N nã foi adicionamos duas parcelas nesse contrato. Aí esse é o plano de renegociação. Então ele tinha 10, ele passa a ter duas. 10 estão averbadas certinhas, duas ainda não estão averbadas. A gente vai tentar averbar na data prévia, então pode ser que sejam averbadas, mas pode ser que essa cobrança seja pessoa física. Aí a questão é essas duas parcelas reestruturadas, como a gente informa vocês dessas parcelas a mais?

**Thiago Caetano:** Tá. Eh, vamos lá. No fluxo de renegociação de vocês hoje, vocês enviam, por exemplo, quando ela tem 10 parcelas, aí vocês dão as baixas na 10 e enviam as próximas 10. É isso no fal.

  
  

### **00:12:51**

  

**Elisa Basbaum De Souza Vieira:** É, gente, eu não sei como é que funciona exatamente no payload, mas eu sei que internamente a gente cancela essas parcelas e cria parcelas novas. Pro fundo, eu não sei como vocês fazem, vocês mostram naquele contrato, sobe, dá um novo plano, eu não sei. Deveria ser o mesmo fluxo da reestruturação,

**Thiago Caetano:** Eh,

**Ingrid Rodrigues:** deveria ser deixar Pode ser

**Elisa Basbaum De Souza Vieira:** tá? Isso não deveria mudar. A questão é mais essas parcelas a mais, que pode ser que a gente demore, sei lá,

**Ingrid Rodrigues:** quear três vezes garantir

**Elisa Basbaum De Souza Vieira:** dois meses para conseguir garantir que elas vão ser descontadas em folha.

**Thiago Caetano:** mas elas serão banguelas ou não?

**Ingrid Rodrigues:** sim são banguelas

**Elisa Basbaum De Souza Vieira:** Sim.

**Thiago Caetano:** Não. Então, então ficou fácil. Eh, na renegociação, na reestruturação que vocês tinham vindo, não tem limites de parcelas novas que vocês precisam mandar. Só tem uma regra que precisa ser seguida.

**Ingrid Rodrigues:** documentações.

**Thiago Caetano:** O valor do contrato antigo que vocês vão baixar tem que ser igual eh

  
  

### **00:13:43**

  

**Ingrid Rodrigues:** Да.

**Thiago Caetano:** o valor de baixa do contrato antigo tem que ser igual o valor de aquisição do novo contrato. Então, cara, o contrato antigo, a soma de todas as parcelas dava R$ 1.000 de 10 parcelas de 100. Ah, agora vai ser R$.200 o o o novo contrato, que é essas duas a mais que vocês comentou. Então, quando você enviar o comando de baixa, você vai ter que baixar ele a 100. e adquiriu o novo a 1200, né? Tem que ser zero. E aí, posteriormente à renegociação, a gente faz a marcação das parcelas banguelas. E aí eu eu não me atualizei com Adrian se se já tá pronto o pulso do nosso lado. Eu imagino que ainda não, mas até lá a gente vai marcando igual tá fazendo hoje, tá? Eh, não vejo por que teria necessidade de receber se o pagamento é PF, PJ. Então acho que é muito mais um furso interno de vocês do que pro fundo aqui.

**Elisa Basbaum De Souza Vieira:** Ô Thiago,eu tinha eu tenho uma dúvida, mas porque eu peguei esse assunto meio andando na época de marcação de banho.

  
  

### **00:14:50**

  

**Elisa Basbaum De Souza Vieira:** O que que significa para vocês quando a gente faz essa marcação nessa parcela que a gente fala da banguela, que essa marcação nova? O que que isso? No fim significa pro para canal pro fundo, né?

**Thiago Caetano:** Eh, vamos lá. Vou pegar um exemplo prático, acho que fica mais fácil de explicar. Mesmo caso, contrato em 10 parcelas, vamos dizer que a sétima é banguela. Esse cara na visão do fundo, ele está inadimplente porque essa parça ela não foi paga, não foi descontada ano passado. Estando em plant eh, é a regra de PDD, vai tá aplicado em segundo contrato. Então, o cara vai depender de quantos dias ele tá mais, a gente vai fazer a provisão. E essa provisão também tem efeito vagão, né? Então, se aquele cara tiver 50 contratos dentro, ele vai tá carregando essa PD por 50 contratos. Quando eu marco essa parcela banguela, eu tiro aí na de influence, mesmo que ele esteja atrasado, eu marco ele eh como se eles estivessem aberto.

  
  

### **00:15:50**

  

**Thiago Caetano:** Eu paro de carregar PDD e eu paro de fazer efeito vagão. O efeito prático é esse, tá? Não tem CCB consignada underline banguela. Um tipo de ativo aqui do nosso lado. É uma marcação no estoque mesmo.

**Ingrid Rodrigues:** Eu entendi. Mas assim, pensando exatamente nesse exemplo das 10 parcelas, duas viraram, duas foram adicionadas ali para quitar essa banguela. Vocês não precisam saber se tem a garantia, então foi averbado na data prév ou se não existe a garantia, a gente vai tentar cobrar PEF.

**Thiago Caetano:** Não,

**Ingrid Rodrigues:** Hum. Tá bem. Yeah.

**Thiago Caetano:** não manda nada na visão fundo aqui, tá?

**Elisa Basbaum De Souza Vieira:** Tá? Então entendo, mas é que aí também pensando no nesse marcação de banguela que a gente tá fazendo hoje também não faz sentido, porque se é para a gente marcar uma deixar de terminar de influência, quando a gente estrutura, a gente já está deixando de ter na de influência porque ele vai, as parcelas vão lá pro franco lá pra frente.

  
  

### **00:16:53**

  

**Thiago Caetano:** Sim.

**Elisa Basbaum De Souza Vieira:** Então eu acho que para vocês não impactaria de saber se aquela parcela está na PJ ou na PF, a não ser que ela vire um atraso e aí a gente tenha que marcar, fazer a marcação.

**Thiago Caetano:** Ej,

**Ingrid Rodrigues:** É boa. Parece até mais simples aqui pro nosso lado. Elisa, você acha que tem mais coisa sobre Banguelas ou a gente pode passar pr pra última pauta?

**Elisa Basbaum De Souza Vieira:** Acho que por enquanto se surgir aí o Thiagoeu vou surgir o saco. Ле.

**Ingrid Rodrigues:** Vai lá, Gui.

**Guilherme Moreira:** Não, eu quero só colocar uma pauta misteriosa aí também, mas pode ser antes ou depois. Aí fica escolhendo ali,

**Ingrid Rodrigues:** Ah, eu acho que eu vou deixar por último a pauta misteriosa.

**Guilherme Moreira:** tá bom? M. Yeah.

**Ingrid Rodrigues:** Vamos lá. Eh, a parte ali do Hangar, deu certo falar com eles? Eles deram um prazo pra gente fazer a migração,

**Thiago Caetano:** Não deu certo. Não falei com eles ainda. Eu vou tentar falar hoje de novo.

  
  

### **00:17:52**

  

**Ingrid Rodrigues:** tá bom?

**Thiago Caetano:** Tentei marcar na segunda, eles não me deram uma agenda, mas agenda tá bem ferrada daqui para sexta-feira. Mas se eu não conseguir falar com eles,

**Ingrid Rodrigues:** Uhum.

**Thiago Caetano:** eu vou pôr alguém para falar aqui. Aí até dando visibilidade para vocês.

**Ingrid Rodrigues:** Você travou. A gente tá te ouvindo.

**Elisa Basbaum De Souza Vieira:** Agora não.

**Guilherme Moreira:** Tava, né? É,

**Ingrid Rodrigues:** É, então

**Guilherme Moreira:** agora travou de vez.

**Elisa Basbaum De Souza Vieira:** Oi. Ah,

**Thiago Caetano:** Voltei.

**Elisa Basbaum De Souza Vieira:** voltou. Ну так.

**Ingrid Rodrigues:** voltou,

**Thiago Caetano:** Voltei.

**Ingrid Rodrigues:** voltou que não deu certo falar com eles,

**Thiago Caetano:** Opa, até onde vocês escutaram? Desculpa, gente.

**Ingrid Rodrigues:** que a sua agenda tá corrida.

**Thiago Caetano:** É até mas sim, vou dar um jeito de falar com eles entre hoje, amanhã, com certeza. Eh, só dando visibilidade para vocês, tá? Saio de férias sexta-feira. Eh, cara, essas férias tá marcada há muito tempo e vocês veio postergando a a migração, acabou que coincidiu no mesmo dia, tá?

  
  

### **00:19:04**

  

**Thiago Caetano:** Mas o Pedro aqui do meu lado vai acompanhar. Eu já passei todos os fluxos com ele, ele já acompanha o dia a dia de creditas. a Maira, a Joana, o Adriano e o Daniel também vai tá acompanhando vocês na na virada aí, tá? Então vocês estão em boas mãos, não precisa se preocupar com isso. Eh,

**Elisa Basbaum De Souza Vieira:** Eu ia perguntar se

**Thiago Caetano:** isso só para vocês ficar ciência

**Elisa Basbaum De Souza Vieira:** você consegue me mandar o os nomes das pessoas no SL.

**Thiago Caetano:** agora.

**Ingrid Rodrigues:** É, é uma apresentação meu livro,

**Elisa Basbaum De Souza Vieira:** Só para precisar.

**Ingrid Rodrigues:** mas funciona. Sim, não,

**Elisa Basbaum De Souza Vieira:** Sim, não, né?

**Ingrid Rodrigues:** né?

**Elisa Basbaum De Souza Vieira:** a gente vai precisar,

**Ingrid Rodrigues:** Mas o acho que eu

**Elisa Basbaum De Souza Vieira:** mas qualquer coisa também eu acho que o o Didico consegue ajudar bem, né?

**Thiago Caetano:** É, mas precisa ter alguém de negócio.

**Ingrid Rodrigues:** Sim,

**Thiago Caetano:** Eu olhar.

**Elisa Basbaum De Souza Vieira:** Sim. Ah, não,

**Thiago Caetano:** Vou colocar na frente.

  
  

### **00:19:54**

  

**Elisa Basbaum De Souza Vieira:** mas para ele direcionar também se você precisar.

**Ingrid Rodrigues:** para ele direcionar também.

**Elisa Basbaum De Souza Vieira:** Beleza.

**Thiago Caetano:** Coloco só aí. Rodrigo, quer pagar doit? Te mandei aí, El.

**Elisa Basbaum De Souza Vieira:** Boa. Obrigado.

**Thiago Caetano:** Boa. Já coloquei o que cada um faz aí para você saber quem quem acionar,

**Ingrid Rodrigues:** Você

**Thiago Caetano:** mas de negócio pode acionar qualquer um e se dedico não responder de tec as meninas ou o ou o Pedro também direciona.

**Ingrid Rodrigues:** consegue adicionar o Pedro nessa agenda que a gente vai ter com vocês na sexta?

**Elisa Basbaum De Souza Vieira:** Aí ele já

**Ingrid Rodrigues:** Que aí ele já vai pegando o contexto do End.

**Thiago Caetano:** Não consigo. Tem que ser o Margulies.Mas eu já pedi para ele,

**Ingrid Rodrigues:** Não.

**Thiago Caetano:** tá?

**Elisa Basbaum De Souza Vieira:** me manda os e-mails dessas pessoas também que eu adiciono. Quem que adicionar aqui?

**Thiago Caetano:** Tem no @ aí do Slack. Se você clicar,

  
  

### **00:21:03**

  

**Elisa Basbaum De Souza Vieira:** Não tem a gente para a gente não aparece.

**Thiago Caetano:** você consegue ver?

**Elisa Basbaum De Souza Vieira:** Hum.

**Thiago Caetano:** Tá.

**Ingrid Rodrigues:** aparece

**Elisa Basbaum De Souza Vieira:** Aparece sim. Eu só falei fake news. É Pedro Nogueira.

**Thiago Caetano:** É.

**Elisa Basbaum De Souza Vieira:** Eu adiciono só esse Pedro ou adiciona mais alguém?

**Ingrid Rodrigues:** Acha que vale o dico também?

**Elisa Basbaum De Souza Vieira:** Já tá não.

**Ingrid Rodrigues:** Ah, então beleza.

**Elisa Basbaum De Souza Vieira:** Deixa eu ver. Não,

**Thiago Caetano:** Na na de sexta.

**Elisa Basbaum De Souza Vieira:** não tá não.

**Thiago Caetano:** Na de sexta ele não tá.

**Elisa Basbaum De Souza Vieira:** Ah, não.

**Thiago Caetano:** Vai,

**Elisa Basbaum De Souza Vieira:** Na de quarta.

**Thiago Caetano:** mas essa é a que você vai marcar, né?

**Elisa Basbaum De Souza Vieira:** É, não,

**Ingrid Rodrigues:** Meu nome é

**Thiago Caetano:** Ô,

**Elisa Basbaum De Souza Vieira:** na semanal eu adicionei o Didico e esse Pedro.

**Thiago Caetano:** só eu não sei se você tá na nossa semanal ali ou masid, a gente tem uma 2:30 às 3:15 na sexta já, eh onde a gente passa com várias áreas ali, era mais para dar visibilidade paraa Érica do lado de vocês e pro Neto do nosso lado aqui, mas acaba que eles não nem estão entrando mais, né?

  
  

### **00:22:17**

  

**Thiago Caetano:** Elisa. Então assim, não sei se a gente pode usar esse horário aí também.

**Elisa Basbaum De Souza Vieira:** Acho que o de quarta eu já coloquei eles aí o de sexta a gente pode marcar outro também. É que ali eu não sei se às vezes usam muito do tempo, não usam. Se a gente ver aqui,

**Thiago Caetano:** É,

**Elisa Basbaum De Souza Vieira:** qualquer coisa eu mando os invites.

**Thiago Caetano:** às vezes para para fazer os testes, né? Marca o Torá, né? Fora.

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** No.

**Thiago Caetano:** Algo mais.

**Ingrid Rodrigues:** Vai lá, Gui. misteriosa.

**Guilherme Moreira:** Ah, não é exagerei no suspense e também é mais técnica, tá? Então, se não tiver resposta agora,

**Thiago Caetano:** Eu

**Guilherme Moreira:** acho que a gente pode até levar pro canal dos leque lá com Didico e tal. Mas é pensando nos contratos de home. A gente chegou a comentar ali, né, que eles não passam pelo fluxo de CCB endossado e etc.

  
  

### **00:23:12**

  

**Guilherme Moreira:** Mas a a API de aquisições para gente fazer as sessões, ela tem o campo de arquivos. Então, no caso do de home, esse campo ele ficaria em branco, a sessão seria processada normal ainda.

**Thiago Caetano:** não entendi na CCB. Você manda aqui arquivo.

**Guilherme Moreira:** Eh, no caso do de home, a gente não tem, não tem esse fluxo de CCB endossada, né? Existe a CCI, via cartório, etc. E aí a gente não tem o, pelo menos nesse momento, a gente não tem o arquivo para enviar na API de sessões.

**Thiago Caetano:** Não,

**Guilherme Moreira:** do contrato.

**Thiago Caetano:** mas nem sebb você dever nem se CB você deveria enviar o arquivo. A gente faz a troca de arquivo via idt ali, né?

**Elisa Basbaum De Souza Vieira:** Oi,

**Thiago Caetano:** Buckets.

**Elisa Basbaum De Souza Vieira:** Não passa pela EDT.

**Guilherme Moreira:** Não,

**Elisa Basbaum De Souza Vieira:** Não tem porque não tem endosso.

**Guilherme Moreira:** isso

**Thiago Caetano:** Não, mas eh tô pensando

**Guilherme Moreira:** é alto tem o lastro.

**Thiago Caetano:** aqui, mas você não precisa enviar,

**Elisa Basbaum De Souza Vieira:** É no cartório, né?

  
  

### **00:24:14**

  

**Thiago Caetano:** né?

**Elisa Basbaum De Souza Vieira:** Home I B3.

**Thiago Caetano:** Não, eu sei. Então passa pela BTS. Eu tô tentando lembrar onde que a gente guarda esses hoje. Ai gente, será que eu tô doido?

**Guilherme Moreira:** Bom, a gente pode rever, mas isso tava na documentação da PI e a gente seguiu lá na primeira etapa dessa iniciativa, né, do das aquisições ali.

**Thiago Caetano:** É, mas CB vocês não precisam enviar arquivos não, tá gente? Troca de arquivo é feito pela certificadora lá.

**Elisa Basbaum De Souza Vieira:** Eu sei que a gente o registro ali que não é porque não tem cerque também, né? O outro fluxo a gente faz esse acho que é pela B3, se eu não me engano.

**Thiago Caetano:** É,

**Elisa Basbaum De Souza Vieira:** Será que por isso por aí que passa?

**Thiago Caetano:** a lá é a troca da guarda, né, da custódia agora da lastre.

**Elisa Basbaum De Souza Vieira:** É.

**Thiago Caetano:** Ou eu não sei se a guarda na B3 já funciona como um astro, sabe?

**Elisa Basbaum De Souza Vieira:** Uhum.

  
  

### **00:25:22**

  

**Thiago Caetano:** Preciso ver. Cara,

**Elisa Basbaum De Souza Vieira:** É, só tem R nos tempos,

**Thiago Caetano:** eu tô tão confuso agora.

**Elisa Basbaum De Souza Vieira:** né? Só tem R menos nos tempos.

**Thiago Caetano:** É,

**Guilherme Moreira:** M.

**Elisa Basbaum De Souza Vieira:** Então a gente ganhou uma semana, mas assim,

**Thiago Caetano:** mas mas sing eh vou vou me

**Elisa Basbaum De Souza Vieira:** a gente precisa responder essa dúvida.

**Thiago Caetano:** informar aqui, cara.

**Guilherme Moreira:** M.

**Thiago Caetano:** Mas eu tô tô tô indignado. Não, não sei dizer onde a gente vai ser basta CC. Basta o CC. Não tem aqui e é, mas como é que funciona hoje? Tá fal sessão no hub,

**Guilherme Moreira:** M.

**Thiago Caetano:** ela é puramente um para um controle nosso de estoque, né? Processar carteira,

**Guilherme Moreira:** Что?

**Thiago Caetano:** etc. Mas toda a liquidação da sessão e toda transferência de custódia é independente do nosso sistema. Os lançamentos é tudo via B3 e o pagamento também é via B3. Tem de ter subido ou não a sessão no herb, não é uma trava para sessão finalizar, tá?

  
  

### **00:26:34**

  

**Thiago Caetano:** Então como que funciona o fluxo hoje? Hoje a gente tem pagamento automático pros fundos. Então o pessoal que faz sessão de CCI, que é a Raquel, ela segura os quinabes até o final do dia. No final do dia ela sobe todos os kinábos de CCI que teve no dia. Por quê? Porque se eu rodar eles ao longo do dia vai pagar automático. Deveria, tá?

**Guilherme Moreira:** M.

**Thiago Caetano:** Então, eu consigo pular a etapa do pagamento no final do dia. Eh, para vocês a gente com certeza vai ter que colocar uma trava quando vocês enviarem. Então, acho que não vai precisar dessa dinâmica de enviar no final do dia, mas a gente identifica que é CCI de alguma maneira e coloca uma trava para parar antes da etapa de pagamento ali e jogar direto pro estoque, tá? Eh, agora sobre o arquivo, cara, m\*\*\*\*.

**Guilherme Moreira:** Hum. Mas acho que se não precisar enviar já diminui bastante o problema pra gente, né? Mas fica a nota de rodapé aí de que a gente tá enviando pra auto.

  
  

### **00:27:47**

  

**Thiago Caetano:** Alô. É o que eu falei, vocês não precisam enviar para a tá gente? Bom dia. Fala. Hoje a gente não recebe last. Ah, tudo troca de bucket ali. Desculpa, não direita,

**Guilherme Moreira:** Você tá no canal do Snake lá,

**Elisa Basbaum De Souza Vieira:** Aí se a gente enviar, tá?

**Guilherme Moreira:** pois

**Thiago Caetano:** né?

**Elisa Basbaum De Souza Vieira:** Ah, tô pensando, tá?

**Thiago Caetano:** Ah,

**Elisa Basbaum De Souza Vieira:** Já estamos mandando.

**Thiago Caetano:** tá. Ó,

**Elisa Basbaum De Souza Vieira:** Algum mal vai fazer?

**Thiago Caetano:** é porque muda,

**Guilherme Moreira:** é.

**Thiago Caetano:** muda. Não, eu acho que tipo assim, aumenta o fluxo de envio de dado do lado de vocês, pode dar mais trava na sessão, alguma coisa assim. Eh, não tem realmente não tem necessidade da gente tá recebendo isso, tá? E ele não tem necessidade de você estar enviando.

**Elisa Basbaum De Souza Vieira:** eh, aí você só a parte de home, então eu acho que a gente precisa validar aí por enquanto, a gente não tira, eu acho.

  
  

### **00:28:52**

  

**Elisa Basbaum De Souza Vieira:** Por enquanto a gente deixa enviando porque a gente precisa descobrir esse buraco onde que vai,

**Thiago Caetano:** É8.

**Elisa Basbaum De Souza Vieira:** para onde que a gente faz. E aí dando a validação de como a gente faz com home, a gente arranca tudo ou não arranca tudo?

**Guilherme Moreira:** Tá, né?

**Elisa Basbaum De Souza Vieira:** A gente vê rápido.

**Guilherme Moreira:** Eu também quero testar isso em homolog porque eu lembro de ter do comportamento mudar, dependendo de como a gente enviava isso,

**Thiago Caetano:** valor maior

**Guilherme Moreira:** mas aí eu não quero segurar aqui com detalhe de implementação,

**Elisa Basbaum De Souza Vieira:** Pessoal tá,

**Guilherme Moreira:** tá?

**Thiago Caetano:** vez

**Elisa Basbaum De Souza Vieira:** a gente manda ali para no canal. Aí, Thiago,se puder pedir pros meninos aí do lado de vocês priorizarem, responder bem a gente nesses últimos dias.

**Thiago Caetano:** eu pensei muito

**Elisa Basbaum De Souza Vieira:** Não que eles não respondam rápido, mas que agora qualquer segundo vai começar a contar.

**Thiago Caetano:** boas beleza Mandei aqui os pontos já para terminar. Fechou.

**Elisa Basbaum De Souza Vieira:** É isso aí. Seas talvez a gente se vê, senão boas férias. Te amo. Você fica quanto tempo de férias?

**Thiago Caetano:** Sei se a gente se vê duas semanas.

**Elisa Basbaum De Souza Vieira:** Quanto tempo de férias?

**Thiago Caetano:** Duas semanas.

**Elisa Basbaum De Souza Vieira:** Vai voltar. Vai tá todo funcionando já perfeitamente.

**Thiago Caetano:** Vai, vai tá tudo, todos os meus. Tchau, tchau, gente. Obrigado, viu?

**Guilherme Moreira:** Valeu, pessoal. Bom dia,

  
  

### **A transcrição foi encerrada após 00:30:17**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
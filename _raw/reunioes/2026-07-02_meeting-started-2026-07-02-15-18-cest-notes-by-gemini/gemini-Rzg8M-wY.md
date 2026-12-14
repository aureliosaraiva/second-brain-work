# **ð Observações**  

 jul. 2, 2026

## **Reunião em 2 de jul. de 2026 às 15:18 CEST**

Registros da reunião [Transcrição](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?usp=drive_web&tab=t.n6j3e67c3547) 

  
  

### **Resumo**

Reunião de alinhamento operacional sobre automação de débitos veiculares e fluxos de pagamentos integrados.  
  
**Política de débitos veiculares**  
A política de débitos impede pagamentos de parcelas atrasadas, mantendo a responsabilidade do cliente sobre débitos não vencidos. O processo atual envolve a consulta via sistema Crivo e o pagamento manual posterior.  
  
**Automação da arquitetura técnica**  
A proposta de automação visa integrar APIs diretamente aos serviços internos da Creditas. Essa mudança elimina a dependência de análise manual de documentos e reduz erros interpretativos.  
  
**Alinhamento operacional com BSP**  
Decidiu-se contatar a equipe técnica da BSP para detalhar o fluxo operacional de pagamento. O contato direto visa compreender melhor a interface utilizada e o processamento de dados.

  
  

### **Próximas etapas**

  - \[Felipe Lopes Cuore\] Enviar política débitos: Enviar a política detalhada de débitos veiculares usada pela mesa para Aurelio Saraiva.
  - \[Aurelio Saraiva\] Contatar Inaiá: Entrar em contato com Inaiá para verificar o fluxo operacional de pagamento de débitos.

  
  

### **Detalhes**

  - **Papel do time de formalização e política de débitos**: Aurelio Saraiva solicitou esclarecimentos sobre a função do time de formalização em relação a débitos veiculares, questionando se a equipe realizava apenas uma classificação ou se efetuava pagamentos ([00:00:00](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.9gofbth042ur)). Felipe Lopes Cuore explicou que a política de débitos está alinhada aos fundos da Creditas, o que impede o pagamento de casos com débitos em atraso, regra válida tanto para "AutoEquity" quanto para "AutoFim" ([00:01:56](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.s1ho36q6n5lo)).
  - **Integração com ZAPAY e processo de análise**: Felipe Lopes Cuore detalhou que, anteriormente, os analistas consultavam débitos manualmente via web service da Zapay, mas o processo foi integrado ao sistema "Crivo", que consulta as APIs automaticamente ([00:09:48](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.us92wgxuicpn)). A empresa realiza o pagamento de débitos vencidos, deduzindo o valor do montante do empréstimo concedido ao cliente, enquanto os débitos não vencidos permanecem sob responsabilidade do cliente ([00:10:44](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.5jjga3e1r8sf)).
  - **Sinalização de débitos e fluxo da BSP**: Felipe Lopes Cuore explicou que os analistas registram os débitos vencidos em uma linha do tempo e preenchem os valores no campo correspondente do MDO atual. Após a assinatura do contrato, a informação é enviada para a equipe da BSP, que consulta as APIs para realizar o pagamento dos débitos identificados como vencidos ([00:12:10](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.9csjsc9q6efp)). Este processo não é automatizado, sendo executado por um colaborador ([00:13:18](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.qyh08bjglqh5)).
  - **Regras para débitos a vencer**: Felipe Lopes Cuore esclareceu a política para débitos que ainda não venceram, mas que estão próximos do prazo. Existe uma regra de 10 dias para casos no Rio Grande do Norte; contudo, em São Paulo, devido à agilidade do processo, essa regra foi removida ([00:14:14](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.j7ar1f55mvof)).
  - **Processo de gravame**: Aurelio Saraiva questionou se o gravame do veículo poderia ser realizado com débitos pendentes. Felipe Lopes Cuore esclareceu que é possível inserir o gravame mesmo com débitos, pois o bloqueio ocorre apenas em alguns casos específicos, corrigindo a suposição inicial de Aurelio ([00:16:01](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.xklcknso6k6g)).
  - **Potencial de automação da verificação de débitos**: Aurelio Saraiva propôs a automatização da etapa de verificação e consolidação dos débitos, sugerindo que o sistema chame as APIs diretamente e organize as informações em serviços internos da Creditas, em vez de depender de análise manual de documentos ou arquivos PDF, que estão sujeitos a erros de interpretação ([00:16:56](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.dv6klt89s6xx)) ([00:21:07](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.ly7t00gmzpo4)).
  - **Arquitetura de dados e serviços de suporte**: Aurelio Saraiva sugeriu que as informações de débitos, incluindo os a vencer, poderiam ser centralizadas em um serviço de dados do veículo, enquanto o valor da proposta e os cálculos de desconto seriam associados via um serviço de proposta ([00:18:08](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.w7aue4lxgx9s)). Felipe Lopes Cuore ressaltou que a regra de decisão sobre quais débitos incluir ou não já existe no perfil "Word" (aprovação automática) e poderia ser replicada na nova arquitetura sem a necessidade de ler arquivos externos ([00:20:15](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.t3qc2f3hfsbv)).
  - **Contatos e alinhamento operacional com a BSP**: Para compreender melhor o processo de pagamento e a interface utilizada pela BSP, Felipe Lopes Cuore indicou dois contatos: André Titol (coordenador) e Inaiá (analista pleno) ([00:23:09](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.tm86ke3acqzs)). Aurelio Saraiva decidiu contatar Inaiá diretamente, pois ela possui o conhecimento prático do fluxo operacional de pagamento e da tela utilizada, facilitando o entendimento sobre como os dados de débitos chegam à equipe ([00:24:00](https://docs.google.com/document/d/17FQjSC0zfaajqQu_3JncMR-zYs_My5dBU2mRzg8M-wY/edit?ouid=108913238464406425154#heading=h.ayhdpd6ryhda)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4l2x4WoOk4GSZDIqq47NDxIUOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Reunião em 2 de jul. de 2026 às 15:18 CEST - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** Pode falar depois. Ah, boa. Deixa eu voltar aqui. Tem outro problema aqui, tá?

**Felipe Lopes Cuore:** E aí, doutor?

**Aurelio Saraiva:** E aí, cara, tudo bom, cara? Obrigado pelo tempo aí.

**Felipe Lopes Cuore:** Tudo bem? Imagina se um ponto que tá tá rolando bastante

**Aurelio Saraiva:** Eh, sim, cara, tá rolando bastante debate,

**Felipe Lopes Cuore:** debate.

**Aurelio Saraiva:** né? E eu tô pegando só as informações aqui para OK, ninguém tá chegando conclusão nenhuma e eu vou ter que tomar uma decisão por todo

**Felipe Lopes Cuore:** Claro, claro.

**Aurelio Saraiva:** mundo,

**Felipe Lopes Cuore:** Vamos lá.

**Aurelio Saraiva:** tá? Eh, eu queria que você compartilhasse um pouco comigo, tá? Eh, cara, qual que é o trabalho do time de formalização, né? Na primeira etapa de como vem débitos veiculares, né? E assim, me eh me comentaram que vocês fazem uma análise, esse paga, esse não paga, coisas assim, não entendi muito bem. Só queria dar uma double check, né,

**Felipe Lopes Cuore:** Claro.

  
  

### **00:01:56**

  

**Aurelio Saraiva:** desse desses pontos aí ou se realmente paga ou se é só classificação, né?

**Felipe Lopes Cuore:** Não, vamos lá. Eh, pera aí, chefe. Você me dá um minuto. É que aconteceu uma situação aqui na área.

**Aurelio Saraiva:** Sim.

**Felipe Lopes Cuore:** Um minuto eu já volto rapidão.

**Aurelio Saraiva:** Não, não. Beleza, beleza. Eu tô aqui no qual, tá? Só entra aí.

**Felipe Lopes Cuore:** Tá bom.

**Aurelio Saraiva:** Yeah.

**Felipe Lopes Cuore:** Rapidinho.

**Felipe Lopes Cuore:** Fala aí, doutor. Foi mal.

**Aurelio Saraiva:** Ah, tranquilo.

**Felipe Lopes Cuore:** Vamos lá.

**Aurelio Saraiva:** Pode

**Felipe Lopes Cuore:** Deixa eu te dar um contexto. A gente tem uma política de débitos que é alinhada com os fundos da Creditos.

**Aurelio Saraiva:** perfetto.

**Felipe Lopes Cuore:** Então, primeiro ponto, o fundo fala que a gente não pode pagar casos com débitos em atraso. Até aí, beleza? Então, a partir do momento que teve esse alinhamento e a assinatura do contrato com fundo, a gente fez, montou toda a política. Isso vale tanto para as duas bioss de audio, tanto autoecity quanto autofim.

  
  

### **00:09:48**

  

**Felipe Lopes Cuore:** Beleza? Eh, quando um analista recebe um lead, no antigamente ele tinha que abrir um web service da Zapay, jogar a placa lá e lá retornam todos os débitos do cliente exonerado muito tempo. Que que a gente fez? integrou eles no crivo. Então,

**Aurelio Saraiva:** Certo.

**Felipe Lopes Cuore:** quando tudo tá rodando lá no no crio, tô puxando política, o time de motores tá mandando a requisição lá paraas API, todas as outras políticas rodando, a gente recebe as informações que a gente precisa dos débitos do veículo. Show. Então, eu recebo aqui, ó, tanto nesse exemplo,

**Aurelio Saraiva:** Tá. Deixa,

**Felipe Lopes Cuore:** tem o carro aí,

**Aurelio Saraiva:** deixa eu perguntar do primeiro ponto ali,

**Felipe Lopes Cuore:** vai lá,

**Aurelio Saraiva:** política, tá? Eh,

**Felipe Lopes Cuore:** tá?

**Aurelio Saraiva:** caso tá com débito atrasado, né? Ou seja, ou seja, o fundo não aceita. O que que acontece hoje nessa,

**Felipe Lopes Cuore:** Isso

**Aurelio Saraiva:** nesse cenário? A gente rejeita aquela proposta e não dá para seguir ou fala pro cliente,

  
  

### **00:10:44**

  

**Felipe Lopes Cuore:** não,

**Aurelio Saraiva:** te vira,

**Felipe Lopes Cuore:** a gente paga não,

**Aurelio Saraiva:** paga você?

**Felipe Lopes Cuore:** a gente paga.

**Aurelio Saraiva:** Hã?

**Felipe Lopes Cuore:** A gente paga.

**Aurelio Saraiva:** Ah, tá. Então,

**Felipe Lopes Cuore:** A gente consegue pagar.

**Aurelio Saraiva:** mas mas qual é a diferença? Se se eh não, hoje eu posso pagar qualquer

**Felipe Lopes Cuore:** É que eu posso pagar qualquer um,

**Aurelio Saraiva:** um.

**Felipe Lopes Cuore:** mas eu só pago o que tá vencido.

**Aurelio Saraiva:** Ah, tá. A gente só paga o que tá vencido, mas isso não impede a gente seguir com contrato.

**Felipe Lopes Cuore:** Não, não impede.

**Aurelio Saraiva:** Ah, tá

**Felipe Lopes Cuore:** Que aí que entra a discussão. Eh, por exemplo, era muito fácil pegar todos os débitos e colocar na tela pro cliente:

**Aurelio Saraiva:** beleza.

**Felipe Lopes Cuore:** "Olha, você tá devendo 3.000 do seu carro, eu vou pagar tudo". Só que a gente teve muita fricção por causa disso. Então, o que aconteceu? A gente separou. a gente só passa pro cliente que tá vencido e aí desconta do empréstimo dele.

  
  

### **00:11:23**

  

**Felipe Lopes Cuore:** Então, por exemplo, ele vai receber 20.000, ele vai receber menos porque a gente pagou esses débitos,

**Aurelio Saraiva:** Ah, tá. E o que não e o que não tá e o que não tá vencido a responsabilidade do cliente pagar

**Felipe Lopes Cuore:** mas continua é responsabilidade dele

**Aurelio Saraiva:** ainda.

**Felipe Lopes Cuore:** pagar. Então,

**Aurelio Saraiva:** Tá beleza.

**Felipe Lopes Cuore:** ele precisa pagar até a parte que ele precisa atualizar o documento.

**Aurelio Saraiva:** Entendi. Perfeito. Entendi essa

**Felipe Lopes Cuore:** Show. Aí que que o meu que que o meu time faz?

**Aurelio Saraiva:** parte.

**Felipe Lopes Cuore:** ele abre o crio que tem as informações. Então, essa multa tá vencida, essa outra multa tá vencida e vai colocando meio que tudo num checklist ali. Eh, beleza. O licenciamento desse ano venceu, o do ano passado tá vencido. Beleza? Esse caso aqui eu tenho que incluir tudo, porque tudo já venceu. Eh, a última multa que venceu foi no começo de do mês passado, 8 de de junho.

  
  

### **00:12:10**

  

**Felipe Lopes Cuore:** Então, o que que eu faço? Coloco lá na linha do tempo todos esses débitos e a soma, o comercial passa pro cliente, olha, você tem quatro multas, num licenciamento de 2025 e de 26 atrasado. Vou pagar esses déficitos e vou descontar do que eu vou te depositar do valor líquido. O cliente fala: "Beleza, de acordo? Eh, fez isso, devolve pra gente, a gente sinaliza na linha do tempo pro time da BSP e preenche também isso num campo do MDO atual. Na este atual eu tenho uma uma etapa lá na ficha e no contrato que eu coloco a somatória desses débitos.

**Aurelio Saraiva:** Mhm.

**Felipe Lopes Cuore:** Beleza? Quando chega aí, beleza, o cliente assinou bonitinho, liberei ele para BSP,

**Aurelio Saraiva:** Угу.

**Felipe Lopes Cuore:** vamos pagar esses débitos. Então, além de desembolsar o cliente, eu preciso quitar esses débitos. Eu vou direto, a BSP vai direto nas API. Pode ser que ela puxe a placa e tenha casos sem vencer. Essa que é a discussão, porque esse caso aqui tá tudo vencido. Então a BSP seleciona tudo e quita.

  
  

### **00:13:18**

  

**Felipe Lopes Cuore:** Só que se tiver casos a vencer, a BSP precisa saber o que ela vai pagar. Por isso a nossa mensagem na linha do tempo, porque a BSP vem no nosso sistema e olha, ah, precisa pagar essa multa, essa multa, esse PVA e esse

**Aurelio Saraiva:** Tá,

**Felipe Lopes Cuore:** licenciamento.

**Aurelio Saraiva:** mas eh e mas isso é uma eh quando você fala BSP, é uma pessoa que tá fazendo isso aí ou tá sendo um processo automático hoje?

**Felipe Lopes Cuore:** Não é uma pessoa.

**Aurelio Saraiva:** é uma pessoa, mas essa,

**Felipe Lopes Cuore:** É,

**Aurelio Saraiva:** mas aí que tá aí dúvida lega aqui, tá?

**Felipe Lopes Cuore:** tá bom.

**Aurelio Saraiva:** Mas essa pessoa não poderia olhar também que tava eh que a a diretriz é é pagar só o que tava vencido e ela simplesmente ignorar. Hum.

**Felipe Lopes Cuore:** é que precisa passar meio que eles vão ter que aprender de cor nossa política, mas pode acontecer.

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** Mas como a gente não é uma política nossa, eh, é meio só tô avisando o que ele precisa fazer,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** porque ele não precisa saber a política de cores

**Aurelio Saraiva:** Tá.

**Felipe Lopes Cuore:** salteado.

**Aurelio Saraiva:** Entendi.

  
  

### **00:14:14**

  

**Aurelio Saraiva:** Aí. Beleza. Aí eu tenho uma pessoa que vai lá, pega o que tá na Z e aí realmente vai e

**Felipe Lopes Cuore:** É, entra lá.

**Aurelio Saraiva:** paga.

**Felipe Lopes Cuore:** Aí tem um um o sistema das AP que eu falei que a gente consultava anteriormente, no passado, eles entram lá e essas pessoas tem uma opção de pagamento.

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** seleciona quais são os débitos, paga esses débitos, o valor que o cliente vai receber descontra do que eu paguei e aí eu faço o

**Aurelio Saraiva:** Tá. O o que que acontece quando eu passo uma informação pro cliente?

**Felipe Lopes Cuore:** desembolso.

**Aurelio Saraiva:** Eu tenho uma uma dívida que eh que vai vencer em dois dias, por exemplo. Ou seja, quando eu for fazer o processo de de desembolso, eh, eu tenho uma eu tenho um débito vencido, que na verdade não estava vencido.

**Felipe Lopes Cuore:** Eh, eu sempre vou incluir dentro da política. A gente colocou uma regra de 10 dias, 9 dias. se vai vencer nos próximos dias,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** eu vou incluir mesmo se não tiver vencido.

  
  

### **00:15:09**

  

**Aurelio Saraiva:** Ah, tá. Então a gente não é só, então é tudo que tá vencido,

**Felipe Lopes Cuore:** É, é que a gente é o que a gente fez

**Aurelio Saraiva:** mas acho que vai vencer em 10 dias.

**Felipe Lopes Cuore:** foi, como tá um processo muito rápido, a gente só deixou essa regra pro Rio Grande do Norte,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** que aí eu não sei se par as particularidades. Eh, o único estado que a gente tá seguindo assim é o Rio Grande do Norte. Se acontecer de demorar, a BSP pode devolver, mas a gente acaba pagando porque quando a gente emitiu o contrato tava OK. Então a gente tá resguardado de quando a gente emitiu. Hoje a maior particularidade desses dias é Rio Grande do Norte. Eh,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** se eu pegar um caso de São Paulo hoje, pela agilidade do processo, a gente retirou essa regra.

**Aurelio Saraiva:** Tá, entendi. O, mas assim,

**Felipe Lopes Cuore:** O melhor com não

**Aurelio Saraiva:** o esse esse é o cenário, beleza? Aí o time o time da BSP, né,

**Felipe Lopes Cuore:** sei.

  
  

### **00:16:01**

  

**Aurelio Saraiva:** ele vai lá e paga essa dívida e ele diz assim, ó, pega o valor total ali, não sei se eles pegam o valor da dívida, né, e subtrai do valor da do desembolso do cliente,

**Felipe Lopes Cuore:** Isso,

**Aurelio Saraiva:** né,

**Felipe Lopes Cuore:** isso aí.

**Aurelio Saraiva:** e aí eles dão com isso como quitado e aí ele vai pra próxima etapa, que teoricamente é o desbosto, né? Mas isso o gravame já ocorreu antes, não? A gente não a gente não pode fazer o gravame com dívida, né? Não sei se você sabe disso.

**Felipe Lopes Cuore:** Como assim? Vamos lá.

**Aurelio Saraiva:** A gente não pode fazer fazer alteração no gravam se o veículo tiver débitos no

**Felipe Lopes Cuore:** Cordia,

**Aurelio Saraiva:** Deltrã.

**Felipe Lopes Cuore:** a gente consegue inserir o gravando.

**Aurelio Saraiva:** Consegue?

**Felipe Lopes Cuore:** É bloqueado só em algumas.

**Aurelio Saraiva:** Ah, tá, entendi. Tá, entendi. É, olhando esse fluxo aqui, eh,

**Felipe Lopes Cuore:** Так.

**Aurelio Saraiva:** me parece que dá pra gente ser 100% automatizado, né?

  
  

### **00:16:56**

  

**Aurelio Saraiva:** Porque a política ela vai analisar os vencimentos, eu consigo somar isso aí automaticamente, consigo disponibilizar o que que vai ser pago pro time da BSP de forma automática. Tecnicamente, eh, eu só teria um processo, um processo manual no processo de fazer o pagamento de fato nas API, né? Porque isso isso olhando pelo cenário que a gente ainda tá eh tá aprendendo, mas tecnicamente eu poderia chamar as API diretamente e fazer o pagamento automático também,

**Felipe Lopes Cuore:** Sim, se for configurado, se der,

**Aurelio Saraiva:** né?

**Felipe Lopes Cuore:** a gente nunca conversou sobre pagar de forma automática.

**Aurelio Saraiva:** Isso eu acho que é um cenário que a gente quer chegar em algum momento, né? Mas não é o que a gente quer agora, né?

**Felipe Lopes Cuore:** Sim.

**Aurelio Saraiva:** Por enquanto a gente eh listar os débitos, tá?

**Felipe Lopes Cuore:** Qual é o melhor caminho?

**Aurelio Saraiva:** Mas

**Felipe Lopes Cuore:** Onde eu vou pegar as informações para mostrar pro cliente? Eu mostro paraa BSP.

**Aurelio Saraiva:** isso, né? A gente vai pegar no mesmo local, né? As informações que eu vou mandar pro cliente é das API, né? Então assim, a gente não pegaria, a gente nem pegaria os dados da política, tá?

  
  

### **00:18:08**

  

**Aurelio Saraiva:** A política ela tá lá usando as API, né, para tomar uma decisão se vai ou não vai, se tem débito, né? Até ela pode trazer um consolidado, né? Mas quando a gente vai realmente puxar pro cliente, a gente realmente vai nas API, né, e pega os dados e consolida essas informações, né, e lá a gente pode já fazer a classificação, né, do que que é importante, o que que não é importante para ser colocado no nos débitos, né?

**Felipe Lopes Cuore:** É só teria que ver onde que vai ficar a informação, né? Não sei se vocês já

**Aurelio Saraiva:** Não. Sim. Aí a gente tem o backoffice,

**Felipe Lopes Cuore:** sabem.

**Aurelio Saraiva:** né? Ali, eh, assim, teoricamente as informações ficariam dentro de uns serviços que a gente tem, né? Dois, né? É um que guarda informações do veículo, né? Então, lá teria centralizado todos os débitos do veículo, incluindo os débitos eh a vencer, né? que a ZAP trouxe, né? Eh, e a gente tem um outro serviço que guarda a proposta que tem vínculo com a vínculo com a com o veículo, né?

  
  

### **00:19:12**

  

**Aurelio Saraiva:** Então a gente consegue associar porque na proposta eu tenho o valor da solicitado pelo

**Felipe Lopes Cuore:** Ja.

**Aurelio Saraiva:** cliente toda a parte de price, né, de de valores e eu poderia ter a informação do o saldo de débito, né, para ser usado para para determinar qual que é o valor ser pago, né, porque eu posso subtrair os valores dali já.

**Felipe Lopes Cuore:** teria que só é o o grande problema quando tem débito e q e com vários valores,

**Aurelio Saraiva:** Não é que a gente tá tratando de de um cenário específico,

**Felipe Lopes Cuore:** É,

**Aurelio Saraiva:** né, que aí é casa interna,

**Felipe Lopes Cuore:** então

**Aurelio Saraiva:** né, e o IQ interno, né, aí tem o IQ externo,

**Felipe Lopes Cuore:** é o externo também, mas assim,

**Aurelio Saraiva:** né,

**Felipe Lopes Cuore:** dependendo se é o externo ou interno, como são mais valores, separa no sistema hoje. Eh, só teria que chegar separado também os valores para BSP.

**Aurelio Saraiva:** não, tranquilo. É, o meu ponto é que é que talvez a gente não precisa dessa etapa, a gente consegue automatizar essa etapa de de verificação, sabe, teoricamente,

**Felipe Lopes Cuore:** Ó, vou eu vou falar o

**Aurelio Saraiva:** né?

  
  

### **00:20:15**

  

**Aurelio Saraiva:** E a a etapa de pagamento ainda tem que ser manual por enquanto,

**Felipe Lopes Cuore:** que

**Aurelio Saraiva:** né? A gente não quer automatizar um processo que a gente não tem 100% de certeza, né? Ainda, né? Mas eh a etapa de checagem me parece que ela é ela é muito

**Felipe Lopes Cuore:** é ó,

**Aurelio Saraiva:** simples, né?

**Felipe Lopes Cuore:** vou te vou te dar um exemplo. o perfil Word, que é a aprovação automática, ela já tem a leitura das regras do que a gente inclui e não inclui, já existe. Eh, só teria que replicar,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** eu não sei como eu penso num agente para pegar, por exemplo, nesse nesse arquivo, só que aí o grande problema na nova arquitetura não tem esse arquivo.

**Aurelio Saraiva:** Que arquivo?

**Felipe Lopes Cuore:** O crio foi o

**Aurelio Saraiva:** Ah, não. É que a gente não precisa do cri, né?

**Felipe Lopes Cuore:** ponto.

**Aurelio Saraiva:** A gente bate nas AP, né, para pegar.

**Felipe Lopes Cuore:** Mas vocês vão bater direto.

**Aurelio Saraiva:** A gente passa direto na Zap aí. Sim,

  
  

### **00:21:07**

  

**Felipe Lopes Cuore:** É porque eu sei que aqui essa integração é com criva. Eu não sei como que vocês vão montar

**Aurelio Saraiva:** isso. A gente tem um componente interno nosso, acreditas, tá?

**Felipe Lopes Cuore:** isso.

**Aurelio Saraiva:** Que ele se comunica com a com a Z API. Esse mesmo componente é usado tanto pelo cri quanto pelo nossos sistemas internos, né? Então,

**Felipe Lopes Cuore:** Então,

**Aurelio Saraiva:** eh é que aí vai o processo, aí a gente tem outro caminho, né, para chegar, né?

**Felipe Lopes Cuore:** beleza.

**Aurelio Saraiva:** Então a ret não precisa do do arquivo porque o arquivo, né, se eu tiver que ler esse arquivo aqui, né, eu posso cometer erros, né, porque porque ele é um PDF, né, teoricamente, né? Ou seja, né,

**Felipe Lopes Cuore:** É,

**Aurelio Saraiva:** eu tô ali,

**Felipe Lopes Cuore:** agora se

**Aurelio Saraiva:** eu tô interpretando, pega o valor ali, interpreta,

**Felipe Lopes Cuore:** você

**Aurelio Saraiva:** mas aí eh eu tenho dois números, um do lado do outro, ele interpreta com um número diferente, né?

**Felipe Lopes Cuore:** é, acaba sendo mais simples assim, se você receber a informação, conseguir separar o que tá vencido, o que não tá vencido e conseguir colocar ela num num campo em que

  
  

### **00:22:06**

  

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** você avisa o cliente e avisa o a BSP.

**Aurelio Saraiva:** Show.

**Felipe Lopes Cuore:** Se você quiser,

**Aurelio Saraiva:** Uma outra informação rapid.

**Felipe Lopes Cuore:** eu te mando a política. Aí tem, eu tenho, eu,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** eu tinha até mandado pro, pro Edu na época, eu vou te mandar detalhado, tá?

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** Eh, a política que a gente segue na mesa, que o time pega e vai fazer a leitura. Então aqui tá mais uma parte do time entender, mas a regra é simples. Licenciamento venceu é para incluir. Se o IPVA venceu, aí é o importante, se o IPVA do ano atual venceu,

**Aurelio Saraiva:** Ja.

**Felipe Lopes Cuore:** eu tenho que considerar vencido apenas na última cota do parcelamento. Mas assim, se for incluir tudo, beleza. É, acho que é é uma questão de conversar,

**Aurelio Saraiva:** Uhum.

**Felipe Lopes Cuore:** mas as regras são essas daqui. A política que a gente utiliza, isso na mesa é são essas

**Aurelio Saraiva:** Não, tranquilo. Aí a política eu acho que aí a gente consegue automatizar, né?

  
  

### **00:23:09**

  

**Aurelio Saraiva:** Tipo,

**Felipe Lopes Cuore:** aqui.

**Aurelio Saraiva:** qual que é o vencimento, qual que é o prazo, 10 dias? Isso eh se é Rando do Sul, a gente faz tal coisa diferente, a gente consegue transportar isso, né, de um processo automatizado, né?

**Felipe Lopes Cuore:** jogou no cloud, ele faz, eu acho,

**Aurelio Saraiva:** Sim, com certeza.

**Felipe Lopes Cuore:** jogar essas regras aqui,

**Aurelio Saraiva:** Então,

**Felipe Lopes Cuore:** falar como quer implementar, ele dá dá

**Aurelio Saraiva:** sim, mas cara,

**Felipe Lopes Cuore:** sugestão,

**Aurelio Saraiva:** uma outra dúvida rapidinho, eh, quem que eu posso falar lá em PSP que faz o pagamento?

**Felipe Lopes Cuore:** tá? Você pode falar com, vou te mandar lá, eh, André Titol e Inara.

**Aurelio Saraiva:** Ah, o Titã quem Yara não,

**Felipe Lopes Cuore:** E a Iná, não sei se já conversou com ela,

**Aurelio Saraiva:** o Tol tá offline

**Felipe Lopes Cuore:** a Inaiá é a pleno. Eh,

**Aurelio Saraiva:** até.

**Felipe Lopes Cuore:** a a Inaiá ela é pleno, ela sabe como funciona o fluxo operacional e o Titol é o coordenador lá. Então, acho que fica mais fácil.

  
  

### **00:24:00**

  

**Felipe Lopes Cuore:** Você tem as duas visões

**Aurelio Saraiva:** Ah, tá perfeito.

**Felipe Lopes Cuore:** ali.

**Aurelio Saraiva:** Mas a a quem paga mesmo é na oitol,

**Felipe Lopes Cuore:** É,

**Aurelio Saraiva:** ele é o Ah,

**Felipe Lopes Cuore:** o quem paga é o analista é é o é o próprio analista, seja o pleno júnior lá. Então,

**Aurelio Saraiva:** tá tá legal.

**Felipe Lopes Cuore:** quem sabe o fluxo de pagamento são

**Aurelio Saraiva:** Eu acho que eu vou falar com com Inaiá aqui,

**Felipe Lopes Cuore:** eles.

**Aurelio Saraiva:** porque é mais fácil eu falar direto com quem paga no fluxo do que, nesse caso, com quem coordena.

**Felipe Lopes Cuore:** É, eu acho que é até legal você ver onde que ela recebe a informação.

**Aurelio Saraiva:** Isso é, eu queria ver a tela, o que que acontece ali,

**Felipe Lopes Cuore:** Isso aí. Isso ela vai ter tranquilamente,

**Aurelio Saraiva:** onde que ela cessa fechou?

**Felipe Lopes Cuore:** ela paga de boa. Você pode até acho que pegar o débito,

**Aurelio Saraiva:** Então,

**Felipe Lopes Cuore:** onde que ela recebe o débito, separado do IQ, tipo assim, só para você já ter uma base, mas ela te mostra tudo.

**Aurelio Saraiva:** tá, fechou. Então, valeu,

**Felipe Lopes Cuore:** Beleza?

**Aurelio Saraiva:** Felipe,

**Felipe Lopes Cuore:** Então,

**Aurelio Saraiva:** muito obrigado pelas explicações aí.

**Felipe Lopes Cuore:** imagina o que você precisar, você me dá um Tor.

**Aurelio Saraiva:** Ciao.

  
  

### **A transcrição foi encerrada após 00:24:57**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
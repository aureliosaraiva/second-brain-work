# **ð Observações**  

 ago. 3, 2026

## **Pressure test refluxos**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [Pressure test refluxos](https://calendar.google.com/calendar/event?eid=NHRrcTEyMm5kOGM4Zm1taG1mbzg1ODlqY2ogbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?usp=drive_web&tab=t.kan6c0tl6pk1) 

  
  

### **Resumo**

A reunião estabeleceu a arquitetura de originação com foco no sucesso operacional dos fluxos de testes.  
  
**Arquitetura e Fluxos**  
A equipe definiu a arquitetura de originação e a abrangência dos testes agnósticos a canal. O objetivo é resolver quase 100 por cento dos fluxos de retorno.  
  
**Estratégia de Testes**  
A priorização de consultores comerciais reduz riscos técnicos e complexidade na alteração de dados. Testes de decisões assistidas aguardam confirmação de equipe e prazo.  
  
**Restrições de Experiência**  
Foi decidido manter a limitação atual na escolha de parcelas pois o problema reside na interface, não no backend. A solução de usabilidade será desenhada posteriormente.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Verificar fluxo linear: Verificar se o time concluiu os testes automáticos do fluxo linear de esteira conforme o cronograma original de 10 de julho.
  - \[Eduardo Maçan\] Validar decisões assistidas: Confirmar se o time está preparado para realizar os testes de decisões assistidas e estabelecer uma data para a conclusão da execução.
  - \[Eduardo Maçan\] Agendar testes de refluxo: Definir uma data para realizar os testes de refluxo de alteração de dados no framework de arquitetura e mapear os casos de uso necessários.

  
  

### **Detalhes**

  - **Contexto e Decisões Prévias**: Marcos Masuchi, Eduardo Maçan e Aurelio Saraiva revisaram o escopo da discussão sobre a jornada de consideração. Foi estabelecido que o foco atual é a arquitetura de Autoequity e originação, deixando a jornada de consideração de seguros como um tema separado, conforme decidido anteriormente com Sérgio e Ricardo ([00:04:01](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.fni9ohtsnuff)).
  - **Objetivo do Pressure Test**: O objetivo principal é garantir que a nova arquitetura de originação resolva quase 100% dos fluxos de retorno, conhecidos como refluxos. Caso existam casos não resolvidos, a equipe deve dar visibilidade a esses pontos e criar um plano de ação para as correções necessárias ([00:05:51](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.kj61ndkdz877)).
  - **Estrutura dos Testes**: Os testes estão organizados em três níveis: o fluxo linear (conclusão prevista para 10 de julho), o fluxo de decisões assistidas e os refluxos de alteração de dados ([00:09:31](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.6mopwgxbrp9l)) ([00:20:55](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.gioiglcvtixy)). Embora a equipe já tenha colhido resultados iniciais, incluindo a identificação de um bug no orquestrador em produção, o progresso foi impactado pelas férias do engenheiro responsável pelo projeto ([00:08:25](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.d81x2ubfya50)) ([00:22:04](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.39iy45l842a1)).
  - **Decisões Assistidas**: Foi discutido o nível de testes focado em decisões assistidas, que ocorrem quando as ferramentas automáticas não são conclusivas, como em casos de documentos ilegíveis, exigindo intervenção humana ([00:09:31](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.6mopwgxbrp9l)). Marcos Masuchi solicitou a confirmação da preparação da equipe para executar esses testes e o prazo para sua conclusão ([00:18:52](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.k3kvsweopmyu)).
  - **Refluxos de Alteração de Dados**: Aurelio Saraiva destacou que, para o nível de teste relacionado à alteração de dados, a abordagem inicial deve priorizar a resolução via consultor comercial. Essa estratégia visa reduzir a complexidade técnica e o risco de abandono da jornada pelo cliente, que aumentaria com uma implementação direta de autosserviço neste estágio ([00:14:59](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.5x82qc8lvn5y)) ([00:17:08](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.mgdw3q2gdfvi)).
  - **Testes Agnósticos a Canal**: A equipe definiu que a bateria de testes na arquitetura de originação deve ser independente do canal utilizado. Isso implica que, se o framework de regras funcionar para o consultor comercial, ele também será validado para o cliente no autosserviço e para agentes conversacionais, permitindo que o desenvolvimento técnico prossiga mesmo antes da habilitação de todos os canais ([00:20:04](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.osgvptx5dwnz)).
  - **Flexibilização de Parcelas**: Marcos Masuchi levantou a preocupação sobre a incapacidade atual de permitir que o cliente escolha o valor exato da parcela. Aurelio Saraiva esclareceu que, embora o motor de cálculo consiga simular cenários próximos ajustando prazos e valores, a restrição é de interface e experiência do usuário, não uma limitação do backend ([00:23:08](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.qx2tphkuf44)) ([00:27:20](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.t9lhov2wslsz)).
  - **Próximos Passos**: Marcos Masuchi finalizou a reunião solicitando que a equipe confirme a conclusão dos testes do fluxo linear, forneça uma atualização sobre o status dos testes de decisões assistidas e estabeleça uma data para o início dos testes de refluxo de alteração de dados ([00:18:52](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.k3kvsweopmyu)) ([00:22:04](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.39iy45l842a1)). Além disso, será necessário colaborar com Carol para desenhar a solução de usabilidade específica para a flexibilização de parcelas pelo cliente ([00:25:06](https://docs.google.com/document/d/1hwt2o1Y2lMtgjeEUnpjMWJpOgcSsJKL7ZhKjQFHikr8/edit?ouid=108913238464406425154#heading=h.41cs7ojsor0f)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=aZwVvpT0PFNu1FFogzl4DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 3, 2026

## **Pressure test refluxos - Transcrição**

### **00:00:00**

  

**Eduardo Maçan:** M. Ok. Opa.

**Marcos Masuchi:** Так.

**Eduardo Maçan:** Eu não. Bom dia.

**Marcos Masuchi:** Bom dia.

**Eduardo Maçan:** Bom dia. Tudo certo?

**Marcos Masuchi:** Beleza?

**Eduardo Maçan:** Beleza.

**Marcos Masuchi:** Tudo bem? Tranquilo,

**Eduardo Maçan:** Tudo.

**Marcos Masuchi:** cara. Cara, o o Aurélio tá de férias,

**Eduardo Maçan:** Ele ele voltou hoje.

**Marcos Masuchi:** né?

**Eduardo Maçan:** Eh, você quer que de repente ele acabou de mandar uma mensagem para mim, de repente eu puxo ele para cá.

**Marcos Masuchi:** Perfeito.

**Eduardo Maçan:** por acaso.

**Marcos Masuchi:** Se ele puder participar,

**Eduardo Maçan:** Deixa eu deixa eu checar para ele se com ele se se

**Marcos Masuchi:** tá ótimo.

**Eduardo Maçan:** ele eh pode mandar aqui.

**Marcos Masuchi:** Beleza.

**Eduardo Maçan:** Tem um papo com azul que agora se você puder entrar. Próxima já. Vamos embora.

**Marcos Masuchi:** Show. Aí a Gabi, ela tinha um negócio também de manhã que ela não ia poder. A Tati acho que é menos necessária nessa conversa.

**Eduardo Maçan:** Угуm.

**Marcos Masuchi:** na lua até seria legal, mas eu acho que não é o cor da o cor da discussão ali, seria seria mais para aquele ponto que ela colocou sobre o sobre a flexibilização da das parcelas.

  
  

### **00:04:01**

  

**Marcos Masuchi:** Mas o que a gente tinha combinado aqui era só retomar, né, o o da da onde veio a discussão.

**Eduardo Maçan:** Угуm.

**Marcos Masuchi:** A gente a gente tava discutindo eh implantar jornada de consideração em autoequit em seguros. Aí a gente teve uma discussão com o Sérgio no dentro do Agent Sales, onde ele a gente decidiu ali com Sérgio e com Ricardo que a gente não se preocuparia com jornada de consideração em auto equit apenas em insurance. E aí a discussão em autoequit ficou dentro do escopo de garantir. E aí,

**Eduardo Maçan:** Exato.

**Aurelio Saraiva:** E aí, tudo bom, gente?

**Marcos Masuchi:** tudo bem?

**Aurelio Saraiva:** Tudo bom? Minha internet tá bem ruim, tá? Então vou desligar a câmera aqui.

**Marcos Masuchi:** Tá no Brasil, cara.

**Aurelio Saraiva:** Tô no Brasil,

**Marcos Masuchi:** Olha aí.

**Aurelio Saraiva:** tô no em Floripa e a internet do RBMB descobri que é uma bosta.

**Marcos Masuchi:** Boa. Show de bola, cara. Legal. Você tá,

**Eduardo Maçan:** Achei engraçado.

**Marcos Masuchi:** mas você tá com

**Eduardo Maçan:** Desculpa, mas eu não posso deixar de notar que eu achei engraçada a interação assim, olhando de fora, né?

  
  

### **00:04:50**

  

**Marcos Masuchi:** hã.

**Eduardo Maçan:** Eh, aí pessoal, eu vou desligar a câmera que a minha câmera tá a minha internet tá ruim. Você tá no Brasil? Dá impressão assim que, tipo, quando ele tava na Espanha, a internet era boa, agora que ele tá no Brasil a internet

**Aurelio Saraiva:** Ah, sim.

**Eduardo Maçan:** ruim.

**Aurelio Saraiva:** Mas não é a situação, só a situação do BMB que é meio

**Eduardo Maçan:** É, não,

**Aurelio Saraiva:** ruim.

**Eduardo Maçan:** mas eu achei engraçado porque eu tava assistindo de fora por instante.

**Marcos Masuchi:** Boa.

**Eduardo Maçan:** É.

**Marcos Masuchi:** Mas você tá ouvindo, né, Aurélio? Você tá só sem a câmera aí.

**Aurelio Saraiva:** Sim, tô ouvindo.

**Marcos Masuchi:** Tá beleza. Não, deixa eu voltar aqui então.

**Aurelio Saraiva:** Ja.

**Marcos Masuchi:** Qual qual que era o contexto dessa conversa aqui? Ah, a gente vinha conversando sobre jornada de consideração, tanto para autoequity como para seguros. Aí teve uma uma discussão no no lab de agent sales há umas duas ou três semanas, aonde a gente decidiu, né, junto ali com o Sérgio e com Ricardo, que a gente focaria só em jornada de consideração para seguros e que no caso de autoequit seria a discussão focada na na arquitetura, né?

  
  

### **00:05:51**

  

**Marcos Masuchi:** Aí o ponto de de o tudo que a gente ficou ali era garantir, então, que no caso de Autoequid do equid, que a jornada, que a nova arquitetura que tem relação com a originação, a gente consiga resolver quase que 100% dos refluxos ali.

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** E o que a gente não conseguiu resolver, dar visibilidade para isso e montar um plano de ação para resolver. Aí a discussão que a gente teve na última reunião, que eu acho que o Aurélio participou foi: "Ah, não, Aurélio não tava, né,

**Eduardo Maçan:** Acho que não.

**Marcos Masuchi:** na a gente trouxe esse tema no comitê de de liderança de Prodtec, Aurélio na semana retrasada,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** se eu não me engano. E aí o ficou essa essa discussão lá, né, de garantir que de fato a gente faça esse pressure test. É isso que eu queria entender com vocês aqui, se a gente já fez esse press teste de fato. E surgiram alguns casos específicos ali na discussão trazidos ali, por exemplo, pela Nalu e pela Gabi, que o cliente hoje ele não consegue eh adequar, né? Se ele pede a parcela que ele quer pagar, a gente não consegue fazer isso hoje.

  
  

### **00:06:56**

  

**Marcos Masuchi:** O nosso nosso nossa simulação e nossos componentes não estão aptos para isso. Comat aqui, né? um um agente conversacional ele consegue, porque um agente conversacional ele simula infinitas parcelas possíveis, então ele chega numa parcela muito próxima porque ele vai ajustando os o valor a ser desembolsado, né? Isso. A Sierra, por exemplo, ela tá fazendo isso,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** não chega na parcela exata que o cliente pediu, mas ele consegue ir simulando ali e achar uma parcela mais próxima possível. Então, o papo aqui hoje era isso. É, é, eu queria entender o que a gente já fez de fato de pressure test documentado. Até acho que era importante, talvez vocês já tenham mostrado pro Ricardo isso, tá? Mas se a gente não mostrou, a gente voltar para ele com uma lista, falou: "A gente fez o pressure test desses casos aqui e todos passaram ou enfim, ficou ficou algum caso de fora e o que a gente deveria fazer para para ajustar.

**Eduardo Maçan:** Äh O, até eu tava comentando com com Aurélio agora a pouco, né, quando ele me saudou hoje pela manhã dizendo que tinha voltado. a gente fez, a gente tá fazendo os pressure tests da, não das alterações de dados ainda, até porque a gente tá trabalhando nisso agora nesse, eh, nesse momento lá com o time, mas a a gente fez e pegou em produção um bug do orquestrador que tava deixando tava deixando uma pessoa passar para uma próxima fase, mesmo quando tava sendo negada.

  
  

### **00:08:25**

  

**Eduardo Maçan:** não era nenhum problema, porque a próxima fase derrubava essas pessoas, mas a gente já começou a pegar colher resultados do pressure teste que a gente tá fazendo. A gente ainda não começou a fazer os pressure tests que são decorrentes dessas alterações mais drásticas

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** do tipo mudar completamente o plano, etc. Porque hoje esse cenário ainda não ainda não existe. Ele tá contemplado para existir, mas a gente tá trabalhando em agora nisso. Então assim,

**Marcos Masuchi:** Mas a gente boa,

**Eduardo Maçan:** a gente tem tem um roadmap ali do de pressure test pra gente.

**Marcos Masuchi:** mas mas tem uma palavra muito importante que eu que eu não mencionei na minha fala que é horário abrir para você falar aí também que é refluxos,

**Eduardo Maçan:** Eu

**Marcos Masuchi:** né? Então no fundo é o pressure test dos refluxos. Se a gente já executou, se a gente tem um plano para executar.

**Aurelio Saraiva:** Eh, eu não sei se o pessoal com já executou, tá, mas que eu voltei hoje, preciso verificar se o teste que eles fizeram incluía refluxo ou não, tá?

**Eduardo Maçan:** acredito que não, Aurélio, porque assim, a gente fez essa apresentação aqui. Acho que o Mazuki não tava no dia que a gente fez lá pro pro Ricardo.

  
  

### **00:09:31**

  

**Eduardo Maçan:** Tem assim, eh, a gente tinha feito e criado a estrutura do do dos testes automáticos, né? A gente tava trabalhando no que a gente chamou de testes desse fluxo linear. Tipo, a gente tem a a sequência ideal ali, sendo que ele não é tão linear assim,

**Marcos Masuchi:** Ja.

**Eduardo Maçan:** porque tem uma série de fases que podem ser paralelizadas ou feitas fora de uma ordem, mas é um teste indo do começo até o fim. O que a gente ainda ia fazer é trabalhar nesses no pressure test dos refluxos de decisões assistidas, quando uma eh em todos os cenários em que uma decisão assistida pode interromper o

**Marcos Masuchi:** Certo.

**Eduardo Maçan:** processo, como é que o orquestrador tá lidando com isso, né?

**Marcos Masuchi:** Que que é?

**Eduardo Maçan:** Eh,

**Marcos Masuchi:** Desculpa, que que é uma decisão assistida?

**Eduardo Maçan:** se decisão assistida é quando alguma etapa do do processo do self service eh ela não é conclusiva pelas ferramentas automáticas, tipo, sei lá, vou inventar um aqui, o documento ficou borrado demais e não deu para avaliar se ele tava OK ou não. Isso cai para um humano avaliar.

**Marcos Masuchi:** Так.

**Eduardo Maçan:** E aí assim, isso vai ter, isso é uma etapa e é um tipo de de step dentro do processo como um todo.

  
  

### **00:10:44**

  

**Eduardo Maçan:** Aí o que que acontece quando um humano recusa, quando um humano diz que tá OK, quando um humano eh eh diz que não tá OK e tem que refazer uma uma etapa.

**Marcos Masuchi:** Mhm.

**Eduardo Maçan:** Isso é o que ia ser o próximo passo que a gente ainda não começou. E o step final são os refluxos de alteração de dados, que aí inclui esse tipo de coisa, né? Tipo, se a pessoa falar assim, ó, vamos dar a garantia, aí a gente tem que testar se fazer o pressure teste para ver se o orquestrador se tá tá

**Marcos Masuchi:** Sim.

**Eduardo Maçan:** jogando ela para pro momento ideal lá para refazer entrar a garantia, essas coisas. Então assim, são quatro níveis aqui, quer dizer, eh três, né? Na verdade, e a gente, eu diria que o talvez já esteja em don aqui esse fluxo linear e a gente esteja começando a mover para fazer a os refluxos de os os testes de refluxo de com as decisões

**Marcos Masuchi:** Legal.

**Eduardo Maçan:** existidas.

**Marcos Masuchi:** O que eu quer?

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Fala aí,

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** Or.

**Aurelio Saraiva:** não, só comentar que eh eh tipo para fazer os refluxos, a gente precisaria de algumas bases ainda, né, e que ela já foram construída, né, o time teoricamente agora ele já consegue trabalhar nisso,

  
  

### **00:11:58**

  

**Marcos Masuchi:** Ла.

**Aurelio Saraiva:** né? M. Mas acho que tem mais fasezinha aí que tem que primeiro seguir o linear,

**Marcos Masuchi:** Boa.

**Aurelio Saraiva:** né, para depois seguir o refluxo, né, eh,

**Marcos Masuchi:** Nossa,

**Aurelio Saraiva:** até que ter que mapear um pouquinho detalhe o que que a gente vai querer chamar de refluxo,

**Eduardo Maçan:** É

**Marcos Masuchi:** volta na tela aí.

**Aurelio Saraiva:** né? Refluxo endereço, refluxo documento,

**Marcos Masuchi:** Sim, boa.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Eh,

**Eduardo Maçan:** que eu volte aqui,

**Marcos Masuchi:** vol, volta à apresentação, cara, por favor.

**Eduardo Maçan:** tá?

**Marcos Masuchi:** Boa. O que eu entendo aqui é que o o dois e o três eles, o dois é o fluxo linear, eu acho que é o teste da nossa esteira em si,

**Eduardo Maçan:** Isso é

**Marcos Masuchi:** né? É o teste da esteira. Perfeito. Seria legal depois confirmar eh se o time já fez esse já conseguiu concluir esse aí entre três e quatro. O três, na minha visão, que que obviamente a gente tem que fazer os dois, tá? Mas só pra gente separar bem aqui em dois assuntos distintos.

  
  

### **00:12:45**

  

**Marcos Masuchi:** O três tem relação já quando o cliente tomou uma decisão de que ele vai de que ele vai originar e ele tá inclusive mandando documentação já e aí a documentação dele e tal. Então, então eu eu acho que o três é mais parecido com o dois mesmo, que é um teste também da nossa da nossa esteira. O quatro, eu acho que esse se conecta mais ao tema da consideração em si, porque o quatro é quando o cliente pede massa, como você colocou, para alterar um dado, alterar garantia, alterar, sei lá, composição da renda ou ele esqueceu que ele tinha quitado o,

**Eduardo Maçan:** Isso.

**Marcos Masuchi:** achou que não tinha quitado, mas na verdade quitou o carro. Então, acho que o quatro tem mais conexão com que a gente com que a gente tá falando aqui. Então, seria importante aqui, cara, a gente primeiro entender o o se a gente tá preparado já para rodar o três e o quatro e quando que a gente consegue e confirmar, né, se a gente de fato já fez o dois e quando que a gente consegue concluir o três e o quatro, porque o trê o três e o quatro eles e aí, desculpa, só eu queria também pedir pedir um uma um esclarecimento de vocês aí. Executar o três, eu entendo que ele é importante também até pro nosso processo de de ganho de escala na nova arquitetura, né?

  
  

### **00:13:51**

  

**Marcos Masuchi:** Então eu entendo que o três ele também é importante por conta disso. Embora o quatro ele é, na minha visão, ele é mais importante para essa discussão de consideração que a gente tá tendo, porque se a gente efetua o teste do quatro e descobre que, cara, vamos por hipótese, a gente não consegue resolver o quatro, ele pode inclusive mudar a forma como a gente tá olhando para esse processo da consideração e autoepe equity, tá? que a gente despriorizou agora, mas não sei se a gente,

**Eduardo Maçan:** Eu

**Marcos Masuchi:** imagina que a gente faça o quatro e descubra que a gente não consegue resolver nenhum desses refluxos de novo, por hipótese. Isso mudaria mudaria, na minha visão, a a nossa nossa leitura desse desse tema.

**Eduardo Maçan:** eu preciso só entender com eles eh de novo eh o quanto a gente tá já preparado para rodar os o quatro, porque assim, eu entendo que idealmente você deveria montar os cenários e fazer os testes antes de implementar. Então assim, se a gente já tá,

**Marcos Masuchi:** Sim.

**Eduardo Maçan:** como Aurélio disse, com toda a infraestrutura, todas as bases prontas, eh, a gente pode tentar abordar esse caminho, porque a gente ainda não, eh, acho que a gente não começou ainda a trabalhar na, quer dizer, eu acho que a gente começa esse trimestre, não Yeah.

  
  

### **00:14:59**

  

**Eduardo Maçan:** certeza se eles já estão atacando a alteração de dados, né? Porque a alteração de dados é o que vai ser coberta por esses testes de

**Aurelio Saraiva:** Eh, eu acho assim,

**Eduardo Maçan:** refluxo.

**Aurelio Saraiva:** dificilmente a gente tem mapeado o item quatro, tá? Eh, se tiver, tá bem alto nível, né? Eh, em alguns casos muito pontuais, porque assim, parte muita desse alteração de dados é resolver com o comercial, tá? E a gente deve trazer o comercial aqui para ajudar a resolver, por, né? Eh, o fluxo de permitir o cliente, tá, editar os dados. Eu sei, eu sei que a gente tá olhando pro caso do chatbot também, tá? Mas olhando pelo time, tá olhando pra parte de web, tá? Eh, eh, permitir com que o cliente edite uma série de dados aqui e consiga brincar com fluxo, né? Envolveria uma complexidade de lead form bem alta, né? Eh, então a gente deve ir pelo caminho do comercial, conseguindo digitar os dados. Claro, o orquestrador consegue validar o cenário, né?

  
  

### **00:16:06**

  

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** mas eh o pessoal tá olhando muito por esse ângulo ainda nesse momento,

**Eduardo Maçan:** É, inclusive assim,

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** a ideia eh reforçando o que eu AR disse, né, que a gente quer que viabilizar o maior número de leades dentro da nova arquitetura possível e de eh assinaturas de contrato.

**Marcos Masuchi:** Ja.

**Eduardo Maçan:** Então assim, hoje quem viabiliza isso não é o autoserviço, é o consultor do comercial e o consultor de formalização. Então a gente tem que atacar esse caminho aqui se a gente quiser virar arquitetura no final do ano, sabe? Por isso que essa essa esse caminho que o Aurélio descreveu,

**Marcos Masuchi:** Sì.

**Eduardo Maçan:** primeiro vamos fazer de uma maneira que o não seja o cliente se autosservindo e alterando, mas seja o comercial, porque a gente atende os dois propósitos, tanto de atender o o refluxo de uma maneira simples, quanto de tombar arquitetura, né, para os leitos arquitetura.

**Marcos Masuchi:** Perfeito. Deixa eu repetir só para ver se eu entendi aqui,

**Eduardo Maçan:** M.

**Marcos Masuchi:** Aurélio. O a gente vai fazer o quatro, só que a gente precisa ainda mapear exatamente os casos de uso.

  
  

### **00:17:08**

  

**Marcos Masuchi:** A primeira fase vai ser uma resolução assistido com pelo consultor. E aí a segunda fase seria colocar isso no aos serviço.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Tô falando especificamente do quatro,

**Aurelio Saraiva:** Isso. Isso. Aham. num segunda fase seria seria colocado via al serviço,

**Marcos Masuchi:** não.

**Aurelio Saraiva:** tá? É, é que aí tem que explorar um pouquinho mais, né?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Aí é um trabalho ali junto com Decker, né? É mais complexo porque são inúmeras IP para eles conseguir manipular também, né?

**Marcos Masuchi:** Ah, você tá falando a auterviço, um agente, né? Tá.

**Aurelio Saraiva:** Isso,

**Marcos Masuchi:** É que poderia ter autosserviço na tela também.

**Aurelio Saraiva:** agente é aí na tela aí eh a Carol vai ter que resolver ali o como que permite criar esse fluxo, né, sem eh sem o cliente abandonar a jornada, né, porque quanto mais coisas eu peço, mais opção eu dou pro cliente. É, a probabilidade dele abandonar a jornada. altíssima, né?

**Eduardo Maçan:** É, aí a gente vai ter

  
  

### **00:18:02**

  

**Aurelio Saraiva:** Por isso que a gente coloca o consultor comercial ali,

**Eduardo Maçan:** que

**Aurelio Saraiva:** né? Porque consultor comercial do telefone resolve todo o problema e avança, né?

**Eduardo Maçan:** E aí também tem a questão da complexidade do avanço que a gente vai precisar fazer em cada componente para permitir essa alteração. né? Bom, é isso que você falou,

**Marcos Masuchi:** Mas é isso que a gente quer testar.

**Eduardo Maçan:** né?

**Marcos Masuchi:** É que esse ponto falou é justamente que a gente quer testar. Porque assim, ó, tem três, vamos falar do do eu vou isolar ali o

**Eduardo Maçan:** Acho que a complexidade tá só na interface,

**Marcos Masuchi:** quatro.

**Eduardo Maçan:** na minha opinião, tá? Uma vez que a que o framework de regras e tal está funcionando,

**Marcos Masuchi:** Então,

**Eduardo Maçan:** como é que a gente expressa esse poder pro cliente sem fazer um drop

**Marcos Masuchi:** mas então perfeito, perfeito. Eu vou chegar lá. Deixa, deixa eu só vou até até falar aqui para para que vocês vão checando seu, se eu entendi. Vamos deixar isolado três ali. Primeiro você aí,

**Eduardo Maçan:** No.

**Marcos Masuchi:** Marcel já fazer alguns combinados aqui com você.

  
  

### **00:18:52**

  

**Marcos Masuchi:** O dois você checar com o time se eles conseguiram concluir, só pra gente saber aqui se foi feito ou não, tá? Que você que você falou que tava doing e aí a gente precisa confirmar se foi feito. Aí o três é um é um pressure test que a gente precisa fazer também, que é decisões assistidas. Aí para esse eu gostaria que você confirmasse também se a gente tá preparado para fazer já e quando que o time consegue concluir a execução desse do três. E aí vamos falar especificamente do quatro que é o que que tem mais relação com a discussão aqui de consideração na na nossa visão aqui. O quatro acho que são duas coisas. uma a gente testar se a arquitetura, se o framework de arquitetura responde a essas alterações. Aí eu queria maçã que você também trouxesse a data que a gente que a gente consegue fazer esse teste especificamente do frame. E aí conectando no que você falou agora, esse frame ele se conecta em ele se liga a três canais possíveis: o canal do consultor, o canal da experiência e o canal da do agente. O o que nós estamos o que nós estamos chegando à conclusão aqui é que a gente precisa testar o framework da da arquitetura, só que conectado ao consultor, porque é o que existe hoje, porque a conta da experiência no autosserviço na tela e o autosserviço no

  
  

### **00:20:04**

  

**Eduardo Maçan:** А

**Marcos Masuchi:** conversacional não existe ainda. Então, então isso não existe. Então, a gente teria que testar agora a arquitetura junto com o canal do

**Aurelio Saraiva:** Isso. Eh, mas acho que assim vale cerar também, tá, que independente do canal,

**Marcos Masuchi:** consultor.

**Aurelio Saraiva:** tá, apesar que assim, a gente tá focando aqui no consultor, tá, em algumas etapas o cliente, mas quando a gente tá falando de fazer uma bateria de teste, a gente tá fazendo uma bateria de teste eh na arquitetura de uma organização, independente do canal,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** tá? Então,

**Marcos Masuchi:** Isso.

**Aurelio Saraiva:** assim, se funcionou pro consultor,

**Eduardo Maçan:** É.

**Aurelio Saraiva:** vai funcionar pro cliente,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** vai funcionar pro agente,

**Marcos Masuchi:** Tem agnóstico a canal.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Tá perfeito. Então,

**Aurelio Saraiva:** É isso. O o resultado diagnóstico canal, tá?

**Marcos Masuchi:** canal.

**Aurelio Saraiva:** Pode ser que não esteja habilitado pro cliente fazer a alteração, mas não significa que não seja possível liberar essa esse recurso pro cliente.

  
  

### **00:20:55**

  

**Marcos Masuchi:** Perfeito. Então o quatro a gente precisa fazer o teste agnóstico ao canal.

**Aurelio Saraiva:** Isso, o teste agnóstico a canal, tá? Mas eh eh a gente deve focar no consultor, mas o resultado ele vale tanto para eh tanto pro cliente quanto pro agente,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** E aí, eh, aqui o que foi apresentado, isso foi no na primeira semana de julho, tá? nossa apresentação.

**Marcos Masuchi:** Ótimo.

**Eduardo Maçan:** Eh, a ideia, né, que o fluxo linear que eles estavam falando, né, que tem ele, não vou entrar em detalhes até até porque eu não me lembro aqui dos de todos, mas uma das coisas aqui que o pessoal sempre comentava é que assim, ele é linear pero no mútio, porque num determinado momento existem várias caminhos que você pode seguir ali. O o final é a assinatura de contrato e políticas, né? Mas no meio tem várias coisas que você pode fazer ao mesmo tempo, dependendo da decisão que o orquestrador toma. Esse aqui é o a esteira, né? Esse daqui é aquele que a a previsão de conclusão era 10 de julho e a dos refluxos dos testes de decisões assistidas era a semana passada.

  
  

### **00:22:04**

  

**Eduardo Maçan:** Porém, nesse meio tempo,

**Marcos Masuchi:** Так.

**Eduardo Maçan:** o principal engenheiro lá que tava cuidando disso, eh, saiu de férias e a coisa não andou na mesma velocidade sem ele. Então, eu acho que a gente, mais realisticamente, eu acho que a gente terminou isso daqui, tanto que a gente já pegou um bug em produção com o com o teste e a gente deve estar atuando nisso daqui. Agora eu pedi para eles atualizarem o status do do do projeto, Ronaldo e o Marcelinho, que é o que é o cara que tá tocando isso, para ver quando que a gente tem esse decisões assistidas. E esse refluxo de alterações de dados ainda tava to be defined no começo do mês. Então a gente ainda não tava ainda não tinha uma data nem para começar a atacar que é que

**Marcos Masuchi:** Tá bom. É esse. Esse e esse é o mais importante,

**Eduardo Maçan:** esse

**Marcos Masuchi:** né, para essa conversa que a gente tá tendo agora. É, esse, esse é o mais importante. Marçã, confirme então o linear se eles conseguiram concluir que era o que era 10 de julho,

**Eduardo Maçan:** exato.

**Marcos Masuchi:** como que tá o decisões assistidas e e precisamos de uma data para esse para esse último.

  
  

### **00:23:08**

  

**Marcos Masuchi:** Tá ótimo. Eu acho que é isso. E e aí eu acho que aqueles casos de p\*\*\*

**Eduardo Maçan:** Beleza.

**Marcos Masuchi:** parcela. Eh, esse esse é um caso aqui, Or, até até te ouvi também, cara. Como que você vê esse tema em si? Porque é um tema que ele não é um caso de uso que a gente tinha previsto, né?

**Aurelio Saraiva:** Qual? Pode, pode,

**Marcos Masuchi:** Poder o cliente poder escolher a parcela.

**Aurelio Saraiva:** pode explicar para mim.

**Marcos Masuchi:** Então a gente tava discutindo que hoje o nosso os nossos componentes ali, tanto de estruturação e reestruturação, eles não eles não permitem que o cliente ele escolha a parcela. Ele fala: "Olha, beleza, eu quero, eu quero aí o auto equit, só que eu quero pagar 200 por mês". ele quando ele tá mais preocupado com a parcela do que com o saldo, do que com o valor total em si. E a gente hoje não tá preparado para para

**Aurelio Saraiva:** OK.

**Marcos Masuchi:** efetuar uma venda com essa característica,

**Aurelio Saraiva:** Ah, tá. Mas eu diria que isso é mais uma limitação de interface do que do componente,

  
  

### **00:24:02**

  

**Marcos Masuchi:** entendeu?

**Aurelio Saraiva:** tá? Assim, eh, uma questão de a gente fazer interface, né? O mesmo processo ali que vocês comentaram no começo que a Sierra tá fazendo de ficar testando lá em price e buscando a parcela mais próxima que o cliente pediu, tá? A gente também consegue fazer isso internamente, tá? Isso não é um problema, tá?

**Marcos Masuchi:** Então,

**Aurelio Saraiva:** Eh, a questão talvez aí a gente tenha eh o ponto e eh eu tenho que ajustar a interface e preparar ela para

**Marcos Masuchi:** mas

**Aurelio Saraiva:** suportar eh exibir e o cliente conseguir interagir dessa forma,

**Marcos Masuchi:** S.

**Aurelio Saraiva:** né? Eh, e talvez a gente tenha que priorizar com o time ali para fazer essa essa construção dessa parcela aí, né, no componente, tá? Eh, mais uma questão de priorização, tá,

**Marcos Masuchi:** Tá bom, beleza.

**Aurelio Saraiva:** Maçuk?

**Marcos Masuchi:** É, vamos vamos concentrar aqui os esforços então no que a gente acabou de falar no no teste quatro ali, que eu acho que é o mais importante,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** garantir que aqueles casos de uso estão mapeados e aí depois a gente a gente avança para esses casos que a gente não vinha discutindo tanto que que são relevantes também.

  
  

### **00:25:06**

  

**Aurelio Saraiva:** Tá, mas esse esse daí da das parcelas, tá? Eh, antes da gente fazer qualquer coisa no backend ali assim pra gente habilitar, tá? Eh, seria muito mais interessante a gente conversar com a Carol para Carol junto com o time dela desenhar uma solução e validar tecnicamente a usabilidade disso, tá? Eh, eu acho que a gente tem muito mais eh desafio de usabilidade do cliente manejando isso do que da gente executar,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** sim, sim. Tranquilo. Aqui a Naalu também na uma pena que ela não conseguiu participar aqui, mas ela ela mencionou que teriam algumas alterações para serem feitas ali no no contexto de de risk, de decision decision engine. Mas enfim, vamos a gente abre um capítulo sobre isso depois. O mais importante é o é o quatro ali,

**Aurelio Saraiva:** Tá bom.

**Marcos Masuchi:** que são os refluxos mais usuais a gente a gente garantir que a arquitetura ela consegue responder.

**Eduardo Maçan:** Agora, deixa eu só entender uma coisa. Eh, o, a questão seria só refazer a, a simulação com o, a valor máximo da parcela como parâmetro ou seria essa parte? Não entendi. É qual que é o o grande problema que a Serra tá resolvendo?

  
  

### **00:26:19**

  

**Eduardo Maçan:** Eles estão ressimulando, mudando parâmetros para criar

**Marcos Masuchi:** É, é assim, o o a hipótese é que o cliente ele entra e fala: "p\*\*\*,

**Aurelio Saraiva:** M.

**Marcos Masuchi:** cara legal, preciso de um preciso de dinheiro, auto equity, a gente a gente oferece para ele uma oferta, fala: "Olha, tá bom, então eu tenho 10.000 aqui, 48 vezes com a parcela de R$ 300 por mês." Aí o cliente fala: "p\*\*\*, cara, mas eu queria pagar R 150". Aí o que que acontece? A gente não tem hoje interface ou o consultor, ele não consegue simular porque ele tem que entrar no MDO. Ó, e ali é uma coisa que ele não consegue fazer de maneira prática exatamente a parcela que o cliente que o cliente que o cliente quer. E pelo que entendido na Lu, os nossos os a nossa arquitetura, os nossos componentes, eles também não estão preparados para isso dentro ali do domínio que a Lu colocou. Por que que a Serra consegue resolver?

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Porque o agente ele consegue simular infinitas vezes a própria interface do MDO ou que tá por trás, simplesmente porque ele não tem restrição computacional.

  
  

### **00:27:20**

  

**Marcos Masuchi:** Só que ele não consegue acertar exatamente a parcela que o cliente quer, porque o componente não tá preparado para isso. Mas ele chega muito perto.

**Eduardo Maçan:** Então,

**Marcos Masuchi:** Ele faz, ele faz as simulações infinitas e aí ele vai chegar na parcela mais perto que o cliente

**Eduardo Maçan:** Porque aí assim, digamos que eu falei, é, a minha parcela não é 500,

**Marcos Masuchi:** pediu.

**Eduardo Maçan:** a minha parcela é 150. E aí eu jogo para um para uma conta dizendo, me diz, eh, porque aí o tempo é o ou o valor do empréstimo ou o tempo são as variáveis ali, né? E o fixo é a parcela.

**Marcos Masuchi:** E o preço e a taxa,

**Eduardo Maçan:** Eventualmente você vai dizer assim:

**Marcos Masuchi:** né?

**Eduardo Maçan:** "Beleza,

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** você vai pagar isso em 150 anos." Aí vai falar assim: "Não, 150 anos não é possível". Então é eh a gente o restrição ficaria no no tempo ou falar assim: "Ah, beleza, vamos fazer então uma outra simulação onde eu não te dou R$ 10.000, eu te dou R 5.000".

  
  

### **00:28:11**

  

**Eduardo Maçan:** É, é essa a mecânica que a gente tá discutindo aqui.

**Aurelio Saraiva:** Hum. Eh, eu acho que não. Assim, tá, essa pessoa tem 10.000 1000 oper aprovado. Ela quer os 10.000 para aprovado, não é que ela quer 500,

**Marcos Masuchi:** Да.

**Aurelio Saraiva:** ela quer 5.000 em 150 vezes para pagar menos, tá? O ponto aqui que a SIR faz, tá? É que assim, o componente, o componente de certa forma ele suporta, tá? Que é eh eu tenho 10.000, olha quanto que fica a parcela em 10 vezes, pô, tá? Não, não, não chegou no valor. Quanto que fica em 11 vezes? Quanto que fica em 12 vezes? E assim, a medida que ele vai aumentando o número de o número de de meses, tá? Ele vai reduzir o número da pastela.

**Eduardo Maçan:** Então, e aí, Aurélio?

**Aurelio Saraiva:** E aí e aí que tá? Você estimula isso várias vezes até chegar, olha, beleza,

  
  

### **00:28:51**

  

**Eduardo Maçan:** Eu

**Aurelio Saraiva:** ó, eu consigo fazer a R$ 150 por mês para você, mas você vai pagar em 60 vezes, tá tudo bem para você? Se o nosso motor tá a a liberou 60 vezes,

**Eduardo Maçan:** então

**Aurelio Saraiva:** que é o valor máximo, tá? Eh, OK. Nosso limite é 60 vezes.

**Eduardo Maçan:** é, é, porque isso é uma coisa me parece determinística, né?

**Aurelio Saraiva:** É determinística.

**Eduardo Maçan:** Quando se você disser assim, olha,

**Aurelio Saraiva:** Sim.

**Eduardo Maçan:** o limite máximo de parcelas de prazo que eu vou dar para esse cliente é 60, eh, aquele valor em 60 vezes é a naturalmente é a menor parcela. Se esse valor tiver abaixo do que ele tá pedindo, é possível. Se tiver acima do que ele tá pedindo, já não é possível atingir a o pedido dele,

**Aurelio Saraiva:** Sim.

**Eduardo Maçan:** né?

**Aurelio Saraiva:** É, então, eh, assim,

**Marcos Masuchi:** О.

**Aurelio Saraiva:** por isso que eu tô dizendo assim,

**Marcos Masuchi:** Aleluja.

**Aurelio Saraiva:** por isso que eu tô o eh matematicamente o componente suporta isso, tá?

  
  

### **00:29:45**

  

**Aurelio Saraiva:** E a Serra consegue fazer dessa forma, tá? Então, assim, se a gente quiser colocar no ar hoje uma modelo desse aí, a gente consegue. Só que assim,

**Eduardo Maçan:** Sì.

**Aurelio Saraiva:** eu não chego numa parcela, sabe? Tecnicamente é impossível dizer pros clientes: "Olha, você vai pagar R$ 150 por mês, cara". Os nossos motores, em nenhum momento eles vão dizer: "Olha, você vai pagar R$ 150". Por quê? Porque eu tenho IOF, eu tenho taxa, eu tenho distribuição do pagamento. Nunca vai chegar no no no valor que o cliente exato, que eu consigo chegar, olha, cheg a 165 quebradinhos ou consigo a 148 quebradinhos, né?

**Marcos Masuchi:** O, eu preciso ir para outra aqui, pessoal.

**Eduardo Maçan:** Beleza.

**Marcos Masuchi:** Mas podemos podemos fechar aqui,

**Aurelio Saraiva:** Calma.

**Marcos Masuchi:** Marcel. Tranquilo. Eu acho que tá,

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** eu acho que em resumo, eh, pegar a confirmação do linear, confirmação do do número três, assistidas e quando que a gente consegue executar o quatro.

**Eduardo Maçan:** Beleza.

**Marcos Masuchi:** Eu acho que esse é o Fechou. Obrigadão aí, pessoal. Falou.

**Aurelio Saraiva:** Ho.

**Marcos Masuchi:** Taso. Ciao.

  
  

### **A transcrição foi encerrada após 00:30:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
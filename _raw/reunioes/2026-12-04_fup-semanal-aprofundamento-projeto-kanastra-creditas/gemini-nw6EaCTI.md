# **ð Observações**  

 dez. 4, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Kaique Alves](mailto:kaique.alves@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Lucas Giampietri](mailto:lucas.giampietri@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) <manuel.netto@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com) [~~Erica De Goes Stols~~](mailto:erica.stols@creditas.com) [~~Maria Cazorla~~](mailto:maria.cazorla@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Rafael Macedo~~](mailto:rafael.macedo@creditas.com)

Anexos [FUP semanal - Aprofundamento projeto Kanastra-Creditas](https://calendar.google.com/calendar/event?eid=bzJyODA0bzY5ZGJxMjN0NnU0NGtvM2kzcjJfMjAyNjEyMDRUMTczMDAwWiBlcmljYS5zdG9sc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?usp=drive_web&tab=t.a3n1k4y1d7t3) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1CqrscRUW--QRHvJxLQ04iiW8q7opuJwU_rwmIPgQoDM/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Revisão de credenciais bancárias e rotas de API com prazos estabelecidos para 11 de outubro.  
  
**Credenciais e Documento de Tendências**  
Esclarecimentos sobre credenciais bancárias do Itaú foram alinhados com a equipe. O documento de tendências no Notion foi revisado para apresentação futura.  
  
**Rotas de API e Controles Operacionais**  
Desenvolvimento de rotas de API integrou melhorias com a CERC. Controles operacionais e gestão de garantias avançaram com testes diários e ajustes.  
  
**Conciliação e Prazos de Entrega**  
Conciliação automática de TED ficou parcialmente concluída para valores idênticos. O prazo limite para envio de lastros e termos foi definido para 11 de outubro.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção do envio automático de termos** Ficou estabelecida a adoção do processo de envio automático para todos os termos de compra.

  
  

### **Próximas etapas**

  - \[Dani\] {Otimizar conciliação TED}: {Aperfeiçoar a validação de leitura de TED para conciliação automática.}
  - \[A equipe\] {Parametrizar termos compra}: {Ajustar os parâmetros necessários para o envio automático dos termos de compra.}
  - \[Elisa\] {Atualizar Notion}: {Verificar pendências e atualizar as informações no quadro do Notion com Adrian até segunda-feira.}
  - \[Elisa\] {Enviar lastro}: {Realizar o envio dos dados de lastro via API até o dia 11 de outubro.}

  
  

### **Detalhes**

**Credenciais de Acesso Bancário**: Thiago Caetano levantou uma dúvida sobre o token da conta bancária relacionado à conciliação. Elisa Basbaum De Souza Vieira explicou, com base em informações de Ítalo, que são solicitadas credenciais ao time do Itaú para cada conta e por CNPJ, sendo esse procedimento necessário também para a liberação de Pix e boleto ([00:00:01](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.prqbblqrilyl)). Thiago Caetano confirmou que todas as contas de cobrança são do Itaú ([00:02:13](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.sibq31pnsyib)).

-----

**Revisão do Documento de Tendências e Alinhamento de Papéis**: Elisa Basbaum De Souza Vieira abordou um documento no Notion contendo tendências e demandas elaboradas em conjunto com Rodrigo (gerente de engenharia) e Neto ([00:04:07](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.jkzt0f6u5d4k)). Thiago Caetano projetou a tela para repassar o material, indicando que o conteúdo provavelmente será apresentado a Sérgio. Elisa Basbaum De Souza Vieira esclareceu que atua em produto e desenvolveu as telas em parceria com Cláudio ([00:05:10](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.10gfouuo0msw)).

-----

**Desenvolvimento de Rotas de API e Integração com CERC**: Thiago Caetano apresentou o andamento do desenvolvimento das rotas de API e discutiu a melhoria para que o retorno ocorra de forma integrada com a CERC. Thiago Caetano avaliou que o processo melhorou significativamente, enquanto Elisa Basbaum De Souza Vieira pontuou não acompanhar diretamente a CERC, sugerindo que Rafa poderia ter maior visibilidade sobre o tema ([00:06:24](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.c625kkbz53a6)).

-----

**Controles Operacionais e Gestão de Garantias**: Thiago Caetano destacou que a guarda de logs de forma centralizada está em andamento. O envio de lotes de negociação foi ajustado para evitar envios no mesmo dia com pendências concorrentes. O controle de garantias está pronto no escopo de Thiago Caetano e está sendo testado com a participação de pedro nogueira no envio de feedbacks diários ([00:07:40](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.l5lf7pop6xnf)). Adicionalmente, o fluxo com Renata evoluiu com a mitigação de problemas como baixas por decisão judicial ou vendas complementares, restando pendente o controle de legado de estoque de documentos sob a responsabilidade de Dani ([00:08:31](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.k3rv5gixd6c1)).

-----

**Conciliação Automática de TED**: Thiago Caetano informou que a validação de leitura de TED por conciliação automática está parcialmente concluída. O sistema processa a conciliação quando o valor e a data são idênticos, mas não realiza a operação para valores divergentes. Elisa Basbaum De Souza Vieira comentou que a baixa ao final do dia permanece manual enquanto a automação estiver desativada ([00:09:57](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.bexuw5w510m3)).

-----

**Automatização de Termos e Envio de Lastros**: Thiago Caetano e pedro nogueira discutiram a subida automática de todos os termos de compra, exigindo parametrização por parte de pedro nogueira ([00:09:57](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.bexuw5w510m3)). Elisa Basbaum De Souza Vieira confirmou o envio de arquivos de CCI no momento da sessão, diferenciando o fluxo do IDT. O envio de lastros por API e o uso de termos automáticos foram alinhados, com a substituição de referências de IDT para Creditas no Notion por Thiago Caetano ([00:10:58](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.y0qzl47um6w7)).

-----

**Prazos e Cronograma de Entrega**: Thiago Caetano e Elisa Basbaum De Souza Vieira estabeleceram o dia 11 de outubro como prazo limite para o envio de lastros e termos. Thiago Caetano alinhará os desdobramentos adicionais com Adrian na segunda-feira seguinte ([00:11:46](https://docs.google.com/document/d/1hAGGdARsVELg8gmBE60gt0n82V_XHrG8puBnw6EaCTI/edit?ouid=108913238464406425154#heading=h.3xv20gwgj9l9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=I8TuSmg2zug4VMXLo2W_DxIWOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 4, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas - Transcrição**

### **00:00:01**

  

**Thiago Caetano:** Consegue aceitar o Pedro?

**Elisa Basbaum De Souza Vieira:** Aceito.

**Thiago Caetano:** Eu

**pedro nogueira:** E aí, Elisa, boa tarde.

**Elisa Basbaum De Souza Vieira:** E aí, tudo bem?

**pedro nogueira:** Joia.

**Elisa Basbaum De Souza Vieira:** É, eu acho que é só a gente. Eh, não sei se lá de vocês vem mais alguém, mas

**pedro nogueira:** Eu acho que não também.

**Thiago Caetano:** tô eu tô eu tô mandando pro Didica aqui, ver se ele consegue entrar, porque a gente ficou um pouco com dúvida daquela questão do token da conta bancária que você falou do conciliação lá. Eu não entendi direito.

**Elisa Basbaum De Souza Vieira:** foi o Ítalo que me falou.

**Thiago Caetano:** Так.

**Elisa Basbaum De Souza Vieira:** Deixa eu achar a mensagem aqui. Deixa eu achar.

**Thiago Caetano:** Sexta-feira merece não, né?

**Elisa Basbaum De Souza Vieira:** Ai, por mim não precisava ter mais não. Pega aqui, ó. Achei essa trad aqui, ó. De marcar vocês. Tem 40 mensagens na trad, mas é, mas é esse tema aí.

  
  

### **00:02:13**

  

**Elisa Basbaum De Souza Vieira:** Eh, são credenciais, ó. Estamos pedindo ao time do Itaú credencial para ter acesso à conta.

**Thiago Caetano:** Achei que era por isso que nós tá perdido aqui. Então, para mim, nós já tinha tudo isso aqui. Eu tô achando muito estranho isso.

**Elisa Basbaum De Souza Vieira:** Mas é que isso é por conta, tá? É tipo por cada conta que vocês têm com o Itaú. É por CNPJ, se eu não me engano, esses tokens.

**Thiago Caetano:** Todas contas cobrança é Itaú aqui, né? menos quatro. Ah, não, temos quatro também, né? Aquelas três lá no Itaú.

**Elisa Basbaum De Souza Vieira:** Ah, então taú, mas é porque vocês podem ter isso com outras contas. Aí tem que ligar no banco e pedir para esse CNPJ. Eu sei porque para liberar Pix, boleto é assim é por CNPJ.

**Thiago Caetano:** Não dá para entender o PB operões. A gente se marcando, pô. Vê se você consegue provar.

  
  

### **00:04:07**

  

**Elisa Basbaum De Souza Vieira:** Eh, mas aí eu acho que para hoje a única coisa que o Rodrigo tinha falado comigo, que aí eu a gente pode falar hoje ou talvez na quarta,

**Thiago Caetano:** Nossa,

**Elisa Basbaum De Souza Vieira:** era aquele notion lá que tinha todas as tendências,

**Thiago Caetano:** no meu ainda

**Elisa Basbaum De Souza Vieira:** tudo que a gente tinha. A gente já passou por ele, por tudo.

**Thiago Caetano:** pagou aí já.

**Elisa Basbaum De Souza Vieira:** Existe alguma coisa pendente ainda?

**Thiago Caetano:** O Neto me cobrou isso essa semana. Você tá alinhada com ele, hein?

**Elisa Basbaum De Souza Vieira:** O Rodrigo, os dois pensaram juntos.

**Thiago Caetano:** Não lembrava da existência daquele no pegar aqui. Repassar junto.

**Elisa Basbaum De Souza Vieira:** Pode ser.

**Thiago Caetano:** Só pegar o exemplo que ele fez. O Rodrigo é gerente da área de vocês. Como é que funciona?

**Elisa Basbaum De Souza Vieira:** Ele é gerente do L engenharia. Aí eu sou produto.

**Thiago Caetano:** Acho que ele só baixa CM

**Elisa Basbaum De Souza Vieira:** Isso.

  
  

### **00:05:10**

  

**Elisa Basbaum De Souza Vieira:** Eles falavam com o Woodson, né? Aí eu fiquei no lugar dele.

**Thiago Caetano:** PM Figman ou não?

**Elisa Basbaum De Souza Vieira:** Como assim?

**Thiago Caetano:** PM Figm PM de tela, né?

**Elisa Basbaum De Souza Vieira:** Não, o meu quase nem tem tela.

**pedro nogueira:** Aí é bom.

**Elisa Basbaum De Souza Vieira:** É que é só é as telas.

**Thiago Caetano:** Aí é aí é raiz.

**Elisa Basbaum De Souza Vieira:** Quem fez fui eu, inclusive, eu e o Cláudio.

**Thiago Caetano:** Ô, tô com achei o no aqui. Lembro se esse é o último que a gente fez. Só verificando isso. Ah, esse aqui mesmo. Compartilhar minha tela de um passado. Provavelmente eles vão querer apresentar pro Sérgio, né?

**Elisa Basbaum De Souza Vieira:** É, eu acho que é mais caso questionem se a gente passou e etc. Não travou. Eu que travei.

**Thiago Caetano:** Voltei.

**Elisa Basbaum De Souza Vieira:** Era eu.

**Thiago Caetano:** Acho que eu caí. Eu acho que eu caí também.

  
  

### **00:06:24**

  

**Thiago Caetano:** Tá, tão vendo minha tela? Voltei. Oi.

**Elisa Basbaum De Souza Vieira:** Tô vendo.

**Thiago Caetano:** Boa. Como isso aqui? Pois nunca mais volta. Cara, tá muito travada minha tela. Tá aí para vocês também.

**Elisa Basbaum De Souza Vieira:** Agora tô vendo.

**Thiago Caetano:** Agora a gente consegue.

**Elisa Basbaum De Souza Vieira:** Ai,

**Thiago Caetano:** Eu acho que aqui é o que importa em andar.

**Elisa Basbaum De Souza Vieira:** ai,

**Thiago Caetano:** Devenvolvimento das rotas API.

**Elisa Basbaum De Souza Vieira:** ai.

**Thiago Caetano:** Show. Melhoria para conclusão de retorno seja mais junto com a CERC.

**Elisa Basbaum De Souza Vieira:** Tendo aqui sim.

**Thiago Caetano:** Que que você acha que eu entendo que sim também, pelo menos para mim aqui melhorou muito, tá?

**Elisa Basbaum De Souza Vieira:** É, eu não acompanho a cerk, mas aí talvez eu e o Rafa pudesse ter mais uma ideia sobre isso.

**Thiago Caetano:** É, eu vou deixar aqui

**Elisa Basbaum De Souza Vieira:** Eu não, para mim eu não tenho visão nenhuma de Serk.

**Thiago Caetano:** migração, fluxo de confba, não, né?

**Elisa Basbaum De Souza Vieira:** Éx.

  
  

### **00:07:40**

  

**Thiago Caetano:** Ah, se bem que isso aqui era mais em relação a idt, tá?

**Elisa Basbaum De Souza Vieira:** Ah, tá. Ah, então tá. Só tá certo.

**Thiago Caetano:** Mas esse aqui, ó, guarda dos L de forma centralizada, eu acho que pode pôr vocês e deixar em andamento.

**Elisa Basbaum De Souza Vieira:** Isso

**Thiago Caetano:** É o envio do lasters negociação para vocês não enviarem no mesmo dia. Isso foi feito.

**Elisa Basbaum De Souza Vieira:** criar controle de venda de ativo. É, hoje a gente não manda nada que tiver com outra coisa pendente acontecendo.

**Thiago Caetano:** É isso aí. Era a ordem dos fatores de dia.

**Elisa Basbaum De Souza Vieira:** Ah, então tá perfeito.

**Thiago Caetano:** É, é a mesma coisa daqui, ó. Organizar tempos e movimentos dos envios.

**Elisa Basbaum De Souza Vieira:** Ah, tá certo. Então,

**Thiago Caetano:** Eh, controle de garantias tá pronto do nosso lado,

**Elisa Basbaum De Souza Vieira:** que que que é

**Thiago Caetano:** tá? É,

**Elisa Basbaum De Souza Vieira:** isso?

  
  

### **00:08:31**

  

**Thiago Caetano:** ficou, cara, a gente vai ter um estoque de garantia, eu acho que envolve menos vocês.

**Elisa Basbaum De Souza Vieira:** É, acho que é manual, né?

**Thiago Caetano:** É, a gente já tem, na verdade, só que só tá interno ainda. Vocês são o primeiro cliente que que a gente tá testando.

**Elisa Basbaum De Souza Vieira:** Так.

**Thiago Caetano:** Pedrão aí tá mandando os feedback lá todo dia pra turma. Eh, cara, tá funcionando bem, mas eu não acho que ajudaria muito ainda, sabe? Tem algumas melhorias que a gente tem que fazer. Porém, eh, o fluxo com a Renata, que eu acho que era a intenção aqui, porque a data tá setembro, eu acho que melhorou muito, não tinha, né, aqueles tipos de baixo de decisão judicial, eh, baixa de venda complementar, essas coisas a gente foi criando aqui ao longo do ano. Então, acho que era mais nesse sentido, mas eu vou deixar em aberto aqui ainda, tá?

**Elisa Basbaum De Souza Vieira:** Так.

**Thiago Caetano:** Ambamento porque dan controle legado estoque de documentos. Eu preciso do Dani. Perfeiçoar validação de leitura da T por conciliação automática.

  
  

### **00:09:57**

  

**Thiago Caetano:** Cara, isso aqui tá parcialmente concluída a imagem. Vou mandar aqui já pro Didi. Se o valor for igual e no mesmo dia eu sei que concilia. Agora não sei quantos dias para trás, para frente ele consegue pegar. E valor diferente eu sei que ele não pega e nunca vai pegar, né? Eu acho que não tem como conciliar a Ted se o valor não tiver batendo. Desenvolvimento só.

**Elisa Basbaum De Souza Vieira:** Aí aquilo do final do dia é manual, né? Caso tenha baixo, que é o que a gente tá fazendo hoje.

**Thiago Caetano:** Ah, é, é porque hoje tá, tá,

**Elisa Basbaum De Souza Vieira:** Ah, tá desligado, né? Mas quando ligar vai ser final do dia,

**Thiago Caetano:** tá desligado.

**Elisa Basbaum De Souza Vieira:** tá bom?

**Thiago Caetano:** Isso aí. Ô, ô, Pedro,

**pedro nogueira:** Опа.

**Thiago Caetano:** desculpa a aqui, velho, a gente tem que mudar isso aqui, hein? a gente já consegue subir. Ah,

**pedro nogueira:** Eu

**Thiago Caetano:** tem questão do cedente aqui, mas eu acho que a gente consegue subir todos os termos de compra, cara,

  
  

### **00:10:58**

  

**pedro nogueira:** também acho.

**Thiago Caetano:** forma automática.

**pedro nogueira:** A gente precisa parar para parametrizar aqui do nosso lado.

**Thiago Caetano:** Ô, Elisa, vocês vão conseguir enviar os vossos aí também, né?

**Elisa Basbaum De Souza Vieira:** Vamos.

**Thiago Caetano:** Tá, tá tipo junto no desenvolvimento. Não são coisas separadas aí do lado de vocês, não.

**Elisa Basbaum De Souza Vieira:** É, é que o da CC a gente vai mandar só pelo na hora da sessão o arquivo, não é igual o IDt que vai passar fluxo assinatura,

**Thiago Caetano:** Não. Sim.

**Elisa Basbaum De Souza Vieira:** tudo, tá?

**pedro nogueira:** Mhm.

**Thiago Caetano:** É, não, a IDt não vai desenvolver isso lá deles também não. Mas aqui eu vou tirar IDt, vou colocar creditas aí.

**Elisa Basbaum De Souza Vieira:** Mas é que Mas a fluxo automatizado de assinatura.

**Thiago Caetano:** Aqui tá em andar,

**Elisa Basbaum De Souza Vieira:** Eu não tenho, não tenho nada a ver com isso não.

**Thiago Caetano:** ó. Eu vou mudar isso aqui.

**Elisa Basbaum De Souza Vieira:** Ah, tá.

**Thiago Caetano:** Geração eh cont de lastro

**Elisa Basbaum De Souza Vieira:** Que aí é só envio do lastro que em vez de mandar por e-mail, a gente vai mandar pela PI.

  
  

### **00:11:46**

  

**Elisa Basbaum De Souza Vieira:** É só isso.

**Thiago Caetano:** e envio dos termos. É porque do nosso lado ainda é manual esses termos, mas já tá pronto para ser automático. A gente só não usa usar isso aqui. Vamos só mudar os prazos aqui. Então eles que depende de vocês. Envio do lastro. que é tanto esse quanto este CCI era essa semana que vem semana dia

**Elisa Basbaum De Souza Vieira:** É, bota, bota tudo. Sexta que vem

**Thiago Caetano:** do

**Elisa Basbaum De Souza Vieira:** que dois,

**Thiago Caetano:** outubro

**Elisa Basbaum De Souza Vieira:** menino. É dia 11. Meu Deus,

**Thiago Caetano:** o trem voltou

**Elisa Basbaum De Souza Vieira:** se ainda fosse em outubro, Deus me livre.

**pedro nogueira:** Meu Deus\!

**Thiago Caetano:** É contra is perdão. Isso aqui eu vou pô antes. Tinha 11. Ah, não. Se bem que depende do

**pedro nogueira:** Ah, a parte do termo acho que tá mais perto, né?

**Thiago Caetano:** cara. Isso aqui é para vocês me atualizar com Adrian, certeza que você tá grossa. Segunda-feira. Boa. Avançou bem, pelo visto.

**Elisa Basbaum De Souza Vieira:** Sim. Ainda bem, né? Imagina chegasse agora, não tivesse nada terminado, a gente não tinha mais emprego.

**Thiago Caetano:** É porque a gente foi meio que a gente fazendo várias coisas em paralelo, né? Tipo, às vezes não tava uma piada aqui, fica parecendo que nós não fez as coisas,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** mas tá ótimo. Esses outros pontos aqui, cara, três são internos. Dois estão prontos, falta só finalizar. É isso. Boa.

**Elisa Basbaum De Souza Vieira:** Ó, deixou. É isso.

**Thiago Caetano:** Fechou.

**Elisa Basbaum De Souza Vieira:** Então,

**Thiago Caetano:** Então,

**Elisa Basbaum De Souza Vieira:** se estou.

**Thiago Caetano:** testou.

**Elisa Basbaum De Souza Vieira:** Estou. Amém. Valeu,

**Thiago Caetano:** Valeu,

**Elisa Basbaum De Souza Vieira:** Valeu, gente.

**pedro nogueira:** Ja. ali. Valeu,

**Elisa Basbaum De Souza Vieira:** Tchau.

  
  

### **A transcrição foi encerrada após 00:14:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
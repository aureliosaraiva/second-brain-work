# **ð Observações**  

 jul. 2, 2026

## **Débitos veiculares**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com)

Anexos [Débitos veiculares](https://calendar.google.com/calendar/event?eid=MzViZGdzZnYwdXVpMm9nMXNsMnNlNzdzbzAgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?usp=drive_web&tab=t.gzls5gvb2s2) 

  
  

### **Resumo**

Discussão sobre automação de débitos veiculares estabeleceu diretrizes arquiteturais para integração com o serviço de ativos.  
  
**Automação do pagamento veicular**  
O processo manual de identificação de débitos foi identificado como gargalo operacional. A automação visa integrar fluxos entre equipes para eliminar dependências manuais.  
  
**Arquitetura de ativos definida**  
O serviço de ativos centralizará a gestão dos débitos veiculares, evitando acoplamentos no sistema legado. Apenas dados consolidados serão replicados para a plataforma.  
  
**Alinhamento estratégico operacional**  
Divergências foram endereçadas priorizando a orquestração definitiva sobre soluções temporárias. O desenvolvimento concentrou esforços na infraestrutura técnica em detrimento de portais operacionais.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Definir fluxo técnico: Definir a arquitetura técnica e o fluxo de pagamento de débitos veiculares, especificando as responsabilidades de cada time, para evitar processos manuais no banquinho e garantir a automação via serviço de asset.
  - \[Tatiana Nogueira\] Mapear processo paliativo: Mapear um processo paliativo manual entre os times de formalização e BSP para viabilizar a quitação de débitos pelos próximos 15 dias.
  - \[Tatiana Nogueira\] Compartilhar contatos: Enviar os nomes dos responsáveis técnicos e de negócio para Aurelio Saraiva, facilitando a condução da solução técnica.
  - \[Tatiana Nogueira\] Atualizar equipe: Fornecer uma atualização no canal de comunicação sobre o status da solução paliativa e a integração de Aurelio Saraiva no projeto.

  
  

### **Detalhes**

  - **Fluxo de Pagamento de Débitos Veiculares**: Tatiana Nogueira aponta ineficiências no processo atual de quitação de débitos, em que o time de formalização precisa identificar e informar manualmente os débitos ao time de BSP via MDO e ZAPI. Essa etapa manual é vista como um gargalo, e o objetivo é automatizar a integração direta com o time de BSP, eliminando a dependência do time de formalização para essa tarefa.
  - **Proposta de Solução Técnica**: Para automatizar o processo, Tatiana Nogueira sugere que a política de débitos assuma a consulta de regras específicas, que os dados detalhados sejam disponibilizados na plataforma LAP, e que o orquestrador seja ajustado para evitar o direcionamento automático para falhas (fall) quando houver débitos. A proposta inclui a necessidade de criar campos específicos no sistema "banquinho" e ajustar a política para realizar consultas adicionais ([00:02:09](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.9yb1717s8xau)).
  - **Restrições Arquiteturais e o Sistema Banquinho**: Aurelio Saraiva analisa a proposta e define que o desenvolvimento de novas funcionalidades dentro do "banquinho" deve ser evitado para impedir acoplamentos indesejados ([00:03:23](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.84yk4zvh8dfp)). Aurelio solicita uma demonstração do processo atual e da tela de visualização do "banquinho" para compreender melhor as operações, enfatizando que o objetivo a longo prazo é descontinuar o uso do "banquinho" para este processo ([00:04:30](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.d2hicb3xm9va)).
  - **Fonte de Dados e Serviços de Asset**: Aurelio Saraiva esclarece que os detalhes dos débitos estão vinculados ao veículo e devem ser gerenciados pelo serviço de "asset" (ativo) ([00:05:12](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.9qo7mlgqpo1v)). O serviço de "asset" consultará a API diretamente — sem passar pela política — para obter todos os detalhes da dívida e salvá-los internamente, enquanto apenas um resumo consolidado e simplificado será replicado para a plataforma LAP ([00:06:00](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.d0bt3gysuy97)).
  - **Gestão de Equipes e Alternativas Paliativas**: Tatiana Nogueira destaca a dificuldade de alinhar os diversos times envolvidos (motores, estruturação, formalização e BSP) devido a propostas divergentes que visam replicar o processo manual atual ([00:06:54](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.qjdgpig7e47f)). Para mitigar riscos e garantir a continuidade enquanto a solução definitiva é implementada, Tatiana Nogueira menciona que há uma tarefa em andamento para o time encontrar um fluxo manual paliativo, viável por aproximadamente 15 dias ([00:07:57](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.5f0ughs3lzwk)).
  - **Definições Estratégicas e Próximos Passos**: Aurelio Saraiva indica que a solução exigirá "decisão assistida" para a funcionalidade de pagamento de débitos. O portal de operações para débitos foi movido para o backlog, priorizando o foco na orquestração ([00:08:54](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.yimkj2mp9gd)). Tatiana Nogueira fornecerá os contatos responsáveis (como Guilherme Santos e André Titol) para Aurelio Saraiva, que liderará a definição técnica, enquanto Tatiana Nogueira comunicará o progresso aos times envolvidos ([00:09:36](https://docs.google.com/document/d/1lmP9JA_rEn8g2dk6gl7QV9bD3d_d5FUE7pnxnAIyhG0/edit?ouid=108913238464406425154#heading=h.aqd79ne61hu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Xi5G0AXIS7AJjc2XPycTDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Débitos veiculares - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** eu não pegava um assunto que eu não consigo sair do lugar e parece que assunto muito besto.

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** E aí eu falo: "Cara, preciso falar com a Aurélio, Aurélio vai resolver isso muito rápido e tal". E aí, então vou, eu até cheguei a fazer um slide para, eu fiz acho que umas quatro reuniões já desse tema com algumas pessoas e não consigo sair do lugar. Então, tô pedindo sua ajuda em relação ao fluxo de pagamento de débitos veiculares. Então, tipo, pra experiência do cliente tá tranquilo, assim, a gente já alinhou com o time de motor de ter a política de débitos, ela vai falar pra gente quais são esses débitos, a gente vai apresentar pro cliente na aba de resumo, ele vai dar o OK. A questão é quando a gente for fazer o pagamento, porque hoje, daí foi que eu coloquei aqui, eh hoje o time de formalização, ele fica responsável por identificar e informar o time de BSP esses débitos que devem ser quitados. Então a política vai cuspir, mas tem umas regras adicionais específicas que eles validam. Não sei o quanto você conhece esse fluxo, tá? Eh, e aí eles fazem esse processo pelo MDO.

  
  

### **00:00:54**

  

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** E a gente não não previu e não tem nada mapeado paraa gente criar portal de operações para agora de débitos ali para o time de formalização continuar fazendo isso. Mas é uma coisa tão simples que eu falei, não, vamos automatizar e tira do time de formalização e a gente se conecta direto com com BSP. Então aqui é só resumido o fluxo como é hoje. O time de formalização,

**Aurelio Saraiva:** Угу.

**Tatiana Nogueira:** ele recebe a tarefa no MDO, ele consulta os débitos na ZAPI, na linha do tempo, ele já fazendo essas consultas de regras específicas, ele fala: "Ó, que tá esse, esse esse". Eh, o time de BSP já recebe uma tarefa no banquinho, só que essa tarefa ela vem tipo somar os débitos, não vem tipo ah, esse, esse, esse e o time de BSP precisa saber certinho. Então, o time de BSP acessa MDO, pega o que ele colocou na linha do tempo e aí sim ele gera o boleto para ir lá e que tá. E aí a gente começou a discutir soluções eh para resolver isso. Eh, acho que eu prefiro mostrar esse slide. Então assim, o que que eu não vou falar de coisas que a gente já discutiu antes, vou falar da solução para mim do agora.

  
  

### **00:02:09**

  

**Tatiana Nogueira:** E aí eu queria entender com você se tecnicamente faz sentido essa solução, tá? A solução seria a política de débitos ali que já tá sendo criada,

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** ela também fazer essas consultas de regras específicas. Só que daí eu não sei se do ponto de vista de arquitetura é legal, mas eu sei que a gente faz muito isso no crico, que é tipo constar, ah, se for Rio Grande do Norte faz tal coisa. Se for Mato Grosso do Sul, tá, eu posso te passar as regras, tá? Não são muitas, mas são regras nesse nível, tá? E aí a política teria a resposta disso tudo. A gente faria um ajuste aqui para paraa Lap ter todos essas informações para poder

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** aparecer já ali no banquinho débito adepto, eh, e o time de BCP conseguir eh obter os boletos desses débitos e que tá para mim. É isso. E aí aqui eu coloquei o que que precisaria fazer para isso. O time de motores precisa fazer um ajuste na política que eles estão fazendo hoje para consultar essas regras adicionais que eu já vi com eles é viável. Eh, a gente tem que disponibilizar na Lap esses dados detalhados dos débitos e aí só abre um parênteses porque pelo que eu entendi com time de motores, isso tá em decisioning, então teria que pegar de decision para jogar na lap.

  
  

### **00:03:23**

  

**Tatiana Nogueira:** Não sei se se isso é legal. Eh, precisa criar os novos campos lá no banquinho, né, dos débitos detalhados. E aí o Gui falou: "Putz, não consigo fazer agora, mas posso fazer um inner source com vocês, porque o Zonato tem conhecimento de banquinha. E eu acho que precisa ajustar o orquestrador também, porque a política ela vai cuspir Greyzonia desses casos que tiverem débitos. E aí acho que hoje tudo que é GR zone a gente tá derivando para fall, né? Então, temporariamente acho que a gente teria que fazer algum ajuste para quando for débito e da Gone, a gente não jogar para faller ele na esteira atual.

**Aurelio Saraiva:** Tá? Eh, eu acho que a gente tem alguma algumas alterações aqui, tá?

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** Eh, eu acho que eu acho que o primeiro, tá, eu acho que a gente não deveria desenvolver nada dentro do banquinho, tá? A gente não quer esse acoplamento lá dentro. Então, eh eh eu posso vou eu, se você tiver o nome de alguém, vou puxar que eu queria entender exatamente o que que eles estão fazendo no banquinho. Quero que me mostre a tela.

  
  

### **00:04:30**

  

**Aurelio Saraiva:** Existe uma tela? Existe alguma coisa? Então eu quero ver o processo.

**Tatiana Nogueira:** existe e a tela de hoje,

**Aurelio Saraiva:** Exatamente, né?

**Tatiana Nogueira:** tá? A gente não, acho que o único ajuste que fez no banquinho que o Gui fez ali em contracts,

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** daí talvez na TAN, sei lá, poderia ajudar, eh, para IQ interno para aparecer uma linha digitável do boleto do IQ para eles já pegarem e conseguirem quitar, porque hoje também tem um processo manual do time de formalização, de gerar o boleto, disponibilizar e tal. Então,

**Aurelio Saraiva:** Uhum.

**Tatiana Nogueira:** eh, em relação ao banquinho, acho que é isso que tá sendo feito agora. Para débitos ainda não tá sendo feito nada, tá?

**Aurelio Saraiva:** Não. Legal. Porque aí é um negócio que a gente tem que ver, por exemplo, quanto que a gente vai manter isso no banquinho ou quanto a gente vai tirar do banquinho esse processo,

**Tatiana Nogueira:** matar o banquinho.

**Aurelio Saraiva:** porque eu eu não deveria ter esse processo lá,

**Tatiana Nogueira:** Então eu concordo.

**Aurelio Saraiva:** né? E até eh e assim e assim uma outra alteração aqui é quem tem o

  
  

### **00:05:12**

  

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** detalhe do débito, tá? Porque o débito é do veículo, né? Tipo,

**Tatiana Nogueira:** Isso.

**Aurelio Saraiva:** a gente não tá olhando aqui que tá sendo de débito da pessoa, tá? Ex,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** exceto se o débito é é vinculado ao veículo, né? Então, eh,

**Tatiana Nogueira:** Isso.

**Aurelio Saraiva:** essas informações de débito, elas estão no serviço de asset,

**Tatiana Nogueira:** Uhum. Isso

**Aurelio Saraiva:** tá? Então, lá em Asset, tipo, a política, ela vai retornar ali os dados,

**Tatiana Nogueira:** mesmo.

**Aurelio Saraiva:** ou seja, se tem débito ou não, né? Eh, mas ela não vai retornar pra gente os detalhes da os detalhes da da dívida do cliente,

**Tatiana Nogueira:** Isso vai. Tipo,

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** tem dois aí o Fernando, que é lá de motores, pode te falar direitinho e o Zonato também tá mais à frente disso aqui em estruturação e reestruturação,

**Aurelio Saraiva:** Uhum.

**Tatiana Nogueira:** tá? Mas vão vai ter tipo somado,

  
  

### **00:06:00**

  

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** então tem quatro linhas de débitos veiculares, PVA, multa, não lembro todos de cabeça. Eh, mas para ter o detalhamento que é necessário pro time de BSP que tá, isso vai tá em decision, né? Então, tipo, ah, tem PVA de 2024, parcela tal, tem PVA. E aí que eu entendi, a política pode cuscir até 89 campos. Então por isso que a gente falou, não vamos na política ter o resultado somado, mas precisa do detalhamento, a gente deixa isso em

**Aurelio Saraiva:** Isso, isso. Só que assim,

**Tatiana Nogueira:** decision.

**Aurelio Saraiva:** eh, só que quem que busca essas informações indecí é o serviço de asset, tá? Então,

**Tatiana Nogueira:** Não entendi.

**Aurelio Saraiva:** lá o serviço de asset não tem nada a ver com o LAP,

**Tatiana Nogueira:** Não tem nada a ver com AP.

**Aurelio Saraiva:** né? Eh,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** lá em asset, né? Eu tenho o veículo salvo,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** eu vou chamar o end point lá que ele assim consulta débito desse veículo e ele vai consultar as APA

  
  

### **00:06:54**

  

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** API, tipo,

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** o próprio serviço de asset vai consultar as API diretamente, não vai passar por por política,

**Tatiana Nogueira:** Uhum. Tá.

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** Então vamos

**Aurelio Saraiva:** E aí ele vai pegar todos os débitos,

**Tatiana Nogueira:** lá.

**Aurelio Saraiva:** todos os detalhes que são importantes e vai salvar isso, né, linha a linha, né, de registro dentro de asset pro pros débitos, tá? O que que a gente vai replicar para LAP, né? um consolidado simplificado,

**Tatiana Nogueira:** Tá, tá bom. Aí assim,

**Aurelio Saraiva:** sabe?

**Tatiana Nogueira:** então eu tava precisando dessa pessoa para determinar, tipo, é isso que tem que acontecer. Então assim, eu tive as reuniões que tinha pessoal de motores de eh pessoal técnico ali de motores, pessoal de estruturação, reestruração, cont pessoal de formalização, BSP, eu coloquei todo mundo na mesma sala, pelo menos duas com esse grupo eu fiz e não consegui sair porque cada um falava uma coisa. Então assim, aí até fala: "Beleza, você quer falar com essas pessoas também, Aurélia, mas eu acho que cuidado, tipo, vai determinando, sabe? Tipo,

  
  

### **00:07:57**

  

**Tatiana Nogueira:** ó, é isso que tem que acontecer,

**Aurelio Saraiva:** Sim,

**Tatiana Nogueira:** porque senão vai virar o caos de novo.

**Aurelio Saraiva:** porque não é questão. o pessoal quer replicar o processo que já tem hoje, sabe?

**Tatiana Nogueira:** Isso.

**Aurelio Saraiva:** E aí é é talvez seja o que a gente não queira,

**Tatiana Nogueira:** E aí é aí assim em paralelo o que eu fiz também,

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** porque assim, isso aqui eh deveria estar pronto segunda-feira porque a gente vai subir top débitos, mas tipo não vai chegar ninguém logo querendo fazer top, então beleza, tem uma margenzinha ali de uma semana. Aí eu deixei a lição de casa com coro de tipo coro,

**Aurelio Saraiva:** Угуm.

**Tatiana Nogueira:** vê se não tem nenhum fluxo manual aí pra gente fazer paliativamente por 15 dias, sei lá, entre vocês e BSP para conseguir passar esses débitos. Daí ele tá com essa lição de casa de quebrar a cabeça lá do lado dele. Eh, até pedir ajuda pro Clud ali, ele fez uma sugestão, mas acho que não é viável, enfim. E enfim, tem esse em paralelo, porque daí se a gente conseguir algum paliativo ótimo, a gente ganha, não que ganha um tempo, né, mas pelo menos vai ter um paliativo para dia sexta, se chegar algum caso, a gente já conseguir resolver.

  
  

### **00:08:54**

  

**Tatiana Nogueira:** Mas eu já queria partir para essa solução, entendeu, Auréliia? Só que daí falta pôr os pingos nos ID, tipo, ó, BSP, eh, cont, eh, você teria que fazer realmente isso, que é esse slide que eu fiz, só que o mais refinado tecnicamente.

**Aurelio Saraiva:** Aham. É.

**Tatiana Nogueira:** E aí eu preciso,

**Aurelio Saraiva:** E assim, e aqui não vai fugir muito de ter de ter decisão assistida,

**Tatiana Nogueira:** preciso da sua ajuda mesmo.

**Aurelio Saraiva:** tá assim,

**Tatiana Nogueira:** É,

**Aurelio Saraiva:** não vai fugir muito de ter decisão,

**Tatiana Nogueira:** então eu coloquei,

**Aurelio Saraiva:** porque eu vou cair em débito ali,

**Tatiana Nogueira:** eu deixei de backlog lá.

**Aurelio Saraiva:** a débito vai gerar uma decisão assistida chamada pagar boleto,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** sabe? Pagar qu pagar débito.

**Tatiana Nogueira:** Para BSP eu deixei no backlog.

**Aurelio Saraiva:** Aí, beleza?

**Tatiana Nogueira:** Eu deixei no backlog, tipo, portal de operações ali pro para essa parte de débitos, né? Eh, seja envolvendo time de formalização,

**Aurelio Saraiva:** Aí,

**Tatiana Nogueira:** time de BSP, né?

  
  

### **00:09:36**

  

**Tatiana Nogueira:** Eh, tá no backlog que eu acho que vai ser importantíssimo, mas não pro time de estruturação e reestruturação que não não é deles, né? Eles estão fazendo a parte de débitos para viabilizar os perfis de top, entendeu? Eh, eu quero colocar isso com user assets ali em orquestração e aí a gente estrutura com mais calma, tipo, como que deve ser isso. Mas daí, então, aí, Aurélia, eu vou te passar os nomes no slack. Eh, eu até gostaria de participar das conversas para eu entender a parte técnica, porque eu tive que entrar na parte técnica para esse negócio sair e não e eu não tava conseguindo. Eh, que bom que você chegou aqui para me ajudar. E aí eu vou te pedir essa ajuda, assim, não sei se até hoje, até o final do dia, você consegue me ajudar falando, ó, então tem fulano tem que fazer isso, não, fulano ciclano, mas tipo, em tal lugar precisa fazer isso, porque daí eu organizo com os times quem faz o quê?

**Aurelio Saraiva:** Tá, eu vou Vou eu vou focar aqui para dar uma uma olhada nesse ponto aí,

**Tatiana Nogueira:** Eu te passo

**Aurelio Saraiva:** tá? Mas o o eu só que eu preciso saber alguém alguém que faz o pagamento dentro do banquinho,

  
  

### **00:10:30**

  

**Tatiana Nogueira:** aqui.

**Aurelio Saraiva:** tá? Eu preciso entender um pouquinho mais esse fluxo lá dentro,

**Tatiana Nogueira:** É o time do Titão.

**Aurelio Saraiva:** tá? Porque para mim,

**Tatiana Nogueira:** Ah, na verdade,

**Aurelio Saraiva:** para mim a gente não deveria ter nada dentro do banquinho,

**Tatiana Nogueira:** ó,

**Aurelio Saraiva:** mas tá,

**Tatiana Nogueira:** eu criei esse canal,

**Aurelio Saraiva:** o banquinho a gente não deveria construir nada lá

**Tatiana Nogueira:** tá? Eu vou te adicionar aqui.

**Aurelio Saraiva:** dentro.

**Tatiana Nogueira:** Eh, deixa eu ver. Aurélio, eu criei esse canal temporário,

**Aurelio Saraiva:** Tá bom?

**Tatiana Nogueira:** tá? são essas pessoas, mas eu vou te passar no seu quem são as específicas, tá? Tipo, mas assim, esse Guilherme Santos, ele é o gerente de formalização, então ele tem tanto a visão da formalização quanto de BSP. Mas se você quiser, tipo, o detalhe de BSP é o Titol aqui. Cadê ele? Mas eu te passo no esse aqui,

**Aurelio Saraiva:** Tá bom, André,

**Tatiana Nogueira:** André Titol, mas eu te passo isso.

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** E aí, se você puder, se for mais rápido não me envolver, vai,

**Aurelio Saraiva:** Não, não, eu vou,

**Tatiana Nogueira:** vai indo,

**Aurelio Saraiva:** eu vou, vou puxando,

**Tatiana Nogueira:** tá?

**Aurelio Saraiva:** mas eu vou te atualizando também, tá?

**Tatiana Nogueira:** Tá bom? E eu vou dar um update aqui no canal para todo mundo e eu te marco.

**Aurelio Saraiva:** Tá bom?

**Tatiana Nogueira:** Fechado.

**Aurelio Saraiva:** E aí é enquanto isso você segue ali com aquela com alternativa paliativa também,

**Tatiana Nogueira:** Muito obrigada. É, vou ver se o time de formalização consegue.

**Aurelio Saraiva:** né?

**Tatiana Nogueira:** Vou mandar no canal agora, ver se o Coro conseguiu pensar alguma coisa junto com Titol de algum paliativo manual. E é isso.

**Aurelio Saraiva:** Uhum.

**Tatiana Nogueira:** Mas, eh, queria já endereçar o o a solução técnica também

**Aurelio Saraiva:** Tá bom.

**Tatiana Nogueira:** aqui,

**Aurelio Saraiva:** Fechou então.

**Tatiana Nogueira:** tá bom?

**Aurelio Saraiva:** Valeu, Tati.

**Tatiana Nogueira:** Eu te mando agora.

  
  

### **A transcrição foi encerrada após 00:12:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
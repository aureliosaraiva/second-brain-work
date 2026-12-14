# **ð Observações**  

 jul. 7, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MDdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?usp=drive_web&tab=t.nhv6dek0np3p) 

  
  

### **Resumo**

O encontro abordou logística interna, melhorias em ferramentas técnicas e a definição estratégica do envio de documentos.  
  
**Operações e ajustes técnicos**  
Discussões sobre escalas de férias e melhorias em painéis de monitoramento de dados foram realizadas. Métodos para otimização de planilhas foram explorados.  
  
**Estratégia de envio CCB**  
O sistema tentará enviar a CCB Mãe, mas enviará apenas a CCB Filhote caso erros ocorram para evitar bloqueios de desembolsos.  
  
**Monitoramento e produção**  
Sugestões de implementação de alertas automáticos para falhas no banco de dados foram apresentadas. A liberação da funcionalidade em produção aguarda validação de prioridades.

  
  

### **Próximas etapas**

  - \[Erika Miwa Takahama\] Testar fórmula: Testar a fórmula para remover acentos de uma coluna na planilha.
  - \[Guilherme Malinski\] Contatar Tati: Questionar Tati novamente sobre a estruturação dos débitos veiculares para o banco.
  - \[Guilherme Malinski\] Resolver assinatura: Criar uma thread com a equipe jurídica e a Júlia Barroso para resolver a assinatura pendente do termo.
  - \[Maicon Barbosa Fiuza\] Otimizar dashboard: Incluir instruções detalhadas sobre como pesquisar os IDs de envelope no Data Dog.
  - \[Natan Rodrigues De Oliveira\] Ligar flag: Verificar e ativar a flag de processamento de assinatura automática no ambiente.
  - \[Guilherme Malinski\] Alinhar implementação: Comunicar no canal a finalização da implementação da CCB Mãe e questionar sobre a ativação.
  - \[Guilherme Malinski\] Detalhar esteira: Documentar a lógica de controle entre a esteira antiga e a nova esteira para a CCB Mãe.
  - \[Natan Rodrigues De Oliveira\] Monitorar contratos: Acompanhar o comportamento dos contratos que utilizam cartão.

  
  

### **Detalhes**

  - **Férias e planejamento da equipe**: Natan, Erika e Maicon conversam sobre o período de férias, com Natan planejando estender seu descanso em dois dias, incluindo a sexta-feira após um feriado. Erika informa que outros colaboradores, como André e Lucas, também agendaram férias para o mesmo período ([00:00:44](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.3g0h5tsb3kh)).
  - **Apoio técnico em planilhas**: Erika solicita auxílio para remover acentos de palavras em uma coluna de planilha ([00:01:26](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.5ok75xoy9zd)). Renato e os participantes discutem uma fórmula ou método de "depara" que funciona como uma máscara para realizar essa tarefa de forma escalável ([00:03:38](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.p5vwpbtmspwd)).
  - **Ajuste no fluxo de renegociação**: Maicon reporta o trabalho em um ajuste na data de desembolso dentro do fluxo de renegociação, que anteriormente não era atualizado. Maicon alinhou com Baj e Ivan para enviar a data correta de atualização, o que deve resolver o problema reportado pelo time ([00:06:39](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.wmlj3v1y5ir8)).
  - **Status de débitos veiculares**: Natan questiona sobre o status do cartão 203, referente aos débitos veiculares que precisam ser enviados ao banco. Guilherme explica que a questão está com o time de estruturação e que ele está aguardando retorno de Tati para definir como proceder ([00:07:54](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.hlvtw3pqniy9)).
  - **Assinatura de documentos com Júlia Barroso**: Maicon expressa dificuldade em obter retorno de Júlia Barroso para a assinatura de um termo legal ([00:08:53](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.b2cg2r2sxghe)). Guilherme se compromete a criar uma nova comunicação envolvendo Júlia e Camila Bian, a diretora da área, para apoiar Maicon na resolução dessa pendência ([00:12:41](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.ehdd8xzu2c2)).
  - **Melhorias no painel de monitoramento**: Maicon menciona a criação de um novo painel no Data Dog, mas observa que falta instrução clara sobre onde pesquisar dados. Maicon pretende melhorar o painel adicionando referências de consulta similares a outros painéis existentes, como no Metabase ([00:09:44](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.hbbt8h9dojj3)).
  - **Testes e falhas de fluxo**: Natan relata ter desativado uma flag temporariamente devido a falhas no recebimento de SMS, mas planeja reativá-la devido à dependência da versão 3. Natan e Maicon discutem se existe um mecanismo de \*fallback\* para assinatura manual caso a automática falhe, e Maicon esclarece que, atualmente, falhas seguem o fluxo de "documento não assinado" sem uma alternativa automática ([00:10:39](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.ir23ep89695i)).
  - **Alinhamento sobre componentes do sistema**: Guilherme consulta a equipe sobre o status dos componentes da Clix V3. Renato confirma que estão realizando testes em ambiente de \*staging\* e aguardam o retorno de Baj sobre os testes de restritor de empréstimos ([00:12:41](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.ehdd8xzu2c2)).
  - **Processo de envio de CCB para o banco**: Guilherme e Natan discutem a estratégia de envio da CCB Mãe e da CCB Filhote para o banco. Eles decidem que, para evitar o bloqueio de desembolsos, o sistema tentará enviar a CCB Mãe, mas se ocorrer algum erro no processo, o fluxo continuará enviando apenas a CCB Filhote ([00:13:29](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.1jq6cwotkgxo)).
  - **Monitoramento de erros de CCB**: Natan confirma que a equipe possui logs e campos no banco de dados para rastrear erros no envio da CCB Mãe. Guilherme sugere a implementação de um sistema de monitoramento para alertar a equipe no Slack caso ocorram falhas, visando facilitar o suporte ao time do banco ([00:15:43](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.uuesm7ugn1sg)).
  - **Estratégia de implantação da CCB Mãe**: Natan consulta sobre a liberação da CCB Mãe em produção. Guilherme sugere cautela e planeja alinhar com Gabi se a urgência anterior de entrega até junho ainda é necessária para todos os perfis, ou se podem prosseguir com calma ([00:16:40](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.r8sjhtmu29cr)).
  - **Controle de produtos na CCB**: Natan esclarece que o controle de utilização da CCB Mãe é gerenciado via produto, permitindo diferenciar a esteira antiga da nova ([00:18:22](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.xfucjmudbn7u)). Guilherme reforça que, uma vez implementado, todos os produtos que passarem pelo fluxo estarão utilizando a CCB Mãe, independentemente do perfil ([00:17:30](https://docs.google.com/document/d/1kbfvtT0Wu2xAd4Z7Cl0vexMBSKbMgsH84lisothIONA/edit?ouid=108913238464406425154#heading=h.oa23n4tozte4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=J8F5mYPmYiQgunbjBKXKDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:05**

  

**Erika Miwa Takahama:** Oi, tudo bom?

**Maicon Barbosa Fiuza:** Tudo bom? Bom dia, Erica.

**Erika Miwa Takahama:** Bom dia.

**Maicon Barbosa Fiuza:** Muito frio por aí também, mano.

**Erika Miwa Takahama:** Um pouco. Hoje acordou um dia feio, né?

**Maicon Barbosa Fiuza:** Mano, demais,

**Erika Miwa Takahama:** assim nublado

**Maicon Barbosa Fiuza:** bicho. E pior que tava legalzinho até antes. Não tava ter frio todo aí.

**Erika Miwa Takahama:** tava um cézinho aberto.

**Maicon Barbosa Fiuza:** Poxa.

**Erika Miwa Takahama:** Nossa,

**Maicon Barbosa Fiuza:** Uhum.

**Erika Miwa Takahama:** já tô saudade.

**Maicon Barbosa Fiuza:** É o tempo já com saudade do Natã.

**Natan Rodrigues De Oliveira:** E aí pessoal,

**Maicon Barbosa Fiuza:** E aí, Natã?

**Natan Rodrigues De Oliveira:** e aí tudo bem certinho.

**Erika Miwa Takahama:** E aí, tudo bom?

**Natan Rodrigues De Oliveira:** Vocês estavam reclamando do frio?

**Erika Miwa Takahama:** Tá com frio também?

**Maicon Barbosa Fiuza:** Sim,

**Natan Rodrigues De Oliveira:** É.

**Maicon Barbosa Fiuza:** ela tá falando que o tempo já tá com saudade de ti já.

**Erika Miwa Takahama:** Você

  
  

### **00:00:44**

  

**Maicon Barbosa Fiuza:** Aí sai de férias, né? O tempo já ficou

**Natan Rodrigues De Oliveira:** Graças a Deus, mano. Nossa, tô contando os dias,

**Erika Miwa Takahama:** vai ficar quanto tempo fora?

**Natan Rodrigues De Oliveira:** as horas aqui.

**Maicon Barbosa Fiuza:** triste.

**Natan Rodrigues De Oliveira:** Eh,

**Erika Miwa Takahama:** Yeah.

**Natan Rodrigues De Oliveira:** era para ficar uma semaninha, né? semana que vem, mas aí tem feriado e eu vou conseguir puxar sexta-feira também. Eu vou conseguir emendar sexta-feira. Então, ganhei mais dois dias aí para curtir.

**Erika Miwa Takahama:** Eu também vou tirar férias no mesmo período.

**Maicon Barbosa Fiuza:** Ah.

**Erika Miwa Takahama:** Eu acho que tá todo mundo fazendo isso.

**Natan Rodrigues De Oliveira:** Sério?

**Erika Miwa Takahama:** O André de CJUS também vai tirar férias semana que vem. A prente vai juntar com o feriado. E o Lucas,

**Natan Rodrigues De Oliveira:** Uhum.

**Erika Miwa Takahama:** o PM lá de agora cartão, né? Eh, de crédito, ele também vai tirar férias. Férias. Todo mundo

  
  

### **00:01:26**

  

**Natan Rodrigues De Oliveira:** Legal,

**Erika Miwa Takahama:** férias.

**Natan Rodrigues De Oliveira:** legal. É assim, eu só posso, eu só consigo tirar férias nesses períodos assim de julho e janeiro porque,

**Erika Miwa Takahama:** São.

**Natan Rodrigues De Oliveira:** eh, porque Jeferson é professor, então a gente só tem agora para viajar, né?

**Erika Miwa Takahama:** Putz, é verdade.

**Natan Rodrigues De Oliveira:** Aí tem que aproveitar,

**Renato Filippelli:** Что?

**Natan Rodrigues De Oliveira:** não tem

**Erika Miwa Takahama:** É f\*\*\* isso. É verdade. Prescolar, né?

**Natan Rodrigues De Oliveira:** jeito.

**Erika Miwa Takahama:** Eh, só ia falar que só um segundo. Eh, ia falar que o a gente ganhou um chequinho de performance de presente, né, de pré-férias,

**Natan Rodrigues De Oliveira:** É verdade.

**Erika Miwa Takahama:** assim também.

**Natan Rodrigues De Oliveira:** Inclusive, eu tô correndo com isso agora, Erica, esquematizando tudo para deixar pronto até amanhã.

**Erika Miwa Takahama:** Exato.

**Natan Rodrigues De Oliveira:** Volta já, gente, rapidão. M.

**Erika Miwa Takahama:** Vocês são bom de planilha, gente? Chiles,

**Renato Filippelli:** Manda

**Erika Miwa Takahama:** alguém sabe, alguém sabe como eu faço para tirar os assentos de todas as palavras de uma coluna?

  
  

### **00:03:38**

  

**Renato Filippelli:** aí.

**Erika Miwa Takahama:** É uma fórmula para isso.

**Renato Filippelli:** Caraca, sabe quem te responde?

**Erika Miwa Takahama:** Pt Claudinha perguntar para ela

**Renato Filippelli:** Exato.

**Erika Miwa Takahama:** aqui. Eu fiquei pensando, nossa, vou ter que tirar centro de várias palavras aqui. Trabalho.

**Renato Filippelli:** Hm. Não respondeu aqui, ó, na mão. Ó,

**Erika Miwa Takahama:** Meu Deus do céu,

**Renato Filippelli:** ele ele pegou tudo. Depara,

**Erika Miwa Takahama:** Jesus amado. É isso,

**Renato Filippelli:** mas é isso.

**Erika Miwa Takahama:** funciona.

**Renato Filippelli:** É escalável.

**Erika Miwa Takahama:** É,

**Renato Filippelli:** Então, mas é

**Erika Miwa Takahama:** vou testar aqui.

**Maicon Barbosa Fiuza:** Quando o cachorro sobe em cima do tecrado,

**Erika Miwa Takahama:** He.

**Maicon Barbosa Fiuza:** né, vai batendo as patinhas.

**Renato Filippelli:** isso.

**Maicon Barbosa Fiuza:** Ne.

**Natan Rodrigues De Oliveira:** Esse reduce aqui no no chat.

**Erika Miwa Takahama:** É a fórmula de máscara para tirar a todos os assentos de uma coluna na planilha.

**Natan Rodrigues De Oliveira:** Achei que o Renato só tinha batido assim na mão, batido o teclado.

  
  

### **00:05:30**

  

**Erika Miwa Takahama:** O gato passa lá em cima do teclado, né? Ah.

**Renato Filippelli:** Caramba.

**Natan Rodrigues De Oliveira:** É, ô, bora lá, gente. Então eu mandei ontem,

**Renato Filippelli:** Vamos.

**Maicon Barbosa Fiuza:** Bora lá.

**Natan Rodrigues De Oliveira:** mas

**Maicon Barbosa Fiuza:** Acho que eu mando hoje.

**Renato Filippelli:** Eu ia falar que é uma indireta. Não, mas é mais direta mesmo.

**Natan Rodrigues De Oliveira:** é bem de

**Maicon Barbosa Fiuza:** É uma é muito tempo de convivência para

**Natan Rodrigues De Oliveira:** grav

**Maicon Barbosa Fiuza:** direta. Tá aparecendo já, né, gente? Pequenas evoluções.

**Renato Filippelli:** Okay.

**Maicon Barbosa Fiuza:** Tem um stage validation com Nathan. Processamento de assinatura de contratos após fechamento

**Natan Rodrigues De Oliveira:** Ô, esse cara, boa, esse cara pode colocar para Dani,

**Maicon Barbosa Fiuza:** do

**Natan Rodrigues De Oliveira:** tá? Foi a branch ali pra gente colocar o SKS também e tem potência no processamento dos documentos assinados.

**Maicon Barbosa Fiuza:** show demais. Aí tem um aqui comigo que é ajuste da data desembolso invada pela low no fluxo de renegociação.

  
  

### **00:06:39**

  

**Maicon Barbosa Fiuza:** Ontem eu troquei uma ideia com o Baj e o Ivan. Eles estavam tendo um probleminha lá naquele fluxo de consignado que a gente tem aqui do nosso lado de renegociação, que a data de desembolso a gente nunca atualiza, né, quando tem aquele troco lá. Aí o B falou que funcionaria já para ele se a gente enviasse a data ali do update que a gente tem. Aí eu tô fazendo esse fixinho ali nesse onboard ali de quando foi esses contratos de renegociação, que eu acho que é tem um um nome correto ali no código, não lembro de cabeça, pra gente enviar esse updated ali que resolve a vida deles. Boa. Vamos aqui da carreira, né? Ela comentou que não vai conseguir entrar. Ah, esse do layout. Capaz que seja esse que ela falou que vai lançar o PR daqui a pouco já,

**Natan Rodrigues De Oliveira:** Угуm.

**Maicon Barbosa Fiuza:** né? Vamos pros outros segmentos. Boa. Tem alguns com Nathan

**Natan Rodrigues De Oliveira:** Beleza, gente, eu já terminei tudo, tá?

  
  

### **00:07:54**

  

**Natan Rodrigues De Oliveira:** Eh, coloquei tudo para produção.

**Maicon Barbosa Fiuza:** aqui.

**Natan Rodrigues De Oliveira:** Eu ainda não liguei CCB mãe, tô dependendo ali de uma resposta do Gui, a gente pode discutir aqui na na dele. Eh, só o card ali, o 203, que eu ainda não puxei, tá? Que é a questão dos débitos. Que que é isso? Ah, tá. É os débitos veiculares para ser enviados separadamente pro banquinho. Eh, não sei como é que tá isso, inclusive. Vocês,

**Maicon Barbosa Fiuza:** Kinho,

**Natan Rodrigues De Oliveira:** alguém tem alguma alguma novidade?

**Guilherme Malinski:** Eh, esse daí era pra gente ver os débitos que estavam lá no na Lap e trafegar isso pro banquinho. É isso? Esse daí eu eu chamei a Tati de novo porque parece que é o time de reestruturação e estruturação que vai tratar.

**Natan Rodrigues De Oliveira:** Isso.

**Guilherme Malinski:** Eu mandei numa tradcho que ontem para ela ali perguntando se ela ia chamar uma agenda comigo, porque parece que eles que iam tratar, mas ela comentou que eu tinha ia ter que ter envolvimento também, mas ela não me respondeu ainda, tá?

  
  

### **00:08:53**

  

**Guilherme Malinski:** Eu vou perguntar para ela aqui de novo,

**Natan Rodrigues De Oliveira:** Beleza. Aí, Gui, é, provavelmente eu vou sair de férias quarta-feira, né?

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Depois de amanhã. É,

**Guilherme Malinski:** Uhum.

**Natan Rodrigues De Oliveira:** provavelmente outra pessoa vai ter que puxar. Beleza?

**Guilherme Malinski:** Tá bom,

**Natan Rodrigues De Oliveira:** Só para deixar no radar.

**Guilherme Malinski:** eu vou falar com Beleza.

**Natan Rodrigues De Oliveira:** Aí, fechou. É

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** isso.

**Maicon Barbosa Fiuza:** aqui. Boa, boa. Eu mandei mensagem de novo lá paraa Júlia, só que ainda sem resposta, vi que o termo ainda não foi assinado. Aí, Guis conseguiu me ajudar, cara, porque eu tô mandando slack aqui, mas só que ela não tem me respondido.

**Guilherme Malinski:** Quem?

**Maicon Barbosa Fiuza:** É a Júlia Barroso lá que tu tinha me mandado que vai ser a pessoa responsável por ser o representante legal, né? Porque eu gerei o termo, eu assinei, só que ela tem que assinar também, né?

  
  

### **00:09:44**

  

**Maicon Barbosa Fiuza:** Tem que dar o aceite lá. Só que eu mandei slack aí ela não viu

**Guilherme Malinski:** Tá,

**Maicon Barbosa Fiuza:** ainda.

**Guilherme Malinski:** eu vou criar uma trad aqui com eles e aí eu te falo.

**Natan Rodrigues De Oliveira:** อ

**Maicon Barbosa Fiuza:** Boa.

**Guilherme Malinski:** Pera aí.

**Maicon Barbosa Fiuza:** Aí no Data Dog eu deixei em validação. Eu criei ontem aqui o dashzinho. Eu vou ver se eu dou uma melhorada nele aqui, porque, por exemplo, eu tenho o ID aqui do envelope, né? Mas não tem falando aonde dá para pesquisar. Aí eu tava dando uma bizoiada nos outros dash, o pessoal deixa ali, tipo, olha no metabase ou em tal lugar e pesquise tal jeito. Aí eu vou fazer isso daí que eu acho maneiro também. Deixa eu voltar para cá. E essa daqui o ontem o Natan já aprovou, eu vou mandar pra Prod. Eu vi que eu conversei com o Igor hoje de cartão, né? Eles estão testando esse fluxo, mas sem o da assinatura automática, né?

  
  

### **00:10:39**

  

**Maicon Barbosa Fiuza:** Agora de manhã. Aí eu ajudei ele a ajustar o e-mail que eles trocaram, o e-mail que eles querem utilizar por enquanto e também cadastrar o CPF ali no ENV. Aí eu pedi para ele gerar também uma massa ali pra gente testar esse cara em

**Natan Rodrigues De Oliveira:** Bó um um dois pontos. Na verdade Mar,

**Maicon Barbosa Fiuza:** stage.

**Natan Rodrigues De Oliveira:** eu, eu posso ver aqui se a flag tá ligada, mas ontem eu tive que desligar porque eu não tava recebendo SMS, mano. Aí eu não sei se é um problema com a V3, né, com essas últimas mudanças que a gente teve, mas aí eu posso ligar porque é é uma coisa que depende da V3, né?

**Maicon Barbosa Fiuza:** Isso aí aí

**Natan Rodrigues De Oliveira:** Tá, eu vou beleza, eu vou vou ver de ligar aqui. E aí, um ponto que eu queria ver contigo, eh,

**Maicon Barbosa Fiuza:** precisar.

**Natan Rodrigues De Oliveira:** a gente tem algum fback para, por exemplo, em produção, se a gente liga esse cara e não dá certo de fazer assinatura, assinatura automática, eh, cai lá pro pro e-mail dessa Júlia ou tem como a gente mandar pro e-mail dela?

  
  

### **00:11:43**

  

**Maicon Barbosa Fiuza:** Hum. Se falhar, ele vai cair do mesmo fluxo de falha que a gente tem hoje em dia, tá ligado? De que dá o documento não assinado, mas não tem esse fallback de ser manual a assinatura, tá ligado?

**Natan Rodrigues De Oliveira:** E aí a

**Maicon Barbosa Fiuza:** Pelo que eu testei, tipo, é meio manual, porque eu testei o caso de dois signers, então eu assinava, aí o segundo já é assinado automaticamente, que que é a ideia, né? Mas ele já processava ali automático. Aí depois de um tempo chegava o e-mail lá falando que foi assinado

**Guilherme Malinski:** Ô,

**Maicon Barbosa Fiuza:** no

**Guilherme Malinski:** ô, Maicon, uma dúvida. Esse essa assinatura que precisa da Júlia veio da própria Cliic ou você que enviou ali para ela no slack termo?

**Maicon Barbosa Fiuza:** cara. Eu mandei para ela no slack,

**Guilherme Malinski:** Tá,

**Maicon Barbosa Fiuza:** mas veio da própria CCK sign o e-mail para ela.

**Guilherme Malinski:** tá,

**Maicon Barbosa Fiuza:** Só avisei que ia chegar, né, o e-mail. Aí depois eu avisei que já tinha chegado de novo.

  
  

### **00:12:41**

  

**Guilherme Malinski:** tá? Eu avisei aqui eles na trad que eu tô com eles aqui e aí eu te dou um retorno, tá? Eu já marquei a Júlia e a Camila Bian, que é a diretora lá de de Lag também, para apoiar. Beleza?

**Maicon Barbosa Fiuza:** Boa. Valeu demais,

**Guilherme Malinski:** Boa. Daqui a pouco eu te chamo aí para te

**Maicon Barbosa Fiuza:** mano.

**Guilherme Malinski:** avisar.

**Maicon Barbosa Fiuza:** Tem alguns invalidation aqui.

**Guilherme Malinski:** Esse da Clix V3, você quer comentar alguma coisa? Ô, Renato, eu tô precisando fazer alguma coisa desse daqui.

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** Não sei se eu preciso puxar algum alinhamento com alguém ou ainda não.

**Renato Filippelli:** Cara, eu puxei ali no canal que a gente tá fazendo alguns testes de staging.

**Guilherme Malinski:** Tá.

**Renato Filippelli:** Eu pinguei o bágio para ele fazer o teste low restructor, mas ele ainda não me retornou,

**Guilherme Malinski:** Tá.

**Renato Filippelli:** mas foi agora a pouco. Acho que por enquanto tá tranquilo.

**Guilherme Malinski:** Qual que é o canal que você tá falando sobre esse assunto aí?

  
  

### **00:13:29**

  

**Renato Filippelli:** Core components

**Guilherme Malinski:** Tá,

**Renato Filippelli:** prodch,

**Guilherme Malinski:** achei aqui. Beleza. Boa.

**Renato Filippelli:** mas por enquanto tá tá tranquilo. Se ele não, ele vai me responder. demora um pouquinho, mas ele responde. Sacanagem,

**Guilherme Malinski:** Tá bom.

**Renato Filippelli:** né? Quero que ele responda na hora. Não, mas ele

**Guilherme Malinski:** Boa. Eh, eu tenho um ponto que é sobre o que o Natan comentou. Se se quiser voltar ali em cima.

**Renato Filippelli:** responde

**Guilherme Malinski:** Ana, nem precisa mostrar também, mas o Natã, ele fez aquele ajuste lá de enviar todos os documentos pro banquinho e aí só para dar o contexto, tava mandando só CCB filha, a gente vai mandar também a mãe ali lá pro time do banquinho para eles poderem vincular o Gravame e olhar as condições da CCB Filhote. Eh, aí pelo que o Nat comentou, pelo que eu entendi aí, Nata, você pode me cortar em qualquer momento ali, eh, a gente vai como contrax tentar enviar todos os documentos pro banquinho. Se a gente vê que aconteceu algum erro, algum problema, ao tentar buscar a CCB mãe para também enviar ao banquinho, a gente não vai segurar esse processo e vai enviar só a filhote lá para eles e eles se viram por lá.

  
  

### **00:14:35**

  

**Guilherme Malinski:** Isso pensando em não gerar um fluxo de limbo ali para CCBs que vão ficar sem desembolso, aguardando a recuperação da mãe para mandar lá pro banquinho. Aí queria ver se tem algum problema da gente seguir assim, tipo, eu acho que eu consigo alinhar lá com o time do banquinho, né, que podem ter cenários que não vai vir a CCB mãe. Ela já tá com o nome separado lá chegando para eles. Acho que é CCB Parent. É isso mesmo, Anatã, que tá chegando agora ou você trocou o nome?

**Natan Rodrigues De Oliveira:** Eh, sei.

**Guilherme Malinski:** Boa. Vai tá chegando CCB Parent e a antiga com o mesmo nome que eles já estão acostumados lá de receber essa esse documento, que daí a filhote é não sei o que signatur lá. É um nome muito grande, feio lá, mas eles já estão acostumados. Então o que que eu alinharia com eles é no cenário que não viesse CB Parent é porque ou não tem ou aconteceu um problema na hora de enviar e pra gente não travar esse fluxo de desembolso, a gente não aguarda a CCB mãe ficar pronta para poder enviar. Não é para acontecer. E aí uma dúvida também, Anata, para ver se a gente pode tomar essa decisão aqui, é, a gente consegue saber quando deu erro de enviar uma CCB mãe lá pro pro banquinho?

  
  

### **00:15:43**

  

**Natan Rodrigues De Oliveira:** Conseguimos sim. A gente tem tanto o log quanto um campo em banco de dados para falar quais passos foram feitos ou não.

**Guilherme Malinski:** Tá? Eh, só vamos tentar criar, eu ia falar até de tentar criar um monitoramento, alguma coisa para pitar pra gente, não sei, em algum lugar, porque eu acho que esse fluxo pra gente ver se ele vai precisar de evolução lá, que é o que você comentou no Slack, a gente precisa ver, acompanhar quase para sempre ele, para sempre assim, né? A gente precisa acompanhar para ver se ele vai dar algum tipo de problema para depois poder para rever ou não, sabe?

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Faz sentido,

**Natan Rodrigues De Oliveira:** Faz, faz.

**Guilherme Malinski:** tá? Eh, aí eu não sei se precisa de mais uma tarefa para colocar isso daí como monitoramento lá para para apitar paraa gente no slack ou em algum outro lugar, porque eu acho que é um fluxo que seria legal a gente acompanhar, por mais que a gente suba ali, tá? Não é para dar problema, mas se der,

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** pelo menos a gente tá sabendo que aconteceu alguma coisa e aí fica fácil até para apoiar lá o time do banquinho se eles precisarem da CCB mãe, alguma coisa do tipo.

  
  

### **00:16:40**

  

**Natan Rodrigues De Oliveira:** Beleza. Eh, card não precisa não. É uma coisa bem simples ali, tá, G?

**Guilherme Malinski:** Tá bom?

**Natan Rodrigues De Oliveira:** Eu posso fazer aqui.

**Guilherme Malinski:** Não,

**Natan Rodrigues De Oliveira:** Aí,

**Guilherme Malinski:** beleza.

**Natan Rodrigues De Oliveira:** dito isso, posso ligar CCB em produção?

**Guilherme Malinski:** Para outros perfis eu acho que ainda não. Eu vou só alinhar lá no no nosso canal que a gente finalizou a implementação e e que a gente tá pronto para ligar, para ver se a galera tem algum direcional lá para esperar mais um pouco, porque eu tive outra agenda com a Gabi na semana passada, enfim, eu eu fiquei meio confuso,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** mas parece que a correria com CCB mãe para outros perfis ela não deveria existir, pelo que eu entendi com ela, tá? a gente poderia ir ligando aos poucos, sim, a CCB mãe pros outros perfis lá, não tem uma data. Então eu fiquei meio assustado lá porque a reunião que a gente teve todo o tempo era porque era para entregar até o fim de junho a CCB mãe para todo mundo, mas pelo que eu entendi com ela meio que mudou durante o caminho isso, tá?

  
  

### **00:17:30**

  

**Guilherme Malinski:** Então só vou ver se eles estão alinhados lá pra gente ligar ou se espera mais um pouco e deixa só pro cartão. Beleza?

**Natan Rodrigues De Oliveira:** Eh, quando você diz outros perfis, você tá falando qualquer coisa que não seja cartão,

**Guilherme Malinski:** Isso, isso, isso,

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** isso aí.

**Natan Rodrigues De Oliveira:** Beleza?

**Guilherme Malinski:** Parece que a gente, a gente tinha um direcional de mudar todo mundo para CCB mãe, mas ela falou que em algum momento isso daí mudou e não precisa ter essa correria toda lá.

**Natan Rodrigues De Oliveira:** Угуm.

**Guilherme Malinski:** a gente pode ir com calma ali, mas eu não não entendi muito bem com ela lá o que ela tava esperando para gente ir ligando, mas eu vou mandar uma mensagem lá no canal só para alinhar que a gente finalizou e perguntar se a gente pode ligar e aí a gente liga. Aí só uma dúvida,

**Natan Rodrigues De Oliveira:** Всё.

**Guilherme Malinski:** eh, a gente ligando a CCB mãe aqui, aí todos os produtos que passarem por contracts estarão utilizando a CCB Mãe, independente se tem cartão ou não. É isso, né? Então, pô, migrar um perfil para contrax garantidor, débito, tanto faz.

  
  

### **00:18:22**

  

**Guilherme Malinski:** Passou, deu certo, ele entra em CCB. Mãe, é isso,

**Natan Rodrigues De Oliveira:** Eh,

**Guilherme Malinski:** né?

**Natan Rodrigues De Oliveira:** mais ou menos a gente consegue controlar pelo product. Então, é mais ou menos esteira atual, esteira antiga e nova esteira. É mais ou menos isso que a gente consegue controlar, tá? Mas tudo que entrar de alto, por exemplo, esteira antiga, caso a gente coloque, ele vai para CCB mãe, independente se é perfil ouro, garantidor, débitos e por aí vai.

**Guilherme Malinski:** Tá beleza.

**Natan Rodrigues De Oliveira:** Ficou claro?

**Guilherme Malinski:** Uhum. Então é este a antiga e a nova. Só esses dois e cas,

**Natan Rodrigues De Oliveira:** É,

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** é isso que a gente consegue controlar,

**Guilherme Malinski:** Eu vou detalhar isso daí lá também, beleza? Fechou.

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** Eu vou mandando lá e eu vou te marcar ali para você ficar acompanhando e daí a gente faz a comunicação assim que ali para ver se pode ligar.

**Natan Rodrigues De Oliveira:** Beleza?

**Guilherme Malinski:** Beleza,

**Natan Rodrigues De Oliveira:** Enquanto isso, eu vou acompanhar os contratos que entram com cartão para ver como é que eles se

  
  

### **00:19:11**

  

**Guilherme Malinski:** beleza,

**Natan Rodrigues De Oliveira:** comportaram.

**Guilherme Malinski:** combinado. Belê, cara, acho que é só isso. Você tem mais algum

**Natan Rodrigues De Oliveira:** Fechou?

**Guilherme Malinski:** ponto,

**Renato Filippelli:** Ô Gui, você falou CCB mãe, talvez mudou estratégia. Quem que falou?

**Guilherme Malinski:** a Gabi?

**Renato Filippelli:** Ah,

**Guilherme Malinski:** Eu não, você lembra que você falou:

**Renato Filippelli:** tá.

**Guilherme Malinski:** "Ah, a gente tem que entregar até junho". E aí isso era a mesma coisa que eu tinha de alinhamento, né? De CCB mãe para todo mundo. E aí eu fui comentar com ela sobre esse problema lá na semana passada que deu que é o que o Nato acabou de resolver. E aí ela falou que a gente não precisa correr com CCB mãe não. Aí eu quem vem sem entender, mas tá bom. Mas agora tá tudo pronto para para CCB mãe de qualquer forma.

**Renato Filippelli:** Beleza,

**Guilherme Malinski:** Aí eu vou mandando lá nos canais para gente se alinhar.

**Renato Filippelli:** beleza.

**Natan Rodrigues De Oliveira:** Fechou.

**Renato Filippelli:** Alo.

**Guilherme Malinski:** Valeu galera, tamos junto.

**Natan Rodrigues De Oliveira:** Valeu, mano. Falou.

**Maicon Barbosa Fiuza:** Valeu, gente. Sh.

**Erika Miwa Takahama:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:20:08**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
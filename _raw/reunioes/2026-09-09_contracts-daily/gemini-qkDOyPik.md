# **ð Observações**  

 set. 9, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA5MDlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?usp=drive_web&tab=t.yd6rdvmct3hl) 

  
  

### **Resumo**

Migração de infraestrutura e testes A B com discussões sobre assinaturas digitais  
  
**Migração e Ajustes Técnicos**  
Configuração da Amazon Web Services e integração com DataDog finalizadas para produção.  
  
**Testes de Integração**  
Deploy do sistema consignado em produção com feature flag em 50% de tráfego.  
  
**Assinatura Digital**  
Implementação de recurso sem token desenvolvida com feature switch para validação futura.

  
  

### **Decisões**

## **Alinhada**

  - **Implementação de assinatura sem token via feature switch** A equipe alinhou que a funcionalidade de assinatura sem token será implementada com um feature switch desligado para futura deliberação de negócio.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Subir Migração: Subir alteração do arquivo de configuração para o ambiente de produção.
  - \[Maicon Barbosa Fiuza\] Validar Dependência: Verificar canal de comunicação adequado para discutir a biblioteca desatualizada encontrada no build do Invents.
  - \[Maicon Barbosa Fiuza\] Clonar Parâmetros: Abrir chamado técnico para solicitar a clonagem de parâmetros e variáveis de ambiente.
  - \[Natan Rodrigues De Oliveira\] Finalizar Tarefas: Retornar aos itens em desenvolvimento para deixá-los prontos para a reunião de amanhã.
  - \[Natan Rodrigues De Oliveira\] Avaliar Teste: Desligar a flag de teste AB no final do dia para avaliação dos números.
  - \[Maicon Barbosa Fiuza\] Atualizar Quadro: Mover card avaliado para a coluna de validação.
  - \[Renata Dias Batista\] Contatar Clexine: Enviar mensagem para o time da Clexine explicando por que as soluções propostas de assinatura não atendem aos requisitos atuais.
  - \[Renata Dias Batista\] Implementar Assinatura: Implementar a funcionalidade de assinatura sem token com feature flag desligada para permitir ativação futura.

  
  

### **Detalhes**

  - **Migração de Conta e Infraestrutura**: Maicon Barbosa Fiuza compartilhou atualizações sobre o processo de migração, informando que a equipe recebeu resposta sobre os pontos levantados e que a única alteração necessária é um ajuste em um arquivo de configuração. A configuração da conta AWS (Amazon Web Services) e a integração com o DataDog estão sendo finalizadas para serem enviadas ao ambiente de produção ([00:06:47](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.azd5eok6aqz2)). Além disso, Maicon Barbosa Fiuza mencionou uma dificuldade em um \*pull request\* relacionado ao "Invents", onde uma biblioteca foi identificada como desatualizada; embora tenha havido uma sugestão de desativar a verificação de segurança, a intenção é investigar a melhor forma de proceder para manter a integridade do sistema ([00:08:09](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.q9th5nivlv6r)). Henrique Luiz Sousa acrescentou que é necessário realizar uma cópia dos parâmetros via chamado de suporte, já que não existe uma função nativa para clonar todos os dados ([00:09:27](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.kb7n25x6ayi)).
  - **Ajustes no Processo de Integração e Testes A/B**: Natan Rodrigues De Oliveira relatou que o ajuste realizado para a equipe de "Top" permitiu que as variáveis fossem populadas corretamente durante a emissão de contratos no ambiente de homologação (\*staging\*) ([00:09:27](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.kb7n25x6ayi)). Adicionalmente, foi realizado o \*deploy\* de uma atualização referente ao sistema "consignado" em produção, com uma \*feature flag\* ativada em 50% de tráfego a partir das 10:30. Natan Rodrigues De Oliveira planeja desativar a \*flag\* ao final do dia para avaliar os resultados do teste A/B e, ainda, retornar aos itens pendentes para deixá-los prontos para a reunião do dia seguinte ([00:10:29](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.qfuzagmejitb)).
  - **Desafios Jurídicos e Assinatura Digital**: Renata Dias Batista e Henrique Luiz Sousa discutiram as limitações impostas pela equipe jurídica quanto à remoção de tokens nas assinaturas digitais. O time avaliou propostas da "Clexine" que permitiriam realizar a assinatura sem token, utilizando logs de auditoria como prova, mas Henrique Luiz Sousa ressaltou que, devido a questionamentos judiciais passados sobre a comprovação da autoria da assinatura, essa abordagem ainda não é viável sem um parecer favorável do departamento jurídico ([00:11:33](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.awz5k7xp71ui)). Embora o processo atual inclua validações por OTP (\*One-Time Password\*), biometria e documentoscopia, ainda não houve atualização que permita a remoção do token ([00:12:49](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.yxv1fl58errl)).
  - **Estratégia de Implementação de Recursos**: Erika Miwa Takahama sugeriu utilizar a biometria como prova de concordância, porém Henrique Luiz Sousa pontuou que ainda há o risco de a biometria ser capturada em um momento diferente da assinatura efetiva, o que poderia gerar questionamentos. Para solucionar a questão estratégica, Henrique Luiz Sousa propôs que a implementação do recurso de assinatura sem token seja desenvolvida com uma \*feature switch\*, permitindo que a funcionalidade permaneça desligada até que haja uma decisão de negócio ou produto para ativá-la. Renata Dias Batista foi orientada a abrir um \*card\* para realizar essa implementação, mantendo a flexibilidade necessária para futuras validações ([00:15:05](https://docs.google.com/document/d/1Qv_NXh3JIlhz5e0NThnwWt5AuknQP7kHRjXqkDOyPik/edit?ouid=108913238464406425154#heading=h.b3rzhyevkzrb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rtFBeU3LkhEYu8p-i-qLDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 9, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:57**

  

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** Bom dia, Mano,

**Natan Rodrigues De Oliveira:** Tá bem certinho.

**Maicon Barbosa Fiuza:** tudo certinho? Você

**Natan Rodrigues De Oliveira:** Só querendo um novo feriado aí. Mas quem não quer, né?

**Maicon Barbosa Fiuza:** aqui agora eu acho que só Ah, não, mês que vem, né?

**Natan Rodrigues De Oliveira:** Mês que vem você que tem um dia 12.

**Maicon Barbosa Fiuza:** Dia 12. Que dia que cai?

**Natan Rodrigues De Oliveira:** Eu eu eu sempre confundo,

**Maicon Barbosa Fiuza:** Na segundinha.

**Natan Rodrigues De Oliveira:** eu sempre confundo se dia 12 é ou não feriado, sabe? Mas eu acho que é, né?

**Maicon Barbosa Fiuza:** Qual dia?

**Natan Rodrigues De Oliveira:** Dia 12 de outubro.

**Maicon Barbosa Fiuza:** Sim. Aham. Pelo menos aqui em São Paulo sempre é acho que é vulgo o dia das crianças, né?

**Natan Rodrigues De Oliveira:** Não, mas eu acho é crer, mas eu acho que o feriado é por conta da Nossa Senhora, né?

**Maicon Barbosa Fiuza:** Isso é o true.

**Natan Rodrigues De Oliveira:** Padroira do Brasil. É.

  
  

### **00:01:46**

  

**Maicon Barbosa Fiuza:** Mas o Aham.

**Natan Rodrigues De Oliveira:** Não, mas o principal é nossa, eu adorava dia das crianças,

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** velho.

**Maicon Barbosa Fiuza:** o P é bom demais. Eu tinha um amigo um tempo de escola que o Felizardo felizmente nasceu dia 12, então ele nunca ganhou.

**Natan Rodrigues De Oliveira:** Nossa,

**Maicon Barbosa Fiuza:** Ganhava dois presentinhos, só ganhava um, né?

**Natan Rodrigues De Oliveira:** nossa,

**Maicon Barbosa Fiuza:** Aí é demais.

**Natan Rodrigues De Oliveira:** que tristeza. É, eu eu também assim, não é que eu sofri por conta de dia da dia das crianças, mas o meu aniversário era feriado, então, tipo,

**Maicon Barbosa Fiuza:** Não.

**Natan Rodrigues De Oliveira:** sem eh principalmente depois que eu comecei a trabalhar, não tinha aquele momento de eu de eu aproveitar um feriado aleatório e tirar um

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** dayoff, entendeu?

**Maicon Barbosa Fiuza:** Caraca, seu aniversário é quando,

**Natan Rodrigues De Oliveira:** Porque todo mundo descansava no meu aniversário.

**Maicon Barbosa Fiuza:** bicho?

**Natan Rodrigues De Oliveira:** É 15 de novembro.

**Maicon Barbosa Fiuza:** Aí,

  
  

### **00:02:36**

  

**Natan Rodrigues De Oliveira:** Proclamação da República.

**Maicon Barbosa Fiuza:** ó. Nossa, é que aqui pelo menos dá para você escolher o dia, né, que tu quer utilizar no mês,

**Natan Rodrigues De Oliveira:** É, pode aqui.

**Maicon Barbosa Fiuza:** né? Aí é mais de boa.

**Natan Rodrigues De Oliveira:** Sim.

**Maicon Barbosa Fiuza:** Aniversário cai no bingo. Tá olhando aqui. Então, tipo, é um feriadinho que nem Aí,

**Natan Rodrigues De Oliveira:** Legal. Quando cai numa segunda-feira Aí eu posso tirar dayof na terça, aí quatro dias seguid.

**Maicon Barbosa Fiuza:** bom demais. Ah, mas é tem bastante feriado, acho. Tem.

**Natan Rodrigues De Oliveira:** Tem dois só, eu acho.

**Maicon Barbosa Fiuza:** Ah, não.

**Natan Rodrigues De Oliveira:** É o dia 15 e o dia 21.

**Maicon Barbosa Fiuza:** Tem consciência negra dia 20, tem finados dia 2 e tem sido dia 15,

**Natan Rodrigues De Oliveira:** Tem finados.

**Maicon Barbosa Fiuza:** que eu nunca lembro o que é.

**Natan Rodrigues De Oliveira:** Verdade, tem finados.

  
  

### **00:03:26**

  

**Maicon Barbosa Fiuza:** Aí, ó,

**Renata Dias Batista:** Michael faz aniversário quanto?

**Maicon Barbosa Fiuza:** cuidado. Desculpa aí,

**Renata Dias Batista:** Quanto você faz aniversário?

**Maicon Barbosa Fiuza:** o Natanzo. Esse é dia 15 de novembro. Aí, ó.

**Renata Dias Batista:** E você?

**Maicon Barbosa Fiuza:** Eu sou dia 7 de dezembro.

**Renata Dias Batista:** Hum. Dezembro. Aqui dia 8 é feriado.

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** Quanto que tu faz?

**Renata Dias Batista:** Oi.

**Natan Rodrigues De Oliveira:** Quanto que tu faz,

**Renata Dias Batista:** Março.

**Natan Rodrigues De Oliveira:** março?

**Renata Dias Batista:** Nunca passei um aniversário sem uma chuva. Gente, vocês não tem noção que é minhas histórias que as águas de março

**Natan Rodrigues De Oliveira:** M.

**Renata Dias Batista:** fechando o verão. É bem isso.

**Maicon Barbosa Fiuza:** você confirma que é verdadeira.

**Renata Dias Batista:** Verdade. A minha mãe ainda fala que tem a tal da, como é que é? É cheia de São José, que é dia de São José dia 19 e aí costuma chover bastante e enfim.

  
  

### **00:04:15**

  

**Renata Dias Batista:** E realmente chove, chove. Nossa,

**Natan Rodrigues De Oliveira:** Ah, fiquei doideira.

**Renata Dias Batista:** é triste. Muito triste. Pelo menos quando eu levava ovada na cabeça, eu já chegava em casa lavada já, já ia na chuva já. Pronto.

**Natan Rodrigues De Oliveira:** Nossa,

**Maicon Barbosa Fiuza:** Moi trauma.

**Natan Rodrigues De Oliveira:** saudades, cara. Era muito bom esse essa época, né? Saudades, saudades.

**Erika Miwa Takahama:** Bom dia, Yeah.

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom dia,

**Renata Dias Batista:** Bom dia. Mas o meu último aniversário presencial foi na pandemia e aí, tipo assim, acho que era uma terça-feira, por aí mais ou menos assim. Aí na segunda-feira a gente foi trabalhar, já já era pandemia, todo mundo separadinho e tal, não ganhei um abraço,

**Maicon Barbosa Fiuza:** Caraca,

**Renata Dias Batista:** vi todo mundo não ganhou um abraço. Aí tipo na quarta-feira a gente foi para casa e aí nunca mais voltamos. É isso. Foi triste,

**Maicon Barbosa Fiuza:** que doideira.

  
  

### **00:05:08**

  

**Renata Dias Batista:** mas eu tô com esse sentimento de que tá faltando abraço até hoje.

**Natan Rodrigues De Oliveira:** Meu Deus. Eu não gosto de frio, mas frio com chuva eu acho que é pior. Nossa, eu tô com uma vontade de ficar no sofá com uma panela de brigadeiro e não voltar mais no

**Maicon Barbosa Fiuza:** Um docinho, né?

**Erika Miwa Takahama:** Nada te impede, Nat, de você sair um pouco mais cedo, fazer um brigadeirinho já, deixar tudo pronto.

**Renata Dias Batista:** Trabalhar debaixo da coberta, não ter problema.

**Natan Rodrigues De Oliveira:** É verdade.

**Renata Dias Batista:** Uma mão no no na colher aqui, outra no teclado.

**Erika Miwa Takahama:** Exato.

**Renata Dias Batista:** Tem jeito para tudo.

**Erika Miwa Takahama:** Fala pro Claudinho ali, ó. Claudinho, faz isso, isso, isso aí.

**Natan Rodrigues De Oliveira:** Si. M.

**Renata Dias Batista:** Comigo é pior, gente, que a Carota ainda fica pedindo para poder ir, sabe, pro sofá, pedindo para ir pra cama e não e não sai de manhã da cama nem narrato.

**Maicon Barbosa Fiuza:** Mas a carinha de dó.

**Renata Dias Batista:** É, aí já tá fazendo frio. Ele é quentinho, já ajuda também.

  
  

### **00:06:47**

  

**Natan Rodrigues De Oliveira:** Hum.

**Renata Dias Batista:** Dá vontade de ficar.

**Natan Rodrigues De Oliveira:** Acho que hoje é só nós, hein.

**Maicon Barbosa Fiuza:** Só nós isso.

**Natan Rodrigues De Oliveira:** Alguém manda a tela aí? Já mandei ontem.

**Maicon Barbosa Fiuza:** Mandar aqui. Deixa eu jogar a gente pro lado aqui. Aí já deixa eu começar com eu aqui. Ah, não, isso aqui já foi. Foi ontem. Falei boa. Hoje tive finalmente ali a resposta do chamado. O pessoal levantou os pontos ali que a gente tinha levantado sobre a migração, né? Aí acho que é a única coisinha que a gente tem que mexer realmente é a parte do congelit. Acho que é um arquivinho que tem que mexer numa configuração, mas de resto ali tá já tá tudo redondinho ali. Quando trocar de conta WS ali utilizando crédito já configura normal e a questão da do data Dog também ali já vai subir no correto. Aí esse cara eu vou subir agora.

  
  

### **00:08:09**

  

**Maicon Barbosa Fiuza:** Eu vi que liberou ali o deproy no banquinho, então já dá para mandar esse cara paraa produção. E este daqui é o que eu mandei uma dúvida lá no nosso canal. Eu abri esse PR ali no Invents. Aí eu fui atualizar ele na main ontem e eu vi que tava dando um errinho ali na de buildar no na tesque do Creditas falando sobre uma biblioteca que tá desatualizada ali. Aí eu vi que o Cloud sugeriu ali de tirar esse check, mas eu acho que não é uma boa, né? Porque se tem o cheque é por alguma coisa ali. Aí eu tava em dúvida em qual canal que eu posso mandar isso para algum time para ver o que a gente faz aí para poder liberar o me desse cara. He.

**Natan Rodrigues De Oliveira:** Você

**Maicon Barbosa Fiuza:** Aí do meu lado é isto

**Natan Rodrigues De Oliveira:** diz e merge do quê? Майкл.

**Maicon Barbosa Fiuza:** do Invent aqui ele tá com com um errinho aqui no build, né, que ele fala que tá inspirado aqui essa biblioteca. Aí o Cláudio sugeriu, né, ali desativar, mas eu acho que não é uma boa, né?

  
  

### **00:09:27**

  

**Natan Rodrigues De Oliveira:** Renato marcou lá no

**Maicon Barbosa Fiuza:** Ah, valeu demais, Renato. Saindo aqui eu já vejo.

**Natan Rodrigues De Oliveira:** B. Aí,

**Maicon Barbosa Fiuza:** Opa.

**Natan Rodrigues De Oliveira:** é só um ponto que tu comentou sobre a questão do da migração. Então, a gente só precisa ajustar o Cong. De resto,

**Maicon Barbosa Fiuza:** Isso,

**Natan Rodrigues De Oliveira:** Cleditas lida com tudo.

**Maicon Barbosa Fiuza:** isso.

**Natan Rodrigues De Oliveira:** Pô, que bom, mano.

**Maicon Barbosa Fiuza:** Aitou bastante a vida.

**Henrique Luiz Sousa:** Acho que precisa fazer aquele aquela cópia dos parâmetros lá também, né?

**Maicon Barbosa Fiuza:** Isso vai ter que abrir um chamadinho ali. Você falou que não tem uma forma de clonar tudo, mas abrindo chamado ali, pedindo para eles der um get ali, eles conseguem setar ali o todas as variáveis.

**Natan Rodrigues De Oliveira:** Pô, legal.

**Maicon Barbosa Fiuza:** Tem acho que uns cardinhos aqui em pequenas evoluções com Natã.

**Natan Rodrigues De Oliveira:** Eh, bom, o que tá em validation, eh, foi um ajuste que eu tive que fazer ali pro pessoal de top, eles não estavam conseguindo popular as variáveis, tava dando erro na hora de emitir o contrato, tá?

  
  

### **00:10:29**

  

**Natan Rodrigues De Oliveira:** Isso em stage. Eh, agora que eles estão usando o novo end point ali para passar os templates, eu fiz o ajuste e já tá em produção, tá?

**Maicon Barbosa Fiuza:** Опа.

**Natan Rodrigues De Oliveira:** Eh, esses que estão em duem, eu vou eu vou voltar para eles hoje à tarde, eh, e deixar pronto para amanhã, tá? a nossa discussão de amanhã, eu consigo voltar para eles. O que tá ali consignado, eu subi hoje de manhã em produção, eu liguei a flagem 50% desde das 10:30, então já tem uma hora e pouquinho aí rodando. E ah, no final do dia eu vou desligar a flag pra gente avaliar ali quais foram os números desse teste AB, tá? Aí você pode arrastar, por favor, para validation. Ô, M.

**Maicon Barbosa Fiuza:** Armando, mano.

**Natan Rodrigues De Oliveira:** Beleza. Da minha parte é isso, pessoal.

**Maicon Barbosa Fiuza:** Boa. Deixa eu pular para R aqui. code review aqui.

**Renata Dias Batista:** Esse aí vocês já fizeram cois review. Tô tentando subir, mas tá tá falhando no dos espaços lá.

  
  

### **00:11:33**

  

**Renata Dias Batista:** Eh, já falhou ali umas três vezes, eu acho. E mas é só subir mesmo para poder fazer o meh test e aí as alterações ali na tela que estavam quebrando, a gente já sobe já. Eh, com relação a esse outro, a gente conversou ali com a Clexine hoje, eles deram pra gente duas outras soluções. É, uma delas é pra gente fazer a assinatura sem o token. Eh, e aí a gente iria fazer pelo a auditoria ficaria através dos logs deles, mas eu acho que isso serviria por causa que o Henrique tá validando ali com o liga que é de assinatura na tela, porque depois que eu me atentei a isso, a gente a do jeito que a gente tá fazendo, né, no modelo, a gente ainda tem o token. Então, eh, isso não serviria pra gente do jeito que a gente tá. E aí eles ficaram de avaliar até sexta-feira uma, né, alguma das propostas ali que a gente teve para poder ver que que eles conseguem fazer pra gente. E aí eu vou mandar uma mensagem para eles daqui a pouco para poder falar, né, explicar ali o porque que as as soluções que eles mandaram pra gente ali não vai atender a gente.

**Henrique Luiz Sousa:** sobre esse essa remoção do token.

  
  

### **00:12:49**

  

**Henrique Luiz Sousa:** Eu gostaria muito de fazê-la, mas a gente ainda tem o entrave ali com o time de Ligal que eh vê alguns alguns problemas,

**Renata Dias Batista:** Так.

**Henrique Luiz Sousa:** né? Então, eh o problema que trouxeram foi que a gente foi questionado judicialmente no passado por conta de não ter um token, de não ter como comprovar que o cliente mesmo fez essa assinatura. E aí a gente precisa que o que o que legal dê um um parecer ali favorável para pra gente tirar o token, né? E o nosso nosso argumento é que ele passa, né, por OTP, passa por biometria, passa por documentoscopia durante a o processo de assinatura em tela, porém ainda não tivemos ali atualização de que a gente pode seguir esse caminho ou não, né? Então, a princípio, eh, apesar de gostar muito desse disso, né, não é uma possibilidade ainda.

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** E aí, eh, com relação a a à solução ali do do envio de notificação, eles deram alguma possibilidade?

**Renata Dias Batista:** eles ainda vão olhar, vão ver o que que eles conseguem fazer da parte deles.

**Henrique Luiz Sousa:** Eles Ah, tá. Uhum.

**Renata Dias Batista:** Eh,

**Henrique Luiz Sousa:** Вот.

**Renata Dias Batista:** mas aí essa documentação é justamente isso que eles passaram pra gente,

  
  

### **00:14:05**

  

**Maicon Barbosa Fiuza:** Так.

**Renata Dias Batista:** é para poder ter um log específico deles de que o cliente entrou, de que o cliente assinou e tudo mais, que vale judicialmente, eh, caso seja seja questionado tudo mais, sabe? Então,

**Henrique Luiz Sousa:** Угу.

**Renata Dias Batista:** talvez essa eh mostrar ali pra liga o que que esse funciona e é válido, talvez eles liberem, né? Seja um uma parte para eles poderem liberar.

**Henrique Luiz Sousa:** Uhum. Boa. É, pode fazer sentido.

**Erika Miwa Takahama:** Eh

**Henrique Luiz Sousa:** O ponto deles é que o token garante que a pessoa tem acesso pelo menos aos aos eh aos meios dela de comunicação, né? Seja e-mail ou seja telefone.

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** Mas acho que a gente pode apresentar sim esse esses pontos.

**Renata Dias Batista:** Tá. Daqui a pouquinho eu tava lendo aqui,

**Erika Miwa Takahama:** Ла.

**Renata Dias Batista:** eu mandei pro pro Renato para ele dar uma olhadinha também, eh,

**Henrique Luiz Sousa:** Uhum.

**Renata Dias Batista:** já que tecnicamente ele tava olhando essa questão ali da do login, né, nosso. ler. Eh, e aí depois eu eu te mando ali também para, né, reb.

  
  

### **00:15:05**

  

**Erika Miwa Takahama:** Eh, eles falaram que poderia até utilizar a biometria, né? Tipo, logou já de biometria no nosso processo. Isso não teria como ser tipo uma prova para ligon? Tipo, ele concordou aqui, ele fez até biometria com a gente, concordou em assinar.

**Henrique Luiz Sousa:** É, nós levamos isso, mas um um dos pontos deles é que a pessoa pode fazer a biometria agora e assinar depois e aí pode ser uma outra pessoa assinando, né, por ela, ela,

**Erika Miwa Takahama:** Entendi.

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** Droga.

**Henrique Luiz Sousa:** É,

**Erika Miwa Takahama:** M.

**Henrique Luiz Sousa:** é isso. Всё.

**Maicon Barbosa Fiuza:** que foi legal. Tem algum ponto também ou pode passar? Beleza? Então, de quadro é isso, gente.

**Henrique Luiz Sousa:** Boa. Eh, só mais um ponto ainda relacionado a essa questão. O o MA, eu envolvi o MA também, tá na discussão, ele tá tá participando e ele trouxe a ideia da gente fazer essa já deixar essa implementação eh pronta como um recurso, né, para que seja uma decisão ali de negócio, produto, a utilização dela ou não. E aí, eh, a gente até tinha comentado, né, que que é possível fazer essa mudança na requisição para click, né, de token para outra, pra assinatura manuscrita, né? Aí, ô rei,

**Renata Dias Batista:** M.

**Henrique Luiz Sousa:** eh, vou te pedir para abrir um card e fazer essa implementação já deixando o feature feitature switch ali desligado, mas para permitir que a gente possa ligar isso em um determinado momento, seja para fazer uma validação, seja para para ter esse recurso entregue.

**Renata Dias Batista:** Uhum. Tá. OK.

**Henrique Luiz Sousa:** Beleza.

**Renata Dias Batista:** E aí, eu só tenho que comentar que à tarde eu vou precisar sair, eu tenho uma consulta, mas eh é isso. Espero não demorar muito.

**Henrique Luiz Sousa:** Sem problemas. Fechamos, galera.

**Renata Dias Batista:** Fechado.

**Henrique Luiz Sousa:** Boa. Valeu.

**Renata Dias Batista:** Tá ver? Até mais.

**Renato Filippelli:** Valeu,

**Erika Miwa Takahama:** Valeu,

**Renata Dias Batista:** Yeah.

**Renato Filippelli:** pessoal.

**Erika Miwa Takahama:** pessoal. M.

**Maicon Barbosa Fiuza:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:17:53**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
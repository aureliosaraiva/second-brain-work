# ð Observações  

 abr. 17, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MTdUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?usp=drive_web&tab=t.1s3luoorkjwu) 

  
  

### Resumo

A reunião abordou o impacto das mudanças climáticas na saúde, a eficiência das ferramentas de IA para codificação e o progresso nos testes de biometria e na revisão da CAF, além da confirmação do feriado prolongado.  
  
**Experiências e Automação de IA**  
Os participantes elogiaram a velocidade e a qualidade da codificação gerada por IA, detalhando um padrão de automação que inclui a execução de testes, atualização de Postman e specs. Luiz Morais relatou ter concluído o enriquecimento das regras de negócios para aumentar a precisão do agente de codificação e adicionou uma auto-referência na biometria.  
  
**Status dos Testes de Biometria**  
Foi identificado um problema de cache em um teste de risco de fraude de Lúria que bloqueava o progresso, solicitando-se um novo teste com BPL externo para evitar complicações. Luiz Morais pausou a migração de componentes do MF para focar nos testes da CAF, que se tornou a prioridade de trabalho.  
  
**Revisão da CAF e Feriado**  
Thiago Lobo Da Silva enviou a CAF para revisão e pretende esperar a aprovação do V1 para implementar o V2, utilizando a mesma lógica. A Creditas confirmou o feriado prolongado, decretando emenda na segunda-feira, dia 20, e o retorno ao trabalho será na quarta-feira, dia 22.

  
  

### Próximas etapas

  - \[Luiz Morais\] Verificar Teste: Checar resultado do teste de biometria solicitado a Luria. Validar uso de novo BPL externoide para evitar problemas de cache.
  - \[Luiz Morais\] Revisar Código: Fazer revisão do código enviado para aprovação. Incluir refinamento das especificações.
  - \[Luiz Morais\] Mudar Reunião: Alterar agendamento de reunião que estava marcada para segunda-feira.

  
  

### Detalhes

  - **Discussão sobre Saúde e Mudança Climática**: Luiz Morais e Thiago Lobo Da Silva iniciaram a reunião com uma conversa sobre a saúde de Thiago Lobo Da Silva, que estava melhor após uma inflamação nos seios da face, possivelmente uma sinusite crônica ([00:00:00](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.alxksx3688q7)). Eles observaram que essa condição tende a piorar com as mudanças climáticas ([00:02:50](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.rr546s1jcewm)).
  - **Experiências com Ferramentas de Código e IA**: Luiz Morais mencionou que tentou usar o Ops 4.7, mas enfrentou um erro, voltando para o Ops 4, que funcionou. Ele utiliza o GPT Plus e o Codex no Copilot, e elogiou a velocidade e a qualidade da codificação gerada, mencionando que a revisão é quase desnecessária, exceto para back-end ([00:02:50](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.rr546s1jcewm)). Thiago Lobo Da Silva detalhou seu padrão de automação, onde a ferramenta roda o \*detect\*, executa os testes, faz o \*full suite\*, atualiza a coleção do Postman e as \*specs\* após cada \*feature\* concluída ([00:04:26](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.l50nljha85ap)).
  - **Atualização sobre o Agente de Codificação e Desenvolvimento Pessoal**: Luiz Morais perguntou a Thiago Lobo Da Silva se eles já estavam usando o recurso \*cloud\* da IA, e Thiago Lobo Da Silva respondeu que ainda não havia recebido o e-mail de acesso. Luiz Morais relatou que concluiu o enriquecimento das regras de negócios para aumentar a precisão do agente de codificação e adicionou uma auto-referência na biometria. Ele também habilitou uma \*flag\* necessária para o teste de Lúria e mencionou que criou um agente que trabalha sozinho, o que é muito agradável de usar ([00:05:25](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.976jffw6or9)).
  - **Status dos Testes de Biometria e Migração de Componentes**: Luiz Morais detalhou o andamento de um teste de risco de fraude de Lúria que estava bloqueado. Eles identificaram um comportamento de \*cache\* que parecia reverter para uma \*flag\* anterior durante o teste, e Luiz Morais solicitou um novo teste com um BPL externo para evitar problemas. Ele também estava realizando um \*spike\* de migração de componentes do MF, mas informou que iria pausá-lo para focar nos testes da CAF ([00:07:34](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.qh8fovwi2ihf)).
  - **Atualização e Revisão da CAF**: Thiago Lobo Da Silva informou que enviou a CAF para revisão na noite anterior e espera que esteja tudo certo ([00:07:34](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.qh8fovwi2ihf)). Ele também adicionou uma atualização em um arquivo gerado (V1), que está em revisão de código, e pretende esperar a aprovação do V1 para implementar o V2, usando a mesma lógica. Luiz Morais se comprometeu a realizar a revisão do \*refine\* deles ([00:09:11](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.vauryg6b5lqn)).
  - **Mudança na Agenda e Confirmação de Emenda de Feriado**: Thiago Lobo Da Silva notificou que alterou a agenda deles para o período da tarde, das 13h35 às 14h20 ([00:09:11](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.vauryg6b5lqn)). Eles confirmaram que a Creditas decretou emenda na segunda-feira, dia 20, antes do feriado de terça-feira, dia 21 ([00:10:25](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.obja1ihor0gj)). Como é uma emenda oficial da Creditas, não será necessário compensar o dia, e eles só retornarão na quarta-feira ([00:11:24](https://docs.google.com/document/d/1mmH564PTe2FiYs9gI0ckJHrYWFUjcP-8I70RtRuOZ9c/edit?ouid=108913238464406425154#heading=h.yo0817ljyws)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=sa-LQssNscwLbTyx4jXNDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 17 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Bom dia.  
**Thiago Lobo Da Silva:** E aí,  
**Luiz Morais:** Tudo bem?  
**Thiago Lobo Da Silva:** meu mestre? Beleza.  
**Luiz Morais:** Tudo joia aí, cara? Você tá melhor?  
**Thiago Lobo Da Silva:** Tô melhor, graças a Deus. Cara,  
**Luiz Morais:** Bem,  
**Thiago Lobo Da Silva:** foi uma flamação do dos sinos,  
**Luiz Morais:** bom.  
**Thiago Lobo Da Silva:** né, no na face aqui que pelo amor de Deus, velho. Não sei se você  
**Luiz Morais:** Rapaz,  
**Thiago Lobo Da Silva:** temite.  
**Luiz Morais:** eu já tive sinusit quando eu era adolescente, 18,  
**Thiago Lobo Da Silva:** Ah,  
**Luiz Morais:** 20 anos e aí aqui depois  
**Thiago Lobo Da Silva:** pode crer. Eu tenho um crônicas.  
**Luiz Morais:** do para cá, depois eu ficava aqui, não sempre depois eu sentia aqui na nuca,  
**Thiago Lobo Da Silva:** Eh,  
**Luiz Morais:** mas sentia mais aqui a caixa dos olhos aqui em cima no  
**Thiago Lobo Da Silva:** pode crer.  
**Luiz Morais:** nariz pros olhos. É,  
**Thiago Lobo Da Silva:** Dessa vez, dessa vez inflamou aqui.  
**Luiz Morais:** né?  
**Thiago Lobo Da Silva:** Não foi legal, mano. Nossa Senhora.  
   
 

### 00:02:50

   
**Luiz Morais:** Quando tem esse essa mudança de clima aí piora, né?  
**Thiago Lobo Da Silva:** Exatamente.  
**Luiz Morais:** E o Ops, gostar o Ops 4.7 ontem.  
**Thiago Lobo Da Silva:** Eu usei no meu uso pessoal aqui porque no copilot não tá disponível ainda, né?  
**Luiz Morais:** Ah, detetei no pessoal lá no Open Code, ele deu uma mensagem de erro lá, aí eu voltei pro pro quatro, por se ele funcionou. Agora eu tenho a licença também do do GPT Plus e aí eu uso Codex no compil.  
**Thiago Lobo Da Silva:** Ah, legal.  
**Luiz Morais:** uso Codex para usas até competicidade média e aquelas tem top uso o pela licença do copai tem as duas pessoal e aí é muito bom os dois cara trabalhando velho porque não gasta nunca nunca cheguei no limite e o acho que o Codex nem tem limite viu porque eu nunca cheguei limite.  
**Thiago Lobo Da Silva:** Aha.  
**Luiz Morais:** uso no uso desktop no no open cod uso tudo nunca chegou no limit não é tão bom como quanto o óbvio e usar os dois é muito legal fazendo projetinho pessoal basicamente a gente pensa a ideia aí fala para ele aí vai olhar de novo para ver se tem outras ideias e quando você tem outras ideias ele já implementou  
**Thiago Lobo Da Silva:** É,  
**Luiz Morais:** cara é uma velocidade tremenda  
**Thiago Lobo Da Silva:** mano.  
   
 

### 00:04:26

   
**Thiago Lobo Da Silva:** É muito, tá muito bom, cara.  
**Luiz Morais:** Tá demais,  
**Thiago Lobo Da Silva:** Tá bizarro.  
**Luiz Morais:** cara. S tá bizarro mesmo. Quase não precisa mais de revisão, né, mano? Um deck ainda precisa mais. Mas em fronte, fronte assim, projeto novo. Eu fiz um projetinho novo para treinar pessoal com spec Driven Develop SDD. entre as pastinhas de especificações eh de página de de dos domínios, cri os guidelines lá de de UI, de front, arquitetura. Cara, não precisa de revisão praticamente não.  
**Thiago Lobo Da Silva:** Não precisa,  
**Luiz Morais:** Pouquíssima coisa mesmo.  
**Thiago Lobo Da Silva:** cara. Não, eu coloquei um padrão,  
**Luiz Morais:** Pouquíssima  
**Thiago Lobo Da Silva:** coloquei um padrão aqui. Toda vez que ele faz toda vez que ele faz uma fature,  
**Luiz Morais:** coisa.  
**Thiago Lobo Da Silva:** ele faz três coisas. Ele ele roda o detect, roda o roda os testes, faz as full sut,  
**Luiz Morais:** Basta.  
**Thiago Lobo Da Silva:** daí ele atualiza a collection do Postman e as specs. Aí fica tudo  
**Luiz Morais:** Massa. Você já tá usando o cloud,  
   
 

### 00:05:25

   
**Thiago Lobo Da Silva:** pela acreditas. Não, ainda não chegou o e-mail para mim.  
**Luiz Morais:** pessoal? né? Eu já viu ele usando lá o quando você pede para ele consultar alguma coisa no projeto, ele usando research.  
**Thiago Lobo Da Silva:** Aham. Já errado uns três agentes, né?  
**Luiz Morais:** É aquele aquele agente lá que eu criei. É massa, mano. Escolhe usar sozinho. Demais. Muito gostoso mexer com essas coisas, né? pessoal vai entrar 5 minutos,  
**Thiago Lobo Da Silva:** Não sei, viu?  
**Luiz Morais:** né? Como passou 5 minutos, vamos fazer aqui registrado na na transcrição, hein?  
**Thiago Lobo Da Silva:** Pera aí. Você tá mutado, viu?  
**Luiz Morais:** Boa. Eh, da esquerda paraa direita. Ordemente, ó. Ontem eu fiz essa e adicionar eh esse essa auto ref na biometria. Habilitei a flag também que foi necessária para a o teste do Lúria. Isso aí daqui de enriquecer as business world para aumentar a precisão do agente de codificação, ela estava em p de revivendo algumas coisas, finalizei ela ontem.  
   
 

### 00:07:34

   
**Luiz Morais:** Eh, essa que está em blocket, apoiar teste drive fraud risk do L. Ontem, ã, passei para ele essa alteração que a gente fez aí na e no na flag. Eh, gerei nova biometria, pedi para ele realizar o teste, teve um comportamento como de cash lá, como tivesse indo para flag anterior, productor,  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** na verdade. E aí eu pedi para ele fazer outro teste, tô guardando outro teste com BPL externoide novo para evitar problema de teste. Tô aguardando ele. Daqui a pouco eu vou verificar.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** e estou realizando esse spike de migração, os componentes do MF. Ã, ele não está muito próximo do porque acabei envolvendo com essas outras demandas. Ah, agora eu vou pausar ele novamente para focar no teste aqui da CAF e resumo isso.  
**Thiago Lobo Da Silva:** Fechou. Bom demais. Eh, da CAF ali. Eu eu mandei para review ontem, acreditou tudo certo, consegui eh finalmente mandar. Depois dá uma olhada lá. Eh,  
**Luiz Morais:** А  
**Thiago Lobo Da Silva:** o outro ali, clica na Isso.  
   
 

### 00:09:11

   
**Thiago Lobo Da Silva:** Eu adicionei lá no naquele arquivo que ele gera, né, que eu esqueci o nome. Eh,  
**Luiz Morais:** Угуm.  
**Thiago Lobo Da Silva:** também tá em code review. Acho que eh relativamente simples. Poochei lá do parâmetro do documento gestion, né, que era um um o tipo o a string e que é def o tipo default dele. E aí tô só eu vou eu decidi esperar o review desse para fazer no V2 lá que daí confirmando no V1 eu já mando o V2 também. Aí já mando o V2 com a branch atualizada. Mas é a mesma coisa basicamente, né? Aí se aprovado o review, eu eu subo esse já dou um update na branch do V2 aqui e subo esse cara também, mas no mais sem impedimentos.  
**Luiz Morais:** Ah, boa. Eu vou fazer o review devido a ao de  
**Thiago Lobo Da Silva:** Beleza,  
**Luiz Morais:** refine  
**Thiago Lobo Da Silva:** beleza. Não, só precisei mandar nossa,  
**Luiz Morais:** deles.  
**Thiago Lobo Da Silva:** se eu puder, mudei nossa agenda lá para 1:35 às 2:20. Beleza?  
   
 

### 00:10:25

   
**Thiago Lobo Da Silva:** Aí já acho que você já vai ter voltado do almoço, senão já pode alterar lá.  
**Luiz Morais:** Boa.  
**Thiago Lobo Da Silva:** Mas a tarde toda tô livre, tá? três ali seria bom, porque daí a gente pode eh ficar mais tranquilo para sexta-feira. Aí, só confirmando também, segunda-feira a emenda aqui, né?  
**Luiz Morais:** Eh, o feriado é terça, dia 21. Na verdade, não confirmei com ninguém. Henrique aqui fora. Ele quem confirma.  
**Thiago Lobo Da Silva:** É porque o calendário oficial da Creditas tá como emenda.  
**Luiz Morais:** tá com emenda segunda. Então, segunda que é feriada, segunda,  
**Thiago Lobo Da Silva:** Não, o feriado é ter aqui, ó. Deixa eu te mandar.  
**Luiz Morais:** mas terça, no caso vai emendar,  
**Thiago Lobo Da Silva:** O feriad é no caso  
**Luiz Morais:** vai segunda, não vai ter.  
**Thiago Lobo Da Silva:** em menda da segunda, né?  
**Luiz Morais:** E aí vai ter compensação que você sabe  
**Thiago Lobo Da Silva:** Como assim?  
**Luiz Morais:** emenda segunda que você fala é que não vai ter expediente,  
**Thiago Lobo Da Silva:** Exatamente.  
**Luiz Morais:** né?  
**Thiago Lobo Da Silva:** Ó lá, é o canário oficial, né?  
   
 

### 00:11:24

   
**Luiz Morais:** Tá aqui sexta-feira, segunda, nome, segunda-feira, 20 emenda. Ponto facultativo. Ponto facultativo teria que compensar no caso emenda tu sabe compensar  
**Thiago Lobo Da Silva:** Então não é o o facultativo geralmente a gente trabalha, né? É opcional.  
**Luiz Morais:** depois.  
**Thiago Lobo Da Silva:** Então geralmente a gente trabalha ou um fica fora e aí depois compensa, né? Mas no caso é emenda oficial da Creditas,  
**Luiz Morais:** H  
**Thiago Lobo Da Silva:** então acho que ninguém vai trabalhar na verdade nem compensar.  
**Luiz Morais:** nem compensar, sabe?  
**Thiago Lobo Da Silva:** Compensar só ponto facultativo.  
**Luiz Morais:** Ah, Sejão, tá muito  
**Thiago Lobo Da Silva:** É, pô, é bom.  
**Luiz Morais:** bom.  
**Thiago Lobo Da Silva:** E ali, ó, teve emenda no dia 2 do01, né, que foi do ano novo, emenda oficial. Aí vai ter na sexta-feira ali do Corpus Crists, né, no próximo em junho. Então, emenda oficial a gente não trabalha.  
**Luiz Morais:** Então só voltamos quarta-feira, né? Legal.  
**Thiago Lobo Da Silva:** Só voltamos  
**Luiz Morais:** Vir esse post aqui.  
**Thiago Lobo Da Silva:** quarta-feira.  
**Luiz Morais:** Legal. Vou até mudar uma reunião que tava aqui da segunda. Boa. Não tinha nem visto esse post aqui.  
**Thiago Lobo Da Silva:** Fechou.  
**Luiz Morais:** Muito bom. Valeu. Fechou, né?  
**Thiago Lobo Da Silva:** Fechou, mestre.  
**Luiz Morais:** Valeu,  
**Thiago Lobo Da Silva:** É nós.  
**Luiz Morais:** Thagão.  
**Thiago Lobo Da Silva:** Até à tarde. Obrigadão.  
   
 

### A transcrição foi encerrada após 00:12:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 nov. 4, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <joana.dias@kanastra.com.br> <adriano.birnfeld@kanastra.com.br> <pedro.nogueira@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjExMDRUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?usp=drive_web&tab=t.mi05bhfk9i9r) 

  
  

### **Resumo**

Validação técnica com alinhamento operacional e planejamento migratório.  
  
**Validação de Web Hooks**  
Alinhamento do status de ativação de componentes e web hooks para garantir funcionamento operacional.  
  
**Cronograma de Migração**  
Definição da migração para segunda-feira para evitar riscos operacionais e garantir monitoramento adequado.  
  
**Fluxo de Renegociações**  
Esclarecimento sobre controle de estoque e tratamento de casos legados via arquivos.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Uso de arquivos para dados pré-tombamento** A adoção de arquivos para liquidar pendências legadas anteriores ao tombamento foi debatida, ficando pendente de confirmação técnica sobre validações e formatos.

  

## **Alinhada**

  - **Cronograma de migração do fundo** Ficou acordado que a migração do fundo ocorrerá com a virada técnica na sexta-feira e entrada em produção na segunda-feira.
  - **Regra de envio sequencial de movimentações** Ficou estabelecido que novas movimentações financeiras não serão enviadas enquanto a operação anterior não estiver totalmente conciliada.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Validar processamento de arquivos: Verificar a validacao na CERC para envios via arquivo e confirmar os modelos de Knab ou CSV aceitos. Disponibilizar os modelos de baixa e renegociacao para a equipe.
  - \[Thiago Caetano\] Confirmar retornos de arquivos: Validar se o sistema dispara web hooks ou retorna informacoes de processamento apos o envio de arquivos. Responder sobre essas configuracoes ate o inicio da tarde.
  - \[A equipe\] Analisar pendencias pos tombamento: Analisar as baixas e renegociacoes pendentes pos tombamento para definir um fluxo de correcao. Mapear as operacoes que podem ser resolvidas para evitar problemas futuros.

  
  

### **Detalhes**

**Validação de Web Hooks e Conciliação do Sistema**: Elisa Basbaum De Souza Vieira e Thiago Caetano alinharam o status de ativação de componentes do sistema, verificando com Ítalo se os web hooks estão ligados e a conciliação desativada para evitar problemas operacionais anteriores. Elisa Basbaum De Souza Vieira destacou que a verificação serve para garantir o funcionamento correto antes de validar os retornos ([00:05:57](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.78l0uv3bawm0)).

-----

**Configuração do Botão de Fechamento de Sessão e Equipe de Apoio**: Elisa Basbaum De Souza Vieira apontou que o botão de fechamento de sessão estava desligado no auto 11 e ligado no tempos 4, exigindo alinhamento. Para acompanhar a operação e dar suporte, Thiago Caetano confirmou a presença de Ítalo, Gabriel Moraes (gerente da área de tecnologia) e Panzan no canal de monitoramento ([00:04:33](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.5fornc5jz9q3)).

-----

**Cronograma de Migração para o Auto 10**: Elisa Basbaum De Souza Vieira e Thiago Caetano discutiram a data de virada do auto 10 para a produção, que foi definida para segunda-feira. A mudança foi acordada para evitar migrar fundos em dias seguidos, o que geraria riscos operacionais e falta de tempo hábil para monitoramento, visto que o fundo é o maior deles ([00:05:57](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.78l0uv3bawm0)). Ficou estabelecido que a equipe técnica fará a migração na sexta-feira de madrugada para que o sistema abra já atualizado na segunda-feira ([00:09:03](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.nhscsg6yhno0)).

-----

**Fluxo de Renegociações e Validação de Estoques**: Thiago Caetano levantou dúvidas sobre o fluxo atual de renegociações após a saída de Laura da Kanastra, com a entrada de Otávio, Ian e o monitoramento de Thiago Caetano ([00:09:03](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.nhscsg6yhno0)), questionando se o time de Elisa Basbaum De Souza Vieira realiza pré-validação de estoque. Elisa Basbaum De Souza Vieira esclareceu que o controle é feito enviando apenas uma nova movimentação após a anterior ser 100% conciliada, evitando informações descasadas ([00:10:06](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.kb18ecxy2y6q)). Rafael Macedo pontuou que a curto prazo as baixas pendentes podem gerar gargalos, mas concordou que a longo prazo os estoques ficarão equiparados ([00:13:44](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.sf9guhcpr8tk)). Jéssica Alexandre Evangelista participou para perguntar sobre casos legados parados há mais de 30 dias, e Elisa Basbaum De Souza Vieira indicou que esses casos devem ser enviados no canal de rollout ([00:14:29](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.q0e0q2x4u1mk)).

-----

**Uso de Arquivos para Casos Legados e Validação na CERC**: Thiago Caetano abordou a possibilidade de utilizar arquivos (como CSV, Excel ou Knab) como medida de último caso para dados legados caso as APIs falhem, embora recomende evitar para manter a rastreabilidade ([00:17:56](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.n68a22a0r7mz)). O grupo debateu se operações pré-tombamento (antes de 03/11 do tempos 2) poderiam ser enviadas via arquivo para limpar o estoque pendente sem afetar as movimentações atuais ([00:19:04](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.5wmpxxglk2g6)) ([00:22:02](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.l3kkxaf619oz)). Rafael Macedo e Elisa Basbaum De Souza Vieira concordaram que eventos pós-tombamento devem seguir via API, enquanto os eventos pré-tombamento podem ser tratados por arquivo, desde que Thiago Caetano confirme se há validação na CERC para envios via arquivo e qual o modelo correto de Knab ([00:21:10](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.bhfg4xqa6u3i)). Thiago Caetano comprometeu-se a verificar os detalhes técnicos do retorno via web hook e retornar com a resposta e os modelos até o início da tarde ([00:20:19](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.5d264o97wp6z)) ([00:23:37](https://docs.google.com/document/d/1VRiOkHedT5hsxwvMdqGkDgM15VFWLz9e-gi8ztdsNqo/edit?ouid=108913238464406425154#heading=h.47zcr9g491lo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_yU0upaiUXWrObzOqSvEDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 4, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:16**

  

**Elisa Basbaum De Souza Vieira:** E aí, senhor?

**Rafael Macedo:** Bom dia. E aí,

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Rafael Macedo:** tudo certo?

**Elisa Basbaum De Souza Vieira:** Tudo bem você?

**Ingrid Rodrigues:** E aí,

**Rafael Macedo:** Tirando a sinusite,

**Ingrid Rodrigues:** Rafa?

**Rafael Macedo:** tá tudo ótimo.

**Elisa Basbaum De Souza Vieira:** Ixe.

**Ingrid Rodrigues:** Meu, tá todo mundo doente nesse tempo,

**Rafael Macedo:** Uma fungada aqui,

**Elisa Basbaum De Souza Vieira:** Ah,

**Rafael Macedo:** outra reunião ali. Tava até ajustando aqui algumas para ver se descanso um pouco.

**Elisa Basbaum De Souza Vieira:** é ruim. Normalmente vem pós em person,

**Ingrid Rodrigues:** né?

**Elisa Basbaum De Souza Vieira:** né? Mas esse aí já veio antes.

**Rafael Macedo:** Eu não se não sei nem o que esperar do pós em person agora.

**Ingrid Rodrigues:** Угуm.

**Elisa Basbaum De Souza Vieira:** O Murilo tá ruim também. Todo mundo ruim.

**Rafael Macedo:** Ai, Deus. Mas e aí?

**Elisa Basbaum De Souza Vieira:** Mas ó, Rafa, a gente marcou,

**Rafael Macedo:** Vamos o fundo.

**Elisa Basbaum De Souza Vieira:** migramos.

  
  

### **00:00:51**

  

**Rafael Macedo:** Migramos. Boa.

**Elisa Basbaum De Souza Vieira:** Pode falar que a gente marcou um rap hour terça-feira de Kanastra e banguelas. Aí vem ven. Se você quiser ir,

**Rafael Macedo:** Entendi. Muito obrigado.

**Elisa Basbaum De Souza Vieira:** tá convidado.

**Rafael Macedo:** Terça-feira. Onde que será?

**Elisa Basbaum De Souza Vieira:** Quarta. Quarta ou aonde a gente ainda não sabe,

**Rafael Macedo:** Quarta.

**Elisa Basbaum De Souza Vieira:** a gente descobre até quarta-feira.

**Rafael Macedo:** Entendi. Quem que vai?

**Elisa Basbaum De Souza Vieira:** Até o momento a gente tem o Laécio, a Carol, o Moreira. A gente vai tentar arrastar,

**Ingrid Rodrigues:** Oh.

**Elisa Basbaum De Souza Vieira:** eu, a Ingrid. Aí vou chamar a Carla também.

**Rafael Macedo:** Estarei lá confirmado.

**Elisa Basbaum De Souza Vieira:** Vou chamar a Belle também, Renate. Porque vai ser banguela. Daí a gente já chama também benefícios ali.

**Rafael Macedo:** É, tem que chorar todo mundo na pitanga que tá envolvido nisso, né?

**Elisa Basbaum De Souza Vieira:** Exato.

**Rafael Macedo:** Entendi.

**Elisa Basbaum De Souza Vieira:** Miriam.

**Rafael Macedo:** Eita, deixa eu desligar essas notas, né? Agora que eu

  
  

### **A sessão foi encerrada após 00:01:40**

  

### **00:03:39**

  

**Thiago Caetano:** era

**Elisa Basbaum De Souza Vieira:** acho que do nosso lado também não vai vir mais ninguém. Tá se Rodrigo.

**Thiago Caetano:** também acho também acho que do meu não.

**Elisa Basbaum De Souza Vieira:** Mas acho que hoje é rápido, é só alinhar quando tempo os dois. A gente tá ligando as coisas aqui para para validar que tá tudo funcionando.

**Thiago Caetano:** Uhum.

**Elisa Basbaum De Souza Vieira:** A gente ainda não tem atualizações se já funcionou tudo. Aí eu pedi ali pro Ítalo confirmar de novo porque ele confirmou na semana passada, mas eu perguntei ali se os web hooks estão ligados mesmo, porque do último fundo não tavam. E a parte da conciliação se ela tá desativada também para para não ter aquele problema que a gente teve nos outros de a conciliação parada.

**Thiago Caetano:** Deixa eu ver, deixa eu ver isse aqui já.

**Elisa Basbaum De Souza Vieira:** Aí também tem o ponto de pular a etapa da do fechamento de sessão. Eu esqueci de mandar lá aquele botão que eles têm que

  
  

### **00:04:33**

  

**Thiago Caetano:** Como assim? Pular fechamento de sessão.

**Elisa Basbaum De Souza Vieira:** apertar para fechar a sessão que no auto 11 tava desligado e a gente descobriu que no

**Thiago Caetano:** Ah, tá.

**Elisa Basbaum De Souza Vieira:** tempos 4 tava ligado.

**Thiago Caetano:** Eh, pera aí, só reaptou para mim. Eh, consiliar.

**Elisa Basbaum De Souza Vieira:** Web hooks ligados.

**Thiago Caetano:** Uhum.

**Elisa Basbaum De Souza Vieira:** Conciliação desligada e eh fechamento, botão de fechar a sessão também desligado. E aí, quem que vai ficar no lugar do Didico mesmo? Além do Ítalo?

**Thiago Caetano:** É o mesmo.

**Elisa Basbaum De Souza Vieira:** Mas se a gente vai ficar só o

**Thiago Caetano:** Tem tem tem o Morais também. Deixa eu ver se ele tá no canal. Eu acho que ele já tá lá. Eu acho que ele já tá lá. Eu avisei ele ontem, tá? Ele já tá lá sim. Ele tá acompanhando também, tá?

**Elisa Basbaum De Souza Vieira:** bom.

**Thiago Caetano:** Tem o Panzan também.

**Elisa Basbaum De Souza Vieira:** Quem quer mor

  
  

### **00:05:57**

  

**Thiago Caetano:** Gabriel Moraes, ele também é outro gerente da da área de tecnologia aqui, tá? Mas se ninguém respondeu, eu não vê, me liga aí. Eles vão fazer o acontecer.

**Elisa Basbaum De Souza Vieira:** vamos esperar ali. a gente vai processar e a gente vê se vai vir os retornos e tudo mais. E eu espero que o você já perguntou aí também, né? O Itítalo vai responder ali,

**Thiago Caetano:** Já mandei para eles aqui, mas eles me mostrou ontem. Eu acho que eu consigo verificar. Tô tentando aqui enquanto a gente conversa.

**Elisa Basbaum De Souza Vieira:** tá? Eh, e aí o auto 10, então, segunda-feira é ligado, né, que aí eu acho que o Rafa falou com você ontem pra gente auto 10 a produção estarem no segundo segunda-feira.

**Thiago Caetano:** Isso, isso, isso foi mais algo interno de vocês, só para eu entender, para não impactar aí os fluxos, né, para não ficar muito corrido.

**Elisa Basbaum De Souza Vieira:** É porque migrar amanhã, a gente acabando de migrar um, aí pode ficar complicado porque a gente não sabe o que que pode ser que aconteça.

  
  

### **00:07:06**

  

**Elisa Basbaum De Souza Vieira:** Então brigar o fundo distrido do outro fica ruim pra gente. Como a gente entendido que ia ser na segunda, aí a gente ia ter um dia entre dois, aí beleza, amanhã a gente migras mais um. Aí a gente combinou aqui que é melhor na segunda-feira porque a gente ganha esse tempo para ver o tempo os dois por ele ser o maior dos fundos. A gente pode ter algum problema.

**Thiago Caetano:** Não deu para colocar. Pera aí, dá só um minutinho.

**Ingrid Rodrigues:** Так.

**Thiago Caetano:** Desculpa, pessoal. O pessoal tá aqui em casa arrumando o ar condicionado, aí eles estavam saindo. Agora já tô livre.

**Elisa Basbaum De Souza Vieira:** Bem, eh,

**Thiago Caetano:** Eh,

**Elisa Basbaum De Souza Vieira:** não é só pra gente não ter um fundo depois do outro e a gente ter problemas.

**Thiago Caetano:** não,

**Elisa Basbaum De Souza Vieira:** Aí a gente falou para segunda-feira.

**Thiago Caetano:** eu eu só queria entender mesmo. Por mim não tem não tem nenhum problema não, tá?

  
  

### **00:09:03**

  

**Elisa Basbaum De Souza Vieira:** Aí é só garantir que é na segunda, porque senão a gente vai passar muito do prazo, tá?

**Thiago Caetano:** Não, tá tranquilo. Fechamento de sexta, né? para segunda já abrir.

**Elisa Basbaum De Souza Vieira:** É vocês migrarem sexta-feira de madrugada para na segunda-feira a gente acordar e já tá no fundo no novo sistema.

**Thiago Caetano:** Perfeito, perfeito.

**Elisa Basbaum De Souza Vieira:** Aí a a angar já tá de acordo também. Acho que é isso, Rafa.

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** Tem algum ponto?

**Thiago Caetano:** Eu tenho,

**Rafael Macedo:** Nenhum.

**Thiago Caetano:** eu tenho, eh, Eh, eu tenho um call de renegociação com a Jéssica às 11. Você acha que você consegue entrar, Elisa?

**Elisa Basbaum De Souza Vieira:** Put, deixa eu ver hoje minha agenda.

**Thiago Caetano:** Se se sen não tudo bem. Eu só queria tipo assim entender como é. Eu acho que você pode me adiantar aqui, então, aproveitar que a gente falou rápido, como que tá sendo o fluxo do lado de vocês agora, porque assim, dando até visibilidade para vocês, a Laura saiu da canasta, tá?

  
  

### **00:10:06**

  

**Thiago Caetano:** E aí ela que tava tocando mais essa frente de renegociação aqui, vai voltar com o Otávio, vai entrar um um outro rapaz que é o que é o Ian e eu vou vou sumir de novo aqui para monitorar eles. Então eu queria ver o que que mudou do lado de vocês, como que tá sendo feito o envio para eu saber como ajudar o pessoal aqui também, tá?

**Elisa Basbaum De Souza Vieira:** Como assim? O que mudou? Que sentido?

**Thiago Caetano:** É, é porque no fluxo antigo vocês recebiam renegociação do cliente e já disparava pro fundo sem nenhuma sem nenhuma eh eh

**Elisa Basbaum De Souza Vieira:** Ah, tá.

**Thiago Caetano:** pré-validação. Aí foi algo que que a gente combinou no passado, que eu não sei se foi feito, entendeu? de ter alguma prevévalidação do lado de vocês com os estoques para enviar só as renegociações

**Elisa Basbaum De Souza Vieira:** Não,

**Thiago Caetano:** que de dos contratos e parcelas que de fato estão no estoque aqui, né?

**Elisa Basbaum De Souza Vieira:** não. A gente falou que acho que a gente já falou isso mais algumas vezes, que a gente não tá validando estoque justamente porque se vocês validam do lado de vocês que só vai vão processar coisas, só vão retornar uma conformação depois que aquilo for realmente validado na cera,

  
  

### **00:11:16**

  

**Elisa Basbaum De Souza Vieira:** isso vai se arrumar com o tempo, porque não faz sentido no a visão de desenvolvimento a gente ficar toda hora que a gente manda informação, a gente checar do lado de vocês. Eh, o que a gente tá fazendo para garantir que o estoque comece a ficar igual? a gente não manda uma uma nova informação se a outra informação não for conciliada direito do lado de vocês. Então, se, por exemplo, tiver uma baixa pendente e uma renegociação no mesmo dia, a gente não é mandar as duas informações ao mesmo tempo para vocês, vocês vão receber essa informação descasada do que a gente tá do nosso lado. Então, se a gente fez primeira baixa aqui no contrato, a gente vai mandar a baixa para vocês, vocês vão retornar essa baixa pra gente, a gente vai mandar renegociação para vocês, vocês vão mandar renegociação de volta. Então a gente, enquanto vocês não derem o OK, que aquilo foi feito, a primeira informação, a gente não vai mandar a segunda.

  
  

### **00:12:00**

  

**Elisa Basbaum De Souza Vieira:** E aí com isso, a gente vai ter os estoques cada vez mais parecidos e em algum momento eles vão ficar iguais,

**Thiago Caetano:** Entendi.

**Elisa Basbaum De Souza Vieira:** tá?

**Thiago Caetano:** E e vocês estão fazendo uma gestão de web hook aí do lado de vocês. Eu digo no sentido de beleza, eh, não tem nenhuma pendência aqui esse contrato, vou mandar a renegociação,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** mas eu recebi uma invalidação e aí se atualiza aí na sua base, como que fica?

**Elisa Basbaum De Souza Vieira:** É, a gente não manda uma nova movimentação enquanto anterior não estiver 100% OK. Então, se a baixa, por exemplo, tá pendente porque não achou aquela parcela em estoque, a gente não vai mandar Reneg. a gente vai segurar aquela reneg até essa baixa ser ser resolvida. Aí a Reneg vai que a gente garante que tudo que acontece do lado Creditas vai acontecer exatamente igual do mesmo ao mesmo momento, né, na ordem que vai acontecer na Kanastra.

**Thiago Caetano:** E isso assim, eh, eu caso de não tem nenhuma baixa pendente, agora você já pode enviar a Reneg, quando você envia e recebe algum erro ou alguma invalidação,

  
  

### **00:12:58**

  

**Elisa Basbaum De Souza Vieira:** Sim,

**Thiago Caetano:** você tá fazendo essa gestão do lado de vocês.

**Elisa Basbaum De Souza Vieira:** sim. a gente tem o controle dos erros e aí aparece ali na tela pro time da Jéssica olhar.

**Thiago Caetano:** Tá. Quer falar aí,

**Rafael Macedo:** O Eli,

**Thiago Caetano:** Rafa?

**Rafael Macedo:** só aproveitando a gente, não sei se já tem, tá bom? Talvez você já respondeu para outra pessoa e eu que tô por fora.

**Elisa Basbaum De Souza Vieira:** Uhum.

**Rafael Macedo:** Eh, tem já uma forma da gente atuar nessas baixas pendentes ou ainda continua enviando para você e você se comunica com

**Elisa Basbaum De Souza Vieira:** É, ainda não, ainda não. A gente vai ainda vai colocar lá aquele CSV, alguma coisa, uma forma da gente ver, tá?

**Rafael Macedo:** Tá bom.

**Elisa Basbaum De Souza Vieira:** Mas ainda não.

**Rafael Macedo:** Beleza.

**Elisa Basbaum De Souza Vieira:** Ou a gente vai escutar quando vocês baixarem direto na Kanastra,

**Rafael Macedo:** Esse tá bom.

**Elisa Basbaum De Souza Vieira:** mas ainda a gente não conseguiu fazer,

**Rafael Macedo:** E esse me preocupa mais agora com o tombamento do tempos dois, tá bom?

  
  

### **00:13:44**

  

**Rafael Macedo:** Eh,

**Elisa Basbaum De Souza Vieira:** tá?

**Rafael Macedo:** ali a gente ainda tem bastante coisa com baixa pendente que a gente deveria estar atuando,

**Elisa Basbaum De Souza Vieira:** Угуm.

**Rafael Macedo:** mas eu concordo, viu, tia? Eu acho que a forma como a Elisa tá organizando, acho que a curto prazo vai ser um problema, mas a longo prazo a gente começa a receber cada vez mais os estoques equiparados, tá bom? O ponto é, se tu não tiver essa ação da gente conseguir corrigir o que tá impedindo, porque são eventos mais do passado, né? Então às vez a gente vai ter uma renegu preso, mas quando bater aí vai estar descasado o estoque. Enquanto a gente não conseguir atuar para deixar o estoque parado para liberar os novos eventos, a gente continua tendo problema. Mas depois, pelo que a gente simulou aqui, vai ficar um cenário bem bom, viu?

**Thiago Caetano:** Boa.

**Elisa Basbaum De Souza Vieira:** É, a gente tá só entendendo aqui, Rafa, como que vai ser a melhor forma para vocês fazerem isso. A gente tá aprendendo como a gente tá corrigindo os que vocês mandam pra gente depois ver como a gente faz uma

  
  

### **00:14:29**

  

**Rafael Macedo:** Bom,

**Elisa Basbaum De Souza Vieira:** feature,

**Rafael Macedo:** perfeito.

**Elisa Basbaum De Souza Vieira:** tá? Mas aí por enquanto é isso. Se vocês tiverem, eu acho que o o Gui tinha me mandado que tinha bastante bote pendente do tempos dois, se ele mandar pra gente os custódia em tudo, a gente baixa tudo, tá?

**Rafael Macedo:** Perfeito. Tá bom.

**Jéssica Alexandre Evangelista:** Pessoal,

**Thiago Caetano:** Oli.

**Jéssica Alexandre Evangelista:** bom dia.

**Thiago Caetano:** Bom dia. Já pode falar.

**Jéssica Alexandre Evangelista:** Tudo bem? Mas pode falar.

**Thiago Caetano:** Depois eu tiro minha dúvida.

**Jéssica Alexandre Evangelista:** Boa. Eu não sei se já foi alinhado aqui, mas como teve essa mudança do Tempos dois, né? Voltei aí de férias. Eh, eu queria só entender dos casos legado, que era aqueles casos que a gente não tava conseguindo mandar. Quem tava acompanhando era mais,

**Thiago Caetano:** Uhum.

**Jéssica Alexandre Evangelista:** né, a Laura, o Otávio também, que era aqueles casos de erro de ID, erro de Reneg anterior para esses com essa virada de chave, né?

  
  

### **00:15:13**

  

**Jéssica Alexandre Evangelista:** Eu entendo que os diários provavelmente são os casos que estão passando,

**Thiago Caetano:** FR.

**Jéssica Alexandre Evangelista:** que a gente não vai ter problema, mas para esse legado que ficou ainda, como que vai ser a tratativa? se vai precisar esperar o o seu time, né, do TI fazer algum tipo de validação. E aí do nosso lado, a gente pede ali pro time da delisa orientar sobre envio via PI ou ainda precisa aguardar algum retorno efetivo?

**Ingrid Rodrigues:** M.

**Jéssica Alexandre Evangelista:** da parte técnica para antes de reenviar, que são todos aqueles casos da tradú pro Thago, porque eu acho que a partir do da resposta do Thago,

**Thiago Caetano:** Eh

**Jéssica Alexandre Evangelista:** a Elisa vai conseguir ajudar sobre o reenvio, tá? Mas são casos de renegociações paradas há mais de 30 dias ali, né? que a gente já tentou o reenvio, mas tem erro de ID ou erro de Reneg anterior.

**Thiago Caetano:** Eh, então eu queria ver com a Elisa, tá? Tipo, como que mudou esse processo do lado de vocês para casos legados, né? Não são renegociações novas.

  
  

### **00:16:18**

  

**Thiago Caetano:** Como que tá sendo essa comunicação interna de vocês? Você passa uma base para ela, para ela tentar reenviar de cá. Não tá sendo feito ainda. Como que tá isso?

**Elisa Basbaum De Souza Vieira:** Não é,

**Jéssica Alexandre Evangelista:** pelo que pelo que o Tibi passou ali,

**Elisa Basbaum De Souza Vieira:** pode falar.

**Jéssica Alexandre Evangelista:** eu acho que teve casos ali que a maioria do diário passou e teve um ou outro que deve teve erro, né, usando o exemplo do auto 11. Eh, só que também o legado ainda não foi enviado. Aí eu queria entender até aproveitando o fórum se a gente abre chamado ou se vai ser tratado também naquele outro slide.

**Elisa Basbaum De Souza Vieira:** Não, a gente pode forçar o envio como se fosse o de agora, só que pode ser que dê erro. Aí se der erro de estoque, tal, vai ter que entender se a parcela não tá lá e aí tem que fazer aquela análise. E aí eu não sei como que a gente trata. Se a gente não souber como tratar, é para mandar com base do estoque atual, sei lá, a gente pode resolver.

  
  

### **00:17:08**

  

**Elisa Basbaum De Souza Vieira:** Então, tipo, se vocês passarem o que é para fazer, a gente faz. Eu só não sei o que que é para fazer.

**Jéssica Alexandre Evangelista:** Tá, mas aí abrir chamado normal,

**Elisa Basbaum De Souza Vieira:** Não, não precisa abrir chamada,

**Jéssica Alexandre Evangelista:** então não na trad,

**Elisa Basbaum De Souza Vieira:** não. Manda no canal daquele rollout ali.

**Jéssica Alexandre Evangelista:** tá?

**Elisa Basbaum De Souza Vieira:** É no canal do rollout.

**Thiago Caetano:** Ô, ô, Elisa, então você consegue reenviar renegociações antigas e não mal, só novas.

**Elisa Basbaum De Souza Vieira:** É, a gente faz o envio do que tem pendente,

**Thiago Caetano:** Eu eu eu tenho

**Elisa Basbaum De Souza Vieira:** se a gente consegue, só que precisa, não, que eu só preciso saber se vai dar erro, o que que a gente faz com esse erro, entendeu?

**Thiago Caetano:** sim, eu eu tenho uma sugestão que eu não queria dar, tá? Eh, mesmo que a gente migrou pro sistema novo e tá operando via PI, eh, e aí eles acham que vai partir mais de você, tá?

  
  

### **00:17:56**

  

**Thiago Caetano:** de falar, cara, a gente vai demorar x tempo para desenvolver algo aqui pro Rafa conseguir enviar as baixas pendentes. O sistema ainda consegue acatar arquivos. Eu quero fugir ao máximo disso. Eu acho que a gente só deveria usar isso se fosse algo muito crítico, tá? Falar, pô, a gente não tá conseguindo enviar na PI, a gente não chegou em alguma outra solução aqui e a gente precisa liberar o caixa, por exemplo. Podemos enviar um arquivo? Sim, pode enviar um arquivo, tá? Acho que isso é algo que eu queria deixar aí na cabeça de vocês. Eu não sei se vocês sabiam disso ou não, mas só reforçando que seria o último do último como caso aqui, tá?

**Jéssica Alexandre Evangelista:** Eu mesma não sabia que a gente questionou a Laura, foi dito que depois, eu acho que até a Laura e Otávio quando mudasse para PI não podia mais mandar o arquivo.

**Thiago Caetano:** É, eu acho que no seu do seu lado, Gé, eu recomendaria não utilizar mesmo arquivo, tá? de de maneira alguma, até para não perder rastreabilidade do nosso lado, lado de vocês.

  
  

### **00:19:04**

  

**Thiago Caetano:** Eh, mas do lado de sessão, principalmente sessão de venda, né? Eh, eu tenho medo de algum dia a gente ter que ter uma redundância aqui, por isso que eu deixei habilitado os arquivos, tá? Eh, agora de de Reneg, cara, também vamos falar que quebrou todas as API, os hooks e a gente tá com 100.000 casos de Reneg parado, a gente conseguiria atuar daqui também, tá? Acho que respondendo sua dúvida lá do começo, né, Jess, como que a gente tem que receber isso e como que a gente consegue processar? a gente de maneira ideal deveria receber via PI normalmente, tanto para caso novo quanto para caso legado. Mas fogo crítico, a gente pensa numa segunda solução, tá?

**Elisa Basbaum De Souza Vieira:** Arquiva. Você diz o CSV lá, o que importa no portal, os Excel.

**Thiago Caetano:** Tanto Excel quanto Knab, tá?

**Elisa Basbaum De Souza Vieira:** Ah, tá. Yeah.

**Rafael Macedo:** Oi, Eli. Eh, será que toda operação pré-data de tombamento a gente poderia andar via arquivo?

**Elisa Basbaum De Souza Vieira:** Eu tô pensando aqui, Ingrid, me ajuda a pensar no no fluxo.

  
  

### **00:20:19**

  

**Elisa Basbaum De Souza Vieira:** Se é antes, as movimentações atuais não vão afetar.

**Rafael Macedo:** Não,

**Ingrid Rodrigues:** Exato.

**Rafael Macedo:** mas elas vão ficar pendentes enquanto a gente não corrigir essas operações anteriores a isso, né?

**Elisa Basbaum De Souza Vieira:** É, talvez vocês possam corrigir

**Ingrid Rodrigues:** Deixa eu tirar uma dúvida com o Thaago. Vamos lá. a gente subiu um arquivo, um Knab, beleza? A comunicação do que aconteceu, o retorno desse KNAB, vai tá no portal da Canastra, vai ser enviado via web hook. O que que acontece com esse retorno?

**Thiago Caetano:** Isso eu tenho que ver. Isso é um ponto que eu anotei aqui ontem para eu ver. Se vocês enviarem o arquivo,

**Elisa Basbaum De Souza Vieira:** O o Didico tinha falado que

**Thiago Caetano:** se continua disparando os hooks ou não. Se é só quando você envia P aí,

**Elisa Basbaum De Souza Vieira:** sim, o Didico tinha falado que enviavam, tá?

**Thiago Caetano:** tá?

**Rafael Macedo:** E e e dúvida ti, por exemplo, antes a gente subir um arquivo de baixa, eh, não tinha uma verificação na CERC.

  
  

### **00:21:10**

  

**Rafael Macedo:** Se eu subir hoje esse arquivo e tiver algum problema na CERC ou não tem validação quando é via arquivo?

**Thiago Caetano:** Boa pergunta. Tô, tô notando aqui web hook se tem retorno,

**Ingrid Rodrigues:** É,

**Thiago Caetano:** se vale Так.

**Ingrid Rodrigues:** meu receio aqui é a gente descasar ainda mais as informações e ficar completamente perdido aqui do que que tá certo, o que que tá errado.

**Elisa Basbaum De Souza Vieira:** É, é que eu acho que se for a gente a gente garantir que só faria Yeah. Temos de datas pré-tombamento só neste momento e nunca mais

**Ingrid Rodrigues:** Okay.

**Elisa Basbaum De Souza Vieira:** ninguém manda nenhum arquivo ali. Eu acho que pode ser. Eu acho que o caminho é não é tão problemático, porque considerando que a gente não tem nenhuma movimentação que vai se embananar na outra.

**Ingrid Rodrigues:** E aí o retorno é vi web hook.

**Elisa Basbaum De Souza Vieira:** Agora aí acho que a gente não precisa ouvir retorno disso porque é meio que tipo,

**Jéssica Alexandre Evangelista:** Falou que você vai est ajustada, né?

  
  

### **00:22:02**

  

**Elisa Basbaum De Souza Vieira:** é o fundo, é como se o fundo tivesse sido migrado com essas informações corretas, entre aspas.

**Ingrid Rodrigues:** Entendi.

**Rafael Macedo:** Agora,

**Elisa Basbaum De Souza Vieira:** Então o nosso sistema nunca soube delas também.

**Rafael Macedo:** agora eu concordo com você. Eu não faria nenhuma movimentação via arquivo de um de um evento pós tombamento.

**Elisa Basbaum De Souza Vieira:** Isso então.

**Rafael Macedo:** Isso porque aí eu acho que a gente perde o lastro do que vocês vão estar esperando de retorno que tem sempre que enviado. Vai furar fila e a ideia não é furar fila.

**Elisa Basbaum De Souza Vieira:** Exato. Exato.

**Rafael Macedo:** Agora se é antes de tombamento, eu acho que dá para matar.

**Elisa Basbaum De Souza Vieira:** É, eu acho que vocês podem fazer assim. Aí é isso. Até a data do três do tempos dois, né? 3/11, porque aí o estoque pra gente estaria zero, né, entre aspas, zerado. E aí vocês conseguiriam que acho que a gente não vai barrar, não vai bater com nada que a gente tá mandando agora.

  
  

### **00:22:47**

  

**Rafael Macedo:** Não vai.

**Elisa Basbaum De Souza Vieira:** Não vai mandar baixa de amanhã.

**Rafael Macedo:** É,

**Elisa Basbaum De Souza Vieira:** Aí eu vou aí eu vou ficar chateada com vocês.

**Rafael Macedo:** não, aí não tem como. Eu acho que aqui pra gente tomar essa decisão, ti, então confirma se vai ter validação na CERC, eh, se ainda é por onde a gente colocava os kinabs ou se tem que ser via CSV,

**Thiago Caetano:** Угу.

**Rafael Macedo:** só pra gente entender os modelos que tem que seguir. E aí tendo esses retornos Eli a gente ajusta até para vocês não terem que ficar enviando. A gente só se comunica com vocês do que for. Putz, é uma baixa pendente pós tombamento do auto 11. uma baixa pendente pós tombamento do Tempos 4.

**Thiago Caetano:** Okay.

**Rafael Macedo:** É uma Reneg pós. Tudo que for pós a gente manda para vocês. O que for pré a gente ganha autonomia de limpando.

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Jéssica Alexandre Evangelista:** Então aí só para confirmar hoje mesmo migrando ali para essa parte da PI aí se hoje o time mandar algum caso pendente ali tempo os dois viarqu arquivo, não vai ter problema,

  
  

### **00:23:37**

  

**Thiago Caetano:** Não, deixa eu verificar antes,

**Rafael Macedo:** É, deixa,

**Thiago Caetano:** tá?

**Jéssica Alexandre Evangelista:** tá?

**Rafael Macedo:** deixa ele confirmar primeiro.

**Jéssica Alexandre Evangelista:** confirma, por favor,

**Thiago Caetano:** Aí só para eu só para eu confirmar aqui o que na de vocês é

**Jéssica Alexandre Evangelista:** que aí a gente M.

**Thiago Caetano:** 550, né? Não é 444 não, né?

**Rafael Macedo:** Ambos a gente consegue enviar. O gerador ele é pronto pros dois modelos,

**Thiago Caetano:** Ah, boa.

**Rafael Macedo:** tá bom? Eu só acho que não tenho gerador ainda pro modelo do CSV de vocês, mas se tiver a gente cria aqui em uma horinha. Fica pronto.

**Thiago Caetano:** Não, aceita que namb. Eu não, eu acho que a única coisa que muda que se eu não me engano vocês subiam ponto Ren, né? Pon rem. Eu acho que ele aceita p txt. Isso eu vou confirmar aqui também.

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** Eu anotei,

**Rafael Macedo:** Beleza, confirma, manda o modelo pra gente, tanto de baixa quanto de de Reneg e a gente tenta seguir para ir deixando melhor.

  
  

### **00:24:27**

  

**Thiago Caetano:** tá?

**Rafael Macedo:** E aí em paralelo Eli a gente vai pensando em como que a gente chega no modelo ideal de fazer as baixas pendentes as renegues pendentes pós tombamento.

**Elisa Basbaum De Souza Vieira:** Sim. É isso que eu tô, eu pedi para as meninas pensarem ali enquanto eles estão corrigindo os problemas pra gente ver como fazer.

**Rafael Macedo:** Tá bom. Beleza.

**Elisa Basbaum De Souza Vieira:** Não é isso. Eu

**Rafael Macedo:** É isso.

**Thiago Caetano:** É isso. Já a gente fala do dos casos pendentes 11 horas, tá?

**Jéssica Alexandre Evangelista:** Tá bom.

**Rafael Macedo:** Obrigado, viu,

**Jéssica Alexandre Evangelista:** Deixa lá.

**Rafael Macedo:** gente? Ô, Ti, você acha que retorna a gente até que horas? Mais ou menos?

**Thiago Caetano:** Acho que até no começo da tarde, no máximo.

**Rafael Macedo:** Fechou? Beleza,

**Jéssica Alexandre Evangelista:** Elis Ingrid, vocês conseguem ficar 5 minutos, por favor? ou um outro, não sei. Obrigada.

**Thiago Caetano:** Terma

**Rafael Macedo:** valeu, gente.

**Jéssica Alexandre Evangelista:** Tchau.

**Rafael Macedo:** Tchau. C.

**Jéssica Alexandre Evangelista:** Tchau,

**Elisa Basbaum De Souza Vieira:** sei que a gente tá te ignorando.

**Jéssica Alexandre Evangelista:** gente.

**Elisa Basbaum De Souza Vieira:** Perdão, eu ia responder sua mensagem.

**Jéssica Alexandre Evangelista:** Deixa eu só parar de Deixa eu só parar de anotar aqui para não confundir os assuntos. M.

  
  

### **A transcrição foi encerrada após 00:25:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
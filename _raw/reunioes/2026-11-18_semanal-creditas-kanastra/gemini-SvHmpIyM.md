# **ð Observações**  

 nov. 18, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <joana.dias@kanastra.com.br> <adriano.birnfeld@kanastra.com.br> <pedro.nogueira@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjExMThUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?usp=drive_web&tab=t.w9m0d7yshst9) 

  
  

### **Resumo**

Problemas de webhooks e falhas de pagamento discutidos com ajustes definidos para integrações futuras  
  
**Atrasos no envio webhooks**  
Atrasos nos webhooks geram cancelamentos indevidos e bloqueios contratuais impactando as negociações. Dados de timeout indicam falhas matinais e necessidade de compilação de exemplos práticos.  
  
**Erros de pagamento e sessões**  
Falhas automáticas de pagamento cancelam indevidamente sessões válidas por erro de interpretação. Mapeamento de cenários foi decidido para alinhar o comportamento sistêmico e evitar retrabalho.  
  
**Integração lastro e fundos**  
Validadores bloqueavam títulos por falta de dados e foram desativados para normalizar o fluxo. Rollout faseado via feature flags foi acordado para mitigar riscos operacionais futuros.

  
  

### **Decisões**

## **Alinhada**

  - **Remoção da regra de cancelamento de sessões** Ficou acordado descontinuar a regra automática que cancelava sessões abertas até a meia-noite.
  - **Estratégia de rollout gradual para validação de lastro** Ficou alinhado utilizar uma feature flag para realizar o rollout gradual da validação de lastro por produto, evitando falhas simultâneas em todos os fundos.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Investigar Web Hooks: Investigar a performance do sistema e possíveis intermitências que causam atrasos ou falhas na entrega de web hooks.
  - \[Elisa Basbaum De Souza Vieira\] Compilar Exemplos Falhas: Compilar exemplos específicos de falhas em web hooks de baixa e sessão para auxiliar na análise técnica da equipe.
  - \[Guilherme Moreira\] Verificar Taxas: Verificar se existem limitações de taxa ou problemas de rede que impedem o recebimento de web hooks.
  - \[Thiago Caetano\] Analisar Retentativas: Analisar as regras de retentativa de envio de web hooks no sistema.
  - \[Thiago Caetano\] Validar Relatório: Validar o relatório de base para o agente de cobrança alternativo com base nas colunas fornecidas.

  
  

### **Detalhes**

**Problemas e Atrasos no Envio de Webhooks**: Ingrid Rodrigues e Elisa Basbaum De Souza Vieira apontam que os webhooks estão demorando muito para chegar ou não estão sendo entregues, gerando problemas secundários como cancelamentos indevidos e bloqueios em contratos que afetam as etapas de renegociação, baixa e sessões ([00:00:09](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.t0wf05vfroju)) ([00:11:11](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.iosqeahfh86o)). Guilherme Moreira analisa os dados de timeout e observa que as falhas ocorrem mais no período da manhã, enquanto os webhooks de conclusão de sessões e baixas acontecem no fim da tarde ([00:13:11](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.bspa7qkudzti)) ([00:15:21](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.updo9dbmcr1l)). Thiago Caetano argumenta que precisa de números e exemplos práticos para justificar e debater o problema com a equipe interna de tecnologia e verificar questões de retentativas ([00:10:19](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.ovc1hgrfnohf)) ([00:16:11](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.9bxdus85tncc)). Elisa Basbaum De Souza Vieira compromete-se a compilar exemplos detalhados e dados do DataDog para enviar a Thiago Caetano ([00:10:19](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.ovc1hgrfnohf)) ([00:12:11](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.1bal4nnc2o32)).

-----

**Cancelamento de Sessões por Erros de Pagamento**: pedro nogueira relata um cenário em que uma sessão seguiu o fluxo normal, mas o pagamento automático falhou por ter ultrapassado o horário limite da janela (às 19 horas), exigindo a realização de um pagamento manual; contudo, a sessão foi cancelada indevidamente pelo sistema devido ao recebimento de um webhook de erro no pagamento ([00:06:23](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.avbwwv72ueb9)). Thiago Caetano esclarece que erros de pagamento (como falhas de comunicação com o banco ou saldo insuficiente) não devem ser interpretados como cancelamento definitivo da sessão ([00:08:02](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.7jxa1fi7v8ee)). Elisa Basbaum De Souza Vieira sugere que a Kanastra liste quais tipos de erros são finais e quais podem ser ignorados para evitar inferências incorretas pelo sistema. Elisa Basbaum De Souza Vieira e Thiago Caetano decidem mapear esses cenários para alinhar o comportamento do sistema e eliminar o retrabalho operacional ([00:09:25](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.jwhuz56e72nm)).

-----

**Correção de Erros nos Fluxos entre Fundos e CERC**: pedro nogueira relata que os problemas de fluxo entre fundos (como Auto 10 e Auto 11) foram corrigidos após ajustes manuais, pois o CNPJ do detentor havia desaparecido indevidamente do cadastro de cedentes na CERC. Thiago Caetano comenta que falhas misteriosas na CERC são recorrentes, mas confirma que o ajuste foi realizado e o fluxo está liberado. O grupo conclui que esse problema específico foi resolvido e não deve se repetir ([00:19:58](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.3tcoc7ecdon1)).

-----

**Validação de Elegibilidade e Lastro com IDT, Angar e Fundos**: Guilherme Moreira questiona o andamento da integração com IDT e Angar no Auto 10 ([00:21:57](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.hfi7mbyfctiq)). Thiago Caetano explica que a Angar corrigiu rapidamente um campo ausente no payload, mas o fluxo inicial travou porque validadores de elegibilidade de lastro passaram a bloquear 100% dos títulos por não receberem os dados na pré-sessão. Thiago Caetano acrescenta que, após alinhamento e aprovação da diretoria, esses validadores foram desativados e o fluxo com a Angar opera normalmente com retentativas rápidas ([00:22:58](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.h7e84nxtgrhb)). Sobre os lastros, Elisa Basbaum De Souza Vieira informa que a finalização está prevista para esta semana ou no início da próxima. Thiago Caetano alerta sobre o risco de ativar validadores de lastro para todos os fundos simultaneamente e sugere uma implementação gradual baseada em feature flags por produto e fundo (como Auto 11 e Tempos 4) ([00:24:14](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.ze459wuyebci)). Elisa Basbaum De Souza Vieira concorda em utilizar feature flags para o rollout faseado, enquanto o processo de conciliação também é finalizado para subir em paralelo ([00:25:15](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.v2yd1m8lrl1e)).

-----

**Validação do Relatório do Agente de Cobrança Alternativo**: Thiago Caetano questiona o andamento do agente de cobrança alternativo, mencionando a cobrança pendente por parte de Erica e Neto. Rafael Macedo responde que o time está apenas aguardando a validação da base de dados e colunas enviadas anteriormente. Rafael Macedo esclarece que dados sensíveis como o nome do cliente foram omitidos por solicitação de Erica e Neto, visto que a identificação é feita pela CCB presente no estoque, mas reforça que novos dados podem ser incluídos caso necessário. Thiago Caetano compromete-se a tentar validar essas informações no mesmo dia ([00:27:22](https://docs.google.com/document/d/1GvnO8Q4Mxh25ayMJZayb1s8wsDluLFuUZsjSvHmpIyM/edit?ouid=108913238464406425154#heading=h.mbgad17m3qk5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=m9mRCf7BL9KRWzJfVnVqDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 18, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:09**

  

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Rodrigo Silva De Carvalho:** E aí, bom dia.

**Elisa Basbaum De Souza Vieira:** Nossa, estou muito feliz que a Tai voltou de férias e vai resolver todos os problemas do recupero. Que eu ninguém sabia resolver.

**Rodrigo Silva De Carvalho:** Quem voltou de férias? Não entendi.

**Elisa Basbaum De Souza Vieira:** Ah,

**Rodrigo Silva De Carvalho:** Ah,

**Elisa Basbaum De Souza Vieira:** menina.

**Rodrigo Silva De Carvalho:** tá. Verdade.

**Ingrid Rodrigues:** Bom dia,

**Elisa Basbaum De Souza Vieira:** Tá bem. Bom dia.

**Rodrigo Silva De Carvalho:** Onde?

**Elisa Basbaum De Souza Vieira:** Nossa, todo mundo. Elisa, pode botar não sei o quê. Elisa, tem a tag, não sei o que lá. Elisa, não sei o quê. Ai, não sei se o Thiago vai atrasar, porque ele falou, perguntou se sentir a pauta. Prosim ele deve estar atrasado.

**Guilherme Moreira:** E aí, pessoal?

**Elisa Basbaum De Souza Vieira:** Bom dia, Ja.

  
  

### **00:01:38**

  

**Rodrigo Silva De Carvalho:** Ei,

**Rafael Macedo:** Bom dia,

**Ingrid Rodrigues:** Bom dia, อ

**Rodrigo Silva De Carvalho:** Bom dia,

**Elisa Basbaum De Souza Vieira:** Onda

**Rodrigo Silva De Carvalho:** Yeah.

**pedro nogueira:** Fala pessoal, bom dia. Se é bato.

**Rodrigo Silva De Carvalho:** Bom dia, Ja.

**Thiago Caetano:** Bom dia, pessoal. Tudo bem?

**Elisa Basbaum De Souza Vieira:** Bom dia. Acho que estamos todos. Eh, acho que a gente pode começar, né?

**Ingrid Rodrigues:** Uhum.

**Elisa Basbaum De Souza Vieira:** quer trazer os pontos do

**Ingrid Rodrigues:** Boa. Vamos lá. Ah, o que que eu precisava alinhar aqui com vocês? Basicamente a gente tá tendo um cenário que ou os web hooks eles não estão chegando, estão demorando muito para chegar e a gente tá tendo problemas secundários relacionados a isso. Então, por exemplo, não chega o web hook e aí no final do dia a gente cancela porque não chegou, mas na mas ele vai lá e chega depois. Então, a gente precisava muito ver com vocês como é que a gente consegue resolver esse tempo do envio dos web hooks e também o a questão do dele todos eles chegarem pra gente.

  
  

### **00:03:46**

  

**Elisa Basbaum De Souza Vieira:** É, complementando,

**Thiago Caetano:** F

**Elisa Basbaum De Souza Vieira:** muitas vezes a gente percebe que não veio, então o time do Rafa fala: "Gente, essa baixa aqui tá parada, a gente tem nossas avisos aqui do lado, a gente tá arrumando para ficar melhor essa observabilidade, mas aí a gente manda ali." Aí o Ítalo, ah, resolvi. Só que o nosso medo é ficar, a gente ficar aqui, ó, dependendo de time do Rafa avisar, a gente avisa vocês, o Itítalo vai lá, aperta sei lá o quê, tá? Esse o ponto, Thiago, que aí isso bloqueia todas as outras ações em cima daquele contrato, tá?

**Thiago Caetano:** Mas qual fluxo isso?

**Elisa Basbaum De Souza Vieira:** Todos,

**Thiago Caetano:** Todos

**Elisa Basbaum De Souza Vieira:** todos. Basicamente o sistema de vocês não tá visitando todas as etapas, principalmente a última, que é a mais importante no caso.

**Ingrid Rodrigues:** Sì.

**Elisa Basbaum De Souza Vieira:** E aí a gente tava levantando grande parte dos problemas que a gente tá tendo aqui agora, que a gente tem que ajudar ali o pessoal do time do Rafa, é relacionado a isso, tá?

  
  

### **00:04:50**

  

**Thiago Caetano:** Tem tem a questão que eu acho que o Pedro trouxe para vocês também da das sessões quando chega em pagamento e aí acontece algum erro no pagamento e a sessão tava sendo cancelada, né?

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** Isso não sei se vocês chegaram a ver.

**Elisa Basbaum De Souza Vieira:** Ah, isso eu vi. A gente vai vai coloca aqui sem problema nenhum, tá? Isso foi uma regrade que a gente decidiu para não ficarem sessões em abertos. Isso lá no início foi bom. Se a sessão ela não teve resposta, a gente entende que não funcionou e a gente cancelaria lá meia-noite. A gente pode deixar de cancelar sem problema nenhum. Cancela, eu digo aqui, né? A gente, enfim, a gente pode deixar de cancelar sem problema nenhum. Mas o o ponto dos web hooks é, por exemplo, a gente envia uma baixa, se depois tiver uma Reneg,

**Thiago Caetano:** Gravei.

  
  

### **00:05:37**

  

**Elisa Basbaum De Souza Vieira:** vol,

**Thiago Caetano:** Eu quero ver.

**Elisa Basbaum De Souza Vieira:** se a gente mandou uma baixa, você e aí funciona do lado de vocês, tá? tá tudo certo. Só que se a gente não receber esse aviso e a gente tiver uma RENG para enviar, a gente não vai enviar essa RENEG. E aí se depois a gente quiser ser desse contrato também não vamos conseguir. Então, eh, é muito importante pra gente receber todos os Abook quanto antes e garantir que eles que eles estejam sendo enviados todos, tá?

**Thiago Caetano:** Tá, você pode voltar só na sessão porque eu caí e eu não peguei tudo que você falou. Eu caí bem na hora que você falou meia-noite,

**Elisa Basbaum De Souza Vieira:** Eh, o da sessão é uma regra que a gente colocou que a gente pode tirar sem problema nenhum,

**Thiago Caetano:** eu acho.

**Elisa Basbaum De Souza Vieira:** que a gente decidiu aqui na época. Bom, o que faremos se uma sessão ficar aberta até o final do dia, a gente cancelaria, decidiu cancelar meia-noite, mas a gente pode deixar de cancelar, tá?

  
  

### **00:06:23**

  

**Elisa Basbaum De Souza Vieira:** Não tem problema. É uma regra nossa aqui, mas aí justamente se a gente não recebe o web,

**Thiago Caetano:** Pedro, mas

**Elisa Basbaum De Souza Vieira:** a gente cancela também. Então aí uma coisa tá dando ruim com a outra também.

**pedro nogueira:** Elisa beleza?

**Thiago Caetano:** o nosso sistema, o nosso sistema já faz isso,

**pedro nogueira:** Ha.

**Thiago Caetano:** tá? Essa sessão acho que é 9:30 ou 10 horas, se eu não me engano. Se ela ainda tá aberta esse horário,

**Elisa Basbaum De Souza Vieira:** Tá,

**Thiago Caetano:** ele já cancela automático.

**Elisa Basbaum De Souza Vieira:** a gente arranca aqui, não tem problema.

**Thiago Caetano:** É, mas o que aconteceu foi outro caso,

**pedro nogueira:** Mas a questão também foi foi exatamente tipo

**Thiago Caetano:** não foi, Pedro?

**pedro nogueira:** assim, a sessão seguiu o fluxo dela normal, ofertou, eh a gente fez o acate, assinou o termo, sabe? Foi tudo normal. e na parte do pagamento em si, eh, por causa do horário da janela nossa de pagamento automático, que é até às 7 horas da noite, eh, deu erro no pagamento.

  
  

### **00:07:11**

  

**pedro nogueira:** Então, a gente fez assim: "Ah, não, beleza, a gente sabe que esse fluxo trava nesse horário, a gente precisa acionar o pagamento manual".

**Elisa Basbaum De Souza Vieira:** Ah.

**pedro nogueira:** Só que nesse momento que a gente assinou o pagamento manual,

**Elisa Basbaum De Souza Vieira:** Угу.

**pedro nogueira:** a sessão foi cancelada por vocês. Apareceu que pelo file engine engine de vocês, a sessão foi cancelada por você deve ter recebido esse web hook de erro no pagamento e provavelmente foi cancelado. Aí teve o retrabalho da gente reabrir a operação, ficar pulando as etapas daqui e aí depois realizar o pagamento manual, entendeu? Não é essa questão da minha noite.

**Elisa Basbaum De Souza Vieira:** Ah, ah, que eu na mensagem ele já tinha entendido que tinha respirado o dia seguinte, ficou em aguardo porque isso realmente meia-noite a gente cancela. Então, veio uma birrock de erro.

**Ingrid Rodrigues:** É,

**pedro nogueira:** Creio que sim.

**Ingrid Rodrigues:** esse por sinal é um dos cenários que a gente tem aqui.

**pedro nogueira:** M.

**Ingrid Rodrigues:** Então, venho de erro e em seguida ven sucesso.

  
  

### **00:08:02**

  

**Ingrid Rodrigues:** Então, a gente não sabe como lidar com esse cenário aqui dentro.

**Elisa Basbaum De Souza Vieira:** É.

**Thiago Caetano:** Boa. Eh, erro no pagamento, vocês não deveriam considerar que a sessão não foi paraa frente, tá? Eh, pode dar n motivos do pagamento, comunicação com o banco, a p do banco caiu, eh, passou do horário limite, conta tá sem saldo, às vezes a gente precisa resgatar mais um pouco. Isso não é um um retorno que vocês deveriam cancel considerar que a sessão foi cancelada. vocês vão receber, né, um um webhook de cancel, eu acho, se eu não me engano, eh caso a gente cancele a sessão de fato, tá? Então, ou, ou se ela ficar pendurada até o horário que eu comentei, ela vai cancelar automático. Acho que é isso. Quer falar aí?

**Guilherme Moreira:** Não, eu ia perguntar só especificamente na etapa de pagamento.

**Thiago Caetano:** Sim,

**Guilherme Moreira:** É a única etapa em que a gente pode entre aspas relevar os erros ali.

**Thiago Caetano:** sim.

**Elisa Basbaum De Souza Vieira:** Nenhuma outra.

**Thiago Caetano:** Não, assim, eh, tô pensando aqui, a gente tem provação automática, sobe o termo.

  
  

### **00:09:25**

  

**Elisa Basbaum De Souza Vieira:** Eh, posso dar uma uma sugestão? Vocês conseguem pegar as etapas e falar pra gente,

**Thiago Caetano:** Hum.

**Elisa Basbaum De Souza Vieira:** ó, essa etapa aqui que realmente ela é final. Se deu esse erro, não tem volta.

**Thiago Caetano:** Eu

**Elisa Basbaum De Souza Vieira:** Ou esse aqui não, vocês podem eh ignorar, vai, porque pra gente também ficar complexo, a gente ter que inferir se um erro de vocês é um erro que pode virar um sucesso ou é um erro final, tá? Eh, aí a gente já bate quais são, a gente já bota aqui do nosso lado e a gente não tem mais problema para pela frente. Isso eu acho que em todos, tá? Renegue, baixa e sessão.

**Thiago Caetano:** acho que Reneg baixa. Não vai ter essas exceções não, tá? Mas eu anotei aqui para olhar também.

**Elisa Basbaum De Souza Vieira:** Mas eu acho que já aconteceu, tá? Da gente recebeu de baixa e com erro e um sucesso no se eu não me engano.

  
  

### **00:10:19**

  

**Thiago Caetano:** Você tem um exemplo para me mandar?

**Elisa Basbaum De Souza Vieira:** A gente pode pegar agora. Agora aqui na minha mão não tenho. Eh,

**Thiago Caetano:** É porque se eu levar 100 exemplo paraa turma, eles vão falar: "Ah, beleza, se acontecer de novo, a gente vê aqui". Sabe?

**Elisa Basbaum De Souza Vieira:** sim. Não, a gente levanta. Eu eu tava levantando só números, mas a gente pode pegar exemplos assim diferentes, a gente manda para vocês. Eh, mas a minha preocupação maior é essa de estarem parados aí. Então, porque assim, a gente pode ter a observabilidade de que foram aí, ou a gente vai ficar enchendo o saco ali do Ítalo para sempre e aí ele vai ficar ali toda hora tendo que ficar liberando coisa e a gente também não quer ter que ficar eh fazendo isso, né? Ou esperar talvez o time do Rafa ali perceber que aconteceu alguma coisa.

  
  

### **00:11:11**

  

**Elisa Basbaum De Souza Vieira:** Então eu acho que a maior preocupação aqui é essa, tá? São os que não chegam em momento nenhum.

**Thiago Caetano:** Boa. Eu vou vou ver se eu consigo falar com o Diane e com o Ítolo hoje para entender mais um detalhe do porquê dessa demora, se é tipo performance do sistema, se é intermitência de sistema terceiro. Tem que entender um pouco mais no detalhe o que que tá acontecendo para melhorar. Mas assim, Elisa, eh, tem o cenário de virar o dia e não ter recebido algum e hook, tipo,

**Elisa Basbaum De Souza Vieira:** tem Bem,

**Thiago Caetano:** em vez de ser só demora?

**Elisa Basbaum De Souza Vieira:** aconteceu em sessão. A sessão tava em estoque a antes da estoque finalizada ali e aí pra gente ficou em aguardando. Então,

**Ingrid Rodrigues:** M.

**Elisa Basbaum De Souza Vieira:** ali ali pro pessoal operacional era como se ela não tivesse finalizado. A gente abriu o hub de vocês e estava finalizado. E aí a gente perguntou ali o Ítalo, Italo enviou isso no dia seguinte, tá?

  
  

### **00:12:11**

  

**Thiago Caetano:** Vou ver se tem alguma trava de horário, se ele para de enviar web hook em algum horário. Tá. Você lembra de algum caso que não era exceção desse de virar o dia sem retorno?

**Elisa Basbaum De Souza Vieira:** Os de baixa a gente, eu posso levantar aqui, mas os de baixa a gente tá acompanhando bem de perto e a gente tá tendo que avaliar bem. A gente levanta, eu posso mandar ali no canal alguns exemplos de baixa, alguns exemplos de sessão. Eu acho que o sessão a gente acho que inclusive a gente já mandou, tá? Eu acho no no canal, mas a gente pode tentar compilar ali porque é o Ítalo que resolve para nós, né? Eh, a gente pode compilar, eu te mando, você leva ir para dentro, não tem problema não.

**Thiago Caetano:** É, eu eu já vou adiantar o converso com eles, mas se tiver exemplo é mais fácil aqui do pessoal analisar que eles vão ver os logos, vai entender por que não enviou. pega um histórico ali, né?

  
  

### **00:13:11**

  

**Thiago Caetano:** Fica mais fácil deles verem os motivos.

**Rodrigo Silva De Carvalho:** Aí é mais pro time Creditas. A gente conseguiu avaliar do nosso lado se isso de alguma maneira capotou ali no meio do caminho. Vocês parou no Cloud Fair se a gente deu um 429 pro porque o volume de requisição era alto, qualquer coisa parecida.

**Guilherme Moreira:** Posso verificar isso agora aqui, mas o L chegou a me comentar que tiveram alguns casos que a gente respondeu 503. Se vocês tiverem informação do lado da Kanastra também ajudem.

**Rodrigo Silva De Carvalho:** que pode ser um pouco disso também, né? Pode ser eventualmente uma lentidão do lado de lá.

**Guilherme Moreira:** Угуm.

**Rodrigo Silva De Carvalho:** E tô entendendo aqui que o Gai não vai alinhar com o Adriano para avaliar, mas pode ser do nosso lado também. Teve um volume considerável para isso ter falha do nosso lado ou não? Era

**Elisa Basbaum De Souza Vieira:** volume em que sentido? ao mesmo tempo.

**Rodrigo Silva De Carvalho:** de retorno não, de retorno do Hook também ao mesmo tempo, né?

  
  

### **00:14:22**

  

**Rodrigo Silva De Carvalho:** Pode ser concorrência ali, pode ser o TPS, que eu acho que não. A gente escala o suficiente, mas OK. Só reforçando, né?

**Guilherme Moreira:** M.

**Rodrigo Silva De Carvalho:** Esse era o nosso principal ponto de preocupação desde o início do projeto, garantir que as mensagens chegassem, que todos os ritos do webhook chegassem na sequência adequada pra gente garantir aqui a sequência dos passos dentro do contrato das renegociações, baixa de pagamento e assim por diante. Угуm.

**Elisa Basbaum De Souza Vieira:** É, eu não sei se as coisas podem assim Todos os problemas são o mesmo ponto.

**Thiago Caetano:** Yeah.

**Ingrid Rodrigues:** Š.

**Elisa Basbaum De Souza Vieira:** Talvez não tá, a gente tá, mas tem alguns que são realmente que quando a gente manda ali a mensagem para pro time Kanastra, a resposta é: "Ah, vou arrumar aqui agora não vai acontecer mais". Então existe um problema. Se ele já está 100% resolvido ou não, aí eu acho que é um ponto que aí o o Thigo pode ver internamente.

  
  

### **00:15:21**

  

**Elisa Basbaum De Souza Vieira:** Ah, era um problema específico porque a gente não sabe exatamente o que aconteceu, tá? Não, o Ítalo não passou pra gente o que que aconteceu. Só sabemos que existir um problema que foi resolvido. Agora, o que que é este problema? Se ele não vai se repetir, se não tem outros cenários, não consegui dizer. E aí pode ter isso que eu acho que o Moreira pode analisar aqui do nosso lado, que pode ser as duas coisas. E por isso que pra gente parece um super problema da Book.

**Rodrigo Silva De Carvalho:** Sì.

**Elisa Basbaum De Souza Vieira:** Vai

**Guilherme Moreira:** Uhum. Eh, dando uma olhada rápida aqui, tá? A gente até tem time outs, eles acontecem, mas o os horários em que isso é mais frequente, eles não batem com o horário do do que a gente tá reportando aqui. Olhando aqui, a distribuição deles acontece mais por volta de da parte da manhã ali até, por exemplo, meio-dia, enquanto que esses web hooks com a conclusão das sessões, né, e das baixas, eles seriam no fim da tarde.

  
  

### **00:16:11**

  

**Elisa Basbaum De Souza Vieira:** Eu

**Rodrigo Silva De Carvalho:** Entendi. Tem rate limit do nosso lado nesses end point, né?

**Thiago Caetano:** Oi, Beleza. Vocês tem uma noção de volumet?

**Elisa Basbaum De Souza Vieira:** eu pedi ontem para pro meu codinho fazer aqui, mas eu não consegui fechar. Eh,

**Thiago Caetano:** Quantos por dia você não tá recebendo? Qual a média de tempo que tá demorando?

**Elisa Basbaum De Souza Vieira:** eu posso levantar?

**Ingrid Rodrigues:** Так.

**Elisa Basbaum De Souza Vieira:** Eu levantei ontem, mas não ficou dado bom não. Aí eu não,

**Thiago Caetano:** Sim.

**Elisa Basbaum De Souza Vieira:** eu prefiro não soltar aqui qualquer informação só porque tá soltar um número aqui,

**Thiago Caetano:** Não, não, de boa.

**Elisa Basbaum De Souza Vieira:** tá?

**Thiago Caetano:** Eu tô falando mais é porque como a gente não é de tecnologia aqui,

**Elisa Basbaum De Souza Vieira:** Угуm.

**Thiago Caetano:** fica meio difícil de eu argumentar com eles que tem erros dos nossos lados. Se eu não tiver uma base de números, exemplos, etc. deles falar para mim assim, falar: "Cara, não, tá resolvido aqui, não vai acontecer mais." Aí chega amanhã,

  
  

### **00:17:19**

  

**Thiago Caetano:** continua acontecendo e aí como eu não entendo, eu fico vendido aqui internamente,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** entendeu? Quanto mais exemplo tiver, número já ajuda aqui.

**Elisa Basbaum De Souza Vieira:** Tá. Eu posso pegar tudo que a gente mandou no canal ali, tudo que o time do Rafa traz pra gente, as tudo que tem no data doog também nosso aqui, tentar fazer um compiladão ali de informações e aí eu passo para você.

**Guilherme Moreira:** Somado a isso, o envio do Hook tem retentativa. Tem no caso de falha.

**Thiago Caetano:** Não sei.

**Guilherme Moreira:** M. Угу.

**Thiago Caetano:** Mas deve ter, deixa eu anotar isso. Eu sei que no antigo tinha, tá? Os outros clientes que usavam o sistema de PI. Além de ter retentativo, eu anotei aqui para ver quantas e por quanto tempo ele fica retentando, né? Aí, só apoiando um pouco no que o Rodrigo falou, que eu já vi aqui de outros clientes da casa, tá, Elisa? Eh, que que aconteceu com eles também é que a mesma coisa, cara, ah, a gente não tá recebendo 100%.

  
  

### **00:18:50**

  

**Thiago Caetano:** Isso há um tempo atrás, tá? uns três, quatro meses atrás, nós estamos recebendo 100% dos web hooks. Eh, então tá demorando muito. E eu da investigado com o pessoal, quando a gente chama a PI de vocês, eh, tomava time out do nosso lado, tá? Não, vocês que eu falo, o cliente externo. Aí eu vou ver se pode ter alguma coisa assim também. Às vezes a gente tá tomando time out chamar a P de vocês e o que o Itolo faz é reforçar o reenvio, né?

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** Pode ser que seja alguma coisa assim também.

**Elisa Basbaum De Souza Vieira:** Uhum. Beleza.

**Thiago Caetano:** Boa.

**Elisa Basbaum De Souza Vieira:** Boa. Aí a gente teve problema ali da sessão entre fundos que nra. Eu não sei se tá resolvido, não tá resolvido,

**Guilherme Moreira:** M.

**Elisa Basbaum De Souza Vieira:** se que a gente fez funcionou, porque aquela sessão eu sei que o Pedro mexeu nos negócios lá e aí eu não sei o que que você mexeu ali, Pedro.

  
  

### **00:19:58**

  

**Elisa Basbaum De Souza Vieira:** E aí meu medo é não estar um fluxo redondo e a gente ter que ficar no próximo sessão dessa entre fundos Kanastra problema Угуm.

**pedro nogueira:** de auto 11 a gente conseguiu consertar, fui o normal, que foi tempos dois alto 11 de auto 10. A gente tava resolvendo ontem lá, que eu tava falando até com a Caroline e com a Carol. Eh, tinha acontecido o mesmo problema, eu ajustei ele, só que devido à circunstâncias de ontem, a gente acabou eh deixando para tratar hoje, para continuar hoje, mas o erro em si foi corrigido, então a gente acho que vai dar sequência hoje.

**Thiago Caetano:** Ô, ô Pedro,

**pedro nogueira:** Oi.

**Elisa Basbaum De Souza Vieira:** Да.

**Thiago Caetano:** é a questão da da CERC, não era? Tipo, tava assim,

**pedro nogueira:** A carteira.

**Thiago Caetano:** cara, é bizarro que aconteceu aqui. Realmente não consegui entender. cobrar a turma que eles não conseguiram entender também os cadastros do do dos fundos dos tempos como sedente na CERC, simplesmente desapareceu o CNPJ do detentor lá. E aí que até a gente descobrir isso, ir lá e cadastrar na mão, tomou esse tempo aí, mas isso a gente já ajustou aqui pro pro pros fluxos.

  
  

### **00:21:15**

  

**Thiago Caetano:** Imagino que não vai dar problema mais, tá?

**Elisa Basbaum De Souza Vieira:** Ah, boa. Não tá. É que eu fiquei preocupada de por ser aquele fluxo que tinha quebrado, a gente ter feito de outra forma e ele quebrado e quebrasse de novo, sabe?

**Thiago Caetano:** Não, não, acho que isso aí não vai dar problema mais não.

**Elisa Basbaum De Souza Vieira:** Ah,

**Thiago Caetano:** Mas não,

**Elisa Basbaum De Souza Vieira:** que bom.

**Thiago Caetano:** não me surpreende um erro misterioso da CCK aqui. Sendo bem sincero,

**Elisa Basbaum De Souza Vieira:** Não,

**Thiago Caetano:** não é a primeira,

**Elisa Basbaum De Souza Vieira:** a SAR é ótima, né?

**Thiago Caetano:** nem a décima vez que eu vejo.

**Elisa Basbaum De Souza Vieira:** Aca é tão boa.

**Thiago Caetano:** É igual quando eles,

**pedro nogueira:** S. Yeah.

**Elisa Basbaum De Souza Vieira:** Ai,

**Thiago Caetano:** cara simplesmente pararam de cobrar do fundo, começaram a cobrar creditas do serviço do nada assim. É, eles fazem dessa.

**Elisa Basbaum De Souza Vieira:** meu Deus. Tá bom. Loucuras.

  
  

### **00:21:57**

  

**Elisa Basbaum De Souza Vieira:** Mas então, beleza, fico mais tranquila. Eu acho que é não.

**Thiago Caetano:** Não foi nada em si. Tá, pode ficar tranquilo.

**Elisa Basbaum De Souza Vieira:** Então beleza. Então a gente pode dar como concluído aqui essa essa etapa também. Então beleza. Eu acho que do meu lado era isso. Você tem mais pontos, pessoal?

**Guilherme Moreira:** É, eu tenho umas dúvidas, podem ser meio bobas, tá? Para trazer aqui, mas é se o processo com auto 10 tá rodando, OK, dado que tem outra parte na corrente aí, né? Angar e com o IDT,

**Thiago Caetano:** Tá OK.

**Guilherme Moreira:** como estamos com IDt?

**Thiago Caetano:** Eh, cara, a gente tem alguns desafios com DT tag, não específico de auto 10, eh, mas a questão do tinha um campo a mais agora que tinha que enviar no payload para conseguir gerar o termo e a angar ajustou isso em zero do tombamento, tá? Na primeira teste que primeiro teste não,

  
  

### **00:22:58**

  

**Guilherme Moreira:** M.

**Thiago Caetano:** primeira introdução que eles subiram, eles não enviaram, mas eles ajustaram e no segundo que eles enviaram já deu certo. O problema que demorou mais as sessões de auto 10 para acontecer, que eu acho que dá a impressão que o fluxo não tá nem tava rodando, é que a gente começou a validar os critérios de elegibilidade do fundo que a gente não validava no sistema antigo e tava barrando 100% do dos títulos.

**Guilherme Moreira:** Так.

**Thiago Caetano:** E aí, cara, até o convencer o time de riscos que a gente não deveria estar ainda fazendo essa validação para é porque aí tem um fluxo de aprovação internamente da diretoria para conseguir desligar esses validadores, tá? A maioria era validador de lastro, a gente ainda não recebe lastro no na pré-sessão. É aí, enfim, agora já tá fluindo 100%, os validadores já estão desligado, a Angar sem problema de envio com a gente e as retentativas deles também tão bem rápido. Так. Teve dias que eles precisam reenviar uma ou duas vezes as sessões e, cara, pelo que eu entendi, não quebra nada lá no fluxo deles, eles conseguem reviar tranquilamente, tá?

  
  

### **00:24:14**

  

**Guilherme Moreira:** Maravilha. Obrigado.

**Thiago Caetano:** Ô, Elisa, inclusive tem alguma atualização sobre lastro?

**Elisa Basbaum De Souza Vieira:** A gente tá finalizando. Acredito que nessa semana, no máximo começo da próxima, não tem feriado nessa sexta, talvez no começo, segunda ali terça. Aí home,

**Thiago Caetano:** Será que a gente consegue fazer e isso que eu ia falar?

**Elisa Basbaum De Souza Vieira:** alto e todos os lastros. Tá,

**Thiago Caetano:** Será que a gente não consegue fazer tipo um produto primeiro? Um fundi?

**Elisa Basbaum De Souza Vieira:** é que tá terminando já. Já tá terminando, tipo, já tá no nos finalmente todos.

**Thiago Caetano:** Não, não é porque se você mandar para todos os fundos, todos os tipos de lastro, eles vão ligar os validadores de last para todos os fundos. Tô tentando evitar a gente não ter problema em sessão aqui, tá? Eh,

**Elisa Basbaum De Souza Vieira:** Ah,

**Thiago Caetano:** porque que que os validadores do LA,

**Elisa Basbaum De Souza Vieira:** tá.

**Thiago Caetano:** ele é, não sei se ainda é doc parcer, mas que lê o documento ali, cruza com os dados do payload e vê se tá fazendo sentido ou não.

  
  

### **00:25:15**

  

**Thiago Caetano:** Eh, e cara, a minha experiência aqui é que esse validador ele pode não ser 100% efetivo. O meu medo é liga os validadores de las para todos os fundos, para todos os tipos de ativo creditos e começa a dar pau em todas as sessões,

**Ingrid Rodrigues:** Угу.

**Thiago Caetano:** todos os fundos ao mesmo tempo. Então assim, eh, eu queria fazer pelo menos uma sessão por fundo, garantiu que deu certo em fundo, passa pro próximo,

**Elisa Basbaum De Souza Vieira:** Tá,

**Thiago Caetano:** entendeu?

**Elisa Basbaum De Souza Vieira:** acho que a gente pode botar uma fiture flag, né? Só a gente bota aqui, a gente define igual a gente fez o rollout do dos fundos para migrar, a gente pode fazer nenhum,

**Thiago Caetano:** Cí aí se a gente pegar algum erro no validador, a gente eu já subo aqui pro pessoal, o pessoal já ajusta o validador e aí não fica travando todas os fundos, tá?

**Elisa Basbaum De Souza Vieira:** tá? Aí a gente pode começar pelo auto 11, talvez, ou a gente já começa pel tempos que aí já testa todos os produto de uma vez, não sei.

  
  

### **00:26:14**

  

**Thiago Caetano:** É, vai ter que ser tipo auto, eu acho que é auto 11 para testar alto, né? Produto alto de vocês aí, CB aí tempos quatro, não sei, acho que tempos quatro para testar CCI consignado. Eh, consignado. Vocês enviam algum?

**Ingrid Rodrigues:** Ja.

**Thiago Caetano:** Eu eu realmente é um

**Elisa Basbaum De Souza Vieira:** Vamos enviar a mesmo a mesma coisa que a gente vai enviar para alta.

**Thiago Caetano:** contrato

**Elisa Basbaum De Souza Vieira:** É a é só ver.

**Thiago Caetano:** acho que eu nunca abri um lá de conseguidade. E e se vocês conseguem enviar também,

**Elisa Basbaum De Souza Vieira:** Uhum. Sim. Deu trabalho,

**Thiago Caetano:** beleza?

**Elisa Basbaum De Souza Vieira:** mas a gente conseguiu.

**Thiago Caetano:** Yeah.

**Elisa Basbaum De Souza Vieira:** conseguiu,

**Thiago Caetano:** Aí,

**Elisa Basbaum De Souza Vieira:** mas vai dar certo.

**Thiago Caetano:** qual que o o próximo da lista era conciliação, né,

**Elisa Basbaum De Souza Vieira:** Isso.

**Thiago Caetano:** se eu não me engano.

**Elisa Basbaum De Souza Vieira:** Conciliação também estamos terminando. Eh, possivelmente sobe praticamente ao mesmo tempo, tá?

  
  

### **00:27:22**

  

**Thiago Caetano:** Boa.

**Ingrid Rodrigues:** M.

**Thiago Caetano:** Fechou, Rafa. Aí depois, cara, vou te chamar no paralelo aí só pra gente retomar aquele assunto do agente de cobrança alternativo, que eu acho que ficou meio parado tanto do meu lado quanto do lado de vocês aí. E eu tô com com um certo receio do do Neto e da Érica vir com cobrar a gente aqui com isso, tá?

**Rafael Macedo:** Ti, na verdade, do nosso lado, a gente só tá esperando vocês, tá bom? Não sei se você conseguiu validar ali na semana passada, mas a hora que você der o OK na base,

**Thiago Caetano:** Não.

**Rafael Macedo:** a gente começa a enviar.

**Thiago Caetano:** Ah, é só isso que falta.

**Rafael Macedo:** Só isso. Lembra que semana passada a gente conversou das colunas que eu tinha passado para Maira? Aí você ficou de validar se seriam suficientes. Se for suficiente, o relatório tá pronto, tá bom? A gente consegue disparar e só alinhar a frequência e por onde vocês querem receber. Mas tá pronto.

**Thiago Caetano:** E se se precisar adicionar algum dado extra, você conseguiria ou aquilo ali é tipo o limite que vocês conseguem enviar?

**Rafael Macedo:** Não, a gente consegue sim, sem problema nenhum. O único ponto que eu lembro que Erica e o Neto pediram era para não adicionar dados sensíveis como o nome do cliente, até porque a identificação a gente já pode fazer pela CCB que tem no estoque de vocês. Então, só por isso que a gente não colocou na base, mas qualquer outro dado, dependendo que a gente tem aqui, a gente adiciona, tá bom? Acho que a bola tá mais ali.

**Thiago Caetano:** Fechou

**Rafael Macedo:** Beleza. E aí, só me, se quiser puxar no paralelo, putz, precisamos dessa informação aqui também. Me dá um toque que eu já adiciono no relatório e te mando uma versão.

**Thiago Caetano:** boa. Vou tentar validar isso aqui hoje.

**Rafael Macedo:** Fechou? M.

**Thiago Caetano:** Fechou algo máximo. Tamos junto então, turma. Boa corta aí para vocês.

**Rodrigo Silva De Carvalho:** Valeu pessoal. Bom dia. Até mais.

**pedro nogueira:** Valeu,

**Rafael Macedo:** Valeu, gente. Tchau.

**pedro nogueira:** pessoal.

  
  

### **A transcrição foi encerrada após 00:29:21**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
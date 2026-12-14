# **ð Observações**  

 nov. 25, 2026

## **Comitê FinOps - Sync**

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) <augusto.ikuta@creditas.com> [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Marina Vital](mailto:marina.vital@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) <rodrigo.fidelles@creditas.com> [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fernanda Romano Teixo](mailto:fernanda.teixo@creditas.com) <daniela.borges@creditas.com> <douglas.apolinario@creditas.com> [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) <fabio.sonehara@creditas.com> [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Felipe Streese Evangelista](mailto:felipe.evangelista@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Carlos Henrique Esquinelato~~](mailto:carlos.esquinelato@creditas.com) [~~Idamar Bochnia~~](mailto:idamar.bochnia@creditas.com) [~~Leandro Varella Tocachelis~~](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=dWNzZjluNnRyYjlmMG1lcmZwaGFiYmpvNjRfMjAyNjExMTFUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) [Anotações do Gemini](https://docs.google.com/document/d/1tfCrqP3fyTtbYpCiuJrifxaHIEUPKGJNu0MhqjljvKg/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?usp=drive_web&tab=t.uo0u31bph1p3) [Gravação](https://drive.google.com/file/d/1F7lHUqVXhGLhmwEXLjIaU5jnO0uElceE/view?usp=drive_web) 

  
  

### **Resumo**

Reunião analisou custos de nuvem de outubro e detalhou direcionadores de alta e ações de otimização.  
  
**Analise de custos de outubro**  
A fatura de outubro fechou com alta expressiva impulsionada principalmente por Redshift, Bedrock e S3. Reduções parciais foram obtidas com a exclusão de recursos ociosos em ambientes de producao.  
  
**Variacoes por infraestrutura e tribes**  
A tribe Insurance registrou aumento expressivo devido a consultas agendadas no Redshift Serverless. Ajustes posteriores normalizaram o patamar diario de gastos apos incidente no Redis.  
  
**Acoes de otimizacao em andamento**  
A equipe planeja eliminar logs duplicados para gerar economia mensal expressiva. Problemas em bucket do Cloudflare exigem revisao de prefixos e ciclo de vida.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Identificar responsáveis de tribos: Enviar para Marina a lista de responsáveis pelas tribos BSP e LAS para que possam ser incluídos no comitê e no canal de comunicação.
  - \[Adriano Goncalves Da Silva\] Investigar custo do Redshift: Investigar as causas do aumento de custos no Redshift Serverless do Credit Strategy Sandbox.
  - \[Marina Vital\] Ajustar bucket da Infosec: Analisar o tamanho médio dos objetos no bucket da Infosec e contatar a equipe no canal de Finops para ajustar o prefixo da regra de ciclo de vida.

  
  

### **Detalhes**

**Abertura do Comitê de FINOPS e Visão Geral da Fatura de Outubro**: Julia Franco Grimaldi abriu o comitê de FINOPS destacando que qualquer ação de redução de custos requer a inclusão de uma label no Gira e o registro em uma planilha centralizada como fonte da verdade, utilizando o Datadog CCM para a visualização dos dados ([00:04:55](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.h2qaxnpw0yz4)). A fatura de outubro fechou em $96.000, registrando uma evolução de $53.000 com variação de quase 10% em comparação a setembro ([00:06:02](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.w1ffk3j8pmfw)). Separando por organizações, Fintech registrou $541.000 e SCD $55.000, sendo a conta Bank Fácil a de maior custo devido ao Redshift. Marina Vital complementou que houve uma mudança no conjunto de dados para distribuir os valores de compras de reservas e Saving Plans entre as contas consumidoras reais, como Bank Fácil, dando maior visibilidade do consumo sem alterar os gráficos por tribe e serviço ([00:07:12](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.look8zblazwo)).

-----

**Principais Diretores de Aumento de Custos por Serviço**: Os três principais direcionadores para o aumento de $53.000 em outubro foram Redshift com 38%, Bedrock com 17% e S3 com 13%. O aumento no Redshift concentrou-se totalmente em Serverless na conta Bank Fácil, sendo 93% proveniente de um único work group de pricing ([00:09:34](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.r73u0x8ztcio)). Bedrock apresentou um aumento de 9K concentrado em um modelo de uso em expansão contínua, enquanto o S3 subiu 7K impulsionado pelo bucket do Creditas Data Lake devido ao aumento nas requisições de put/list e transferência entre regiões ([00:11:02](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.bckckghcybdl)).

-----

**Variações de Custos por Infraestrutura e Tribes**: O grupo de infraestrutura Foundation registrou aumento de 10%, influenciado por mudanças no EKS com a introdução da modalidade EKS AutoMode e ajustes de tamanho de instâncias em stage e prod ([00:12:17](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.hotxg12q0jna)). A tribe Insurance destacou-se com um aumento de 600% (passando de uma baseline de 2K para um patamar elevado), impulsionado por um ajuste de performance no Redshift Serverless no final de setembro e consultas agendadas rodando ininterruptamente ([00:14:40](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.dgngsep0xefw)). Marina Vital destacou que ajustes decorrentes de um incidente no Redis revisaram os agendamentos, fazendo o custo diário cair de $600 para pouco mais de $100 nos últimos dez dias. Variações em RDS ocorreram devido à expiração de reservas no final de setembro e novas reservas parciais em instâncias Graviton no início de outubro, elevando custos sob demanda em benefits, home equity e Finops, enquanto Credit Strategy e Credit Experience Strategy registraram aumento de 32% no Redshift Serverless ([00:15:58](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.mxm37wwn4js7)).

-----

**Ações de Redução de Custos Finalizadas e em Andamento**: Ações finalizadas em outubro incluíram a exclusão de recursos sem uso em prod e stage realizada por Giuou a partir de tickets abertos, gerando um saving parcial de $419 em outubro e economia mensal de $1.000 em novembro. Como ação em andamento, a equipe de Foundation planeja eliminar os VPC Flow Logs duplicados no Cloud Watch, com saving estimado de 100K por mês ([00:19:48](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.ku4a5ugpto43)). A fatura também possui $62K de custos não alocados que se mantêm estáveis ([00:21:05](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.huq4kh4sy0e6)).

-----

**Ajustes de Responsabilidade de Tribes e Atualização sobre Instâncias**: Manoel Jose De Freitas Neto sugeriu atualizar os responsáveis pelas áreas de BSP e LAV, comprometendo-se a enviar os nomes para Marina Vital incluir na agenda ([00:22:20](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.srpbj6m2jydw)). Thyago Ranzula Nemeth informou que a instância de stage do Camunda teve seu tamanho reduzido após abertura de ticket com o time de DBRE, com alteração de disco finalizada em novembro e apresentação de resultados programada para o próximo comitê ([00:23:37](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.citna6egwhf8)).

-----

**Atualizações sobre Redshift Serverless e Investigação de Custos**: Adriano Goncalves Da Silva informou que a melhoria de custos em pricing está em andamento com o apoio de Gabi, incluindo uma configuração programada para o dia 27, revisão de agendamentos da queue e trabalho conjunto com o time de dados para resolver o processamento. Quanto ao Credit Strategy Sandbox em Serverless, Adriano Goncalves Da Silva afirmou que colocará o serviço em sua lista de investigações para identificar a causa do aumento ([00:25:49](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.d1d2lyoqeqr2)).

-----

**Otimização de Custos em Bucket do Cloudflare e Próxima Reunião**: Marina Vital relatou que um bucket do Cloudflare sob a responsabilidade do time de Infosec apresentou crescimento de vários teras por mês, mas a regra de lifecycle para transição de objetos standard para outras classes falhou devido a incompatibilidades nos prefixos configurados por Paulo Amorim. Como o bucket possui 65 teras, Marina Vital verificará o tamanho médio dos objetos para estabelecer uma estratégia de ajuste de prefixo que evite custos de transição maiores do que a manutenção em standard, alinhando o tema com o time de Infosec no canal de Finops ([00:28:05](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.sw8gm4lib2ro)). O próximo comitê foi reagendado para a metade de dezembro, por volta do dia 17, para abranger os resultados completos de novembro ([00:29:18](https://docs.google.com/document/d/1qB0Su3MxYP_f0RcO8BLAybJgZcEetAZB2xZbK8QV3JU/edit?ouid=108913238464406425154#heading=h.pel226i5ot9h)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zVKLVynNPapZRWe0ILDtDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 25, 2026

## **Comitê FinOps - Sync - Transcrição**

### **00:00:19**

  

**Marina Vital:** Так.

**Giovanna Almeida Sousa:** E aí, Marina?

**Marina Vital:** Opa, tudo bem?

**Giovanna Almeida Sousa:** Bem você?

**Marina Vital:** Vem também.

**Alexis Cvirkun Urbanskyy:** Bom dia,

**Giovanna Almeida Sousa:** Bom dia,

**Marina Vital:** Bom dia. Eita, suave. E aí, Alex? Beleza. Você sumiu ontem.

**Alexis Cvirkun Urbanskyy:** Sim.

**Marina Vital:** Sim. Volada.

**Alexis Cvirkun Urbanskyy:** Ah, não, eu fiquei, eu me enrolei aqui em casa e a Ing me disse que ia participar. Ah, então vou eu não vou entrar lá. me perdoa.

**Marina Vital:** Ah, não, não. Suave. Nem tava falando do do rollout. Era do dia mesmo. Acho acho que você não entrou na dele, né? a gente acabou não conversando.

**Alexis Cvirkun Urbanskyy:** É, eu tive uma tinha um outro evento alguma coisa, não lembro o que que era um treinamento do RH ali que foi bem 11 horas. Aí eu de manhã eu tive outras reuniões também,

**Marina Vital:** Uhum.

**Alexis Cvirkun Urbanskyy:** acabei nem entrando.

**Marina Vital:** Não, suave.

**Alexis Cvirkun Urbanskyy:** Mentira, eu queria fugir mesmo.

  
  

### **00:02:00**

  

**Marina Vital:** Olha só,

**Alexis Cvirkun Urbanskyy:** Não,

**Marina Vital:** não queria entrar dele.

**Alexis Cvirkun Urbanskyy:** tava com vergonha que eu não tinha nada para falar e eu fui uma sopa

**Marina Vital:** Yeah. Ôson, o seu se eu tomar nota tá querendo entrar aqui na reunião.

**Julia Franco Grimaldi:** Você tá no mod?

**Hudson Douglas Pereira:** Não, eu falei que ele é muito inconveniente. Já chutei ele já.

**Marina Vital:** Tadinho.

**Hudson Douglas Pereira:** Eu configurei ele, não usei nenhuma vez, velho. Tinha sete dias de graça. Até agora eu não usei nenhum dia. Acho que já deu sete dias, inclusive. O Jeff me falou dis quarta passada, então certeza já deu sete.

**Jeferson Silva (Jef):** Bom dia, turma

**Marina Vital:** Bom dia, Jeff.

**Hudson Douglas Pereira:** Bom dia.

**Manoel Jose De Freitas Neto:** E aí, gente?

**Hudson Douglas Pereira:** Bom dia,

**Marina Vital:** Eh, Manuel,

**Jeferson Silva (Jef):** aí.

**Julia Franco Grimaldi:** Ja.

**Thyago Ranzula Nemeth:** Yeah.

**Marina Vital:** mais um minutinho. A gente começa.

**Jeferson Silva (Jef):** Já.

**Hudson Douglas Pereira:** vocês descobrir como que eu desativo ele agora, cara.

  
  

### **00:03:59**

  

**Marina Vital:** Deve ser lá em Não sei se é a extensão. Será que é? Não sei. Cabilitei esses negócios. Tam

**Manoel Jose De Freitas Neto:** Vocês

**Julia Franco Grimaldi:** Ele tá marcado como possível risco, não sei porquê.

**Hudson Douglas Pereira:** possível risco.

**Julia Franco Grimaldi:** É, hora que você vai eh adicionar ali os participantes externos, ele aparece como possível risco.

**Jeferson Silva (Jef):** Isso

**Manoel Jose De Freitas Neto:** estão falando do cloud code, do cloud aí,

**Hudson Douglas Pereira:** Não,

**Manoel Jose De Freitas Neto:** adicional cloud aí.

**Hudson Douglas Pereira:** não,

**Alexis Cvirkun Urbanskyy:** M.

**Hudson Douglas Pereira:** de um de um plugin de de transcrição que o Jeff me recomendou e ele fica tentando entrar em todas as reuniões que eu fui convidado.

**Manoel Jose De Freitas Neto:** Ô, qual é, velho?

**Hudson Douglas Pereira:** Como eu acho que é,

**Manoel Jose De Freitas Neto:** É o granada. Não,

**Hudson Douglas Pereira:** cara,

**Manoel Jose De Freitas Neto:** não. Aquela era um de granola, pô.

**Hudson Douglas Pereira:** do Fireflies é o granola, é, né?

**Manoel Jose De Freitas Neto:** Não, não.

  
  

### **00:04:55**

  

**Manoel Jose De Freitas Neto:** Firefly é outro. Acho que o Firefly não tá disponível para nós não. V, mas o Granola meio que tá.

**Hudson Douglas Pereira:** Deixa eu ver aqui qual que é que o que o Jeff me recomendou, mas eu vou tirar ele que eu não usei nenhuma vez ainda.

**Marina Vital:** Boa. Bora começar.

**Julia Franco Grimaldi:** Bora.

**Marina Vital:** Deixa eu tá gravando. Eu já nem vi se tá gravando. Deixa eu ver. Não, deixa eu startartar aqui.

**Julia Franco Grimaldi:** Não.

**Jeferson Silva (Jef):** Ah, não tá só na descrição.

**Marina Vital:** Boa. Boa. Fala, Julinha. M.

**Julia Franco Grimaldi:** Show. Eh, bom, bora lá. mais um comitê de FINOPS. Hoje a gente vai falar sobre a fatura de outubro, eh, comparar ali com setembro, como que foi, eh, e as foradas em andamento que a gente teve eh durante esse período, passando orientações gerais que a gente passa toda vez, a gente tem um canal no Slack, onde a gente passa os comunicados e ações que a gente tem pros times.

  
  

### **00:06:02**

  

**Julia Franco Grimaldi:** Eh, qualquer ação que for de redução de custos, por favor, incluam a label no Gira pra gente poder ter essa eh visualização. A gente tem uma planilha que é a nossa fonte da verdade. Então, todas as ações que a gente considera de redução de custo tão dentro dessa planilha, eh, até para dar uma visibilidade do trabalho dos times. É, o dashboard não gira também, por isso a label é nas tarefas. É, a gente consegue ter uma visão ali do que tá sendo feito. A ferramenta que a gente traz aqui é para para pegar todos os custos é o Datadog CCM. Eh, todo mundo tem acesso, então a gente pega tudo de lá se vocês quiserem conferir. E a expectativa do comitê é é participação e colaboração. Bom, falando da fatura do mês de outubro, eh a gente teve, ela fechou com $96.000, eh, uma evolução ali comparado ao mês de setembro de 53.000. 1000K, isso é é f\*\*\*. $000. Eh, uma variação ali de quase 10% em comparação a setembro.

  
  

### **00:07:12**

  

**Julia Franco Grimaldi:** É um valor bem alto. A gente vai explicar mais para frente o porquê disso. Quiser passar, Mari, por favor. E passando em contas, separando ali por organização, em Fintec a gente teve um custo de 541.000 e em SCD 55.000. Eh, as duas aumentaram um pouco ali em relação a setembro. Eh, e falando de contas, a o maior custo é a bank fácil por conta muito do headshift. Depois a gente vai passar mais paraa frente explicando porquê. Eh, depois Creditas Prod e Minuto Seguro com as três eh ofensoras ali. Sim.

**Marina Vital:** Ô Julinha, tá complementando aqui nesse slide, a gente fez uma pequena mudança no conjunto de dados. Eh, a gente tinha, quem lembra do do último comitê, dos últimos, a gente sempre trazia o custo por conta e sempre aparecia as duas organizations, que são as contas onde a gente concentrar parte de reserva e save plans. A gente tá usando um conjunto de dados eh para esse slide em específico, pra gente poder distribuir o valor que a gente tem de compra dessas reservas e saving pls entre as contas que estão usando.

  
  

### **00:08:31**

  

**Marina Vital:** Então, principalmente eh, por exemplo, tá, Bem Fácil, a gente tem reserva de headshift, então tava concentrado dentro da Creditas Organization, a gente fez a distribuição, então a gente vê a conta de bem fácil com um valor um pouco maior do que tava eh nos últimos meses, mas por conta só de questão de onde a gente quer enxergar quem tá usando reserva, tá? É, mais nesse sentido, eh, não tem reflexo nos outros gráficos que a gente vai trazer de custo por eh, por tribe e de, é, de tribe e e serviço, mas pra gente conseguir enxergar exatamente quais são as contas ali que o custo real, porque elas que acabam consumindo as reservas e as organizations só fazem as compras mesmo, tá bom?

**Julia Franco Grimaldi:** Boa. Então é por isso que a gente não trouxe a variação eh de conta a conta, né? porque senão ia dar um valor muito alto, mas não necessariamente porque aumentou, mas porque a gente tá considerando as reservas agora. Eh, e por isso que as organizations também sumiram aqui do do gráfico, porque o custo é muito muito baixo, a gente nem tem quase nada lá.

  
  

### **00:09:34**

  

**Julia Franco Grimaldi:** A única coisa que tinha era as reservas. Boa. E falando dos aumentos ali, né, que a gente trouxe, teve um aumento em relação a setembro de 53.000. Eh, os top três drivers ali são headsft, eu já tinha falado, a gente vai explicar mais para frente também. Eh, a porcentagem ali, a contribuição do headshift no aumento de 53.000 é de 38%. Eh, seguido de bad rock, que foi 17%, e S3, que foi 13%. Eh, tem mais serviços, óbvio, mas esses foram os que mais contribuíram ali pro pro aumento em relação a setembro. Boa. E passando pelos serviços, eh, explicando um pouco melhor ali do porquê dos aumentos, eh, no gráfico ali a gente mostra os serviços ali, os 10 serviços, eh, que mais tiveram o custo. Rhift tá em primeiro com 13% em relação ao mês de setembro. Basicamente o aumento ali foi tudo de serverless, eh, tudo na conta de de bank fácil, 75% do aumento é sort. Eh, e 93% desse aumento veio de um único work group que é o de pricing, que depois a Mari vai falar sobre Tribe e vai explicar um pouco melhor do porquê desse aumento.

  
  

### **00:11:02**

  

**Julia Franco Grimaldi:** Mas shift foi basicamente isso, basicamente servess. Eh, Bad Rock também seguindo ali teve um aumento bem grande. Eh, eh, teve um aumento de 9K e todo concentrado no modelo ali que a gente já vem aumentando há alguns meses. Então, a gente tá acompanhando. É um custo que não tem muito o que fazer, é um custo de uso ali, de aumento de uso. Eh, a gente vai ver isso crescer cada vez mais. Eh, e seguindo o S3, que teve um aumento de 7K, e o maior driver também é um um custo que a gente já vem eh acompanhando há alguns meses e sempre é assim, que é o custo do bucket do eh Creditas Data Lake. Eh, as requisições ali de putist aumentaram um pouco e a gente também teve um aumento ali de transferência entre regiões. Eh, basicamente foi isso. Nesse mês, no mês de outubro, no caso, a gente veio todas as contas, todos os serviços aumentarem, só o quicksite ali que teve uma diminuição eh pequena, mas aumentou bastante em todos os serviços.

  
  

### **00:12:17**

  

**Julia Franco Grimaldi:** Eh,

**Marina Vital:** Boa. Eh, falando agora dos custos por tribe, né? A gente traz aqui também as top 10 tribes ali da área de de negócios. Do lado direito, a gente tem os custos também de da parte de infra, que é date engineering foundation. Foundation, um aumento ali de 10%, né? Eh, a gente tem a questão do calendário também, a gente teve um dia mais em outubro, mas ali em Foundation, principalmente, a gente tá fazendo eh algumas mudanças ali na na parte do EKS. a gente soltou alguns comunicados, né? a gente tá eh adicionando uma nova modalidade ali que é o EKS Autoolde. E ele tem um um ele cobre uma ele cobra uma taxa em cima eh eh dessa modalidade, já que a gente tá transferindo basicamente parte da da nossa eh responsabilidade ou gestão em cima dos recursos do DKS para WS e é cobrado uma taxa também em cima disso. Eh, a gente teve, eu acho que algumas mudanças em C2 também de também em tamanho na parte de stage, a gente também vai fazer umas mudanças em tamanho de instâncias, eh, em PROD.

  
  

### **00:13:25**

  

**Marina Vital:** Então, eh, isso aí acaba refletindo também nessa variação de custo ali em cima de de foundation. Pode falar, Julinha.

**Julia Franco Grimaldi:** Boa. Essa taxa do autom que que é em cima do do service do automância que a gente tá rodando. Então, por isso que aumentou bastante também, que nem a Mari disse. Eh, inclusive durante o rollout, as máquinas aumentam ali para poder fazer o rollout seguro. Então, tudo isso teve a contribuição ali nesse aumento do de foundation.

**Marina Vital:** Boa. É, e aí date engineer com 5% acho que pega um pouco a parte do headshift ali também, né, de é porque tem a parte do cluster provisionado também acho que tá alocado pra data, então mas assim, variação também não foi comparado a setembro não foi tão alta. Falando das tribes, eh, a gente tem insurance ali no começo, né, variação de 7%, fechou em 57K. Aí aqui a gente fala da, a gente já tinha comentado ali da sobre o server e aí a Tribe aqui impactada, né, e que acabou eh subindo aí 600%, é muita coisa, né?

  
  

### **00:14:40**

  

**Marina Vital:** O custo dessa baseline, dessa Tribe aqui, era na faixa de 2K, 2.000 ali por mês. E aí a gente teve essa questão em agora em outubro, eh, e aí causada basicamente eh duas ações aqui, tá? que eu vou citar eh que causou isso. Primeiro, eh, a gente fez um ajuste ali na parte de performance da do Red Shift Servies no finalzinho de setembro. Então, a gente acabou subindo o level ali da, né, nessa configuração e isso acabou também gerando custo e também eh tinha algumas consultas agendadas ali que estavam rodando dia e noite. Eh, e isso aí acabou elevando esse esse consumo e custo na parte do head shift serveres dessa tribe. eh ação, o que que foi feito, né, até esse momento, acho que já foi reportado. Adriano e inclusive abriu também ali um ticket com data para investigar. Eh, a gente teve teve recentemente um incidente ali com RIDES e aí a gente teve que olhar para isso. Data DBRE tá tá acompanhando também e aí por conta de quereres ali, então acabou que como um efeito desse ajuste desse incidente do RIDEST, alguns agendamentos ali foram revistos.

  
  

### **00:15:58**

  

**Marina Vital:** E aí acabou diminuindo a frequência que eh que essa tribe aqui rodava ali também ali de consultas. E aí esse olhando, tá, pros últimos 10 dias aí esse custo saiu da casa de $00 por dia, eh 600 por dia para cento e poucos. A gente tá acompanhando ainda, eu acho que eh cabe talvez algumas ações aqui ainda, mas no momento me parece controlado, tá? E aí a gente tá monitorando também para ver se tiver algum novo spike ali de custo, a gente entender eh que que ainda pode ser revisto aqui nessa configuração. Que mais? Aí olhando aqui, tá? A gente teve, deixa só até voltar aqui, a gente tá vendo que a gente teve alguns aumentos, né? Eu sei que para isso destaca, mas a gente teve em home equity, benefites, eh, credit strategy. E aqui esse grupo do meio, esse miolo aqui, basicamente são variações de custo referente à RDS. A gente teve reserva inspirando no final de setembro. Eh, a gente eh optou por fazer algumas reservas ali no começo de outubro.

  
  

### **00:17:12**

  

**Marina Vital:** Eh, então essa variação de para menos que a gente vê aqui no slide, é onde não tinha cobertura de reserva, né, que tava rodando em um demen e aí a gente reservou, acho que principalmente as máquinas, as estâncias ali de graviton, as T4 e aí você vê BSP caindo e communication também, porque eles estavam rodando esse tipo de instância de RDS. E onde subiu? É porque a gente também tá seguindo uma estratégia de a gente não renovou 100% do que a gente tinha porque a gente quer migrar para graviton. Então, eh, a gente resolveu reservou parte. Então, quem tava rodando essas estâncias em ONDEMEN eh, passou, desculpa, tava rodando reservado, passou a a Ondem. Então a gente vê essa variação para mais ali, principalmente em benéfites, home equity e finops. Eh, e aí pros próximos meses a gente pretende fazer essa virada, migrar para graviton e aí sim a gente reserva e aí a gente vê o custo em cima desses RDS caindo também. E falando de credit strategy e credit experience stratégia ali também é referente a headsft servers, eh, tá rodando ali na bank fácil, né?

  
  

### **00:18:26**

  

**Marina Vital:** Então, eh, muito semelhante ali a pricing, eu acho que não tão exponencial, mas também subiu 32% eh em outubro. Acho que tem oportunidade aqui de dar uma olhada também eh no porquê de repente foi feito alguma configuração diferente ou se tem eh consultas agendadas ou qualquer outro motivo para para dar para investigar e ver se se faz sentido, tá? Porque aí aqui em outubro a gente tá falando de 32%. E a Experience ali também ficou estável, tá? Tipo, a gente tá citando aqui, mas basicamente os custos dessa Tribe aí em RDS, esse AAR não mudou muito. Eh, eh, teve uma exclusão de estância do Alexandria, eh mas foi pro finalzinho de outubro, então a gente vai ver isso mais na fatura. Quando a gente falar aqui da fatura de novembro, a gente consegue ver eh esse reflexo aí também, tá bom?

**Julia Franco Grimaldi:** Boa. E falando de ações finalizadas de outubro, eh como eu disse lá no começo, é o que a gente tem eh conhecimento que tá no na nossa planilha. Então, se alguma outra ação foi feita e reduziu custos, por favor, tragam pra gente.

  
  

### **00:19:48**

  

**Julia Franco Grimaldi:** Eh, a gente até viu uma ação que é exclusão de de recursos sem uso em pró de staging. Foram vários recursos eh que abriram o ticket conosco e a Giuou, excluiu todos os os recursos lá. E a gente teve um saving parcial no mês de outubro de 419 e vai ter um saving mensal agora em novembro de $000 eh mensais ali. E falando de ações em andamento, a gente tem uma ação de eliminar o VPC Flowlog duplicado no Cloud Watch, que é uma ação aqui de foundation. a gente tá revendo algumas coisas na nossa infra de rede. Eh, e a gente percebeu que tinha algumas coisas duplicadas ali no no Cloud Watch e a gente vai tirar e o save estimado ali de é de 100k por mês. E é isso, gente.

**Marina Vital:** Caramba,

**Julia Franco Grimaldi:** Se tiver em algum ponto,

**Marina Vital:** passou rápido,

**Julia Franco Grimaldi:** muito rápido, né?

**Marina Vital:** meu rapaz. A gente passou rápido ali, inclusive até perguntar se alguém ficou com dúvida referente a à parte de tribes aqui.

  
  

### **00:21:05**

  

**Marina Vital:** Acabei passando rapidão, mas se alguém quiser comentar, eh, fica à vontade aí. Eh, Thago, Thiago tá aqui, né? Thiago, Manu, Adriano. Eh, a gente traz os top 10 tribes aqui, né? Porque se a gente for trazer tudo é muita coisa. E a o que tem abaixo aqui, inclusive eh, falando, eu acabei passando aqui no geral, a gente tem essas top 10 que somando ali a gente tem 135.000 entre elas, né? Então depois a gente tem mais 20k que tá entre outras tribes também. Eu não, não sei se eh Adriano, Thago e Manu tem alguma a tribe que vocês pertencem não tá listada aqui. Se quiserem comentar ou se ela a gente pode abrir também para dar uma olhada. Eh, que mais? É, e a gente tem uma parte um pedaço de custo não alocado aqui também, né? Eh, 62K aqui da da fatura. Esse valor ele não não varia muito. A gente tem observado que ele fica entre 59, 60, mas ali são alguns outros custos que a gente ainda não conseguiu eh distribuir.

  
  

### **00:22:20**

  

**Marina Vital:** Pode falar, Manu.

**Manoel Jose De Freitas Neto:** Oi, Marina, tudo bom, gente? Então, eh, eu, eu acho que vale a pena a gente colocar aqui as pessoas que estão responsáveis pela BSP e por LAAS também. Acho que LAS não tá aí, mas LAV envolve o envolve servicing, por exemplo, e collection. E lava envolve collections também. Depois, Marina, eu vou te mandar ali quem tá cuidando delas, porque eu não tô mais cuidando delas, não. Então, é mais, acho que vai ser mais efetivo para eles até eles participarem daqui também.

**Marina Vital:** Ô, legal, Manu, legal. Passa para mim aí. Inclusive, eu vejo se eles estão na agenda, tão no canal, eu acabo incluindo também aqui para pra gente conseguir trazer essas visões também.

**Manoel Jose De Freitas Neto:** Beleza.

**Marina Vital:** Valeu. Opa, pode falar, Thaago.

**Thyago Ranzula Nemeth:** Na verdade, eu esqueci de avisar vocês porque eu tava resolvendo muitos outros pontos aqui em home, mas a gente trabalhou num ponto que vocês levantaram, não sei se foi no último ou no penúltimo evento, eh, que a gente diminuiu a nossa instância de stage do é do Camunda.

  
  

### **00:23:37**

  

**Thyago Ranzula Nemeth:** Então, talvez colocar isso no próximo aqui para vocês darem uma olhada, tá?

**Marina Vital:** Não, show. Inclusive, eu tava comentando até com a Julinha. Eh, eu eu vi ali que você abriu o ticket com DBRE, eh, aí a Mari ajudou ali a fazer essa essa mudança no tamanho do disco, como foi uma ação finalizada. M. Pelo menos eu vi quando que o ticket foi finalizado, tá? E você me corrige. Eh,

**Thyago Ranzula Nemeth:** Sim,

**Marina Vital:** mas foi, se eu não me engano, foi agora na metade de novembro, né?

**Thyago Ranzula Nemeth:** isso,

**Marina Vital:** Eh,

**Thyago Ranzula Nemeth:** isso, isso.

**Marina Vital:** que foi finalizado, mas tá anotado sim. tá dentro, inclusive da nossa planilha de ações, eh, ali dessa dessa mudança do tamanho do do disco. E a gente traz no próximo comitê, porque aí a gente consegue pegar esse parcial, né, que teve ali da dessa metade de novembro até o finalzinho e quanto que vai gerar no mês completo de dezembro, mas já tá marcado pra gente trazer isso no próximo comitê. Thaago, e obrigada por trocar isso daí, eh, de abrir ali o ticket com o pessoal de Debe, de DBRE.

  
  

### **00:24:43**

  

**Marina Vital:** Eh, eu tinha ficado de mandar no canal de Finops, acabei até esquecendo, mas que bom que você lembrou ali de puxar isso.

**Thyago Ranzula Nemeth:** Não, não é quando falou ali de RX, eu peguei para mim n ali para resolver e eh só não deu mesmo para avisar vocês porque houve algumas urgências ali, então não deu mesmo para avisar, mas aproveitei esse momento para deixar avisar desse tá bom.

**Marina Vital:** Show. Perfeito. Obrigadão.

**Thyago Ranzula Nemeth:** Sì.

**Marina Vital:** Bom, eu acho que é isso. Adriano, eh, você quer comentar alguma coisa da eh sei lá, trazer algum update, alguma coisa que a gente não tenha comentado aqui sobre essa questão do servelers lá de pricing e e se você sabe alguma coisa também do aí também, eu não sei se é mais contigo ou se a gente pega que eu cri de DBRE ou de credit credit stratégia. A gente tinha comentado. É isso.

**Adriano Goncalves Da Silva:** Não, boa. Eh, sobre price a gente tá atuando, né? Então, assim, a a Gabi tá me ajudando bastante lá no no canal.

  
  

### **00:25:49**

  

**Adriano Goncalves Da Silva:** Eh, subiu as atividades que precisam ser executadas, enfim, para paraa melhoria, né, do uso da desses dados, enfim, e visto a redução do custo também. Eh, tem uma atividade programada para acontecer aí, Gabi, se você quiser depois aprofundar melhor nessa atividade que vai acontecer no dia 27, né? que é a parte de configuração, tem uma parte que eles estão também eh atuando na revisão dos agendamentos, né, da da qu deles. E tem uma terceira parte que é mais aqui eu tocando com o time de data aqui para ver como é que a gente consegue resolver essa parte de processamento, tá? Eh, de atualização mesmo para pra Price. Seria isso mesmo, né? Agora, credit, eh, eu tô meio sem saber em qual serviço que que tá o problema, se é se é shift, se é algum outro serviço que eu tô sem visibilidade desse

**Marina Vital:** Uhum.

**Adriano Goncalves Da Silva:** ponto.

**Marina Vital:** Ah, tranquilo. É o Servelers, é o Credit Stratégia Sandbox.

**Adriano Goncalves Da Silva:** Ah, o servers também,

  
  

### **00:26:49**

  

**Marina Vital:** É o serv também.

**Adriano Goncalves Da Silva:** tá? Esse daí eu eu não sei o que aconteceu, mas eu eu consigo colocar ele também na minha na minha lista aqui, na minha agenda de invest ações e tentar entender o que aconteceu.

**Marina Vital:** Boa. Tranquilo. Agradeço, Adriano.

**Adriano Goncalves Da Silva:** Estamos junto

**Marina Vital:** Ah, eu acho que é isso. Eh, sei se alguém quer trazer mais algum ponto, senão a gente vai ganhar uns minutos na agenda. Eh, tinha uma outra ação que eu ia comentar, mas eu acho que não tem ninguém de Infossec aqui na agenda. Mas no último comitê, só para trazer um contexto, a gente tinha trazido também eh uma oportunidade de de ajustar uma configuração dentro de um bucket do time de Infosc, que é do Cloud Flare. Eh, esse bucket ele tem crescido alguns teras ali por mês e tem uma uma regra ali de life cycle para fazer a transição dos objetos, né, que estão ali standard paraas outras classes. Mas a regra que tinha lá tava apontando para um prefixo que não tava dando match com os prefixos do Bucket.

  
  

### **00:28:05**

  

**Marina Vital:** Então o Paulo, em seguida, quando a gente falou aqui no comitê, o Paulo Amorim eh ajustou. Eh, fiquei de acompanhar, olhei alguns dias, vi que não tinha mudança, acreditei que é porque eles estavam marcados para fazerem a transição. Ali não tinha atualizado. Depois eu voltei agora recentemente e eu vi que não mudou. E aí é por conta do ajuste do prefixo. Então ele ajustou, só que o prefixo novo que ele colocou também não tá dando mat eh com os que existem no bucket. Então esses objetos ainda tão parados, mas como o bucket ele tá bem grande assim, eh acho que ele tá com 65 teras e tem coisas ali que tem, se a gente habilitar o prefixo, tem coisas que já vão ser movidas. Eh, eu vou dar uma olhada primeiro para entender ali qual que é o tamanho médio desses objetos. Eh, pra gente fazer uma estratégia aí de de, por exemplo, pode ajustar o prefixo, aí a gente move, faz da met com ali com um PF específico pra gente primeiro mover esses caras e aí a gente vai ajustando, mas para de repente esse custo de transição não ser maior do que eh o custo que a gente paga em manter em standar.

  
  

### **00:29:18**

  

**Marina Vital:** Então, eh eu vou depois sinalizar na trader lá no canal de Finops, pessoal de Infossec. eh, pra gente poder acompanhar isso junto e ver ali o que que a gente pode fazer para ajustar esse prefixo e conseguir ter essa margem mais de vantagem de de conseguir mover alguns pra gente pagar de pagar eh parar de pagar o standar e ter eh a economia em mover para outra classe. Mas aí eu vou voltar na trad ali do canal e falar com o pessoal de Infosc pra gente voltar a olhar para isso. Boa, pessoal, acho que que é isso. Eh, a gente fez esse comitê bem no final do mês, né? A gente tinha marcado pro começo, aí acabou surgindo outras agendas e a gente teve que trazer. Então, a gente vai voltar, provavelmente na metade de dezembro ali pro dia 17. A gente vai ajustar a agenda, se eu não me engano, tá pro começo de dezembro, então a gente vai ajustar paraa metade de dezembro pra gente ter esse intervalo, conseguir puxar também o que a gente eh teve finalizado aqui em novembro e a gente se encontra aí na próxima agenda, no metade de dezembro. Valeu. Eh, até o próximo, pessoal.

**Julia Franco Grimaldi:** Valeu, gente.

**Jeferson Silva (Jef):** Valeu,

**Marina Vital:** Valeu.

**Jeferson Silva (Jef):** turma.

**Marina Vital:** Valeu.

  
  

### **A transcrição foi encerrada após 00:30:55**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
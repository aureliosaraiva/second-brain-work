# **ð Observações**  

 out. 22, 2026

## **Aurelio / Igor**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor Oliveira](mailto:igor.oliveira@creditas.com)

Anexos [Aurelio / Igor](https://calendar.google.com/calendar/event?eid=NTlia3Rkdmg3cDdzYTVmMG04N2ZxOWgxaW0gaWdvci5vbGl2ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?usp=drive_web&tab=t.d09md37xn0y3) 

  
  

### **Resumo**

Reunião abordou engajamento do Zelador e métricas de segurança e redução de aplicações.  
  
**Engajamento do Zelador**  
Baixo engajamento das equipes exigiu comunicação com lideranças e demonstração prática focada em segurança.  
  
**Métricas e Segurança**  
Ferramenta Zelador entregou 10 vezes acima da média, focando em reduzir itens de segurança mapeados.  
  
**Volume de Aplicações**  
Ecosystem apresentou 740 componentes e oportunidade de redução de 200 aplicações.

  
  

### **Decisões**

## **Alinhada**

  - **Envio de comunicado assíncrono sobre o zelador** A equipe enviará um comunicado assíncrono no canal de lideranças cobrando o engajamento no uso do zelador até um prazo determinado, seguido de uma sessão prática na reunião presencial.
  - **Métricas e série histórica do zelador na MFL** A apresentação da MFL incluirá dados atualizados e uma série histórica sobre a expansão e o uso do zelador.
  - **Reengenharia reversa para construção de baseline de sistemas** Aurélio repassará as informações atuais de arquitetura para o Cláudio realizar a engenharia reversa dos números e construir uma baseline histórica.
  - **Rotina mensal automatizada para atualização de sistemas** Cláudio criará uma rotina mensal para consultar os números de aplicações e manter o gráfico de sistemas atualizado.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Redigir comunicado: Escrever um comunicado para os times explicando o uso do zelador, as expectativas de engajamento e definir um prazo para a adoção.
  - \[Igor Oliveira, Aurelio Saraiva\] Publicar comunicado: Publicar o comunicado oficial no canal das lideranças em conjunto com Igor Oliveira após a revisão do texto.
  - \[Aurelio Saraiva\] Refinar dados: Refinar os dados do relatório atual do zelador para incluir informações sobre capacidade de entrega, segurança e evolução dos números.
  - \[Aurelio Saraiva\] Remover aplicações: Solicitar a remoção das 15 aplicações identificadas que estão em quarentena na infraestrutura.
  - \[Aurelio Saraiva\] Criar baseline histórica: Utilizar o Cláudio para realizar a engenharia reversa dos dados históricos de sistemas e criar uma baseline para acompanhamento mensal.
  - \[Aurelio Saraiva\] Automatizar relatórios: Configurar uma rotina mensal automatizada para atualizar os gráficos de acompanhamento de sistemas e aplicações.
  - \[Aurelio Saraiva\] Enviar relatório: Enviar o relatório consolidado e os dados para Igor Oliveira entre hoje e amanhã.

  
  

### **Detalhes**

**Acompanhamento e engajamento do Zelador**: Igor Oliveira e Aurelio Saraiva discutiram a inclusão de um slide de acompanhamento do zelador nas reuniões da MFL ([00:01:05](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.w6fbn05d6iw1)). Aurelio Saraiva pontuou que, embora existam 68 projetos rodando, o engajamento dos times está fraco e não há uma cultura estabelecida para o uso contínuo da ferramenta ([00:02:07](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.dwp0xtswdukt)). Algumas pessoas colaboram pontualmente, como Edu Costa, Renato Felipe, Marcelinho e Alcova, mas nenhuma equipe de Catol está engajada ([00:03:15](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.2boylgz6u5f)). Para resolver essa questão, Igor Oliveira propôs realizar uma comunicação com as lideranças definindo prazos e expectativas, seguida por uma demonstração prática na reunião presencial. Aurelio Saraiva concordou, destacando que o objetivo é elevar o nível das tarefas do zelador de um simples aumento de cobertura de testes para a resolução de problemas de segurança, vazamento de dados de informações pessoais em logs e atualização de bibliotecas ([00:04:15](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.nmuie0gcv9b8)).

-----

**Métricas históricas e expansão do uso do Zelador**: Aurelio Saraiva e Igor Oliveira conversaram sobre a inclusão de dados quantitativos e de uma série histórica sobre a expansão do zelador nas reuniões da MFL, que já alcançou quase 70 repositórios ([00:06:20](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.fr41pglfqlhe)). Aurelio Saraiva apresentou dados recentes de uma janela de 22 de julho até o dia anterior, indicando uma capacidade de entrega 10 vezes acima da média de engenharia padrão da Creditas, além de 44 correções de segurança em pull requests com testes. Igor Oliveira sugeriu gerar uma série histórica mensal do número de repositórios e de outras métricas para acompanhar a expansão ([00:07:25](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.f8mihv8oljvv)). Ficou combinado que Aurelio Saraiva enviará os dados refinados e Igor Oliveira utilizará a ferramenta Claudinho para processar as informações e estruturar os gráficos ([00:08:41](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.ckf158wn62tt)) ([00:10:45](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.5x9yupawjr5t)).

-----

**Relatórios de segurança de Infosec e metas futuras**: Aurelio Saraiva levantou a necessidade de incluir relatórios de segurança de Infosec no acompanhamento mensal, criando uma meta para reduzir os itens de segurança mapeados em cada repositório. A proposta consiste em gerar uma curva inversa, onde a quantidade de problemas de segurança no backlog diminui conforme o uso do zelador avança. Aurelio Saraiva mencionou que ainda precisa estruturar melhor essas informações para alimentar o acompanhamento mensal, focando na resolução de problemas de segurança em vez de apenas verificar a quantidade de pull requests mesclados ([00:09:44](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.5vhcovqc5l8j)). O material consolidado para a MFL da quarta-feira deve ser finalizado até a terça-feira anterior ([00:10:45](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.5x9yupawjr5t)).

-----

**Volume e contagem de sistemas e aplicações**: Igor Oliveira questionou sobre o volume e a redução de sistemas, e Aurelio Saraiva esclareceu que existem 404 projetos rodando no ecossistema e 366 repositórios diversos (como plugins, skills e documentações), totalizando 740 componentes na CRD do GitHub. Aurelio Saraiva também informou que há 15 aplicações em quarentena (desligadas para avaliação de impacto) prontas para remoção da infraestrutura antes da próxima MFL ([00:10:45](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.5x9yupawjr5t)) ([00:12:57](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.pyp1903bsg1v)). Durante a discussão, Igor Oliveira apontou questionamentos levantados por Ricardo Forcano sobre discrepâncias nos números divulgados anteriormente, como uma contagem de 800 sistemas, gerando a necessidade de padronizar a base de cálculo e entender as divergências históricas ([00:11:53](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.fpnn63o8q2be)) ([00:14:15](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.1pqufnowdy4i)).

-----

**Refinamento da linha de base histórica de aplicações**: Aurelio Saraiva detalhou que, em 11 de setembro, o ecossistema contava com 397 aplicações em produção, sendo 160 de front-end e 45 de back-end, além de 140 aplicações marcadas como depreciadas prontas para remoção ([00:18:54](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.rkqcwbiecbmq)). Aurelio Saraiva explicou que, somando as aplicações já deletadas fora do escopo de modernização com as 140 pendentes, o ecossistema apresenta uma oportunidade de redução de cerca de 200 aplicações ([00:24:38](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.m9clj64j7dzq)). Para solucionar a falta de dados retroativos exatos desde o início do ano, Aurelio Saraiva se comprometeu a fornecer as informações atuais de arquitetura e solicitar que a ferramenta Claudinho faça a engenharia reversa para construir uma linha de base consistente, permitindo fotografias e acompanhamentos mensais futuros ([00:22:15](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.9n1b5imaytl5)) ([00:25:45](https://docs.google.com/document/d/11bpt7JBLPMtpY-mVPp-y65yqc_lGlpDVL1ur_EU3q8M/edit?ouid=108913238464406425154#heading=h.rowj5xr8fxnn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=P2WW6_Kx-dqK4jlLGlVCDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 22, 2026

## **Aurelio / Igor - Transcrição**

### **00:01:05**

  

**Aurelio Saraiva:** E aí, Gom?

**Igor Oliveira:** Bom dia.

**Aurelio Saraiva:** Opa, aí, cara. Eh, extra coisas aqui.

**Igor Oliveira:** Imagina, acabei de entrar, acabei de chegar também. Obrigado, Aurele, aí pelos minutinhos. Eu tinha te mandado uma mensagem, é, é sobre aquilo, não sei se você chegou a ver, mas é sobre os nossos temas da MFL. E a gente tem, pô, a gente levou, né, na última, na última oportunidade o zelador de novo, acho que é a segunda vez, e a gente levou a questão dos sistemas aí pela primeira vez,

**Aurelio Saraiva:** У.

**Igor Oliveira:** né?

**Aurelio Saraiva:** M.

**Igor Oliveira:** Eh, aí queria o pedido lá atrás, pelo menos dos sistemas, tinha sido que a gente passasse a acompanhar. Não precisa ser mensalmente, mas eu queria te ouvir. Que que você acha que a gente faz sentido levar um follow? Não faz sentido eu deixar um slide de marcação ali só para dizer o que tá acontecendo. Me conta um pouco do que que rolou também nas últimas semanas.

**Aurelio Saraiva:** Tá.

**Igor Oliveira:** F is

**Aurelio Saraiva:** Eh, eu acho que vale levar um slide só para dizer o que tá acontecendo, tá?

  
  

### **00:02:07**

  

**Aurelio Saraiva:** de followup, mas eu acho que não precisa dar tanto foco assim. Eu acho que a gente pode dar foco quando realmente eh a gente tiver alguns números até mais interessante. Olha, p\*\*\*, eh tá um pouco mais expressivo, ganamos ganhamos escala algumas coisas assim, né? Eh, e eu acho que talvez eh um ponto que a gente precisa ver é a questão de assim, tá rodando 68 projetos, tá? Só que eu acho que a gente precisa ainda alinhar com os times, né, que eles precisam serer, né, do do zelador, né, porque sem isso, né, assim, não adianta eu expandir ali de para 68 ou 100 repositórios, né, se os times não tiverem atuando junto com o zelador, né, ou seja, ele vai abrir um pericado lá sem ninguém vai fazer nada. Ou seja, no final do dia não não tá servindo para nada.

**Igor Oliveira:** tem um tracking de como tá sendo isso. Eu confesso que eu não tenho notícia do do time.

**Aurelio Saraiva:** Tá bem fraco. Tá bem fraco,

**Igor Oliveira:** Se destaca no uso? Algum time tá mais engajado ou ninguém?

  
  

### **00:03:15**

  

**Aurelio Saraiva:** cara. Eh, eu não diria que o time tá engajado. Eu acho que nenhum time tá engajado ainda, tá? Eh, o que a gente tem é algumas pessoas encajadas, né?

**Igor Oliveira:** Tá bom.

**Aurelio Saraiva:** Eh, por exemplo, até o Edu Costa, né, ajudando ali de vez em quando os projetos que ele tá, ele olha o o zelador, ele aprova os perg e revisa. O Renato Felipe também, Marcelinho também, né, o Alcova também.

**Igor Oliveira:** Nenhum de Nenhum desses de Cataló.

**Aurelio Saraiva:** Tem algumas hã nenhum desse catalol, né? Então, eh a galera de vez em quando tá ali trabalhando, né, olhando o que o Zelador tá mandando pra frente, né? Eh, então eu acho que a gente precisa ainda fazer um trabalho com os times aí de acompanhamento, né? Tipo, alguém tem que ser o porta-voz do zelador na dele, sabe? Se cara,

**Igor Oliveira:** M.

**Aurelio Saraiva:** se isso não não se eles não fizerem esse processo de porta-vos zelador na dele, né, cara, que quais são os perros que o zelador deixou aqui? Qual o status?

  
  

### **00:04:15**

  

**Aurelio Saraiva:** Cara, ninguém vai trabalhar no dia a dia nisso aí, né? Porque a gente não tem cultura, é um negócio muito novo, então a gente precisa estruturar processos.

**Igor Oliveira:** Vamos fazer um, eu acho que a gente podia pensar em um assíncrono lá no canal que eu tenho com as lideranças,

**Aurelio Saraiva:** Угу.

**Igor Oliveira:** tipo uma convocatória mesmo, tipo, gente, vocês vão usar, é assim que vai funcionar e a gente quer o engajamento de todo mundo até dia X. E aí depois a gente pode fazer até pegar um pedacinho da reunião lá presencial na outra semana e fazer um de novo, né, uma uma na prática do negócio ali. Acho que as duas e eu cobro os PMS da tá

**Aurelio Saraiva:** Sì, não pode ser.

**Igor Oliveira:** legal.

**Aurelio Saraiva:** até até pra gente começar a aumentar também o nível de eh eh o nível de tarefas, sabe, do do zelador, sabe? No momento o zelador tá trabalhando com, cara, umas tarefas simples, né, só para validar o fluxo com o time, né, que é cara, aumentar a cobertura de teste, né? Eh, só que onde a gente vai ver mais valor nesse ponto é, cara, melhoria de vazamento de dados PI em log, resolver problemas de segurança, eh, atualização na biblioteca, eh, é nisso que a gente vai ver mais valor, sabe?

  
  

### **00:05:32**

  

**Aurelio Saraiva:** os testes tem valor, tem valor bastante ali, mas eh não é o principal que a gente quer que

**Igor Oliveira:** Não, tá, tá perfeito. Eu acho que tem que tem que dar uma chamada mesmo na turma para escalar. Eu tô super animado. Eu achei que a turma tinha animado também para te falar a verdade,

**Aurelio Saraiva:** eu acho que o pessoal tá animado,

**Igor Oliveira:** mas não sei se sentido,

**Aurelio Saraiva:** mas eu acho que falta assim, falta um empurrãozinho ali, sabe? Todo mundo se anima ali assim, né? Mas na hora de botar mão na massa, ninguém se fecha,

**Igor Oliveira:** tá?

**Aurelio Saraiva:** né?

**Igor Oliveira:** M.

**Aurelio Saraiva:** M.

**Igor Oliveira:** É diferente, né? Então vamos assim, ó. Tá combinado? Eu me, se você puder, me manda um textinho da tua cabeça assim do que que você gostaria que a turma fizesse ou ou começasse a agir como como agir e a gente solta em conjunto ali no canal um comunicado oficial ali falando turma, aí eu invento um prazo aqui, a gente bota um uma cenourinha para pra turma correr atrás,

  
  

### **00:06:20**

  

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** faça um pemmozinho, a gente vai embora,

**Aurelio Saraiva:** Fechou.

**Igor Oliveira:** tá?

**Aurelio Saraiva:** Ehm.

**Igor Oliveira:** E aí que leva na MF disso que você acha, cara? Eu tinha levado na semana pass no mês passado, a questão do custo e um conceitual eh do zelador. Você acha que além do conceitual vale algum dado?

**Aurelio Saraiva:** Isso eu acho que vale eh eh cara, vale comentar que a gente expandiu o uso zelador, sabe? A gente tá em quase 70 repositórios, tá? Eh, que eu acho que foi um item que o próprio Ricardo tinha questionado como é que a gente ia expandir, né, e tudo mais, né? Então, eu acho que vale levar esse follow-up lá, apesar de que a gente já respondendo a trad, tá? Eh, vale levar que cara os números, né? Por mais que Deixa eu ver aqui, eu vou te dizer já. Eu vou te mandar depois dos dados atualizados, tá?

**Igor Oliveira:** Legal. É, eu queria montar uma série histórica, sabe, pra gente acompanhar. Eu não sei o quê.

  
  

### **00:07:25**

  

**Igor Oliveira:** Tipo, o número de de repositórios pode ser uma mês a mês, sabe? Tava em 1 2 3 68. Mas eu acho que outra coisa sobre o uso a gente podia levar, sabe?

**Aurelio Saraiva:** É, então eu acho que é mais legal levar o, né? Vou ficar contigo aqui, ó. Esse aqui é o relatório atualizado que eu gerei eh semana. Essa aqui é a janela de 22 de julho, né? Até é até ontem, tá? Então aqui, por exemplo, capacidade de entrega, né? Então tá, por exemplo, 10 vezes, né, acima do da média do engenheiro padrão da creditas ainda, sabe? Quantidade de peres com testes, né? Correções de segurança 44, né? Trabalho e trabalho de qualidade. Então tem alguns números aqui, tá? Que dá para dá para trazer aí, tá? Pro pra gente trazer o zelador, né? construir alguma alguma base de de dados, tá? Assim,

**Igor Oliveira:** Так.

**Aurelio Saraiva:** eu vou dar uma mais uma refinada no nos números aqui, tá? Eh, mas eu acho que dá para dá para levar algumas informações aqui desse desse relatório, sabe?

  
  

### **00:08:41**

  

**Igor Oliveira:** Tá bom. A gente faz igual a gente fez das outras vezes. Você gera, levanta a mão, eu mando o Claudinho triturar e a gente vai refinando assim.

**Aurelio Saraiva:** Tá vendo, ó? Porque, ó, porque eu tenho aqui a distribuição do dia, né? Ainda tenho acompanhamento mensal, né? tem uma tem uma série de de informações aqui,

**Igor Oliveira:** M.

**Aurelio Saraiva:** né, eh, detalhadas sobre a operação dele, né, que dá para dá para levar alguma alguns números de progresso, tá?

**Igor Oliveira:** É, tô pensando aqui o, acho que tem os os big numbers aí, acho que, p\*\*\*, legal para caramba. A gente pode levar pensando em histórico, pensando alto aqui, ó, tem a questão dos repositórios que a gente poderia falar, mas é uma variação tipo, sei lá, se faz tanto sentido. Número de PRs talvez possa ser uma coisa que dê dê alguma sensibilidade. Eu não sei. Dá uma pensada aí também que que que poderia traduzir a expansão do uso, sabe? Eh, e a gente tenta acompanhar mais uma vez.

**Aurelio Saraiva:** OK.

  
  

### **00:09:44**

  

**Aurelio Saraiva:** É, tem um outro ponto que eu quero também eh acompanhar mês a mês é os relatórios de de segurança de Infosc, tá? Eh, então a gente precisa eh eu ainda preciso construir melhor essa essa informação, né, do que que eu tenho lá de informação. Teoricamente, a gente deveria começar a trabalhar para eh como meta para reduzir os itens de segurança que Infossec tem mapeado em cada repositório,

**Igor Oliveira:** A gente a gente ver a curva inversa,

**Aurelio Saraiva:** sabe?

**Igor Oliveira:** né?

**Aurelio Saraiva:** Deveria haver uma curva,

**Igor Oliveira:** os item e aqui aumentando.

**Aurelio Saraiva:** uma curva inversa,

**Igor Oliveira:** É, é legal.

**Aurelio Saraiva:** tá? Eh, bom,

**Igor Oliveira:** Legal mais para frente.

**Aurelio Saraiva:** tem isso.

**Igor Oliveira:** Isso seria um uma visão legal pra gente levar daqui um pouco essa

**Aurelio Saraiva:** Oi.

**Igor Oliveira:** história.

**Aurelio Saraiva:** Sim, sim. Eu ainda preciso ver ver como é que eu vou estruturar isso aí, né, e até alimentar. Mas assim, eu acho que esse é um bom indicador pra gente acompanhar no mês a mês aí, né, a questão de de evolução, não só verificar quantos PR ele emergiou, né, mas quanto que o nosso do nosso backlog de problemas de segurança foram resolvidos, né,

  
  

### **00:10:45**

  

**Igor Oliveira:** Sim, que é o mais importante. Tá bom. Ó, MFE vai ser na quarta, gostaria de fechar na terça ainda o material. Então, assim que tiver só me manda que a gente faz o esquema no assíncrono,

**Aurelio Saraiva:** tá? Não. Beleza. Eu te mando ainda hoje ainda. Isso.

**Igor Oliveira:** tá bom? E aí, sobre os sistemas, Aurélio, eh, que que eu imagino que não se mexeu, né, de uma lente pro outro. A gente deve estar com o mesmo volume, né, ou tivemos algum avanço ali na redução dos sistemas.

**Aurelio Saraiva:** Redução de sistemas. Cara, eu tenho, cara, eu fiz mais uma redução, né? Deixa eu ver aqui. Deixa dar uma olhada. É, eu tenho, é, tem 61, eh, não tem 40 e poucas, né? O mesmo número lá, né? Mas eu tenho 15 aplicações aqui, eh, que tão pendentes para eu remover elas, né?

**Igor Oliveira:** Prontas para sair.

**Aurelio Saraiva:** Estão prontas para para ser remover. Elas estão ali, digamos assim, numa área de quarentena, né?

  
  

### **00:11:53**

  

**Aurelio Saraiva:** Ou seja, que eu desliguei elas para ver se ela ia ter algum impacto, né,

**Igor Oliveira:** Aham.

**Aurelio Saraiva:** para eh para então pedir a remoção da infraestrutura, tá? Muito provavelmente eu devo fazer isso aí antes da MFL também da da semana que vem, tá?

**Igor Oliveira:** Isso.

**Aurelio Saraiva:** Elas já estão desligadas já há algum tempo já e dá para já dá para solicitar a remoção, né?

**Igor Oliveira:** Vamos ver aqui que que eu levei da outra vez, que eu confesso que eu não lembro. A gente levou ela, tã, a gente levou uma visão de custo, eu acho que talvez até para repetir, só para deixar marcado, mas a gente levou um mês a mês. Aí o o Forcano até questionou esse número de 800 que eu coloquei aqui. Confesso que eu não sei da onde que eu tirei, de algum material que você me mandou. E parece que tem um outro número que circula que não é esse. Aí precisava só padronizar isso.

**Aurelio Saraiva:** É o que acontece. Deixa eu te mostrar aqui. É mais fácil.

  
  

### **00:12:57**

  

**Aurelio Saraiva:** Você tá vendo minha tela ainda, né?

**Igor Oliveira:** Pera aí, deixa eu trocar aqui. C'est

**Aurelio Saraiva:** Tá. Eh, o que acontece, tá? A gente eh a gente tem eh 740, tá? eh, componentes na CRD, ou seja, são repositórios que a gente tem no GitHub, tá? Não necessariamente tudo aqui é uma aplicação, tá? Eu tô falando que aqui eu tenho um repositório de skill, um repositório de plugin do cloud code, um repositório da documentação aleatória XPTO, assim, não necessariamente isso aí é um sistema em si, tá? Eh, desses daqui, tá? Eu consigo filtrar, né, por alguns tipos de componentes que eu consigo inferir que eles são componentes, tá? 100% não, porque eu ainda tô tentando fechar isso aí junto com o falte ainda, né? Então, teoricamente a gente tem eh 404 ah projetos que são do nosso ecossistema rodando, tá? Esse é o número que a gente tem. Todo o resto aqui, o 36636, são projetos aleatórios que não seramente são aplicações rodando no ecossistema, tá?

**Igor Oliveira:** dúvida.

  
  

### **00:14:15**

  

**Igor Oliveira:** Se eu pegar aquele meu número de 800 e tanto por mês, reduzir 336, eu tenho volume adequado no mês a mês? Senão eu vou ter que atualizar tudo o retroativo, né?

**Aurelio Saraiva:** Cara, eh, eu acho que é é difícil ter um mês a mês disso aqui.

**Igor Oliveira:** Não tem um registro de de que que tinha mês a mês.

**Aurelio Saraiva:** Não.

**Igor Oliveira:** Aquele número que a gente divulgou, a gente meio que tirou meio da cabeça, né? Fez uma conta reversa, né?

**Aurelio Saraiva:** Qual, qual deles?

**Igor Oliveira:** Jeff é que eu acho que acho que foi

**Aurelio Saraiva:** O centro.

**Igor Oliveira:** até o Jeff que ajudou a gente. S. Se não me engano, estava numa trad. Ó, a gente mandou que em janeiro tinha 800, aqui tinha 150 tã. Até que a gente chegou em setembro 834. Essa aqui a gente tava declarando que era até esqueci da alergia. Dois.

**Aurelio Saraiva:** É o o ponto de dificuldade aqui é aqueles números, é aquele número 404 ali, sabe? Aplicações que a gente tem. Eh, eu não sei exatamente eh qual que era o número em janeiro, né?

  
  

### **00:15:32**

  

**Aurelio Saraiva:** Porque a gente não tinha as marcações, as classificações. Isso é um trabalho que tá sendo feito ao longo do de vários meses aí, né? Então, se esses números estão sofrendo alterações, né? Eh, à medida que eu vou eu vou afundilando, né, as regras que de classificação, né, né? por exemplo, a gente ainda vai fazer mais algumas melhorias ainda relacionada a isso, que vai fazer com que esses números eh afunilha ainda mais ainda, ou seja, ele vai reduzir ainda mais aí a quantidade de de desse número aqui, tá?

**Igor Oliveira:** Não, perfeito. Aí o meu racional assim para ter um ball, um número que seja mais coerente do que esse de 800 que o forcano questionou.

**Aurelio Saraiva:** Что?

**Igor Oliveira:** O que que eu pensei? Vê se faz sentido. Eu entendi o que você falou. Eu tô melhorando os filtros para identificar melhor quais são essas esse grupo de repositórios que são aplicações. Mas eu eu sei hoje pelo teu filtro e o que eu vi aí, eu sei que 330 e tanto não são.

  
  

### **00:16:33**

  

**Igor Oliveira:** É, então, se eu assumir que o número não variou desses que não são, eu poderia simplesmente tirá-los de todos os meses que eu tenho e eu teria o número dos que são no meu entendimento atual, entendeu?

**Aurelio Saraiva:** É, hum. Eh, não sei se funciona dessa forma, tá?

**Igor Oliveira:** Vamos ver.

**Aurelio Saraiva:** Eh, pera aí, deixa eu ver. 12 engenharia. Deixa eu ver. Tô tentando ver uma outra métrica aqui.

**Igor Oliveira:** É, ou a gente leva uma outra coisa que indique esse redução

**Aurelio Saraiva:** É porque o que acontece,

**Igor Oliveira:** de

**Aurelio Saraiva:** tá? Eh, no começo do ano, tá 853, tá? Por exemplo, tem ali janeiro, cara, a gente tinha muito mais do que isso aí. A gente tinha quase 1000 repositórios, né? Só que o que acontece, né? Por que que esse número aqui agora é bem menor? Por exemplo, 740. Eh, porque eu removi um monte de coisa que inútil de repositório. Não necessariamente era era só aplicações, só apenas lixo gerando ruído no nosso ecossistema, sabe?

  
  

### **00:17:35**

  

**Aurelio Saraiva:** Então, se for nessa linha, por exemplo, 853 aí, eh, desde o começo até até agora, né, eh, a gente tá falando que a gente tem uma redução aí de c e pouca cent e poucos componentes, sabe? Porque para chegar no número que eu tenho aqui, que é 740, tá? Esse número 740 é o número. absoluto. É isso que a gente tem mesmo de de ecossistema. Não tem mais assim. O ponto é a gente só consegue afunilar agora para determinar o que que é repositórios aleatórios com coisas que não são aplicações versus o que é aplicação, né? Eu só consigo baixar em termos de repositórios. Quando a gente falar de repositórios, o número bate. Agora, se eu falar em termos de aplicação,

**Igor Oliveira:** Então é,

**Aurelio Saraiva:** o o número não bate 100% ainda. Угу.

**Igor Oliveira:** então que a gente deixa ler de novo o comentário lá do T tchã. Aqui, números relativos ao encerramento de aplicações na página 24 não batem com os que o Aurélio havou me dado de que já tinham reduzido de 600 para 400 aplicações e que tínhamos identificado outra 150. O 150 bateu, que aquele 140 e pouco eh que a gente vai descer.

  
  

### **00:18:54**

  

**Igor Oliveira:** Como que a gente refine esse número para ficar mais nessa outra medida que vocês conversaram? Que bas é essa que a gente usa?

**Aurelio Saraiva:** Tá, tá,

**Igor Oliveira:** Essa que é minha pergunta.

**Aurelio Saraiva:** tá. Tô pegando aqui o que eu que eu tinha, tá? Eh, ó, essa informação que eu passei pro Ricardo e e eu tinha confirmado. Vou pegar exatamente a mensagem que ele me mandou aqui das conversas que ele, ó. OK, né? eh, total, né, tinha 602 aplicações em produção, né, e a gente caiu para 252 produção mais 145 depreciadas, tá? Eh, dessas daí, né, 205, né, foram removidas, né, ou seja, né, eh dentro dessas 205 aí, tá, a gente tá falando que pelo menos umas cento e poucos, eu vou pegar aqui o número, tá? Ah, cadê?

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** Ah, tá. São 160 aplicações frontends, tá? 160 aplicações de frontend, tá? Então, eh, da época que eu conversei com ele, isso foi que data? Só para você situar, tá? 11 de setembro, tá?

  
  

### **00:20:46**

  

**Aurelio Saraiva:** Aí,

**Igor Oliveira:** Так.

**Aurelio Saraiva:** ó, no dia das Torres Gêmeas. Eh, não, aí, cara, eu tinha eu tinha comunicado forcovi 160 C'est aplicações de front ends, tá? Mais 45 aplicações de backend que bate com o número que eu que eu tinha te passado ali, tá? Porque eu não tinha te passado, talvez esse número aqui de 160 aplicações frontendes aqui, tá? Aí, tá? No dia 11 de setembro, tá? A gente tinha em propção 397 aplicações, tá? Hoje eu tenho 404 porque a gente criou aplicações nesse nesse meio de caminho aqui normal, tá? O negócio flutua, né?

**Igor Oliveira:** Sì.

**Aurelio Saraiva:** Eh, dessas 404 aqui, tá? A gente tem 140 aplicações marcadas como depreciadas, ou seja, que deveriam ser removidos o ecossistema.

**Igor Oliveira:** São as nossas oportunidade de redução.

**Aurelio Saraiva:** oportunidade mais 140 aplicações aí

**Igor Oliveira:** Quase metade.

**Aurelio Saraiva:** quase não metade a gente vai ficar ainda com 253 aplicações.

**Igor Oliveira:** É quase metade, né?

**Aurelio Saraiva:** Isso.

**Igor Oliveira:** Vai reduzir quase na metade. Tá bom. Então eu tenho o ponto foi tentando achar um jeito de contar essa história, porque a partir de hoje a gente pode tirar foto todo mês, eu acho.

  
  

### **00:22:15**

  

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** Tira uma foto, sei lá, dia 20 e manda. Se a gente tem o o dado de hoje e você aqui tinha passado o volume de reduções e entradas, a gente não consegue fazer um caminho reverso para chegar nos 600 no começo do ano. Era começo do ano esses 600 equações aí.

**Aurelio Saraiva:** Eh, no começo do ano. Sim. 600.

**Igor Oliveira:** se a gente não consegue fazer um de trás paraa frente e aí daqui paraa frente a gente continua reportando essas flutuações, enfim.

**Aurelio Saraiva:** Tá, eu vou eu vou eu vou fazer o seguinte, eu vou eu vou passar as informações que eu tenho atuais aqui do o do da arquitetura, tá? Eh, vou passar essas informações que eu peguei aqui, que eu passei pro Ricardo, né? E vou pedir pro pro Cláudio fazer engerir a reversa dos números e construir uma uma baseline aí. E aí, independente se ele vai acertar 100% ou não, cara, a gente segue ela, tá?

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** Eh, e aí a gente faz o acompanhamento do número, né? O ponto é que tem que deixar claro aqui é que ainda assim, eh, os números que estão de produção, eles vão sofrer variações aí mês a mês, né, para baixo ou para cima.

  
  

### **00:23:30**

  

**Igor Oliveira:** É,

**Aurelio Saraiva:** Seja porque a gente criou uma aplicação nova ou removeu, ou seja porque a gente refinou o número, né? Ou seja, a gente deu uma, conseguiu dar uma funelada um pouquinho melhor ainda no que que realmente é importante.

**Igor Oliveira:** tô pensando aqui, ó. Ô, Aurélio, vê se faz sentido. Ó, tô, tô com você, tá? Tô comprado aí. faz o tom mágica no Claudinho. A gente é ficando mais perto da verdade. Acho que é é esse que é o ponto. Daqui paraa frente a gente tira foto. Só que nesse gráfico, tô pensando muito num gráfico de barra mesmo aqui, mês a mês e pronto. Eh, a gente podia botar aqui no stacket, sabe, um gráfico dividido, as aplicações depreciadas, porque aí a pergunta, durante o ano, alguma dessas desse parque depreciado já foi sendo removido ou ainda não? Estamos esperando a finalização das arquiteturas para atacar de vez isso?

**Aurelio Saraiva:** Uhum. Eh, cara, eh, várias foram removidas, foram depreciadas, mas elas não, elas não foram removidas por causa da modernização.

  
  

### **00:24:38**

  

**Igor Oliveira:** Não, tudo bem.

**Aurelio Saraiva:** Isso. Elas Isso, mas elas foram removidas. por exemplo, 46 aplicações ali que eu falei que eu que eu já tinha eh 46, né, 41, sei lá, eh, que eu falei que eu já tinha deletado, tá? Eh, e eu tenho mais que, né, ainda para deletar. Ou seja, essas aplicações elas não tm a ver com modernização, cara. São mapeamento que eu tô fazendo que eu tô descobrindo, aplicações paradas que não estão servindo para nada,

**Igor Oliveira:** Tá bom.

**Aurelio Saraiva:** tá? eh, que não tem a ver, ou seja, ainda com a moderniza com a modernização, eu tenho 140 ali pendente pra gente pra gente remover. Se eu somo essas que eu removi mais as que estão pendendo para remover, teoricamente o nosso tamanho aqui é de 200 aplicações a menos, né, de eh para do nosso ecossistema.

**Igor Oliveira:** É, não. Tá bom. Faz aí tua ponta reversa. Se você conseguir marcar quantas dessas eram as depreciadas durante o mês, beleza, senão tá tudo certo.

**Aurelio Saraiva:** É,

**Igor Oliveira:** A gente vai só com o número total e acho que já tá uma boa mensagem.

  
  

### **00:25:45**

  

**Aurelio Saraiva:** tá bom. Eu vou eu vou pedir pro Claudinho aqui fazer o processo e aí eu peço para ele criar uma rotina, tipo, mês a mês, né, para ele consultar os números e e alimentar pra gente.

**Igor Oliveira:** Bate uma foto e pronto.

**Aurelio Saraiva:** Isso aí. Ele faz o uma manter o gráfico atualizado, né?

**Igor Oliveira:** Show, cara. E aí vai levando no mês a mês aqui. E aí o textinho, na hora que você mandar os dados aí, eu também trituro. A gente vai se batendo ali no Cro.

**Aurelio Saraiva:** Fechar aí,

**Igor Oliveira:** Tem mais algum ponto que você queria dar visibilidade assim relacionado à manutenção, essas coisas nessa monstra?

**Aurelio Saraiva:** cara. Não, por enquanto. Acho que é isso mesmo, cara.

**Igor Oliveira:** Tá bom?

**Aurelio Saraiva:** Tem mais nada de importante para agora.

**Igor Oliveira:** Eu tenho que fazer perto aqui dos nossos assuntos. Eu tenho que fazer só um slide paraa plataforma agora, plataforma de catelor.

**Aurelio Saraiva:** Ah, tá,

**Igor Oliveira:** E mas eu acho que tá Aurélio,

**Aurelio Saraiva:** cara. Eu vou precisar ir para outra for externo e aí a

**Igor Oliveira:** obrigado.

**Aurelio Saraiva:** gente depois fala ali assim no no SL. Então eu vou eu gerar esse relatório, eu mando para você entre hoje e amanhã, tá?

**Igor Oliveira:** Tá bom, a gente vai falando.

**Aurelio Saraiva:** Fechou.

**Igor Oliveira:** Obrigado.

**Aurelio Saraiva:** Valeu aí. M.

  
  

### **A transcrição foi encerrada após 00:27:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
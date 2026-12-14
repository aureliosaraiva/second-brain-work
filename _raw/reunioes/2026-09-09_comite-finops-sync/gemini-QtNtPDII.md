# **ð Observações**  

 set. 9, 2026

## **Comitê FinOps - Sync**

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) <augusto.ikuta@creditas.com> [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) <rodrigo.fidelles@creditas.com> [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) <daniela.borges@creditas.com> [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) <fabio.sonehara@creditas.com> [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Felipe Streese Evangelista](mailto:felipe.evangelista@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Carlos Henrique Esquinelato~~](mailto:carlos.esquinelato@creditas.com) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=dWNzZjluNnRyYjlmMG1lcmZwaGFiYmpvNjRfMjAyNjA5MDlUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) [Anotações do Gemini](https://docs.google.com/document/d/1tfCrqP3fyTtbYpCiuJrifxaHIEUPKGJNu0MhqjljvKg/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?usp=drive_web&tab=t.186c1rm0dod4) [Gravação](https://drive.google.com/file/d/1Tmro-qhZ0WB8d8NiNvvcdGBnHjnvOv2i/view?usp=drive_web) 

  
  

### **Resumo**

Reunião mensal com foco em finanças e infraestrutura e custos.  
  
**Panorama financeiro e custos**  
Faturamento de agosto fechou em 551 mil com variações por tribe e infraestrutura.  
  
**Discussão técnica e instâncias**  
Mudança para instâncias spot e ajustes em pods geraram melhorias e análises.  
  
**Meta de redução alcançada**  
Equipe superou meta e atingiu 70 mil mensais em economias.

  
  

### **Próximas etapas**

  - \[O grupo\] Registrar ações FinOps: Adicionar a etiqueta action item aos cards de redução no Jira. Incluir as tarefas de redução na planilha de ações FinOps 2026.
  - \[Vinicius Rodrigues\] Analisar aumento Infosc: Investigar a causa do aumento de 5 por cento nos custos da tribe Infosc.
  - \[O grupo\] Revisar custo backup: Avaliar rotinas de snapshot e alternativas de armazenamento para reduzir custos crescentes de backup na tribo Financial Risk.
  - \[O grupo\] Otimizar armazenamento S3: Revisar a política de ciclo de vida do bucket de logs para otimizar o armazenamento de objetos pequenos.
  - \[O grupo\] Comunicar correção staging: Apresentar a previsão de correção do erro intermitente nos deploys do ambiente de staging na próxima reunião.
  - \[O grupo\] Investigar redução EMAR: Perguntar no canal oficial sobre a natureza da ação realizada no EMAR que gerou economia na tribe Credit Experience.

  
  

### **Detalhes**

  - **Abertura e orientações gerais**: Julia Franco Grimaldi inicia a reunião informando que as reuniões agora ocorrem mensalmente em vez de quinzenalmente. É solicitado que a equipe utilize o canal no Slack para comunicações importantes e que utilizem a etiqueta (label) "action item" no Gira para acompanhar as tarefas de redução de custos. A planilha "ações Finops 2026" é definida como a fonte oficial de verdade para todas as ações finalizadas ou em andamento ([00:04:31](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.tzi2ulw177t2)).
  - **Panorama financeiro de agosto**: Julia Franco Grimaldi apresenta que o faturamento de agosto fechou em 551 mil, uma redução de 6 mil em comparação aos 557 mil de julho. O resultado representa uma variação percentual de aproximadamente 1%. O detalhamento por organização mostra 498 mil para Fintec e 54 mil para SCD ([00:05:56](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.xvpx2rk7z8fu)).
  - **Desempenho de custos por Tribe**: Marina Vital detalha as dez maiores tribes em termos de custo. A Insurance lidera com 55 mil (redução de 0,74% devido a um ponto de extremidade de VPC do S3) ([00:07:19](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.4mkdp8y6mlag)). A Infosec fechou em 13 mil (aumento de 5%), e a Home Equity reduziu 34% para 9,2 mil após uma alteração no armazenamento de RDS para GP3 ([00:08:40](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.1r1y4ndx2ly7)). As tribes Benefits e Communication reduziram 13%, fechando em 6,8 mil e 6,7 mil, respectivamente ([00:09:58](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.kbzmd475pfop)). A BSP teve um aumento de 5% (6,5 mil), enquanto a Credit Strategy e a Credit Experience apresentaram reduções; a Credit Experience caiu 34% (3,5 mil) devido a um processamento do EMAR que não ocorreu em agosto. A Financial Risk aumentou 12% para 3,3 mil, um custo crescente associado a backups e snapshots que excedem o tamanho do disco ([00:11:19](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.bowffldsj444)).
  - **Custos de infraestrutura e Data Engineering**: Marina Vital informa que Data Engineering fechou o mês com 295 mil e Foundation com 67 mil. O Redshift (alocado para Data) fechou em 135 mil, com uma redução de 2,6 mil em escala de concorrência ([00:12:59](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.fiu3cbsgbfsp)). O uso de varredura de dados (data scan) aumentou em 2,8 mil, e a redução notada no S3 foi, na verdade, uma correção de uma anomalia ocorrida em julho. O RDS encerrou em 35 mil, beneficiando-se da redução de suporte estendido e do desligamento de instâncias ([00:14:22](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.n1la5t5xmyt9)). Na Foundation, os custos de Elastic Compute Cloud e Elastic Kubernetes Service variaram devido a instâncias de staging, que foram movidas para 100% spot no final de agosto. O armazenamento de logs no S3 está sob revisão devido ao aumento de custos na classe standard ([00:15:50](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.6hfqvywc3q5v)).
  - **Discussão técnica sobre instâncias spot e implantações**: Renato Filippelli questiona se a mudança para instâncias spot pode causar atrasos em implantações (deployments) ([00:17:33](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.eey1aa9qa02c)). Rafael Leonardo esclarece que a mudança para instâncias spot não é a causa, pois o ambiente possui um conjunto variado de instâncias com pouca interrupção ([00:19:13](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.3fq9wwi2zf5r)). A causa identificada foi uma alteração na densidade de pods por nó realizada há três semanas, que gerou problemas de limite de taxa (rate limit) no registro de imagens, atrasando a criação de containers ([00:20:47](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.enech4qf2bl3)). A equipe planeja mover o staging para o modo automático para aumentar os limites de pull e já configurou o Carpinter para aguardar mais tempo antes de consolidar nós ([00:23:57](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.r3vrtzvy1u2w)).
  - **Atualizações de serviços e NAT Gateway**: Julia Franco Grimaldi menciona migrações de RDS de IO1 para GP3 com economia de 5 mil mensais, além da redução nos custos de suporte estendido do Postgres. Sobre o Elastic Compute Cloud, os custos do NAT Gateway aumentaram devido ao processamento de dados, e a equipe planeja mitigar isso trocando para um ponto de extremidade de VPC, o que eliminará o custo de tráfego. O S3 teve um pico de custo em julho devido a alterações de camadas de armazenamento, mas o valor estabilizou em agosto ([00:26:50](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.xdizqgh7fyb)) ([00:29:58](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.l2f41gj3phpq)).
  - **Ações concluídas**: Marina Vital relata a finalização de atualizações de caches do Redis em staging, alertando que as solicitações de pull (PRs) precisam ser fundidas (merged) para evitar desvios entre o estado da AWS e os manifestos ([00:29:58](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.l2f41gj3phpq)). Adicionalmente, a equipe forçou a utilização de 100% de instâncias spot em staging no final de agosto, cujas economias serão calculadas futuramente ([00:31:33](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.gobjm19fdfo5)).
  - **Ações pendentes e em andamento**: Julia Franco Grimaldi observa que a redução de 5 mil no EMAR da Credit Experience precisa de investigação, pois não foi mapeada na planilha ([00:32:49](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.t9jm05t907m)). Ludmila Chagas confirma que resta apenas uma instância na conta Creditas Prod para sair do suporte estendido de RDS, com previsão de conclusão até a próxima semana. As atualizações dos caches do Redis continuam em setembro, restando aproximadamente seis caches para finalizar ([00:34:13](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.kwvx09ahhw39)).
  - **Meta de redução de custos**: Marina Vital destaca que a equipe superou a meta de redução ([00:35:31](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.7cqozsg7xi9g)). A expectativa era reduzir 55,8 mil, mas foram alcançados 70 mil mensais em economias por meio de diversas ações executadas ao longo do ano. Esse valor equivale a 125% da meta definida. Marina Vital esclarece que esse número representa o total de custos evitados ou reduzidos, sendo um resultado significativo mesmo que a diferença bruta na fatura mensal não totalize exatamente esse montante devido a novos serviços e infraestruturas ([00:36:49](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.dk8nu987nxkj)).
  - **Encerramento e Cloud Hardware Security Module**: Julia Franco Grimaldi e Vinicius Rodrigues discutem o aumento de 5% nos custos da Infosec, que é justificado pelo uso mais recorrente do Cloud Hardware Security Module para armazenamento de certificados e chaves. A equipe concorda em monitorar esse custo nos próximos meses ([00:38:38](https://docs.google.com/document/d/1N89wkkA9_lK11w7mpUDnzmmidTYgA5sIkIAQtNtPDII/edit?ouid=108913238464406425154#heading=h.ko3r5gtvoo3l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-Z69La91viERv-TRrtiCDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 9, 2026

## **Comitê FinOps - Sync - Transcrição**

### **00:00:23**

  

**Joseph Lopes:** E aí?

**Rafael Leonardo:** Opa,

**Hudson Douglas Pereira:** Bom dia.

**Rafael Leonardo:** boa tarde.

**Hudson Douglas Pereira:** Bom dia. Eh,

**Rafael Leonardo:** Bom dia.

**Hudson Douglas Pereira:** é o de observabilidade aqui.

**Rafael Leonardo:** Tá quase, né?

**Hudson Douglas Pereira:** Aí, ó. Mais dois, mais um, né? Porque o Jeff tá de

**Giovanna Almeida Sousa:** Bom dia, galera.

**Hudson Douglas Pereira:** bom dia.

**Joseph Lopes:** Bom dia, Ja.

**Antonio Gean Rodrigues De Sousa:** E aí, galerinha?

**Hudson Douglas Pereira:** Nossa. Preciso comprar uma cortina. Tá dando muito reflexo aqui no monitor, velho. f\*\*\*.

**Alexis Cvirkun Urbanskyy:** Bom dia,

**Hudson Douglas Pereira:** Bom dia, M.

**Joseph Lopes:** Bom dia, Ja.

**Rafael Leonardo:** Eh, pô,

**Hudson Douglas Pereira:** Eu tinha mandado mensagem paraa Mari também da

**Rafael Leonardo:** será que a Júlia ou a Mari vão entrar?

**Hudson Douglas Pereira:** Eu vi vocês entrando aqui da entrei.

**Antonio Gean Rodrigues De Sousa:** Questionamento Mito.

**Vinicius Rodrigues:** Bom dia, gente. Acho que eu entrei na Del Foundation aqui, hein?

**Rafael Leonardo:** Parece, né? Bom dia,

**Marina Vital:** E aí, gente, bom dia.

**Antonio Gean Rodrigues De Sousa:** Bom dia,

**Rafael Leonardo:** Opa. E aí,

**Vinicius Rodrigues:** B.

  
  

### **00:03:03**

  

**Rafael Leonardo:** Mari?

**Hudson Douglas Pereira:** Eu

**Vinicius Rodrigues:** Yeah.

**Marina Vital:** Tudo certo?

**Rafael Leonardo:** Bom demais você,

**Marina Vital:** Bem também.

**Julia Franco Grimaldi:** Bom dia, gente.

**Rafael Leonardo:** pô. Quem vai abrir o B daily?

**Marina Vital:** Que isso? Tem foundation aqui, ó. Daily ô.

**Rafael Leonardo:** Não tem o Vini e o e o Renato, pô. E o Douglas também,

**Marina Vital:** Deixa eu dar uma roubal no car aí sim.

**Rafael Leonardo:** o FinOps e para uma galera aqui na miúda.

**Marina Vital:** Deixa eu dar um arro ali.

**Hudson Douglas Pereira:** já ia dar boas-vindas pro pessoal novo aí do time.

**Marina Vital:** Estou no canal certo. Beleza. Deixa eu compartilhar pra gente começar.

**Rafael Leonardo:** Ó, arrumando treta com outros manager aí.

**Marina Vital:** Opa, eu dando spoiler da apresentação. Ter, vamos começar já 6 minutos. Julinha contigo.

**Julia Franco Grimaldi:** Bora. Bom dia, pessoal. Eh, começando mais uma sing aqui. Já peço desculpa porque eu tô meio fã, então se alguém tiver raiva aí, peço desculpas. Pode passar, Mari. Eh, seguindo com a nossa agenda, a gente passa pelas orientações gerais.

  
  

### **00:04:31**

  

**Julia Franco Grimaldi:** o faturamento de agosto versus julho, né, que agora a gente tá fazendo assim que mensal em vez de quinzenal, eh, as ações finalizadas versus em andamento, o progresso de redução e ali um espaço no final para trazer casos, discussões, espaço aberto aí para vocês. é de orientações gerais. A gente tem um canal no Slack. É lá que que a gente passa todas as notícias, o que que a gente precisa de vocês. Agora que a nossa assim que é mensal, é mais importante ainda a gente ter esse canal de comunicação, caso a gente tenha nesse meio tempo eh algum algum comunicado ou alguma ação ali para fazer. Eh, temos uma label no gira que é action item, porque a gente também tem um dashboard lá e a gente consegue acompanhar tarefas que estão sendo realizadas eh de redução de custo. Então, se vocês estiverem fazendo alguma tarefa de redução, por favor, coloquem a label pra gente conseguir visualizar lá. Eh, tudo que a gente traz aqui de ações finalizadas em andamento, a nossa fonte da verdade é uma planilha que chama ações Finops 2026. Eh, é lá que a gente traz todos os a visibilidade, né, de tudo que aconteceu. Eu vou deixar ela aqui nos comentários.

  
  

### **00:05:56**

  

**Julia Franco Grimaldi:** Então, por favor, se foi feito alguma coisa, Coloquem lá também. Eh, tudo que a gente traz de informação foi retirado do do datadog CCM. Eh, então vocês também têm essa visão lá, se vocês quiserem, se tiverem alguma dúvida sobre a ferramenta também, a gente tá à disposição para ajudar. E a expectativa aqui é participação e colaboração. Boa. Passando pela fatura do mês de agosto, a gente fechou o mês com 551.000. Eh, teve uma evolução ali comparado ao mês de julho de -6K. Então, em julho a gente fechou com 570 557. Eh, uma variação percentual aí de 1% mais ou menos. a gente eh caiu bastante ali no mês de de julho, porque a gente teve bastante ações e a gente ainda tá vendo eh a régua ali cair um pouco mais conforme os meses vão passando e a gente vai passar no final ali a nossa nossa meta. A gente evoluiu bastante. Pode passar, Mari. Eh, passando de contas, eh, fintec a gente fechou o mês de agosto com 498K. eh, e em SCD 54K.

  
  

### **00:07:19**

  

**Julia Franco Grimaldi:** Os dois tiveram uma redução comparado ao mês de julho, eh, em SCD mais e daí fechou ali o mês, eh, com um total de 551.000. Eh, falando de contas, bem que fácil teve uma queda um um pouco pequena ali de 91%. Eh, acho que o menor ali é SCD datap. A gente vai passar por mais detalhes depois, eh, quando a gente falar de custo de serviço e de tribes. Eh, mas no geral a gente teve uma queda bem legal aí nas duas organizations. Pode passar, Mari.

**Marina Vital:** Bom, eh, falando de CPO Tribe, né, que interessa aqui bastante pra gente conseguir enxergar aqueles números que a gente tá vendo ali na frente. Ah, aqui na esquerda a gente tem as top 10 tribes. Eh, se tiver alguém aqui de outra tribe que não tá se sentindo representado e quiser perguntar ou falar:"Pô, quero ver o custo da minha tribe". A gente pode abrir lá no CCM também para dar uma olhada no final, não tem problema. Eh, mas aqui é os top 10 maiores custos pro Tribe. Então, na esquerda a gente tem ali na frente insury com uma eh o valor para agosto 55K, a redução de 0.74, bem menor do que a gente tinha visto o mês anterior.

  
  

### **00:08:40**

  

**Marina Vital:** Mês anterior a gente tinha feito uma ação ali na nas contas eh da Minuto, né, que basicamente é a o que representa aqui o curso de insurance. fazendo a inclusão de um um VPCN de point do S3. a gente reduziu bastante, eu acho. Eh, tinha caído 12k. Eh, e aí a gente tem seguido o Infosc. Tem alguém de Infosc para cá hoje? Não. Paulo isso.

**Vinicius Rodrigues:** Tem eu,

**Marina Vital:** Opa,

**Vinicius Rodrigues:** Vinícius.

**Marina Vital:** Even. Eh, boa. E a Infosc aqui a gente fechou com 13K. Eh, um ali tá verde, tá, gente? Mas foi aumento. Eh, tipo C 5% a mais. A gente pode dar uma olhada depois também, Vini, eh,

**Vinicius Rodrigues:** Tá bom.

**Marina Vital:** para ver o que que aconteceu. H, a gente tem Home equity, fechou em 9.2K, teve uma redução ali de 34%. Esse caso aqui de home equity teve uma mudança eh na questão de storage ali de RDS. Foi uma ação aplicada aqui por Foundation, acho que não lembro se foi em conjunto também junto com a Trib ali de Home Equity, mas teve essa mudança eh ali paraa GP3 do Sorge e a gente teve um custo, Julia, é isso mesmo, de Rom, né?

  
  

### **00:09:58**

  

**Marina Vital:** Foi a questão da do RDS.

**Julia Franco Grimaldi:** Foi, Maria.

**Marina Vital:** Boa. E aí foi quase eh o save em total ali de 4.6K por mês, tá? Só com essa mudança aí da do tipo de storage para GP3, por isso que a gente v ali menos 34%. Eh, benéfes - 13%, acho que teve algumas ações ali de delite de instância. Eh, Felipe, Filipell é de Benefits ainda? Não sei se ele mandou de stribe, ele tá aqui não. Boa.

**Renato Filippelli:** Não.

**Marina Vital:** Fechando. Na boa. Eh, a gente tem que descobrir depois quem que tá representando benéfites. Mas eh, a gente teve uma redução de 13% também, fechando em 6.8K. Eh, communication também -13 e fechando em 6.7. Acho que Comunication teve algumas ações ali. A gente teve eh sei se tem alguém de DBRE, mas não sei se para Prod a gente fez mudança também em questão de eh suporte estendido, mas a gente pode conferir o número depois se alguém tiver interesse pra gente ver que que são esses 13%. CRDS mesmo, BSP 5% a a mais ali comparativo com Júlio, fechando em 6.5K.

  
  

### **00:11:19**

  

**Marina Vital:** E aí a gente tem Credit Strateg e 4K, Credit Experiency fechando em 3.5K e ali também uma redução de 34%. Aqui foi referente a IAMAR IS2, então a gente teve algum processamento em julho que não aconteceu em agosto. Então por isso que a gente vê eh esse número de 34% a a menos. e Tribops fechando com 3.5 e ali também é tá verdinho, mas é vermelho, subiu um ponto percentual. E a gente tem Financial Risk com com 12% eh a mais fechando em 3.3. Confesso que eu olhei financial risk, mas eu não lembro. Você lembra, Julian? A gente comentou por último esse caso. Eh, ah, boa. Esse aqui é interessante. Esse daqui do Financial Risk. Sei se tem alguém aqui da Tribe. Mas eh esse esses 12% aí de aumento é referente a backup. Eh, e a gente começa a pagar pro backup, né, pro snapshot, quando o tamanho e eh desse desse backup, ele passa do tamanho do disco, né, do banco. E aí a gente já tá vendo ali desde junho, acho que até um pouco antes, a gente pagando por backup e isso tá crescendo. Aí precisa verificar as alternativas de repente, ver como que tá essa rotina de snapshot, se tá muito frequente, é ver o tamanho do disco, mas é um valor que tá em crescente ali, pelo que eu tô vendo aqui, desde julho, junho, julho, para agosto, agora deu um salto também.

  
  

### **00:12:59**

  

**Marina Vital:** Eh, depois a gente põe lá no canal, tá? Se não tiver ninguém aqui da Tribe também pode eh trocar ideia com acho que com o DBRE para ver quais são as alternativas aqui para não escalar muito esse custo. H beleza? E ali na direita a gente tem separado os custos eh mais relacionados à infraestrutura, né? Foundation e Data Engineering. Eh, o que tem que eh ali alocado para data engineering, a gente fechou o mês com 295K menos 1.81 e Foundation 67K com mais 4.8 também ali. Eh, somando as duas tribes aí a gente teve 362.000, tá? A gente tem ali, eh, como eu falei, a gente tá mostrando as top 10 tribes. Tem outras que não tão ali representadas, mas elas somando dá mais ou menos uns 12k por mês ali de custo, eh, em AWS, tá? Seguindo aqui, só entrando um pouco no detalhe, a gente falou ali de data engineering, então a gente tem o headshift eh que fechou eh headshift alocado para data, tá? porque eu sei que tavam rodando serviles e aí tinha outras coisas que não estavam mais eh alocadas para deita. Então fechou 135.000.

  
  

### **00:14:22**

  

**Marina Vital:** Eh, concorrência scaling ali teve novamente mais uma queda eh de 2.6K nesse mês de agosto. Em contrapartida, a gente teve ali um aumento em data scan, então eh um aumento aí de 2.8K S3, eh, um pouco de redução ali, mas essa redução, na verdade, foi só porque o número foi inflado em julho por conta de uma anomalia, né? teve alguns objetos ali fazendo transição para para Gletasher Archive, a gente corrigiu e aí quando a gente faz o comparativo parece que a gente fez alguma redução, mas foi só por conta desse pico que teve ali, foi na conta de SD data Prod, se eu não me engano, em um bucket lá, tá? Então, eh, essa redução que a gente vê é mais por conta disso, não outras ações, pelo menos não outras ações que a gente tem mapeado, tá? Eh, RDS também fechou em 35K. Eh, e aí a gente tem as principais drives ali, eh, redução de suporte estendido, a ação que tá feita, tá sendo feita ali junto com os times e as e as minhas de DBRE. E também teve algumas instâncias desligadas do LAN Flow, eh, várias estâncias. E aí somando ali a gente teve eh aproximadamente desse custo redução parcial de agosto 570, assim como o suporte estendido, tá?

  
  

### **00:15:50**

  

**Marina Vital:** ali é tudo eh parcial porque foram ações que foram feitas ali na metade de agosto para cá. Mes que vem a gente deve ver eh um save completo ali maior em cima desses desses casos. E foundation aqui também esse a gente tem os top três aqui, né, serviços eh ou quatro. A gente tem ali S2 EKS, S3 e Cloud Watch. para2 EKS, a gente teve algumas eh instâncias ali variando o custo, tá? Eh, dentro, principalmente ali da parte de staging, a gente eh teve uma estância maior rodando por um período em stagem, acabou puxando um pouco o número ali para cima de C2 EKS. Eh, era uma estância que tava rodando em ODEM, mas a gente fez uma ação agora pro final de agosto e a gente virou stagem para 100% spot. Eh, na próxima Sim a gente traz os números, como foi, é bem recente, a gente ainda não tem ali quanto que a gente reduziu de custos. a gente tem outros ajustes sendo feitos ali também pra gente conseguir eh ver esse ganho. Eh, S3 também ã a gente tem um aumento não eh muito grande, né? ali a gente tá quase não chega a 1.000 eh esse mês, mas é um ponto de observação. A gente tem a o bucket de logs, eh, onde a gente arquiva ali os os logs do data Dog e ele tá aumentando ali também de tempo de armazenamento na classe de standard, né?

  
  

### **00:17:33**

  

**Marina Vital:** Aí a gente acaba passando por isso. a gente já tem um ticket mapeado para voltar a olhar para esse bucket, olhar para life cycle, eh ver o que a gente faz, porque a gente tem um volume de grande de logs pequenos, de tamanho pequeno, e aí se a gente for transferir isso para outra classe de armazenamento, acaba que, tipo, não vale a pena porque a gente paga muito mais pela transição. Então. eh em um período, né, curto do que manter mais tempo ali na em standard, mas a gente já tem uma tarefa para olhar para isso, entender ali que faz sentido o melhor cenário, se é continuar armazenando eh esses logs pequenos ou a gente tentar fazer isso eh de forma eh gradual. Felipe mandou uma dúvida. A mudança de creditas para spot pode ocasionar delay no deploy das existentes. Jariam falso negativo no workflow. Ã, a princípio não. Felipele, você tem algum caso específico que você notou eh lentidão, mas a questão de mudança para spot em si não causaria nenhum tipo de de problema. Eh, mesmo porque assim, a gente tem um pstâncias rodando, então se tivesse algum tipo de interrupção e você tivesse eh algumas réplicas rodando, você não ia ter eh o impacto ali, porque teria outras eh réplicas rodando em outros nós, né?

  
  

### **00:19:13**

  

**Marina Vital:** E aquele que foi tomado, por exemplo, se fosse por interrupção, motivo de esporte, você não seria afetado. Pode falar, Rafa.

**Rafael Leonardo:** Boa. Eh, putz, acho que tem eh tem dois pontos que a gente eh precisa tratar de forma separada aqui. Eh, daí o primeiro deles, Renato, é sobre é sobre disponibilidade de comput. Eh, putz, essencialmente eh para pro nível de de eh paraa quantidade de combinações que a gente tem diferentes entre ass, tipos de instância e tamanho de instâncias, a gente tem um pool de instâncias sport muito variado. Eh, consequentemente a gente tem pouca interrupção e consequentemente a gente tem um time to create, esqueci qual que é o nome que a a o nome do indicador que a WS usa para medir isso, mas essencialmente a gente fica pouco tempo esperando a WS criar um nó e a gente tem pouca interrupção de nós. É, inclusive a gente tem 10 vezes mais interrupção, porque o carpinter para nós que são standard para fazer o que ele chama de reconciliação. Então, putz, eu tô eh eu tô com dois nós a 30, 40% de uso. Eh, dá para consolidar em um nó só e deixar ele a 80% de uso ainda vai est saudável.

  
  

### **00:20:47**

  

**Rafael Leonardo:** a gente tem muito mais interrupção desse tipo do que interrupção por eh perder uma instância esporte ou eh a gente não notou ainda um delay em subir Не. Spot. Então, acho que assim, do ponto de vista de provisionamento de computat pelo aumento da adução de spot. O que a gente tem, e aí isso com certeza vale a pena investigar. Isso. Eh, possivelmente a causa dos chamados que você abriu. Eh, é uma outra mudança que acabou acontecendo concorrente concorrentemente com a mudança de spot, eh, que foi o fato de que a gente aumentou a densidade de podes por nó no nosso ambiente. Então, antes a gente tinha instâncias de um tamanho X e agora a gente tem uma instância, agora a gente prefere usar instâncias de tamanhos 2x porque essencialmente eh para para as aplicações deveria fazer pouca diferença. Para WS do ponto de vista de billing, não faz diferença nenhuma. Tipo, eles cobram 2x na instância também. Eh, mas pra gente fez muita diferença por conta do data doog. É porque o datadog cobra por instância rodando, independente do tamanho dela. E aí, putz, pra gente aumentar a densidade de pódios por nó conseguir controlar custos dentro da plataforma. Eu não lembro se a gente comunicou, mas a gente fez isso recentemente.

  
  

### **00:22:15**

  

**Rafael Leonardo:** Eh, deve ter umas três semanas, Julinha, boa. Eh, então tem mais ou menos umas três semanas que a gente fez essa mudança, Renato, que coincide com a com as comunicações que rolaram um pouquinho antes sobre o aumento do uso de spot. E aí essa mudança de densidade sim pode causar efeitos colaterais mais claros pros deployments. Então, eh, putz, eu acabei de subir um nó, por exemplo, eu posso ter um, e a gente tem observado um comportamento de tempo maior para fazer eh setup dos demon sets que são tipo provisionador de rede, eh o pódio de observabilidade que roda dentro do esquadó e tal, e até algo que putz, o Marcelinho ajudou a gente trouble shooting cudos pro Marcelinho se ele tiver aqui. é que foi um que é um problema intermitente que a gente tá e ainda resolvendo sobre psos de imagem, porque putz, os nossos nós ficaram eh grandes o suficiente para começar a tomar rate limite no iniciar. E aí esse limite no esse problema de rate limite iniciar tem causado problemas de erro eh exponential look backof por na etapa de creating container porque eh eh eh a gente não consegue dar pool da imagem no ser e aí se a gente não dar pool container não inicializa e aí isso tem atrasado o deplings, mas não a mudança de spot. Eh, e eu tomei tempo demais da C para falar porque não era spot que tava eh, pelo menos não nesse caso, causando os chamados que você trouxe.

  
  

### **00:23:57**

  

**Rafael Leonardo:** Yeah.

**Marina Vital:** Esse show ficou bem explicado. Você quer com fazer alguma réplica? Ô Felipell ou de boas?

**Renato Filippelli:** Não, desculpa causar também,

**Marina Vital:** Não trocou.

**Renato Filippelli:** mas talvez talvez um paliativo, um workflow de staging aumentar o o tempo de de vida do do deploy, né, por essa configuração, porque em alguns momentos o workflow falha porque ele tem um deadline, sei lá, de de x tempo em por conta desse cenário, deixar ele fazer mais pelo menos em stagion uma possibilidade aqui.

**Rafael Leonardo:** Pô, total. Eh, putz, acho que eh primári vale a gente a próxima, eu devo tá travando horrores. Eh, na próxima dele acho vale a gente falar expectativa de correção desse

**Marina Vital:** Так.

**Rafael Leonardo:** bug e tal. Eh, acho que putz, se a gente ainda for eh, se a gente ainda tiver muitas muitas etapas até a correção chegar a stagem, talvez vale a pensar num paliativo, como o Renato sugeriu, porque put, daí é bem mala mesmo. Acho que o timeout é de 15 minutos. É do comando Citas Deploy.

**Marina Vital:** Não, boa. É, a gente inclusive tá eh com com a mudança que a gente pretende fazer pro automoldem staging, esses limites de pull por segundo eles aumentam, né?

  
  

### **00:25:27**

  

**Marina Vital:** Hoje a gente tem ali por default eh, eu acho que são cinco por segundo, cinco puls por segundo. E aí com auto modold ele vai mudar para 25, então e o burst de 10 para 100. Então vai acabar resolvendo assim, tipo, por isso só, mas a gente tá olhando também, já fez algumas eh ações ali para eh de configuração do Carpinger para ele esperar mais antes de consolidar o nó. E aí, por consequência aí, se ele não derrubar um nó muito cedo, a gente vai ter menos puls. Então isso já tá eh implementado e aí a gente tá acompanhando, né, foi semana passada, mas tem a questão do automí está esperando ansiosamente para ajudar a gente também com esse ponto. Beleza? Eh, acho que de tribes é isso. Eh, se alguém ficou com uma dúvida, eh, novamente a gente pode trocar a ideia ali no final, abrir o curso de outra tribe que não foi mencionada ou entrar em algum detalhe. Mas passando aqui para para serviços. Eh, a Julinha agora, na verdade, vai lá, Julinha. M.

**Julia Franco Grimaldi:** Bom, eh, então, passando por serviços, a gente sempre traz os os três ali que ou tiveram eh maior aumento ou ou redução. Então, falando de RDS, a gente já trouxe antes, né?

  
  

### **00:26:50**

  

**Julia Franco Grimaldi:** teve a migração ali do IO1 para GP3 ali em conjunto com DBRE, foi uma eh uma recomendação que a Level 4 trouxe eh e as meninas de DBR ajudaram a gente, eh foi do banco Journey V2 DB Prod. Eh, então a gente saiu ali de um tipo de torge para outro e trouxe um saving de quase 5K por mês. Além disso, também com as meninas de DBRE, teve ali o extender de suporte caindo do Postgers. Então elas estão atuando, atuaram em staging, agora tão em prod. Eh, a gente somou ali mais ou menos 3K ali de custo de extended suporte do Postgers. Eh, e é isso. E de C2 a gente teve eh um aumento ali de tráfego processado pelo NAT, que ele tem um custo ali de data processing. Eh, isso já é mapeado pela gente. É, já já foi criada uma tesque no board ali para que a gente pudesse atuar nisso para trocar de NAT gateway para um VPC point que a gente não não paga mais. Então, a gente vai ver esse custo caindo aí nos próximos meses. Eh, e de S3 a gente teve em julho ali uma um meio que um incidente, não um incidente, mas eh um custo muito alto subindo ali no buquete de do datalake, se eu não me engano, em SCD, eh que a gente teve um custo muito grande de troca ali pro para tiar mais frios.

  
  

### **00:28:41**

  

**Julia Franco Grimaldi:** Eh, tinham alguns alguns eh objetos que estavam presos ali pelo tamanho e quando a gente mudou essa esse baseline aí de tamanho, todos migraram de uma vez e trouxe um custo muito alto. E daí em agosto, como isso foi feito no final de julho, a correção foi feita no final de julho, em agosto a gente viu uma queda por conta disso. É, mas essa queda ali meio que foi mascarada pelo um bucket na Bank Fácil, que é o Prod trust de Minuto, eh, que teve mais ou menos ali 30% de aumento em storge. É, mas parece que foi algo pontual é durante ali dia 31/07 até dia 25/08 e já foi estabilizado, mas não sei se tem alguém aqui que conheça esse bucket e que queira comentar algo sobre. Senão acho que a gente pode seguir.

**Marina Vital:** Boa. E só um comentário, Julinha, ali do Nat Gateway também é um reflexo do que a gente tava comentando ali da em cima da pergunta do Filippelli.

**Julia Franco Grimaldi:** Uhum.

**Marina Vital:** Eh, a gente tá fazendo mais pulls, né? Então, tipo, mais pulls porque a gente tem mais podes rodando dentro de cada nó. Quando o nó é finalizado, ele vai subir, ele faz mais pull.

  
  

### **00:29:58**

  

**Marina Vital:** Então, a gente viu esse esse custo de Natgate subindo também por conta disso, né? E aí com a adição desse end point do S3, a gente deixa de pagar por esse tráfego aí passando direto pela rede da WS. Então é algo que já tá priorizado pra gente eh já fazer essa semana. Boa ações finalizadas.

**Julia Franco Grimaldi:** quer seguir?

**Marina Vital:** Eu pode ser boa.

**Julia Franco Grimaldi:** Pode falar.

**Marina Vital:** Bom, aqui a gente destacou duas ações, tá? Eh, eu acho que teve mais, inclusive, eh, direto a gente tá vendo coisas assim, pelo menos aqui o que a gente tem em Foundation DBRE. Eh, mas assim, principais que a gente tem ali, que a gente conseguiu também eh eh finalizar de fato em agosto, a gente teve o upgrade dos dos cashes do Redis, tava um suporte estendido, então em staging a gente conseguiu eh finalizar. Eh, teve alguns cashes ali que foram excluídos eh e outros foram atualizados. A gente abriu PR, eu acredito que ainda tem PR lá para mergear. Então, eh, dê uma olhada no comunicado que a gente postou lá dentro do canal de do Tech DevOps e de Product Technology. Lá tem a lista das PRs, eh, dos cashs, a gente já atualizou, mas se as PRs não foram mergeadas, eh, se vocês precisarem fazer alguma atualização no futuro e simplesmente só fechar a PR, aí vai ter um drift ali, eh, entre o estado que tá na WS da versão contra o seu manifesto.

  
  

### **00:31:33**

  

**Marina Vital:** Então, eh, não vai conseguir fazer downgrade, mas vai ficar aparecendo essa diferença ali se precisar fazer alguma mudança. Então, eh, eu cheguei a entrar em contato com algumas pessoas pedindo revisão. Eh, alguns a gente não conseguiu mergear porque tinha alguma questão com a pipeline. Então, eh, fica só um recado aí para dar uma olhada nessas perss. A gente vai falar no próximo slide da, da continuação em Prod, também tem PRS em aberto, então fica a mesma informação. E aqui a gente já mencionado, né, a gente virou stagem ali para 100% spot. A gente estava rodando ali mais ou menos com 50 e fazia mais sentido a gente aplicar essa mudança. Na verdade já era para est rodando assim. Eh, mas aí a gente fez um enforce ali, eh, para mudar essas instâncias, para rodar em 100% spot. E a gente ainda não tem a estimativa, porque isso foi finalizado agora eh em no final de agosto, tá? Lá pro dia 21, 22 de agosto, mas a gente traz mais para frente eh quanto que foi o saven aí. Pode falar, Julinha.

**Julia Franco Grimaldi:** Boa. E acho que não tem ninguém aqui, né, de credit experience.

  
  

### **00:32:49**

  

**Julia Franco Grimaldi:** Teve aquela ação no EMAR que trouxe acho que 5.000 de de redução, mas a gente não conseguiu mapear nada. Não tem nada na planilha, nem no gira. Yeah. Então, se não tiver ninguém aqui, aí depois a gente pode mandar lá no canal para ver que que que foi feito.

**Marina Vital:** O Adriano Goncalves Da Silva de data tá aqui. Eu não sei se ele tá entrou aqui hoje, mas não vou.

**Julia Franco Grimaldi:** Acho que não.

**Marina Vital:** É, normalmente ele sabe ali que que rodou de eu acredito que não tenha sido uma nenhuma ação, mas talvez só o processamento mesmo que eh que ocorre ali de forma esporádica, né? Então, fizeram em julho, mas em agosto não rodou. E aí, eh, se eu não me engano, já vi esse número de crédito Experce subindo bastante e depois caindo também por conta disso.

**Julia Franco Grimaldi:** Boa. Boas.

**Marina Vital:** Mas um bom ponto. Eh, bom, aí é que a gente tem eh deixou o save imparcial, né, a questão do upgrade do Redis ali de agosto 510. Os próximos meses aí a gente vê 770 eh para esses eh cashes que estavam em suporte estendido. Ã a gente em ações em andamento, a gente continua com a questão também do suporte estendido do RDS com o pessoal de DBRE.

  
  

### **00:34:13**

  

**Marina Vital:** a gente tá continuando ali, fez eh algum algumas atualizações no mês de agosto. Eh, e mas ainda tem trabalho em andamento, tá? Por isso que a gente não trouxe aqui quanto que vai dar em mensal, anual. Pode ser que algumas instâncias ali sejam identificadas que podem eh ser excluídas. Eh, então aumenta um pouquinho também o valor. Então, a gente traz isso depois que a gente conseguir virar 100%. Eh, alguém de DBRE quer comentar como que tá o andamento, expectativa eh de finalizar, sei lá, alguma, algum bloque Ok.

**Ludmila Chagas:** Posso comentar aqui? Bom dia, gente. Tô sem câmera que eu tô pelo 3G. Eh, a gente tem só mais uma instância na conta Creditas Prodar, para sair do suporte estendido. E acredito que entre essa e a próxima semana a gente já finaliza aí as da conta Creditas Prod. M.

**Marina Vital:** Show. Beleza, Lu. E upgrade Cash a gente começou no agora em setembro. Eh, a gente fez ali um upgrade no dia dois, foi quarta passada. Eh, teve alguns problemas ali com parte de APWS e tal. A gente vai retomar isso hoje.

  
  

### **00:35:31**

  

**Marina Vital:** Então, eh, a gente deve finalizar esse upgrade também hoje. Tem acho umas seis, uns seis cashs ali pra gente finalizar. Eh, então tá bem no final também aqui pra gente conseguir tirar. E se eu não me engano, acho que esses eram os dois últimos serviços que a gente tava com suporte estendido, né? A gente ficou um tempo com EKS e a gente eh conseguia fazer os upgrades. Aí faltava o RDS e o Lest Cash. Eh, não tem previsão de nenhum, pelo menos não pros próximos meses, né? Só o IKS ali no final do ano. Eh, e redis também a gente tem para fevereiro, então porque é a versão seis que começa a entrar em suporte estendido, mas a gente já tem isso no radar pra gente quando for ali para novembro, dezembro a gente já começar o movimento de de atualização desses cashs também. Tá bom? Beleza. E a gente sempre traz aqui a meta de redução, né? a gente comunicou no último, na última SIC, eh, que a gente atingiu a meta, a gente tinha um valor ali expectativa de reduzir 55.8 K eh de faturamento mensal. Eh, a gente bateu esse mês, a gente tinha batido o mês passado acho que 63.000 e agora a gente fez mais algumas ações.

  
  

### **00:36:49**

  

**Marina Vital:** Então, eh, chegamos ali a 70k. Eh, e só só para reforçar que não é esse 70k que a gente tá vendo não é variação de mês, tá? São ações mesmo que foram eh identificadas, seja de redução, upgrade, tudo que a gente tem feito aqui nesses últimos meses, desde o começo do ano. Então, eh isso equivale a 125% da meta ali que a gente tinha, né, de 55k. E e é importante, a gente falou ali que a gente tá que nosso faturamento desse mês foi 551, né? E eh o número que a gente vê de 70k aqui, ele seria a soma desses 551 mais 70 se a gente não tivesse feito nada. Então, por mais que a gente não vê o número direto na fatura de 70k menos 70k, o que a gente via há alguns meses atrás, né? ali quando a gente fez a definição da meta, mas seria um custo muito acima do que a gente eh a a gente teria se a gente não tivesse feito nada. Então, eh pensar que a gente chegou até setembro agora, né? E a gente tá fechou em 551 e a média dos últimos 3 meses do ano de de 25 ali a gente tava aqui em 558. Tipo, olhando para número de fatura, a gente diminuiu 7K, mas o total ali de coisas que a genteou tirou foi 70. Então isso com todas, né, parte de modernização, eh tudo que a gente tem feito novo ali também, tanto em parte de infra ou serviços rodando, a gente ainda conseguiu tirar esse 70k e tá um pouco ainda abaixo do que a gente tava vendo ano

  
  

### **00:38:38**

  

**Marina Vital:** passado. Então é um resultado bem bem importante. A gente vai continuar trazendo também ali pra gente ver esse número subindo até eh ali ao final de dezembro pra gente fazer um recap ali e passar eh por todas essas ações que foram executadas. Mas esse é o número atualizado que a gente tem até o momento de 70k por mês.

**Julia Franco Grimaldi:** Show. Então, finalizando, se seu time também tiver realizando alguma ação, por favor, compartilha com a gente pra gente trazer aqui eh e também dar visibilidade, né, pro trabalho do time. Eh, coloque na planilha de ações que eu mandei aqui um pouco mais cedo. Eh, e coloque a label de final section também nos cards pra gente poder ter essa visual, opa, visualização não gira. Eh, e é isso. Se alguém quiser eh ver alguma coisa no CSM, discutir sobre alguma coisa, a gente tem esse espaço aberto aqui. Só um ponto, Mari, eh, daquela parte que a gente tinha visto de tribes que acho que Infossec tinha, acho que era o Vinícius, né, que tava aqui, não, ele tá aqui ainda. É, é essa, esse aumento de 5% eu chequei aqui agora é do cloud HSM, acho que é um serviço novo que vocês estão usando,

**Marina Vital:** M.

**Julia Franco Grimaldi:** né? Então, talvez a gente tenha veja um aumento aí nesses meses.

**Vinicius Rodrigues:** É sim, a gente tá usando eh de maneira mais recorrente agora, né, para armazenamento de chaves de de certificado e tudo mais, né, tentando padronizar esse eh esse esse método agora, né? Então,

**Marina Vital:** Okay.

**Vinicius Rodrigues:** pode ser sim que ocorram mais casos de colocar ali no cló GM esse aumento eh faça sentido.

**Julia Franco Grimaldi:** Boa, boa. A gente vai acompanhando.

**Vinicius Rodrigues:** Tá bom? M.

**Marina Vital:** Pô, gente, eu acho que é isso. Se ninguém tiver nenhuma dúvida, não quiser trazer nenhum comentário, a gente termina aqui. Sì.

  
  

### **A transcrição foi encerrada após 00:41:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
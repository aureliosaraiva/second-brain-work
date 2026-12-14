# ð Observações  

 2 de abr. de 2026

## Biweekly - \[Change Management\]

Convidados [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Cadu Shintani](mailto:carlos.shintani@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Michele Santos Takagaki](mailto:michele.takagaki@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Fabricia Doria~~](mailto:fabricia.doria@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Biweekly - \[Change Management\]](https://www.google.com/calendar/event?eid=NjZmYmYwc2Q2c2kwOXM2aXE1dGw4cTdwOGVfMjAyNjA0MDJUMjAzMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.ca6dbsiev84r) 

  

### Resumo

Reunião de alinhamento com foco em SCD e BACEN discutiu lacunas no fluxo atual de engenharia e propôs soluções de aculturamento e aprovação.  
  
**Visão Estratégica SCD BACEN**  
Foi enfatizada a maior atenção da empresa em relação à SCD e aos relatórios do BACEN, identificando uma oportunidade para ações de aculturamento interno. A SCD exige que o Banco Central entenda o funcionamento das operações, e há vários pontos de atenção no processo atual.  
  
**Lacuna no Processo Atual**  
O fluxo As-Is revelou uma falha onde tasks de engenharia estão sendo criadas sem informações completas, concentrando dados de auditoria apenas no GitHub. Essa lacuna é vista como cultural, impactando a capacidade da Creditas de fornecer evidências em auditorias externas ou para o Banco Central.  
  
**Mitigação e Aprovação PRD**  
A proposta To-Be sugere o aculturamento para que desenvolvedores documentem planos de implementação antes dos PRs e a elevação dos níveis de aprovação no GitHub. A decisão foi de usar o conceito de maintainer para amarrar a aprovação do PR ao owner do repositório, garantindo validação técnica da aplicabilidade.

### Detalhes

  - **Discussão Inicial e Presença**: A reunião começou com conversas informais sobre o dia da semana, com Idamar Bochnia notando que para eles seria "sábado" na sexta-feira ([00:00:00](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.f4egkyn2smej)). Julia Campos Torres Lage confirmou que, pelo convite, apenas a Má havia aceitado, e Rodrigo Silva De Carvalho informou que Ana Luciana também não participaria. A reunião seguiu com Idamar Bochnia e Julia Campos Torres Lage conduzindo a discussão, apresentando pontos identificados e possibilidades para lidar com eles ([00:01:34](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.i1lijzl53wq5)).
  - **Visão Estratégica sobre SCD e BACEN**: Idamar Bochnia ressaltou que a empresa está com uma atenção maior em relação à SCD (Sociedade de Crédito Direto) e o que se reporta ao BACEN (Banco Central), indicando que há vários pontos em atendimento ([00:01:34](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.i1lijzl53wq5)). Eles explicaram que o caso não se trata de uma resolução, mas sim do BACEN buscando entender como as coisas funcionam, o que pode ser uma oportunidade para trabalhar o aculturamento além de outras ações processuais ([00:02:38](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.ba5tx18xtnbf)).
  - **Apresentação do Fluxo Atual (As-Is)**: Julia Campos Torres Lage compartilhou um fluxo "As-Is" para ilustrar o percurso de uma tarefa no Jira que é encontrada sem informações ([00:02:38](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.ba5tx18xtnbf)). O fluxo de gestão de mudanças para aplicações com \*pull requests\* (PR) no GitHub se inicia com uma necessidade da área requisitante, que contata a engenharia, resultando na criação de um \*ticket\* interno ([00:03:41](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.9i7footekk0b)).
  - **\*\*Identificação do \*Gap\* no Processo Atual\*\***: O \*gap\* foi identificado no processo onde a \*task\* de engenharia, que deveria conter informações completas, está vazia no momento em que é criada. A área de engenharia tem conhecimento de que isso se tornará uma mudança no GitHub, mas a área requisitante provavelmente não tem esse conhecimento técnico sobre código ou GitHub ([00:04:58](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.gqb0h6h79qzu)). Como resultado, toda a informação sobre a mudança fica apenas no GitHub, exigindo conhecimento técnico para ser compreendida em auditorias ou relatórios ao Banco Central ([00:06:38](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.fofy2r218t5q)).
  - **Proposta de Fluxo Futuro (To-Be) e Aculturamento**: Como solução, Julia Campos Torres Lage propôs um fluxo "To-Be" que inclui o aculturamento das pessoas para que o desenvolvedor descreva o plano de implementação (porquê, para quê, como, quando e o quê) antes de gerar o PR no GitHub. Outra possibilidade discutida foi solicitar aprovação ou validação para garantir que a \*task\* esteja preenchida adequadamente antes da geração do PR ([00:06:38](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.fofy2r218t5q)). Julia Campos Torres Lage destacou que o \*gap\* é cultural, e o processo de gestão de mudanças não foi mapeado considerando a necessidade de uma auditoria ou relatório para o Banco Central ([00:08:06](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.dom81259azp)).
  - **Impacto da Falta de Informações em Auditorias**: A ausência de informações completas em \*tasks\* impacta a Creditas, pois, em uma auditoria externa ou do Banco Central, faltaria evidência das ações tomadas, tornando a empresa dependente do próprio engenheiro para fornecer o mapeamento ([00:09:22](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.71vlbbbq3y7b)). Idamar Bochnia reforçou que o problema é a rotina apressada, e que o aculturamento sobre a necessidade de ter trilhas para responder a auditorias e reguladores é um dos caminhos a serem seguidos ([00:10:28](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.vmva9iyvp45q)).
  - **\*\*Discussão sobre Vulnerabilidade e \*Rollback\*\*\***: Rodrigo Silva De Carvalho levantou a vulnerabilidade atual, onde um desenvolvedor pode abrir um PR com aprovação obrigatória de apenas um colega, e o código entra em produção (PRD) imediatamente, o que, embora proporcione velocidade, flexibiliza demais em cenários críticos como SCD. Eles questionaram como equilibrar velocidade com a necessidade de registro formal e aprovação para evitar que entregas ou \*rollbacks\* sejam feitos sem oportunidade auditável ([00:11:19](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.tbvok3584y8s)).
  - **\*\*Necessidade de Aprovação e o Conceito de \*Maintainer\*\*\***: Para mitigar o problema da flexibilidade excessiva, Idamar Bochnia sugeriu aumentar o nível de aprovação para um \*manager\* ou, no mínimo, \*lead manager\* ([00:13:33](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.we8ch8t0ic0h)). Julia Campos Torres Lage propôs usar o conceito de \*maintainer\* (pessoa/time responsável) para cada repositório no GitHub, amarrando a aprovação do PR ao \*owner\* do repositório, garantindo que o time responsável valide a aplicabilidade da demanda ([00:14:43](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.7jnjq3bnlud9)).
  - **Alinhamento sobre Tipos de Aprovação (Negócio vs. Código)**: O grupo alinhou que a aprovação no GitHub (do PR) deveria ser idealmente o ponto de verificação para reduzir o risco antes de o código ir para produção ([00:15:54](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.pgsnwbb7m4rm)). Rodrigo Silva De Carvalho explicou que sua aprovação (\*manager\*) seria focada no impacto de negócio e na comunicação com outras áreas (ex.: avisar benefícios), enquanto a aprovação do GitHub por outro responsável técnico deveria focar na qualidade e aplicabilidade do código ([00:17:09](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.h4ujubhs87c)). Julia Campos Torres Lage concordou que a aprovação com viés de negócio deveria ocorrer no fluxo do Jira, enquanto o \*maintainer\* validaria a aplicabilidade técnica do código ([00:18:07](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.gcm9ildrhleq)).
  - **Impacto do Aumento de Etapas e o Próximo Passo**: Julia Campos Torres Lage alertou que adicionar aprovações gera um passo a mais no processo, o que pode atrasar a execução, embora seja o cenário ideal para evitar problemas ([00:21:39](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.t1ip9wluqzc8)). Rodrigo Silva De Carvalho, no entanto, não vê o aumento de etapas como um problema, mas sim como um ponto de controle crucial para o \*manager\* saber o que está subindo, gerando compromisso e qualidade no time ([00:26:45](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.wlp7kxxyjt8n)). O primeiro passo será trabalhar o aculturamento, comunicando a importância dessas mudanças e onde a falta de informação impacta, para que as pessoas abracem a ideia ([00:23:15](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.1j4llzbuco6v)).
  - **Compromisso de Entrega e Plano de Ação**: O compromisso de entrega para junho inclui o controle mínimo de mudanças, melhoria no fluxo do time, aumento do número de aprovações de PR e do \*coverage\* de teste automatizado ([00:34:23](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.xojjta614enw)). Rodrigo Silva De Carvalho reforçou que, embora a mudança gere desconforto, é necessária para a evolução do processo, pois um erro hoje custa mais caro ([00:32:50](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.pg404o8qn96z)). Como próximos passos, Julia Campos Torres Lage se comprometeu a ler o documento enviado com calma para entender o compromisso até junho e planejar as atividades de aculturamento e sprints ([00:37:04](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.55h8slpgwi3s)). A expectativa para a próxima reunião é apresentar o desenho do fluxo "To-Be" com as melhorias e, se possível, uma expectativa do plano de comunicação ([00:38:09](https://docs.google.com/document/d/1S9wvVBsM9Fgqmmvd9nKrOTWd7R3wU2AzjppKRkjHYpo/edit?ouid=108913238464406425154#heading=h.1srzwm1t0esw)).

### Próximas etapas sugeridas

  - \[Julia Campos Torres Lage\] Analisar Documento: Ler documento enviado para entender compromissos prazo junho. Planejar atividades culturais e próximos passos.
  - \[Julia Campos Torres Lage, Idamar Bochnia\] Estruturar Processos: Desenhar fluxo To Be incluindo melhorias de aprovação. Estruturar plano de comunicação para próxima reunião.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=b48BP0JZpdWBCAzTIFrlDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 2 de abr. de 2026

## Biweekly - \[Change Management\] - Transcrição

### 00:00:00

   
**Michele Santos Takagaki:** toda  
**Julia Campos Torres Lage:** M.  
**Michele Santos Takagaki:** produzida. Será que a galera seestou e ninguém entra?  
**Julia Campos Torres Lage:** Nada. A galera deve estar saindo de alguma reunião. Tive  
**Michele Santos Takagaki:** Você  
**Julia Campos Torres Lage:** gente  
**Idamar Bochnia:** Ai, nós aqui outra vez. Au até banho. Ela vai  
**Michele Santos Takagaki:** viu uma dança  
**Julia Campos Torres Lage:** menina nó.  
**Idamar Bochnia:** ela.  
**Michele Santos Takagaki:** upgrade.  
**Julia Campos Torres Lage:** Uai  
**Rodrigo Silva De Carvalho:** Olá,  
**Julia Campos Torres Lage:** vem.  
**Rodrigo Silva De Carvalho:** boa tarde.  
**Michele Santos Takagaki:** Boa tarde,  
**Idamar Bochnia:** Rodrigo,  
**Rodrigo Silva De Carvalho:** Tudo é um quase sexou, 5:30 ou ainda não?  
**Julia Campos Torres Lage:** Ah, é um quase,  
**Idamar Bochnia:** quase.  
**Rodrigo Silva De Carvalho:** Não é sextou,  
**Julia Campos Torres Lage:** né?  
**Rodrigo Silva De Carvalho:** né? Quintou, né?  
**Idamar Bochnia:** É,  
**Julia Campos Torres Lage:** Mas com carinho de sexta,  
**Idamar Bochnia:** quintou e amanhã amanhã para mim é sábado, porque eu adoro sábado.  
**Julia Campos Torres Lage:** né?  
**Idamar Bochnia:** Prefiro sábado aqui. Sábado.  
**Julia Campos Torres Lage:** Dois sábados na semana.  
   
 

### 00:01:34

   
**Michele Santos Takagaki:** Sim.  
**Idamar Bochnia:** Sábado.  
**Julia Campos Torres Lage:** Rodrigo, do seu lado você acha que entra mais alguém? Porque pelo que eu tô vendo aqui no invite, seria só a má que aceitou, mas eu acredito que ela esteja com outra demanda nenhuma.  
**Rodrigo Silva De Carvalho:** É aqui do meu lado, a Ana Luciana não entra também tá fora essa semana.  
**Idamar Bochnia:** Eu acho que o Ariel aqui não. Sim, não precisaria nesse momento, né, Júlia?  
**Julia Campos Torres Lage:** Isso.  
**Idamar Bochnia:** Podemos, acho que assim,  
**Rodrigo Silva De Carvalho:** Se podemos começar?  
**Idamar Bochnia:** estamos. Aham. Eh,  
**Rodrigo Silva De Carvalho:** Uhum.  
**Idamar Bochnia:** eu só vou vou falar aqui o início, depois a Julinha toma conta, tá, Rodrigo?  
**Rodrigo Silva De Carvalho:** Tá bom.  
**Idamar Bochnia:** A gente identificou ali alguns pontos que a Júlia vai trazer e a gente tá trazendo assim algumas possibilidades  
**Rodrigo Silva De Carvalho:** Tá  
**Idamar Bochnia:** da gente, como a gente tratar o assunto, tá? Eu só quero fazer um adendo para você que a empresa tá com um olho bem maior assim  
**Rodrigo Silva De Carvalho:** bom.  
**Idamar Bochnia:** sobre SCD, falando de SCD que reporta para BACEN. Eh, agora a gente tem vários pontos ali que a gente tá atendendo.  
   
 

### 00:02:38

   
**Idamar Bochnia:** Esse não é um caso de uma resolução, mas sim o Bassem queria entender como é que funciona as coisas, né? E e talvez seja uma oportunidade da gente trabalhar com aculturamento além de qualquer outra ação ali no processo, tá?  
**Rodrigo Silva De Carvalho:** Sim.  
**Idamar Bochnia:** A Julinha vai  
**Rodrigo Silva De Carvalho:** Tá  
**Julia Campos Torres Lage:** Isso.  
**Rodrigo Silva De Carvalho:** bom.  
**Idamar Bochnia:** trazer.  
**Julia Campos Torres Lage:** Deixa eu compartilhar aqui. Só um minutinho.  
**Idamar Bochnia:** Eu  
**Julia Campos Torres Lage:** Olha, eu não sei se vai ficar pequeno, porque assim, o miro, gente, é aquele negócio, né? Você faz o fluxo, mas aí para você passando o fluxo para uma letra que todo mundo consiga ver,  
**Rodrigo Silva De Carvalho:** Eu  
**Julia Campos Torres Lage:** mas eu acho que dá pra gente dar  
**Idamar Bochnia:** aumentei aqui para mim,  
**Julia Campos Torres Lage:** um  
**Idamar Bochnia:** tá? Mas aí quando você for mexendo eu vou vendo.  
**Julia Campos Torres Lage:** aqui. Fica bom. Você consegue ver assim? Ô Rodrigo,  
**Rodrigo Silva De Carvalho:** eu consigo.  
**Julia Campos Torres Lage:** beleza.  
**Rodrigo Silva De Carvalho:** Uhum.  
**Julia Campos Torres Lage:** Eh, como que funciona, né? Eu montei aqui um is to be.  
   
 

### 00:03:41

   
**Julia Campos Torres Lage:** como que funciona o fluxo hoje, que foi todo o percurso que você recorreu para, né, que você foi validar a tarefa do gir e aí você identificou a tarefa lá sem informações. O que que acontece para isso acontecer, né? Eh, hoje uma o fluxo de gestão de mudança, quando é uma mudança relacionada, né, à aplicação que gera um por request no GitHub, ele nasce de uma necessidade de uma área requisitante em cima de alguma tarefa, né, eh, para algum projeto. Então, e uma área requisitante identifica a necessidade de um projeto em alguma aplicação, algum produto da Creditas e com isso gera-se uma um card nos dificitante. Quando a área requisitante faz todos os levantamentos do que que vai precisar para esse projeto e tudo mais, eh essa área requisitante entra em contato com o time da engenharia para falar assim: "Gente, temos aqui esse projeto, eh vamos precisar aí de um desenvolvimento XPTO e precisamos, né, do apoio de vocês. a área de engenharia com essa demanda, né, faz ali um mapeamento do que prioridade para aquele sprinte e tudo mais. E com isso gera-se um ticket dentro da área de engenharia para atender aquela  
**Rodrigo Silva De Carvalho:** Угуm.  
   
 

### 00:04:58

   
**Julia Campos Torres Lage:** demanda. Nesse processo, nesse card de engenharia, é onde chega aquela tesque eh no final das contas bateu e ela estava vazia. No momento em que é criado aquela tesquec, eh, o a área de engenharia, né, o o dev, ele ele tem conhecimento e entende que aquilo ali vai se tornar uma mudança dentro do GitHub, mas até chegar nele, que é da área requisitante, essa pessoa muito provavelmente não tem esse conhecimento eh sobre, né, adendos de GitHub, código, enfim. E aí, como funciona hoje? a pessoa abre o o dev, né, abre esse ticket para registrar aquela tarefa e automaticamente por ele já saber, já ter o conhecimento do que que vai ser feito, de onde vai ser desenvolvido, qual eh repositório, enfim, onde que isso afeta, ele vai dentro do GitHub, gera uma P request, né, para aquela demanda. Essa por request, por pela configuração lá do GitHub, eh, a depender do tipo de mudança, já envia paraa aprovação necessária. Sendo aprovado e feito merge, né, na na mudança, essa tesque aqui é encerrada pelo time de engenharia e o nosso gap tá exatamente aí. Eh, hoje, eh, não tem uma, né, não existe, é igual a trouxe, não existe um uma questão cultural, não existe uma um mapeamento, não existe um processo escrito para que os deves entendam a real necessidade dessa dessa informação completa estar dentro desse card para um caso de uma auditoria ou algo assim.  
   
 

### 00:06:38

   
**Julia Campos Torres Lage:** Então, toda a informação hoje sobre a mudança você encontra dentro do GitHub. E aí a pessoa tem que ter um conhecimento técnico para ir lá entender o que que foi alterado, entender o que que foi o problema e como, qual foi a solução aplicada para poder fazer um documento igual o que você fez para reportar pro Banco Central.  
**Rodrigo Silva De Carvalho:** Угуm.  
**Julia Campos Torres Lage:** Para resolver esse esse gap, eh, a gente tem uma possibilidade de, que é o fluxo to be, que é depois que se cria a tarefa dentro do gira para o time de engenharia, existe uma possibilidade de eh da gente,  
**Idamar Bochnia:** อ  
**Julia Campos Torres Lage:** né, aculturar, eh, trabalhar esse processo com as pessoas para que o dev, antes dele gerar o request dentro do GitHub, ele ele ele descrever ali o plano de implementação dele do porqu, para que, como, quando e o quê. Depois de escrito isso, é possível também a gente criar, né, estamos trabalhando aqui com uma possível solução. Então, é possível também a gente solicitar ali uma aprovação ou automática pelo GitHub, a depender de quem é o gestor da pessoa, a gente pode pensar nas possibilidades do GitHub, mas enviar para uma aprovação, aprovado ou validado, né, uma segunda validação ali, a pessoa viu que a tesca tá preenchida, tá tudo adequado para ser feito uma PR.  
   
 

### 00:08:06

   
**Julia Campos Torres Lage:** Aí sim geraria um por request dentro do GitHub. Ou a gente pode atribuir também essa etapa, por exemplo, o DEF gera o o request dentro do GitHub para não travar o processo e aí lá dentro da validação, aprovação e tudo, a gente tem esse essa validação da TESC do GI, tá? Eh, e o final do processo permanece o mesmo. Tendo o MG a, né, a validação dentro da P request, ele vai fechar dentro do do GitHub e aí o a tesque se encerra aqui, tá? Hoje, isso é um processo, eh, isso é um gap, como a a trouxe aqui, é um gap cultural que quando foi mapeado um processo de gestão de mudanças, eh, foi levantado que a necessidade de ter isso, mas de fato não foi uma uma um apontamento que a gente trabalhou em cima de uma possível eh identificação de uma auditoria, de um, né, um relatório pro Banco Central, enfim, não tinha tido um caso desse. Então, até então funcionava, né? Funciona porque as pessoas que atingem esse essa tesque, por exemplo, você vai bater lá dentro do GitHub e vai conseguir identificar assim o que que foi feito, como foi feito e tudo mais, porque é uma área que tem conhecimento disso, né?  
   
 

### 00:09:22

   
**Julia Campos Torres Lage:** Então, a gente não tinha tido um caso como esse.  
**Rodrigo Silva De Carvalho:** Mhm.  
**Julia Campos Torres Lage:** E aí, com base nisso, se a gente colocar o fluxo dessa forma, a gente pensou aqui dentro de de Infossec, né, que a gente pode abordar esse assunto em um tec num num prte, trazer pras pessoas qual é a importância, onde que isso impacta, porque hoje isso é uma coisa que as pessoas não visualizam, as áreas não têm a visibilidade que a gente tá tendo aqui dentro, que é gente, se hoje a gente for apontado para uma auditoria ou externa ou do Banco Central e a a gente precisar trazer uma evidência do que foi feito, um mapeamento das ações que foram tomadas paraa condição, hoje a gente não tem e a gente dependeria do próprio engenheiro que trabalhou naquilo ali trazer isso para nós, sabe? Eh, mas é igual eu disse,  
**Rodrigo Silva De Carvalho:** Mhm.  
**Julia Campos Torres Lage:** é por uma questão das pessoas não terem conhecimento de onde isso impacta, onde não ter uma informação dentro da tesc impacta na creditas, não impacta só a área que tá fazendo, mas sim todas as áreas que forem envolvidas em alguma demanda, seja pro banco central ou para monitoria,  
**Idamar Bochnia:** É muito dia a dia,  
**Julia Campos Torres Lage:** entende isso?  
   
 

### 00:10:28

   
**Idamar Bochnia:** né, Ju? E aí o pessoal preenche do jeito que tem que ser para fazer acontecer. Então se a gente aculturar e falar da necessidade de se ter trilhas disso para que a  
**Julia Campos Torres Lage:** Exato.  
**Idamar Bochnia:** gente possa responder uma auditoria interna, externa, banco central, né, regulador, seja o que for, esse é um um dos caminhos, lógico que a gente tá olhando outros, mas assim, acho que é um dos até principais, olhando da gente a cultural.  
**Julia Campos Torres Lage:** Isso.  
**Rodrigo Silva De Carvalho:** Entendi.  
**Julia Campos Torres Lage:** É por não,  
**Rodrigo Silva De Carvalho:** Eu tenho só algumas dúvidas. É,  
**Julia Campos Torres Lage:** claro,  
**Rodrigo Silva De Carvalho:** não sei se eu pergunto agora ou se eu deixo para perguntar depois que que começar,  
**Julia Campos Torres Lage:** não. Pode perguntar,  
**Rodrigo Silva De Carvalho:** tá? Eh,  
**Julia Campos Torres Lage:** pode perguntar.  
**Rodrigo Silva De Carvalho:** aí eu assim, eu não vou me apegar necessariamente ao fluxo que tem aqui. Eh,  
**Idamar Bochnia:** Sim.  
**Julia Campos Torres Lage:** Uhum.  
**Rodrigo Silva De Carvalho:** vou me ater a não ir por um caminho que não é executável agora numa V1, numa V2 e assim por diante,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** mas tem algumas coisas que assim eu senti um pouco de falta e talvez a gente só precise pensar em que momento isso  
   
 

### 00:11:19

   
**Idamar Bochnia:** Угу.  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** teria assim.  
**Julia Campos Torres Lage:** Tá.  
**Rodrigo Silva De Carvalho:** Eh, o que que eu vejo de maior vulnerabilidade, apesar da gente ter flexibilidade quando a gente tá falando de entregar um código em produção.  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** Hoje o dev ele consegue abrir ali o PR,  
**Matheus Albarello:** Так.  
**Rodrigo Silva De Carvalho:** ele tem uma aprovação obrigatória apenas de um outro desenvolvedor ou  
**Idamar Bochnia:** qualquer outra posição que tem.  
**Rodrigo Silva De Carvalho:** qualquer outra posição que tenha acesso ali que consiga fazer e imediatamente aquele código tá em PRD.  
**Idamar Bochnia:** Uhum.  
**Rodrigo Silva De Carvalho:** Por um lado, isso é muito bom, porque a gente ganha velocidade numa implementação.  
**Idamar Bochnia:** Tá.  
**Rodrigo Silva De Carvalho:** Por outro lado, a gente eh flexibiliza demais em alguns cenários e isso pode gerar um problema. o rollback, a gente tem o mesmo caminho.  
**Idamar Bochnia:** Uhum.  
**Rodrigo Silva De Carvalho:** Então, deve, sem muito registro, sem muita oportunidade auditável, ele vai lá e tira um código de PRD que pode causar um outro problema ou ele pode de fato corrigir um problema que foi ocasionado pela subida anterior.  
**Julia Campos Torres Lage:** Certo.  
**Idamar Bochnia:** Так.  
**Rodrigo Silva De Carvalho:** Como é que a gente equilibra isso de essa entrega ou esse rollback, ele ele ter velocidade, ele ter flexibilidade, mas ele não será esmo como é hoje?  
   
 

### 00:12:36

   
**Idamar Bochnia:** É, levando  
**Rodrigo Silva De Carvalho:** Porque quando a gente fala eh quando a gente fala de SCD, quando a gente fala de da estrutura de banking, ali, é onde de fato o Bassem tá com a lupa. Então tudo que a gente fala de desembolso, quando a gente vai dar um passo adiante e fala lá nas sessões também que tem recomposição de caixa, entre outras coisas, o Bacenta tá com a lupa em cima, porque aquilo vai pro 3040, vai pro 3044 e assim por diante. E quando a gente fala que se o dev for lá abrir um PR para fazer um rollback ou dar um revert na branch e ele já consegue  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** de imediato isso, sem ter um registro formal, sem aprovação de ninguém, me parece flexível demais.  
**Julia Campos Torres Lage:** Certo. É,  
**Idamar Bochnia:** É,  
**Julia Campos Torres Lage:** pode responder ele se quiser.  
**Idamar Bochnia:** a gente tem entendimento que o principal é que aprovava, mas não é. que é o deve ir do lado.  
**Rodrigo Silva De Carvalho:** Não é uma obrigatoriedade. Alguém aprova.  
**Idamar Bochnia:** Entendi.  
**Rodrigo Silva De Carvalho:** Pode ser um outro deve, pode ser um stff, pode ser o principal e por aí  
   
 

### 00:13:33

   
**Idamar Bochnia:** Entendi.  
**Rodrigo Silva De Carvalho:** vai.  
**Idamar Bochnia:** É, isso é um problema, porque quando a gente foi falar em Gemood lá em 2021, quando eu cheguei 22, ninguém queria saber disso. Então, foi feita uma forma que mantesse a agilidade da empresa sem pensar muito em proforas, em, né? Hoje, se a gente for pensar e olhar e não relacionado a isso, mas a outras outras mudanças que ocorreram, exemplos do que ocorreram aqui com a chegada da Fabrícia, da nossa Red, ela mesmo sentiu falta, mas esa aí, isso aqui aconteceu e não passou nada para eu aprovar, sabe? Então a gente vai ter que trabalhar em algo depois, mas falando desse daqui é só se a gente aumentar o nível da aprovação. Para um manager seria o ideal, no mínimo lead manager,  
**Julia Campos Torres Lage:** É,  
**Idamar Bochnia:** né?  
**Julia Campos Torres Lage:** eh, eu vou fazer uma pergunta porque dependendo da resposta a gente tem outra solução. Hoje eu acredito que a resposta vai ser não,  
**Idamar Bochnia:** Hum.  
**Julia Campos Torres Lage:** mas hoje a gente tem mapeado, aí o Rodrigo talvez consiga me responder. Hoje a gente tem mapeado quem são os de cada repositório dentro do GitHub, ou pelo menos falando de SCD, o que é produto creditas.  
   
 

### 00:14:43

   
**Julia Campos Torres Lage:** Se eu for pensar hoje, eu sei assim, quem cuida do repositório A, quem cuida do repositório B, não digo pessoa, digo time.  
**Rodrigo Silva De Carvalho:** Formalmente não, mas a gente pode determinar. Isso é  
**Julia Campos Torres Lage:** Tá beleza?  
**Rodrigo Silva De Carvalho:** fácil.  
**Julia Campos Torres Lage:** Porque que acontece? Existe uma forma da gente atribuir a aprovação desse tipo de demanda que você trouxe ou pro eh Hbec ou para o Merge, né, amarrado, né, atrelado ao eh owner do repositório. E aí a gente chama isso eh eu já trabalhei um projeto desse uma vez, a gente chama isso de mantêiner. Que que é o mantêiner dentro do gitub, né? vai ser a pessoa que vai se responsabilizar a pessoa/ time.  
**Rodrigo Silva De Carvalho:** Mhm.  
**Julia Campos Torres Lage:** E aí vai ter que ter de fato uma pessoa ali para se responsizar em manter as pessoas dentro do GitHub, né, a estrutura dentro do GitHub refletida com o que é a realidade da empresa. E aí com base nisso, o GitHub ele enviar essa aprovação dessa por request. Não vai ser mais uma forma manual que a Júlia vai colocar, mas aí vai ser com base no repositório que eu estou mexendo.  
   
 

### 00:15:54

   
**Julia Campos Torres Lage:** Se eu estou mexendo no repositório A e o repositório A é responsabilidade do time do Rodrigo e o Rodrigo é o é o manager, então ou o Rodrigo vai ser o responsável por aprovar ou vai para todo mundo que tiver cadastrado ali dentro. Porque entende-se que para eu fazer uma por request dentro do repositório A e o Rodrigo e o time do Rodrigo, que é o responsável, eles vão entender se aquela demanda realmente é aplicável ou não, se tá tudo preenchido, se tem documentação, enfim, porque estou mexendo no repositório desse time.  
**Rodrigo Silva De Carvalho:** Eu eu entendi  
**Julia Campos Torres Lage:** Eu não sei se deu para visualizar assim, mas é uma possibilidade,  
**Rodrigo Silva De Carvalho:** assim,  
**Julia Campos Torres Lage:** tá?  
**Rodrigo Silva De Carvalho:** eu só fiquei na dúvida do seguinte, essas aprovações, melhor caminho, assim, pensando no cenário creditas, na forma como a gente quer seguir daqui paraa frente, o melhor caminho seria essa aprovação dentro do GitHub,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** aprovação de PR mesmo ou aprovação da mudança ou do rollback da mudança  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** direto no giro. Ja.  
**Julia Campos Torres Lage:** A melhor, a aprovação, não vou usar palavra melhor. aprovação ideal é que ela fosse a aprovação do GitHub paraa merge do do o request, porque assim a gente vai trabalhar na causa raiz.  
   
 

### 00:17:09

   
**Julia Campos Torres Lage:** Quando você trata de uma uma aprovação de rollback, a gente tá considerando que a gente tá aceitando o risco de ter uma falha e alguém ter que aprovar se eu for corrigir, mas eu tô aceitando que eventualmente eu vou ter uma falha. Quando você coloca essa aprovação, no momento que você vai fazer o merge, então você tá eh fazendo uma um uma dupla etapa de verificação antes de você colocar aquilo em produção. Então você tá reduzindo o risco de você ter um  
**Rodrigo Silva De Carvalho:** Eh,  
**Julia Campos Torres Lage:** impacto,  
**Rodrigo Silva De Carvalho:** eu porque assim, eu só tô pensando em corresponsabilidade. Quando a gente fala de uma aprovação de um PR,  
**Julia Campos Torres Lage:** certo?  
**Rodrigo Silva De Carvalho:** eu manager, por exemplo, eu não tenho detalhe se aquele arquivo modificado do Git, ele vai gerar algum efeito colateral de uma outra aplicação. eu não tenho esse detalhe,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** eu já não tô mais no dia a dia, mas eu tenho eu tenho conhecimento do impacto cross de negócio.  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** Então, se eu vou subir um PR, eu vou derrubar o desembolso, eu tenho que se eu aprovar essa mudança, eu sei o que eu tenho que avisar. O time de benefícios, eu sei que tem que, entende?  
   
 

### 00:18:07

   
**Rodrigo Silva De Carvalho:** Então, a minha aprovação no Git é uma aprovação de impacto de negócio.  
**Julia Campos Torres Lage:** Entendi.  
**Rodrigo Silva De Carvalho:** Já a aprovação do Git deveria ser,  
**Julia Campos Torres Lage:** É.  
**Rodrigo Silva De Carvalho:** né, ou a gente pode alinhar que que sim ou que não, mas deveria ser uma aprovação da qualidade do código do que tá subindo,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** não necessariamente uma perspectiva de negócio,  
**Julia Campos Torres Lage:** beleza. Entendi o seu ponto.  
**Rodrigo Silva De Carvalho:** entende?  
**Julia Campos Torres Lage:** Entendi o seu ponto. Eh, entendi. Eh, concordo que nesse, trazendo esse viés, de fato, a aprovação do GitHub deveria ir para alguém para analisar eh código, né? falando de aplicabilidade do código.  
**Rodrigo Silva De Carvalho:** Exato.  
**Idamar Bochnia:** Nesse caso, né,  
**Julia Campos Torres Lage:** Eh, nesse caso, nesse caso a sua aprovação com o viés de negócio eh deveria estar no fluxo gira mesmo. Do tipo, tô analisando que criaram de tarefa para sprint aqui, tô entendendo que que a a, né, a área A já veio aqui, já falou o problema deles e a gente precisa resolver e a prioridade. Vou aprovar porque isso aqui pro negócio tá entendendo que é o momento mesmo.  
   
 

### 00:19:11

   
**Julia Campos Torres Lage:** E aí sim teria aí você entraria nessa caixinha verde aqui que a gente mapeou para ser a  
**Rodrigo Silva De Carvalho:** S  
**Julia Campos Torres Lage:** possibilidade. Aí a gente po o giro, eu sei que ele funciona de uma forma que é possível você disparar a aprovação a depender do nível hierárquico da pessoa.  
**Rodrigo Silva De Carvalho:** Угу.  
**Julia Campos Torres Lage:** O que eu não sei é se hoje não acredita se a gente tem isso mapeado para o gira. Então, talvez não, mas é possível, né? E e tem como fazer isso de uma forma por automação. E aí a gente acrescentaria então uma aprovação dessa que eu disse sobre eh mantê no contexto de de o mantêiner a pessoa que vai validar a a aplicabilidade do código, olhando tecnicamente,  
**Rodrigo Silva De Carvalho:** Exato.  
**Julia Campos Torres Lage:** tá?  
**Rodrigo Silva De Carvalho:** Exato.  
**Julia Campos Torres Lage:** Aí a gente conseguiria amarrar as duas pontas.  
**Rodrigo Silva De Carvalho:** Isso. E no futuro, naturalmente, né? A gente pode pensar em score por por squad ou por produto do tipo, subiu cinco mudanças sem nenhum problema em produção, as aprovações ficam automáticas e aí depois só volta a ter aprovação se tiver um rollback. Enfim, acho que isso a gente consegue flexibilizar numa linha do tempo,  
   
 

### 00:20:19

   
**Julia Campos Torres Lage:** Exato.  
**Rodrigo Silva De Carvalho:** mas essa comunicação e essa mini aprovação, digamos assim, de um manager daquele contexto e da equipe técnica, não precisa ser o principal, não precisa ser necessariamente o STF. Eu acho que isso a gente limita,  
**Julia Campos Torres Lage:** Угуm.  
**Rodrigo Silva De Carvalho:** mas se a gente tem a aprovação do que vai para PRD com pelo menos mais duas aprovações ali que seja técnicas, acho que a gente tem uma cobertura do código que tá subindo. E o manager ou responsável por aquele contexto também sabe, também tá aprovando e tem insumos o suficiente dentro do Gira para pegar aquilo ali e comunicar outras áreas. Então eu tô avisando benefícios, tô avisando, enfim, outras áreas que eu tô subindo uma mudança, tô aprovando ela aqui e que todo mundo tá sob aviso. Se tiver um problema no desembolso, todo mundo sabe, se for abrir um BOP, sabe exatamente, ó, foi essa mudança que subiu aqui, então tá relacionada a essa mudança,  
**Julia Campos Torres Lage:** Exato. Exato.  
**Rodrigo Silva De Carvalho:** entendeu?  
**Julia Campos Torres Lage:** Eh, sim. Eh, é o que eu teria que acrescentar disso que você trouxe, seria só mais uma caixinha aqui do tipo, nessa caixa de revisões e tal do foundation, na verdade vai ter uma outra, vai ter uma aprovação anterior também, então vai ser duas aprovações mais a aprovação do Gira, que seria esse viés do negócio.  
   
 

### 00:21:39

   
**Julia Campos Torres Lage:** É, considerando que essa fosse a solução aplicável, o que eu acho importante da gente lembrar aqui, estamos falando de uma um aumento no diria na no processo do seguinte sentido. Quando a gente fala de acrescentar aprovações, a gente tá falando que enquanto aquilo não for aprovado, não será executado. E aí eu tô dizendo que o Rodrigo tendo que aprovar os cards e considerando que o time do Rodrigo tenha, sei lá, 20 de eh, a gente tá falando de tudo bem que a gente vai fechar isso aqui para SCD, tá considerando só esse CD, não estou falando críticos como todo, mas pensando num contexto que o seu, que você, Rodrigo, tenha, sei lá, cinco deves abaixo de você e que cada um desses devs mexa com alguma coisa dentro da SCD, a gente tá falando que você vai ter que visualizar e aprovar cards que essas pessoas abrem. Isso gera um um trabalho a mais para você como Rodrigo,  
**Rodrigo Silva De Carvalho:** al  
**Julia Campos Torres Lage:** Rodrigo, né, como gestor, e isso trava enquanto o Rodrigo não aprovar para que o fluxo prossiga. A gente tem que pensar nisso porque o cenário perfeito é esse, é ter todas essas aprovações, essas validações pra gente evitar de ter um problema. Mas isso gera um impacto no tempo em que as coisas vão de fato ser executadas, na no tempo em que as áreas vão conseguir validar aqueles cards, né, os gestores.  
   
 

### 00:23:15

   
**Julia Campos Torres Lage:** O Rodrigo vai conseguir parar e olhar cinco cards de todo mundo, todo dia, toda hora.  
**Rodrigo Silva De Carvalho:** M.  
**Julia Campos Torres Lage:** Eh, não sei, aí de fato, não tenho conhecimento, mas sei que gera impacto também pro negócio, né? A gente tá falando ali de produções. Óbvio que para uma mudança emergencial isso aqui nem se aplica, mesmo que seja SCD, a gente tá falando de uma coisa urgente, mas para uma mudança padrão, isso tem que ser muito bem pensado, amarrado, explicado, aculturado para as pessoas, pra gente não ter um problema de ruído de comunicação do tipo: "Ah, o pessoal discutiu em cima dessa demanda, o processo agora é esse". Mas o que demorava três dias, agora tá demorando cinco, sete, sabe? Eh, mas é possível, tá, Rodrigo? Eu tô trazendo isso aqui porque, eh, quando a gente fala de incluir aprovações, enfim, novos steps em processos, a gente gera um um ruído com as pessoas, não tem jeito, com qualquer área, mas é uma coisa que dá para trabalhar. A gente pode começar a trabalhar primeiro a cultura enquanto roda o processo que já tem. fala sobre, explica, as pessoas costumam abraçar a ideia quando elas entendem o porquê daquilo.  
   
 

### 00:24:31

   
**Julia Campos Torres Lage:** Então, e quando elas entendem onde onde que elas se encaixam, eh, não só o porque o Rodrigo identificou uma, né, uma necessidade. Na verdade, as pessoas quando ela entende onde que eu também entro na necessidade que o Rodrigo trouxe,  
**Rodrigo Silva De Carvalho:** Так.  
**Julia Campos Torres Lage:** é assim, em algum momento isso pode esbarrar em mim e eu mesmo posso ter um problema na minha área, aí as pessoas começam a abraçar a ideia de da melhoria, sabe? Então, a gente pode sim começar por um próximo passo de aculturamento, trazer isso numa ao renstec, lança uma um documento, um informativo, explica, gente, todo mundo você conhece, né, o processo de gestão de mudanças da acreditas, você entende a importância de um processo e tudo.  
**Idamar Bochnia:** У  
**Julia Campos Torres Lage:** E aí quando a gente entender que a que a as pessoas, as áreas, a empresa está madura para entender esse processo e como funciona, aí a gente pode sim trabalhar em resolver isso. Só que temos a questão, né, de um prazo, se eu não me engano, de que a gente tem que implementa em junho. Aí a gente tem que pensar o que que cabe assim, Júlia, vamos trabalhar isso no Rens, vamos trabalar essa primeira frente aqui, pelo menos a obrigatoriedade do preenchimento da tese que a gente vai implementar até junho.  
   
 

### 00:25:50

   
**Julia Campos Torres Lage:** Então, sabe, aí a gente discute no próximo fórum,  
**Idamar Bochnia:** Угу.  
**Julia Campos Torres Lage:** mas assim, trazendo uma visão completa do processo,  
**Rodrigo Silva De Carvalho:** Eh, assim, ó,  
**Julia Campos Torres Lage:** sabe?  
**Rodrigo Silva De Carvalho:** eu concordo com tudo que você falou. Eu acho que o único tempero que eu colocaria eh nessa comunicação que vai acontecer é que assim eh assim como acreditas cresceu, os processos precisam naturalmente evoluir. Quando o processo evolui, alguns gates são colocados. Não,  
**Julia Campos Torres Lage:** Exato.  
**Rodrigo Silva De Carvalho:** não existe café almoço de almoço grátis, né? É analogia bem de boteca, mas é isso. Não existe almoço grátis.  
**Idamar Bochnia:** Não,  
**Rodrigo Silva De Carvalho:** Se a gente quer ter mais controle, a gente vai ter que ter mais processo.  
**Idamar Bochnia:** M.  
**Rodrigo Silva De Carvalho:** E processo, na sua grande maioria, ele é burocrático. A gente tá tentando não ser burocrático aqui,  
**Julia Campos Torres Lage:** Угу.  
**Rodrigo Silva De Carvalho:** mas alguns compromissos a gente vai ter que criar entre todas as áreas. Isso é um fato. Não tem para onde fugir. Então, acho que o primeiro passo é começar pequeno de fato.  
   
 

### 00:26:45

   
**Rodrigo Silva De Carvalho:** Começa aqui com os times de de SCD. A gente vai entendendo se o que propôs tá funcionando, se a gente tem que fazer alguma correção de rota. Eh, eu sei que esse ponto sobre a aprovação, ele vai gerar um step a mais do manager, mas eu honestamente não vejo isso como um problema. Eu vejo como um ponto de controle importante de eu saber o que tá subindo, que hoje eu não consigo ter visão. O time tem tanta autonomia que as coisas estão indo paraa PRD,  
**Julia Campos Torres Lage:** Sim.  
**Rodrigo Silva De Carvalho:** eu só fico sabendo do problema. Então assim,  
**Idamar Bochnia:** M.  
**Rodrigo Silva De Carvalho:** é uma é uma confiança que a gente tem que ter nas pessoas que que hora ou outra escorrega e vira um problema, entendeu? Então do nada eu sou colocado numa sala de BOPE. Ah, por quê? Porque alguém subiu alguma coisa que não fez a validação necessária e eu e não se apeguem ao Rodrigo, mas o manager não não tem informação de nada e entra numa sala vendida, completamente vendido. Então isso não me parece muito legal.  
**Julia Campos Torres Lage:** Sì,  
**Rodrigo Silva De Carvalho:** Então, um step de aprovação aqui, eh, não vai honerar as minhas atividades do dia a dia.  
   
 

### 00:27:46

   
**Julia Campos Torres Lage:** perfeito.  
**Rodrigo Silva De Carvalho:** Isso passa gerar um compromisso do time, inclusive do tipo, eu não vou fazer qualquer GMolde. Então, eu tô sintetizando aqui eh informações eh coerentes, coesas, para poder colocar numa mudança, porque o meu gestor vai aprovar. Então, eu tenho que saber exatamente o que tá subindo e se tá subindo com qualidade. Se der um problema, ele também vai ficar sabendo. Então, o meu trabalho tá sendo visto pelo lado bom. E pelo lado não tão bom se as coisas não estiverem funcionando.  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** E aí isso é gradual, assim, as pessoas vão criando esse compromisso, vão se adaptando ao processo, vão começando a ganhar mais velocidade. No começo vai ficar todo mundo meio, ah, mas eu tenho que abrir um ticket, tinha que esperar meu gestor aprovar. Sim, precisa. É um é um compromisso, né? é uma é uma garantia de que o que tá indo pra produção tá indo com a qualidade que se espera. Então,  
**Idamar Bochnia:** M.  
**Rodrigo Silva De Carvalho:** talvez no começo é muito do que você falou,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** assim, é a forma como a gente vai comunicar para todo mundo.  
   
 

### 00:28:37

   
**Rodrigo Silva De Carvalho:** Se a gente chegasse amanhã no no na semana que vem no imperson e agora temos remold, obviamente seria um caos.  
**Julia Campos Torres Lage:** No.  
**Rodrigo Silva De Carvalho:** Então é muito como a gente vai comunicar, inclusive como a gente vai apresentar que esses processos serão introduzidos à medida que eles forem ganhando maturidade e a gente vai área a área, time a time, gestor a gestor e vai arrumando o processo durante o caminho assim com os aprendizados. Então tô falando por mim, tá? Não vejo como um problema, eu vejo como uma evolução do processo e e começa a dar uma visibilidade boa. Você tá entregando bem? Está com sucesso, OK? Tá todo mundo feliz, começou a não dar muito certo, temos um problema dentro de casa. Vamos sentar e vamos olhar o que que é. Alguma coisa não tá sendo coberta como precisaria ser.  
**Idamar Bochnia:** Você tem razão,  
**Rodrigo Silva De Carvalho:** É isso.  
**Julia Campos Torres Lage:** Sì.  
**Idamar Bochnia:** Rodrigo. Eu acho que é o caminho é esse mesmo e à medida que a empresa cresce, ela fica mais robusta. É um, vamos dizer que é um mal necessário, né? E e o e o a visão do manager que é cobrado, né?  
   
 

### 00:29:31

   
**Julia Campos Torres Lage:** Угу.  
**Idamar Bochnia:** E a gente sabe que o líder é cobrado. Eh, ele vai ser cobrado do que aconteceu. E aí você tem que voltar lá e perguntar: "Ei, que você fez?" Então, seria antes,  
**Rodrigo Silva De Carvalho:** Exato.  
**Idamar Bochnia:** né? Que que você vai fazer? Aí ele explica porque se você tiver qualquer dúvida na PR que você tá aprovando, você vai perguntar. né? Que que você tá que aconteceu, né? Me explica só um pouquinho. Deve ser contexto, tudo bem. E isso é natural mesmo. E eu concordo com você. Eu acho que a gente precisa ali, a gente comunicar de uma forma tranquila, parceria a gente tem que trazer. E eu ia, o que eu ia falar para você, sim também que é importante que vocês ali como líderes de engenharia nos apoiem também, porque esse apoio vai ser essencial na Lu, né? o próprio Thaago, maçã, eu vou falar com a Fabrícia também sobre esse ponto, com a Fá, pra gente poder ir amadurecendo, porque a gente tá falando de um pedaço, né, que nem eu falei das outras mudanças que ocorreram, vou citar uma que é do Slack.  
   
 

### 00:30:39

   
**Idamar Bochnia:** Você lembra quando mudaram a versão tudo?  
**Rodrigo Silva De Carvalho:** Uhum.  
**Idamar Bochnia:** Teve uma mudança, ninguém sabia, só ficaram sabendo e aí foram mega cobrados. A Fá foi cobrada, provavelmente outros foram cobrados e ela ficou: "Meu Deus, o que que aconteceu? né? E e é fato, ela falou daí o  
**Rodrigo Silva De Carvalho:** E e e e tem vários exemplos.  
**Idamar Bochnia:** próximo  
**Rodrigo Silva De Carvalho:** Tem vários. Por exemplo, a gente tem soluções aqui que de de mercado que fazem ali integração com os bancos,  
**Idamar Bochnia:** Aham.  
**Rodrigo Silva De Carvalho:** entre outras coisas. Hora ou outro, um certificado espira e se ninguém trocar, se ninguém acompanhar ou se der muito ruim na troca do certificado, o negócio da Credita simplesmente para e ninguém fica sabendo que isso aconteceu.  
**Idamar Bochnia:** Então,  
**Rodrigo Silva De Carvalho:** A não ser, ó,  
**Julia Campos Torres Lage:** Sì.  
**Rodrigo Silva De Carvalho:** quem tá na linha de frente aqui vai sofrer porque vai ter que se explicar, mas não há comunicação. O time, por exemplo, da operação lá de infunding ou de formalização, seja lá quem for, não tá sabendo que vai acontecer uma mudança. Aí às vezes abre um bop indevidamente porque tava numa janela.  
   
 

### 00:31:36

   
**Rodrigo Silva De Carvalho:** sabe? Então acho que isso vai contribuir muito paraa comunicação transversal  
**Idamar Bochnia:** É, é,  
**Rodrigo Silva De Carvalho:** assim.  
**Idamar Bochnia:** a própria Fá falou e a gente conversando que tem mudanças que tem que envolver outras áreas. segurança é uma delas que às vezes em outras casinhas que eu trabalhei, vim de bancão, eu sei que é bem diferente a cultura, mas existia até isso porque assim, determinado determinada implantação que eu vou fazer, poxa, a segurança tem que saber porque dá pode dar esse ou esse problema. A gente não precisa amarrar 10 aprovações, não, mas talvez lá na frente uma coisa mais inteligente que traga a ciência para as pessoas sem ter que fazer comitê, reunião de, sabe,  
**Rodrigo Silva De Carvalho:** É,  
**Idamar Bochnia:** de mudança,  
**Rodrigo Silva De Carvalho:** acho que a gente ainda não precisa disso, mas concordo com  
**Idamar Bochnia:** não.  
**Rodrigo Silva De Carvalho:** você.  
**Julia Campos Torres Lage:** Mas eh é e assim É igual eu levantei esses pontos, tá? É, Rodrigo, só pra gente est uma visão geral assim do que a gente vai pode achar no meio do caminho para implementar esse processo adequado, tá? Mas nosso sonho é que todo mundo pensasse da forma que você trouxe, que é assim, Júlia, realmente vai criar mais uma demanda aqui para mim e tal, mas isso é o processo, assim, eu não, isso não tá meando.  
   
 

### 00:32:50

   
**Julia Campos Torres Lage:** É, é muito melhor eu gastar minha energia que agora com isso vai lidando do que depois que dá um problema e eu sou vendido em uma sala que eu não sei o que tá acontecendo e não consigo também mapear o que aconteceu.  
**Rodrigo Silva De Carvalho:** Exato.  
**Idamar Bochnia:** Не.  
**Julia Campos Torres Lage:** Então assim, eh estamos eh realmente na mesma no mesmo caminho, na mesma visão. Principalmente a gente decalha eh muito com o processo. nosso, né, o nosso, os olhos brilham quando a gente olha e fala assim, de fato, temos o processo, estamos alinhados, a roda, funciona, temos tudo mapeado, aconteceu uma auditoria, tá aqui o girira, tá aqui, daqui do gira eu consigo ir no GitHub, daqui eu consigo saber quem aprovou, quem levou, quem é o assim o que a gente quer muito que de fato aconteça para tudo aqui dentro, sabe? Mas o que você falou, acreditas, eh, cresceu, né, muito rápido, então a gente tá agora amadurecendo que a gente já tem aqui dentro. Então,  
**Rodrigo Silva De Carvalho:** É, eu eu costumo dizer que um erro nosso hoje ele tá custando mais caro,  
**Julia Campos Torres Lage:** tendo o apoio de vocês aí,  
**Rodrigo Silva De Carvalho:** bem mais caro.  
**Julia Campos Torres Lage:** tá bem mais cara,  
   
 

### 00:33:51

   
**Rodrigo Silva De Carvalho:** Então,  
**Idamar Bochnia:** Uhum.  
**Rodrigo Silva De Carvalho:** eh,  
**Idamar Bochnia:** A  
**Rodrigo Silva De Carvalho:** mas assim,  
**Julia Campos Torres Lage:** bem mais cara do que quando foi  
**Rodrigo Silva De Carvalho:** tô compradíssimo,  
**Idamar Bochnia:** gente  
**Julia Campos Torres Lage:** pensado.  
**Rodrigo Silva De Carvalho:** tô compradíssimo com vocês. Contem com o meu apoio. Acho que os outros managers aqui também t uma visão parecida.  
**Julia Campos Torres Lage:** Legal,  
**Idamar Bochnia:** tá  
**Rodrigo Silva De Carvalho:** Eh,  
**Julia Campos Torres Lage:** legal.  
**Rodrigo Silva De Carvalho:** vai gerar um desconforto.  
**Idamar Bochnia:** bom.  
**Rodrigo Silva De Carvalho:** Isso é um fato. Toda mudança ela gera desconforto. Tem gente que vai gostar, tem gente que não vai gostar. Mas aí a gente vai se adaptando,  
**Idamar Bochnia:** Uhum.  
**Rodrigo Silva De Carvalho:** entendendo o que tá funcionando, o que não tá e melhorando. Acho que o propósito é esse, é sempre melhorar, né?  
**Julia Campos Torres Lage:** Sim,  
**Rodrigo Silva De Carvalho:** E se para melhorar a gente precisa ter um pouco mais de controle,  
**Julia Campos Torres Lage:** eu ia eu ia só fazer uma  
**Rodrigo Silva De Carvalho:** faz  
**Idamar Bochnia:** Se a gente trouxer um recado certo,  
**Rodrigo Silva De Carvalho:** parte.  
**Idamar Bochnia:** né, da melhora,  
   
 

### 00:34:23

   
**Julia Campos Torres Lage:** pergunta.  
**Idamar Bochnia:** do que que vai ser melhor para eles, a gente consegue. E e tem que ganhar de cima também,  
**Rodrigo Silva De Carvalho:** Sim.  
**Julia Campos Torres Lage:** É,  
**Idamar Bochnia:** né? Porque se leva pro Sérgio,  
**Julia Campos Torres Lage:** sim.  
**Rodrigo Silva De Carvalho:** É.  
**Idamar Bochnia:** o Sérgio é muito contra algumas coisas que amarrem, né? Mas a gente levar o recado certo que a gente tá protegendo a empresa,  
**Julia Campos Torres Lage:** Uhum.  
**Idamar Bochnia:** aí a  
**Rodrigo Silva De Carvalho:** e que a gente tá equilibrando, né?  
**Idamar Bochnia:** gente  
**Rodrigo Silva De Carvalho:** A gente não quer perder o DNA de startup,  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** de fintech, quer ser veloz, mas não dá para ser só veloz.  
**Julia Campos Torres Lage:** é, você tem que ser veloz, seguro e correto,  
**Idamar Bochnia:** Sim.  
**Julia Campos Torres Lage:** né? Assim,  
**Rodrigo Silva De Carvalho:** Exato.  
**Julia Campos Torres Lage:** eh, eu ia só perguntar,  
**Rodrigo Silva De Carvalho:** Tá.  
**Julia Campos Torres Lage:** Rodrigo, eh, o que exatamente a gente tem que entregar no prazo de junho? Assim, eu queria entender, eu sei que a gente, eh, deixa eu reformular a pergunta. O que a gente tá prometendo de entrega para junho é aquelas etapas que você colocou de melhoria no processo, no documento que vocês responderam pro Banco Central.  
   
 

### 00:35:16

   
**Rodrigo Silva De Carvalho:** Exato.  
**Julia Campos Torres Lage:** É disso que a gente tá falando,  
**Rodrigo Silva De Carvalho:** E ali é o mínimo controle de mudança que a gente falou,  
**Julia Campos Torres Lage:** tá?  
**Rodrigo Silva De Carvalho:** que é o que a gente tava discutindo aqui,  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** e um pouco de melhora também dentro do fluxo do próprio time, de aumentar o número de aprovações do PR,  
**Julia Campos Torres Lage:** tá certo,  
**Rodrigo Silva De Carvalho:** essas coisas, aumentar o coverage de de teste automatizado.  
**Julia Campos Torres Lage:** tá?  
**Rodrigo Silva De Carvalho:** Tô numa luta aqui brigando pra gente ter ambiente de desenvolvimento e não ter só este stage em PRD, porque é outro cenário que causa muito problema. Então assim, tem tem algumas coisas que que estão em discussão e que deveriam fazer parte do plano até junho, mas acho que o que envolve vocês é isso,  
**Idamar Bochnia:** Socorro\!  
**Rodrigo Silva De Carvalho:** assim, é a gestão de mudança.  
**Idamar Bochnia:** Ah, mas o ambiente, os ambientes segregados, quando eles falaram que não ia ter mais, eu falei: "Meu Deus\! inclusive auditorias externas quando a gente responde,  
**Rodrigo Silva De Carvalho:** É, quando eu perguntei sobre o ambiente de desenvolvimento,  
**Idamar Bochnia:** mas  
**Rodrigo Silva De Carvalho:** usaram a seguinte frase: "Ah, a gente não usava."  
**Idamar Bochnia:** eu ia direto.  
   
 

### 00:36:11

   
**Idamar Bochnia:** Eu lembro disso quando eu cheguei,  
**Rodrigo Silva De Carvalho:** Hum.  
**Julia Campos Torres Lage:** Ah, vamos descontinuar porque a gente não usa, não é a gente que tem que passar a  
**Idamar Bochnia:** eu cheguei quando a gente chegou em 2021,  
**Julia Campos Torres Lage:** usar.  
**Rodrigo Silva De Carvalho:** É.  
**Idamar Bochnia:** eu cheguei e a gente fazia um monte de pergunta, né, gente? Não tem não. A gente não usa eh dados produtivos em ambiente, né, de stage ou de desenvolvimento. Ai, normal, gente. Como assim? Mas a gente tem que aos pouquinhos a gente vai entendendo,  
**Rodrigo Silva De Carvalho:** É.  
**Idamar Bochnia:** né, o como acredita, trabalha e aí a gente vai vai trazendo para para uma realidade. Até porque quando a gente fala em IPO,  
**Rodrigo Silva De Carvalho:** Exato. A discussão vai ser muito maior e tudo isso precisa estar  
**Julia Campos Torres Lage:** M.  
**Idamar Bochnia:** isso mesmo,  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** resolvido.  
**Idamar Bochnia:** não dá para falar em sem resolver alguns algumas arestas,  
**Julia Campos Torres Lage:** tá.  
**Idamar Bochnia:** né, alguns gaps aqui, mas vamos aos pouquinhos. Pouquinho a gente chega lá.  
   
 

### 00:37:04

   
**Julia Campos Torres Lage:** Eh, eu vou, como assim, pensando em próximos passos, eu vou ler com calma o documento que foi enviado. Eu eu li, mas assim, li para entender o nosso problema atual.  
**Rodrigo Silva De Carvalho:** Ele é denso, né? Tem bastante coisa.  
**Julia Campos Torres Lage:** eh li para entender o nosso programa atual, mas eu vou ler ele com calma para entender o que que a gente escreveu ali e tal, qual é o nosso compromisso até junho, de fato, para eu eh pra gente aqui, né, eu aí do time pensar nos próximos passos e as as próximas atividades ali pra  
**Idamar Bochnia:** M.  
**Julia Campos Torres Lage:** gente trabalhar nessa cultura, né? trouxe aqui o Prodtech a rentes, mas assim existem várias frentes disso, então a gente pensa nisso para ir sim a gente aplicar assim, considerando a gente tá em abril, são dois meses assim, mas a gente trabalha por sprint aqui, então, né, nós todos trabalhamos por sprint, então dá pra gente ir pensando nos passos de formiguinha o que que dá para fazer, tá?  
**Rodrigo Silva De Carvalho:** Tá  
**Julia Campos Torres Lage:** E aí, nessa reunião a gente vai trazendo o que que que andou,  
**Rodrigo Silva De Carvalho:** bom.  
**Julia Campos Torres Lage:** o que que a gente trabalhou, quais são os as dificuldades e as as conquistas,  
   
 

### 00:38:09

   
**Rodrigo Silva De Carvalho:** Então,  
**Julia Campos Torres Lage:** tá  
**Rodrigo Silva De Carvalho:** pra próxima, só para eu setar minha expectativa aqui e compartilhar internamente,  
**Julia Campos Torres Lage:** bom?  
**Rodrigo Silva De Carvalho:** pra próxima a gente teria esse desenho do Tubi com essas pequenas melhorias que a gente falou. É isso.  
**Julia Campos Torres Lage:** É isso, considerando essas pequenas melhorias e se até a próxima reunião a gente já conseguir pensar assim no que que vai ser da sprint, por exemplo, pensando em gestão de mudança, na próxima sprint a gente vai falar de fato isso num chat, vai aí se a gente tiver alguma ação sobre isso, já a gente traz também para para vocês terem essa visibilidade.  
**Rodrigo Silva De Carvalho:** É, eu acho que na próxima Ana Lúcia também participa que ela voltou, se a gente conseguisse, né, porque são só 15 dias, aí tem perso, tem um monte de coisa que acontece no meio do caminho, mas se a gente conseguisse trazer o Tubi com esses pontos que a gente combinou e talvez uma expectativa do do plano de comunicação, como a gente vai fazer, tipo essa agenda aqui com esse time,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** enfim, estruturar isso como a gente vai propagar, acho que vale a pena assim,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** aí vai demonstrar o bom trabalho que já tá tá sendo  
**Idamar Bochnia:** Como é um público seleto,  
**Rodrigo Silva De Carvalho:** feito.  
**Idamar Bochnia:** é mais fácil da gente fazer as comunicações, né? Dá pra gente direcionar mesmo.  
**Julia Campos Torres Lage:** Isso.  
**Rodrigo Silva De Carvalho:** Т.  
**Idamar Bochnia:** E aí a gente já pode trazer,  
**Julia Campos Torres Lage:** Isso.  
**Idamar Bochnia:** né, Julinha, um uma ideia que a gente pode atacar ali.  
**Julia Campos Torres Lage:** Sim.  
**Idamar Bochnia:** Eu acho que o o pró do teel rangs é um caminho e aí comunicação,  
**Julia Campos Torres Lage:** Sim.  
**Idamar Bochnia:** intranet, intraneto, é o que vai pegar todo mundo, né?  
   
 

### A transcrição foi encerrada após 00:40:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 dez. 2, 2026

## **Evolução de componentes HomeEquity**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Evolução de componentes HomeEquity](https://calendar.google.com/calendar/event?eid=M2loMmZucTA2aDZrbDk1bXYxcnBkZzJtMnYgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?usp=drive_web&tab=t.6n9l5zt0i6e3) 

  
  

### **Resumo**

Revisão de incidentes de segurança e alinhamento de componentes da plataforma com realocação de recursos  
  
**Impacto de incidente operacional**  
Incidente de segurança congelou 131 desembolsos e 1200 contratos na SCD. Operações serão processadas em lotes com revisão aprofundada para mitigar riscos.  
  
**Estratégia de componentes core**  
Discussão abordou priorização transversal para todos os produtos versus foco vertical em Home Equity. Definiu-se que problemas de negócio exigem discovery prévio.  
  
**Reatribuição de recursos estratégicos**  
Trabalhos de Home Equity foram interrompidos devido à falta de backlog. A prioridade passou a ser a arquitetura de seguros, seguida por Auto Equity.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização da arquitetura transversal e vertical** Ficou alinhado que a prioridade de desenvolvimento focará primeiro nos componentes transversais de plataforma e, secundariamente, nas visões verticais de produtos com prioridade para home equity.
  - **Realocação de recursos de home equity** O grupo alinhou a interrupção imediata dos trabalhos em home equity e a realocação do time para acelerar as arquiteturas de auto equity e seguros.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Realocar Equipe: Realocar os profissionais atualmente focados em Home Equity para o desenvolvimento e aceleração de Auto Equity e, se possível, para a arquitetura de seguros.
  - \[Ricardo Forcano Garcia\] Agendar Reuniões: Agendar reuniões com Sérgio, Fábio e outros stakeholders para definir o backlog dos temas renda familiar, assets e contas.
  - \[Eduardo Maçan\] Explorar Seguros: Explorar possibilidades técnicas para auxiliar na arquitetura de seguros paralelamente ao trabalho em Auto Equity.

  
  

### **Detalhes**

**Impacto de Incidente de Segurança nos Desembolsos**: Ana Lucia e Aurelio Saraiva discutiram um incidente de segurança recente que resultou no congelamento dos desembolsos e gerou um represamento expressivo de contratos na SCD ([00:01:43](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.maor9i1n32rg)). Aurelio Saraiva mencionou a existência de 1200 contratos parados, enquanto Ana Lucia especificou que havia 131 desembolsos travados. Ricardo Forcano Garcia participou da conversa e combinou o processamento das operações em lotes com revisão em profundidade para mitigar riscos, em vez de realizar o processamento online ([00:02:54](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.lzv3trkrxrvh)).

-----

**Estratégia de Evolução de Componentes da Plataforma**: Ricardo Forcano Garcia, Eduardo Maçan, Ana Lucia e Aurelio Saraiva debateram a priorização dos componentes centrais da plataforma de crédito. Ricardo Forcano Garcia argumentou que os componentes devem abranger todos os produtos e não apenas o Home Equity, enquanto Eduardo Maçan destacou alinhamentos anteriores com Lucas Esperanz sobre a evolução de automóveis e a necessidade de um ciclo mais longo de acompanhamento de ativos como imóveis e veículos ([00:04:28](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.d0pdwrdqu5v8)). Aurelio Saraiva apresentou uma perspectiva voltada para acelerar especificamente o Home Equity, focando em componentes como gestão de portfólio de imóveis, validação automática de matrículas, laudos e certidões, além do conceito de renda familiar ([00:06:52](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.hnkhjvuifuw5)).

-----

**Visão Transversal versus Visão Vertical de Produtos**: Ricardo Forcano Garcia propôs uma divisão em duas frentes para a priorização: primeiro, uma visão transversal centrada no backlog dos componentes core da plataforma para todos os produtos, e segundo, uma visão vertical priorizando o Home Equity para evitar atrasos ([00:10:11](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.oafr6fbj98zq)) ([00:16:56](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.onmgbkl2eldk)). Aurelio Saraiva ponderou que o desenvolvimento de componentes de plataforma sem uma iniciativa de negócio subsequente pode resultar em recursos inutilizados ou esquecidos ([00:13:25](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.gvg3sdg0kuw0)). Eduardo Maçan complementou apontando que produtos como Consignado necessitam de adequações e do uso do orquestrador ([00:15:41](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.dgbix6wiwhzw)).

-----

**Inclusão da Estratégia de Contas e Definições de Negócio**: Ana Lucia levantou a necessidade de incluir a estratégia de accounts na pauta de discussões, recebendo apoio de Eduardo Maçan e Ricardo Forcano Garcia por causa do impacto na visão de retorno, repetição e na visão integrada do cliente final ([00:18:19](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.gq8am3sxna3k)). Aurelio Saraiva ressaltou que temas como accounts, evolução de ativos e renda familiar constituem problemas de negócio que exigem discovery e definição estratégica prévia pela área de produto antes do início da execução pela engenharia ([00:19:42](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.a0zq1sddz7bw)).

-----

**Reuniões Estratégicas com a Área de Negócio**: Ricardo Forcano Garcia sugeriu a marcação de reuniões após a reunião do Imperson com Sérgio e Fábio para tratar de temas complexos e estratégicos, destinando uma semana para o tema de renda familiar e outra para accounts ou ativos, com a participação de profissionais de negócio e de produto ([00:21:37](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.cre0d67qkmsf)).

-----

**Reatribuição de Recursos da Equipe de Home Equity**: Aurelio Saraiva relatou que três profissionais alocados à nova arquitetura de Home Equity, incluindo Renato e Felipel, estavam sem direção clara devido à ausência de definições estratégicas e de backlog ([00:23:03](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.gkgind1f9of6)). Ricardo Forcano Garcia determinou a interrupção imediata dos trabalhos voltados para o Home Equity a partir do dia seguinte. Ficou acordado que a prioridade número um passou a ser a arquitetura de seguros, seguida pela arquitetura de Auto Equity como prioridade número dois, e o direcionamento de parte da capacidade para vendas de Home Equity como prioridade número três. Eduardo Maçan confirmou o direcionamento da movimentação de pessoas para Auto Equity e a exploração de caminhos para auxiliar a frente de seguros, enquanto Ricardo Forcano Garcia comprometeu-se a enviar informações para o comitê do Inerson e a organizar a agenda das reuniões estratégicas ([00:24:58](https://docs.google.com/document/d/1aCzb-m2SkLkDSXxEkNXpo2ARvVaEmkIlUa3xebFjgTs/edit?ouid=108913238464406425154#heading=h.4vy6ftc38wff)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=YTnzDJKNwiUWTmOAtO-bDxITOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 2, 2026

## **Evolução de componentes HomeEquity - Transcrição**

### **00:01:43**

  

**Ana Lucia:** Alo.

**Aurelio Saraiva:** Oi, Nelon, tudo bom? Ei, que desanimou esse?

**Ana Lucia:** Ai,

**Aurelio Saraiva:** É importante pedir demissão. Tive,

**Ana Lucia:** ninguém não acho engraçado que meu time reclama, mas eles estão aí, cara.

**Aurelio Saraiva:** então você reclama, coloca a galera para trabalhar final de semana e mesmo assim a galera tá aí, ó, feliz trabalhando. É feliz é relativo, mas estão aí.

**Ana Lucia:** É feliz. Aí não, não é isso não. Tô o incidente de segurança teve de novo, né? Aí o pessoal travou ali os desembolsos. Eu tava vendo a trad aqui do Edu. Tem desembolso para cacete parado agora. E aí isso atrasou a geração do 30 40 de contabilidade. É assim, ó. tá meio caótico de hoje.

**Aurelio Saraiva:** Tá bem bem caótico. E assim, a gente tá tendo um incidente por semana e esse aí parece que o cara tá, ele mandou bem, ele conseguiu fazer a parar a operação. Os outros eh só problema de vazamento de dados,

**Ana Lucia:** Sim. E parece que o Sim.

  
  

### **00:02:54**

  

**Aurelio Saraiva:** né?

**Ana Lucia:** E aí parece que o próprio Ricardo pediu para não liberar tudo os os desembolsos. Pessoal vai dar uma olhada por amostragem para ver o que que se no meio tem alguma coisa que não procede, que não deveria ser desembolsado. Só que a gente tá falando de quase 100 desembolsos estão parados até agora.

**Aurelio Saraiva:** São 1200 contratos parados. É bastante coisa. Bastante contratos aí.

**Ricardo Forcano Garcia:** Boa tarde,

**Ana Lucia:** Sim, boa tarde. Só conseguir dados.

**Aurelio Saraiva:** Ricardo.

**Ana Lucia:** São 131.

**Aurelio Saraiva:** Nossa, é ter bastante. Mas a a chave Pix ainda o nome do CPF da pessoa?

**Ana Lucia:** Oi.

**Aurelio Saraiva:** A chave Pix, pessoal não alterou a chave Pix.

**Ana Lucia:** Não, não. A gente tá parado no momento do desembolso na SCD. A gente represou lá, entendeu?

**Ricardo Forcano Garcia:** Sì, estamos o que eu combinei con Aurelio e come a processar en lotes acumular un lote de opera revisar en profundidade e processar acumular lote revisar e procesar en vez de procesar online para tratar de mitigar o risco no que está traballando si abrir abrir

  
  

### **00:04:28**

  

**Ana Lucia:** Eles estão discutindo a estratégia porque tem volume grande parado.

**Ricardo Forcano Garcia:** Ja.

**Ana Lucia:** E e aí eu tô nessa trad aqui que eles estão discutindo qual que vai ser a estratégia para abrir.

**Eduardo Maçan:** dos desembolsos que estão congelados. Sim, eu tava acompanhando isso também.

**Ricardo Forcano Garcia:** En fin, accompagen aí o que preciso prioridade número uno agora mesmo vamos para ese tema, não que estaba lendo o título evoluentes home e no guste do título porque os componentes no son para home, son para todos os produtos, No ental

**Eduardo Maçan:** Mas acho que de certa forma eles agora ele saiu.

**Ana Lucia:** Aurelio até saiu.

**Ricardo Forcano Garcia:** se enfado. Non non gustou o meu comentario.

**Eduardo Maçan:** clicou na aba errada, daqui a pouco ele volta. O é, eu acho assim, no final das contas, a motivação, acho que o maior gap é se a gente quiser levar home equity,

**Aurelio Saraiva:** He.

**Eduardo Maçan:** o que que a gente precisaria fazer? Mas eu concordo com você,

**Ricardo Forcano Garcia:** Si,

**Eduardo Maçan:** obviamente eles são

**Ricardo Forcano Garcia:** mas ese é o punto e que que euo que avisado não tem que ser de home equity, avisado tem que ser de que precisamos desenvolver componentes.

  
  

### **00:05:43**

  

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** dentro deo backlock podemos priorizar home equity

**Eduardo Maçan:** É tanto que a Lu e eu, a gente já tinha tido uma reunião com o com o Lucas Esperanz né? E ele trouxe algumas expectativas da evolução de também, né? Por exemplo,

**Ricardo Forcano Garcia:** Por iso, por isso Eh

**Eduardo Maçan:** e a gente viu que tem pouca sobreposição entre o a necessidade de autos, necessidade de home, né? O Aurélio, acho que eventualmente pode falar isso sobre isso com mais propriedade, mas uma coisa que depois circulando aquele material ali com as outras pessoas ficou claro é que assim existe o interesse da gente ter um ciclo mais longo de acompanhamento dos assets, porque, por exemplo, um imóvel ele não muda radicalmente suas características, né? Então ele pode passar de uma mão para outra de entre clientes. Então a gente tem oportunidades no acompanhamento da história desse imóvel também, assim como era um desejo do Lucas ter esse acompanhamento do que acontece com o veículo ao longo do da vida dele, mesmo que ele passe por diferentes diferentes mãos, né?

  
  

### **00:06:52**

  

**Ricardo Forcano Garcia:** Pero por iso,

**Eduardo Maçan:** Então essa foi uma das coisas que a gente trouxe pro para essa conversa.

**Ricardo Forcano Garcia:** por iso me exato por iso o meu punto é que o primeiro é entender

**Aurelio Saraiva:** M.

**Ricardo Forcano Garcia:** o backlock de neides de cada producto, de todos os productos entendendo todo ese backlock ahí vamos a encontrar esas oportunidades de cosas com entre priorizar y luego vamos a cosas específicas de cada uno productos no debería audar prior

**Eduardo Maçan:** Perfect.

**Ricardo Forcano Garcia:** Damos Aurelio.

**Aurelio Saraiva:** Tá assim, eh, o meu racional foi um pouco um pouco diferente da dessa linha aí, tá? assim, eh, eu pensei o que que a gente vai poder, pelo menos é o que eu que eu tinha entendido também, tá, Ricardo,

**Ricardo Forcano Garcia:** Sì, sì.

**Aurelio Saraiva:** o que que o que que a gente pode fazer em termos de evolução de componentes assim mesmo, eh, com olhar, olha, eh, como que eu acelero o home quando a gente começar e ao mesmo tempo, né, como que o beneficio, acreditas, né? Mas assim, uma uma prioridade assim, o que que seria eh importante paraa gente conseguir acelerar home depois quando a gente começar a iniciar, né, e não começar com um componente, né, que eh tem zero conexão com com o home, porque no final do dia, quando começar eu não vou conseguir acelerar o que eu preciso, sabe?

  
  

### **00:08:07**

  

**Ricardo Forcano Garcia:** Hm.

**Aurelio Saraiva:** Então, eh, muito nessa nessa linha, tá?

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** E aí eu tinha olhado aqui basicamente três componentes, né,

**Ricardo Forcano Garcia:** Mhm.

**Aurelio Saraiva:** eh, em si, que era no caso asset, né, apesar de asset, né, eh, ser o mesmo componente para alto e para imóvel, né, eh são dois muito completamente diferentes, apesar de que assim é muito difícil eu evoluir, dizer que eu vou evoluir alto, né, em asset e dizer que vai ser compatível com o homem. É bem difícil, né? Eh, só que é um cenário que a gente precisa evoluir, que é todo a questão de gestão de portfólio de de imóvel também, né? E o outro é eh validação automática, que é uma coisa que a gente não tem em home, né? Que são coisas que a gente precisa evoluir aí pra gente conseguir acelerar, sabe? Porque se a gente não consegue fazer validação de matrícula, validação de laudo,

**Ricardo Forcano Garcia:** Угуm.

**Aurelio Saraiva:** validação de certidão, né, a gente não consegue sair. Eu vou sempre ter uma esteira manual, vou ser sempre uma esteira baseada em pessoas, né?

  
  

### **00:09:09**

  

**Aurelio Saraiva:** E o terceiro item aqui é pers, né? Hoje a gente não tem um conceito dentro daquele dia que o Sérgio vem comentando bastante, né? Sobre a renda familiar, né?

**Ricardo Forcano Garcia:** Угуm.

**Aurelio Saraiva:** como é que eu cruzo eh internamente na nossa base de dados quem que é quem que é a esposa, quem que é o filho, quem que é, sei lá, vizinho aqui e determine, olha, a renda dessa família aqui é de X.000 por mês, né? Então esse basicamente é o o meu a minha margem de de empréstimo, né, no caso de financiamento que essa pessoa tem, né, e não só isoladamente sobre o concente dela, né? Então são algumas coisas que a gente precisa aqui, tá? Eh, o renda familiar é o único que que impacta basicamente a crises inteiras, sabe? Eh, quer dizer, alto fim, né? Auto fim, auto equity, impacta drasticamente aí, porque a gente tem esse esse cenário ali também consignado,

**Ricardo Forcano Garcia:** H

**Aurelio Saraiva:** eh, um modelo um pouco diferente, mas aqui seria um componente que a gente precisaria evoluir bastante aí, tá?

  
  

### **00:10:11**

  

**Aurelio Saraiva:** Ло.

**Ana Lucia:** Não, eu só ia perguntar se de fato esse é o alinhamento. Só voltando a alguns passos,

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** a se de fato a gente vai focar em evoluir componentes pensando em componentes que são cross, mas para atender necessidade de home equity ou se a gente deveria olhar nesse momento coisas que são um pouco mais cross, mesmo que essas coisas nesse momento não vão não acelerem diretamente home equity.

**Ricardo Forcano Garcia:** Sì,

**Ana Lucia:** Fácil.

**Ricardo Forcano Garcia:** no è o tema principal, antes slides Aurélio que mostrar sobre

**Aurelio Saraiva:** É, não, eu ia comentar, mas era mais esse ponto aqui, mas eh mas daí é vamos seguir só com esse aqui,

**Ricardo Forcano Garcia:** OK.

**Aurelio Saraiva:** tá?

**Ricardo Forcano Garcia:** Então, qual é a minha visão? Temos duas visões, duas visões diferentes, não? Uma visoe é transversal, não? Eh, si esquecemos por un segundo sobre ese planeamento de comenzar agora home equity, etcétera, eh, pensamos só na plataforma, eh, pensamos só na arquitectura de componentes qual seria o backlock dos componentes core, de asses, de trust, etcera frente que seranto un backlock pensando en toda créditas todas as vi todos os productos cada uno deles terides diferentes, algunas pocas puen ser comuns, otras no etc.

  
  

### **00:11:46**

  

**Ricardo Forcano Garcia:** Con esa visitas como un todo, qual seria o backlock dos componentes cor da plataforma? Esa é uma visra visu vertical por produto, não?

**Eduardo Maçan:** M.

**Ricardo Forcano Garcia:** Qu? as necessidades que temos pendentes en autoequity, quais son as necessidades dos componentes core que temos pendentes em home equity que você agora mesmo mostrou e o mesmo para autofim, para consignado, etcétera, non? Então, a minha visão entre esas do visões é que o primeiro máis importante debería ser a primeira visão, no? Que o que queremos ter una visão de plataforma, non? Porque senón sempre vamos un poco por detrás. con solu óptimas con visão vertical do produto, não? que agora temos já temos uma parte importante desenvolvida dos componentes e dado para ir completando. Eu partiria cono de plataforma de componente cross de créditas como um todo. Qual é o backlock e como priorizar? Dito iso, como segunda eh visão de priorização,

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** se temos ya elementos que ya no son tan comuns ou que ya no son tan claros na priorização de créditas como un todo e temos que escolher por producto ahí que podemos priorizar home equity para no perder estos meses sin facer traballo para ir avanzando un poc que é o que está mais atrasado agora mesmo, não?

  
  

### **00:13:25**

  

**Ricardo Forcano Garcia:** No sé si me si se me explique un po un un puzle no queem que encar visa cross viso vertical resumo si ven diferente vamos a falar una conversa

**Eduardo Maçan:** Acho que faz muito.

**Ricardo Forcano Garcia:** aberta na actual dar prioridade avisado cross avisado transversal depois aviso vertical de produtos dar prioridade a home equity

**Aurelio Saraiva:** Uhum. É, eu eu concordo, né? Mas eu só trazendo um histórico aqui, tá? Eh, eh, na acredit muito mal feito, tá, Ricardo, quando a gente pensa em evoluir componentes de plataforma antes de uma necessidade de negócio logo em seguida para conectar, sabe? Então assim,

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** eh eh eh então assim, a gente sabe que tem um monte de evolução para fazer, mas se eu não tiver uma iniciativa de negócio, é uma iniciativa de produto logo em seguida pra gente conectar aquela solução, aquela alteração em si, né, a gente fez um componente que a gente talvez ou a gente evoluiu uma feature que talvez nunca vai ser demore para ser priorizado, ou seja, vai ficar no esquecimento até um tempo.

  
  

### **00:14:39**

  

**Aurelio Saraiva:** Então por isso que é assim, eu tô tentando casar aqui, é o que que eu tenho necessidades, né? eh, olhando um horizonte de curto prazo, não o horizonte de médio prazo, né? Ou seja, que existe possibilidade muito alta da gente priorizar, né? Eh, eh, em termos diferentes de negócios. Eu acho que esse que a gente precisa conectar só, tá?

**Ricardo Forcano Garcia:** Sì.

**Aurelio Saraiva:** Então assim,

**Ricardo Forcano Garcia:** Não, não.

**Aurelio Saraiva:** a gente tem muita coisa,

**Ricardo Forcano Garcia:** Eu Non,

**Aurelio Saraiva:** mas é muita coisa fica lá parada que ninguém usa, né?

**Ricardo Forcano Garcia:** eu entendo o punto. Eu entendo o punto. Esse risco existe. Má, eu estaba pensando que por un lado como traballamos bastante este ano en arquitectura nova de autoequity, en arquitectura nova de seguros, viñamos con esa arquitetura previa eh en consignado, no? es que agora eh consignado,

**Aurelio Saraiva:** Quase grav.

**Ricardo Forcano Garcia:** etcétera.

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** Eu acho que temos bastante visibilidade de cosas que de facto son necesarias en esos productos que podríamos desenvolver con certeza de que van a ser usadas, ¿no?

  
  

### **00:15:41**

  

**Ricardo Forcano Garcia:** E logo no caso de home equity o problema que non vamos a ter avisado de negocio pronto porque é un traballo pendente a Rebeca que traballar e o serio ten moita dúbida de qual vai ser ese novo proceso de como facer home equity estamos un momento de repensar por completo o proceso da estera de home equity iso vai tomar un tempo e tal se ficamos pendente de iso non vamos a avanzar nada non si é una mistura de todo o que estamos falando, na verdade. E por iso, tal vez sendo prácticos, o mellor éender un pouco todo backlock, o que é cross, o que é por produto etcera e ter alguna conversa de priorização focada en revisar o backlock juntos, no?

**Eduardo Maçan:** O meu ponto, acho que chove um pouco no molhado com o que o Aurelio comentou, que por exemplo, uma algumas coisas que a gente que eu tenho na minha cabeça,

**Aurelio Saraiva:** Что?

**Eduardo Maçan:** que a gente tem diferenças de versão de uso da de diferentes componentes ali. Eh, o, por exemplo, é consignado ainda, eh, tá bem em linha com todos os componentes, mas não usa o orquestrador.

  
  

### **00:16:56**

  

**Eduardo Maçan:** Então a gente tem um backlog ali de adequação da empresa, das pontas com isso que a gente construiu no centro, né? Eu acho que assim,

**Ricardo Forcano Garcia:** H

**Eduardo Maçan:** como é que a gente também colocaria essa priorização uma vez

**Ricardo Forcano Garcia:** entrar dentro da vis vertical de produto porque un tema específico de consignad

**Eduardo Maçan:** e de home e auto fim, por exemplo, também tem esse percento.

**Ricardo Forcano Garcia:** seria secundario a comenzar a ter algitando un pouco e eu continuaria pensando en priorizar primeiro avisar o cross dos componentes mais ou na linha do Aurélio focando en aquel aquele backlock de desenvolvimento cross dos componentes que temos certeza não eh não entrar em coisas que são muito especulativas ou que ainda não temos definizado o negócio etcera no Eh, elo. Luego ya entrar verticalmente por producto dando prioridad home equity, no? Ahí mismo focando entendo que o que vos feis Aurelio escoller esos tres puntos que temos bastante certeza que vamos a precisar en cualquier caso, non?

**Aurelio Saraiva:** Uhum.

**Ricardo Forcano Garcia:** independentemente de como repensemos a esta noal

  
  

### **00:18:19**

  

**Aurelio Saraiva:** Sim.

**Eduardo Maçan:** Acho que a partir de

**Ricardo Forcano Garcia:** a mi sugerencia ser eh por qué no traballamos sobre esos tres componentes persones eh eh o backlock e temos o acima da mesa eh distinguendo o que é desenvolvimento de feitos que poden ser cross product de fatíf una primera proposta de priorizes e revisar prima semana

**Ana Lucia:** Tem um ponto que Maçã vem trazendo bastante também. E olhando as demandas que o Maçan compartilhou com a gente hoje cedo, eu fico com a impressão de que também seria bom a gente pelo menos colocar na pauta a questão de accounts.

**Eduardo Maçan:** Levante

**Ana Lucia:** Eu vi que tem muita questão ali em estratégia de returning repetition. Eh, e eu acho que a gente não ter o domínio de accounts bem resolvido pode trazer impacto nessa visão da estratégia do return e do repetition. Não, pra gente sair fazendo, mas acho que só pra gente colocar lado a lado com todos os outros temas e definir,

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** Sì, sì,

**Ana Lucia:** sabe?

**Ricardo Forcano Garcia:** concordo. Concordo 100% es un tema

  
  

### **00:19:42**

  

**Eduardo Maçan:** E e até porque isso tá muito próximo de Persons na minha opinião, né? E e a gente tem essa necessidade de segurança. Eu acho que isso tudo eh encaixa nesse mesmo tema de da visão, entre aspas, 360 do nosso cliente final. Так.

**Ricardo Forcano Garcia:** perfetto.

**Aurelio Saraiva:** Tá? Eh, não, eu acho que faz sentido também. Eh, aí eu só trago um outro ponto de preocupação, tá? O quanto que a gente tem mapeado o discover desses pontos, sabe? Eh, porque assim, a gente tá falando de dois meses e três meses, sabe? Mas eh se o time depende de alguém de produto, fazer o descobro e tudo mais, ele vai ficar um mês parado sem fazer alguma coisa, porque o time tem que definir, sabe? Essa questão de account é um exemplo também bem clássico, é um problema latente, mas não é um problema técnico, é um problema de negócio,

**Ricardo Forcano Garcia:** Yeah.

**Aurelio Saraiva:** né? Claro, a gente faz parte do negócio aí, mas é um problema de definição estratégica de como a gente opera, sabe?

  
  

### **00:20:40**

  

**Aurelio Saraiva:** A a mesma coisa asset ali pra gente evoluir, sabe? A gente precisa evoluir asset também, né? Só que eh a gente não tem uma visão clara do que que a gente tem que evoluir. A gente sabe que a gente tem que evoluir, né? E aí eu trago outros exemplos aqui,

**Ricardo Forcano Garcia:** Sì.

**Aurelio Saraiva:** renda familiar também, né? A gente também tem. Só que em nenhum momento a gente parou para definir qual que seria a solução. Então, Só o time de engenharia por si só não consegue resolver nenhum desse sistema sozinho, né? Ou seja, vai precisar de alguém de produto que de eh avance com descover, mapeamento de negócio, né? Para então o time começar executar, não é o não é o nosso gargalo hoje em dia, né?

**Ricardo Forcano Garcia:** Sì, sì, sì. Totalmente.

**Aurelio Saraiva:** Então eu trago só esse ponto aqui de de de dúvida, como é que a gente opera, né, aqui no no daqui paraa frente.

**Ricardo Forcano Garcia:** Exacto. No estaba pensando que na verdade estos temas son dos temas má estratégicos da créditas de definir porque son temas cross e son definições de negocio mo estratégicas, non?

  
  

### **00:21:37**

  

**Ricardo Forcano Garcia:** Claro, estaba pensando se tal deberíamos marcar algunas reuniónes inclusive con o Sergio Fábio para conversar sobre iso, non? Tal vez depois do Imperson,

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** podemos marcar aí a semana seguinte una sá para falar do tema de eh a parte de familiar, não? A semana seguinte outra són para falar de o tema de account. Eh, ter aí tro conversas, una cada semana o así. Eh, nós serio, paraente Fabio, para ter alguna pessoa tambén especificado negócio e masuki parte produto e ter esas conversas para ter una primeira defini son complexos abertos que va estar o time de produto traballando en eles va difícil que a una definiciara que luego vamos aí conversas posteriores de repensarlo tudo algo, não sei, talvez podemos ir un poco algo no sé que

**Aurelio Saraiva:** Eh, para mim faz sentido. A gente acelera algumas conversas aí com com o Sérgio, principalmente porque, eh, tem muita coisa que tá na definição do conceito dele, né? Eh, do que que ele quer trazer sobre renda familiar, né?

  
  

### **00:23:03**

  

**Aurelio Saraiva:** Eh, e aí eu queria propor uma outra alteração, porque assim, a gente tem três pessoas hoje que estariam dedicadas, né? Aí eu nem falei isso com maçã também, tá? Eh, a gente tem três pessoas que estaria dedicadas a a à nova arquitetura de homect, né? Enquanto a gente não tem essa definição do que que é o backlog, tá? Eh, por exemplo, o Renato, né, o Felipel, ele já me procurou hoje que ele tava meio perdido ali, o time tá meio perdido porque ele não sabe exatamente o que que vai ser na semana que vem ou no mês seguinte, né? Eh, e assim, e eu não consigo nem dizer para eles qual que o que que a gente vai evoluir aqui.

**Ana Lucia:** Nossa,

**Aurelio Saraiva:** Eu não tenho definição.

**Ana Lucia:** eu tô cheio de coisa para ele fazer,

**Aurelio Saraiva:** É,

**Ana Lucia:** então.

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** então eu queria eu queria eh propor pra gente pegar essas três pessoas e colocar para acelerar o que tá pendente do backlog de autoet, né, e de reestruturação, né, ou seja, acelerar lá o que o que a gente precisa desenvolver, né, eh enquanto a gente tá pensando aqui qual vai ser o backlog, né, porque eu acho que é complicado a gente ficar pensando e o time lá procurando coisa para fazer.

  
  

### **00:23:59**

  

**Aurelio Saraiva:** fazer sem uma estratégia clara.

**Ricardo Forcano Garcia:** Totalmente total traballar na parte de seguros

**Aurelio Saraiva:** Eh, seguros é complicado.

**Eduardo Maçan:** Acho que é um pouco mais tem essa barreira da stack,

**Aurelio Saraiva:** Eh

**Ricardo Forcano Garcia:** Ja.

**Eduardo Maçan:** mas eu o que a gente fez até agora Agora, Aurélio, a gente pegou justamente esses tópicos aqui de de home, né, de gap, e a gente colocou essas pessoas para estudarem e proporem, né, essa questão da do dos campos de home que não existem hoje em assets e da dos gaps de LAN pra gente ter mais de um proponente. Não sei,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** a menos que você ache que a gente precise dar um passo atrás e tentar olhar pra renda familiar de uma maneira mais ampla, porque ela é um agregador de persets no final das contas,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** né?

**Aurelio Saraiva:** É,

**Eduardo Maçan:** Eu não sei.

**Aurelio Saraiva:** eu é eu acho que essas atividades que eles estão fazendo estão olhando para pra migração de da da esteira de homect ainda, sabe? Por mais que seja um descover, né?

  
  

### **00:24:58**

  

**Aurelio Saraiva:** E assim, na verdade, eles estão fazendo algo que não vai ter, não vai ter utilidade no no curto prazo.

**Ricardo Forcano Garcia:** Exacto. Paremos iso. Paremos iso. Porque a miña visa benisal era que comezara a traballar a parte de componentes, mas como estamos falando que aínda non temos clareza de que traballo quemos facer de componentes, iso va a tomar unas semanas, euo que o mellor es movementar a autoe equity, acelerar autoe equity a mellor decisión que podemos tomar agora.

**Eduardo Maçan:** Perfeito.

**Ricardo Forcano Garcia:** Acelerar autoe equity a mellor seria acelerar seguros, mas entendo que iso não é factível, pois então vamos a acelerar autoequity.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Eu vou dar uma olhada. Mas eu vou dar uma olhada se a gente não conseguiria fazer algum caminho para ajudar seguros, porque tem muita coisa acontecendo por fora da da arquitetura atual, né? A gente tá falando ali de sinais, a gente tá falando ali do CRN. Eu vou tentar explorar esse caminho também. Yeah.

**Ricardo Forcano Garcia:** Então resumo ser que paren de traballar para home equity desde mañá cero traballo autoequity HomeEquity Eh, então, eh a prioridade seria na medida do possível movementar a arquitetura de seguros prioridade número um, arquitectura autoequity prioridade número do e factory sales de home equity prioridade número tr ok para mim essa é um pouco ordem de prioridades.

  
  

### **00:26:31**

  

**Eduardo Maçan:** Perfeito.

**Ricardo Forcano Garcia:** E paralelo vamos a facer esas conversas para entender mellor que precisamos desenvolver nos componentes e má como va a tomar un tempo ir traballando en esas ras prioridades nas próximas semanas e no ficar parados Ok.

**Eduardo Maçan:** Tá, eu vou eu já vou então fazer o seguinte, eu já vou fazer providenciar essas movimentações dessas pessoas para auto equity e tentar levantar se a gente consegue Pr. algum alguma dessa capacity em seguros, mas ah, eu acho que o mais imediato ali, o mais óbvio é realmente alto.

**Ricardo Forcano Garcia:** Se em seguros no posíbel també podemos son tres pessoas movimentar dois autoequity e uma ai factory sales de home equity estamos comando agora de quer una

**Eduardo Maçan:** Hum.

**Ricardo Forcano Garcia:** podia serra possibilid no si meter tres

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** enquity tal vez demasiado

**Eduardo Maçan:** É, são dois, na verdade, né? Porque um deles é compartilhado, que é o Felipell, que conversou com Aurélio, e mais duas pessoas.

**Ricardo Forcano Garcia:** OK.

**Eduardo Maçan:** Uma terceira pessoa a gente ia movimentar de altos para dentro desse time e a gente desfez essa movimentação porque a gente desperiorizou.

**Ricardo Forcano Garcia:** Bueno, vocês como van,

**Eduardo Maçan:** Então a gente tem prefeito

**Ricardo Forcano Garcia:** non? Mas a euo que a prioridade está clara e é un pouco que fixemos iso que a mellor forma práctica de facer, non?

**Eduardo Maçan:** combinado. M.

**Ricardo Forcano Garcia:** Má desde o punto de vista de backlock de componentes, eh, eu vou poder viar a inerson como vocês e então mais poden poden traballar ves no comité deería a próxima semana e e enalquer caso poden ir marcando no mínimo un par de conversas, no a seguinte inerson siguiente bloquear una hora con serio,

**Aurelio Saraiva:** Ok.

**Ricardo Forcano Garcia:** Fabio, eora hora sigiente con mesmo grupo e aproveitar esas duas horas, una para renda familiar e outra para o que sea, no tema de assets ou tema de account como vocês vean, non? E así vamos avançando, não? Ok. Perfeito.

**Ana Lucia:** Ok, valeu. Tchau. Tchau.

**Aurelio Saraiva:** Ciao.

**Ricardo Forcano Garcia:** Um abraço. Tchau.

  
  

### **A transcrição foi encerrada após 00:29:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
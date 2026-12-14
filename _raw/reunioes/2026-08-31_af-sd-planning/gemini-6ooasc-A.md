# **ð Observações**  

 ago. 31, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjA4MzFUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?usp=drive_web&tab=t.ye4cypbj49fe) 

  
  

### **Resumo**

A reunião abordou desafios de adoção do Harness, ajustes em fluxos de desenvolvimento e metas estratégicas para otimização.  
  
**Desafios de Adoção Harness**  
O time analisou o baixo uso do Harness frente à alta adoção de inteligência artificial. Decidiu-se renomear comandos conflitantes para eliminar sobreposições com outras ferramentas de desenvolvimento.  
  
**Refinamento de Fluxos Operacionais**  
Foram discutidas limitações em fluxos de pesquisa e a necessidade de controle manual sobre alterações automáticas. A equipe buscou padronizar configurações de revisão para reduzir o retrabalho técnico.  
  
**Alinhamento de Design System**  
A atualização do sistema de design na versão 1 aproxima-se da conclusão com foco em futuras métricas. Estabeleceu-se uma nova missão estratégica para democratizar o fluxo de prototipação.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Fluxo de pesquisa pré-card no Gira** A equipe discutiu a criação de um fluxo ou comando de descoberta (ex: 'barra-discovery') para pesquisas que antecedem a criação de cards no Gira, mas a implementação ainda requer mais definição.

  

## **Alinhada**

  - **Renomeação dos comandos do Harness** O time decidiu repensar e renomear os comandos do Harness para evitar conflitos de nomenclatura com outros plugins como o Cloud Code, visando tornar o uso mais intuitivo e evitar erros de execução.
  - **Priorização da assertividade sobre velocidade** A equipe definiu como diretriz priorizar a assertividade e qualidade das entregas da IA em detrimento da velocidade de geração de código, focando na educação dos usuários sobre as melhores práticas.
  - **Skill para configuração de ferramentas de review** Ficou definido o desenvolvimento de uma funcionalidade no Harness para configurar e padronizar ferramentas de revisão (como Code Rabbit ou Shi) no ambiente de código do usuário.
  - **Controle de autonomia no Autofix** Foi decidido implementar um parâmetro opcional nos comandos do Harness para que o desenvolvedor possa optar entre a execução autônoma ou um modo de verificação passo a passo com relatório de decisões.
  - **Adoção de missão para democratizar prototipação** O fluxo de prototipação será democratizado como uma missão estratégica para o time, visando otimizar o ciclo de desenvolvimento e o fluxo de downstream.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves\] Apresentar Harness: Organizar e conduzir a primeira sessão prática hands on na próxima quarta-feira para apresentar o Harness e seus casos de uso.
  - \[O grupo\] Revisar Comandos: Repensar e renomear os comandos do Harness para eliminar conflitos com outros plugins e melhorar a usabilidade para os desenvolvedores.
  - \[O grupo\] Configurar Revisor: Definir e padronizar a ferramenta de revisão de código, criando funcionalidades no Harness para configurar automaticamente o Code Rabbit ou Shi.
  - \[O grupo\] Ajustar Autofix: Implementar um parâmetro opcional, como modo interativo ou hit, para exibir relatórios das decisões tomadas pelo agente antes de aplicar alterações automáticas.
  - \[O grupo\] Corrigir Template: Investigar o motivo pelo qual os templates de Pull Request do projeto estão sendo ignorados e assegurar a conformidade com o padrão da empresa.
  - \[O grupo\] Discutir AI Loop: Agendar uma reunião dedicada para discutir a evolução dos fluxos de AI Loop, definindo o uso do Code Rabbit ou Shi.
  - \[Manoel Jose De Freitas Neto\] Corrigir template de PR: Ajustar o preenchimento do Iwatch no template para que funcione corretamente.
  - \[O grupo\] Publicar release: Montar e realizar a publicação da release focada na redução de comentários.
  - \[O grupo\] Implementar escolha de modo: Adicionar uma pergunta no grill sobre a execução da implementação de forma autônoma ou via loop.
  - \[O grupo\] Gerar relatório Autofix: Criar um relatório detalhando todas as decisões tomadas durante o processo de Autofix.
  - \[Manoel Jose De Freitas Neto\] Estudar processo de descoberta: Realizar um estudo sobre o processo de pesquisa e discovery anterior ao cadastro no Jira.
  - \[Daniel Gonçalves\] Agendar reunião AI loop: Marcar uma agenda dedicada para discutir e definir o direcionamento do AI loop.

  
  

### **Detalhes**

  - **Métricas de Adoção do Harness**: O time discutiu a disparidade atual entre a adoção do Harness (25%) e a adoção de IA (93%), estabelecendo como objetivo para o mês de setembro a redução desse gap através de iniciativas educativas e melhorias técnicas ([00:05:57](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.qkd3xqcw7esa)).
  - **\*\*Conflito de Comando \`bar task\`\*\***: Foi identificado que o comando \`bar task\` entra em conflito com o comando nativo do Cloud Code, causando confusão entre os usuários ([00:10:41](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.ihpue3ps2ols)). A equipe decidiu avaliar a possibilidade de renomear os comandos do Harness ou ajustar os prefixos para eliminar essa sobreposição ([00:12:08](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.jjiiay2mh9z9)).
  - **Excesso de Comentários em Código Gerado**: Houve uma percepção de que o código gerado continha excesso de comentários, porém, essa questão foi considerada resolvida por meio de melhorias implementadas recentemente. A decisão foi publicar uma nota de release para informar os usuários sobre essa correção ([00:14:57](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.i0d1mn19vwga)).
  - **Percepção de Lentidão dos Starter Kits**: Foi relatado que desenvolvedores percebem os Starter Kits como lentos em comparação a fluxos tradicionais, o que Manoel Jose De Freitas Neto e Evandro Chimatti de Camargo atribuíram à falta de conhecimento sobre o processo de desenvolvimento e uso efetivo da IA ([00:16:19](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.es0ni1btakdh)). O grupo definiu que a solução será educar os usuários via Open Hands, reforçando práticas como a separação entre as fases de planejamento e execução ([00:21:50](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.w8qi4vwjvksj)).
  - **Configuração de Ferramentas de Code Review**: A coexistência de ferramentas de revisão, como o Copilot e o Cloud Code, gera retrabalho e ruído no processo ([00:24:36](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.roxv8qq0l18f)). O consenso é que o Harness deve permitir a configuração padronizada das ferramentas de revisão homologadas (como Code Rabbit ou Shi) diretamente pelo contexto do código, evitando configurações manuais inadequadas ([00:25:54](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.hymqrew6r7pf)).
  - **Fluxo de Trabalho de Discovery**: A equipe discutiu a dificuldade de usar o Harness antes da criação de um card no Jira, visto que o planejamento e pesquisa ocorrem anteriormente ([00:28:46](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.8bazma40ts7d)). Foi sugerida a criação de um comando \`bar discovery\` ou uma separação mais clara no Harness para comportar essa fase de pesquisa inicial, que difere das atribuições atuais do \`bar spike\` ([00:31:31](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.g1h6xnxphnu6)).
  - **Autonomia e Controle do Autofix**: A funcionalidade de Autofix aplica alterações sem aprovação prévia, o que dificulta o rastreamento de mudanças por parte do desenvolvedor ([00:36:35](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.9m0jfmz42j2h)). Para resolver isso, a equipe planeja implementar uma funcionalidade que permita ao usuário escolher, no início do fluxo, entre rodar o processo de forma autônoma ou solicitar uma revisão passo a passo (modo manual) ([00:40:29](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.olb8blvhwfbq)).
  - **Padronização de Branches e PRs**: Foram relatados problemas com nomes de branches fora do padrão e preenchimento incorreto de templates de Pull Request ([00:44:48](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.i3doyo47avr6)). Aleff Alves Porto confirmou que algumas dessas falhas já foram corrigidas, mas o time continuará monitorando a estabilidade dessas correções ([00:43:13](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.9e7iriz77rv2)) ([00:45:54](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.jidsjqroz67k)).
  - **Gestão de Memória no Cloud**: A suspeita de contaminação de memória entre diferentes projetos foi identificada como uma característica da gestão de memória local do Cloud, e não um erro do Harness ([00:46:57](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.cepuybn9p62p)). A equipe decidiu não realizar alterações no código do Harness, optando por educar os usuários através do Open Hands para gerenciarem suas sessões corretamente ([00:48:14](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.50g7gsmpw73o)).
  - **Priorização de Ações Imediatas**: Para esta semana, a equipe definiu como prioridades a publicação do release sobre a redução de comentários, o aprimoramento das orientações no Open Hands para desmistificar a lentidão dos Starter Kits e o início do desenvolvimento da funcionalidade para permitir ao usuário decidir entre o modo de execução autônoma ou revisada ([00:54:53](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.hgbn1oq79hel)).
  - **Processo de Pesquisa e Melhorias no Harness**: Daniel Gonçalves sugere que o processo de pesquisa de \*discovery\* seja tratado como um épico, proposta que recebe a concordância de Aleff Alves Porto e Manoel Jose De Freitas Neto. Daniel Gonçalves aponta a necessidade de corrigir um bug específico no \*Harness\* que impacta a implementação autônoma, visto que a ausência de "iwash" impede a aprovação de \*pull requests\*. Manoel Jose De Freitas Neto assume a responsabilidade pelo estudo do processo de pesquisa e \*discovery\*, mantendo também suas atividades relacionadas ao \*copyright\* ([00:58:26](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.9dnuuq4fljmn)).
  - **Planejamento do Loop de IA e Status do Design System**: Daniel Gonçalves propõe a criação de uma agenda dedicada para alinhar o direcionamento do \*Loop\* de IA, o que é apoiado por Manoel Jose De Freitas Neto. Karoline Benatti atualiza a equipe sobre o \*Design System\* V1, informando que o projeto está próximo da finalização com apenas duas tarefas pendentes, enquanto outras foram canceladas para compor a V2 com foco em instrumentação de métricas e adoção. Karoline Benatti planeja estruturar o escopo da V2 após seu retorno de férias, que iniciam na próxima semana, logo após sexta-feira ([01:00:19](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.xqyo5di2ye42)).
  - **Performance do Code Rabbit e Uso do Harness**: Karoline Benatti relata que o \*Code Rabbit\* aprovou quatro ou cinco \*pull requests\* de forma autônoma. Durante a discussão sobre o uso do \*Harness\*, o grupo identifica que a ferramenta é robusta para implementação, mas pode não ser a mais adequada para a fase de \*discovery\* e prototipação, onde testes sem o \*Harness\* apresentaram maior agilidade. Karoline Benatti incluiu diretrizes de composição de tela e uso de componentes no \*Lemon Pie\*, o que resultou em melhorias na geração de telas pelo modelo ([01:01:44](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.7gv51hly5hp8)).
  - **Democratização do Fluxo de Prototipação**: Karoline Benatti confirma que testes realizados no \*Figma\* demonstraram que o modelo utiliza corretamente componentes e variáveis. Daniel Gonçalves propõe uma missão macro para democratizar o fluxo de prototipação, englobando o \*Design System\*, visando facilitar o \*downstream\* e agilizar todo o ciclo de desenvolvimento e pesquisa. O grupo entra em consenso sobre esta missão, e Daniel Gonçalves encerra a reunião ([01:03:05](https://docs.google.com/document/d/1jTUytdB-QYyeIgHrAVoStgr8p-qnf1bpi1G6ooasc-A/edit?ouid=108913238464406425154#heading=h.hrjh28ldp6zt)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vm6RbWjs4SvdlhjBDtFlDxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 31, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:08**

  

**Manoel Jose De Freitas Neto:** E aí, Dani?

**Daniel Gonçalves:** Opa, beleza.

**Manoel Jose De Freitas Neto:** Beleza,

**Daniel Gonçalves:** Como é que foi de fim de

**Manoel Jose De Freitas Neto:** pô.

**Daniel Gonçalves:** semana?

**Manoel Jose De Freitas Neto:** Tranquilo, velho. Me desculpa até aí o ter tido esse problema aí hoje hoje cedo, cara. A minha esposa é computadora. Ela, o computador dela deu pau. Ela tava começando a fazer um negócio de fechamento aí.

**Daniel Gonçalves:** Ah, não, relaxe. Isso aí tem dia que é improviso mesmo.

**Manoel Jose De Freitas Neto:** Aí foi meio zoado da minha parte, mas estamos aqui já tranquilinho. E o seu como é que foi?

**Daniel Gonçalves:** foi não fiz nada excepcional, eu acho Achei excelente esse não ter feito nada.

**Manoel Jose De Freitas Neto:** Entendo, entendo. Sei como é que é

**Daniel Gonçalves:** É calor para caramba, velho.

**Manoel Jose De Freitas Neto:** aí. Tá, velho.

**Daniel Gonçalves:** Tá aqui tem um aqui é cerrado, né? A bioma,

**Manoel Jose De Freitas Neto:** Uhum.

**Daniel Gonçalves:** só que tem um microclima aqui, porque tem uma indústria bem grande de cana de açúcar, produz etanol.

  
  

### **00:01:45**

  

**Daniel Gonçalves:** Tipo,

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** é sei lá quantos milhões de hectares e tem uma cidade muito perto aqui que também tem uma usina lá gigante. E aí, tipo, é, são fazendas que conectam cidades assim, tipo, é muito grande. Aí parece que criou um microbioma na região, sabe?

**Manoel Jose De Freitas Neto:** Sei.

**Daniel Gonçalves:** Eh, e parece que a cana de açúcar,

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** apesar da ser planta, né, parece que ela suga muita coisa do solo. E quando a vegetação ela é muito

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** eh de uma coisa só,

**Manoel Jose De Freitas Neto:** Угуm.

**Daniel Gonçalves:** aí parece que dá um monte de problema. Aí, tipo, tem lugar que chove e a chuva não chega aqui. Aí é na época de às vezes de noite tá frio e de dia tá frio assim, 13º, 14 e de dia tá 33, 34. Então a parada tá meio deserto assim,

**Manoel Jose De Freitas Neto:** Caramba,

**Daniel Gonçalves:** sabe?

**Manoel Jose De Freitas Neto:** tem.

**Aleff Alves Porto:** Hello.

**Daniel Gonçalves:** Opa.

**Aleff Alves Porto:** Alô,

**Manoel Jose De Freitas Neto:** E aí, mano?

**Aleff Alves Porto:** meus queridos.

**Daniel Gonçalves:** Só que eu achei bom que eu, vocês lembram do Top Gear, joguinho do Super Nintendo?

  
  

### **00:03:12**

  

**Daniel Gonçalves:** Eu descobri um ali que é uma releitura dele, só que é mais atual, só que ainda um gráfico mais arcade assim,

**Manoel Jose De Freitas Neto:** Ô, eu sei, eu sei o que você tá falando.

**Daniel Gonçalves:** que é o Horizon

**Manoel Jose De Freitas Neto:** É muito bom. Já, já joguei.

**Daniel Gonçalves:** X.

**Manoel Jose De Freitas Neto:** Bom

**Daniel Gonçalves:** Aí eu invernei nele ontem,

**Manoel Jose De Freitas Neto:** demais.

**Daniel Gonçalves:** tipo mais do que eu gostaria de de admitir assim. E aí? Evandro beleza?

**Evandro Chimatti de Camargo:** É, é só um minutinho.

**Manoel Jose De Freitas Neto:** E aí, velho?

**Daniel Gonçalves:** Parece que tem dois, né?

**Manoel Jose De Freitas Neto:** Tem,

**Daniel Gonçalves:** Eu tô jogando,

**Manoel Jose De Freitas Neto:** tenho dois. Tenho dois.

**Daniel Gonçalves:** eu tô jogando um aí depois se eu gostar mesmo, talvez eu pego dois.

**Manoel Jose De Freitas Neto:** assim incrivelmente foi mais um ou dois eu não peri não,

**Daniel Gonçalves:** O dois tá muito melhor.

**Manoel Jose De Freitas Neto:** mas é é uma evolução assim o um ele era de uma ele foi criado por um

**Daniel Gonçalves:** Ah.

**Manoel Jose De Freitas Neto:** startup por uma empresa de jogo brasileiro aqui quem eu acho que dois já foi criado por outra pessoa para outra empresa que essa empresa comprou essa empresa de jogo.

  
  

### **00:04:44**

  

**Manoel Jose De Freitas Neto:** Eu não sei se tem o mesmo apelo do um, sabe?

**Daniel Gonçalves:** Hum.

**Manoel Jose De Freitas Neto:** Isso é mais comercial, porque o é maneando muito, muito handwrit, né? Muito mão, muito coisa da mão. Realmente uma homenagem,

**Daniel Gonçalves:** Sim,

**Manoel Jose De Freitas Neto:** né? Bonito. Legal.

**Daniel Gonçalves:** ele tem uns DLCs, né, que eu nem mexi ainda também.

**Manoel Jose De Freitas Neto:** Pô, já joguei de Fusca,

**Daniel Gonçalves:** Mas então é por isso,

**Manoel Jose De Freitas Neto:** velho.

**Daniel Gonçalves:** velho, porque eu já vi na escadinha nos carros ali. Então foi brazuca mesmo que fez.

**Manoel Jose De Freitas Neto:** Oi, brasileiro. Brasileiros.

**Daniel Gonçalves:** Galera, acho que a gente pode começar. Carol deu aceite, mas a gente ver se ela chega aí.

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** Eh, eu vou compartilhar a tela, mas eu vou usar o mesmo miro também que a gente usou para pro brainstorm, pra gente trocar uma ideia sobre iniciativas aqui. Eh, igual eu comentei na eh toda semana passada, eh, tem uma métrica aí que a gente visa perseguir, né, que é a adoção do Harness.

  
  

### **00:05:57**

  

**Daniel Gonçalves:** Inclusive, eu marquei uma primeira agenda Ainda eu ia marcar essa semana, mas eu achei que ela ficou em cima da hora. Eh, marquei pra quarta que vem um hand zone pra gente apresentar harness ali pra galera. Aí dá tempo também da gente montar o o que que a gente quer de fato apresentar ali, talvez trazer uns cases e afins. Eh, só que a primeira de muitas, né? Tipo, vai ser uma periódica ali bem educativa mesmo. Eh, só que é isso, né? Tipo, então tem essa métrica aqui, né? A gente terminou sexta-feira, a gente tava com 25% de adoação do Harness contra 93% da doção de IA. E o que a gente tem para setembro, tipo, essa semana é mais o mês de setembro, é reduzir esse gap da adoção de A versus adoção do Harnes. Aí para isso, além do papel educativo ali, eu vejo que também existem melhorias. Algumas a gente já tá mapeadas, algumas a gente já até fez, outras a gente ainda tá, talvez a gente tenha que ver, estudar como fazer e tal. O que eu fiz aqui, que tá nesses sticks rosas, eh, foram ou inputs que a gente trouxe no canal ali, que a gente já discutiu, ou em alguma daily, alguma retro.

  
  

### **00:07:22**

  

**Daniel Gonçalves:** Eh, quando eu conversei com o pessoal de benefícios, foi peguei inputs deles também. eh outras pessoas ali eh da Trib de Channels, que é Aisition, App Communication, com a ING também ali com plataforma. Eh, então assim, acho que a gente podia usar uma parte aqui, usar de novo uma matriz de impacto versus esforço aqui também. Eh, eu coloquei aqui também, depois a gente muda as cores, mas eh algumas coisas a gente já sabe que tem que ser feita e a gente pode colocar como história. Outras a gente teria que são mais hipóteses, a gente não tem muita certeza ali se aquilo é aquilo mesmo. A gente tem que pensar diferente. Aí spikes pra gente estudar e pensar em pontos de melhoria. Eh, outro ponto que eu não sei se a gente consegue rodar tanto em paralelo, mas talvez a gente consegue com apoio do Evandro, eh, que tipo aquele ponto lá dos AI Loops, né? Tipo, a gente tem aquela aquele ponto ou Code Rabbit ou Shi. E a gente tem eh entendido bem mais que é o Xi ali talvez a ferramenta mais que a gente entende ser mais efetiva pra gente, para Code Review e afins, mas é tipo uma segunda iniciativa ou eh frente que a gente poderia atacar também é continuar com os AI loops ali, né? pra gente deixar esse fluxo mais redondinho ali, eh, seja com Code Rabbit ou com Shi.

  
  

### **00:09:01**

  

**Daniel Gonçalves:** Mas eu acho que é bom a gente discutir os assuntos separadamente. Primeiro a gente fala do das melhorias do Harness, depois eh havendo tempo, a gente pode discutir aqui também ou a gente marca até uma agenda dedicada para olhar pro AI loop e também a gente eh olhar pontos ali de evolução do design system aqui que a Carol chegou. Eh, eu acho que alguns pontos de melhorias do Harners podem ser efetivos também pro design system, então a gente pode discutir em cima disso. Eh, mas eu queria ver se a gente montasse a plan com base nisso. Eu queria entender vocês se vocês acham que é um caminho ou tem outra sugestão.

**Manoel Jose De Freitas Neto:** as coisas.

**Aleff Alves Porto:** Podemos seguir dessa maneira aí e analisando os CADs, né?

**Daniel Gonçalves:** Boa. Então, começando aqui, eh, acho que eu vou passar um por um e a gente vê se faz sentido ou não. Se fizer sentido, eu passo ali para baixo e a gente, eh, claro que daqui a gente vai refinar também, né? Tipo, o que que de fato a gente vai fazer e afins. Eh, a primeira aqui, o barra tesc. Eh, isso aqui foi o Zaka, Leandro, Zacarias e a Satia. Um, eu tinha trocado ideia com eles. Aí eles falando, ah, o barra tesque ele tá duplicado entre COD Code e o harness.

  
  

### **00:10:41**

  

**Daniel Gonçalves:** Tem o barra tesque do harness e tem o barra tesquec do do cloud code ali, que é um nativo e sem override, priorizando o comando errado. Isso aqui é aquele ponto, tá? Tipo, às vezes a a gente o dev pede pro cloud code implementar alguma coisa e o cloud code ele decide invocar o barra tesque, seja do Harness ou o outro. Eh, não sei quão frequente é isso. O Guafins, eu acho que o vai lá e faz, ele resolve essas coisas também, porque não tem que preocupar com barrates eles mencionaram e na verdade a Ing acho que comentou alguns pontos de override de comandos também. Eh, aí o que vocês acham que faz sentido? Isso aqui pode ser mau uso que a gente poderia explicar em em agendas e afins?

**Manoel Jose De Freitas Neto:** Pô, velho, não é que tá duplicado. Acho que o nome, nosso, o nome do nosso comando podia ser diferente, porque um é barra tesquec e o outro é barra tesques. E o quando é o nosso sempre vai ter o prefixo do harness primeiro, do plugin primeiro. Então,

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** tem que entender o tem que entender o o e o barrates ele é um comando do cloud para ele ver as tarefas que tão que o cloud tá rodando.

  
  

### **00:12:08**

  

**Manoel Jose De Freitas Neto:** Então são duas coisas diferentes. Eh, talvez a gente tenha que mudar o nome e e entender se o e e aí sim uma coisa e corrigir uma coisa que sim, isso eu já vi. O nosso o Harners, ele não fala o comando inteiro quando ele vai falar alguma coisa. Então, por exemplo, eu rodeio plano normal, bonitinho. Quando ele fala, quando ele indica que o pro usuário que ele tem que rodar o tesque, ele só roda barra tesque. Aí o usuário vai só copiar ali, não vai ver, não vai nada e aí ele vai se perder, de repente ele colocar o nome mesmo do plugin, sabe? Só para ele copiar e colar. Muitas das vezes eu eu já quis fazer isso, só copiar e colar ali e seguir minha vida, mas eu consegui por conta disso,

**Aleff Alves Porto:** É boa falar mais ou menos a mesma coisa aí que a para invocar o comando do plugin, né? Ele tem um um atributo antes ali específico. E sobre isso que você falou aí, mano, eu concordo com você também. Tem eh quando o plan acaba de rodar ali, né? Ele sugere, agora eu chamo o barra tesc, mas ele só fala barra tesque, né?

  
  

### **00:13:20**

  

**Aleff Alves Porto:** Não vale lá o RAR nem CMD. Acho que pode ter uma instrução sim.

**Daniel Gonçalves:** Mas aí ah,

**Aleff Alves Porto:** Agora e sobre o ponto do

**Daniel Gonçalves:** pode concluir.

**Aleff Alves Porto:** nome e eh talvez alterar o nome seja um pouco mais intuitivo pro nosso harness também, sabe? Por ser barra tesque, talvez a galera só dá um barra tesque o primeiro que aparecer ali, eles já invocam ele também, né? E o barra plan também conflite, né? Porque o o cloud também tem o barra plan.

**Daniel Gonçalves:** Aí, nesse caso, se a gente pensar plan, spike, eh, seria momento da gente repensar o o nome dos outros comandos também?

**Manoel Jose De Freitas Neto:** Cara, eu acho que pode ser porque, por exemplo, quando a o nosso principal concorrente, digamos assim, ele não tem conflitos porque que é o superpers, ele não tem conflitos porque ele implementa de forma diferente, né? Então, por exemplo, se o o plan ele tem o grill lá dentro, só que o superpers chama esse mesmo plan, digamos assim, de brainstorm. E o brainstorm do superpers tem o grill e aí ele não conflita. Ele é até mais fácil de ser visualizado pelas pessoas, de ser lembrado, sabe?

  
  

### **00:14:57**

  

**Manoel Jose De Freitas Neto:** Então, de repente podemos pensar em algo desse tipo.

**Daniel Gonçalves:** Boa. Eu vou, coloquei aqui, repensar os nomes dos comandos do Harnet, que a gente engloba várias coisas aí que a gente for falando, passar para verde. Eh, esse aqui eu tô achando que a gente já fez em alguma melhoria. Eh, reviewer processa arquivo por arquivo e estoura o budget de 122 arquivos.

**Manoel Jose De Freitas Neto:** É, eu acho que ess aí não tem nem mais,

**Daniel Gonçalves:** É isso aqui.

**Manoel Jose De Freitas Neto:** velho. Depois que a gente fez o fez lá,

**Daniel Gonçalves:** É depois

**Manoel Jose De Freitas Neto:** né,

**Daniel Gonçalves:** que fez o quê?

**Manoel Jose De Freitas Neto:** depois que a gente fez os lá fez

**Daniel Gonçalves:** Ah, boa.

**Manoel Jose De Freitas Neto:** lá.

**Daniel Gonçalves:** Eh, esse aqui eu acho que a gente fez um PR semana passada, Aleff, excesso de comentários no código gerado, às vezes eh mais comentário do que código. A gente não fez um release sobre isso, né? Mas a gente já fez melhorias disso aí.

**Aleff Alves Porto:** Já eu senti

**Daniel Gonçalves:** Vocês acham que ainda cabe mais boa?

**Aleff Alves Porto:** diferença.

**Daniel Gonçalves:** Vocês acham que ainda cabe alguma coisa aqui em relação a comentários ou tipo, a gente já tá já fez o que precisava ser

  
  

### **00:16:19**

  

**Aleff Alves Porto:** Ah, eu acho que assim, pelo que eu tô vendo aqui,

**Daniel Gonçalves:** feito?

**Aleff Alves Porto:** eu senti bastante diferença já de comentário. É mais entender talvez publicar publicar algo sobre isso e entender se a galera ainda tá sentindo isso, sabe?

**Daniel Gonçalves:** Mhm.

**Aleff Alves Porto:** Mas não vejo mais nada para fazer assim de ação agora.

**Daniel Gonçalves:** Boa. Inclusive eh percepção de que algumas skills starter kit deixam o processo mais

**Manoel Jose De Freitas Neto:** А

**Daniel Gonçalves:** lento. Aqui o Saraiva, ele deu o exemplo do Rodrigo, não sei qual e o Riu. É, preferindo usar um cloud code mais limpo ou plugin próprio em detrimento dos nossos comandos. Só que isso aqui eh foi antes de alguma série de melhorias que a gente fez. Eh, isso aqui, esse papo foi lá tipo dia 15, 13 de agosto, alguma coisa assim. Desde então a gente fez aquelas melhorias nos arquivos MD, eh, essa questão dos comentários também. eh aquelas referências que o Manoel mexeu lá, também a gente fez pós isso, né? Então, eu acho que a gente já fez algumas melhorias para reduzir tempo ali de implementação, mas eu não sei se a gente ainda tem outras ideias mapeadas para aprimorar ainda mais também a o development.

  
  

### **00:17:58**

  

**Daniel Gonçalves:** L.

**Manoel Jose De Freitas Neto:** Pô, eu vou falar uma coisa disso, cara, mas essa, principalmente pelo que você falou, Daniel, que eles falaram que é o sentimento das coisas mais, eh, por mais que a gente tenha, não, por mais que tenha sido antes do nosso, das melhorias que a gente fez, eh, existe o o processo de Isso daí para mim é é falta de conhecimento do do processo do FDD ali, sabe? ou até mesmo de como usar IA de forma efetiva, porque se a gente tá pensando e e para mim isso daí se resolve com o o open house lá que a gente vai fazer, é é um caso muito muito muito importante pra gente pra gente tocar ali, porque você a gente usa o pleno, usa o teste que realmente demora mais para ele ser mais assertivo,

**Daniel Gonçalves:** Ja.

**Manoel Jose De Freitas Neto:** para ver para ele ser mais assertivo e mais efetivo. Então não adianta a gente, poxa, vamos cortar uma porrada de coisa aqui para fazer mais rápido e no final ter 50 coisa para corrigir. Aí isso daí é uma pitalidade que a gente precisa mudar mesmo.

**Daniel Gonçalves:** Sì.

**Aleff Alves Porto:** É, eu concordo com isso também, porque talvez dá impressão de que você tá tá gerando o primeiro comit ali, o código mais rápido, mas será que a entrega tá mais rápida ali com o IA?

  
  

### **00:19:26**

  

**Aleff Alves Porto:** Porque a gente tenta ter o contexto ali para I nem alucinar, né? Então o cara tá lá digitando, tá acordando, tá acordando, talvez ele já aí até se perde ali no ponto. Então pode nesse primeiro momento ter essa impressão. E eu acho que a mentalidade tem que ser assim, pô, a gente vai pôr agentes para fazer, então é meio que assíncrono, né? Então o ganho do fluxo é o quê? Pô, mano, eu tenho uma tesque bem especificada, vou pôr o agente para rodar ali, cara, e eu confio minimamente que ele tá fazendo bem. Nem tanto. Tipo, ah, eu gastaria uma hora, ele gastou 1 hora e meia, mas essa outra hora, essa uma hora aí que você você ganhou, você podia estar fazendo outra coisa, né?

**Manoel Jose De Freitas Neto:** E eu vou eu vou colocar ainda mais um ponto. Não pode. Ô, desculpa, fala aí, fala aí, fala. Não tinha

**Evandro Chimatti de Camargo:** vai falar que agente do Aurélio já é meio que parte dessa desse pressuposto, tá gente? Ele demora mais para fazer as coisas comparado com com Harness SMD ou com superpers, mas ele erra menos, justamente por conta dessas alterações repetidas.

  
  

### **00:20:32**

  

**Evandro Chimatti de Camargo:** Então eu acho que o caminho é esse aí mesmo, até porque o tempo não é assim um recurso infinito, mas é a gente tem mais tempo para dispender do que a gente tem recurso para corrigir. Por exemplo, se a gente pudesse pensar na possibilidade de o dev 6 horas dá um barra, vai lá e faz na tarefa dele, vai para casa, né? Vai lá, as crianças dos filhos dorme, acorda e no dia seguinte tá pronto. Cara, são 16, 14 horas que a gente teve para trabalhar e fazer o que o Dev faria em oito, mas o Dev não teve que gastar um minuto com aquilo. Agora, se ele faz rápido e o Dev tem que ficar perdendo meia hora, 40 minutos, 2 horas para corrigir as cagadas que a gente fez toda hora, a gente tá perdendo o tempo ao invés de ganhar.

**Daniel Gonçalves:** Sim, é assertividade, né? Tipo,

**Evandro Chimatti de Camargo:** É.

**Daniel Gonçalves:** se a gente tiver alguma forma de instrumentar, eh, porque existe um conceito, né, de intense drift, eh, que eu acho que a gente, se a gente tem a tese, que a história ali do gira, né, tipo bater lá no fim, ah, quantas implementações, quantos critérios de aceite foram batidos, quantos cenários foram contemplados ali,

  
  

### **00:21:50**

  

**Manoel Jose De Freitas Neto:** อ

**Daniel Gonçalves:** eh, É, talvez a gente consegue provar que, tipo, o nosso harness ali, ele é assertivo quando tem especificação bem feita, né?

**Manoel Jose De Freitas Neto:** Pô, eu vou dizer mais, cara. E aí, só para encerrar minha, só para encerrar minhas falas assim, eu acho que tem muito aquele negócio de o pessoal tentar fazer tudo numa mesma sessão, que aí a gente não separa, ninguém separa o upstream do downstream, tá? Poxa, ninguém ninguém separa o planejamento da da execução, sabe? Apesar do nosso Harness ele claramente já separar ali, eu não sei se as pessoas têm essa ideia, porque é diferente, é diferente eu executar um um um passo ali de pesquisa de e de pesquisa, dispo de refinamento com a IA, eu usando um contexto, uma janela de contexto de 1 milhão de tokens e outra pessoa usando uma já de contexto de 250.000. São duas coisas ali que achar as pessoas.

**Daniel Gonçalves:** Sim, que cai de novo, né? Tipo, no Open Hands a gente ter mostrar essas bors práticas, né? tipo, por usar uma sessão pequena em vez de uma sessão longa, enfim, boa. Eu acho que assim, a maioria das coisas vão ser resolvidas ensinando a galera.

  
  

### **00:23:25**

  

**Daniel Gonçalves:** Outras são de fato melhorias que a gente pode fazer. Eh, essa aqui, eh, acho que essa aqui também foi resolvido de alguma forma. O MCP do data Dog obriga deslogar e trocar de conta entre fintec e scd dentro do mesmo contexto, pedindo conectores, pedido de conectores separados. Isso aqui conosco nem sei na real.

**Manoel Jose De Freitas Neto:** Isso já foi resolvido por diversas pessoas em diversos lugares diferentes, tá? Isso daí já foi resolvido ali no pelo time de Foundation, que nem o Evandro falou. Yeah. já foi resolvido ali pelo dentro ali do do Evandro.

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Isso já foi resolvido.

**Daniel Gonçalves:** alguém abriu um PR lá,

**Manoel Jose De Freitas Neto:** Uhum.

**Daniel Gonçalves:** né?

**Manoel Jose De Freitas Neto:** Foi o Felip lá que abriu. Mas isso foi resolvido em diversos lugares de diversas formas diferentes.

**Daniel Gonçalves:** Uhum. Eh, comunicação periódica da Factory, com novidades e boas práticas. A gente já tá fazendo também foi pedido na época. Eh, conflito entre AI de review com aqui eles deram um exemplo do copilot, copilot querendo alterar cerca de 30% do que o Cloud Code gerou, virando retrabalho.

  
  

### **00:24:36**

  

**Daniel Gonçalves:** Isso aqui eu acho que é mais o escopo de review do que necessariamente do Harness, né?

**Manoel Jose De Freitas Neto:** Caramba, eles mediram 30%, não sei que de

**Daniel Gonçalves:** É, esse aqui foi Instituto de Pesquisa TP CTPK,

**Manoel Jose De Freitas Neto:** 30%.

**Daniel Gonçalves:** né?

**Manoel Jose De Freitas Neto:** c\*\*\*\*\*\*, tá bom.

**Daniel Gonçalves:** Mas vocês acham que tem algum acionável pra gente aqui em questão de melhorias pro Harders?

**Manoel Jose De Freitas Neto:** Melhor por não fala.

**Aleff Alves Porto:** É,

**Daniel Gonçalves:** ponto.

**Aleff Alves Porto:** é tipo Code Rabbit, vamos pôr, se a gente adotar o Code Rabbit, hoje a gente consegue colocar ele na própria pipeline ali para rodar como CI

**Manoel Jose De Freitas Neto:** F.

**Aleff Alves Porto:** ali, né? Si via. E tipo assim, a ideia é que ele vai revisar lá no no GitHub, então teoricamente vão ser dois reviews, então vai diminuir, né? Agora se a gente pega o copilot mesmo, aí ele pode pensar uma coisa totalmente diferente, né?

**Daniel Gonçalves:** É que o copilot é o único que ainda tá disponível para todo mundo, né? Tipo,

**Aleff Alves Porto:** Ainda ainda está,

**Daniel Gonçalves:** o Code Rabit é para,

**Aleff Alves Porto:** né?

**Daniel Gonçalves:** é, eu acho que assim, existe uma ideia de desligar,

  
  

### **00:25:54**

  

**Aleff Alves Porto:** Assim,

**Daniel Gonçalves:** mas tipo, parece que não tem uma previsão, então talvez um não,

**Aleff Alves Porto:** foi mal, te cortei.

**Daniel Gonçalves:** tipo, é, se a gente entende que o copilot não é a ferramenta de revisão que a gente quer seguir,

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** que a gente já tá olhando code rabit, tá olhando o shi, é caso da gente desconsiderar, né? Porque se a gente considera uma ferramenta que a gente nem tá dando suporte, aí na verdade já era ruído mesmo, né? do fluxo de desenvolvimento ali.

**Aleff Alves Porto:** Sim, eu eu já tive uma pequena experiência ali em alta que a gente ligou o copilot lá para fazer o review e sinceramente eu não gostei muito não. Acho que ficou meio que em loop parecido com com XI ali no começo, mas eu nunca fui de usar muito copilot, né? Acho que acho que isso aí vai acabar quando a gente definir o nosso reviewer mesmo.

**Daniel Gonçalves:** Yeah.

**Aleff Alves Porto:** mesmo, né? E teu padrão

**Manoel Jose De Freitas Neto:** Bom, mas aí eu acho que é uma coisa que a gente precisa colocar também para para analisar e e pedir pro pessoal e ensinar o pessoal que é como configurar essa ferramenta bicho. Então, de repente a gente criar uma skill, alguma coisa ali no harness para o próprio harness configurar essas ferramentas dentro do código, sabe?

  
  

### **00:27:29**

  

**Manoel Jose De Freitas Neto:** dado o I contest, por exemplo, porque senão todas toda todo código vai ser vai acontecer que nem o Cod Raptor, velho. O Code Raptor tava tava não tava configurado, tava configurado para com pouquíssimas coisas ali e já tava ruim. E agora mesmo configurado, ele ainda pega uns negócios i\*\*\*\*\* que nem ele pegou ali do do perda Carol de vírgula, velho. Pô, aqui então, tipo, tem que de repente a gente pode criar um isso tô falando tanto pro K quanto Code Rapt, tanto para todo mundo, tá? Porque o Copilot também, o Copilot ele é burrão se você não ensinar ele ensinar ele a como a como fazer o review.

**Daniel Gonçalves:** Mas aí, tipo, seria dentro do Harness, a gente tem uma forma de configurar a ferramenta de review.

**Manoel Jose De Freitas Neto:** Cara, eu acho que sim, velho. Acho que sim, porque o as pessoas vão usar as pessoas vão usar o Harness, né? Então, tipo, o Harness ele tem tecnicamente tem que saber configurar essas ferramentas assim.

**Daniel Gonçalves:** Aí no caso a ferramenta de review homologada entre aspas por nós, né? Porque não pode ser qualquer ferramenta,

**Manoel Jose De Freitas Neto:** Uhum.

  
  

### **00:28:46**

  

**Manoel Jose De Freitas Neto:** Ah, sim,

**Daniel Gonçalves:** né?

**Manoel Jose De Freitas Neto:** sim. Tem que ser o aqui ou o C, pô.

**Aleff Alves Porto:** Acho que faz sentido sim. Tem um ponto ali de gerar o próprio lá do de cada revisor,

**Manoel Jose De Freitas Neto:** É,

**Aleff Alves Porto:** né?

**Manoel Jose De Freitas Neto:** no Harnas a gente tem aquele Harnas, Harnas e Nin pai, né, velho? De repente a gente amplia ele, cria um review init.p, alguma coisinha.

**Daniel Gonçalves:** Sim, esse aqui de fato é ruído, né? Tipo, a gente tem que definir de alguma forma essa para onde vamos com essa questão de review para não ter esse tanto de ferramenta ligada ali, né, nos repositórios. Eh, esse aqui foi um ponto que a Ing trouxe, eu não concordo com ele, mas eu queria ver com vocês, eh, que o nosso fluxo de do R pressupõe card do Gila como ponto de partida, o que não serve para a plataforma onde a especificação nasce antes da tesc. Isso aqui é do tipo, ah, eu não tenho o requisito definido, aí eu vou colocar para o comando do superpers do harness para explorar alguma parada aqui para mim e aí eu vou criar um os requisitos da

**Manoel Jose De Freitas Neto:** Eu acho que isso daí, cara, faz sentido.

  
  

### **00:30:05**

  

**Daniel Gonçalves:** atividade.

**Manoel Jose De Freitas Neto:** Mas isso daí entra naquele negócio, desculpa, mas isso daí entra naquele negócio que eu falei que do trabalho antes mesmo do da spike, sabe?

**Daniel Gonçalves:** Tot de passion

**Manoel Jose De Freitas Neto:** Prototipação, eh,

**Daniel Gonçalves:** talvez.

**Manoel Jose De Freitas Neto:** fotoção, inamento, pesquisa e afim,

**Aleff Alves Porto:** É,

**Manoel Jose De Freitas Neto:** sabe?

**Aleff Alves Porto:** eu acho que tipo, eu entendo esse ponto, mas eu entendo também de tipo a gente vai querer ter essa tarefa no gira. Então acho que cai também no nosso nas nossas reuniões ali para pô um fluxo legal para utilizar o harness seria esse mesmo que eu começasse com o freeform ali de perguntando o cloud, beleza, tô com o contexto da sessão, a gente já tem a skill que cria a tarefa, tem a prod. Beleza, vou começar a partir daqui, eu vou usar o harness. Aí eu crio a tarefa e chamo os comandos do harness, né? Aí a gente pode falar, pô, isso é uma demanda grande, então qual o skill que a gente tem que padronizar no Harness para esse tipo de de de pesquisa, né, que não vai ser card do Gira, vai ser antes do card, sei lá, um barra discovery, sei lá, alguma coisa do tipo.

  
  

### **00:31:31**

  

**Manoel Jose De Freitas Neto:** Não, mas é é é exatamente eu que beleza, a gente tem o produt e até o barraplen e o e o tesc eles até podem puxado o card, mas muitas das vezes aqui eu faço, eu faço trabalho, eu abro o cloud justamente para fazer pesquisa, né, fazer deep research de ir em 50 sites ler todas as páginas, verificar vários repositórios, me trazer e e me trazer o me trazer um insco, tá? E isso o R não tem, a gente não, o próprio Spike não fez isso. E aí é isso que eu falo, que isso daí nem trabalho de, nem trabalho de desenvolvimento é um trabalho de de pesquisa, velho. Tipo, qualquer pessoa pode usar isso daí. E aí usar isso freeform primeiro não funciona. Pedir pro só pesquisar não funciona. Eh, ele vai pesquisar coisa que não faz sentido. E aí eu acho que entra naquele negócio que que eu tinha que a gente que eu tinha falado na semana passada de ou criar um novo harness para pesquisa para para esse tipo de trabalho ou colocar, né, ou separar mais colocar alguns comandos dentro do harness pra gente separar separar entre blocos.

**Daniel Gonçalves:** Entendi.

  
  

### **00:32:53**

  

**Daniel Gonçalves:** De certa forma, eu achava, não sei, às vezes eu entendi errado, Mas o barra spike ele faria parte dessas coisas que você mencionou, né? Tipo de olhar, pá, ele eu tenho essa atividade e o spike ele vai verificar os end points daquela daquele repositório que ele vai precisar se integrar ou x repositórios e afins para entender essa essas necessidades. Eh, só que a gente faz só um trecho dessa pesquisa, né? Aí de só que a gente, eu não sei se a gente consegue padronizar a pesquisa que a pessoa vai precisar fazer para discover e para entender ali. Então, talvez, ah, não sei, na real não sei.

**Manoel Jose De Freitas Neto:** Olha aí.

**Aleff Alves Porto:** Ah, tipo, o que seria o spike ele? É, ele ele é bem ele não é muito extenso como o plan e o tesque, ele é mais ele meio que vai ler uma tarefa no gira. Teoricamente ela deve ser spike e uma spike teria algumas perguntas para serem respondidas. Eh, a partir disso, ele vai entrar dentro do repositório e vai tipo meio que, pô, tem algum artefato, alguma documentação que tá dentro do card e ele já vai fazer essa pesquisa usando os MCPs. É, tipo, é, não é um fluxo extenso, mas parte só desse pressuposto que ainda teria que ter um card com os os artefatos que fazem sentido eh o Spike analisar ali, sabe?

  
  

### **00:34:37**

  

**Aleff Alves Porto:** Então ele vai tentar responder as perguntas.

**Manoel Jose De Freitas Neto:** Mas aí é que tá uma spike, ele já é exatamente isso que você falou, você definiu absolutamente bem. Uma spike já tem isso. E uma spike, spike mesmo, ela tem data para data para começar, data para terminar, tem modelo de output, modelo de input e é exatamente isso que você tá falando, perguntas. E quando eu nem tenho as perdas. É esse meu ponto.

**Aleff Alves Porto:** Aí, então, então teria que a gente pensar no num processo anterior a Spike, né, que hoje a gente não tem.

**Daniel Gonçalves:** É isso aqui. Acho que e nisso aqui o design system vai ser bem útil, né, quando for envolver pesquisa de features que envolvam tela, que envolvam coisas assim, né? Boa noite, Eh, ó, mudei a cor diferente aqui. Isso aqui, review autofix aplica sugestão sem aprovação prévia, gerando mudanças grandes e difíceis de rastrear. Pedido explícito do de difou plano plano passo a passo antes de aplicar na lógica do grill, mas no momento do autofix. Isso aqui coloca totalmente o human humano, né? Não, não deixa de ser deixa de ser totalmente um autofix, né?

  
  

### **00:36:35**

  

**Daniel Gonçalves:** Tipo isso aqui acho que a pessoa criticando que o autofix fez correções que não deveria. Aí não sei o quanto que é verdade também, quão frequente isso pode acontecer, mas eh opiniões sobre essa esse ponto que trouxeram?

**Manoel Jose De Freitas Neto:** Ou eu tenho e eu concordo.

**Aleff Alves Porto:** Yeah.

**Manoel Jose De Freitas Neto:** Eu concordo com isso daí, só que eu também concordo com você, Dani. Eh, assim, acho que o autofix, eu eu tive esse mesmo problema de Eu tenho, na verdade, tipo, ele corrige, eu não faço ideia que foi corrigido e ele não me fala, nem me pergunta, só vai lá e faz. Eu sou muito confortável com isso, mas eu acho que a gente podia colocar um parâmetro de repente traço traço hit para ele justamente fazer isso, sabe? Eh, ele ainda continua sendo auto hits, mas ele vai lá e te fala:"Ó, vou fazer isso daqui, isso daqui, isso daqui". Acho que algumas vezes eu falei,"Ó, corrige, sai tua vida, depois me E tá aí. Eu acho, eu acho que faz mais sentido isso, inclusive. Eh, tá aí, sai tua vida, corri corrigir, mas me dá, me gera um relatório que todas as tuas fizeram.

  
  

### **00:37:58**

  

**Manoel Jose De Freitas Neto:** E por quê? De repente isso daí ajuda, sabe?

**Aleff Alves Porto:** É, agora a gente colocou ele emendado ali no no barra tesquec, né? Aí a gente pode pensar se isso deveria ser assim mesmo. Eh, o que o que que eu penso? Tipo, a gente quer o lupagênico ali, né? E o pra gente a gente não quer, eu penso que a gente não quer saber muito o que que a tá fazendo. A gente vai querer olhar o PR, se ela corrigiu ou não. Não tô nem aí, ela já aprovou. Aí eu que tenho que aprovar ou não o que ela fez, né? Mas eu entendo que se a gente quiser ter mais controle, é, é bom saber o que ela fez, né? Tipo

**Manoel Jose De Freitas Neto:** É, então eu vi muito,

**Aleff Alves Porto:** isso.

**Manoel Jose De Freitas Neto:** eu já já li alguns papers falando que assim não adianta você ler o código que aí gerou, porque mesmo que ela erre M. Ela vai falar, ela vai dizer muito bem, ela vai fazer um código muito bonito para você pensar aquela roua. Mas é, é muito melhor você entender o que que ela pensou do que o que que ela escreveu, porque a aí ela vai saber te te ela vai mentir para ti todas as vi toda a

  
  

### **00:39:15**

  

**Aleff Alves Porto:** Não,

**Manoel Jose De Freitas Neto:** vida. Agora, se tu perguntar como por que você fez isso daí, como é, qual foi o teu pensamento nisso daí? Aí acho que e esse foi foi o o raciocínio dos dos papers do Lida, pô. É realmente faz mais sentido isso daqui.

**Daniel Gonçalves:** Mas ela não vai engalobar também nessa explicação.

**Manoel Jose De Freitas Neto:** Como assim? Ah, não, não, nesse sentido não, porque você perguntando para ela o por que ela tomou aquela decisão, ela pode até pode até englobar, eh, te engabelar, mas é mais fácil de você perceber. É tipo quando você pergunta para um Júnior que é, por que que ele decidiu para tomar aquilo ali, sabe? O código pode nãoar bonito, mas ele também, mas se ele, se ele tomou uma decisão que tu acha que não faz sentido, aí tu vai entender que que ele por que ele fez aquilo, sabe? Não tô. E aí eu, o Alfon ele não é mais jú,

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** então eu posso falar de júniors aqui à vontade.

**Aleff Alves Porto:** Оa.

  
  

### **00:40:29**

  

**Daniel Gonçalves:** Mas aí seria nesse caminho ou tipo seria mais coisa,

**Aleff Alves Porto:** Eh,

**Daniel Gonçalves:** tipo gerar relatório de todas as decisões tomadas ou a gente eh qual que seria uma feature aqui?

**Aleff Alves Porto:** humum. Talvez a gente possa ter dois caminhos mesmo de se a gente chamar o Vai lá e faz. Eh, a gente não traz muito esse relatório, mas se o cara chamou ele o barra tescre, a gente entende que ele quer ter um pouco mais de controle sobre o desenvolvimento e trazer meio que esse esse reviewer do do Autofix, né?

**Manoel Jose De Freitas Neto:** Então é aquela parada lá do do traço traço hit não acha legal?

**Aleff Alves Porto:** Então a gente instruir que certo fluxo passaria um parâmetro para esse hit e ele

**Daniel Gonçalves:** Mas pode ser no barface também, né? Não, não necessariamente só no barrates, por exemplo.

**Manoel Jose De Freitas Neto:** Como assim? Ví explica melhor aí.

**Daniel Gonçalves:** É porque o Aleff falou, tipo, se rodar o no início, se rodasse o vai lá e faz, tipo, a gente não ia perguntar nada, só ia executar tudo ali e tal. Tipo, se a gente quisesse, se o cara quiser ir para um caminho que ele quer ter mais certeza do que que tá rolando, ele invocaria o barra tes que aí poderia ser com esse parâmetro.

  
  

### **00:41:56**

  

**Daniel Gonçalves:** Aí,

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** e eu tinha entendido que no vai f, a gente poderia incluir esse parâmetro também para não ter que forçar o devia, tipo, ah, eu não vou poder executar o val porque mesmo executando fas, eu quero saber eh detalhes ali da implementação quando rolar um autofixo, por exemplo,

**Aleff Alves Porto:** É, eu penso só no na complexidade de ficar tipo passando flag pros comandos, sabe?

**Daniel Gonçalves:** mas opcional, né?

**Aleff Alves Porto:** Sim, dá sim, dá para colocar. Eu não sei se seria utilizado, mas eu entendo. Tipo, passar vai lá e faz traço, traço reviewer, um sei lá, autofix, eh, sei lá, um molde molde autônomos.

**Manoel Jose De Freitas Neto:** Não,

**Aleff Alves Porto:** Aí ele vai rodar alto todo autônomo.

**Manoel Jose De Freitas Neto:** mas nesse sentido daí eu acho que vale melhor.

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** Acho que nesse sentido, no pelo menos não vai lá e faz invés do traço traço, pedir pro pedir fazer usar aquele user queste. E o super faz isso até. Você quer que eu rode autônoma ou você quer que eu pare? Acho que vale, pô.

  
  

### **00:43:13**

  

**Daniel Gonçalves:** tipo no grillo, né?

**Aleff Alves Porto:** É, é uma ideia. Concordo, porque é no começo do fluxo,

**Manoel Jose De Freitas Neto:** Não.

**Aleff Alves Porto:** né? Acho que funciona.

**Manoel Jose De Freitas Neto:** Porque aí vai de pessoa para pessoa, a gente dá possibilidade para ela e ela não quer servir.

**Daniel Gonçalves:** autônoma ou qual foi o tema que vocês usaram?

**Manoel Jose De Freitas Neto:** E uma é o ritmo. Ritme.

**Daniel Gonçalves:** Inclusive esses relatórios aqui, a gente vai ter o papo ali com sobre Gemud e afins, porque ele pode ser relevante dependendo da implementações ali, né?

**Manoel Jose De Freitas Neto:** Verdade. Importantíssimo esse papo.

**Daniel Gonçalves:** Eh, boa. Brandch criada com barra quebrou o fluxo. O agente fechou o PR e reabriu outro. Acho que

**Aleff Alves Porto:** Cara, isso rolou Isso rolou comigo e eu já subi um fixo.

**Daniel Gonçalves:** não

**Aleff Alves Porto:** É por causa do novo workflow, ele não aceita a barra mais. Então só

**Daniel Gonçalves:** tá. Então, já tá escrito eh nome da branch fora do padrão,

**Aleff Alves Porto:** traça.

**Daniel Gonçalves:** sigla gira mais descrição curta e template do PR do projeto ignorado em favor de um template desconhecido com suspeita de memória contaminadas entre projetos.

  
  

### **00:44:48**

  

**Daniel Gonçalves:** Isso tá rolando mesmo.

**Manoel Jose De Freitas Neto:** Pera aí. É o de baixo, né?

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Não. Nome da band fora do padrão.

**Daniel Gonçalves:** seguei.

**Manoel Jose De Freitas Neto:** CL gira. Sim, fora da fora do padrão de ciclaga, tá tá tá acontecendo mesmo. Eh, mas eu acho que isso não é um padrão da da empresa, então acho que a gente tem que mandar para PP, porque tem times que usam, tipo o o nosso aqui que é o SD, né? tipo SD, traço a o número, traço o o nome da feature, por exemplo. Mas isso não é o padrão da empresa. Isso daí a gente aprende de de time para

**Aleff Alves Porto:** Eu não sei se isso foi corrigido no outro,

**Manoel Jose De Freitas Neto:** time.

**Daniel Gonçalves:** É, tipo,

**Aleff Alves Porto:** sabe?

**Daniel Gonçalves:** a gente não tá em, o harness ele não cria um padrão, né? Tipo, ele não tá criando em cima de um padrão. É

**Aleff Alves Porto:** É, eu fiquei confuso aí se tá criando com sigla gira ou não está criando com a sigla

**Daniel Gonçalves:** isso.

**Aleff Alves Porto:** gira.

  
  

### **00:45:54**

  

**Manoel Jose De Freitas Neto:** É, eu também, mas eu acho que não tá criando, tá?

**Aleff Alves Porto:** Então, porque se for, pode ser que já corrigiu, tá? Eu não sei de quando que é que é essa anotação aí.

**Daniel Gonçalves:** É de início de agosto, ficou 10 de agosto,

**Aleff Alves Porto:** É,

**Daniel Gonçalves:** talvez.

**Aleff Alves Porto:** é porque quando eu rodei o fluxo ali no em alto que eu rodei o vai lá e faz e abriu alguns PRs, eu peguei esse bug e aí eu já corrigi,

**Daniel Gonçalves:** Ah, então tá criando com a sigla gira, mas a descrição boa.

**Aleff Alves Porto:** mas assim,

**Manoel Jose De Freitas Neto:** Pera aí, pera

**Aleff Alves Porto:** eu fiz essa correção,

**Manoel Jose De Freitas Neto:** aí.

**Aleff Alves Porto:** os que eu tô abrindo agora tá nesse padrão, mas é aquilo.

**Manoel Jose De Freitas Neto:** Só vê, só vê o resto ali, ó. O template de PR do projeto ignorado. Isso daí,

**Aleff Alves Porto:** Угу.

**Manoel Jose De Freitas Neto:** isso aí são três coisas, né? Então, assim, ó, template de PR do projeto, eh, a gente não é template de perto de projeto, né? Tipo, existe um template que a gente já segue da própria empresa que é um e tá tá.

  
  

### **00:46:57**

  

**Manoel Jose De Freitas Neto:** Se essa pessoa colocou que é o template de projeto desconhecido, tá errado aí. Não,

**Daniel Gonçalves:** É isso aí inclusive já rolou comigo, tipo, eu não abro tantos persim,

**Manoel Jose De Freitas Neto:** não.

**Daniel Gonçalves:** né? Mas eu já abri alguns PRs pelo partners e o porquest analyzer lá depois ele,

**Manoel Jose De Freitas Neto:** Clamou.

**Daniel Gonçalves:** não sei se é o é que aí tipo o e o what eles não estavam no padrão coerente lá, sabe?

**Manoel Jose De Freitas Neto:** De repente é um

**Aleff Alves Porto:** acontece às vezes comigo também.

**Manoel Jose De Freitas Neto:** p\*\*\*.

**Aleff Alves Porto:** Esquece de fechar, né? Já aconteceu comigo

**Manoel Jose De Freitas Neto:** Então eu vou abrir o para isso daí,

**Aleff Alves Porto:** também.

**Manoel Jose De Freitas Neto:** velho. naquele época de catela, mas eu queria tocar mesmo no no último ali, ó, de de suspeita de memória contaminada entre projetos. Isso daí não é não cabe a nós, cara. Isso daí é, eu acho que é que vai que vale que vale a gente colocar isso dentro do open hands ali, do open house ali para educar as pessoas, porque isso não é no Hars, isso daí é da gestão de memória do cloud.

  
  

### **00:48:14**

  

**Manoel Jose De Freitas Neto:** Eu, por exemplo, isso nunca acontece comigo porque eu eu desligo o alto membro do cloud, cloud para mim não tem memória. Então, toda sessão que eu abro é é uma sessão vazia.

**Daniel Gonçalves:** É isso aí. Eu acho que também é mais talvez a gente eventualmente tocar uma ideia com a platform, alguma coisa assim, por conta da memory leak mesmo, né?

**Manoel Jose De Freitas Neto:** Não, mas não é nem não é nem é plum,

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** tá, mano? É o é a gestão de memória do próprio cloud dentro das máquinas das pessoas. Isso aí o cloud ele usa a memória local.

**Daniel Gonçalves:** Hum. É, mas assim, a gente não precisa catar tudo que a galera fala também. Aí se não for nosso nossa questão, a gente não precisa seguir. Eh, isso aqui eu acho que é da skill do product creator casos prolixos gerando texto que desvirtua o objetivo da história e com KPI alucinando, alucinado que não se aplica com texto de plataforma. Isso aqui é porque eu acho que ele sempre cria indicadores ou quase sempre, não sei. Eh, aí porque teoricamente se existe um card, a gente tá perseguindo algum KPI com ele, né? Mas eh nem sempre a gente sabe qual que a gente vai impactar, né?

  
  

### **00:49:46**

  

**Daniel Gonçalves:** Aí a gente refinar a skill ali da productos pontos, mas isso aqui foi vindo de uma pessoa, né? Então, não sei qual verdadeiro

**Manoel Jose De Freitas Neto:** É, acho que vale uma triagem disso daí mesmo.

**Daniel Gonçalves:** No.

**Manoel Jose De Freitas Neto:** Confesso que eu não leio os cards que que ele cria, então, poxa, não tenho opinião.

**Daniel Gonçalves:** Boa. Falta padrão sobre comitar ou não a documentação que a IA gera. Sem padrão parte do time pede contexto.

**Manoel Jose De Freitas Neto:** Eu fiquei em dúvida. Yeah. Isso daí se é a documentação daquele agents do EIXT ou a qualquer outro tipo de documentação. Eu tenho algumas eu tenho algumas coisas para falar sobre aquele I context. Eu acho que ele gera documentação demais e documentações desnecessárias, mas eu não vou trazer para cá agora porque eu não tô provas, então aí na dúvida

**Daniel Gonçalves:** É isso aqui. Acho que vale eu revisitar lá com eles também que eu não tenho

**Aleff Alves Porto:** É,

**Daniel Gonçalves:** certeza.

**Aleff Alves Porto:** mas eu acredito que pode ser as specs geradas, né? Mas é, tá em dúvida, né? Se fos as specs, eu votaria não.

  
  

### **00:51:44**

  

**Manoel Jose De Freitas Neto:** É, as specs, elas elas até funcionam bem, cara. Eu não gosto do plano, eu não lembro plano, mas o spec ele ele ele tá funcionando bem.

**Daniel Gonçalves:** Boa. É, aí que que eu havia pensado, né? Tipo, alguns viraram spikes, outras histórias, só que além, eu tô incomodado, é porque a gente tem uma agenda logo em seguida aqui, eu e o Manoel, eh, e acabou que essa agenda aqui ela não foi necessariamente uma planning só da semana, né? Isso aqui são coisas que a gente pode atacar ao longo do mês também. Eh, mas vocês veem algo que não foi falado ali, que talvez a gente já tenha uma piada em algum momento de melhoria pro Harness que vai aumentar, possibilitar o aumento da adoção, né? falei n questão ali de ensino e afins. Eh, e mais pensando o que que a gente pode atacar essa semana, que que cabe essa semana, né, em quick épicos e afins, eh, visando a gente impactar aquele KPI

**Manoel Jose De Freitas Neto:** Você

**Daniel Gonçalves:** ali.

**Manoel Jose De Freitas Neto:** diz desses aí ou do de tu

**Daniel Gonçalves:** geral, tipo,

**Manoel Jose De Freitas Neto:** geral?

**Daniel Gonçalves:** ah, se tem algo que vocês têm mapeado, mas que não tá aqui, né, nesses cards e seria tipo, pô, isso aqui se a gente fizesse ia ser um golaço, sei lá.

  
  

### **00:53:24**

  

**Manoel Jose De Freitas Neto:** Poxa, bicho, eu acho que Ah, não, eu eu eu tenho uns negócios, mas eu ainda não não tá tang tangiza, sabe para eu falar?

**Daniel Gonçalves:** Mhm.

**Manoel Jose De Freitas Neto:** Então, não sei.

**Daniel Gonçalves:** Ah,

**Aleff Alves Porto:** Eu

**Daniel Gonçalves:** não.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Eu acho que também em 8 minutos vai ser difícil da gente divagar sobre isso agora, né? Eh, eu acho que a gente pode tentar eh discutir uma priorização aqui, pelo menos pra gente começar a semana. Eh, e tipo, amanhã de manhã a gente já discute outros pontos também, mas acho que gente para melhorias do Hars, eu acho que a gente já tem boas atividades para semana, menos, né? Eh,

**Aleff Alves Porto:** Gente,

**Daniel Gonçalves:** então,

**Aleff Alves Porto:** é isso.

**Daniel Gonçalves:** tipo, ó, publicar release sobre redução de comentários. Isso aqui quiim, tipo, é só montar e pensar o dia de publicar. eh colocar no open hands boas práticas e provas que desmistificam essa percepção de que as skills do starter kit deixam um processo mais lento. Tô na dúvida se é que coim porque eh é fácil da gente conseguir provar que ela não é lenta. Eu não tenho certeza.

**Aleff Alves Porto:** É, provar. Acho que tem que pegar mais um c time de quem tá usando e de quem não tá usando, né?

  
  

### **00:54:53**

  

**Aleff Alves Porto:** Eu não sei se isso seria legal pôr no pôr no open hands, mas acho que seria mais pensar no no como transmitir isso pra galera mesmo. Acho que cai muito no ponto de de montar a apresentação ali e tal,

**Daniel Gonçalves:** É o

**Aleff Alves Porto:** como a gente

**Daniel Gonçalves:** storyting.

**Aleff Alves Porto:** Eh,

**Daniel Gonçalves:** É, a gente não precisa citar pessoas, né? Senão vai ser ruim.

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** Eh, perguntar no grill se quer rodar a implementação de forma autônoma ou com loop.

**Manoel Jose De Freitas Neto:** E aí eu acho que isso aí

**Daniel Gonçalves:** Boa. Isso aqui é pro review, né? Review fix, né?

**Manoel Jose De Freitas Neto:** É

**Daniel Gonçalves:** Gerar relatório de todas as decisões tomadas no Autofix. Isso aqui a gente tem que pensar como que a gente quer esse relatório ainda, né? Também.

**Manoel Jose De Freitas Neto:** Eh,

**Daniel Gonçalves:** Isso aqui, na verdade, acho que é um

**Manoel Jose De Freitas Neto:** Eh

**Daniel Gonçalves:** spike.

**Aleff Alves Porto:** No caso, isso aí seria um relatório pro dev, né? Tipo,

**Daniel Gonçalves:** Sim.

**Aleff Alves Porto:** ficou parecendo que seria meio que global de quem tá usando Har.

**Manoel Jose De Freitas Neto:** US MD, né?

**Daniel Gonçalves:** Não sei onde cabe isso aqui não.

  
  

### **00:56:53**

  

**Daniel Gonçalves:** Acho que Eu não sei se é muito útil pro geral, para alguém vai ser útil, mas para 90% das implementações eu não sei.

**Aleff Alves Porto:** Hum hum hum. Eu acho que essa aí casa bem com a do te de perguntar ali no grill e tal se vai ser o delop, sabe? Tipo,

**Manoel Jose De Freitas Neto:** se quer geral ou não. Ah, mano, quer saber?

**Aleff Alves Porto:** eh,

**Manoel Jose De Freitas Neto:** Eu acho que essa daí a gente devia ter se o cara botou

**Aleff Alves Porto:** é, acho que pode ser. Que queen meio que junta ali com a outra, né?

**Manoel Jose De Freitas Neto:** Morre.

**Daniel Gonçalves:** É, se ele decidiu, ah, eu quero conferência, aí gera o relatório,

**Aleff Alves Porto:** Eh,

**Daniel Gonçalves:** vai ser um um artefato de apoio ali do caso, né?

**Aleff Alves Porto:** isso

**Daniel Gonçalves:** Mas é quick win o relatório.

**Aleff Alves Porto:** pode ser queen.

**Daniel Gonçalves:** Eh, corrigir bug de template de PR não está preenchendo o Iwatch

**Manoel Jose De Freitas Neto:** É.

**Daniel Gonçalves:** corretamente

**Manoel Jose De Freitas Neto:** K.

**Daniel Gonçalves:** e tem as spikes. Repensar os nomes dos comandos do harness estudar de forma de configurar ferramenta de review via e harness.

  
  

### **00:58:26**

  

**Daniel Gonçalves:** Pensar no processo de pesquisa discovery anterior ao caixo do gira.

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** Investigar casos via productor.

**Aleff Alves Porto:** Acho que a pensar no processo aí pode ser um épico, né?

**Daniel Gonçalves:** É, eu acho que todos são na real.

**Aleff Alves Porto:** É, eu pensando Ah.

**Manoel Jose De Freitas Neto:** concordo.

**Daniel Gonçalves:** Talvez só os cars pro podem encerrar os equipendo.

**Manoel Jose De Freitas Neto:** se investigar, né?

**Daniel Gonçalves:** É.

**Manoel Jose De Freitas Neto:** Concord,

**Daniel Gonçalves:** Bom, então de melhorias pro Harnes, acho que temos um plano aqui. Eu acho que é mais a gente focar no quickin, né, que é o coisa rápida que gera valor. Tem esse bug que eu acho que é bom a gente corrigir porque ele também afeta ali o review autônomo, né? Review não, o implementação autônoma, né? que se o o iwash tiver faltando, aí não vai aprovar o PR nunca, né? Enquanto o dev não voltar lá. Eh, eu acho que o tô com a impressão de que Yeah. Spike mais interessante, o estudo mais interessante seria esse pensar no processo de pesquisa e discovery

**Manoel Jose De Freitas Neto:** Posso fazer isso aí?

**Daniel Gonçalves:** aqui.

**Manoel Jose De Freitas Neto:** Eu já tenho fazer os negócios de de continuar ali no copyright.

  
  

### **01:00:19**

  

**Daniel Gonçalves:** Ah, beleza. Bom, acho que de melhorias do Harness é isso. Eh, sobre o Ei loop, aí eu acho que talvez a gente vale uma agenda dedicada para entender, né? Tipo, para que lado que a gente vai,

**Manoel Jose De Freitas Neto:** Acho que vale.

**Daniel Gonçalves:** tá? E temos também o design system. Carol, quando que você entra de férias?

**Karoline Benatti:** Ai, eu vou até sexta-feira. Aí semana que vem eu já tô de férias. Mas do meu lado aqui para entregar V1 já estamos eh acabando aqui. Falta duas tarefas só que eu peguei aqui comigo. Algumas a gente cancelou, é porque envolvia a métrica e tal. E isso vai ficar para pra parte da V2, pra gente instrumentar eh coisa para pegar adoção certinho ali, né, para poder escalar pros times. E aí acabando isso, eu já vou escopar aqui a a V2 e tal. Aí eu mostro para vocês ali no marco, mas eu até deletei aquela página lá do Confluence com a nossa divisão porque nem precisa mais, já tá, já tá encaminhado já. Graças ao Manu.

**Daniel Gonçalves:** Uhum.

**Karoline Benatti:** Obrigado, Manu, pela força.

  
  

### **01:01:44**

  

**Karoline Benatti:** E hoje o o Code Rabbit aprovou tudo sozinho. Tudo sozinho. Foram uns quatro qu quro ou cinco P que ele fez

**Aleff Alves Porto:** อ

**Karoline Benatti:** sozinho.

**Daniel Gonçalves:** E esses PRs que você abriu aí foi via ou

**Karoline Benatti:** Não, não foi via.

**Daniel Gonçalves:** foi

**Karoline Benatti:** É, na verdade foi via PR Create. Foi o Harness do Lemon Pie, né? Não, o Harness do CMD.

**Daniel Gonçalves:** entendi. É porque foi do relatório que você mandou lá, né? Tipo que paraa prototipação o nosso Harness ele tá

**Karoline Benatti:** É, a gente usou o harness de vocês para para testar os protótipos e aí deu aquele feedback ali porque a gente testou pegando o o prompt e só pedindo pro cloud fazer sem o harness e e acabou ficando mais rápido. Então, talvez é seja isso que o Mano tinha falado, né, de separar, porque o harness ele vai muito pra implementação e talvez para essa parte de discover e tal, pra gente fazer protótipo descartável, não precisa dessa robustez toda, né? Dá para ser alguma coisa mais mais voltada pro pro protótipo mesmo. Ah,

**Aleff Alves Porto:** Yeah.

**Karoline Benatti:** e eu incluí também lá no no Lemonp é diretrizes de composição de tela, uso de componentes.

  
  

### **01:03:05**

  

**Karoline Benatti:** Então, agora o cloud tá funcionando melhor para pegar essa esses casos de uso assim e fazer o as telinhas. Eu fiz uns testes aqui com o Figma, ficou bem bom assim, ele usou os componentes certinhos, usou as variáveis. Então, agora é testar mais e ver o que que o que que acontece.

**Daniel Gonçalves:** Boa. Eu acho que a gente pode eh tipo uma missão como factory, tipo e design system afins, a gente democratizar o fluxo de prototipação, sabe? Eh, um guarda-chuva mais macro, sim, que eu acho que entra nesse ponto e também facilita aqui no fluxo de downstream, né? se a prototipação fica mais fácil, essa pesquisa que o dev precisa fazer ali antes de codar também fica mais fácil, né? Então é todo o ciclo de desenvolvimento ali, ele começa a ficar mais eh mais ágil, mais efetivo, mais prático, né? Eu acho que pode debater mais, mas eu acho que é um ele é uma boa missão geral assim.

**Karoline Benatti:** Concordo. Concordo total.

**Daniel Gonçalves:** Beleza, pessoal. Aí eu acho que eu não consigo hoje. Amanhã cedo o marco da Iup. Valeu,

**Manoel Jose De Freitas Neto:** Tranquilo,

**Aleff Alves Porto:** Valeu, valeu,

**Manoel Jose De Freitas Neto:** embora.

**Evandro Chimatti de Camargo:** Valeu, falou.

**Karoline Benatti:** Чть?

  
  

### **A transcrição foi encerrada após 01:04:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr